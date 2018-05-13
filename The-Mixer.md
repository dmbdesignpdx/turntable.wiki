### Vendor-Prefixed Mixins

All are setup to be just like the non-prefixed property accepting that property's valid values. These are the supported prefixed properties, at-rules, functions, pseudo-classes, and pseudo-elements:
- align-content
- align-items
- align-self
- animation
- animation-delay
- animation-direction
- animation-duration
- animation-fill-mode
- animation-iteration-count
- animation-name
- animation-play-state
- animation-timing-function
- :any \*
- appearance

- ::backdrop
- backface-visibility
- background-clip
- box-sizing
- box-shadow \*

- [**calc()**](https://github.com/dmbdesignpdx/turntable/wiki/the-mixer#calc)
- clip-path

- filter
- [**flex**](https://github.com/dmbdesignpdx/turntable/wiki/the-mixer#flexinline-flex-and-css-gridinline-grid)
- flex-basis
- flex-direction
- flex-grow
- flex-shrink
- flex-wrap
- @font-face
- font-feature-settings
- font-kerning
- font-smoothing
- :fullscreen

- [**grid**](https://github.com/dmbdesignpdx/turntable/wiki/the-mixer#flexinline-flex-and-css-gridinline-grid)
- grid-align-self
- grid-column-end
- grid-column-span
- grid-column-start
- grid-justify-self
- grid-row-end
- grid-row-span
- grid-row-start
- grid-template-columns
- grid-template-rows

- image-rendering

- justify-content

- @keyframes

- [**linear-gradient()**](https://github.com/dmbdesignpdx/turntable/wiki/the-mixer#linear-gradients) \*

- mask
- mask-clip
- mask-image
- mask-origin
- mask-position
- mask-repeat

- object-fit
- object-position
- order

- perspective
- perspective-origin
- ::placeholder
- ::progress-bar

- :read-only
- :read-write

- ::selection
- ::slider-thumb
- ::slider-runnable-track

- tap-highlight-color
- text-size-adjust
- text-stroke
- touch-action
- transform
- transform-style
- transform-origin
- transition
- transition-delay
- transition-duration

- user-select

- @viewport

\* use _variable groups_. `box-shadow()` only needs a variable group for multiple shadows.

Example use:

```scss
@include transition(color 0.2s);
```

<br>

#### calc()

```scss
@include calc($property, $value);
```

<dl>
<dt>$property</dt>
<dd>CSS Property.</dd>
<dt>$value</dt>
<dd>CSS Value.</dd>
</dl>

<br>

#### Flex/Inline-Flex and CSS Grid/Inline-Grid

```scss
@include display($type);
```

<dl>
<dt>$type</dt>
<dd>CSS Value. flex, inline-flex, inline-grid, grid</dd>
</dl>

<br>

#### Font Face

```scss
@include font-face($name, $source [, $full]);
```

<dl>
<dt>$name</dt>
<dd>String. Name of the font to be used.</dd>
<dt>$source</dt>
<dd>String. The path to the font (leave the extension out).</dd>
<dt>$full</dt>
<dd>(optional) Boolean. Use all formats. Default: false.</dd>
</dl>

#### Linear Gradients

```scss
@include linear-gradient(($gradient) [, ($image)])
```

<dl>
<dt>$gradient</dt>
<dd>Variable Group. A CSS linear-gradient value.</dd>
<dt>$image</dt>
<dd>(optional) Variable Group. A path to an image.</dd>
</dl>
