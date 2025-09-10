# Introduction

AutoPkg-Run is a script for running AutoPkg recipes at scale. This allows recipes to be run on multiple instances in a single pass, with the correct credentials being passed into the run automatically.

# Setup

AutoPkg needs to be installed. To do this as simply as possible, I would recommend following the instructions in the [README](https://github.com/grahampugh/AutoPkgSetup) file of the [AutoPkgSetup](https://github.com/grahampugh/AutoPkgSetup) repo to get the `autopkg-setup.sh` file downloaded. 

Alternatively, as a bare minimum, install the latest version of AutoPkg using the installer package available on the [AutoPkg Releases](https://github.com/autopkg/autopkg/releases) page. 

Once installed, add the `jamf-upload` repo using the following command:

```
autopkg repo-add grahampugh/jamf-upload
``` 

# Usage

This script provides Jamf Pro API credentials to `autopkg run` commands. Recipes to be run and any additional parameters must be supplied at the command line. Instance selection is possible either interactively, or using parameters.

# Selecting Instances

Instances can be chosen interactively when running the script. However, you may also specify the instances using command line parameters if desired.

## Interactive selection

To interactively select the instance list and instances, run the tool without any instance parameters. You will be first asked to select one or more instance lists, and then asked to select the instances you wish to act upon:

```bash
./autopkg-run.sh --recipe SomeRecipe.jamf
```

## Pre-select an instance list

You can pre-select an instance list so that you aren't asked to select one. To do this, add the `-il` or `--instance-list` option, and the name of the instance list, omitting the `.txt` suffix. Remember that the instance list must be in the `instance-list` folder within the `multitenant-jamf-tools` folder unless an alternative location is specified in the AutoPkg preferences. 

If you pre-select an instance list but not an instance, you will be asked to select an instance list via interactive menu.

Example:

```bash
./autopkg-run.sh --instance-list prod --recipe SomeRecipe.jamf
```

## Pre-select an instance

You can pre-select one instance so that you aren't asked to select one. This can be done in conjunction with a pre-selected instance list, so that you can run the command non-interactively. If the instance is not in the instance list, you will be asked to select a valid instance from the list.

Example:

```bash
./autopkg-run.sh --instance-list prod --instance https://myinstance.jamfcloud.com --recipe SomeRecipe.jamf
```

You may also supply a URL without the script verifying that it is in a supplied instance list using the `--nointeraction` flag. Remember that the credentials for the instance need to be stored in the Keychain for it to work.

Example:

```bash
./autopkg-run.sh --instance https://myinstance.jamfcloud.com --nointeraction --recipe SomeRecipe.jamf
```

## Pre-select ALL instances

To run the command on all instances in a specified instance list, use the `--all` option.

```bash
./autopkg-run.sh --instance-list prod --all --recipe SomeRecipe.jamf
```

# Specifying recipes

One or more recipes may be specified as parameters. Each recipe must follow a `--recipe` argument. For example, to run the recipes `Firefox.jamf`, `LibreOffice.jamf`, and `OneDrive.jamf`, run the following command:

```bash
./autopkg-run.sh --recipe Firefox.jamf --recipe LibreOffice.jamf --recipe OneDrive.jamf
```

> #### Alternative recipe reference options
>
> Recipes may be references in a number of ways:
> 1. Short Name, e.g. `RecipeName.jamf`. This is the recommended way of referring to recipes, especially if using [Recipe Overrides](https://github.com/autopkg/autopkg/wiki/Recipe-Overrides). This will find any recipe named `RecipeName.jamf.recipe`, `RecipeName.jamf.recipe.plist`, or `RecipeName.jamf.recipe.yaml` that is in the [Recipe Search Directories](https://github.com/autopkg/autopkg/wiki/Recipe-Search-Order).
> 2. Recipe Identifiers, e.g. `com.github.grahampugh-recipes.jamf.Firefox`. This is a good way of ensuring a specific recipe gets chosen, because RecipeIdentifiers are supposed to be unique, so it's predictable so long as Recipe Overrides are not being used.
> 3. Full paths, e.g. `/path/to/RecipeName.jamf.recipe.yaml`. So long as Recipe Overrides are not being used, this is an easy way to run a specific recipe, as it doesn't need to be in the Recipe Search Directories. Note however that if the recipe has parent recipes, they DO need to be in the Recipe Search Directories or the same directory as the recipe being run.

# Using a recipe list

As an alternative to specifying individual recipes at the command line, a recipe list may be provided. Recipe lists can be a `txt` file or a `plist`. For the text file format, each recipe should occupy a single line. Recipes in the list may be referred to by Short Name, Recipe Identifiers, or full paths, as described above.

Example recipe list file contents:

```txt
Firefox.jamf
LibreOffice.jamf
OneDrive.jamf
```

Run the recipe list as follows:

```bash
./autopkg-run.sh --recipe-list /path/to/RecipeList.txt
```

# Shortcuts

AutoPkg-Run provides a few convenience shortcuts for overriding recipe defaults. These depend on recipes being written to support the keys for overrides.

| Convenience Key | Pass-through to `autopkg run` command | What it does |
| --- | --- | --- |
| `--report-plist` | `--report-plist` | Specifies a path that the report should be written to |
| `-e` or `--enabled` | `--key POLICY_ENABLED=True` | Force enables a policy |
| `-p` or `--replace` | `--key replace_pkg=True` | Forces an existing package to be re-uploaded |

# Handling File Share Distribution Points

If your recipe involves uploading a package, and your instance has more than one File Share Distribution Point and you want to specify which one the package should be uploaded to, you can filter the distribution point using `--dp FILTERNAME`. For example, if you want to restrict to a DP that has `company.com` in the server FQDN, add `--dp server.com`.
