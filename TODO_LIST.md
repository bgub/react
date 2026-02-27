# React Codebase TODO List

A comprehensive catalog of all TODO items — explicit and implicit — found in the
React codebase (`packages/` directory, excluding `compiler/` and test files).

---

## Executive Summary

| Category | Count |
|----------|-------|
| **Explicit `TODO` comments** | **884** |
| `FIXME` comments | 9 |
| `HACK` comments | 8 |
| **Total explicit markers** | **901** |

### Implicit TODO Indicators

| Pattern | Approx. Count | Description |
|---------|---------------|-------------|
| "for now" | ~50 | Deferred decisions / temporary solutions |
| "temporary"/"temporarily" | ~55 | Temporary code / interim state |
| "not yet" | ~40 | Unfinished features or support |
| "eventually" | ~30 | Planned future work |
| "workaround"/"work around" | ~15 | Bug workarounds |
| "revisit" | ~10 | Code to revisit later |
| "deprecated" | ~9 | Deprecated APIs still in use |

### Packages by TODO Density (Top 10)

| Package | Count |
|---------|-------|
| `react-reconciler` | 328 |
| `react-devtools-shared` | 139 |
| `react-dom-bindings` | 136 |
| `react-server` | 72 |
| `react-native-renderer` | 41 |
| `react-client` | 34 |
| `shared` | 17 |
| `react-dom` | 15 |
| `react-devtools-timeline` | 13 |
| `react` | 11 |

---

## Section 1: Explicit TODO Comments

Total: **884** TODO comments across **31** packages.

### `eslint-plugin-react-hooks` (10 TODOs)

**packages/eslint-plugin-react-hooks/npm/index.js**

- Line 10: `TODO: this doesn't make sense for an ESLint rule.`

**packages/eslint-plugin-react-hooks/src/rules/ExhaustiveDeps.ts**

- Line 703: `TODO: we could potentially ignore early returns.`
- Line 960: `TODO: also add an import?`
- Line 962: `TODO: ideally we'd gather deps here but it would require`
- Line 972: `TODO: What if the function needs to change on every render anyway?`
- Line 975: `TODO: Why not report this at the dependency site?`
- Line 1312: `TODO: consider preserving the comments or formatting?`
- Line 1382: `TODO: Can this have a suggestion?`

**packages/eslint-plugin-react-hooks/src/shared/ReactCompiler.ts**

- Line 132: `TODO: if multiple rules report the same linter category,`

**packages/eslint-plugin-react-hooks/src/shared/RunReactCompiler.ts**

- Line 135: `TODO: remove, this should be in the type system`

### `internal-test-utils` (2 TODOs)

**packages/internal-test-utils/ReactInternalTestUtils.js**

- Line 255: `TODO: This name is a bit misleading currently because it will stop as soon as`

**packages/internal-test-utils/simulateBrowserEventDispatch.js**

- Line 89: `const isActivationEvent = false; // TODO Not ported in fork.`

### `react` (11 TODOs)

**packages/react/src/BadMapPolyfill.js**

- Line 20: `TODO: Consider warning about bad polyfills`

**packages/react/src/ReactAct.js**

- Line 223: `TODO: In a future version, consider always requiring all `act` calls`

**packages/react/src/ReactChildren.js**

- Line 56: `TODO: Test that a single child and an array with one item have the same key`
- Line 116: `TODO: Detect infinite ping loops caused by uncached promises.`

**packages/react/src/ReactContext.js**

- Line 15: `TODO: Second argument used to be an optional `calculateChangedBits``

**packages/react/src/ReactLazy.js**

- Line 122: `TODO we should move the lazy introspection into the resolveLazy`
- Line 158: `TODO we should move the lazy introspection into the resolveLazy`
- Line 238: `TODO: We should really track the owner here but currently ReactIOInfo`

**packages/react/src/ReactNoopUpdateQueue.js**

- Line 91: `properties which is confusing. TODO: Expose pendingState or don't use it`

**packages/react/src/ReactStartTransition.js**

- Line 68: `currentTransition.startTime = -1; // TODO: This should read the timestamp.`
- Line 149: `currentTransition.startTime = -1; // TODO: This should read the timestamp.`

### `react-art` (4 TODOs)

**packages/react-art/npm/Wedge.js**

- Line 125: `TODO (sema) Please improve theses comments to make the math`

**packages/react-art/src/ReactART.js**

- Line 129: `TODO: ART's Canvas Mode overrides surface title and cursor`

**packages/react-art/src/ReactFiberConfigART.js**

- Line 201: `TODO: Consider deep check of stokeDash; may benefit VML in IE.`
- Line 574: `TODO Implement this`

### `react-cache` (1 TODOs)

**packages/react-cache/src/LRU.js**

- Line 139: `TODO: Error? Warning?`

### `react-client` (34 TODOs)

**packages/react-client/src/ReactFlightClient.js**

- Line 112: `TODO: This is an unfortunate hack. We shouldn't feature detect the internals`
- Line 264: `TODO: This doesn't return a new Promise chain unlike the real .then`
- Line 752: `TODO: Block the resolution of the error until all the debug info has loaded.`
- Line 1297: `TODO: We should be freezing the element but currently, we might write into`
- Line 1537: `TODO: Mark downstreams as halted too.`
- Line 2077: `TODO: Mark downstreams as halted too.`
- Line 2167: `TODO: Mark downstreams as halted too.`
- Line 2269: `TODO: We should ideally throw here to indicate a difference.`
- Line 2589: `TODO: We should ideally throw here to indicate a difference.`
- Line 2617: `TODO: Consider having React just directly accept these arrays as elements.`
- Line 2682: `TODO: The Flight Client can be used in a Client Environment too and we should really support`
- Line 2697: `? // TODO: Consider passing the top frame in so we can avoid internals showing up.`
- Line 2707: `TODO: Make this string configurable.`
- Line 2839: `TODO: If the stream is compressed, then you could fit much more in a single 300ms so maybe it should`
- Line 3047: `TODO: Add an option to encode modules that are lazy loaded.`
- Line 3271: `TODO: Add return/throw as options for aborting.`
- Line 3273: `TODO: The iterator could inherit the AsyncIterator prototype which is not exposed as`
- Line 3407: `TODO: If it's a single shot iterator we can optimize memory by cleaning up the buffer after`
- Line 3494: `TODO: This is not resilient to the owner loading later in an Error like a debug channel.`
- Line 3696: `TODO: What does this look like on Windows?`
- Line 3777: `TODO: This cache should technically live on the response since the _debugFindSourceMapURL`
- Line 4301: `TODO: The transfer protocol of RSC is little-endian. If the client isn't little-endian`

**packages/react-client/src/ReactFlightReplyClient.js**

- Line 410: `TODO: If the property name contains a colon, we don't dedupe. Escape instead.`
- Line 553: `TODO: If the property name contains a colon, we don't dedupe. Escape instead.`
- Line 571: `TODO: Should we the Object.prototype.toString.call() to test for cross-realm objects?`
- Line 666: `TODO: Blob is not available in old Node/browsers. Remove the typeof check later.`
- Line 695: `TODO: ReadableStream is not available in old Node. Remove the typeof check later.`
- Line 766: `TODO: Maybe too clever. If we support URL there's no similar trick.`
- Line 813: `TODO: If the property name contains a colon, we don't dedupe. Escape instead.`
- Line 832: `TODO: If the property name contains a colon, we don't dedupe. Escape instead.`
- Line 919: `undefined, // TODO: This means React Elements can't be used as state in progressive enhancement.`
- Line 1131: `TODO: What does this look like on Windows?`
- Line 1235: `TODO: Consider a DEV only instrumentation in the browser.`
- Line 1303: `TODO: Remove the wrapper once that's fixed.`

### `react-debug-tools` (5 TODOs)

**packages/react-debug-tools/src/ReactDebugHooks.js**

- Line 655: `TODO: support displaying pending value`
- Line 725: `TODO: support displaying pending value`
- Line 733: `$FlowFixMe[incompatible-cast] TODO: Incorrect bottom value without access to Fiber config.`
- Line 802: `TODO: refactor this if we ever combine the devtools and debug tools packages`
- Line 1191: `TODO: refactor this if we ever combine the devtools and debug tools packages`

### `react-devtools-core` (2 TODOs)

**packages/react-devtools-core/src/backend.js**

- Line 185: `TODO (npm-packages) Warn if "isBackendStorageAPISupported"`

**packages/react-devtools-core/src/standalone.js**

- Line 44: `TODO (Webpack 5) Hopefully we can remove this prop after the Webpack 5 migration.`

### `react-devtools-extensions` (2 TODOs)

**packages/react-devtools-extensions/build.js**

- Line 24: `TODO: remove this check whenever the CI pipeline is complete.`

**packages/react-devtools-extensions/src/main/index.js**

- Line 569: `TODO(enableSuspenseTab): Create eagerly once Suspense tab is stable`

### `react-devtools-fusebox` (2 TODOs)

**packages/react-devtools-fusebox/src/frontend.d.ts**

- Line 39: `string, // file name TODO: model nested eval locations as nested arrays`
- Line 45: `string, // file name TODO: model nested eval locations as nested arrays`

### `react-devtools-inline` (1 TODOs)

**packages/react-devtools-inline/webpack.config.js**

- Line 75: `TODO: Should this be feature tested somehow?`

### `react-devtools-shared` (139 TODOs)

**packages/react-devtools-shared/src/backend/NativeStyleEditor/resolveBoxStyle.js**

- Line 61: `TODO RTL support`
- Line 67: `TODO RTL support`

**packages/react-devtools-shared/src/backend/NativeStyleEditor/setupNativeStyleEditor.js**

- Line 202: `TODO It would be nice if the renderer interface abstracted this away somehow.`
- Line 212: `TODO Fabric does not support setNativeProps; chat with Sebastian or Eli`
- Line 285: `TODO It would be nice if the renderer interface abstracted this away somehow.`
- Line 295: `TODO Fabric does not support setNativeProps; chat with Sebastian or Eli`

**packages/react-devtools-shared/src/backend/agent.js**

- Line 177: `TODO: How to merge these?`
- Line 614: `TODO: If there was a way to change the selected DOM element`
- Line 684: `TODO: Hydration logic is flawed since the Frontend path is not based`
- Line 724: `TODO: aggregate errors`
- Line 1138: `TODO:`

**packages/react-devtools-shared/src/backend/fiber/DevToolsFiberComponentStack.js**

- Line 56: `TODO: When we support Thenables as component types we should rename this.`

**packages/react-devtools-shared/src/backend/fiber/renderer.js**

- Line 445: `TODO Update the gt() check below to be gte() whichever the next version number is.`
- Line 1725: `TODO: ideally we would show dehydrated Suspense immediately.`
- Line 1902: `TODO: Consider using a WeakMap instead. The only thing where that doesn't work`
- Line 2098: `TODO: This flag is a leaked implementation detail. Once we start`
- Line 2249: `TODO: This is not always safe so this field is probably not needed.`
- Line 2323: `TODO: Track if other SuspenseNode like SuspenseList rows are suspended.`
- Line 2350: `TODO: Consider making this capability injected by the ReactRenderer.`
- Line 2847: `TODO: Resizes of filtered Suspense nodes are currently dropped.`
- Line 2874: `TODO: Suspender updates of filtered Suspense nodes are currently dropped.`
- Line 2878: `TODO: Just enqueue the operations here instead of stashing by id.`
- Line 3794: `TODO: If we ever enable the enableSuspenseyImages flag then it would be enabled for`
- Line 3856: `TODO: We could render a little preview in the front end from the resource API.`
- Line 4313: `TODO: Track SuspenseNode in resuspended trees.`
- Line 4697: `$FlowFixMe[incompatible-call] TODO: Allow filtering SuspenseNode`
- Line 4891: `TODO: This will cause the front end to error which needs to be fixed.`
- Line 4933: `TODO: This doesn't have the best O(n) for a large set of children that are`
- Line 5667: `const secondaryEnv = null; // TODO: We don't have this data anywhere. We could just stash it somewhere.`
- Line 5915: `TODO: If the true nearest Fiber is filtered, we might skip it and instead include all`
- Line 6111: `TODO: Handle VirtualInstance.`
- Line 6552: `TODO: We search through the hooks tree generated by inspectHooksOfFiber so that we can`
- Line 6568: `Unfortunately this is in a slightly different format. TODO: Unify HookNode with ReactCallSite.`
- Line 6596: `Unfortunately this is in a slightly different format. TODO: Unify HookNode with ReactCallSite.`
- Line 6745: `TODO: Handle VirtualInstance.`
- Line 6823: `TODO Show custom UI for Cache like we do for Suspense`
- Line 6966: `TODO: This flag is a leaked implementation detail. Once we start`
- Line 7020: `TODO: Prepend other suspense sources like css, images and use().`
- Line 7036: `TODO: We really should detect _debugThenable and the auto-instrumentation for lazy/thenables too.`
- Line 7091: `TODO Review sanitization approach for the below inspectable values.`
- Line 7203: `TODO Review sanitization approach for the below inspectable values.`
- Line 7348: `TODO: Handle VirtualInstance.`
- Line 7605: `TODO: How to merge these?`
- Line 7736: `TODO: Handle VirtualInstance.`
- Line 7801: `TODO: Handle VirtualInstance.`
- Line 7876: `TODO: Handle VirtualInstance.`
- Line 8403: `TODO: Semantics for suspending a timeline are different. We want a suspended`
- Line 8774: `TODO: We won't have any information here if the child is filtered.`

