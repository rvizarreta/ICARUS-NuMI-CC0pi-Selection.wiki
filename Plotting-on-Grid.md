1. Start from a fresh tmux session:

```bash
tmux new -s plotting
```
2. Enter working area:

```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/spineplot/myAnalysis/1muNp0pi_Nge1_uncontained
```

3. Run python script:

```bash
source plotting_env/bin/activate
python3 run_all.py
```