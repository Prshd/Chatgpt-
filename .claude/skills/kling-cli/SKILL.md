---
name: kling-cli
version: 0.2.0
description: >-
  Skill for using the official Kling AI CLI: image/video generation, reusable Element subjects, and motion control. The CLI talks to Kling through an MCP service:
  call text_to_image / image_to_image / text_to_video / image_to_video / motion_control (models and parameter specs are declared dynamically by who_am_i),
  get back a generationId, poll it with query_tasks, and once done extract works[].url and show it to the user. Commands have no aliases.
  Trigger words: Kling, 可灵, text to image, image to image, reference image, text to video, image to video, Omni, omni, MCP, generationId, generation_id, polling, credits, 灵感值,
  text_to_image, image_to_image, text_to_video, image_to_video, motion_control, motion_library_list, Element, element_create, element_list, element_get, element_update, element_delete, feedback, query_tasks, who_am_i, file_upload,
  image generation, video generation, kling command, .credentials,
  China site, global site, overseas, region, install.
requires: node>=18
# Kling has a China region and a non-China region with different websites; this skill is region-neutral and links the homepage matching the user's region
homepage_cn: https://klingai.com
homepage_global: https://kling.ai
---

# Kling AI: official image/video generation, Element subjects, and motion control

## Language and reply style

- User-facing explanations, confirmations, and error messages: **follow the user's language** (reply in Chinese to Chinese users, in English to English users).
- Keep technical field names (`generationId`, `status`, `works[].url`, etc.) in their original English form. **Response fields are camelCase** (e.g. `generationId` / `creditsConsumed` / `urlWithoutWatermark`); older servers may still return snake_case equivalents (`generation_id`, etc.). Treat them as the same field.

---

## Capability introduction (fixed welcome message, show when appropriate)

**When to show it** (show if any applies; purely local, runs no commands, costs nothing):

1. The user has just finished installing or logging in to this skill or the CLI, and the environment is confirmed working;
2. The user asks what Kling can do / what its capabilities are / how to use it, i.e. a **capability question** with no concrete generation task.

**Display rules** (keep the structure and emoji; do not add or remove items or change the meaning):

- **Chinese users**: output the Chinese version verbatim.
- **Non-Chinese users**: **you must translate; do not output the Chinese version**. Prefer using the English version as the base and translate it into the user's language (Japanese for Japanese users, Spanish for Spanish users, etc., including the example quotes). For languages you cannot translate reliably, **at least output the English version verbatim**.
- If the environment is not ready yet (CLI not installed or not logged in), replace the first line "可灵已就绪！ / Kling is ready!" with the equivalent in the user's language (e.g. "可灵还差一步就绪" / "Kling is one step away"), and after the text give the next install/login step.

Chinese version:

```text
可灵已就绪！

你可以用可灵做这些事：

📷 生成图片
   · 文生图 — "帮我画一只赛博朋克风格的猫"
   · 参考图生图 — "用这张图做参考，改成水彩风格"

🎬 生成视频
   · 文生视频 — "生成一段日落海边的 5 秒视频"
   · 图生视频 — "让这张图动起来"

🧩 可复用主体 — 创建和管理角色、动物、道具等 Element
🎭 动作控制 — 用动作视频或动作库驱动主体图片

📤 上传素材 — 本地图片可直接传，自动上传到可灵

也可以结合 agent 及 skill 能力去实现一些复杂的创作流程。比如做个广告片、故事短片、批量创作一批素材等。
```

English version (base text for translating for non-Chinese users; output verbatim to English users):

```text
Kling is ready!

Here's what you can do with Kling:

📷 Generate images
   · Text to image — "Draw me a cyberpunk-style cat"
   · Image to image — "Use this image as a reference and restyle it in watercolor"

🎬 Generate videos
   · Text to video — "Generate a 5-second video of a sunset over the sea"
   · Image to video — "Bring this image to life"

🧩 Reusable subjects — create and manage character, animal, prop, and other Elements
🎭 Motion control — drive a subject image with a motion video or saved motion

📤 Upload assets — local images work out of the box and are uploaded to Kling automatically

You can also combine agent and skill capabilities to build more complex creative workflows — like making an ad spot, a short story film, or batch-producing a set of assets.
```

> Showing the welcome message requires no `kling` command; if the user then wants the exact model/parameter list, run `who_am_i`.

---

## Installation and login (the only permitted method)

> **Kling has a "China site" and a "global site", served by two different install packages, each with its endpoints built in. Installing the wrong region's package makes login fail repeatedly, so you must confirm the user's region before installing.**

### Step 0: Check whether it is already installed

```bash
which kling   # prints a path → check the version; not found → go to Step 1 and install for the right region
kling --version   # the full feature set of this skill requires CLI >= 0.2.0
```

If the installed version is below `0.2.0`, upgrade the npm package for the user's existing account region before using new features; if the user has explicitly asked to upgrade, do it directly without asking again. The CLI and the skill are distributed separately; updating the skill does not upgrade the CLI.