**packages/react-devtools-shared/src/backend/flight/DevToolsComponentInfoStack.js**

- Line 44: `TODO: Should we stash this somewhere for caching purposes?`

**packages/react-devtools-shared/src/backend/index.js**

- Line 60: `TODO Add additional subscriptions required for profiling mode`

**packages/react-devtools-shared/src/backend/legacy/renderer.js**

- Line 403: `TODO Is this right? For all versions?`
- Line 421: `TODO: Measure rect of root`
- Line 935: `TODO: How to merge these?`
- Line 944: `TODO: We could make the Frontend accept an array to display`

**packages/react-devtools-shared/src/backend/profilingHooks.js**

- Line 308: `TODO (timeline) Re-think this approach to "batching"; I don't think it works for Suspense or pre-rendering.`
- Line 342: `TODO (timeline) Record and cache component stack`
- Line 387: `TODO (timeline) Record and cache component stack`
- Line 432: `TODO (timeline) Record and cache component stack`
- Line 477: `TODO (timeline) Record and cache component stack`
- Line 522: `TODO (timeline) Record and cache component stack`
- Line 583: `TODO (timeline) Record and cache component stack`
- Line 632: `TODO (timeline) Record and cache component stack`
- Line 800: `TODO (timeline) Record and cache component stack`
- Line 833: `TODO (timeline) Record and cache component stack`
- Line 936: `TODO(luna): We can optimize this by creating a map of`

**packages/react-devtools-shared/src/backend/shared/DevToolsComponentStackFrame.js**

- Line 141: `TODO(luna): This will currently only throw if the function component`
- Line 149: `TODO: Implement component stacks for async client components?`

**packages/react-devtools-shared/src/backend/utils/index.js**

- Line 20: `TODO: update this to the first React version that has a corresponding DevTools backend`

**packages/react-devtools-shared/src/backend/views/Highlighter/Overlay.js**

- Line 193: `TODO: We actually can measure text nodes. We should.`

**packages/react-devtools-shared/src/backend/views/Highlighter/index.js**

- Line 452: `TODO: Consider if we should just do the same for other elements because the`

**packages/react-devtools-shared/src/devtools/cache.js**

- Line 20: `TODO (cache) Remove this cache; it is outdated and will not work with newer APIs like startTransition.`

**packages/react-devtools-shared/src/devtools/index.js**

- Line 19: `TODO ...`

**packages/react-devtools-shared/src/devtools/store.js**

- Line 965: `TODO: This includes boundaries that can't be suspended due to no support from the renderer.`
- Line 1056: `TODO: Get environment for Activity`
- Line 1067: `TODO: Get environment for Activity`
- Line 1089: `TODO: Consider making visible meta data and other side-effects get virtual rects.`
- Line 1152: `TODO: Keep a live tree in the backend so we don't need to recalculate`
- Line 1217: `TODO Maybe split this into two methods: expand() and collapse()`

**packages/react-devtools-shared/src/devtools/views/Components/HookNamesModuleLoaderContext.js**

- Line 21: `TODO (Webpack 5) Hopefully we can remove this context entirely once the Webpack 5 upgrade is completed.`

**packages/react-devtools-shared/src/devtools/views/Components/InspectedElement.js**

- Line 43: `TODO Make edits and deletes also use transition API!`
- Line 175: `TODO (suspense toggle) Would be nice to eventually use a two setState pattern here as well.`

**packages/react-devtools-shared/src/devtools/views/Components/InspectedElementContext.js**

- Line 78: `TODO (Webpack 5) Hopefully we can remove this indirection once the Webpack 5 upgrade is completed.`

**packages/react-devtools-shared/src/devtools/views/Components/InspectedElementSuspendedBy.js**

- Line 152: `TODO: May be better to leave to React's default Transition indicator.`

**packages/react-devtools-shared/src/devtools/views/Components/NativeStyleEditor/StyleEditor.js**

- Line 166: `TODO (RN style editor) Use @reach/combobox to auto-complete attributes.`

**packages/react-devtools-shared/src/devtools/views/Components/StackTraceView.js**

- Line 63: `TODO: Make an option to be able to toggle the display of ignore listed rows.`
- Line 114: `TODO: If we start ignore listing the last row, we should badge the last`

**packages/react-devtools-shared/src/devtools/views/Components/TreeContext.js**

- Line 155: `TODO: `dispatch` is an Action and should be named accordingly.`
- Line 886: `TODO Remove TreeContextController wrapper element once global Context.write API exists.`
- Line 928: `TODO(hoxyq): review`

**packages/react-devtools-shared/src/devtools/views/DevTools.js**

- Line 115: `TODO (Webpack 5) Hopefully we can remove this prop after the Webpack 5 migration.`

**packages/react-devtools-shared/src/devtools/views/Profiler/Profiler.js**

- Line 149: `TODO (ProfilerContext) This check should not be necessary.`

**packages/react-devtools-shared/src/devtools/views/Profiler/ProfilingImportExportButtons.js**

- Line 79: `TODO (profiling) We should probably use a transition for this and suspend while loading the file.`
- Line 86: `TODO (profiling) Handle fileReader errors.`
- Line 121: `TODO (timeline) We shouldn't need to re-open the File but we'll need to refactor to avoid this.`

**packages/react-devtools-shared/src/devtools/views/Profiler/ReloadAndProfileButton.js**

- Line 51: `TODO If we want to support reload-and-profile for e.g. React Native,`

**packages/react-devtools-shared/src/devtools/views/Profiler/SidebarEventInfo.js**

- Line 36: `TODO: We should support symbolication here as well, but`
- Line 120: `(TODO) Refactor in next PR so this supports multiple types of events`

**packages/react-devtools-shared/src/devtools/views/Profiler/WhatChanged.js**

- Line 34: `TODO (ProfilerContext) This check should not be necessary.`

**packages/react-devtools-shared/src/devtools/views/Settings/ComponentsSettings.js**

- Line 176: `TODO: Allow changing type`
- Line 413: `{/* TODO: currently disabled, need find a new way of doing this`

**packages/react-devtools-shared/src/devtools/views/SuspenseTab/ActivityList.js**

- Line 216: `TODO: Obsolete once filtered Activities are included in this list.`
- Line 238: `TODO: Filtered Activities should have dedicated styles once we include`

**packages/react-devtools-shared/src/devtools/views/SuspenseTab/SuspenseRects.js**

- Line 158: `TODO: Use the nearest Suspense boundary`
- Line 179: `TODO: This should probably be memoized based on if any changes to the rtree has been made.`
- Line 465: `TODO: This relies on a full re-render of all children when the Suspense tree changes.`
- Line 557: `TODO: Separate inspected element and inspected Suspense and use the inspected Suspense ID here.`
- Line 582: `TODO: Draw bounding rect of Transition and check if the Transition`

**packages/react-devtools-shared/src/devtools/views/SuspenseTab/SuspenseScrubber.js**

- Line 76: `: // TODO: Consider adding the name of this specific boundary if this step has only one.`

**packages/react-devtools-shared/src/devtools/views/SuspenseTab/SuspenseTab.js**

- Line 76: `TODO: Handle different timeline modes (e.g. random order)`
- Line 175: `TODO: useEffectEvent`
- Line 218: `TODO: useEffectEvent`
- Line 239: `TODO: useEffectEvent`
- Line 293: `TODO: We'll show the recently inspected element in this tab when it should probably`

**packages/react-devtools-shared/src/devtools/views/SuspenseTab/SuspenseTimeline.js**

- Line 101: `TODO: useEffectEvent here once it's supported in all versions DevTools supports.`

**packages/react-devtools-shared/src/devtools/views/SuspenseTab/SuspenseTreeContext.js**

- Line 184: `TODO: Handle different timeline modes (e.g. random order)`

**packages/react-devtools-shared/src/devtools/views/utils.js**

- Line 48: `TODO: maybe warn in console?`

**packages/react-devtools-shared/src/dynamicImportCache.js**

- Line 51: `TODO Flow type`

**packages/react-devtools-shared/src/frontend/types.js**

- Line 211: `id: SuspenseNode['id'] | Element['id'], // TODO: Will become a group.`
- Line 342: `TODO: Add profiling type`

**packages/react-devtools-shared/src/hook.js**

- Line 173: `TODO: should we catch errors in all injected code, and not just this part?`
- Line 207: `TODO: isProfiling should be stateful, and we should update it once profiling is finished`
- Line 629: `TODO: More meaningful names for "rendererInterfaces" and "renderers".`

**packages/react-devtools-shared/src/hookNamesCache.js**

- Line 58: `TODO Rethink this if the React API constraints change.`

**packages/react-devtools-shared/src/hooks/SourceMapConsumer.js**

- Line 107: `TODO maybe fall back to the runtime source instead of throwing?`
- Line 215: `TODO maybe fall back to the runtime source instead of throwing?`

**packages/react-devtools-shared/src/hooks/astUtils.js**

- Line 538: `TODO Possibly handle inline require statements e.g. require("useStable")(...)`

**packages/react-devtools-shared/src/hooks/generateHookMap.js**

- Line 31: `number, // TODO: filler number to support reusing encoding from `sourcemap-codec` (see TODO below)`
- Line 77: `TODO: We add a -1 at the end of the entry so we can later`
- Line 102: `TODO: To encode the `mappings` in the Hook Map, we`

**packages/react-devtools-shared/src/hooks/parseHookNames/loadSourceAndMetadata.js**

- Line 145: `TODO (named hooks) Search for our custom metadata first.`
- Line 148: `TODO (named hooks) If this RegExp search is slow, we could try breaking it up`
- Line 170: `TODO (named hooks) deduplicate parsing in this branch (similar to fetching in the other branch)`
- Line 480: `TODO (named hooks) Re-think this; the main case where it matters is when there's no source-maps,`

**packages/react-devtools-shared/src/hooks/parseHookNames/parseSourceAndMetadata.js**

- Line 270: `TODO (named hooks) This mixes runtimeSourceURLs with source mapped URLs in the same cache key space.`
- Line 349: `TODO (named hooks) This is probably where we should check max source length,`
- Line 351: `TODO(#22319): Support source files that are html files with inline script tags.`

**packages/react-devtools-shared/src/hydration.js**

- Line 215: `TODO: We can't expose type because that name is already taken on Unserializable.`

**packages/react-devtools-shared/src/symbolicateSource.js**

- Line 100: `const functionName = ''; // TODO: Parse function name from sourceContent.`

**packages/react-devtools-shared/src/utils.js**

- Line 1270: `TODO: Chrome will use the basepath to create a Resource URL.`

### `react-devtools-shell` (10 TODOs)

**packages/react-devtools-shell/src/app/InspectableElements/InspectableElements.js**

- Line 25: `TODO Add Immutable JS example`

**packages/react-devtools-shell/src/app/devtools.js**

- Line 13: `TODO (Webpack 5) Hoepfully we can remove this once we upgrade to Webpack 5.`
- Line 57: `TODO (Webpack 5) Hopefully we can remove this prop after the Webpack 5 migration.`

**packages/react-devtools-shell/src/e2e-regression/devtools.js**

- Line 11: `TODO (Webpack 5) Hoepfully we can remove this once we upgrade to Webpack 5.`
- Line 14: `TODO (Webpack 5) Hopefully we can remove this prop after the Webpack 5 migration.`

**packages/react-devtools-shell/src/e2e/app.js**

