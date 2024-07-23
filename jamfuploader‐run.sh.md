`jamfuploader-run.sh` is a wrapper script for uploading items to a Jamf Pro instance using the AutoPkg framework and JamfUploader processors, without having to write AutoPkg recipes. This script is itself a wrapper over the script `jamf-upload.sh` which is in the `grahampugh/jamf-upload` GitHub repo.

## Setup

AutoPkg needs to be installed. To do this as simply as possible, I would recommend following the instructions in the [README](https://github.com/grahampugh/AutoPkgSetup) file of the [AutoPkgSetup](https://github.com/grahampugh/AutoPkgSetup) repo to get the `autopkg-setup.sh` file downloaded. 

This command should configure things appropriately for use with `jamfuploader-run.sh` - it will install the Xcode Command Line Tools if not installed (to give you the `git` command), install AutoPkg, and add the `grahampugh/jamf-upload` repo:

```
./autopkg-setup.sh --jamf-uploader-repo
```

You can optionally configure JamfUploader to work with AutoPkg recipes during the installation. For details on how, run `./autopkg-setup.sh --help`. But this is not necessary for use with `jamfuploader-run.sh`.

## Usage

This script basically injects the Jamf Pro URL and credentials into a `jamf-upload.sh` run. Therefore, it currently requires adding parameters to the command line, but can still be used semi-interactively to select which instance(s) to act on. As such, the parameters depend on what you are uploading. You can see all options by running `jamfuploader-run.sh --help`. This will output both the help sheet of `jamf-upload.sh` and the options for `jamfuploader-run.sh` itself. 

### Upload a package

The most typical use case is to upload a package. To do this, the most basic option is to run a command like as follows:

```bash
./jamfuploader-run.sh pkg --pkg /path/to/package.pkg
```

To add a category to the package as you upload it, you can add `--category NameOfCategory`. Note that the category must exist.

If your instance has more than one distribution point and you want to specify which one the package should be uploaded to, you can filter the distribution point using `--dp FILTERNAME`. For example, if you want to restrict to a DP that has `company.com` in the server FQDN, add `--dp server.com`.

Putting all that together, you would run:

```bash
./jamfuploader-run.sh pkg --pkg /path/to/package.pkg --category NameOfCategory --dp company.com --replace
```

If you want to replace an existing package, add the `--replace` option. 

### Uploading package metadata but not an actual package

If your organisation has local file share distribution points, you may have a separate mechanism for putting the package in the DP, but still need to add the package metadata so that it shows in Jamf. To do this you can use the `pkgdata` option. No package path is required, instead you provide the package name. If you provide the path to a package, the package name will be extracted and used. Example:

```bash
./jamfuploader-run.sh pkgdata --pkg package.pkg --category NameOfCategory --replace
```
