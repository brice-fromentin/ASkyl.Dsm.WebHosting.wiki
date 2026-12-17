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
and upgrades it. Your website list is kept, so are the runtimes you installed from the interface (since version
0.8.4), and the sites marked **Enabled** and **Auto start** start again. If those runtimes cannot be copied aside
during the upgrade, Package Center refuses it with a message and the installed version keeps running: the reason is
in the package's `install.log`. The copy needs free space on the volume: about 100 to 120 MB for the runtime the
package brings, plus the ones you installed.

Before you upgrade:

- **Download the logs** if you may need them ([Logs](Logs)): an upgrade deletes them.

A page of the interface left open during the upgrade shows that it is reconnecting, then reloads itself onto the
sign-in page: sign in again. A restart of the package does the same.

After an upgrade from a version older than 0.8.6, open each site and save it once: its reverse-proxy rule then gets the
WebSocket headers ([Reverse Proxy](Reverse-Proxy)).

Package Center refuses to install an older version over a newer one. To go back, uninstall first.

## Uninstall

**Delete your sites in the interface before you uninstall** ([Hosting a Website](Hosting-a-Website)). Deleting a
site removes the reverse-proxy rule the package created for it in DSM; uninstalling does not, and the rules then
stay in DSM, answering `502 Bad Gateway`, until you remove them under
**Control Panel > Login Portal > Advanced > Reverse Proxy**.

Then uninstall from **Package Center**. Your applications' files, in your shared folders, are never touched.
