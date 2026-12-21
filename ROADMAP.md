# Roadmap

Erindi is a work in progress. This list tracks what exists and what comes next.

## Done in 0.0.1

- [x] Tray app, single instance, aurora overlay with a transcript bubble.
- [x] Two hotkeys: hold to talk, and toggle with a silence endpoint.
- [x] Local speech recognition: Parakeet TDT via sherpa-onnx, Silero VAD, live transcript.
- [x] Dictionary of replacements applied to the transcript.
- [x] Headless Claude Code runs with a permission mode and whole-process-tree cancel.
- [x] Click the finished bubble to open the session with `claude --resume` in Windows Terminal.
- [x] Settings: project folder, model, hotkeys, microphone, silence length.
- [x] CI checks on pull requests and a Windows build published as the `latest` pre-release on every merge into `main`.

## Next

### Working with agents

- [x] **Continue the session.** Utterances continue the active Claude session by default. A session setting (continue, continue if recent, always new), a "new session" hotkey or the spoken "new session" command choose otherwise.
- [x] **Session history.** A Sessions page lists sessions started from Erindi with what was said, the folder and the session ID. Each one opens in a terminal, becomes the active session for the next utterance, or is deleted from the list.
- [x] **Voice commands.** New session, open in terminal and cancel, each with a hotkey and editable regex patterns on a Commands tab; commands count only at the start or end of a phrase.
- [x] **Commands in your own words.** A local model (Qwen2.5-3B on llama.cpp Vulkan) recognises commands the patterns miss; it never changes the text that reaches the agent.
- [x] **Codex.** Codex runs next to Claude Code: a default agent in Settings, a spoken agent name for a new session, and the agent, model and permission of each session on the Sessions tab.
- [x] **Pi.** Pi runs next to Claude Code and Codex: a default agent in Settings, the spoken "pi" for a new session, models from `pi --list-models`, and its sessions on the Sessions tab.
- [x] **Local model.** Any OpenAI-compatible server, such as LM Studio or Ollama, works as an agent: replies stream into the bubble and the conversation continues by voice.
- [ ] **Several saved model connections.** Keep more than one OpenAI-compatible server, each with its own name, address, key and model.
- [ ] **Trim long conversations.** Drop the oldest turns of a local model session to fit the model's context.
- [ ] **More voice commands.** Switch the project folder by name.
- [x] **Browse for the project folder.** A Browse button next to the project folder field opens the system folder picker.
- [x] **Installed agents only.** Erindi checks which supported agents are installed and lists only those in the agent picker: the built-in agents first, then custom agents once they arrive.
- [ ] **Keep the agent running.** Each phrase now starts a new agent process that resumes the session. Keep one process open and stream phrases into it, such as Claude's `--input-format stream-json`, so a phrase does not wait for the agent to start.
- [ ] **Unload the command model** after idle time, for machines short on memory.
- [ ] **Command model endpoints.** Cloud, Ollama and LM Studio by address and API key.
- [ ] **Prompt cleanup, revisited.** Remove fillers, stutters and repeats with deterministic rules, with no model involved. False starts need a model. Rewriting dictation with a 3B model translated and dropped sentences, so a larger model is an opt-in step on top of the rules. Keep technical terms, paths and identifiers as spoken. The raw transcript is stored before cleanup, so the original phrase can always be restored.
- [ ] **Compact dictation for agents.** Add an optional mode that uses a small local model to turn dictation into the shortest prompt that preserves the user's intent, requirements, constraints and relevant context. Give the model a dedicated system prompt that keeps the original language and preserves paths, identifiers and quoted text verbatim. Keep the original transcript available for resending. Test how many input tokens agents save and whether they still follow the same instructions, including on technical dictation.
- [ ] **Provider, model, permission mode.** Pick a provider, then choose from its available models and permission modes instead of typing a model name.
- [ ] **Orca and other orchestrators.** Hand tasks to the locally installed Orca and similar agent orchestrators.
- [ ] **Plugin system.** Users add their own agents and customize Erindi through plugins, beyond the agents built into the app.
- [ ] **Agent install guide.** When an agent's CLI is missing, show the minimal install steps for that agent on the user's system.
- [ ] **Agent Client Protocol.** Talk to every agent through ACP, a shared protocol between editors and agents, instead of parsing each CLI's own output. Weigh it against Codex app-server, Codex's own JSON-RPC interface.
- [ ] **MCP server for Notes and Sessions.** Agents list, search and read the Notes tab and past sessions over MCP. Off by default and read-only.
- [ ] **Screen context.** A phrase can carry the selected text, the clipboard and the text of the focused window to the agent. Off by default. Nothing is read while a password field is active, and clipboard content that a password manager marks as concealed is skipped.
- [ ] **Computer control (later).** An "Allow computer control" checkbox lets agents click and type in other apps. A short warning hint appears under it; the same hint appears when `bypassPermissions` is selected.

