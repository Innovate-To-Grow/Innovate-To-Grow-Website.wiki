# Add a link in an email

> Put links in an email: a plain web address, a link on words, a personal sign-in link, and the unsubscribe link.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → a draft → Email Content · **Length:** 2:51

## Watch

[![Add a link in an email – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/add-a-link-in-an-email-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/add-a-link-in-an-email.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/add-a-link-in-an-email.mp4)** (MP4, 5.85 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/add-a-link-in-an-email.mp4](videos/add-a-link-in-an-email.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open Broadcast Campaigns and click the draft you want to edit.
2. In Plain Text format, type the full web address, starting with https, in Email Content.
3. Click Save and continue editing, type the confirmation word shown, and click Confirm Changing.
4. Click Preview Email. The address is now a link readers can click.
5. To put a link on words, go back to the campaign and switch the Email format to HTML.
6. Write the message in HTML. A link is written like this: <a href="address">words to click</a>.
7. For a personal sign-in link, use the tag {{login_link}} as the address of a link.
8. Check the Post-login destination, the Login link validity and Reusable login links settings.
9. Keep Include one-click unsubscribe switched on.
10. Save the campaign again: Save and continue editing, the confirmation word, Confirm Changing.
11. Now open Preview Email. Both links now sit on words. Here the sign-in link is only a placeholder; each reader gets their own when the email is sent. The unsubscribe link is in the footer.
12. That is all. In Plain Text, type the address, starting with https. For links on words, use HTML. And never forward a sign-in link.

## Tips

- In Plain Text, always start the address with https:// (or http://). An address that starts with www is not turned into a link.
- In Plain Text, an address that contains an ampersand (&) is cut at that character, so only the first part becomes a link. Use the HTML format for such addresses.
- In HTML, write only the message itself. The Innovate To Grow header with the logo and the footer are added for you.
- The tags first name, last name, full name and login link can be used in the subject and in the content. The list of tags is shown under the Subject field.
- On the live site, a message that contains a personal sign-in link carries only the footer's unsubscribe link; email programs do not get their own unsubscribe button for it.

## Warnings

- A personal sign-in link works like a password: anyone who has it can sign in as that person. Never forward an email that contains your own link.
- A person who has no member account gets a link to the sign-in page instead of a personal link.
- Check every link in the preview, and in a test email to yourself, before you send. A sent email cannot be corrected.

## What the demo could not show

- The preview shows the sign-in link as a placeholder. The real, personal links are created only when the email is sent.
- The preview always uses one example name. The demo replaces the example name the product ships with by a neutral one.

---
[← All admin video tutorials](Admin-Video-Tutorials)
