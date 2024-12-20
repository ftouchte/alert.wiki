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

## Detector indexing and hipo files

They are two type of detector indexing :

- `csc` = crate, slot, channel (currently in EVIO only)

- `slco` = sector, layer, component, order (**currently in HIPO only**)

That means that if you are working with HIPO files, you have to deal with the `slco` indexing convention. At this stage, one could ask where is encoded the AHDC superlayer concept. The geometry service uses this convention : 

```math
\mbox{layerID} = 10*\mbox{superlayer} + \mbox{layer}
```

Here is an example of HIPO files conatining the AHDC::adc bank.

![Screenshot from 2024-12-20 13-57-12](https://github.com/user-attachments/assets/965f2c2a-b670-452f-8dbf-d83a5a91972f)

Let's explain the indexing. Each column contains information about a sense wire. In the first column, we can see that `sector = 1, layer = 11, component = 45, order = 1`. That means that the hit appears in the 45 -th wire of the layer 1 of the superlayer 1.

## From wire identifiers to (x,y,z) coordinates

There is a direct link between the `sclo` indexing and the wire position. 

One can retrieve this link by hand or using methods available in the coatjava library.

### By hand



 












