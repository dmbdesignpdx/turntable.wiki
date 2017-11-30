##### Custom Mixins

#### where();
###### Absolute Positioning Shorthand (top-start)
```scss
@include where($top [$right] [$bottom] [$left]);
```

<dl>
<dt>$top</dt>
<dd>Pixel value or `auto` to skip. If only top value: right, bottom, and left are assumed to be the same value.</dd>
<dt>$right</dt>
<dd>(optional) Pixel value or `auto` to skip. If only top and right values: bottom is assumed to be the same as top and left the same as right.</dd>
<dt>$bottom</dt>
<dd>(optional) Pixel value `auto` to skip. If only top, right, and bottom values: left value is assumed to be the same as right.</dd>
<dt>$left</dt>
<dd>(optional) Pixel value or `auto` to skip.</dd>
</dl>

#### there();
###### Absolute Positioning Shorthand (left-start)
```scss
@include there($left [$top] [$right] [$bottom]);
```

<dl>
<dt>$left</dt>
<dd>Pixel value or `auto` to skip. If only left value: top, right, and bottom are assumed to be the same value.</dd>
<dt>$top</dt>
<dd>(optional) Pixel value or `auto` to skip. If only left and top values: bottom is assumed to be the same as top and right the same as left.</dd>
<dt>$right</dt>
<dd>(optional) Pixel value `auto` to skip. If only left, top, and right values: bottom value is assumed to be the same as top.</dd>
<dt>$bottom</dt>
<dd>(optional) Pixel value or `auto` to skip.</dd>
</dl>

#### animate();
###### Transform with Translate and Transform-Origin
```scss
@include animate($transform, $transition, [$transform-origin]);
```

<dl>
<dt>$transform</dt>
<dd>Valid CSS transform value</dd>
<dt>$transition</dt>
<dd>Valid CSS transition value as a Variable Object</dd>
<dt>$transform-origin</dt>
<dd>(optional) Valid CSS transform-origin value</dd>
</dl>

#### change();
###### Transform with Transform-Origin

```scss
@include change($transform, $transform-origin);
```

<dl>
<dt>$transform</dt>
<dd>Valid CSS transform value</dd>
<dt>$transform-origin</dt>
<dd>Valid CSS transform-origin value</dd>
</dl>

#### view();
###### Perspective with Perspective-Origin

```scss
@include view($perspective, $perspective-origin);
```

<dl>
<dt>$perspective</dt>
<dd>Valid CSS perspective value</dd>
<dt>$perspective-origin</dt>
<dd>Valid CSS perspective-origin value</dd>
</dl>

#### size();
###### Width and Height Shorthand
```scss
@include size($width [$height]);
```

<dl>
<dt>$width</dt>
<dd>Pixel/Percentage value</dd>
<dt>$height</dt>
<dd>(optional) Pixel/Percentage value. If blank, height is assumed to be the same as width.</dd>
</dl>

#### bound();
###### SVG Stroke Shorthand
```scss
@include bound($size $color [$type]);
```

<dl>
<dt>$size</dt>
<dd>Number value</dd>
<dt>$color</dt>
<dd>Color value</dd>
<dt>$type</dt>
<dd>(optional) `dashed` or `dotted`</dd>
</dl>

#### xy();
###### Position with Left and Top
```scss
@include xy($left $top);
```

<dl>
<dt>$left</dt>
<dd>Pixel/Percentage value</dd>
<dt>$top</dt>
<dd>Pixel/Percentage value</dd>
</dl>

#### circle();
###### Create a Circle
```scss
@include circle($diameter);
```

<dl>
<dt>$diameter</dt>
<dd>Pixel value</dd>
</dl>

#### oval();
###### Create an Oval
```scss
@include oval($width $height);
```

<dl>
<dt>$width</dt>
<dd>Pixel value</dd>
<dt>$height</dt>
<dd>Pixel value</dd>
</dl>

#### triangle();
###### Create a Triangle
```scss
@include triangle($width $height, $color, [$rotate]);
```

