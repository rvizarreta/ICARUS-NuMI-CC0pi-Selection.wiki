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