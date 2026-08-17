## Prerequisites

Be on an ICARUS GPVM (e.g., `icarusgpvm04`), then start from a fresh tmux session:

```bash
tmux new -s medulla
```

For AL9 only, you just need to run:
```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection
source medulla_env/bin/activate
```

If you need to use an SL7 container:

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

If you are using AL9, then do:
```bash
python3 /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/batch/medulla.py \
  --toml /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/selection/toml/1muNp0pi_Nge1_uncontained.toml \
  --project-dir /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project \
  --batch-size 500 \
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
hadd -f /exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained.root /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/output_jobid*.root
```

Now download the one you want:
```bash
DEST="/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data/"

scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained.root "$DEST"
```

## Merge (hadd) Output Files (Systematics)

```bash
hadd -f /exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_systematics.root /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/output_systematics_jobid*.root
```

## Verify POT Before Downloading

Always check the merged file's POT before copying it locally — a wrong file path, incomplete merge, or stale local file can silently give you the wrong POT.

```bash
root -l -b -q '/exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained.root' -e '_file0->cd("events/nominal"); POT->Print();'
```

Expected output: `Total sum= 7.78521e+20` (raw nominal POT before subrun correction). Note that the corrected POT used in all plotting scripts is `7.178e20`, accounting for subtracted subruns where SPINE reconstruction failed — this correction is NOT reflected in the raw POT histogram and must be applied manually in analysis code.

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
| POT doesn't match expected value | Wrong file or merge incomplete | Check with: `root -l -b -q '<file>' -e '_file0->cd("events/nominal"); POT->Print();'` and compare against expected 7.78×10²⁰ |

---

## submit.sh clone block (correct version)

```bash
git clone https://github.com/rvizarreta/ICARUS-NuMI-CC0pi-Selection.git
cd ICARUS-NuMI-CC0pi-Selection
git checkout feature/rvizarr_cc0pi_selection
cd medulla
mkdir build && cd build
```

## Handling Failed Jobs (Corrupted Output Files)

Some jobs may produce corrupted output files (typically 438–442 bytes) instead of the expected ~15MB output. This happens when a job is killed mid-execution due to memory or time limits. The workflow below handles these failures.

### Identify failed jobs

```bash
ls -l /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/ | grep "output_jobid" | grep -v "systematics" | awk '{if ($4+0 < 10000) print $4, $8}'
```

Save the failed job IDs to a file:

```bash
ls -l /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/ | grep "output_jobid" | grep -v "systematics" | awk '{if ($4+0 < 10000) print $8}' | sed 's/output_jobid0*//' | sed 's/\.root//' > /exp/icarus/app/users/rvizarr/failed_jobs.txt
cat /exp/icarus/app/users/rvizarr/failed_jobs.txt | wc -l
```

### Delete failed output files

```bash
while read jobid; do
    padded=$(printf '%04d' $jobid)
    rm -f /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/output_jobid${padded}.root
    rm -f /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/output/output_systematics_jobid${padded}.root
done < /exp/icarus/app/users/rvizarr/failed_jobs.txt
```

### Reset failed jobs to pending in the database

The project database lives on pnfs and cannot be edited directly with sqlite3. Copy it locally, edit it, then copy it back using ifdh:

```bash
rm -f /exp/icarus/app/users/rvizarr/project_pnfs.db
ifdh cp /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/project.db /exp/icarus/app/users/rvizarr/project_pnfs.db

while read jobid; do
    sqlite3 /exp/icarus/app/users/rvizarr/project_pnfs.db "UPDATE jobs SET status='pending' WHERE jobid=$jobid;"
done < /exp/icarus/app/users/rvizarr/failed_jobs.txt

sqlite3 /exp/icarus/app/users/rvizarr/project_pnfs.db "SELECT status, COUNT(*) FROM jobs GROUP BY status;"

ifdh rm /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/project.db
ifdh cp /exp/icarus/app/users/rvizarr/project_pnfs.db /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/project.db
```

### Resubmit pending jobs

Pre-stage the database so medulla's internal `cp` can read it, then launch:

```bash
cat /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project/project.db > /dev/null
python3 /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/batch/medulla.py \
  -p /pnfs/icarus/scratch/users/rvizarr/1muNp0pi_uncontained_project \
  -e icarus \
  --launch-jobs
```

### Notes

- `cp` and `mv` fail silently on pnfs dCache. Always use `ifdh cp` and `ifdh rm` for database operations.
- medulla's `check_project_status` overwrites the local database copy on every run by scanning output files. If the pnfs copy is stale, the local edits will be lost. Always copy back to pnfs immediately after editing.
- If a token is expired, renew with: `htgettoken -i icarus -a htvaultprod.fnal.gov`