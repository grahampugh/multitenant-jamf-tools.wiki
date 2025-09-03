## Introduction
The Jamf Object Copier And Deleter Script (JOCADS) can be used to copy items from one instance to other instances, or to delete items from one or more instances. 

Unlike other tools like Jamf Replicator, JamfSync, and JamfCPR, the copy and delete actions can be carried out on multiple Jamf Pro instances in a single pass. It also offers the option to copy all dependencies for an object. For example, when copying a policy, JOCADS can check for dependent categories, scripts, computer groups (including computer groups and extension attributes that are in the criteria of the target/exclusion groups), and packages, and copy them all in the correct order so that nothing fails to copy.

## Setup

There are no external dependencies for JOCADS. However, if deleting package items from an instance that has a file share distribution point, where you want to remove the actual package as well as the metadata, you will need to run `add-fsdp-credentials-to-keychain.sh` to facilitate the mounting of the DP and removal of the package. This action also requires admin rights, as it uses the `mount` command.

> ### Important Note about copying packages
> 
> JOCADS does not (currently) copy packages from one instance to another - it will only copy the metadata.

## Usage

`jocads.sh` is an interactive script, although many actions and settings can be supplied via command line arguments. For full details on usage, use the `--help` sheet. 

### Select the API object type

When you run the script without any parameters you will get an interactive menu, where you choose which type of object you want to perform an action on:

```


   ---------------------------------------------------
     JOCADS - the Jamf Object Copy and Delete Script
   ---------------------------------------------------

   [main] script started at Tue Jul 23 16:04:07 CEST 2024


API object type options:
   A - [A]dvanced Computer Search
   B - Advanced Mo[b]ile Device Search
   C - [C]onfiguration Profile
   F - Configuration Profile - [f]ix Payload Organisation
   O - Configuration Profile - specify UUID to rescue [o]rphaned profile
   D - Mobile [D]evice Configuration Profile
   E - [E]xtension Attribute
   G - Computer [G]roup
   H - Mobile Device Group
   I - [i]OS App Store App
   K - Doc[k] Item
   L or leave blank for Po[L]icy
   M - [M]ac App Store App
   P - [P]ackage object
   R - [R]estricted software
   S - [S]cript
   T - Ca[T]egory
   U - [U]ser
   V - Group
Enter a letter from the above options: 
```

Choose the letter that matches the object type, e.g. to copy or delete a computer group or groups, enter `G` (or `g` - all menus are case-insensitive).

### Choose the source instance

You will then be shown the instance lists, from which you select one using the associated number. Choose a list which includes the instance that contains the object(s) that you want to copy or delete - the "source" instance.

In the example below we select `2` for the `tst` list. Notice that the `prd` list is defined as the default, so you can just press Enter to choose the `prd` list.

```
Enter a letter from the above options: g

   [main] computer_group object type chosen

Instance lists:

[0] tmp
[1] dev-example
[2] tst
[3] prd
[4] tst-example
[5] prd-example

Choose the instance list from the list above
or press ENTER to choose list prd
Instance list : 
```

You are then shown the instances in that instance list. Select ONE of these (there can only be one "source" instance).

```
Instance list : 4

Instance list tst:
   (0)     https://mytestserver.jamfcloud.com
   (1)     https://mytestserver2.jamfcloud.com
   (2)     https://mytestserver3.jamfcloud.com

Enter the number of source instance from which to download API data,
   or enter a string to select the FIRST matching instance,
   or press enter for '(0) https://mytestserver.jamfcloud.com' : 
```

The first server in the list is the default, so you can just press Enter to select that one. This was designed so that organisations with a common template instance can put that instance at the top of the list and speed up the workflow. If copying from a different instance, select the associated number.

### Choose the destination instance(s)

