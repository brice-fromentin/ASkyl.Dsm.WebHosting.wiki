Your applications listen on internal ports, on the NAS only. Visitors reach them through DSM's own reverse proxy,
which the package configures for you: one rule per site, created when you add the site and removed when you
delete it.

## What the package creates

Each rule appears in DSM under **Control Panel > Login Portal > Advanced > Reverse Proxy**, described as
`ADWH - <site name>`:

| | Taken from the site's settings |
|---|---|
| **Source** | **Protocol**, **Hostname** and **Public port**, and **Enable HSTS** |
| **Destination** | `http://localhost:<Internal Port>` |

For the site in [Hosting a Website](Hosting-a-Website), a visitor opening `https://blog.example.com` reaches DSM on
port 443, and DSM forwards the request to the application on port 64001.

**Leave their Source, Destination and description to the package.** It finds a site's rule by its host name, ports
and protocol, among the rules described `ADWH - …`: a rule whose Source or Destination was edited in DSM is one the
package can no longer find, to update or to delete, until the site is edited to the same values, and a rule described
otherwise is never its own. A rule you create in DSM yourself is therefore never changed or deleted by the package.
Custom headers and the access control profile set in DSM are kept when the package updates the rule.

## What DSM needs from you

The package creates the rule. Publishing a host name on the Internet takes the rest of the usual chain, which is
DSM's and your network's:

- **DNS**: the host name must resolve to your NAS, or to your router for visitors outside your network.
- **Router**: the public port, 443 for instance, must be forwarded to the NAS.
- **Certificate**: for HTTPS, DSM presents the certificate it assigns to that host name, under
  **Control Panel > Security > Certificate**. Without one that covers the name, browsers warn your visitors.
  The package does not manage certificates yet.

## Inside your application

DSM's proxy sits in front of your application, which therefore sees every request coming from the NAS itself, over
HTTP. DSM passes the original request along in the `Host`, `X-Forwarded-For`, `X-Forwarded-Proto` and `X-Real-IP`
headers. If your application needs the visitor's address or the original scheme, enable ASP.NET Core's forwarded
headers middleware:

```csharp
app.UseForwardedHeaders(new ForwardedHeadersOptions
{
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});
```

The proxy reaches your application from the loopback address, which ASP.NET Core trusts by default.

**WebSockets.** Since version 0.8.6 the rule carries DSM's WebSocket headers, as **Custom Header > Create >
WebSocket** adds them, so an application that uses WebSockets, such as SignalR or Blazor Server, gets them through. A
rule created by an earlier version gets them the next time its site is saved in the package: open each such site and
save it once. A pair removed in DSM comes back at the next save.
