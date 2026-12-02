The package is beta software. These are the known gaps that affect its use, with the way around each one.

## Websites

- **The interface grants folder access only to a site in a folder of its own, inside a regular shared folder.** A
  `.dll` at the root of a shared folder, in a home folder, on a USB share or in a folder under Linux permissions gets
  the steps to follow by hand instead:
  [Hosting a Website, step 3](Hosting-a-Website#when-the-interface-does-not-ask).
- **A site that fails to start on its own says so only in the logs.** At creation, at the NAS's boot or after an
  upgrade, it simply shows as *Stopped*; pressing **Start** shows the reason.
  [Troubleshooting](Troubleshooting#websites) lists the usual causes.
- **Running means the process exists.** The package does not check that a site answers.
- **A site whose missing runtime you install from its creation dialog is not started afterwards.** Press **Start**.
- **Replacing an application's files does not restart it.** Stop the site, copy the files, start it.
- **Stopping or upgrading the package ends every site at once**, without the time set in **Shutdown Timeout**,
  which applies only to a site stopped from the interface.
- **A stop that takes longer than about 25 s shows an error in the browser**, while the package goes on stopping the
  site within its **Shutdown Timeout**. Refresh the list after that time to see it stopped.

## Upgrade and uninstall

- **An upgrade removes the runtimes installed from the interface, and the logs.** Note the runtimes and download the
  logs before upgrading; reinstall the runtimes after, then start the sites that need them.
- **Uninstalling leaves the sites' reverse-proxy rules in DSM.** Delete the sites before uninstalling, or remove the
  rules, described `ADWH - <site name>`, under **Control Panel > Login Portal > Advanced > Reverse Proxy**.
- **After an uninstall and a reinstall, the next upgrade brings back the sites deleted with the uninstall.** Delete
  them again.
- **A package built from a working copy ships the website list of that copy's local runs.** Build from a fresh clone
  ([Installation and Upgrade](Installation-and-Upgrade#get-the-package)).

## Security

- **Hosted sites run under the same account as the interface**, and could modify it. Host only applications you trust.
- **DSM sees every sign-in through the package as one single client.** DSM's Auto Block therefore never blocks
  someone guessing passwords through the package, whose own limit of five attempts per minute and per address is the
  only brake. And DSM's Account Protection can lock an administrator out of the package, for 30 minutes by default,
  after failed attempts made by someone else.
- **The interface also listens on port 7120 over plain HTTP.** DSM's web server reaches it there to serve `/adwh/`
  over HTTPS. Unless DSM's firewall blocks it, the port may be reachable from your network directly: block it.

## Interface

- **The language may switch** between the DSM account's language, right after signing in, and the system's, at the
  next click.
- **Error messages can be technical**, and in English whatever the interface's language, when the server stops
  answering mid-operation.

## Platforms

- ARMv7 and ARMv8 packages are built, but only x86_64 has been tested.
- No release has been published: the package is built from source ([Installation and Upgrade](Installation-and-Upgrade)).