Next you will be asked to choose an instance list again. This is to allow you to copy items from a server in one instance list to servers in a different list. The default list is the one you chose for the "source" instance, so if the "destination" servers are in the same list, just press Enter. Otherwise, select the number of the list you require. Alternatively, you can enter a search string. This will select the FIRST SINGLE server in the list that matches the string, e.g. if you type `mytestserver` it will choose ONLY `https://mytestserver.jamfcloud.com` from the above list.

```
Enter the number of source instance from which to download API data,
   or enter a string to select the FIRST matching instance,
   or press enter for '(0) https://mytestserver.jamfcloud.com' : 2

   [main] Source instance chosen: https://mytestserver3.jamfcloud.com

Instance lists:

[0] tmp
[1] dev-example
[2] tst
[3] prd
[4] tst-example
[5] prd-example

Choose the instance list from the list above
or press ENTER to choose list tst
Instance list : 
```

Next, you will be asked to select one or more "destination" servers from the list. If using the same instance list as the "source" server, the default "destination" server is the same as the "source" server. This is to make deleting items from a single server as quick as possible, but of course won't make sense for copying items. You can select one or more servers using the numbers. For example:

- Entering `0` will select the first server in the list (item 0). 
- Entering `0 3 5` will select servers 0, 3 and 5 in the list.
- Entering `0-3 5` will select servers 0, 1, 2, 3 and 5 in the list.
- Entering `ALL` (case sensitive) will select all servers in the list.

You can again enter a search string to select a single matching "destination" server.

```
Instance list : 4

Instance list tst:
   (0)     https://mytestserver.jamfcloud.com
   (1)     https://mytestserver2.jamfcloud.com
   (2)     https://mytestserver3.jamfcloud.com

Enter the number(s) of the destination JSS instance(s),
   or enter a string to select the FIRST matching instance,
   or enter 'ALL' to propagate to all destination instances
   or press enter for '(2) https://mytestserver3.jamfcloud.com'.
   Instance(s) : 
```

### Select the items to copy or delete

Now, the script grabs the list of objects of the chosen type from the chosen "source" server. Now you have three options:

1. If you know the name of the item you want to copy or delete, enter the full name of an object to select that item.
2. If you want to see a list of items that match a search string, enter a search string. This is case insensitive.
3. If you want to see a full list of items of this object type, press Enter to see a list.

```
   Instance(s) : 1

Instances chosen:

   https://mytestserver2.jamfcloud.com


   [main] Reading computer_group on 'https://mytestserver3.jamfcloud.com'...

Enter a computer_group name (full or partial, case insensitive),
or ENTER to see a list: 
```

In this example I only want to see computer groups that match the string "all".

```
Enter a computer_group name (full or partial, case insensitive),
or ENTER to see a list: All

   [main] Inputted computer_group name: All

   (1)     All 1:1                
   (2)     All Apple Silicon      
   (3)     All Desktops           
   (4)     All Laptops            
   (5)     All Managed            
   (6)     All Shared             
   (11)    GarageBand Is Installed

Enter the computer_group number(s), or blank to skip : 
```

Note how every name that matches "all", including the word "Installed", is shown. 

Select any of the groups that you want to copy or delete, e.g. `1` for group `All 1:1`, `1 3 4 6` for groups 1, 3, 4 and 6, or `1-6` for groups 1 to 6. `ALL` can't be chosen here since this is a filtered list.

### Action options

You are now presented with a list of action options. This is where you select whether you want to copy or delete the item from the chosen "destination" instances.

```
Enter the computer_group number(s), or blank to skip : 11

   [main] computer_group items chosen:

   'GarageBand Is Installed' (id=25)

Action options:
   C  - [C]opy main object only - Safe Mode - will not check dependencies
   Cs - [C]opy main object only - Ultra-[S]afe Mode - strips scope from object completely
   Cd - [C]opy object including all dependencies - will ask to overwrite each dependency
   Cn - [C]opy object including all dependencies - will overwrite each dependency without interaction ([N]o confirmations!)
   Ci - [C]opy policy and force-overwrite the [i]con - will ask to overwrite each dependency
   Cf - [C]opy object including all dependencies - will [f]orce-overwrite each dependency including protected/excluded items without interaction
   D  - [D]elete object only (for packages will mount the repo and ask to delete the file)
Enter a letter from the above options: 
```

