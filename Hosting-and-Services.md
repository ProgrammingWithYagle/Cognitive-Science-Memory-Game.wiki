# Hosting and optional services

Ordinary players need no hosting account or API key. Core gameplay, starter packs and manual/glossary authoring work without paid services.

## Online preview

**Play at <https://mind-mosaic.yigallin0423.chatgpt.site/>.** Sites serves the complete v0.3.1 browser game and forwards game API/WebSocket traffic to the existing single room server at <https://mind-mosaic-jsjx.onrender.com/> in the owner's Render **My Workspace**. Both serve v0.3.1, and an eight-client match through Sites passed. Players need no sign-in. [Deployment details](https://github.com/ProgrammingWithYagle/Cognitive-Science-Memory-Game/blob/codex/mind-mosaic/docs/SITES_HOSTING.md).

The Render source branch is `codex/mind-mosaic`, with automatic deployment disabled. Move to protected `main` after the update is merged. The Sites source repository is separate; its gateway/build tooling is retained with the canonical game source.

The free plan can sleep when idle and lose room state on restart. For sustained event hosting, the owner should explicitly choose an always-on service and persistent disk. This project does not silently purchase either. Keep a single game server instance.

In 0.3.0, **How to play → Connection & optional services** shows the version, a round-trip check and voice configuration state.

## Voice

The game integrates LiveKit with listen-first joining, hold-to-talk or an explicit microphone toggle, host mute, and quiet private phases. It records no audio. The owner must create/configure a LiveKit project and enter `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET` in the game host's environment, then redeploy. Keep secrets out of chat and GitHub.

Phones need the public **HTTPS** game address. A local LAN HTTP address cannot request browser microphone access. Start with two devices/headphones and then test eight, including echo, denied permission, host mute, switching tabs and WAN/TURN behavior. Synthetic audio checks do not replace those human tests.

## AI drafting

Optional drafting uses the creator's OpenAI API key; other players never need one. Import your source text, review the cost/sharing consent, then generate. Only that action sends the chosen text to OpenAI through the game host. Keys/jobs remain temporary in memory. Review every returned card against its supporting passage before saving.

The fixed model is GPT-6.1 Sol with high reasoning, standard processing and a bounded output. Pricing was checked against official documentation on October 20, 2026; the displayed estimate includes a cache-write allowance and is not a charge guarantee. No paid real-model request has been validated without the owner's key.

[Step-by-step setup and troubleshooting](https://github.com/ProgrammingWithYagle/Cognitive-Science-Memory-Game/blob/codex/mind-mosaic/docs/ONLINE_SETUP.md) · [Data handling](https://github.com/ProgrammingWithYagle/Cognitive-Science-Memory-Game/blob/codex/mind-mosaic/docs/PRIVACY.md)
