Instructions below are deprecated. Please refer to this link for new instructions: https://github.com/justinjmueller/medulla/blob/develop/tutorial/tutorial.md

## Summary of new instructions

1. Start from a fresh tmux session:

```bash
tmux new -s mysession
```
2. Enter jobsub SL7 container:

```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
```

3. Setup environment:

```bash
# Set up the SBN software environment:
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh

# Set up the required dependencies:
setup sbnana v10_01_02_01 -q e26:prof
setup cmake v3_27_4
```

4. In case you need to rebuild medulla, enter the /build directory and do `make -j4`.

5. You can run your selection by:

```bash
./../../build/selection/medulla 1muNp0pi_Nge1_uncontained.toml
```

6. You can also create a batch project by:

```bash
python3 ../../batch/medulla.py -t /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/selection/toml/1muNp0pi_Nge1_uncontained.toml -p /pnfs/icarus/scratch/users/rvizarr -b 1 --create-project
```

7. Then you can run a test job by:

```bash
python3 ../../batch/medulla.py -p /pnfs/icarus/scratch/users/rvizarr -e icarus --test-job
```

## Forking the Repository

Let's perform a fresh installation of medulla using good coding practices.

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

## Set Up and Build Area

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

Once inside the container, you just have to source the setup file to build your project within the repository, setting SPINE, sbnana, and sbnanaobj. You just have to do this once!

```bash
source initial_setup.sh
```

### Re-Source Environment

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

That's all! Now you have your own branch ready to work with medulla. 

### How to Recompile?

In case you make a change on the header files, you just need to issue the `make` command on the `/build` directory.


## Directory Structure

Here you can see the directory structure:

<img width="278" height="224" alt="image" src="https://github.com/user-attachments/assets/eef247c1-71bc-46b5-894d-b03165f78fe0" />

Let's take a look with more detail:

* ```build/selection/main```: This is the main reference file, don't make any changes inside /build.
* ```selection/toml```: Configuration files. This is where your logic is written.
* ```selection/include```: Source files needed for analysis.
* ```selection/src```: C files that you might need to modify as well.