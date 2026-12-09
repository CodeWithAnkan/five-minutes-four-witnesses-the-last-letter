# Five Minutes, Four Witnesses · The Last Letter | Audio by elevenlabs.io

A short, playable mystery set on a rainy West Bengal market street.

At closing time, a shopkeeper discovers that a sealed letter for his estranged daughter is missing. Watch the opening from the boy’s perspective, explore the market, replay moments through four witnesses, and decide what to do.

## Play on Windows

This repository contains the Godot project source and a prebuilt game pack. The bundled Godot executable is not included because it exceeds GitHub’s per-file size limit. Install Godot 4.7.2 for Windows, then either:

1. Open `project.godot` in Godot and run the project, or
2. Run `Play-Windows.cmd` after adding Godot to your `PATH`.

The project does not need an internet connection after Godot is installed.

## Controls

### In the market

| Key | Action |
| --- | --- |
| WASD | Walk |
| Mouse or arrow keys | Look around |
| E | Observe or interact |
| F | Talk |
| N | Open the notebook |
| T | Think as a playable adult |
| C | Replay the opening |
| Esc | View controls |

Walk up the stairs east of the tea stall to reach the upstairs neighbor.

### Replaying moments

| Key | Action |
| --- | --- |
| M | Open named moments |
| Tab | Switch witness |
| Space | Play or pause |
| R | Rewind four seconds |
| Home | Return to the market as the current witness |

There is no deadline. Notebook discoveries remain available when you replay moments or switch witnesses.

## Audio and subtitles

Recorded opening dialogue and subtitles are in English. Rain continues throughout, and the game lowers the ambience under important lines. Subtitles remain available with sound off.

Opening dialogue uses ElevenLabs recordings. Two previously approved clips were reused: the shopkeeper’s “Open your bag” and the rider’s “You hadn’t given it to me yet.” The other opening lines were generated as twelve additional takes.

Optional interviews and the closing acknowledgment use subtitles only. The boy’s engine imitation is a separate sound effect. Private thoughts are silent.

The opening voice recordings were generated on ElevenLabs’ free plan. They are for non-commercial use and are attributed in this project title. See [ElevenLabs’ terms](https://elevenlabs.io/terms).

## Source and rebuilding

The Godot project is in the repository root. Open it with Godot 4.7.2 to inspect or edit the source. The main scene is `scenes/street_slice.tscn`.

The game includes its scenes, scripts, assets, audio, and source files. Blender is only needed if you want to edit the optional source meshes in `art_source`.

To import and rebuild the Windows pack from PowerShell, run these commands from the repository root:

```powershell
godot --headless --editor --import
godot --headless --export-pack "Windows Desktop" play/TheLastLetter.pck
