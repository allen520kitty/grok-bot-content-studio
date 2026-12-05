---
name: voicestudio-draft-tts
description: >-
  Use when you need a Chinese draft voiceover for a script or a video
  (a listen-through, lip-sync timing, or pacing): generate a wav offline
  with a local VoiceStudio (OmniVoice) install, free and with no daily cap.
  Final voiceover still goes through a separate approved method, or a person listens and confirms.
---
# Local draft voiceover (VoiceStudio / OmniVoice)

Free, offline, and with no daily cap. Good for drafts and previews. Do not treat the output as the final track.

## Requirements
- VoiceStudio is already installed on the machine (CPU build, OmniVoice model, Apache-2.0).
- If the install folder is missing, stop and tell the user. Do not reinstall on your own.
- No sign-in, no credentials, and it works offline.

## Steps
1. Clean the text to be read: drop dashes, emoji, and parenthetical asides. For characters that are often misread, swap in a stabler wording in the sentence, or mark them so a person can listen for them.
2. First try one sentence (under 10 seconds) to confirm the voice and pace, then run the full script. Split a long script by paragraph, one file per paragraph, so a single fix does not redo everything.
3. From the VoiceStudio trial folder, call the project's Chinese generator:
   - default voice: `python gen_zh.py <output.wav> --text "the Chinese to read"`
   - designed voice (only these tag combinations: male/female; child/teen/young/middle-aged/older; very low to very high pitch; whisper; a dialect tag such as Sichuan or Northeastern):
     `python gen_zh.py <output.wav> --text "the Chinese to read" --instruct "female, young, mid pitch"`
   - The same `--seed` (default 42) with the same text keeps the voice stable. Change the seed if you want a different feel.
   - Do not use the upstream float16 helper on a CPU-only machine; it is slow or fails there.
4. Speed to expect on CPU: about 2 to 2.6 seconds of compute per 1 second of audio, so a one-minute script takes about 2.5 minutes. The run will usually fill the CPU and use about 3 GB of memory. Put a long job in the background.
5. Check with `ffprobe` that the duration is not zero. If the user needs to listen, convert to mp3 (`ffmpeg -i x.wav -b:a 96k x.mp3`) and send that.
6. Save output in the task's own folder, following the bot-handoff standard. Do not write into the VoiceStudio install folder.

## Rules
- Design voices with text tags only. Do not upload or clone a real person's voice unless that person provided the sample and agreed.
- Known issue: a few characters may be misread or given the wrong tone (examples seen in transcripts include mixed-up near-homophones). Automatic transcripts will not catch tone errors. Remind the user to listen.
- At most two tries per step. If it still fails, stop and report.
- Final track: after the user approves the draft, use a separate approved voiceover method (in this studio, a free text-to-speech service, about 20 requests a day) or a human recording.