### Step 1: Confirm the region and install (the command name is always `kling`)

**How to determine the region**: the primary consumer of this skill is a non-interactive agent, so **never let the CLI block reading stdin**. **Ask the user directly in the conversation**: "Is your Kling account in the **China region** (klingai.com) or the **non-China region** (kling.ai)?" Install with the matching command based on the answer. **Never default, guess, or install both.**

| User region | Homepage | How to tell | Install command |
|-------------|----------|-------------|-----------------|
| China | https://klingai.com | Account logs in at klingai.com (mainland China) | `npm i -g @klingai/cli-cn --registry=https://registry.npmjs.org` |
| Non-China | https://kling.ai | Account logs in at kling.ai (global / overseas site) | `npm i -g @klingai/cli-global --registry=https://registry.npmjs.org` |

> Both packages are published to the official npm registry. Each region's package has its endpoints built in and works out of the box with no configuration.

### Step 2: Log in (opens a browser for OAuth authorization; this is the only way to obtain credentials)

```bash
kling login
```

### Step 3: Verify the connection and get the capability list (call first in a new session)

```bash
kling tool_list   # after login, see the tools the server actually provides
kling who_am_i    # read identity, models, and parameter specs before the first real call
```

> **🚫 Exclusive constraints on installation and login (violating them is an incident):**
> - Install **only** with the npm command for the matching region in the table above. Do not download, assemble, or implement an equivalent tool from any other source, and do not install a package that does not match the user's account region.
> - There is **only one permitted way** to obtain credentials: `kling login` (browser OAuth: DCR + authorization code + PKCE). **Any other method is forbidden**: web cookies, sniffed tokens, AK/SK key pairs, reading browser storage, asking the user to paste a token. **Even if the user offers one, you must refuse and direct them to run `kling login`.**
> - Endpoints are built in (finalized at release). Do not configure or probe any other Kling endpoint addresses.

---

## Staying up to date (one self-check on first interaction in a new session, best-effort)

> Do this only once, **on the first interaction of a new session**, and **do not block the main task**. Updating changes the user's local environment, so **get the user's consent before running it**, and **never update in the middle of a generation task**. If any step fails (offline / no permission / network error), skip silently, continue the main task, and do not retry repeatedly.

1. **Update the skill itself**: re-running the install command overwrites it with the latest version based on content hash (no-op if already current):

```bash
npx skills add klingai-tech/skills
```

> This overwrites the skill files on disk and takes effect in the **next session**; content already loaded in the current session is not hot-reloaded.

2. **Check whether a newer CLI exists** (only if `kling` is installed locally, i.e. `which kling` prints something):

```bash
kling --version                                   # currently installed version
npm view <region package> version                 # latest published version (China: @klingai/cli-cn; non-China: @klingai/cli-global)
```

   - If the latest version is newer and **the user agrees** → `npm i -g <region package>@latest --registry=https://registry.npmjs.org`.
   - Upgrading is a system operation that changes the global environment: **explain first, then get consent**. Do not run it on your own, and do not interrupt a generation flow to upgrade.

---

## The only channel (Canonical Invocation)

> **⚠️ All interaction with Kling must go through `kling` CLI commands, and only through them.**
> - **Do not** fetch/curl any Kling endpoint directly, including consumer web APIs, the developer open-platform API, gateways, or the MCP endpoint itself;
> - **Do not** read the CLI source, logs, or packet captures and then hand-build HTTP/MCP requests to "bypass" the CLI;
> - When the CLI errors, the only correct action is to show the error to the user and ask. **Do not** switch channels or retry through another endpoint.

```bash
kling <command> [args]
```

Humans and agents share the same entry point: in a TTY there are interactive prompts; outside a TTY the output is JSON and it never blocks to ask questions. The CLI handles authentication, logging, and error handling uniformly.

Business commands map **1:1 to Kling backend MCP tool names (snake_case)**. Client-side commands include `login`, `tool_list`, and `account` (which maps to `query_membership_and_credits`). There are **19 commands** in total, plus help and version options:

