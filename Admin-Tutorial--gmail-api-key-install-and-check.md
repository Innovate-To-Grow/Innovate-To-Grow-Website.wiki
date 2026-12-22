# Gmail API: install a renewed key, run the access check, and remove the key in an emergency

> Install a renewed Google service-account key for the Gmail API, see Google refuse a wrong key, run the access check and read its evidence, and see the emergency removal, all against a local stand-in for Google.

**Section:** Site Settings & System Intelligence · **Where:** Site Settings → Service Credentials → Gmail API · **Length:** 3:13

## Watch

[![Gmail API: install a renewed key, run the access check, and remove the key in an emergency – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/gmail-api-key-install-and-check-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/gmail-api-key-install-and-check.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/gmail-api-key-install-and-check.mp4)** (MP4, 7.11 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/gmail-api-key-install-and-check.mp4](videos/gmail-api-key-install-and-check.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Under **Site Settings**, click **Service Credentials**, then the **Gmail API** tab, and open the connection.
2. The **Service-account key** panel shows the key in use: its key ID, the service account, the client ID, the project and when it was installed. It also shows whether the access check passed for this key, and which account on the allow-list is verified.
3. Google Cloud gives you a new key for the service account as a JSON file. Click **Install key**. The site tests the new key with Google first: it asks for a Gmail send token as the From address, and stores nothing unless Google agrees.
4. If you choose a key file that Google does not accept, for example one that was deleted in Google Cloud, **Test and install key** is refused and nothing changes.
5. The page says why Google refused the key, and that nothing was changed.
6. Choose the renewed key file, and click **Test and install key**.
7. Two messages confirm that the key is installed and that Google issued a token with it. The panel shows the new key ID, and says the access check is not passed for this key yet.
8. Installing a key clears the access check result, so click **Run access check**.
9. Leave both boxes ticked: one sends a probe email from each account to itself, the other checks that no broader permission was granted. Click **Run access check** and wait for the result.
10. The verdict says the key's access matches Gmail send for the allow-list, and the result is recorded as evidence. Each check is listed below.
11. Google issued a token for the account on the allow-list, refused every broader permission, and the probe email was sent.
12. Back on the configuration, the panel says the access check passed for this key and the account is verified.
13. If a key leaks, click **Remove key (emergency)**. The warning says to also delete the key in Google Cloud, and the delegation in the Workspace Admin console.
14. Type `REMOVE`, give a reason, tick **Also switch email delivery to AWS SES**, and click **Remove key**.
15. The key is removed and the configuration is inactive. The page says email delivery now uses AWS SES. Ask your IT office to delete the key in Google Cloud and remove the delegation.

## Tips

- The Service-account key panel shows public facts only: the key ID, the service account, the client ID, the project and when the key was installed. The private key stays in the credential store and is never shown again.
- The site tests a new key with Google before it changes anything. If Google refuses, you see why and nothing changes, so email keeps using the old key.
- Every install clears the access check result. Run the access check again before you rely on the new key.
- Installing a key in the Admin does not delete the old key in Google Cloud. Once the new key works, ask the IT office to delete the old one there.
- Keep both boxes ticked on the access check. Skipping the broader-scope check makes it not a complete validation, and nothing is recorded.
- The probe email goes from each account on the allow-list to itself. It counts against that account's daily sending limit and stays in its Sent folder.

## Warnings

- Remove key (emergency) makes the configuration inactive at once. If the site sends email through the Gmail API and you do not tick the AWS SES box, email fails until a key is installed again.
- Removing the key here does not delete it in Google. Also delete or disable the key in Google Cloud and remove the delegation in the Workspace Admin console. Tokens Google already issued stay valid for up to an hour.
- Upload a key file only on the Install key page, and delete the downloaded file afterwards. Never paste it into chat, email or a ticket.

## What the demo could not show

- In this demo Google is a local stand-in: a small server on the same computer, with an invented service account, an invented Workspace and throw-away keys made for the demo. It checks the key signature the way Google does, but its answers, including the issued tokens, the refused scopes and the probe email, are sample answers. Nothing was sent to Google. With your real Google account, the install message and the access check show what Google really answered.
- The two key files used in the video are made up. The renewed key is registered with the stand-in as a second key of the same invented service account, the way Google adds a key. The other file is not registered, as if it had been deleted in Google Cloud.
- The demo keeps its private keys in a local scratch folder, the development-only credential store, and the panel names it. A real site keeps them in AWS Secrets Manager, and the panel says so.
- Prepared before the recording, not shown in the video: the Gmail API connection with its one allow-list entry, the invented AWS SES keys, the key that is already in use at the start, the passed access check and verified account on the first panel, and the switch of the site's email to the Gmail API. The key was installed, the access check was run and email was switched with the product's own key installer, access check and email activation code, against a short-lived copy of the same local Google stand-in. Everything after the first screen of the video happens live.
- The switch to AWS SES in the last step only changes the site's email setting, after the product checks that AWS SES keys are saved. Those keys are invented, and no email was sent to Amazon.
- The probe email lands in a local mail catcher on this computer, which the video does not show. Creating or deleting keys in Google Cloud and authorizing the client ID in the Workspace Admin console happen outside the Admin and are not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
