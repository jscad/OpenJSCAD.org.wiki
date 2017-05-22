These tests were conducted to verify core functionality across current versions of browsers.
* Firefox 53.0.3 (64-bit)
* Chrome 58.0.3029.110 (64-bit)
* Safari 10.1.1 (10603.2.5)
* Opera 44.0.2510.1218

Test Results for Browsers on Mac OS X (10.10.5)

Completed 2017.04.15

### Functional Tests - Pages

#### Test index.html

Test Interactive Parameters
* Load Balloons example, and set Instant Update
* Change each parameter to verify instant update
* Verify the design (viewer) reflects the provided parameters

Results:

    | Function               | Firefox | Chrome  | Safari  | Opera   |
    | Interactive Parameters | Pass    | Pass    | Pass    | Pass    |

Test URL Links
* Create a special URL using the '#' parameter for the link
* Input the special URL into the browser, and load the URL
* Verify the design reflects the link provided

Example URL:
http://110.4.181.190:7443/openjscad/#http://110.4.181.190:7443/openjscad/examples/example006.jscad

Results:

    | Function               | Firefox | Chrome  | Safari  | Opera   |
    | Interactive Parameters | Fail    | Fail    | Fail    | Fail    |

Test Local Storage
* Load the Axis Coupler example
* Change one the parameters
* Save the design to local storage (Using key strokes; command+s)
* Close the browser
* Load the browser and verify that the saved design and parameters are restored

Results:

    | Function               | Firefox | Chrome  | Safari  | Opera   |
    | Interactive Parameters | Fail(1) | Fail(1) | Fail(2) | Fail(1) |

1. Design restored but parameters are not.
2. Same as 1. And Command-L (load) blocked by menu option.

#### Test viewer-minimal.html
Load the page and verify that the LOGO design is rendered, and functional. Note: Only the design is viewable, no parameters, etc.

    | Function               | Firefox | Chrome  | Safari  | Opera   |
    | Page loaded properly   | Pass    | Pass    | Pass    | Pass    |

#### Test viewer-options.html
Load the page and verify that the LOGO design (both BIG and little) is rendered, and functional. Note: Only the design is viewable, no parameters, etc.

    | Function               | Firefox  | Chrome  | Safari   | Opera   |
    | Page loaded properly   | Pass     | Pass    | Pass (2) | Pass    |

1. Rendering is very slow, i.e. rotate, zoom, etc.
2. Viewer does not show LOGO, only square and HELLO.

### Functional Tests - Drag and Drop with Web Access
Access OpenJSCAD.org index.html via HTTP webserver. Drag and Drop files and directories to verify functionality.

    | File Format      | Firefox | Chrome  | Safari  | Opera   |
    | JSCAD (CAG)      | Pass    | Pass    | Pass    | Pass    |
    | JSCAD (CSG)      | Pass    | Pass    | Pass    | Pass    |
    | JSCAD (multiple) | Pass    | Pass    | Pass    | Pass    |
    | JSCAD (directory)| Pass+   | Pass    | Fail (2)| Pass    |
    | JS               | Pass    | Pass    | Pass    | Pass    |
    | SCAD             | Pass    | Pass    | Pass    | Pass    |
    | STL Text         | Pass    | Pass    | Pass    | Pass    |
    | STL Binary       | Pass    | Pass    | Pass    | Pass    |
    | AMF              | Pass    | Pass    | Pass    | Pass    |
    | GCODE Text (1)   | Fail (3)| Fail (3)| Fail (3)| Fail (3)|
    | OBJ (1)          | Fail (4)| Fail (4)| Fail (4)| Fail (4)|
    | SVG              | Pass    | Pass    | Pass    | Pass    |

1. Considered experimental.
2. Safari does not support drag and drop of directories.
3. Converts but fails to render due enormous calculations.
4. Converts to JSCAD script but surfaces are inverted or missing.

### Functional Tests - Drag and Drop with File Access
Directly open index.html from file system.
Verify that Examples are disabled.
Drag and Drop files and directories to verify functionality.

    | File Format      | Firefox | Chrome  | Safari  | Opera   |
    | JSCAD (CAG)      | Pass    | Fail (5)| Pass    | Fail (5)|
    | JSCAD (CSG)      | Pass    | Fail (5)| Pass    | Fail (5)|
    | JSCAD (multiple) | Pass    | Fail (5)| Pass    | Fail (5)|
    | JSCAD (directory)| Pass+   | Fail (5)| Fail (2)| Fail (5)|
    | JS               | Pass    | Fail (5)| Pass    | Fail (5)|
    | SCAD             | Pass    | Fail (5)| Pass    | Fail (5)|
    | STL Text         | Pass    | Fail (5)| Pass    | Fail (5)|
    | STL Binary       | Pass    | Fail (5)| Pass    | Fail (5)|
    | AMF              | Pass    | Fail (5)| Pass    | Fail (5)|
    | GCODE Text (1)   | Fail (3)| Fail (5)| Fail (3)| Fail (5)|
    | OBJ (1)          | Fail (4)| Fail (5)| Fail (4)| Fail (5)|
    | SVG              | Pass    | Fail (5)| Pass    | Fail (5)|

1. Considered experimental.
2. Only Chrome and Opera supports drag and drop of directories.
3. Converts but fails to render due enormous calculations.
4. Converts to JSCAD script but surfaces are inverted or missing.
5. File access denied by browser with "ENCODING" error.

### Functional Tests - Download
Generate and Download designs in all available formats. And verify that the files are compatible with other applications.

