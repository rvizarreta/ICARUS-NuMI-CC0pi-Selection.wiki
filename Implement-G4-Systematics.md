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

Always check the merged file's POT before copying it locally — a wrong file path, incomplete merge, or stale local file can silently give you the wrong POT. Expected output: `Total sum= 2.15909e+20` 

```bash
root -l -b -q '/exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained.root' -e '_file0->cd("events/nominal"); POT->Print();'
```

## Step 2 — Run Systematics
First generate txt file if not generated yet.

```bash
for f in /pnfs/icarus/persistent/users/rvizarr/spine/G4Reweight_NuMI_CV_combined/*.flat.root; do
    echo "xroot://fndcadoor.fnal.gov:1094/pnfs/fnal.gov/usr/icarus/persistent/users/rvizarr/spine/G4Reweight_NuMI_CV_combined/$(basename $f)"
done > /exp/icarus/data/users/rvizarr/medulla/NuMI_nuCos_CV_weights.txt
```

Run medulla systematics
```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/systematics/toml
./../../build/systematics/run_systematics NuMI_nu_mu_G4.toml
```

And download it:
```bash
scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_systematics_G4.root "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data"
```

Add the PPFX reweight and flux systematics, then back to GPVM:
```bash
scp -o ServerAliveInterval=30 -o ServerAliveCountMax=10 "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data/icarus_numi_numu_mc_onbeam_offbeam_syst_ppfx_G4.root" rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/
```

Finally generate GUNDAM file
```bash
cd /exp/icarus/app/users/rvizarr/ICARUS-NuMI-CC0pi-Selection/systematics/toml
./../../build/systematics/to_gundam NuMI_numu_gundam_G4.toml /exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_ppfx_G4.root
```

In case you need to download the GUNDAM file:
```bash
scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla//exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_systematics_G4.root "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data"
```