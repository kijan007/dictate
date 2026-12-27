# Session-Summary — dictate (2026-12-27)

## Kontext
Diagnose "System wird langsam / 3 GB RAM" + Integration des Upstream-Breppper-Rewrites
+ Performance-Fixes + Fix gegen halluziniertes "Ich" am Transkript-Anfang.

## 1. Performance-Diagnose
- Groesster RAM-Suenger: ComfyUI ~9.2 GB RSS, gnome-shell ~3.9 GB, uvicorn-Orchestrator ~1.8 GB.
- Load Average 10–22 auf 32 Kernen.
- dictate selbst war nur ein kleiner Teil der Last; der Brepper-Rewrite (LiveTake,
  mehrere Parakeet-Modelle) erhoehte aber den Speicher-/Chunk-Verbrauch.

## 2. Branch & Merge
- Branch: `feat/brepper-upstream` (von `feat/copilot-key` @ `ada77ad`).
- `origin` = winidi/dictate (Parent, ehem. winidi/brepper-dictate), `fork` = kijan007/dictate.
- Merge-Reihenfolge:
  1. `ada77ad` — Merge `origin/claude/brave-dijkstra-35wy2o` (Parakeet als Default-Provider,
     Paste-Output, Issues/PRs).
  2. `b3ea384` — Merge des Upstream-Breppper-Rewrites (`origin/main`, 605 Dateien,
     ~210k Zeilen). Upstream gewinnt bei jedem Konflikt.
- `origin/dev-0.9.16` bewusst NICHT gemergt: WIP-Branch, loescht ~145k Zeilen.

## 3. Uebernommene/Portierte Fixes
- **TASK-001 (Swiss German ydotool)**: nicht verworfen, sondern in die neue Brepper-
  `_type_keys` portiert (Nutzer: GNOME Wayland, Layout `ch`, kein `dotool` installiert —
  sonst wuerden falsche Buchstaben getippt).
  - `yüz` -> Keycodes 44/26/21, `Ä` -> CapsLock(58)+40, `ß` -> `ss`.
- **Recording-Buffer-Cap**: auf 15 Minuten begrenzt (Memory-Schutz).
- **`MAX_CHUNK_S`**: 90 -> 45 (ORT-Arena-High-Water-Mark senken).

## 4. Performance-Fixes (Commit `d394b55`)
- `preload_local`-Config-Toggle (Modell lokal vorladen) + Checkbox im Settings-Dialog.
- Tray-/Taskbar-Status-Icon (TASK-002 neu auf `set_status` der Brepper-Variante).
- Icon-Cache: kein 7-Pixmap-Rebuild mehr pro Statuswechsel.

## 5. Fix: halluziniertes "Ich" am Transkript-Anfang (Commit `0c6d1f4`)
- Symptom: "Pruefe, dass ..." wurde immer zu "Ich pruefe, dass ..." transkribiert.
- Umsetzung: `_strip_hallucinated_leading()` in `core.py`.
  - Konservative Heuristik: strippt nur, wenn auf "Ich" ein bekannter Imperativ folgt
    (pruefe, oeffne, mache, ... ~50 Verben).
  - Nicht gestrippt bei haeufigen Verben wie "habe", "bin", "will".
  - Eingebunden in `core.transcribe()`, `start_live_take()` und den LiveTake-Callback.
- Tests in `tests/test_core.py` ergaenzt.

## 6. Tests & Verifikation
- 51 passed in `test_core.py` / `test_evdev_listener.py`; 339 passed ueber
  `test_core`/`gui`/`evdev_listener`/`local_model`.
- 2 Fehlschlaege (`test_a_second_brepper_keeps_everything_in_a_folder_of_its_own`,
  `test_a_middle_click_while_the_circle_is_open_brings_one_more_window`) sind auf
  pristine Upstream ebenfalls vorhanden (pynput fehlt in der Subprocess-Umgebung).
- Config-Migration verifiziert: `yorik_url`/`yorik_token` -> `server_url`/`server_token`;
  Provider `parakeet_local`, Modell `parakeet-primeline-int8` erhalten.

## 7. Neustart
- App neu gestartet: `python3 gui.py` (PID 2514266).
- Log: `started` / `keyboard listener: evdev` / `desktop backend: gnome-wayland (circle: osd)`.

## Offen / Naechste Schritte
- Push des Branches `feat/brepper-upstream` zu `fork` (origin push war nicht moeglich
  bzw. nicht erlaubt).
- PR gegen `origin/main` erstellt (Maintainer-Merge noetig — kein Schreibrecht auf winidi/dictate).
- Live-Test des "Ich"-Fixes durch den Nutzer.
- `memory/` ist bisher untracked; wurde mit committet.
