# Review: adding a Zoom Reset action to the Navigation options

Status: analysis + decision record for a **standalone PR** (`feature/zoom-reset`,
branched from `upstream/master`). Branches are kept strictly separated:

- `feature/tecknet-support` — Tecknet device support only, no zoom-reset work.
- `feature/zoom-reset` — zoom-reset PR only, based on `upstream/master`.
- `feature/zoom-reset-test` — throwaway integration branch (Tecknet support +
  zoom-reset) used to try the action against the Tecknet MS029 device. Never
  opened as a PR.

## What "Zoom Reset" means

Browsers, editors, PDF viewers and Explorer reset the zoom level with
**Ctrl+0** (Windows/Linux) and **Cmd+0** (macOS). Adding it as a
`zoom_reset` action lets any button, gesture direction, ring slot or wheel
mapping restore 100% zoom — the counterpart of the existing `zoom_in` /
`zoom_out` actions, which already live in the `Navigation` category.

## Decisions

| Question | Decision | Why |
| --- | --- | --- |
| Action id | `zoom_reset` | Matches the `zoom_in` / `zoom_out` naming scheme. |
| Label | `Zoom Reset` | Title case like the other action labels; translated through `_ACTION_TR`. |
| Category | `Navigation` | Next to Zoom In / Zoom Out in the picker and the README tables. |
| Windows | `[VK_CONTROL, VK_0]` (`VK_0 = 0x30`) | Ctrl+0; `VK_OEM_PLUS`/`VK_OEM_MINUS` neighbours already carry the same comment style. |
| Linux | `[KEY_LEFTCTRL, KEY_0]` | `KEY_0 = 11` already exists in the Linux key table. |
| macOS | no `keys`, handled in `_execute_mac_action` | Like `zoom_in`/`zoom_out`, the key comes from the active layout: `_zoom_shortcut_keys("0", kVK_ANSI_0)`. On AZERTY the digit `0` needs Shift, which the helper resolves. That helper only exists on the Tecknet branch, so the PR against `master` sends a plain `[kVK_Command, kVK_ANSI_0]` and the layout-aware call is folded in once Tecknet support (or an equivalent digit-table helper) lands upstream. |
| macOS repeat count | **1 press**, not `_ZOOM_REPEAT = 3` | Repeating a reset is pointless and it would fire Cmd+0 three times in apps where Cmd+0 is not a zoom reset (Cmd+0 = "actual size" in others, but also often unbound). Zoom in/out repeat because a gesture is a coarse step; a reset is idempotent. |
| Side-wheel (hscroll) mapping | excluded | `core/engine.py:_ZOOM_ACTIONS` stays `{zoom_in, zoom_out}`: the hscroll zoom state machine emits directional steps, and a reset has no direction. No wheel mapping, no engine change. |
| Actions Ring | short label + own icon | Every action id in each platform's `ACTIONS` table must appear in `RING_LABEL_MAP` and `RING_ICON_MAP` (guarded by tests), and the icon file must exist in `images/icons/ring/`. |
| Icon | new `magnifying-glass-reset.svg` | Reusing `magnifying-glass` (Find) or `arrow-counter-clockwise` (Undo) would read wrong inside the ring; a dedicated glyph keeps the icon set 1:1 with meaning. |
| Translations | fr / zh_CN / zh_TW | `Zoom Reset` → `Réinitialiser le zoom`, `重置缩放`, `重設縮放` (ring short label in French only — `_RING_TR` has no Chinese tables). |
| Stub table | untouched | The unsupported-platform stub `ACTIONS` table has no zoom entries at all. |

## Touchpoints (file:line, line numbers as of `feature/tecknet-support` @ `c734c3d`, where the layout helper exists)

1. `core/key_simulator.py:270` — add `VK_0 = 0x30` beside the `VK_OEM_*` constants.
2. `core/key_simulator.py:663-672` — win32 `ACTIONS`: `zoom_reset` after `zoom_out`.
3. `core/key_simulator.py:786` — win32 `execute_action`: table-driven, **no change**.
4. `core/key_simulator.py:1418-1432` — macOS `_execute_mac_action`: single
   `send_key_combo(_zoom_shortcut_keys("0", kVK_ANSI_0))` and `return True`.
