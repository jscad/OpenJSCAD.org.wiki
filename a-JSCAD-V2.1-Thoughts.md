Websites
* _**WILL NOT FIX**_ bring back V1 website as part of openjscad.org (Do not own namespace.)
* NEW component sharing site

Packages
* switch to Rollup (replace browserify)
* create libraries with CommonJS / UMD / ES6 import bindings
* publish CommonJS / UMD / ES6 librares
* update dev dependencies to latest; lerna, etc.

Array Utils
* [X] move array utility functions from modeling to here
* [X] split out functions into separate source
* [X] add tests if not available
* [X] add documentation and generate docs
* [X] expose @jscad/array-utils in cli and web apps

Modeling
* new dependency; Array Utils (NOTE: These can be exposed as modeling/utils to maintain API)
* Math
  * [x] upgrade maths to mirror the API of glmatrix (no optional parameters)
  * [x] remove vec3.unit(), update libraries to use vec3.normalize() instead
  * [x] add both clone and copy functions
    * clone creates a new array from values of the old array; one parameter
    * copy copies the values from the old array into the new array; two parameters
  * remove utils/clamp.js and utils/quantizeForSpace.js
* Geometries (immutable)
  * add both clone (shallow) and clone (deep) functions
    * cloneShallow() creates a new object using Object.assign()
    * cloneDeep() creates a new object by making new allocations of everything
  * [x] correct to retain user attributes (color, name, etc)
    * NOTE: applyTransforms() must reset transforms with a NEW mat4 allocation
  * move slice to geometries
* Connectors
  * re-implement as supported geometry (anonymous object form)
    * contains plane, and perpendicular (vector)
    * created from...
      * plane and perpendicular
      * three points (of plane), and perpendicular
      * closest point on GEOMETRY to POINT, and perpendicular
  * adding attributes (name, id, etc) is possible
  * usable as parameter to transforms; align, center, mirror, rotate, scale, translate ==> transform(mat4)
* Curves
  * NEW arc
  * NEW nurbs
* Booleans
  * change to use mergePolygons (replace retesselate)
  * dynamic ESP for boolean operations
  * [X] convert trees to ES5 Classes
  * [X] NEW scission() to break up solids into pieces #517
  * NEW union / intersect / subtract for paths (See http://tavmjong.free.fr/INKSCAPE/MANUAL/html/Paths-Combining.html)
* Expansions
  * rewrite 3D expand / contract
  * NEW 3D offset
* Extrusions
  * [X] NEW projection() from 3D to 2D
* Hulls
  * NEW 3D minkowski ?
* Text
  * fix vectorChar() to return an array of segments just like vectorText() ?
  * change vectorChar() and vectorText() to return array of path2 objects ?
  * remove vectorChar() from exposed API ?
* Primitives
  * NEW bezier primitive ?
  * NEW triangle primitive
* Transforms
  * center becomes alias to align
* Measurements
  * [X] use WeakMap for caching measurements
  * [X] NEW measureCenter
  * [X] NEW measureCenterOfMass
  * [X] NEW measureBoundingSphere
  * [X] NEW measureDimensions; width, height, depth
* NEW pipeline operation (see https://github.com/jscad/csg.js/issues/114 )
* REMOVE
  * Orthonormalbasis
  * [X] isRetesselated attribute from geom3
  * fromPointsAndPlane() from poly3

Core
* add 'use' method to include / use a single source file (remote loading)
* rework logic for drag-n-drop of STL file
  * conversion should happen BEFORE evaluation
  * conversions should create a new file system entry, which is passed into evaluation
  * add conversion task to worker thread?
* [X] split out ‘most’ based code and move to web; observable-utils and sideEffects
* [X] rework core to separate vtree
* rework evaluation to support async functions, both cli and web
* [X] expose @jscad/array-utils as part of webRequire
* remove support for V1 designs

Web
* [X] suck in most-gestures package, and eliminate dependency
* [X] improved performance by controlling rendering loops
* [X] implement options
  * [X] Enable zoom to fit
* remove options
  * [X] Enable Experimental Geometry Caching
  * Storage path of settings
  * Convert external formats to JSCAD scripts
* NEW options
  * Units; micrometer, millimeter, meter, kilometer, inch, feet, yard, mile
* review storage, as things seems overly complicated and unnecessary
* themes
  * [X] add more
  * enhance to supply more color variations ?
* editor, add autocomplete for JSCAD API ?
* [X] performance; replace JSON comparisons with id comparisons
* remove support for V1 designs

Renderer
* allow geometry to specify the style of lighting applied
* allow geometry to specify a texture
* [X] change to use matrix in geometries
* [X] fix to allow geometries with more than 65K polygons / points (dies an ugly death now)
* use WeakMap to track previous solids / geometry
* add list of supporting frameworks to README
* improve direct conversions into buffers
* [X] implement DrawLines for 2D geometry, and rework code
* render slices

Desktop (NEW)
* create VUE / React based Desktop APP
* reload files via livereload, NOT browser based crap
* uses VTREE for caching of objects
* full control of view; colors, axes, grid, smoothing, etc.
* selection of viewed geometries
* full control of IO deserialization / serialization options
  * units; micrometer, millimeter, meter, kilometer, inch, feet, yard, mile
* orientation of view in upper right corner

IO
* [X] Create tests for colors
  * [X] colors on solids are exported as a property of shapes
  * [X] colors on polygons are exported as a property of faces, etc
  * [X] export VS import
* Create / expose documentation for all deserializers and serializers
* Add sections to explain conversions, which can be found in the code
* [X] Switch XML parsing to https://github.com/lddubeau/saxes
  * [X] AMF deserializer
  * [X] SVG deserializer

Other
* create jsfiddle based component for posting bugs / small tests
* JSCAD language (API) definitions for VIM / EMACS ? maybe TS definitions are enough
* portal for sharing designs / parts

README Fixes
* [X] OpenJSCAD.org on main README, strange links, missing logo
* [X] Remove maxAge from badges
* [X] Review all badges for consistency

Cleanup
* [X] remove unused files
  * MAKEFILE
  * *old* files
  * remove unused CSS files
  * remove unused HTML files
  * remove old *.md files
* [X] remove unused directories
  * *old* directories
* [X] remove unused packages
  * ui/csg-viewer