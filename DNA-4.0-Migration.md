# Spectrum CSS requirements

* Only color values should be present in colorstop CSS (no dimensions, font weights, etc)
> we are fixing this in the 'toVars' process.
* No color values should be present in dimension CSS (no transparent, etc even if it doesn't ch
ange between colorstops)
> we are fixing this in the 'toVars' process.
* Values that do not change should not be repeated in output for each state
> we added that for spectrum-native, but will un add and find another solution for them
* We don't need `scale-lg` or `scale-md` variables at all
> we were going to keep deprecated values around, but now we will just drop stuff and see what breaks :)
* All dimension values should be present for both medium and large
> that as a bug, should be fixed now

# General oddities

* Checkbox's `--spectrum-checkbox-text-font-weight-default` is repeated multiple times with the value `400` for every possible state (and is in the wrong place, it's in colorstop CSS)
> related to the spectrum-native thing, we are changing it back
* Lots of dropdown dimensional values appearing in colorstop CSS:
> this was a property name bug, should be fixed
```  --spectrum-dropdown-height: 32px;
  --spectrum-dropdown-margin: 8px;
  --spectrum-dropdown-padding: 12px;
  --spectrum-dropdown-font-size: 14px;
  --spectrum-dropdown-check-icon-width: 12px;
  --spectrum-dropdown-check-icon-height: 12px;
  --spectrum-dropdown-chevron-margin: 14px;
  --spectrum-dropdown-chevron-icon-width: 12px;
  --spectrum-dropdown-chevron-icon-height: 8px;
  --spectrum-dropdown-icon-alert-width: 18px;
  --spectrum-dropdown-flyout-margin: 2px;
```
* Some color values are quoted for some reason:

