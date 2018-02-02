### Custom Mixins

- [**animate**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#animate)
- [**between**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#between)
- [**bound**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#bound)
- [**change**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#change)
- [**circle**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#circle)
- [**flowage**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#flowage)
- [**heart**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#heart)
- [**max**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#max)
- [**min**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#min)
- [**numName**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#numname)
- [**opague**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#opague)
- [**oval**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#oval)
- [**parallelogram**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#parallelogram)
- [**postName**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#postname)
- [**preName**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#prename)
- [**ratio**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#ratio)
- [**size**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#size)
- [**target**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#target)
- [**there**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#there)
- [**triangle**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#triangle)
- [**view**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#view)
- [**where**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#where)
- [**xy**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection#xy)

<br>

#### animate()

###### Transform with Transition and Transform-Origin

```scss
@include animate($transform, $transition [, $transform-origin]);
```

<dl>
<dt>$transform</dt>
<dd>CSS <code>transform</code> value</dd>
<dt>$transition</dt>
<dd>CSS <code>transition</code> value as a <i>Variable Object</i></dd>
<dt>$transform-origin</dt>
<dd>(optional) CSS <code>transform-origin</code> value</dd>
</dl>

<br>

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

<br>

#### bound()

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
<dd>(optional) <code>dashed</code> or <code>dotted</code></dd>
</dl>

<br>

#### change()

###### Transform with Transform-Origin

```scss
@include change($transform, $transform-origin);
```

<dl>
<dt>$transform</dt>
<dd>CSS <code>transform</code> value</dd>
<dt>$transform-origin</dt>
<dd>CSS <code>transform-origin</code> value</dd>
</dl>

<br>

#### circle()

###### Create a Circle

```scss
@include circle($diameter);
```

<dl>
<dt>$diameter</dt>
<dd>Pixel value</dd>
</dl>

<br>

#### flowage()

###### Overflow X and Y Shorthand

```scss
@include flowage($x $y);
```

<dl>
<dt>$x</dt>
<dd>CSS <code>overflow-x</code> value</dd>
<dt>$y</dt>
<dd>CSS <code>overflow-y</code> value</dd>
</dl>

<br>

#### heart()

###### Create a Heart

```scss
@include heart($width, $color);
```

<dl>
<dt>$width</dt>
<dd>Pixel value</dd>
<dt>$color</dt>
<dd>Color value</dd>
</dl>

<br>

#### max(){}

###### Media Query with Max-width


```scss
@include max($breakpoint) {
   // content
};
```

<dl>
<dt>$breakpoint</dt>
<dd>Pixel value</dd>
</dl>

<br>

#### min(){}

###### Media Query with Min-width

```scss
@include min($breakpoint) {
   // content
};
```

<dl>
<dt>$breakpoint</dt>
<dd>Pixel value</dd>
</dl>

<br>

#### numName(){}

###### Create Classes/IDs with a Common Name and Sequential Numbers

```scss
@include numName($type, $name, $end [, $start]) {
   // content
};
```

<dl>
<dt>$type</dt>
<dd><code>class</code> or <code>id</code></dd>
<dt>$name</dt>
<dd>Text value</dd>
<dt>$end</dt>
<dd>Number value. Defines number to stop at.</dd>
<dt>$start</dt>
<dd>(optional) Number value. Defines what number to start with. Default is 1.</dd>
</dl>

<br>

#### opaque()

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

<br>

#### oval()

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

<br>

#### parallelogram()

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

<br>

#### postName(){}

###### Create Classes or IDs of a Common Name with Different Suffixes

```scss
@include postName($type, $suffix, $names) {
   // content
};
```

<dl>
<dt>$type</dt>
<dd><code>class</code> or <code>id</code></dd>
<dt>$suffix</dt>
<dd>Text value</dd>
<dt>$names</dt>
<dd>Text value. Comma seprated list.</dd>
</dl>

<br>

#### preName(){}

###### Create Classes or IDs of a Common Prefix with Different Names

```scss
@include preName($type, $prefix, $names) {
   // content
};
```

<dl>
<dt>$type</dt>
<dd><code>class</code> or <code>id</code></dd>
<dt>$prefix</dt>
<dd>Text value</dd>
<dt>$names</dt>
<dd>Text value. Comma seprated list.</dd>
</dl>

<br>

#### ratio()

###### Have an Element Maintain a Ratio

```scss
@include ratio($width [, $length]);
```

<dl>
<dt>$width</dt>
<dd>Number value</dd>
<dt>$length</dt>
<dd>(optional) Number value. If blank, 1:1 ratio is assumed.</dd>
</dl>

<br>

#### size()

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

<br>

#### target(){}

###### Target a browser using a predifined `@supports` argument

```scss
@include target($browser) { 
	// content 
};
```

<dl>
<dt>$browser</dt>
<dd>Text value. <code>blink</code> (for Chrome and Opera), <code>safari</code>, <code>firefox</code>, <code>edge</code></dd>
</dl>

<br>

#### there()

###### Absolute Positioning Shorthand (Left-Start)

```scss
@include there($left [$top] [$right] [$bottom]);
```

<dl>
<dt>$left</dt>
<dd>Pixel value or <code>auto</code> to skip. If only left value: top, right, and bottom are assumed to be the same value.</dd>
<dt>$top</dt>
<dd>(optional) Pixel value or <code>auto</code> to skip. If only left and top values: bottom is assumed to be the same as top and right the same as left.</dd>
<dt>$right</dt>
<dd>(optional) Pixel value <code>auto</code> to skip. If only left, top, and right values: bottom value is assumed to be the same as top.</dd>
<dt>$bottom</dt>
<dd>(optional) Pixel value or <code>auto</code> to skip.</dd>
</dl>

<br>

#### triangle()

###### Create a Triangle

```scss
@include triangle($width $height, $color [, $rotate]);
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

<br>

#### view()

###### Perspective with Perspective-Origin


```scss
@include view($perspective, $perspective-origin);
```

<dl>
<dt>$perspective</dt>
<dd>CSS <code>perspective</code> value</dd>
<dt>$perspective-origin</dt>
<dd>CSS <code>perspective-origin</code> value</dd>
</dl>

<br>

#### where()

###### Absolute Positioning Shorthand (Top-start)

```scss
@include where($top [$right] [$bottom] [$left]);
```

<dl>
<dt>$top</dt>
<dd>Pixel value or <code>auto</code> to skip. If only top value: right, bottom, and left are assumed to be the same value.</dd>
<dt>$right</dt>
<dd>(optional) Pixel value or <code>auto</code> to skip. If only top and right values: bottom is assumed to be the same as top and left the same as right.</dd>
<dt>$bottom</dt>
<dd>(optional) Pixel value <code>auto</code> to skip. If only top, right, and bottom values: left value is assumed to be the same as right.</dd>
<dt>$left</dt>
<dd>(optional) Pixel value or <code>auto</code> to skip.</dd>
</dl>

<br>

#### xy()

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
