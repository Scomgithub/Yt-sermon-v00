---
name: make-video
description: >-
  Use when cutting a sermon video into a clip: download, transcribe, cut and
  join audio, fades, denoise, loudness, and on-screen caption text rules. No
  cover, poster or layout design.
---
# make-video

This skill covers only the video, the audio and the caption text. It does not cover the cover, the poster, colors, fonts or the layout.

Tools: ffmpeg, yt-dlp, faster-whisper, DeepFilterNet. The scripts are in `pipeline/` of the Yt-sermon-v00 repo.

## 1. Download
1. Download only the requested time range: `pipeline/download_section.sh --measure-1080 <url> <start> <end> work/source.mp4`.
2. Use the stream with the highest real bitrate. Do not trust the yt-dlp bitrate label. Measure each 1080p stream with ffprobe on a short probe.
   - Example: format 399 (AV1) was about 2 Mbps. Format 137 (H.264) was 6.75 Mbps.
   - HLS formats 614 and 270 are copies of 248 and 137.
3. Record the offset. Time 0 in the file is `<start>` in the source video.

## 2. Transcribe
1. Transcribe with word timestamps, language `id`: `pipeline/transcribe.py work/source.mp4 -o work/words.json --lang id --model medium`.
2. Keep English words as spoken.
3. For the final clip, transcribe the cut again with `--model large-v3` to get better words and word times.
4. Compare the word times with the waveform. If the times drift, transcribe that part again.

## 3. Beats and script
1. Break the transcript into natural beats. Send the beats uncut. The owner picks the beat.
2. Social clips are about 60 to 120 seconds. Split a longer beat at a sentence end. Do not cut in the middle of a sentence.
3. Write the clip script from the chosen beat. After each edit, send the full script, not a list of changes.
4. Get approval of the script before you cut.
5. If the clip opens with a hook line, use a punchline that answers the question viewers ask themselves.

## 4. Cut and join
1. Write the spans in output order: `[{"label": "HOOK", "start": 496.30, "end": 503.10}, ...]` (source seconds).
2. Run `pipeline/cut_spans.py spans.in.json --source work/source.mp4 --out work/footage.mp4`.
3. Rules for each cut:
   - Move each cut to the quietest 10 ms point within ±0.12 s (`--snap 0.12`), so the cut is in a pause and not on a consonant. Use `"snap": false` to keep the exact point.
   - Join spans with a 0.02 s triangular audio crossfade (`--xfade 0.02`). Each span gets 0.02 s extra at its end, so the crossfade does not remove speech.
   - Video joins are hard cuts.
   - Give the last span a 0.04 s fade-out (`"fade_out"`). Increase it to 0.06 s if the tail clicks.
4. Listen to every join. Transcribe `footage.mp4` again and check the first and last word of each span.
5. The last spoken word must be heard in full. Do not let a fade or a cut take any part of it.

## 5. Clean the voice
1. Run DeepFilterNet3 before the loudness step: `pipeline/denoise.sh work/footage.mp4 work/footage_dfn.mp4`.

## 6. Loudness and soundtrack
1. Run `pipeline/loudness.py work/footage_dfn.mp4 work/footage_dfn_lufs.mp4`.
2. Speech: −25.9 LUFS. The default method moves the 90th percentile of short-term loudness to −25.9. Use one static gain and no compression.
3. Optional soundtrack bed: `--bed music.mp3 --bed-lufs -41`. The range is −38 to −44 LUFS.
   - Always fade the bed in (1 s) and out (2 s).
   - Loop or trim the bed to the clip length. Mix it under the speech.
4. True peak stays below −1 dBTP. Add a limiter only when the peak goes over.
5. Measure after the step and report: short-term p90, integrated LUFS and true peak.

## 7. Caption text rules
1. Captions come from the transcript, word by word, timed to the audio.
2. Fix the punctuation: periods at sentence ends, commas and question marks. Fix the casing.
3. Capitalize Allah, Tuhan, Yesus, Kristus and Roh Kudus. Capitalize Maha when it refers to God.
4. The first caption word must match the first spoken word. Check the sync at the start and at each join.
5. Correct whisper errors against what the speaker says. Do not change what the speaker says.
6. Scripture:
   - Keep the speaker's lead-in line (for example "Mari kita membaca...").
   - The verse wording must match Alkitab TB exactly. Check the published text.
   - Put the verse text in quotes.
   - Use one passage reference for the full reading.

## 8. Render and check
1. Render 1080x1920, H.264, CRF 18, AAC 192k, 48 kHz.
2. Check the duration, the loudness, the last word and the caption sync before you deliver.
3. Save the file with the clip's name stem and send the file path and duration.
4. Never post the clip to social media unless the owner asks.
