# Open Boundary Conditions

## Current status

The boundaries pass from q-point to q-point. There are u,v masks for setting velocity points as normal to the boundary.

There is a "Flather" option for each of the four edges of the domain, which applies boundary conditions to the flow normal to the corresponding side. It applies these conditions to both the baroclinic and barotropic velocities, Orlanski and Flather, respectively. It sets the outer h/eta values, but does nothing for the flow parallel to the boundary just outside.

There are also OBC_U and OBC_V which require providing more information about the boundary conditions via some other means, possibly coded in via the user directory.

Whenever a boundary value is needed, it uses one set during initialization. Updating of these exterior values is desired and being looked into.

There has been discussion about the location of the land mask with respect to the open boundary. Experimentally, the CCS1 domain blows up when "Flather" points are inside the land mask. Besides, there is code to set the outside halo points to sea when there's a "Flather" open boundary.

## What we hope to have

![Drawing of domain with open segments](https://cloud.githubusercontent.com/assets/5859571/15801848/bfd69106-2a6f-11e6-9d52-c49133165a78.png)

We'd like some means of specifying pieces of open boundary, each being aligned with the i- or j-axis.

We don't promise to support convex interior corners such as would be required by converting the peninsula between segment 1 and segment 2 in the figure to an open boundary.