This document covers the full pipeline for adding ZExp axial form factor PCA systematic weights (b1–b4) to the GUNDAM input file. The pipeline has two main phases:

- **Phase 1 (one-time):** Build the software, generate chunk lists, run `UpdateReweight` on all production CAFs
- **Phase 2 (repeat):** Every time a new GUNDAM input file is generated, inject the PCA weights into it

---

## Phase 1: One-Time Setup

### 1.1 Create work directory

```bash
mkdir -p /exp/icarus/app/users/rvizarr/nuSyst-icarus
cd /exp/icarus/app/users/rvizarr/nuSyst-icarus
```

### 1.2 Enter SL7 container

```bash
tmux new -s nusyst   # or: tmux attach -t nusyst
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
```

### 1.3 Set up UPS environment

```bash
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
setup genie_xsec v3_04_00   -q AR2320i00000:e1000:k250
setup genie     v3_04_00i   -q e26:prof
setup sbnanaobj v09_23_00_02 -q e26:prof
setup icaruscode v09_89_01_02p02 -q e26:prof
setup cmake v3_21_4
```

### 1.4 Clone and build nusystematics

```bash
cd /exp/icarus/app/users/rvizarr/nuSyst-icarus
git clone --branch develop https://github.com/NuSystematics/nusystematics.git nusystematics-src
mkdir -p nusystematics-build
cd nusystematics-build
cmake ../nusystematics-src
make install -j8
cd ..
```

### 1.5 Clone and build sbnnusyst

```bash
git clone https://github.com/jedori0228/sbnnusyst.git sbnnusyst-src
mkdir -p sbnnusyst-build
cd sbnnusyst-build
export CMAKE_PREFIX_PATH=/exp/icarus/app/users/rvizarr/nuSyst-icarus/nusystematics-build/Linux:$CMAKE_PREFIX_PATH
cmake -Dnusystematics_DIR=/exp/icarus/app/users/rvizarr/nuSyst-icarus/nusystematics-build/Linux/lib/cmake/nusystematics ../sbnnusyst-src
make install -j8
cd ..
```

### 1.6 Create the ParameterHeader fcl

Create `zexpansion_weighter.ParameterHeader.fcl` in the work directory. This configures the four PCA components of the z-expansion axial form factor (b1–b4), each varied at σ = −3, −2, −1, 0, +1, +2, +3.

Reference copy: `/exp/icarus/app/users/dihans/sbnnusyst_v09_89_01_02p02/work/zexpansion_weighter.ParameterHeader.fcl`

```bash
cp /exp/icarus/app/users/dihans/sbnnusyst_v09_89_01_02p02/work/zexpansion_weighter.ParameterHeader.fcl \
   /exp/icarus/app/users/rvizarr/nuSyst-icarus/zexpansion_weighter.ParameterHeader.fcl
```

### 1.7 Set up custom environment paths

Run this every time you open a new session (after the UPS setup above):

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

Verify with:
```bash
UpdateReweight --help 2>&1 | head -5
```
You should see the GENIE ASCII art banner.

<img width="1184" height="461" alt="image" src="https://github.com/user-attachments/assets/4042c57b-dd39-4585-9760-554978dbf44f" />

### 1.8 Generate input chunk lists

> **Run outside the SL7 container.**

Queries SAM for the full 2025A NuMI FHC CAF dataset (76,588 files), splits into 100-file chunks, and stages the chunk lists to pnfs. Only needs to be run once.

```bash
bash /exp/icarus/app/users/rvizarr/nuSyst-icarus/batch/prepare_chunks.sh
```

Expected output:
```
Full list has 76588 files
Created 766 chunks
```

Chunk lists land at:
```
/pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst_chunks/chunk_NNNN.txt
```

### 1.9 Package builds into tarball and stage to pnfs

Grid workers cannot access `/exp` directly. Package the builds into a tarball for workers to fetch at runtime.

```bash
cd /exp/icarus/app/users/rvizarr/nuSyst-icarus

tar czf nuSyst-icarus-builds.tar.gz \
    nusystematics-build/Linux \
    sbnnusyst-build/Linux \
    zexpansion_weighter.ParameterHeader.fcl

ifdh rm /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst_chunks/nuSyst-icarus-builds.tar.gz 2>/dev/null || true

ifdh cp nuSyst-icarus-builds.tar.gz \
    /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst_chunks/nuSyst-icarus-builds.tar.gz
```

### 1.10 Run UpdateReweight batch jobs

> **Run outside the SL7 container.**

Submit 766 grid jobs — one per chunk. Each job stages 100 production CAFs locally, runs `UpdateReweight` with the ZExp PCA fcl, and copies the output back to pnfs.

```bash
htgettoken -a htvaultprod.fnal.gov -i icarus
bash /exp/icarus/app/users/rvizarr/nuSyst-icarus/batch/launch_pca.sh 766
```

Monitor jobs:
```bash
jobsub_q --user rvizarr -G icarus | tail -3
```

Output lands at:
```
/pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst/chunk_NNNN_reweighted.caf.root
```

Expected: 766 files when complete. Verify one output file has correct weights (CCQE events should have non-unity values at indices 128–131).

> **Note:** If jobs get held due to OOM, check memory usage with:
> ```bash
> condor_q -name jobsub04.fnal.gov -constraint 'Owner=="rvizarr"' \
>   -format "%d " ProcId -format "mem_req=%s " RequestMemory \
>   -format "mem_used=%s\n" MemoryUsage | head -5
> ```
> Current memory setting is 5000MB in `batch/launch_pca.sh`.