- Line 12: `TODO We may want to parameterize this app`

**packages/react-devtools-shell/src/e2e/devtools.js**

- Line 19: `TODO (Webpack 5) Hoepfully we can remove this once we upgrade to Webpack 5.`
- Line 22: `TODO (Webpack 5) Hopefully we can remove this prop after the Webpack 5 migration.`

**packages/react-devtools-shell/src/perf-regression/devtools.js**

- Line 10: `TODO (Webpack 5) Hoepfully we can remove this once we upgrade to Webpack 5.`
- Line 13: `TODO (Webpack 5) Hopefully we can remove this prop after the Webpack 5 migration.`

### `react-devtools-timeline` (13 TODOs)

**packages/react-devtools-timeline/src/CanvasPage.js**

- Line 487: `TODO It would be nice to remove this call for performance reasons.`

**packages/react-devtools-timeline/src/Timeline.js**

- Line 77: `TODO (timeline) Support multiple renderers.`

**packages/react-devtools-timeline/src/content-views/NetworkMeasuresView.js**

- Line 36: `const HEIGHT = SUSPENSE_EVENT_HEIGHT; // TODO Constant name`

**packages/react-devtools-timeline/src/content-views/constants.js**

- Line 34: `TODO Replace this with "export let" vars`

**packages/react-devtools-timeline/src/content-views/utils/moduleFilters.js**

- Line 54: `$FlowFixMe[invalid-compare] -- TODO: Revealed when adding types to error-stack-parser`

**packages/react-devtools-timeline/src/import-worker/preprocessData.js**

- Line 577: `TODO (timeline) Maybe we should calculate depth in post,`
- Line 790: `TODO: Begin user timing measure`
- Line 792: `TODO: End user timing measure`
- Line 966: `const profile = parsedData.profiles[0]; // TODO: Choose the main CPU thread only`
- Line 1059: `TODO: Remove assumption that there'll only be 1 'Profile' event. If this`

**packages/react-devtools-timeline/src/view-base/vertical-scroll-overflow/VerticalScrollBarView.js**

- Line 120: `TODO Use real color`
- Line 124: `TODO Use real color`
- Line 133: `TODO Use real color`

### `react-dom` (15 TODOs)

**packages/react-dom/src/client/ReactDOMClientFB.js**

- Line 84: `TODO: pass ReactDOM portal implementation as third argument`
- Line 134: `TODO: Remove this once callers migrate to alternatives.`

**packages/react-dom/src/client/ReactDOMRootFB.js**

- Line 247: `TODO(luna) Support hydration later`

**packages/react-dom/src/server/ReactDOMFizzServerBrowser.js**

- Line 70: `TODO: Move to sub-classing ReadableStream.`
- Line 102: `TODO: Move to sub-classing ReadableStream.`
- Line 193: `TODO: Move to sub-classing ReadableStream.`

**packages/react-dom/src/server/ReactDOMFizzServerBun.js**

- Line 59: `TODO: Move to sub-classing ReadableStream.`
- Line 92: `TODO: Move to sub-classing ReadableStream.`

**packages/react-dom/src/server/ReactDOMFizzServerEdge.js**

- Line 70: `TODO: Move to sub-classing ReadableStream.`
- Line 102: `TODO: Move to sub-classing ReadableStream.`
- Line 193: `TODO: Move to sub-classing ReadableStream.`

**packages/react-dom/src/server/ReactDOMFizzServerNode.js**

- Line 197: `TODO: Move to sub-classing ReadableStream.`
- Line 239: `TODO: Move to sub-classing ReadableStream.`
- Line 397: `TODO: Move to sub-classing ReadableStream.`

**packages/react-dom/src/shared/ReactDOM.js**

- Line 65: `TODO: pass ReactDOM portal implementation as third argument`

### `react-dom-bindings` (136 TODOs)

**packages/react-dom-bindings/src/client/ReactDOMComponent.js**

- Line 258: `TODO: If Fizz starts applying a prefix to this name, we need to consider that.`
- Line 377: `TODO: Only do this for the relevant Safaris maybe?`
- Line 423: `TODO: aria-label is a very common prop but allows booleans so is not like the others`
- Line 536: `TODO: Consider moving these special cases to the form, input and button tags.`
- Line 606: `TODO: This cast may not be sound for SVG, MathML or custom elements.`
- Line 676: `TODO: `ref` is pretty common, should we move it up?`
- Line 933: `TODO: We shouldn't actually set this attribute, because we've already`
- Line 1052: `TODO: This cast may not be sound for SVG, MathML or custom elements.`
- Line 1098: `TODO: Make sure that we check isMounted before firing any of these events.`
- Line 1139: `TODO: Can we make this a DEV warning to avoid this deny list?`
- Line 1221: `TODO: Make sure we check if this is still unmounted or do any clean`
- Line 1267: `TODO: We don't actually have to fall through here because we set it`
- Line 1315: `TODO: Do we really need a special error message for this. It's also pretty blunt.`
- Line 1327: `TODO: Make sure we check if this is still unmounted or do any clean`
- Line 1345: `TODO: Remove support for selected on option.`
- Line 1426: `TODO: Can we make this a DEV warning to avoid this deny list?`
- Line 1675: `TODO: Move special case in here from setProp.`
- Line 1714: `TODO: Just move the special case in here from setProp.`
- Line 1752: `TODO: This doesn't actually do anything if it updates.`
- Line 1786: `TODO: This doesn't actually do anything if it updates.`
- Line 1791: `TODO: Do we really need a special error message for this. It's also pretty blunt.`
- Line 1825: `TODO: Remove support for selected on option.`
- Line 1848: `TODO: Remove support for selected on option.`
- Line 1901: `TODO: Can we make this a DEV warning to avoid this deny list?`
- Line 2000: `TODO: The rest of the aliases.`
- Line 2027: `TODO: We should use the original prop value here if it is equivalent.`
- Line 2028: `TODO: We could use the original client capitalization if the equivalent`
- Line 2075: `TODO: Should we just ignore any style if the style as been manipulated?`
- Line 2612: `case 'checked': // TODO: Only ignore them on controlled tags.`
- Line 3113: `TODO: Make sure that we check isMounted before firing any of these events.`
- Line 3159: `TODO: Make sure we check if this is still unmounted or do any clean`
- Line 3166: `TODO: Consider not doing this for input and textarea.`
- Line 3199: `TODO: Make sure we check if this is still unmounted or do any clean`
- Line 3221: `TODO: Warn if there is more than a single textNode as a child.`
- Line 3222: `TODO: Should we use domElement.firstChild.nodeValue to compare?`
- Line 3258: `TODO: This cast may not be sound for SVG, MathML or custom elements.`
- Line 3279: `TODO: Only ignore them on controlled tags.`

**packages/react-dom-bindings/src/client/ReactDOMComponentTree.js**

- Line 83: `TODO: This function is only called on host components. I don't think all of`

**packages/react-dom-bindings/src/client/ReactDOMInput.js**

- Line 10: `TODO: direct imports like some-package/src/* are bad. Fix me.`
- Line 185: `TODO: Should really update input value tracking for the whole radio`
- Line 299: `TODO: This 'function' or 'symbol' check isn't replicated in other places`
- Line 362: `TODO: This 'function' or 'symbol' check isn't replicated in other places`

**packages/react-dom-bindings/src/client/ReactDOMOption.js**

- Line 55: `TODO: Remove support for `selected` in <option>.`

**packages/react-dom-bindings/src/client/ReactDOMSelect.js**

- Line 10: `TODO: direct imports like some-package/src/* are bad. Fix me.`

**packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js**

- Line 186: `src?: string | Blob | MediaSource | MediaStream, // TODO: Response`
- Line 494: `TODO: take namespace into account when validating.`
- Line 625: `TODO: Once we have the ability to avoid cloning the root, suggest an absolutely`
- Line 822: `: scheduleTimeout; // TODO: Determine the best fallback here.`
- Line 878: `TODO: We could maybe detect if load hasn't fired yet and if so reuse the URL.`
- Line 935: `TODO: Should we replay onLoad events?`
- Line 1070: `TODO: This cast may not be sound for SVG, MathML or custom elements.`
- Line 1233: `TODO: Warn, we didn't find the end comment boundary.`
- Line 1333: `TODO: Should we hide preamble contribution in this case?`
- Line 1347: `TODO: Does this work for all element types? What about MathML? Should we`
- Line 1746: `TODO: Ideally we'd adjust for the parent's rotate/scale. Otherwise when`
- Line 1967: `TODO: This might not be completely correct if the parent also has a transform.`
- Line 2099: `TODO: Use decode() instead of the load event here once the fix in`
- Line 2444: `TODO: If the "transform" was manually overridden on the pseudo`
- Line 2448: `TODO: If there's a CSS rule targeting translate on the pseudo element`
- Line 2487: `TODO: Reverse the reverse if the original direction is reverse.`
- Line 2501: `fill: 'both', // TODO: Should we preserve the fill instead?`
- Line 2521: `fill: 'both', // TODO: Should we preserve the fill instead?`
- Line 2592: `TODO: Consider interation count higher than 1.`
- Line 2602: `TODO: This is not really a sufficient detection because if the new`
- Line 2647: `TODO: If this has only an old state and no new state,`
- Line 2736: `TODO: Think of a feature detection for this instead.`
- Line 2830: `TODO: Get the owner document from the root container.`
- Line 2851: `TODO: Handle multiple child instances.`
- Line 2872: `TODO: Handle multiple child instances.`
- Line 3157: `TODO: When we have a parent element reference, we can skip traversal if the fragment's parent`
- Line 3165: `TODO: We can get the activeElement from the parent outside of the loop when we have a reference.`
- Line 4179: `TODO: take namespace into account when validating.`
- Line 4194: `TODO: Possibly defer this until the commit phase where all the events`
- Line 4298: `TODO: Warn, we didn't find the end comment boundary.`
- Line 5530: `TODO: `style` does not have loading state for tracking insertions. I`
- Line 5631: `TODO: This is a bit of a code smell. Consider refactoring how`
- Line 6105: `TODO: Allow sync lanes to suspend too with an opt-in.`
- Line 6341: `TODO: Figure out what the browser engines do during initial page load and`

**packages/react-dom-bindings/src/client/validateDOMNesting.js**

- Line 186: `TODO: Distinguish by namespace here -- for <title>, including it here`

**packages/react-dom-bindings/src/events/DOMPluginEventSystem.js**

- Line 92: `TODO: remove top-level side effect.`
- Line 111: `TODO: we should remove the concept of a "SimpleEventPlugin".`
- Line 521: `TODO: There are too many combinations here. Consolidate them.`
- Line 883: `TODO: If this is a HostRoot we might want to bail out.`

**packages/react-dom-bindings/src/events/ReactDOMEventListener.js**

- Line 68: `TODO: can we stop exporting these?`
- Line 251: `TODO: Warn if _enabled is false.`
- Line 269: `TODO: If this is the first discrete event in the queue. Schedule an increased`
- Line 275: `TODO: Warn.`
- Line 282: `TODO: If this is the first discrete event in the queue. Schedule an increased`
- Line 288: `TODO: Warn.`
- Line 404: `TODO: Handle LowSchedulerPriority, somehow. Maybe the same lane as hydration.`

**packages/react-dom-bindings/src/events/ReactDOMEventReplaying.js**

- Line 61: `TODO: Upgrade this definition once we're on a newer version of Flow that`
- Line 314: `TODO: This function shares a lot of logic with findInstanceBlockingEvent.`

**packages/react-dom-bindings/src/events/ReactDOMUpdateBatching.js**

- Line 37: `TODO: Restore state in the microtask, after the discrete updates flush,`
- Line 39: `@TODO Should move to flushSyncWork once legacy mode is removed but since this flushSync`
- Line 61: `TODO: Replace with flushSync`

**packages/react-dom-bindings/src/events/plugins/EnterLeaveEventPlugin.js**

- Line 87: `TODO: why is this nullable in the types but we read from it?`
- Line 92: `TODO: Figure out why `ownerDocument` is sometimes undefined in IE8.`

**packages/react-dom-bindings/src/events/plugins/FormActionEventPlugin.js**

- Line 122: `TODO: Consider splitting up startHostTransition into two separate`

**packages/react-dom-bindings/src/events/plugins/SimpleEventPlugin.js**

