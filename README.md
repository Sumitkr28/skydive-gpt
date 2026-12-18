# Skydive GPT

A one-click Windows setup for [Freefall](https://github.com/walidboulanouar/freefall), the open-source voice and
screen agent, running on Google Gemini (free tier works).

> Freefall's Windows build is a **preview**: it plans each task on your real screen and shows what it would do, but it
> does not click or type yet. Esc twice stops everything.

## Setup (Windows 10/11, x64)

1. Download `Freefall-windows-x64.msi` and `SHA256SUMS` from Freefall's
   [latest release](https://github.com/walidboulanouar/freefall/releases/latest) into a `download\` folder here, and
   check the file:
   ```powershell
   (Get-FileHash .\download\Freefall-windows-x64.msi -Algorithm SHA256).Hash   # must match the line in SHA256SUMS
   ```
2. Unpack it into `app\` (no system-wide install, no admin):
   ```powershell
   msiexec /a "$PWD\download\Freefall-windows-x64.msi" /qn TARGETDIR="$PWD\app"
   ```
3. Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), copy `.env.example` to `.env`
   and paste the key there. `.env` is git-ignored: never commit it.
4. Double-click **`Skydive GPT.cmd`**, then type what you want done.

## What's here

| File | What it does |
|---|---|
| `Skydive GPT.cmd` | Freefall's own Windows launcher, changed to load the key from `.env` (for this window only, never system-wide) and to start the brain with `freefall.toml` |
| `freefall.toml` | The planner model (`gemini:gemini-3.1-flash-lite`) and the offline decision checker (no extra API calls) |
| `.env.example` | Where your key goes (as `.env`) |

## What leaves your computer

While a task runs, your screen and the task text go to Google (the planner), and to nothing else. Windows draws a
yellow border around what is shared. See Freefall's
[What leaves your computer](https://github.com/walidboulanouar/freefall#what-leaves-your-computer).

## Credits

Freefall is © its authors, MIT licensed (`LICENSE-freefall.txt`). `Skydive GPT.cmd` is based on Freefall's
`freefall.cmd`.
