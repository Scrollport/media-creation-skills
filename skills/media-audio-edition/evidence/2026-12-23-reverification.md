# Blog Post to Podcast 5.0.2 — reverification

23 December 2026. Status: **Verified; review due 2027-01-22.** Internal rehearsal on one of Scrollport's own public posts; not Customer-proven. Nothing was published.

The method, tools and prices haven't changed since [5.0.0 was verified](2026-10-14-v5-verification.md) on 14 October. This due review ran one new episode end to end, on a different post and a different computer.

## Brief

Post: [MCP server security checklist](https://scrollport.com/resources/mcp-server-security-checklist), 840 words, a dry list of controls. Format: the default conversation, Eric and Jessica, with new intro music and the optional clip. Agreed maximum $0.80.

## What was checked

| Check | Result |
| --- | --- |
| All tools live at the documented prices and limits | Pass |
| Script written in six passes, each factual line next to the post sentence it rests on | Pass: 20 lines, two of them framed illustrations |
| Script checklist, counted by a script | Pass: question by 0:09, longest sentence 24 words, no run of short sentences or negatives; 7 of the co-host's 17 turns restate or push back |
| Quote | Pass: about $0.14, at most $0.80. The first draft, 4,041 characters, would have needed $0.90, so it was cut to 3,799 |
| Every part plays through, has a plausible length, isn't silent and isn't cut off | Pass, no re-take |
| Every word of the script is spoken, in order, by the right voice | Pass: a transcription of the joined episode heard all 718 words, apart from three spelling differences such as "OK" and "okay" |
| Episode length matches its pieces | Pass: 275.15 s (4:35) |
| Loudness | Pass: −16.5 LUFS; music 2.4 and 2.5 LU below the speech |
| Clip | Pass: 40.97 s, 1080 × 1080, 11 captions of at most two lines of 32 characters |
| Transcript, show notes and LinkedIn post from the script and the post | Pass |
| Spend within the maximum | Pass: $0.141540 |

## What this rehearsal didn't repeat

- **A person's ear.** The operator approved the test and its maximum in advance, and nobody read the script or heard the opening before the rest was recorded. For users, both gates stand. Here the voice check was a transcription of the opening, 101 of 101 words with each line in the right voice. The operator chose this pair of voices, on this model, by ear on 14 October.
- **The other formats.** One host, a brief, a straight reading and the fast model weren't recorded.

## Finding that changed the Skill

The music was set 2 LU below the speech and measured 3.0 LU below, the edge of the allowed 1 to 3; October's measured 2.8. Five seconds of music with a fade reads quieter than its target. It is now set 1.5 LU below. The episode was joined again at that level from the same speech file, and measured 2.4 and 2.5.

## Receipt

| Step | Tool | Run ID | USD | Length | Last 50 ms |
| --- | --- | --- | ---: | ---: | ---: |
| Part 1, opening | `elevenlabs.eleven-v3` | 1f67c818-1e81-4536-a462-1d0412a2a58a | 0.016240 | 35.55 s | −42.5 dB |
| Part 2 | `elevenlabs.eleven-v3` | 4c37abbf-8248-4e97-a2ef-3ba14e2f7dd9 | 0.052220 | 114.99 s | −62.8 dB |
| Part 3, the clip's passage | `elevenlabs.eleven-v3` | 41f677e6-750c-4011-9b55-fcaf6750e746 | 0.017080 | 40.75 s | −78.3 dB |
| Part 4 | `elevenlabs.eleven-v3` | 38be29e7-c1f1-4de5-b734-855ba63f9ced | 0.031500 | 69.96 s | −63.9 dB |
| Intro music | `elevenlabs.eleven-music-v2` | 6b074553-4162-44c8-8aeb-db76bc1655f5 | 0.024500 | 7.0 s | |
| **Episode** | | | **0.141540** | | |

Speech settled at 22% of its list price, as in October. The two transcriptions are part of this review, not of the Skill: `elevenlabs.scribe-speech-to-text`, runs b078f7ee-74d1-4e66-be0a-c647250edc3c and 82dd166d-47d1-4543-89c6-8a6414198c0f, $0.027040.

## Limits

One post, one format, machine checks. A transcription shows which words were spoken, not whether the delivery is pleasant. This note holds no audio, link or raw provider payload.