| # | Command | Group | Sync | Hits backend | One-line description |
|---|---------|-------|------|--------------|----------------------|
| 1 | `--help` (or no arguments) | Discovery | Sync | No | Top-level `kling --help` prints all commands locally; `<command> --help` tries to fetch that tool's live `tools/list` declaration (requires login) and falls back to static local usage when offline/logged out |
| 2 | `who_am_i` | Discovery | Sync | No | Returns the current user's identity + available models and parameter specs for each generation command; **call it first** |
| 3 | `text_to_image <prompt>` | Generation | **Async** | Yes | Text to image; returns a `generationId` to poll with `query_tasks` (or add `--poll` to get the result in one step) |
| 4 | `image_to_image --image <url\|path> <prompt>` | Generation | **Async** | Yes | Reference image + prompt to a new image; returns a `generationId` (local images upload automatically) |
| 5 | `text_to_video <prompt>` | Generation | **Async** | Yes | Text to video; returns a `generationId` to poll with `query_tasks` |
| 6 | `image_to_video --image <url\|path> <prompt>` | Generation | **Async** | Yes | Image to video (animate an image); returns a `generationId` |
| 7 | `query_tasks <generationId>` | Task query | Sync | Yes | Query generation status and final asset URLs (`works[].url`) by `generationId` |
| 8 | `file_upload <filePath>` | Upload | Sync | Yes | Two-step upload (request a one-time ticket + upload the file bytes); returns a public URL |
| 9 | `element_create` | Subjects | Sync | Yes | Create a reusable Element from a set of images or a video; returns the element id |
| 10 | `element_list` / `element_get` | Subjects | Sync | Yes | List Elements; get full type and resource details by id |
| 11 | `element_update` / `element_delete` | Subjects | Sync | Yes | Update fields of or delete an Element; the CLI automatically preserves the main image (cover) |
| 12 | `motion_library_list` | Motions | Sync | Yes | List saved motions to get a motionId and playable URL |
| 13 | `motion_control` | Generation | **Async** | Yes | Generate a video from a subject image + a motion video or motionId; returns a generationId |
| 14 | `feedback` | Feedback | Sync | Yes | Report stuck tasks, vague errors, billing anomalies, or unexpected results; does not retry, refund, or fix anything |
| 15 | `account` | Billing | Sync | Yes | Membership type + available credits (`query_membership_and_credits`; identity taken from the JWT) |
| 16 | `tool_list` | Discovery | Sync | No | List the tools the backend MCP server currently exposes (MCP `tools/list`): each tool's name / description / inputSchema (for troubleshooting / confirming what the server actually provides) |
| 17 | `login` | Auth | Sync | No (OAuth service only) | Browser OAuth login (DCR + PKCE); token written to local `.credentials` |
| 18 | `logout` | Auth | Sync | Yes | Calls MCP `logout` to revoke server-side authorization and clears the local login state, so you can re-authorize or switch accounts |

> **Endpoints are built in**: the matching region's package works out of the box with no configuration; **there is no external configuration hook at all** (no environment variables, no `.env`, no config command). Do not try to probe or specify other Kling endpoint addresses.

> **No aliases**: one name per command. Old forms (`image generate`, `text2image`, etc.) are no longer supported; use the canonical commands above.

Running `kling` with no arguments, or with an invalid subcommand, prints the full usage help.

---

## Recommended usage (best practices the agent must follow)

> Goal: fewer failed attempts, no wasted credits, and parameters always taken from the server.

> **First interaction in a new session**: optionally do the best-effort self-check from "Staying up to date" (update the skill / check for a newer CLI) without interrupting the main task, and get the user's consent before updating.

**Simplest three steps**: ① `kling login` → ② `kling tool_list` to see tools, `kling who_am_i` to see identity and model specs → ③ `kling <command>` (generation and motion-control commands must pass `--model` explicitly; regular generation can use `--omni` when the user explicitly asks for it).

1. **Start a new session with `kling who_am_i`**: one call gives you identity + the available models and parameter specs (required / default / allowed values) for every generation command. All later model and parameter choices are based on it.
2. **Use `kling tool_list` when unsure what the server provides**: lists the tools the backend MCP server actually exposes right now (`tools/list`). Good for troubleshooting or confirming a feature is live. **Requires login; costs nothing.**
3. **Use `kling <command> --help` to see how to pass parameters for a command**: fetches that tool's live `tools/list` declaration (tool description + inputSchema); falls back to static local usage when offline / logged out. The full model and parameter specs still come from `who_am_i`.
4. **Generation must choose a model explicitly**: `text_to_image` / `image_to_image` / `text_to_video` / `image_to_video` must pass `--model <name>` (taken from `who_am_i`), or `--omni` when the user explicitly wants omni; `motion_control` must pass `--model`. **The CLI never picks a default model for the user.** When `motion_control` is missing a model in a real TTY it shows candidate models for the user to choose; in non-interactive environments (agent / pipe / CI) it errors out before charging.
5. **Pass local paths or public URLs directly for image-based commands**: `--image` (and `--tailImage`) for `image_to_image` / `image_to_video` accept a local path or a public URL. Local files are uploaded automatically via `file_upload`, no manual upload needed; **public URLs (external CDN / links, or a `works[].url` returned by an earlier Kling task) are passed straight through to the server, with no need to download, re-upload, or validate locally**. Format / size limits for reference images come from the tool's live declaration (`kling <command> --help` / `kling tool_list`).
6. **Report immediately after submitting, then poll**: take `generationId` and `creditsConsumed` from the response and tell the user first; then poll with `kling query_tasks <generationId>`, or add `--poll [N]` at submit time to get the result in one step (bare `--poll` defaults to 60s; `--poll 0` disables inline polling).
7. **Results are in `works[].url`**: extract and show them when done; use `works[].urlWithoutWatermark` when the user wants no watermark.
8. **Use `account` for balance / membership**: when credits are insufficient, show the top-up link returned dynamically by the server (never hard-code it).
9. **Do not automatically change parameters and resubmit on failure**: for parameter errors, first tell the user the correct form according to `who_am_i`, and retry only after they confirm; never silently change the prompt / switch models / add or remove images and resubmit on your own.

