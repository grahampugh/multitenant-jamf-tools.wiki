The name `jocads.sh` is short for "Jamf (API) Object Copier And Deleter Script". As the name indicates, it can either be used to copy items from one instance to another, or to delete items from instances. Unlike other tools like `Jamf-Migrator` and `JamfSync`, the copy and delete actions can be carried out on multiple Jamf Pro instances in a single pass.

# Setup

There are no external dependencies for `jocads.sh` above those described in the common setup instructions. However, if deleting package items from an instance that has a file share distribution point, where you want to remove the actual package as well as the metadata, you will need to run `set-fileshare-distribution-point.sh` to facilitate the mounting of the DP and removal of the package. This action also requires admin rights, as it uses the `mount` command.

# Important Note about copying packages

`jocads.sh` does not (currently) copy packages from one instance to another - it will only copy the metadata.

# Usage

`jocads.sh` is an interactive script, although many actions and settings can be supplied via command line arguments. For details on usage, use the `--help` sheet.