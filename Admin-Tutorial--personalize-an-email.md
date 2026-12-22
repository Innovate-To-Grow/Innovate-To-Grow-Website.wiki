# Personalize an email

> Greet each reader by name and give each one a personal sign-in link, using the tags first name, last name, full name and login link.

**Section:** Campaigns & Email · **Where:** Broadcast Delivery → Broadcast Campaigns → + → Subject and Email Content · **Length:** 2:22

## Watch

[![Personalize an email – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/personalize-an-email-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/personalize-an-email.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/personalize-an-email.mp4)** (MP4, 4.22 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open Broadcast Campaigns and click the blue plus button.
2. Choose Manual Emails as the audience and type the addresses, one on each line.
3. The available tags are listed under the Subject field. Type the subject with the tag {{first_name}}.
4. Use the tags in the content in the same way: {{full_name}} for the whole name, {{login_link}} for a personal sign-in link.
5. Click Save and continue editing, type the confirmation word, and click Confirm Adding.
6. Click Preview Email. Every tag shows an example name, and the sign-in link is only a placeholder.
7. Click Proceed to Send. A notice tells you how many recipients have no member account.
8. Type the campaign name and click Confirm & Send.
9. The status page counts the three emails. Wait until it says Campaign Sent.
10. Each member receives the message with their own name and their own sign-in link.
11. An address without a member account gets empty name tags and a link to the sign-in page.
12. That is all. Type each tag exactly as listed, because a tag with a mistake is sent as typed. And never forward an email with a personal link.

## Tips

- The four tags are {{first_name}}, {{last_name}}, {{full_name}} and {{login_link}}. The list is shown under the Subject field.
- Tags work in the subject and in the content, in Plain Text and in HTML.
- Spaces inside the braces are fine: {{ first_name }} works too.
- Preview Email uses one example name for every tag. The real names appear only when the email is sent.
- Write a greeting that still reads well when a name is missing, for example a plain Hello, when the list may hold addresses without a member account.

## Warnings

- Type each tag exactly as listed. A tag with a typing mistake is not replaced, and readers see it as you typed it.
- An address without a member account gets empty name tags, and {{login_link}} becomes a link to the sign-in page. The confirm page tells you how many recipients are affected.
- A personal sign-in link works like a password. Anyone who has it can sign in as that person, so never forward such an email.

## What the demo could not show

- The inbox views in this tutorial are copies of the messages that the demo mail server received. On the live site, readers see them in their own mailboxes.
- In the demo, the sign-in link points to a local test address.
- The preview always uses one example name. The demo replaces the example name the product ships with by a neutral one.

---
[← All admin video tutorials](Admin-Video-Tutorials)
