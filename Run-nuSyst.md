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