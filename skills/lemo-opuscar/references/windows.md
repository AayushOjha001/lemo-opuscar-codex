# Windows production commands

Set the library path at the start of each PowerShell invocation that runs film tools. Install FFmpeg on your PATH. The optional local runtime block also supports the original Windows layout.

```powershell
$LIB = $env:LEMO_OPUSCAR_HOME
if (-not $LIB) {
    $LIB = 'C:/plugins/lemo-opuscar'
    if (-not (Test-Path -LiteralPath "$LIB/core/render")) {
        $LIB = Join-Path $env:USERPROFILE 'lemo-opuscar'
    }
}
$env:LEMO_OPUSCAR_HOME = $LIB
$env:Path = "$LIB/.venv/Scripts;C:/Program Files/Git/bin;$env:USERPROFILE/.local/bin;$env:Path"
$lemoRuntime = 'C:/plugins/lemo-runtime'
if (Test-Path -LiteralPath "$lemoRuntime/ffmpeg-9.1-essentials_build/bin") {
    $env:Path = "$lemoRuntime/ffmpeg-9.1-essentials_build/bin;$env:Path"
}
if (-not $env:PLAYWRIGHT_BROWSERS_PATH -and (Test-Path -LiteralPath "$lemoRuntime/playwright")) {
    $env:PLAYWRIGHT_BROWSERS_PATH = "$lemoRuntime/playwright"
}
if (-not $env:UV_CACHE_DIR -and (Test-Path -LiteralPath "$lemoRuntime/uv-cache")) {
    $env:UV_CACHE_DIR = "$lemoRuntime/uv-cache"
}
if (-not $env:UV_PYTHON_INSTALL_DIR -and (Test-Path -LiteralPath "$lemoRuntime/python")) {
    $env:UV_PYTHON_INSTALL_DIR = "$lemoRuntime/python"
}
$env:PYTHONUTF8 = '1'
$env:PYTHONIOENCODING = 'utf-8'
```

Create `<project>/out` if you need to write files there before rendering.

```powershell
$project = 'C:/path/to/film-project'
Set-Location -LiteralPath $LIB
node core/render/still.mjs $project 0.5 2 --size 960x540
node core/render/video.mjs $project --fps 24 --out "$project/out/picture.mp4"
& "$LIB/.venv/Scripts/python.exe" "$LIB/core/render/srt.py" "$project/cues.json" "$project/out/subtitles.srt"
bash.exe core/render/mux.sh "$project/out/picture.mp4" "$project/out/mix.wav" "$project/out/film.mp4" 24 0
ffprobe -v error -show_entries format=duration:stream=codec_type,codec_name "$project/out/film.mp4"
```

To check the upstream package tiers, run `bash.exe plugin/skills/lemo-opuscar/scripts/setup.sh` from `$LIB` after loading the environment. Run the same command with `deps` if the core dependencies need refreshing. Pass `deps voice` for Kokoro and speech verification, or `deps music` if the score uses the plucked-string model. These optional tiers can download packages and models. For HDRIs or sampled instruments see `tools/fetch.sh` in `core/README.md`. Render with `LEMO_ANGLE=swiftshader` if the GPU backend drops a WebGL context. For a film with no audio, deliver the rendered picture MP4 directly.
