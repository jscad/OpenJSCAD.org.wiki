These tests were conducted to verify core functionality.

### Functional Tests - Viewer

### Functional Tests - Drag and Drop
Drag and Drop files and directories to verify functionality.

    | File Format      | Firefox | Chrome  | Safari  | Opera   |
    | JSCAD (CAG)      | Pass    | Pass    | Pass    | Pass    |
    | JSCAD (CSG)      | Pass    | Pass    | Pass    | Pass    |
    | JSCAD (multiple) | Pass    | Pass    | Pass    | Pass    |
    | JSCAD (directory)| Fail (2)| Pass    | Fail (2)| Pass    |
    | JS               | Pass    | Pass    | Pass    | Pass    |
    | SCAD             | Pass    | Pass    | Pass    | Pass    |
    | STL Text         | Pass    | Pass    | Pass    | Pass    |
    | STL Binary       | Pass    | Pass    | Pass    | Pass    |
    | AMF              | Pass    | Pass    | Pass    | Pass    |
    | GCODE Text (1)   | Fail (3)| Fail (3)| Fail (3)| Fail (3)|
    | OBJ              | Fail (4)| Fail (4)| Fail (4)| Fail (4)|

1. Considered experimental
1. Only Chrome and Opera supports drag and drop of directories.
1. Converts but fails to render due enormous calculations.
1. Converts to JSCAD script but surfaces are inverted or missing.

### Functional Tests - Download
Generate and Download designs in all available formats. And verify that the files are compatible with other applications.

    | Download Format | Firefox | Chrome | Safari  | Opera  |
    | STL ASCII       | Pass    | Pass   | Fail(2) | Pass   |
    | STL Binary      | Pass    | Pass   | Fail(2) | Pass   |
    | AMF             | Pass    | Pass   | Fail(2) | Pass   |
    | X3D             | Pass    | Pass   | Fail(2) | Pass   |
    | DXF (1)         |         |        |         |        |

1. DXF export is only available for 2D objects (CAG).
1. Safari fails to download all formats. No error messages. This is a known limitation of Safari, which only Apple can fix.

### Functional Tests - Examples
