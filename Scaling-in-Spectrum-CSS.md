# Basic REM scaling

tl;dr: Scales every component on the page by scaling every property value whose units are `rem`, overrides are done manually.

## Mechanism

* for each scale except `md` as `$scale`,`$scaleFactor`
  * append `.spectrum--$scale { font-size: 16px * $scaleFactor }` to `components/page/index.css`

* for each component that looks bad when scaled, defined `.spectrum--$scale { ... }` with manual overrides

## Output

* `dist/component/index.css`
* `dist/component/colorStops/light.css`
* `dist/component/colorStops/dark.css`
* `dist/component/multiStops/light.css`
* `dist/component/multiStops/dark.css`

## Usage

* Apply `.spectrum--$scale` class to the `<html>` element

## Benefits

* Dead simple
* No changes for consumers
* No bloat

## Shortcomings

* Scales everything on the page at once
* Does not deal with special cases automatically
* Half pixels for many values


# REM scaling with automatic overrides

tl;dr: Scales every component on the page by scaling every property value whose units are `rem`, automatically determines DNA-provided overrides for each scale and includes them in build output.

## Mechanism

* for each scale except `md` as `$scale`,`$scaleFactor`
  * append `.spectrum--$scale { font-size: 16px * $scaleFactor }` to `components/page/index.css`

* for each component as `$component`
  * with `md` scale
    * build `$component/index.css` as `dist/$component/index.css`
  * let `$allScaleOverrides` be an empty string
  * for each scale except `md` as `$scale`
    * build `$component/index.css` as `$builtScale`
    * diff `dist/$component/index.css` and `$builtScale` as `$scaleOverrides`
    * replace all `(.*px)` in `$scaleOverrides` with `noscale($1)`
    * append `$scaleOverrides` to `$allScaleOverrides`
  * append `$allScaleOverrides` to `dist/$component/index.css`

## Output

* `dist/component/index.css`
* `dist/component/colorStops/light.css`
* `dist/component/colorStops/dark.css`
* `dist/component/multiStops/light.css`
* `dist/component/multiStops/dark.css`

## Usage

* Matches current usage, all cases can be made responsive
* Apply `.spectrum--$scale` class to the `<html>` element

## Benefits

* Dead simple
* No changes to hardcoded positioning values in Spectrum CSS
* No changes for consumers
* Minimal bloat

## Shortcomings

* Scales everything on the page at once
* Does not deal with special cases for `skin.css` (has half-pixel values for `box-shadow`)
* Not perfectly optimal for all use cases as scale overrides are present regardless of whether they are needed


# REM scaling with automatic overrides (extended)

tl;dr: Scales every component on the page by scaling every property value whose units are `rem`, automatically determines DNA-provided overrides for each scale and includes them in build output, performs the same operations for `skin.css` to ensure all values are properly pulled from DNA.

## Mechanism

* for each scale except `md` as `$scale`,`$scaleFactor`
  * append `.spectrum--$scale { font-size: 16 * $scaleFactor }` to `components/page/index.css`

* for each component as `$component`
  * with `md` scale
    * build `$component/index.css` as `dist/$component/index.css`
  * let `$allScaleOverrides` be an empty string
  * for each scale except `md` as `$scale`
    * build `$component/index.css` as `$builtScale`
    * diff `dist/$component/index.css` and `$builtScale` as `$scaleOverrides`
    * replace all `(.*px)` in `$scaleOverrides` with `noscale($1)`
    * append `$scaleOverrides` to `$allScaleOverrides`
  * append `$allScaleOverrides` to `dist/$component/index.css`

  * for each scale as `$scale`
    * for each color stop as `$color`
      * build `$component/skin.css` as `$builtColor`
      * store `$builtColor` as `temp/$component/colorStops/$color-$scale.css`

  * for each scale as `$scale`
    * for each color stop as `$color`
      * build `$component/skin.css` as `$builtColor`
      * wrap `.spectrum--$color { $builtColor }` as `$builtColor`
      * store `$builtColor` as `temp/$component/multiStops/$color-$scale.css`

  * for each color stop as `$color`
    * let `$allColorScaleOverrides` be an empty string
    * read `temp/$component/colorStops/$color-md.css` as `$colorStopMd`
    * for each scale except `md` as `$scale`
      * diff `$colorStopMd` and `temp/$component/colorStops/$color-$scale.css` as `$colorScaleOverrides`
      * wrap `.spectrum--$scale .spectrum--$color { $colorScaleOverrides }` as `$colorScaleOverrides`
      * replace all `(.*px)` in `$colorScaleOverrides` with `noscale($1)`
      * append `$colorScaleOverrides` to `$allColorScaleOverrides`
    * store `$allColorScaleOverrides` as `dist/$component/multiStops/$color.css`

  * for each scale except `md` as `$scale`
    * for each color stop as `$color`
      * diff `temp/$component/colorStops/light-md.css` and `temp/$component/colorStops/light-$scale.css` as `$scaleOverrides`
      * wrap `.spectrum--large { $scaleOverrides }` as `$scaleOverrides`
      * replace all `(.*px)` in `$scaleOverrides` with `noscale($1)`
      * concat `temp/$component/colorStops/light-md.css` and `$scaleOverrides` as `$colorStop`
      * store `$colorStop` as `dist/$component/colorStops/$color.css`

  * delete `temp/$component/colorStops/*-*.css`
  * delete `temp/$component/multiStops/*-*.css`

## Output

* `dist/component/index.css`
* `dist/component/colorStops/light.css`
* `dist/component/colorStops/dark.css`
* `dist/component/multiStops/light.css`
* `dist/component/multiStops/dark.css`

## Usage

* Matches current usage, all cases can be made responsive
* Apply `.spectrum--$scale` class to the `<html>` element to scale

