# Installation

To use `attachable_text3d.scad`, save it from this repository into your OpenSCAD library directory for your platform:
- Linux: $HOME/.local/share/OpenSCAD/libraries/
- Mac OS X: $HOME/Documents/OpenSCAD/libraries/
- Windows: My Documents\OpenSCAD\libraries\

## Required OpenSCAD Version

Using the `openscad_attachable_text3d` library requires OpenSCAD 2021.01 or later. Visit https://openscad.org/ for installation instructions.


## Requried External Libraries

### BOSL2

You'll need the Belfry OpenSCAD Library (v.2). Authored by a number of contributors. Located at https://github.com/revarbat/BOSL2

To download this library, follow the instructions provided at https://github.com/revarbat/BOSL2#installation

### fontmetrics

Fontmetrics - Measuring and wrapping text in OpenSCAD, authored by Alexander Pruss, is located at https://www.thingiverse.com/thing:3004457

To use this library and its datafile, download both `fontmetrics.scad` and `fontmetricsdata.scad` from https://www.thingiverse.com/thing:3004457/files into your OpenSCAD library directory.

#### Installation Notes for fontmetrics

The fontmetrics.scad library this project depends on has a minor bug in its library. It's easily rectified, as detailed below:

At line 27 of the `fontmetrics.scad` library, a function `_isString()` is defined that compares `v` with an empty string, `""`. This breaks under certain circumstances. 

A more thorough, safer implementation is to use OpenSCAD's built-in `is_string()` function (available as of their 2019.05 release). You can make that change directly into `fontmetrics.scad` as such:

```
27c27
< function _isString(v) = v >= "";
---
> function _isString(v) = is_string(v);
```

