The configuration of GFMS2 commands is currently done through the file [Config](https://github.com/gantnitsa/GFMS2/blob/main/B-GFMS2-v0-0-1/resources/Config), found in the resources folder.

Note that GFMS2 currently uses the index position of each string as the way to attribute each string to the command action, so _it is recommended_ that instead of creating your own Config file, edit the pre-existing one, lest you accidentally change the order and jumble up the strings.
### Each row and their commands
> Reference _[[Operating GFMS2]]_
1. terminate
2. scroll
3. switch
> The system will only register the first word (separated by spaces) of the row as the command, and thus comments may be made next to the word
# Plugin configuration
Plugin configuration will not be done through the master Config file, and will instead be done through the config files found in each plugin, with instructions to configure them up to the developer(s) of said plugin.