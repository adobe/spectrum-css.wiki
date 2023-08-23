## What are Spectrum Tokens?

Previously, we used DNA tokens, which included a token for every attribute of every component in all possible configurations. This resulted in thousands of tokens for each component and complex build systems to pair them down and add fallbacks to system-level tokens.

[Spectrum Tokens](https://www.npmjs.com/package/@adobe/spectrum-tokens) are a new set of tokens, consisting of only system-level tokens. In order to know which tokens to use, an XD file is provided with annotated redlines.

## First things first: build system changes

In order to build a package with Spectrum Tokens using the method below, you will have to change the builder to the new `@spectrum-css/component-builder-simple`:

`package.json`:
```json
{
  ...
  "devDependencies": {
    "@spectrum-css/component-builder-simple": "^1.0.0-beta"
    ...
  }
}
```

`gulpfile.js`
```js
module.exports = require('@spectrum-css/component-builder-simple');
```

Once this is done, the builder will use Spectrum Tokens when checking for undefined variables and will build the required `dist` output.

**Note:** All packages that use Spectrum Tokens should not use _any_ DNA variables, otherwise the builder will complain.

## Other dependencies changes

After you've updated our `package.json` to use `@spectrum-css/component-builder-simple`, you'll also need to change a few of the component's other dependencies:

1. Remove any `peerDependency` and `devDependency` instances of `@spectrum-css/vars` (we're no longer using this package).
2. Add the latest version of `@spectrum-css/tokens` to both the `peerDependencies` and the `devDependencies`. (You can find the latest version number [here](https://www.npmjs.com/package/@spectrum-css/tokens)).

After following the steps above, run `yarn install` from the root of the project.

You should now be ready to begin migrating your component to Spectrum Tokens.

## How do you implement Spectrum Tokens?

First things first, [here's ActionButton implemented with Spectrum Tokens, custom properties API, and WHCM support](https://github.com/adobe/spectrum-css/pull/1430). Use this as your canonical guide for how to get things done, and read on for an explanation.

### Consult the redlines

Start by finding the component you're going to implement in the XD file. You'll find it's split into two sections, the topmost being dimensional information, and the bottom most being color information. Start with dimensional information first, leaving the existing color information intact.

Each component will have redlines that define properties like `height` and `corner-radius` by pointing at aspects of the components. Your job will be to copy and paste data from this XD file into CSS within Spectrum CSS.

### Token naming

Token names in CSS are identical to the XD file, but with `--spectrum-` prefixed. If the XD file says `corner-radius-100`, you'll be using `var(--spectrum-corner-radius-100)`.

### Organization

Each property affected by tokens should have a component-level custom property defined for it. This helps us keep track of how we use tokens and makes it simple to change the value of a property in the future, should it need to change according to API or system.

This means you'll have rules at the start of your file defining only the custom properties you'll be using, then rules below that actually use those custom properties to define CSS.

Additionally, you'll find that we're heavily relying on custom properties to drive changes according to API and system. This means you might find the actual `background-color` CSS property defined only once for default, hover, focus, down, and disabled, but the custom property `background-color` is using changing many times according to API.


### Handling properties that never change

Some properties never change; for instance ActionButton's `border-radius` is always `corner-radius-100`. Define a component-level custom property on a separate rule for the base classname, then use it below:

```css
.spectrum-ActionButton {
  --spectrum-actionbutton-border-radius: var(--spectrum-corner-radius-100);
}
```

```css
.spectrum-ActionButon {
  border-radius: var(--spectrum-actionbutton-border-radius);
}
```

### Handling properties that change according to API

Other properties change according to API. For instance, ActionButton's `min-width` changes for each t-shirt size:

* Small: `component-minimum-width-75`
* Medium: `component-minimum-width-100`
* Large: `component-minimum-width-200`
* Extra-large: `component-minimum-width-300`

This is where things get fun!

For each t-shirt size, define a rule with the associated classname. Then, inside of that rule, define a component-level, API-agnostic custom property by the same name, for instance `--spectrum-actionbutton-min-width` and set its value to the corresponding value from the XD file:

```css
.spectrum-ActionButton--sizeS {
  --spectrum-actionbutton-min-width: var(--spectrum-component-minimum-width-75);
}

.spectrum-ActionButton--sizeM {
  --spectrum-actionbutton-min-width: var(--spectrum-component-minimum-width-100);
}

.spectrum-ActionButton--sizeL {
  --spectrum-actionbutton-min-width: var(--spectrum-component-minimum-width-200);
}

.spectrum-ActionButton--sizeXL {
  --spectrum-actionbutton-min-width: var(--spectrum-component-minimum-width-300);
}
```

Then, define the `min-width` property on `.spectrum-ActionButton`, setting it to the custom property you defined above for each t-shirt size:

```css

.spectrum-ActionButton {
  min-width: var(--spectrum-actionbutton-min-width);
}
```

Putting those two code blocks together, you can see how applying the `.spectrum-ActionButton--size*` classes will drive the `min-width` property to be the right value for each t-shirt size.

### Handling properties that change according to the system

Some properties have a different value whether you're on Express or Spectrum. These are handled similarly, but with an outer class for the system.

For instance, ActionButton's default `background-color` is `gray-75` for Spectrum, but `gray-200` for Express. Follow the same pattern from above, but wrap it in a container query. Do this in separate files that live in the `themes/` folder. You don't have to do anything special to include them, it happens automatically.

```css
/* components/actionbutton/themes/spectrum.css */
@container (--system: spectrum) {
  .spectrum-ActionButton {
    --spectrum-actionbutton-background-color-default: var(--spectrum-gray-75);
  }
}

/* components/actionbutton/themes/express.css */
@container (--system: express) {
  .spectrum-ActionButton {
    --spectrum-actionbutton-background-color-default: var(--spectrum-gray-200);
  }
}
```

Then, use the custom property you defined below:

```css
.spectrum-ActionButton {
  background-color: var(--spectrum-actionbutton-background-color-default);
}
```

Repeat the same thing for the hover, focus, down, and disabled states:

```css
/* components/actionbutton/themes/spectrum.css */
@container (--system: spectrum) {
  .spectrum-ActionButton {
    --spectrum-actionbutton-background-color-default: var(--spectrum-gray-75);
    --spectrum-actionbutton-background-color-hover: var(--spectrum-gray-50);
    --spectrum-actionbutton-background-color-down: var(--spectrum-gray-200);
    --spectrum-actionbutton-background-color-focus: var(--spectrum-gray-50);
  }
}

/* components/actionbutton/themes/express.css */
@container (--system: express) {
  .spectrum-ActionButton {
    --spectrum-actionbutton-background-color-default: var(--spectrum-gray-200);
    --spectrum-actionbutton-background-color-hover: var(--spectrum-gray-300);
    --spectrum-actionbutton-background-color-down: var(--spectrum-gray-400);
    --spectrum-actionbutton-background-color-focus: var(--spectrum-gray-300);
  }
}

.spectrum-ActionButton {
  background-color: var(--spectrum-actionbutton-background-color-default);

  &:hover {
    background-color: var(--spectrum-actionbutton-background-color-hover);
  }

  &:focus-ring {
    background-color: var(--spectrum-actionbutton-background-color-focus);
  }

  &:active {
    background-color: var(--spectrum-actionbutton-background-color-down);
  }

  &:disabled,
  &.is-disabled {
    background-color: var(--spectrum-actionbutton-background-color-disabled);
  }
}
```

### Implementing the custom properties API

For each property that changes according to a token, reference a first-choice custom property by the same name as the component-level custom properties defined above, but with `--mod`  as the prefix instead of `--spectrum`:

```css
.spectrum-ActionButton {
  background-color: var(--mod-actionbutton-background-color-default, var(--spectrum-actionbutton-background-color-default));
}
```

### Implementing Windows High Contrast Mode (WHCM) support

Just like the custom properties API, Windows High Contrast Mode (WHCM) support involves adding a first-choice custom property by the same name as the component-level custom properties, but with `--highcontrast` as the prefix instead of `--mod`:

```css
.spectrum-ActionButton {
  background-color: var(--highcontrast-actionbutton-background-color-default, var(--mod-actionbutton-background-color-default, var(--spectrum-actionbutton-background-color-default)));
}
```

Then, define the `--highcontrast-*` custom properties in a media query within the relevant classes

```css
@media (forced-colors: active) {
  .spectrum-ActionButton {
    &.is-selected {
      --highcontrast-actionbutton-background-color-default: Highlight;
    }
  }
}
```

This 3-level custom property fallback ensures that high contrast wins over modified, which wins over the Spectrum default.

To test WHCM, [enable emulation of `forced-colors: active` in the Chrome dev tools](https://developer.chrome.com/docs/devtools/rendering/emulate-css/#emulate-css-media-feature-forced-colors) and ensure things look correct.

### Implementing CJK Tokens

You may come across some tokens labeled with "-cjk". This is a commonly used abbreviation for Chinese, Japanese, and Korean languages. These tokens are for applying a slightly different token value for those languages, usually related to the typography.

These CJK specific settings are defined within an `&:lang` selector for the component. Here is an example of a component that has a custom property set to a font size token by default, and then overrides its value with a different token:

```css
.spectrum-ExampleComponent {
  --spectrum-example-title-font-size: var(--spectrum-some-font-size);

  /* CJK (Chinese, Japanese, and Korean) language support */
  &:lang(ja),
  &:lang(zh),
  &:lang(ko) {
    --spectrum-example-title-font-size: var(--spectrum-some-cjk-font-size);
  }
}
```

## Deleting `skin.css` files
Historically, Spectrum CSS separated styles like `color`, `background-color`, etc. into a `skin.css` file. We are no longer doing this, and as such, as a component is migrated to use Spectrum Tokens, you will take the styles found in `skin.css` and move them into `index.css`. You'll then delete `skin.css`, leaving `index.css` as the only source CSS file.

## What's with the new `dist/` output?

* `dist/index.css` and `dist/index-vars.css` - ready-to-use complete CSS with all of the variables (no duplication) and component selectors (exactly how things are today)
* `dist/index-base.css` - CSS with only the component selectors that apply themes and set up properties, none of the theme variables
* `dist/index-theme.css` - CSS with both Spectrum and Express theme variables (no duplication), none of the component selectors that apply themes. This can be added along with `dist/index-base.css` to get the most efficient possible Spectrum + Express bundle
`dist/themes/spectrum.css` - Component Spectrum theme variables. This gives you Spectrum support.
* `dist/themes/express.css` - Component Express theme variables (does not require Spectrum). This gives you Express support.

## Integration with Spectrum Web Components

The [Spectrum Web Components project](https://github.com/adobe/spectrum-web-components/) (SWC) has made available many of the components that Spectrum CSS currently supports. In the component migration Pull Request stage, we've been releasing beta versions for migrated components that have a SWC counterpart. For components that _do not_ have a SWC counterpart, contributors should follow [the docs for generating new components](https://opensource.adobe.com/spectrum-web-components/guides/generating-components/) in the SWC project.

### Auditing a beta-released, migrated component in SWC
1. After your PR has been code reviewed and verified by design, ask for a beta release of your component.
2. Your component's `package.json` file will be incremented to the next logical beta version number and published to npm.
3. If you've not already done so, clone the SWC repo locally, and branch off of the latest code in `main`.
4. In the SWC project's `packages` directory, find the corresponding component that you want to update, and update its `package.json` file to point to your newly published beta dependency.
5. Find the `scripts/spectrum-tokens.js` file, and in the `tokenPackages` array, add the name of your component.
6. Save all of those changes, and in the root directory of the project, run `yarn install` and then `yarn`.
7. The SWC project should automatically generate new CSS assets based on the CSS from beta that was published.
8. Stage and commit all of the changes in your branch and push your branch up to GitHub.
9. Open a new draft PR for your branch, and wait until all of the GitHub checks finish their runs.
10. Look at any failures that have occurred, paying close attention to any visual testing failures. Due to the nature of the changes that have happened between the migration from the older "vars" to the newer tokens system, _it is very, very likely_ that you will see visual testing differences.
11. Look at each visual testing failure and determine if the differences were **intended** or **unintended**.
12. Intended changes should be mentioned as expected with short explanations as to why they are expected (example: "updated background-color", "updated spacing").
13. Unintended changes should be inspected and fixed by the engineer in their Spectrum CSS branch. When the fixes or changes have been made in the Spectrum CSS branch, another beta release should be requested, and the new beta released version should be consumed by the SWC branch. This process will repeat until things look correct or are acceptable by the engineer and SWC.
14. Sometimes, a SWC component will lack support for new features or functionality introduced by the CSS beta. A discussion on Slack or in the draft PR should be initiated to figure out how to move the PR forward.
15. Once the SWC PR has been approved, we will merge the Spectrum CSS PR and graduate the release to its full, new version. Once that full version has been published the SWC PR should be updated to consume that full version, and the PR can be taken out of draft status.