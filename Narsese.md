OpenNARS's syntax is mostly compatible with OpenNAR's: https://github.com/opennars/opennars/wiki/Narsese-Grammar-(Input-Output-Format)
Most of Narsese is supported, but there are minor differences: Custom truth values are added by appending {0.0 0.9} instead of %0.0;0.9% And an image 

```(/,rel,_,b)``` is written as 

```(rel /1 b)```, and an image 

```(/,rel,a,_)``` as 

```(rel /2 a)```, same for \\ with \\1 and \\2.

Also: it does not need commas, doesn't distinguish between < and (, and supports infix format.
So 

```<(|,a,b) --> M>.``` can be written as 

```<(a | b) --> M>.``` or even as

```((a | b) --> M).```

Note: Spaces cannot be omitted.