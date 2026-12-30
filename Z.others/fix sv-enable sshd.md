# fix sv-enable sshd

```
#莫名的修复了，具体是什么问题未知...
```

This usually means Termux hasn't loaded the service manager yet (common right after installing `termux-services`), or the `sshd` service files aren't there.

**1. Install both packages**

```bash
pkg update
pkg install openssh termux-services
```

**2. Restart Termux completely.** Type `exit` in every session, or tap **Exit** in the Termux notification, then reopen the app.

**3. Enable the service**

```bash
sv-enable sshd
sv up sshd
```

**If it still fails**, load the service environment manually and retry:

```bash
source $PREFIX/etc/profile.d/start-services.sh
sv-enable sshd
```

Then check these:

```bash
echo $SVDIR                   # should end in /usr/var/service
ls $PREFIX/var/service/sshd   # should contain a "run" file
```

If the `sshd` folder is missing, run `pkg reinstall openssh`.

**Connecting**

```bash
passwd    # set a password
whoami    # get your username
```

Termux uses port **8022**, so from another device run:

```bash
ssh -p 8022 USERNAME@PHONE_IP
```

If you only need SSH right now, running `sshd` starts it directly without the service manager.