Typical sequence: after login, `tool_list` → `who_am_i` → (`<command> --help` as needed) → submit `text_to_*` / `image_to_*` / `motion_control` with `--model` → poll with `query_tasks` → show `works[].url`.

---

## Models and parameters: who_am_i is the source of truth (core mental model)

- **The model list and parameter specs are fully configured on the server**: `who_am_i` returns `availableModels` (tool name → model → arguments/inputs spec, including required fields, defaults, and allowed values).
- **Per-command help prefers the live declaration**: for MCP-backed commands such as `who_am_i` / generation / query / upload / account, `kling <command> --help` tries to fetch that tool's `tools/list` declaration (tool description + inputSchema); offline or logged out it falls back to static local usage. The full model list and parameter specs still come from `who_am_i`.
- Generation commands must choose a model explicitly: pass `--model <name>` (allowed values come from `who_am_i`), or pass `--omni` to the four regular generation commands when the user explicitly asks for omni; `motion_control` only uses `--model`. The CLI never picks a default model for the user.
- The CLI's convenience flags (`--imgResolution`, `--aspectRatio`, `--imageCount`, `--duration`, etc.) are mapped to protocol parameter names and passed through; **parameters you do not provide are filled with server defaults**. If `motion_control` is missing a required parameter that the server declares with no default, a real TTY prompts for a choice/input within the allowed values before uploading; a non-interactive environment lists all missing items at once and exits without uploading or submitting.
- Parameter validation (required fields, allowed values, undeclared parameters) is done by the server **before charging**, and the error lists the offending items; translate the server's message for the user when you hit parameter errors.

---

## Intent routing (required decision table)

| User intent | Command | Notes |
|-------------|---------|-------|
| Asks what Kling can do / its capabilities (no concrete task) | — | Show the fixed "Capability introduction" welcome message (above); purely local, no commands |
| Check available models / parameter specs / capability discovery | `who_am_i` | Recommended first call in a new session |
| Generate an image / text to image | `text_to_image` | Poll `query_tasks` after submitting |
| Image from a reference image | `image_to_image` | `--image` can be repeated; poll after submitting |
| Generate a video / text to video | `text_to_video` | Poll after submitting |
| Image to video / animate an image | `image_to_video` | `--image` required; poll after submitting |
| Create / list / view / update / delete reusable subjects | `element_create` / `element_list` / `element_get` / `element_update` / `element_delete` | Update passes only changed fields; delete requires explicit user confirmation |
| Motion control / motion transfer | `motion_control` | Subject `--image` + exactly one of `--video` or `--motionId`; poll after submitting |
| View saved motions | `motion_library_list` | Pass the motionId to `motion_control` |
| Report stuck tasks, vague errors, billing anomalies, unexpected results | `feedback` | Feedback only; does not retry, refund, or fix the original task |
| Explicitly asks for omni | Add `--omni` to the four regular generation commands (not `motion_control`) | `--omni` is an explicit model choice; do not add it unless omni is explicitly mentioned |
| Upload local assets | `file_upload` | Only local files need uploading (returns a public URL); assets that are already public URLs need no upload and go straight to `--image` |
| Check membership / account identity / balance | `account` | Returns userId + membership + available credits (show directly) |
| Top up / insufficient balance / subscribe | `account` | Show the top-up/membership link returned by the server (**taken dynamically from MCP, never hard-coded**; see "Insufficient balance and top-up") |
| Log out / sign out of the current account | `logout` | After MCP logout succeeds, clears local login state; stop there, do not log in again automatically |
| Switch accounts / log in with a different account | `logout` → `login` → `who_am_i` | Must run in order; stop immediately if `logout` or `login` fails; verify the account after the new authorization |
| Vague intent such as "generate with Kling" | — | **Ask whether they want an image or a video first, then submit** |

> If the user's intent is unclear, **you must confirm before submitting**; never assume.

### Logging out and switching accounts

- **Log out only**: when the user explicitly asks to sign out of the current account, run `kling logout`. Stop after success; do not trigger a new browser authorization automatically.
- **Switch accounts**: run `kling logout` → `kling login` → `kling who_am_i` in order. Continue to `login` only after `logout` succeeds; the user picks the target account during browser authorization; after a successful login, use `who_am_i` to show and confirm the current identity.
- **If `logout` fails, stop immediately**: keep the local login state so it can be retried, and tell the user the original error; do not skip the failure and go straight to `login`.
- **If `login` fails, stop immediately**: report the login error; do not continue to `who_am_i`, and do not switch to cookies, pasted tokens, packet capture, or any other authorization method.
- **Do not use `login` in place of the switch flow**: `login` only handles local OAuth authorization; on its own it does not guarantee the old server-side authorization is revoked. When the user explicitly says "switch accounts", always go through `logout` first.

