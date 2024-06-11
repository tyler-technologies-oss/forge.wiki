This page outlines the new features and breaking changes associated with upgrading to Forge 3.0. While the [upgrade utility](#upgrade-utility) 
will handle _most_ of the heavy lifting for you, there are of some manual changes that may need to be made to your applications and libraries
as well.

## Libraries

**Important** Make sure that you upgrade any libraries that your application(s) depends on **beforehand**. This is very important because you will
not be able to properly upgrade your application(s) until those dependent libraries that use Forge components are also upgraded and available for
your app to consume.

> The `@tylertech/forge` package should always be listed as a peer dependency in your libraries. This is to ensure that you do not load Forge multiple
> times a consuming application, and so that the application(s) can use compatible versions of Forge without causing conflicts with the library's version.
>
> The exception to this rule is if you are building a standalone library that intends to provide its own version of Forge to consuming applications.

## Getting Started

Install the latest version of Forge:

```bash
npm install @tylertech/forge@latest
```

### Core Library

If your application or library uses anything from `@tylertech/forge-core` you will also want to make sure that you install the latest version of that package:

```bash
npm install @tylertech/forge-core@latest
```

> **Note**: the version `@tylertech/forge-core` must be compatible with the version that `@tylertech/forge` uses or else you could run into runtime conflicts.

### Angular Adapter

If you're using Angular, install and use the latest Angular adapter library version:

```bash
npm install @tylertech/forge-angular@latest
```

### React Adapter

If you're using React, install and use the latest React adapter library:
```bash
npm install @tylertech/forge-react@latest
```

## Upgrade Utility

Use `npx` to run automated upgrade utility on your project to perform a migration on your project:

> Please read the [upgrade utility documentation](https://github.com/tyler-technologies-oss/forge-upgrade) to see available options and how to use it.

```bash
npx @tylertech/forge-upgrade@latest
```

If you find any areas of your code that you feel could be taken care of with the upgrade utility but weren't, please pass those instances along and we'll
try to write a migration for them!

> There is only so much that can be done in an automated fashion. You should **always** review the changes the upgrade utility made, as well as manually
> evaluate your codebase and navigate the user interface after running it to complete the upgrade and catch any errors.
>
> Additionally, when using code migrations that rewrite your source files, it's possible, and very likely, that some minor formatting will be changed. If
> you use a code formatter such as Prettier, it is advised to run that tool on your codebase after the migration.

## Changes

Many new features, fixes, and a few breaking changes have been introduced in Forge 3.0. Below is a summary of the most notable changes.

### App Bar

Added a new `href` attribute that enables the logo & title elements to be wrapped in an `<a>` tag internally.
  
```html
<forge-app-bar title-text="My App" href="/"></forge-app-bar>
```

> If you're using Angular, the adapter library will automatically integrate the `href` attribute with the Angular router for you.

### Badge

- Removed the `positioned` attribute.
  - When composed with a `<forge-icon-button>` use the new `badge` slot for proper positioning
- Renamed the `leading` and `trailing` slots to the more logically named `start` and `end` slots
- Renamed the `open` property/attribute to `hide` for controlling the visibility with a built-in animation

### Banner

- Deprecated `canDismiss`/`can-dismiss` in favor of `persistent` 
- Removed the `forge-banner-undismissed` event

### Card

- Cards now use the outlined variant by default
- The `outlined` property has been removed. If you need "raised" cards use the `raised` property/attribute

### Button, Icon Button, Floating Action Button

### Checkbox, Radio, Switch

### Label

A new `<forge-label>` component has been added to the Forge library. This component is used to provide an accessible
label to a Forge component, as well as the proper typography and styling for the label text.

See the [label docs](https://forge.tylerdev.io/next/?path=/docs/components-label--docs) for more information on how to use this component.

### List

The DOM structure of the list has been updated to be more semantic and accessible. The list now uses proper semantics
and is noninteractive by default. To make your lists interactive, you can add a `<button>` element around the main list
item label text, or if you need to link to another page, you can use an `<a>` element.

```html
<forge-list>
  <!-- Button example -->
  <forge-list-item>
    <button type="button">List item 1</button>
  </forge-list-item>

  <!-- Anchor example -->
  <forge-list-item>
    <a href="/">List item 1</a>
  </forge-list-item>
</forge-list>
```

See the [list docs](https://forge.tylerdev.io/next/?path=/docs/components-list--docs) for more information on how to use this component.

### Overlay

The new `<forge-overlay>` component has been added to the Forge library. This is a primitive component that is typically
used as a lower-level building block for more complex components such as a popover, tooltip, or toast.

Overlays only provide positioning (anchoring) around a target element, and do not provide any visual styling or content
themselves. They also display themselves above all other content on the page.

### Popover

The new `<forge-popover>` component has been added to the Forge library. This component is intended to replace the legacy
`<forge-popup>` element which has now been removed. The new popover component is more flexible and can be used in more
situations than the old popup element.

### Slider

The slider has been rewritten from the ground up to improve accessibility, performance, and usability. The new slider
has a more modern design and is more customizable than the previous version.

### Split Button

A new `<forge-split-button>` component has been added to the Forge library. This allows for the common design pattern
where a button and an associated action or manu are combined into a single component.

```html
<forge-split-button variant="raised">
  <forge-button variant="raised">Button</forge-button>
  <forge-menu>
    <forge-button aria-label="Show menu" popover-icon variant="raised"></forge-button>
  </forge-menu>
</forge-split-button>
```

### State Layer

A new `<forge-state-layer>` component has been added to the Forge library. This component is used to display interaction
feedback to the user such as hover and pressed states, as well as an animation when clicked/touched. This component is
intended to replace the legacy Material "ripple" effect.

### Tabs

Tabs now use the "primary" variant by default (previously "secondary"). The primary variant adds an underline only
under the active tab text content. Secondary tabs have an active indicator underline under that tab as a whole. This
is for controlling emphasis, and only one instance of primary tabs should be used on a page for the most prominent tabs.

### Tooltip

The tooltip now uses the native [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) to render
in the top layer. It also has a new design to improve contrast and readability.
