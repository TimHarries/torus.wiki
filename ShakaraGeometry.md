%META:TOPICINFO{author="TimHarries" date="1294764952" format="1.1"
version="1.4"}% %META:TOPICPARENT{name="TorusUserManual"}%

## Protoplanetary disc geometry

Use the **`shakara`** geometry to set up a flared protostellar disc. The
parameters of the disc can be specified using the keywords listed in the
table below. If a gap (low density annulus) is specified then the mass
of the disc (integrated over the disc volume) will not match
**`mdisc`**.

| **Parameter** | **Units** | **Description**
|

|                 |                          |                                                |
| --------------- | ------------------------ | ---------------------------------------------- |
| mdisc           | solar masses             | The total mass of the disc (gas plus dust)     |
| alphadisc       |                          | Disc density goes as r^-alpha                  |
| betadisc        |                          | Disc scaleheight goes as r^beta                |
| rinner          | stellar radius (source1) | Inner disc radius                              |
| router          | AU                       | Outer disc radius                              |
| height          | AU                       | Disc scaleheight at 100 AU                     |
| rgapinner       | AU                       | Inner radius of gap                            |
| rgapouter       | AU                       | Outer radius of gap                            |
| rhogap          | g/cm^3                   | Minimum density in the gap                     |
| smoothinneredge |                          | Exponential decay of density at the inner edge |

\-- Main.AliciaAarnio - 07 Jan 2011
