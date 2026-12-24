# AudioEditDesk

Trim a voice memo, soften a loud ending or turn a video soundtrack into an MP3. [Open AudioEditDesk](https://audioeditdesk.com/) to edit one file for free in your browser. Your recording stays on your device. No account or installation is required.

[All tools](https://audioeditdesk.com/tools/) · [Help](https://audioeditdesk.com/help/) · [Report a bug or suggest a feature](https://github.com/muujaa1000-jack/AudioEditDesk/issues/new)

## Try an edit

1. Open the [audio cutter](https://audioeditdesk.com/tools/audio-cutter/) and choose a recording.
2. Set the start and end, then open [Fade Audio](https://audioeditdesk.com/tools/fade-audio/) in the same tab. Your selection follows you.
3. Listen to the ending, adjust the fade and export MP3 or WAV. Download the result before refreshing or closing the tab. Your original file stays unchanged.

## Find the right tool

| What you want to do | Where to start |
| --- | --- |
| Give a voice or drum loop a rougher sound | [Audio Distorter](https://audioeditdesk.com/tools/audio-distorter/) · [Distorsionar audio en español](https://audioeditdesk.com/es/tools/audio-distorter/) |
| Make a clip sound muffled or add space | [Low Pass Filter](https://audioeditdesk.com/tools/low-pass-filter/) · [Add Reverb](https://audioeditdesk.com/tools/add-reverb/) |
| Adjust loudness or bring out the bass | [Audio Normalizer](https://audioeditdesk.com/tools/audio-normalizer/) · [Bass Booster](https://audioeditdesk.com/tools/bass-booster/) |
| Convert a recording or save a video soundtrack | [Audio Converter](https://audioeditdesk.com/tools/audio-converter/) · [MP4 audio extraction](https://audioeditdesk.com/tools/extract-audio-from-video/) · [MOV to MP3](https://audioeditdesk.com/tools/mov-to-mp3/) |
| Repeat a passage or play it backwards | [Loop Audio](https://audioeditdesk.com/tools/loop-audio/) · [Audio Reverser](https://audioeditdesk.com/tools/audio-reverser/) |
| Compare perceived delay on wired and Bluetooth headphones | [Audio Latency Test](https://audioeditdesk.com/tools/audio-latency-test/) · Includes response time and device timing. No microphone needed. |

## What changes when you turn up the drive?

Play the four-second drum clips under “Hear light and strong distortion on a drum loop” on the English Audio Distorter page linked above. Start at a low listening volume. Listen to the first instant of each snare hit, then to the sound between hits.

| Drum clip | Drive | Output | Peak-to-RMS ratio |
| --- | ---: | ---: | ---: |
| Original | Off | — | 19.0 dB |
| Light | 2 | −3 dB | 13.4 dB |
| Strong | 6 | −7 dB | 8.8 dB |

These measurements use the largest absolute sample and the RMS of the entire mono WAV. The smaller gap tells you that the peaks stand out less relative to the rest of this loop. Lowering the output alone scales the peak and RMS together, so it cannot undo that change.

[Reproduce the measurements with Python](blog/2026-12-24-drum-crest-factor.md) and see why matching the original and strong clips by peak leaves a 10.19 dB difference in RMS level.

### 日本語で試す方法

[音声にディストーションをかける](https://audioeditdesk.com/ja/tools/audio-distorter/) の「音の違いを聞く」には、8秒のメロディーが用意されています。元の音声をダウンロードして開き、再生音量を下げてから試してみてください。

1. 出力を −6 dB に固定し、ドライブを 2 から 6 に変えます。強い音の立ち上がりに注目します。
2. ドライブは 6 のまま、元の音声と同じくらいの音量に聞こえるよう出力を調整します。
3. 「元の音声」と「効果を試聴」を切り替えます。音量をそろえても、どの音にざらつきが残るでしょうか。

## Formats and local processing

The editor reads your selected file into browser memory and runs the audio processing on your device. The browser downloads the processing engine when needed. Your audio is never uploaded for editing or conversion. See the [privacy policy](https://audioeditdesk.com/privacy/) for details about website analytics.

- **Audio input** — MP3, 16-bit or 24-bit PCM WAV, M4A with AAC-LC, and OGG with Vorbis or Opus.
- **Editor output** — MP3 or 16-bit PCM WAV.
- **General editing** — Up to 500 MB on desktop or 100 MB on mobile. A long compressed file may need much more memory once decoded. For large recordings, start with a short section.
- **Vocal separation** — [Instrumental Maker](https://audioeditdesk.com/tools/instrumental-maker/) and [Acapella Extractor](https://audioeditdesk.com/tools/acapella-extractor/) accept MP3 or PCM WAV up to 10 minutes and 100 MB. Both tracks are available as WAV downloads.

[English](https://audioeditdesk.com/) · [Español](https://audioeditdesk.com/es/) · [Português do Brasil](https://audioeditdesk.com/pt-br/) · [日本語](https://audioeditdesk.com/ja/) · [한국어](https://audioeditdesk.com/ko/)

## Feedback and support

This is the official guide and feedback repository for AudioEditDesk. [Search existing issues](https://github.com/muujaa1000-jack/AudioEditDesk/issues) or [open an issue](https://github.com/muujaa1000-jack/AudioEditDesk/issues/new) in any of the five languages above.

For a bug report, include the tool, device, browser version, input format, approximate duration and the steps that led to the problem. Tell us what you expected and what happened. For a feature request, describe the sound or result you want.

**Issues are public.** Leave out private recordings, filenames, personal details and account information. For private questions or security reports, email [support@audioeditdesk.com](mailto:support@audioeditdesk.com).

[About & contact](https://audioeditdesk.com/about/) · [Terms](https://audioeditdesk.com/terms/)

© 2026 AudioEditDesk. All rights reserved.
