A setup script has been made available to fully install the development area of `sbnana` and `sbnanaobj` needed to run the selection component of medulla.

1) First, create the `setup.sh` file:

```bash
#!/bin/bash

experiment="icarus"

function make_new_dev_area() {
    # This sets up a new MRB dev area with the right qualifiers
    # for the rest of the setup. These qualifiers refer to the
    # larsoft tagged release specifiers.
    mrb newDev -f -v v09_93_01 -q e26:prof
    source localProducts_larsoft_v09_93_01_e26_prof/setup
}

function set_spine_sbnanaobj() {
    # This sets up a development area for the sbnanaobj package
    # and applies two cherry-picks to the package to add the
    # necessary modifications for the SPINE reconstruction
    # outputs.
    cd srcs
    mrb g -b v09_23_00_02 sbnanaobj
    cd sbnanaobj
    git cherry-pick ed3bf08865794763dd2cd92ba67dca919349e3d9
    git cherry-pick 5dccd9f7b6516f14b4c3fedba453e81871fd10b4
    git cherry-pick e03890288adbcc48c1c11e9ba93d8387c6ca5df5
    cd ../..
}

function set_spine_sbnana() {
    # This sets up a development area for the sbnana package.
    # We actually want the development branch in this case.
    cd srcs
    mrb g sbnana
}

function set_spine_tools() {
    # This sets up the spine_anaplot_tools package, which is
    # a collection of tools for analyzing the SPINE reconstruction
    # outputs.
    git clone https://github.com/justinjmueller/medulla.git
    cd medulla
    git checkout feature/medulla
    mkdir build && cd build
    cmake ..
    cmake --build . --target main
    cd ../../..
}

# Build the full development area!
source /cvmfs/${experiment}.opensciencegrid.org/products/${experiment}/setup_${experiment}.sh
make_new_dev_area
set_spine_sbnanaobj
set_spine_sbnana
mrbsetenv
mrb i -j4
set_spine_tools
```

2) If you make a change on the source scripts you can recompile by:

```bash
mrb i -j4
```

3) Now you need to define a configuration file with the selection details. Here is an example `example.toml` a configuration for a basic 1-muon 1-proton selection with kinetic energy thresholds:

```bash
[general]
output = "example"

[[sample]]
name = "simulation"
path = "/pnfs/sbnd/scratch/users/mueller/v10_06_00/bnb/sbnd_bnbrockbox_v10_06_00_test.flat.root"
ismc = true

[[tree]]
name = "selected1mu1p"
sim_only = false
mode = "reco"
cut = [
    {name = "fiducial_cut", type = "reco"},
    {name = "containment_cut", type = "reco"},
    {name = "valid_flashmatch", type = "reco"},
    {name = "no_photons", type = "reco", parameters = [25.0,]},
    {name = "no_electrons", type = "reco", parameters = [25.0,]},
    {name = "no_charged_pions", type = "reco", parameters = [25.0,]},
    {name = "single_muon", type = "reco", parameters = [143.425,]},
    {name = "single_proton", type = "reco", parameters = [50.0,]}
]
branch = [
    {name = "neutrino_id", type = "true"},
    {name = "baseline", type = "mctruth"},
    {name = "cc", type = "mctruth"},
    {name = "pdg", type = "mctruth"},
    {name = "interaction_type", type = "mctruth"},
    {name = "category", type = "true"},
    {name = "neutrino_energy", type = "mctruth"},
    {name = "visible_energy", type = "both"},
    {name = "dpT", type = "both"},
    {name = "flash_time", type = "reco"}
]

[[tree]]
name = "signal1mu1p"
sim_only = true
mode = "true"
cut = [
    {name = "neutrino", type = "true"},
    {name = "fiducial_cut", type = "true"},
    {name = "containment_cut", type = "true"},
    {name = "no_photons", type = "true", parameters = [25.0,]},
    {name = "no_electrons", type = "true", parameters = [25.0,]},
    {name = "no_charged_pions", type = "true", parameters = [25.0,]},
    {name = "single_muon", type = "true", parameters = [143.425,]},
    {name = "single_proton", type = "true", parameters = [50.0,]}
]
branch = [
    {name = "neutrino_id", type = "true"},
    {name = "category", type = "true"},
    {name = "visible_energy", type = "both"},
    {name = "fiducial", type = "reco"},
    {name = "containment", type = "reco"},
    {name = "flash_time", type = "reco"},
    {name = "photon_multiplicity", type = "reco", parameters = [25.0,]},
    {name = "electron_multiplicity", type = "reco", parameters = [25.0,]},
    {name = "muon_multiplicity", type = "reco", parameters = [25.0,]},
    {name = "pion_multiplicity", type = "reco", parameters = [143.425,]},
    {name = "proton_multiplicity", type = "reco", parameters = [50.0,]},
]
```

4) Now set up a token with your ICARUS credentials:

```bash
htgettoken -a htvaultprod.fnal.gov -i icarus
``` 

5) Now run the selection by running this on the `build` area (for me this is: `/exp/icarus/app/users/rvizarr/ICARUS_nu_mu_CC0Pi_Selection/srcs/medulla/build`):

```bash
./selection/main /path/to/selection_config.toml
```