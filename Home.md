# LibFile: attachable_text3d.scad

OpenSCAD module for creating blocks of 3D text that are attachable with BOSL2.

OpenSCAD provides a rudimentary [`text()` built-in function](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Text),
but only for 2D models. [BOSL2](https://www.github.com/revarbat/BOSL2/) takes that a step further, and provides
a [`text3d()` module](https://github.com/revarbat/BOSL2/wiki/shapes3d.scad#module-text3d), and those models may be
attached to other BOSL2 attachable primatives. This attachability limitation is because
post hoc dimension information of models within OpenSCAD is not available, and BOSL2 leverages the built-in `text()` to create
`text3d()` models.
So, while you can attach text to a shape, you cannot attach a shape to text, nor can you attach text to text. BOSL2
doesn't have the dimensioning information to know how to position objects onto text models which, you know,
that's fair: OpenSCAD itself doesn't really *know* itself what the dimensions of text models are.

Currently, you can only attach text to other shapes with a known geometry, like this:
```
cube([20, 20, 5])
   attach(TOP, BOTTOM)
      text3d("x");
```

**Figure 1:** 

![image](https://user-images.githubusercontent.com/19860563/235552689-901052d4-c4a6-4449-bf80-a1388c0e90cf.png)

You can't reverse that order; and, you can't attach models created with `text3d()` to other text models created
similarly.

Circa 2018, [Alexander Pruss](https://www.thingiverse.com/arpruss/designs) took a subset of the available
fonts within OpenSCAD and measured their output, then
consolidated those measurements into a library called [fontmetrics](https://www.thingiverse.com/thing:3004457). This
library provides fairly accurate per-character dimensions for a variety of font faces and styles, and at various sizes,
with the intention of providing decent word-wrapping text modules. A side effect of those modules is the availability
of a `measureTextBounds()` function, which does precisely what it's named: given some text and optionally a font
and a sizing, return a bounding dimension.

**The `attachable_text3d.scad` library - this file - marries BOSL2 bi-directional attachability and `fontmetrics.scad`-measured text
dimensions into a set of modules that produce attachable 3D text:** that is, modeled 3D objects that can use BOSL2's
[attachments](https://github.com/revarbat/BOSL2/wiki/attachments.scad) functionality to join text to other text, arbitrary
shapes, or existing attachment-aware models.

**Figure 2:** anchorable, attachable text:

![image](https://user-images.githubusercontent.com/19860563/235552730-02ed0d33-32aa-45af-a841-ed9d4dd665db.png)

`attachable_text3d()` and its ilk create an attachable rectangle around the output of `text3d()`, by measuring the size of the
text being fed into `text3d()` and then wrapping that model with `attachable()` using that boundary sizing.
This means you can reverse the above operation that attaches text to things, and instead attach things to text, like so:
```
attachable_text3d("x")
   attach(BOTTOM, TOP)
      cube([20, 20, 5]);
```

**Figure 3:** 

![image](https://user-images.githubusercontent.com/19860563/235552761-9767cf02-2665-4611-a420-32e61ba9fc82.png)

It also means you can join blocks of text with other blocks, as though they were simple BOSL2 rectangles:
```
attachable_text3d("z", font="Webdings")
    attach(RIGHT, LEFT, overlap=-2)
        attachable_text3d("No Smoking");
```

**Figure 4:** 

![image](https://user-images.githubusercontent.com/19860563/235552791-5030121e-fbba-478d-9ff3-ff54a4bbb5b5.png)


To use, add the following lines to the beginning of your file:

    include <BOSL2/std.scad>
    include <attachable_text3d.scad>


You must additionally have the `fontmetrics.scad` and `fontmetricsdata.scad`
libraries by Alexander Pruss installed. Source these from
https://www.thingiverse.com/thing:3004457.
These libraries are available under a CC-BY-4.0 license.

## Table of Contents

1. [Section: Attachable Text Modules](#section-attachable-text-modules)
    - [`attachable_text3d()`](#module-attachable_text3d)

2. [Section: Boundary Functions](#section-boundary-functions)
    - [`attachable_text3d_boundary()`](#function-attachable_text3d_boundary)

3. [Section: Constants](#section-constants)
    - [`AT3D_DEFAULT_FONT`](#constant-at3d_default_font)
    - [`AT3D_DEFAULT_SIZE`](#constant-at3d_default_size)
    - [`AT3D_DEFAULT_HEIGHT`](#constant-at3d_default_height)
    - [`AT3D_DEFAULT_PAD`](#constant-at3d_default_pad)
    - [`AT3D_DEFAULT_LINE_SPACING`](#constant-at3d_default_line_spacing)
    - [`AT3D_DEFAULT_ALIGNMENT`](#constant-at3d_default_alignment)
    - [`AT3D_DEFAULT_SPACING`](#constant-at3d_default_spacing)
    - [`AT3D_DEFAULT_DIRECTION`](#constant-at3d_default_direction)
    - [`AT3D_DEFAULT_LANGUAGE`](#constant-at3d_default_language)
    - [`AT3D_DEFAULT_SCRIPT`](#constant-at3d_default_script)
    - [`AT3D_DEFAULT_ANCHOR`](#constant-at3d_default_anchor)
    - [`AT3D_DEFAULT_SPIN`](#constant-at3d_default_spin)
    - [`AT3D_DEFAULT_ORIENT`](#constant-at3d_default_orient)
    - [`AT3D_ATTACHABLE_FONTS`](#constant-at3d_attachable_fonts)


## Section: Attachable Text Modules


### Module: attachable_text3d()

**Usage:** 

- attachable_text3d(text);
- attachable_text3d(text, <font="Liberation Sans">, <size=10>, <h=1>, <pad=0>, <align=LEFT>, <spacing=1>, <direction="ltr">, <language="en">, <script="latin">, <anchor=CENTER>, <spin=0>, <orient=UP>);

**Description:** 

Given a string of text `text`, create a single
3D model of that text. The resulting model will have BOSL2 attachable anchor points on it,
and can be positioned and attached to as needed.

`font` must be a font-name and style listed in `AT3D_ATTACHABLE_FONTS`,  because those are the
fonts for which accurate measurements are available. Font families, or families and styles, may be
specified; examples: `font="Times New Roman"`, `font="Liberation Serif:style=Italic"`, `font="Arial:style=Bold Italic"`.
When not specified, `font` defaults to whatever `AT3D_DEFAULT_FONT` is set.

All text is by default aligned to the left. Horizontal alignment can be adjusted by setting `align` to one of 
`LEFT`, `CENTER`, or `RIGHT`.

The anchor bounding box constructed for the text is as wide as the longest single
text element; and, as deep as the sum of text heights of each text element; and, the
height of `h` used. The bounding box for all strings represented within `text`
can be exposed by setting `debug_bounding` to `true`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`text`               | A text string to produce a model of. No default.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`font`               | The name and style of the font to use. Default: `Liberation Sans`
`size`               | The font size to produce text at. Default: `10`
`h`                  | The height (thickness) of the text produced. Default: `1`
`line_spacing`       | Sets the spacing between individual lines of text; this is similar (but not identical) to leading. Default: `0.5`
`pad`                | Padding applied to the boundary anchor box surrounding the generated text. Default: `0`
`align`              | Horizontally align text to one of `LEFT`, `CENTER`, or `RIGHT`. Default: `LEFT`
`spacing`            | The relative spacing multiplier between characters. Default: `1`
`direction`          | The text direction. `ltr` for left to right. `rtl` for right to left. `ttb` for top to bottom. `btt` for bottom to top. Default: `ltr`
`language`           | The language the text is in. Default: `en`
`script`             | The script the text is in. Default: `latin`
`debug_bounding`     | If set to `true`, the text model's bounding box will be inscribed around the produced text. Default: `false`
`anchor`             | Translate so anchor point is at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotate this many degrees around the Z axis after anchoring. Default: `0`
`orient`             | Vector direction to which the model should point after spin. Default: `UP`

**Named Anchors:** In addition to the cardinal anchor points provided by BOSL2, `attachable_text3d()` vends the following six additional named anchors:

Anchor Name | Position Description
----------- | --------------------
`text-left-back`     | The back-left most corner, oriented backwards
`text-left-fwd`      | The forward-left most corner, oriented forwards
`text-center-back`   | The back-center face, oriented backwards
`text-center-fwd`    | The forward-center face, oriented forwards
`text-right-back`    | The top-right most corner, oriented backwards
`text-right-fwd`     | The forward-right most corner, oriented forwards

**Figure 1:** Available named anchors:

![image](https://user-images.githubusercontent.com/19860563/235552835-4286fc2c-c627-46c4-8dba-ee5f0613bfee.png)


**Todo:** 

- There are no vertical alignment options. I'm not thinking of CSS-level of alignment options, just the basic "bottom/center/top" would do.

**Example 1:** A single line of attachable text:

![image](https://user-images.githubusercontent.com/19860563/235552861-65770075-a038-4466-abff-04ee1b8f8f95.png)

    include <BOSL2/std.scad>
    include <attachable_text3d.scad>
    attachable_text3d("Lorem Ipsum");

<br clear="all" /><br/>

**Example 2:** Multiple lines of attachable text; these all are a single attachable model

![image](https://user-images.githubusercontent.com/19860563/235552887-60eef324-df96-41f2-bcd7-5b9b72f72176.png)

    include <BOSL2/std.scad>
    include <attachable_text3d.scad>
    attachable_text3d(["Lorem ipsum dolor sit amet,",
       "consectetur adipiscing elit",
       "sed do eiusmod tempor incididunt",
       "ut labore et dolore magna aliqua."]);

<br clear="all" /><br/>

**Example 3:** attaching multiple text blocks together:

![image](https://user-images.githubusercontent.com/19860563/235552901-27347f56-ad53-48d6-a711-eb3d908f6c9c.png)

    include <BOSL2/std.scad>
    include <attachable_text3d.scad>
    attachable_text3d("Block 1")
      attach(RIGHT, LEFT)
         attachable_text3d(", and ")
            attach(RIGHT, LEFT)
               attachable_text3d("Block 2");

<br clear="all" /><br/>

**Example 4:** non-default fonts and sizes:

![image](https://user-images.githubusercontent.com/19860563/235552919-32d0a514-265b-4342-bd10-bd000d8d0e14.png)

    include <BOSL2/std.scad>
    include <attachable_text3d.scad>
    attachable_text3d("Be Alert", font="Verdana:style=Bold", size=15)
       attach("text-left-fwd", "text-left-back")
          attachable_text3d(["The world needs", "more Lerts."], font="Verdana", size=10);

---

## Section: Boundary Functions


### Function: attachable_text3d_boundary()

**Usage:** 

- boundary = attachable_text3d_boundary(text);
- boundary = attachable_text3d_boundary(texts);
- boundary = attachable_text3d_boundary(texts, &lt;font="Liberation Sans"&gt;, &lt;size=10&gt;, &lt;h=1&gt;, &lt;line_spacing=0.5&gt;, &lt;pad=0&gt;);

**Description:** 

Given a list of strings `texts`, calculate the boundary sizing of all string elements in `texts`
and return them as a sizing `boundary`, a `[x-width, y-depth, h-height]` dimension. `attachable_text3d_boundary()` optionally
takes arguments for sizing, height, line spacing, and padding to inform the dimension returned.

`font` must be a font-name and style listed in `AT3D_ATTACHABLE_FONTS`.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`texts`              | A list of one or more text strings, or one single text string. No default.

<abbr title="These args must be used by name, ie: name=value">By&nbsp;Name</abbr> | What it does
-------------------- | ------------
`font`               | The name and style of the font to use. Default: `Liberation Sans`
`size`               | The font size to produce text at. Default: `10`
`h`                  | The height (thickness) of the text produced. Default: `1`
`line_spacing`       | Sets the spacing between individual lines of text; this is similar (but not identical) to leading. Default: `0.5`
`pad`                | Padding applied to the boundary anchor box surrounding the generated text. Default: `0`
`spacing`            | The relative spacing multiplier between characters. Default: `1`

**Example 1:** 

    include <BOSL2/std.scad>
    include <attachable_text3d.scad>
    boundary = attachable_text3d_boundary("Ipsum");
    // boundary == [36.2821, 9.56907, 1]

<br clear="all" /><br/>

---

## Section: Constants


### Constant: AT3D\_DEFAULT\_FONT

**Description:** 

Default font for `attachable_text3d` modules and functions when no font is specified.
Currently: `Liberation Sans`

---

### Constant: AT3D\_DEFAULT\_SIZE

**Description:** 

Default size for `attachable_text3d` modules and functions when no size is specified.
Currently: `10`

---

### Constant: AT3D\_DEFAULT\_HEIGHT

**Description:** 

Default height for `attachable_text3d` modules and functions when no height is specified.
Height is the thickness of the generated model, into the z-axis.
Currently: `1`

---

### Constant: AT3D\_DEFAULT\_PAD

**Description:** 

Default padding for `attachable_text3d` modules and functions when no padding is specified.
Padding is extra spacing that surrounds the entirety of a text block.
Currently: `0`

---

### Constant: AT3D\_DEFAULT\_LINE\_SPACING

**Description:** 

Default line spacing for `attachable_text3d` modules and functions when no line spacing is specified.
Leading *(in this library)* is the spacing between multiple lines of
text within the same block. It is a constant value, and not subject to
change based on the specified font size, or the measured dimensions of the
font face.
*This is similar, though not identical, to typographical leading.*
Currently: `0.5`

---

### Constant: AT3D\_DEFAULT\_ALIGNMENT

**Description:** 

Default horizontal alignment for `attachable_text3d` modules when no alignment is specified.
Currently: `LEFT`

---

### Constant: AT3D\_DEFAULT\_SPACING

**Description:** 

Default spacing for `attachable_text3d` modules and functions when no spacing is specified.
*This default is pulled from the built-in`text()`, BOSL2's `text3d()`, and from `fontmetric.scad`'s `measureTextBounds()`.*
Currently: `1`

---

### Constant: AT3D\_DEFAULT\_DIRECTION

**Description:** 

Default direction for `attachable_text3d` modules and functions when no direction is specified.
*This default is pulled from the built-in`text()` and BOSL2's `text3d()`.*
Currently: `ltr`

---

### Constant: AT3D\_DEFAULT\_LANGUAGE

**Description:** 

Default language for `attachable_text3d` modules and functions when no language is specified.
*This default is pulled from the built-in`text()` and BOSL2's `text3d()`.*
Currently: `en`

---

### Constant: AT3D\_DEFAULT\_SCRIPT

**Description:** 

Default script for `attachable_text3d` modules and functions when no script is specified.
*This default is pulled from the built-in`text()` and BOSL2's `text3d()`.*
Currently: `latin`

---

### Constant: AT3D\_DEFAULT\_ANCHOR

**Description:** 

Default anchor for `attachable_text3d` modules and functions when no anchor is specified.
Currently: `CENTER`

---

### Constant: AT3D\_DEFAULT\_SPIN

**Description:** 

Default spin for `attachable_text3d` modules and functions when no spin is specified.
Currently: `0`

---

### Constant: AT3D\_DEFAULT\_ORIENT

**Description:** 

Default orientation for `attachable_text3d` modules and functions when no orient is specified.
Currently: `UP`

---

### Constant: AT3D\_ATTACHABLE\_FONTS

**Description:** 

A sorted list of all known fonts within `fontmetricsdata.scad` that have
sufficient measurement information so as to use them in attachable modules.
*This list is dynamically generated at runtime.*

---

