# v1.0

## Workflow

* Code found in `next` branch: https://github.com/Travix-International/frint/tree/next
* Project's board: https://github.com/Travix-International/frint/projects/1
* API docs: https://github.com/Travix-International/frint/tree/next/src#frint
* Migration guide: https://github.com/Travix-International/frint/blob/next/src/MIGRATION.md

As a contributor, we would be sending PRs against the `next` branch. The board would contain information about the tasks being done at the moment and by whom for total visibility.

The columns in the board:

* **Spec**: Cards about things that may or may not be done, including ideas
* **TODO**: Cards that should be done to reach v1.0 release
* **In Progress**: Cards that are in progress (body's footer should include the assigned person's name)
* **Done**: Cards that are complete

### Final release

Once everything is done and complete, one of the core maintainers would take the responsibility of creating a new PR from `next` branch to `master`. Direct non-PR consecutive commits by any single author can be squashed together, and ultimately the whole branch can be 'rebase merged' keeping reference of all individual contributors intact.

## Features and changes

Kitchensink refers to the example in `examples/kitchensink` directory in the repository.

### App

* [x] Everything (component/services/store/etc) defined as providers (`kithensink/core/app/index.js`)
  * [x] Providers can be cascaded to Widgets from Core Apps
  * [x] Providers can be cascaded from Core App AND scoped by Widgets
  * [x] Providers can have dependencies in the form of other Providers (see `store`)
* [x] Register widgets by their classes, not instances (`kitchensink/widget-counter/index.js`)
* [x] Ordering of Widgets by their weight (`kitchensink/widget-counter/index.js`)
* [x] Multi-instance widgets need `multi` key set to true while registering (`kitchensink/widget-reversed/index.js`)

### Region

* [x] Multiple Region components with the same `name` can be mounted (`kitchensink/core/components/Root.js`)
* [x] Regions can pass data via props (`kitchensink/core/components/Root.js`)
* [x] Widgets can access Region's data via `RegionService`
  * See `RegionService` being implemented as a provider in `kitchensink/widget-counter/app/index.js`
  * See `region` service being consumed in `kitchensink/widget-counter/components/Root.js`

### Component

* [x] New `observe` decorator for streaming props to Component via an Observable (`kitchensink/widget-counter/components/Root.js`)
* [x] New `streamProps` helper function to help non-RxJS users (`kitchensink/widget-counter/components/Root.js`)

### Modular composition (of the library)

Internally, everything is a part of some plugin. The code base has been broken down into these plugins:

* `core`
* `model`
* `store`
* `react`
* and `compat` for backwards compatibility code

And not to mention, this approach also opens up the possibility of third party plugins extending Frint with more features.

## Examples

Goal is to use `examples/kitchensink` as our playground for the new features. If you think you can extend any existing code inside it to cover some use case, or even add a whole new widget in the example to demonstrate your needs, send a PR.

* [x] **Kitchensink**: Example demonstrating new APIs
  * [x] **Core**: The Core App defining `main` and `sidebar` Regions
  * [x] **Counter**: Increment/Decrement counter values, and share state bi-directionally with Color
  * [x] **Color**: Change color values, and share state bi-directionally with Counter
  * [x] **Todos**: List of todo items, with scoped nested `<Region />` for each todo item
  * [x] **Reversed**: Multi-instance widget mounting itself in each nested Region in todo items

## Backwards compatibility

Deprecated means they will still work, but you shouldn't use them and migrate your code to latest/better APIs instead. And you will also get warnings every time they are run.

### `createApp(options)`

Deprecated from `options`:

* `component`
* `services`
* `factories`
* `models`
* `reducer`, `initialState`, `enableLogger`, (and `store`)

All of them moved to `providers`.

### `App`

Deprecated `App` instance methods:

* `getState$()`
* `dispatch()`
* `render()`
* `getStore()`
* `getModel()`
* `getService()`
* `getFactory()`
* `setRegion()`
* `setRegions()`
* `getWidgets()`
* `readStateFrom()`

Dropped:

* `createStore()`
* `observeWidgets()`
* `observeWidgets$()`

### `mapToProps()`

Deprecated altogether.

## Docs

* [ ] Write docs for each new introduced methods/functions/etc
* [x] Write migration guide
