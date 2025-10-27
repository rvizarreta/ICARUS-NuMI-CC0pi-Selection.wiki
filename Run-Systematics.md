First you need to create the .toml file that will hold all the systematics you want to include (except for flux.) You can see a reference here: https://github.com/DeepLearnPhysics/spine_workshop_2025/blob/main/analysis/Nue_analysis/Nue_medulla.ipynb . Notice that in this file you must reference the selection .root file as input path, as well as the output path for the file with systematics included.

Once you finish tuning your .toml file on `systematics/toml`, you can run the systematics script by doing:

```bash
./../../build/systematics/run_systematics NuMI_nu_mu_systematics.toml
```

This ```toml``` file is set to save the data on the ```/exp/icarus/data/users/rvizarr/medulla/``` directory.

You can save the file locally by doing:

```bash
scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_gundam.root "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data"
```