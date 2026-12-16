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
- **Replacing an application's files does not restart it.** Stop the site, copy the files, start it.
- **At most 99 sites**: each gets one of ports 64001 to 64099, which the package reserves.
- **A stop that takes longer than about 25 s shows an error in the browser**, while the package goes on stopping the
  site within its **Shutdown timeout**. Refresh the list after that time to see it stopped.

## Runtimes

- **Uninstalling a preview runtime leaves its .NET runtime on disk.** A preview (a version with `-preview` or `-rc`)
  numbers its .NET runtime apart from its ASP.NET Core, and the uninstall removes only the ASP.NET Core part. Those
  files stay until the package is uninstalled; stable versions are not affected
  ([Runtime Versions](Runtime-Versions)).

## Installation, upgrade and uninstall

- **A program that takes port 64000 while the package is stopped keeps its interface from starting**, while Package
  Center shows the package running. Free the port, then stop and start the package in Package Center.
- **An upgrade deletes the logs.** Download them before upgrading ([Logs](Logs)). Before version 0.8.4 it also
  removed the runtimes installed from the interface: upgrading to 0.8.4 or later keeps them.
- **Uninstalling leaves the sites' reverse-proxy rules in DSM.** Delete the sites before uninstalling, or remove the
  rules, described `ADWH - <site name>`, under **Control Panel > Login Portal > Advanced > Reverse Proxy**. A site
  added again at the same host name, protocol and public port takes its rule back.

## Security

- **Hosted sites run under the same account as the interface**, and could modify it. Host only applications you trust.
- **DSM sees every sign-in through the package as one single client.** DSM's Auto Block therefore never blocks
  someone guessing passwords through the package, whose own limit of five attempts per minute and per address is the
  only brake. And DSM's Account Protection can lock an administrator out of the package, for 30 minutes by default,
  after failed attempts made by someone else.

## Interface

- **The language may switch** between the DSM account's language, right after signing in, and the system's, at the
  next click.
- **Error messages can be technical**, and in English whatever the interface's language, when the server stops
  answering mid-operation.

## Platforms

- ARMv7 and ARMv8 packages are built, but only x86_64 has been tested.
- No release has been published: the package is built from source ([Installation and Upgrade](Installation-and-Upgrade)).
