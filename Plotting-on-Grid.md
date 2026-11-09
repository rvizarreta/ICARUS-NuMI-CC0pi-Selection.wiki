How to regenerate all spineplot figures (13 observables × 6 analyses = 78 jobs) on the Fermilab grid.

## What this does

Each job runs one `(observable, analysis)` pair via HTCondor:

- `PROCESS` = 0–77
- `OBS_INDEX = PROCESS / 6`  → picks the observable
- `ANALYSIS_INDEX = PROCESS % 6`  → picks the analysis (a0 = base `.toml`, a1 = xSecUncertainty, a2 = xSecUncertainty_Exp, a3 = FluxUncertainty, a4 = FluxUncertainty_Exp, a5 = DetectorUncertainty)

Each job: sets up the environment, pip-installs deps, clones the repo from GitHub, stages the input ROOT file locally, runs `run_one(ANALYSES[i])`, and ships only the figures it created to a flat pnfs output directory.

## Prerequisites (check every time)

The workers clone from GitHub, so any code/TOML change must be pushed first.

```bash
# from your repo checkout
git push origin feature/rvizarr_cc0pi_selection

# confirm the branch tip on GitHub matches what you expect
git ls-remote origin feature/rvizarr_cc0pi_selection
```

`submit_plots.sh` is NOT tracked in git — jobsub ships it directly from `/exp`. It lives at:

```
/exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots.sh
```

Don't forget to update the data file if you make changes:
```bash
ifdh rm /pnfs/icarus/persistent/users/rvizarr/plots/icarus_numi_numu_mc_onbeam_offbeam_syst_ppfx.root
ifdh cp /exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_ppfx.root \
        /pnfs/icarus/persistent/users/rvizarr/plots/icarus_numi_numu_mc_onbeam_offbeam_syst_ppfx.root
```

Also upload the G4 covariance matrices (referenced via `external_covariances` in the
dpT, leading_proton_momentum, dalphaT, opening_angle, and leading_muon_NuMI_angle
TOMLs — 5 observables × 3 particles × 2 containment = 30 files):

```bash
G4SRC=/exp/icarus/app/users/rvizarr/gundam-icarus/configs/Configs_ParameterSet/G4/outputs
G4DEST=/pnfs/icarus/persistent/users/rvizarr/plots/G4

ifdh rmdir "$G4DEST" 2>/dev/null
ifdh mkdir "$G4DEST"

for f in $(\ls -1 "$G4SRC"/*.root); do
    ifdh cp "$f" "$G4DEST/$(basename "$f")"
done
```

Confirm all 30 landed:
```bash
\ls -1 "$G4DEST" | wc -l   # want 30
```

Also upload the binning files that `external_covariance.py` reads for bin edges
(referenced via `external_covariances.binning_files` in the same 5 TOMLs as the
G4 matrices above — dpT, leading_proton_momentum, dalphaT, opening_angle,
leading_muon_NuMI_angle). These are read directly by `read_bin_edges()` in
`external_covariance.py`, separately from the `.root` covariance matrices, and
are their own staging requirement:
 
```bash
BINSRC=/exp/icarus/app/users/rvizarr/gundam-icarus/configs/binnings
BINDEST=/pnfs/icarus/persistent/users/rvizarr/plots/binnings
 
ifdh rmdir "$BINDEST" 2>/dev/null
ifdh mkdir "$BINDEST"
 
for f in $(\ls -1 "$BINSRC"/*.txt); do
    ifdh cp "$f" "$BINDEST/$(basename "$f")"
done
```
 
Confirm all 26 landed:
```bash
\ls -1 "$BINDEST" | wc -l   # want 26
```
 
This upload only needs rerunning when the source `.txt` files at `$BINSRC` change
(e.g. bin edges are redefined) — not before every submission. Unlike
`plots_project/status` and `output`, which are scratch and get cleared every
run, `/pnfs/icarus/persistent/...` is permanent storage: once uploaded, every
future submission's staging block in `submit_plots.sh` pulls from this same
copy.
 
Confirm it still has the ship-filter logic (should return `2`):
 
```bash
grep -c "before_plot" /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots.sh
```
 
Confirm `submit_plots.sh` still stages and rewrites the binning files, same as
the G4 block (should return at least `1` each):
 
```bash
grep -c "05c_bin_stage_start" /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots.sh
grep -c "05d_bin_stage_done" /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots.sh
```
 
Input ROOT file staged at (update in `submit_plots.sh` if it changes):
 
```
/pnfs/icarus/persistent/users/rvizarr/plots/icarus_numi_numu_mc_onbeam_offbeam_syst_ppfx.root
```

## Step 1 — Clear old status/output

`ifdh` must be set up first (`setup sbnana ...` provides it if `ifdh: command not found`).

```bash
ifdh rmdir /pnfs/icarus/scratch/users/rvizarr/plots_project/status 2>/dev/null
ifdh rmdir /pnfs/icarus/scratch/users/rvizarr/plots_project/output 2>/dev/null
mkdir /pnfs/icarus/scratch/users/rvizarr/plots_project/status
mkdir /pnfs/icarus/scratch/users/rvizarr/plots_project/output
```

Confirm both empty (both must print `0`):

```bash
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project/status/ | wc -l
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project/output/ | wc -l
```

## Step 2 — Submit 84 jobs

```bash
jobsub_submit -G icarus -N 84 \
  --memory=8000MB --disk=20GB --expected-lifetime=24h \
  --resource-provides=usage_model=DEDICATED,OPPORTUNISTIC \
  --append_condor_requirements='(TARGET.HAS_Singularity==true)' \
  --singularity-image=/cvmfs/singularity.opensciencegrid.org/fermilab/fnal-wn-sl7:latest \
  file:///exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots.sh \
  -- /pnfs/icarus/scratch/users/rvizarr/plots_project
```

