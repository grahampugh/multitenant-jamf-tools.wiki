# Introduction

Dissect Monolithic Profile is a script for dissecting a monolithic computer configuration profile into discrete payloads and uploading each payload back to Jamf Pro as its own profile. 

Only payloads that are identified in [Apple's documentation](https://raw.githubusercontent.com/apple/device-management/release/mdm/profiles/) are extracted and keys set to the default values are omitted. The default values are based off Apple's documentation for each payload.

# Setup

AutoPkg needs to be installed. To do this as simply as possible, I would recommend following the instructions in the [README](https://github.com/grahampugh/AutoPkgSetup) file of the [AutoPkgSetup](https://github.com/grahampugh/AutoPkgSetup) repo to get the `autopkg-setup.sh` file downloaded. 

Alternatively, as a bare minimum, install the latest version of AutoPkg using the installer package available on the [AutoPkg Releases](https://github.com/autopkg/autopkg/releases) page. 

Once installed, add the `grahampugh-recipes` repo using the following command:

```
autopkg repo-add grahampugh-recipes
``` 

# Usage

This script provides Jamf Pro API credentials to the `autopkg-run.sh` script. The name of the profile that should be dissected must be provided at the command line using the `--profile-name` argument. 

```bash
./dissect-monolithic-profile.sh --profile-name "Example Profile"
```

Instance selection is possible either interactively, or using parameters.

## Selecting an Instance

It is recommended to only select one instance at a time when running this script. It has not been tested when running on multiple scripts. 
An instance can be chosen interactively when running the script. However, you may also specify the instance using command line parameters if desired.

## Interactive selection

To interactively select the instance list and instance, run the tool without any instance parameters. You will be first asked to select one or more instance lists, and then asked to select the instances you wish to act upon:

```bash
./dissect-monolithic-profile.sh --profile-name "Example Profile"
```

## Pre-select an instance list

You can pre-select an instance list so that you aren't asked to select one. To do this, add the `-il` or `--instance-list` option, and the name of the instance list, omitting the `.txt` suffix. Remember that the instance list must be in the `instance-list` folder within the `multitenant-jamf-tools` folder unless an alternative location is specified in the AutoPkg preferences. 

If you pre-select an instance list but not an instance, you will be asked to select an instance list via interactive menu.

Example:

```bash
./dissect-monolithic-profile.sh --instance-list prod --profile-name "Example Profile"
```

## Pre-select an instance

You can pre-select one instance so that you aren't asked to select one. This can be done in conjunction with a pre-selected instance list, so that you can run the command non-interactively. If the instance is not in the instance list, you will be asked to select a valid instance from the list.

Example:

```bash
./dissect-monolithic-profile.sh --instance-list prod --instance https://myinstance.jamfcloud.com --profile-name "Example Profile"
```

You may also supply a URL without the script verifying that it is in a supplied instance list using the `--nointeraction` flag. Remember that the credentials for the instance need to be stored in the Keychain for it to work.

Example:

```bash
./dissect-monolithic-profile.sh --instance https://myinstance.jamfcloud.com --nointeraction --profile-name "Example Profile"
```

## Optional parameters

### Profile Template

By default, the profile template `Profile-no-scope.xml` is used, which will create the new custom profiles with no scope. You may override this template if you wish to provide a scope. In this case you should provide the full path to the profile template. A template is provided in the `templates` folder of this repo, which will allow you to scope to a single computer group. To use this profile, provide the full path, which may vary depending where you have stored the contents of this repo. Example:

```bash
./dissect-monolithic-profile.sh --profile-name "Example Profile" --profile-template "/path/to/multitenant-jamf-tools/templates/Profile-single-group.xml
```

### Target Group

By default, the target group for the uploaded custom profiles is set to `All Managed Clients`, if being used in conjunction with a profile template that includes the scope to a target group. You may override this by setting an alternate target group. In this example, the `Testing` group has been selected:

```bash
./dissect-monolithic-profile.sh --profile-name "Example Profile" --profile-template "/path/to/multitenant-jamf-tools/templates/Profile-single-group.xml --target-group "Testing"
```

### Profile Category

By default, the category for the uploaded custom profiles is set to `Global Policy`. You may override this by setting an alternate category. In this example, the `Testing` category has been selected:

```bash
./dissect-monolithic-profile.sh --profile-name "Example Profile" --profile-category "Testing"
```

## Profile Name Customisation

By default, the profile names are derived from the identifier of the extracted payload. For example, `com.apple.applicationaccess`. To embellish this name to confirm with your instance standards, you can use the `--name-prefix` and `--name-suffix` arguments. For example, if you want to add `Restrictions` to the name, you would use the argument `--name-prefix "Restrictions - "`. This would result in a profile with the name of `Restrictions - com.apple.applicationaccess`. Example:

```bash
./dissect-monolithic-profile.sh --profile-name "Example Profile" --name-prefix "Restrictions - "
```

### Other Customisations

You may set an organisation name and description using the `--organization` and `--profile-description` arguments. Example:

```bash
./dissect-monolithic-profile.sh --profile-name "Example Profile" --organization "My Company" --profile-description "Profile created by Fred Bloggs"
```

## Help

For a list of all possible arguments, run with `--help`.

```bash
./dissect-monolithic-profile.sh --help
```

