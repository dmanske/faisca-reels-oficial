# Faísca Reels

**A Reels in the format of one that worked, with your own script.** A Claude Code skill that copies the *format*
(structure, pacing, cuts, screens, captions and animations) and writes a brand-new script about your topic.

> Copy the format, not the content: the skill never copies anyone's speech, on-screen text or video.

<!-- vídeo de demonstração aqui -->
> 🎬 Demo video: coming soon.

<p align="center"><img src="assets/faisca.svg" alt="Faísca, the mascot" width="120"></p>

[Versão em português](README.md)

> The skill talks to the user in Brazilian Portuguese by default. Ask it to switch if you want another language.

## Install in one command

If you already have Claude Code:

```bash
npx skills add dmanske/faisca-reels-oficial
```

Then open Claude Code and type `/faisca-reels`.

## Full installer (Mac or Windows)

For people starting from scratch (installs Claude Code, ffmpeg, Higgsfield, HyperFrames, editonny and the skill):

1. Download this repository (green **Code** button, **Download ZIP**) and put the folder in **Documents**, or run
   `gh repo clone dmanske/faisca-reels-oficial ~/Documents/faisca-reels-oficial`.
2. **Mac:** open Terminal, enter the folder and run `bash instalar/instalar-mac.sh`. Guide: [instalar/INSTALAR-MAC.md](instalar/INSTALAR-MAC.md) (Portuguese).
3. **Windows:** `powershell -ExecutionPolicy Bypass -File instalar\instalar-windows.ps1`. Guide (Windows part untested): [instalar/INSTALAR-WINDOWS.md](instalar/INSTALAR-WINDOWS.md) (Portuguese).
4. Sign in once: `claude`, `higgsfield auth login`, and store your ElevenLabs key with
   `instalar/guardar-chave-elevenlabs.sh` (or `.ps1`). The key never leaves your computer.

Beginner guide (Portuguese): [docs/COMO-USAR.md](docs/COMO-USAR.md).

## How to use (ready-made prompts)

```text
/faisca-reels
Make a Reels in the format of this one: ~/Downloads/Instagram/<profile>/<file>.mp4, with a new script about my bakery.
Show the preview before spending credits.
Show the free draft video, with numbered variations.
I liked number 02.
Show me the cost.
Go ahead and generate.
```

The path, in six steps:

1. **Breaks down** the reference into scenes (cut timing, screen type, captions).
2. **Writes a new script** about your topic.
3. **Tabbed preview** (Framing, Captions, Elements, Sound, Cost), approved tab by tab.
4. **Free draft video**: still photo of the presenter with a slow zoom, voice, screens and captions, in numbered
   variations (`01_`, `02_`) so you can pick.
5. Only then: **generates the presenter speaking** (Higgsfield Wan 3.0, 480p) and **assembles** it (HyperFrames).
6. **Checks** (frames, loudness near -14 LUFS with peak under -1, music 12 to 15 dB below the voice, transcript of the
   finished video) and delivers.

## How much it costs

Prices change; check each service's site.

- **Higgsfield** (presenter speaking, Wan 3.0 at 480p): about **0.75 credit per second**. Example: a 40 s Reels with
  her speaking only at the start and the end (about 16 s) costs **about 12 credits**. Her photo, about 2 credits.
- **Google Flow** (another way to make the presenter, Omni 1.2): about **3 credits per second** at 720p, a third of
  that at 360p; photos are free. The voice is the video's own.
- **ElevenLabs** (voice): billed in characters. A 40 s Reels is about **650 characters**.
- **Claude Code:** your Claude plan.
- **Everything else is local and free:** transcribing, breakdown, draft, preview, sound checks, assembly, captions.

The skill always shows the cost before generating and waits for your go-ahead.

## What it does and does not do

Does:
- Breaks down a reference's format and builds your video with the same rhythm.
- Writes a new script about your topic.
- Shows a preview and a draft before spending credits.
- Keeps the presenter in the same outfit for the whole video; captions and on-screen text with capital letters,
  punctuation and whole sentences.
- Checks loudness and lip sync.

Does not:
- **Copy anyone's speech, on-screen text or video.** The reference is only studied for its format.
- **Publish by itself.** You post.
- Use a real person's photo or voice without their permission.
- Show or store your keys anywhere except your own computer.

## Requirements

- Mac (tested) or Windows (untested), internet, about 10 GB free.
- Claude Code (a plan that includes it), an account at [Higgsfield](https://higgsfield.ai) and [ElevenLabs](https://elevenlabs.io).
- ffmpeg, Node 22 or newer and Python 3 (the installer handles them).
- Third-party skills the installer downloads: `editonny`, `hyperframes` and `higgsfield-*`.
- A voice: in ElevenLabs, pick one of the most used Portuguese voices in the voice library.

## What is in here

| Folder | Purpose |
| --- | --- |
| `skills/faisca-reels/` | the skill (`SKILL.md`) and templates (`modelos/`: draft generator, sound and caption checks, speech generation, and `flow/` for Google Flow videos) |
| `CLAUDE-video.md` | video rules Claude follows |
| `instalar/` | installers and guides for Mac and Windows |
| `docs/TUTORIAL.md` | step-by-step tutorial from zero (in Portuguese) |
| `docs/COMO-USAR.md` | guide for non-programmers |
| `assets/faisca.svg` | the mascot |

## Credits

Made by Daniel Manske (skill, templates, installers, guides and the Faísca mascot). The skill builds on the work of
these people and companies:

| Tool | By | Used for | License |
| --- | --- | --- | --- |
| [Claude Code](https://claude.com/claude-code) | Anthropic | Does all the work, by conversation | Anthropic product |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HeyGen | Builds the video (HTML screens rendered to video) | Apache-2.0 |
| [editonny](https://github.com/soumatheusgomes/editonny) | Matheus Gomes | Transcribes and edits video locally | MIT |
| [Higgsfield CLI](https://github.com/higgsfield-ai/cli) and [skills](https://github.com/higgsfield-ai/skills) | Higgsfield AI | Photo and talking presenter (Wan 3.0 model, offered by Higgsfield) | MIT (paid service) |
| [ElevenLabs](https://elevenlabs.io) | ElevenLabs | Voice | paid service |
| [Google Flow](https://labs.google/flow) | Google | Optional route: presenter (Omni) and photos (Nano Banana) | Google service |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) and the [Whisper](https://github.com/openai/whisper) model | ggml-org and OpenAI | Transcription with word timings | MIT |
| [FFmpeg](https://ffmpeg.org) | FFmpeg project | Cutting, measuring and joining sound and image | LGPL/GPL |
| [GSAP](https://gsap.com) | GreenSock (Webflow) | Screen animations | own license, free |
| [Inter](https://github.com/rsms/inter) | Rasmus Andersson | Font for screens and captions | OFL-1.1 |
| [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) | Georg Duffner and Octavio Pardo | Title font of theme A | OFL-1.1 |
| [skills](https://github.com/vercel-labs/skills) (`npx skills`) | Vercel Labs | One-command skill install | MIT |

The installer also uses [Homebrew](https://brew.sh), [Node.js](https://nodejs.org), [Python](https://www.python.org),
[uv](https://github.com/astral-sh/uv) (Astral), [Git](https://git-scm.com) and the [GitHub CLI](https://cli.github.com).
None of them is copied here: the installer downloads each one from its official source.

## License

[MIT](LICENSE).
