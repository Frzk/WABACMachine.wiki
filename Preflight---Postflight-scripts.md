The WABAC Machine allows you to run a script before and after a backup.

Preflight and postflight scripts can be used to do a lot of things, such as :
- Mounting/unmounting an external hard disk drive, a remote volume, a disk image or an encrypted volume ;
- Pause, stop, or dump a database and restart it after ;
- Parse the WABAC Machine log ;
- Send reports ;
- Shutdown or sleep a computer ;
- ...

# Setup

Create your script, test it and store it wherever you want. Your script should match the following template :
```bash
#!/bin/bash

function whatever_you_want()
{
    local exit_code

    # Do whatever you want here
    # Important being that exit_code gets a suitable value.

    return ${exit_code}
}

whatever_you_want
```

- Remember that your **preflight script MUST return an exit code** (zero if everything is OK). The WABAC Machine will only run if the preflight script returns 0.
- For further security, you should `chmod 600` your scripts.
- Also remember that you can use some functions provided by the [[WABAC Tools|wabac-tools]].

Once you are done, edit your WABAC Machine configuration file and set the `preflight` and/or `postflight` preferences to their respective path.

For example, let's say I want to run `/home/john/Shell/WABACMachin/preflight.sh` as a preflight script, I would edit my configuration file like this :
```
preflight=/home/john/Shell/WABACMachin/preflight.sh
```

If you don't want to run a preflight / postflight script, just leave the preference empty.