## Prerequisites

Be on an ICARUS GPVM (e.g., `icarusgpvm04`), then start from a fresh tmux session:

For AL9 only, you just need to run:
```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection
source medulla_env/bin/activate
```

## Step 1 — Create & Launch the project
```bash
rm -rf /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_G4_project
```
```bash
python3 /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/batch/medulla.py \
  -t /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/selection/toml/1muNp0pi_Nge1_uncontained_G4.toml \
  -p /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_G4_project \
  -b 500 \
  --create-project
```

```bash
python3 /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/batch/medulla.py \
  -p /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_G4_project \
  -e icarus \
  --launch-jobs
```

Now merge files.
```bash
hadd -f /exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_G4.root /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_G4_project/output/output_jobid*.root
```
