# Changelog

### 1.24.0 (2026-12-11)

**Enhancements:**
- `runQueue()` is now ignored while a scope is rendering, as is the flush that `route.go()` does: the updates are processed right after, as they normally are. Before, the updates could re-render or remove the very scope that was still running, which then drew the rest of its content into (or next to) the new rendering, and a pending `onEach` item update threw "Aberdeen internal error 4" and was lost. Navigating or redirecting from a render function is now safe. Code that relied on the DOM being up to date right after such a call from within a render function needs to move that part out of it.

**Fixed:**
- Items added to an `onEach` inside an `svg` after its first render are now SVG elements, instead of HTML ones that don't show.

### 1.23.4 (2026-12-08)

**Fixed:**
- Changing `route.current` in place (say `path`) while the router is undoing a browser back that a guard refused is no longer itself seen as a back navigation. Before, the guard refused it, and an observer that kept writing the path could loop until "Too many recursive updates from observes". The change now applies right away and goes into the address bar once the browser is back on the entry.

### 1.23.3 (2026-11-30)

**Fixed:**
- "Too many recursive updates from observes" is no longer thrown when many sibling scopes each cause further updates in one flush (such as `map` or `partition` over 50+ items depending on a shared value, feeding an `onEach`). It now only trips on actual runaway recursion, like a scope writing what it reads.
- An error while reactively applying a proxied property value (like `A('a href=', $url)`) no longer stops all further reactive updates; it's reported through the error handler like other render errors.
- `rich` text links only get their URL when it's relative, `http(s):` or `mailto:`, so user-provided text can no longer create `javascript:` links.
- Render functions (for `A`, `derive`, `onEach` and its sort key) are now called without `this`, instead of with an internal scope object.

### 1.23.2 (2026-11-17)

**Fixed:**
- A `clean` function that (through `runQueue`) gets its own scope deleted again, by changing state an ancestor scope observes, no longer runs the cleaners a second time or crashes with `Cannot read properties of undefined (reading 'delete')`.

### 1.23.1 (2026-09-17)

**Fixed:**
- `onEach` no longer takes exponential time to find the insert position after a run of items whose render function emitted no nodes. Toggling the contents of a few dozen items off and back on could freeze the page.

### 1.23.0 (2026-08-31)

**Enhancements:**
- New `route.current.nav` type `"replace"`: set when a direct mutation of `route.current` lands on a different page (a `path` or `search` change, applied as a `replaceState`). Previously such a change kept the nav type of whatever navigation came before it, misinforming page transition animations. Same-page `state`/`hash` tweaks still leave `nav` unchanged.

### 1.22.0 (2026-08-20)

**Enhancements:**
- A `destroy` transition class now removes its element from the DOM as soon as the transitions/animations it started have finished (or at most 3 seconds), instead of always waiting a flat 2 seconds. A class that starts no transition removes the element immediately. 

### 1.21.0 (2026-08-18)

**Enhancements:**
- `onEach` items now *move* instead of being redrawn when data read by their `makeKey` function changes the sort key. Nodes are relocated using `moveBefore` where available (`insertBefore` elsewhere), so `<input>` values — and with `moveBefore` also focus, text selection and CSS animations — survive reordering. As items are no longer recreated, `create`/`destroy` transitions no longer fire for moves.
- Changes to data read by `makeKey` that *don't* change the resulting sort key no longer redraw the item at all.
- Sort keys can now be fractional numbers. Previously, numeric sort keys were silently rounded, making e.g. `2.5` sort as `3`.

**Fixed:**
- `makeKey` returning `Infinity` used to hang in an infinite loop.

### 1.20.0 (2026-08-13)

**Enhancements:**
- Added `route.setGuard(guard)`: a navigation guard that can (asynchronously) veto any navigation before it's applied — including browser back/forward, which is undone by travelling back the exact number of history entries. Same-page tweaks (in-place `state`/`hash` changes) don't consult the guard.
- `route.go()` and `route.push()` now report whether the navigation happened, and `route.back()` and `route.up()` return a `Promise<boolean>` resolving once the navigation has landed (or was vetoed/superseded).
- `route.back()` now takes an optional `fallback` argument: defaults for the replacement route when no history entry matches.
- `route.interceptLinks()` now accepts an optional handler, letting routing shells decide how (or whether) to handle each intercepted link.

