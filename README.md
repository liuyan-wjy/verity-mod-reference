# Verity Mod for Minecraft: Java, Bedrock, Download, and Safety Reference

> Last reviewed: November 28, 2026

Verity is a Minecraft horror-companion concept associated with videos by ThatMob. The playable projects people find in search results are separate adaptations for Minecraft Java Edition and Bedrock Edition. Each project has its own maintainer, CurseForge/Modrinth Project ID, supported game version, setup process, and AI connection method.

This repository is an independent reference maintained alongside **[Verity Mod Guide (veritymod.org)](https://veritymod.org/)** and the open-source **[Verity Mod Static Inspector](https://github.com/liuyan-wjy/verity-mod-static-inspector)**. It does not host mod files, never asks for API keys, and is not affiliated with Mojang, Microsoft, CurseForge, Modrinth, ThatMob, or the project maintainers.

## Quick answer

Choose your Minecraft edition first:

- **Java Edition (Forge 1.20.1):** **Verity JE `6.0.0` stable** (released October 23, 2026) is the final main release, replacing 5.7.4. It adds direct local Ollama support (`http://127.0.0.1:11434`, no LiteLLM needed) and a reworked AI menu. Note: default `AI Provider` is `OPENAI`, so Groq users must switch to `GROQ`.
- **Java Edition (NeoForge 1.21.1):** `3.4.1` remains a legacy branch; keep it in a separate NeoForge profile.
- **Bedrock / PE:** Two separate projects exist with different setup flows and game build targets (**Utlover65 `4.24`** for `26.50`, and **PnTMC `4.0.0`** with a `26.60` build + local Python helper). Never mix their instructions.

## Maintained Verity projects

| Edition | Project and maintainer | Project ID | Current checked release | Key requirements & notes |
| --- | --- | ---: | --- | --- |
| Java | [Verity JE by VarmiteYT](https://www.curseforge.com/minecraft/mc-mods/verity-je) ([Modrinth](https://modrinth.com/mod/verity-je-official)) | `1591438` | `6.0.0` (Forge 1.20.1) | Forge `[47,)`, GeckoLib `[4.4,)`, YACL v3 `[3.6,)` (client). SHA-256 verified via static inspection (`f76f641f…b7d0`). |
| Java (Legacy) | [Verity JE by VarmiteYT](https://www.curseforge.com/minecraft/mc-mods/verity-je) | `1591438` | `3.4.1` (NeoForge 1.21.1) | Legacy branch; use a separate profile. |
| Bedrock / PE | [Verity - Bedrock Edition by PnTMC](https://www.curseforge.com/minecraft-bedrock/addons/verity-bedrock-edition) | `1575941` | `4.0.0` (Bedrock `26.60` / `26.50`) | Beta APIs, cheats, WebSockets, and PnTMC's local helper (`v4.0.3`). |
| Bedrock / PE | [Verity BE (Official) by Utlover65](https://www.curseforge.com/minecraft-bedrock/addons/verity-be) | `1574632` | `4.24` (Bedrock `26.50`) | Beta APIs, cheats, and project-page connection flow. |

## Free browser-only diagnostic & setup tools

All tools run locally in your browser (zero server upload, automatic API key redaction):

- **[6.0.0 / 5.7.4 Config Checklist Builder](https://veritymod.org/groq-api-key-setup/#verity-je-600--574-setup-checklist-builder)** — exact in-game values for Groq, Ollama, or OpenAI.
- **[Local Error & Log Diagnoser](https://veritymod.org/not-working/#instant-local-error--log-diagnoser)** — matches `401`, `429`, `34323`, Ollama `11434`, and Forge Exit Code 1 locally.
- **[Bedrock Command & `.env` Setup Generator](https://veritymod.org/bedrock-edition/#bedrock-setup--command-generator)** — separates Utlover65 vs PnTMC workflows cleanly.
- **[Groq Free-Tier Rate-Limit Calculator](https://veritymod.org/groq-api-key-setup/#how-many-messages-can-you-send)** — translates RPM/TPM/RPD into realistic play sessions.
- **[Ollama RAM & VRAM Budget Calculator](https://veritymod.org/ollama-setup/#will-a-model-fit-alongside-minecraft)** — matches the 7 built-in 6.0.0 Ollama models (`granite4:micro` through `qwen3.5:9b`) to your GPU/RAM.

## Full guides & multilingual editions

- [Download & project ID guide](https://veritymod.org/download/) · [Safety & SHA-256 verification](https://veritymod.org/is-verity-mod-safe/)
- [Java Edition setup](https://veritymod.org/java-edition/) · [Bedrock / PE setup](https://veritymod.org/bedrock-edition/) · [Android Termux guide](https://veritymod.org/verity-mod-android-setup/)
- [Exact Error Message Lookup](https://veritymod.org/verity-mod-error-messages/) · [Ollama local AI guide](https://veritymod.org/ollama-setup/) · [Groq API key guide](https://veritymod.org/groq-api-key-setup/)
- Localized guides: [Español](https://veritymod.org/es/verity-mod/) · [Русский](https://veritymod.org/ru/verity-mod/) · [Português](https://veritymod.org/pt-br/verity-mod/) · [Türkçe](https://veritymod.org/tr/verity-mod/) · [简体中文](https://veritymod.org/zh/verity-mod/) · [Deutsch](https://veritymod.org/de/verity-mod/) · [日本語](https://veritymod.org/ja/verity-mod/) · [한국어](https://veritymod.org/ko/verity-mod/)
