When using most of the scripts, you can run the script without any parameters and you will be asked for any required values. 

Alternatively, you can pre-select an instance list and select a single instance directly from the command line.

To pre-select an instance list, use the `-il` option. The following would preselect the `prd` list, i.e. the `prd.txt` file:

```
./anyscript.sh -il prd
```
To pre-select an instance from within a specific instance list, add the `-i` option. You must supply the whole URL, and the URL must exist in the instance list:

```
./anyscript.sh -il -i prd https://mytestserver.jamfcloud.com
```

Some of the scripts allow you to pre-select all instances within the instance list, using `-ai` or `--all-instances`:

```
./anyscript.sh -il prd --all-instances
```

Some of the scripts provide different levels of output verbosity. You can add the `-v` option, with additional `v`s, e.g. `-vvv`, as desired.

Most scripts have some additional command line options. See the relevant `--help` sheets.