### Voice and models

- [x] **Model downloads.** Speech and command models install from Settings with progress and hash checks.
- [ ] **Acceleration, picked automatically.** Detect the hardware and run speech, command and text-to-speech models on the fastest backend it has: CUDA on NVIDIA, Metal or Core ML on Apple silicon, DirectML or Vulkan on other GPUs, CPU otherwise. Settings show the backend in use and allow Auto, GPU or CPU. Today speech recognition runs on the CPU and the command model on Vulkan (Windows) or Metal (macOS). Apple silicon ships first.
- [ ] **Model picker.** Choose among several speech and command models, with Hugging Face search. Whisper joins the speech models. A custom OpenAI-compatible endpoint can recognize speech too.
- [ ] **EmbeddingGemma 2 speech recognition.** Try Google's open multimodal embedding model `google/embeddinggemma-2` (740M parameters, 300M of them the audio encoder) as a speech-to-text model: decode the transcript straight from its shared audio and text embedding space. A known approach keeps the audio encoder as is, trains a small reader that maps audio slices to the nearest of ~229,000 English words, and adds punctuation with a tiny extra model. On a base M3 MacBook Air it transcribes an hour of audio in 12.6 seconds (288× real time) at about 5% word error rate, against 2–3% for leading speech models. The base model understands 100+ languages, but that reader knows English only, so Russian needs a reader trained on Russian speech with a Russian word list. Unsloth's audio fine-tuning notebook is a starting point for training it. Unsloth's GGUF for llama.cpp covers text only, so the audio encoder needs another runtime. Measure speed and accuracy against Parakeet TDT on the same machine, and add it to the model picker if it holds up.
- [ ] **Read answers aloud.** A neural text-to-speech model reads each agent's answer in natural-sounding speech, not the flat system voice.
- [ ] **Speak while the agent writes.** Text-to-speech starts on the answer's first sentence while the agent is still writing the rest.
- [ ] **Voice picker.** Choose the voice that reads the answers.
- [ ] **Text-to-speech model picker.** Choose the model that speaks the answers, local or cloud.
- [ ] **Voices tab.** A bank of voices: the list of available and cloned voices, with Voice cloning as a section of the tab.
- [ ] **Voice sharing.** Export a voice from the Voices tab as one file and import it on another machine, to share it or back it up. The file holds the voice's samples, model and settings; which agent uses it stays local.
- [ ] **A voice per agent.** Assign a voice from the Voices tab to each agent, so the speaker is clear by ear.
- [ ] **Voice cloning.** Create a voice for the Voices bank from the user's own speech. The voice cloning section records a first sample even with Captures off: the user reads a prepared text of about 15 seconds that covers the voice well. With Captures on, saved recordings become extra samples for a closer voice. Needs a text-to-speech model that clones, such as Qwen3-TTS or Chatterbox.
- [ ] **Captures.** An opt-in setting, off by default, keeps each recording's audio next to its transcript, since audio fills the disk and text barely does. Saved audio can be replayed, re-transcribed with another model later or sent again.
- [ ] **Learn from corrections.** Fix a misheard word in a past phrase, and Erindi offers to add the fix to the Dictionary, so the word is right next time.
- [ ] **Paralinguistic tags.** An opt-in mode keeps tags such as laughter, sighs and emotion in the transcript. Off by default, since agents rarely need them; voice answers can use them to sound right. Needs a speech model that emits them, such as SenseVoice.

