<p align="center"><img src="docs/logo.svg" width="112" alt="" /></p>
<h1 align="center">qoi-rattle</h1>
<p align="center">
  <strong>QOI images with a proved round trip</strong><br />
  A Rattle port of the slice functions in <a href="https://docs.rs/qoi/0.4.1/qoi/">qoi 0.4.1</a>
</p>
<p align="center">
  <a href="#formal-verification"><img src="https://img.shields.io/badge/proofs-machine--checked-brightgreen"
    alt="Machine-checked proofs" /></a>
  <img src="https://img.shields.io/badge/axioms-none-brightgreen" alt="No added axioms" />
  <img src="https://img.shields.io/badge/unsafe-none-brightgreen" alt="No unsafe code" />
  <a href="#tests"><img src="https://img.shields.io/badge/images-1%2C344%20both%20ways-blue"
    alt="1,344 images tested in both directions" /></a>
  <a href="#security"><img src="https://img.shields.io/badge/status-research%2C%20unaudited-orange"
    alt="Unaudited research" /></a><br />
  <img src="https://img.shields.io/badge/Rattle-3237c1496-blue" alt="Rattle commit 3237c1496" />
  <img src="https://img.shields.io/badge/platform-x86--64%20Linux-555555" alt="x86-64 Linux" />
  <a href="#ai-skill"><img src="https://img.shields.io/badge/AI%20skill-included-d97757"
    alt="AI skill included" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-a42e2b"
    alt="GPL-3.0-only" /></a>
</p>
<p align="center">
  <a href="#quickstart">Quickstart</a> · <a href="#formal-verification">Formal verification</a> ·
  <a href="#design">Design</a> · <a href="#api">API</a> · <a href="#tests">Tests</a> ·
  <a href="#benchmarks">Benchmarks</a> · <a href="#faq">FAQ</a>
</p>

> [!WARNING]
> This is unaudited research. Rattle is a research preview. Do not use this in production.

