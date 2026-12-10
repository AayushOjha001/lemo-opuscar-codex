---
name: lemo-opuscar
description: Create or direct a code-rendered short film, promo, explainer, animation, or documentary using Lemo-Opuscar. Use for browsing its 99 styles, adapting or saving a style, and making a film from a library style or one of the user's own styles. 涵盖短片、动画、宣传片、纪录片和自定义风格。
---

# Lemo-Opuscar

When the user asks for **Pastelboard** or **Pastelboard Style**, read [the Pastelboard skill](../pastelboard/SKILL.md) before looking up a library style. Apply its production defaults to the requested brief.

When the user asks for **StickVerse Style** or **StickVerse**, read [the StickVerse Style skill](../stickverse-style/SKILL.md) before looking up a library style. Apply its defaults to the new topic and use this guide for production.

Use `C:/plugins/lemo-opuscar` as the library (`$LIB`). Read its `AGENTS.md` for the production workflow and `styles/README.md` for style names and slugs. Use `MY-STYLES.md` for custom styles, `DIRECTOR.md` for treatment and delivery, `TECHNIQUE.md` for the production workflow, and `core/README.md` for tool arguments. Read only the guides relevant to the request. The full checkout already has each style's `STYLE.md` and any demo assets tracked upstream.

- Follow the user's brief and language. Resolve their saved styles before the catalog. Offer a few relevant styles or the gallery when they want help choosing. Ask in chat for essential missing details, and pause for storyboard approval if the user requested that checkpoint.
- Work in a dedicated folder inside the user's project. Follow the chosen `STYLE.md`, write the treatment before reading demo source, and use the demo as a technique reference. For documentary styles, gather the footage or data before drafting the treatment. Keep library code and style definitions outside film outputs.
- Use Codex's available image-generation tool for styles marked with `image-generation`, or use the user's supplied images when appropriate. The optional `core/image/gen_image.py` uses a signed-in Codex CLI as another route. For documentary inputs, use verified source material and record its sources.
- On Windows, use the environment assignments in [Windows production commands](references/windows.md) in each PowerShell invocation that renders or runs an upstream shell script. Use the project folder's absolute path for the renderer and `$LIB` as the working directory. In film pages use `/core/…` and `/node_modules/…` URLs.
- Deliver the verified MP4 and the requested source, subtitles, or review assets using the handoff in `DIRECTOR.md`. Check output duration and streams with `ffprobe` and review representative frames.
