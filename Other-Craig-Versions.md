# Other Craig versions

Scribble requires multi-track `.flac` files to process audio correctly. However, other Craig exports (e.g. the old 'Audacity' exports) contained `.ogg` files instead of `.flac`.

If you are working through a backlog of older sessions, you will need to manually convert and repackage these files before uploading them to Scribble. Here is how to do it.

## Prerequisites

You will need an audio conversion tool that can batch-convert `.ogg` files to `.flac`. Popular options include:

* **[FFmpeg](https://ffmpeg.org/)** (Command-line tool)
* **[VLC Media Player](https://www.videolan.org/)**
* Online batch-conversion tools

## Step-by-Step Guide

1. **Extract the Original Archive:** Unzip your older Craig Audacity pack.
2. **Locate the Audio Data:** Open the extracted folder and navigate to the data folder (it will typically be named something like `[SESSION_ID]_data`).
3. **Isolate the Required Files:** Extract all the `.ogg` audio tracks and the `info.txt` file into a new, temporary folder.
4. **Convert the Audio:** Using your tool of choice, convert all the `.ogg` files in the temporary folder to `.flac` format.
5. **Repackage the Archive:** Once the conversion is complete, select all the newly generated `.flac` files **along with the original `info.txt` file** and compress them into a new `.zip` archive.
6. **Upload:** Upload this newly created `.zip` file to the Scribble Web UI.

## Additional Tips

* **File Naming:** You can rename your new `.zip` file to include the session number and episode title (e.g., `Session_12_The_Cave.zip`). When you download the transcript from Scribble later, it will use this zip file's name.
* **Missing `info.txt`:** * If you omit the `info.txt` file from your zip, Scribble will still process the audio. However, you will lose important metadata, such as speaker names and the date of the recording.
* If your original export is missing an `info.txt`, you can copy one from another session. You will just need to open it in a text editor and manually correct the date and speaker names before adding it to your new `.zip`. If you need a sample `info.txt` to use, here is a template:

```
Recording AbCdEfGhIjKl

Guild:        Server Name (123456789012345678)
Channel:      Channel Name (234567890123456789)
Requester:    PlayerOne#0 (111111111111111111)
Start time:   2025-06-01T20:00:00.000Z

Tracks:
    PlayerOne#0 (111111111111111111)
    PlayerTwo#0 (222222222222222222)
    PlayerThree#0 (333333333333333333)
    PlayerFour#0 (444444444444444444)
    PlayerFive#0 (555555555555555555)
```

The most important detail is the "Start time", as that is how the session date/time is determined. Everything else can be dummy data.

### Single Tracks

If you only have a single, merged audio track for the session rather than a multi-track recording, you can simply zip that single `.flac` file and upload it.

While Scribble *can* process a single merged `.flac` track if absolutely necessary, you will see a significant drop in the quality and accuracy of your transcriptions and AI recaps. TTRPG sessions are dynamic, and single-track recordings create several major hurdles for transcription engines:

* **Loss of Speaker Identification:** In a multi-track recording, Craig assigns a separate audio file to each Discord user. Scribble uses this to perfectly attribute every line of dialogue to the correct player or Dungeon Master. With a single track, the system has to guess who is speaking (diarization), which frequently leads to the AI attributing actions, quotes, or plot points to the wrong character.
* **Overlapping Speech (Cross-talk):** TTRPG sessions naturally feature a lot of cross-talk—players laughing, reacting to a roll, or strategizing while the DM is speaking. On a single track, overlapping voices blend together into muddy audio. The transcription engine will often drop words entirely or hallucinate trying to make sense of the noise. Multi-track processing bypasses this by transcribing each player's track independently, capturing every simultaneous gasp or joke perfectly.
* **Amplified Background Noise:** If one player has a noisy background (keyboard clacking, dog barking, or a fan), a single-track recording bakes that noise into the main audio file, potentially drowning out whoever is actually trying to speak.
* **Missing Metadata:** Single-track exports generally lack the robust metadata (like exact Discord display names) provided in a multi-track Craig `info.txt` file, requiring more manual correction later.

**The Bottom Line:** If you have to use a single-track recording to salvage a lost session, it is better than nothing. However, you should expect to spend significantly more time manually editing the master transcript to correct speaker tags and fix garbled cross-talk before generating your recap. Always use Craig's **Multi-track FLAC** export whenever possible.