`jamfuploader-run.sh` is a wrapper script for uploading items to a Jamf Pro instance using the AutoPkg framework and JamfUploader processors, without having to write AutoPkg recipes. This script is itself a wrapper over the script `jamf-upload.sh` which is in the `grahampugh/jamf-upload` GitHub repo.

# Setup

AutoPkg needs to be installed. To do this as simply as possible, I would recommend following the instructions in the [README](https://github.com/grahampugh/AutoPkgSetup) file of the [AutoPkgSetup](https://github.com/grahampugh/AutoPkgSetup) repo to get the `autopkg-setup.sh` file downloaded. 

This command should configure things appropriately for use with `jamfuploader-run.sh` - it will install the Xcode Command Line Tools if not installed (to give you the `git` command), install AutoPkg, and add the `grahampugh/jamf-upload` repo:

```
./autopkg-setup.sh --jamf-uploader-repo
```

You can optionally configure JamfUploader to work with AutoPkg recipes during the installation. For details on how, run `./autopkg-setup.sh --help`. But this is not necessary for use with `jamfuploader-run.sh`.
