# Installing Devicereign, the English translation (v1.0.1)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Devicereign (Japan)** (SLPS-01889), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Devicereign (Japan) (Track 1).bin` | 692,038,368 bytes | `8a1bb5cc4cdfe7edfbdaed58deebe1d61fdff7e4` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 1 is patched. Put Devicereign (English).cue from the zip next to the patched file and your untouched Track 2, and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `Devicereign-EN-v1.0.1.xdelta` | The patch |
| `Devicereign (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Devicereign (Japan) (Track 1).bin`
2. XDelta patch = `Devicereign-EN-v1.0.1.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Devicereign (English) (Track 1).bin`.

### With the command line

```
xdelta3 -d -s "Devicereign (Japan) (Track 1).bin" "Devicereign-EN-v1.0.1.xdelta" "Devicereign (English) (Track 1).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Devicereign (English) (Track 1).bin` | 697,876,032 bytes | `ede024a77345e187f9656c040ccd76b57a76c016` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.
- Memory card saves made with the Japanese game load in the English game.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
