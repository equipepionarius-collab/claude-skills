---
name: batch-reels-factory
description: "Produce short videos in batches with a repeatable chain: topics, scripts, voice, animation templates, automatic checks and human approval, with a real cost per video. Use when one reel takes hours and you want a steady weekly output."
---

# Batch reels factory

This skill produces. To choose a month of topics first, use a reels planner.

A batch made overnight is only useful if the videos are worth watching. Start with 3, not 30.

**Say from the start what is possible here.** With a code environment (Claude Code, or a session that runs commands): scripts, animations, editing and checks. In a plain conversation: topics, scripts, a shot list and a checklist; editing happens in the user's own tool. With a connected video tool such as Canva: the video can also be generated here, as short clips. First check the length, format and plan limits, say that generation uses them up, wait for approval, then make a single one before the batch. With neither a code environment nor a video tool, say so and do not promise a video. Voice always needs a recording or a service chosen by the user.

## Start: the interview

Ask one block per message and wait. If the user says "go", continue with assumptions written at the top.

**Block 1. The channel**
1. For whom, on which platform, with which goal?
2. Three videos that worked, with their figures. None yet? Three videos from other accounts you wish you had made.

**Block 2. The style**
3. Real voice, cloned voice or no voice? Face, mascot or text?
4. Colours, fonts, words to avoid?

**Block 3. The means**
5. Tools and subscriptions available, hours per week, who approves?

## 1. Find topics

Study up to 20 videos that did better than usual for their channel. The user gives links, text or screenshots: never describe a video that could not be opened. Note the opening, the length, the structure and the promise. Take the mechanism, never the text, image or sound.

## 2. Write

- An opening of 7 or 8 spoken words: that is what fits in 3 seconds at a normal pace (150 words a minute).
- The problem visible on screen in those 3 seconds, even without sound.
- Script length: seconds × 2.5 words. For 30 seconds, 75 words at most.
- One idea, one example, one action.
- The method's name comes after the problem.
- Each figure with its source.

## 3. Voice

Clone only your own voice, or one whose owner has agreed in writing. Compare it with a real recording and keep the better one. Transcribe the audio and compare it with the script, word by word.

## 4. Animate

Build 5 reusable templates before a long series: opening, comparison, steps, figure, ending. Each has text sizes, durations and safe margins. Animation follows the timing of the voice.

## 5. Check automatically, then by eye

Automatic: length, size, sound level, spelling, text outside the frame, blank screen, script and audio match.

With ffmpeg, replace `reel.mp4` with the file:

```bash
ffprobe -v error -show_entries stream=width,height,r_frame_rate:format=duration -of default=nw=1 reel.mp4
ffmpeg -hide_banner -nostats -i reel.mp4 -vf "blackdetect=d=0.3,freezedetect=d=3" -af "loudnorm=print_format=summary" -f null -
ffmpeg -i reel.mp4 -vf "fps=1,scale=180:-1,tile=5x6" -frames:v 1 sheet.jpg
```

The first line gives the size (1080 × 1920 for vertical) and the length. The second reports black screens, pictures frozen for more than 3 seconds and the sound level (`Input Integrated`: aim for about -14 LUFS, a common reference, not an official rule; at -40 the video seems silent). The third makes a sheet with one picture per second, to spot cut text. A frozen picture may be intended: check before correcting.

By eye: watch it once without sound and once on a phone. A person approves each video.

## 6. Calculate

Cost per video = (tools + usage + human time) ÷ videos really published. Time spent on rejected videos counts. Fictional example: €60 + €24 + 12 h at €50 = €684, or €85.50 for each of the 8 published videos. A comparison with a professional's rate is only fair with the same quality and the same service.

## Batch rhythm

3 videos, corrections, 5 videos, results after 7 days, then batches of 8 to 10. Stop a template after two videos clearly below the account's median, at the same age.

## Rules

- In the European Union, AI-made content that could pass for a real person, place or event must be disclosed since 2 August 2026 ([European Commission](https://digital-strategy.ec.europa.eu/fr/factpages/quick-facts-transparency-rules-ai-systems)). To be safe, disclose a cloned voice too. Check the current text and the platform's rules.
- No music, footage or character without rights.
- Nothing is published without approval.
