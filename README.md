# mp3

English | [简体中文](README.zh-CN.md)

Pure-[Lin](https://github.com/linlang-dev/lin) MPEG-1 Layer III (MP3) frame decoder, ID3v1/ID3v2.3/ID3v2.4 metadata parser, and Xing/Info/VBRI inspector. Zero FFI (`[pure]`), zero `unsafe` in any public API (private `core.simd` kernels isolated in `src/synth_simd*.lin`), and all lookup tables live in `.rodata` `const Slice[...]`. Requires Lin `>=0.22.0`.

## Features

- **ID3 metadata parsing (`ParseId3`)**: ID3v2.3 and ID3v2.4 (syncsafe validation, unsynchronisation, extended header skipping, ISO-8859-1 / UTF-16LE / UTF-16BE / UTF-8 text frames, `TIT2`/`TPE1`/`TALB`/`TYER`/`TDRC`, `APIC` cover byte extraction) with ID3v1/v1.1 fallback.
- **Stream inspection (`InspectMp3`)**: MPEG-1 Layer III frame sync with two-frame resync verification, Xing/Info and VBRI VBR header parsing, average bitrate and frame count reporting.
- **`@NoGC` frame decode core (`DecodeMp3`, `DecodeMp3WithLimits`)**: bit reservoir, scalefactors, Huffman decoding, requantization, M/S and Intensity joint stereo, alias reduction, hybrid 36-point / 3×12-point IMDCT, and 32-subband polyphase synthesis filterbank returning `audio.AudioBuffer` with finite samples strictly clamped to `[-1.0, 1.0]`.
- **Pre-allocation budgets (`Mp3Limits`)**: enforces `maxBytes`, `maxId3Bytes`, and `maxDecodedSamples` (including forged Xing/VBRI frame counts) before allocating output buffers.
- **Recent optimizations (`0.1.6`)**: Exploited exact `SYNTH_COS_MATRIX` PQMF symmetry (`64 -> 31` rows, 0.0 mathematical error) with 4-row register-blocked `F64x2.Fma` and single-pin `SynthGranuleSimd`; precomputed `.rodata` 18×18 `IMDCT36_COS` with 6-row register-blocked `F64x2.Fma` and single-pin `HybridImdctSimd`; vectorized `F64x2` M/S stereo, output clamping/sanitization, and `U8x16`/`F64x2` state zeroing; fast 32-bit peek bit-reader in `huffman.lin`.

## Install

```toml
[dependencies]
"lin-community/mp3" = "0.1.8"
```

Requires Lin `>=0.22.0`. Dependency: `lin-community/audio >=0.1.3`.

## Quick Start

```lin
import mp3

fun Run(rawBytes: Slice[U8]) {
	let limits = mp3.Mp3Limits.Default()
	match mp3.ParseId3(rawBytes, limits) {
		.Ok(tag) => Println(tag.title + " - " + tag.artist)
		.Err(e) => Println(e.ToString())
	}
	match mp3.InspectMp3(rawBytes) {
		.Ok(info) => Println(info.sampleRate.ToString() + " Hz, frames=" + info.frameCount.ToString())
		.Err(e) => Println(e.ToString())
	}
	match mp3.DecodeMp3WithLimits(rawBytes, limits) {
		.Ok(buf) => Println("decoded frames: " + buf.FrameCount().ToString())
		.Err(e) => Println(e.ToString())
	}
}
```

## Performance Baselines

Apple Silicon (`aarch64-macos`, `Lin 0.22.0 --opt speed`, `lin bench --opt speed --time 100ms --samples 3 .`, `v0.1.8`):

| Workload | Median | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchSyncFrames1k` | `32.2 us` | `12.07 GB/s` | `0 B` | `0` |
| `BenchParseId3v2` | `3.5 us` | `32.5 MB/s` | `778 B` | `20` |
| `BenchDecodeFrameMono` | `54.8 us` | `7.3 MB/s` | `81.1 KB` | `42` |
| `BenchDecodeShortMp3` | `285.4 us` | `11.1 MB/s` | `144.0 KB` | `42` |

## Known Limitations

- Supports **MPEG-1 Layer III (CBR / Xing-VBRI)** only; MPEG-2 / MPEG-2.5 extensions, Layer I/II, MP3 encoding, and DRM are not supported.
- Huffman tables 1, 2, 3, 5, 6, and Count1 A/B use exact Kraft-complete ISO/IEC 11172-3 Table B.7 code lengths; large tables 7–31 use Kraft-complete balanced binary tries matching standard dimensions and `linbits` pending external ISO reference table conformance tests.
- The 512-tap synthesis filterbank window uses a Blackman-windowed sinc prototype matched to the 32-band PQMF geometry rather than the tabulated Annex B.3 constants.
- No CRC-16 frame integrity verification is enforced when the protection bit is cleared (the 2-byte CRC word is skipped).
- `TestConcurrentDecodeAndInspectRace` uses a capacity-4 `Channel[I64]` token gate to avoid a historical GC address-recycling false positive under `--race` on older Lin `0.20.2` builds without serializing the 4 workers.

## License

Apache-2.0
