# CAF Merging & Flattening Pipeline

## Setup (run once per session)

```bash
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
exp=sbn
export SAM_EXPERIMENT=$exp
export SAM_GROUP=$exp
export SAM_STATION=$exp
export SAM_WEB_HOST=sam$exp.fnal.gov
export IFDH_BASE_URI=http://sam/$exp.fnal.gov:8480/sam/$exp/api/
setup sam_web_client
setup sbnana v10_01_02_01 -q e26:prof
setup cmake v3_27_4
```

## Per-dial commands

Set the dial name once, then run all steps without modification:

```bash
DIAL=CV_sample   # change this each time
```

Available dials: `CV_sample`, `Cathode_Bend`, `GainHigh`, `GainLow`, `High_Coh`, `High_Int`, `High_Lifetime`, `Low_Coh`, `Low_Int`, `Low_Lifetime`, `Null_Sample`, `RecombModel_sample`, `Scint_var`, `Wire_Gap`

### 1. Generate larcv file list
```bash
ls /pnfs/icarus/scratch/users/dcarber/spine/NuMI_Nue_det_sys/$DIAL/*.h5 | \
awk -F'/' '{print $NF}' | \
sed 's/_spine_icarus.*\.h5$/.root/' > \
/exp/icarus/app/users/rvizarr/cafMerger/$DIAL/larcv_file_list.txt
```

### 2. Generate matched list
```bash
/exp/icarus/app/users/rvizarr/cafMerger/make_input_list_fast_parallel.sh \
    /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/larcv_file_list.txt \
    /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/matched_list.txt
```

### 3. Check dCache staging
```bash
while IFS='|' read -r hdf5 caf larcv; do
    cat /pnfs/icarus/scratch/users/dcarber/spine/NuMI_Nue_det_sys/$DIAL/${hdf5} > /dev/null 2>&1 \
        && echo "OK: ${hdf5}" || echo "TAPE: ${hdf5}"
done < /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/matched_list.txt \
    | tee /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/staging_status.txt

grep "^OK" /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/staging_status.txt | wc -l
grep "^TAPE" /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/staging_status.txt | wc -l
```

> ⚠️ TODO: add staging command once confirmed with dcarber. For now, only run the merge on staged files (step 3b).

### 3b. Extract staged files only
```bash
grep "^OK" /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/staging_status.txt | \
awk '{print $2}' | \
while read hdf5; do
    grep "^${hdf5}" /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/matched_list.txt
done > /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/matched_list_staged.txt
```

### 4. Run merge
```bash
/exp/icarus/app/users/rvizarr/cafMerger/run_merge_mc_fast.sh \
    /exp/icarus/app/users/rvizarr/cafMerger/$DIAL/matched_list_staged.txt \
    /pnfs/icarus/scratch/users/dcarber/spine/NuMI_Nue_det_sys/$DIAL/ \
    /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_Nue_det_sys_flat_cafs/$DIAL/mergedFiles
```

### 5. Flatten
```bash
ls /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_Nue_det_sys_flat_cafs/$DIAL/mergedFiles/*_caf.root | \
awk '{print $NF}' > \
/exp/icarus/app/users/rvizarr/cafFlatter/NuMI_Nue_det_sys/$DIAL/file_list_merged_cafs_paths.txt

cd /pnfs/icarus/persistent/users/rvizarr/spine/NuMI_Nue_det_sys_flat_cafs/$DIAL

/pnfs/icarus/persistent/users/dcarber/spine/NuMI_CV_ext/v09_89_01_02p02_2/run_flatten_cafs_fast.sh \
    /exp/icarus/app/users/rvizarr/cafFlatter/NuMI_Nue_det_sys/$DIAL/file_list_merged_cafs_paths.txt
```