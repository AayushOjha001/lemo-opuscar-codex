# Lemo-Opuscar for Codex and Claude Code

The Codex and Claude Code plugins both use the [Lemo-Opuscar rendering library](https://github.com/lemomo-ai/lemo-opuscar) and share two custom animation styles.

- **Pastelboard** uses layered dry-pastel illustrations for narrated stories. It includes direction for recurring characters, visuals timed to narration, natural pauses with continuous animation and ambience, music, and subtitles.
- **StickVerse Style** uses expressive 2D stick figures, layered scenes, quick visual changes, and silent speech bubbles. It defaults to vertical video for Shorts and Reels.

## Install in Claude Code

Run these commands inside a Claude Code session:

```text
/plugin marketplace add AayushOjha001/lemo-opuscar-codex
/plugin install lemo-opuscar-styles@aayush-animation
```

Restart the session if Claude Code prompts you to reload. Try `/lemo-opuscar-styles:pastelboard` or `/lemo-opuscar-styles:stickverse-style` followed by your topic. The custom plugin uses its own command namespace and can sit alongside the original Lemo-Opuscar Claude plugin.

See the [Claude Code plugin installation guide](https://code.claude.com/docs/en/discover-plugins) for marketplace commands.

## Install in Codex on Windows

Clone the companion repo in Git Bash:

```bash
mkdir -p /c/plugins
git clone https://github.com/AayushOjha001/lemo-opuscar-codex.git /c/plugins/lemo-opuscar-codex
```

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

## Set up the renderer

Both clients can use the same upstream checkout. If you already use the original Claude plugin, the checkout may be at `~/lemo-opuscar`. Set `LEMO_OPUSCAR_HOME` for a custom location. Install Git, Node.js 20 or later, Python 3.11 or later (or uv), and FFmpeg with `ffmpeg` and `ffprobe` on your PATH.

For a fresh checkout, run the following in Git Bash on Windows or a shell on macOS or Linux:

```bash
git clone https://github.com/lemomo-ai/lemo-opuscar.git "$HOME/lemo-opuscar"
cd "$HOME/lemo-opuscar"
LEMO_OPUSCAR_HOME="$PWD" bash plugin/skills/lemo-opuscar/scripts/setup.sh deps
```

For an existing checkout, open it and run the final command there. This also works with a checkout in `C:/plugins/lemo-opuscar`.

## Use a style

Try “Use Pastelboard to make a five-minute animated story about how lighthouses worked before electricity” or “Use StickVerse Style to make a 60-second vertical explainer on why ships float.”

For Windows commands and optional voice and music dependencies, see the [rendering notes](skills/lemo-opuscar/references/windows.md).

## Credits

The rendering library is [Lemo-Opuscar by Lemomo (LemoLab)](https://github.com/lemomo-ai/lemo-opuscar). Follow the [upstream license](https://github.com/lemomo-ai/lemo-opuscar/blob/main/LICENSE) for upstream material.
