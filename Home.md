# Turntable Documentation
All references are in **SCSS**.

#### Variable Objects
Some CSS values are comma seperated, so some `@include`s will need those values as variable objects. To create one, just wrap the values in parentheses.

```scss
@include example((value, value, value))
```

#### Types of Values
<dl>
<dt>Number value</dt>
<dd>3</dd>
<dt>String value</dt>
<dd>"words and such"</dd>
<dt>Pixel value</dt>
<dd>12px</dd>
<dt>Percentage value</dt>
<dd>50%</dd>
<dt>Text value</dt>
<dd>plain text</dd>
<dt>Color value</dt>
<dd>#000, rgb(231,31,89)</dd>
</dl>
