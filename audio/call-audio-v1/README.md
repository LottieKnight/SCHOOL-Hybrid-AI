# Call audio v1

Phone-ready cues for the Twilio Grade 12 past-paper voice coach.

This is original audio by Ditshego Ventures for SCHOOL, contributed with the owner's approval. It follows the repository licence (Apache License 2.0) unless the owner says otherwise.

Every file is mono, band-limited, and normalised to about −18 LUFS. The μ-law files use a telephone band (high-pass at 300 Hz, low-pass at 3.4 kHz). The MP3s use a wider band (high-pass at 200 Hz, low-pass at 7 kHz) so web demos stay intelligible on laptop speakers. Short cues have a 0.2 s tail so the decay finishes inside the file. `hold_loop` is 30 seconds, with a 1.5 s fade in and a 2 s fade out, so a repeat starts and ends at silence.

The whole pack is under 1 MB.

## Formats

| Directory | What it is | Where to use it |
| --- | --- | --- |
| `wav_mulaw_8k/` | 8 kHz mono μ-law WAV (`pcm_mulaw`) | TwiML `<Play>`. Also a hosted `source` for a ConversationRelay `play` message |
| `ulaw_raw/` | Headerless μ-law, 8 kHz mono | Base64-encode the bytes into a Media Streams `media.payload` (`audio/x-mulaw`, 8 kHz, mono) |
| `mp3/` | 22.05 kHz mono MP3 at 48 kbps | Web demos and the submission video. Also a hosted `source` for a ConversationRelay `play` message |

For ConversationRelay, host the WAV or the MP3 and send `{ "type": "play", "source": "<url>" }`. Set `loop` to repeat `hold_loop` while the model is thinking.

Each `ulaw_raw` file is the headerless μ-law payload of the WAV beside it. One byte is one 8 kHz sample (8,000 bytes per second). Media Streams expects that headerless payload.

## Cues

| Cue | When it plays | Duration |
| --- | --- | --- |
| `intro_sting` | On connect, before the greeting | 2.2 s |
| `your_turn` | After a question | 1.25 s |
| `correct` | After marking a right answer | 1.3 s |
| `wrong` | After marking a wrong answer | 0.95 s |
| `hold_loop` | Looped for 30 s while the LLM thinks | 30 s |
| `session_complete` | At the end of the call | 1.95 s |

Durations above are the μ-law files (`wav_mulaw_8k` and `ulaw_raw`). The MP3s are the same cues, a few tens of milliseconds longer because of encoder padding.
