# eLabFTW investigation log

The goal was to make the electronic lab notebook reachable over HTTPS without replacing the existing service.

1. I set up a separate copy of eLabFTW on AWS to test how a reverse proxy would work. This let me practice without making changes to the campus server.
2. On the campus server, I found that eLabFTW was already running and was only listening locally. I checked that it responded directly before putting Apache in front of it.
3. While we waited for guidance on a trusted certificate, I got approval to set up a prototype. I installed Apache and configured it to take HTTPS requests on the server's network interface and forward them to eLabFTW. I also configured Apache to check the certificate presented by the backend.
4. I tested the same application through Apache. Getting the application's redirect back showed me that the request made it through the proxy. We then checked whether the login page could be reached from other devices.

5. I checked the certificate Apache served with OpenSSL and confirmed that its DNS name matched the server hostname. I then reran curl without skipping verification. It connected, but rejected the self-signed certificate.

See [verification notes](verification-notes.md) for which checks passed and what we did not verify.