Some types of object can only be copied if dependent items are already in place on the destination server. Here's some examples of that:

- A computer group contains criteria. These may include other computer groups, and/or extension attributes. You cannot copy the main computer group if those dependent groups or extension attributes are not already present on the destination server.
- A script may be assigned to a category. You cannot copy the script if the category doesn't exist on the destination server.
- A policy may be assigned to a category, may contain scripts and/or packages, and be scoped to or excluded from a number of computer groups. You cannot copy a policy if any of these dependencies are not already present on the destination server, including if the dependencies of the scoped or excluded computer groups are missing.

`jocads.sh` gives various options for handling the dependencies when copying objects. As copying objects with their dependencies can be dangerous, resulting in perhaps overwriting items you didn't intend to, you should choose this option very carefully. It may be better for the copy action to fail than to overwrite something unexpected.

Let's explain these options in detail.

#### C  - [C]opy main object only - Safe Mode - will not check dependencies

The `C` option will only attempt to copy the item you chose. If any dependencies are missing, the item will fail to copy to the destination. 

`jocads.sh` will attempt to perform the copy 3 times to allow for network/sync issues, but then will move on to the next item and/or server.

#### Cs - [C]opy main object only - Ultra-[S]afe Mode - strips scope from object completely

The `Cs` option is the safest mode. This also does not check for dependencies, but additionally strips out any scope from policies, App Store apps, profiles and software restrictions. This means that if an object of the same name exists on the destination server, the scope of that object will not be altered.

#### Cd - [C]opy object including all dependencies - will ask to overwrite each dependency

The `Cd` option checks for all dependencies and copies them over in the correct order to be able to copy the chosen object. That includes computer groups, mobile device groups, scripts, extension attributes, categories, and packages. If any of those objects already exist on the destination server, you will be prompted on whether you wish to update that object or not. 

In the example we are following from above, the output shows that dependent groups are being checked for their own dependencies. It figures out that there is an extension attribute called `Enrollment Status` in the criteria of a dependent group called `Enrollment Complete`, and it finds that an EA named `Enrollment Status` is already present on the destination server, so it asks me if I want to update (i.e. overwrite) it:

```
Enter a letter from the above options: cd

   [main] Action selected: copy

WARNING! This will affect the computer_group on ALL chosen instances! Are you sure? (Y/N) : y
...
   [main] Instances to change: 
          https://mytestserver2.jamfcloud.com
   [main] Copying computer_group 'GarageBand Is Installed'
   [check_eas_in_groups] Checking for extension attributes in criteria of 'GarageBand Is Installed'
   [copy_groups_in_group] Checking for computer groups in 'GarageBand Is Installed'
   [copy_groups_in_group] Computer group found: 'All Managed'
   [copy_groups_in_group] Total 1 groups found in group.
   [fetch_api_object_by_name] Fetching computer_group name All Managed from https://mytestserver3.jamfcloud.com
   [check_groups_in_groups] Checking for computer groups in criteria of 'All Managed'
   [fetch_api_object_by_name] Fetching computer_group name Content Caching from https://mytestserver3.jamfcloud.com
   [check_groups_in_groups] Fetching: Enrollment Complete
   [fetch_api_object_by_name] Fetching computer_group name Enrollment Complete from https://mytestserver3.jamfcloud.com
   [copy_groups_in_group] Computer group to process: Enrollment Complete
   [check_eas_in_groups] Checking for extension attributes in criteria of 'Enrollment Complete'
   [check_eas_in_groups] Checking 'Enrollment Status' is an EA.
   [check_eas_in_groups] Extension attribute 'Enrollment Status' found in criteria.
   [check_eas_in_groups] Extension attribute 'Enrollment Status' matches existing.
   [fetch_api_object_by_name] Fetching computer_extension_attribute name Enrollment Status from https://mytestserver3.jamfcloud.com
   [parse_api_object_by_name_for_copying] Parsing computer_extension_attribute 'Enrollment Status'
   [parse_api_object_by_name_for_copying] Created /Users/Shared/Jamf/JOCADS/computer_extension_attribute-Enrollment Status-parsed.xml

WARNING! This will update computer_extension_attribute Enrollment Status. Are you sure? (Y/N) : 
```

