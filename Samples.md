### Predefined Rules

##### 1. Basic

#### Center with Absolute Positioning
```scss
@include ctrAbs;
//or
@extend %ctrAbs;
```

#### Center with Flexbox
```scss
@include ctrBox;
//or
@extend %ctrBox;
```

#### Font Antialiasing for OSX
```scss
@include smoothFonts;
//or
@extend %smoothFonts;
```

#### No Text Size Adjusting
```scss
@include noTextAdjust;
//or
@extend %noTextAdjust;
```

#### Remove Default Appearance
```scss
@include noDefault;
//or
@extend %noDefault;
```

#### No User Selecting
```scss
@include noSelect;
//or
@extend %noSelect;
```

#### Use Widescreen 16:9 Ratio
```scss
@include widescreen;
//or
@extend %widescreen;
```

##### 2. With Options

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
