Welcome to the tator_yolo_scripts wiki!

# Installation

Clone the git repo and set up the venv environment
```
git clone git@github.com:WHOIGit/tator_yolo_scripts.git
cd tator_yolo_scripts
python3 -m venv venv
cp bin/mp4dump venv/bin/
source venv/bin/activate
pip install -r requirements.txt
cp bin/mp4dump venv/bin/
```

Note: If you're setting this up on the HPC, make sure you are using the python3 module for the creation of venv, ie `module load python3/3.9.10`. Enabling modules is otherwise already handled by sbatch scripts.

Note: to use the tator api you will need to update `tator_token.txt` with an appropriate tator user-access token. See [API Token](https://tator.whoi.edu/token). On `scratch/IFCB/tator` a token for user "hpc" is already installed, as is the python venv environment.


# Scripts

## Design Paradigms

Scripts that end in `.sbatch` are designed to be used with slurm's sbatch command and can be used directly from a login-node. They furthermore accept additional positional arguments which are be described for each script in the next sections. If you intend to use python scripts directly, first use `srun` to access an appropriate node, then use `source venv/bin/activate` to activate the installed environment.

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

Finally, you may need to edit scripts to get the intended effect. For instance, the default mail-to person in these scripts is hsosik. If you are not hsosik, you should change these. These script expect uploads to go to a particular tator instance and project. HOST, PROJ_ID and MEDIA_ID may need to be changed in some files to target the appropriate endpoint. Finally, some automation like the determination cruise-id to be used as a "section" or folder on tator MAY NOT BE APPROPRIATE for all video filename formats. It is important to be aware of these details when processing jobs. It is always recommended to review a listfile before running an array of jobs. 


## Tiff Utilities
* `check_tiff_dir.sbatch` - Accepts a single parameter: a directory containing tiff frames. This script sequentially checks that all tiff frames in a directory are accounted. Any missing frames get listed in a file under the "tiffcheck_output" directory. The .txt file of missing frames bears the name of the tiff's parent directory. Missing frames and frames that have differing names (besides the frame number) halts the processing of tiff frames to video, so running this check for before running convert_tiff_dir_to_video.sbatch is important. Slurm log files for this script can be found under `slogs/tiffcheck`
* `check_tiff_dir_list.sbatch` - As above, but accepts a listfile of directories. 
* `convert_tiff_dir_to_video.sbatch` - Accepts a single parameter: a directory containing tiff frames. This script creates a .mp4 video file based on the tiff files in the input directory. Additionally, a title frame is added at the start of the video (tator is 0-indexed and the raw tiff frames are 1-indexed; an extra title frame helps with this discrepancy). The video file is created in the "tiff2video_output" directory and bears the name of the tiffs' parent directory. Slurm log files for this script can be found under `slogs/tiff2video`
* `convert_tiff_dir_list_to_videos.sbatch` - As above, but accepts a listfile of directories. The same listfile and array-values as `check_tiff_dir_list.sbatch` should be used. 

### EXAMPLE COMMANDS
`sbatch --array=3,5-11 check_tiff_dir_list.sbatch listfiles/tiff2vid_EN644_v1.txt`
`sbatch convert_tiff_dir_to_video.sbatch /vortexfs1/share/nes-lter/Stingray/data/NESLTER_EN644/NESLTER_EN644_23Aug2019_005`
`sbatch --array=3,5,7-11 convert_tiff_dir_list_to_videos.sbatch listfiles/tiff2vid_EN644_v1.txt`



## Video Uploading
* `upload_video.sbatch` - Accepts a single parameter: a video file. This script uploads a video file up to tator. The project-id and media-type are pre-set in the script to correspond with the "ISIIS" project and "Shadowgraph" media-type of the current instance of tator at time of writing. This script handles the transcoding of the video file to streaming formats of different resolutions, as well as the uploading of those transcodes to tator. You must have "tator_token.txt" set to a proper user access token. Transcode files are saved under `tator_transcode_workspace`. Slurm log files for this script can be found under `slogs/video2tator`; check the log for errors if your upload fails. On tator, videos will be added to a "section" or Folder derived from the video's filename: specifically, the characters between the first and second "_" underscore are used (this typically corresponds with a cruise id, but not always!)
* `upload_video_list.sbatch` - As above, but accepts a listfile of video filepaths.

### EXAMPLE COMMANDS
`sbatch --array=1-$(wc -l < listfiles/videos2tator_batch2.txt)%1 upload_video_list.sbatch listfiles/videos2tator_batch2.txt

## YOLO Model ROI Uploading

 * `run_yolo_model_on_video_and_upload_rois.sbatch` -  Launches the python script below using sbatch on a gpu node. Accepts all the same command line arguments, and additionally automatically includes the `--device=0` and `--token` flags. The token value from "tator_token.txt" is used. 

 * `run_yolo_model_on_video_and_upload_rois.py` - This script runs inference of a trained yoloV5 .pt model on the frames of a local video file and uploads the detected ROIs to the corresponding media on tator. This one has a lot of inputs...

### run_yolo_model_on_video_and_upload_rois.py
To interact with tator the --token flag must be set. The media has to already have been uploaded to tator and the filenames of the local video file and the media on tator must match. If a video's name IS on tator but does NOT match, the `--media-id` flag may be used to force ROI uploads to a particular media. A listfile of classlabels for the model must also be included and match the class labels already on tator; any class that is unknown to tator will be skipped. `--frame-offset -1` should used to account for tator being 0-indexed and and `--skip-title-frame` should be used avoid processing the first frame of a video. Below is an example command, and below that is the `--help` output for the script; it outlines the many available and default settings of the script.

Example: `python3 run_yolo_model_on_video_and_upload_rois.py demodata/EN_EN655_27Jul2020_005.mp4 models/OTZ_AR43_15Mar2020_003_restricted__20220916T154032_1280_yolov5x.pt --classlist models/restricted_classlist.txt --skip-title-frame --frame-offset -1 --img-size 1280 --conf-thres 0.95 --half --device=0 --token $(cat tator_token.txt)`

```
usage: run_yolo_model_on_video_and_upload_rois.py 
    [-h] [--host HOST] --token TOKEN [--project PROJECT]
    [--localization_type LOCALIZATION_TYPE]
    [--class-attribute CLASS_ATTRIBUTE] [--media_id MEDIA_ID]
    [--frame-offset FRAME_OFFSET] [--skip-title-frame] --classlist
    MODEL_CLASSLIST [--imgsz IMGSZ [IMGSZ ...]] [--conf-thres CONF_THRES]
    [--iou-thres IOU_THRES] [--max-det MAX_DET] [--device DEVICE]
    [--agnostic-nms] [--half]
    MEDIA MODEL

positional arguments:
  MEDIA                 the data/viideo you want to process
  MODEL                 the yolo model (weights) to apply to MEDIA

optional arguments:
  -h, --help            show this help message and exit

Tator Parameters:
  --host HOST           Default is "https://tator.whoi.edu"
  --token TOKEN         Tator user-access token (required)
  --project PROJECT     Default is "1" for the ISIIS project
  --localization_type LOCALIZATION_TYPE
                        Default is "1" for Shadowgraph ROI localization_type id
  --class-attribute CLASS_ATTRIBUTE
                        Default is the localization_type "Class" attribute)
  --media_id MEDIA_ID   [optional] tator media id reference
  --frame-offset FRAME_OFFSET
                        Frame number offset. Eg: -1. Default is 0
  --skip-title-frame    If invoked, the first frame of the video will be skipped

Model Parameters:
  --classlist MODEL_CLASSLIST
                        A file with the ordered list of class names, newlines deliminated
  --imgsz IMGSZ [IMGSZ ...], --img IMGSZ [IMGSZ ...], --img-size IMGSZ [IMGSZ ...]
                        inference size h,w
  --conf-thres CONF_THRES
                        confidence threshold
  --iou-thres IOU_THRES
                        NMS IoU threshold
  --max-det MAX_DET     maximum detections per image
  --device DEVICE       cuda device, i.e. 0 or 0,1,2,3 or cpu
  --agnostic-nms        class-agnostic NMS
  --half                use FP16 half-precision inference

```