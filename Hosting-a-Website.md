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

The package runs your applications under its own DSM account, a member of DSM's `http` group. Shared folders created
in DSM are closed to that group, so a new site's folder usually is too.

**The interface takes care of it.** When **Create** or **Update** finds that the package cannot read the application,
it asks before changing any permission:

![The question asked before any permission changes](images/grant-question.png)

**Yes** gives the `http` group the least the site needs, then saves the site:

- **Read** on the application's folder and everything in it;
- **passage only** (*Traverse folders/Execute files*, on that folder alone) on each folder above it, up to and
  including the shared folder. The group can go through them but never list or read them: nothing else in the shared
  folder becomes readable.

Each folder keeps the permissions it already had, and a folder that already holds its own entry for `http` is left as
it is. **No** changes nothing, and the dialog says what to grant by hand.

### When the interface does not ask

It refuses instead, with the steps to follow by hand, when no narrow grant fits:

- the `.dll` sits at the root of a shared folder: its folder is the share itself, and Read there would open all of it.
  Move the application into a folder of its own;
- the folder is in a home folder (`home`) or on a USB share, which DSM stores elsewhere than their path shows;
- the folder uses Linux permissions instead of DSM's, as files copied over SSH do: copy the application with File
  Station instead, into a folder created with File Station.

### Granting it by hand

In File Station, right-click a folder and choose **Properties** (for a shared folder, DSM opens *Edit Shared
Folder*), open **Permission** and click **Create**. Set **User or group** to `http` (*System default group for Web
services*) and **Type** to Allow, then:

1. On the application's folder: **Apply to** All, tick **Read**, then **Done** and **Save**.

   ![The http group granted Read in File Station's permission editor](images/fs-permission-editor.png)

2. On each folder above it, up to and including the shared folder: **Apply to** This folder, tick only
   **Traverse folders/Execute files**, then **Done** and **Save**.

## 4. Add the site

Click **Add** in the toolbar. The dialog opens on a reminder: a hosted site runs with the interface's rights, so host
only applications you would trust with a DSM administrator account ([Known Limitations](Known-Limitations#security)).

![The Add website dialog](images/site-dialog-blog.png)

| Field | What it does |
|---|---|
| **Name** | Shown in the list, and in the description of the site's rule in DSM. 1 to 100 characters, unique: a name another site has is refused under the field, before anything changes in DSM |
| **Application path** | The application's main `.dll`, chosen with **Browse…** in a browser of your shared folders |
| **Environment** | Given to the application as `ASPNETCORE_ENVIRONMENT`. `Production` by default |
| **Environment variables** | Optional, given to the application: one per line, as `NAME=value`. A blank line is skipped, a line without `=` gives the variable an empty value, and a name written twice keeps its last line. A name is up to 256 characters, a value up to 4096. `ASPNETCORE_URLS`, `URLS`, `DOTNET_URLS`, `ASPNETCORE_ENVIRONMENT`, `DOTNET_ENVIRONMENT` and any `Kestrel__Endpoints__…` setting are refused: the package sets the listening address and the environment itself |
| **Shutdown timeout (seconds)** | How long a site may take to finish its requests when it stops, from the interface or with the package. 10 to 120 |
| **Enabled** | Cleared, the site is stopped when you save, and never started, automatically or with **Start** |
| **Auto start** | Starts the site when it is created, and whenever the package starts: NAS boot, package upgrade. Greyed out while **Enabled** is cleared |
| **Hostname** | The public host name of the site, such as `blog.example.com` |
| **Protocol** | HTTPS (default) or HTTP, for visitors. Switching moves the public port between 443 and 80, unless you changed it |
| **Public port** | The port visitors use: 443 by default; 80, 443, or 1024 to 65535 except the package's 64000 to 64099 |
| **Enable HSTS** | Tells browsers to reach this host name over HTTPS only. On by default, greyed out over HTTP |

The site gets its internal port by itself, the first free one from 64001 to 64099, on the NAS only: the list shows
it once the site is saved, and so does the dialog when you edit the site. Under the reverse-proxy fields, the dialog
shows the address visitors will open.

The **Hostname**, **Protocol** and **Public port** fields become a rule in DSM's reverse proxy: see
[Reverse Proxy](Reverse-Proxy) for what DSM needs to serve it. Each site needs its own combination of the three: a
second site with the same host name, protocol and public port is refused.

**Browse…** opens the file browser: expand a shared folder, open the application's folder, select the `.dll`
and click **Select File**.

![Selecting the application's main dll](images/file-selection.png)

**Create** saves the site, creates its reverse-proxy rule in DSM, and starts it when **Enabled** and **Auto start** are
both ticked. The **Framework** column shows the .NET version the application targets. If that version is not
installed, the interface offers to install it: accept and install it, and when you close that dialog the site starts
as saving would have started it.

The package reads that version from the `runtimeconfig.json` file the publish output holds beside the `.dll`. When
the file is missing, or names no framework as with a self-contained application, saving warns that nothing checks the
runtime before a start: make sure the site starts.

## Manage your sites

![The list of hosted websites](images/home.png)

Select a site in the list, then:

| Button | What it does |
|---|---|
| **Edit** (or a double-click on the row) | Opens the same dialog. Changing the application path, the environment or the environment variables restarts the site; the internal port stays |
| **Delete** | Stops the site and removes its rule from DSM, after a confirmation. The application's files stay |
| ▷ **Start** / ☐ **Stop** | Starts or stops the selected site. **Start** refuses a site whose **Enabled** box is cleared, and says so |

The refresh button under the list reloads it: the list does not follow a site's state by itself.

A site whose application stops on its own, without **Stop**, is started again after 5 seconds, if it is enabled. After
3 such restarts within 10 minutes it stays *Stopped*, and the [log archive](Logs) says why: each stop is logged with
the application's exit code. A stop on purpose by the application itself counts the same way. Starting the site
yourself, with **Start**, an edit that restarts it or by enabling it, counts from zero again.

- **State** is *Running* while the application's process exists. It does not check that the application answers:
  open its address to be sure.
- **Framework** shows `-` when the package could not read the application's file: **Edit** the site and save it to
  be offered the access it needs (step 3). It also shows `-` when the version cannot be read from the application's
  `runtimeconfig.json` (step 4).

![The confirmation shown before a site is deleted](images/delete-confirmation.png)