### Call transcription and Notes

- [ ] **Teams and Slack PoC.** Transcribe voice and video calls in Microsoft Teams and Slack, capturing both the user's microphone and the other participants' audio. Evaluate OS audio capture/loopback, per-app capture and app integrations before choosing an approach. Remove the other side's speech that the microphone picks up from the speakers. Recording starts as soon as the user starts it or accepts the offer from Call detection; audio captured while the speech model loads is transcribed once the model is ready. When recording starts, Erindi reminds the user to tell the other participants.
- [ ] **Google Meet.** Extend call transcription to Google Meet after the Teams and Slack PoC.
- [ ] **Discord.** Add Discord after Google Meet, then extend support to other apps with voice input and output.
- [ ] **Call detection.** When a call starts in a supported app, Erindi offers to record it. The offer appears once per call and goes away after 30 seconds. Nothing is recorded before the user accepts.
- [ ] **Speaker separation.** Detect speaker turns and label speakers consistently throughout a call; use participant names when available. Speaker names can be set by hand. Remembering a named voice is opt-in: its voice profile stays on this computer and can be deleted at any time.
- [ ] **Transcript cleanup.** Remove filler words such as "uh", "um", "ээ", "ну" and "типа" while preserving meaning and speaker attribution. Keep the original transcript alongside the cleaned version.
- [ ] **Notes tab.** Store call transcripts in a separate Notes tab, with the call's date, source app and speaker labels; open and review the original or cleaned transcript.
- [ ] **Export notes.** Export a note as Markdown or to an Obsidian vault.
- [ ] **Send a note to an agent.** Send a transcript straight from Notes to the selected agent with an instruction, such as summarizing the call, extracting action items or processing its contents.
- [ ] **Local summary before sending.** Optionally summarize the completed dialogue with a local model before sending it to an agent. Keep the summary in Notes alongside the original and cleaned transcripts, and choose whether the agent receives the summary, the full dialogue or both.
- [ ] **Call automations.** Configure a workflow that runs when a call ends and its transcript is ready: clean up the dialogue, optionally summarize it locally, save it in Notes and automatically send it to a chosen agent with a saved instruction and project folder. Make this workflow available from the Teams and Slack PoC.

### Controls

- [x] **Hotkey recorder.** Click the field and press the combination, as in games.
- [x] **Hotkey gestures.** One talk key: hold to talk, double-press for hands-free, press once to cancel.
- [ ] **Mouse buttons as hotkeys.** Needs a low-level input hook; the current global shortcut plugin handles keyboard keys only.
- [x] **Startup behavior.** Choose between opening Settings on launch and starting minimized to the tray.
- [x] **Launch at login.** A Settings toggle starts Erindi with the system.
- [ ] **First-run setup.** Detect GPU, VRAM and CPU, pick models and device, warn when cleanup would be slow; re-run when the hardware changes.
- [ ] **macOS permissions guide.** Walk through the Microphone, Accessibility and Input Monitoring grants, each with a link that opens its page in System Settings.
- [ ] **Dictate into any app.** Paste the transcript into the focused text field instead of sending it to an agent. The clipboard is restored only when the OS accessibility API shows the text reached the field. Otherwise the text stays on the clipboard in place of its earlier content, so a dictation is never lost.
- [ ] **Pause media while talking.** Music and video pause while the microphone is open, in hold-to-talk and hands-free, and resume when it closes. Erindi resumes only the media it paused.
- [x] **Tray click.** Clicking or double-clicking the tray icon opens the window.

