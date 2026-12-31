# 10 — AI Toolbox (gui_app.py & Studio)

> Reference for the AI media generation toolbox: CLI + CustomTkinter studio GUI.
> Dev/Test only — no API key is ever harvested automatically. Date: 2026-12-31.

---

## 1. Entrypoints

```bash
# from the repository root — module form
python3 -m docs.toolbox.ai_toolbox.gui_app

# or directly
python3 docs/toolbox/ai_toolbox/gui_app.py
```

- `gui_app.py` opens the CustomTkinter studio (`gui/app_window.py`) and falls
  back to the classic tkinter window when `customtkinter` is not installed.
- CLI: `python3 -m docs.toolbox.ai_toolbox --help` for the full command overview.

---

## 2. Studio capabilities (Rev. 116–118)

| Feature | Description |
|---|---|
| 5 media types | Image · Video · Voice (`audio`) · Sound/SFX · Music — text-to-X and reference-to-X |
| References | up to 10 reference files per job, validated per modality |
| Model slots | 10 editable slots (model ID + provider + enabled) — parallel A/B runs |
| Parallel options | media types · presets · output formats concurrently |
| Studio engine | `openrouter_payloads.py` + `openrouter_client.py` — image edit with markup overlay, video async polling + Cancel |
| Media helpers | `media_utils.py` — data-URI encoding, RGBA markup export, media-pool import |
| GUI modules | tabs / preview / markup / config modules under `gui/` |
| Launch assets | `assets/` — cross-platform launchers + desktop integration (Linux .desktop, macOS .app, Windows shortcut) |

---

## 3. GUI layout

- 2-column studio layout: **left** = generation controls (media type, model
  slots, provider + config, asset type, preset, prompt, collapsible advanced
  options, Generate); **right** = live preview + queue status + active-jobs strip.
- All long-running work runs in a background worker thread — the window never freezes.
- Three collapsible accordion sections (collapsed by default): **Reference
  files** · **Model slots** · **Parallel options**.
- Menu: File → Config… | Reload JSON | Exit · Tools → Status / Optimize /
  Publish / Batch · Help → About.

---

## 4. Budget guardrails

| Guard | Behaviour |
|---|---|
| `budget_guard.py` | `BudgetTracker` — every paid generation passes the budget gate BEFORE any network call |
| Per-provider caps | daily / monthly USD caps per provider |
| Overall cap | optional fixed *Budget for generation* (`budget.total`) |
| History | job history at `output/jobs_history.json` |
| CLI | `budget show\|set` — set daily/monthly caps |

---

## 5. Security model

- **OS keyring first** — keys live in the OS keyring; runtime env vars override
  and are never written to disk. Fallback: per-user `keys.json` (0600, outside repo).
- **Zero-exposure UI** — key fields always masked; status labels only
  ("Configured in Keyring" / "Configured via Environment" / "Missing").
- **SecretVault** — the vault hands a key only to a short-lived request callback
  (`execute_authorized_request(provider, cb)`); `repr()`/`str()` render
  `<SecretVault: PROTECTED>`.
- **No auto-harvesting** — keys are entered manually via the config popup.

---

## 6. Configuration files (all in `docs/toolbox/ai_toolbox/config/`)

| File | Role |
|---|---|
| `config/config.json` | toolbox settings — providers, budget, active provider, output dir, project paths |
| `config/configproject.schema.json` | complete JSON schema (settings + project data + combined config) |
| `config/configproject.schemaexample.json` | complete template (all sections in one file) |
| `config/configproject.confproject.json` | combined project config — `file_formats`, `asset_types`, `presets`, `manifest` |
| `config/configproject.confprojectexample.json` | template for the combined project config |

- Paths inside the toolbox folder are stored **relative** (no `/home/...` paths).
- Config resolution: project `config/config.json` → `CINEHAUS_TOOLBOX_CONFIG_DIR`
  env override → OS user config dir fallback.

---

## 7. Presets (cinema-ready)

| Preset | Ratio | Default px | Use case |
|---|---|---|---|
| `movie_poster` | 2:3 | 1080 × 1620 | movie posters |
| `display_landscape` | 16:9 | 1920 × 1080 | digital signage |
| `display_portrait` | 9:16 | 1080 × 1920 | portrait kiosk displays |
| `marketing_banner` | 21:9 | 2560 × 1097 | ultra-wide banners |

Custom sizes accepted: `--preset 1280x720`.

---

## 8. CLI command reference (selection)

| Command | Purpose |
|---|---|
| `generate` | generate one asset (single or parallel flags) |
| `generate-batch` / `generate-parallel` | batch / multi-model parallel generation |
| `config-ui` | Configuration Settings Popup (tkinter) |
| `status [--json]` | providers, budget usage, output health, history |
| `models [--search Q]` | model catalog with capabilities |
| `gui-script --file PLAN.json` | drive the GUI via an agent action plan |
| `keys status\|set\|remove` | masked API key management (agent-safe) |
| `budget show\|set` | daily/monthly budget caps |
| `optimize --input FILE` | optimise image to WebP |
| `import FILE…` | register generated files into the media pool |

---

## 9. Related docs

- `docs/toolbox/ai_toolbox/README.md` — full toolbox manual
- `docs/toolbox/ai_toolbox/GUIDE.md` — operator walkthrough
- `docs/toolbox/ai_toolbox/GUI_ARCHITECTURE.md` — GUI module map + threading
- [09_DIRECTORY_STRUCTURE.md](09_DIRECTORY_STRUCTURE.md) — docs/ tree
