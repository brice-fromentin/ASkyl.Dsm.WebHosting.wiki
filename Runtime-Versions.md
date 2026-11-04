Each hosted application needs the ASP.NET Core runtime of the .NET version it targets: an application built for
.NET 9 needs a 9.0 runtime, whatever newer version is installed. The package brings ASP.NET Core 10 and installs
others on demand. These runtimes belong to the package: they are not installed system-wide on the NAS.

## See what is installed

**.NET Version**, in the toolbar, lists the runtimes the package has.

![The installed runtimes](images/dotnet-versions.png)

## Install or remove a version

**ASP.NET Online** lists every ASP.NET Core release Microsoft publishes. The NAS needs Internet access for it:
without, the dialog reports that the .NET release service could not be reached.

![The ASP.NET Online dialog, with a release selected](images/aspnet-online.png)

1. Pick the **Channel**, the .NET version your application targets. *LTS* marks the long-term support versions.
2. Select a release: the newest of the channel is at the top. **Installed** ticks the releases already there, and
   **Security** marks the releases that fix vulnerabilities.
3. Click **Install** *version*. The button reads **Uninstall** *version* when the selected release is installed.

A channel needs only one installed release: take its newest, and install a newer one when it comes out.

Two safeguards and one warning:

- The last installed release of the package's own channel, 10.0, cannot be removed: the interface runs on it.
  The attempt ends with *The operation failed*, and the log says why.
- A site whose version you remove cannot start again until a release of that channel is installed.
- **A package upgrade removes the runtimes installed here** ([Known Limitations](Known-Limitations)). After an
  upgrade, install them again, then **Start** the sites that need them.

When you add a site whose version is missing, the interface offers to open this dialog on the right channel. Once the
runtime is installed, press **Start** on the site: it is not started for you.
