# Session-Kontext — dictate

## [08:16] - Diagnose: Umlaute/ß beim Tippen (Wayland/GNOME)
- Analyse `core.py type_text()`: Reihenfolge Wayland = wtype → ydotool → xdotool.
  - **wtype** sendet Keysyms; GNOME/Mutter unterstützt kein virtual-keyboard → Exit ungleich 0 → Fallback.
  - **Sonderpfad:** `_gnome_active_layout() == "ch"` → ydotool mit CH-Keycodes (`_ch_key_args`) → ä/ö/ü/è korrekt, ß→ss.
  - **Aber:** aktives Layout ist **"de"** (nicht "ch") → Sonderpfad greift NICHT → rohes `ydotool type` sendet US-QWERTY-Scancodes → Compositor mappt über DE-Tastatur → ä (US-Code 26) erscheint als ö, ' statt ä, etc. ß hat keinen US-Code → verschwindet.
- Root-Cause: ydotool-Fallback ist layout-blind; Korrektur existiert nur für CH.
- Dateien: core.py (gelesen), gui.py (Listener-Struktur), memory/ (neu angelegt)
- Ergebnis: Diagnose abgeschlossen, Fix noch offen
- Nächstes: Fix implementieren — (A) genereller QWERTZ-Layout-Aware-Pfad für ydotool via `xkbcli compile-keyboard` zum Zurückschlüsseln der aktiven Layout-Mapping, oder (B) `xdotool type --clearmodifiers`试 auf Wayland/XWayland-Fokus, oder (C) CH-Pfad auf DE ausweiten (DE-Tabelle fehlt). Priorität: robuste generische Lösung.

## [Check] - DoD-Review TASK-001
- Verifikation: commit e86dc54 auf feat/copilot-key vorhanden; alle 8 .py compiliern;
  _CH_KEYS = 115 Eintraege, Tuple-Form konsistent; _ch_key_args('Grueezi...') liefert
  144 ydotool-Args; unbekannte Zeichen (Gedankenstrich) werden mit Warning uebersprungen.
  Guard: CH-Pfad nur bei GNOME + aktivem Layout 'ch'.
- Offen: (1) Push zu fork steht aus (fork/feat/copilot-key = 1f407b5, vor Fix);
  (2) PR #3 merge auf origin/main offen; (3) End-to-End-Test in GNOME-App beim Nutzer.
- Naechster Schritt: push fork -> PR #3 -> merge -> TASK-002.

## [08:50] - TASK-002: Status-Symbol in der Taskleiste + Merge nach main
- **Ursache**: Tray-Symbol war statisch (immer gleiches Mikrofon), Status stand nur
  im Tooltip und im versteckten Fenster. Minimieren parkte das Fenster in der Taskleiste.
- **Umsetzung (gui.py)**:
  - `STATUS_COLORS` / `STATUS_COLORS_DARK`: Mikrofon-Farbe je Status
    (ready #2b2b2b, recording #d32f2f, transcribing #f9a825, error #b71c1c);
    Dark-Varianten fuer dunkle Windows-Taskleiste.
  - `make_tray_icon(state)`: Tray-Icon in Statusfarbe.
  - `_app_icon_pixmap(size, state)` + `make_app_icon(state)`: Upstream-App-Logo
    (Mikrofon auf blau/violettem Quadrat) BLEIBT, zusaetzlich farbiger Status-Punkt
    unten rechts -> Taskleiste zeigt Status ohne Logo-Verlust.
  - `set_status()` setzt Tray-Icon, Fenster-Icon und Fenstertitel (`Dictate — <Status>`).
  - `changeEvent()`: Minimieren blendet aus (Tray bleibt sichtbar) statt Taskbar-Parken.
- **Rebase**: origin/main war stark umgebaut (Windows-Paste via winclip, App-Icon,
  Listener mit `injected`-Parameter). 3 Commits auf origin/main rebased, Konflikte
  in gui.py/core.py/README.md manuell geloest und BEIDES kombiniert:
  - gui.py start_listener: `injected`-Handling (Upstream) + `_tolerated`/COPILOT (ours).
  - core.py type_text: `type_text(text, app="")` (Upstream-Paste) + CH-Tabelle/
    `_ch_key_args`/`_gnome_active_layout` (ours) beides erhalten.
  - README: Upstream-Windows-Absatz (Paste) behalten + `wtype` erwaehnt.
- **Tests**: alle .py kompilieren; Offscreen-Qt-Test bestaetigt Icon-Punkt-Farben
  (#d32f2f recording, #f9a825 transcribing, #b71c1c error, ready ohne Punkt),
  Titelwechsel, Copilot-Hotkey in KEY_MAP.
- **Offen**: PR #21 (https://github.com/winidi/dictate/pull/21) ist OPEN und
  MERGEABLE/CLEAN, aber **kijan007 hat keine Schreibrechte auf winidi/dictate**
  (Push 403, Merge-Permission fehlt) -> ein Maintainer muss mergen.
  Lokal: `main` und `feat/copilot-key` stehen auf 6e3a8be, `fork/main` auch.

## [09:05] - TASK-002 Nachbesserung: "bereit"-Icon war auf dunklen Panels unsichtbar
- **Feedback**: Das Symbol war kaum sichtbar, wenn Dictate inaktiv/bereit ist.
- **Ursache**: Tray-Mikrofon war #2b2b2b (fast schwarz) und haengt frei auf dem
  Panel -> auf dunkler Shell/Taskleiste unauffindbar.
- **Fix**: "ready" ist jetzt ein mittleres Grau #82868b. Kontrast geprueft (WCAG
  fuer Grafiken: 3:1):
    hell #f0f0f0 -> 3.21 | #ffffff -> 3.66 | dunkel #2b2b2b -> 3.86
    GNOME-Shell #3d3846 -> 3.09 | #1c1b20 -> 4.67
  Aeltere Kandidaten: #9aa0a6 (2.32 hell, zu schwach), #6b6f74 (2.24 dunkel).
- **Zwei Paletten** (die Icons sitzen auf unterschiedlichen Gruenden):
  - `STATUS_COLORS` = freistehendes Tray-Mikrofon (muss auf jedem Panel funktionieren)
  - `STATUS_COLORS_DARK` = Variante fuer dunkle Windows-Taskleiste
  - `STATUS_DOT_COLORS` = Status-Punkt auf dem App-Logo (immer auf dem
    blau/violetten Quadrat -> kraeftige Farben noetig)
- Commits: 4b9a815 (Farben), dde873a (Doku). main/feat/copilot-key + fork gepusht,
  PR #21 wieder CLEAN/MERGEABLE.
