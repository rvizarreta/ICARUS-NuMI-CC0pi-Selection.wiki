Before running `run_systematics`, ensure you have a valid bearer token and the correct environment variables set:

```bash
export BEARER_TOKEN_FILE=/run/user/23940/bt_u23940
htgettoken -a htvaultprod.fnal.gov -i icarus
```

Or follow Akshay's:

```bash
export BEARER_TOKEN_FILE="/run/user/$(id -u)/bt_u$(id -u)"

while true; do
    if htgettoken -a htvaultprod.fnal.gov -i icarus --minsecs=1800 -o "$BEARER_TOKEN_FILE"; then
        echo "Token refreshed at $(date). Checking again in 10 minutes."
        sleep 600
    else
        echo "Token renewal failed at $(date). Retrying in 60 seconds."
        sleep 60
    fi
done
```

The input weights in the TOML must point to a `.txt` file listing explicit XRootD URIs instead of a `/pnfs` glob. To generate it:

For Dan sample:
```bash
for f in /pnfs/icarus/persistent/users/dcarber/spine/<sample>/combined_files/*.flat.root; do
    echo "xroot://fndcadoor.fnal.gov:1094/pnfs/fnal.gov/usr/icarus/persistent/users/dcarber/spine/<sample>/combined_files/$(basename $f)"
done > /exp/icarus/data/users/rvizarr/medulla/NuMI_CV_ext_weights.txt
```
For Kiyoung sample:
```bash
for f in /pnfs/icarus/persistent/users/rvizarr/spine/nuSyst_ZEXPPCA_combined/*.flat.root; do
    echo "xroot://fndcadoor.fnal.gov:1094/pnfs/fnal.gov/usr/icarus/persistent/users/rvizarr/spine/nuSyst_ZEXPPCA_combined/$(basename $f)"
done > /exp/icarus/data/users/rvizarr/medulla/NuMI_CV_ext_weights.txt
```
Then set `weights = '/path/to/weights.txt'` in the TOML.

Since the bearer token expires every ~3 hours and the job runs for ~24 hours, run the following in a separate tmux pane before launching the job:

```bash
while true; do
    htgettoken -a htvaultprod.fnal.gov -i icarus
    echo "Renewed at $(date), sleeping 2 hours"
    sleep 7200
done
```

Detach from tmux (`Ctrl+b d`) and the token will renew automatically for the duration of the run.

Now, to run the systematics first you need to create the .toml file that will hold all the systematics you want to include (except for flux.) You can see a reference here: https://github.com/DeepLearnPhysics/spine_workshop_2025/blob/main/analysis/Nue_analysis/Nue_medulla.ipynb . Notice that in this file you must reference the selection .root file as input path, as well as the output path for the file with systematics included.

Once you finish tuning your .toml file on `systematics/toml`, you can run the systematics script by doing:

```bash
./../../build/systematics/run_systematics NuMI_nu_mu_systematics.toml
```

This ```toml``` file is set to save the data on the ```/exp/icarus/data/users/rvizarr/medulla/``` directory.

You can save the file locally by doing:

```bash
D="/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data"
scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/1muNp0pi_Nge1_uncontained_systematics.root "$D/"
```

This will add the interaction + detector systematics trees to the full sample (not onbeam data.) 

Now, to include the flux systematics you need to do an extra step. Locally, you need to create the python file specified here: https://github.com/DeepLearnPhysics/spine_workshop_2025/blob/main/analysis/Nue_analysis/add_numi_flux_sys.py

Making also the following changes:
```bash
change the file name
file_name = '/Users/danielcarber/Documents/ICARUS/icarus_numi_nue_mc_onbeam_offbeam_syst.root'

Then you will need the flux file and point to where its at
file_flux = uproot.open('/Users/danielcarber/Documents/ICARUS/2025-04-08_out_450.37_7991.98_79512.66.root')

The flux file can be found here on the gpvms
/pnfs/icarus/persistent/users/faabdalr/2025-04-08_out_450.37_7991.98_79512.66.root
```

Then just run the python script, you will probably need to install some dependencies first as we are doing it locally.

```bash
source myenv/bin/activate
source /opt/homebrew/bin/thisroot.sh
python add_numi_flux_sys_selected.py
python add_numi_flux_sys_sideband.py
python add_numi_flux_sys_signal.py
```

That's all! Now you should be able to see a new tree with the flux tree included.

<img width="916" height="674" alt="image" src="https://github.com/user-attachments/assets/dc32a866-72f6-460a-8624-f44611e7094f" />

Now we need to send this .root file back to the GPVM.

```bash
scp -o ServerAliveInterval=30 -o ServerAliveCountMax=10 "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data/icarus_numi_numu_mc_onbeam_offbeam_syst_ppfx.root" rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/
```

### Prepare systematics file to GUNDAM

GUNDAM requires a special format that will make us do the following changes to our systematics output file:
- Convert the systematics weights to TGraphs.
- Merge the systematics to the main tree.
- Convert flag branches to integers.
 
To do this, first create a file in `systematics/src` and name it `to_gundam.cc`. You can see the file on the repository.
Then, go to `systematics/toml` and create the `NuMI_numu_gundam.toml` configuration file, you can also see this file on the repo.

Finally, rebuild and then run the to_gundam step by:

```bash
./../../build/systematics/to_gundam NuMI_numu_gundam.toml /exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_ppfx.root
```
This will create the file `/exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_gundam.root`. You can save it by:

```bash
DEST="/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data/"

scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_gundam.root "$DEST"
```

And with PCA when ready:
```bash
scp rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_gundam_withPCA.root "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_Selection/data/"
```

