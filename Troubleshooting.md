# Troubleshooting

| What you see | What to try |
| --- | --- |
| Public preview takes a moment to open | The free host may be waking. Wait for the page to connect, then use the connection check. |
| Room code not found | Check the code with the host. A free-host restart/deployment can lose ephemeral rooms; make a fresh room. |
| Phone cannot join a local room | Use the lobby's LAN invitation, not localhost. Keep devices on the same trusted Wi-Fi. Guest/school networks may isolate devices. Keep the host app running. |
| Eight player seats are full | Join as the shared display, or wait for the next match. Late arrivals spectate. |
| Reconnecting banner | Wait for reconnection before clicking. Version 0.3.0 rejects offline actions instead of queuing them. Completed checkpointed scores recover when storage survives. |
| Team is waiting for a missing fragment owner | The player can reconnect within the reserved seat window. An explicit Leave or expiry redistributes/restarts the unfinished round. |
| Voice needs a project | The host must configure all three LiveKit environment values and redeploy. Text and clue cards still work. |
| Microphone denied or unavailable | Use HTTPS on phones, check browser permission, and choose headphones. Join listening first; Hold to talk requests the microphone. |
| Private phases are silent | This is intentional. Voice/chat reopen for permitted discussion and reveals. |
| PDF has no readable text | Scanned pages need OCR first. Check reading order and formulas in the preview, or paste corrected text. |
| Custom pack cannot save/play | Review every evidence card and supply enough distinct cards: 6/12/18 for 4/6/10 rounds. Correct answers/alternatives must be distinct. |
| AI session expired or generation failed | Close/reopen Studio, use a smaller excerpt, and enter the key again. Keys are deliberately not saved. Cancellation after a request is sent can still cost money. |
| Windows shows an unsigned-app notice | The playtest build is unsigned. Obtain it from this repository's release page and compare the included SHA-256 checksums. No signing certificate is claimed. |

## Report a bug

Include the version, mode, difficulty, round/phase, device/browser, exact steps, expected behavior and what happened. Use a screenshot when helpful. Do not include API keys, session tokens, raw checkpoints, private documents, or participant contact information in public reports.

[Issues](https://github.com/ProgrammingWithYagle/Cognitive-Science-Memory-Game/issues) · [Security reporting](https://github.com/ProgrammingWithYagle/Cognitive-Science-Memory-Game/blob/codex/mind-mosaic/SECURITY.md)
