# Introduction

Jamf API Tool helps with a variety of Jamf Pro requests. It can identify unused items and delete them, including packages, policies, scripts, extension attributes, computer groups, mobile device groups, and advanced searches. It can also identify non-compliant computers.

# Setup

A Python 3 distribution needs to be installed. To do this as simply as possible, I would recommend following the instructions in the [README](https://github.com/grahampugh/AutoPkgSetup) file of the [AutoPkgSetup](https://github.com/grahampugh/AutoPkgSetup) repo to get the `autopkg-setup.sh` file downloaded. This will install AutoPkg, which includes a compatible python distribution.

Alternatively, as a bare minimum, install the latest version of AutoPkg using the installer package available on the [AutoPkg Releases](https://github.com/autopkg/autopkg/releases) page.

The [grahampugh/jamf-api-tool](https://github.com/grahampugh/jamf-api-tool) repo is also required. This should be installed in the same parent directory as the `multitenant-jamf-tools`. To do this, in the parent directory, run the following command:

```bash
git clone https://github.com/grahampugh/jamf-api-tool.git
```

Or, download the zip from [grahampugh/jamf-api-tool](https://github.com/grahampugh/jamf-api-tool/archive/refs/heads/main.zip) and unzip it into the parent folder.

# Usage

This script provides Jamf Pro API credentials to an underlying script (`jamf-api-tool.py`). The actions that wish to be performed may be supplied at the command line using parameters, or interactively. Instance selection is also possible using parameters or interactively.

The parameters depend on what action you are performing. You can see all options by running `jamf-api-tool.sh --help`. This will output both the help sheet of `jamf-api-tool.py` and the options for `jamf-api-tool.sh` itself.

# Selecting Instances

Instances can be chosen interactively when running the script. However, you may also specify the instances using command line parameters if desired.

## Interactive selection

To interactively select the instance list and instances, run the tool without any instance parameters. You will be first asked to select one or more instance lists, and then asked to select the instances you wish to act upon:

```bash
./jamf-api-tool.sh
```

## Pre-select an instance list

You can pre-select an instance list so that you aren't asked to select one. To do this, add the `-il` or `--instance-list` option, and the name of the instance list, omitting the `.txt` suffix. Remember that the instance list must be in the `instance-list` folder within the `multitenant-jamf-tools` folder unless an alternative location is specified in the AutoPkg preferences. 

If you pre-select an instance list but not an instance, you will be asked to select an instance list via interactive menu.

Example:

```bash
./jamf-api-tool.sh --instance-list prod
```

## Pre-select an instance

You can pre-select one instance so that you aren't asked to select one. This can be done in conjunction with a pre-selected instance list, so that you can run the command non-interactively. If the instance is not in the instance list, you will be asked to select a valid instance from the list.

Example:

```bash
./jamf-api-tool.sh --instance-list prod
```

You may also supply a URL without the script verifying that it is in a supplied instance list using the `--nointeraction` flag. Remember that the credentials for the instance need to be stored in the Keychain for it to work.

Example:

```bash
./jamf-api-tool-run.sh --instance https://myinstance.jamfcloud.com --nointeraction
```

## Pre-select ALL instances

To run the command on all instances in a specified instance list, use the `--all-instances` option (NOT `--all`, as this is a reserved parameter in the underlying script).

```bash
./jamf-api-tool.sh --instance-list prod --all-instances
```

# Interactive use

If running without any action parameters, you will be presented with the following menu:

```txt
Please choose the object type to be processed:
1) Computers
2) Packages
3) Policies
4) Scripts
5) Extension Attributes
6) Groups (Mac)
7) Groups (iOS)
8) Configuration Profiles (Mac)
9) Configuration Profiles (iOS)
10) Advanced Searches (Mac)
11) Advanced Searches (iOS)
(1-11):
```

The possible actions depend on which option you enter.

## Computers

Selecting Computers, you are presented with the following options:

```txt
Please choose the action to be performed on Computers:
1) List all computers
2) List all computers with compliance details
3) Search computers by name
```

### List all computers

This option provides a list of all computers, showing which have checked in within 10 days, and which are considered "stale" as they have not checked in. The OS version is shown. Example:

```txt
Running jamf-api-tool.py --computers --all --os 13 on https://nfrgrahampugh.jamfcloud.com...

** Jamf API Tool for Jamf Pro.

Session token received
3 computers found on https://example.jamfcloud.com
...loading info for computer 2
...loading info for computer 4
...loading info for computer 5

Loading complete...

Summary:
1 compliant and recent:
20 15.6.0	name : David’s MacBook Pro
		DEP  : True
		seen : 6 days ago
10 stale - OS version not considered:
2 14.3.0	name : Fred's Mac mini
		DEP  : False
		seen : 42 days ago
4 14.5.0	name : Test-Mac
		DEP  : False
		seen : 44 days ago
```

### List all computers with compliance information

This option also shows a list of all computers. You are asked to enter a macOS version, and any computers running an older version than entered are shown as non-compliant. Computers that have not checked in within 10 days are considered "stale" and are therefore not considered. In this example, macOS 15 is considered compliant:

```txt
Summary:
1 compliant and recent:
20 15.6.0	name : David’s MacBook Pro
		DEP  : True
		seen : 6 days ago
1 non-compliant:
2 14.3.0	name : Fred's Mac mini
		DEP  : False
		seen : 2 days ago
1 stale - OS version not considered:
4 14.5.0	name : Test-Mac
		DEP  : False
		seen : 44 days ago
```

### Search computers by name

This option provides the same list details as above, but filters on the string entered.

## Packages

Selecting Packages, you are presented with the following options:

```txt
Please choose the action to be performed on Packages:
1) List all packages
2) List all packages with additional details
3) List unused packages
4) List and delete unused packages
5) Search packages by name
6) Search and delete packages by name
7) Delete packages from a CSV
```

The above options are largely self-explanatory.

If a fileshare distribution point is found in the instance, the script will attempt to find the credentials in your Keychain. These must have been added as per the instructions in [Installation-and-Setup](https://github.com/grahampugh/multitenant-jamf-tools/wiki/1.-Installation-and-Setup#setting-credentials-for-an-smb-server).

### Delete packages from a CSV 

All options create a CSV. You may edit the CV by deleting rows for packages you wish to keep, and then use option 10 to delete the packages still in the CSV. 


## Policies

Selecting Policies, you are presented with the following options:

```txt
Please choose the action to be performed on Policies:
1) List all policies
2) List disabled policies
3) List and delete disabled policies
4) List unused policies
5) List and delete unused policies
6) List policies in a defined category
7) List and delete policies in a defined category
8) Search policies by name
9) Search and delete policies by name
10) Delete policies from a CSV
```

The above options are largely self-explanatory.

### Delete policies from a CSV 

All options create a CSV. You may edit the CV by deleting rows for policies you wish to keep, and then use option 10 to delete the policies still in the CSV. 

## Other objects

The other objects (scripts, extension attributes, computer groups, mobile device groups, and advanced searches) provide a common set of options:

```txt
Please choose the action to be performed on objects:
1) List all objects
2) List all objects with additional details
3) List unused objects
4) List and delete unused objects
```

If selecting option 2, a CSV of the results is exported.