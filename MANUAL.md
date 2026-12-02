# dtgen User Manual

> Last updated: 2026-12-02T15:59:41+08:00

`dtgen` is a wrapper for `draw-things-cli generate`:\
generation parameters are centralized in TOML files, the prompt and output path come from the command line (or the prompt is reconstructed from an image), and everything else (model resolution, recommended settings, the actual generation) is left to `draw-things-cli`.

## Installation and Directory Layout

- The tool itself is `dtgen` in this directory (single-file Python 3 script, requires Python 3.11+).\
  Its dependencies are the [text-to-image-prompt-enhancer](https://github.com/Wujidadi/text-to-image-prompt-enhancer) and [image-to-text-interrogator](https://github.com/Wujidadi/image-to-text-interrogator) packages, declared as PEP 723 inline script metadata at the top of the file and pinned to release tags;\
  the shebang runs the script through `uv run --script`, so [uv](https://docs.astral.sh/uv/) must be installed, and the first run resolves the dependencies into uv's cache (network access needed once).
- Symlink it into any directory on your `PATH` to run it from anywhere;\
  the script resolves the symlink by itself, so `parameters/` and `prompts/` always resolve to the tool's real directory.

```
dt-cli-wrapper/
├── dtgen                  # The tool itself
├── parameters/            # Parameter files (TOML)
│   └── example.toml       # Fully annotated example
└── prompts/               # Prompt files
    └── default.txt        # Optional; final fallback when no prompt is given
```

## Basic Usage

```sh
# Generate with the parameters in parameters/example.toml,
# output to the current directory
dtgen -P example -p "a red cube on a table"

# No parameter file: the model's recommended settings apply,
# and the model must be given via --model
dtgen -m flux_2_klein_4b_q6p.ckpt -p "a red cube on a table"

# Prompt from prompts/cube.txt, output into a directory
# (created automatically when missing, file auto-named)
dtgen -P example --prompt-file cube -o ~/Pictures/dt

# Image-to-image: -i sets the input image; denoising strength and related
# parameters live in the parameter file (e.g. strength in parameters/i2i.toml)
dtgen -P i2i -i input.png -p "studio portrait"

# Enhance the prompt with an LLM (local ollama by default) before generating
# (interactive: review the result, then generate, re-enhance, or quit)
dtgen -P example -p "一隻橘貓在窗台上睡覺" --enhance

# Enhance with a specific preset, or apply an ad-hoc instruction only
dtgen -P example -p "a fox in snow" -e ghibli-watercolor
dtgen -P example -p "a girl on a beach" -E "add a straw hat"

# Print the enhanced prompt and exit without generating
dtgen -p "a fox in snow" --enhance-only

# Reconstruct the prompt from an image with a vision LLM, review it, then generate
dtgen -P example -I reference.png

# Interrogate the img2img input itself, then restyle the result with the enhancer
dtgen -P i2i -i input.png -I --enhance ghibli-watercolor

# Print the reconstructed prompt and exit without generating
dtgen -I reference.png --interrogate-only

# Extra options after "--" are passed through to draw-things-cli
dtgen -P example -p "test" -- --terminal-image

# Print the full command that would run, without executing it
dtgen -P example -p "test" --dry-run
```

## Command-Line Options

| Option                      | Short | Description                                                    |
| --------------------------- | ----- | -------------------------------------------------------------- |
| `--parameter-file <f>`      | `-P`  | Parameter file                                                 |
| `--prompt <text>`           | `-p`  | Prompt text                                                    |
| `--prompt-file <f>`         | `-f`  | Prompt file                                                    |
| `--negative-prompt <t>`     | `-n`  | Negative prompt text                                           |
| `--negative-prompt-file`    | `-N`  | Negative prompt file                                           |
| `--image <path>`            | `-i`  | Input image for img2img                                        |
| `--enhance [<preset>]`      | `-e`  | Enhance the prompt via an LLM; default preset z-image          |
| `--enhance-instruction`     | `-E`  | Ad-hoc enhancement instruction; alone it means custom mode     |
| `--enhance-provider <p>`    | `-R`  | Provider profile from the prompt-enhancer config               |
| `--enhance-model <m>`       | `-M`  | Model name for the enhancement provider                        |
| `--enhance-language <l>`    | `-L`  | Output language of the enhanced prompt: en (default) or zh     |
| `--enhance-once`            |       | Enhance once and generate directly, no interactive loop        |
| `--enhance-only`            |       | Print the enhanced prompt to stdout, skip generation           |
| `--interrogate [<path>]`    | `-I`  | Reconstruct the prompt from an image; bare flag uses `--image` |
| `--interrogate-preset`      |       | image-interrogator preset; default faithful                    |
| `--interrogate-instruction` |       | Ad-hoc instruction appended to the interrogation preset        |
| `--interrogate-provider`    |       | Provider profile from the image-interrogator config            |
| `--interrogate-model`       |       | Model name for the interrogation provider                      |
| `--interrogate-language`    |       | Language of the reconstructed prompt: en (default) or zh       |
| `--interrogate-explicit`    |       | Describe adult and explicit elements accurately, not softened  |
| `--interrogate-once`        |       | Interrogate once and proceed, no interactive loop              |
| `--interrogate-only`        |       | Print the reconstructed prompt to stdout, skip generation      |
| `--model <model>`           | `-m`  | Model; overrides the parameter file; required without one      |
| `--size <WxH>`              |       | Output size, multiples of 64; overrides `width` / `height`     |
| `--seed <n>`                | `-s`  | Random seed; overrides the parameter file; random when omitted |
| `--output <dir>`            | `-o`  | Output directory; created when missing; default: current dir   |
| `--dry-run`                 |       | Print the command without executing it                         |
| Arguments after `--`        |       | Passed through to `draw-things-cli generate` verbatim          |

## Name Resolution Rules

`--parameter-file` and `--prompt-file` (including `--negative-prompt-file`) share the same rules:

- Values starting with `/`, `~`, `./` or `../` are treated as plain paths (absolute, or relative to the current working directory).
- Anything else is a name under `parameters/` or `prompts/`, subdirectories allowed:
  - When the last segment has no extension, the default extension (`.toml` / `.txt`) is appended —\
    `-P example` means `parameters/example.toml`, `-P zimage/portrait` means `parameters/zimage/portrait.toml`.
  - When the last segment has an extension, it is used as-is —\
    `--prompt-file foo.md` means `prompts/foo.md` (prompt files are not limited to `.txt`).

## Prompt Resolution Order

1. `--interrogate` (the prompt is reconstructed from the image; mutually exclusive with the next two)
2. `--prompt` (mutually exclusive with `--prompt-file`; giving both is an error)
3. `--prompt-file`
4. `prompt` in the parameter file
5. `prompts/default.txt`
6. Error when none of the above exists

`prompt_prefix` / `prompt_suffix` from the parameter file are joined to the final prompt with `, ` —\
a suitable place for LoRA trigger words or fixed quality terms.\
The negative prompt follows the same order (command line over parameter file);\
when neither provides one, the model's recommended value applies.

### Prompt File Format

- Any extension is accepted (`.txt`, `.md`, ...);\
  the whole file is the prompt, with line breaks and blank lines preserved as-is.
- Lines starting with `# ` or `// ` (leading whitespace allowed; a line consisting solely of `#` or `//` also counts) are comments and are dropped entirely;\
  `#` without a following space (e.g. `#tag`) is not a comment.\
  Only full-line comments are supported; trailing comments are not.
- After filtering comments, leading and trailing whitespace is stripped to produce the final prompt;\
  negative prompt files and `prompts/default.txt` follow the same rules.

## Prompt Enhancement

`--enhance` / `--enhance-instruction` rewrite the prompt with an LLM before generation, porting the "prompt-enhancer" script workflow from the Draw Things UI.\
The presets, the language handling and the model backends live in the [text-to-image-prompt-enhancer](https://github.com/Wujidadi/text-to-image-prompt-enhancer) package;\
`dtgen` only adds the interactive review loop and the `[enhancer]` parameter-file section.\
Without any configuration the backend is a local [ollama](https://ollama.com) service at `http://localhost:11434` with `qwen3.5:4b` (thinking disabled);\
other local or cloud backends are selected through provider profiles in `~/.config/prompt-enhancer/config.toml` (see the package README for the file format and the supported provider types).\
Profile precedence: `--enhance-provider` > the parameter file's `[enhancer]` `provider` > the package config's `default_provider` > the built-in `ollama` profile.\
Model precedence: `--enhance-model` > the parameter file's `[enhancer]` `model` > the profile's `model`.

### Modes

- `--enhance [<preset>]` — preset mode.\
  The optional value names a preset (default `z-image`; subdirectories allowed, default extension `.txt`; values starting with `/`, `~`, `./` or `../` are plain paths).\
  Presets are searched in `~/.config/prompt-enhancer/enhancers/` first, then among the presets bundled with the package, so a bundled preset can be overridden or a new one added by dropping a file into the user directory.\
  A preset file is the complete system instruction sent to the model.
- `--enhance-instruction <text>` — with `--enhance`, the text is appended to the preset as an overriding requirement;\
  alone, it enables custom mode:\
  a rewrite that merges the instruction into the original prompt (e.g. "add a straw hat") while keeping everything else intact.

### Output Language

Regardless of the input language, the enhanced prompt is written in the selected output language:\
`en` (English, the default) or `zh` (Chinese).\
Selection precedence: `--enhance-language` > the parameter file's `[enhancer]` `language` > the package config's `language` > `en`.

- `zh` deliberately means Simplified Chinese:\
  Chinese-capable image models (Qwen Image, Z-Image, ...) are trained mostly on Simplified corpora, so it prompts better than Traditional.\
  Simplified output is guaranteed deterministically by a char-level Traditional-to-Simplified pass after the model call.
- Model-format presets whose target requires a specific language (`anima`, `ltx-video`) carry a fixed-language pragma and ignore the language selection entirely.

### Interactive Loop

When stdin is a terminal (and `--enhance-only` is not given), each enhancement round prints the result and asks for the next action:

- `g` — generate with the current enhanced prompt
- `e` — feed the enhanced prompt back for another enhancement round
- `i` — enter a new ad-hoc instruction, then re-enhance
- `q` — quit without generating (exit status 0)

When stdin is not a terminal, or `--enhance-once` is given, a single enhancement pass runs and generation proceeds directly.

### Notes on Behavior

- `--enhance-only` prints the final enhanced prompt to stdout and exits;\
  no model, parameter file, or output path is required.\
  It and `--enhance-once` both imply the default preset when neither `--enhance` nor `--enhance-instruction` is given.
- The prompt being enhanced may come from any source in the resolution order:\
  `--prompt`, `--prompt-file`, the parameter file's `prompt`, or `prompts/default.txt`.
- Enhancement applies to the bare prompt;\
  `prompt_prefix` / `prompt_suffix` are joined afterwards, so LoRA trigger words are never rewritten by the enhancer.\
  The negative prompt is never touched.
- Markdown code fences and wrapping quotes are stripped from the model output (some presets, e.g. `ernie`, ask the model to answer in a code block).
- `--dry-run` still performs the enhancement (it is a real model call, but never triggers image generation), so the printed command shows the actual final prompt.
- A failed model call aborts `dtgen` in non-interactive mode;\
  in the interactive loop it leaves the prompt unchanged and asks for the next action.

### Bundled Presets

| Preset                | Type    | Description                            |
| --------------------- | ------- | -------------------------------------- |
| `ernie`               | General | Detailed objective image description   |
| `z-image`             | General | Faithful, aesthetic visual description |
| `anima`               | Model   | Anima tag-format prompt rules          |
| `ltx-video`           | Model   | LTX-2.3 audio-video cinematic prompt   |
| `leica-portrait`      | Style   | Cinematic photorealistic portrait      |
| `ghibli-watercolor`   | Style   | Studio Ghibli watercolor painting      |
| `cyberpunk-mecha`     | Style   | Futuristic cyberpunk concept art       |
| `monet-impressionist` | Style   | Monet-like Impressionist oil painting  |
| `vaporwave-surreal`   | Style   | Vaporwave retro-futurism aesthetic     |
| `space-epic`          | Style   | Sci-fi space art with epic scale       |
| `chinoiserie-ink`     | Style   | Modern Chinese splash-ink style        |
| `vinyl-toy`           | Style   | Cute 3D Pop Mart vinyl toy style       |
| `wabi-sabi-minimal`   | Style   | Wabi-sabi architectural minimalism     |

## Image Interrogation

`--interrogate` / `-I` reconstructs the prompt from an image with a vision LLM and uses the result as this run's prompt, so an image can be reproduced, varied, or used as the starting point of an enhancement.\
The presets, the language handling, the provider backends and the fallback chain live in the [image-to-text-interrogator](https://github.com/Wujidadi/image-to-text-interrogator) package;\
`dtgen` only adds the interactive review loop and the `[interrogator]` parameter-file section.\
Without any configuration the backend is a local [ollama](https://ollama.com) service at `http://localhost:11434` with `qwen3.6:35b`;\
other local or cloud backends (an ollama server on the LAN, ollama cloud, WaveSpeed, Anthropic, the Claude Code CLI) are selected through provider profiles in `~/.config/image-interrogator/config.toml` (see the package README for the file format and the supported provider types).\
Profile precedence: `--interrogate-provider` > the parameter file's `[interrogator]` `provider` > the package config's `default_provider` > the built-in `ollama` profile.\
Model precedence: `--interrogate-model` > the parameter file's `[interrogator]` `model` > the profile's `model`.

### Input and Options

- `-I <path>` names the image to interrogate;\
  `-I` alone interrogates the `--image` input of an img2img run (an error without `--image`).\
  Interrogation never runs on its own:\
  an img2img run without `--prompt` still resolves the prompt the usual way, so the tool never second-guesses what the input image is for.
- `--interrogate-preset` selects the package preset (`faithful` by default, `concise` for a short prompt, `tags` for a Danbooru-style tag line for anime models; user presets under `~/.config/image-interrogator/interrogators/` shadow the bundled ones).
- `--interrogate-instruction` appends an ad-hoc requirement to the preset, e.g. "focus on the clothing".
- `--interrogate-language` selects `en` or `zh` (Simplified Chinese, for the same reason as the enhancer);\
  precedence: flag > `[interrogator]` `language` > the package config's `language` > `en`.
- `--interrogate-explicit` asks for adult and sexually explicit elements to be described accurately;\
  it only helps on models willing to do so (an uncensored local model, for instance), and a refusal ends the run with the model's message.

### Interactive Loop

When stdin is a terminal (and neither `--interrogate-only` nor `--interrogate-once` is given), each interrogation round prints the result and asks for the next action:

- `g` — generate with the current prompt
- `r` — interrogate the image again (a new sample from the model)
- `i` — enter a new ad-hoc instruction, then interrogate again
- `e` — hand the current prompt to the enhancer (the `--enhance` flags apply; the default enhancer preset when none is given), then come back to this menu with the enhanced prompt
- `q` — quit without generating (exit status 0)

When stdin is not a terminal, or `--interrogate-once` is given, a single interrogation runs and the flow proceeds directly.\
A failure on the first interrogation ends the run;\
a failure on a later round keeps the previous prompt and asks again.

### Notes on Behavior

- `--interrogate-only` prints the final prompt to stdout and exits;\
  no model, parameter file, or output path is required.\
  When `--enhance` flags are also given, the enhancement runs first and the enhanced prompt is what gets printed.
- `--interrogate-only` and `--interrogate-once` require `--interrogate`.
- Interrogation and enhancement chain naturally:\
  `-I photo.png --enhance ghibli-watercolor` reconstructs the prompt, then restyles it.
- The reconstructed prompt is the bare prompt;\
  `prompt_prefix` / `prompt_suffix` are joined afterwards, and the negative prompt is never touched.

## Size, Seed and Output File Name

- `--size <WxH>` (e.g. `--size 1088x1472`, case-insensitive `x`) replaces both `width` and `height` of the parameter file;\
  each side must be a positive multiple of 64.
- Seed precedence: `--seed` > `seed` in the parameter file > randomly generated.\
  A randomly generated seed is still passed to `draw-things-cli` explicitly, so results are always reproducible.
- `--output` is always treated as a directory;\
  when it does not exist, it is created recursively (like `mkdir -p`).\
  The file is always auto-named `<unix seconds>-<seed>.<ext>`, e.g. `1787847667-42.png`, so the seed survives in the file name even without the embedded metadata (see Metadata Embedding).\
  There is no custom file-name option;\
  rename afterwards with your own script if needed.
- The auto-naming extension comes from `output_ext` in the parameter file, defaulting to `png`;\
  set it to `mp4` or `mov` for video models.
- Before running, the resolved parameters are printed to stderr, one per line: model, parameter file, prompt source (the prompt text itself is not printed), output path, then image, negative prompt, steps / cfg / width / height / frames / strength, seed, and every `config`, `backend` and `options` entry;\
  the last line is `dtgen: writing output to ...`.

## Metadata Embedding

`draw-things-cli` writes bare pixels only, so `dtgen` embeds generation metadata into the output PNG itself after a successful run, replicating the structure the Draw Things UI writes:

- an `eXIf` chunk carrying the pixel dimensions;
- an `iTXt` XMP block containing:
  - `dc:description` — the prompt, the negative prompt on a `-`-prefixed line, and a human-readable parameter summary line (`Steps: ..., Sampler: ..., Seed: ..., Size: ..., Model: ...`);
  - `xmp:CreatorTool` — `Draw Things`;
  - `exif:UserComment` — a JSON object whose `v2` member is the `JSGenerationConfiguration` dictionary, the same format the UI embeds and can read back.

Only parameters known to `dtgen` are written:\
the parameter file's values plus command-line overrides, with the actual size taken from the generated PNG header.\
Model recommended settings that `dtgen` never saw are not included, and arguments passed through after `--` are not reflected.\
Set `embed_metadata = false` in the parameter file to disable embedding;\
non-PNG outputs (`mp4`, `mov`) are always skipped.

## Parameter Files (TOML)

All keys are optional;\
anything omitted falls back to Draw Things' recommended settings for the model.\
The only exception is `model` —\
it must be provided either in the file or via `--model`.\
Unknown keys produce a warning on stderr and are ignored, so a typo never fails silently.

### Top-Level Keys

| Key               | Type    | Description                                   |
| ----------------- | ------- | --------------------------------------------- |
| `model`           | string  | Model file name, display name, hf ref, HF URL |
| `prompt`          | string  | Default prompt                                |
| `negative_prompt` | string  | Default negative prompt                       |
| `prompt_prefix`   | string  | Joined before the final prompt                |
| `prompt_suffix`   | string  | Joined after the final prompt                 |
| `output_ext`      | string  | Auto-naming extension, default png            |
| `steps`           | integer | Sampling steps                                |
| `cfg`             | number  | CFG guidance scale                            |
| `width`           | integer | Output width, multiple of 64                  |
| `height`          | integer | Output height, multiple of 64                 |
| `frames`          | integer | Frame count for video models                  |
| `strength`        | number  | img2img denoising strength, 0 to 1            |
| `seed`            | integer | Fixed seed                                    |
| `embed_metadata`  | boolean | Embed XMP metadata into PNG, default true     |

### `[config]` — Advanced Overrides

This table is converted to JSON verbatim and passed to `draw-things-cli` via `--config-json` (`JSGenerationConfiguration` format, merged onto the model's recommended settings).\
It covers what the command-line flags do not:\
sampler, shift, hires fix, LoRA, and so on.\
Key names follow `JSGenerationConfiguration`; the tool does no translation.

```toml
[config]
sampler = 12

# Local LoRAs not registered in custom_lora.json need a version (e.g. "flux1")
[[config.loras]]
file = "my_lora_f16.ckpt"
weight = 0.8
version = "flux1"
```

### `[enhancer]` — Prompt Enhancement Backend

Optional.\
`provider` selects a profile from the package config file (`~/.config/prompt-enhancer/config.toml`; the built-in `ollama` profile when omitted);\
every other key is passed to the package as an override on top of that profile.

| Key           | Type   | Description                                                                          |
| ------------- | ------ | ------------------------------------------------------------------------------------ |
| `provider`    | string | Profile name, e.g. `ollama`, or one defined in the config; `--enhance-provider` wins |
| `language`    | string | Output language, en or zh; `--enhance-language` wins                                 |
| `type`        | string | Override the profile's type: `ollama`, `openai`, `wavespeed`, `anthropic`            |
| `model`       | string | Override the profile's model name; `--enhance-model` wins                            |
| `url`         | string | Override the profile's endpoint URL                                                  |
| `api_key_env` | string | Environment variable holding the API key (cloud providers)                           |
| `timeout`     | int    | Request timeout in seconds, default 300                                              |
| `extra`       | table  | Merged verbatim into the request body (vendor options)                               |

### `[interrogator]` — Image Interrogation Backend

Optional.\
`provider` selects a profile from the package config file (`~/.config/image-interrogator/config.toml`; the built-in `ollama` profile when omitted);\
`preset` and `explicit` set the interrogation options;\
every other key is passed to the package as an override on top of the profile.

| Key           | Type    | Description                                                                              |
| ------------- | ------- | ---------------------------------------------------------------------------------------- |
| `provider`    | string  | Profile name, e.g. `ollama`, or one defined in the config; `--interrogate-provider` wins |
| `language`    | string  | Output language, en or zh; `--interrogate-language` wins                                 |
| `preset`      | string  | Interrogation preset, default faithful; `--interrogate-preset` wins                      |
| `explicit`    | boolean | Describe adult content accurately, default false; `--interrogate-explicit` wins          |
| `type`        | string  | Override the profile's type: `ollama`, `openai`, `wavespeed`, `anthropic`, `claude-code` |
| `model`       | string  | Override the profile's model name; `--interrogate-model` wins                            |
| `url`         | string  | Override the profile's endpoint URL                                                      |
| `api_key_env` | string  | Environment variable holding the API key (cloud providers)                               |
| `timeout`     | int     | Request timeout in seconds, default 300                                                  |
| `extra`       | table   | Merged verbatim into the request body (vendor options)                                   |

### `[backend]` — Execution Backend

Local generation by default when omitted.

| Key                    | Type    | Flag                             |
| ---------------------- | ------- | -------------------------------- |
| `cloud_compute`        | boolean | `--cloud-compute`                |
| `remote`               | boolean | `--remote`                       |
| `remote_url`           | string  | `--remote-url`                   |
| `remote_port`          | integer | `--remote-port`                  |
| `remote_tls`           | boolean | `--remote-tls` `--no-remote-tls` |
| `remote_shared_secret` | string  | `--remote-shared-secret`         |
| `api_key`              | string  | `--api-key`                      |
| `cloud_api_base_url`   | string  | `--cloud-api-base-url`           |
| `models_dir`           | string  | `--models-dir`                   |

### `[options]` — Other Execution Options

| Key                | Type    | Flag                                         |
| ------------------ | ------- | -------------------------------------------- |
| `download_missing` | boolean | `--download-missing` `--no-download-missing` |
| `disable_preview`  | boolean | `--disable-preview`                          |
| `offline`          | boolean | `--offline`                                  |

## Notes

- Images written by `draw-things-cli` itself carry no generation metadata;\
  the XMP block found in `dtgen` output is embedded by `dtgen` as a post-processing step (see Metadata Embedding).\
  The auto-named output file preserves the seed even when embedding is disabled or fails.
- `dtgen` always passes `--output`, so `draw-things-cli`'s native behavior of "terminal preview only, no file written, when `--output` is omitted" never occurs;\
  to preview in the terminal, pass through `-- --terminal-image`.
- Non-fatal warnings (unknown parameter-file keys, failed enhancement or interrogation rounds, metadata embedding problems) go to stderr;\
  when stderr is a terminal they are shown in yellow (`#ffff00`), and setting the `NO_COLOR` environment variable turns the color off.
- On a parse failure, a missing file, or a missing model or prompt, the tool exits with a non-zero status and explains why on stderr.
- New `draw-things-cli` options not covered by the parameter file sections can always be passed through after `--`, with no tool changes needed.