```
  --spectrum-semantic-negative-color-status: 'rgb(227, 72, 80)';
  --spectrum-semantic-notice-color-status: 'rgb(230, 134, 25)';
  --spectrum-semantic-positive-color-status: 'rgb(45, 157, 120)';
  --spectrum-semantic-informative-color-status: 'rgb(38, 128, 235)';
```
* Some opacity values are in colorstop CSS (they don't change between colorstops, they should be in dimensional CSS):
```
  --spectrum-avatar-small-opacity-default: 100%;
  --spectrum-avatar-small-opacity-disabled: 30%;
```
> yeah... just looking for % in the value doesn't help determine dimension vs color... but I think this is fixed now
* Some colors appearing in dimension files:
```
  --spectrum-table-quiet-body-cell-background-color: transparent;
```
> should be fixed as well
* Font-style is set to `regular` for `spectrum-tag`, but then redefined for the error state:
> 'tag-error' is a variant of tag, not a state.
```
  --spectrum-tag-font-style: regular;
  --spectrum-tag-error-font-style: regular;
```
* A number of variables are present for large, but not for medium, i.e.:
> that was a clone / delete / derp bug, should be fixed
```
  --spectrum-treenav-wrap-box-shadow-spread-radius-key-focus: 2px;
```

# Dimension issues

### calendar/index.css '--spectrum-calendar-day-border-size-key-focus'

Present in colorstop CSS but should be in dimension CSS.
> fixed

### calendar/index.css '--spectrum-calendar-day-font-weight-cap-selected'

Present in colorstop CSS but should be in dimension CSS.
> fixed


### rule/index.css '--spectrum-rule-subsection2-border-width'

Some weirdness going on, this variable is present in colorstop CSS with `-default` suffix:
> that got moved to become a state dependent value, the version without `-default` is deprecated

```
  --spectrum-rule-subsection2-border-width-default: 1px;
```

### slider/index.css '--spectrum-slider-border-width-key-focus'

Present in colorstop CSS but should be in dimension CSS.
> fixed

### toast/index.css '--spectrum-toast-font-size'

Some weirdness going on, this variable ise present in colorstop CSS with `-default` suffix:
> moved to be state related, the version without `-default` is deprecated
> checking with @nbaldwin just in case

```
  --spectrum-toast-font-size-default: 14px;
```

# Color issues

### button/skin.css '--spectrum-actionbutton-text-color-hover'

Other states present, hover is not.
> checking with @nbaldwin.  UPDATED: this was a bug, fixed.

### quickaction/skin.css '--spectrum-quickaction-text-color-key-focus'

Other states present, focus is not.
> according to nate, quickaction is deprecated for quickactions, and quickactions element is really 
> just a container group of action buttons. So the action buttons within will receive focus.

### slider/skin.css '--spectrum-slider-fill-track-color-disabled'
### slider/skin.css '--spectrum-slider-fill-track-color-default'

Could be `--spectrum-slider-track-color-default` and `--spectrum-slider-track-color-disabled`?
> yeah the fill color is deprecated.  I have a big list of deprecations I should share

Slider colors are named oddly - some have a `color` prefix, some do not:
> there is a `color` variant of slider, hence `slider-color` is aligned with convention

```
  --spectrum-slider-color-handle-outset-border-color-default: rgba(0, 0, 0, 0.05);
  --spectrum-slider-color-handle-inset-border-color-default: rgba(0, 0, 0, 0.05);
  --spectrum-slider-color-handle-border-color-default: rgb(255, 255, 255);
  --spectrum-slider-color-handle-color-default: rgba(0, 0, 0, 0);
  --spectrum-slider-color-track-background-color-gradient-start-default: rgb(38, 128, 235);
  --spectrum-slider-color-track-background-color-gradient-end-default: rgb(9, 90, 186);
  --spectrum-slider-color-track-border-color-default: rgba(0, 0, 0, 0.05);
  --spectrum-slider-color-handle-outset-border-color-key-focus: rgba(0, 0, 0, 0.05);
  --spectrum-slider-color-track-color-disabled: rgb(234, 234, 234);
  --spectrum-slider-color-handle-border-color-disabled: rgb(202, 202, 202);
  --spectrum-slider-color-handle-color-disabled: rgba(0, 0, 0, 0);
  --spectrum-slider-track-border-color-default: rgb(225, 225, 225);
  --spectrum-slider-handle-border-color-default: rgb(112, 112, 112);
  --spectrum-slider-handle-fill-color-default: rgba(0, 0, 0, 0);
  --spectrum-slider-handle-color-default: rgb(245, 245, 245);
  --spectrum-slider-handle-outset-border-color-default: rgb(245, 245, 245);
  --spectrum-slider-track-color-default: rgb(225, 225, 225);
  --spectrum-slider-track-border-color-hover: rgb(225, 225, 225);
  --spectrum-slider-handle-border-color-hover: rgb(75, 75, 75);
  --spectrum-slider-handle-fill-color-hover: rgba(0, 0, 0, 0);
  --spectrum-slider-track-border-color-down: rgb(225, 225, 225);
  --spectrum-slider-handle-border-color-down: rgb(75, 75, 75);
  --spectrum-slider-handle-fill-color-down: rgb(75, 75, 75);
  --spectrum-slider-radial-reaction-color-down: rgba(75, 75, 75, .6);
  --spectrum-slider-border-width-down: 8px;
  --spectrum-slider-track-border-color-key-focus: rgb(225, 225, 225);
  --spectrum-slider-handle-border-color-key-focus: rgb(38, 128, 235);
  --spectrum-slider-handle-fill-color-key-focus: rgb(38, 128, 235);
  --spectrum-slider-border-width-key-focus: 8px;
  --spectrum-slider-track-border-color-disabled: rgb(225, 225, 225);
  --spectrum-slider-handle-border-color-disabled: rgb(202, 202, 202);
  --spectrum-slider-handle-fill-color-disabled: rgba(0, 0, 0, 0);
  --spectrum-slider-text-color-disabled: rgb(179, 179, 179);
  --spectrum-slider-track-color-disabled: rgb(225, 225, 225);
  --spectrum-slider-player-track-buffer-color-default: rgb(179, 179, 179);
  --spectrum-slider-player-track-buffer-color-disabled: rgb(225, 225, 225);
  --spectrum-slider-ramp-track-color-disabled: rgb(234, 234, 234);
  --spectrum-slider-round-handle-marker-color-default: rgb(112, 112, 112);
  --spectrum-slider-round-min-max-tick-color-default: rgb(142, 142, 142);
  --spectrum-slider-round-border-color-hover: rgb(75, 75, 75);
  --spectrum-slider-round-handle-marker-color-hover: rgb(75, 75, 75);
  --spectrum-slider-round-border-width-key-focus: 2px;
  --spectrum-slider-round-handle-marker-color-key-focus: rgb(255, 255, 255);
  --spectrum-slider-tick-mark-color-default: rgb(225, 225, 225);
```

### table/skin.css '--spectrum-table-quiet-body-cell-background-color-default'

Background color present for other states, default missing.
> will check with nate, seems like a bug to me. UPDATED: yeah, it was a bug.  fixed

### taglist/skin.css '--spectrum-tag-border-color-key-focus'

Other states present with `border-color`, other attributes for key focus present, but missing `border-color`.
> will check with nate, seems like a bug to me. UPDATED: yeah, it was a bug.  fixed
