# Verify a member's phone by SMS code

> Send a verification code to a member's phone from the Phones list, type the code the member reads back to you, and see the number become verified.

**Section:** Members · **Where:** Members & Authentication → Emails & Phones → Phones tab · **Length:** 2:02

## Watch

[![Verify a member's phone by SMS code – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/verify-a-phone-by-sms-code-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/verify-a-phone-by-sms-code.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/verify-a-phone-by-sms-code.mp4)** (MP4, 3.35 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/verify-a-phone-by-sms-code.mp4](videos/verify-a-phone-by-sms-code.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In this demo the text-message service is a local stand-in: no real text message is sent, and the code is read from the stand-in's copy of the member's phone. With the real service, the code arrives on the member's own phone.
2. Open **Emails & Phones**, then click the **Phones** tab.
3. Search for the number. The **SMS sign-in** column says **Unverified**.
4. Open the number. Under **Status**, **SMS sign-in** says **Unverified**, and there is a link, **Verify by SMS code**.
5. Click **Verify by SMS code**.
6. Read the rule on this page: a number is verified only when the member shows they hold the phone. Never mark it verified on someone's word alone.
7. Talk to the member on a contact you already trust, then click **Send code to** followed by the number.
8. The code goes to that number only. The member reads it on their own phone; here the stand-in shows the text instead.
9. Type the code the member reads to you into **Code the member read to you**.
10. Click **Verify**. The page confirms the number can now be used to sign in with a texted code.
11. The status now reads **Verified · SMS sign-in on**.
12. Click **History** to see that a code was sent and that the number was verified, each with its time.

## Tips

- Verify a number only after you have spoken to the member in person, or on a contact you already trust. The page says a number is verified only when the member shows they hold the phone.
- A code goes to that number only, works for 10 minutes and allows 5 tries. A wrong or expired code does not verify the number: the page says so, and you can send a new code.
- If the member never gets the text, the number is probably wrong. Correct it with them (a changed number starts unverified) and send a new code.
- A member who can sign in by email can also verify the number themselves on their account page.
- The phone's History records that a code was sent and that the number was verified, with the time.

## Warnings

- Never mark a number verified on someone's word alone. A verified number can sign in to the member's account with a texted code.

## What the demo could not show

- The text-message service in this demo is a local stand-in on this computer: no real text message was sent. The code appears on the stand-in's copy of the member's phone. With the real service the code arrives on the member's own phone, and you only learn it when the member reads it to you.
- The stand-in always accepts this text. A wrong number, a phone that is switched off or a blocked number are not shown.
- Signing in with a texted code after verification is not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