[QOI](https://qoiformat.org/qoi-specification.pdf) stores an image as a sequence of small chunks.
One byte can mean a cache hit, a change in color, or up to 62 copies of a pixel. This library writes and reads
the format. For every image the encoder accepts, the decoder recovers the dimensions and every original byte,
including alpha and the colors of transparent pixels.

From the [example](example/src/main.rt), a row of red, red and blue occupies 25 bytes including framing.

```rust
use qoi::{decode_to_vec, encode_to_vec};

let rgb = [255, 0, 0, 255, 0, 0, 0, 0, 255];
let file = encode_to_vec(&rgb, 3, 1).unwrap();
let (header, pixels) = decode_to_vec(&file).unwrap();
assert!(header.width == 3 && header.height == 1);
assert!(pixels.as_slice() == &rgb);
```

| Basis | Claim |
|:--|:--|
| **Proved** | The public functions terminate without panic, also on malformed input, in Rattle's model. |
| **Proved** | Decoding follows the [model](qoi/specs/Lib.antt). Valid images round-trip and invalid sizes fail. |
| **Tested** | Rust and Rattle read each other's files for 1,344 images. |
| **No claim** | Identical compressed bytes, optimal compression or a bound on memory consumption. |

## Features

- Header-only parsing and whole-file decoding with both color-space flags.
- RGB and RGBA encoding with straight alpha and the sRGB flag.
- All six chunk types, with wraparound arithmetic and runs of up to 62 pixels.
- No runtime dependencies beyond Rattle's standard library.

## Quickstart

Use x86-64 Linux with AVX2, GCC, Python 3, Rust and Bazelisk installed as `bazel`. Build
[Rattle](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md)
once, with enough time and memory for the compiler and standard library. The two checkouts are siblings.

```bash
git clone https://github.com/anthropics/rattle.git
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
(cd rattle/antt && rustup target add x86_64-unknown-linux-musl)
(cd rattle/rattle && ./bootstrap.sh)

git clone https://github.com/jiayaoqijia/qoi-rattle.git
cd qoi-rattle
bazel build //...
bazel run //example
mkdir -p tests/vectors
(cd tests/oracle && cargo run --release -- ../vectors/in.bin)
bazel run //tests/vector_test -- "$PWD/tests/vectors/in.bin" "$PWD/tests/vectors/out.bin"
(cd tests/oracle && cargo run --release -- ../vectors/in.bin ../vectors/out.bin)
```

Alternatively, `qoi` is also available via [Maraca](https://maraca.dev/#/seeds/qoi) (zero-Bazel native build with a prebuilt Rattle toolchain):

```bash
maraca add qoi
# or verify locally inside qoi/:
(cd qoi && maraca shake)
```

## Formal verification

The [contracts](qoi/src/lib.rt) refer to the [QOI model](qoi/specs/Lib.antt) written in AnTT.
The compiler generates obligations for each function, and the checker verifies the
[proofs](qoi/proofs) as part of the build. A successful `bazel build //...` is the verdict.
The development target is for diagnostics only.

```mermaid
flowchart LR
    S["QOI 1.0"] -->|human interpretation| M["AnTT model"]
    M --> C["Function contracts"]
    C --> G["Proof obligations"]
    R["Rattle implementation"] --> G
    G --> A["AnTT checker"]
    L["Invariants and lemmas"] --> A
    A --> B["Build verdict"]
```

### What is proved

1. **Reading.** `decode_header` computes `header` and `decode_to_vec` computes `decode`, including the error cases.
   The model reads one pixel at a time. The implementation can write a run in bulk. The
   [run proof](qoi/proofs/Steps.antt) shows that repeating a pixel keeps the same cache entry.
2. **Writing.** `fits` says exactly which dimensions and byte counts can be encoded.
   `Encoded` requires success for every such input and `InvalidImage` for all others. Success implies that
   `decode` returns the original bytes and dimensions, the inferred channel count and color-space flag zero.
3. **Composition.** The [example](example/src/main.rt) proves the round trip by calling the actual functions.
   [Caller lemmas](qoi/specs/Lemmas.antt) show that two different input images cannot share a successful encoding.

No public function needs a precondition. The library uses `#![total]`, including the loops over untrusted data.
Arithmetic, index bounds and the termination measures are checked.

### What the proofs rest on

The model is a human reading of QOI 1.0 with the Rust crate's size limit and explicit rejection rules.
Readers must judge that translation. The proof also relies on the compiler front end, AnTT checker, library
contracts, machine model and build environment. Heap or stack exhaustion can still stop a process.
See [SOUNDNESS.md](SOUNDNESS.md) for details.

### What it took

Excluding blank lines and comments, the library contains 257 lines of code, 43 lines of contracts,
116 lines of definitions and 347 lines of proof. The proof count includes caller lemmas and loop invariants.

## Design

```mermaid
flowchart TD
    P["Next pixel"] --> Q{"Repeat of a cached previous pixel?"}
    Q -->|yes| R["Buffer a run, flushing at 62"]
    Q -->|no| F["Flush pending run"]
    F --> I{"In the 64-slot cache?"}
    I -->|yes| X["INDEX"]
    I -->|no| D{"Same alpha and small differences?"}
    D -->|yes| T["DIFF or LUMA"]
    D -->|no| A["RGB or RGBA"]
    X --> H["Update cache and previous pixel"]
    T --> H
    A --> H
    R --> H
```

The previous pixel starts as opaque black. The cache starts as transparent black. For the first opaque black,
the encoder emits a zero-difference chunk so that even readers which skip the cache update on a run store it.

The central [proof](qoi/proofs/Writing.antt) is about unfinished files. Once a prefix has been written, the decoder
can read it in front of **any continuation** long enough to include the end marker. A pending run may grow.
The invariant accounts for every legal extension, including the extra pixels the decoder would still owe.
At the end the encoder flushes the run and uses the eight-byte marker as the continuation.

## API

| Call | Success | Error |
|:--|:--|:--|
| `decode_header(data: &[u8])` | `Header` | `InvalidHeader` |
| `decode_to_vec(data: &[u8])` | `(Header, Vec<u8>)` | `InvalidHeader` or `InvalidData` |
| `encode_to_vec(data: &[u8], width: u32, height: u32)` | `Vec<u8>` | `InvalidImage` |

Each call returns `Result<_, Error>`. A `Header` has `width` and `height` of type `u32` and two `u8` fields.
`channels` is 3 for RGB or 4 for RGBA. `colorspace` is 0 for sRGB with linear alpha or 1 for all channels linear.
This metadata triggers no color conversion. Pixels are interleaved in rows from left to right and top to bottom.
There is no row padding. Dimensions must be positive and their product at most 400,000,000.

## What is missing

Streams, caller-provided buffers, channel overrides, a linear-color-space encoder option, builder types and the
Rust error details are omitted. The functions take byte slices. Channel counts and color spaces use their wire
values directly. The decoder expects one complete file. It rejects a run past the last pixel and bytes after the
marker. The Rust
[slice decoder](https://github.com/aldanor/qoi-rust/blob/e97077e527618a07413f7895a3792a6859afac59/src/decode.rs)
can truncate such a run and allow trailing bytes. A header-only read intentionally leaves the body unchecked.

## AI skill

The [skill](skills/qoi-rattle/SKILL.md) explains how to add the Bazel dependency, port calls and use the contracts
in a caller's proof. The plugin metadata is in [`.claude-plugin`](.claude-plugin).

## Layout

| Directory | Contents |
|:--|:--|
| [qoi/src](qoi/src) | Codec and contracts |
| [qoi/specs](qoi/specs) | Format, encoding relation and caller lemmas |
| [qoi/proofs](qoi/proofs) | Loop invariants, run and chunk proofs |
| [example](example) | A caller with its own round-trip proof |
| [tests](tests) | Rust oracle and Rattle comparison |
| [bench](bench) | Shared benchmark source |

## Tests

The [Rust oracle](tests/oracle/src/main.rs) writes files and expected pixels for **1,344 images**.
The [Rattle test](tests/vector_test/src/main.rs) checks the headers and pixels, writes its own files,
and reads those back too. Rust then decodes each Rattle file and checks its pixels and header.
There are 14 widths, three heights, two channel counts and 16 patterns. These include cache collisions,
transparent pixels, color wraparound, noise and runs crossing the 62-pixel limit.

Additional assertions exercise every truncation of a one-pixel file, every possible single-byte tag,
invalid metadata, excess run lengths, trailing bytes, damaged markers and invalid encoder dimensions.

### Planted bugs

During development, the build refused changes to the magic, color-space bound, cache hash, alpha byte,
DIFF and LUMA biases, run length, dimension product, RGB tag, DIFF tag and run tag. Each left an open
functional obligation. The checker also refused changes to the end
marker offset, image size limit and number of copies. These 14 changes all affect observable results.
Splitting a run at 61 also failed the helper contract. That can still produce a valid stream and is excluded
from the count. The unmodified code rebuilt successfully.

## Benchmarks

Best of seven runs on one shared x86-64 Linux machine. Each run processes a 512 × 512 RGBA image 32 times.
The unit is millions of pixels per second, including output allocation. Both Rust builds use Rust 1.97,
release mode, LTO and one code generation unit. Rattle uses `o3` and assumes AVX2.

| Image | Operation | Rattle | Rust | Rust + AVX2 |
|:--|:--|--:|--:|--:|
| Flat | encode | 113.1 | 468.8 | 472.8 |
| Ramp | encode | 124.9 | 145.8 | 132.7 |
| Noise | encode | 107.3 | 268.1 | 209.5 |
| Flat | decode | 1193.1 | 3668.0 | 3671.7 |
| Ramp | decode | 140.1 | 143.5 | 143.8 |
| Noise | decode | 183.5 | 171.1 | 160.3 |

Each decoder reads its own encoder's output. The encoded sizes agree on these inputs. The solid image takes
4,255 bytes, the grayscale ramp 262,166 bytes and the noise 1,309,753 bytes. Rattle trails Rust most on
solid-color images, even after batching copies in the decoder. The results describe these three inputs only.

```bash
bazel run //bench
(cd bench/rust && cargo run --release)
(cd bench/rust && RUSTFLAGS="-C target-feature=+avx2" cargo run --release)
```

## FAQ

**Does the decoder reject every unusual encoding?** It checks dimensions, counts, chunk boundaries and the end
marker. Like many readers it can decode redundant chunks, including two references to the same cache slot.

**Will two encoders write the same file?** They can choose different legal chunks for the same pixels.
A file read through this API and written again also gets the default sRGB flag.

**Can a small input consume a lot of memory?** Yes. Runs can expand substantially, and 400 million RGBA pixels
take 1.6 GB even before allocator overhead. Use `decode_header` and reject dimensions above your application's
limit before calling `decode_to_vec`.

## Security

This research implementation is unaudited. See [SECURITY.md](SECURITY.md) for private reporting and
[SOUNDNESS.md](SOUNDNESS.md) for assumptions and exclusions.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Include a test and a successful complete build with changes to the codec.

## License and credits

[GPL-3.0-only](LICENSE). Thanks to Dominic Szablewski for the QOI format and Ivan Smirnov for the Rust crate.
See [THIRD_PARTY.md](THIRD_PARTY.md) for sources and licenses.
