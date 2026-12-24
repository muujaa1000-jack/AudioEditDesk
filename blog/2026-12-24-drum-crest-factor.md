# Why did the peak drop 8.52 dB when we turned up the drive?

*AudioEditDesk engineering notes · 24 December 2026*

On our four-second drum loop, the heavier of our two distortion examples gave us the **lowest peak**. Yet when we measured the whole loop, its average power went up. If you were trying to match the three clips by eye, which meter would you trust?

Try listening before you look at the numbers. Play the three drum examples on our [Audio Distorter page](https://audioeditdesk.com/tools/audio-distorter/) at a low volume. On the first pass, follow the crack at the start of a snare hit. On the second pass, listen to the tail of the hit just before the next one. Which version leaves the most space between the two?

## One loop, two controls

We measured all 176,400 samples in each mono WAV. The three file names in the table link to the exact inputs for the Python example below.

| WAV | Drive | Output | Sample peak (dBFS) | RMS (dBFS) | Crest factor (dB) |
| --- | ---: | ---: | ---: | ---: | ---: |
| [drums-original.wav](https://audioeditdesk.com/examples/drums-original.wav) | Off | — | −4.50 | −23.47 | 18.97 |
| [drums-light.wav](https://audioeditdesk.com/examples/drums-light.wav) | 2 | −3 dB | −9.17 | −22.60 | 13.43 |
| [drums-strong.wav](https://audioeditdesk.com/examples/drums-strong.wav) | 6 | −7 dB | −13.02 | −21.80 | 8.78 |

The strong clip has a peak 8.52 dB below the original and an RMS level 1.67 dB above it. **Both drive and output changed.** The peak difference alone tells us very little about the effect of drive.

The useful clue is the gap between the two meters. Subtract RMS in dBFS from sample peak in dBFS to get the crest factor in dB. For the strong clip the calculation is −13.02 − (−21.80) = 8.78 dB. That puts the biggest hit much closer to the rest of the loop.

Imagine lowering the original by 8.52 dB with a clean gain control. Its peak would land at −13.02 dBFS, exactly where the strong clip peaks. Its RMS would land at **−31.99 dBFS**, a full 10.19 dB below the strong clip. Matching peaks would give you two very different starting points for a listening test.

## Run the measurement with Python 3

Save the three linked WAVs in one folder. From that folder, run the following code. It reads 16-bit mono PCM and uses 32,768 as the full-scale reference for both meters.

```python
import math
import struct
import wave


def measure(filename):
    with wave.open(filename, "rb") as wav:
        if (wav.getnchannels(), wav.getsampwidth()) != (1, 2):
            raise ValueError("Use a mono 16-bit PCM WAV")
        data = wav.readframes(wav.getnframes())

    samples = [v for (v,) in struct.iter_unpack("<h", data)]
    peak = max(map(abs, samples), default=0)
    if not peak:
        raise ValueError("Empty or silent audio has no crest factor")
    rms = math.sqrt(sum(x * x for x in samples) / len(samples))
    return (20 * math.log10(peak / 32768),
            20 * math.log10(rms / 32768),
            20 * math.log10(peak / rms))


for version in ("original", "light", "strong"):
    peak, rms, crest = measure(f"drums-{version}.wav")
    print(f"{version:8} {peak:7.2f} {rms:7.2f} {crest:7.2f}")
```

A meter calibrated to read 0 dBFS RMS for a full-scale sine wave will show an RMS value about 3 dB higher. The script computes sample peaks and unweighted RMS. It does not estimate intersample peaks or perceived loudness in LUFS. Keep the time range identical, too. Including extra silence will lower the RMS and inflate the crest factor.

## Try changing one thing at a time

Keep the output fixed and compare drive 2 with drive 6 on the same passage. Then hold drive at 6 and adjust only the output until the two versions sound similarly loud. Listen again for the snare tail. A clean change in gain scales peak and RMS together, so the crest factor should stay nearly constant as long as you avoid clipping and very low levels.

### 日本語で試す場合

[日本語版の「音の違いを聞く」](https://audioeditdesk.com/ja/tools/audio-distorter/)では、8秒のメロディーを使います。元の音声をダウンロードして開き、出力を −6 dB に固定したままドライブを 2 から 6 に変えてみてください。次にドライブを 6 のままにして、元の音声と同じくらいの音量に聞こえるように出力を調整します。音の立ち上がりと、音が消える直前の余韻にどんな違いが残るでしょうか。上の表は英語版のドラムで測った値です。
