# Task_06_Deep_Fake_Bonus

# Bonus: Do Content Credentials (C2PA) Survive Re-encoding?

**Synthetic-media disclosure:** The audio and video tested here are AI-generated (ElevenLabs audio; D-ID video driven by LOVO audio) and come from my main project: https://github.com/AmulyaWalimbe/Task_06_Deep_Fake . Any synthetic file in this folder has "AI_GENERATED" in its filename.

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
1. **One ordinary re-encode removed the AI label from both files.** No deliberate attack was needed.
2. **The visible D-ID watermark survived** (it is in the pixels); the hidden credential did not (it is metadata).
3. **A credential is not the same as a trusted credential.** ElevenLabs showed "Legacy trust"; D-ID's was "Unrecognized", with a warning that the file "may not come from where it claims to".
4. **The verifier gave a vague error** instead of "no credentials found", so I needed a second method to confirm.

## Limitations
- The search checks for the C2PA marker only; it is not a full validator.
- I tested re-encoding only, not screen recording or social-platform upload.
- I could not confirm why the website errored.
