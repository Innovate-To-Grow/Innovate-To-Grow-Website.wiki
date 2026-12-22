# Microsoft Graph: renew the certificate and run the access checks

> Install a renewed Microsoft Graph certificate, download its public file, run the access check and read its evidence, check the granted permissions, roll back, and see the emergency removal, all against a local stand-in for Microsoft.

**Section:** Site Settings & System Intelligence · **Where:** Site Settings → Service Credentials → Microsoft Graph · **Length:** 3:01

## Watch

[![Microsoft Graph: renew the certificate and run the access checks – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/graph-certificate-and-access-checks-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/graph-certificate-and-access-checks.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/graph-certificate-and-access-checks.mp4)** (MP4, 8.77 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/graph-certificate-and-access-checks.mp4](videos/graph-certificate-and-access-checks.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Under **Site Settings**, click **Service Credentials**, then the **Microsoft Graph** tab, and open the connection.
2. The **Certificate** panel shows the certificate the site signs in with: its thumbprint, its owner and its end date.
3. In this demo, Microsoft is a local stand-in with an invented tenant, app and certificates, so every answer Microsoft gives on this page, such as **Entra check: Token issued**, is a sample answer. With your real tenant the page shows what Microsoft really answered.
4. Your IT office registers the renewed certificate on the app in Microsoft first. Then click **Install certificate**.
5. If the certificate is not registered on the app yet, **Test and install certificate** is refused and nothing changes: the site tests the new key with Microsoft first.
6. Choose the certificate file and the private key file, and click **Test and install certificate**.
7. The new certificate is now current, and the old one stays below as the previous certificate.
8. **Download .cer** saves the public part of the certificate, which you can send to your IT office.
9. Click **Run access check**, read what it will do, and click **Run access check** again to confirm. It can take a little while.
10. The access check page records the verdict, **Matches the approval**: the mailbox restriction holds, and the token has no role beyond the approval.
11. Every probe is listed with its result: the allowed mailbox passed, and the mailbox that must stay out of reach was refused each time.
12. Back on the connection, click **Check permissions**. It reads the roles in the token and sends no mail.
13. To go back to the previous certificate, click **Roll back to previous**, then **Test and roll back**.
14. **Remove (emergency)** deletes both certificates, and Microsoft Graph stops at once. Give a reason, type `REMOVE`, and click **Remove certificates**. Use it only if a key may have leaked.

## Tips

- Microsoft Graph signs in with a certificate, never with a password. The site keeps the private key in its credential store and never shows it again; the panel shows only public details: thumbprint, owner and dates.
- Compare the SHA-1 thumbprint on the panel with the one Microsoft lists for the app under Certificates and secrets. They must be the same.
- The site tests a new certificate with Microsoft before it changes anything. If Microsoft refuses, you see why and nothing changes: ask the IT office to register the certificate on the app first.
- Install keeps the old certificate as the previous one, so Roll back to previous is one click. Microsoft must still accept the old certificate for the roll back to work.
- After the IT office changes anything in Microsoft, wait before you run the access check: Microsoft says access policy changes can take more than an hour to apply.
- The Graph Access Checks tab keeps every run, read-only, so you can show the evidence later.

## Warnings

- Remove (emergency) stops Microsoft Graph at once. If Graph is the way the site sends email, email fails until a certificate is installed again. Use it only when a key may have leaked, and also ask the IT office to remove the certificate from the Microsoft app.
- Upload a private key only on the Install certificate page. Never paste it into chat, email or a ticket.

## What the demo could not show

- In this demo Microsoft is a local stand-in: a small server on the same computer, with an invented tenant, an invented app and throw-away certificates made for the demo. It checks the certificate signature the way Microsoft does, but its answers, including the access check result and the granted roles, are sample answers. Nothing was sent to Microsoft. With your real tenant, the Entra check, the access check and the permission check show what Microsoft really answered.
- The demo keeps its private keys in a local scratch folder, the development-only credential store. A real site keeps them in AWS Secrets Manager, and the panel names the store.
- Download .cer saves a file through the browser, so the saved file does not appear in the video.
- Message Trace is not switched on in this demo, so the permission check reports it as not probed.

---
[← All admin video tutorials](Admin-Video-Tutorials)
