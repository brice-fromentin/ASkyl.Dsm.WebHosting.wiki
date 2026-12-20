**Download Logs**, in the toolbar, downloads one `.zip` archive with everything the package writes. Your browser saves
it like any download, named with the date and time, and the page stays as it is. If your session has ended, the
button takes you to the sign-in page instead.

## What the archive holds

- The **application log** (`adwh-<date>.txt`): what the package does, one file per day, at most 7 files of 10 MB.
- The **sites' log** (`sites-<date>.txt`): what your hosted applications write to their console, each line tagged with
  the process id, one file per day, at most 5 files of 10 MB. A talkative application fills only this one, so it never
  pushes the package's own history out. Before version 0.8.8 both went to the application log.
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