**Fixed:**
- `interceptLinks()` now also leaves alt-clicks and non-primary-button clicks to the browser, and ignores events on which something else already called `preventDefault()`.

### 1.19.3 (2026-08-05)

**Fixed:**
- The `html` property no longer duplicates its content when set through the fast path (a scope that owns an as-yet empty element). The nodes parsed straight into the element weren't registered as scope children, so a redraw left them in the DOM and appended a second copy, and any nodes added after them ended up in the wrong order.
- `html` now parses its fragment in the context of the element it's added to, rather than that of the surrounding scope. Context-sensitive markup was silently dropped when the two differed (e.g. `A('table', {html: '<tr>…'})` lost its rows), and svg fragments came out as HTML elements.

### 1.19.2 (2026-08-04)

**Fixed:**
- `runQueue()` invoked from within a `peek()` no longer strips the subscriptions of the scopes it re-runs. Since `route.go()` flushes the queue synchronously, `peek(() => route.go(...))` would silently leave every scope re-rendered by that navigation observing nothing at all, so the UI froze from then on with no error.

### 1.19.1 (2026-08-04)

**Fixed:**
- Fix for the development build of the submodules bundling their own copy of the core. This would wreck havoc due to multiple Aberdeen instances.

### 1.19.0 (2026-06-18)

**Enhancements:**
- Added in-browser developer tools: a live scope-tree inspector showing what re-rendered, when, why, and where each scope was created. Open with `Ctrl/Cmd+Alt+A` or `?abdev=1`. Included only in development builds; stripped from production.
- Added `A.freeze()`, which pauses reactive re-renders until the returned function is called (freezes stack).

**Fixed:**
- `insertCss`/`insertGlobalCss` now keep their order across re-renders.

### 1.18.2 (2026-06-16)

**Fixed:**
- `$var` references in CSS values now expand when directly following a `(` or `,` (e.g. `linear-gradient($a, $b)`).
- Setting CSS custom properties inline now works correctly (via `--name:` or `$name:`), going through `setProperty` instead of being mangled by camel-casing.

### 1.18.1 (2026-06-14)

**Fixed:**
- Fixed spurious `isEmpty()` triggers for keys in objects.

### 1.18.0 (2026-06-11)

**Enhancements:**
- Treat TC39 Temporal types as primitive values, as they don't like being proxied and are immutable anyway.

### 1.17.1 (2026-06-08)

**Breaking changes:**
- Attributes, properties, classes and styles that an element receives from within a reactive scope are now automatically undone when that scope re-runs or is cleaned, restoring the element to its earlier state, *iff* that element is not being removed. While this comes at a tiny performance cost, it reduces surprises significantly.

**Enhancements:**
- DOM nodes are now marked OPAQUE, so they can be referenced from Aberdeen proxies.

### 1.16.1 (2026-06-08)

**New feature:**
- Added `matchCurrent(target)` to `route`: returns `true` if the current URL matches the given target path and search params. Re-evaluates selectively on route changes.

**Fixes:**
- `route.go()` now handles search queries and hashes in string paths properly.

### 1.15.0 (2026-06-01)

**Enhancements:**
- Improved `dump()` to dive into `OPAQUE` objects, but supporting `CUSTOM_DUMP` renderers and circular reference protection.
- More readable `dump()` output for arrays.
- Handle `Date` objects as `OPAQUE` by default.

### 1.13.0 (2026-05-20)

**New features:**
- Added `OPAQUE` symbol. Set to `true` to make an object fully opaque (not proxied, not deep-copied); set to `false` to suppress deep-copying while still allowing reactive observation.
- `NO_COPY` is now a deprecated alias for `OPAQUE`.

### 1.12.1 (2026-04-24)

**Fixes:**
- Minified versions were causing problems (duplicate loading of core library), so I ditched them. Minification is up to the app-level bundler.