- Line 76: `TODO: Fixed in https://bugzilla.mozilla.org/show_bug.cgi?id=968056. Can`
- Line 101: `TODO: Fixed in https://phabricator.services.mozilla.com/D26793. Can`
- Line 112: `TODO: Disabled elements should not respond to mouse events`
- Line 181: `TODO: this cast may not make sense for events like`
- Line 205: `TODO: ideally, we'd eventually add all events from`

**packages/react-dom-bindings/src/server/ReactFizzConfigDOM.js**

- Line 705: `@TODO add bootstrap script to implicit preloads`
- Line 1168: `TODO: Make this deterministic.`
- Line 1230: `TODO: We used to set empty string as a style with an empty value. Does that ever make sense?`
- Line 1315: `TODO: Make this deterministic.`
- Line 1393: `TODO: Should this be some kind of recoverable error?`
- Line 1540: `TODO: aria-label is a very common prop but allows booleans so is not like the others`
- Line 1599: `TODO: Consider only special casing these for each tag.`
- Line 1883: `TODO: Move these to RenderState so that we warn for every request.`
- Line 1963: `TODO: Remove this special case after the general optimization is in place.`
- Line 2031: `TODO: Remove this special case after the general optimization is in place.`
- Line 2080: `TODO: This doesn't really make sense for select since it can't use the controlled`
- Line 2158: `TODO: Remove support for `selected` in <option>.`
- Line 2420: `TODO: Remove this special case after the general optimization is in place.`
- Line 2659: `TODO: Remove this special case after the general optimization is in place.`
- Line 2729: `TODO (yungsters): Remove support for children content in <textarea>.`
- Line 2749: `TODO: remove the coercion and the DEV check below because it will`
- Line 3006: `@TODO refactor text separators so we don't have to defensively add`
- Line 3971: `TODO: Remove this special case after the general optimization is in place.`
- Line 4041: `TODO: ViewTransition attributes gets observed by the Custom Element which is a bit sketchy.`
- Line 4095: `TODO: This doesn't deal with the case where the child is an array`
- Line 4382: `TODO: Instead of repeating this switch we could try to pass a flag from above.`
- Line 4773: `TODO: For the rest of these, there will be extra wrapper nodes that never`

**packages/react-dom-bindings/src/server/fizz-instruction-set/ReactDOMFizzInlineFormReplaying.js**

- Line 3: `TODO: Export a helper function that throws the error from javascript URLs instead.`

**packages/react-dom-bindings/src/server/fizz-instruction-set/ReactDOMFizzInstructionSetShared.js**

- Line 26: `TODO: Symbols that are referenced outside this module use dynamic accessor`
- Line 50: `TODO: We could avoid this if we never emitted suspense boundaries in fallback trees.`
- Line 128: `TODO: We don't have a prefix to pick from here but maybe we don't need it`
- Line 182: `TODO: Should we skip it if it's out of viewport? It's possible that it gets`
- Line 184: `TODO: There's a another case where an inner boundary is inside a fallback that`
- Line 257: `TODO: Bail out if we can`
- Line 279: `TODO: Consider marking shouldStartViewTransition if we found any images.`
- Line 305: `TODO: Use decode() instead of the load event here once the fix in`
- Line 331: `types: [], // TODO: Add a hard coded type for Suspense reveals.`

**packages/react-dom-bindings/src/shared/isUnitlessNumber.js**

- Line 59: `'MozBoxFlex', // TODO: Remove these since they shouldn't be used in modern code`

### `react-native-renderer` (41 TODOs)

**packages/react-native-renderer/index.js**

- Line 15: `TODO: Delete the legacy renderer, only Fabric is used now.`

**packages/react-native-renderer/src/ReactFabric.js**

- Line 122: `TODO: these defaults are for backwards compatibility.`
- Line 151: `TODO (bvaughn): If we decide to keep the wrapper component,`
- Line 182: `TODO: Is it safe to reset this now or should I wait since this unmount could be deferred?`
- Line 223: `TODO (T47576999): Delete this once it's no longer called from native code.`

**packages/react-native-renderer/src/ReactFiberConfigFabric.js**

- Line 75: `export {default as rendererVersion} from 'shared/ReactVersion'; // TODO: Consider exporting the react-native version.`
- Line 152: `TODO: Remove this conditional once all changes have propagated.`
- Line 282: `TODO: If this is an offscreen host container, we should reuse the`
- Line 377: `TODO (bvaughn) Revisit this decision.`
- Line 465: `TODO: If the event handlers have changed, we need to update the current props`

**packages/react-native-renderer/src/ReactFiberConfigNative.js**

- Line 49: `export {default as rendererVersion} from 'shared/ReactVersion'; // TODO: Consider exporting the react-native version.`
- Line 334: `TODO (bvaughn) Revisit this decision.`
- Line 514: `TODO (bvaughn): Remove this check when...`
- Line 740: `TODO Implement this for React Native`

**packages/react-native-renderer/src/ReactNativeAttributePayload.js**

- Line 453: `TODO: Fast path`
- Line 466: `TODO: Fast path`

**packages/react-native-renderer/src/ReactNativeBridgeEventPlugin.js**

- Line 59: `TODO: If this is a HostRoot we might want to bail out.`

**packages/react-native-renderer/src/ReactNativeEventEmitter.js**

- Line 56: `TODO: Pool all of this.`
- Line 197: `TODO: Dispatch multiple changed touches in one event. The bubble path`

**packages/react-native-renderer/src/ReactNativeFiberInspector.js**

- Line 154: `TODO: Traverse Server Components owners.`

**packages/react-native-renderer/src/ReactNativeInjectionShared.js**

- Line 14: `TODO: require this in packager, not in React #10932517`

**packages/react-native-renderer/src/ReactNativeRenderer.js**

- Line 29: `TODO: direct imports like some-package/src/* are bad. Fix me.`
- Line 133: `TODO: these defaults are for backwards compatibility.`
- Line 156: `TODO (bvaughn): If we decide to keep the wrapper component,`
- Line 181: `TODO: Is it safe to reset this now or should I wait since this unmount could be deferred?`

**packages/react-native-renderer/src/ReactNativeTypes.js**

- Line 13: `$FlowFixMe[nonstrict-import] TODO(@rubennorte)`
- Line 15: `$FlowFixMe[nonstrict-import] TODO(@rubennorte)`
- Line 17: `$FlowFixMe[nonstrict-import] TODO(@rubennorte)`
- Line 19: `$FlowFixMe[nonstrict-import] TODO(@rubennorte)`

**packages/react-native-renderer/src/__mocks__/react-native/Libraries/ReactPrivate/ReactNativePrivateInitializeCore.js**

- Line 14: `TODO #10932517: Move all initialization callers back into react-native`

**packages/react-native-renderer/src/__mocks__/react-native/Libraries/ReactPrivate/TextInputState.js**

- Line 11: `TODO: Should this move into the components themselves? E.g. focusable`

**packages/react-native-renderer/src/__mocks__/react-native/Libraries/ReactPrivate/deepFreezeAndThrowOnMutationInDev.js**

- Line 10: `TODO: move into react or fbjs`

**packages/react-native-renderer/src/__mocks__/react-native/Libraries/ReactPrivate/flattenStyle.js**

- Line 10: `TODO: Move flattenStyle into react`

**packages/react-native-renderer/src/legacy-events/EventPluginUtils.js**

- Line 77: `TODO: Make sure this error gets logged somehow.`

**packages/react-native-renderer/src/legacy-events/ResponderEventPlugin.js**

- Line 79: `TODO: This shouldn't bubble.`
- Line 94: `TODO: This shouldn't bubble.`
- Line 160: `TODO: If this is a HostRoot we might want to bail out.`
- Line 381: `TODO:`
- Line 550: `TODO: stop one short of the current responder.`

**packages/react-native-renderer/src/legacy-events/ResponderTouchHistoryStore.js**

- Line 58: `TODO (evv): rename timeStamp to timestamp in internal code`
- Line 63: `TODO: Instead of making gestures recompute filtered velocity, we could`

### `react-noop-renderer` (4 TODOs)

**packages/react-noop-renderer/src/ReactNoop.js**

- Line 54: `TODO: Remove this after callers migrate to alternatives.`

**packages/react-noop-renderer/src/ReactNoopPersistent.js**

- Line 55: `TODO: Remove this once callers migrate to alternatives.`

**packages/react-noop-renderer/src/createReactNoop.js**

- Line 1155: `TODO: Turn this on once tests are fixed`
- Line 1222: `TODO: Replace ReactNoop.render with createRoot + root.render`

### `react-reconciler` (328 TODOs)

**packages/react-reconciler/src/ReactChildFiber.js**

- Line 292: `TODO: This is a temporary, intermediate step. Now that enableRefAsProp is on,`
- Line 296: `TODO: With enableRefAsProp now rolled out, we shouldn't use the `ref` field. We`
- Line 457: `TODO: For the shouldClone case, this could be micro-optimized a bit by`
- Line 1219: `TODO: This breaks on empty slots like null children. That's`
- Line 1247: `TODO: Move out of the loop. This only happens for the first run.`
- Line 1250: `TODO: Defer siblings if we're not at the right index for this slot.`
- Line 1288: `TODO: Move out of the loop. This only happens for the first run.`
- Line 1521: `TODO: This breaks on empty slots like null children. That's`
- Line 1549: `TODO: Move out of the loop. This only happens for the first run.`
- Line 1552: `TODO: Defer siblings if we're not at the right index for this slot.`
- Line 1590: `TODO: Move out of the loop. This only happens for the first run.`
- Line 1706: `TODO: If key === null and child.key === null, then this only applies to`
- Line 1811: `TODO: If key === null and child.key === null, then this only applies to`
- Line 2220: `TODO: Technically we should warn for nested arrays inside the`

**packages/react-reconciler/src/ReactCurrentFiber.js**

- Line 39: `TODO: The above comment is not actually true. We might be`

**packages/react-reconciler/src/ReactFiber.js**

- Line 133: `TODO: Consider warning about bad polyfills`
- Line 499: `TODO: Blocks don't exist anymore. Do we still need this?`
- Line 560: `TODO: Get rid of this helper. Only createFiberFromElement should exist.`

**packages/react-reconciler/src/ReactFiberAct.js**

- Line 52: `TODO: Include link to relevant documentation page.`

**packages/react-reconciler/src/ReactFiberApplyGesture.js**

- Line 181: `TODO: Since the deleted instance already has layout we could`
- Line 227: `TODO: Since the deleted instance already has layout we could`
- Line 316: `TODO: Ideally we could determine if this exit is in the viewport and`
- Line 441: `TODO: Hoistables should get optimistically inserted and then removed.`
- Line 519: `TODO: Consider what should happen to Portals. For now we exclude them.`
- Line 542: `TODO: If this was already cloned by a previous pass we can reuse those clones.`
- Line 624: `TODO: We may need to transfer some DOM state such as scroll position`
- Line 626: `TODO: If there's a manual view-transition-name inside the clone we`
- Line 661: `TODO: Consider what should happen to Portals. For now we exclude them.`
- Line 670: `TODO: If this is visible but detached it should still be cloned.`
- Line 685: `TODO: If this was already cloned by a previous pass we can reuse those clones.`
- Line 691: `TODO: Use some other temporary state to track this.`
- Line 698: `TODO: Mark the name and find a pair.`
- Line 812: `TODO: Hoistables should get optimistically inserted and then removed.`
- Line 940: `TODO: Consider what should happen to Portals. For now we exclude them.`
- Line 949: `TODO: If this is visible but detached it should still be cloned.`
- Line 976: `TODO: If this was already cloned by a previous pass we can reuse those clones.`
- Line 983: `TODO: Mark the name and find a pair.`
- Line 1050: `TODO: Find a pair`
- Line 1053: `TODO: Check if this is a hidden Offscreen or a Portal.`
- Line 1138: `TODO: Consider what should happen to Portals. For now we exclude them.`
- Line 1192: `TODO: If this doesn't end up canceled, because a parent animates,`
- Line 1301: `TODO: Consider what should happen to Portals. For now we exclude them.`

**packages/react-reconciler/src/ReactFiberBeginWork.js**

