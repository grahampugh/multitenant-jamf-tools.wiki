The name `jocads.sh` is short for "Jamf (API) Object Copier And Deleter Script". As the name indicates, it can either be used to copy items from one instance to another, or to delete items from instances. Unlike other tools like `Jamf-Migrator` and `JamfSync`, the copy and delete actions can be carried out on multiple Jamf Pro instances in a single pass.

# Setup

There are no external dependencies for `jocads.sh` above those described in the common setup instructions. However, if deleting package items from an instance that has a file share distribution point, where you want to remove the actual package as well as the metadata, you will need to run `set-fileshare-distribution-point.sh` to facilitate the mounting of the DP and removal of the package. This action also requires admin rights, as it uses the `mount` command.

# Important Note about copying packages

`jocads.sh` does not (currently) copy packages from one instance to another - it will only copy the metadata.

# Usage

`jocads.sh` is an interactive script, although many actions and settings can be supplied via command line arguments. For full details on usage, use the `--help` sheet. 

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

You are now presented with a list of action options. This is where you select whether you want to copy or delete the item from the chosen "destination" instances.

```
Enter the computer_group number(s), or blank to skip : 11

   [main] computer_group items chosen:

   'GarageBand Is Installed' (id=25)

Action options:
   C  - [C]opy main object only - Safe Mode - will not check dependencies
   Cs - [C]opy main object only - Ultra-[S]afe Mode - strips scope from object completely
   Cd - [C]opy object including all dependencies - will ask to overwite each dependency
   Cn - [C]opy object including all dependencies - will overwite each dependency without interaction ([N]o confirmations!)
   Ci - [C]opy policy and force-overwrite the [i]con - will ask to overwite each dependency
   Cf - [C]opy object including all dependencies - will [f]orce-overwite each dependency including protected/excluded items without interaction
   D  - [D]elete object only (for packages will mount the repo and ask to delete the file)
Enter a letter from the above options: 
```

Let's explain these options in detail in the section below.

### Action options

TODO