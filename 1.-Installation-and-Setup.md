## Fork it!

It is recommended to fork this repo into your own private repo. This will allow you to add content specific to your organisation, such as the URLs of the Jamf Pro instances you manage. Use the GitHub website to synchronise upstream changes from this repo into your private fork.

## Pre-requisites

Jamf Pro 10.35 or greater is required.

Support for API Roles and Clients will be added in a future version.

AutoPkg is required for `autopkg-run.sh` and `jamfuploader-run.sh`. See the setup pages for those scripts.

## Create instance lists

Jamf Pro instances are added to text files inside the `instance-lists` folder. You can maintain just a single text file, or multiple text files. You may find it useful to maintain multiple text files, for example test and production servers, or create temporary files depending on specific work tasks you are undertaking. This is because if your task involves performing repeated actions on a subset of your instances, it is quicker to put those instances into a separate file so that you can tell the script to perform the action on all of the instances in that file.

This repo has provided three example files to show how that works. Additionally, the `.gitignore` file has been configured to ignore files named `prd.txt`, `tst.txt`, and `tmp.txt`, so if you use these file names, the contents will not be committed to the repo. This is more for the author's benefit, but if you are maintaining a public fork or have just cloned the repo, you can use these files with no fear of them getting committed publicly.

Each file should contain a list of **full URLs** of the instances. See `prd-example.txt` for an example. The first instance in the list is considered the default source instance.

It's possible to specify iOS-only instances on which you would prefer not to push settings that are specific to computers only. To do this, specify it in the text file by adding `, iOS` to the line, as follows:

```txt
https://some.jamfcloud.instance, iOS
```

### How it works

All the scripts in this repo are designed to be run interactively, although many of the interactive options can be by-passed using command line parameters. When you run one of the scripts, you will be presented with a list of the instance lists that you have stored in the `instance-lists` folder, like so:

```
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

The file `prd.txt` is hard-coded as the default list, meaning that if you just press Enter, it will select this list. To choose a different list, type the number listed, e.g. to select the `tst` list, type `2` and press Enter. You will then be shown a list of all the instances in that list:

```
Instance list tst:
   (0)     https://mytestserver.jamfcloud.com
   (1)     https://mytestserver2.jamfcloud.com
   (2)     https://mytestserver3.jamfcloud.com

Enter the number(s) of the destination JSS instance(s),
   or enter a string to select the FIRST matching instance,
   or enter 'ALL' to propagate to all destination instances
   or press enter for '(0) https://mytestserver.jamfcloud.com'.
   Instance(s) : 
```

The first instance in the list is pre-selected, meaning that if you press Enter, the first instance in the list (number `0`) will be selected. If you enter any of the numbers, that single instance will be selected. 

In most of the scripts, you may select multiple or all instances in the list. If you enter `ALL`, the action will be performed on all the instances. Alternatively you can select individual instances by putting spaces between them, for example entering `0 2 3` would select the first, third and fourth instances in the list. You can also select groups of instances, for example, entering `0-3 5` would select instances 0, 1, 2, 3, and 5.

The exceptions to the above are `jocads.sh`, `jamf-mdm-commands.sh`, and `migration-tool.sh` - see individual instructions pages for these scripts.

## Storing API Credentials

The API account credentials for each instance on which you wish to read from or perform an action on must be stored in the local computer's Keychain.

To get API credentials into the keychain, run the `set-credentials.sh` script. This interactive script will ask you to provide credentials for an instance list or lists that you specify. If the credentials are the same for all or a subset of the lists, the script gives you the ability to provide the credentials just once and it will write the credentials to all the specified instances.

To add credentials, first choose an instance using the menu that is displayed, as described above. Then, select the instance or instances that you wish to add or update the credentials of. As above, you can select one, multiple, groups of, or all instances in the list. The credentials you supply will apply to ALL instances you select (you're only asked once), so if all your instances have different credentials, you must run the script once for each instance.

Once you have selected the instance(s), you will be asked to supply the username. If the username matches an existing keychain entry, you will be asked if you want to keep the same password or change it (can leave it blank to keep the same). 

Once you have provided both username and password, the Keychain entry is created or amended, and a check is made to verify that an API token can be granted using them. You will be informed if the request is unsuccessful.

## Setting credentials for an SMB server

If your instances have a FileShare Distribution Point (FSDP / SMB server), and you intend to upload or delete packages using `autopkg-run.sh`, `jocads.sh` and/or `jamf-api-tool.sh`, you can store the required credentials and optionally set up the server using the script `set-fileshare-distribution-point.sh`. As well as writing the SMB user and password to the login keychain, the script will ask you if you want to create or update the FSDP in the specified Jamf instances. 

## slack-webhooks folder

If you wish to send notifications to Slack when an API action is performed, add a file into the `slack-webhooks` folder with the **same name** as one of the list files in the `instance-lists` folder, and put the URL of the webhook in the file. There can be only one webhook URL in each file. 

Note that this is currently only implemented in `jocads.sh` but I plan to extend this to other scripts.

## exclusion-lists folder

This folder contains files specifically for use with `jocads.sh`. See the specific instructions page for `jocads.sh` for use.

## templates folder

Some of the scripts require an XML or JSON template in order to function, for example the scripts to create an SMTP server or an LDAP group. A set of templates is provided in the `templates` folder. A different path can however be provided.