- Line 411: `TODO: current can be non-null here even if the component`
- Line 545: `TODO: current can be non-null here even if the component`
- Line 587: `TODO: Move the reset at in beginWork out of the common path so that`
- Line 691: `TODO: Consider how Offscreen should work with transitions in the future`
- Line 741: `TODO: Consider if and how Offscreen pre-rendering should`
- Line 1001: `TODO: Factoring is a little weird, since we check this right below, too.`
- Line 1290: `TODO: (luna) Only update the tracing marker if it's newly rendered or it's name changed.`
- Line 1381: `TODO: Check props.ref instead of fiber.ref when enableRefAsProp is on.`
- Line 1588: `TODO This way of resetting the error boundary state is a hack.`
- Line 1724: `TODO: Warn in a future release.`
- Line 1770: `TODO: Restructure so we never read values from the instance.`
- Line 2292: `TODO: Probably should inline this back`
- Line 2301: `TODO: For compatibility with offscreen prerendering, this should also check`
- Line 2332: `TODO: We could make this a per-subtree value instead of a global one.`
- Line 2479: `TODO: Transition Tracing is not yet implemented for CPU Suspense.`
- Line 2996: `TODO: Factoring is a little weird, since we check this right below, too.`
- Line 3054: `TODO: The Fizz runtime might still stream in completed HTML, out-of-`
- Line 3470: `TODO: If workInProgress.child is null, we can continue on the tail immediately.`
- Line 3502: `TODO: If workInProgress.child is null, we can continue on the tail immediately.`
- Line 3537: `TODO: We could fast path by just rendering the tail now.`
- Line 3635: `TODO: Consider unifying this with how the root works.`
- Line 3777: `TODO: Once we add back resuming, we should check if the children are`
- Line 4041: `TODO: We use `childLanes` as a heuristic for whether there is`
- Line 4101: `TODO: Probably should refactor `beginWork` to split the bailout`
- Line 4230: `TODO: This assumes that we're about to evaluate the component and process`

**packages/react-reconciler/src/ReactFiberCallUserSpace.js**

- Line 19: `TODO: Consider marking the whole bundle instead of these boundaries.`

**packages/react-reconciler/src/ReactFiberClassComponent.js**

- Line 1120: `TODO: In some cases, we'll end up checking if context has changed twice,`

**packages/react-reconciler/src/ReactFiberClassUpdateQueue.js**

- Line 472: `TODO: Once we support hooks inside useMemo (or an equivalent`
- Line 478: `TODO: Instead of the throwing the thenable directly, throw a`
- Line 528: `TODO: Pass `current` as argument`
- Line 549: `TODO: Don't need to accumulate this. Instead, we can remove renderLanes`

**packages/react-reconciler/src/ReactFiberCommitEffects.js**

- Line 347: `TODO: revisit this when we implement resuming.`
- Line 417: `TODO: revisit this when we implement resuming.`
- Line 497: `TODO: Check for LayoutStatic flag`
- Line 518: `TODO: I think this is now always non-null by the time it reaches the`
- Line 554: `TODO: revisit this when we implement resuming.`
- Line 592: `TODO: I think this is now always non-null by the time it reaches the`
- Line 640: `TODO: revisit this when we implement resuming.`
- Line 806: `TODO: We should move these warnings to happen during the render`

**packages/react-reconciler/src/ReactFiberCommitHostEffects.js**

- Line 326: `TODO: Find a more efficient way to do this.`

**packages/react-reconciler/src/ReactFiberCommitViewTransitions.js**

- Line 275: `TODO: This will lead to things unexpectedly having exit animations that normally`
- Line 308: `TODO: If this was part of a pair we will still run the onShare callback.`
- Line 312: `TODO: Should we still visit the children in case a named one was in the viewport?`
- Line 433: `TODO: Should we still visit the children in case a named one was in the viewport?`
- Line 531: `TODO: Use some other temporary state to track this.`

**packages/react-reconciler/src/ReactFiberCommitWork.js**

- Line 366: `TODO: We could optimize this by marking these with the Snapshot subtree flag in the render phase.`
- Line 376: `TODO: Should wrap this in flags check, too, as optimization`
- Line 397: `only applied to updates. TODO: Model this using only flags.`
- Line 405: `TODO: This should really unify with the switch in commitBeforeMutationEffectsOnFiber recursively.`
- Line 429: `only applied to updates. TODO: Model this using only flags.`
- Line 484: `TODO: Move this out of the hot path using a dedicated effect tag.`
- Line 485: `TODO: This should consider Offscreen in general and not just SuspenseComponent.`
- Line 550: `TODO: This walks the tree that we might continue walking anyway.`
- Line 576: `TODO (effects) It would be nice to avoid calling doesFiberContain()`
- Line 659: `@TODO move this to the mutation phase. The reason it isn't there yet`
- Line 696: `TODO: Should this fire inside an offscreen tree? Or should it wait to`
- Line 964: `TODO: Refactor this code. Is there a way to move this code to`
- Line 1350: `TODO: Move to `commitPassiveUnmountInsideDeletedTreeOnFiber` instead.`
- Line 1356: `TODO: Update these during the whole mutation phase, not just during`
- Line 1376: `still need to keep traversing to unmount effects, refs, and cWU. TODO: We`
- Line 1384: `TODO: Instead of searching up the fiber return path on every deletion, we`
- Line 1455: `TODO: Use a static flag to skip trees that don't have unmount effects`
- Line 1468: `TODO: Delete this Hook once new DevTools ships everywhere. No longer needed.`
- Line 1664: `TODO: Use a commitHookInsertionUnmountEffects wrapper to record timings.`
- Line 1722: `TODO: If the tree is hidden, in most cases we should be able to skip`
- Line 1813: `TODO: Delete this feature. It's not properly covered by DEV features.`
- Line 1847: `TODO: Delete this feature. It's not properly covered by DEV features.`
- Line 1882: `TODO: Delete this feature. It's not properly covered by DEV features.`
- Line 1901: `TODO: Unify the interface for the retry cache so we don't have to switch`
- Line 1965: `TODO: Use an effect tag.`
- Line 2054: `TODO: Use a commitHookInsertionUnmountEffects wrapper to record timings.`
- Line 2196: `TODO: ContentReset gets cleared by the children during the commit`
- Line 2418: `TODO: We should mark a flag on the Suspense fiber itself, rather than`
- Line 2570: `TODO: Move to passive phase`
- Line 2639: `TODO: This is a temporary solution that allowed us to transition away`
- Line 2727: `TODO: findDOMNode doesn't rely on this any more but isMounted does`
- Line 2906: `TODO: If this doesn't end up canceled, because a parent animates,`
- Line 2975: `TODO (Offscreen) Check: flags & LayoutStatic`
- Line 2985: `TODO (Offscreen) Check: flags & RefStatic`
- Line 3002: `TODO (Offscreen) Check: flags & RefStatic`
- Line 3009: `TODO (Offscreen) Check: flags & RefStatic`
- Line 3078: `TODO (Offscreen) Check: subtreeflags & (RefStatic | LayoutStatic)`
- Line 3110: `TODO: Check flags & LayoutStatic`
- Line 3130: `TODO: Check flags & RefStatic`
- Line 3146: `@TODO move this to the mutation phase. The reason it isn't there yet`
- Line 3156: `TODO: Enable HostText for RN`
- Line 3174: `TODO: Check flags & Ref`
- Line 3179: `TODO: Figure out how Profiler updates should work with Offscreen`
- Line 3222: `TODO: Delete this feature.`
- Line 3235: `TODO: Delete this feature.`
- Line 3252: `TODO: Check flags & Ref`
- Line 3325: `TODO (Offscreen) Check: flags & (RefStatic | LayoutStatic)`
- Line 3373: `TODO: Pre-rendering should not be counted as part of a transition. We`
- Line 3427: `TODO: Refactor this into an if/else branch`
- Line 3503: `TODO: We could optimize this by marking these with the Passive subtree flag in the render phase.`
- Line 3643: `TODO: The captured values are all hidden inside the updater/callback closures so`
- Line 3924: `TODO: Pass `current` as argument to this function`
- Line 4061: `TODO: Pass `current` as argument to this function`
- Line 4185: `TODO (Offscreen) Check: flags & (RefStatic | LayoutStatic)`
- Line 4266: `TODO: Check for PassiveStatic flag`
- Line 4288: `TODO: Pass `current` as argument to this function`
- Line 4361: `TODO: Pass `current` as argument to this function`
- Line 4377: `TODO: Pass `current` as argument to this function`
- Line 4448: `TODO: Add special flag for atomic effects`
- Line 4526: `TODO: Pass `current` as argument to this function`
- Line 4542: `TODO: Pass `current` as argument to this function`
- Line 4635: `TODO: Allow sync lanes to suspend too with an opt-in.`
- Line 4656: `TODO: Allow sync lanes to suspend too with an opt-in.`
- Line 4790: `TODO: Convert this to use recursion`
- Line 4817: `TODO: Split PassiveMask into separate masks for mount and unmount?`
- Line 4887: `TODO: Add option or heuristic to delay before disconnecting the`
- Line 4956: `TODO: Convert this to use recursion`
- Line 4987: `TODO: Check PassiveStatic flag`
- Line 5005: `TODO: Check PassiveStatic flag`
- Line 5064: `TODO: Check if fiber has a PassiveStatic flag`
- Line 5068: `TODO: Only traverse subtree if it has a PassiveStatic flag.`
- Line 5126: `TODO: run passive unmount effects when unmounting a root.`

**packages/react-reconciler/src/ReactFiberCompleteWork.js**

- Line 226: `TODO: If we move the `doesRequireClone` call after `bubbleProperties``
- Line 546: `TODO: This should ideally move to begin phase, but currently the instance is`
- Line 588: `@TODO we should probably do the preload in begin work`
- Line 637: `TODO: Move to passive phase`
- Line 650: `TODO: This check should probably be moved into claimNextRetryLane`
- Line 1196: `@TODO refactor this block to create the instance here in complete`
- Line 1387: `TODO: Move createInstance to beginWork and keep it on a context`
- Line 1393: `TODO: Move this and createInstance step into the beginPhase`
- Line 1415: `TODO: For persistent renderers, we should pass children as part`
- Line 1644: `TODO: Move to passive phase`
- Line 1872: `TODO: Consider storing the first of the new mount tail in the state so`
- Line 1882: `TODO: We can probably just avoid popping it instead and only`
- Line 1898: `TODO: While hydrating, we still let it suspend the parent. Tail mode hidden has broken`

**packages/react-reconciler/src/ReactFiberComponentStack.js**

- Line 44: `TODO: When we support Thenables as component types we should rename this.`
- Line 198: `TODO: Should we stash this somewhere for caching purposes?`

**packages/react-reconciler/src/ReactFiberConcurrentUpdates.js**

- Line 106: `TODO: We should probably move this to the "shared" queue instead.`
- Line 252: `TODO: We will detect and infinite update loop and throw even if this fiber`
- Line 265: `TODO: Consider adding a `root` backpointer on the update queue.`

**packages/react-reconciler/src/ReactFiberDevToolsHook.js**

- Line 15: `TODO: This import doesn't work because the DevTools depend on the DOM version of React`

**packages/react-reconciler/src/ReactFiberFlags.js**

- Line 99: `TODO: Only need to visit Deletions during BeforeMutation phase if an`
- Line 102: `: // TODO: The useEffectEvent hook uses the snapshot phase for clean up but it`
- Line 123: `TODO: Split into PassiveMountMask and PassiveUnmountMask`

**packages/react-reconciler/src/ReactFiberGestureScheduler.js**

- Line 157: `TODO: If we're currently rendering this gesture, we need to restart the render`
- Line 159: `TODO: We might want to pause the View Transition at this point since you should`
- Line 174: `TODO: Consider scheduling this in a task instead of synchronously inside the last cancellation.s`

**packages/react-reconciler/src/ReactFiberHiddenContext.js**

- Line 22: `TODO: Remove `renderLanes` context in favor of hidden context`
- Line 26: `TODO: Remove `subtreeLanes` context from work loop in favor of this one.`
- Line 31: `TODO: This isn't being used yet, but it's intended to replace the`

**packages/react-reconciler/src/ReactFiberHooks.js**