Steps:
* Load the Pavillion example
* For each available format
* - Generate the contents
* - Download the contents, and save to a file
* - Rename the file
* - Verify the file contents by opening in Meshlab, etc
* Load the Baby Panda example
* For each available format
* - Generate the contents
* - Download the contents, and save to a file
* - Rename the file
* - Verify the file contents by opening in Meshlab, etc

Results:

    | Download Format | Firefox | Chrome | Safari  | Opera  |
    | STL ASCII       | Pass    | Pass   | Pass(1) | Pass   |
    | STL Binary      | Pass    | Pass   | Pass(1) | Pass   |
    | AMF             | Pass    | Pass   | Pass(1) | Pass   |
    | X3D             | Pass    | Pass   | Pass(1) | Pass   |
    | JSCAD           | Pass    | Pass   | Pass(2) | Pass   |
    | DXF             | Pass    | Pass   | Pass(1) | Pass   |
    | SVG             | Pass    | Pass   | Pass(2) | Pass   |

1. Safari downloads contents with "Unknown" as the file name. The file must be manually renamed.
2. Opens content in browser tab.

### Functional Tests - Hot Keys
Test that each special key works as defined.

    |    Function       | Firefox | Chrome | Safari | Opera  |
    | Render Code       | Pass    | Pass   | Pass   | Pass   |
    | Save to Cache     | Pass    | Pass   | Pass   | Pass   |
    | Load from Cache   | Pass    | Pass   | Fail(1)| Pass   |
    | Download Code     | Pass    | Pass   | Pass   | Pass   |
    | Reset View        | Pass    | Pass   | Pass   | Pass   |

1. Conflict with key stroke for menu options.

### Functional Tests - Examples

    |                Example                        | Firefox | Chrome | Safari | Opera  |
    | OpenJSCAD.org Logo                            | Pass    | Pass   | Pass   | Pass   |
    | OpenJSCAD.org Logo (AMF)                      | Pass    | Pass   | Pass   | Pass   |
    | Sphere with cutouts                           | Pass    | Pass   | Pass   | Pass   |
    | Sphere with cutouts (OpenSCAD)                | Pass    | Pass   | Pass   | Pass   |
    | Cone with cutouts                             | Pass    | Pass   | Pass   | Pass   |
    | Cone with cutouts (OpenSCAD)                  | Pass    | Pass   | Pass   | Pass   |
    | Cube with cutouts                             | Pass    | Pass   | Pass   | Pass   |
    | Cube with cutouts (OpenSCAD)                  | Pass    | Pass   | Pass   | Pass   |
    | Pavillon                                      | Pass    | Pass   | Pass   | Pass   |
    | Lookup()                                      | Pass    | Pass   | Pass   | Pass   |
    | Expand()                                      | Pass    | Pass   | Pass   | Pass   |
    | Rectangular_extrude()                         | Pass    | Pass   | Pass   | Pass   |
    | Linear_extrude()                              | Pass    | Pass   | Pass   | Pass   |
    | Rotate_extrude()                              | Pass    | Pass   | Pass   | Pass   |
    | Polyhedron()                                  | Pass    | Pass   | Pass   | Pass   |
    | Hull()                                        | Pass    | Pass   | Pass   | Pass   |
    | Chain_hull()                                  | Pass    | Pass   | Pass   | Pass   |
    | Torus()                                       | Pass    | Pass   | Pass   | Pass   |
    | Vector_text()                                 | Pass    | Pass   | Pass   | Pass   |
    | Transparency                                  | Pass    | Pass   | Pass   | Pass   |
    | Transparency (AMF)                            | Pass    | Pass   | Pass   | Pass   |
    | Transparency 2                                | Pass    | Pass   | Pass   | Pass   |
    | SolidFromSlices(): Double Screw               | Pass    | Pass   | Pass   | Pass   |
    | SolidFromSlices(): 4 to 3                     | Pass    | Pass   | Pass   | Pass   |
    | SolidFromSlices(): 4 to 3 round               | Pass    | Pass   | Pass   | Pass   |
    | SolidFromSlices(): Spring                     | Pass    | Pass   | Pass   | Pass   |
    | SolidFromSlices(): Tor (multi-color)          | Pass    | Pass   | Pass   | Pass   |
    | SolidFromSlices(): Rose Curve                 | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: Servo Motor               | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: Gear                      | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: S Hook                    | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: Grille                    | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: Axis Coupler              | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: Lamp Shade                | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: Celtic Knot Ring          | Pass    | Pass   | Pass(3)| Pass   |
    | Interactive Params: Stepper Motor             | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: iPhone4 Case              | Pass    | Pass   | Pass   | Pass   |
    | Interactive Params: Name Plate                | Pass    | Pass   | Pass   | Pass   |
    | Globe                                         | Pass    | Pass   | Pass   | Pass   |
    | Recursive Include(): Platonics                | Pass    | Pass   | Pass   | Pass   |
    | 3D Model: 3D Sculpture (Vernon Bussler) (STL) | Pass    | Pass   | Pass   | Pass   |
    | 3D Model: Frog (Owen Collins) (STL)           | Pass    | Pass   | Pass   | Pass   |
    | 3D Model: Thing 7 / Flower (Zomboe) (STL)     | Pass    | Pass   | Pass   | Pass   |
    | 3D Model: Yoda (RichRap) (STL)                | Pass    | Pass   | Pass(1)| Pass   |
    | 3D Model: Feathers Mcgraw (q1g0ng) (STL)      | Pass    | Pass   | Pass(1)| Pass   |

(1) Safari reports "Maximum call stack size exceeded" but completes processing.

(2) Safari fails with "Error: Area is not closed!"

(3) Safari completes after minutes of high CPU load
