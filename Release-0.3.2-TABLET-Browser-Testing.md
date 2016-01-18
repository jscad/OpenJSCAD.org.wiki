These tests were conducted to verify core functionality across current versions of browsers.
* Chrome 47.0.2526.107
* Safari 9.0.2
* Opera 12.1.1
* Puffin 4.7.2

Test Results for Browsers on Apple iOS 9.2, conducted 2016.01.18

### Functional Tests - Pages

#### Test index.html

Test Interactive Parameters
* Load Balloons example, and set Instant Update
* Change each parameter to verify instant update
* Verify the design (viewer) reflects the provided parameters

Results:

    | Function               | Chrome  | Safari  | Opera   |
    | Interactive Parameters | Pass    | Pass    | Pass    |

#### Test min.html

### Functional Tests - Drag and Drop with Web Access
Access OpenJSCAD.org index.html via HTTP webserver. Drag and Drop files and directories to verify functionality.

    | File Format      | Chrome  | Safari  | Opera   |
    | JSCAD (CAG)      | Pass    | Pass    | Pass    |
    | JSCAD (CSG)      | Pass    | Pass    | Pass    |
    | JSCAD (multiple) | Pass    | Pass    | Pass    |
    | JSCAD (directory)| Pass    | Fail (2)| Pass    |
    | JS               | Pass    | Pass    | Pass    |
    | SCAD             | Pass    | Pass    | Pass    |
    | STL Text         | Pass    | Pass    | Pass    |
    | STL Binary       | Pass    | Pass    | Pass    |
    | AMF              | Pass    | Pass    | Pass    |
    | GCODE Text (1)   | Fail (3)| Fail (3)| Fail (3)|
    | OBJ (1)          | Fail (4)| Fail (4)| Fail (4)|

1. Considered experimental.
2. Only Chrome and Opera supports drag and drop of directories.
3. Converts but fails to render due enormous calculations.
4. Converts to JSCAD script but surfaces are inverted or missing.

### Functional Tests - Drag and Drop with File Access
Directly open index.html from file system. Drag and Drop files and directories to verify functionality.

    | File Format      | Firefox | Chrome  | Safari  | Opera   |
    | JSCAD (CAG)      | Pass    | Fail (5)| Pass    | Fail (5)|
    | JSCAD (CSG)      | Pass    | Fail (5)| Pass    | Fail (5)|
    | JSCAD (multiple) | Pass    | Fail (5)| Pass    | Fail (5)|
    | JSCAD (directory)| Fail (2)| Fail (5)| Fail (2)| Fail (5)|
    | JS               | Pass    | Fail (5)| Pass    | Fail (5)|
    | SCAD             | Pass    | Fail (5)| Pass    | Fail (5)|
    | STL Text         | Pass    | Fail (5)| Pass    | Fail (5)|
    | STL Binary       | Pass    | Fail (5)| Pass    | Fail (5)|
    | AMF              | Pass    | Fail (5)| Pass    | Fail (5)|
    | GCODE Text (1)   | Fail (3)| Fail (5)| Fail (3)| Fail (5)|
    | OBJ (1)          | Fail (4)| Fail (5)| Fail (4)| Fail (5)|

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

Results:

    | Download Format | Chrome | Safari  | Opera  |
    | STL ASCII       | Pass   | Pass(1) | Pass   |
    | STL Binary      | Pass   | Pass(1) | Pass   |
    | AMF             | Pass   | Pass(1) | Pass   |
    | X3D             | Pass   | Pass(1) | Pass   |

1. Safari downloads contents with "Unknown" as the file name. The file must be manually renamed. Saving to DropBox is possible.

### Functional Tests - Examples

    |                Example                        | Chrome | Safari | Opera  |
    | OpenJSCAD.org Logo                            | Pass   | Pass   | Pass   |
    | OpenJSCAD.org Logo (AMF)                      | Pass   | Pass   | Pass   |
    | Sphere with cutouts                           | Pass   | Pass   | Pass   |
    | Sphere with cutouts (OpenSCAD)                | Pass   | Pass   | Pass   |
    | Cone with cutouts                             | Pass   | Pass   | Pass   |
    | Cone with cutouts (OpenSCAD)                  | Pass   | Pass   | Pass   |
    | Cube with cutouts                             | Pass   | Pass   | Pass   |
    | Cube with cutouts (OpenSCAD)                  | Pass   | Pass   | Pass   |
    | Pavillon                                      | Pass   | Pass   | Pass   |
    | Lookup()                                      | Pass   | Pass   | Pass   |
    | Expand()                                      | Pass   | Pass   | Pass   |
    | Rectangular_extrude()                         | Pass   | Pass   | Pass   |
    | Linear_extrude()                              | Pass   | Pass   | Pass   |
    | Rotate_extrude()                              | Pass   | Pass   | Pass   |
    | Polyhedron()                                  | Pass   | Pass   | Pass   |
    | Hull()                                        | Pass   | Pass   | Pass   |
    | Chain_hull()                                  | Pass   | Pass   | Pass   |
    | Torus()                                       | Pass   | Pass   | Pass   |
    | Vector_text()                                 | Pass   | Pass   | Pass   |
    | Transparency                                  | Pass   | Pass   | Pass   |
    | Transparency (AMF)                            | Pass   | Pass   | Pass   |
    | Transparency 2                                | Pass   | Pass   | Pass   |
    | SolidFromSlices(): Double Screw               | Pass   | Pass   | Pass   |
    | SolidFromSlices(): 4 to 3                     | Pass   | Pass   | Pass   |
    | SolidFromSlices(): 4 to 3 round               | Pass   | Fail(2)| Pass   |
    | SolidFromSlices(): Spring                     | Pass   | Pass   | Pass   |
    | SolidFromSlices(): Tor (multi-color)          | Pass   | Pass   | Pass   |
    | SolidFromSlices(): Rose Curve                 | Pass   | Pass   | Pass   |
    | Interactive Params: Servo Motor               | Pass   | Pass   | Pass   |
    | Interactive Params: Gear                      | Pass   | Pass   | Pass   |
    | Interactive Params: S Hook                    | Pass   | Pass   | Pass   |
    | Interactive Params: Grille                    | Pass   | Pass   | Pass   |
    | Interactive Params: Axis Coupler              | Pass   | Pass   | Pass   |
    | Interactive Params: Lamp Shade                | Pass   | Pass   | Pass   |
    | Interactive Params: Celtic Knot Ring          | Fail(4)| Fail(1)| Pass   |
    | Interactive Params: Stepper Motor             | Pass   | Pass   | Pass   |
    | Interactive Params: iPhone4 Case              | Pass   | Pass   | Pass   |
    | Interactive Params: Name Plate                | Pass   | Pass   | Pass   |
    | Globe                                         | Fail(4)| Fail(1)| Pass   |
    | Recursive Include(): Platonics                | Pass   | Pass   | Pass   |
    | 3D Model: 3D Sculpture (Vernon Bussler) (STL) | Pass   | Pass   | Pass   |
    | 3D Model: Frog (Owen Collins) (STL)           | Pass   | Pass   | Pass   |
    | 3D Model: Thing 7 / Flower (Zomboe) (STL)     | Fail(3)| Fail(3)| Pass   |
    | 3D Model: Yoda (RichRap) (STL)                | Fail(3)| Fail(3)| Pass   |

(1) Safari stops processing with "A problem has occurred with this webpage so it was reloaded"

(2) Safari fails with "Error: Area is not closed!"

(3) Safari / Chrome fails with "Maximum call stack size exceeded"

(4) Chrome dies. The current tab is gone, but Chrome is still running in the background.
