[WIP]

### Binding to port 80 I get "Permission denied" when starting OctoPrint

This is normal Unix/Linux behaviour. Only processes started by the user root are allowed to bind to ports below 1024.

### Starting OctoPrint with sudo/as root tells me "You should not run OctoPrint as root!" -- why?

This is intentional. It is generally not a good idea to run servers as user root, unless you really know what you are doing. No software (and this statement also includes OctoPrint) should ever be considered secure (although of course I do my best) and applications running as root on your system are potential attack vectors to really break stuff. If you do need to run OctoPrint as root (e.g. because you want to bind it to port 80 -- see above -- and running it behind something like [HAProxy](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian#make-everything-accessible-on-port-80) is not an option for whatever reason), take a look at the super secret startup option `--iknowwhatimdoing`. Note: I'm looking into privilege dropping to make running OctoPrint as user root safe.