## Prerequisites

Be on an ICARUS GPVM (e.g., `icarusgpvm04`), then start from a fresh tmux session:

```bash
tmux new -s medulla
```
Enter jobsub SL7 container:

```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
```

Set up the ICARUS software environment:

```bash
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
```

Set up the required dependencies:
```bash
setup sbnana v10_01_02_01 -q e26:prof
setup cmake v3_27_4
```

Configure and build medulla:
```bash
cmake .. && make -j4
```

Finalize configuration:
```bash
source medulla_env/bin/activate
htgettoken -a htvaultprod.fnal.gov --vaulttokenttl=1d --vaulttokenminttl=12h -i icarus
```

---

## Important notes

- Run all `medulla.py` commands from `/exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection` or `~`. Never from inside the `toml/` subdirectory — Python will import it as a package and break `toml.load()`.
- Use absolute paths for the `-t` and `-p` arguments.
- Your custom cuts must be pushed to GitHub. Worker nodes have no access to `/exp/icarus/...` — they clone your repo fresh on every job.

---

## Step 1 — Create the project
```bash
rm -rf /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project
```
```bash
python3 /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/batch/medulla.py \
  -t /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/selection/toml/1muNp0pi_Nge1_uncontained.toml \
  -p /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project \
  -b 500 \
  --create-project
```

`-b 500` means 500 input files per job. With ~75k files this gives ~150 jobs total, which is well within grid limits.

---

## Step 2 — Run a test job

```bash
python3 /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/batch/medulla.py \
  -p /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project \
  -e icarus \
  --test-job
```

Confirm with `y`. Monitor with:

```bash
jobsub_q -G icarus --jobid <JOBID>
```

---

## Step 3 — Verify the test output

```bash
ls -lh /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/
```

Open the ROOT file and check for TTrees with entries:

```bash
root -l /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/output_jobid0000.root
```

Inside ROOT:

```
_file0->ls()
events->cd("nominal")
selected->GetEntries()
```

A non-zero entry count means the job ran correctly.

---

## Step 4 — Launch all jobs

```bash
python3 /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/batch/medulla.py \
  -p /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project \
  -e icarus \
  --launch-jobs
```

Re-running this is safe — it checks `project.db` and skips already completed jobs automatically.

---

## Monitoring

Number of output files:

```bash
ls /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/ | wc -l 
```

You can see the status of your running jobs in: https://fifemon.fnal.gov/monitor/d/000000187/experiment-batch-details-by-user?from=now-30m&to=now&var-experiment=icarus&var-pool=dune-global&var-pool=fifebatch&orgId=1&var-user=rvizarr

Also, see the status in batch:
```bash
jobsub_q -G icarus --user rvizarr
```

After it's done you might still see one job left, it will update after running:

```bash
python3 /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/batch/medulla.py -p /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project -e icarus --launch-jobs
```
---

## Merge (hadd) Output Files (Selection)

```bash
hadd -f /exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_systematics.root /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/output_jobid*.root
```

Now download the one you want:
```bash
scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_systematics.root "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data"
```

## Merge (hadd) Output Files (Systematics)

```bash
hadd -f /exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_systematics.root /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/output_systematics_jobid*.root
```

Now download the one you want:
```bash
scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_systematics.root "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data"
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `module 'toml' has no attribute 'load'` | Running from inside `toml/` directory | `cd ~` and use absolute paths |
| `FileExistsError: project.db already exists` | Project already created | `rm -rf <project_dir>` then recreate |
| Output ROOT file empty (`variations`, `detsys_results` only) | medulla crashed on worker | `jobsub_fetchlog -G icarus --jobid <JOBID>`, then `cat *.err` |
| `Function true_no_neutral_pions is not registered` | Worker cloned wrong medulla branch | Fix `submit.sh` clone block (see below) |
| `fatal: not a git repository` | `git checkout` ran from wrong directory | `cd` into repo root before `git checkout`, then `cd medulla` |
| 0 jobs after `--create-project` | TOML failed to parse | Delete project, run from `~`, recreate |

---

## submit.sh clone block (correct version)

```bash
git clone https://github.com/rvizarreta/ICARUS-NuMI-CC0pi-Selection.git
cd ICARUS-NuMI-CC0pi-Selection
git checkout feature/rvizarr_cc0pi_selection
cd medulla
mkdir build && cd build
```