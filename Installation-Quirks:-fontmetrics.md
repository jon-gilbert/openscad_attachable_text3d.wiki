The fontmetrics.scad library this project depends on has a minor bug in its library. It's easily rectified, as detailed below:

At line 27 of the `fontmetrics.scad` library, a function `_isString()` is defined that compares `v` with an empty string, `""`. This breaks under certain circumstances. 

A more thorough, safer implementation is to use OpenSCAD's built-in `is_string()` function (available as of their 2019.05 release). You can make that change directly into `fontmetrics.scad` as such:

```
27c27
< function _isString(v) = v >= "";
---
> function _isString(v) = is_string(v);
```


