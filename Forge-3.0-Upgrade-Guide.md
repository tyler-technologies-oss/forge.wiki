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

> If you or your team has any questions, concerns, or issues please reach out to the Forge team and we'll be happy to meet with you or help with the upgrade process.

Install the latest version of Forge:

```bash
npm install @tylertech/forge@3
```

### Forge Internal Library (if applicable)

If your application is using the `@tylertech/forge-internal` library, make sure to also upgrade the relevant packages for this library as well.

```bash
npm install @tylertech/forge-internal@3
```

If you're using Angular or React, you may also want to upgrade the adapter packages for these frameworks:

```bash
npm install @tylertech/forge-angular-internal@latest
npm install @tylertech/forge-react-internal@latest
```

### Core Library (if applicable)

If your application or library uses anything from `@tylertech/forge-core` you will also want to make sure that you install the latest version of that package:

```bash
npm install @tylertech/forge-core@3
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

Use `npx` to run the automated upgrade utility on your project to perform a migration on your project:

> Please read the [upgrade utility documentation](https://github.com/tyler-technologies-oss/forge-upgrade) to see available options and how to use it.

```bash
npx @tylertech/forge-upgrade@latest
```

It is recommended that you run the utility initially with the `--dry-run` argument to evaluate which files will be adjusted to get an idea
about whether the `--ignore` argument should be used. The utility will automatically ignore `node_modules` directories.

If you are upgrading from the legacy TCW 1.x (pre-Forge) library, you will need to run the upgrade utility with the `--configuration forge-2.0` argument
first, and then run it again with the `--configuration forge-3.0` argument (or omit the `--configuration` argument to use the default configuration).

```bash
npx @tylertech/forge-upgrade@latest --configuration forge-2.0
npx @tylertech/forge-upgrade@latest --configuration forge-3.0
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