### UI and UX

- [x] **Overlay bubble.** The aurora moved into a small bubble: a thin strip shows the microphone, rails beside each phrase show its state, and a bottom row shows the microphone and the running work.
- [x] **Listening mode and phrase queue.** Hands-free keeps listening after each pause; phrases said while the agent works wait in a queue and run one by one.
- [ ] **Speaking in the bubble.** No speech plays in the background unseen: while an agent speaks, the bubble stays up for the whole reply. It shows the agent's icon, the voice name, the answer text and bars that follow the audio.
- [ ] **Redesign.** Modern look, dark by default, with accent colors.
- [ ] **Themes.** Light, dark and system modes, with main colors set as hex codes.
- [ ] **Native UI on GPUI.** Move the window and the overlay from the Tauri WebView and Preact to GPUI, the Rust UI framework behind the Zed editor, as Anarlog is doing. Anarlog reports a macOS cold launch of 249 ms instead of 4.4 s and 52 MiB of idle memory instead of 985 MiB. Start with the overlay bubble as a separate proof of concept next to the current UI, and switch only once it matches on Windows and macOS: tray, global hotkeys, text input, accessibility and localization. GPUI is pinned to a Zed commit and needs a newer Rust toolchain, so it gets its own workspace. The Redesign and Themes items can land on GPUI instead of being built twice.
- [x] **Dictionary tab.** Move the dictionary to its own tab; the main page keeps only what matters most.
- [x] **Branding.** The name shows once, in the window title and the sidebar header.
- [x] **Logo.** Three normal-distribution peaks in the aurora stage colors: green, orange and blue with lilac joins.
- [x] **Logo order.** Blue on the left as the start, orange in the middle, green on the right as the result.
- [x] **Form saving.** One Save button for the whole form (keep it).
- [x] **App version.** The window shows the app version in its bottom-left corner.
- [ ] **Localization.** English interface by default, with infrastructure for more interface and speech languages.

### Platforms

- [x] **macOS build** for Apple silicon and Intel, macOS 15 or later.
- [ ] Intel macOS builds move to cross-compiling on Apple silicon when GitHub retires the `macos-15-intel` runner (August 2027).

### Website and videos

- [ ] **README demo.** A short GIF under the README header, recorded from the real app: the tabs and the overlay while someone talks.
- [ ] **Landing page.** A site that presents Erindi, with a download link to the releases.
- [ ] **Feature videos.** Automatically recorded short videos for the main features only, such as talking to Claude, voice commands and sessions, shown on the landing page.
- [ ] **Performance benchmark.** Measure Erindi against other voice tools on key tasks: speed first, such as the time from the end of speech to the transcript and to the agent start, then recognition accuracy, shown honestly even where Erindi is slightly behind. Keep the numbers over releases and show them in the README and on the landing page, together with the methodology: hardware, audio set, tool versions, how each number is measured and how to reproduce it.

## From the original plan

- [ ] Adapters for Gemini, then Copilot, Qwen and Kimi.
- [x] **Cursor.** Cursor Agent runs next to Claude Code, Codex and Pi through its CLI, and only in a folder Cursor trusts.
- [ ] HTTP providers: OpenAI-compatible APIs, Ollama, OpenRouter.
- [ ] API keys stored in the OS keychain.
- [ ] Wake word activation, as a second way to start a recording next to the hotkeys.
- [ ] MSI installer for Windows through the Tauri bundler, with `llama/` as a bundled resource.
- [ ] Signed installers and macOS notarization.
- [ ] **Auto-update.** Erindi checks the GitHub releases for a newer signed version, downloads it and installs it on restart, so nobody follows the install guide again.
- [ ] Modifier-only hotkeys.
- [ ] Update GitHub Actions versions that still target Node.js 20.
