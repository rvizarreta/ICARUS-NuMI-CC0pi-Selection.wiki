First enter dedicated work area:

```bash
tmux attach -t nusyst
```

Enter work area
```bash
cd /exp/icarus/app/users/rvizarr/nuSyst-icarus
```

Enter sl7 container:
```bash
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
```

Setup environment:
```bash
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
setup genie_xsec v3_04_00   -q AR2320i00000:e1000:k250
setup genie     v3_04_00i   -q e26:prof
setup sbnanaobj v09_23_00_02 -q e26:prof
setup icaruscode v09_89_01_02p02 -q e26:prof
setup cmake v3_21_4

export MYWD=/exp/icarus/app/users/rvizarr/nuSyst-icarus
unsetup nusystematics 2>/dev/null
unsetup systematicstools 2>/dev/null
export CMAKE_PREFIX_PATH=$MYWD/nusystematics-build/Linux:$CMAKE_PREFIX_PATH
export LD_LIBRARY_PATH=$MYWD/nusystematics-build/Linux/lib:$LD_LIBRARY_PATH
export PATH=$MYWD/nusystematics-build/Linux/bin:$PATH
source $MYWD/nusystematics-build/Linux/bin/setup.systematicstools.sh
source $MYWD/nusystematics-build/Linux/bin/setup.nusystematics.sh
source $MYWD/sbnnusyst-build/Linux/bin/setup.sbnnusyst.sh
```

Then run:
```bash
UpdateReweight --help 2>&1 | head -20
```
You should see:

<img width="1184" height="461" alt="image" src="https://github.com/user-attachments/assets/4042c57b-dd39-4585-9760-554978dbf44f" />
