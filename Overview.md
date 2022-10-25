Welcome to the tator_yolo_scripts wiki!

# Installation

Clone the git repo and set up the venv environment
```
git clone git@github.com:WHOIGit/tator_yolo_scripts.git
cd tator_yolo_scripts
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Note: If you're setting this up on the HPC, make sure you are using the python3 module for the creation of venv, ie `module load python3/3.9.10`


# Scripts

## Design Paradigms

Scripts that end in `.sbatch` are designed to be used with slurm's sbatch command. They furthermore accept additional positional arguments which will be described for each script.

Some sbatch scripts have a sister-script that runs an array of jobs. These scripts typically have the word "list" in their filename and  accept as input a newline-deliminated text file of entries. Each entry in the list text file must follow the correct formatting as for the single-usecase script. Typically these are full-paths to video files or tiff directories. 

When using sbatch arrays, the user will need to manually set the sbatch `--array` variable. The script uses the array task-id to reference corresponding line-number/entry in the list file. The values can be entered in the sbatch file itself, or specified at runtime  (directly after the sbatch command, but before the sbatch script file).

Here are some array examples. 
 * `--array=1-10` will launch 10 tasks, one for each of the first 10 entries of the list file. 
 * `--array=3,6,9` will launch 3 tasks using as input the entries from lines three six and nine from the list file. This is useful for reprocessing certain entries from a given list
 * `--array=1-999` There is a 1000 queued-job limit per user, so very large lists will need multiple subsequent submissions. 
 * `--array=1000-1999` Array values higher that 1000 are possible though. 
 * `--array=11,22,50-60%1` Comma'd and range value can be mixed. Also NOTE the `%1` at the end, this notation limits the number of concurrent jobs. "%1" ensures that only one job is run at a time. This can be important for uploading media so as not to overwhelm the server with simultaneous requests. 

Creating a list file is most easily achieved using the `find` command. 
To create a list of video files for instance would look something like this: `find /full/path/to/video/directory` -type f -name "*.mp4" | sort > video_list.txt`
A list of tiff directories would look something like this: `find /full/path/to/tiff_dir/parent/directory -type d -name "*DEPLOYMENT-ID*"` | sort > tiffdir_list.txt`

We will use `video_list.txt` and `tiffdir_list.txt` in the following examples where relevant. 



## Tiff Utilities
``


## Video Uploading

## YOLO Model ROI Uploading


