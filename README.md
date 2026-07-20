# Verity Mod for Minecraft: Java, Bedrock, Download, and Safety Reference

> Last reviewed: July 20, 2026

Verity is a Minecraft horror-companion concept associated with videos by ThatMob. The playable projects people find in search results are adaptations for Minecraft Java Edition and Bedrock Edition. They are not one interchangeable download: each project has its own maintainer, Project ID, supported game version, setup process, and AI connection method.

This page is an independent reference. It does not host mod files, does not ask for API keys, and is not affiliated with Mojang, Microsoft, CurseForge, ThatMob, or the project maintainers.

## Quick answer

If you want to play Verity, first choose your Minecraft edition:

- **Java Edition:** start with **Verity JE** for Minecraft 1.20.1 with Forge. Its maintainer currently lists version 5.7.3 as the main release.
- **Bedrock Edition:** there are at least two separately maintained projects with similar names. Compare the author and Project ID before installing either one.
- **Minecraft 1.21.1 Java:** the Verity JE maintainer still lists a NeoForge build, but describes that branch as deprecated and buggy. Do not assume the newest Minecraft version is the best-supported Verity version.

## Which Verity project should I use?

| Edition | Project and maintainer | Project ID | Current listed build | What to know |
| --- | --- | ---: | --- | --- |
| Java | [Verity JE by VarmiteYT](https://www.curseforge.com/minecraft/mc-mods/verity-je) | `1591438` | `5.7.3` for Minecraft 1.20.1 Forge | The maintainer's current main release and the clearest starting point for Java players. |
| Java | [Verity JE by VarmiteYT](https://www.curseforge.com/minecraft/mc-mods/verity-je) | `1591438` | `3.4.1` for Minecraft 1.21.1 NeoForge | Listed by the maintainer as a deprecated branch with known bugs. |
| Bedrock | [Verity BE by Undertaletalelover](https://www.curseforge.com/minecraft-bedrock/addons/verity-be) | `1574632` | `1.0.8` for Bedrock 26.30 | Requires the project's own setup flow, including Beta APIs and its documented connection command. |
| Bedrock | [Verity - Bedrock Edition by PnTMC](https://www.curseforge.com/minecraft-bedrock/addons/verity-bedrock-edition) | `1575941` | `2.1.0` for Bedrock 26.30 | A different adaptation with different behavior and requirements. Do not mix its instructions with Verity BE. |

Version listings can change after this page is reviewed. Treat the linked project page as the final source for its latest files, dependencies, and supported game builds.

## Download without confusing same-name projects

Use the project page, not a search-result mirror or a reposted file. Before downloading, verify all four identity markers:

1. **Edition:** Java mod or Bedrock add-on.
2. **Author:** the maintainer name shown in the table above.
3. **Project ID:** this is more reliable than a familiar title or thumbnail.
4. **Game version and loader:** a Java Forge build cannot be used as a Bedrock add-on, and a NeoForge build should not be placed in a Forge instance.

A website using the words "Verity Mod" is not automatically the maintainer's download source. Avoid shortened links, repackaged archives, and pages that hide the author or Project ID. This repository deliberately links to project pages rather than individual files so you can inspect the current release information before downloading.

## Java Edition setup overview

The current Verity JE project page centers on Minecraft 1.20.1 with Forge. A practical setup order is:

1. Create a clean Minecraft 1.20.1 Forge profile.
2. Read the dependency list on the Verity JE project page and install matching 1.20.1 Forge builds.
3. Add Verity JE to that profile and launch once before adding unrelated mods.
4. Configure the AI provider described by the maintainer: Groq for a hosted connection or Ollama for a local setup.
5. Keep API keys in the local configuration expected by the mod. Never paste a private key into an unrelated guide, form, comment, or Discord message.

Verity JE may load correctly while still being unable to answer. Loading the character and connecting the AI provider are separate stages, so an unresponsive character does not always mean the mod installation failed.

## Bedrock Edition setup overview

Bedrock projects use add-on packs rather than Java mod loaders. Confirm that both required packs are active for the world, use a Bedrock version listed by the chosen project, and enable only the experimental options documented by that maintainer.

The two Bedrock projects above are not alternate file names for one package. For example, Undertaletalelover's Verity BE documents a connection command and explains that a persistent three-dot response can indicate a connection or backend problem. PnTMC's project describes a different nearby-chat interaction, including calling Verity while the item is in your inventory. Apply troubleshooting instructions only to the matching Project ID.

Both projects warn, directly or through their setup requirements, that AI features need more than simply importing a pack. Read the project description before creating a long-term world, and test first in a separate world that you can safely replace.

## Common problems

### Java crashes before the title screen

Check Minecraft version, Forge versus NeoForge, Java runtime, and every required dependency. Test Verity in a clean profile before assuming it conflicts with a specific modpack.

### Verity appears but does not respond

The game-side installation may be working while Groq or Ollama is not configured or reachable. Recheck the provider choice, local configuration, network access, and the maintainer's current setup instructions. Do not expose your API key while asking for help.

### Bedrock Verity does not appear

Confirm the behavior and resource packs are both active, the world uses a supported Bedrock release, and the required experimental settings are enabled. Then make sure you followed the instructions for the correct author and Project ID.

### A download page disappeared or looks different

Search results and project slugs can change. Re-identify the project by author, Project ID, supported version, and release history. Claims about removals, malware, or ownership should be treated as unconfirmed unless the maintainer or platform provides evidence.

## Full guides

The companion website expands each task into a dedicated walkthrough:

- [Choose a verified download path](https://veritymod.org/download/)
- [Install Verity JE for Java Edition](https://veritymod.org/java-edition/)
- [Set up Verity for Bedrock Edition](https://veritymod.org/bedrock-edition/)
- [Troubleshoot a missing or unresponsive Verity](https://veritymod.org/not-working/)
- [Check project identity and download safety](https://veritymod.org/is-verity-mod-safe/)

## Primary sources

- [Verity JE project page](https://www.curseforge.com/minecraft/mc-mods/verity-je), maintained by VarmiteYT
- [Verity BE project page](https://www.curseforge.com/minecraft-bedrock/addons/verity-be), maintained by Undertaletalelover
- [Verity - Bedrock Edition project page](https://www.curseforge.com/minecraft-bedrock/addons/verity-bedrock-edition), maintained by PnTMC

This reference records what those pages showed on the review date above. Recheck the source pages before changing Minecraft versions, mod loaders, dependencies, or AI providers.
