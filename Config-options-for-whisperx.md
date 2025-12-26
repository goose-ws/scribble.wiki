# Configuration options for whisper(x)

This section details the configuration options for the Speech-to-Text (STT) engine. Scribble uses [whisperx](), an optimized implementation [faster-whisper], which is based on OpenAI's [Whisper](https://github.com/openai/whisper). The STT engine locally converts your audio files into text transcripts, which are then combined into a master transcript, that is then sent to the LLM.

These settings allow you to fine-tune the balance between **transcription speed** and **accuracy**, as well as manage how much of your system's CPU/RAM is utilized.

## ⚙️ Core Options

### `WHISPER_MODEL`

**Default:** `large-v3`
**Example:** `large-v3-turbo`

Defines which trained "brain" to use for speech recognition. Larger models are more accurate but require more RAM and take longer to process. Smaller models are faster but may struggle with accents, crosstalk, or background noise.

**Available Models (as of this writing):**

* `tiny` / `tiny.en`
* `base` / `base.en`
* `small` / `small.en`
* `medium` / `medium.en`
* `large`
* `large-v2`
* `large-v3`
* `large-v3-turbo`

**Note:** The `.en` variants are trained *only* on English and can offer slightly better performance for English audio than their multilingual counterparts.

For a complete list of available models and their technical descriptions, visit the [OpenAI Hugging Face page](https://huggingface.co/openai/models).

---

### `WHISPER_LANGUAGE`

**Default:** `en`
**Example:** `fr`

The 2-letter ISO language code for the audio source. While Whisper *can* auto-detect languages, explicitly setting this to your primary language (e.g., `en` for English) improves accuracy and reduces hallucination (where the AI "invents" text during silence).

---

### `WHISPER_COMPUTE_TYPE`

**Default:** `int8`
**Options:** `int8`, `float16`, `float32`

This controls the precision of the math used during transcription (Quantization).

* **`int8`**: Uses 8-bit integers. Lowest memory usage, fastest speed, negligible accuracy loss. **Recommended for most users.**
* **`float16`**: Higher precision. Requires a GPU that supports half-precision types.
* **`float32`**: Full precision. Highest memory usage, generally not necessary for inference.

---

## 🚀 Performance & Threads

### `WHISPER_THREADS`

**Default:** All available cores (`nproc`)
**Example:** `24`

The number of CPU threads dedicated to the transcription process.

* If you are running Scribble on a dedicated server, you can leave this unset to use all power.
* If you are running this alongside other services (like Plex or Jellyfin), you can limit this number to prevent Scribble from starving other apps of CPU cycles.

### `WHISPER_BATCH_SIZE`

**Default:** `8`
**Example:** `24`

Determines how many audio segments are processed simultaneously.

* **Higher values** increase throughput (finish the whole file faster) but use more RAM.
* **Lower values** use less RAM but may take longer to complete the job.

### `WHISPER_CHUNK_SIZE`

**Default:** `30`

The window size (in seconds) for audio processing. Whisper was trained on 30-second audio chunks. It is highly recommended to leave this at **30** unless you have a very specific technical reason to change it.

### `WHISPER_BEAM_SIZE`

**Default:** `5`
**Example:** `3`

Controls the "width" of the search beam during decoding.

* **Higher number (e.g., 5):** The model explores more potential sentence structures to find the most likely one. More accurate, but slower.
* **Lower number (e.g., 1-3):** The model makes quicker decisions. Faster, but might miss nuance in complex sentences.

---

## 🎙️ Voice Activity Detection (VAD)

Scribble uses VAD to detect *when* someone is speaking versus when there is silence. This prevents the model from trying to transcribe background noise or silence (which often leads to "hallucinations" like repeated phrases).

### `WHISPER_VAD_METHOD`

**Default:** `pyannote`
**Example:** `silero`

The algorithm used to detect speech.

* `silero`: Extremely fast and lightweight. Excellent for most standard voice recordings.
* `pyannote`: Generally more accurate but heavier.

### `WHISPER_VAD_ONSET`

**Default:** `0.5`

The "Start Talking" threshold.

* Value is between `0` and `1`.
* A **higher** value (e.g., 0.8) makes the AI strict; it waits for loud/clear speech to start recording.
* A **lower** value (e.g., 0.3) makes it sensitive; it might trigger on breathing or chair squeaks.

### `WHISPER_VAD_OFFSET`

**Default:** `0.363`

The "Stop Talking" threshold.

* Value is between `0` and `1`.
* Determines how quiet the audio must get before the system decides the person has stopped speaking. If your transcripts are cutting off the last word of sentences, lower this value. If your transcripts have too much silence/noise at the end of lines, raise this value.