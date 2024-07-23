`jamfuploader-run.sh` is a wrapper script for uploading items to a Jamf Pro instance using the AutoPkg framework and JamfUploader processors, without having to write AutoPkg recipes. This script is itself a wrapper over the script `jamf-upload.sh` which is in the `grahampugh/jamf-upload` GitHub repo.

# Setup

AutoPkg needs to be installed. To do this as simply as possible, I would recommend following the instructions in the [README](https://github.com/grahampugh/AutoPkgSetup) file of the [AutoPkgSetup](https://github.com/grahampugh/AutoPkgSetup) repo. 