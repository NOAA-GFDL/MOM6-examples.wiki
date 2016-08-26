# Open Boundary Conditions

The boundaries pass from q-point to q-point. There are u,v masks for setting velocity points as normal to the boundary.

## The old way

There is a "Flather" option for each of the four sides of the domain, which applies boundary conditions to the flow normal to the corresponding side. It applies these conditions to both the baroclinic and barotropic velocities, Orlanski and Flather, respectively. It sets the outer h/eta values via a zero-gradient condition, but does nothing for the flow parallel to the boundary just outside.

There are also "simple" boundaries which fix the boundary values to a specified value, currently set during initialization via a user subroutine. Updating of these exterior values is desired and being looked into.

There is land mask outside a "simple" boundary, ocean outside a "Flather" boundary.

The boundary conditions for the southern and western sides only work in symmetric mode.

## The new way

![Drawing of domain with open segments](https://cloud.githubusercontent.com/assets/5859571/15801848/bfd69106-2a6f-11e6-9d52-c49133165a78.png)

Segments are a means of specifying pieces of open boundary, each being aligned with the i- or j-axis. We don't promise to support convex interior corners such as would be required by converting the peninsula between segment 1 and segment 2 in the figure to an open boundary.

We start by reading the number of segments:

*   OBC_NUMBER_OF_SEGMENTS = 2
*   OBC_SEGMENT_001 = "I=0,J=23:1,SIMPLE" (PRESCRIBED)
*   OBC_SEGMENT_002 = "J=45,I=5:15,FLATHER" (RADIATION, RADIATION+TIDES, …)
* For the future:
     -   OBC_SEGMENT_001_DATA = “TEMP=file:xyz_%y.nc(theta),SALT=...”
     -   OBC_SEGMENT_002_DATA = “SALT=IC”
     -   or OBC_SEGMENT_002_DATA = “TEMP=DOME”
*     Set the single I,J value first. This will not work because the range is first: "I=0:9, J=0".
*     Note that we need to know which way each segment is facing, i.e., which line of T-points is on the outside relative to the line of q-points. The index order for the I,J values will tell this, going around the domain in a counter-clockwise direction.

*    For the I,J ranges, can use a shorthand of "N" for the northernmost or easternmost value instead of spelling out the numeric value:
    - "I=N,J=5:N-2" (part of eastern boundary)
    - "I=0,J=N:0" (entire western boundary)
    - "I=N-2,J=N-10:N-2" (eastern boundary condition 2 rows in)
    - Maybe even shorthand for the entire boundary being open? "IJ=N" (not yet)

*    For the whole boundary to be open, including corners, one should set:
     - OBC_NUMBER_OF_SEGMENTS = 4
     - OBC_SEGMENT_001 = "J=N,I=N+1:-1,FLATHER"
     - OBC_SEGMENT_002 = "J=0,I=-1:N+1,FLATHER"
     - OBC_SEGMENT_003 = "I=N,J=0:N,FLATHER"
     - OBC_SEGMENT_004 = "I=0,J=N:0,FLATHER"
*    The depth/mask copy operations happen first in the east-west direction. We want to make sure the corners are covered by the north-south copying after the east-west copying and therefore we make sure to paint the corners in the north-south colors before assigning the east-west colors.

