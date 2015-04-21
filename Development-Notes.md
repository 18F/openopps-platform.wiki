If you come across gotchas while developing on Midas, share them here.

## File Descriptor Limits (Mac)

Node uses more file descriptors than other runtimes, and Mac OS X by default has a lower file descriptor limit than is reasonable. In the dev stack we use the grunt watch plugin to recompile assets as they change. If you are hitting FD limits, you will see this in the console.

```
(node) warning: Recursive process.nextTick detected. This will break in the next version of node. Please use setImmediate for recursive deferral.
(node) warning: Recursive process.nextTick detected. This will break in the next version of node. Please use setImmediate for recursive deferral.
error:
------------------------------------------------------------------------
Fatal error: Maximum call stack size exceeded
Running "watch" task
Waiting...Warning: EMFILE, too many open files 'assets'

Warning: Maximum call stack size exceeded
------------------------------------------------------------------------
```

You can see your current limit by running ```ulimit -n```, which is likely 256. You can change it to a reasonable number with ```sudo ulimit -n 2048```. To make this change persistently, follow the instructions in [this StackOverflow article](http://unix.stackexchange.com/questions/108174/how-to-persist-ulimit-settings-in-osx-mavericks).