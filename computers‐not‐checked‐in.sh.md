# Introduction

The Computers Not Checked In script counts the number of computers who have not checked in by a specified number of days, and outputs a list which is also exported to a text file.

# Usage

This script relies on the appropriate Smart Group existing in the instances that are to be queried. This can be quickly achieved using the following [JamfUploader-Run](https://github.com/grahampugh/multitenant-jamf-tools/wiki/jamfuploader%E2%80%90run.sh) command, which will create the group for the number of days specified with the `DAYS_AGO` key at the end of the line (in this example, 7 days):

```bash
./jamfuploader-run.sh computergroup --template templates/SmartGroup-LastCheckIn.xml --name "Computer Not Checked in for %DAYS_AGO% Days" --key DAYS_AGO=7
```

Once the group has been created on all desired instances, run the Computers Not Checked In script for the appropriate number of days as follows:

```bash
./computers-not-checked-in.sh 7
```

# Selecting Instances

Instances can be chosen interactively when running the script. However, you may also specify the instances using command line parameters if desired.

## Interactive selection

To interactively select the instance list and instances, run the tool without any instance parameters. You will be first asked to select one or more instance lists, and then asked to select the instances you wish to act upon:

```bash
./computers-not-checked-in.sh <DAYS_AGO>
```

## Pre-select an instance list

You can pre-select an instance list so that you aren't asked to select one. To do this, add the `-il` or `--instance-list` option, and the name of the instance list, omitting the `.txt` suffix. Remember that the instance list must be in the `instance-list` folder within the `multitenant-jamf-tools` folder unless an alternative location is specified in the AutoPkg preferences. 

If you pre-select an instance list but not an instance, you will be asked to select an instance list via interactive menu.

Example:

```bash
./computers-not-checked-in.sh --instance-list prod <DAYS_AGO>
```

## Pre-select an instance

You can pre-select one instance so that you aren't asked to select one. This can be done in conjunction with a pre-selected instance list, so that you can run the command non-interactively. If the instance is not in the instance list, you will be asked to select a valid instance from the list.

Example:

```bash
./computers-not-checked-in.sh --instance-list prod --instance https://myinstance.jamfcloud.com <DAYS_AGO>
```

You may also supply a URL without the script verifying that it is in a supplied instance list using the `--nointeraction` flag. Remember that the credentials for the instance need to be stored in the Keychain for it to work.

Example:

```bash
./computers-not-checked-in.sh --instance https://myinstance.jamfcloud.com --nointeraction <DAYS_AGO>
```

## Pre-select ALL instances

To run the command on all instances in a specified instance list, use the `--all` option.

```bash
./computers-not-checked-in.sh --instance-list prod --all <DAYS_AGO>
```


