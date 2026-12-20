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
- **A site that stops on its own is restarted at most 3 times in 10 minutes**, then left *Stopped*; the list shows it
  only once you refresh it, and the [log archive](Logs) says why; starting it yourself counts from zero again. An
  application that ends on purpose is restarted too
  ([Hosting a Website](Hosting-a-Website#manage-your-sites)).
- **Replacing an application's files does not restart it.** Stop the site, copy the files, start it.
- **At most 99 sites**: each gets one of ports 64001 to 64099, which the package reserves.

## Runtimes

- **Uninstalling a preview runtime leaves its .NET runtime on disk.** A preview (a version with `-preview` or `-rc`)
  numbers its .NET runtime apart from its ASP.NET Core, and the uninstall removes only the ASP.NET Core part. Those
  files stay until the package is uninstalled; stable versions are not affected
  ([Runtime Versions](Runtime-Versions)).

## Installation, upgrade and uninstall

- **A program that takes port 64000 while the package is stopped keeps the package from starting**, unless it runs
  under the package's own account, as a hosted application does: the start then stops it, and the package's
  `service.log` names it. Otherwise Package Center reports the failed start, and its message names the port. Free the
  port, then start the package again. An upgrade or a new installation stops it the same way when it runs under the
  package's account, and refuses otherwise.
- **An upgrade from version 0.8.6 or older starts from scratch**: the website list, the runtimes installed from
  the interface and the logs are not carried over. Note your sites' settings before upgrading
  ([Installation and Upgrade](Installation-and-Upgrade#upgrade)).
- **Uninstalling leaves the sites' reverse-proxy rules in DSM.** Delete the sites before uninstalling, or remove the
  rules, described `ADWH - <site name>`, under **Control Panel > Login Portal > Advanced > Reverse Proxy**. A site
  added again at the same host name, protocol and public port takes its rule back.

## Security

- **A hosted site runs with the interface's rights.** Sites run under the same account as the interface: DSM gives
  every file of a package to the package's account and offers nothing to separate a site from it. A compromised site
  could replace the interface's files, or stop the interface while the package runs and show its own sign-in page in
  its place, and it can read the other sites' memory and settings, environment variables included. Since version
  0.9.0 the interface no longer passes your DSM session on to whatever answers in its place, and a start, an
  upgrade or an installation of the package stops a site's program found on the interface's port; since 0.8.6 no site can read the running interface's
  memory. **Host only applications you would trust with a DSM administrator account.**
- **DSM's Auto Block never blocks someone guessing passwords through the package**: DSM sees every sign-in come from
  the NAS itself, so the package's own limit, five attempts a minute and twenty failed attempts an hour per address,
  is the only brake on an address. After five failed attempts, DSM's Account Protection refuses the account to browsers that never
  signed in through the package, for 30 minutes by default; a browser that signed in before keeps signing in.
- **Twenty failed sign-ins in an hour block an address for up to an hour**, whoever made them. Administrators who
  reach the NAS through one shared address, behind a proxy or a router's NAT for instance, are all blocked by twenty
  wrong passwords from any of them, or from anyone else behind it. A successful sign-in counts for nothing.

## Interface

- **The interface needs WebSockets.** It talks to the package over a WebSocket, through DSM's own web server, and has
  no fallback: a proxy, firewall or network that blocks WebSockets between your browser and the NAS keeps it from
  working. Since version 0.9.0.
- **Error messages can be technical**, and in English whatever the interface's language, when an operation fails in a
  way the interface does not expect.

## Platforms

- ARMv7 and ARMv8 packages are built, but only x86_64 has been tested.
- No release has been published: the package is built from source ([Installation and Upgrade](Installation-and-Upgrade)).
