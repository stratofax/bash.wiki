Since the scripts in this repo are intended to be used on a variety of computer platforms, many scripts will need to use local configuration data, like the location of a specific directory. These configuration files are referenced in the scripts using the `source` command (or the dot: "."), like this:

```
source ~/my_config.cfg
```
or

```
. ~/my_config.cfg
```