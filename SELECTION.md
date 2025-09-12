### How to compute new variables?

On the `/selection/include` directory we have multiple header files that we can use to tune our selection. Some of the useful files we have are:

* `particle_variables.h:` Particle level variables.
* `variables.h:` Interaction level variables.
* `cuts.h:` Specific cuts.

Once you modify them, don't forget to issue the `make` command inside the `/build` directory.