- Line 277: `TODO: Maybe there's some way to consolidate this with`
- Line 539: `TODO Warn if no hooks are used at all during mount, then some are used during update.`
- Line 910: `TODO: Don't need to reset the flags here, because they're reset in the`
- Line 1112: `TODO: Theoretically this logic only needs to go into the rerender`
- Line 1237: `TODO: consider warning or throwing here`
- Line 1425: `TODO: Don't need to accumulate this. Instead, we can remove`
- Line 1505: `TODO: Don't need to accumulate this. Instead, we can remove`
- Line 1545: `TODO: Once we support hooks inside useMemo (or an equivalent`
- Line 1551: `TODO: Instead of the throwing the thenable directly, throw a`
- Line 1622: `TODO: Not sure if this is the desired semantics, but it's what we`
- Line 2381: `TODO: Typing this "correctly" results in recursion limit errors`
- Line 2841: `TODO: If deps are provided, should we skip comparing the ref itself?`
- Line 2875: `TODO: If deps are provided, should we skip comparing the ref itself?`
- Line 3265: `TODO: `startTransition` both sets the pending state and dispatches`
- Line 3358: `TODO: Theoretically, requestFormReset is still useful even for`
- Line 3383: `TODO: We should really stash the Queue somewhere stateful`
- Line 3453: `TODO: In Fizz, id generation is specific to each server config. Maybe we`
- Line 3507: `TODO: Does Cache work in legacy mode? Should decide and write a test.`
- Line 3508: `TODO: Consider warning if the refresh is at discrete priority, or if we`
- Line 3525: `TODO: If a refresh never commits, the new cache created here must be`
- Line 3552: `TODO: Warn if unmounted?`
- Line 3676: `TODO: Do we still need to entangle transitions in this case?`
- Line 3838: `TODO: Move to ReactFiberConcurrentUpdates?`

**packages/react-reconciler/src/ReactFiberHotReloading.js**

- Line 175: `TODO: if it was but can no longer be simple,`

**packages/react-reconciler/src/ReactFiberHydrationContext.js**

- Line 530: `TODO: As an optimization, Fizz should only emit these markers if form`
- Line 618: `TODO: What if it's a SuspenseInstance?`

**packages/react-reconciler/src/ReactFiberLane.js**

- Line 14: `TODO: Ideally these types would be opaque but that doesn't work well with`
- Line 300: `TODO: Idle isn't really used anywhere, and the thinking around`
- Line 326: `TODO: Consider warning in this path if a fallback timer is not scheduled.`
- Line 447: `TODO: Reconsider this. The counter-argument is that the partial work`
- Line 512: `TODO: Retries should be allowed to expire if they are CPU bound for`
- Line 541: `TODO: This gets called every time we yield. We can optimize by storing`
- Line 553: `TODO: We should be able to replace this with upgradePendingLanesToSync`
- Line 557: `TODO: Write a test for this`
- Line 622: `TODO: Should hydration lanes be included here? This function is only`
- Line 832: `TODO: We really only need to unsuspend only lanes that are in the`
- Line 853: `TODO: Split this into separate functions for marking the root at the end of`
- Line 1004: `TODO: Now that there is a reserved set of transition lanes that are used`
- Line 1096: `TODO: This is not coherent but that's beacuse the unification is not coherent.`
- Line 1103: `TODO: This should move into the caller to decide whether giving up is valid.`

**packages/react-reconciler/src/ReactFiberLegacyContext.js**

- Line 178: `TODO (bvaughn) Replace this behavior with an invariant() in the future.`

**packages/react-reconciler/src/ReactFiberNewContext.js**

- Line 196: `TODO: This path is only used by Cache components. Update`

**packages/react-reconciler/src/ReactFiberOffscreenComponent.js**

- Line 25: `TODO: Pick an API before exposing the Offscreen type. I've chosen an enum`
- Line 38: `TODO: This doesn't do anything, yet. It's always NoLanes. But eventually it`

**packages/react-reconciler/src/ReactFiberPerformanceTrack.js**

- Line 396: `TODO: Ideally we should instead, store the failed fibers and log the`
- Line 601: `TODO: Considering adding these to a queue and only logging them if we commit.`
- Line 974: `TODO: Ideally this would use the debugTask of the startTransition call perhaps.`
- Line 1363: `TODO: Include the exact reason and URLs of what resources suspended.`
- Line 1364: `TODO: This might also be Suspended while waiting on a View Transition.`
- Line 1402: `TODO: Include the exact reason and URLs of what resources suspended.`
- Line 1403: `TODO: This might also be Suspended while waiting on a View Transition.`

**packages/react-reconciler/src/ReactFiberReconciler.js**

- Line 240: `TODO: Remove `concurrentUpdatesByDefaultOverride`. It is now ignored.`
- Line 284: `TODO: Remove `callback` when we delete legacy mode.`
- Line 290: `TODO: Remove `concurrentUpdatesByDefaultOverride`. It is now ignored.`
- Line 331: `TODO: Move this to FiberRoot constructor`

**packages/react-reconciler/src/ReactFiberRoot.js**

- Line 142: `TODO: This varies by each renderer.`
- Line 164: `TODO: We have several of these arguments that are conceptually part of the`

**packages/react-reconciler/src/ReactFiberRootScheduler.js**

- Line 191: `TODO: Is this overly defensive? The callers must check the execution`
- Line 534: `TODO: This relies on the commit eventually calling ensureRootIsScheduled which`
- Line 561: `TODO: We already called getNextLanes when we scheduled the callback; we`
- Line 586: `TODO: We only check `didTimeout` defensively, to account for a Scheduler`
- Line 663: `TODO: Can we land supportsMicrotasks? Which environments don't support it?`
- Line 700: `TODO: Make this non-nullable. Requires a tweak to useOptimistic.`

**packages/react-reconciler/src/ReactFiberSuspenseContext.js**

- Line 44: `TODO: Pass as argument`
- Line 85: `TODO: If the parent Suspense handler already suspended, there's no reason`
- Line 115: `TODO: We can avoid needing to push here by by forking popSuspenseHandler`
- Line 129: `TODO: We can avoid needing to push here by by forking popSuspenseHandler`
- Line 163: `TODO: Move to a separate module? We may change the SuspenseList`

**packages/react-reconciler/src/ReactFiberThenable.js**

- Line 75: `TODO: It would be better to refactor throwException into multiple functions`
- Line 144: `TODO: This warning should link to a corresponding docs page.`
- Line 227: `TODO: Remove this error in a future release. Other ways of handling`
- Line 292: `TODO: Factor the thenable check out of throwException`
- Line 359: `TODO: Another way to prevent SuspenseException from leaking into an async`

**packages/react-reconciler/src/ReactFiberThrow.js**

- Line 172: `TODO: Warn in strict mode if getDerivedStateFromError is`
- Line 358: `TODO: I think we can remove this, since we now use `DidCapture` in`
- Line 408: `TODO: Most of these checks are already performed when entering a`
- Line 423: `TODO: Theoretically we should be able to delete this branch.`
- Line 463: `TODO: Refactor throwException so that we don't have to do this type`
- Line 531: `TODO: Should we have different behavior for discrete updates? What`

**packages/react-reconciler/src/ReactFiberTracingMarkerComponent.js**

- Line 40: `TODO: Is there a way to not include the tag or name here?`
- Line 82: `TODO: Clone the suspense object so users can't modify it`

**packages/react-reconciler/src/ReactFiberTransition.js**

- Line 237: `are originally created (TODO: except during refreshes, until we implement`

**packages/react-reconciler/src/ReactFiberTransitionTypes.js**

- Line 21: `TODO: We should really store transitionTypes per lane in a LaneMap on`

**packages/react-reconciler/src/ReactFiberTreeContext.js**

- Line 74: `TODO: Use the unified fiber stack module instead of this local one?`

**packages/react-reconciler/src/ReactFiberTreeReflection.js**

- Line 57: `TODO: Check if this was a nested HostRoot when used with`
- Line 99: `TODO: Implement this on ActivityComponent.`

**packages/react-reconciler/src/ReactFiberUnwindWork.js**

- Line 123: `TODO: popHydrationState`

**packages/react-reconciler/src/ReactFiberWorkLoop.js**

- Line 517: `TODO: Think of a better name for this variable?`
- Line 893: `TODO: As an optimization, we shouldn't entangle the lanes at the root; we`
- Line 1060: `TODO: Make sure this doesn't override pings that happen while we've`
- Line 1154: `TODO: We should consider doing this whenever a sync lane is suspended,`
- Line 1176: `TODO: Consider always calling markRootSuspended immediately.`
- Line 1198: `TODO: It's possible that even a concurrent render may never have yielded`
- Line 1257: `TODO: Refactor the exit algorithm to be less confusing. Maybe`
- Line 1326: `TODO: I think what we should do is set ForceClientRender inside`
- Line 1399: `TODO: The fact that most of these branches are identical suggests that some`
- Line 1505: `TODO: Combine retry throttling with Suspensey commits. Right now they`
- Line 1568: `TODO: Combine retry throttling with Suspensey commits. Right now they run`
- Line 1573: `enableViewTransition && includesOnlyViewTransitionEligibleLanes(lanes); // TODO: Use a subtreeFlag to optimize.`
- Line 1796: `TODO: For historical reasons this flushes all sync work across all`
- Line 2300: `TODO: Suspending the work loop during the render phase is`
- Line 2415: `TODO: Once `use` has fully replaced the `throw promise` pattern, we should`
- Line 2436: `TODO: It's become increasingly clear that Retries and Offscreen are`
- Line 2525: `TODO: Consider aligning this better with the rest of the logic. Maybe`
- Line 2549: `TODO: We should probably always mark the root as suspended immediately`
- Line 2553: `TODO: Consider unwinding immediately, using the`
- Line 2587: `TODO: Over time, this function and renderRootConcurrent have become more`
- Line 2638: `TODO: For discrete and "default" updates (anything that's not`
- Line 2650: `TODO: I think we might not need to reset the stack here; we can`
- Line 2822: `TODO: Handle the case where the promise resolves synchronously.`
- Line 3127: `TODO: Consider moving this switch statement into that module. Also,`
- Line 3148: `TODO: Consider moving this switch statement into that module. Also,`
- Line 3331: `TODO: Consider calling `unwindWork` to pop the contexts.`
- Line 3443: `TODO: Once we stop prerendering siblings, instead of resetting the parent`
- Line 3449: `TODO: Once we stop prerendering siblings, we may be able to get rid of`
- Line 3502: `TODO: Might be better if `flushPassiveEffects` did not automatically`
- Line 3741: `TODO: Delete all other places that schedule the passive effect callback`
- Line 3820: `TODO: This is left over from the effect list implementation, where we had`
- Line 3912: `workInProgressUpdateTask, // TODO: Use a ViewTransition Task and this is not safe to read in this phase.`
- Line 4194: `TODO: This is part of the `componentDidCatch` implementation. Its purpose`
- Line 4288: `TODO: We can optimize this by not scheduling the callback earlier. Since we`
- Line 4643: `TODO: Merge flushPassiveEffectsImpl into this function. I believe they were only separate`
- Line 4686: `TODO: This is sometimes out of sync with pendingEffectsRoot.`
- Line 4814: `TODO: Move to commitPassiveMountEffects`
- Line 4991: `TODO: If we're rendering sync either due to Sync, Batched or expired,`
- Line 4993: `TODO: Attach different listeners depending on whether the listener was`
- Line 5010: `TODO: If this does happen during the render phase, we should throw`
- Line 5058: `TODO: Throw interruption when supported again.`
- Line 5084: `TODO: Assign this to `suspenseState.retryLane`? to avoid`
- Line 5088: `TODO: Special case idle priority?`
- Line 5251: `TODO (Offscreen) Handle manual mode.`
- Line 5290: `TODO: Is this runWithFiberInDEV needed since the other effect functions do it too?`
- Line 5305: `TODO (StrictEffects) Should we set a marker on the root if it contains strict effects`

**packages/react-reconciler/src/ReactInternalTypes.js**

- Line 230: `TODO: Can this be consolidated with timeoutHandle?`
- Line 262: `TODO: In Fizz, id generation is specific to each server config. Maybe we`
- Line 292: `transitionTypes: null | TransitionTypes, // TODO: Make this a LaneMap.`

**packages/react-reconciler/src/ReactPortal.js**

- Line 22: `TODO: figure out the API for cross-renderer implementation.`

**packages/react-reconciler/src/ReactProfilerTimer.js**

- Line 91: `TODO: This should really be one per Transition lane.`

**packages/react-reconciler/src/ReactTypeOfMode.js**

- Line 13: `TODO: Remove ConcurrentMode by reading from the root tag instead`
- Line 20: `TODO: Remove this when enableSuspenseyImages ship where it's always on.`

**packages/react-reconciler/src/clz32.js**

- Line 10: `TODO: This is pretty well supported by browsers. Maybe we can drop it.`

### `react-refresh` (4 TODOs)

**packages/react-refresh/src/ReactFreshBabelPlugin.js**

- Line 340: `TODO: We could use an arrow here to be more compact.`
- Line 424: `TODO: if there is no LHS, consider some other heuristic.`

