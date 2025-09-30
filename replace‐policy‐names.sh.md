# Introduction

If you're switching to using automation for creating objects, inconsistent names of existing objects can be a problem. Additionally, although Jamf Pro allows duplicate names of objects, this does not work well when using the API, since it becomes difficult to discover whether an object needs to be created or replaced.

`replace-policy-names` is a tool for replacing the names of policies based on their IDs. This allows duplicate policy names to be safely renamed, and any inconsistent names can be tidied up so that automation will work moving forward.

# Instructions

Firstly, a file needs to be downloaded containing all the existing policies. This is done with the following command, assuming your Terminal prompt is in the root directory of multitenant-jamf-tools:

```
./autopkg-run.sh -r recipes/DownloadPolicyList.jamf.recipe.yaml
```

This downloads a JSON file containing the IDs and names of all the policies in the instance you selected. Take note of the final lines of the output, which will look something like this:

```
The following objects were outputted in Jamf Pro:
    File Path                                                  
    ---------                                                  
    /Users/Shared/Jamf/JamfUploaderTests/myinstance-policies.json  
AutoPkg run completed
```

The name `myinstance` will be the subdomain of your Jamf Pro instance, e,g, the instance `https://example1.jamfcloud.com` would create the file `example1-policies.json`.

Now, open the downloaded file in a text editor. Using an editor that recognises JSON formatting will help, e.g. BBEDit, Visual Studio Code, etc. It will look something like this:

```json
[
    {
        "id": 68,
        "name": "Install - Impero"
    },
    {
        "id": 316,
        "name": "Install - JSDE"
    },
    {
        "id": 292,
        "name": "Install - PaperCut Client"
    },
    {
        "id": 124,
        "name": "Install - Sophos Endpoint"
    }
]
```

You can now change the name of any policies you need to alter. **DO NOT CHANGE THE IDs!** You can remove any item that you don't need to alter - this will speed up the final step. Be very careful of the formatting. Note that the last item in the list has no comma after it, so if you remove the last item, make sure to also remove the comma after the new last item. Here's an example of an edited file where I have removed two items and altered the names of the remaining two:

```json
[
    {
        "id": 68,
        "name": "Install - Impero Browser"
    },
    {
        "id": 292,
        "name": "Install - PaperCut Client 2.4.7"
    }
]
```

Once happy with the edited file, we can now use `replace-policy-names` to make the changes. Run the following command:

```
./replace-policy-names.sh <JSON_FILE>
```

For example, using the file we downloaded above, the command would look like this:

```
./replace-policy-names.sh /Users/Shared/Jamf/JamfUploaderTests/myinstance-policies.json
```

Select the correct instance - the subdomain in the filename must match the instance you select. 

The script will now proceed to change all the names based on the policy IDs.
