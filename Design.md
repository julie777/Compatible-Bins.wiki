# Design

The design of compatible bins differs from the origin commercial bins in order to 
- make the bins easy to 3D print
- use only as much filament necessary to provide the required strength
- use a single Fusion 360 model to print all sizes of all brands and models of bins by just changing a few parameters

## Grid

All know commercial systems base the size of bins on some sort of a grid, where bin sizes are multiples of each other. The measured container size is used to calculated the nominal bin size, used for the model. This was done because measuring actual bins resulted in a high variance in measurements. That said, compatible bins are created in units of the nominal dimensions an notated as 1x1 or 1x2 regardless of the actual x and y dimensions of the system.

## Feet

Most commercial bins have some kind of feet (protrusions) on the bottom. These feet may or may not be used to keep the bin in position in the container during transport. These feet are problematic for 3D printing so they have been removed and the compatible bins have a flat base. This is not likely to be a problem for user given some of the commercial carry containers don't use the feet, and others use tabs on the top of the container to hold the bins in place. 

## Taper

Most of the commercial bins are tapered, being smaller at the bottom than at the top. For most systems this doesn't actually matter and the only use I can think of is to make dropping the bin into its spot easier. One exception is the Sortimo I-Boxx which has protrusions on the sides of the container shaped to match the taper of the bins. In order to make sure compatible bins are actually compatible they will be tapered to match the original.

## Strength

There are multiple parameters that affect the strength and rigidity of the bins: the type of plastic, the thickness of the walls, the rim design, and possibly others. This project is based on printing with PLA. The default wall thickness should be sufficient for most sizes of bins. In order to make the bins rigid without requiring thicker walls and using more filament, the bins have a rim around the top, similar to the Sortimo bins. This small detail makes a big difference to keep sides from being flexy.

## Other

Other details of the bins which are configurable in the Fusion 360 design, but which are not typically changed from the default are the corner and base radius of the bins.
