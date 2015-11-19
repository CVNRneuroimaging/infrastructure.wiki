Quick screen primer

Screen is a terminal multiplexer.  

Full manual is here https://www.gnu.org/software/screen/manual/screen.html

open a terminal on a local system and ssh into a remote system:

    $ ssh me@remotesystem.edu
    Password:
    me@remote:~ $ screen

[press space a few times]

you will now be at a terminal, type a long running command:

    me@remote:~ $ sleep 1000000

ctrl-a is the command character.  it prefixes commands to control
screen.

To create a new terminal on that host type ctrl-a ctrl-c.  you will
now be at another shell prompt.  The 'sleep' command is still running
in the other terminal.

To return to the long running command, still running in the previous terminal
type ctrl-a ctrl-a

ctrl-a ctrl-a will toggle between the two most recent terminals.
ctrl-a ctrl-space will cycle through all the open terminals.
Sending ctrl-d (ie. the EOF character) to a terminal at the command prompt
        will kill the shell and close that terminal.

ctrl-a ctrl-d  will detach the current screen session.  You are 
no longer in the screen program.  This will preserve all your running
commands in the terminals.  you can now log out while any jobs running 
will continue.

If you log out and back into the remote host, you can attach to the
previously running screen session by     

    me@remote:~ $ screen -rd

the 'r' tells screen to reattach to the running session (if there was only 
one).  the 'd' tells screen to detach that session from any other 
terminals (for example if you left screen running, moved computers, and 
then wanted to reconnect to the session).

When screen restarts you will be able to continue working with the session
and all commands will still be in the state you left them.  You will be able
to connect to the same session even if your connection to the host is 
interrupted by network issues or changing to another local computer. 

If there is more than one session running on your account, you will have 
to specify which session to attach to.  

'screen -ls' will list the available screen sessions and their state.
You can then attach to your choice by typing 'screen -rd 3431' where 3431 
will be the id of the session shown by 'screen -ls'.

If you prefer a command key different from 'a', (i use ctrl-a a lot, 
so i prefer ctrl-r), you can start screen with 'screen -e^Rr' which
for example will change the command character to ^R (control-r).

.screenrc in your home dir can be used to set your favorite default
options.  See the manual for all commands, options, and settings.






