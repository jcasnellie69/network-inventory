## 2026-04-22 - Explicit Focus Styles on Dark Themes
**Learning:** Default browser focus rings (often blue or faint outlines) can become entirely invisible or provide insufficient contrast against dark backgrounds (like `#0d1117`), making keyboard navigation impossible.
**Action:** Always explicitly define `:focus-visible` styles with a high-contrast outline (`outline: 2px solid var(--accent);`) and space it apart from the element (`outline-offset: 2px;`) to ensure interactive elements are clearly distinguishable for keyboard users.
## 2024-05-24 - High Contrast Focus on Dark Themes
**Learning:** Default browser focus outlines are nearly invisible against very dark background colors (like `#0d1117`), making keyboard navigation extremely difficult for users relying on visual focus indicators.
**Action:** Always implement explicit, high-contrast `:focus-visible` styles with appropriate `outline-offset` when working with dark-themed interfaces to ensure interactive elements are clearly discernible when focused via keyboard.
## 2023-10-27 - High Contrast Focus States in Dark Themes
**Learning:** Default browser focus rings fail WCAG contrast requirements when rendered against the very dark `#0d1117` background used in this UI, making keyboard navigation nearly invisible for many users.
**Action:** Always define an explicit `:focus-visible` state using a high-contrast accent color (like `--accent`) and `outline-offset` to ensure interactive elements are clearly distinguishable during keyboard navigation.
## 2024-05-18 - Dark Theme Focus Rings and Async Tables
**Learning:** Default browser focus rings often have insufficient contrast or disappear entirely against custom dark theme backgrounds (`#0d1117`). Additionally, vanilla DataTables initialized over an empty `<tbody>` while waiting for an asynchronous `fetch` leaves a jarring empty space without feedback for screen readers or visual users.
**Action:** Always explicitly define `:focus-visible` styles (e.g., `outline: 2px solid var(--accent); outline-offset: 2px;`) for interactive elements in dark-themed applications. For tables relying on async data, always hardcode an initial loading row with `aria-live="polite"` before the JavaScript library takes over rendering.
## 2026-04-17 - DataTables Accessibility and Empty States
**Learning:** Vanilla DataTables lacks some accessibility features by default, like visible keyboard focus (`focus-visible`) and distinct hover states on its generated pagination buttons. Also, since it renders asynchronously based on a JSON fetch, users see an awkward, completely empty table outline during loading.
**Action:** Always add `*:focus-visible` generic styles if missing, explicit `cursor: pointer` + hover states to `.paginate_button`, and a hardcoded loading placeholder (`<td colspan="X">`) in the initial HTML `<tbody>` which DataTables will automatically overwrite once the data is loaded.
## 2026-04-14 - Empty Table Async Fetch
**Learning:** Tables relying on asynchronous JS fetches (like DataTables loading via JSON) present an empty, unhelpful layout to users before the data loads. If the table layout has column headers but no body content, it is confusing and visually jarring when content suddenly pops in. Screen readers also encounter an empty table.
**Action:** Always add a placeholder row with `colspan` equal to the number of columns and an `aria-live="polite"` region inside the `<tbody>` so users (both sighted and non-sighted) receive immediate feedback that data is loading.
## 2026-04-23 - High-Contrast Focus Indicators on Dark Themes
**Learning:** Default browser focus rings (usually blue or black) are often invisible or have insufficient contrast on very dark backgrounds (e.g., #0d1117), making keyboard navigation impossible for accessibility users.
**Action:** Always add explicit, high-contrast `:focus-visible` styles with `outline-offset` for interactive elements when working with dark themes.
## 2026-04-24 - High-Contrast Focus Indicators in Dark Themes
**Learning:** Dark themes (like `#0d1117`) often swallow default browser focus rings, making keyboard navigation difficult or impossible for interactive elements like selects, inputs, and custom pagination buttons.
**Action:** Add explicit `:focus-visible` styles using a high-contrast accent color and `outline-offset` to ensure interactive elements remain distinctly visible during keyboard navigation.

## 2026-04-24 - Contextual Filter Resets
**Learning:** In dashboards with multiple dropdown filters, users often get stuck in narrow filtered states and have to manually clear each one. A global "Clear Filters" button that only appears when filters are active significantly reduces friction.
**Action:** Implement contextual reset mechanisms for multi-axis filtering, showing a button to bulk-clear filters only when at least one filter is active to keep the UI clean by default.
## 2024-05-30 - Global Search Shortcut with DataTables
**Learning:** Adding a global keyboard shortcut (like '/') to quickly focus a search field is a common power-user pattern. However, when paired with DataTables and custom filter logic (like a contextual "Clear Filters" button), the custom logic must explicitly listen to the DataTables `search.dt` event to stay in sync with the search state, rather than just dropdown changes.
**Action:** When adding global search shortcuts, ensure the visual hint is added directly to the placeholder (e.g., `Search (Press '/')...`) for discoverability. Always bind custom 'Clear Filters' logic to the `search.dt` event to accurately reflect the global search state, and explicitly reset it using `table.search('').draw()`. Also avoid broad `$('select')` bindings, as DataTables injects its own dynamic selects (like the length menu).
## 2026-04-24 - Keyboard Shortcut Discoverability
**Learning:** Adding global keyboard shortcuts (like `/` to focus a search input) greatly improves keyboard navigation efficiency, but users won't use them if they don't know they exist.
**Action:** Always include an explicit visual hint directly in the input's `placeholder` (e.g., `Search (Press '/')...`) to improve discoverability without cluttering the UI with additional tooltips or text.

## 2026-04-24 - DataTables Search and Custom Clear Filters
**Learning:** When building custom "Clear Filters" mechanisms alongside DataTables, relying only on custom dropdown changes will disconnect the clear button from the built-in search input. DataTables generates its own `search` state and length dropdowns which interfere with generic `$('select')` listeners.
**Action:** Always bind clear filter logic to the `search.dt` event to accurately reflect the global search state, explicitly use `table.search('').draw()` to clear it, and target only specific custom filter IDs to avoid conflicts with DataTables' injected controls.

## 2026-04-24 - Escape Key for Contextual Filter Resets
**Learning:** Contextual reset actions (like a "Clear Filters" button) can be significantly improved by binding a global reset shortcut (like the `Escape` key), provided the action provides explicit visual hints directly on the button text (e.g., `Clear Filters (Esc)`). This caters well to keyboard power-users without cluttering the UI.
**Action:** Implement a global `Escape` keyboard event listener to trigger UI state resets. Ensure it explicitly ignores components where `Escape` has a native behavior (e.g., `!$(e.target).is('select')`) and forcefully calls `blur()` on the event target to prevent active elements from continuing to capture subsequent interactions.

## 2026-04-24 - Focus Restoration on Hidden Elements
**Learning:** When an interactive element (like a 'Clear Filters' button) hides itself upon activation, any keyboard focus it holds drops to the `<body>`. If this focus drop is unhandled, keyboard navigation context is lost, which is confusing for accessibility users.
**Action:** Always consolidate focus restoration logic within the primary event handler of the hidden element (e.g., the `click` handler) to ensure that if focus drops to `document.body` or the element itself, it is explicitly shifted to a logical, stable nearby element.

## 2026-04-24 - Focus Management on Contextual Hidden Elements
**Learning:** When an interactive element (like a "Clear Filters" button) hides itself after activation, any keyboard focus it currently holds is lost and dropped back to the `<body>`, breaking keyboard navigation flow. Additionally, if the action can be triggered via a global shortcut (like `Escape`), trying to handle focus conditionally based on the keydown `e.target` is fragile because programmatic clicks don't inherit the keydown's target.
**Action:** Always consolidate focus restoration logic directly inside the element's primary `click` handler. This ensures that no matter how the action is triggered (mouse click, enter key on focus, or simulated click via a global shortcut), focus is predictably handed off to a logical, stable neighboring element.

## 2026-04-24 - Interactive Summary Metrics
**Learning:** Dashboard summary metric cards represent aggregate data states that users naturally want to explore. Making these cards interactive quick-filters significantly improves UX by combining high-level information with direct navigation without adding extra UI clutter.
**Action:** Dashboard summary metric cards should be implemented as interactive quick-filters when possible by adding `role="button"`, `tabindex="0"`, explicit `hover`/`focus-visible` styles, and an event listener (click/keydown) that automatically updates the primary filter dropdowns and redraws the data view.

## 2026-04-24 - Network Inventory Dashboard Table Accessibility
**Learning:** Tables often lack adequate labelling for screen readers. Using `aria-label` provides necessary context to users navigating the page. Also identified a malformed JavaScript block that broke functionality.
**Action:** Always add `aria-label` to major structural table elements to ensure context is clear for screen reader users. Always check Javascript syntax around event listeners when making changes.