<dl>
<dt>$width</dt>
<dd>Pixel value</dd>
<dt>$height</dt>
<dd>Pixel value</dd>
<dt>$color</dt>
<dd>Color value</dd>
<dt>$rotate</dt>
<dd>(optional) Degree value</dd>
</dl>

#### parallelogram();
###### Create a Parallelogram
```scss
@include parallelogram($width $height, $skew);
```

<dl>
<dt>$width</dt>
<dd>Pixel value</dd>
<dt>$height</dt>
<dd>Pixel value</dd>
<dt>$skew</dt>
<dd>Degree value</dd>
</dl>

#### heart();
#### Create a Heart
```scss
@include heart($width, $color);
```

<dl>
<dt>$width</dt>
<dd>Pixel value</dd>
<dt>$color</dt>
<dd>Color value</dd>
</dl>

#### ratio();
###### Have an Element Maintain a Ratio
```scss
@include ratio($width, [$length]);
```

<dl>
<dt>$width</dt>
<dd>Number value</dd>
<dt>$length</dt>
<dd>(optional) Number value. If blank, 1:1 ratio is assumed.</dd>
</dl>

#### opaque();
###### Opacity with Blend Mode
```scss
@include opaque($amount, $type);
```

<dl>
<dt>$amount</dt>
<dd>Number value (0–1)</dd>
<dt>$type</dt>
<dd>Type of blend mode (multiply, screen, etc.)</dd>
</dl>

#### maxwidth(){};
###### Media Query with Max-width
```scss
@include maxwidth($breakpoint){ content };
```

<dl>
<dt>$breakpoint</dt>
<dd>Pixel value</dd>
</dl>

#### minwidth(){};
###### Media Query with Min-width
```scss
@include minwidth($breakpoint){ content };
```

<dl>
<dt>$breakpoint</dt>
<dd>Pixel value</dd>
</dl>

#### between(){};
###### Media Query with Min-width and Max-width
```scss
@include between($min, $max){ content };
```

<dl>
<dt>$min</dt>
<dd>Pixel value</dd>
<dt>$max</dt>
<dd>Pixel value</dd>
</dl>

#### numName(){};
###### Create Classes/IDs with a Common Name and Sequential Numbers
```scss
@include numName($type, $name, $end, [$start]){ content };
```

<dl>
<dt>$type</dt>
<dd>`class` or `id`</dd>
<dt>$name</dt>
<dd>Text value</dd>
<dt>$end</dt>
<dd>Number value. Defines number to stop at.</dd>
<dt>$start</dt>
<dd>(optional) Number value. Defines what number to start with. Default is 1.</dd>
</dl>

#### preName(){};
###### Create Classes/IDs with a Common Prefix on Different Names
```scss
@include preName($type, $prefix, $names){ content };
```

<dl>
<dt>$type</dt>
<dd>`class` or `id`</dd>
<dt>$prefix</dt>
<dd>Text value</dd>
<dt>$names</dt>
<dd>Text value. Comma seprated list.</dd>
</dl>

#### postName(){};
###### Create Classes/IDs with a Common Name on Different Postfixes
```scss
@include postName($type, $postfix, $names){ content };
```

<dl>
<dt>$type</dt>
<dd>`class` or `id`</dd>
<dt>$postfix</dt>
<dd>Text value</dd>
<dt>$names</dt>
<dd>Text value. Comma seprated list.</dd>
</dl>

#### flowage();
###### Overflow X and Y Shorthand
```scss
@include flowage($x $y);
```

<dl>
<dt>$x</dt>
<dd>CSS overflow-x value</dd>
<dt>$y</dt>
<dd>CSS overflow-y value</dd>
</dl>


#### shades();
###### Lighten or Darken a Color
```scss
@include shades($color, $amount);
```

<dl>
<dt>$color</dt>
<dd>Color value</dd>
<dt>$amount</dt>
<dd>Number value. Positive numbers will lighten and negative numbers will darken.</dd>
</dl>
