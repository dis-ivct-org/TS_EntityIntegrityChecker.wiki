While the Identity and Type comparisons are performed on sequences of Integers, the Spatial information reflects coordinates which need to be treated differently as floating numbers cannot be directly put through a typical “equal” algorithm.
# Double comparison
Almost all of the spatial data is encoded using floating point numbers. Floating point numbers can use 64 bits (also called double), and therefore can only hold about 12 to 15 significant digits the way they are encoded, as of IEEE754. This means that comparing two doubles with more than 12 significant digits can result in an inequality due to lost digits. To solve this issue, thresholds were established. These thresholds are different for each unit used in the simulation and are as follows:

Table 1: Spatial Representations and acceptable thresholds

| Representation	| Unit |	Threshold |
| ------------- | ------------- | ------------- |
| WorldLocation |	Metres |	+/- 0.001 m (1 mm) |
| Orientation	| Radian|	+/- 10⁻⁴ radians (0.0057 degrees) |
| Velocity	| Metre per second |	+/- 0.001 m/s (3,6 m per hour) |
| Acceleration	| Metre per second² |	+/- 0.001 m/s² |
| Angular Velocity	|Radian per second |	+/- 10⁻⁴ radians (0.0057 degrees) per second |

IMPORTANT : These thresholds can be modified through the TcParam.json file if desired. In the case that no threshold parameters have been set, these values are hard-coded as default.

NOTE: As a WIP, the orientationStruct and the velocityVector creation from .csv files is not yet fully ready and verified. Making sure the conversion from heading, elevation angle and speed to an X,Y,Z vector as well as the orientation transfer are properly done without introducing noticeable errors is of paramount importance. The result of the integrity check of this parameter is therefore not included in the final verdict.

