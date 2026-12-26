# The Game Dev Playbook

*Decisions settled by Michael with Edison and Devin, Dec 23–24, 2026. The deep
reference is Devin's guide: [docs/game-development-guide.html](docs/game-development-guide.html).
This file is the short, opinionated version — our rules, not the research.*

## 1. The engine rule (Michael, 2026-12-23)

> **If I KNOW upfront that it's going to be a 2D game and web only, then
> choose Phaser. Otherwise Godot.**

- "Web only" must be a real commitment. Any chance of later native (mobile
  apps, Steam, TV, console) → start in **Godot**. Godot exports to web fine;
  Phaser → native is a rewrite.
- Godot also does 3D; Phaser doesn't. Carve-out: vector-style games where
  **Rive** is the look — Rive for HUD/vector elements, Godot still the safer
  primary for a platformer.
- Blender → Godot 3D bridge is **glTF (.glb)**: Blender exports natively,
  Godot imports natively, rigs and animations transfer. Procedural Blender
  materials/shaders do NOT transfer — keep materials flat, do the final look
  in Godot or bake. Collision is a Godot-side job.

## 2. Who builds what

- **Prototype with Edison.** Exploration, art direction, sprite tests, and a
  playable web demo (Phaser, in a Muse space). Edison's edge is the feedback
  loop: build → verify on screen → fix → playable link, all in one chat.
  Edison cannot run Godot — no engine in his environment — so Godot code from
  Edison would be written blind. Don't route it there.
- **Production with Devin.** Once a prototype proves out, version control,
  consistent iteration, and production move to Devin — specifically the
  **Product Engineer** bot, which owns game dev since Dec 24, 2026 (it
  absorbed the Game Studio and iOS Engineer lanes). Edison does QA
  (spec-compliance review + live verification) since Dec 24, 2026 — the
  QA Engineer bot was deleted. Roblox projects route to the dedicated
  **Roblox Engineer** bot (Dec 25, 2026) — see section 6.
- **The handoff is a prompt + a repo.** Edison drafts the handoff (design
  brief, asset manifest, what the prototype proved), Michael gives it to
  Devin, Devin builds in the repo. The repo is the source of truth.
- **Tip for Devin:** a Godot MCP (e.g. Godot MCP Pro, ~$15, or the open-source
  Godot AI) gives the agent a live editor loop — run the game, inject input,
  screenshot, smoke-test — on the machine where Godot is installed. That's
  Devin-side tech; it closes the same verification gap Edison has with Phaser.

## 3. The art pipeline

- **Explore with Edison, manufacture with fal.** Edison for one-off and
  conversational work: likeness iteration from reference photos, style tests,
  in-context edits. fal for pipelines: API-driven, seeded, manifest-logged
  batches that Devin can script.
- **fal is connected on Devin's side** (Edison's fal MCP connect is parked —
  Muse-side connect failure, Dec 2026). Edison can still drive fal's web
  playgrounds through Michael's signed-in browser for one-offs.
- **fal tool-call notes (from Devin, Dec 2026) — read before calling:**
  - Model params must be nested inside the required `input` object, never top-level.
  - `recommend_model` requires `task` and returns `next_call.endpoint_id` +
    `decision_id` + `input_contract` — build `input` from the contract.
  - `run_model` and `estimate_cost` require `endpoint_id` + `input`.
  - `submit_jobs` requires a `requests` array (each: index, endpoint_id, nested input).
  - Live tool names are plural: `submit_jobs`, `wait_for_jobs` (some docs show singular).
  - Do NOT use `strict: true` function calling for fal tools — fal's open
    input object is incompatible with strict schema rules.
- **What fal uniquely adds:** a trained LoRA of Michael for likeness at scale;
  3D mesh generation (Tripo/Rodin/Hunyuan class models); video *without*
  Michael in it (Seedance/Kling/Veo bench, start/end-frame control). Shots
  *with* Michael stay on Edison/Muse Video.
