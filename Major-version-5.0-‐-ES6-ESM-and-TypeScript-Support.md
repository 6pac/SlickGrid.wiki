## Welcome to the modern world 🌐 
This new version is all about modernizing the project, it brings a ton of changes
- ES6 / ESM support while still providing standalone scripts
- TypeScript build and Types (`d.ts`)
- New Modern Alpine Theme with possible customization via SASS and CSS variables 
- Replaced all images with a small subset of SVGs that can also be colorized via CSS

With this new version release, it pretty much completes our journey into modernizing the project and with that said, we do not expect any more major versions for the foreseeable future. 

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

#### Deprecated code removed
DataView `setAggregators` and `groupBy` methods were mark as deprecated many years ago and were replaced by `setGrouping`, so just make sure to use the newer `setGrouping` method.

We also no longer need any of the `firebugx` code, so they were all removed.

#### All images were replaced by SVGs
All images (`.gif`, `.png`) were deleted and got replaced by a small subset of SVGs in pure CSS (with the `sgi` prefix for SlickGrid Icon) which can also be colorized via CSS. 

We also use the technique that Anthony Fu, creator of [UnoCSS](https://unocss.dev/), his article [Reimagine Atomic CSS](https://antfu.me/posts/reimagine-atomic-css), was helpful to find how to easily colorize SVG with simple CSS.

Some might ask, why use SVGs and not Data URI? You can read this article [Probably Don’t Base64 SVG](https://css-tricks.com/probably-dont-base64-svg/) to understand why SVG are simply better and much smaller than images or fonts.

For example, if you were using images in DraggableGrouping (or any other plugins), you should replace all images by the new SlickGrid SVGs
```diff
const draggableGrouping = new Slick.DraggableGrouping({
-  deleteIconImage:'../images/delete.png', 
-  groupIconImage: '../images/column-grouping.png',
+  deleteIconCssClass: 'sgi sgi-close',
+  groupIconCssClass: 'sgi sgi-drag-vertical'
});
```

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
}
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

- const dv = new Slick.DataView();
- const grid = new Slick.Grid('#myGrid', dv, columns, options);

+ const dv = new SlickDataView();
+ const grid = new SlickGrid('#myGrid', dataView, columns, options);
```

#### Styling
With the new SlickGrid Alpine Theme we needed an extra (but optional) CSS class to identify the grid container, we opted to use `slickgrid-container` and you might want to add it to your grids. This extra container CSS class is optional but some of the styling might not show up correctly this class is missing. 

For example, the grid border outline requires this container class to show the border correctly
```diff
- <div id="myGrid" style="width:100%;height:500px;"></div>
+ <div id="myGrid" class="slick-container" style="width:100%;height:500px;"></div>
```

---

### TypeScript Extendable
Since we now use TypeScript, we can provide a few things for free, we now have Types (interfaces, types, ...), Generics and it's also extendable as shown below.

##### SlickGrid & SlickDataView Generics
We provide optional TS Generics of your dataContext item on the SlickGrid and/or SlickDataView so that you calling any methods from them will automatically have the interface of your dataContext item.
```ts
import { SlickGrid, SlickDataView } from 'slickgrid';

interface User {
  firstName: string;
  lastName: string;
  age: number;
}
// Generics on SlickGrid
const grid = new SlickGrid<User>('#myGrid', data, columns, options);
const item = grid.getDataItem(0); // item will be User TS type

// or Generics on SlickDataView
const dataView = new SlickDataView<User>();
const grid = new SlickGrid('#myGrid', dataView, columns, options);
const item = dataView.getItemByIdx(0); // item will be User TS type
```

There are actually 3 optional Generics on the SlickGrid, but you will rarely use the last 2. The 1st Generic is the item type, the 2nd is if you want to extend the `Column` interface and finally the 3rd and last Generic is you want to extend the `GridOption` interface (these extra Generics were mainly added for Slickgrid-Universal since this library also has extra Column & GridOption properties)


##### Class `extends`
We use `protected` (instead of `private`) across all our TypeScript code so you can easily `extends` any of these TS classes if you wish to customize or add extra methods to any of the SlickGrid classes (not just core files but also Controls and Plugins as well).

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
const dv = new CustomSlickDataView();
dv.onDestroy.subscribe(() => console.log('DataView destroyed'));
```