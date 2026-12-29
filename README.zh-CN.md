# mp3

[English](README.md) | 简体中文

纯 [Lin](https://github.com/linlang-dev/lin) 实现的 MPEG-1 Layer III（MP3）帧解码器、ID3v1/ID3v2.3/ID3v2.4 标签解析器与 Xing/Info/VBRI 信息检查器。零 `unsafe`、零 FFI，全部查表均使用 `.rodata` `const Slice[...]`。要求 Lin `>=0.22.0`。

## 功能特性

- **ID3 标签解析（`ParseId3`）**：支持 ID3v2.3 / ID3v2.4（同步安全整数严格校验、非同步化解码、扩展头跳过、ISO-8859-1 / UTF-16LE / UTF-16BE / UTF-8 文本解码、`TIT2`/`TPE1`/`TALB`/`TYER`/`TDRC` 元数据及 `APIC` 封面字节提取），并支持 ID3v1/v1.1 兜底。
- **码流信息检查（`InspectMp3`）**：支持 MPEG-1 Layer III 帧同步与双帧校验重同步、Xing/Info 与 VBRI 头解析、平均码率与帧数统计。
- **`@NoGC` 帧解码核心（`DecodeMp3`、`DecodeMp3WithLimits`）**：包含位蓄水池、比例因子、Huffman 解码、反量化、M/S 与强度联合立体声、抗混叠蝶形运算、36 点 / 3×12 点混合 IMDCT 与 32 子带多相合成滤波器组，输出样本严格有限且钳制在 `[-1.0, 1.0]` 的 `audio.AudioBuffer`。
- **分配前硬预算（`Mp3Limits`）**：在分配输出缓冲前强制校验 `maxBytes`、`maxId3Bytes` 与 `maxDecodedSamples`（含伪造 Xing/VBRI 帧数防御）。
- **近期优化（`0.1.3`–`0.1.4`）**：SIMD 加速多相合成滤波器组（`src/synth_simd.lin`）、`DecoderState` 缓冲 `WithCapacity` 预分配、清零 `WARN005`，以及利用 `IMDCT36` 对称性并用定长指针消除内层循环取模。

## 安装

```toml
[dependencies]
"lin-community/mp3" = "0.1.4"
```

要求 Lin `>=0.22.0`。依赖：`lin-community/audio >=0.1.3`。

## 快速开始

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

## 性能基线（Performance Baselines）

历史基线测于 `lin 0.20.2`（`aarch64-macos`），命令：`lin bench . --samples 5 --time 200ms`（早于 `0.1.3` SIMD 多相合成滤波与 `0.1.4` `DecoderState` 预分配 / `IMDCT36` 对称性优化）：

| 基准项 | 中位数 | 波动 | 均值 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchSyncFrames1k` | `146.5 us` | `17.4%` | `152.9 us` | `2.65 GB/s` | `0 B` | `0` |
| `BenchParseId3v2` | `47.9 us` | `5.7%` | `46.8 us` | `2.3 MB/s` | `1.1 KB` | `35` |
| `BenchDecodeFrameMono` | `22.5 ms` | `7.1%` | `22.2 ms` | `0.0 MB/s` | `252.9 KB` | `186` |
| `BenchDecodeShortMp3` | `176.3 ms` | `6.2%` | `173.1 ms` | `0.0 MB/s` | `476.9 KB` | `189` |

说明：`BenchDecodeShortMp3` 解码 8 个单声道帧呈线性缩放（`8 × 22.5 ms ≈ 180 ms`）。上述 `lin 0.20.2` 历史基线早于 `0.1.3` 引入的 SIMD 合成滤波器以及 `0.1.4` 的 `IMDCT36` / 缓冲预分配优化。

## 已知限制（Known Limitations）

- 仅支持 **MPEG-1 Layer III（CBR / Xing-VBRI）**；不含 MP3 编码器、MPEG-2 / MPEG-2.5 扩展、Layer I/II 与 DRM。
- Huffman 表 1、2、3、5、6 及 Count1 A/B 使用精确满足 Kraft 等式的 ISO/IEC 11172-3 Table B.7 码长；大表 7–31 目前使用维度与 `linbits` 一致、满足 Kraft 完备性的平衡二叉 Trie，后续可替换为外部 ISO 参考向量一致性验证表。
- 512 抽头合成滤波器组窗口采用匹配 32 子带 PQMF 几何结构的 Blackman 窗 sinc 原型，而非 ISO 附录 B.3 数值表。
- 帧头置位 CRC 保护标志时会跳过 2 字节 CRC 字段，但暂不强制校验 CRC-16。
- `TestConcurrentDecodeAndInspectRace` 使用容量为 4 的 `Channel[I64]` 令牌闸门规避旧版 Lin `0.20.2` 下 `--race` 对 GC 回收地址的历史误报，4 个协程保持真实并发执行。

## 许可证

Apache-2.0
