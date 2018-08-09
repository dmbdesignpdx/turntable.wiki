# Turntable Documentation

<br>

[**Record Collection**](https://github.com/dmbdesignpdx/turntable/wiki/record-collection)

[**The Mixer**](https://github.com/dmbdesignpdx/turntable/wiki/the-mixer)

[**Presets**](https://github.com/dmbdesignpdx/turntable/wiki/presets)

<br>

#### Variable Groups

Some CSS values are comma seperated, so some `@include`s will need those values as variable groups. To create one, just wrap the values in parentheses.

```scss
@include example((value, value, value))
```

<br>

#### Data Types

<dl>
<dt>&lt;number&gt;</dt>
<dd>Any real number: 3, 0.78, -5</dd>
<dt>&lt;string&gt;</dt>
<dd>Text surrounded by single or double quotes: "words and such"</dd>
<dt>&lt;pixel&gt;</dt>
<dd>Any real number using the <code>px</code> unit: 12px</dd>
<dt>&lt;percentage&gt;</dt>
<dd>Any real number using the <code>%</code> unit: 50%</dd>
<dt>&lt;text&gt;</dt>
<dd>Plain text with no quotes: just plain and simple</dd>
<dt>&lt;color&gt;</dt>
<dd>Any CSS color type: rgb(231,31,89), #000</dd>
<dt>&lt;variable-group&gt;</dt>
<dd>A group of values surrounded by parenthesis: (2px, solid)</dd>
<dt>&lt;css-value&gt;</dt>
<dd>Any valid CSS value: block, left, none</dd>
</dl>

<br>


