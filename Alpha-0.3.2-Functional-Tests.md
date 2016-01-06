These tests were conducted to verify core functionality.

### Functional Tests - Viewer

### Functional Tests - Drag and Drop
Drag and Drop files and directories to verify functionality.

    | File Format      | Firefox | Chrome | Safari  | Opera  |
    | JSCAD            | Pass    | Pass   | Fail(1) | Pass   |
    | JSCAD (multiple) | Pass    | Pass   | Fail(1) | Pass   |
    | JSCAD (directory)| Pass    | Pass   | Fail(1) | Pass   |
    | JS               | Pass    | Pass   | Fail(1) | Pass   |
    | SCAD             | Pass    | Pass   | Fail(1) | Pass   |
    | STL Text         | Pass    | Pass   | Fail(1) | Pass   |
    | STL Binary       | Pass    | Pass   | Fail(1) | Pass   |
    | AMF              | Pass    | Pass   | Fail(1) | Pass   |
    | GCODE Text       | ?       | ?      | ?       | ?      |
    | OBJ              | ?       | ?      | ?       | ?      |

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
