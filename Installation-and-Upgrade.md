The package installs through DSM's Package Center, from a `.spk` file.

## Get the package

No release has been published yet, so the package has to be built from the source code. On a Linux or macOS
machine with the .NET 10 SDK, `curl`, `tar`, `jq`, `awk` and `pigz`, from a clone of the repository:

```bash
git clone https://github.com/brice-fromentin/ASkyl.Dsm.WebHosting.git
cd ASkyl.Dsm.WebHosting
./src/scripts/build-spk.sh
```

The package lands in `dist/`.

The package holds the ASP.NET Core runtime for all three supported processors, and installs only the one your NAS
needs.

## Install

1. In DSM, open **Package Center** and click **Manual Install**.
2. Click **Browse**, select the `.spk` file, then **Next**.
3. DSM warns that the package comes from a third-party publisher: confirm to continue.
4. Accept the license agreement, then click **Next** and **Done**.

![Package Center's Manual Install dialog](images/pkg-manual-install.png)

Package Center starts the package when the installation ends. Its interface then appears in DSM's main menu as
**ASkyl Web Hosting**, for administrators only. Continue with [First Sign-In](First-Sign-In).

The package reserves TCP ports **64000 to 64099** on the NAS: its interface uses 64000, on the NAS itself only, and
each site gets one of the others. The installation, an upgrade and a start stop with a message if another service
already uses port 64000. DSM then refuses any reverse-proxy rule of its own listening on that range.

## Upgrade

Install the newer `.spk` the same way, through **Manual Install**: Package Center recognises the installed package
and upgrades it. Your website list, the runtimes you installed from the interface and the logs are kept, and the
sites marked **Enabled** and **Auto start** start again.

**An upgrade from version 0.8.6 or older starts from scratch.** Since 0.9.0 the package keeps its state in DSM's
own folder for package data, and nothing is carried over from the older place: the website list, the runtimes
installed from the interface and the logs of the older version are gone after the upgrade. Before you upgrade from
0.8.6 or older:

- **Note each site's settings** (open it with **Edit**), to add it again afterwards. Its reverse-proxy rule stays in
  DSM, its host name answering `502 Bad Gateway` meanwhile, and a site added again at the same host name, protocol and
  public port takes it back.
- **Download the logs** if you may need them ([Logs](Logs)).

A page of the interface left open during the upgrade shows that it is reconnecting, then reloads itself onto the
sign-in page: sign in again. A restart of the package does the same.

Package Center refuses to install an older version over a newer one. To go back, uninstall first.

## Uninstall

**Delete your sites in the interface before you uninstall** ([Hosting a Website](Hosting-a-Website)). Deleting a
site removes the reverse-proxy rule the package created for it in DSM; uninstalling does not, and the rules then
stay in DSM, answering `502 Bad Gateway`, until you remove them under
**Control Panel > Login Portal > Advanced > Reverse Proxy**.

Then uninstall from **Package Center**. It removes the website list, the runtimes installed from the interface and
the logs: download the logs first if you may need them ([Logs](Logs)). Your applications' files, in your shared
folders, are never touched.
