Now let's perform a fresh installation of medulla using good coding practices.

1. First, make a fork of the original repository and include feature branches. Medulla is currently located on the branch feature/medulla.

2. Now fork the original branch repository by:

```bash
git clone -b <feature-brach> -- single-branch <forked-repo-url>
```

Now cd onto the new directory that was created with the name of the repository.

3. Create a new branch to work, for example:

```bash
git checkout -b feature/medulla-renzo
```

This is the place where we will do all of our changes.

4. Create a initial_setup.sh file with the following:

```bash
#!/bin/bash

experiment="icarus"

function make_new_dev_area() {
    # This sets up a new MRB dev area with the right qualifiers
    # for the rest of the setup. These qualifiers refer to the
    # larsoft tagged release specifiers.
    mrb newDev -f -v v10_06_00_02 -q e26:prof
    source localProducts_larsoft_v10_06_00_02_e26_prof/setup
}

function set_spine_sbnanaobj() {
    # This sets up a development area for the sbnanaobj package
    # and applies two cherry-picks to the package to add the
    # necessary modifications for the SPINE reconstruction
    # outputs.
    cd srcs
    mrb g sbnanaobj
    cd sbnanaobj
    git checkout feature/mueller_spine
    cd ../..
}

function set_spine_sbnana() {
    # This sets up a development area for the sbnana package.
    cd srcs
    mrb g sbnana
    cd sbnana
    git checkout feature/smithja_BNBQuality
    cd ../..
}

function set_medulla() {
    # This sets up the medulla package, which is a collection of tools
    # for analyzing the SPINE reconstruction outputs.
    git clone https://github.com/justinjmueller/medulla.git medulla
    cd medulla
    git checkout feature/medulla
    mkdir build && cd build
    cmake ..
    make
    cd ../../..
}

function get_bearer_token() {
    export BEARER_TOKEN_FILE=/tmp/bt_u$(id -u)
    htgettoken -a htvaultprod.fnal.gov -i $experiment
}

# Build the full development area!
source /cvmfs/${experiment}.opensciencegrid.org/products/${experiment}/setup_${experiment}.sh
make_new_dev_area
set_spine_sbnanaobj
set_spine_sbnana
mrbsetenv
mrb i -j4
#set_medulla
```  

To run this you will need to be within a SL7 container, create the apptainer_sl7_icarus.sh file:

```bash
#!/bin/bash

#sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev.sh

[[ -d '/scratch' ]] && export APPTAINER_BINDPATH+="${APPTAINER_BINDPATH:+,}/scratch"

export myPS1="[\u@\h \W]$ "
export APPTAINERENV_PS1=$myPS1

#export myPS1=${PS1:-"[\h \D{}] \W > "}
#export APPTAINERENV_PS1="SL7> $myPS1"

echo "Current working directory is: ${PWD}"
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer exec \
--pid --ipc \
-B /etc/hosts,/run/user/$(id -u),/tmp,/opt,/cvmfs,/exp/,/pnfs/,/nashome \
--home ~/:${HOME} --pwd ${PWD} \
/cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest /bin/bash --rcfile /exp/$(id -ng)/data/users/vito/podman/profile

echo "Exiting SL7 dev container and clening up tokens from /run/user area (if any)"
rm -fv /run/user/$(id -u)/bt_u$(id -u)
```

Now access the container by:

```bash
apptainer_sl7_icarus.sh
```

Once inside the container, you just have to source the setup file to build your project within the repository. You just have to do this once!

```bash
source initial_setup.sh
```

5. If you need to re-logging or starting from a fresh session, a modified script is needed. For this purpose, create a setup.sh file:

```bash
#!/bin/bash

experiment="icarus"

function set_samweb() {
    export SAM_EXPERIMENT=$experiment 
    export SAM_GROUP=$experiment
    export SAM_STATION=$experiment 
    export SAM_WEB_HOST=sam$experiment.fnal.gov 
    export IFDH_BASE_URI=http://sam$experiment.fnal.gov:8480/sam/$experiment/api/
    setup sam_web_client
}

function get_bearer_token() {
    export BEARER_TOKEN_FILE=/tmp/bt_u$(id -u)
    htgettoken -a htvaultprod.fnal.gov -i $experiment
}

function apply_tweaks() {
    # Fix the terminal type in screen sessions. This is important if
    # you are using a terminal multiplexer like screen or tmux!
    export TERM=xterm

    # Enable color support for ls and grep if available
    if command -v dircolors >/dev/null 2>&1; then
        # Set up LS_COLORS
        eval "$(dircolors -b)"
        alias ls='ls --color=auto'
        alias grep='grep --color=auto'
        alias egrep='egrep --color=auto'
        alias fgrep='fgrep --color=auto'
    fi

    # Optional: colorized prompt (bash only)
    if [[ $- == *i* ]] && [[ -n "$PS1" ]]; then
        # Set a colored prompt: user@host:cwd$
        #PS1='\[\e[0;32m\]\u@\h\[\e[0m\]:\[\e[0;34m\]\w\[\e[0m\]\$ '
        PS1='\[\e[0;32m\]$>\[\e[0m\] '
    fi
}

# Setup CVMFS area
source /cvmfs/$experiment.opensciencegrid.org/products/$experiment/setup_$experiment.sh

# Source the localProducts setup script
source localProducts_larsoft_v10_06_00_02_e26_prof/setup

# Setup SAMWeb and the proxy certificate
set_samweb
get_bearer_token

# Finish setting up the environment
mrbsetenv

# Apply tweaks to the environment
apply_tweaks
```

Now you can just source it by:

```bash
source setup.sh
```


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