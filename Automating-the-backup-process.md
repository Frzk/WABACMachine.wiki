It's generally a good idea to automate your backup process, so you don't have to think about it, and you don't have to run it manually.

  * [Using systemd (Linux)](#Using systemd (Linux))
  * [Using launchd (OSX)](#Using launchd (OSX))
  * [Using cron](#Using cron)

## Using systemd (Linux)

### Setting up a systemd unit

Using systemd to schedule the job allows you to precisely allocate resources for the job to run properly (`IOSchedulingPriority`, `Nice`, ...). It also allows you to set dependencies between units, eg. mounting the destination volume before starting the backup.

Let's see how to setup such a systemd unit.

First, create the *timer* unit, `/etc/systemd/system/timer-hourly.timer` :
```ini
[Unit]
Description=Hourly Timer

[Timer]
OnBootSec=5min
OnUnitActiveSec=1h
Unit=timer-hourly.target

[Install]
WantedBy=basic.target
```

Then create the *target*, `/etc/systemd/system/timer-hourly.target` :
```ini
[Unit]
Description=Hourly Timer Target
StopWhenUnneeded=yes
```

Finally, create the needed directory :
```bash
# mkdir /etc/systemd/system/timer-hourly.target.wants
```

Enable the hourly timer you just created :
```bash
# systemctl enable timer-hourly.timer
```

To make something run each hour, you just have to create a systemd service file for it in `/etc/systemd/system/timer-hourly.target.wants`.

So let's create `/etc/systemd/system/timer-hourly.target.wants/WABACMachine.service` :
```ini
[Unit]
Description=The WABAC Machine

[Service]
Type=simple
Nice=19
IOSchedulingPriority=7
IOSchedulingClass=best-effort
StandardOutput=journal
StandardError=journal
ExecStart=/path/to/WABACMachine.sh
```

At this point you might want to disable the hourly timer if you haven't setup your WABAC Machine properly. To do so, run :
```bash    
# systemctl disable timer-hourly.timer
```

Setup your WABAC Machine, test it, and re-enable `timer-hourly.timer` after.

**Important note** : those are examples that are known to work. You may want to specify others values, depending on your setup, needs and system.

## Using launchd (OSX)

FIXME

## Using cron

If you want to keep your scheduled tasks in cron, edit your crontab as root :
```bash
# crontab -e
```

And add an entry for the WABAC Machine :
```
@hourly /path/to/WABACMachine.sh backup -c <config_file>
```

Save the file. You're done !