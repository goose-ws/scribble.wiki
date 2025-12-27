This guide walks you through setting up Scribble from scratch. We will cover installing the software, preparing your Discord server, and getting your AI keys.

## 🐳 Phase 1: Server Setup (Docker)

**This is the most critical step.** We are starting here because Scribble requires a computer or server with **[Docker](https://www.docker.com/)** and **[Docker Compose](https://docs.docker.com/compose/)** installed.

### 1. Create the Folder Structure

Create a new folder for your project (e.g., `scribble`). Inside, you need to create two files.

**File 1**: `prompt.txt`
Create a text file named `prompt.txt`. This contains the instructions for the AI. You can check out [the sample prompt](https://github.com/goose-ws/scribble/blob/main/prompt.txt) for an example.

* *Tip:* Include the real names of your players and their character names so the AI knows who is who.
* *Example:* "Act as a Scribe. Summarize the session. The players are Kyle (DM), Eric (Malakor), and Josh (Ragtag)..."

**File 2**: `docker-compose.yaml`
Create a `docker-compose.yaml` file, based on the [sample compose file](https://github.com/goose-ws/scribble/blob/main/docker-compose.yaml) provided. If you already have a compose file, you can just add the relevant blocks.

### 2. Configure the Variables

Open your `docker-compose.yaml`. You will need to edit (at a minimum) the following variables.
*(Note: You will obtain the API Key and Webhook URL in Phases 2 and 3 below).*

1. **`LLM_PROVIDER`**: Your LLM AI provider (`google`, `anthropic`, `openai`, or `ollama`).
2. **`LLM_API_KEY`**: Paste the key you will get in **Phase 3**.
3. **`LLM_MODEL`**: The model codename you wish you use (e.g. If using the provider `google`, you could use the model `gemini-2.5-flash`).
4. **`DISCORD_WEBHOOK`**: Paste the URL you will get in **Phase 2**.
5. **`WEB_PASSWORD`**: Set a password for the web UI (This is what you'll use to log in to the web interface).
6. **`WEB_COOKIE_KEY`**: Set a random string for your session key (You don't need to know or memorize this, we just need it to be a persistent value).
7. **`OUTPUT_VERBOSITY`**: This defines how loud you want scribble's logs to be. Options: `1` (Errors only), `2` (Errors + Warnings), `3` (Info), `4` (Verbose).
8. **Advanced Tuning:** If you want to change how the transcription works (speed vs accuracy), refer to the [WhisperX Config Options Wiki](https://github.com/goose-ws/scribble/wiki/Config-options-for-whisperx).

---

## 📋 Phase 2: Discord Setup

Now that the server is ready, we need to prepare Discord to record audio and receive the summaries.

### 1. Invite Craig (The Recording Bot)

Scribble is designed to process recordings from **Craig**, a free and open-source recording bot for Discord.

1. Go to the [Craig Bot Website](https://craig.chat/home/).
2. Click **"Invite Craig to your Discord Server"**.
3. Select your server and authorize the bot.

### 2. How to Record & Download

1. Join a Voice Channel.
2. Type `/join` (or the appropriate Craig command) to summon Craig.
3. When your session is done, press "Stop Recording" in the Craig DM or use the stop command.
4. Craig will DM you a download link.
5. **Crucial:** On the download page, choose **FLAC (Multi-track)**. This will give you a `.zip` file. **Do not unzip it.** Scribble eats the raw zip file.

### 3. Create a Forum Channel

Scribble posts summaries to a Discord **Forum Channel**. This allows each session to be its own neat "thread" rather than cluttering a single chat stream.

1. Right-click on your Discord server sidebar  **Create Channel**.
2. Select **Forum**. Name it something like `#session-recaps`.
3. *(Optional)* Set the layout to "List View" for a cleaner look.

### 4. Create the Webhook

This is the "address" Scribble uses to mail the summary to your channel.

1. Right-click your new Forum Channel  **Edit Channel**.
2. Go to **Integrations**  **Webhooks**.
3. Click **New Webhook**.
4. Name it "Scribble Bot" (or whatever you like; you can give it a picture as well).
5. Click **Copy Webhook URL**.
6. **Save this URL!** You need to paste this into your `docker-compose.yaml` from **Phase 1**.

---

## 🔑 Phase 3: AI Keys

Scribble needs a "brain" to read your transcript and write the summary.

* **Action:** You need to get an API Key from Google (Free), OpenAI, or Anthropic.
* **Guide:** Please read the [LLM AI Providers Wiki Page](https://github.com/goose-ws/scribble/wiki/LLM-AI-Providers) for instructions on how to get these keys and the differences between them.
* **Next Step:** Once you have the key, paste it into the `LLM_API_KEY` field in your `docker-compose.yaml` from **Phase 1**. Additionally, be sure to update your `LLM_PROVIDER` and `LLM_MODEL` accordingly.

---

## 🚀 Phase 4: Launch & Use

### 1. Start the Container

Open your terminal (or command prompt) inside your `scribble` folder and run:

```bash
docker compose up -d

```

Scribble will download the necessary files (this may take a moment, the speech-to-text models are large) and start running.

### 2. Access the Interface

Open your web browser and go to:
`http://YOUR_SERVER_IP:12345`

### 3. Process a Session

1. You will see an upload screen.
2. Drag and drop the **Craig .zip file** (from **Phase 2**) into the box.
3. Click Upload.
4. **Wait.** Processing is a two step process that can take some time:
* *Step 1 (Transcribing):* ~5-30 minutes **per user**, depending on audio length and available system resources (RAM, CPU Speed).
* *Step 2 (Summarizing):* ~10-60 seconds.

If you want to see what Scribble is doing, the easiest way is to check the logs via `docker logs scribble` (or `docker logs scribble -f` if you want to continuously follow the logs).

Once finished, Scribble will automatically post the recap to your Discord Forum!