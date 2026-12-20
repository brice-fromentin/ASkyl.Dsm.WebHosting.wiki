When something fails, the [log archive](Logs) usually says why. This page covers what the interface shows first.

## The package

### Package Center cannot start the package

Package Center reports a failed start, with one of two messages:

- **Port 64000 is already used by another service**: another program took the port the package reserves for its
  interface. Free it, then start the package again. A program running under the package's own account, as a hosted
  application does, is stopped by the start instead, and named in the package's `service.log`, beside
  `application.log`.
- **The package's interface stopped while starting**: the reason is in the package's `application.log`, at
  `/var/packages/AskylWebHosting/var/logs/application.log`, which SSH reaches while the interface is down.

### The page says it is reconnecting

The page lost its connection to the package: the package is restarting or being upgraded, or the network dropped.
It reconnects on its own, or reloads itself onto the sign-in page once the package is back; sign in again. If it
keeps failing, check in Package Center that the package is running, then reload the page. A network or proxy that
blocks WebSockets between your browser and the NAS keeps the interface from connecting at all: see
[Known Limitations](Known-Limitations).

## Signing in

### This connection is not secure

The page was opened over plain HTTP. Click **Open the secure version**, or open the address with `https://` and
DSM's HTTPS port yourself. The button uses DSM's HTTPS port as the NAS knows it: if your router publishes DSM on
another port, type the address instead. See [First Sign-In](First-Sign-In).

### DSM cannot be reached

The package signs you in through DSM. When it cannot reach DSM, the sign-in page shows its checks instead of the
form, and the first failed one says what to fix:

![The DSM connection diagnostic](images/dsm-diagnostic.png)

| Failed check | Usual cause |
|---|---|
| **DSM answers on its HTTPS port** | DSM is not running, or its HTTPS port changed: see **Control Panel > Login Portal > DSM** |
| **The connection to DSM is trusted** | Something other than DSM holds DSM's HTTPS port. Right after a change of that port, re-check in a moment |
| **The DSM API answers** | DSM is overloaded or hung, or the port serves something other than DSM itself |

**Re-check** runs the checks again, up to five times a minute. The form comes back as soon as they pass.

### Authentication failed

The login or the password is wrong. If the account uses 2-step verification, fill in the **OTP** field too.

### This application is restricted to DSM administrators

The account is valid but is not a member of DSM's *administrators* group. Sign in with an administrator account.

### Too many login attempts

Five attempts in a minute from one address is the limit. Wait a minute.

### Too many failed login attempts

Twenty failed sign-ins in an hour from one address block signing in from it for up to an hour. Failed attempts by
anyone sharing your address count too; a successful sign-in counts for nothing. Wait, or sign in from another address.
See [Known Limitations](Known-Limitations#security).

### The right password is refused after failed attempts

DSM's **Account Protection** may have locked the account for browsers it does not know: after five failed attempts,
it refuses the account to any browser that never signed in through the package, whoever made the attempts. A browser
that signed in before keeps signing in. The lock expires on its own, after 30 minutes with DSM's default settings,
and the account keeps working in DSM itself meanwhile. See [Known Limitations](Known-Limitations).

### The server did not answer

The interface's own server did not answer in time. Check in Package Center that the package is running, then try again.

## Websites

### The site stays Stopped, and Framework shows `-`

Press **Start** and read the message:

- *The package cannot read …*: DSM's `http` group has no access to the application's folder, as with sites created
  before version 0.8.2. **Edit** the site and save it: the dialog offers to grant the access, see
  [Hosting a Website, step 3](Hosting-a-Website#3-let-the-package-read-the-folder).
- *Application binary not found*: the path no longer points to the application's main `.dll`. **Edit** the site and
  select it again.

### Saving says the .NET version could not be read

The site is saved, but its folder holds no `runtimeconfig.json` beside the `.dll`, or that file names no framework,
as with a self-contained application. Copy the whole publish output of a framework-dependent build
([Hosting a Website, step 1](Hosting-a-Website#1-publish-your-application)), then **Edit** the site and save it.

### The site stays Stopped, and Framework shows a version

The runtime that version needs is probably missing, removed in [Runtime Versions](Runtime-Versions). Press
**Start**: if the message says *Requires .NET x, but this runtime is not installed*, install it from
[Runtime Versions](Runtime-Versions) and press **Start** again.

Otherwise the application itself fails at startup. Its console output is in the sites' log of the
[log archive](Logs), tagged with its process id.

### Start says the site is disabled

Its **Enabled** box is cleared, and a disabled site never starts. **Edit** the site, tick **Enabled**, then save.

### The site stopped by itself

The application ended without **Stop**. The package started it again after 5 seconds, up to 3 times within 10
minutes, then left it *Stopped*; refresh the list to see its state. The application log of the
[log archive](Logs) gives each exit code, and the sites' log what the application wrote before it ended.

### Saving says another site already has this name

Each site needs its own name. Type another one: the message goes once the name changes.

### The site is Running, but its address answers `502 Bad Gateway`

DSM's proxy reaches nothing on the site's internal port. Check that the application listens where the package tells
it to: it must not fix its own address or port ([Hosting a Website](Hosting-a-Website#1-publish-your-application)).

### The address does not answer at all, or the browser warns about the certificate

The request does not reach DSM, or DSM has no certificate for that host name. See
[Reverse Proxy](Reverse-Proxy#what-dsm-needs-from-you).

### Saving a site fails with "Failed to update reverse proxy"

Nothing was changed. Either another rule of DSM's reverse proxy already uses that host name, public port and
protocol, or the site's own rule was edited or removed in DSM: edit the site to the values the rule holds under
**Control Panel > Login Portal > Advanced > Reverse Proxy**, or delete the site and add it again. Before version 0.8.3,
changing the internal port, host name, protocol or public port of a site always failed this way.
