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

## Runtimes

- **Uninstalling a preview runtime leaves its .NET runtime on disk.** A preview (a version with `-preview` or `-rc`)
  numbers its .NET runtime apart from its ASP.NET Core, and the uninstall removes only the ASP.NET Core part. Those
  files stay until the package is uninstalled; stable versions are not affected
  ([Runtime Versions](Runtime-Versions)).

## Installation, upgrade and uninstall

- **A program that takes port 64000 while the package is stopped keeps the package from starting.** Package Center
  reports the failed start, and its message names the port. Free the port, then start the package again.
- **An upgrade from version 0.8.6 or older starts from scratch**: the website list, the runtimes installed from
  the interface and the logs are not carried over. Note your sites' settings before upgrading
  ([Installation and Upgrade](Installation-and-Upgrade#upgrade)).
- **Uninstalling leaves the sites' reverse-proxy rules in DSM.** Delete the sites before uninstalling, or remove the
  rules, described `ADWH - <site name>`, under **Control Panel > Login Portal > Advanced > Reverse Proxy**. A site
  added again at the same host name, protocol and public port takes its rule back.

## Security

- **Hosted sites run under the same account as the interface**, and could replace its files: DSM gives every file of
  a package to the package's account and offers nothing to separate a site from it. They can no longer read the
  running interface's memory. Host only applications you trust.
- **DSM's Auto Block never blocks someone guessing passwords through the package**: DSM sees every sign-in come from
  the NAS itself, so the package's own limit of five attempts per minute and per address is the only brake. After five
  failed attempts, DSM's Account Protection refuses the account to browsers that never signed in through the package,
  for 30 minutes by default; a browser that signed in before keeps signing in.

## Interface

- **The interface needs WebSockets.** It talks to the package over a WebSocket, through DSM's own web server, and has
  no fallback: a proxy, firewall or network that blocks WebSockets between your browser and the NAS keeps it from
  working. Since version 0.8.7.
- **Error messages can be technical**, and in English whatever the interface's language, when an operation fails in a
  way the interface does not expect.

## Platforms

- ARMv7 and ARMv8 packages are built, but only x86_64 has been tested.
- No release has been published: the package is built from source ([Installation and Upgrade](Installation-and-Upgrade)).
