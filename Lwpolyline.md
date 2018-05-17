## LWPOLYLINES

- [Introduction](#introduction)
- [Constructors](#constructors)
- [Public Methods](#public-methods)

### Introduction
Lwpolylines or polylines "poly" for many and lines well .. for lines. They are an AutoCAD entity that is made of many lines. There are many benifits of drawing with polylines over drawing with lines. Firstly is the fact that polylines can also have arced segments within them. Secondly, they can be closed and therefore provide a defined area. Another useful property is that they are the basis for hatches, another extremely useful AutoCAD Entity. 

### Class layout

#### Constructors
		explicit lwpolyline(lwpolyline_buffer&);

This constructor uses a lwpolyline_buffer to create a polyline. The lwpolyline_buffer is usually only used in the inital extraction process of the drawing. 

		explicit lwpolyline(const line& l);

Lines can be explicitly converted to lwpolylines using this function and the [to_lwpolyline]() Function that is from the [Line]() class.


#### Public Methods