5. `core/key_simulator.py:1632-1640` — darwin `ACTIONS`: `zoom_reset` with
   `"keys": []`.
6. `core/key_simulator.py:1778` — darwin `execute_action`: **no change** (it
   calls `_execute_mac_action` first).
7. `core/key_simulator.py:2175-2184` — linux `ACTIONS`: `zoom_reset` with
   `[KEY_LEFTCTRL, KEY_0]`.
8. `core/key_simulator.py:2342` — stub `ACTIONS`: **no change**.
9. `core/key_simulator.py:2395` — `execute_hscroll_zoom_step`: **no change**
   (guarded by `if action_id in ("zoom_in", "zoom_out")`).
10. `ui/actions_ring_overlay.py:79-80` — `RING_LABEL_MAP["zoom_reset"] = "Zoom Reset"`.
11. `ui/actions_ring_overlay.py:133-134` — `RING_ICON_MAP["zoom_reset"] = "magnifying-glass-reset"`.
12. `images/icons/ring/magnifying-glass-reset.svg` — new asset (Phosphor-style,
    256 viewBox, `currentColor`, same shape language as the other files).
13. `ui/locale_manager.py:1558` (fr), `:1652` (zh_CN), `:1753` (zh_TW) — `_ACTION_TR`.
14. `ui/locale_manager.py:1895` (fr) — `_RING_TR` short label.
15. `README.md:151`, `README_FR.md:153`, `README_CN.md:151` — Navigation row.
16. `tests/test_key_simulator.py:218` (macOS), `:819` (Windows), `:862` (Linux) — extend the
    zoom tests: `zoom_reset` exists, category `Navigation`, expected keys,
    and macOS dispatch posts exactly one layout-resolved Cmd+0 combo.
17. `tests/test_locale_manager.py` — `ACTION_EXPECTED` gains `Zoom Reset`.

No QML change is needed: the action picker and the ring are driven entirely by
the platform `ACTIONS` table (`ui/backend.py:569-583`, `:633-650`), so the new
action appears in the Navigation group as soon as the table has it.
No config change is needed either: existing profiles keep working, and new
mappings validate against `ACTIONS` keys (`tests/test_config.py:675-690`).

## Test guards that fail until every touchpoint is done

- `tests/test_config.py:627-638` — every action of every platform table needs a
  ring icon + ring name, and the icon directory must contain *exactly* the icons
  referenced by the maps (new svg file is mandatory, extra svg is a failure too).
- `tests/test_config.py:672-690` — default config actions must exist per platform.
- `tests/test_locale_manager.py:227-232` — translated action labels must differ
  from the English source.

## PR split

Branch `feature/zoom-reset` off `upstream/master`, commits:

1. `core/key_simulator.py` + `tests/test_key_simulator.py`
2. `ui/actions_ring_overlay.py` + `images/icons/ring/magnifying-glass-reset.svg`
   + `ui/locale_manager.py` + `tests/test_locale_manager.py`
3. `README.md` + `README_FR.md` + `README_CN.md`

This review document is not part of the PR's functional change; it is carried
on both `feature/zoom-reset` (as the decision record) and
`feature/zoom-reset-test`.

Branch layout:

- `feature/zoom-reset` — three commits above, based on `upstream/master`; macOS
  uses `send_key_combo([kVK_Command, kVK_ANSI_0], hold_ms=0)` because
  `_zoom_shortcut_keys` does not exist there.
- `feature/zoom-reset-test` — Tecknet support + the same three commits, macOS
  variant using `_zoom_shortcut_keys("0", kVK_ANSI_0)` with the extra AZERTY
  test. Device-testing only, no PR.

Nothing in the change depends on the Tecknet work (`core/device_profiles.py`,
`core/device_presence.py`, `docs/teknet-port.md` untouched), so the cherry-pick
applies cleanly to `master`.

## Residual risk

- `Zoom Reset` when a target app binds Ctrl+0 to something else (rare); user
  can fall back to a custom shortcut, exactly as with Zoom In/Out.
- macOS: on layouts where the digit row needs Shift the helper already inserts
  `kVK_Shift`; verified through the existing layout-table tests.
- The new SVG is hand-written in the Phosphor visual style; it is not copied
  from the Phosphor package, so its licence is the project's own.
