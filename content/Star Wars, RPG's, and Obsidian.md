---
publish: true
permalink: /Star Wars, RPG's, and Obsidian
created: 2026-12-21T21:18:15
modified: 2026-12-30T08:32:01
published: 2026-12-30T08:32:03.235Z
tags:
  - StarWars
  - rpg
  - Obsidian
---


# Star Wars, RPGs, and Obsidian

Some stuff I have been working on behind the scenes that quickly snowballed into a pretty decent project, even if I do say so myself.

### [Obsidian](https://obsidian.md/) Vaults

GitHub repos, all public. Give one a download and have a play locally.

| Repo                                                                                  | What it is                                                                                                  | Size                         |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------- |
| [wookieepedia-vault](https://github.com/Doghouse-Mike/wookieepedia-vault)             | The whole of Wookieepedia as an Obsidian vault, nothing added, nothing removed                              | North of 250k notes, \~1.8 GB |
| [wookieepedia-canon-vault](https://github.com/Doghouse-Mike/wookieepedia-canon-vault) | Canon articles only; everything else links out to Wookieepedia                                              | 62k notes, 566 MB            |
| [kashyyyk-vault](https://github.com/Doghouse-Mike/kashyyyk-vault)                     | Built upon the Wookieepedia vault, but includes some planetary cheatsheets.                                 | North of 250k notes          |
| [SWRPG-GM-Vault](https://github.com/Doghouse-Mike/SWRPG-GM-Vault)                     | The SWRPG wiki combined with the cheatsheets and Canon planet and species articles from the Kashyyyk vault. | 15k notes, 107 MB            |
| [SWRPG-Obsidian-Vault](https://github.com/Doghouse-Mike/SWRPG-Obsidian-Vault)         | The FFG RPG wiki, a mirror of the fandom site.                                                              | 3.6k notes                   |
| [swrpgchargen-vault](https://github.com/Doghouse-Mike/swrpgchargen-vault)             | The GM vault above, **plus** the character builder plugin, its data and some test characters                | \~15k notes                   |
|                                                                                       |                                                                                                             |                              |
| [Luck of the Droid](https://community.obsidian.md/plugins/luck-of-the-droid)          | Only the plugin.                                                                                            |                              |

### Published.

For your browsing pleasure, three of the above repos have been run through [Quartz](https://quartz.jzhao.xyz/) and published via GitHub Pages.

[SWRPG-wiki](https://doghouse-mike.github.io/swrpg-wiki/) - the FFG wiki

[Kashyyykpedia](https://doghouse-mike.github.io/kashyyyk-wiki/) - the planet cheatsheets and a slice of canon

[swrpg-gm-wiki](https://doghouse-mike.github.io/swrpg-gm-wiki/) - the full GM vault, combining the two above.

- Quartz couldn't take all one billion notes (about 20 GB against a 1 GB limit) from Wookieepedia, so the GM site carries a slice I figured would be handy for GMs. Links to anything outside the slice go directly to Wookieepedia and do not collect $200.

### Both "Main" Vaults Fed into Deepwiki. AMA

[Kashyyykpedia](https://deepwiki.com/search/c0b11e7a-ca7e-4899-a97f-cbcffc0a15af)

[GM Vault (RPG)](https://deepwiki.com/search/3323b8e4-fada-4834-b443-1c6e6bf7a4ec)

You can ask them questions and they *seem* to know the answers.

### Luck of the Droid

This might be where it got a bit more interesting. An Obsidian plugin in the style of OggDude's (splendid) Character Generator. The [sample vault](https://github.com/Doghouse-Mike/swrpgchargen-vault) ships the plugin, already enabled and ready to roll, or you can install it standalone from the [Obsidian Plugins page](https://community.obsidian.md/plugins/luck-of-the-droid).

- **Player characters:**
  - XP spends following the talent tree connections.
  - Force powers and signature abilities, with their trees.
  - Gear, with attachments, mods, hard points and talent tweaks such as Jury Rigged.
  - The output is a Markdown sheet linking every rule to its wiki note (internally if you've downloaded the wiki, externally in any other vault). Hand edits are detected, and it offers to save a "rev b" copy if the original sheet has any changes.
  - A portrait at the top of the sheet: a preexisting vault image, a file picked from disk or a URL. Doubles as the note's `portrait` property.
  - XP or Cr bought packages such as droid hardware or cybernetics, granting characteristics, skill ranks and talents.
  - **Memory Cores and Motivators:** as a droid-exclusive option, with a reminder to get the GM's approval. It offers all 33 of the book's options as upgrades. I dig it, opinions differ.
- **NPCs (adversaries):** minion, rival or nemesis. The stat block is in the GM vault's adversary format and uses the Bestiary's property names. NPCs can be cloned from the vault's adversary notes or from Star Wars Adversaries (swa.stoogoff.com).
- **Import and export:**
  - [OggDude](https://www.swrpgcommunity.com/player-resources/character-generators/oggdudes-generator) XML, which is also what [RPG Sessions](https://app.rpgsessions.com/) imports (other VTTs are available).
  - [Star Wars Adversaries](https://swa.stoogoff.com/) JSON, for NPCs.
  - The builder's own JSON format, for backups.
  - PDF, on desktop, using Obsidian's own Export to PDF.
  - OggDude datasets: the official trees, [reSpecialized](https://docs.google.com/document/d/1gHIOkdlr9SY6GnCUreWMt8Snf6KlzE8I5-XWIVTzPyw/edit?tab=t.0#heading=h.sldvtlwi0zaz) and Fires of Resistance.
- **The sample vault contains:**
  - The plugin and the three datasets, saved as notes in `SWRPG datasets/`.
  - Some example characters to play with/throw away
  - 14 example NPCs to also play with/throw away.
  - Jim, Nira Keth and Ed (Z-X3ED) MK3. Ed is built on MCAM upgrades. His sheet keeps two labelled fudges to match RPG Sessions: a 95 XP adjustment and +3 wounds, whose source is unknown. Ed's my character in an ongoing campaign, I think I need to drop my wound threshold before our GM notices....
- `Homebrew/Memory Cores and Motivators.md`: [Matope's](https://forum.swrpgcommunity.com/t/memory-cores-and-motivators-a-book-for-droids/34) droid supplement, as a note.
- **Credits:** Star Wars Adversaries, Memory Cores and Motivators (Matope), OggDude/Septaris, reSpec, Fires of Resistance and the FFG wiki. I've scraped bits of your work together into a reasonably neat pile. I stand on the shoulders of giants.

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261221T231727994Z.png)

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261221T231730300Z-1.png)

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261221T231732369Z-2.png)

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261221T231734584Z-3.png)

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261221T231736694Z-4.png)

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261221T231738672Z-5.png)

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261221T231740684Z-6.png)

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261221T231743105Z-7.png)

### How We Got Here

1. **Download.** [fandom2obsidian](https://github.com/Doghouse-Mike/fandom2obsidian) pulled all of [Wookieepedia](https://starwars.fandom.com/wiki/Main_Page) (and the [SWRPG wiki](https://star-wars-rpg-ffg.fandom.com/wiki/Star_Wars_RPG_%28FFG%29_Wiki)) over several days, slowed by Fandoms rate limits: \~300k articles. Splits Canon from Legends and sorts articles by kind. Ships, vehicles, weapons and equipment get sub-folders in the FFG wiki's style. Infobox fields turn into note properties.
2. **Tidying.** Articles without infoboxes got sorted into folders based on their categories, reducing the miscellaneous "Other" pile from around 97k notes to 10.7k.
3. **Cheatsheets.**
   - A local model summarised each planet era by era.
   - `cheatsheets.py` turned those summaries plus the infobox data into 5,351 Elite/Inara-style sheets.
   - The sheets carry lookup properties for the Bases: Planets, and Planet lookup in the sidebar for species, trade routes and factions.

### AI Disclaimer

I don't know how to code my way out of a wet paper bag but I *am* a nerd.

Claude did as he was told, mostly.

![](https://raw.githubusercontent.com/Doghouse-Mike/quartzpics/main/assets/Star%20Wars%2C%20RPG's%2C%20and%20Obsidian/20261222T002759653Z.png)
