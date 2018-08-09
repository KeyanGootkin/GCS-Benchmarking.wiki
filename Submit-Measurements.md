# Submit Measurements

#### Copying to Your Data Directory

Before anyone can pull your data to somewhere useful, you must copy it to your personal data directory in your home directory which you made [here](https://github.com/KeyanGootkin/GCS-Benchmarking/wiki/Make-Directories#your-data-directory). For the purposes of eUCLID, we are only interested in the .rt file associated with the CME you measured. To copy this file to the data directory enter the following command while in uhurub

```bash
cp ~/[insert name of .rt file] ~/[your personal letter]data
```

#### Aliases

You cannot copy files from uhurub to our local computer without going through kona.  Therefore, we created aliases to easily bring files from uhurub to kona then from kona to your local computer.

On kona you should create a folder called data and within that folder you should have each of the personal data folders. There are also aliases that only secure copy one person’s folder (ex. scpadata, scpcdata, scpjdata, etc.) instead of everyone’s folder (sdall) to make the process faster.

Then you have to use the local alias, scpdata, to bring the data folder on kona to our local git repository.

###### Kona Aliases

```bash
# You can set up aliases for individual people's data directories with this alias
alias scp[their letter]data='scp -r [your username]@uhurub.ccmc.gsfc.nasa.gov:/home/[their username]/gcs_outputs/[their letter]data [your username]@kona.ccmc.gsfc.nasa.gov:/home/[your username]/data'

#You can also combine these together into one alias that will pull everyone's data
#Here is an example of Rachel's sdall alias
alias sdall='scp -r rbroemme@uhurub.ccmc.gsfc.nasa.gov:/home/rbroemme/gcs_outputs/rdata rbroemme@kona.ccmc.gsfc.nasa.gov:/home/rbroemme/data/; scp -r rbroemme@uhurub.ccmc.gsfc.nasa.gov:/home/kgootkin/gcs_outputs/kdata rbroemme@kona.ccmc.gsfc.nasa.gov:/home/rbroemme/data/; scp -r rbroemme@uhurub.ccmc.gsfc.nasa.gov:/home/mcrawfo2/gcs_outputs/cdata rbroemme@kona.ccmc.gsfc.nasa.gov:/home/rbroemme/data/; scp -r rbroemme@uhurub.ccmc.gsfc.nasa.gov:/home/askippe1/gcs_outputs/adata rbroemme@kona.ccmc.gsfc.nasa.gov:/home/rbroemme/data; scp -r rbroemme@uhurub.ccmc.gsfc.nasa.gov:/home/jyim1/gcs_outputs/jdata rbroemme@kona.ccmc.gsfc.nasa.gov:/home/rbroemme/data'
```

###### Local Aliases

Create these aliases on your normal laptop (may be difficult for Windows users so you may have to type in the actual command)

```bash
alias scpdata='scp -r [your username]@kona.ccmc.gsfc.nasa.gov:/home/[your username]/data [where you want to store your data]'