### Predefined Rules as Includes or Placeholders

1. [**Standard**](https://github.com/dmbdesignpdx/turntable/wiki/presets#standard)
   - [**box**](https://github.com/dmbdesignpdx/turntable/wiki/presets#box)
   - [**clear**](https://github.com/dmbdesignpdx/turntable/wiki/presets#clear)
   - [**ctrabs**](https://github.com/dmbdesignpdx/turntable/wiki/presets#ctrabs)
   - [**ctrBox**](https://github.com/dmbdesignpdx/turntable/wiki/presets#ctrbox)
   - [**ctrRel**](https://github.com/dmbdesignpdx/turntable/wiki/presets#ctrrel)
   - [**equal**](https://github.com/dmbdesignpdx/turntable/wiki/presets#equal)
   - [**golden**](https://github.com/dmbdesignpdx/turntable/wiki/presets#golden)
   - [**inlineBox**](https://github.com/dmbdesignpdx/turntable/wiki/presets#inlinebox)
   - [**noBounding**](https://github.com/dmbdesignpdx/turntable/wiki/presets#nobounding)
   - [**noBuffering**](https://github.com/dmbdesignpdx/turntable/wiki/presets#nobuffering)
   - [**noLooks**](https://github.com/dmbdesignpdx/turntable/wiki/presets#nolooks)
   - [**noOuty**](https://github.com/dmbdesignpdx/turntable/wiki/presets#noouty)
   - [**noSelect**](https://github.com/dmbdesignpdx/turntable/wiki/presets#noselect)
   - [**noSpacing**](https://github.com/dmbdesignpdx/turntable/wiki/presets#nospacing)
   - [**noTap**](https://github.com/dmbdesignpdx/turntable/wiki/presets#notap)
   - [**noTextAdjust**](https://github.com/dmbdesignpdx/turntable/wiki/presets#notextadjust)
   - [**smoothfonts**](https://github.com/dmbdesignpdx/turntable/wiki/presets#smoothfonts)
   - [**smoothMover**](https://github.com/dmbdesignpdx/turntable/wiki/presets#smoothmover)
   - [**smoothParent**](https://github.com/dmbdesignpdx/turntable/wiki/presets#smoothparent)
   - [**standard**](https://github.com/dmbdesignpdx/turntable/wiki/presets#standard)
   - [**superSmooth**](https://github.com/dmbdesignpdx/turntable/wiki/presets#supersmooth)
   - [**widescreen**](https://github.com/dmbdesignpdx/turntable/wiki/presets#widescreen)
   - [**withAll**](https://github.com/dmbdesignpdx/turntable/wiki/presets#withall)
2. [**With Options**](https://github.com/dmbdesignpdx/turntable/wiki/presets#with-options)
   - [**Box Shadow Sizes**](https://github.com/dmbdesignpdx/turntable/wiki/presets#box-shadow-sizes)
3. [**Special**](https://github.com/dmbdesignpdx/turntable/wiki/presets#special)
   - [**bodyCopy**](https://github.com/dmbdesignpdx/turntable/wiki/presets#bodycopy)
   - [**titles**](https://github.com/dmbdesignpdx/turntable/wiki/presets#titles)

<br>

### 1. Standard

<br>

#### box

###### Uses `display:flex`

```scss
@include box;
//or
@extend %box;
```

<br>

#### clear

###### Clears Float with:

```scss
&::after {
   display: table;
   content: '';
   clear: both;
}
```

```scss
@include clear;
//or
@extend %clear;
```

<br>

#### ctrAbs

###### Center with Absolute Positioning

```scss
@include ctrAbs;
//or
@extend %ctrAbs;
```

<br>

#### ctrBox

###### Center with Flexbox

```scss
@include ctrBox;
//or
@extend %ctrBox;
```

<br>

#### ctrRel

###### Center with Relative Positioning

```scss
@include ctrRel;
//or
@extend %ctrRel;
```

<br>

#### equal

###### Uses an equal ratio (1:1)

```scss
@include equal;
//or
@extend %equal;
```

<br>

#### golden

###### Uses Golden Ratio (1:1.618)

```scss
@include ctrRel;
//or
@extend %ctrRel;
```

<br>

#### inlineBox

###### Uses `display:inline-flex`

```scss
@include inlineBox;
//or
@extend %inlineBox;
```

<br>

#### noBounding

###### No Padding, Margin, Border, and Outline

```scss
@include noBounding;
//or
@extend %noBounding;
```

<br>

#### noBuffering

###### No Padding and Margin

```scss
@include noBuffering;
//or
@extend %noBuffering;
```

<br>

#### noLooks

###### Remove Default Appearance

```scss
@include noLooks;
//or
@extend %noLooks;
```

<br>

#### noOuty

###### No Outline and Border

```scss
@include noOuty;
//or
@extend %noOuty;
```

<br>

#### noSelect

###### No User Selecting

```scss
@include noSelect;
//or
@extend %noSelect;
```

<br>

#### noSpacing

###### No Padding, Margin, and Border

```scss
@include noSpacing;
//or
@extend %noSpacing;
```

<br>

#### noTap

###### No Highlight on Tap in Mobile

```scss
@include noTap;
//or
@extend %noTap;
```

<br>

#### noTextAdjust

###### No Text Size Adjusting

```scss
@include noTextAdjust;
//or
@extend %noTextAdjust;
```

<br>

#### smoothFonts

###### Font Antialiasing for OSX

```scss
@include smoothFonts;
//or
@extend %smoothFonts;
```

<br>

#### smoothMover

###### Uses `backface-visibility:hidden` on Animated Object

```scss
@include smoothMover;
//or
@extend %smoothMover;
```

<br>

#### smoothParent

###### Uses `transform:preserve-3d` on Animated Object's Parent

```scss
@include smoothParent;
//or
@extend %smoothParent;
```

<br>

#### standard

###### Use Standard Ratio (4:3)

```scss
@include standard;
//or
@extend %standard;
```

<br>

#### superSmooth

###### Uses `transform:translateZ(0)` on Animated Object

```scss
@include superSmooth;
//or
@extend %superSmooth;
```

<br>

#### widescreen

###### Use Widescreen Ratio (16:9)

```scss
@include widescreen;
//or
@extend %widescreen;
```

<br>

#### withAll

###### Uses `box-sizing:border-box`

```scss
@include withAll;
//or
@extend %withAll;
```

<br>

### B. With Options

<br>

#### Box Shadow Sizes

```scss
@include useShadow($size);
```

<dl>
<dt>$size</dt>
<dd>xs, s, m, l</dd>
</dl>

##### extend equivalent:

```scss
@extend %useShadow-[$size];
```

<br>

### C. Special

<br>

##### Typography

<br>

#### bodyCopy

###### Uses `font-kerning:none; text-rendering:optimizeLegibility; word-spacing:0.02em;`

```scss
@include bodyCopy;
//or
@extend %bodyCopy;
```

<br>

#### titles

###### Uses `font-kerning:normal; text-rendering:geometricPrecision; word-spacing:0.01em;`

```scss
@include titles;
//or
@extend %titles;
```

<br>

##### For Pseudo Elements

<br>

#### pseudo();

```scss
@include pseudo($position, $type);
```
<dl>
<dt>$position</dt>
<dd>CSS `position` value.</dd>
<dt>$type</dt>
<dd>CSS `display` value.</dd>
</dl>

```scss
@extend %pseudoRel;   // display:block; position:relative

@extend %pseudoAbs;   // display:block; position:absolute

@extend %pseudoInRel; // display:inline-block; position:relative

@extend %pseudoInAbs; // display:inline-block; position:absolute
```

##### CSS Output Watch
Often used rules that should be in a grouped selector.

<br>

#### %absolute

###### `position:absolute`

<br>

#### %block

###### `display:block`

<br>

#### %center

###### `text-align:center`

<br>

#### %inline

###### `display:inline-block`

<br>

#### %fixed

###### `position:fixed`

<br>

#### %left

###### `text-align:left`

<br>

#### %none

###### `display:none`

<br>

#### %relative

###### `position:relative`

<br>

#### %right

###### `text-align:right`

##### CSS Reset

<br>

#### freshStart

###### General, output:

```css
html, body, figure, div, h1, h2, h3, h4, h5, h6, hgroup, address, p, hr, blockquote, summary, ol, ul, dl, dd, pre, table, tbody, th, tr, td, colgroup, thead, tfoot, iframe {
   padding: 0;
   margin: 0;
   border: 0;
}

nav, main, section, header, footer, article, aside, address, hgroup, img, object, svg, iframe, video, audio, map, embed, canvas, textarea, form, fieldset, input, select, button, label, meter, progress, figure, ol, ul, dl, div, pre, table, h1, h2, h3, h4, h5, h6, p {
   position: relative
}

video, img, object, svg, iframe {
   display: block;
}

ol, ul {
   list-style: none;
}

a, abbr {
   text-decoration: none;
   color: inherit;
}

table {
   border-collapse: collapse;
   border-spacing: 0;
}

address {
   font-style: normal;
}
```

<br>

#### freshForms

###### Forms, output:

```css
textarea, fieldset, input, button, select, legend {
   padding: 0;
   margin: 0;
   border: 0;
}

form, fieldset, input, textarea {
   box-sizing: border-box;
}

input, select, textarea, button, progress, meter {
   appearance: none;
}

select, button, input[type=button] ,[role=button] {
   cursor: pointer;
}

textarea {
   resize: none;
}
```
