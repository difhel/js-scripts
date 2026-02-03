## PRD: Typed Command Theme Toggle Script

### 1) Purpose

Provide a lightweight JavaScript snippet (bookmarklet/userscript/embedded) that:

* Lets users switch a site between **dark** and **default light** themes using typed commands.
* Persists the choice per-origin via `localStorage`.
* When no preference exists, optionally **auto-enables dark** on likely-light sites and informs the user with a short toast + ESC revert.

### 2) Goals

* **Global keystrokes** detection (works anywhere on the page).
* Ignore command matching while user is typing in:

  * `<input>`, `<textarea>`, or `[contenteditable="true"]` elements.
* Commands are recognized **immediately** when the typed sequence matches.
* **Case-insensitive** command detection.
* “Language-insensitive” matching: if user types the same physical keystrokes but with a different keyboard layout (example given), it should still trigger the intended command.
* Dark theme should be **“more correct”** than a naive full-page inversion filter, and should **not break raster images**.

### 3) Non-Goals

* Perfect visual parity with handcrafted site dark themes.
* Supporting sites that already provide a native dark mode hook (user will only use this on sites that don’t).
* Solving all edge cases for every type of SVG/canvas/WebGL content.

---

## 4) User Stories

1. **Manual toggle**
   As a user, I can type `:toggledark` anywhere and the page becomes dark, and the choice persists so future visits open in dark.
2. **Revert to default**
   As a user, I can type `:togglelight` to revert to the site’s default (assumed light) styling, and this persists.
3. **Automatic dark opening**
   As a user, if I open a site with no saved preference and it looks “mostly light,” the script auto-applies dark and shows a toast:
   “Site was automatically opened in the dark theme. Revert [esc]”
   If I press **Esc** while the toast is visible, it reverts to light and stores the preference as `"light"`.

---

## 5) Functional Requirements

### 5.1 Initialization / Lifecycle

* Script must wait for `DOMContentLoaded` before registering listeners and applying any theme changes.
* On load:

  1. Read `localStorage["____themePreference"]`.
  2. If value is `"dark"` → apply dark theme.
  3. If value is `"light"` → ensure default/light theme (remove injected overrides).
  4. If undefined → run the “likely-light heuristic”. If likely light → auto-apply dark, persist `"dark"`, show toast with ESC revert.

### 5.2 Command Detection (Global Keystrokes)

* Listener: `document.addEventListener("keydown", ...)` (or `keypress` where appropriate).
* Do not capture typing when:

  * active element is `input`, `textarea`, or `contenteditable`.
* Maintain a rolling buffer of the last N typed characters (N ≥ 16).
* Recognize commands **immediately** on match:

  * `:toggledark`
  * `:togglelight`
* **Case-insensitive**: treat `:ToggleDark` as valid.
* **Layout-insensitive**:

  * Use `KeyboardEvent.code` (physical key code like `KeyT`, `KeyO`, etc.) to reconstruct what would have been typed on a US-QWERTY mapping, independent of current keyboard layout.
  * For example, typing the physical key sequence that would produce `:toggledark` on US layout should be accepted even if the resulting `event.key` characters are from another layout (your “Жещ…” example).

**Edge behavior**

* Backspace handling is optional in V1 (simpler buffer = last N “typeable” keys). If included, backspace should remove last buffer char.

### 5.3 Theme Application

**Constraint:** not a simple global `filter: invert()` solution.

**Design approach (V1 “smart enough”)**

* Apply dark theme by injecting a `<style id="____themeOverride">` tag into `<head>`.
* The style should:

  * Darken page background and lighten foreground text using CSS variables and broad selectors.
  * Adjust common interactive elements: links, buttons, inputs, borders, shadows.
  * Keep raster images readable:

    * Do **not** globally invert images.
    * Avoid applying `filter` on `img`, `video`, `picture`, `canvas`, `svg` by default.
* Inspired by Chromium’s auto dark mode strategies which include selective approaches (e.g., “selective inversion of non-image elements”, “selective image inversion”).

**Recommended V1 implementation choice**

* Default to “selective non-image adjustment”:

  * Change backgrounds/text colors broadly.
  * Exclude `img`, `video`, `canvas` from color transforms.
* Optional future: add modes mirroring Chromium’s variants (HSL/CIELAB/RGB-based inversion, selective image inversion), but V1 sticks to one sensible strategy.

### 5.4 Persistence

* Storage key: `____themePreference`
* Values:

  * `"dark"` → dark mode enabled via injected style overrides
  * `"light"` → overrides removed (default site theme)
  * `undefined` (missing key) → no preference saved
* Whenever user triggers a `:toggle*` command:

  * Update localStorage accordingly.

### 5.5 Auto-Dark Heuristic + Toast + ESC Revert

**Heuristic**

* Determine if site “might be light” using simple sampling:

  * Sample computed background color of `body` and/or `html`.
  * Optionally sample a few large visible elements (e.g., first 10 block-level nodes with area above a threshold).
  * Convert colors to relative luminance; if majority luminance > threshold (e.g., >0.7) → “likely light”.

**Auto behavior**

* If no saved preference and heuristic returns likely light:

  * Apply dark theme.
  * Set `____themePreference = "dark"`.
  * Show toast bottom-left for 4 seconds.

**Toast**

* Position: fixed, bottom-left, above page content.
* Text: `Site was automatically opened in the dark theme. Revert [esc]`
* Lifetime: 4 seconds, then remove.
* While toast visible:

  * If user presses `Escape`:

    * Revert to light (remove injected overrides),
    * Set `____themePreference = "light"`,
    * Remove toast immediately,
    * Stop listening for ESC revert once dismissed.

---

## 6) UX Requirements

* No UI shown during normal operation (manual toggles are silent by default).
* Toast only appears for auto-dark on first visit with no preference.
* Toast should be minimally styled and readable on both themes.

---

## 7) Technical Requirements

* Must work without external dependencies.
* Must not break page functionality:

  * Avoid interfering with typing inside inputs/editors.
  * Avoid blocking default shortcuts except while toast is visible and ESC is used for revert (ESC should still work after toast closes).
* CSS injection must be idempotent:

  * Applying dark twice should not duplicate style tags.
* Must support SPA navigations (optional in V1):

  * If URL changes without reload, existing preference still applies. (Can be deferred.)

---

## 8) Acceptance Criteria (Testable)

1. On a fresh site visit with no `____themePreference`:

   * If page looks light per heuristic, page becomes dark automatically and toast appears for 4 seconds.
2. While toast is visible:

   * Pressing ESC reverts to light and stores `"light"`.
3. Typing `:toggledark` anywhere (not in input/textarea/contenteditable):

   * Immediately applies dark and stores `"dark"`.
4. Typing `:togglelight` anywhere (not in input/textarea/contenteditable):

   * Immediately reverts to default and stores `"light"`.
5. Reloading page:

   * Restores theme based on saved preference.
6. Images/videos are not inverted or distorted by default.

---

## 9) Open Questions / Future Enhancements

* Support additional “modes” akin to Chromium’s options (“simple HSL/CIELAB/RGB inversion”, “selective inversion of everything”, “selective image inversion”) as user-configurable strategies. ([9to5Google][2])
* More robust “likely-light” heuristic using contrast checks and text color sampling.
* Per-path or per-subdomain preferences (currently per-origin localStorage).
* Optional indicator for manual toggles (toast/console log).
