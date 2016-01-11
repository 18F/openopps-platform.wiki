Getting started on a project as big as OpenOpps (nee Midas) is challenging because of all the app specific concepts one must learn and trace as they work their way through the application. As we continue to work on the project, these tasks get easier and easier. But in the beginning it can mean the difference between enthusiasm for a project or not being involved.

These are some notes compiled as new people join the project. So right after you say "woah, the surface area of this app is bigger than I thought" take a breath and read on.

If you come across gotchas while developing on Midas, share them here.

## Naming things is hard

Clearly there have been a few revisions to OpenOpps because some of the nouns don't match up, even the name of the project has changed!  The original code-name was Midas.   Here is a quick list of the names of various aspects of the app and why they might be confusing

When you click either "Working Groups" or "Browse Opportunities" you might notice that the URLs have weird names. "Working Groups" goes to `/projects` and "Browse Opportunities" goes to `/tasks`. Once you dig into the Backbone code, you'll also notice that these old nouns have stuck around. So keep in mind that in the code base:

0. ** project ** means "working group"
0. ** task ** means "opportunity"
0. ** volunteer ** means "participant"

(`code concept` in **bold**, user facing concept in "quotes")

### Other quirky names that aren't in the code
Sometimes there are files that are named differently than you might expect. Here's a list of things I found puzzling the first time I came to OpenOpps.

0. Backbone models exist in a directory called `entities`.

### File Descriptor Limits (Mac)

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