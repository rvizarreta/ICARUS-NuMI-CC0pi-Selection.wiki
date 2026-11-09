How to regenerate all sideband spineplot figures (13 observables × 6 analyses = 78 jobs) on the Fermilab grid. Companion to `GRID_PLOTS_RUNBOOK.md` (signal/uncontained) — same pipeline, different analysis directory, submit script, and pnfs project.

## What differs from the signal runbook

| | Signal (uncontained) | Sideband |
|---|---|---|
| Analysis dir | `spineplot/myAnalysis/1muNp0pi_Nge1_uncontained` | `spineplot/myAnalysis/1muNp0pi_Nge1_sideband_uncontained` |
| Submit script | `submit_plots.sh` | `submit_plots_sideband.sh` |
| pnfs project | `/pnfs/icarus/scratch/users/rvizarr/plots_project` | `/pnfs/icarus/scratch/users/rvizarr/plots_project_sideband` |
| Observables | 13 | 13 (same list; `leading_pion_KE` exists in the sideband dir but is EXCLUDED — no `_plots.py`, single TOML) |

Everything else is identical: same job math (`OBS_INDEX = PROCESS/6`, `ANALYSIS_INDEX = PROCESS%6`), same analysis mapping (a0 = base `.toml`, a1 = xSecUncertainty, a2 = xSecUncertainty_Exp, a3 = FluxUncertainty, a4 = FluxUncertainty_Exp, a5 = DetectorUncertainty), same staged input file (it contains both `selected*` and `sideband*` trees), same ship filter.

## Prerequisites (check every time)

Workers clone from GitHub — push all code/TOML changes first:

```bash
git push origin feature/rvizarr_cc0pi_selection
git ls-remote origin feature/rvizarr_cc0pi_selection
```

`submit_plots_sideband.sh` is NOT tracked in git; it lives at:

```
/exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots_sideband.sh
```

It is a copy of `submit_plots.sh` with only `ANA_DIR` changed to the sideband directory (the `OBSERVABLES` list is the same 13). Confirm the ship filter and the sideband dir are present (expect `2` and `1`):

```bash
grep -c "before_plot" /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots_sideband.sh
grep -c "1muNp0pi_Nge1_sideband_uncontained" /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots_sideband.sh
```

Confirm no sideband TOML has an absolute output path (must print nothing except the excluded `leading_pion_KE`):

```bash
grep -rn "^path =" spineplot/myAnalysis/1muNp0pi_Nge1_sideband_uncontained/*/[a-z]*.toml | grep -v "'\.'"
```

## Step 1 — Clear old status/output

`ifdh mkdir`/`mkdir_p` fail silently on the GPVM for new top-level dirs — use plain POSIX `mkdir -p` on the NFS mount instead; it works and reports errors honestly:

```bash
mkdir -p /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/status
mkdir -p /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/output
```

If re-running, clear old contents first (ifdh works for rm once dirs exist; `setup sbnana ...` provides ifdh):

```bash
for f in $(\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/output/); do ifdh rm /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/output/$f; done
for f in $(\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/status/); do ifdh rm /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/status/$f; done
```

Confirm both empty (both must print `0`):

```bash
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/status/ | wc -l
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/output/ | wc -l
```

## Step 2 — Submit 78 jobs

```bash
jobsub_submit -G icarus -N 84 \
  --memory=8000MB --disk=20GB --expected-lifetime=24h \
  --resource-provides=usage_model=DEDICATED,OPPORTUNISTIC \
  --append_condor_requirements='(TARGET.HAS_Singularity==true)' \
  --singularity-image=/cvmfs/singularity.opensciencegrid.org/fermilab/fnal-wn-sl7:latest \
  file:///exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/submit_plots_sideband.sh \
  -- /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband
```

Note the cluster ID.

## Step 3 — Monitor

```bash
jobsub_q -G icarus --user rvizarr | tail -1
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/status/
```

Markers per job: `00_start` … `08_ship_done`, or `99_<step>_failed`. Full-systematics a0 jobs take hours.

## Step 4 — Verify success (when queue is empty)