**packages/react-refresh/src/ReactFreshRuntime.js**

- Line 222: `TODO: rename these fields to something more meaningful.`
- Line 570: `TODO: delete this after removing dependency in RN.`

### `react-server` (72 TODOs)

**packages/react-server/src/ReactFizzCallUserSpace.js**

- Line 13: `TODO: Consider marking the whole bundle instead of these boundaries.`

**packages/react-server/src/ReactFizzComponentStack.js**

- Line 83: `TODO: When we support Thenables as component types we should rename this.`
- Line 171: `TODO: Should we stash this somewhere for caching purposes?`

**packages/react-server/src/ReactFizzHooks.js**

- Line 638: `TODO: If the same permalink is passed to multiple useActionStates, and`

**packages/react-server/src/ReactFizzLegacyContext.js**

- Line 51: `TODO (bvaughn) Replace this behavior with an invariant() in the future.`

**packages/react-server/src/ReactFizzServer.js**

- Line 1525: `TODO: Call this directly instead of messing with saving and restoring contexts.`
- Line 1658: `TODO: This should be queued at a separate lower priority queue so that we only work`
- Line 1807: `TODO: This should be queued at a separate lower priority queue so that we only work`
- Line 1862: `TODO: Because we unconditionally call this, it will be called by finishedTask`
- Line 1970: `TODO: If this errors we should still continue with the next sibling.`
- Line 2118: `TODO: Support tail hidden/collapsed modes.`
- Line 2133: `TODO: We currently use the same id algorithm as regular nodes`
- Line 2160: `TODO: Update the task.children to be the iterator to avoid asking`
- Line 2172: `TODO: This is not great but I think it's inherent to the id`
- Line 2281: `const children = props.children; // TODO: Make this a Config for replaying.`
- Line 2947: `TODO: Delete in LegacyHidden. It's an unstable API only used in the`
- Line 3125: `TODO check remaining slots`
- Line 3317: `TODO: Figure out a cheaper place than this hot path to do this check.`
- Line 3357: `TODO: We should get the ref off the props object right before using`
- Line 3465: `TODO: This is not great but I think it's inherent to the id`
- Line 3491: `TODO: Update the task.node to be the iterator to avoid asking`
- Line 3503: `TODO: This is not great but I think it's inherent to the id`
- Line 3831: `TODO: If this errors we should still continue with the next sibling.`
- Line 4071: `TODO: We should really just remove the boundary from all parent paths too so`
- Line 4260: `TODO: Abort any undiscovered Suspense boundaries in the ReplayNode.`
- Line 5783: `TODO: Ideally the complete instruction would be in a single <script> tag.`
- Line 5871: `TODO: Count the size of the preamble chunks too.`
- Line 5952: `TODO: Here we'll emit data used by hydration.`

**packages/react-server/src/ReactFizzThenable.js**

- Line 211: `TODO: If this is used in error handlers, the ConsoleTask stack`

**packages/react-server/src/ReactFizzTreeContext.js**

- Line 154: `TODO: Math.clz32 is supported in Node 12+. Maybe we can drop the fallback.`

**packages/react-server/src/ReactFizzViewTransitionComponent.js**

- Line 34: `const activeTypes = null; // TODO: Support passing active types.`

**packages/react-server/src/ReactFlightCallUserSpace.js**

- Line 19: `TODO: Consider marking the whole bundle instead of these boundaries.`

**packages/react-server/src/ReactFlightReplyServer.js**

- Line 117: `TODO: This doesn't return a new Promise chain unlike the real .then`
- Line 1409: `TODO: Add return/throw as options for aborting.`
- Line 1411: `TODO: The iterator could inherit the AsyncIterator prototype which is not exposed as`
- Line 1526: `TODO: If it's a single shot iterator we can optimize memory by cleaning up the buffer after`

**packages/react-server/src/ReactFlightServer.js**

- Line 289: `objects in the debug info. TODO: Support deduping stacks.`
- Line 368: `TODO: This doesn't take into account wrapper functions such as our fake .then()`
- Line 1240: `TODO: Make this use abortTask() instead.`
- Line 1374: `TODO: Make this use abortTask() instead.`
- Line 1548: `TODO: Once we accept Promises as children on the client, we can just return`
- Line 2187: `TODO: `ref` is now just a prop when `enableRefAsProp` is on. Should we`
- Line 2650: `we need to include something. TODO: We should maybe ideally track the time when we`
- Line 3000: `? performance.now() // TODO: This should really inherit the time from the task.`
- Line 3002: `null, // TODO: Currently we don't associate any debug information with`
- Line 3224: `TODO: Emit the chunk early and refer to it later by dedupe.`
- Line 3252: `? performance.now() // TODO: This should really inherit the time from the task.`
- Line 3254: `null, // TODO: Currently we don't associate any debug information with`
- Line 3272: `TODO: Emit the chunk early and refer to it later by dedupe.`
- Line 3299: `TODO: Make this use abortTask() instead.`
- Line 3490: `existing ID. TODO: We should use a lazy reference since, unlike plain objects,`
- Line 3499: `TODO: If the property name contains a colon, we don't dedupe. Escape instead.`
- Line 3532: `TODO: We should get the ref off the props object right before using`
- Line 3564: `TODO: Pop this. Since we currently don't have a point where we can pop the stack`
- Line 3724: `TODO: If the property name contains a colon, we don't dedupe. Escape instead.`
- Line 3763: `TODO: FormData is not available in old Node. Remove the typeof later.`
- Line 3821: `TODO: Blob is not available in old Node. Remove the typeof check later.`
- Line 3828: `TODO: Should we serialize the return value as well like we do for AsyncIterables?`
- Line 3837: `TODO: Blob is not available in old Node. Remove the typeof check later.`
- Line 3916: `TODO: Maybe too clever. If we support URL there's no similar trick.`
- Line 4609: `TODO: Convert to little endian if that's not the server default.`
- Line 4729: `TODO: If the property name contains a colon, we don't dedupe. Escape instead.`
- Line 4903: `we emit this as a halted chunk. TODO: We could maybe also handle`
- Line 4922: `TODO: Consider doing the same for objects with many properties too.`
- Line 4937: `TODO: FormData is not available in old Node. Remove the typeof later.`
- Line 4995: `TODO: Blob is not available in old Node. Remove the typeof check later.`
- Line 5324: `TODO: Move to its own priority queue.`
- Line 5499: `we need to include something. TODO: We should maybe ideally track the time when we`
- Line 6052: `TODO: If this destination is not currently flowing we'll not close it when it resumes flowing.`

**packages/react-server/src/ReactFlightThenable.js**

- Line 13: `TODO: Rename this module and the corresponding Fiber one to "Thenable"`

**packages/react-server/src/ReactServerStreamConfigBun.js**

- Line 87: `TODO: Does this needs to be cloned if it's transferred in enqueue()?`

**packages/react-server/src/flight/ReactFlightAsyncDispatcher.js**

- Line 29: `TODO: Warn if undefined?`

### `react-server-dom-esm` (4 TODOs)

**packages/react-server-dom-esm/src/ReactFlightESMNodeLoader.js**

- Line 225: `TODO: This needs to be rewritten inline because it doesn't have a local name.`
- Line 620: `TODO: Generate source maps for Client Reference functions so they can point to their`
- Line 634: `TODO: Validate that this is another module by calling getFormat.`

**packages/react-server-dom-esm/src/client/ReactFlightDOMClientNode.js**

- Line 106: `undefined, // TODO: If encodeReply is supported, this should support temporaryReferences`

### `react-server-dom-parcel` (2 TODOs)

**packages/react-server-dom-parcel/src/client/ReactFlightClientConfigBundlerParcel.js**

- Line 92: `TODO`

**packages/react-server-dom-parcel/src/client/ReactFlightDOMClientNode.js**

- Line 99: `undefined, // TODO: If encodeReply is supported, this should support temporaryReferences`

### `react-server-dom-turbopack` (3 TODOs)

**packages/react-server-dom-turbopack/src/client/ReactFlightClientConfigBundlerTurbopack.js**

- Line 121: `TODO: It's unfortunate that we now have to parse this string. We should`

**packages/react-server-dom-turbopack/src/client/ReactFlightDOMClientNode.js**

- Line 108: `undefined, // TODO: If encodeReply is supported, this should support temporaryReferences`

**packages/react-server-dom-turbopack/src/server/ReactFlightServerConfigTurbopackBundler.js**

- Line 58: `TODO: It's unfortunate that we now have to parse this string. We should`

### `react-server-dom-unbundled` (5 TODOs)

**packages/react-server-dom-unbundled/src/ReactFlightUnbundledNodeLoader.js**

- Line 225: `TODO: This needs to be rewritten inline because it doesn't have a local name.`
- Line 620: `TODO: Generate source maps for Client Reference functions so they can point to their`
- Line 634: `TODO: Validate that this is another module by calling getFormat.`

**packages/react-server-dom-unbundled/src/client/ReactFlightDOMClientNode.js**

- Line 108: `undefined, // TODO: If encodeReply is supported, this should support temporaryReferences`

**packages/react-server-dom-unbundled/src/server/ReactFlightServerConfigUnbundledBundler.js**

- Line 58: `TODO: It's unfortunate that we now have to parse this string. We should`

### `react-server-dom-webpack` (9 TODOs)

**packages/react-server-dom-webpack/src/ReactFlightWebpackNodeLoader.js**

- Line 225: `TODO: This needs to be rewritten inline because it doesn't have a local name.`
- Line 620: `TODO: Generate source maps for Client Reference functions so they can point to their`
- Line 634: `TODO: Validate that this is another module by calling getFormat.`

**packages/react-server-dom-webpack/src/ReactFlightWebpackPlugin.js**

- Line 79: `throw new Error('TODO: Implement the server compiler.');`
- Line 295: `TODO: Hook into deps instead of the target module.`
- Line 319: `TODO: If this module ends up split into multiple modules, then`

**packages/react-server-dom-webpack/src/client/ReactFlightClientConfigBundlerWebpack.js**

- Line 128: `TODO: It's unfortunate that we now have to parse this string. We should`

**packages/react-server-dom-webpack/src/client/ReactFlightDOMClientNode.js**

- Line 108: `undefined, // TODO: If encodeReply is supported, this should support temporaryReferences`

**packages/react-server-dom-webpack/src/server/ReactFlightServerConfigWebpackBundler.js**

- Line 58: `TODO: It's unfortunate that we now have to parse this string. We should`

### `react-suspense-test-utils` (1 TODOs)

**packages/react-suspense-test-utils/src/ReactSuspenseTestUtils.js**

- Line 20: `TODO: Warn if undefined?`

### `react-test-renderer` (3 TODOs)

**packages/react-test-renderer/src/ReactFiberConfigTestHost.js**

- Line 22: `export {default as rendererVersion} from 'shared/ReactVersion'; // TODO: Consider exporting the react-native version.`

**packages/react-test-renderer/src/ReactTestRenderer.js**

- Line 72: `TODO: Remove from public bundle`
- Line 226: `instance: null, // TODO: use createNodeMock here somehow?`

### `scheduler` (3 TODOs)

**packages/scheduler/src/SchedulerPriorities.js**

- Line 12: `TODO: Use symbols?`

**packages/scheduler/src/forks/Scheduler.js**

- Line 26: `TODO: Use symbols?`

**packages/scheduler/src/forks/SchedulerMock.js**

- Line 18: `TODO: Use symbols?`

### `shared` (17 TODOs)

**packages/shared/ReactComponentInfoStack.js**

- Line 42: `TODO: Should we stash this somewhere for caching purposes?`

**packages/shared/ReactComponentStackFrame.js**

- Line 164: `TODO(luna): This will currently only throw if the function component`
- Line 172: `TODO: Implement component stacks for async client components?`

**packages/shared/ReactFeatureFlags.js**

- Line 157: `TODO: Anything that's set to `true` in this section should either be cleaned`

**packages/shared/ReactTypes.js**

- Line 78: `TODO: figure out the API for cross-renderer implementation.`
- Line 193: `string, // file name TODO: model nested eval locations as nested arrays`
- Line 205: `string, // file name TODO: model nested eval locations as nested arrays`
- Line 358: `TODO: Add "unstable_" prefix?`

**packages/shared/ReactVersion.js**

- Line 8: `TODO: this is special because it gets imported during build.`
- Line 11: `When we next publish a release, update the matching TODO in backend/renderer.js`
- Line 12: `TODO: This module is used both by the release scripts and to expose a version`

