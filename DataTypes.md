# Introduction #

The data types used in the references are documented here.


# Details #

### Primitives ###
| CHAR | _char_ |
|:-----|:-------|
| U32  | _uint32\_t_ |
| U16  | _uint16\_t_ |
| I32  | _int32\_t_ |
| I16  | _int16\_t_ |
| U8   | _uint8\_t_ |
| I8   | _int18\_t_ |
| REAL | _float_ |

### Structs ###
| [MD33](MD33) | _File header_ | 11 |
|:----------------|:--------------|:---|
| [MODL](MODL) | _Model header_ | 20, 23 |
| [SEQS](SEQS) | _Sequence_    | 1  |
| [EVNT](EVNT) | _Event_       | 0  |
| [VEC2](VEC2) | _Vec2D_       | 0  |
| [VEC3](VEC3) | _Vec3D_       | 0  |
| [VEC4](VEC4) | _Vec4D_       |
| [QUAT](QUAT) | _Quaternion_  |
| [BONE](BONE) | _Bone_        | 0, 1 |
| [ATT](ATT)   | _Attachment_  |
| [MAT](MAT)   | _Material_    | 15 |
| [LAYR](LAYR) | _Texture_     | 20 |
| [BNDS](BNDS) | _Bounding extents_ |
| [SDEV](SD)   | _Sequence data - EVNT_ | 0  |
| [SDMB](SD)   | _Sequence data - BNDS_ |
| [SD2V](SD)   | _Sequence data - VEC2_ | 0  |
| [SD3V](SD)   | _Sequence data - VEC3_ |
| [SD4Q](SD)   | _Sequence data - QUAT_ |
| [SD3R](SD)   | _Sequence data - REAL_ |
| [SDFG](SD)   | _Sequence data - FLAG_ |
| [SDS6](SD)   | _Sequence data - I16_ |
| [CAM](CAM)   | _Camera_      |
| [DIV](DIV)   | _Geoset_      | 2  |

### Unknown ###
| [STC](STC)  | _Sequence stuff_ | 4 |
|:---------------|:-----------------|:--|
| [STG](STG)  | _?_              | 0 |
| STS            | _?_              |
| MSEC           | _floats?_        | 1 |
| REGN           | _floats?_        | 2 |
| BAT            | _floats?_        | 1 |
| MATM           | _?_              | 0 |
| IREF           | _Matrix?_        | 0 |
| FOR            | _?_              |
| SSGS           | _?_              |
| DIS            | _?_              |
| LITE           | _Lights?_        |
| PAR            | _?_              |
| PARC           | _?_              |
| PHRB           | _Ribbons?_       |
| ATVL           | _?_              |
| BBSC           | _?_              |
| FLAG           | _uint16, uint16?_ |
| PHSH           | _Referenced by PHRB_ |
| PROJ           | _?_              |
| CMP            | _?_              | 2 |
| CMS            | _?_              | 0 |
