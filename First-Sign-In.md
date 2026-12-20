The interface is a web page served by DSM itself, under the path `/adwh/`. You sign in with your DSM account.

## Open the interface

Either:

- open DSM's main menu and click **ASkyl Web Hosting**, or
- go to `https://<your-nas>:5001/adwh/`, where `5001` is DSM's HTTPS port
  (**Control Panel > Login Portal > DSM**).

**Use HTTPS.** Opened over plain HTTP, the page shows a warning instead of the sign-in form, with a button to the
secure version: without HTTPS the browser would not keep your session, and your DSM password would travel
unencrypted. If you open the menu entry from a DSM desktop reached over HTTP, the interface opens over HTTP too.

![The warning shown over plain HTTP](images/insecure-connection.png)

## Sign in

![The sign-in form](images/login.png)

- **Login** and **Password**: your DSM account. **Only administrators are accepted**: any other account gets
  *This application is restricted to DSM administrators.*
- **OTP**: the code from your authenticator app, if the account uses 2-step verification. Leave it empty otherwise.

After five attempts in a minute from one address, the form refuses further attempts until that minute is over:
*Too many login attempts*. After twenty failed attempts in an hour, signing in from that address is blocked for up to
an hour: *Too many failed login attempts*.

If the page shows **DSM cannot be reached** instead of the form, the package cannot talk to DSM: see
[Troubleshooting](Troubleshooting#dsm-cannot-be-reached).

## Language

The interface speaks English and French. Once you are signed in, it follows your DSM account's display language.
Before you sign in, after you sign out, and when your account's language is set to follow the system or the browser,
it follows DSM's system language, then your browser's.

The language is set when the page loads: signing in and signing out reload the page in the right one. A change of
your display language in DSM applies at your next sign-in. Each browser keeps its own: two administrators signed in
at once each see theirs.

## Sign out

**Logout**, at the right of the toolbar, also ends the session the package opened in DSM on your behalf, in every
tab of the browser. A session otherwise ends after 30 minutes without activity, or with your DSM session: the
interface checks it with DSM at least once a minute while you use it. Restarting or upgrading the package signs
everyone out.
