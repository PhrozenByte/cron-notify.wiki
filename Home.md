Welcome to the **`cron-notify`** wiki!

Examples
--------

You can find various examples of `cron-notify` backup scripts in our Wiki:

* [Simple Borg backups](wiki/Example:-Simple-Borg-backups)
* [Backup a LVM snapshot using Borg](wiki/Example:-Backup-a-LVM-snapshot-using-Borg)
* [Create Borg backups on a USB stick](wiki/Example:-Create-Borg-backups-on-a-USB-stick)
* [Backup a shared web server using Borg and `rsync`](wiki/Example:-Backup-a-shared-web-server-using-Borg-and-rsync)
* [Backup raw disk images of a remote server using Borg and `iblocksync`](wiki/Example:-Backup-raw-disk-images-of-a-remote-server-using-Borg-and-iblocksync)

Unattended backups
------------------

You're searching for a clean way to create unattended backups with Borg?

Take a look at [`PhrozenByte/borg-unattended`](https://gist.github.com/PhrozenByte/a4c7cc7bc8335d1a34b333bf8013f160) - it supports custom scripting, comes with extensive logging capabilities and sends weekly notification emails!

[![Screenshot of a `borg-report` email](https://user-images.githubusercontent.com/920356/52527862-e7c7e380-2ccf-11e9-8b4b-92ebfe7d936e.png)](https://gist.github.com/PhrozenByte/a4c7cc7bc8335d1a34b333bf8013f160)

