Powerful and useful bash commands that only need one line.

## Remove trailing slash

```
# remove a (single) trailing slash on a string if there is one
STR="/some/example/path-with-slash/"
echo "${STR%/}"
```
Thanks to [One liner for adding or removing trailing slash of a string in Bash](https://gist.github.com/jmmitchell/a6eacafadefb5292c9abdadc8bab7852)

## Updating Ubuntu

Although this is not a cross-platform command, it illustrates how a single line bash command can loop through several nested loops:

```
 sudo bash -c 'for i in update {,dist-}upgrade auto{remove,clean}; do apt-get $i -y; done'
```

For more information on this epic bash one-liner, see [bash for loop: apt-get Linux system update and upgrade – Cadent](https://cadent.com/bash-for-loop-apt-get-linux-system-update-and-upgrade/)