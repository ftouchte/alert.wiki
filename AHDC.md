# Geometry

The AHDC geometry, the same currently used by the geometry service, is defined in this coatjava [repository](https://github.com/JeffersonLab/coatjava/blob/development/common-tools/clas-geometry/src/main/java/org/jlab/geom/detector/alert/AHDC/AlertDCFactory.java). 

The following lines give a simple explanation.

Conforming to the CLAS convention, the AHDC is composed of : 

- 1 sector
- 5 superlayers containing 1 or 2 layers
- each layer of the same superlayer contains the same number of wires

|sector | superlayer | layer | number of wires | radius of the layer (mm) |
|-------|------------|-------|-----------------|-------------------------|
| 1     | 1          | 1     |     47          |        32               |
| 1     | 2          | 1     |     56          |        38               |
| 1     | 2          | 2     |     56          |        38 + 4               |
| 1     | 3          | 1     |     72          |        48               |
| 1     | 3          | 2     |     72          |        48 + 4               |
| 1     | 4          | 1     |     87          |        58               |
| 1     | 4          | 2     |     87          |        58 + 4               |
| 1     | 5          | 1     |     99          |        68               |

**It is important to note that the numerotation starts at 1**. Each line contains information about a particular layer.













