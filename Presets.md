### Predefined Rules as Includes or Placeholders and Functions

1. **Standard**
   - [**after**](https://github.com/dmbdesignpdx/turntable/wiki/presets#after)
   - [**before**](https://github.com/dmbdesignpdx/turntable/wiki/presets#before)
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
   - [**overlay**](https://github.com/dmbdesignpdx/turntable/wiki/presets#overlay)
   - [**smoothfonts**](https://github.com/dmbdesignpdx/turntable/wiki/presets#smoothfonts)
   - [**smoothMover**](https://github.com/dmbdesignpdx/turntable/wiki/presets#smoothmover)
   - [**smoothParent**](https://github.com/dmbdesignpdx/turntable/wiki/presets#smoothparent)
   - [**standard**](https://github.com/dmbdesignpdx/turntable/wiki/presets#standard)
   - [**superSmooth**](https://github.com/dmbdesignpdx/turntable/wiki/presets#supersmooth)
   - [**widescreen**](https://github.com/dmbdesignpdx/turntable/wiki/presets#widescreen)
   - [**withAll**](https://github.com/dmbdesignpdx/turntable/wiki/presets#withall)
2. **With Options**
   - [**Box Shadow Sizes**](https://github.com/dmbdesignpdx/turntable/wiki/presets#box-shadow-sizes)
3. **Special**
   - [**bodyCopy**](https://github.com/dmbdesignpdx/turntable/wiki/presets#bodycopy)
   - [**titles**](https://github.com/dmbdesignpdx/turntable/wiki/presets#titles)
4. **Samples (Functions)**
   - [**value**](https://github.com/dmbdesignpdx/turntable/wiki/presets#value)
   - [**rel**](https://github.com/dmbdesignpdx/turntable/wiki/presets#rel)
   - [**ts**](https://github.com/dmbdesignpdx/turntable/wiki/presets#ts)
   - [**hex**](https://github.com/dmbdesignpdx/turntable/wiki/presets#hex)

<br>

### 1. Standard

<br>

#### after

###### Creats Pseudo Element (after)

```scss
@include after { content };
```

<br>

#### before

###### Creats Pseudo Element (before)

```scss
@include before { content };
```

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

#### overlay

###### Creats Pseudo Element Full Width and Height on Top

```scss
@include overlay { content };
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

### 2. With Options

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

### 3. Special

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
<dd>CSS <code>position</code> value.</dd>
<dt>$type</dt>
<dd>CSS <code>display</code> value.</dd>
</dl>

```scss
@extend %pseudoRel;   // display:block; position:relative

@extend %pseudoAbs;   // display:block; position:absolute

@extend %pseudoInRel; // display:inline-block; position:relative

@extend %pseudoInAbs; // display:inline-block; position:absolute
```

<br>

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

<br>

### 5. Samples (Functions)

#### value()

###### Lighten or Darken a Color

```scss
value($color, $amount)
```

<dl>
<dt>$color</dt>
<dd>Color value</dd>
<dt>$amount</dt>
<dd>Number value. Positive numbers will lighten and negative numbers will darken.</dd>
</dl>

<br>

#### rel()

###### Relative to 100%

```scss
rel($amount)
```

<dl>
<dt>$amount</dt>
<dd>Number value. Positive numbers will be over 100% and negative numbers will be less.</dd>
</dl>

<br>

#### ts()

###### True Shadow

```scss
ts($opacity)
```

<dl>
<dt>$opacity</dt>
<dd>Number value (0-1).</dd>
</dl>

<br>

#### hex()

###### Force-Convert to Hex Value

```scss
hex($color)
```

<dl>
<dt>$color</dt>
<dd>Color value.</dd>
</dl>
