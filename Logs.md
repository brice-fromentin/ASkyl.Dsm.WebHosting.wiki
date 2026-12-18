**Download Logs**, in the toolbar, downloads one `.zip` archive with everything the package writes.

## What the archive holds

- The **application log**: one file per day, the last 7 days, each capped at 10 MB. It records what the package
  does, and what your hosted applications write to their console, each line tagged with the process id.
- The **package's own logs**: installation, upgrades, service starts and stops, and the interface's console output.

The interface has no log viewer: open the files of the archive in any text editor.

## Upgrades and uninstall

The logs survive an upgrade: an archive downloaded after one also holds the previous version's last days, and each
start of the interface records the version it runs. An upgrade from version 0.8.6 or older is the exception: it does
not carry them over. Uninstalling deletes them: download the archive first if the history may matter, to report a
problem for instance.

## Before you share it

The archive describes your NAS: host names, ports, folder paths, account names. Read it, and remove what you do not
want to publish, before attaching it to a public issue.
