* For example, if the full paths to the binaries are
`/opt/idl/idl/bin/idl` and `/opt/trackvis/trackvis`

They can be run by typing the above full paths at the prompt.

To get these in your path you need to add /opt/idl/idl/bin and /opt/trackvis to your path environment variable.  The path variable is an environment variable which contains a colon-delimited set of directories the shell will search when you type a command at the prompt.

* to modify the path variable at the command prompt (which applies to that shell only and is not permanent) type `export PATH=/opt/idl/idl/bin:/opt/trackvis:$PATH`

* the path is searched in order from left to right when you type a program name at the prompt, so if a program exists in two directories on your path, the shell uses the first one it finds in that order.
* you can choose to run a specific program regardless of the order it appears on the path by specifying the full path (eg. `/usr/bin/ldd`).  In this case the program needn't be on the path at all.
* to change your path automatically for every shell, add the above `export PATH=...` statement to the .bashrc file in your home directory.  (just at the end is fine).  Then open a new shell, or log out and back in again, or type `source .bashrc` at your prompt to make sure your shell sees the new definitions.
* to run a program located in your current directory (if that current directory isn't on the path), type `./programname` (if the program is called 'programname').
* to see your current path type `echo $PATH` at the prompt
* to see all the currently defined environment variables for the current shell type `env`.
* to see what program the shell is running use 'which'.  For example, if you want to find the full path of the program that is running when you type `true` at the command line, type `which true`.  The program must already be found in your path directories.
* to find arbitrary files which are on the local drive, you can sometimes use `locate`.  for example,
`locate trackvis`.  The locate database is updated periodically (say, midnight every day).

Sometimes it is advantageous to define related environment variables (including the path) together in a single file.  For example, you can create a file called 'experimental-tool-suite-env.sh' which sets up your path to point to a new experimental version of your tool set installed somewhere else than the standard version and/or sets up the environment variables (data directories, etc) for a test run.

When you want to use this set of environment variables at your current shell, you can type
`source experimental-tool-suite.sh` at the prompt.  This will pull all variables defined in the file into your current shell.  A short hand for the same command is `. experimental-tool-suite.sh`.