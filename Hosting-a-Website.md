A hosted website is an ASP.NET Core application in one of your shared folders. The package starts it with the
ASP.NET Core runtime it needs, on an internal port, and DSM's reverse proxy publishes it under its host name.

## 1. Publish your application

Publish the application for the runtime, not as a self-contained executable:

```bash
dotnet publish -c Release -o ./publish
```

The package runs the application's main `.dll` with `dotnet`, and tells it where to listen through the standard
`ASPNETCORE_URLS` variable: `http://localhost:<internal port>`. Leave the listening address to that variable — an
address or port fixed in the application's own configuration overrides it, and the reverse proxy then reaches
nothing.

The application's .NET version must be installed on the NAS. The package brings ASP.NET Core 10; other versions
install from [Runtime Versions](Runtime-Versions), and the interface offers to do it when you add a site that needs one.

## 2. Copy it to a shared folder

Copy the publish output into a folder of its own on the NAS, with File Station for instance. The examples on this
page use `/data/websites/blog/`: a folder `websites` in a shared folder named `data`.

To replace a running application with a new version: **Stop** the site, copy the new files over the old ones,
then **Start** it again.

## 3. Let the package read the folder

The package runs your applications under its own DSM account, a member of DSM's `http` group. **That group must be
able to read the application's folder and every folder above it, shared folder included.** Shared folders
created in DSM are closed to it by default, and the interface does not open them yet
(see [Known Limitations](Known-Limitations)). Without it, the site is created but stays **Stopped**, with no version
in its **Framework** column.

Grant it once per shared folder, in File Station:

1. Right-click the shared folder in the left pane and choose **Properties**: DSM opens *Edit Shared Folder*. Open
   **Permission**, then click **Create**.
2. **User or group**: `http` (*System default group for Web services*). **Type**: Allow. **Apply to**: All.
3. Tick **Read**, then **Done**.

   ![The http group granted Read in File Station's permission editor](images/fs-permission-editor.png)

4. Check that `http` is listed with **Read**, then **Save**.

   ![The shared folder's permissions, with the http group added](images/fs-permission-list.png)

**Keep your sites in a shared folder of their own.** The `http` group then reads that folder and nothing else.
DSM's own web services, such as Web Station, run as that group too.

## 4. Add the site

Click **Add** in the toolbar.

![The Add Website dialog](images/site-dialog-blog.png)

| Field | What it does |
|---|---|
| **Name** | Shown in the list, and in the description of the site's rule in DSM. 1 to 100 characters, unique |
| **Application Path** | The application's main `.dll`. The folder button opens a browser of your shared folders |
| **Environment** | Given to the application as `ASPNETCORE_ENVIRONMENT`. `Production` by default |
| **Internal Port** | The port the application listens on, on the NAS only. 1024 to 65535, one per site, unused by anything else |
| **Shutdown Timeout (seconds)** | How long a site stopped from the interface may take to finish its requests. 10 to 120 |
| **Enabled** | Cleared, the site is stopped when you save, and never started automatically |
| **Auto Start** | Starts the site when it is created, and whenever the package starts: NAS boot, package upgrade |
| **Hostname** | The public host name of the site, such as `blog.example.com` |
| **Protocol** | HTTPS (default) or HTTP, for visitors |
| **Public Port** | The port visitors use: 443 by default; 80, 443, or 1024 to 65535 |
| **Enable HSTS** | Tells browsers to reach this host name over HTTPS only. On by default |

The **Hostname**, **Protocol** and **Public Port** fields become a rule in DSM's reverse proxy: see
[Reverse Proxy](Reverse-Proxy) for what DSM needs to serve it.

The folder button opens the file browser: expand a shared folder, open the application's folder, select the `.dll`
and click **Select File**.

![Selecting the application's main dll](images/file-selection.png)

**Create** saves the site, creates its reverse-proxy rule in DSM, and starts it when **Enabled** and **Auto Start** are
both ticked. The **Framework** column shows the .NET version the application targets. If that version is not
installed, the interface offers to install it: accept, install it, then press **Start**
([Known Limitations](Known-Limitations)).

## Manage your sites

![The list of hosted websites](images/home.png)

Select a site in the list, then:

| Button | What it does |
|---|---|
| **Edit** (or a double-click on the row) | Opens the same dialog. Changing the application path or the environment restarts the site |
| **Delete** | Stops the site and removes its rule from DSM, after a confirmation. The application's files stay |
| ▷ **Start** / ☐ **Stop** | Starts or stops the selected site |

The refresh button under the list reloads it.

- **State** is *Running* while the application's process exists. It does not check that the application answers:
  open its address to be sure.
- **Framework** shows `-` when the package could not read the application's file: check step 3.

**Changing the internal port, host name, protocol or public port of an existing site fails** for now, with a message
that the reverse proxy update failed; nothing is changed. Delete the site and add it again with the new values.

![The confirmation shown before a site is deleted](images/delete-confirmation.png)