### 1.12.0 (2026-04-24)

**Enhancements:**
- Added conventions throughout the docs for prefixing variables holding proxies with `$` and for naming reusable UI components with `draw...`. Should be helpful for AIs and humans alike.
- Throw an error when CSS strings contain trailing garbage.

### 1.11.2 (2026-04-22)

**Enhancements:**
- Throw an error when invalid CSS keys are used in style strings.
- Some docs/skill guidance on @keyframes.

### 1.11.1 (2026-04-22)

**Enhancements:**
- Allow the use of `$dashed-var-names` in CSS variable shortcuts.

### 1.11.0 (2026-04-21)

**New features:**
- Support for reactive `Set` proxies. 

### 1.10.2 (2026-04-21)

**Fixes:**
- Fix for quick subsequent route.back() calls.

### 1.10.1 (2026-04-8)

**New features:**
- The `fakedom` testing framework used by Aberdeen internally is now also available for use by client apps.

### 1.10.0 (2026-03-17)

**New features:**
- Added a default export `A`, which is the main DOM-building function (previously `$`) with all other Aberdeen functions attached as properties (e.g. `A.proxy`, `A.onEach`). All existing named exports (`$`, `proxy`, `onEach`, etc.) remain available, so this is a fully backwards-compatible addition. The recommended import style going forward is `import A from 'aberdeen'`.

### 1.9.0 (2026-02-09)

**Enhancements:**
- Use `queueMicrotask` instead of `setTimeout` for scheduling reactive updates, eliminating potential flashes of stale content before updates are applied.

### 1.8.0 (2026-02-02)

**New features:**
- Added `rich=` property for simple inline markdown-like formatting: `*italic*`, `**bold**`, `` `code` ``, and `[link](url)`. Safe for user data (text is escaped).

### 1.7.5 (2026-02-02)

**Fixes:**
- The prediction API now correctly handles `Map`s and `delete` operations.
- More robust test error containment (preventing cascading errors).

### 1.7.4 (2026-01-30)

**New features:**
- Added `disableCreateDestroy()` to disable transitions (in particular: lingering of old elements) for automated tests.

### 1.7.3 (2026-01-30)

**Fixes:**
- Fix for `clone()` and `copy()` neglecting to subscribe to nested objects in some cases.

**Enhancements:**
- `route.push()` now defaults to not-changing `route.current.nav` instead of setting it to `go`, which makes more sense for the common case of handling page transitions, but has gained a new `nav` argument to explicitly set it.

### 1.7.2 (2026-01-28)

**Fixes:**
- `insertCss` and `insertGlobalCss` no longer litter the DOM with style-tags, instead maintaining just a single tag for all inserted CSS.
- The `$` CSS variable shorthand now works within parenthesis, e.g. `width: calc(100% - $sidebarWidth);`, but not within `url( ... )`.

### 1.7.1 (2026-01-27)

**Fixes:**
- `insertCss` now properly handles combining nested union selectors (`{"a, .link": {"svg, .icon": "color:red"}}`).

### 1.7.0 (2026-01-26)

**Breaking changes:**
- String syntax for `insertCss()` and `insertGlobalCss()`: Both functions now accept concise style strings using the same `property:value` syntax as inline CSS (e.g., `insertCss("bg:#f0f0f0 p:$3 r:8px")`).
- CSS property names now use kebab-case instead of camelCase (e.g., `background-color` instead of `backgroundColor`) for both `$` and `insertCss`.
- Removed quote syntax for styles: `margin:"0 auto"` is no longer supported and should be `margin: 0 auto;` or `margin:0`. The space after the colon indicates long-form syntax, meaning the value continues until a semicolon. Again, for both `$` and `insertCss`.
- `getParentElement()` removed: Use `$()` without arguments instead to get the current element reference.
- Renamed router constants to upper case.