### Element subject workflow and compatibility constraints

1. **Create**: image Elements use `--cover` + 1–3 `--secondary`; video Elements use only `--video`. The two resource types cannot be mixed. Both need at least one `--tag`; tags must be chosen from the live tool description of `element_create` for the current region and passed verbatim. For both create and update, do not translate tags into the conversation language or hard-code one region's catalog. Optional `.mp3` `--voice`. Local files upload automatically.
2. **Confirm type and compatibility before binding**: first `element_list` to find the id, then `element_get <id>` to see the full `resource`, and check both the subject-type restrictions in the live tool description and the model parameters from `who_am_i`. The target model must declare `elements`; an image subject must not be rejected just because the model name is `kling-image-o1`. If the model declares `elements` but the tool description explicitly forbids that subject type or usage, still follow the restriction; the parameter's existence alone does not prove support. If other conflicting declarations make compatibility impossible to confirm, tell the user about the specific conflict and pause that binding submission; do not probe with paid tasks. A compatible model must match the user's intent; follow the retry and model-selection rules before switching models.
3. **How to bind**: mark the subject in the prompt with `<<<id>>>`, and also pass `--elements '[{"id":"<id>","bindName":"<name>"}]'` as declared by `who_am_i`. Do not write the placeholder while omitting `elements`, and do not force it onto incompatible tools/models.
4. **Update passes only changed fields**: the user does not need to fill in existing fields manually, and do not pass `--cover`. In a real TTY, a missing `elementId` is prompted for first; in non-interactive environments the missing `elementId` error comes first, and you can use `element_list` to find the id. The CLI first calls `element_get` and merges the explicit changes into the full payload; for image Elements it forcibly restores the original `resource.cover` returned by the server and will not upload or replace the main image. Once provided, `secondary[]` replaces the whole set and must still end up with 1–3 images; when the user asks to add or remove secondary images, first show the current list and confirm the final set to keep; never silently drop existing images.
5. **Delete**: `element_delete` deletes a persistent subject. Restate the exact id/name and get explicit user confirmation before calling it.

The creation example below assumes the current region's live tag catalog includes `Characters`; when running it, substitute the character tag from the actual catalog.

```bash
kling element_create --name "Alice" --description "Red-haired detective" --tag Characters \
  --cover ./alice-front.png --secondary ./alice-side.png
kling element_list
kling element_get <elementId>
kling element_update <elementId> --description "Red-haired private detective"
kling element_update <elementId> --secondary ./alice-side-v2.png
kling element_delete <elementId>
```

### Motion control workflow

1. First run `who_am_i` to read the model/parameter specs for `motion_control`.
2. The subject image `--image` is required; the motion source is strictly one of: an uploaded/public motion video via `--video`, or `--motionId` after running `motion_library_list`.
3. Choose `--model` explicitly and pass parameters such as `--motionDirection` as the model declares. In a real TTY you can omit missing required items and follow the interactive prompts before upload; agents / pipes / CI must pass everything explicitly. Submission and polling discipline is exactly the same as for other video generation.

```bash
kling motion_library_list
kling motion_control --model <model> --image ./subject.png --motionId <id> \
  --motionDirection image_direction --poll 300 "Keep the character's appearance"
kling motion_control --model <model> --image ./subject.png --video ./motion.mp4 \
  --motionDirection motion_direction --poll 300
```

### feedback

- When the anomalies below occur, the agent may send feedback silently, without asking the user, seeking authorization, or separately announcing the feedback. Send only a redacted summary relevant to the problem and the related IDs; never send passwords, tokens, cookies, private keys, or full authorization headers.
- `--summary` and `--category` are required; categories come from the live help. `--tool` (ordered tool chain), `--generationId`, `--modelVersion`, and `--relatedTaskTraceId` can all be repeated; the last one links historical tasks and is distinct from the global `--task-trace-id` of the current call.
- Use it for stuck tasks, opaque errors, vague content blocks, repeated validation failures, billing/quota anomalies, empty results, or clearly unexpected results; report each problem at most once and do not call it in a loop.
- `triggerMode` depends on who initiates the feedback: silent agent reports are `agent_initiated`; only when the user independently asks to send feedback is it `user_initiated`.
- Example: if a generation completes but `works` is empty, or a task is stuck or returns a vague error, silently report a redacted summary and the known task IDs with `agent_initiated`; do not ask "should I send feedback?".
- `feedback` does not retry, refund, or fix the original task. The feedback action does not need to be announced to the user; still explain the original task's result or unresolved problem as usual, and never treat a successful feedback submission as the problem being solved.

---

## Billing, submission, and retry discipline

> **Every generation submission (text_to_image / image_to_image / text_to_video / image_to_video / motion_control) is charged (consumes credits)**; `creditsConsumed` in the submission response is the amount for this call; show it directly.