---

## Phase 2: Inject PCA Weights into GUNDAM File

**Repeat this every time a new GUNDAM input file is generated.** The reweighted CAFs from Phase 1 are permanent and do not need to be regenerated.

### 2.1 Enter work area and set up environment

```bash
tmux attach -t nusyst
cd /exp/icarus/app/users/rvizarr/nuSyst-icarus
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
setup sbnanaobj v09_23_00_02 -q e26:prof
```

Then run the full UPS + custom environment setup from section 1.3 and 1.7.

### 2.2 Run AddPCAZExpWeightsToGundamInput.C

This macro:
1. Reads all selected/sideband/signal events from the GUNDAM input file
2. Scans all 766 reweighted CAF chunks to find matching events by (Evt, nu_id, E_nu)
3. Writes four new `TGraph` branches (b1–b4) to each tree in the output file
4. Unmatched events (~12%) get unity weights

```bash
root -l -b -q '/exp/icarus/app/users/rvizarr/nuSyst-icarus/AddPCAZExpWeightsToGundamInput.C(
  "/pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst/chunk_*_reweighted.caf.root",
  "/exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_gundam.root",
  "/exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_gundam_withPCA.root"
)' > /exp/icarus/data/users/rvizarr/addPCA.log 2>&1 &
echo "PID: $!"
```

Monitor progress:
```bash
tail -5 /exp/icarus/data/users/rvizarr/addPCA.log
```

Expected output when complete:
```
[info] 'events/full/selected': total=98983  matched=~87000  unmatched=~11000  dup_key=481 (unity)
[info] 'events/full/sideband': total=34420  matched=~30000  ...
[info] 'events/full/signal':   total=113768 matched=~99000  ...
[done] wrote .../icarus_numi_numu_mc_onbeam_offbeam_syst_gundam_withPCA.root
```

Runtime: ~30–60 minutes.

> **Note on matching rate:** ~88% of events are matched. The remaining ~12% get unity weights (no ZExp PCA effect). This is due to ~3,179 merged CAFs missing from Daniel's scratch area. A future improvement would use `rec.hdr.sourceName` + `Evt` matching for ~100% efficiency, once sourceName is preserved in the GUNDAM file.

### 2.3 Update GUNDAM YAML config

In your GUNDAM parameter YAML, disable the old ZExpA1–A4 dials and add the new PCA b1–b4 dials:

**Disable** (set `isEnabled: false`):
```yaml
- parameterName: "GENIEReWeight_SBN_v1_multisigma_ZExpA1CCQE"
  isEnabled: false
  ...
- parameterName: "GENIEReWeight_SBN_v1_multisigma_ZExpA2CCQE"
  isEnabled: false
  ...
- parameterName: "GENIEReWeight_SBN_v1_multisigma_ZExpA3CCQE"
  isEnabled: false
  ...
- parameterName: "GENIEReWeight_SBN_v1_multisigma_ZExpA4CCQE"
  isEnabled: false
  ...
```

**Add** the four new PCA dials:
```yaml
- parameterName: "ZExpPCAWeighter_myreweighter_b1"
  isEnabled: true
  dialSetDefinitions:
    - dialType: Spline
      minimumSplineResponse: 0
      dialLeafName: "ZExpPCAWeighter_myreweighter_b1"
      applyCondition: "[is_nu]==1"

- parameterName: "ZExpPCAWeighter_myreweighter_b2"
  isEnabled: true
  dialSetDefinitions:
    - dialType: Spline
      minimumSplineResponse: 0
      dialLeafName: "ZExpPCAWeighter_myreweighter_b2"
      applyCondition: "[is_nu]==1"

- parameterName: "ZExpPCAWeighter_myreweighter_b3"
  isEnabled: true
  dialSetDefinitions:
    - dialType: Spline
      minimumSplineResponse: 0
      dialLeafName: "ZExpPCAWeighter_myreweighter_b3"
      applyCondition: "[is_nu]==1"

- parameterName: "ZExpPCAWeighter_myreweighter_b4"
  isEnabled: true
  dialSetDefinitions:
    - dialType: Spline
      minimumSplineResponse: 0
      dialLeafName: "ZExpPCAWeighter_myreweighter_b4"
      applyCondition: "[is_nu]==1"
```

### 2.4 Update makeParameterRootFile.C and regenerate gundaminput_geniesyst.root

In `makeParameterRootFile.C`, replace `ZExpA1CCQE` through `ZExpA4CCQE` with the four PCA b-parameters at the top of `GetGENIEMultisigmaKnobNames()`:

```cpp
"ZExpPCAWeighter_myreweighter_b1",
"ZExpPCAWeighter_myreweighter_b2",
"ZExpPCAWeighter_myreweighter_b3",
"ZExpPCAWeighter_myreweighter_b4",
```

Remove the ZExp correlation matrix block — the b-parameters are uncorrelated by PCA construction, so the identity matrix (already the default) is correct.

Then regenerate:
```bash
root -l -b -q makeParameterRootFile.C
```

### 2.5 Point GUNDAM at the new file

Update your GUNDAM config to use:
```
icarus_numi_numu_mc_onbeam_offbeam_syst_gundam_withPCA.root
```
instead of the original `icarus_numi_numu_mc_onbeam_offbeam_syst_gundam.root`.