Note the cluster ID from the output.

## Step 3 — Monitor

```bash
jobsub_q -G icarus --user rvizarr | tail -1
```

Live per-job progress markers (each job writes `00_start` … `08_ship_done`, or a `99_<step>_failed` on failure):

```bash
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project/status/
```

Full-systematics jobs take hours each. Overhead per job: pip ~11–30 min, stage ~2–30 min, then the plot compute.

## Step 4 — Verify success (when queue is empty)

Count clean successes (want `78`):

```bash
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project/status/ | grep -c 08_ship_done
```

List any failures by step + tag (want nothing):

```bash
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project/status/ | grep 99_
```

A `99_plot_failed` etc. names the exact `<obs>_a<N>` that failed. Read its log:

```bash
grep -B2 -A15 "Traceback\|Error" \
  /pnfs/icarus/scratch/users/rvizarr/plots_project/output/run_<CLUSTER>_<obs>_a<N>.log | tail -30
```

Sanity-check files-per-job (a1–a5 should each ship ~6 files = 3 figs × 2 ext; a0 ships the base set):

```bash
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project/output/ | grep -v '^run_' | sed 's/__.*//' | sort | uniq -c
```

## Step 5 — Copy plots into the repo

First clear the repo's jpeg/pdf folders, so files from older runs (with figure names the new run no longer produces) don't survive the copy and stay committed:

```bash
BASE=/exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/spineplot/myAnalysis/1muNp0pi_Nge1_uncontained
for obs in dalphaT dpT dphiT leading_muon_NuMI_angle leading_muon_length leading_muon_momentum leading_muon_polar_angle leading_pion_length leading_proton_momentum opening_angle vertex_x vertex_y vertex_z; do
    rm -f "$BASE/$obs/jpeg/"*.jpeg "$BASE/$obs/pdf/"*.pdf
done
```

Output files are named `<obs>_a<N>__<figname>.<ext>` in one flat directory. This strips the `<obs>_a<N>__` prefix and routes each file to `<obs>/jpeg/` or `<obs>/pdf/`.

Paste as one block (variables must be set in the same shell as the loop):

```bash
BASE=/exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/spineplot/myAnalysis/1muNp0pi_Nge1_uncontained
SRC=/pnfs/icarus/scratch/users/rvizarr/plots_project/output
OBSERVABLES="dalphaT dpT dpTT_lp dphiT leading_muon_NuMI_angle leading_muon_length leading_muon_momentum leading_muon_polar_angle leading_pion_length leading_proton_momentum opening_angle vertex_x vertex_y vertex_z"
count=0
for f in $(\ls -1 "$SRC" | grep -v '^run_'); do
    tag="${f%%__*}"; rest="${f#*__}"
    obs=""
    for o in $OBSERVABLES; do
        case "$tag" in ${o}_a[0-9]) obs="$o"; break;; esac
    done
    [ -z "$obs" ] && continue
    case "$rest" in
        *.jpeg) dest="$BASE/$obs/jpeg";;
        *.pdf)  dest="$BASE/$obs/pdf";;
        *) continue;;
    esac
    mkdir -p "$dest"
    cp "$SRC/$f" "$dest/$rest"
    count=$((count+1))
done
echo "copied $count files"
```

Check per-observable counts with `\ls -1 "$BASE/<obs>/jpeg/" | wc -l` (`find` may be shadowed by a `samweb` alias — use `ls`, not `find`).

## Step 6 — Commit and push

Stage ONLY plot folders (the working tree has large untracked junk — never `git add .`; note `git add -u` will NOT stage new files):

```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection
git add spineplot/myAnalysis/1muNp0pi_Nge1_uncontained/*/jpeg spineplot/myAnalysis/1muNp0pi_Nge1_uncontained/*/pdf
```

Confirm only jpeg/pdf are staged (should print nothing):

```bash
git status --short | grep '^A' | grep -v '\.\(jpeg\|pdf\)$'
```

Then:

```bash
git commit -m "Regenerate CC0pi grid plots"
git push origin feature/rvizarr_cc0pi_selection
```

## Re-running only a subset

`PROCESS` is always `0..N-1`, so a plain `-N 6` submits PROCESS 0–5 (= dalphaT's 6 analyses), NOT an arbitrary observable. To rerun a single observable, copy `submit_plots.sh` to a variant and hardcode its `OBSERVABLES` array to that one observable, then submit `-N 6`:

```bash
cp submit_plots.sh submit_one.sh
# edit submit_one.sh: OBSERVABLES=(leading_muon_momentum)
```

With one observable in the array, PROCESS 0–5 map to a0–a5 of that observable.

## Known pitfalls

- **`git add -u` does not add new files.** New plots are untracked; use the explicit path add above.
- **`find` is shadowed** by a `samweb` alias in some shells and prints `samweb: command not found` / returns 0. Use `ls` for counting.
- **Worker sees only `/cvmfs` and `/pnfs`, not `/exp`.** That's why the repo is cloned and the input file is `ifdh cp`'d locally.
- **TOML `output.path` must be `.`** (not an absolute `/Users` or `/exp` path) — absolute paths break on the worker (`Read-only file system`).
- **TOML arrays must be homogeneous** — `[0.226, 3]` (float, int) is rejected by the strict `toml` parser; write `[0.226, 3.0]`.
- **`abs_*_residual` display variables** must be defined only in the base `<obs>.toml`, never in the common config or uncertainty TOMLs (they lack the precompute → `combine()` KeyError).
- **Length observables** (leading_muon_length, leading_pion_length) have no truth info → fewer figures, no residual/smearing plots. Not an error.