**New features:**
- `route.interceptLinks()`: New function to automatically intercept clicks and Enter key presses on local `<a>` tags and use Aberdeen routing instead of browser navigation. Properly handles external links, modifier keys, and special attributes.
- More flexible quote support: String arguments in `$()` now support single quotes (`'`), double quotes (`"`), and backticks (`` ` ``) for attribute values.

**Enhancements:**
- Debounce proxied variables: Scopes no longer trigger when an observable variable is changed and then immediately changed back to its previous value before the scope gets a chance to run. This makes some patterns a lot easier/faster.
- Enhanced CSS variable expansion: `$varName` can now be anywhere in a CSS value (e.g., `border: 1px solid $border;`), and variables are safely preserved inside parentheses or quotes.
- Faster `darkMode()` implementation.
- Significantly improved JSDoc documentation for the `$()` function and CSS related functions.
- The in-documentation runner can now handle Aberdeen router code, simulating an URL bar and back/forward navigation.

### 1.6.0 (2026-01-22)

**Breaking changes:**
- CSS variable syntax changed from `@name` to `$name` (e.g., `$('div bg:$primary')` instead of `bg:@primary`). The `$` prefix is clearer for variables and avoids potential conflicts with CSS @ rules.
- We no longer automatically insert size variables into `cssVars`. Instead, you can now call `setSpacingCssVars()` to initialize `cssVars[0]` through `cssVars[12]` with a customizable exponential spacing scale.

**New features:**
- `darkMode()`: Reactive function that returns `true` when the browser prefers dark mode. Automatically re-executes scopes when the system preference changes, making it easy to implement theme switching.

**Fixes:**
- Fixed `copy()` not triggering `isEmpty()` reactivity when clearing objects/Maps. Previously, using `copy(obj, {})` would delete all keys but wouldn't notify observers that the object became empty.


### 1.5.1 (2026-01-21)
**Enhancements:**
- The (AI agent) 'skill/' directory is now auto-generated based on the Tutorial and API reference, to prevent docs duplication.

### 1.5.0 (2026-01-20)

**Breaking changes:**
- CSS variable syntax `@name` now outputs native `var(--name)` instead of resolving values at render time. This improves performance and interoperability with other CSS features. The API remains unchanged, but in edge cases you may see somewhat different behavior.

### 1.4.2 (2026-01-15)

**Enhancements:**
- Improved TypeScript type definitions for the `peek` function.

**Documentation:**
- Extracted changelog from README.md into a separate CHANGELOG.md file.

### 1.4.1 (2026-01-14)

**Additions:**
- Created an AI agent Skill (Claude Code, GitHub Copilot) for using Aberdeen in your projects.

**Enhancements:**
- The `html-to-aberdeen` tool now automatically converts `style` attributes to Aberdeen's CSS shortcuts (like `mt:10px` for `margin-top: 10px`) and uses the modern `#text` syntax.

**Fixes:**
- Fixed an issue in `docs/live-code.js` where it was still trying to import the removed `observe` function.

### 1.4.0 (2025-01-07)

**Enhancements:**
- Shortcuts for common CSS properties. For instance: `$('div mv:10px')` for setting vertical (top and bottom) margins.
- Variables you can set and use in CSS styles, e.g. `$('div bg:@myColor')` after setting `cssVars.myColor = 'red'`.
- Default CSS variables are defined for spacing: `@2` is `0.5rem`, `@3` is `1rem`, etc. For example: `$('r:@3')` sets border radius to (a dynamically configurable) `1rem`.
- All CSS shortcuts and `@` variables are also supported in `insertCss` and `insertGlobalCss`.
- Added `insertGlobalCss` for adding global styles. The `global` argument to `insertCss` is now deprecated.

**Fixes:**
- When doing `$('div #first', () => $('#second'))`, *second* now comes after *first*. It used to be the other way around.

### 1.3.2 (2025-01-07)

**Enhancements:**
- It's now okay to first define a SELECT binding and then add its OPTIONs right after, while still allowing the binding to set the initial value. This used to throw an async error.

**Fixes:**
- Turns out some examples were still using old text content syntax.

### 1.3.1 (2025-01-07)
**Fixes:**
- Argument types accepted by `$` were too restrictive, as something like `$('prop=', myVal)` should be able to accept any type for `myVal`.

### 1.3.0 (2025-12-03)
**Breaking changes:**
- The shortcut for setting inline CSS styles in now `$('div color:red')` instead of `$('div $color=red')`.
- The shortcut for adding text content is now `$('p#Hello')` instead of `$('p:Hello')`. It now also works with dynamic content: `$('p#', myObservable)`.

**Enhancements:**
- New A() string parser, reducing complexity and line count.

### 1.2.0 (2025-09-27)

**Enhancements:**
- The `$` function now supports a more concise syntax for setting attributes and properties. Instead of writing `$('p', 'button', {$color: 'red', click: () => ...})`, you can now write `$('p button $color=red click=', () => ...)`.
- The `proxy()` function can now accept `Promise`s, which will return an observable object with properties for `busy` status, `error` (if any), and the resolved `value`. This makes it easier to call async functions from within UI code.

**Breaking changes:**
- When a UI render function returns a `Promise`, that will now be reported as an error. Async render functions are fundamentally incompatible with Aberdeen's reactive model, so it's helpful to point that out. Use the new `proxy()` async support instead.

### 1.1.0 (2025-09-12)

This major release aims to reduce surprises in our API, aligning more closely with regular JavaScript semantics (for better or worse).

**Breaking changes:**

- Functions that iterate objects (like `onEach` and `map`) will now only work on *own* properties of the object, ignoring those in the prototype chain. The new behavior should be more consistent and faster.
- These iteration function now properly distinguish between `undefined` and *empty*. Previously, object/array/map items with `undefined` values were considered non-existent. The new behavior (though arguably confusing) is more consistent with regular JavaScript semantics.
- The `copy` function no longer ..
    - Supports `SHALLOW` and `MERGE` flags. The latter has been replaced by a dedicated `merge` function. The former turned out not to be particularly useful.
    - Has weird special cases that would allow copying objects into maps and merging objects into arrays.
    - Copies properties from the prototype chain of objects. Only *own* properties are copied now. As the prototype link itself *is* copied over, this should actually result in copies being *more* similar to the original.
- The `observe` function has been renamed to `derive` to better reflect its purpose and match terminology used in other reactive programming libraries.
- The `$({element: myElement})` syntax for inserting existing DOM elements has been removed. Use `$(myElement)` instead.
- The `route` API brings some significant changes. Modifying the `route` observable (which should now be accessed as `route.current`) will now always result in changing the current browser history item (URL and state, using `replaceState`), instead of using a heuristic to figure out what you probably want. Dedicated functions have been added for navigating to a new URL (`go`), back to a previous URL (`back`), and for going up in the route hierarchy (`up`).
- The concept of immediate observers (through the `immediateObserve` function) no longer exists. It caused unexpected behavior (for instance due to the fact that an array `pop()` in JavaScript is implemented as a delete followed by a length change, so happens in two steps that would each call immediate observers). The reason it existed was mostly to enable a pre-1.0 version of the `route` API. It turned out to be a mistake.

**Enhancements:**

- The `peek` function can no also accept an object and a key as argument (e.g. `peek(obj, 'myKey')`). It does the same as `peek(() => obj.myKey)`, but more concise and faster.
- The `copy` and `merge` functions now ..
    - Accept an optional `dstKey` argument, allowing you to assign to a specific key with `copy` semantics, and without subscribing to the key.
    - Return a boolean indicating whether any changes were made.
    - Are faster.
- A new `dispatcher` module has been added. It provides a simple and type-safe way to match URL paths to handler functions, and extract parameters from the path. You can still use your own routing solution if you prefer, of course.
- The `route` module now also has tests, making the whole project now fully covered by tests.

**Fixes:**

- Browser-back behavior in the `route` module had some reliability issues after page reloads.
- The `copy` and `clone` function created Maps and Arrays with the wrong internal type. So `instanceof Array` would say yes, while `Array.isArray` would say no. JavaScript is weird.

### 1.0.0 (2025-05-07)

After five years of working on this library on and off, I'm finally happy with its API and the developer experience it offers. I'm calling it 1.0! To celebrate, I've created some pretty fancy (if I may say so myself) interactive documentation and a tutorial.
