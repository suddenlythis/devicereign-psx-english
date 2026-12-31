# Devicereign (PS1) English translation v1.0.1

An unofficial fan translation patch for **Devicereign** (Devicereign / デバイスレイン).
It contains only the changes to the game's files, not the game. You need your own copy of
**Devicereign (Japan)** (SLPS-01889), the Redump version.

Devicereign is an adventure game with tactical battles from Starlight Marry, published by MediaWorks in Japan in 1999 for the PlayStation. The story is told in illustrated, fully voiced scenes, and the fights are played out on maps with Augments, weapons that are customised by slotting Opus crystals into their core. This release has the full game in English.

Tokyo, 1999. Toya Kumono is an ordinary high-school student who spends his days goofing off with his friend Seishiro. Then their classmate Kasumi Einhart, the daughter of a scientist who died in unclear circumstances, becomes the target of DICE, the giant company that built the Augments. Weapons made from historical relics, the Augments are at the heart of a secret war, and Toya and his friends are pulled into it.

**[Download the patch (v1.0.1)](https://github.com/suddenlythis/devicereign-psx-english/releases/tag/v1.0.1)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the English credit above the copyright line.">
</p>

## Progress

Version 1.0.1: the whole game in English, from the ten chapters and the ending to the menus, the Opus catalogue, the pictures with text and subtitles for the movies.

| Area | Status | Details |
|---|---|---|
| English text system | Done | The game draws one Japanese character per 12-pixel cell. The patch draws two English letters in each cell, so a line holds 30 letters |
| Story | Done | All ten chapters and the ending, every branch and every battle conversation |
| Menus and system text | Done | Battle commands, the area map, save and load, options, the Status and Opus menus |
| Opus catalogue | Done | All 210 Opus names with their lore descriptions, and the 248 battle skill names |
| Pictures with text | Done | The area map headers and labels, the battle and Status screen labels, and the captions in the story pictures |
| Movies | Done | English subtitles for the voiced story movies, and the typed report in the chapter 5 movie redrawn in English |
| Tested on | DuckStation | |

## About the game

<p align="center">
  <a href="screenshots/cover.png"><img src="screenshots/cover.png" width="260" alt="The cover of Devicereign (PS1, Japan)"></a>
</p>

| | |
|---|---|
| Released | 25 February 1999, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | MediaWorks |
| Developer | Starlight Marry |
| Platform | PS1 |
| Product code | SLPS-01889 |

It was never released outside Japan.

Tokyo, 1999. Toya Kumono is an ordinary high-school student who spends his days goofing off with his friend Seishiro. Then their classmate Kasumi Einhart, the daughter of a scientist who died in unclear circumstances, becomes the target of DICE, the giant company that built the Augments. Weapons made from historical relics, the Augments are at the heart of a secret war, and Toya and his friends are pulled into it.

## Screenshots

| | |
|---|---|
| ![Subtitles follow the voice acting line by line.](screenshots/02_movie_subtitles.png) | ![The chapter card for 1st Process, Farewell To Reality.](screenshots/03_chapter_card.png) |
| ![The first battle.](screenshots/04_battle.png) | ![The info panel in battle.](screenshots/05_battle_info.png) |
| ![Seishiro, Toya and Kasumi in the school infirmary.](screenshots/06_first_dialogue.png) | ![Kasumi, in the opening scene.](screenshots/07_dialogue.png) |
| ![The Shinagawa area map and its destinations.](screenshots/08_area_map.png) | ![The map menu: Save, Load and Options.](screenshots/09_menu.png) |
| ![The save screen.](screenshots/10_save.png) | ![A story picture with its captions redrawn in English.](screenshots/11_story_picture.png) |
| ![An Augment introduced in a story picture.](screenshots/12_augment.png) | ![The first story movie, with English subtitles.](screenshots/13_story_movie.png) |

## How to patch

Short version: patch your `Devicereign (Japan) (Track 1).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 1 is patched. Put Devicereign (English).cue from the zip next to the patched file and your untouched Track 2, and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- The script keeps the tone of the original. That means city-kid banter, a secret war and a few big speeches, and every character keeps a voice of their own.
- The voice acting is kept. The English follows what the actors say, line by line.
- There are no Japanese honorifics. The relationships are carried by the wording instead.
- Names are given name first, such as Toya Kumono and Kasumi Einhart. Augment names follow the game's own English.
- The original game has some English of its own with typos in it, the kind often called Engrish. These were corrected. ABSORT is now ABSORB, Kaleidphenom is now Kaleidophenom, and the DICE motto GOD DOSE NOT PLAY DICE now reads GOD DOES NOT PLAY DICE.

## What is in English

- All ten chapters and the ending, every branch and every battle conversation.
- Choices, location tags and map labels.
- Battle commands, the area map, save and load, options, the Status and Opus menus.
- All 210 Opus names and descriptions and the 248 battle skill names.
- The area map headers, the battle and Status screen labels and the captions in the story pictures.
- English subtitles for the voiced story movies.
- The typed report in the chapter 5 movie, also where the opening movie shows it.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- Two English letters are drawn in each of the game's character cells, so a line holds twice as many letters.
- The script is longer in English, so it was moved to the end of the data track. Track 1 is a little larger than the original.
- The pictures with text listed above were redrawn in English in the style of the original.
- The movies with speech have English subtitles burned into the picture. The sound is unchanged.
- English typos in the original art were corrected: ABSORT to ABSORB, Kaleidphenom to Kaleidophenom, and the motto GOD DOSE NOT PLAY DICE to GOD DOES NOT PLAY DICE.
- The title screen has the English credit above the copyright line, and the title menu sits 5 pixels higher to make room for it.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window and in subtitles.
- The small katakana reading under the title logo, which is part of the logo art.
- Signs and posters inside the background pictures, and a TV news caption in one of the story movies.
- The opening movie's song.
- The staff credits after the ending.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.1 | 2026-12-31 | Battle fix. The battles kept their dialogue triggers at fixed positions, so with the longer English text the lines shown when a unit is defeated or escapes were cut or skipped, and the chapter 7 factory battle hung at its end. All 41 battle scripts are repaired. No change to the text or to saves. |
| v1.0 | 2026-12-24 | First release. The whole game in English, with subtitles for the movies. |

---

This is an unofficial, non-commercial fan work. Devicereign and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
