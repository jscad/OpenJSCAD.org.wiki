These are **thoughts** about V3 of JSCAD, which includes API breaking changes across several core libraries. Some of these **thoughts** may become impractical or undesirable, so consider everything in flux and changing.

In addition, CLI / WEB applications will require changes in order to support the core library changes.

#### Packages

* [X] switch to Rollup (replace browserify) to package libraries with UMD / ES6 import bindings
  * NOTE: web UI cannot use Rollup due to webworkify / most libraries
* [X] publish UMD / ES6 librares

#### Modeling

| Geometry | V2 | V3 | Notes |
| -------- | -------------  | ------ | --- |
| geom2    | { sides: [[vec2, vec2],...] } | { outlines: [[vec2, ...], ...] } | transforms |
| geom3    | { polygons: [poly3, ...] } | { polygons: [poly3, ...] } | transforms |
| path2    | { points: [vec2, ...], isClosed: false } | { points: [vec2, ...], isClosed: false } | transforms |
| path3    | NA | { vertices: [vec3, ...], isClosed: false } | transforms |
| poly2    | { vertices: [vec2, ...] } | { points: [vec2, ...] } |  |
| poly3    | { vertices: [vec3, ...] } | { vertices: [vec3, ...] } |  |
| slice    | { edges: [[vec3, ...], ...] } | { contours: [[vec3, ...], ...] } |  |
 
* NEW add dependency on array-utils (and drop duplicate functions)
* [X] Rework 2D booleans to use martinez
* [X] Rework poly2 into a complete geometry
* [X] Rework geom2 into a list of outlines
* [X] Rework slice into a list of contours
* [X] Move slice to geometries
* [X] Add slice to measurements
* [X] Remove extrudeRectangular
* [X] Rework OrthonormaFormula for providing to/from matrices
* [X] Rework vectorChar() and vectorText() to return array of path2 objects #1067
* [X] Rework options to vectorChar() and vectorText() to align with the general API
* Rework extrudeRotate to support axis rotation #1277 
* Rework expand 3D
* [X] Allow empty / sparse lists in all operations
* [X] Allow empty geometries in all operations
* [X] Unify offset and expand, and add a new parameter to control
* [X] Correct parameter names which are not camelCase
* Remove axes parameter for ellipsoid
* [X] Unify poly3.create and poly3.fromPoints
* [X] Unify geom2.create and geom2.fromPoints
* [X] remove to/fromCompactBinary functions from geometries
* NEW union / intersect / subtract for paths (See http://tavmjong.free.fr/INKSCAPE/MANUAL/html/Paths-Combining.html)
* NEW add support for GLOBAL segments
* NEW add support for GLOBAL EPS
* NEW Connectors
  * re-implement as supported geometry (anonymous object form)
    * contains plane, and perpendicular (vector)
    * created from...
      * plane and perpendicular
      * three points (of plane), and perpendicular
      * closest point on GEOMETRY to POINT, and perpendicular
  * adding 'properties' (name, id, etc) is possible
  * usable as parameter to transforms; align, center, mirror, rotate, scale, translate ==> transform(mat4)
* NEW Curves (See http://verbnurbs.com/ for inspiration)
  * NEW arc
  * NEW nurbs
* NEW pipeline operation (see https://github.com/jscad/csg.js/issues/114 )
* NEW simplify for path2/path3/geom2/geom3 (see https://github.com/mourner/simplify-js and ??)
* NEW scission for geom2
* [X] NEW path3 geometry for support of 3D arcs, etc
* NEW add resize() to transforms, much like align()

#### IO Sub-packages

* [X] Drop GCODE support / code
* [X] NEW functionality for converting external formats to JSCAD (separate functionality from Core)
* [X] NEW 3MF deserializer
* [X] Package all IO libraries as UMD and ES modules
* [X] Publish all IO libraries
* [] Add support for path3 to X3D and DXF IO packages

Note: AMF and SCAD packages will be kept but not included until someone ports the code to V3.

#### Utility Sub-packages

* [X] move array-utils out of utils
* [X] package as UMD and ES libraries

#### Core

* NEW 'use' function to include / evaluate a single source file (remote loading)
* Rework evaluation to support async functions, both cli and web
  * [X] cli evaluation requires dynamic import (async)
  * web ??
* [X] Rework to use NEW IO functionality

#### CLI Application 

* [X] Rework to call main asynchronous 
* [X] Rework to remove AMF support
* [X] Replace parameter parsing with Commander (new style)
* Rework conversions to deserialize geometries, not source

#### Web UI Application 

* Create reusable viewer components
* Rework to call main asynchronous 
* Rework to remove AMF support

#### Renderer

* [X] Adjust viewer for geom2 changes
* NEW conversion and rendering of slice
* NEW conversion and rendering of path3
* [X] Package as UMD and ES libraries

#### Website

* Prepare to host both V2 and V3
  * [X] create V2 hosting area
  * [X] duplicate V2 WEBUI
  * [X] duplicate V2 DOCWIKI
  * NEW home page
* Publish V3
  * [X] create V3 hosting area
  * [X] create V3 UI from jscadui
  * [X] create V3 docs
  * duplicate DOCWIKI for V3
