# Lemo-Opuscar for Codex

This Codex companion plugin adds two animation styles to the [Lemo-Opuscar rendering library](https://github.com/lemomo-ai/lemo-opuscar).

- **Pastelboard** uses layered dry-pastel illustrations for narrated stories. It includes direction for recurring characters, visuals timed to narration, natural pauses with continuous animation and ambience, music, and subtitles.
- **StickVerse Style** uses expressive 2D stick figures, layered scenes, quick visual changes, and silent speech bubbles. It defaults to vertical video for Shorts and Reels.

## Set up on Windows

Install Git for Windows, Node.js 20 or later, Python 3.11 or later (or uv), and FFmpeg with `ffmpeg` and `ffprobe` on your PATH. Sign in to GitHub with an account that has access to this repo.

Open Git Bash from a writable folder and run:

```bash
mkdir -p /c/plugins
git clone https://github.com/lemomo-ai/lemo-opuscar.git /c/plugins/lemo-opuscar
git clone https://github.com/AayushOjha001/lemo-opuscar-codex.git /c/plugins/lemo-opuscar-codex
cd /c/plugins/lemo-opuscar
LEMO_OPUSCAR_HOME="$PWD" bash plugin/skills/lemo-opuscar/scripts/setup.sh deps
```

If you already have a Lemo-Opuscar checkout at that location, use it and run the dependency setup there.

To use the bundled skills directly, copy the three folders in [skills/](skills/) into your personal Codex skills directory. On Windows, run this in PowerShell for a fresh installation:

```powershell
$skillRoot = Join-Path $env:USERPROFILE '.agents/skills'
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
foreach ($skill in 'lemo-opuscar', 'pastelboard', 'stickverse-style') {
    $target = Join-Path $skillRoot $skill
    if (Test-Path -LiteralPath $target) {
        Write-Host "Already installed at $target. Review it before replacing it."
        continue
    }
    Copy-Item -LiteralPath "C:/plugins/lemo-opuscar-codex/skills/$skill" -Destination $target -Recurse
}
```

Restart Codex to discover the skills. The repo also includes a [Codex plugin manifest](.codex-plugin/plugin.json) for local plugin setups.

## Use a style

Try “Use Pastelboard to make a five-minute animated story about how lighthouses worked before electricity” or “Use StickVerse Style to make a 60-second vertical explainer on why ships float.”

For Windows commands and optional voice and music dependencies, see the [rendering notes](skills/lemo-opuscar/references/windows.md).

## Credits

The rendering library is [Lemo-Opuscar by Lemomo (LemoLab)](https://github.com/lemomo-ai/lemo-opuscar). Follow the [upstream license](https://github.com/lemomo-ai/lemo-opuscar/blob/main/LICENSE) for upstream material.