**packages/shared/forks/ReactFeatureFlags.native-fb-dynamic.js**

- Line 16: `TODO: __VARIANT__ isn't supported for React Native flags yet. You can set the`

**packages/shared/forks/ReactFeatureFlags.native-oss.js**

- Line 13: `TODO: Align these flags with canary and delete this file once RN ships from Canary.`

**packages/shared/forks/ReactFeatureFlags.test-renderer.js**

- Line 80: `TODO: This must be in sync with the main ReactFeatureFlags file because`

**packages/shared/forks/ReactFeatureFlags.www-dynamic.js**

- Line 42: `TODO: These flags are hard-coded to the default values used in open source.`

**packages/shared/forks/ReactFeatureFlags.www.js**

- Line 77: `TODO: www currently relies on this feature. It's disabled in open source.`

**packages/shared/getComponentNameFromType.js**

- Line 64: `TODO: Create a convention for naming client references with debug info.`

### `use-sync-external-store` (1 TODOs)

**packages/use-sync-external-store/src/useSyncExternalStoreShimClient.js**

- Line 117: `TODO: Because there is no cross-renderer API for batching updates, it's`

---

## Section 2: FIXME Comments

Total: **9** FIXME comments.

- `packages/react-native-renderer/src/NativeMethodsMixinUtils.js:32` — `FIXME: there used to be other branches that protected`
- `packages/react-devtools-timeline/src/import-worker/preprocessData.js:1136` — `FIXME: This warning doesn't account for "nested updates" that are`

---

## Section 3: HACK Comments

Total: **8** HACK comments.

- `packages/react-devtools-shared/src/devtools/constants.js:357` — `HACK`
- `packages/react-devtools-shared/src/utils.js:794` — `HACK: This ArrayBuffer check is gross; is there a better way?`
- `packages/react-devtools-timeline/src/Timeline.js:48` — `HACK: Canvas rendering uses an imperative API`
- `packages/react-devtools-timeline/src/Timeline.js:52` — `HACK: SettingsContext also uses a useLayoutEffect to update styles`
- `packages/react-devtools-timeline/src/Timeline.js:55` — `HACK: Schedule a re-render of the Canvas once colors have been updated`
- `packages/react-devtools-timeline/src/import-worker/preprocessData.js:1145` — `HACK: This is a bit gross but the numeric lane value might change between render versions`
- `packages/react-devtools-timeline/src/utils/useSmartTooltip.js:26` — `HACK: Browser extension reports window.innerHeight of 0`
- `packages/react-devtools-shell/src/app/console.js:25` — `HACKY: In the test harness, DevTools overrides the parent window's console`

---

## Section 4: Implicit TODOs

These are code comments that indicate deferred work, workarounds, or temporary
solutions that may need to be addressed in the future.

### "For Now" — Deferred Decisions

- `packages/react/src/jsx/ReactJSX.js:21` — for now we can ship identical prod functions
- `packages/react-client/src/ReactFlightClient.js:113` — like this. It's just that for now we support the same build of the Flight
- `packages/react-client/src/ReactFlightClient.js:1784` — Return a place holder value for now.
- `packages/react-client/src/ReactFlightClient.js:4164` — Ignore console errors for now. Unnecessary noise.
- `packages/react-debug-tools/src/ReactDebugHooks.js:1158` — If there is no parent hook, just ignore them for now.
- `packages/react-devtools-core/src/backend.js:314` — message that caused the error is the best we can do for now.
- `packages/react-devtools-shared/src/backend/fiber/renderer.js:2677` — We model environment as an HoC name for now.
- `packages/react-devtools-shared/src/backend/fiber/renderer.js:7308` — so it's easiest for now if we just don't break on this boundary.
- `packages/react-devtools-shared/src/devtools/views/Settings/SettingsModal.js:39` — Explicitly disallow it for now.
- `packages/react-dom/src/client/ReactDOMClientFB.js:123` — for now since there may be libraries that still include it.
- `packages/react-dom/src/server/ReactDOMFizzServerNode.js:172` — a fake writable for now to push into the Readable.
- `packages/react-dom/src/server/ReactDOMFizzStaticNode.js:77` — a fake writable for now to push into the Readable.
- `packages/react-dom-bindings/src/events/ReactDOMEventListener.js:300` — component's mount, ignore it for now
- `packages/react-dom-bindings/src/events/SyntheticEvent.js:306` — Happens to share the same list for now.
- `packages/react-dom-bindings/src/server/ReactFizzConfigDOM.js:2764` — Prefer to break application/xml over text/html (for now)
- `packages/react-dom-bindings/src/server/ReactFizzConfigDOM.js:7088` — for now I consider this sufficient.
- `packages/react-native-renderer/src/ReactFabricEventEmitter.js:122` — only events that have a 1:1 mapping with a native event, at least for now.
- `packages/react-native-renderer/src/ReactFiberConfigFabric.js:381` — It's not clear to me which is better so I'm deferring for now.
- `packages/react-native-renderer/src/ReactFiberConfigNative.js:338` — It's not clear to me which is better so I'm deferring for now.
- `packages/react-reconciler/src/ReactFiberBeginWork.js:877` — Note: These happen to have identical begin phases, for now.
- `packages/react-reconciler/src/ReactFiberHooks.js:213` — array of effect instances per fiber. But I think this is OK for now
- `packages/react-reconciler/src/ReactFiberHooks.js:3454` — should do this in Fiber, too? Deferring this decision for now
- `packages/react-reconciler/src/ReactFiberReconciler.js:733` — Shallow cloning props works as a workaround for now to bypass the bailout check.
- `packages/react-reconciler/src/ReactFiberThenable.js:77` — for now this will do.
- `packages/react-reconciler/src/ReactFiberTransition.js:74` — for now that's sufficient
- `packages/react-reconciler/src/ReactInternalTypes.js:97` — alternate versions of the tree. We put this on a single object for now
- `packages/react-server/src/ReactFlightReplyServer.js:454` — Return a place holder value for now.
- `packages/react-server/src/ReactFlightServer.js:407` — one stack frame but keeping it simple for now

### Workarounds

- `packages/react/src/ReactContext.js:20` — As a workaround to support multiple concurrent renderers, we categorize
- `packages/react-dom/src/client/ReactDOMDefaultTransitionIndicator.js:41` — There needs to be an async gap to work around https://issues.chromium.org/u/1/issues/419746417
- `packages/react-dom-bindings/src/client/ReactDOMComponent.js:371` — The workaround for this bug involves attaching an empty click
- `packages/react-dom-bindings/src/client/ReactDOMInput.js:293` — this is needed to work around a chrome bug where setting defaultChecked
- `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js:1475` — We try to work around this bug
- `packages/react-reconciler/src/ReactFiber.js:187` — To work around this, initialize the fields below with doubles.
- `packages/react-reconciler/src/ReactFiberReconciler.js:733` — Shallow cloning props works as a workaround for now to bypass the bailout check.
- `packages/react-server/src/ReactFlightReplyServer.js:1604` — Clone the keys to workaround bugs in the delete-while-iterating
- `packages/react-server/src/ReactFlightServerConfigDebugNode.js:40` — Keep the last resolved await as a workaround for async functions missing data.

### Temporary Code

- `packages/react-reconciler/src/ReactChildFiber.js:292` — This is a temporary, intermediate step (re: enableRefAsProp)
- `packages/react-reconciler/src/ReactFiberApplyGesture.js:428` — Insertion Effects are mounted temporarily during the rendering of the snapshot.
- `packages/react-reconciler/src/ReactFiberBeginWork.js:1722` — re-render a fallback. This is temporary until we migrate everyone
- `packages/react-reconciler/src/ReactFiberCommitWork.js:2639` — This is a temporary solution that allowed us to transition away
- `packages/react-reconciler/src/ReactFiberRoot.js:217` — The pooledCache is a fresh cache instance that is used temporarily
- `packages/react-dom-bindings/src/client/ReactDOMInput.js:296` — We need to temporarily unset name to avoid disrupting radio button groups.
- `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js:6477` — We can remove our temporary count and if we're still at zero we can unsuspend.
- `packages/react-dom-bindings/src/server/ReactFizzConfigDOM.js:147` — temporary working state or are never used in the prerender pass.
- `packages/react-server/src/ReactFlightServer.js:1424` — This is a temporary fork of the `use` implementation

### Not Yet Implemented / Supported

- `packages/react-client/src/ReactFlightClient.js:1064` — We discovered new dependencies on modules that are not yet resolved.
- `packages/react-devtools-shared/src/backend/fiber/renderer.js:840` — This may mean a new element type that has not yet been added to DevTools.
- `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js:3674` — Making this so we can eventually move all of the instance caching to the commit phase.
- `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js:6237` — errored however which we still do not yet have a means to detect.
- `packages/react-dom-bindings/src/events/SyntheticEvent.js:462` — KeyPress is deprecated, but its replacement is not yet final
- `packages/react-reconciler/src/ReactFiberBeginWork.js:2479` — Transition Tracing is not yet implemented for CPU Suspense.
- `packages/react-reconciler/src/ReactFiberHooks.js:424` — Encountered an async Client Component. This is not yet supported.
- `packages/react-reconciler/src/ReactFiberOffscreenComponent.js:38` — This doesn't do anything, yet. It's always NoLanes. But eventually it
- `packages/react-server/src/ReactServerStreamConfigBrowser.js:46` — WHATWG Streams do not yet have a way to flush the underlying
- `packages/react-server/src/ReactServerStreamConfigEdge.js:36` — WHATWG Streams do not yet have a way to flush the underlying
- `packages/shared/ReactFeatureFlags.js:49` — This will eventually be replaced by the Transition Tracing proposal.

### Code to Revisit

- `packages/react-devtools-extensions/src/main/index.js:474` — We can revisit this in the future as a small optimization.
- `packages/react-devtools-shared/src/backend/fiber/renderer.js:1528` — If necessary, we can revisit optimizing this operation.
- `packages/react-devtools-shared/src/backend/profilingHooks.js:929` — Now that owner stacks are adopted, revisit this again and cache component stacks per Fiber
- `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js:869` — We should revisit if browsers update
- `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js:3794` — Falling back to client rendering... we will try this hueristic and revisit later
- `packages/react-reconciler/src/ReactFiberCommitEffects.js:347` — revisit this when we implement resuming.
- `packages/react-reconciler/src/ReactFiberCommitEffects.js:417` — revisit this when we implement resuming.
- `packages/react-reconciler/src/ReactFiberCommitEffects.js:554` — revisit this when we implement resuming.
- `packages/react-reconciler/src/ReactFiberCommitEffects.js:640` — revisit this when we implement resuming.

### Deprecated Code Still in Use

- `packages/react-dom-bindings/src/events/SyntheticEvent.js:462` — KeyPress is deprecated, but its replacement is not yet final and not implemented in any browser.
- `packages/react-native-renderer/src/ReactNativeFiberInspector.js:205` — this is deprecated and we want to remove it ASAP. Keeping it here for React DevTools compatibility for now.
- `packages/react-reconciler/src/ReactFiberCommitWork.js:2728` — isMounted is deprecated anyway so we should be able to kill this.
- `packages/react-reconciler/src/ReactFiberWorkLoop.js:1112` — which special (deprecated) behavior for UNSAFE_componentWillReceive props.
- `packages/react-reconciler/src/ReactStrictModeWarnings.js:186` — UNSAFE_ ones before the deprecated ones, since they'll be 'louder'
- `packages/react-test-renderer/src/ReactTestRenderer.js:486` — react-test-renderer is deprecated.

---

## Section 5: Summary Statistics

- **Total explicit TODO comments**: 884
- **Total FIXME comments**: 9
- **Total HACK comments**: 8
- **Total explicit markers**: 901
- **Packages with TODOs**: 31

### Top 5 Hotspot Files

| File | TODOs |
|------|-------|
| `packages/react-reconciler/src/ReactFiberCommitWork.js` | 72 |
| `packages/react-reconciler/src/ReactFiberWorkLoop.js` | 46 |
| `packages/react-dom-bindings/src/client/ReactDOMComponent.js` | 37 |
| `packages/react-devtools-shared/src/backend/fiber/renderer.js` | 36 |
| `packages/react-dom-bindings/src/client/ReactFiberConfigDOM.js` | 34 |

---

*Generated on 2026-02-27 by scanning the React monorepo `packages/` directory.*