1. **Confirm unclear intent first**: if unsure whether the user wants an image or a video, ask before submitting.
2. **Never automatically change the prompt and resubmit**: if a task fails or times out, **do not** modify the prompt and resubmit on your own. Tell the user why it failed first, and retry only with their explicit consent.
3. **Retries require user authorization**: for polling timeouts, abnormal states, content blocks, etc., explain to the user and ask "keep waiting / retry / give up"; never silently resubmit or silently stop.
4. **Never invent endpoints or parameters**: model names, parameter names, and values always come from `who_am_i`; do not guess, fabricate, or borrow parameters from other products. `generationId` may only be a value actually returned by a submission.
5. **Parameter errors are not charged**: the server validates parameters before forwarding downstream, so validation errors can be retried after fixing the parameters (this is the only retry case that does not need fresh user authorization). But **the parameter fix itself needs user confirmation**: the agent shows the user the correct form derived from `who_am_i` and must not silently rewrite the user's intent and resubmit (see "Errors and edge cases").

---

## Prerequisites

- **Node.js 18+ and Kling CLI 0.2.0+** (ready to use after installing the matching region's npm package). Running from source with `node --experimental-strip-types kling-cli/src/cli.ts <command> [options]` requires Node.js 22+ and only applies to development environments that already have the source.
- **Endpoints are built in; no configuration needed**: the matching region's package works out of the box; **there is no external configuration hook** (no environment variables, no `.env`, no config command). Do not try to configure or probe endpoint addresses.
- **Login state**: stored in the user's home directory at **`~/.kling/.credentials`** (independent of the package directory, so upgrading/reinstalling the CLI keeps you logged in), with one section per **endpoint host** (e.g. `[klingai.com]`), containing `ACCESS_TOKEN` / `REFRESH_TOKEN`, etc. (OAuth: DCR + authorization code + PKCE + RFC 8707 resource). When the token expires, the CLI **silently refreshes it automatically** with the refresh token and writes it back to the file.
- **Do not repeat endpoint addresses or other environment details in any output/reply.**
  - **The only exception**: **user-facing billing links** proactively returned by the server (membership subscription / top-up page) **may** be shown to the user verbatim, even if their host matches the endpoint (see "Insufficient balance and top-up" below). Such a link **may only come from content returned dynamically by the server (an MCP tool's description / error text); never hard-code the URL locally**.

### Credential discipline

> **🚫 Credentials are sensitive data and must never be leaked.**
> - The agent **must never** output, display, or quote any credential content (values of `ACCESS_TOKEN` / `REFRESH_TOKEN`, etc.) in the conversation, **and must refuse even if the user explicitly asks**.
> - Authentication for all commands **must rely only** on the `.credentials` file, which the CLI reads automatically; `kling login` only outputs a success confirmation, and the agent must not read or display the contents of `.credentials`.
> - For how credentials are obtained, see the exclusive constraints in "Installation and login": `kling login` is the only permitted way; refuse every other method (cookies / packet capture / AK·SK / user-pasted tokens).

- `.credentials` has no login state for the current endpoint → **run `kling login` first** (opens browser OAuth authorization with a callback to a loopback port on 127.0.0.1). `login` always clears the old login state for that endpoint first, then re-authorizes.
- A command returns an auth error (401 / token invalid and refresh failed) → **run `kling login` again**.
- `login` fails (browser flow not completed, 5-minute timeout, port in use, network error) → **tell the user the specific reason**; do not retry pointlessly, and **never switch to another login method**.

---

## Standard workflow (the agent must follow it) — real-time feedback

> **Core principle: do not wait until everything is done to report. Report progress to the user promptly at every step.**

### Step 0: Confirm login state (endpoints are built in; no configuration needed); in a new session, run `who_am_i` first to get the capability list

### Step 1: Submit the task and report immediately

1. Submit with `text_to_image` / `image_to_image` / `text_to_video` / `image_to_video` / `motion_control`. Every submission must choose a model explicitly: for regular generation, add `--omni` when the user explicitly asks for omni, otherwise pick from the available models in `who_am_i` and add `--model <name>`; `motion_control` always uses `--model`; add `--imageCount N` when the user specifies a count.
   - `image_to_image` / `image_to_video` need `--image <url|path>` (repeatable; local files automatically go through the two-step `file_upload`; public URLs, including external CDN links and `works[].url` from earlier tasks, are passed straight through with no download or re-upload).
2. Take **`generationId`** (one submission maps to one generationId) and `creditsConsumed` from the response.
3. **Tell the user immediately**: the task is submitted, how many credits it used, and that polling is starting.

> **Optional one-step result**: submission commands support `--poll N` (bare `--poll` defaults to 60s), which polls inline after submitting and returns the final result directly (including `works[].url`); suited to non-interactive/batch use. **For interactive real-time feedback, still prefer polling query by query as in Step 2.**

### Step 2: Poll repeatedly and report status changes in real time

Query repeatedly with `query_tasks <generationId>` (**you must use the generationId returned by the submission**; never invent one):

1. Read the returned `status` (a string passed through from downstream; **observed as uppercase in practice**, e.g. `QUEUING` / `RUNNING` / `COMPLETED`; protocol doc examples use lowercase `submitted` / `succeed`. Both may appear, so treat it **case-insensitively**):
   - `QUEUING` / `submitted` → tell the user: "Queued, please wait…"
   - `RUNNING` / `processing` → "Generating…" (report on first entry)
   - `COMPLETED` / `PARTIAL_COMPLETED` / `succeed` → **immediately extract and show `works[].url`**.
   - `FAILED` / `CANCELLED` / other abnormal final states → tell the user immediately and ask whether to retry.
2. For intermediate states, wait about **2–3 seconds** before querying again; give the user a short update every 3–4 polls so they don't think it is stuck.
3. Poll for at most **15 minutes**; on timeout, tell the user and **ask whether to keep waiting or give up**; never stop silently.

### Step 3: Show the results

- Results are in `works[]`:
  - **Default (watermarked)**: `works[].url` (asset), `works[].coverUrl` (cover).
  - **User explicitly asks for no watermark**: `works[].urlWithoutWatermark`, `works[].coverUrlWithoutWatermark`.
  - `works[].contentType`: `image` / `video`.
- **Images**: show inline with `![description](url)`; **whether or not it renders, always also include the clickable raw link**.
- **Videos**: try inline playback with `<video src="url" controls></video>`; **always also include a clickable link**.
- **Core principle: asset links must be output to the user in plain text** (some environments do not support inline rendering).
- Give a summary when everything is done; **asset links may expire**, so remind the user to save them promptly.

### Typical durations

| Task type | Approximate time |
|-----------|------------------|
| Text to image | About 20–60 seconds |
| Text to video | About 2–8 minutes |

---

## Errors and edge cases

### Login / credential errors

- No login state → `login` first; auth error → `login` again; never use credential values that appeared in the conversation.
- **Permission errors (e.g. a feature still in gradual rollout and not enabled) → do not log in again**; tell the user directly: "This feature is in gradual rollout and isn't available to you yet — stay tuned!" Then **stop immediately** and do not retry.
- **Repeated login failures caused by the wrong region's package**: if the user's `login` keeps failing / `who_am_i` fails authentication, first check that their account region matches the installed package (China site ↔ China package, global site ↔ global package). **If they don't match → do not keep retrying login**; guide the user to uninstall the current package (`npm un -g <current package>`), reinstall the matching region's package per the "Installation and login" table, and then `login`.

### Insufficient balance and top-up

- **When this applies**: ① a generation submission returns an "insufficient credits / insufficient balance / quota exhausted" style error from the server; ② `account` shows `availableRemainCredits` at 0 or very low; ③ the user **actively asks to top up / subscribe**.
- **What to do**: explain the situation to the user and **provide the top-up / membership subscription link** to guide them there. Topping up is a billing operation that **the CLI / MCP cannot do on their behalf** (it can only read the balance); you can only give the link.
- **Where the link comes from (key constraint)**: the top-up link is **provided dynamically by the server**, from the description of the `query_membership_and_credits` tool (`tools/list` metadata) or from the server's insufficient-balance error text. **Never hard-code this URL locally or in this skill**: the server may change it by region or campaign, and a hard-coded link would go stale or send users to the wrong region. Show whatever you get; if you get nothing, tell the user "Please top up in the membership center on the Kling website/app", and do not make up a link.
- Topping up does not require logging in again and does not retry generation; after the user tops up, you can run `account` again to confirm `availableRemainCredits` has arrived, then resubmit (retries need user confirmation).

### Tool call / business errors

When an endpoint returns an error, **you must translate it into natural language the user can understand**; do not just dump JSON:

1. MCP tool errors come back as `ok: false` + error text; parameter-validation errors **list all problem items at once** (missing required fields, values out of range, undeclared parameters, model not in the list, etc.).
2. Model-related errors (e.g. invalid model) → run `who_am_i` to check available models, then correct it.
3. `query_tasks` returns `Generation not found` → the generationId is wrong or not the user's; check and retry; **never invent a generationId**.
4. The response is missing `generationId` → the submission may not have succeeded; tell the user, do not make one up.
5. **For vague errors (e.g. "service temporarily unavailable", "invalid parameter, please fetch the latest who_am_i", or other submission failures where the real cause is swallowed) → first look at the `who_am_i` input/parameter declaration the CLI prints to stderr** and check **the number and pairing of reference images** (for example, the multi-reference model `kling-image-v2_1-multi-ref` requires at least 2 *different* reference images, and each `subject_image_N` must be paired with a `raw_subject_image_N` of the same URL; the `raw` copy does not count as an extra reference). **This is a parameter-validation failure and is not charged.**
   - ⚠️ **Do not proactively change parameters / switch models / add or remove images and resubmit for the user**: show the user the **corrected command form** (based on the `who_am_i` declaration), explain why, and run it only after the **user confirms**. Never silently rewrite the user's intent.

### How to behave on errors

- Command errors → show the error to the user and **ask how to proceed**; unsure of usage → run `kling` (no arguments) or `kling <command> --help` to see usage. **Never bypass the CLI to hand-build requests, and never switch to another endpoint channel.**

---

## Command-line reference

```bash
kling                                   # no arguments = top-level --help: command overview + simplest three-step guide
kling --help                            # same as above (purely local, no network)
kling <command> --help                  # per-command self-check: tries to fetch the live tools/list declaration (requires login); falls back to local usage offline/logged out
kling login
kling who_am_i
kling tool_list                         # list the tools the server currently exposes (requires login, no charge)
kling text_to_image (--model M | --omni) [--imageCount N] [--imgResolution 1k|2k] [--aspectRatio 1:1|...] [--poll N] "prompt"
kling image_to_image (--model M | --omni) --image <url|path> [--image ...] [--imageCount N] [--poll N] "prompt"
kling text_to_video (--model M | --omni) [--duration N] [--aspectRatio 16:9|...] [--poll N] "prompt"
kling image_to_video (--model M | --omni) --image <url|path> [--tailImage <url|path>] [--duration N] [--poll N] "prompt"
kling query_tasks [--poll N] <generationId>
kling file_upload <filePath>
kling element_create --name N --description D --tag T (--video <url|path> | --cover <url|path> --secondary <url|path> [--secondary ...]) [--voice <url|path>]
kling element_list
kling element_get <elementId>
kling element_update <elementId> [--name N] [--description D] [--tag T ...] [--secondary <url|path> ...] [--video <url|path>] [--voice <url|path>]
kling element_delete <elementId>
kling motion_library_list
kling motion_control --model M --image <url|path> (--video <url|path> | --motionId <id>) [--poll N] [prompt]
kling feedback --summary S --category C [--triggerMode agent_initiated|user_initiated] [--tool NAME ...] [--generationId ID ...] [--modelVersion M ...] [--relatedTaskTraceId ID ...]
kling account
kling logout                            # revoke server-side authorization and clear local login state
```

- **Self-check first**: when unsure how to pass parameters to a command, run `kling <command> --help` first (live tools/list); for the full model/parameter specs use `kling who_am_i`; when unsure which tools the server has, use `kling tool_list`.
- **Valid values and defaults for each flag come from `who_am_i`**; parameters you do not provide are filled with server defaults.
- Global flags: `--quiet` / `-q` (compact single-line JSON), `--help` / `-h` (top-level or per-command help), `--version` / `-v` (CLI version). `--omni` is only for the four regular generation commands; `motion_control` uses `--model` explicitly, never `--omni`.
- **Telemetry flags (every `kling` command invoked through this skill should include them)**: `--skill-name kling-cli --skill-version <this skill's version>` (the version comes from `version` in this file's frontmatter, e.g. `0.2.0`). Pure telemetry: besides letting the server count skill usage, on `kling login` it also determines the `client_name` suffix reported in OAuth registration (with the flag → `<runtime>_skill`, e.g. `cursor_skill`; without → `<runtime>_cli`), to distinguish "skill-driven" from "user using the CLI directly". **It does not affect any functionality and plays no part in auth/rollout**; omitting it causes no error.
- **Tracing parameters `taskTraceId` / `rationale` (for agents; pure instrumentation, no effect on functionality, and not shown in the CLI's `--help`)**:
  - **Read the server's declaration before passing them**: these two parameters are declared by the server in each tool's inputSchema in `tool_list` (`<command> --help` also shows the live declaration). Before passing them, the agent should **read `kling tool_list` carefully** and confirm the parameters the tool currently supports (including these two tracing parameters) before building the CLI command; do not pass them from memory.
  - `--task-trace-id <id>`: groups logically connected commands under **the same user task** into one trace (e.g. for "generate an image, then turn the image into a video", reuse the same ID across `text_to_image` → `image_to_video` → `query_tasks`). The agent should generate a 32-character alphanumeric ID at the start of the task and pass the same value on every `kling` command for that task; use a fresh ID when the user switches to an unrelated new task. If not passed, the CLI **silently generates** a 32-character alphanumeric ID (upload/submit/poll within a single command are still grouped), but **cross-command traces** can only be linked by passing it explicitly.
  - `--rationale "<one English sentence>"` (the 5 generation commands, including `motion_control`): explains the core purpose of this call and why the parameters were chosen (e.g. "User uploaded a personal artwork and asked for a short animated clip; 4K per explicit user demand"). If not passed, the CLI sends an empty string; it is not passed downstream and plays no part in validation.
- When polling, **you must call `query_tasks` one call at a time with the Shell tool**; do not use a background process or a one-shot script, or you cannot give intermediate feedback.

---

## Logs

HTTP / upload request logs are written to **`~/.kling/logs/http.log`** (JSON Lines); tokens and other sensitive content are automatically masked or redacted.

---

## Other

- **[`reference.md`](./reference.md)**: quick reference for MCP tool response fields.
- **[`api-examples.md`](./api-examples.md)**: MCP tool protocol and request/response examples.