## Benefits

* Dead simple
* No changes to hardcoded positioning values in Spectrum CSS
* No changes for consumers
* Minimal bloat
* Pixel perfect match to Spectrum DNA
* No half pixels

## Shortcomings

* Scales everything on the page at once
* Increased complexity of implementation
* Not perfectly optimal for all use cases as scale overrides are present regardless of whether they are needed


# Token-based scaling

tl;dr: Everything is built against DNA tokens, and files are made available that are fully optimal for each use case:

1. Mobile only site with a single color stop
1. Mobile only site with multiple color stops
1. Desktop only site with a single color stop
1. Desktop only site with multiple color stops
1. Responsive site with a single color stop
1. Responsive site with multiple color stops

## Mechanism

This algorithm considers `md` to be the default scale.

* for each component as `$component`

  * for each scale as `$scale`
    * build `$component/index.css` as `$builtScale`
    * store `$builtScale` as `dist/$component/index-$scale.css`

  * for each scale as `$scale`
    * for each color stop as `$color`
      * build `$component/skin.css` as `$builtColor`
      * store `$builtColor` as `dist/$component/colorStops/$color-$scale.css`

  * for each scale as `$scale`
    * for each color stop as `$color`
      * build `$component/skin.css` as `$builtColor`
      * wrap `.spectrum--$color { $builtColor }` as `$builtColor`
      * store `$builtColor` as `dist/$component/multiStops/$color-$scale.css`

  * let `$allScaleOverrides` be an empty string
  * for each scale except `md` as `$scale`
    * diff `dist/$component/index-md.css` and `dist/$component/index-$scale.css` as `$scaleOverrides`
    * wrap `.spectrum--$scale { $scaleOverrides }` as `$wrappedScaleOverrides`
    * append `$wrappedScaleOverrides` to `$allScaleOverrides`
    * concat `dist/$component/index-md.css` and `$allScaleOverrides` as `$index`
    * store `$index` as `dist/$component/index.css`

  * for each color stop as `$color`
    * let `$allColorScaleOverrides` be an empty string
    * read `dist/$component/colorStops/$color-md.css` as `$colorStopMd`
    * for each scale except `md` as `$scale`
      * diff `$colorStopMd` and `dist/$component/colorStops/$color-$scale.css` as `$colorScaleOverrides`
      * wrap `.spectrum--$scale .spectrum--$color { $colorScaleOverrides }` as `$colorScaleOverrides`
      * append `$colorScaleOverrides` to `$allColorScaleOverrides`
    * store `$allColorScaleOverrides` as `dist/$component/multiStops/$color.css`

  * for each scale except `md` as `$scale`
    * for each color stop as `$color`
      * diff `dist/$component/colorStops/light-md.css` and `dist/$component/colorStops/light-$scale.css` as `$scaleOverrides`
      * wrap `.spectrum--large { $scaleOverrides }` as `$scaleOverrides`
      * concat `dist/$component/colorStops/light-md.css` and `$scaleOverrides` as `$colorStop`
      * store `$colorStop` as `dist/$component/colorStops/$color.css`

## Output

* `dist/component/index.css` - Wrapped dimensions for all scales
* `dist/component/index-md.css` - Medium dimensions only
* `dist/component/index-lg.css` - Large dimensions only
* `dist/component/colorStops/light.css` - Light colors only, wrapped dimensions for all scales
* `dist/component/colorStops/light-md.css` - Light colors only, medium dimensions only
* `dist/component/colorStops/light-lg.css` - Light colors only, large dimensions only
* `dist/component/colorStops/dark.css` - Dark colors only, wrapped colored dimensions
* `dist/component/colorStops/dark-md.css` - Dark colors only, medium colored dimensions
* `dist/component/colorStops/dark-lg.css` - Dark colors only, large colored dimensions
* `dist/component/multiStops/light.css` - Wrapped light colors, wrapped dimensions for all scales
* `dist/component/multiStops/light-md.css` - Wrapped light colors, medium dimensions only
* `dist/component/multiStops/light-lg.css` - Wrapped light colors, large dimensions only
* `dist/component/multiStops/dark.css` - Wrapped dark colors, wrapped dimensions for all scales
* `dist/component/multiStops/dark-md.css` - Wrapped dark colors, medium dimensions only
* `dist/component/multiStops/dark-lg.css` - Wrapped dark colors, large dimensions only

## Usage

### Mobile only site with a single color stop

* `index-lg.css`
* `colorStops/light-lg.css`

### Mobile only site with multiple color stops

* `index-lg.css`
* `multiStops/light-lg.css`
* `multiStops/dark-lg.css`

### Desktop only site with a single colorstop

* `index-md.css`
* `colorStops/light-md.css`

### Desktop only site with multiple colorstops

* `index-md.css`
* `multiStops/light-md.css`
* `multiStops/dark-md.css`

### Responsive site with a single colorstop

* `index.css`
* `colorStops/light.css`
* Apply `.spectrum--$scale` class to `<html>` or any parent element

### Responsive site with multiple colorstops

* `index.css`
* `multiStops/light.css`
* `multiStops/dark.css`
* Apply `.spectrum--$scale` class to `<html>` or any parent element


## Benefits

* Optimized implementations for each use case (no bloat)
* Pixel perfect match to Spectrum DNA
* No half pixels
* Possible to easily transform output such that multiple scales can exist on the page at the same time

## Shortcomings

* Every pixel value in every component must be calculated from a scaled DNA token, including hacks, positioning, etc
* Every pixel value in every component must be manually updated, tested, audited
* Results in many additional CSS files, confusing consumption
* Values that could be calculated in the browser are calculated at compile time (CSS doesn't do the work for us)
* Deep nesting different scales and color stops becomes problematic