```bash
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/status/ | grep -c 08_ship_done   # want 78
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/status/ | grep 99_               # want nothing
```

Files-per-job check — expected counts, derived from the TOML figure definitions (each figure ships .jpeg + .pdf):

- a1–a5 (uncertainty): 3 figures × 2 = **6** files per tag
- a0, full-truth observables (15 figures): 15 × 2 = **30**
- a0, `leading_muon_length` / `leading_pion_length` (6 figures, no truth info): 6 × 2 = **12**
- Total: 65 × 6 + 11 × 30 + 2 × 12 = 390 + 330 + 24 = **744**

```bash
\ls -1 /pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/output/ | grep -v '^run_' | sed 's/__.*//' | sort | uniq -c | sort -n
```

On failure, read the log: `grep -B2 -A15 "Traceback\|Error" .../output/run_<CLUSTER>_<obs>_a<N>.log | tail -30`

## Step 5 — Copy plots into the repo

Clear-then-copy, one paste (variables must be in the same shell as the loops). The clear prevents figures from older runs — with names the new run no longer produces — from surviving in the repo:

```bash
BASE=/exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/spineplot/myAnalysis/1muNp0pi_Nge1_sideband_uncontained
SRC=/pnfs/icarus/scratch/users/rvizarr/plots_project_sideband/output
OBSERVABLES="dalphaT dpT dpTT_lp dphiT leading_muon_NuMI_angle leading_muon_length leading_muon_momentum leading_muon_polar_angle leading_pion_length leading_proton_momentum opening_angle vertex_x vertex_y vertex_z"
for obs in $OBSERVABLES; do
    rm -f "$BASE/$obs/jpeg/"*.jpeg "$BASE/$obs/pdf/"*.pdf
done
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

Expect `copied 744 files`. Per-observable jpeg counts (15+15=**30** full-truth; 6+15=**21** length observables):

```bash
for obs in $OBSERVABLES; do echo "$obs: $(\ls -1 "$BASE/$obs/jpeg/" | wc -l)"; done
```

## Step 6 — Commit and push

Stage only the plot folders — never `git add .` (the tree has untracked junk), and `git add -u` will NOT stage new files:

```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection
git add spineplot/myAnalysis/1muNp0pi_Nge1_sideband_uncontained/*/jpeg spineplot/myAnalysis/1muNp0pi_Nge1_sideband_uncontained/*/pdf
git status --short | grep '^[AMD]' | grep -v '\.\(jpeg\|pdf\)$'    # must print nothing
git commit -m "Regenerate sideband CC0pi grid plots"
git push origin feature/rvizarr_cc0pi_selection
```

If the pull in your local is rejected (remote moved ahead): `git pull --rebase origin feature/rvizarr_cc0pi_selection`, then pull again.

## Re-running only a subset

Copy `submit_plots_sideband.sh` to a variant, hardcode `OBSERVABLES=(<one_observable>)`, submit `-N 6` (PROCESS 0–5 then map to a0–a5 of that observable).

## Known pitfalls (sideband-specific)

- **`leading_pion_KE` is excluded**: no `_plots.py`, single TOML, and its `output.path` is still absolute. Do not add it to the `OBSERVABLES` array without first bringing it to the standard structure.
- **`ifdh mkdir` / `ifdh mkdir_p` fail silently** for new top-level dirs under `/pnfs/.../rvizarr/` (rc=0, no error, no directory). Use plain `mkdir -p` on the NFS mount and verify with `ls -la`.
- **Stray committed jpegs at observable-folder roots** (e.g. `dpT/dpT_FluxUncertainty.jpeg`, several under `leading_muon_NuMI_angle/`): the Step 5 clear only touches `jpeg/` and `pdf/` subdirs, so these root-level files persist in git untouched.
- Sideband samples use trees `sideband` / `sideband_nonmatched` and systematics `sideband_variationTree` / `sideband_multisigmaTree` / `sideband_NuMIfluxsimTree` — all present in the same staged input file as signal.
- All general pitfalls from the signal runbook apply (TOML homogeneous arrays, `output.path = '.'`, `find` shadowed by `samweb`, worker sees only `/cvmfs` + `/pnfs`).