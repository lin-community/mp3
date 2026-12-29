# mp3

English | [简体中文](README.zh-CN.md)

Pure-[Lin](https://github.com/linlang-dev/lin) MPEG-1 Layer III (MP3) frame decoder, ID3v1/ID3v2.3/ID3v2.4 metadata parser, and Xing/Info/VBRI inspector. Zero FFI (`[pure]`), zero `unsafe` in any public API (private `core.simd` kernels isolated in `src/synth_simd.lin`), and all lookup tables live in `.rodata` `const Slice[...]`. Requires Lin `>=0.22.0-rc.1`.

## Features

- **ID3 metadata parsing (`ParseId3`)**: ID3v2.3 and ID3v2.4 (syncsafe validation, unsynchronisation, extended header skipping, ISO-8859-1 / UTF-16LE / UTF-16BE / UTF-8 text frames, `TIT2`/`TPE1`/`TALB`/`TYER`/`TDRC`, `APIC` cover byte extraction) with ID3v1/v1.1 fallback.
- **Stream inspection (`InspectMp3`)**: MPEG-1 Layer III frame sync with two-frame resync verification, Xing/Info and VBRI VBR header parsing, average bitrate and frame count reporting.
- **`@NoGC` frame decode core (`DecodeMp3`, `DecodeMp3WithLimits`)**: bit reservoir, scalefactors, Huffman decoding, requantization, M/S and Intensity joint stereo, alias reduction, hybrid 36-point / 3×12-point IMDCT, and 32-subband polyphase synthesis filterbank returning `audio.AudioBuffer` with finite samples strictly clamped to `[-1.0, 1.0]`.
- **Pre-allocation budgets (`Mp3Limits`)**: enforces `maxBytes`, `maxId3Bytes`, and `maxDecodedSamples` (including forged Xing/VBRI frame counts) before allocating output buffers.
- **Recent optimizations (`0.1.6`)**: Exploited exact `SYNTH_COS_MATRIX` PQMF symmetry (`64 -> 31` rows, 0.0 mathematical error) with 4-row register-blocked `F64x2.Fma` and single-pin `SynthGranuleSimd`; precomputed `.rodata` 18×18 `IMDCT36_COS` with 6-row register-blocked `F64x2.Fma` and single-pin `HybridImdctSimd`; vectorized `F64x2` M/S stereo, output clamping/sanitization, and `U8x16`/`F64x2` state zeroing; fast 32-bit peek bit-reader in `huffman.lin`.

## Install

```toml
[dependencies]
"lin-community/mp3" = "0.1.6"
```

Requires Lin `>=0.22.0-rc.1`. Dependency: `lin-community/audio >=0.1.3`.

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

Apple M6 (`arm64`, `Lin 0.22.0-rc.1 --opt speed`, 100% pure Lin `F64x2.Fma` / `U8x16` SIMD):

| Workload | v0.1.5 | v0.1.6 | Speedup | Realtime Factor (44.1 kHz) |
| :--- | ---: | ---: | :---: | :---: |
| `DecodeFrameMono` (1 frame, 1,152 samples) | `237.8 us` | **`53.0 us`** | **4.49×** | **493×** |
| `DecodeShortMp3` (8 mono frames, 9,216 samples) | `1063.1 us` | **`243.7 us`** | **4.36×** | **857×** (`30.5 us/frame`) |
| `DecodeStereoActive` (16 M/S frames, 36,864 samples) | `5651.9 us` | **`2217.2 us`** | **2.55×** | **188×** (`138.6 us/frame`) |
| `InspectMp3` (1,000 frames) | `30.1 us` | **`30.1 us`** | `1.00×` | `13.9 GB/s` |

*For reference on the same Apple M6, a `clang -O3` C implementation of the DSP core alone (`IMDCT36 + 32-band PQMF`, 8 mono frames without bitstream parsing or buffer allocation) runs at `113.4 us` (`14.2 us/frame`), putting pure-Lin `mp3 0.1.6` end-to-end decoding (`243.7 us` = `30.5 us/frame`, including ID3/sync/bitstream/Huffman/allocation) within `2.15×` of bare C `-O3` DSP.*

## Known Limitations

- Supports **MPEG-1 Layer III (CBR / Xing-VBRI)** only; MPEG-2 / MPEG-2.5 extensions, Layer I/II, MP3 encoding, and DRM are not supported.
- Huffman tables 1, 2, 3, 5, 6, and Count1 A/B use exact Kraft-complete ISO/IEC 11172-3 Table B.7 code lengths; large tables 7–31 use Kraft-complete balanced binary tries matching standard dimensions and `linbits` pending external ISO reference table conformance tests.
- The 512-tap synthesis filterbank window uses a Blackman-windowed sinc prototype matched to the 32-band PQMF geometry rather than the tabulated Annex B.3 constants.
- No CRC-16 frame integrity verification is enforced when the protection bit is cleared (the 2-byte CRC word is skipped).
- `TestConcurrentDecodeAndInspectRace` uses a capacity-4 `Channel[I64]` token gate to avoid a historical GC address-recycling false positive under `--race` on older Lin `0.20.2` builds without serializing the 4 workers.

## License

Apache-2.0
