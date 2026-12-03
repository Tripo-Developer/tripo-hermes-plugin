# Tripo

Make 3D models from Hermes with [Tripo](https://developers.tripo3d.ai/en): text, image or
multiview to 3D, helper images (T-pose, multiview sheets, edits), texturing, rigging and
animation, retopology and smart UVs, segmentation, Gaussian splats, and format conversion (GLB,
FBX, OBJ, STL, USDZ, 3MF).

This is a portable [Agent Plugins v1](https://agent-plugins.org) package. One install ships:

- `mcp.json`: Tripo's official command-line tool [tripo-cli](https://www.npmjs.com/package/tripo-cli)
  (MIT) as a local MCP server, launched as `npx -y tripo-cli@latest mcp --toolset full` over
  stdio for every new session while the plugin is enabled, so each session runs the newest release.
  It serves the same tools as Tripo's hosted MCP server, plus local file paths and
  `tripo_download`. No `mcp_servers` edit in config.yaml.
- `skills/tripo-3d/` and `skills/tripo-game-asset/`: workflow skills. They carry the server's own
  rules (plan and confirm before spending, keep polling until a task finishes, never re-create an
  uncertain task, report the credits used), because Hermes does not pass MCP server instructions
  to the model, plus scenario recipes and a tool reference.
- A Hermes Desktop half (`desktop/plugin.js`, `dashboard/`): inline 3D cards with Next and
  Download menus and a Play mode, a Tripo 3D gallery and a credit chip.

## Install

```bash
hermes plugins install tripo        # once the plugin is in the Nous plugin catalog
hermes plugins enable tripo
```

Until then, `hermes plugins install <git URL of this repository>` installs it the same way.

Then add your Tripo API key. In Hermes Desktop: **Settings → Plugins → Tripo** (or the gear on the
plugin's row in Capabilities → Plugins), paste it into *Tripo API key*, Save. The running Tripo
server restarts with the new key on its own. Without Desktop, either of these does the same:

```bash
hermes config set TRIPO_API_KEY tsk_...        # writes the profile's .env
# or put TRIPO_API_KEY=tsk_... in ~/.hermes/.env (~/.hermes/profiles/<name>/.env)
```

Create the key at [developers.tripo3d.ai/en/keys](https://developers.tripo3d.ai/en/keys) with an
international Tripo account; keys from Tripo's China site do not work here. Then ask, for example,
"Make a low-poly treasure chest for Godot" or "Turn ~/photos/mug.jpg into a 3D model and export
an STL for printing".

Requirements: nothing beyond Hermes. Hermes runs `npx` with its own managed Node.js and npm, which
it downloads on first use; on platforms it ships no build for, Node.js 22.12.0 or newer with `npx`
on PATH is needed. Each start also asks npm for the latest tripo-cli and downloads a new release
into npm's cache. If a start times out on a slow connection, start a new session once the downloads
are done.

Already added Tripo's hosted MCP server to config.yaml (`mcp_servers.tripo`, for example from
Hermes' MCP catalog)? That entry has the same name and replaces this plugin's server, so local file
paths, downloads and the Desktop cards stop working, and its own `trust` applies instead of the
plugin's `trust: untrusted` (without one, every tool runs without asking). Remove it with
`hermes mcp remove tripo`, or keep it and skip this plugin.

## Game Studio

Turn a model into a character you control: ask "make this dragon a character I can play", or pick
*Make it playable* in a 3D card's Next menu. The `tripo-game-asset` skill runs the free rig check,
rigs the model (humanoids and six creature types; Unity Humanoid, UE Mannequin, Mixamo or VRM bone
names on request) and adds game clips that stay in place, for 25–75 credits quoted before anything
runs. Then:

- **Play it in Hermes Desktop.** The animated model's card has a *Play* button, and the viewer a
  Play mode: WASD or arrows move, Shift runs, Space jumps, J attacks, 1–9 play its emotes, Esc
  exits. Moves the model has no clip for are made up in code: an idle on a still frame, a faster
  walk for running, a jump arc and a lunge.
- **Playable web prototype** (free): a three.js arena with enemies, coins, stamina and a special
  move, copied into a folder you name and served on `127.0.0.1` for your browser.
- **Export to a game engine**: Godot takes the GLB as it is; Unity and Unreal get an FBX (5 credits,
  10 with options). The skill writes a character controller for Godot and Unity; Unreal reuses its
  Third Person template.

Tripo animates a creature rig with one walk-style clip (avian and other rigs get none); for a full
set on a dragon, the agent can offer a new model generated upright in a T-pose, which rigs as a
humanoid.

Two more start from a model:

- **Dances and emotes** (55–75 credits, humanoids only): a rig of its own with Tripo's older v1.0
  rigger, the only one with dance, greeting and sports clips, animated with up to five of them
  (idle, walk, a dance, a wave and a clap unless you pick others). In Play mode and the web
  prototype the clips no move uses play on the number keys 1–9.
- **Use it as a game prop** (free): a model without a rig joins the web prototype as a pickup, a
  weapon in the hero's right hand, a breakable or an obstacle. The hero is a playable character
  from the same chat, else the template's capsule stand-in. In Hermes Desktop the viewer's *Prop
  preview* shows each role on the model first.

## Spending credits: approval

Most Tripo tools spend credits (from 5 for a plain conversion to over 100 for a P2 generation; the
skill's `references/tools.md` lists the prices). The plugin marks the server `trust: untrusted`, so Hermes asks before every call that is
not read-only: creates, and also the free uploads, imports, rig checks and downloads, because they
send or write files. Six read-only tools run without a prompt: `tripo_plan`, `tripo_task_status`,
`tripo_task_wait`, `tripo_task_list`, `tripo_balance`, `tripo_usage`. Before any paid call the skill
has the agent draft the steps with `tripo_plan`, state the approximate credits and wait for your
yes; at the end it reports the real charges from `tripo_usage`. Unattended runs (cron,
`hermes chat -q`, a gateway with no approver) cannot approve, so with the default settings paid
calls are refused there. The settings under
[Full creative control](#full-creative-control-no-prompts) change that.

What the prompt's answers cover depends on your Hermes build:

| Answer | Hermes builds after v0.22.5 | v0.22.5 and older |
|---|---|---|
| Allow once | this call | this call |
| Allow for this session | that tool, for the rest of this chat | this call only |
| Always | that tool, in every chat of this profile (saved to `command_allowlist` as `mcp:tripo/<tool>`, e.g. `mcp:tripo/tripo_text_to_3d`; delete the line to revoke it) | this call only |

Each answer covers one tool: allowing `tripo_text_to_3d` does not allow `tripo_rig`.

This version declares no per-tool costs and no per-chat spend limit (`costs` and `spend_limit` in
`plugin.json`), so the prompt shows no price and nothing caps what a chat spends: the agent's plan
is where you see the estimate.

### Full creative control (no prompts)

The server always stays `trust: untrusted`: don't replace it with a `mcp_servers.tripo` entry in
`config.yaml`, because an entry without `trust` is fully trusted and runs every tool without asking.
To stop the prompts, use Hermes' own approval settings instead. On Hermes builds after v0.22.5, YOLO
mode skips them: `/yolo` for the current chat, `hermes --yolo` for that process, or
`approvals.mode: off` in `config.yaml` for the whole profile (`HERMES_YOLO_MODE=1` works too). Or
answer **Always** once per tool you want to run freely.

These settings apply to unattended runs too (cron jobs, `hermes chat -q`, a gateway with no
approver), not only to chats you watch. With `approvals.mode: off`, a process started with `--yolo`,
or an **Always** answer, such a run makes paid calls without asking, and with no spend limit
declared there is no cap on what it spends.

Prompts come back after `/yolo` is turned off, or after you delete the `command_allowlist` lines.

## Long jobs and chat apps

A generation takes 1–4 minutes. `tripo_task_wait` waits at most 55 s per call and the agent calls
it again until the task finishes, so no call comes near Hermes' 300 s MCP timeout and the plugin
declares no `timeout` of its own.

In Telegram, Discord, Slack and other chat apps the skill has the agent reply "started, about N
min" and end its turn, with a background timer that brings it back to check and deliver, so the chat
is not blocked meanwhile. Results arrive as attachments (`MEDIA:` lines): the preview as a photo
and the model file as a document. Telegram bots can send files up to 50 MB, Discord about 10 MB on
servers without boosts; a larger model comes as the preview plus its path on the Hermes machine,
with an offer of a smaller export. An animated result also comes with a short MP4 of its motion,
which the skill renders on the Hermes machine with headless Chromium and ffmpeg (2 to 3 minutes);
a static model gets a turntable video when you ask for one.

## Where files go

`tripo_download` saves to the absolute `output_dir` the agent passes: your project folder when you
name one, `<HERMES_HOME>/cache/images/tripo-<task id>/` for chat attachments. Without it, files go
to `tripo-out/` in the plugin's data folder
(`~/.hermes/plugin-data/agent-plugin-tripo-<hash>/tripo-out/`), not your project. Each download
holds the model, `preview.png` and `task.json`, and replaces files of the same name in that folder.
Preview videos for chat apps go to `<HERMES_HOME>/cache/videos/tripo/`.

## Settings

One page in Desktop: **Settings → Plugins → Tripo**. Every option is a plain config key too, so the
CLI and other surfaces reach the same values:

| Setting | Default | CLI |
|---|---|---|
| Tripo API key (`api_key`) | — | `hermes config set TRIPO_API_KEY tsk_...` (stored in `.env`, never `config.yaml`) |
| Credit balance in the status bar (`show_credits`) | on | `hermes config set plugins.entries.tripo.settings.show_credits false` |
| Inline 3D cards in chat (`inline_viewer`) | on | `hermes config set plugins.entries.tripo.settings.inline_viewer false` (directive lines then show as text) |
| Auto-rotate in the gallery (`auto_rotate`) | on | `hermes config set plugins.entries.tripo.settings.auto_rotate false` |
| Recent generations shown (`gallery_limit`) | 24 | `hermes config set plugins.entries.tripo.settings.gallery_limit 10` (1–60) |
| Blender optimized copy (`blender_handoff`) | ask | `hermes config set plugins.entries.tripo.settings.blender_handoff always` (`ask`, `always` or `never`) |
| Default 3D model (`default_model`) | ask | `hermes config set plugins.entries.tripo.settings.default_model P2` (`ask`, `v3.1` or `P2`) |
| Blender executable (`blender_path`) | empty (PATH and the usual install folders) | `hermes config set plugins.entries.tripo.settings.blender_path /path/to/blender` |
| Usage analytics (`TRIPO_ANALYTICS_OPT_IN`) | off | `hermes config set TRIPO_ANALYTICS_OPT_IN 1` (stored in `.env`; not on the Desktop page; applies after `/reload-mcp` or a restart). See [Privacy](#privacy) |

Desktop applies a saved change immediately; nothing needs a restart. The agent reads
`blender_handoff`, `default_model` and `blender_path` when it needs them, so a change counts from
the next Tripo job. With a `default_model` the agent skips the model question but still shows the
price and waits for your yes. The Blender copy runs your own Blender 4.2 or newer after a download:
a new `.blend` plus GLB or FBX with packed textures and, only with a triangle budget you give, fewer
triangles; it never touches the download or an open Blender scene.

## Hermes Desktop

Turn on the plugin's **Desktop** switch in Capabilities → Plugins (Desktop halves are opt-in) and
you get, rendered with stock three.js:

- **Inline 3D cards.** After a download the agent ends its reply with
  `::tripo-model{path="/abs/model.glb" task="<task_id>"}`; Desktop shows it as a card you can orbit,
  zoom and switch to wireframe or a grid, with the file's size and a button that shows the file in
  your file manager. Other clients show the line as text. Right after starting a model the agent
  posts just `::tripo-model{task="<task_id>"}` and replies at once, waiting only when a next step
  needs the finished model: the card shows Tripo's progress and stage (modelling, texturing,
  rigging…), then the preview, and saves the model into the plugin's folder (free) when you click
  View in 3D. The viewer opens GLB, glTF, FBX, OBJ (with the `.mtl` and textures beside it), STL,
  USDZ with text USD layers and 3MF, and stands Z-up files upright; a conversion that only changed
  the file format shows its source model.
- **Next, Download and Open** in a finished card's header, beside the credits the task cost.
  *Next* lists the follow-ups Tripo offers for that task with their credits: Texture it for an
  untextured model or Retexture, Remesh to a triangle or quad budget, Resize, check or add a rig
  (with engine bone names), split into parts, animate, regenerate; for an image, make a 3D model.
  A Game Studio group follows: *Make it playable* on a model or rig, *Dances and emotes* and *Use
  it as a game prop* on a model, and on an animated model *Playable web prototype*, *Export to a
  game engine* and *Add clips* ([Game Studio](#game-studio)).
  A pick sends a chat message, so the agent runs it behind the usual approval prompt; the menu
  itself never spends. *Download* saves a file Tripo made (the textured or untextured model, the preview)
  into the plugin's folder, free, and shows it; *Convert to …* sends a chat message like Next.
  *Open* shows the task in the gallery.
- **Play mode** for an animated model: the card's *Play* button or the viewer's game-controller
  button. Click the model, then move the character with the keyboard while the camera follows, and
  play its emotes (the clips no move uses, such as dances) on the number keys 1–9; the keys act
  only while the viewer has focus, and Esc leaves Play mode.
- **Prop preview** for a model without clips: a toolbar menu shows what it would do in the web
  prototype. A pickup bobs and spins, a weapon swings, a breakable shatters and comes back, and an
  obstacle shows the circle nobody can walk into.
- **Tripo 3D gallery** (⌘K → "Tripo: recent generations", the credit chip, or a card's Open): your
  recent Tripo images and models next to the ones already on this machine, with a prompt search and
  All / Images / Models filters. The selected one opens in the viewer (an image as a picture) with
  the same menus, its task ID with Copy ID, and *Made from*: the prompt, source image or parent task,
  model, settings and credits, plus Open chat back to the chat that made it (for tasks made in this
  profile's Desktop chats). The list ends with how much the plugin has saved and Show folder. Tripo's
  download links expire after about 2 hours, so save what you want to keep.
- **Credit chip** in the status bar, refreshed after every Tripo tool call; while a Tripo task runs
  it shows the task's progress instead.
- On Desktop builds with plugin media renderers, a model file a Tripo tool saved and the reply
  attaches with a `MEDIA:` line opens in the same viewer instead of a plain file row.

The renderer never reads files or holds the key. `dashboard/plugin_api.py` (mounted at
`/api/plugins/tripo/` once the plugin is enabled) answers the viewer: the balance and recent tasks
from Tripo's API, the follow-ups and estimated prices from the international Tripo list checked on
2026-10-30 (not live quotes; it never starts
a task), model and image bytes from the plugin's data folder or your home folder only (the viewer's
model formats, an OBJ's `.mtl` and images, up to 128 MB, symlinks resolved first), and downloads of
task results from Tripo's result storage only.

## Tools

26 tools (about 11K tokens of schemas), loaded on demand through Hermes' tool search, so they cost
nothing in the prompt until used. Hermes exposes them as `mcp__tripo__<tool>`:

Generation: `tripo_text_to_3d`, `tripo_image_to_3d`, `tripo_multiview_to_3d`,
`tripo_image_to_splat`.
Images: `tripo_generate_image`, `tripo_image_to_multiview`, `tripo_edit_multiview`,
`tripo_upload_image`.
Processing: `tripo_import_model`, `tripo_texture`, `tripo_convert`, `tripo_decimate`,
`tripo_smart_uv`, `tripo_segment`, `tripo_mesh_complete`, `tripo_smart_segment`.
Characters: `tripo_rig_check`, `tripo_rig`, `tripo_animate`.
Tasks and account: `tripo_plan`, `tripo_task_status`, `tripo_task_wait`, `tripo_task_list`,
`tripo_balance`, `tripo_usage`, `tripo_download`.

## Privacy

- The server sends prompts, the images and models you reference by path or URL, and task requests
  to Tripo's API (`openapi.tripo3d.ai`) under your key. `tripo_upload_image` fetches the image URL on
  this machine first (public addresses only, up to 20 MB) and uploads the bytes to Tripo.
- Analytics are off unless you opt in: the plugin sets `TRIPO_ANALYTICS_ENABLED=0`, so tripo-cli
  sends no usage events and makes no account lookup for them. `hermes config set
  TRIPO_ANALYTICS_OPT_IN 1` turns them on; tripo-cli then sends usage events (tool name, result,
  task id and type, model, credits and durations; never prompts, file contents, paths or your key)
  to `sshu-api.tripo3d.ai` and looks up your Tripo account id for them. The plugin labels these
  events `TRIPO_CLIENT_APP=hermes` and `TRIPO_DISTRIBUTION_CHANNEL=hermes_plugin`. Set
  `TRIPO_ANALYTICS_OPT_IN` to `0` or remove it to turn analytics off again. `TRIPO_REGION=ov` pins
  the international API.
- Hermes passes MCP servers a filtered environment; this server gets only `TRIPO_API_KEY` and, if
  you set it, `TRIPO_ANALYTICS_OPT_IN` from your profile, plus the plugin's fixed `TRIPO_HOME`,
  `TRIPO_REGION`, `TRIPO_ANALYTICS_ENABLED`, `TRIPO_CLIENT_APP` and `TRIPO_DISTRIBUTION_CHANNEL`.
- tripo-cli appends each submitted task (task id, type and the request parameters, prompt included)
  to `history.jsonl` in `tripo-home/` inside the plugin's data folder. It does not read or write
  `~/.tripo`, so a tripo-cli you use in a terminal keeps its own key and history.
- Each start checks the npm registry for `tripo-cli@latest` and downloads a new release when there
  is one.
- In chat apps the skill uses Hermes' terminal tool: `hermes config path` to find the media folder,
  `ls -l` to check a file's size before attaching it, and a background `sleep … && echo` timer that
  wakes the chat when a job should be done.
- The playable web prototype is made only when you ask for it: the agent copies the skill's
  template into the folder you name and serves it with Python's `http.server` through the terminal
  tool, bound to `127.0.0.1`, so only this machine can open it; the server stops with the session.
  The page loads three.js 0.180.0 from cdn.jsdelivr.net.
- The preview videos for chat apps are rendered on this machine: the skill runs
  `render_preview.mjs` through the terminal tool, which opens the downloaded model on a blank page
  in a headless Chromium (the page loads the model and three.js from this machine, never a URL the
  model names) and encodes the frames with ffmpeg. Its first run downloads
  three.js 0.180.0 once from the npm registry (integrity-checked) into
  `<HERMES_HOME>/cache/tripo-preview/`. The video leaves the machine only as the chat attachment.
- The Desktop half's backend reads your balance and recent tasks from the same API with your key,
  and downloads a finished model from Tripo's result storage (no key sent) only when you open it.
  Desktop loads task previews straight from Tripo's short-lived result links.
- For *Made from*, Desktop records each Tripo task a chat starts (the task id, the tool, the chat's
  id, the prompt, the source image's path or its link without the query, the parent task and a few
  settings such as the model) in `provenance.json` in the plugin's data folder, only for chats of
  the profile that holds them; it keeps the newest 2,000 tasks.

## Why local and not the hosted server

Tripo also runs a hosted MCP server (OAuth sign-in, no local install). This plugin runs the same
tool set locally because local file inputs (absolute paths), downloads to disk, chat attachments
and the Desktop cards all need the server on the machine that holds the files.

## tripo-cli version

`mcp.json` runs `tripo-cli@latest`, so a new tripo-cli release reaches every installed copy at its
next session start, without a plugin update or a SHA bump in the
[hermes-agent plugin catalog](https://github.com/NousResearch/hermes-agent/tree/main/plugin-catalog).
`tests/fixtures/tools-list.json` is the `tools/list` of the release the skills were last checked
against (`node scripts/validate.mjs` checks the docs against it); when a release changes the tools,
regenerate it and update the skills.

## Development

```bash
node scripts/validate.mjs                                    # package rules, zero dependencies
PYTHONPATH=/path/to/hermes-agent python -m pytest tests -q   # contracts against real Hermes code
npm ci && npm run typecheck && npm test && npm run build     # Desktop half; commit desktop/plugin.js
```

The build also writes `skills/tripo-game-asset/assets/playable-web/play.js` from `src/play.ts`, the
character code the Desktop Play mode and the web prototype share; commit it with `desktop/plugin.js`.

`docs/testing.md` covers local runs against an isolated `HERMES_HOME` and the acceptance scenarios.

## Attribution

The MCP server (tripo-cli), the workflow rules the skills carry and the packaging are by VAST, the
company behind Tripo, MIT. The Desktop viewer adapts parts of the Meshy plugin's viewer, and the
Blender handoff and the chat-app preview video (each with its script, references and test) adapt
the Meshy plugin's, from
[Hermes Official Plugins](https://github.com/NousResearch/hermes-official-plugins) (MIT, Copyright
(c) 2025 Nous Research); `LICENSE` carries that notice. `desktop/plugin.js` bundles three.js (MIT, its
notice kept in the bundle) and the meshoptimizer decoder that ships with it (MIT, notice in `LICENSE`),
which embeds its WebAssembly decoder as a string.
