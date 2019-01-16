# Table of handling attributes

| Attribute | [Type](Handling-data-types)  | Minimum | Maximum | Information |
|---|:---:|:---:|:---:|:---|
| **HANDL_FMASS**  | TYPE_FLOAT  |  1.0 | 50000.0  |   |
| **HANDL_FTURNMASS** | TYPE_FLOAT  | 0.0 | 50000.0  |   |
| **HANDL_FDRAGMULTIPLIER**  | TYPE_FLOAT  | -200.0 | 200.0 |   |
| **HANDL_CENTREOFMASS_X** | TYPE_FLOAT | -10.0 | 10.0 | |
| **HANDL_CENTREOFMASS_Y** | TYPE_FLOAT | -10.0 | 10.0 | |
| **HANDL_CENTREOFMASS_Z** | TYPE_FLOAT | -10.0 | 10.0 | |
| **HANDL_NPERCENTSUBMERGED** | TYPE_BYTE | 0 | 255 | |
| **HANDL_FTRACTIONMULTIPLIER** | TYPE_FLOAT | -100.0 | 100.0 | |
| **HANDL_FTRACTIONLOSS** | TYPE_FLOAT | 0.0 | 100.0 | |
| **HANDL_FTRACTIONBIAS** | TYPE_FLOAT | 0.0 | 1.0 | |
| **HANDL_TR_NNUMBEROFGEARS** | TYPE_BYTE | 1 | 5 | |
| **HANDL_TR_FMAXVELOCITY** | TYPE_FLOAT | 0.1 | 10000.0 | |
| **HANDL_TR_FENGINEACCELERATION** | TYPE_FLOAT | 0.0 | 10000.0 | |
| **HANDL_TR_FENGINEINERTIA** | TYPE_FLOAT | -1000.0 | 1000.0 | 0.0 also cannot be used |
| **HANDL_TR_NDRIVETYPE** | TYPE_BYTE | N/A | N/A | 'R' - rear, 'F' - front, '4' - 4x4
| **HANDL_TR_NENGINETYPE** | TYPE_BYTE | N/A | N/A | 'P' - petrol, 'D' - diesel, 'E' - electric |
| **HANDL_FBRAKEDECELERATION** | TYPE_FLOAT | 0.1 | 10000.0 | |
| **HANDL_FBRAKEBIAS** | TYPE_FLOAT | 0.0 | 1.0 | |
| **HANDL_BABS** | TYPE_BYTE | 0 | 1 | Doesn't work therefore **SET** is disabled |
| **HANDL_FSTEERINGLOCK** | TYPE_FLOAT | 0.0 | 360.0 | |
| **HANDL_FSUSPENSIONFORCELEVEL** | TYPE_FLOAT | 0.0 | 600.0 | |
| **HANDL_FSUSPENSIONDAMPINGLEVEL** |  TYPE_FLOAT | 0.0 | 600.0 | |
| **HANDL_FSUSPENSIONHIGHSPDCOMDAMP** | TYPE_FLOAT | 0.0 | 600.0 | |
| **HANDL_FSUSPENSIONUPPERLIMIT** | TYPE_FLOAT | -50.0 | 50.0 | Cannot be equal to lower limit |
| **HANDL_FSUSPENSIONLOWERLIMIT** | TYPE_FLOAT | -50.0 | 50.0 | Cannot be equal to upper limit |
| **HANDL_FSUSPENSIONBIAS** | TYPE_FLOAT | 0.0 | 1.0 | |
| **HANDL_FSUSPENSIONANTIDIVEMULT** | TYPE_FLOAT | 0.0 | 30.0 | |
| **HANDL_FSEATOFFSETDISTANCE** | TYPE_FLOAT | -20.0 | 20.0 | |
| **HANDL_FCOLLISIONDAMAGEMULT** | TYPE_FLOAT | 0.0 | 10.0 | |
| **HANDL_NMONETARYVALUE** | TYPE_UINT | 0 | N/A | **SET** is disabled |
| [**HANDL_MODELFLAGS**](Handling-&-model-flags#table-of-model-flags) | TYPE_FLAG | N/A | N/A | See the [page](Handling-&-model-flags) about flags |
| [**HANDL_HANDLINGFLAGS**](Handling-&-model-flags) | TYPE_FLAG | N/A | N/A | See the [page](Handling-&-model-flags) about flags |
| **HANDL_FRONTLIGHTS** | TYPE_BYTE | 0 | 3 | [See lights size enum](https://github.com/dotSILENT/chandling-svr/wiki/Handling-attributes#lights-size-enum) |
| **HANDL_REARLIGHTS** | TYPE_BYTE | 0 | 3 | [See lights size enum](https://github.com/dotSILENT/chandling-svr/wiki/Handling-attributes#lights-size-enum) |
| **HANDL_ANIMGROUP** | TYPE_BYTE | N/A | N/A | **SET** is disabled |

### Lights size enum
```
LIGHTS_LONG
LIGHTS_SMALL
LIGHTS_BIG
LIGHTS_TALL
```