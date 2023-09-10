## Welcome to the modern world 🌐 
This new version is all about modernizing the project, it brings a ton of changes
- ES6 / ESM support while still providing standalone scripts
- TypeScript build and Types (`d.ts`)
- New Modern Alpine Theme with possible customization via SASS and CSS variables 
- Replaced all images with a small subset of SVGs that can also be colorized via CSS

By releasing this new version, it now completes our journey to modernizing the project and we do not expect more major versions for the foreseeable future. 

#### ES6 / ESM
Bringing ES6/ESM support closes our oldest issue [#41](https://github.com/6pac/SlickGrid/issues/41) while still providing standalone scripts. However please note that we needed a folder restructuring and users will have to change their script imports to the `dist/` folder. We achieved this by using [esbuild](https://esbuild.github.io/) and providing multiple builds
- `iife` to still provide standalone `<script>` that SlickGrid provided for years
- `cjs` for CommonJS build for NodeJS legacy loading using `require(...)`, located under `dist/cjs`
- `esm` for ES6/ESM support which will give us [Tree Shaking](https://developer.mozilla.org/en-US/docs/Glossary/Tree_shaking) support (located under `dist/esm`)

#### TypeScript
Using [esbuild](https://esbuild.github.io/) we were able to migrate to TypeScript which will provide us a lot of benefits
- using TypeScript we can spot errors early before running the code
- provide TS Types `.d.ts`
- TypeScript extendable (see [below](#typescript-extendable) for more examples)
   - we used `protected` everywhere (instead of `private`) 
   - we now also provide a few TS Generics on SlickGrid and SlickDataView

### Migration
#### Draggable Grouping
Since we migrated to TypeScript and we no longer use global `var` usage, there is a small change to do on the `DraggableGrouping` and it now must be binded to the plugin instance.
```diff
const draggableGrouping = new Slick.DraggableGrouping();
const gridOptions = {
-   enableColumnReorder: draggableGrouping.getSetupColumnReorder(draggableGrouping)
+   enableColumnReorder: draggableGrouping.getSetupColumnReorder.bind(draggableGrouping)
    createPreHeaderPanel: true,
    showPreHeaderPanel: true,
    preHeaderPanelHeight: 25,
```

#### Standalone scripts (`iife`)
For users who still want to use standalone `<script>`, the migration is quite simple and is all about updating your script locations. Using standalone scripts still provide user s with independent scripts like it always did (`slick.grid.js`, `plugins/slick.headermenu.js, ...) but from a different location `dist/browser/...` 
```diff
- <script src="slickgrid/slick.core.js"></script>
- <script src="slickgrid/slick.grid.js"></script>
+ <script src="slickgrid/dist/browser/slick.core.js"></script>
+ <script src="slickgrid/dist/browser/slick.grid.js"></script>
```
or from CDN like [JsDelivr](https://www.jsdelivr.com/package/npm/slickgrid)
```ts
<script src="<script src="https://cdn.jsdelivr.net/npm/slickgrid@5.0.0/dist/browser/slick.core.min.js"></script>/dist/browser/slick.core.js"></script>
```

#### ES6 / ESM (`cjs`, `esm`)
By using [esbuild](https://esbuild.github.io/) we can provide multiple new targets (`iife` for standalone scripts and `cjs`, `esm`) and the last 2 are the new ones for the project. 

> **Note** all core files and plugins now have the `Slick` prefix (i.e. `SlickGrid`, `SlickDataView`, `SlickColumnPicker`, ...) with some exceptions (`Aggregators`, `Editors`, `Formatters` and all enums like `ColAutosizeMode`, `RowSelectionMode`, ...)

```diff
- <script src="slickgrid/slick.core.js"></script>
- <script src="slickgrid/slick.grid.js"></script>

+ <script type="module">
+ import {
+   Editors,
+   Formatters,
+   SlickGlobalEditorLock,
+   SlickRowSelectionModel,
+   SlickColumnPicker,
+   SlickDataView,
+   SlickGridPager,
+   SlickGrid,
+   Utils,
+ } from 'slickgrid/dist/esm/index.js';
```

---

### TypeScript Extendable
Since we now use TypeScript, we can provide a few things for free, we now have Types (interfaces, types, ...) and it's also extendable (Class `extends`)

```ts
// for example let's extend Slick DataView
import { SlickDataView } from 'slickgrid';

class CustomSlickDataView  extends SlickDataView {
  // for example let's add a custom event on the destroy method
  onDestroy = new SlickEvent();

  constructor() {
    super();
  }

  destroy() {
    super.destroy();

    // add a new event
    this.onDestroy.notify();
  }
}

// use our new extended DataView
const dv = new SlickDataView();
```