Pressing `n`, `N`, Enter, or any character other than `y` or `Y`, results in that item being skipped, but the dependency check continues. Note that you may be asked whether you wish to object the same item more than once if it is a dependency or more than one item. 

Next, a dependent smart group is discovered, so I am asked whether I want to update this:

```
   [check_eas_in_groups] Skipping JSPP - First Run
   [parse_api_object_by_name_for_copying] Parsing computer_group 'Enrollment Complete'
   [parse_api_object_by_name_for_copying] Created /Users/Shared/Jamf/JOCADS/computer_group-Enrollment Complete-parsed.xml

WARNING! This will update computer_group Enrollment Complete. Are you sure? (Y/N) : 
```

Again, I choose to skip this. This continues until all dependent objects that already have an item of the same name on the destination server have been discovered. 

Once all dependencies have been copied or skipped, the chosen item is copied (either created or overwritten), and the work is complete:

```
   [main] Skipping Enrollment Complete

   [copy_computer_group] 'GarageBand Is Installed' already exists (ID=49); updating...
```

#### Cn - [C]opy object including all dependencies - will overwrite each dependency without interaction ([N]o confirmations!)

The `Cn` option also looks for all dependencies and will overwrite any found without asking you. This should only be used where you are sure that intentional changes to previously copied items have not been made. 

However, there is a safety mechanism in place where you can prevent items matching defined strings from being overwritten. See the section on Exclusion Lists below.

#### Ci - [C]opy policy and force-overwrite the [i]con - will ask to overwrite each dependency

The `Ci` option is the same as the `Cd` option, but additionally will force the update of an icon in a policy even if the name of the source and destination icons match. 

#### Cf - [C]opy object including all dependencies - will [f]orce-overwrite each dependency including protected/excluded items without interaction

The `Cf` option is the same as the `Cn` option, but additionally ignores the exclusion lists. This should only be used where you are absolutely sure that you want the content in the destination instance to fully match that of the source.

#### D  - [D]elete object only (for packages will mount the repo and ask to delete the file)

The `D` option deletes all chosen objects. It does not look for or delete dependent objects. 

If you are deleting packages, and have a fileshare distribution point set up, it will mount the SMB share and delete the actual pkg as well as deleting the package object from Jamf. This requires admin rights - you will be asked to provide your admin account password. Therefore this cannot be used with a standard account. Admin rights are not required for Cloud Distribution Points.

## Exclusion Lists

Exclusion lists allow you to prevent items matching defined strings from being overwritten. This can be useful in circumstances where there are clearly defined items that should be allowed to be left alone once they have been created, but still need to be created if they don't exist.

Exclusion lists are stored in the `exclusion-lists` folder of the repo. The name of each list must match the API object name with `.txt` as the suffix. For example:

- `computergroups.txt`
- `extensionattributes.txt`
- `policies.txt`
- `mobiledevicegroups.txt`

The content of each file is a list of strings. The strings will be matched against each object name during a copy action. For example, `current version installed` in `computergroups.txt` would match any of the following:

- `Firefox current version installed`
- `Chrome current version installed (Staff)`

The matching groups will not be copied when using the `Cd` or `Cn` modes, but are ignored when using the `Cf` mode.
