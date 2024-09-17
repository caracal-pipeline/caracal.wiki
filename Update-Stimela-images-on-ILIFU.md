
_This assumes that i) you have write permissions for /software/astro/caracal/ and ii) you have a virtual environment compatible with Stimela installed._

Steps:
1. Activate your virtual environment (let's assume venv is the name of your virtual environment): _source venv/bin/activate_ .
2. Clean out the previous Stimela installation (if not the latest version already) by: ~~_stimela clean -ac_ followed by~~ _rm -rf ~/.stimela_ .
3. Update the Stimela version to the latest release version by: _pip install stimela -U_ .
4. Deactivate your virtual environment by: _deactivate_ .
5. Write and save a sbatch script in the following format:

```
#!/bin/bash

#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --job-name='stimela_pull'
#SBATCH --cpus-per-task=10
#SBATCH --mem=8GB
#SBATCH --output=runjob-%j-stdout.log
#SBATCH --error=runjob-%j-stderr.log
#SBATCH --time=5:00:00

echo "Submitting SLURM job to update Stimela images"

source /users/username/.bashrc
cd /scratch/users/username/path-to-stimela-image-folder
source /scratch/users/username/venv/bin/activate
export SINGULARITY_DISABLE_CACHE=true
stimela pull -s
deactivate

```
To avoid confusion: replace **username** by your actual username; **/scratch/users/username/path-to-stimela-image-folder** by the actual path defined by the variable `SINGULARITY_PULLFOLDER` set in your .bashrc file. The slurm job time set by **--time** is based on the last update which took 4.5 hours; please increase it according to your need or if your job goes down in flames due to running short of time.

6. Submit the sbatch script above (let's call the file **stimela_pull.sh**) to slurm by logging on to the slurm server and using the command: _sbatch stimela_pull.sh_.

Step 6 should start pulling images in the specified folder: **/scratch/users/username/path-to-stimela-image-folder** . Check for job completion using _squeue -u username_ . Setting `SINGULARITY_DISABLE_CACHE` will force Singularity to download fresh images, bypassing cached versions.

7. Transfer/copy the STIMELA_IMAGES folder to /software/astro/caracal/ and rename it to STIMELA_IMAGES_X.Y.Z , where X.Y.Z is the stimela version number.

8. Send a cookie to Kshitij, who wrote the above manual. 