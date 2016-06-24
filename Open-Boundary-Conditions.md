# Open Boundary Conditions

## Current status

The boundaries pass from q-point to q-point. There are u,v masks for setting velocity points as normal to the boundary.

There is a "Flather" option for each of the four edges of the domain, which applies boundary conditions to the flow normal to the corresponding side. It applies these conditions to both the baroclinic and barotropic velocities, Orlanski and Flather, respectively. It sets the outer h/eta values, but does nothing for the flow parallel to the boundary just outside.

There are also OBC_U and OBC_V which require providing more information about the boundary conditions via some other means, possibly coded in via the user directory.

Whenever a boundary value is needed, it uses one set during initialization. Updating of these exterior values is desired and being looked into.

There has been discussion about the location of the land mask with respect to the open boundary. Experimentally, the CCS1 domain blows up when "Flather" points are inside the land mask. Besides, there is code to set the outside halo points to sea when there's a "Flather" open boundary.

The boundary conditions only work in symmetric mode.

## What we hope to have

![Drawing of domain with open segments](https://cloud.githubusercontent.com/assets/5859571/15801848/bfd69106-2a6f-11e6-9d52-c49133165a78.png)

We'd like some means of specifying pieces of open boundary, each being aligned with the i- or j-axis.

We don't promise to support convex interior corners such as would be required by converting the peninsula between segment 1 and segment 2 in the figure to an open boundary.

Proposal for parameter protocol:

*     OBC_CONFIG = "none" turns off open boundaries
*     If (OBC_CONFIG /= "none") then
*     OBC_CONFIG = “SEGMENTS” turns on new protocol
     -   OBC_NUMBER_OF_SEGMENTS = 2
     -   OBC_SEGMENT_01 = "I=0,J=23:1,SIMPLE" (PRESCRIBED)
     -   OBC_SEGMENT_02 = "I=45,J=5:15,FLATHER" (RADIATION, RADIATION+TIDES, …)
     -   OBC_SEGMENT_01_DATA = “TEMP=file:xyz_%y.nc(theta),SALT=...”
     -   OBC_SEGMENT_02_DATA = “SALT=IC”
     -   or OBC_SEGMENT_02_DATA = “TEMP=DOME”
*     Note that we need to know which way each segment is facing, i.e., which line of T-points is on the outside relative to the line of q-points. The index order for the I,J values will tell this, going around the domain in a counter-clockwise direction.
*    The value of OBC_CONFIG determines method of setting inflow/boundary data (e.g. "DOME" as above, "SEGMENTS" to interpret more parameters
*    If "SEGMENTS" then read OBC_SEGMENT_01_DATA = "..."
*    For the I,J ranges, can use a shorthand of "N" for the northernmost or easternmost value instead of spelling out the numeric value:
    - "I=N,J=5,N-2" (part of eastern boundary)
    - "I=0,J=N,0" (entire western boundary)
    - "I=N-2,J=N-10:N-2" (eastern boundary condition 2 rows in)
    - Maybe even shorthand for the entire boundary being open? "IJ=N"

## Importing of ROMS grids

A ROMS grid has all the interior computational points, plus a round of boundary points of all four types (u,v,T,q):
![small grid with masking](https://cloud.githubusercontent.com/assets/444446/15867668/c4f05ce4-2c90-11e6-8611-401b2888d13f.png)

Here, the red lines are through points considered to be part of the boundary condition. Note that it is symmetric - the other way from MOM6.

Continent A is like North America in the CCS1 domain. One could extract just the interior points and set the outside land mask to match that of the interior. Anything that isn't land is open - as long as the eastern side is not opened.

Continent B is like Asia in an Arctic domain, where part of the western side is open and part is closed, including places where the land mask is only in the exterior. One could bring the whole grid into the MOM6 interior points, put the "edge" one grid in, setting the openness of each edge point by the land mask. If so, there needs to be a way to shut down the regular computations where the black arrows are drawn - the land mask should take care of only half those shown.

Both methods should work with the segments as above.