### Browser Performance

***
### CLI Performance
_Note: Larger numbers indicate better performance._

#### SCAD Compatibility
./openjscad examples/benchmark.jscad

    |Version     0.3.0          0.3.1
    |spheres     208.33         206.1209 iterations per sec
    |cubes      1000.00        1104.6864 iterations per sec
    |cylinders  1250.00        1182.1460 iterations per sec
    |toruses     125.00         137.0786 iterations per sec
    |total      2583.33        2360.0319 score

#### CSG Primitives
./openjscad examples/benchmark_csg.jscad

    |Version     0.3.0          0.3.1
    |cubes                     7429.4650 iterations per second
    |roundedCubes                10.1197 iterations per second
    |cylinders                  884.3236 iterations per second
    |roundedCylinders          1941.1932 iterations per second
    |spheres                   2142.7693 iterations per second
    |total                    12407.8711 score


#### CAG Primitives
./openjscad examples/benchmark_cag.jscad

    |Version     0.3.0          0.3.1
    |circles                  32849.9999 iterations per second
    |rectangles                5946.1816 iterations per second
    |roundedRectangles           95.7394 iterations per second
    |total                    38891.9210 score




