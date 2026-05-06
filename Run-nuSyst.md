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

Now verify chunks list (previously created). Expected: 766 chunks covering the full 2025A NuMI FHC dataset (76,588 CAF files, 100 per chunk).
```bash
ls /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst_chunks/ | wc -l
```

Test a single file. Expected: output ends with [WeightUpdater::Save] Done. CCQE events (genie_mode=0) should show non-unity weights at indices 128–131 for b1–b4.
```bash
head -1 /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst_chunks/chunk_0000.txt > /exp/icarus/data/users/rvizarr/test_one_caf.txt

UpdateReweight \
  -c $MYWD/zexpansion_weighter.ParameterHeader.fcl \
  -i /exp/icarus/data/users/rvizarr/test_one_caf.txt \
  -o /exp/icarus/data/users/rvizarr/test_zexp_reweighted.root
```

Submit bash jobs. Expected: 766 jobs submitted. Output lands at `/pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst/chunk_NNNN_reweighted.caf.root`

```bash
htgettoken -a htvaultprod.fnal.gov -i icarus
bash /exp/icarus/app/users/rvizarr/nuSyst-icarus/batch/launch_pca.sh 766
```




# ZExp PCA Reweighting Setup

## Prerequisites (one-time setup)

### 1. Create work directory

```bash
mkdir -p /exp/icarus/app/users/rvizarr/nuSyst-icarus
cd /exp/icarus/app/users/rvizarr/nuSyst-icarus
```

### 2. Enter SL7 container and set up environment

```bash
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
setup genie_xsec v3_04_00   -q AR2320i00000:e1000:k250
setup genie     v3_04_00i   -q e26:prof
setup sbnanaobj v09_23_00_02 -q e26:prof
setup icaruscode v09_89_01_02p02 -q e26:prof
setup cmake v3_21_4
```

### 3. Clone and build nusystematics

```bash
cd /exp/icarus/app/users/rvizarr/nuSyst-icarus
git clone --branch develop https://github.com/NuSystematics/nusystematics.git nusystematics-src
mkdir -p nusystematics-build
cd nusystematics-build
cmake ../nusystematics-src
make install -j8
cd ..
```

### 4. Clone and build sbnnusyst

```bash
git clone https://github.com/jedori0228/sbnnusyst.git sbnnusyst-src
mkdir -p sbnnusyst-build
cd sbnnusyst-build
export CMAKE_PREFIX_PATH=/exp/icarus/app/users/rvizarr/nuSyst-icarus/nusystematics-build/Linux:$CMAKE_PREFIX_PATH
cmake -Dnusystematics_DIR=/exp/icarus/app/users/rvizarr/nuSyst-icarus/nusystematics-build/Linux/lib/cmake/nusystematics ../sbnnusyst-src
make install -j8
cd ..
```

### 5. Create the ParameterHeader fcl

Create `zexpansion_weighter.ParameterHeader.fcl` in the work directory.
This file configures the four PCA components of the z-expansion axial form factor (b1-b4),
each varied at sigma = -3, -2, -1, 0, +1, +2, +3.
Reference: `/exp/icarus/app/users/dihans/sbnnusyst_v09_89_01_02p02/work/zexpansion_weighter.ParameterHeader.fcl`

### 6. Generate input chunk lists

> **Run outside the SL7 container.**

Queries SAM for the full 2025A NuMI FHC CAF dataset (76,588 files), splits into 100-file chunks,
and stages the chunk lists to pnfs. Only needs to be run once.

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

### 7. Package builds into tarball and stage to pnfs

Grid workers cannot access `/exp` directly, so the builds are packaged into a tarball
that each worker fetches at runtime.

```bash
cd /exp/icarus/app/users/rvizarr/nuSyst-icarus

tar czf nuSyst-icarus-builds.tar.gz \
    nusystematics-build/Linux \
    sbnnusyst-build/Linux \
    zexpansion_weighter.ParameterHeader.fcl

ifdh rm /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst_chunks/nuSyst-icarus-builds.tar.gz

ifdh cp nuSyst-icarus-builds.tar.gz \
    /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_CV_ext_wPCAsyst_chunks/nuSyst-icarus-builds.tar.gz
```

> **Note:** The `ifdh rm` step is only needed if the tarball already exists on pnfs.
> It is safe to run regardless — it will fail silently if the file does not exist.
