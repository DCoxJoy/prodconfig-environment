# CLAUDE.md — Joy Factory aXtion Product Configurator

**Project:** Joy Factory aXtion guided selling configurator  
**Stack:** Next.js 14+ (App Router), TypeScript, Tailwind CSS v4  
**AI:** Anthropic Claude API (claude-sonnet-4-6) — server-side only  
**Integrations:** BigCommerce Storefront API, HubSpot Forms API  
**Deployment target:** Vercel  

> Historical build instructions (Phase 1 & 2 step-by-step) are archived in `docs/BUILD_REFERENCE.md`.

---

## WORKING PRINCIPLES

General engineering discipline for this repo — applies on top of the project-specific rules below. Use judgment on trivial tasks; bias toward caution on anything nontrivial.

1. **Think before coding.** State assumptions explicitly. If multiple interpretations exist, present them — don't pick silently. If a simpler approach exists, say so. If something is unclear, stop and ask rather than guessing.

2. **Simplicity first.** Minimum code that solves the problem — no speculative features, no unrequested abstractions or configurability, no error handling for impossible scenarios. If it could be a quarter of the size, rewrite it.

3. **Surgical changes.** Touch only what the task requires. Don't refactor or "improve" adjacent code, comments, or formatting, and don't touch unrelated dead code — mention it instead of removing it. Match existing style even where you'd do it differently. Do remove imports/variables/functions that your own change made unused.

4. **Goal-driven execution.** Turn tasks into verifiable success criteria before starting (e.g. "fix the bug" → "write a test that reproduces it, then make it pass"). For multi-step work, state a brief plan with a verification check per step, then loop against it rather than stopping to ask at each step.

Every changed line should trace back to the actual request. If a diff drifts into unrelated refactoring or unrequested flexibility, that's the signal to stop and reconsider.

---

## CURRENT STATUS — PHASE 2 COMPLETE + CONTACT FORM + SHARE BUNDLE + CHANNEL-PARTNER MODE (V2) WORKING

**All phases complete and working.** Do not delete or rebuild from scratch. Read this section before making any changes.

