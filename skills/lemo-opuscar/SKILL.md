---
name: lemo-opuscar
description: Create or direct a code-rendered short film, promo, explainer, animation, or documentary using Lemo-Opuscar. Use for browsing its 99 styles, adapting or saving a style, and making a film from a library style or one of the user's own styles. 涵盖短片、动画、宣传片、纪录片和自定义风格。
---

# Lemo-Opuscar

When the user asks for **Pastelboard** or **Pastelboard Style**, read [the Pastelboard skill](../pastelboard/SKILL.md) before looking up a library style. Apply its production defaults to the requested brief.

When the user asks for **StickVerse Style** or **StickVerse**, read [the StickVerse Style skill](../stickverse-style/SKILL.md) before looking up a library style. Apply its defaults to the new topic and use this guide for production.

Find the upstream library (`$LIB`) using `LEMO_OPUSCAR_HOME` when set. Otherwise check whether the current repository is the upstream library, then look in `C:/plugins/lemo-opuscar` on Windows and in `~/lemo-opuscar`. The latter is also where the original Claude Code plugin may have installed it. To identify the library, check for `AGENTS.md` and `core/render/`. If it is missing, clone [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) into the user's agreed location. From the checkout, run `bash plugin/skills/lemo-opuscar/scripts/setup.sh` for a readiness check and `bash plugin/skills/lemo-opuscar/scripts/setup.sh deps` when core dependencies are needed.

Read the library's `AGENTS.md` for the production workflow and `styles/README.md` for style names and slugs. Use `MY-STYLES.md` for custom styles, `DIRECTOR.md` for treatment and delivery, `TECHNIQUE.md` for the production workflow, and `core/README.md` for tool arguments. Read only the guides relevant to the request. Once a style is selected from this plugin, use its style guidance with that production workflow.

- Follow the user's brief and language. Resolve their saved styles before the catalog. Offer a few relevant styles or the gallery when they want help choosing. Ask in chat for essential missing details, and pause for storyboard approval if the user requested that checkpoint.
- Work in a dedicated folder inside the user's project. Follow the chosen `STYLE.md`, write the treatment before reading demo source, and use the demo as a technique reference. For documentary styles, gather the footage or data before drafting the treatment. Keep library code and style definitions outside film outputs.
- For styles marked with `image-generation`, use an image-generation tool available in the current client or the user's supplied images when appropriate. The optional `core/image/gen_image.py` uses a signed-in Codex CLI as another route. For documentary inputs, use verified source material and record its sources.
- On Windows, use the environment assignments in [Windows production commands](references/windows.md) in each PowerShell invocation that renders or runs an upstream shell script. Use the project folder's absolute path for the renderer and `$LIB` as the working directory. In film pages use `/core/…` and `/node_modules/…` URLs.
- Deliver the verified MP4 and the requested source, subtitles, or review assets using the handoff in `DIRECTOR.md`. Check output duration and streams with `ffprobe` and review representative frames.