> View the Forge 3.0 documentation [here](https://forge.tylerdev.io/).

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

### Busy Indicator

Removed from the `@tylertech/forge` library and will now be part of the `@tylertech/forge-extended` library in the future. This was a composite component that has outgrown the atomic nature of the core Forge library, and would have required a rewrite anyway.

In the interim please use a `<forge-dialog>` and compose it together with `<forge-circular-progress>` or `<forge-linear-progress>` to replicate the busy indicator design.

### Card

- Cards now use the outlined variant by default
- The `outlined` property has been removed. If you need "raised" cards use the `raised` property/attribute

### Button, Icon Button, Floating Action Button

- The `type` attribute has been renamed to `variant` and the variant values have changed slightly. See the docs.
  - The `type` attribute now works as it does in the native `<button>` element, allowing you to specify the type of button (e.g. "submit", "reset", "button")
- You can nest an `<a>` tag directly in the button to create a link button.
- The `<forge-button>`, `<forge-icon-button>`, and `<forge-fab>`  have all been refactored to remove the nested `<button>` element requirement.

  Old:
  ```html
  <!-- Button -->
  <forge-button type="raised">
    <button type="button">My button</button>
  </forge-button>

  <!-- Icon Button -->
  <forge-icon-button>
    <button type="button">
      <forge-icon></forge-icon>
    </button>
  </forge-icon-button>

  <!-- Icon Button w/Toggle -->
  <forge-icon-button toggle is-on="true">
    <button type="button">
      <forge-icon name="favorite_border"></forge-icon>
      <forge-icon name="favorite"  forge-icon-button-on></forge-icon>
    </button>
  </forge-icon-button>

  <!-- FAB -->
  <forge-fab>
    <button type="button">My FAB</button>
  </forge-fab>
  ```

  New:
  ```html
  <!-- Button -->
  <forge-button variant="raised">My button</forge-button>

  <!-- Icon Button -->
  <forge-icon-button>
    <forge-icon></forge-icon>
  </forge-icon-button>

  <!-- Icon Button w/Toggle -->
  <forge-icon-button toggle on>
    <forge-icon name="favorite_border"></forge-icon>
    <forge-icon slot="on" name="favorite"></forge-icon>
  </forge-icon-button>

  <!-- FAB -->
  <forge-fab>My FAB</forge-fab>
  ```
See the [button docs](https://forge.tylerdev.io/main/?path=/docs/components-button--docs) for more information.
See the [icon button docs](https://forge.tylerdev.io/main/?path=/docs/components-icon-button--docs) for more information.
See the [floating action button docs](https://forge.tylerdev.io/main/?path=/docs/components-floating-action-button--docs) for more information.

### Checkbox & Radio

The `<input>` element can now be removed from the DOM. The host elements act as the semantic and form-associated element now. Additionally, these elements now support native `<form>` integration and will include their values in the default form submission, and participate in form validity.

### Checkbox

Old:
```html
<forge-checkbox>
  <input type="checkbox" id="my-checkbox">
  <label for="my-checkbox">Label</label>
</forge-checkbox>

<forge-radio>
  <input type="radio" id="my-radio">
  <label for="my-radio">Label</label>
</forge-radio>
```

New:
```html
<forge-checkbox id="my-checkbox">Label</forge-checkbox>
<forge-radio>Label</forge-radio>
```

See the [checkbox docs](https://forge.tylerdev.io/main/?path=/docs/components-checkbox--docs) for more information.
See the [radio docs](https://forge.tylerdev.io/main/?path=/docs/components-radio--docs) for more information.
See the [switch docs](https://forge.tylerdev.io/main/?path=/docs/components-switch--docs) for more information.

### Dialog

The `<forge-dialog>` has been completely rebuilt from the ground up to make use of the native `<dialog>` element. This means that it comes with support for being truly "modal" by default now. It renders in the `:top-layer`, and will make the rest of the content beneath it inert by default. There are non-modal options, as well as various `preset` options available, among many other things.

The `escapeClose` and `backdropClose` properties/attributes have been replaced with a single `persistent` property/attribute.

With the addition of the "preset" property/attribute. You now have access to making dialogs operate as "sheets". For example to show a side sheet on the right side of the screen, you would set the `preset="right-sidesheet"` attribute. This usage is now preferred over using drawers such as the `<forge-modal-drawer>`.

Additionally, we removed the `forge-dialog.css` stylesheet (this included any `forge-dialog__*` classes. Please compose with other elements such as `<forge-scaffold>` and `<forge-toolbar>` going forward, or create your own layout classes to use.

See the [dialog docs](https://forge.tylerdev.io/main/?path=/docs/components-dialog--docs) for more information.

### Drawer

Drawers are still the same, but we wanted to mention the `preset` attribute on the `<forge-dialog>` as an alternative to the `<forge-modal-drawer>`. This
is because modal drawers are typically modal or nonmodal and using a dialog for this pattern is more flexible and allows for more customization.

### Expansion Panel

The `<forge-expansion-panel>` will now use CSS-based animations instead of JavaScript-based. This should improve the usage and performance. You will be responsible for any accessibility related integration if you use buttons to trigger your expansion state.

This component should be functionally the same as before, but we wanted to make you aware of the animation change in case it causes any issues.

### Focus Indicator

A new `<forge-focus-indicator>` component has been added to the Forge library. This component is used to provide a visual
indication of focus on an element, as well as the proper styling and behavior for the focus ring.

This is typically a building block for more complex components, but can be used directly in your application if needed for
any custom components you created and want to be tightly integrated with the Forge design system.

See the [focus indicator docs](https://forge.tylerdev.io/main/?path=/docs/components-focus-indicator--docs) for more information on how to use this component.

### Label

A new `<forge-label>` component has been added to the Forge library. This component is used to provide an accessible
label to a Forge component, as well as the proper typography and styling for the label text.

See the [label docs](https://forge.tylerdev.io/main/?path=/docs/components-label--docs) for more information on how to use this component.

### List

- The list has been refactored to remove interactivity by default.
- To add interactivity, wrap your primary text with a `<button>` or `<a>` element (see below).
- Semantics now live on the `<forge-list>` and `<forge-list-item>` elements respectively. This allow for developers to control the semantics if needed.
- When used within a `<forge-drawer>` the `<forge-list>` will no longer automatically adapt itself to assume the "navigation menu" design (inset). Developers must provide the `navlist` attribute to the `<forge-list>` themselves.

Old:
```html
<forge-list>
  <forge-list-item>List item</forge-list-item>
  <forge-list-item href="hhttps://forge.tylerdev.io/">List item</forge-list-item>
</forge-list>
```

New:
```html
<forge-list>
  <!-- Button example -->
  <forge-list-item>
    <button>List item</button>
  </forge-list-item>

  <!-- Anchor example -->
  <forge-list-item>
    <a href="https://forge.tylerdev.io/">List item</a>
  </forge-list-item>
</forge-list>
```

See the [list docs](https://forge.tylerdev.io/main/?path=/docs/components-list--docs) for more information on how to use this component.

### Overlay

The new `<forge-overlay>` component has been added to the Forge library. This is a primitive component that is typically
used as a lower-level building block for more complex components such as a popover, tooltip, or toast.

Overlays only provide positioning (anchoring) around a target element, and do not provide any visual styling or content
themselves. They also display themselves above all other content on the page.

### Popover

The new `<forge-popover>` component has been added to the Forge library. This component is intended to replace the legacy
`<forge-popup>` element which has now been removed. The new popover component is more flexible and can be used in more
situations than the old popup element.

### Product Icon

Removed from the library due to low usage and performance concerns. Replace with `<forge-avatar>` and `<forge-icon>` to achieve a similar design that more closely follows the design system.

### Quantity Field

Removed from the `@tylertech/forge` library and will now be part of the `@tylertech/forge-extended` library. This was a composite component that has outgrown the atomic nature of the core Forge library.

In the interim please compose the `<forge-text-field>` and `<forge-icon-button>` elements to replicate the design and functionality within your libraries and/or applications.

### Ripple

The `<forge-ripple>` element has been replaced with two separate components, `<forge-state-layer>` for the "ripple" animation, hover/pressed states, and the `<forge-focus-indicator>` for showing a "focus ring" around the focused element. The `@material/ripple` implementation/dependency has also been removed from the library.

### Select

- Rebuilt from the ground up using the internal `<forge-field>` element for its styling and layout.
- Now natively supports labels outside of the field via the `label-position` attributes. Ex. `<forge-select label-position="block-start">`
- Removed the `roomy` property in favor of the new `density` property. Ex. `<forge-select density="extra-large">`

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

See the [state layer docs](https://forge.tylerdev.io/main/?path=/docs/components-state-layer--docs) for more information on how to use this component.

### Switch

- The `forge-switch-select` event has been renamed to `forge-switch-change`
- Deprecated the `selected` property in favor of `on`.

### Tabs

Tabs now use the "primary" variant by default (previously "secondary"). The primary variant adds an underline only
under the active tab text content. Secondary tabs have an active indicator underline under that tab as a whole. This
is for controlling emphasis, and only one instance of primary tabs should be used on a page for the most prominent tabs.

### Text Field

- Rebuilt from the ground up using the internal `<forge-field>` element for its styling and layout.
- Now natively supports labels outside of the field via the `label-position` attributes. Ex. `<forge-text-field label-position="block-start">`
- Removed the `roomy` property in favor of the new `density` property. Ex. `<forge-text-field density="extra-large">`

### Theme

All `--mdc-*` CSS custom properties have been replaced with the `--forge-*` equivalents, and some may have been renamed. The theming system has received a complete overhaul from the ground up, with many new color variations made available.

See the [theming docs](https://forge.tylerdev.io/main/?path=/docs/getting-started-theming--docs) for more information on how to use the new theming system.

### Toast

The `<forge-toast>` is still very much the same, but has been rebuilt from the ground up. It can now be used inline in the DOM if desired, but there is a new static `ToastComponent.present()` method available for you to call to show toasts dynamically at any time. Also, removed the `message` property in favor of slotting text content as a child node of the element itself.

### Tooltip

The tooltip now uses the native [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) to render
in the top layer. It also has a new design to improve contrast and readability.

- There is no longer a `text` property, all content should be slotted into the `<forge-tooltip>` element itself.

> **Important:** it is common to place the anchor elements in slots of other elements. If doing so, you need to make sure that the tooltip element itself is also placed in that same slot:
> 
> A common example of this is when you place an icon button in the app bar:
> ```html
> <forge-app-bar>
>   <!-- Note how this icon button is placed in the "end" slot of the app bar -->
>   <forge-icon-button aria-label="My icon button" slot="end">
>     <forge-icon name="forge_logo"></forge-icon>
>   </forge-icon-button>
> 
>   <!-- The tooltip won't render unless you set the same slot attribute -->
>   <forge-tooltip slot="end">My tooltip text</forge-tooltip>
> </forge-app-bar>
> ```

See the [tooltip docs](https://forge.tylerdev.io/main/?path=/docs/components-tooltip--docs) for more information on how to use this component.

## API Updates

Below is a table of the old APIs in 2.x and their new equivalents in 3.0. This table is meant to help you quickly identify the changes that need to be
made to your codebase.

> **Note:** the upgrade utility will handle all of these changes for you, but it's always good to know what's happening under the hood.

| Old                                                | New 
| -------------------------------------------------- | -------
| `forge-typography--body1`                          | `forge-typography--body2`
| `forge-typography--body2`                          | `forge-typography--body1`
| `forge-typography--caption`                        | `forge-typography--label1`
| `forge-typography--subtitle1-secondary`            | `forge-typography--heading2`
| `forge-typography--subtitle1`                      | `forge-typography--subheading2`
| `forge-typography--subtitle2-secondary`            | `forge-typography--subheading1`
| `forge-typography--subtitle2`                      | `forge-typography--heading1`
| `forge-typography--headline1`                      | `forge-typography--display6`
| `forge-typography--headline2`                      | `forge-typography--heading8`
| `forge-typography--headline3`                      | `forge-typography--subheading7`
| `forge-typography--headline4`                      | `forge-typography--subheading5`
| `forge-typography--headline5`                      | `forge-typography--heading4`
| `forge-typography--headline6`                      | `forge-typography--subheading2`
| `forge-typography--title`                          | `forge-typography--subheading4`
| `class="forge-typography"`                         | 
| `@tylertech/forge/styles/`                         | `@tylertech/forge/sass/`
| `_foundation`                                      | `_core`
| `forge-popup`                                      | `forge-popover`
| `forgePopup`                                       | `forgePopover`
| `ForgePopupModule`                                 | `ForgePopoverModule`
| `PopupService`                                     | `PopoverService`
| `float-label-type="always"`                        | `float-label`
| `forge-switch-select`                              | `forge-switch-change`
| `forge-tab-bar-activate`                           | `forge-tab-bar-change`
| `ITabBarActivateEventData`                         | `ITabBarChangeEventData`
| `forge-tab-interacted`                             | `forge-tab-select`
| `IPaginatorChangeEvent`                            | `IPaginatorChangeEventData`
| `--mdc-theme-primary`                              | `--forge-theme-primary`
| `--mdc-theme-on-primary`                           | `--forge-theme-on-primary`
| `--mdc-theme-secondary`                            | `--forge-theme-secondary`
| `--mdc-theme-on-secondary`                         | `--forge-theme-on-secondary`
| `--mdc-theme-background`                           | `--forge-theme-surface-dim`
| `--mdc-theme-surface`                              | `--forge-theme-surface`
| `--mdc-theme-on-surface`                           | `--forge-theme-on-surface`
| `--mdc-theme-error`                                | `--forge-theme-error`
| `--mdc-theme-on-error`                             | `--forge-theme-on-error`
| `--mdc-theme-text-primary-on-background`           | `--forge-theme-text-high`
| `--mdc-theme-text-secondary-on-background`         | `--forge-theme-text-medium`
| `--mdc-theme-text-hint-on-background`              | `--forge-theme-text-low`
| `--mdc-theme-text-disabled-on-background`          | `--forge-theme-text-lowest`
| `--mdc-theme-text-icon-on-background`              | `--forge-theme-text-medium`
| `--mdc-theme-text-primary-on-light`                | `--forge-theme-text-high`
| `--mdc-theme-text-secondary-on-light`              | `--forge-theme-text-medium`
| `--mdc-theme-text-disabled-on-light`               | `--forge-theme-text-low`
| `--mdc-theme-text-primary-on-dark`                 | `--forge-theme-text-high-inverse`
| `--forge-drawer-mini-width`                        | `--forge-mini-drawer-width`
| `--forge-file-picker-max-content-width`            | `--forge-file-picker-max-width`
| `--forge-inline-message-background-color`          | `--forge-inline-message-background`
| `--forge-avatar-theme-background`                  | `--forge-avatar-background`
| `--forge-icon-theme-color`                         | `--forge-icon-color`
| `--forge-tooltip-theme-background`                 | `--forge-tooltip-background`
| `--forge-page-state-vertical-margin`               | `--forge-page-state-spacing`
| `--forge-theme-danger`                             | `--forge-theme-error`