### What's done
- All 5 steps + Contact Sales fully navigable
- Real Claude API call wired in (`/api/claude` → StepBundle "Why this bundle fits" section)
- BigCommerce cart API route implemented (`/api/cart`)
- **Checkout redirect escapes the iframe** — `ConfiguratorShell.tsx`'s `handleAddToCart` navigates via `(window.top || window).location.href = checkoutUrl` instead of `window.location.href`. Found when embedding the app on a HubSpot landing page (`info.thejoyfactory.com`) via iframe: BC's checkout relies on a `SF-CSRF-TOKEN` cookie set `SameSite=Strict`, which browsers refuse to set/send inside a nested third-party iframe — redirecting only the iframe left checkout unable to establish its session ("unable to connect"). Writing to `window.top.location` is permitted cross-origin (unlike reading it) and equals `window` itself when the app isn't embedded, so this is a no-op change for the normal non-embedded case. Verified with Playwright: simulated an iframe-embedded flow and confirmed the **top-level** test page (not just the iframe) navigated to the real BC checkout URL on Add to cart.
- embed.js widget in `/public/embed.js` for drop-in iframe embedding
- **Side-panel opening style** — `embed.js`'s FAB trigger button now opens a full-height panel that slides in from the left or right edge of the viewport (`data-width`/`data-height` defaults: `25vw` / `100vh`, i.e. a quarter-width panel spanning the full screen height) instead of a small box anchored near the FAB. (An earlier iteration built this as a full-width panel dropping from the top instead — corrected once it became clear "top to bottom" meant full height, not a horizontal bar.) The panel (`.agc-frame-container`) is appended directly to `<body>`, decoupled from the FAB's own corner container, and picks its side automatically from `data-position` (`side = position.includes('left') ? 'left' : 'right'`) so it always opens on the same side as the FAB rather than underneath it — `.agc-side-left`/`.agc-side-right` control which edge it's anchored to and which direction it slides in from (`translateX(-100%/0)` vs `translateX(100%/0)`). FAB keeps a higher z-index than the panel so it stays visible/clickable (to close) above it. Verified with Playwright for both the default (`bottom-right` → right-anchored) and `data-position="bottom-left"` (→ left-anchored) cases: full 800px viewport height, ~25vw width, correct anchor edge, and the app loads and renders correctly inside.
- **`embed.js` mobile icon-only FAB** — on phone-width screens (`@media (max-width: 640px)`, same breakpoint as the mobile full-width panel below) the FAB always renders as the compact 56px icon-only circle, never the "Bundle Builder" text pill, regardless of open/closed state. The wider pill was overlapping/blocking other bottom-right page widgets on mobile (e.g. a chat widget's send button) that the desktop-width pill had room to avoid. Desktop/tablet above 640px is unaffected — still the labeled pill, collapsing to icon-only only while the panel is open. Verified with Playwright: 375px viewport → FAB renders at 56px with label hidden; 1200px viewport → FAB stays a ~168px pill with the label visible.
- **`embed.js` FAB restyled as a chat-launcher pill (sparkle icon + label + send button)** — the floating button was redesigned to match the site's existing "Ask me anything" AI chat launcher: a sparkle icon (`.agc-fab-sparkle`, 8-point star path) + the "Bundle Builder" label (`.agc-fab-label`, dark gray `#44403c`), and a small red circular "send" button (`.agc-fab-send`, white right-arrow icon) tucked into its right edge. Icon/label visibility for every state is driven entirely by CSS off the `.agc-active` class and the `max-width: 640px` media query — `toggleWidget()` in the JS was simplified to a plain `classList.toggle`, removing the old manual `iconOpen`/`iconClose` `style.display` toggling this replaced. The old "text-only pill above phone width" and "laptop two-line stacking" rules (both specific to the previous plain icon+label design) were removed as part of this rewrite — no longer applicable now that the idle state is always the full chat-bar-style pill outside of mobile.
- **Fix: `embed.js` FAB shape overridden by the site's global Elementor button CSS** — the pill wasn't rendering with the intended rounded shape live on WordPress; DevTools showed why: `.elementor-kit-859 button` (a broad theme-wide rule targeting every `<button>`) sets its own `border-radius: 20px`, and since `.agc-fab`'s `border-radius` never carried `!important` (only `background`/`border`/`color` did, from the earlier data-target color-bleed fix), the theme rule's higher specificity was winning for radius specifically — `background` was correctly overridden (struck through in DevTools) while `border-radius` wasn't. Fixed by adding `!important` to `.agc-fab`'s `border-radius` and setting it to `20px` to match the site's own convention (rather than guessing a different value) — sets up a nice side effect too: the site's other buttons and Bundle Builder now share the same corner rounding. The two collapsed-circle states (`.agc-fab.agc-active`, the mobile-forced circle) each got their own `border-radius: 22px !important` override, since 20px isn't enough to fully round a 44×44 box into a true circle — 22px (exactly half) is. Verified with Playwright against a simulated `.elementor-kit-859 button { border-radius: 20px }` conflict: idle pill computes to `20px` (not clobbered to something else), collapsed/active circle computes to `22px` and renders as a true circle.
- **`embed.js` FAB idle border matched to the hover state (always red, not just on hover)** — the idle border was a faint `rgba(0,0,0,0.08)` that made the button hard to spot against white page backgrounds; changed `.agc-fab`'s border to `1px solid #c8291c` (the same red the hover state used to switch to), so it's visible immediately without needing a hover interaction. The `.agc-fab:hover` rule's now-redundant `border-color: #c8291c` override was removed since idle already matches it — hover still gets its lift/shadow effect, just no border-color change since there's nothing left to change. Verified with Playwright: idle and hover both compute to `rgb(200, 41, 28)`.
- **`embed.js` FAB — removed the red end-cap box, plain red arrow instead** — per follow-up feedback for a cleaner look, the red background box behind the send arrow (the seamless end-cap from the previous change below) was dropped entirely: `.agc-fab-send` is now just a flex wrapper with no background, and its `svg` sets `color: #c8291c !important` directly so the arrow itself reads red against the plain white pill, no colored box needed. `.agc-fab` no longer needs `overflow: hidden` (nothing flush-clipped against its edge anymore) and its padding went from the lopsided `4px 0 4px 16px` (zero on the right, to let the old end-cap reach the edge) back to a balanced `4px 16px` on both sides. Hover changed from darkening the end-cap's background to darkening the arrow's own color (`.agc-fab:hover .agc-fab-send svg { color: #a8221a }`). Verified with Playwright: send element's background computes to transparent, arrow color computes to red, and the collapsed circle (active/mobile) states are unaffected.
- **`embed.js` FAB — send button changed from a floating circle badge to a seamless pill end-cap** — per follow-up feedback that the button didn't read as one cohesive "pill" shape (a white pill with a separate red circle floating inside it, from the previous change below, looked like two overlapping shapes rather than one). `.agc-fab` gained `overflow: hidden` and its right padding dropped to `0` (`padding: 4px 0 4px 16px`); `.agc-fab-send` changed from a fixed 30×30 circle (`border-radius: 999px`, small margin) to a flush end-cap — `width: 40px`, `align-self: stretch` (fills the button's full inner height instead of a fixed 30px), `margin-left: auto` (pushes it to the pill's right edge), no border-radius of its own. The parent's `overflow: hidden` + its own `border-radius: 22px` clip the flush rectangular cap into the exact same curve as the pill's own rounded end, so the whole button now reads as one continuous two-tone pill (white body, red cap) rather than a pill containing a separate circle badge. Sparkle icon, label, and send arrow icon are all otherwise unchanged. Verified with Playwright (zoomed screenshot of just the button): the cap's corner cleanly follows the pill's curve with no visible seam/notch; active (panel-open) and mobile-collapsed circle states are unaffected.
- **`embed.js` FAB — removed red background, white pill only** — the first version of the chat-launcher redesign (above) wrapped the pill in a solid red outer background (`.agc-fab { background: #c8291c }`) with a separate white inner pill (`.agc-fab-inner`) nested inside, matching the reference image literally. Per follow-up feedback, the red background/outer-pill layer was removed entirely — `.agc-fab` itself is now the (only) white pill (`background: white`, a subtle `rgba(0,0,0,0.08)` border + soft shadow for definition against the page instead of red fill), and `.agc-fab-inner` was deleted, folding its children (sparkle icon, label, send button) directly into `.agc-fab-idle`. Padding changed from the old inner pill's asymmetric `0 4px 0 14px` to `4px 4px 4px 16px` on the outer button with `gap: 8px` in the flex row, giving the label an equal 8px gap to the icon on one side and the send button on the other — "balancing" the text instead of it sitting cramped near one edge. Hover changed from a solid darker-red background fill to a red border highlight (`border-color: #c8291c`) plus the existing lift/shadow, since there's no longer a colored fill to darken. The collapsed-circle states (`#agc-icon-collapsed`, `#agc-icon-close`) switched from white icons on a red circle to red icons (`color: #c8291c`) on a white circle, matching the new white-only palette — the circle's background comes from the same base `.agc-fab` white/border/shadow rule now, no per-state color override needed. Verified with Playwright: idle background computes to white, and screenshots confirm balanced padding, the red-border hover state, and a clean white circle with red ✕ when the panel opens.
- **Reverted: `embed.js` back to default floating bottom-right, header placement removed** — after presenting the header-inline placement to the company, the decision was to go back to the default floating bottom-right corner widget instead. No code change was needed for the position itself — the WPCode snippet was simply never given a `data-target` attribute in this deployment, so it already falls through to the default floating-corner behavior (`data-target`/header-inline placement code in `embed.js` is untouched and still available if it's wanted again later — just not currently used). The two-line "laptop" text-stacking behavior (previously `@media (min-width: 641px) and (max-width: 1560px)`, tuned through 1400px → 1428px → 1434px → 1475px → 1499px → 1524px → 1560px to match where the header nav piled up) was removed entirely, since it existed solely to keep the button narrow enough not to crowd the header nav — irrelevant now that the button floats independently in the corner again. Verified with Playwright: with no `data-target` set, the button renders as the floating widget and stays a consistent single-line 140×42 pill at 1400px, 1500px, and 1800px (no stacking).
- **Fix: `embed.js` FAB idle state showing red-on-red on the live WordPress header** — after the white/red outline redesign (below), the button rendered correctly everywhere tested locally, but on the live `data-target` (header-inline) placement the idle state showed a red background behind the red text — the host page's own button styling (Elementor/theme CSS) was winning the cascade against `.agc-fab`'s single-class-specificity rules, since in `data-target` mode the button is a bare `<button>` sitting directly in the host page's own markup, fully exposed to its styles (unlike floating-corner mode, which is more insulated). Fixed by adding `!important` to `.agc-fab`'s `background`/`border`/`color`, `.agc-fab:hover`'s `background`/`color`, and `.agc-fab-label`'s `color: inherit`. Verified with Playwright against a simulated conflicting host rule (`header button { background-color: red; color: red }`): background/text now correctly stay white/red regardless.
- **`embed.js` FAB height matched to header CTAs + red hover-invert** — `.agc-fab` height/radius went from `56px`/`28px` to `48px`/`24px` (later further reduced to `42px`/`21px`, see below) to match the site's "Contact Sales"/"Shop Now" header buttons (the icon-only collapsed states — `.agc-active` and the mobile-forced circle — were updated alongside, so they stay perfect circles at each size, not ovals). Background went from the blue gradient to `white` with a `1.5px solid #c8291c` border (brand red, same token as `--color-brand`) — an outline-style pill. `color: #c8291c` on `.agc-fab` drives both the label (`.agc-fab-label { color: inherit }`) and the icon (`currentColor` stroke) together; `.agc-fab:hover` fills the background solid red and flips `color` to white, so label and icon invert together on hover. The collapsed circle states (mobile idle, panel-open) read as a white circle with a red outline/icon — verified legible against a white header background.
- **`embed.js` FAB height reduced to 42px** — further reduced from `48px` per follow-up feedback: `border-radius` 24px→21px, and every place width was matched to height to keep the collapsed circle states round (`.agc-fab.agc-active`, the `@media (max-width: 640px)` mobile-forced circle, and the laptop-stacking block's `min-height`) updated from `48px` to `42px` alongside. Icon size (`.agc-fab svg`, `24px`) was left unchanged and still fits comfortably in the smaller circle. Verified with Playwright across all states: idle pill 140×42, collapsed/active circle 42×42, mobile icon-only 42×42, laptop-stacked auto-height (~52px for two lines) unaffected since it was already independent of the base height.
- **`embed.js` FAB font matched to site (Poppins)** — `.agc-fab` now sets `font-family: 'Poppins', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif` directly (not just on the outer `.agc-widget-container`, which `data-target`/header mode bypasses entirely by appending the button straight into the host page). Since the FAB is real DOM injected into the host page (not inside the iframe), it inherits whichever `Poppins` the host site already loads for its other header buttons — no font loading needed on our end. Verified computed `font-family` resolves to `Poppins, ...` in `data-target` mode.
- **`embed.js` text-only pill above phone width** — a `@media (min-width: 641px)` rule hides `#agc-icon-open` (with `!important`, since the open/close toggle sets that icon's `display` as an inline style) and evens out the padding to `0 20px` whenever the FAB is idle (`:not(.agc-active)`) — shortening the "Bundle Builder" pill to text-only, matching plain-text buttons it sits alongside (e.g. header CTAs like "Contact Sales"/"Shop Now" via `data-target`). Scoped narrowly: the close (X) icon shown while the panel is open, and the icon-only circle forced on phone widths (no room for label text there), are both untouched and keep their icon. Verified with Playwright: desktop idle state hides the icon and shrinks (168px → ~140px); desktop open state still shows the close icon at 56px; mobile idle state still shows the icon (no label to fall back on there).
- **Reverted: `embed.js` mobile corner flip (bottom-left → back to bottom-right)** — the earlier bottom-left relocation (to avoid colliding with a third-party chat widget docked bottom-right) was removed per follow-up feedback asking for bottom-right on mobile again. The `@media (max-width: 640px)` override of `.agc-pos-bottom-right` to `left: 20px` was deleted entirely, so mobile now inherits the same `.agc-pos-bottom-right { right: 20px }` rule as desktop — no mobile-specific corner override remains. If the chat-widget collision resurfaces, the fix is the same override as before (`.agc-pos-bottom-right { right: auto; left: 20px; }` inside the phone media query). Verified with Playwright: 375px viewport → FAB sits 20px from the right edge (311px from the left), matching desktop placement.
- **`embed.js` mobile full-width panel** — a `@media (max-width: 640px)` rule (same breakpoint convention as `embed-inline.js`'s mobile full-bleed fix) overrides `.agc-frame-container` to `width: 100vw` on phone-width screens, regardless of the configured `data-width` (25vw by default). `border-radius`/side border are also zeroed out at that breakpoint since the panel now reaches both screen edges instead of stopping partway across, so no stray rounded corners peek through. Desktop/tablet sizing above 640px is untouched. Verified with Playwright: 375px viewport → panel renders at the full 375px width; 1400px viewport → panel stays at ~25vw (351px), unchanged.
- **`embed.js` FAB labeled + repositioned** — the floating trigger button is now a labeled pill ("Bundle Builder" text next to the icon, via `.agc-fab-label`) instead of an icon-only circle, so users know what it opens without having to click it first. Configurable via `data-label` (defaults to `"Bundle Builder"`); the label is set with `textContent`, not string-interpolated into `innerHTML`, so a `data-label` value can never inject markup. The button collapses back to a plain 56px icon-only circle (`.agc-fab.agc-active`, label hidden) once the panel is open, matching the existing open/close icon-swap behavior. Also nudged the floating corner position down (`.agc-pos-bottom-right`/`.agc-pos-bottom-left` `bottom: 20px` → `10px`) so it sits with more clearance from the app's own in-panel "Next step" button, which shares the same bottom-right corner. Verified with Playwright: label text renders and reads "Bundle Builder", hides correctly on open, FAB collapses to ~56px width when active, and the corner offset shifted as expected.
- **`embed.js` panel resized to match the site's chat widget (shorter, floating, bottom-anchored)** — the slide-in panel was full viewport height (`top: 0`, `data-height` default `100vh`), which read as a tall sidebar rather than a floating chat window. Changed the default `data-height` to `74vh` and switched positioning from `top: 0` to `bottom: 20px` (matching the FAB's own offset) so a shorter panel floats above the FAB with open space at the top, instead of leaving an empty gap at the bottom. Since the panel no longer touches the top of the viewport, all four corners are now rounded (`border-radius: 16px` on both `.agc-side-right`/`.agc-side-left`, replacing the old two-corner-only rounding that assumed a top-flush panel) — `max-height` adjusted to `calc(100vh - 40px)` to keep it fully on-screen. Mobile (`@media max-width: 640px`) is explicitly reverted back to the full-screen app experience (`top/bottom: 0 !important`, `100vw`/`100vh`, no rounding) — the smaller floating card is desktop/tablet-only. `data-width`/`data-height` remain fully configurable via script attributes if the default 25vw/74vh needs tuning. Verified with Playwright: 1400×900 desktop viewport → panel is exactly 70% of viewport height with a 20px gap at the bottom and open space above; 375×800 mobile viewport → still fills the full screen, unaffected.
- **`embed.js` inline/targeted FAB placement (`data-target`)** — same `data-target` CSS-selector pattern already used by `embed-inline.js`, added to `embed.js` so the trigger button can be pinned inside a specific page element (e.g. one particular header template/region) instead of always floating fixed in a viewport corner. When `data-target` resolves to an element on the page, the bare `<button>` (`.agc-fab`) is appended directly into it — no `.agc-widget-container` wrapper, no fixed positioning/corner offsets — so it sits in normal document flow wherever that element is. `data-position` still controls which edge the slide-in panel opens from (`side`) even in this mode, decoupled from where the button itself visually sits, since the panel (`.agc-frame-container`) is always appended to `<body>` and fixed to the viewport edge regardless of FAB placement. No `data-target` set = unchanged floating-corner behavior. Use case: placing the button inside one specific WordPress header template/region (e.g. a region-specific header) rather than site-wide.
- **`embed.js` excludes /apac, /tw, /jp regardless of positioning mode** — the earlier `data-target`-missing fail-closed fix (below) only prevented the button on other locales while the script was deployed in header-inline mode; once reverted back to plain floating mode (no `data-target` configured at all), that guard no longer applied and the button started showing site-wide again, including other locale pages. Fixed directly: at the very top of the IIFE, before anything else runs, `window.location.pathname` is checked against `["/apac", "/tw", "/jp"]` (exact match or `prefix + "/"` — a real path segment, not a loose substring match) and the whole script returns early if matched, regardless of whether `data-target` is set. Bundle Builder is USA-only for now; this is the single source of truth for that restriction. Verified with Playwright (fully route-intercepted, no real network calls): `/apac/products`, `/tw/`, `/jp/support` → 0 buttons; `/apacthing` (similar text, not an actual `/apac/` segment) → button still shows, confirming it's a real path-segment match; `/` and `/products/cases` → button shows normally.
- **Fix: `embed.js` no longer falls back to a floating corner button when `data-target` is missing** — previously, if the `data-target` selector wasn't found on the page, the script fell back to rendering the default floating bottom-right button instead. The WPCode snippet runs site-wide via Header & Footer, but only the USA header template (TJF-Header) has the `#axtion-config-btn` anchor div — every other locale (`/apac`, `/tw`, `/jp`) and any other header lacks it, so those pages were all incorrectly showing the floating widget. Changed to bail out entirely (`return` before any DOM/styles are created) when `data-target` is configured but not found, logging a `console.warn` instead of falling back. Floating mode is still the default for any deployment that never sets `data-target` in the first place. Verified with Playwright: a page without the anchor div now renders zero `.agc-fab`/`.agc-frame-container`/injected `<style>` elements; a page with the anchor div is unaffected.
- **Inline embed option** — `/public/embed-inline.js` is a second embed script for pages that want the full app embedded directly in their layout, not a floating widget button. It builds an `<iframe src="{baseUrl}/?embed=true">` sized via `data-width`/`data-height`/`data-max-width` attributes (defaults: `100%` / `900px` / `1500px`) — no FAB, no open/close toggle, no `position` fixed styling. By default it drops the iframe in-place where its own `<script>` tag sits (same self-discovery pattern as `embed.js`, so both can coexist on a page). Optional `data-target="{CSS selector}"` renders into a specific container element instead — needed for CMS/page-builder embeds (Webflow, WordPress, Squarespace, etc.) that relocate injected `<script>` tags to the page head/footer rather than preserving their authored position, so relying on script position alone isn't reliable there. Verified with Playwright: renders inline between surrounding host-page content with no target set, and correctly lands inside a named container div even when the script tag itself sits far away (e.g. at the bottom of `<body>`) with `data-target` set.
- **Mobile full-bleed for inline embed** — `embed-inline.js` injects a one-time `<style>` block with a `@media (max-width: 640px)` rule that overrides the iframe's width to `100vw` with negative side margins (`calc(50% - 50vw)`) on narrow screens, breaking it out of whatever left/right padding the host page's own container/column applies (common on HubSpot/CMS page builders) so the app fills the phone screen edge-to-edge instead of showing side gutters. Desktop/tablet sizing (`data-width`/`data-max-width`) is untouched above 640px. Verified with Playwright against a simulated HubSpot-style padded container: 0px gutters on both sides at a 375px viewport (previously ~40px each side from the container's own padding), no change at 1200px viewport.
- **Live BC bundle** — `/api/bundle` fetches all BC products, filters cases by `device_compatibility`, scores mounts/accessories via enrichment data, returns up to 2 `BundleOption[]` with real BC product IDs
- **Enrichment layer** — `src/lib/enrichment.ts` is the recommendation control file. Maps SKU → `{ mount_surface[], features[], series, bundle_priority }`. Scoring uses this first; keyword matching is the fallback for any SKU not in the map.
- **Claude enrichment** — `src/lib/claudeEnrichment.ts` + `POST /api/admin/enrich` auto-generates enrichment for all BC products. Re-run when new SKUs are added.
- **No-products handling** — if BC has no cases for a selected device, Review step shows a clear message and routes to Contact Sales instead of silently showing placeholder data
- **BC IDs end-to-end** — `BundleItem.bcProductId`/`bcVariantId` from BC flow through to the cart route
- **Scenario-implied features** — `/api/bundle` derives implied features from environment answers before scoring accessories: iPhone `carry_style: holster/hand` → implies `hand_strap`; `hands_free: yes` (both iPhone and tablet) → implies `shoulder_strap`. These implied features are merged with explicitly selected features for accessory scoring only.
- **Device-specific accessory priority** — accessory pool is split into Tier 1 (BC `device_compatibility` explicitly lists the device) and Tier 2 (universal, no `device_compatibility`). Tier 1 is used when available, preventing tablet-only accessories (e.g. shoulder strap) from winning iPhone bundles where device-specific accessories exist (e.g. CPX302 Belt Clip Holster).
- **iPhone `hand_strap` removed from Features step** — `hand_strap` is not a selectable feature for iPhone users; it is implied automatically via the `carry_style` environment question instead.
- **HD mount priority** — all 7 HD mount SKUs (MMU232, MMU332, MVU232, MVU332, MMU230, MMU231, MMU331) have `bundle_priority: 1` in enrichment.ts. `scoreMount` uses `bundle_priority` as a fractional tiebreaker (same pattern as cases), so HD mounts beat non-HD mounts with the same `mount_surface` every time.
- **`solution_type` scoring** — `scoreMount` in `/api/bundle` reads the BC `solution_type` custom field (Drill Down, Adhesive, Rail/Pole) and applies a bonus score when the user's `mount_install` answer matches: adhesive preference → +2 to adhesive mounts; drill preference → +2 to HD drill+adhesive combo mounts, +1 to drill-only mounts (VESA, and the MagConnect HD AMPs MMU332/MMU232) — so HD mounts are recommended first and a VESA mount only wins when no HD mount fits the surface; rail → +2 to Rail/Pole mounts. For vehicle and pole surfaces, `mount_install` is inferred automatically (vehicle → drill, pole → rail) so no question is shown.
- **`mount_install` environment question** — conditional tablet question "How will the mount attach to the surface?" with choices Permanent/drill-down and Adhesive/no-drill. Only shown when `mount_surface` is `wall` or `desk`. `getActiveTabletQuestions(mountSurface?)` in `questions.ts` computes the active question set; used by both `StepEnvironment` and `ConfiguratorShell` for display and the Next button gate.
- **Environment question updates** — `power_needed` question removed; `mount_surface` choices renamed: "Vehicle / forklift" → "Vehicle / Drill Down", "Pole / arm" → "Forklift / Pole"
- **StepReview HMR fix** — `useEffect` now depends on `[liveBundleOptions]` so it re-fetches whenever context resets to null (device change, HMR hot-reload). Proper `r.ok` check and `catch` block set `noProductsFound` instead of silently falling back to placeholder data.
- **Two-pass Claude AI edit** (`/api/ai-edit`) — replaces client-side keyword matching in `aiEdit.ts`. Pass 1: Claude parses free-text request into structured intent (action, component, constraints). Pass 2: filters live BC catalog by device compatibility and product type, Claude selects best candidate and returns a one-sentence reason. The **case is locked** — AI edits only swap Mount or Accessory. If the user asks to change the case, an inline guidance message appears ("go back to Step 2"). Low-confidence or no-candidate results escalate to Contact Sales. `src/lib/aiEdit.ts` is retained as a reference but is no longer imported.
- **`mount_surface` is now an array** in `ProductEnrichment` — a single mount SKU can list multiple compatible surfaces (e.g. `['wall', 'desk']`). `scoreMount` uses `.includes()` for surface matching. 10 SKUs gained `'desk'` as an additional surface: MMU104, MMU115, MNU504, MMU117, MMU332, MMU232, MMU331, MMU231, MVU332, MVU232.
- **Case-mount compatibility enforcement** — mount selection is now per-case (not shared across both bundle options). After selecting each case, the bundle route checks if it has `vesa_compatible` in enrichment features before allowing VESA mounts (matched by "VESA" in the mount name — not by drill-only `solution_type`, since the MagConnect HD AMPs mounts MMU332/MMU232 are drill-only too but attach magnetically and fit every case). Compatibility matrix: **Bold + Extreme (HTA6024, CWM347MP)** → VESA/Drill Down + MagConnect; **Slim, Pro, Go, Edge (tablet)** → MagConnect only, no VESA mounts. Every MagConnect mount, HD included, qualifies for all series. This prevents Slim+VESA incompatible bundles.
- **Features step label updates** — "MIL-STD-810H rated" → "Drop-proof certified" (MIL-STD-810H moved to description); "Kensington lock compatible" → "Lockable Protection"; "VESA mount compatible" → "Secure mount compatible" (VESA in description); "MagConnect compatible" → "Magnetic mount compatible" (MagConnect in description); "Screen protector included" removed from selectable list (still drives accessory scoring internally, same pattern as `hand_strap` for iPhone).
- **`vesa_compatible` and `magconnect` removed from selectable features** — both removed from `DEVICE_FEATURE_MAP` in `catalog.ts`. Mount pairing is now driven entirely by environment answers (`mount_surface` + `mount_install`) and the case-series compatibility filter. Case enrichment entries carry `vesa_compatible`/`magconnect` internally for bundle logic — they are not user-facing.
- **Contact Sales form** — `StepContact.tsx` uses a custom React form that POSTs to `/api/contact`. Sends device name + full bundle context (type/name/SKU/quantity/sub-total) in the HubSpot `message` field. HubSpot Forms Submission API — no auth token required. `src/components/ui/HubSpotForm.tsx` is retained but superseded (embed injection was unreliable).
- **HubSpot form configuration** — Portal ID `20662622`, Form ID `ba721aec-670d-456f-b004-c8434e9e3170`. reCAPTCHA must remain **disabled** on this form (it blocks the Forms Submission API). `region_name` field removed from code and HubSpot form editor. Submissions from localhost are briefly quarantined as spam — resolves automatically in production.
- **Share bundle — top-level `mailto:` hand-off** — `StepBundle.tsx`'s "Share bundle" `onClick` sets `(window.top || window).location.href` to a `mailto:` URL (subject = `Bundle recommendation for {device}`, body = device + bundle items/SKUs/qty/sub-total), so the user's mail client opens with the bundle pre-populated to send to anyone. This went through several iterations: `window.location.href` → real anchor → hidden-iframe hand-off → clipboard-copy-only, chasing a blank-popup-window symptom that turned out to be specific to one tester's enterprise-managed Chrome profile (no protocol handler, no OS default mail app — unrelated to how the app embeds). Reverted to clipboard-copy-only, but that broke entirely once tested on the **live embedded HubSpot page**: `navigator.clipboard.writeText()` is blocked by the browser's Permissions Policy inside a cross-origin iframe unless the iframe explicitly grants `clipboard-write` (the embed iframes only grant `allow="payment"`), so it was silently failing every time in the actual deployed context. Landed on `mailto:` after all, using the same `window.top` top-level-navigation fix already proven for the checkout redirect below — a mail hand-off attempted from inside the nested iframe can fail to reach the OS mail client at all, so it's targeted at the top-level page instead, which works identically whether embedded or not (`window.top === window` when not framed). Verified with Playwright in a simulated nested-iframe scenario: 0 new tabs/popups on click, no cross-origin errors writing to `window.top.location`.
- **Product page links** — in both `StepReview.tsx` and `StepBundle.tsx`, each bundle item's name is an `<a target="_blank">` and its thumbnail image has an `onClick` that both open the item's live BigCommerce product page. `src/lib/bigcommerce.ts` reads BC's `custom_url.url` (returned by default on every product, no extra `include=` needed) and resolves it against the store's default domain (`https://store-{BC_STORE_HASH}.mybigcommerce.com`) into `BcProduct.product_url`; `/api/bundle/route.ts` passes it through as `BundleItem.productUrl`. Falls back to plain non-clickable text/image when BC has no URL for that SKU.
- **Kensington lock matching — computed from SKU, not hand-curated** — `getEnrichment()` in `enrichment.ts` appends `kensington_lock` to a product's `features` whenever its SKU ends in `KL` (verified against real BC product descriptions — e.g. CWA653KL: "Built-In Security Locking Plate... compatibility for Kensington locks"). This replaced relying solely on manually-curated `PRODUCT_ENRICHMENT` entries, which live data showed were incomplete (only 2 of 5 known KL SKUs had entries).
- **IP68 certification matching tightened** — `FEATURE_TO_CERT_KEYWORD.ip_rating` in `/api/bundle/route.ts` was tightened from a loose `'IP'` substring to `'IP68'` specifically. The looser match let lower-tier ratings (IP54, IP64, IP4) falsely satisfy the "IP68 waterproof rating" feature for 7 SKUs (CWA625, CWA605, CWS301, CPA307H, CPA304H, CWM344MP, CWM404MP). Verified no regression against genuine IP68 cases (e.g. CWA4152MH).
- **Unmet-feature disclosure banner** — when the best-matching case for a user's selected features doesn't actually have certification for one of them (checked via `getUnmetFeatureLabels()` against BC `certifications` and enrichment `features`), `BundleItem.unmetFeatureLabels` is set and both `StepReview.tsx`/`StepBundle.tsx` render an amber banner ("No case with X is available for {device} — showing the closest match instead.") with an inline "Contact sales" escalation link, instead of silently showing a non-matching case as if it fit.
- **Pre-made bundle products excluded from selection** — `/api/bundle` and `/api/ai-edit` both exclude any product with `product_type` of `"Mount and Case"` (not in live use yet, kept for when it is) or `"Mount Bundles"` (29 live SKUs, e.g. the "RAM-Adapt Kit w/ aXtion Bold MP" combos and various LockDown clamp/wall mounts), plus SKU `CPA310HS` specifically (`product_type: "Cases"`, named "aXtion Edge Bundle for iPhone 15" — a pre-made case+strap bundle). This selector works by pairing individual case/mount/accessory SKUs into a bundle, so pre-assembled bundle products aren't valid candidates for any slot. Verified against live BC data: 28 legitimate `Mounts`-type products remain eligible (mount recommendations still work correctly), the 29 `Mount Bundles` SKUs no longer surface anywhere, and iPhone 15 now correctly recommends `CPA310S` instead of `CPA310HS` as its case.
- **Case-specific accessory compatibility (`compatible_case_skus`)** — accessory selection in `/api/bundle` is now per-case, not shared across both bundle options (same architectural fix already applied to mounts). New `ProductEnrichment.compatible_case_skus?: string[]` field restricts an accessory to bundles whose selected case SKU is in that list; `selectAccessoryForCase(caseSku)` filters the eligible pool by it before scoring. First use: `PCA213` (DuraLink USB-C cable, physically built for the aXtion Pro's port cover) → `compatible_case_skus: ['CWA659MP']`.
- **Fix: Tier 1/Tier 2 accessory fallback made per-case too** — the initial `compatible_case_skus` change above caused a regression: the pre-existing "device-specific accessories override universal ones" rule (Tier 1 = has `device_compatibility` listing this device, Tier 2 = universal) was still decided **once globally** per device, before per-case filtering. For a device like iPad 11" (A16) where `PCA213` (Tier 1, case-restricted to `CWA659MP`) is the only device-specific accessory, that device-wide Tier 1/Tier 2 decision locked in Tier 1 for *every* case in the bundle — so a second case like `CWA652MP` (Bold), which `PCA213` doesn't fit at all, ended up with **no accessory**, silently dropping the universal shoulder strap (`CWX202`) it should have fallen back to. Fixed by moving the Tier 1 vs Tier 2 decision inside `selectAccessoryForCase(caseSku)`: `specificAccessories`/`universalAccessories` are each filtered by `compatible_case_skus` for the case in hand first, *then* Tier 1 is preferred only if it has a non-empty result for that specific case. Verified against live BC data (iPad 11" A16): Option 1 (`CWA659MP`) still correctly pairs with `PCA213`; Option 2 (`CWA652MP`, same device) now correctly falls back to `CWX202` (Universal Shoulder Strap II) instead of showing no accessory.
- **Mobile-responsive bundle item rows** — `StepReview.tsx` and `StepBundle.tsx` item rows now stack vertically below Tailwind's `sm:` breakpoint (640px) instead of staying in the single-row desktop layout (image · name/sku/price · qty/price) that was cramming the product name into too narrow a column on real phone screens, causing broken/overlapping text. Each row is now `flex-col` by default with two grouped sub-blocks — image+details, and qty+price — that switch to `sm:flex-row` and restore the exact original desktop layout at 640px and up. Also added `break-words` on product names so long names wrap cleanly instead of overflowing. Verified with Playwright screenshots at 375px (iPhone-width — clean 2-row stacked layout, full name visible) and 900px (unchanged from before the fix) for both views.
- **Intro splash screen** — `ConfiguratorShell.tsx` adds a new `'intro'` step, shown on first load and whenever Reset is pressed (before `'devices'`). `STEP_META`'s type was narrowed to `Record<Exclude<StepId, 'intro'>, ...>` since intro has no progress/breadcrumb metadata.
- **Intro screen restyled as a translucent overlay over the live Devices step (not a separate screen)** — the intro is no longer a standalone early return that replaces the whole shell. `displayStep` (`step === 'intro' ? 'devices' : step`) now drives all of the shell's rendering — top bar, card header, breadcrumb, step-content switch, nav footer — so the real Devices step is always mounted underneath, even while `step` is still `'intro'`. Two extra state vars — `introOverlayVisible`/`introFading`, independent of `step` — drive the "uncovering" exit: `handleGetStarted` sets `step` to `'devices'` and `introFading` to `true` immediately (so the crisp content is ready underneath right away), then unmounts the overlay via `setTimeout` after its own 500ms CSS opacity transition finishes playing, rather than vanishing instantly. `handleReset` resets both back to their initial state alongside `step`.
- **Intro card shifted up from dead-center** — the overlay's flex container changed from `items-center justify-center` (single centered child) to `flex-col items-center` with two flow spacer `<div>`s bracketing the card, sized `flex: '1 0 0%'` above and `flex: '2 0 0%'` below. A 1:2 top:bottom ratio is what moving a centered element up by exactly a third of its original centered top-gap works out to (top gap shrinks from G to ⅔G, bottom grows to 4/3G, and ⅔:4/3 reduces to 1:2) — proportional, so it holds regardless of viewport/overlay height rather than a fixed pixel offset. Horizontal centering (`items-center`, cross-axis in the column direction) is unaffected. Verified with Playwright: measured top gap 89px vs bottom gap 178px — exactly a 1:2 ratio — and the reveal-on-click transition still works.
- **Intro overlay background swapped from live `backdrop-blur` to a static blurred screenshot** — the first version blurred the live DOM in real time via `backdrop-blur-xl`; per follow-up feedback (a reference image) this was changed to a fixed background image instead, for a consistent, deliberate "frosted glass" look independent of what the live app happens to render underneath. `public/intro-bg.jpg` is a real screenshot of the Devices step (captured via Playwright against the running dev server, matching the reference). The overlay now layers: an `absolute inset-0` div with that image as `background-image` (`bg-cover bg-center`, `scale-110` to avoid soft edges revealing a hard boundary under blur) plus Tailwind's `blur-xl` filter, then a `bg-white/25` scrim on top for contrast, then the intro card (`relative`, unblurred) on top of that. `overflow-hidden` on the outer wrapper clips the scaled-up blurred image to the rounded corners. The whole overlay still fades out via `opacity` on `introFading`, same mechanism as before. Verified with Playwright: background image renders with visible blurred shapes/color (previously washed out at `bg-white/55`, tuned down to `/25`), and the reveal-on-click transition still works.
- **Fix: duplicate "Back" button on Contact step** — `StepContact.tsx` renders its own internal "← Back" link below the submit button, but `ConfiguratorShell`'s generic nav footer (`showNavRow`) wasn't excluding the `'contact'` step the way it already excluded `devices`/`review`/`bundle` (each of which also handle their own back/confirm internally) — so a second, redundant "Back" button rendered below it. Found while testing Contact form submission on mobile. Fixed by adding `'contact'` to the `showNavRow` exclusion list. Verified with Playwright: exactly 1 "Back" button now renders on the Contact step, and it still correctly navigates back to the step the user came from (Features, for the certified-case path).
- **Intro overlay cookie disclaimer** — a small centered disclaimer paragraph ("This widget uses a cookie to interact with website visitors and to provide your chat history. To find out more about this cookie, see our Privacy Policy.") sits below the white "Get Started" card in the intro overlay, with "Privacy Policy" linking to `https://thejoyfactory.com/privacy-policy-2/` (`target="_blank"`, `rel="noopener noreferrer"`). Like the card itself, it carries `relative` so it paints above the overlay's `absolute inset-0` blurred-background/scrim layers instead of being hidden underneath them. Verified with Playwright: correct text, link href, and `target="_blank"`.
- **"Lockable Protection" removed from the Features step** — `kensington_lock` was dropped from every device family's list in `DEVICE_FEATURE_MAP` (`catalog.ts`), so it's no longer offered as a selectable feature question. It remains a valid `FeatureId` and keeps working internally exactly as before — `getEnrichment()`'s SKU-suffix (`KL`) auto-detection and the manually-tagged case/accessory enrichment entries (MCU103, SCU102, MMX115KL, etc.) still drive case/accessory scoring; only the user-facing checkbox was removed. Verified with Playwright: 0 occurrences of "Lockable Protection" on the Features step, all other feature options unaffected.
- **Fix: `PCA213` (DuraLink USB-C cable) no longer wins the accessory slot by default for `CWA659MP` bundles** — `PCA213` has no `features` to score against, so it could only ever be picked via `selectAccessoryForCase`'s "nothing matched" fallback, where it was winning purely because `compatible_case_skus: ['CWA659MP']` made it the sole (and always score-0) entry in the Tier 1 pool for that case — silently blocking the universal shoulder strap (`CWX202`) from ever being considered. Fixed by splitting the no-score fallback into its own pool: accessories with `compatible_case_skus` set (a narrow physical-fit restriction, not a general device preference) are excluded from that fallback and only win if they genuinely score against a selected feature; device-wide Tier 1 accessories with no such restriction (e.g. the iPhone belt clip holster, `CPX302`) keep the existing "always the default for this device" fallback behavior unchanged. Verified against live BC data: `CWA659MP` bundles (iPad 11" A16) now default to `CWX202` (Universal Shoulder Strap II); `CPX302` still defaults correctly for iPhone bundles.
- **`embed.js` FAB send-icon swapped from an arrow to a gear** — `.agc-fab-send`'s SVG now uses Tabler's `IconSettings` outline path (the cog + inner-circle path data, copied from `@tabler/icons-react`'s source since `embed.js` is plain JS/CSS with no React icon import) in place of the previous right-arrow path. Same `currentColor`/red styling, same hover-darken behavior, same position — only the icon shape changed. Verified with Playwright: icon renders red with the expected two-path gear geometry.
- **Each step scrolls to the top on entry** — `ConfiguratorShell.tsx` runs a `useEffect(() => window.scrollTo(0, 0), [displayStep])`, so a user who scrolled down mid-step (e.g. a long device/feature list) always lands at the top of the next view instead of wherever they left off — applies uniformly to every forward and back transition since it's keyed off the single `displayStep` value all navigation funnels through. `window` here resolves to the app's own scrolling context (the iframe's document when embedded), never the host page, so this can't jump the surrounding WordPress page. Verified with Playwright: scrolled the Devices step down, selected a device, confirmed `window.scrollY` reset to 0 on landing at Features.
- **`embed.js` tablet-width slide-in panel (40vw)** — a new `@media (min-width: 641px) and (max-width: 1024px)` rule widens `.agc-frame-container` to `40vw` on tablet-class screens, in between the existing phone breakpoint (≤640px, unaffected, still full-screen) and the desktop default (>1024px, unaffected, still the configured 25vw). 641px picks up right where the phone breakpoint leaves off; 1024px is the standard iPad portrait width (up to iPad Pro 12.9" portrait) — above that, landscape tablets and laptops are wide enough for the default 25vw to stay comfortable. Height is untouched at every size — still the same bottom-anchored 74vh floating card. Verified with Playwright across the full range: 641px/768px (iPad mini)/820px (iPad Air)/1024px (iPad Pro 12.9 portrait) all land at ~40% width; 375px (phone) still renders full-screen; 1025px and 1400px both revert cleanly to ~25%.
- **App header top corners rounded** — `AppHeader.tsx` carries `rounded-t-[10px]` (top-left/top-right only, bottom stays square where it meets the step content below). Verified computed `border-radius: 10px 10px 0px 0px`.
- **`embed.js` FAB hides entirely while the panel is open, instead of collapsing to a close (X) circle** — now that the app's own in-panel header carries the close control (see the bullet above), the FAB's old collapsed-circle-with-red-X "open" state was a redundant second close button floating over the host page. `.agc-fab.agc-active` was simplified from the sizing/border-radius rules that turned it into a circle to a single `display: none`; the `#agc-icon-close` SVG (and its now-unused CSS rule) were removed from the FAB's markup entirely since nothing shows it anymore. The FAB reappears automatically once the panel closes (via the header's X, or however else `toggleWidget()` gets called) — same underlying toggle as before, just nothing rendered for the FAB in the "open" state now. Mobile idle collapse-to-circle (`:not(.agc-active)`, unrelated state) is untouched. Verified with Playwright: FAB is visible before opening, hidden while the panel is open (with the in-panel header's close button confirmed present instead), and reappears after closing via that header button.
- **App-wide header, matching the site's chat-widget design** — new `src/components/ui/AppHeader.tsx` renders a persistent red title bar (badge icon in a ringed circle + "BUNDLE BUILDER" + "Powered by The Joy Factory") above the app on every step, including the intro splash. It's rendered in `page.tsx` above the `page-outer` padded wrapper (not inside `ConfiguratorShell`), so it sits outside the intro overlay's `absolute inset-0` scope and reads as fixed chrome above the changing content rather than something the overlay could cover. The close (X) button only renders when the app detects it's actually embedded (`?embed=true` in the iframe src *and* `window.parent !== window`, checked client-side in a `useEffect` — a direct/standalone visit has nothing to close, so no button shows there). Clicking it does `window.parent.postMessage({ type: 'agc-close' }, '*')` rather than anything that assumes same-origin, since the app can be embedded on any WordPress domain. `embed.js` listens for that message (`event.source === iframe.contentWindow` gate, so only its own iframe can trigger it) and calls the same `toggleWidget()` the FAB itself uses, closing the floating panel — the FAB's own click-to-close behavior is untouched, this is an additional path into the same toggle. Scoped to the `embed.js` floating-panel flow only; `embed-inline.js`'s permanently-inline embed has no panel to close, so its iframe doesn't listen for the message and the header's X is a no-op there (not currently a use case that's been asked for). Verified with Playwright: standalone visit shows the header with 2-line badge+text and no X; a simulated `?embed=true` iframe inside a parent page shows the X, and clicking it delivers `{ type: 'agc-close' }` to the parent's `message` listener.
- **Intro overlay gated behind a consent checkbox** — supersedes the plain disclaimer
  paragraph from the "Intro overlay cookie disclaimer" bullet above (the link/text
  location is the same; the text itself and the interaction around it changed).
  `ConfiguratorShell.tsx`'s intro card (kicker/title/Get Started button) now dims to
  `opacity-50` and the button carries a real `disabled` attribute (not just a style —
  `disabled` also blocks keyboard activation, which opacity/pointer-events alone
  wouldn't) until a new `consentChecked` state is `true`. A checkbox paired with the
  disclosure text sets it; both reset to unchecked whenever the intro reappears
  (first load and every Reset), so consent is never carried over from a prior view.
  The Privacy Policy link inside the disclosure text calls `stopPropagation()` on
  click so opening it doesn't also toggle the checkbox (both are wired to the same
  `<label>`/`htmlFor`, which browsers otherwise forward any inner click to). The
  disclosure copy itself was rewritten with data-privacy rights (know/delete/opt-out
  of sharing) in mind, then broadened per follow-up feedback from California-specific
  language to a general "Users have the right..." framing, and from "shared with our
  analytics providers" to "used to analyze site traffic, and personalize marketing" —
  drafted in good faith, not reviewed by counsel; treat it as a starting point pending
  real legal review, not a certified-compliant disclosure. Applies identically to the
  default app and all three partner routes, since `ConfiguratorShell` is shared by
  both. Verified with
  Playwright: checkbox starts unchecked, button starts disabled, card starts at
  `opacity: 0.5`; clicking the disabled button fires zero tracking events; checking
  the box re-enables the button and restores full opacity; a real click after that
  correctly fires `step_view:devices`.

### Channel-Partner Mode (V2) — live on `/p/[partnerSlug]`

Full design/history lives in **`CLAUDE.partner-mode.md`** — this is a summary of what's
actually live in production on `main`, for orientation. The default app (`/`) is
byte-for-byte unaffected by any of this; every behavior below only ever activates on a
partner route.

- **Three live partners:** `cell-medics` ("Cell Medics LTD"), `partner-one-it`
  ("Partner One IT"), and `zones` ("ZONES: First Choice IT") — config in
  `src/lib/partners.ts`. Adding a partner, a SKU allowlist, a brand color, or a
  contact email is a one-line edit there, never a code change — confirmed adding
  `zones` touched no other file (only a non-functional comment elsewhere named the
  other two slugs as an example). `zones`' `brandColor` is `#005299` (ZONES' official company
  blue); its `contactEmail` (`david.cox@thejoyfactory.com`)
  is still a placeholder pending the real address from ZONES.
- **Branding:** partner name replaces "BUNDLE BUILDER" in the header and the intro
  splash's kicker; `brandColor` (if set) overrides `--color-brand`/`--color-brand-hover`
  for the whole app via an inline style, so every `bg-brand`/`text-brand`/`border-brand`
  utility picks it up automatically — no component touches partner color directly.
- **SKU scoping:** `applyPartnerAllowlist()` filters `/api/bundle` and `/api/ai-edit`'s
  candidate pool to a partner's `skuAllowlist` when non-empty; empty (all three
  partners, currently) is a full no-op.
- **No Add to cart for any partner** — replaced by Contact Sales + Share Bundle
  (or, once `contactEmail` is set, "Send a Quote" alone in rep mode — see below).
- **Rep/customer mailto end-flow, gated on `PartnerConfig.contactEmail`:** once a
  partner has a `contactEmail`, every "contact sales" entry point in the app
  (certified-yes, the unmet-feature escalation banner, and the Bundle step's own
  button) skips the HubSpot-backed form entirely and hands off to a `mailto:` instead —
  no lead data captured for that partner's traffic. `?mode=rep` (blank `To:`, `cc:` the
  partner) shows a single "Send a Quote" button; `?mode=customer` (the default) shows
  Contact Sales (`to:` the partner) + Share Bundle. All three partners have
  `contactEmail` set today, so all three are live on this flow. `data-mode`/`data-partner` on
  `embed.js`/`embed-inline.js` forward through to the iframe's `?mode=`/`/p/{slug}`.
- **Cell Medics certified-case flow + no pricing** (`cell-medics` only; config in
  `src/lib/cellMedicsCertified.ts`). The certified question only shows for the two
  devices with a certified case — iPad 11" (A16) → `HTA6024`, iPhone 17 → `HPA3224`;
  every other device skips straight to the feature list. Certified = yes continues
  through Environment → Review → Bundle (instead of jumping to Contact Sales) with the
  bundle locked to that one case, accessories limited to `CWX144`/`CWX202`, and mounts
  limited to the MagConnect HD line (`CELL_MEDICS_CERTIFIED_MOUNT_SKUS` — no VESA
  `MVU232`/`MVU332`, no non-HD mounts), scored normally within that pool. When more
  than one mount scores, Option 2 is the same case with the runner-up mount (e.g.
  wall → MMU331 vs MMU231, vehicle → MMU332 vs MMU232), and the Review tabs label
  options by mount name since the case is identical; iPhone, "Not mounted", and
  Forklift/Pole (only MMU230 qualifies) stay single-option. Both cases are RFQ in BC; `/api/bundle` bypasses the RFQ exclusion
  only for those two SKUs, and ignores any `certifiedCaseSku` not in that list. Prices
  and sub-totals are hidden everywhere for Cell Medics (Review, Bundle, the contact
  confirmation screen, and both Share/Contact mailto bodies) — quantities still show.
  Verified with Playwright: both certified flows return the right case/mount/accessory
  with zero `$` amounts anywhere; iPhone 16 on Cell Medics shows no certified question;
  ZONES and the default app still route certified = yes straight to contact.
- **No-pricing partners (`PartnerConfig.hidePrices`)** — set on `cell-medics` and
  `zones`. Hides every price and sub-total in the flow (Review, Bundle, the contact
  confirmation screen, and both Share/Contact mailto bodies in customer and rep mode);
  quantities and qty controls still show. Turning it on for another partner is a
  one-line edit in `partners.ts`. Verified with Playwright: ZONES customer + rep flows
  show zero `$` amounts anywhere; Partner One IT (unset) still shows prices.
- **Plain-text only** — mailto: bodies can't render HTML/tables in any mail client;
  this is a hard platform limitation, not a gap. A real HTML "quote" email would need
  a backend email-sending service (Resend/SendGrid), which is a deliberate future item.

### Analytics

- **GA4 + Vercel Web Analytics on every version** — one shared GA4 property
  (`G-2NYWBB5T4Q`, loaded in `src/app/layout.tsx`) and `@vercel/analytics` send
  events from the default app and every partner route alike. `src/lib/analytics.ts`'s
  `trackEvent(name, params)` fires both destinations from one call, and `appVersion()`
  resolves `partner?.slug` to `'default'`/`'cell-medics'`/`'partner-one-it'`/`'zones'`
  (or any future partner's slug, unmodified — it's a pure passthrough of
  `PartnerConfig.slug`) so every version can be filtered separately in reporting from
  the one shared property. **Reminder for any new partner:** the GA4 `App traffic`
  segment's regex condition (`^(default|cell-medics|partner-one-it|zones)$`) must be
  updated to include the new slug too, or that partner's traffic is invisible in
  GA4 Explore reports (Realtime is unaffected either way, since it applies no
  segment) — this is a GA4 Admin step, not a code change.
- **Events tracked:** `step_view` (fires once per funnel step reached, carrying
  device/feature_count/mode — the primary funnel signal), `step_exit` (pairs with
  step_view — see below), `contact_sales_click` (source: certified/escalation/manual,
  mailto_flow), `add_to_cart_click`, `share_bundle_click`, `reset_click`,
  `no_products_found`, `ai_edit_result` (matched/reason). Instrumented in
  `ConfiguratorShell.tsx`, `StepBundle.tsx`, and `StepReview.tsx` at the exact points
  those states/actions already occur.
- **`step_exit` — time-on-step tracking.** `ConfiguratorShell.tsx` fires `step_exit`
  (`step`, `time_on_step_ms`) whenever the user moves off a step, timed from a
  `useRef` set on entry (not state — doesn't trigger a render). A `visibilitychange`
  ('hidden')/`pagehide` listener pair catches the last step of a session too, which a
  step-to-step diff alone can never see (no "next" step_view to compare against);
  `exitReported` on the ref guards against double-firing if both listeners catch the
  same close. Registered in GA4 as custom dimension `Step` (event param `step`) and
  custom metric `Time on Step` (event param `time_on_step_ms`, unit Milliseconds) —
  average time per step reads as Sum(Time on Step) ÷ Event count in an Explore table.
  Known gap: closing the `embed.js` FAB panel doesn't unload the iframe (it's just
  slid off-screen via CSS), so that specific action isn't caught by either listener —
  only a real tab close/navigation/backgrounding is.
- **Fix: tracking gated on Get Started, not intro mount.** Both `step_view` and the
  `step_exit`/timing effect key off `step` and return early while `step === 'intro'`
  — they used to key off `displayStep` and fire unconditionally on mount, since
  `displayStep` folds `'intro'` to `'devices'` immediately. Because `embed.js` mounts
  its iframe eagerly even while the panel is closed, that counted **every page load
  of any page with the widget embedded** as a `devices` step_view, before any real
  interaction — confirmed via GA4: 2.1K `devices` events vs. low single/double
  digits for every later step. The same phantom entry also armed the exit listeners,
  which is why `step_exit` looked inflated relative to `step_view` in Vercel
  Analytics (552 vs. 15 visitors) — not double-firing, just counting real exits from
  a mostly-phantom population. `displayStep` itself can't drive this gating (its
  *value* doesn't change across the intro→devices transition, so an effect keyed on
  it alone never re-runs at the moment Get Started is clicked) — `step` does. A
  Reset still reports a `step_exit` for whatever real step preceded it; it just
  doesn't start a new timing entry for the intro screen. Verified with Playwright:
  zero analytics calls before Get Started is clicked, `step_view:devices` fires
  immediately after.
- **GA4 events are sent server-side, not via client-side `gtag()`.**
  `trackEvent()` POSTs to `/api/analytics/collect`, which relays to GA4's Measurement
  Protocol using a `GA4_API_SECRET` env var (Measurement Protocol API secret, GA4
  Admin → Data Streams → your stream). This exists because a direct client-side
  `gtag('event', ...)` call was confirmed (via GA4 Realtime, tested against the live
  embedded widget) to never reach GA4 when the app is embedded — third-party-iframe
  tracker blocking in the visitor's browser blocks the outgoing request before it's
  even sent, silently, with no console error. A server-to-server call has no browser
  in the path at all, so it isn't subject to that restriction, and reaches GA4 for
  both the embedded and direct-visit cases alike. Vercel Analytics was unaffected by
  this the whole time (still sends client-side via `@vercel/analytics`, its own
  requests aren't on browser tracker-blocklists) — it remained the reliable number for
  embedded traffic while this was being diagnosed and fixed.
  `layout.tsx`'s `gtag.js` script still loads independently of this — it's what
  drives GA4's own automatic `page_view`/session tracking, untouched by this change.
  Each event carries a `client_id` resolved by `getClientId()` — prefers gtag.js's
  own client_id (`gtag('get', ID, 'client_id', cb)`) so our events join the same
  session/user GA4 already tracks via gtag's automatic events, falling back to a
  self-generated, `localStorage`-persisted id within 300ms if gtag isn't available or
  doesn't respond (exactly the embedded/blocked case this relay exists for). The
  initial version used only the self-generated id unconditionally — that broke
  session- and user-scoped reporting (segments, the Funnel exploration) even though
  flat event counts were correct, since GA4 had no session history for an id
  disconnected from gtag's own. Also sends `page_location`/`page_title` (the app's
  own iframe URL) — without that, GA4 has no browser context to derive Hostname/page
  dimensions from, and a server-relayed event lands with Hostname `(not set)`,
  silently excluded from any Hostname-scoped segment (e.g. the `App traffic` segment
  built for Explore reporting) even though it shows up fine in Realtime (which
  applies no segment). Confirmed via GA4 Realtime against the live
  embedded widget after this fix: `step_view` now arrives correctly from embedded
  sessions, not just direct visits.
- **HubSpot tracking — default app only.** The HubSpot loader script (portal
  `20662622`, same portal StepContact.tsx's form already posts to) is loaded in
  `ConfiguratorApp.tsx` only when `!partner`. Deliberately excluded from partner
  routes: HubSpot's tracking is CRM-linked (it can identify a visitor once they ever
  fill out any HubSpot form), a different category from the anonymous GA4/Vercel
  events every version sends — adding it to a partner route would conflict with the
  "no data is saved" promise already shown to that partner's own customers.

### Key files
| File | Purpose |
|------|---------|
| `src/lib/enrichment.ts` | **Primary recommendation control** — SKU→attribute map, runtime cache |
| `src/lib/bigcommerce.ts` | BC API client — `getAllProducts()`, `getFirstVariantIds()`; resolves `custom_url` → `product_url` for click-through links |
| `src/lib/claudeEnrichment.ts` | Batch Claude inference for unknown SKUs |
| `src/app/api/bundle/route.ts` | Live bundle builder — per-case mount selection with compatibility filter; `getUnmetFeatureLabels()` for disclosure banner; `FEATURE_TO_CERT_KEYWORD` for cert matching |
| `src/app/api/ai-edit/route.ts` | Two-pass Claude AI edit — intent parsing + BC candidate selection |
| `src/app/api/claude/route.ts` | "Why this bundle fits" reasoning paragraph — only place Anthropic SDK is called |
| `src/app/api/contact/route.ts` | HubSpot Forms Submission API — no auth token; `message` field carries bundle context |
| `src/app/api/cart/route.ts` | BC cart creation — prefers live BC IDs over `SKU_TO_BC_IDS` fallback |
| `src/app/api/admin/enrich/route.ts` | One-shot seed endpoint — POST to regenerate enrichment map |
| `src/components/ui/AppHeader.tsx` | App-wide red title bar (badge, name, close button) rendered above every step; X posts `agc-close` to the parent page when embedded |
| `src/components/configurator/StepContact.tsx` | Custom React contact form — builds `message` from bundle state |
| `src/components/configurator/StepBundle.tsx` | Bundle step — "Share bundle" is a real `<a href="mailto:...">`; item name/thumbnail link to BC product page |
| `src/lib/ConfiguratorContext.tsx` | `liveBundleOptions` state, `SET_BUNDLE_OPTIONS`, 3-priority `liveProducts`; feature/scenario/certified changes invalidate the cached bundle |
| `src/components/configurator/StepReview.tsx` | Fetches `/api/bundle` on mount; calls `/api/ai-edit` for AI edits; no-products message; unmet-feature banner; item name/thumbnail link to BC product page |
| `src/lib/questions.ts` | `ENV_QUESTIONS_TABLET` — `power_needed` removed, `mount_install` added (conditional); `getActiveTabletQuestions(mountSurface?)` exported |
| `src/lib/catalog.ts` | Feature labels updated; `vesa_compatible` + `magconnect` + `screen_protector` removed from `DEVICE_FEATURE_MAP` |
| `src/lib/analytics.ts` | `trackEvent()`/`appVersion()` — shared GA4 + Vercel Analytics event helper for all three versions; GA4 leg POSTs to `/api/analytics/collect` (server-side), not client-side `gtag()` |
| `src/app/api/analytics/collect/route.ts` | Server-side relay to GA4's Measurement Protocol — bypasses the browser (and its tracker blocking) entirely; requires `GA4_API_SECRET` env var |
| `src/lib/aiEdit.ts` | **Superseded** — retained for reference; no longer imported |
| `src/components/ui/HubSpotForm.tsx` | **Superseded** — retained; embed approach abandoned |
| `src/types/index.ts` | `BundleItem` — `productUrl` (BC product page link), `unmetFeatureLabels` (disclosure banner) |
| `src/lib/partners.ts` | `PartnerConfig` + `PARTNERS` map — slug, name, `brandColor`, `skuAllowlist`, `contactEmail`. Single source of truth for every partner |
| `src/lib/PartnerContext.tsx` | `usePartner()` / `usePartnerMode()` — partner identity + rep/customer mode, `null`/`'customer'` on the default (no-partner) flow |
| `src/lib/partnerMailto.ts` | `buildPartnerMailto()` — the one shared mailto: builder for both "Send a Quote" (rep) and "Contact sales" (customer); plain-text, `encodeURIComponent`-encoded |
| `src/app/p/[partnerSlug]/page.tsx` | Partner route — resolves slug + `?mode=` server-side, 404s on an unknown slug or `PARTNER_MODE_ENABLED=false` |
| `src/components/ConfiguratorApp.tsx` | Shared shell (`AppHeader` + `page-outer` + providers + `ConfiguratorShell`) rendered by both `/` and `/p/[partnerSlug]` |
| `src/components/configurator/StepPartnerContact.tsx` | Replaces `StepContact` for the 'contact' step whenever `partner.contactEmail` is set — mailto confirmation, not a form |

---

## ENRICHMENT WORKFLOW

Run when BC catalog changes (new SKUs added):

```bash
# 1. Regenerate enrichment for all current BC products
curl -s -X POST http://localhost:3000/api/admin/enrich \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['typescript'])"

# 2. Paste the output into PRODUCT_ENRICHMENT in src/lib/enrichment.ts
# 3. Manually re-add mount_surface arrays, vesa_compatible/magconnect case features,
#    and bundle_priority values — the enrich endpoint does not generate these.
# 4. Commit enrichment.ts
```

**A new case for a new device needs that device added too.** Cases are matched by
their BC `device_compatibility` string, so a case whose device isn't in
`DEVICE_GROUPS` (`catalog.ts`) can never be picked: no user can select its device.
Add the device with the exact BC string as `name` and the right `family` (which sets
its Features questions), plus a `PRODUCT_ENRICHMENT` entry. Status alone doesn't hide
a product — only `Request for Quote` is excluded; `Coming Soon`/`Pre-Order` show
normally. Example: `CWA3122MP` → added `iPad mini (A20 Pro)` (`ipad_mini`).

### Enrichment field reference
| Field | Applies to | Values | Effect |
|-------|-----------|--------|--------|
| `mount_surface` | Mounts | Array of `wall\|vehicle\|desk\|pole\|na` | A mount can list multiple surfaces. `scoreMount` uses `.includes()` to match. BC `solution_type` is used as a secondary score for adhesive vs drill-down preference. |
| `features` | Accessories + Cases | FeatureId array | **Accessories:** scored when user selects matching features or scenario implies them. **Cases:** `vesa_compatible` gates whether drill-only mounts are allowed; `magconnect` is informational. Neither is user-selectable. |
| `series` | Cases | `Extreme\|Bold\|Slim\|Edge\|Standard\|Pro\|Go` | Used to rank cases by ruggedness fit |
| `bundle_priority` | Cases + Mounts | `1` = preferred, `2` = secondary | Tie-breaker when two products score equally. All 7 HD mount SKUs use `1`. |
| `compatible_case_skus` | Accessories | Array of case SKUs | Restricts the accessory to bundles whose selected case SKU is in this list — for accessories physically built for one specific case (e.g. `PCA213` → `['CWA659MP']`). Unset = eligible for any case. |

Valid `features` values for **accessories**: `shoulder_strap`, `hand_strap`, `screen_protector`, `kensington_lock`, `magsafe`  
Valid `features` values for **cases**: `vesa_compatible`, `magconnect` (internal use only — not selectable)

**Case-mount compatibility (enforced in `/api/bundle`):**
| Case series | VESA / Drill-only mounts | MagConnect |
|---|---|---|
| Bold | ✅ | ✅ |
| Extreme (HTA6024, CWM347MP) | ✅ | ✅ |
| Slim, Pro, Go, Edge (tablet) | ❌ | ✅ |
| iPhone (any series) | — | — (no mounts) |

All MagConnect mounts (HD included) qualify for every case series; only VESA mounts (name contains "VESA") need a `vesa_compatible` case.

**`hand_strap` note:** For iPhone accessories, set `features: ['hand_strap']` in enrichment.ts. It is NOT selectable by iPhone users — implied automatically when `carry_style` is `holster` or `hand`. For tablet devices, `hand_strap` remains selectable.

**`screen_protector` note:** Removed from selectable features in `DEVICE_FEATURE_MAP` but retained as a valid FeatureId in enrichment. Scoring in `/api/bundle` still uses it to recommend screen protector accessories automatically.

Empty `{}` entries are intentional — they mark known BC SKUs so the bundle route skips runtime Claude inference for them.

---

## DEV SERVER

Requires Node v20 via nvm:
```bash
source ~/.nvm/nvm.sh && nvm use 20.20.2 && npm run dev
```
Runs on **localhost:3000**.

`playwright` is installed as a devDependency for driving headless-browser UI verification (screenshot + console-error checks) during development. Not part of the production build.

---

## CRITICAL: Tailwind v4 CSS cascade layer gotcha

Tailwind v4 places all utility classes inside `@layer utilities`. Any CSS written outside a named layer (unlayered) sits **above** all named layers in the cascade and will override Tailwind utilities regardless of specificity.

- **Base resets (`* { margin: 0; padding: 0 }`) MUST go inside `@layer base`**, not bare in the stylesheet. Otherwise they silently zero out all Tailwind margin/padding utilities.
- **For critical layout spacing**, use a plain CSS class in globals.css (like `.page-outer`) rather than Tailwind utilities. Unlayered class selectors beat `@layer base` resets and are immune to layer conflicts.
- Do NOT write bare `*, body, html` rules outside a layer — they will break spacing utilities globally.

There is no `tailwind.config.ts`; brand colors are registered via `@theme` in globals.css (Tailwind v4 pattern):
```css
@theme { --color-brand: #c8291c; --color-brand-hover: #a8221a; --color-share: #534AB7; }
```

---

## CRITICAL RULES

1. **Claude API is server-only.** The Anthropic SDK must never be imported in any client component. Only `src/app/api/claude/route.ts` and `src/app/api/ai-edit/route.ts` call it.

2. **No `use client` on API routes.** All files in `src/app/api/` are server-side by default.

3. **Prototype is the UI source of truth.** If there is any ambiguity about layout, spacing, color, or interaction behavior, open `configurator_v16_final.html` and match it exactly.

4. **All 5 steps plus contact must work end to end.** The configurator must be fully navigable from device selection through the bundle view with all three CTA actions (Add to cart, Contact sales, Share bundle) wired up.

5. **AI edits are server-side only.** `/api/ai-edit` handles both Claude passes and the BC query. The case is always locked — AI edits only swap Mount or Accessory. `src/lib/aiEdit.ts` is retained for reference but is no longer the active implementation.

6. **TypeScript strict mode.** No `any` types. All component props must be typed.

7. **Tabler Icons via `@tabler/icons-react`.** Use the React component API: `import { IconShield } from '@tabler/icons-react'`. Icon names map from `ti-*` classes by converting to PascalCase with `Icon` prefix (e.g. `ti-shield` → `IconShield`).

8. **BigCommerce REST only — no GraphQL.** All BC fetches go through `src/lib/bigcommerce.ts`. Never call BC directly from components.

9. **Case SKU is always the anchor for AI swaps.** When swapping Mount or Accessory, always inherit `device_compatibility` and certifications from the current case's custom fields.

10. **`product_status: "Request for Quote"` is a hard fallback trigger.** Exclude RFQ products from bundle and AI selection; trigger contact sales if no other candidates exist.

---

## BIGCOMMERCE CATALOG — CUSTOM FIELD REQUIREMENTS

The bundle logic in `/api/bundle/route.ts` is only as accurate as the custom field data in BC. See `docs/BUILD_REFERENCE.md` for detailed analysis of each priority. Summary:

| Custom Field | Applies To | Values | Impact |
|---|---|---|---|
| `mount_surface` | Mounts | `wall\|vehicle\|desk\|pole\|na` | Eliminates mount keyword fragility |
| `features` | Accessories | `shoulder_strap\|hand_strap\|screen_protector\|kensington_lock\|magsafe` | Direct feature→accessory mapping |
| `series` | Cases | `Extreme\|Bold\|Slim\|Edge` | Enables feature-driven case ranking |
| `bundle_priority` | Cases + Mounts | `1\|2\|3` | Controls Option 1 vs Option 2 ordering |
| `features` | Cases | same FeatureId vocabulary | Scores cases against user preferences |
| `device_compatibility` | Cases | exact device name strings | Must match configurator device list exactly |
| `product_status` | All | `Request for Quote` | Triggers contact sales path for RFQ items |