- **Sprite discipline:** locked style prefix on every generation; flat, unlit;
  no baked text; draft batch → contact sheet → Michael approves → final
  batch; call caps; an asset manifest logging model ID + seed + terms for
  every shipped asset. AI generation is weak at animated sprite sheets
  (frame-to-frame drift) — generate a hero frame, approve it, generate
  actions from the hero, then clean up mechanically (chroma-key, component
  isolation, uniform cells, atlas JSON).

## 4. Auth in games (rarely needed)

- Most games don't need an identity provider — platform identity suffices.
- **Phaser:** Auth0 is first-class (official SPA SDK, Authorization Code + PKCE).
- **Godot:** no official SDK. Hand-rolled OAuth/OIDC: system browser + PKCE +
  loopback/deep-link on native exports, JavaScriptBridge to the SPA SDK on
  web exports, Device Authorization Flow for TV.
- Only add an IdP for cross-platform accounts, player portals, or commerce.

## 5. Case study: QC Dash (Dec 24, 2026)

A Ghibli-esque 2D platformer across Davenport, Iowa, designed in one evening:
aggressive riverfront geese (3 tiers), Whitey's cones + Happy Joe's slices,
3 hearts, day-long lighting arc from NorthPark Mall to a Centennial Bridge
sunset. Phaser prototype built by Edison in a Muse space with generated
painterly art and a sliced style-B sprite of Michael. Proof the flow works:
brief → art → playable in hours. Production port (if it graduates) goes to
Devin's Product Engineer in Godot, using the prototype as the spec.

## 6. The Roblox + Rojo workflow (proven Dec 25, 2026 — roblox-rlgl)

Roblox games don't follow the Phaser/Godot split above; they run on this
loop, proven end-to-end on the family Red Light Green Light POC.

**Why Rojo, not Studio MCP:** Roblox auth blocks Devin's cloud machines
(CAPTCHA at signup; Studio sign-in's authorization code fails because the
cloud Mac's outbound IP alternates mid-flow). Devin therefore never touches
Studio or a Roblox account. It writes Luau in the repo; Rojo syncs it into
Michael's Studio. Studio MCP is benched unless Devin ever gets a Studio
session that can actually sign in.

**Roles:** Michael = producer/ops (community, assets, sync, playtest,
publish). Devin = **Roblox Engineer** bot (all Luau; writes blind — it
cannot run the game). Edison = spec, handoff, and QA review of every PR
before playtest.

**The loop:**

1. Michael + Edison iterate on the design.
2. Edison publishes the repo with the spec and handoff (POC-SPEC.md,
   DEVIN-HANDOFF.md).
3. Michael points Devin (Roblox Engineer) at the repo. Devin reviews,
   answers/asks clarifying questions in the issue, then builds.
4. Michael points the PR to Edison for an honest spec-compliance review.
5. Michael clones the repo locally and serves from a terminal (Ghostty —
   no editor needed). The toolchain manager is **Rokit**, Aftman's
   successor (Aftman is in minimal maintenance; its Homebrew formula is
   disabled). One-time per machine: install Rokit via its install script.
   The project pins its Rojo version in `rokit.toml` — committed, so it
   travels with the repo. Per clone: `rokit install`, then `rojo serve`.
6. In Roblox Studio, the Rojo plugin connects to the local server (the
   plugin is the client; the server is already running).
7. Code syncs into Studio — and keeps syncing live. Devin merges a fix →
   `git pull` → it's in the open Studio session.
8. Michael plays and leaves feedback. Feedback becomes Devin's next PR —
   back to step 4.

**Two rules that are easy to miss:**

- **Sync ≠ publish.** File → Publish to Roblox is what saves the place for
  players. Syncing only fills the open Studio session.
- **Assets take the audit detour.** Free Creator Store models are the #1
  backdoor vector. Insert candidates into a scratch Baseplate place, run
  the audit script (`tools/audit-model.luau`) in Edit mode, and only move
  models with 0 findings into the real place. Never hit Play in a place
  holding unaudited models.
