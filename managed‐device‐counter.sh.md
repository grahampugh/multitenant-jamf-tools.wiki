# Introduction

Managed Device Counter reports back a count of all managed and unmanaged computers and mobile devices in selected instances. The results are displayed in the Terminal, and exported as a TXT file and a CSV file.

# Usage

Managed Device Counter does not have any external dependencies.

# Selecting Instances

Instances can be chosen interactively when running the script. However, you may also specify the instances using command line parameters if desired.

## Interactive selection

To interactively select the instance list and instances, run the tool without any instance parameters. You will be first asked to select one or more instance lists, and then asked to select the instances you wish to act upon:

```bash
./managed-device-counter.sh
```

## Pre-select an instance list

You can pre-select an instance list so that you aren't asked to select one. To do this, add the `-il` or `--instance-list` option, and the name of the instance list, omitting the `.txt` suffix. Remember that the instance list must be in the `instance-list` folder within the `multitenant-jamf-tools` folder unless an alternative location is specified in the AutoPkg preferences. 

If you pre-select an instance list but not an instance, you will be asked to select an instance list via interactive menu.

Example:

```bash
./managed‐device‐counter.sh --instance-list prod
```

## Pre-select an instance

You can pre-select one instance so that you aren't asked to select one. This can be done in conjunction with a pre-selected instance list, so that you can run the command non-interactively. If the instance is not in the instance list, you will be asked to select a valid instance from the list.

Example:

```bash
./managed-device-counter.sh --instance-list prod --instance https://myinstance.jamfcloud.com
```

You may also supply a URL without the script verifying that it is in a supplied instance list using the `--nointeraction` flag. Remember that the credentials for the instance need to be stored in the Keychain for it to work.

Example:

```bash
./managed-device-counter.sh --instance https://myinstance.jamfcloud.com --nointeraction
```

## Pre-select ALL instances

To run the command on all instances in a specified instance list, use the `--all` option.

```bash
./managed-device-counter.sh --instance-list prod --all
```

## Options

By default, the output will look something like this:

```
-------------------------------------------------------------------------------------
Jamf Pro Device Count                                   Wed Sep  3 16:38:48 CEST 2025
-------------------------------------------------------------------------------------
                                                   Computers           Devices
Context                                        Managed  Unmanaged  Managed  Unmanaged
-------------------------------------------------------------------------------------
https://myinstance.jamfcloud.com                  30          0       37          0
https://fredsinstance.jamfcloud.com                4          1        1          0
https://kylesinstance.jamfcloud.com                5          0        0          0
-------------------------------------------------------------------------------------
Total: Contexts: 3                                39          1       38          0
-------------------------------------------------------------------------------------


These results are saved to:
   Text format: /tmp/managed-device-counter.txt
   CSV format:  /tmp/managed-device-counter.csv
```

To do an anonymous total count which doesn't report the instance names, add the `-a` or `--anonymous` option.

```
-------------------------------------------------------------------------------------
                                                   Computers           Devices
Context                                        Managed  Unmanaged  Managed  Unmanaged
-------------------------------------------------------------------------------------
1                                                 30          0       37          0
2                                                  4          1        1          0
3                                                  5          0        0          0
-------------------------------------------------------------------------------------
Total: Contexts: 3                                39          1       38          0
-------------------------------------------------------------------------------------
```

To output to custom folders, use `--output /path/to/somefile.txt` to specify the TXT file path, and `--output /path/to/somefile.csv` to specify the CSV file path.