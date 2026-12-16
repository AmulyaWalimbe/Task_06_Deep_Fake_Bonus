# Task 06 Deep Fake - Bonus Challenges

**Synthetic-media disclosure:** This repository contains tests and measurements on AI-generated media (audio from ElevenLabs; video from D-ID driven by LOVO audio). The synthetic files themselves are in my main project, not here: https://github.com/AmulyaWalimbe/Task_06_Deep_Fake . Any synthetic file stored in this repository would have "AI_GENERATED" in its filename. My raw voice recording is not published, for privacy.

**Author:** Amulya Walimbe

## Bonus challenges

| Bonus challenge | Status |
|---|---|
| Embed and verify content credentials (C2PA) | Done: tested whether credentials survive re-encoding (Bonus 1) |
| Compare a synthesized voice to your own | Done (Bonus 2) |
| Try a local open-source pipeline | Not attempted |
| Try to defeat detection | Not attempted |

---
# Bonus 1: My Own Voice vs. a Synthesized Voice

## Question
I read my script aloud and compared it with the ElevenLabs version of the same script. What is preserved, what is lost, and what is added?

## Setup
- Script: 299 words (counted in PowerShell).
- My recording: read aloud from the script and recorded on my phone.
- AI recording: artifact1_coach_narrative_AI_VOICE_elevenlabs.mp3

## Measurements

| Measure | Me | AI (ElevenLabs) |
|---|---|---|
| Length | 2:18.8 | 1:53.9 |
| Words per minute | about 129 | about 157 |
| Pauses of 0.3 s or longer | 54 | 29 |
| Pauses of 0.7 s or longer | 14 | 9 |
| Longest pause | 1.28 s | 1.04 s |
| Share of recording that is pause | about 23% | about 16% |
| Background noise between words | audible room noise | near-digital silence |

Method: words per minute is the 299-word count divided by the recording length. The pause and noise numbers came from a Python script (librosa) that I ran with help from an AI assistant, using the same relative loudness threshold on both files. They are approximate, because my room noise affects where a pause is detected. I tried to compare pitch variation, but the tool could not reliably track the AI voice, so I left it out.

## My listening notes

**AI voice:**
- Pauses fall at the end of sentences. No audible breaths.
- No stumbles, restarts, or filler words.
- It stressed some words, but I did not note which ones.
- One steady pace the whole way through, with no speed changes I could hear.
- Feel: it has no real emotion, but a few sentences carry a bit of feeling. It reads like narration of a story in a set tone, which is engaging.

**My voice:**
- Pauses and audible breaths throughout.
- One stumble on a couple of words, followed by a pause of about half a second to a second. No "um"s.
- I stressed the words in quotation marks.
- My pace changes through the recording.
- I reacted to the storyline in the script, then shifted into making the argument and recommendation.

## What is preserved, lost, and added

**Preserved:** the words, the structure, and the argument. The AI voice follows the script and delivers the full recommendation clearly.

**Lost:** my breaths, my stumble and recovery, my changing pace, and my reaction to the content. The AI voice had pauses, but they sat at sentence ends, while mine came with breaths and hesitation.

**Added:** a steady pace about 20% faster than mine, no mistakes, a consistent tone, and background silence that was cleaner than the background of my own recording.

## Takeaway
The synthetic voice followed the script and was easy to listen to, but its steadiness is what separates it from a person. It never rushed, hesitated, or reacted to the content. Its clean silence between words is also something my own recording did not have.

## Limitations
One speaker, one script, one AI voice. The AI voice is a different voice from mine and the two were recorded differently (a phone recording versus ElevenLabs output), so some differences come from the speaker and the setup, not only from the AI. The pause and noise numbers depend on a loudness threshold. My listening notes are my own judgment, not a controlled test.

---

# Bonus 2: Do Content Credentials (C2PA) Survive Re-encoding?

## Question
Both of my AI-generated files came with a hidden C2PA content credential (a metadata label saying the file was made by AI). Does that label survive a routine re-encode (compression)?

## What I did
1. Uploaded both original files to verify.contentauthenticity.org to confirm the credentials exist.
2. Installed ffmpeg (`winget install ffmpeg`, Gyan.FFmpeg 9.1) and re-encoded both files:
   ```
   ffmpeg -i artifact2_coach_narrative_AI_VIDEO_did_lovo.mp4 -c:v libx264 -crf 28 -c:a aac reencoded.mp4
   ffmpeg -i artifact1_coach_narrative_AI_VOICE_elevenlabs.mp3 -b:a 64k reencoded.mp3
   ```
3. Uploaded the re-encoded files to the same site. Every one returned a generic "Something went wrong" error, so I could not tell why.
4. Checked the files directly by searching them for the C2PA marker in PowerShell:
   ```
   Select-String -Path <filename> -Pattern "c2pa" -Encoding ascii | Select-Object -First 1
   ```
   A printed match means a C2PA manifest is present; no output means none.

## Results

| File | Verify website | Direct search for "c2pa" |
|---|---|---|
| Original mp3 | Credential read. Issued by Eleven Labs Inc. "Legacy trust". | Found |
| Original mp4 | Credential read, but "Unrecognized" issuer ("D-ID Signer (TEST)"). | Found (includes `trainedAlgorithmicMedia`) |
| Re-encoded mp3 | "Something went wrong" | Not found |
| Re-encoded mp4 | "Something went wrong" | Not found |

Re-encoded files played normally. The video shrank from about 10.5 MB to 6.5 MB and the audio from about 1.8 MB to 0.9 MB.

## Findings
1. One ordinary re-encode removed the AI label from both files. No deliberate attack was needed.
2. The visible D-ID watermark survived (it is in the pixels); the hidden credential did not (it is metadata).
3. A credential is not the same as a trusted credential. ElevenLabs showed "Legacy trust"; D-ID's was "Unrecognized", with a warning that the file "may not come from where it claims to".
4. The verifier gave a vague error instead of "no credentials found", so I needed a second method to confirm.

## Limitations
- The search checks for the C2PA marker only; it is not a full validator.
- I tested re-encoding only, not screen recording or social-platform upload.
- I could not confirm why the website errored.

## Screenshots (screenshots/ folder)
c2pa_01_original_mp3.png, c2pa_02_original_mp4.png, c2pa_search_01_mp3_original_vs_reencoded.png, c2pa_search_02_mp4_original_vs_reencoded.png

---
