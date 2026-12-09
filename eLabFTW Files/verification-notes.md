# eLabFTW verification notes

| Check | Result |
| --- | --- |
| Request directly to the backend from the server | The backend responded with a redirect. |
| HTTPS request through Apache | The request reached eLabFTW and returned an HTTP 302 redirect. This test skipped client-side certificate verification. |
| Apache certificate hostname (OpenSSL) | The DNS name on the served certificate matched the hostname we requested. The certificate was self-signed. |
| HTTPS request with normal certificate verification | The client connected, then curl returned error 60 because it did not trust the self-signed certificate. |
| Access from other devices | We were able to reach the login page from multiple devices on the campus network. A test from a home network timed out. |

The certificate we inspected on the backend covered localhost and loopback addresses. It was separate from the certificate Apache presented to visitors. The campus devices reached the login page but showed a certificate warning. The timeout from home did not establish the firewall policy, and we did not test VPN access or set up a trusted certificate and renewal process.

## Checking the reverse proxy

```bash
# example hostname and port; use the actual address in your own environment
curl -kI https://lab.example.org:8443/
```

I used this kind of HEAD request to check that Apache could reach the app without signing in. The response was `302 Found` with a redirect to the eLabFTW dashboard. The `-k` flag was only for testing the prototype: it skips client-side certificate verification. For a trusted deployment, repeat the check without `-k`.

The [Apache example](apache-proxy.example.conf) shows the separate TLS settings: the certificate Apache presents to the browser and the CA Apache uses to verify the backend. The example was not deployed to the campus server.

## Checking the certificate Apache served

These commands show the same checks with a placeholder hostname and port.

```bash
openssl s_client -connect lab.example.org:8443 -servername lab.example.org </dev/null 2>/dev/null |
  openssl x509 -noout -subject -issuer -ext subjectAltName

curl -Iv https://lab.example.org:8443/login.php
```

The first check showed that the name matched. The second ran without `-k` and showed why the normal HTTPS request failed on the test client: it did not trust the self-signed certificate.
