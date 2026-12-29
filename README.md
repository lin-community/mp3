# mp3

English | [简体中文](README.zh-CN.md)

Pure-[Lin](https://github.com/linlang-dev/lin) MPEG-1 Layer III (MP3) frame decoder, ID3v1/ID3v2.3/ID3v2.4 metadata parser, and Xing/Info/VBRI inspector. Zero `unsafe`, zero FFI, and all lookup tables live in `.rodata` `const Slice[...]`. Requires Lin `>=0.22.0`.

## Features

- **ID3 metadata parsing (`ParseId3`)**: ID3v2.3 and ID3v2.4 (syncsafe validation, unsynchronisation, extended header skipping, ISO-8859-1 / UTF-16LE / UTF-16BE / UTF-8 text frames, `TIT2`/`TPE1`/`TALB`/`TYER`/`TDRC`, `APIC` cover byte extraction) with ID3v1/v1.1 fallback.
- **Stream inspection (`InspectMp3`)**: MPEG-1 Layer III frame sync with two-frame resync verification, Xing/Info and VBRI VBR header parsing, average bitrate and frame count reporting.
- **`@NoGC` frame decode core (`DecodeMp3`, `DecodeMp3WithLimits`)**: bit reservoir, scalefactors, Huffman decoding, requantization, M/S and Intensity joint stereo, alias reduction, hybrid 36-point / 3×12-point IMDCT, and 32-subband polyphase synthesis filterbank returning `audio.AudioBuffer` with finite samples strictly clamped to `[-1.0, 1.0]`.
- **Pre-allocation budgets (`Mp3Limits`)**: enforces `maxBytes`, `maxId3Bytes`, and `maxDecodedSamples` (including forged Xing/VBRI frame counts) before allocating output buffers.
- **Recent optimizations (`0.1.3`–`0.1.4`)**: SIMD-accelerated polyphase synthesis filterbank (`src/synth_simd.lin`), pre-sized `DecoderState` buffers with `WithCapacity`, `WARN005` cleanup, and `IMDCT36` symmetry optimization eliminating inner-loop modulo with fixed pointers.

## Install

```toml
[dependencies]
"lin-community/mp3" = "0.1.4"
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

Historical baseline measured on `lin 0.20.2` (`aarch64-macos`), `lin bench . --samples 5 --time 200ms` (prior to the `0.1.3` SIMD polyphase synthesis filter and `0.1.4` `DecoderState` buffer pre-sizing / `IMDCT36` symmetry optimizations):

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchSyncFrames1k` | `146.5 us` | `17.4%` | `152.9 us` | `2.65 GB/s` | `0 B` | `0` |
| `BenchParseId3v2` | `47.9 us` | `5.7%` | `46.8 us` | `2.3 MB/s` | `1.1 KB` | `35` |
| `BenchDecodeFrameMono` | `22.5 ms` | `7.1%` | `22.2 ms` | `0.0 MB/s` | `252.9 KB` | `186` |
| `BenchDecodeShortMp3` | `176.3 ms` | `6.2%` | `173.1 ms` | `0.0 MB/s` | `476.9 KB` | `189` |

Notes: `BenchDecodeShortMp3` decodes 8 mono frames linearly (`8 × 22.5 ms ≈ 180 ms`). The `lin 0.20.2` historical baseline predated the SIMD synthesis filter added in `0.1.3` and the `IMDCT36` / buffer pre-sizing optimizations in `0.1.4`.

## Known Limitations

- Supports **MPEG-1 Layer III (CBR / Xing-VBRI)** only; MPEG-2 / MPEG-2.5 extensions, Layer I/II, MP3 encoding, and DRM are not supported.
- Huffman tables 1, 2, 3, 5, 6, and Count1 A/B use exact Kraft-complete ISO/IEC 11172-3 Table B.7 code lengths; large tables 7–31 use Kraft-complete balanced binary tries matching standard dimensions and `linbits` pending external ISO reference table conformance tests.
- The 512-tap synthesis filterbank window uses a Blackman-windowed sinc prototype matched to the 32-band PQMF geometry rather than the tabulated Annex B.3 constants.
- No CRC-16 frame integrity verification is enforced when the protection bit is cleared (the 2-byte CRC word is skipped).
- `TestConcurrentDecodeAndInspectRace` uses a capacity-4 `Channel[I64]` token gate to avoid a historical GC address-recycling false positive under `--race` on older Lin `0.20.2` builds without serializing the 4 workers.

## License

Apache-2.0
