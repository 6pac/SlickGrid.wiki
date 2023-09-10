## Welcome to the modern world 🌐 
This new version is all about modernizing the project, it brings a ton of changes
- Migrated to TypeScript build with Types (`d.ts`)
- ES6 / ESM support while still providing standalone scripts
- New Modern Alpine Theme with possible customization via SASS and CSS variables 
- Replaced all images with a small subset of SVGs that can also be colorized via CSS

With this new version release, we can now say we completed our journey into modernizing the project (which started with v3 up to v5) and we do not expect any other major versions for the foreseeable future. 

#### ES6 / ESM
Bringing ES6/ESM support closes our oldest issue [#41](https://github.com/6pac/SlickGrid/issues/41) while still providing standalone scripts. However please note that in order to support this new rewrite, we needed a folder restructuring change and all users will have to change their script imports to the `dist/` folder (trying to use the core file directly will no longer work since they are now TypeScript fles). We achieved this by using [esbuild](https://esbuild.github.io/) and providing multiple build targets
- `iife` to still provide standalone `<script>` that SlickGrid provided for years (located under [`dist/browser`](https://github.com/6pac/SlickGrid/tree/master/dist/browser))
- `cjs` for CommonJS build for NodeJS legacy loading using `require(...)` (located under [`dist/cjs`](https://github.com/6pac/SlickGrid/tree/master/dist/cjs))
- `esm` for ES6/ESM support which will give us [Tree Shaking](https://developer.mozilla.org/en-US/docs/Glossary/Tree_shaking) support (located under [`dist/esm`](https://github.com/6pac/SlickGrid/tree/master/dist/esm))

#### TypeScript
Using [esbuild](https://esbuild.github.io/), which supports TypeScrit out of the box, we were able to migrate to TypeScript which provide us a lot of benefits
- using TypeScript we can spot errors early before running the code
- provide TS Types `.d.ts`
- TypeScript extendable (see [below](#typescript-extendable) for more examples)
   - we used `protected` everywhere (instead of `private`) 
   - we now also provide a few TS Generics on SlickGrid and SlickDataView

### Contributions
We welcome any new contributions, for example it shouldn't be too hard to add a dark Alpine theme and a contribution for it would be more then welcome. 

### Migration

#### Deprecated code removed
DataView `setAggregators` and `groupBy` methods were mark as deprecated many years ago and were replaced by `setGrouping`, so just make sure to use the newer `setGrouping` method.

We also no longer need any of the `firebugx` code, and was removed, since browser developer console have improved a lot

#### All images were replaced by SVGs
All images (`.gif`, `.png`) were deleted and replaced by a small subset of SVGs in pure CSS (with the `sgi` prefix for Slick Grid Icons) which can also be colorized via CSS. 
> We also use the technique that Anthony Fu, creator of [UnoCSS](https://unocss.dev/), his article [Reimagine Atomic CSS](https://antfu.me/posts/reimagine-atomic-css), was helpful to find how to easily colorize SVG with simple CSS.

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
Since we migrated to TypeScript classes and no longer use global `var`, it requires a small change when using the `DraggableGrouping` and it now must be binded to the plugin instance.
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
For users who still want to use standalone `<script>`, the migration is quite simple and is all about updating your script locations. Using standalone scripts still provide user s with independent scripts like it always did (`slick.grid.js`, `plugins/slick.headermenu.js, ...) but from a different location [`dist/browser/...`](https://github.com/6pac/SlickGrid/tree/master/dist/browser)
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
By using [esbuild](https://esbuild.github.io/) we can provide multiple new targets (`iife` shown above and `cjs`, `esm`) and the last 2 are the new ones for the project which allows us to close our oldest issue [#41](https://github.com/6pac/SlickGrid/issues/41) 

> **Note** all core files and plugins are exported with the `Slick` prefix (i.e. `SlickGrid`, `SlickDataView`, `SlickColumnPicker`, ...) with some exceptions (`Aggregators`, `Editors`, `Formatters` and all enums like `ColAutosizeMode`, `RowSelectionMode`, ...)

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
+ } from 'slickgrid/dist/esm';

- const dv = new Slick.DataView();
- const grid = new Slick.Grid('#myGrid', dv, columns, options);

+ const dv = new SlickDataView();
+ const grid = new SlickGrid('#myGrid', dataView, columns, options);
```

#### Styling
With the new SlickGrid Alpine Theme, if you are using it, we needed an extra (but optional) CSS class to identify the grid div container, we opted to use `slickgrid-container` and you might want to add it to your grids. This extra container CSS class is optional but some of the styling might not show up correctly this class is missing. 

For example, the grid border outline requires this container class to show the border correctly
```diff
- <div id="myGrid" style="width:100%;height:500px;"></div>
+ <div id="myGrid" class="slick-container" style="width:100%;height:500px;"></div>
```

### Other Ports / Platforms
Below is a list of other ports that uses this SlickGrid fork and could be used when developing for specific platforms
- [Slickgrid-Universal](https://github.com/ghiscoding/slickgrid-universal)
- [Angular-Slickgrid](https://github.com/ghiscoding/Angular-Slickgrid)
- [Aurelia-Slickgrid](https://github.com/ghiscoding/aurelia-slickgrid)
- [Slickgrid-React](https://github.com/ghiscoding/slickgrid-react)

---

### TypeScript Extendable
Since we now use TypeScript, we can provide a few things for free, we now have Types (interfaces, enums, types, ...), Generics and it's also extendable as shown below.

##### SlickGrid & SlickDataView Generics
We added optional TS Generics to provide datacontext item interface on the SlickGrid and/or SlickDataView so that you can call any methods from them and automatically get associated datacontext item interface type for them.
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

The SlickGrid class actually has 3 optional Generics, but you will rarely use the last 2. The 1st Generic is the item type (as shown above), the 2nd is if you want to extend the `Column` interface and finally the 3rd and last Generic is if you want to extend the `GridOption` interface (these extra Generics were mainly added for Slickgrid-Universal since that library also has extra Column & GridOption properties)

##### Class `extends`
Since we opted to use `protected` (instead of `private`) across all our TypeScript code, it makes it easy to `extends` any of these TS classes whenever you wish to customize or add extra methods to any of the SlickGrid classes (not just core files but also Controls and Plugins as well).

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