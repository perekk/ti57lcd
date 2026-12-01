# Project instructions

* This is a dependency-free, browser-only TI-57 LCD calculator emulator. The application lives entirely in `ti57lcd.html`; keep changes in that file unless a real build or asset structure is explicitly requested. Do not treat the LED TI-57 or TI-58/TI-59 as the capacity or instruction model.
* Preserve LCD-specific limits and state: the target has 48 program steps at the one-memory partition, seven user memories numbered `0` through `6`, and partitioned program/memory capacity. The `ti57lcd-corrected.html` file is a testable comparison copy and should not replace `ti57lcd.html` unless a request explicitly approves promotion.
* Preserve the existing self-contained architecture: inline CSS, inline JavaScript, generated keypad markup, `localStorage` persistence, and direct DOM updates. Do not add a framework, package manager, or build step for a small change.
* Treat the TI-57 behavior as a compatibility surface. Preserve keypad key codes in `KT`, 2nd/INV key mapping, calculator state (`x`, `t`, `st`, `mem`, `prog`, and entry state), and the existing Learn/Run/step behavior when changing emulator logic.
* Keep program and memory compatibility intact. Persist only the existing schema shape in `localStorage` (`prog`, `mem`, `nMem`, `t`) and remain tolerant of restored legacy values as handled by the startup restoration block.
* Keep display behavior aligned with the existing LCD: use `fmt`, `sciS`, and `disp` for formatting, and update the fixed DOM IDs `lcd`, `num`, `ind`, and `prg`.
* Preserve the responsive and mobile presentation: use the existing CSS custom properties and accessible viewport-safe sizing; avoid changing the visual shell merely as part of calculator logic changes.
* Match the file's compact style. Prefer small, local changes and reuse existing helpers (`chk`, `set`, `commit`, `exec`, `step`, `draw`, and `fail`) instead of duplicating calculator logic.
* Update README.md only for meaningful user-facing setup or usage changes; the repository currently has no other documentation or test infrastructure.
* Before finishing a change, validate JavaScript syntax and serve the page locally to verify it loads. For example:
  - Extract/check the inline script with Node.js, or run `node --check` on a temporary extracted `.js` file.
  - Run `python3 -m http.server 8000` and load `http://localhost:8000/ti57lcd.html` in a browser.
