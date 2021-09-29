Welcome to the slack wiki!

* [Overview](https://github.com/jeviolle/slack/wiki/Overview)
* [Subroles](https://github.com/jeviolle/slack/wiki/Subroles)
* [Best Practices](https://github.com/jeviolle/slack/wiki/Best-Practices)


***

Here's some additional documentation. Please feel free to move it to a more suitable place if you find it useful.

## Basic Algorithm

This is what happens when slack is called on the client. (There are no special daemons on the central server(s)--just a tree of files available via rsync.)

1. Get roles for this host.
2. Copy files and scripts for all of these roles from the server into the local cache.
3. For each role:
	1. Stage the files from the local cache.
	2. Stage the scripts from the local cache.
	3. Run 'preinstall' script.
	4. Run 'fixfiles' script.
	5. Install files into their final location from the stage tree.
	6. Run 'postinstall' script.
	
## Roles
Role names must start with a letter, and should probably be limited to "normal" characters. Letters, digits, dashes, and underscores should be safe. Periods are used as delimiters to indicate subroles, as above.

No file should be part of more than one role. Role scripts for different roles can make changes to the same file using a script, though. Care must be exercised in this case to ensure that the changes are mutually compatible.

When possible, it's best that roles be completely independent, so that order of processing does not matter. Roles are processed in the order specified in the roles file (or on the command line), however, and it is possible to make use of this. One role might set up the distribution repository list and another might cause a file to be downloaded from the repository. In this case, the second role needs to be processed after the first.

## Scripts
There are three scripts associated with each role: preinstall, fixfiles, and postinstall. (As noted, subroles do not have separate scripts--they use the scripts associated with the main role.)

All three scripts are run with PATH set to

```
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Also, the environment variables ROOT, STAGE, HOSTNAME, and VERBOSE are provided to the scripts. The first two correspond to slack.conf settings, the third is the host specified with the -H flag or else the actual host name, and the fourth indicates whether the script should be verbose (0 meaning not, and a positive integer indicating the verbosity level).

For preinstall and postinstall, the current directory is set to the scripts directory for the current role in the staging area. (This will never be a subrole, since scripts are not run for subroles.)

When files and directories are copied into the staging area, file permissions are set to 444 (ugo=r) if the file had no executable bit set and 555 (ugo=rx) otherwise. Directory permissions are set to 755 (u=rwx,go=rx). All files and directories are set to have uid 0 and gid 0 (root:root). This is done because it is assumed that the source files are stored in a version control system and that that system will not usefully preserve permissions or ownership information, except possibly for the executable bit for files.

The fixfiles script is a place to fix permissions and ownership for files and directories in the staging area. (All other preinstall changes should go in the preinstall script instead.) For fixfiles, the current directory is set to the files directory for the current role in the staging area.

## Rsync Details
The rsync command is used for four purposes by slack. The first rsync is used to copy down the roles file, if a remote roles file is specified in slack.conf. It is called with flags "--links --times".

The second rsync is used to copy remote files into the local cache and is called with flags "--cvs-exclude --copy-links --times --perms --sparse --delete".

The third rsync is used to copy files from the local cache into the staging tree. It is called with flags "--times --ignore-times --perms --sparse".

The fourth rsync is used to copy files from the staging tree into the final root tree. It is called with flags "--relative --times --perms --group --owner --links --devices --sparse --no-implied-dirs".

(Other rsync flags are included to facilitate the implementation of slack, but these are the flags that affect how copying is effected.)

## Other Details
The --verbose flag can be passed to slack multiple times for increasing verbosity. In particular, providing this flag multiple times makes slack's subscripts and the role scripts verbose as well.

If a subrole is specified for a host, all files for sibling subroles are also copied from the source. For example, if ntp.client.dallas is specified for a host, ntp.client.cleveland files will also be pulled down, even though they will not be used. This is arguably a bug in slack, and though it merely causes needless copying, this may be worth keeping in mind if large files are involved.