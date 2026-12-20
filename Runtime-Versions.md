Each hosted application needs the ASP.NET Core runtime of the .NET version it targets: an application built for
.NET 9 needs a 9.0 runtime, whatever newer version is installed, unless its `runtimeconfig.json` allows a newer one
(`rollForward`), or the site's `DOTNET_ROLL_FORWARD` variable does, which the package takes into account. The package brings ASP.NET Core 10 and installs
others on demand. These runtimes belong to the package: they are not installed system-wide on the NAS.

## See what is installed

**.NET Version**, in the toolbar, lists the runtimes the package has.

![The installed runtimes](images/dotnet-versions.png)

## Install or remove a version

**ASP.NET Online** lists every ASP.NET Core release Microsoft publishes. The NAS needs Internet access for it:
without, or when Microsoft's service does not answer within 20 seconds, the dialog reports that the .NET release
service could not be reached. Closing the dialog stops the wait.

![The ASP.NET Online dialog, with a release selected](images/aspnet-online.png)

1. Pick the **Channel**, the .NET version your application targets. *LTS* marks the long-term support versions.
2. Select a release: the newest of the channel is at the top. **Installed** ticks the releases already there, and
   **Security** marks the releases that fix vulnerabilities.
3. Click **Install** *version*. The button reads **Uninstall** *version* when the selected release is installed.

A channel needs only one installed release: take its newest, and install a newer one when it comes out.

Two safeguards:

- The last installed stable release of the package's own channel, 10.0, cannot be removed, even beside a preview of
  10.0: the interface needs it to start again, and a preview cannot run it. Nor can the release the interface runs on
  right now, even beside a newer one. Either attempt says the release is kept on purpose: once a newer release of the
  channel is installed and the package restarted, it can go.
- Removing the last stable release of a channel first names the sites that need it: they cannot start again until a
  release of that channel is installed.

A package upgrade keeps the runtimes installed here, except an upgrade from version 0.8.6 or older; uninstalling the
package removes them.

When you add or edit a site whose version is missing, the interface offers to open this dialog on the right channel.
When you close it, the site starts as saving would have started it: if it is **Enabled** and marked **Auto start**,
or was running before your edit. If the runtime is still missing, a message says so.
