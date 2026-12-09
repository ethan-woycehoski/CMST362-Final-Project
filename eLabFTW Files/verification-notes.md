# eLabFTW verification notes

| Check | Result |
| --- | --- |
| Request directly to the backend from the server | The backend responded with a redirect. |
| HTTPS request through Apache | The request reached eLabFTW and returned an HTTP 302 redirect. This test skipped client-side certificate verification. |
| Access from other devices | We were able to reach the login page from multiple devices on the campus network. A test from a home network timed out. |

The prototype used a development certificate. Reaching the login page showed that the proxy was working, but it did not show that browsers trusted the certificate. We did not verify VPN access or set up a trusted certificate and renewal process.

## Checking the reverse proxy

```bash
# example hostname and port; use the actual address in your own environment
curl -kI https://lab.example.org:8443/
```

I used this kind of HEAD request to check that Apache could reach the app without signing in. The response was `302 Found` with a redirect to the eLabFTW dashboard. The `-k` flag was only for testing the prototype: it skips client-side certificate verification. For a trusted deployment, repeat the check without `-k`.

The [Apache example](apache-proxy.example.conf) shows the separate TLS settings: the certificate Apache presents to the browser and the CA Apache uses to verify the backend. The example was not deployed to the campus server.
