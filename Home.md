**ASkyl DSM Web Hosting** runs ASP.NET Core web applications on a Synology NAS. You publish your application into a
shared folder, declare it in the package's interface, and the package starts it, keeps it running and publishes it
under a host name through DSM's own reverse proxy.

![The list of hosted websites](images/home.png)

> **Beta software.** The package is under active development and no release has been published yet. Read
> [Known Limitations](Known-Limitations) before relying on it.

## What it does

- Starts, stops and restarts your ASP.NET Core applications, and starts them again when the NAS boots
- Creates the DSM reverse-proxy rule that publishes each application under its own host name, over HTTPS
- Installs and removes ASP.NET Core runtimes, downloaded from Microsoft, so each application finds the version it needs
- Collects its own logs, and what your applications write to their console, into one downloadable archive

## Requirements

- Synology DSM **7.2** or later
- An **x86_64**, **ARMv8** or **ARMv7** NAS. Only x86_64 has been tested so far
- A DSM **administrator** account: the interface refuses every other account
- Internet access from the NAS, to download ASP.NET Core runtimes

## Contents

| Page | What it covers |
|---|---|
| [Installation and Upgrade](Installation-and-Upgrade) | Installing the package, upgrading it, uninstalling it |
| [First Sign-In](First-Sign-In) | Opening the interface and signing in with your DSM account |
| [Hosting a Website](Hosting-a-Website) | Publishing an application, folder permissions, adding, editing and removing a site |
| [Runtime Versions](Runtime-Versions) | Checking and installing ASP.NET Core runtimes |
| [Reverse Proxy](Reverse-Proxy) | How each site is published under its host name, and what DSM needs for it |
| [Logs](Logs) | Downloading the log archive, and what it contains |
| [Troubleshooting](Troubleshooting) | The connection diagnostic, sign-in problems, sites that do not start |
| [Known Limitations](Known-Limitations) | What does not work yet, and how to work around it |

## Getting help

Report problems and ask questions in the [issue tracker](https://github.com/brice-fromentin/ASkyl.Dsm.WebHosting/issues).
Attach the [log archive](Logs) when something fails, after reading it: it describes your NAS.
