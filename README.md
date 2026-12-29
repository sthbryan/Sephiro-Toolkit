<h1 align="center">Sephiro</h1>

<p align="center">
  <strong>264 accessible components, the same in seven frameworks.</strong><br />
  React · Preact · Vue · Svelte · Solid · Angular · plain JavaScript
</p>

<p align="center">
  <a href="https://sephiro.justcallmebryan.com">Site</a>
  ·
  <a href="https://sephiro.justcallmebryan.com/components">Components</a>
  ·
  <a href="https://sephiro.justcallmebryan.com/themes">Themes</a>
  ·
  <a href="https://sephiro.justcallmebryan.com/llms.txt">llms.txt</a>
</p>

<p align="center">
  <img src=".github/images/sephiro.png" alt="The Sephiro site: Build UI your way" width="800" />
</p>

## What it is

- **One library, not seven ports.** Each component is written once, in plain
  JavaScript. A package for each framework gives it props, events and slots the way
  that framework does it. A fix reaches all of them.
- **Your app stays as it is.** No CSS reset and no global styles. Every class starts
  with `sph-`, so it can enter an app that already exists, one component at a time.
- **You only ship what you import.** Every component has its own path, with its own
  types and its own stylesheet.
- **Themes are attributes.** `data-sephiro-theme` on any element changes all that is
  inside of it. Twelve themes in light and dark, and yours is a block of CSS.
- **Keyboard, focus and screen readers are part of each component**, with its rules
  written on its page. Reduced motion is respected everywhere.

## Packages

| Your app   | Package                    | Needs      |
| ---------- | -------------------------- | ---------- |
| React      | `@sthlabs/sephiro-react`   | React 18+  |
| Preact     | `@sthlabs/sephiro-preact`  | Preact 11  |
| Vue        | `@sthlabs/sephiro-vue`     | Vue 3.5+   |
| Svelte     | `@sthlabs/sephiro-svelte`  | Svelte 5   |
| Solid      | `@sthlabs/sephiro-solid`   | Solid 2    |
| Angular    | `@sthlabs/sephiro-angular` | Angular 22 |
| JavaScript | `@sthlabs/sephiro-core`    | Nothing    |

```bash
bun add @sthlabs/sephiro-react
```

Working with an agent? Give it this:

```text
Set up Sephiro in this project. Read https://sephiro.justcallmebryan.com/install.md and follow it.
```

## Use it

Load the styles once, where the app starts, and import what you draw:

```tsx
import "@sthlabs/sephiro-react/styles.css";
import { useState } from "react";
import { Calendar } from "@sthlabs/sephiro-react/calendar";

export function LaunchDate() {
  const [date, setDate] = useState("2026-09-22");
  return (
    <Calendar ariaLabel="Launch date" value={date} onValueChange={setDate} />
  );
}
```

The same component, written the way of each framework:

```vue
<Calendar ariaLabel="Launch date" v-model="date" />
```

```svelte
<Calendar ariaLabel="Launch date" bind:value={date} />
```

```html
<!-- Angular -->
<sph-calendar ariaLabel="Launch date" [(value)]="date" />
```

```ts
// Plain JavaScript
mount(Calendar, { ariaLabel: "Launch date", value: date }, { parent: root });
```

Every [component page](https://sephiro.justcallmebryan.com/components) has an example for
each framework, the props and the keyboard.

### Load less CSS

`styles.css` has every component. To load only yours, take a theme and one file for
each component, around 1 or 2 kB with gzip:

```css
@import "@sthlabs/sephiro-react/css/theme-dark.css";
@import "@sthlabs/sephiro-react/css/button.css";
@import "@sthlabs/sephiro-react/css/calendar.css";
```

Do this in Angular: with all the styles, a new project goes over the 1 MB its
build allows.

### Themes

```html
<main data-sephiro-theme="rose-pine" data-theme="light">…</main>
```

`data-theme` is `light` or `dark`. To make a theme of your own, edit
one on the [site](https://sephiro.justcallmebryan.com/themes) and copy its CSS.

## Size

What one component adds to an app, in kB with gzip and without the framework.
"Six together" are the six of the table in one app.

|            | Button | Input | Dialog | Select | Table | Calendar | Six together |
| ---------- | -----: | ----: | -----: | -----: | ----: | -------: | -----------: |
| React      |    3.5 |   3.5 |    7.0 |    7.7 |   7.3 |      5.8 |         16.4 |
| Preact     |    4.4 |   4.5 |    7.9 |    8.6 |   8.2 |      6.8 |         17.3 |
| Vue        |    4.4 |   4.5 |    7.9 |    8.6 |   8.3 |      6.8 |         17.4 |
| Svelte     |    5.2 |   5.3 |    8.7 |    9.4 |   9.1 |      7.6 |         18.3 |
| JavaScript |    5.8 |   6.0 |    9.5 |   10.2 |   9.8 |      8.4 |         18.8 |
| Solid      |    8.0 |   8.1 |   11.5 |   12.3 |  11.9 |     10.5 |         21.0 |
| Angular    |    9.4 |   9.7 |   13.1 |   13.9 |  13.7 |     12.2 |         23.9 |

## Coming from the earlier package

`@sthlabs/sephiro` and `@zovaris/sephiro`, for React and Preact, are now
`@sthlabs/sephiro-react` and `@sthlabs/sephiro-preact`. Change the name in your
imports, and load `styles.css`, or `themes.css` and one file for each component:
`components.css` and the function `agentOrgLayout` are not there any more.
Preact has to be version 11.

## Free, and not open source

Sephiro costs nothing, also in the products you sell. Its source is private: this
repository is its public home, with the guide, the
[releases](https://github.com/sthbryan/Sephiro-Toolkit/releases) and the
[issues](https://github.com/sthbryan/Sephiro-Toolkit/issues). If something is broken
or missing, open one here.

The license is [PolyForm Perimeter 1.0.0](./LICENSE). The one thing it does not allow
is to use Sephiro in a product that competes with it. Keep the [NOTICE](./NOTICE) with
your copy. Versions already on npm keep the license they came with.
