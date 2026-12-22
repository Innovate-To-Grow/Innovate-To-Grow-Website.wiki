# Clean up emails and phone numbers in bulk

> Change several addresses or numbers at once from the Emails and Phones lists, and tidy every phone number into one format with Normalize Phones.

**Section:** Members · **Where:** Members & Authentication → Emails & Phones → Emails / Phones · **Length:** 3:19

## Watch

[![Clean up emails and phone numbers in bulk – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/clean-up-emails-and-phones-in-bulk-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/clean-up-emails-and-phones-in-bulk.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/clean-up-emails-and-phones-in-bulk.mp4)** (MP4, 8.89 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/clean-up-emails-and-phones-in-bulk.mp4](videos/clean-up-emails-and-phones-in-bulk.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Click **Emails & Phones** in the menu.
2. To change a switch in place, flip it and click **Save** at the bottom of the list.
3. Tick the addresses, choose **Mark selected emails as verified** in the action menu, and click **Run**.
4. Type **Contact Email** and click **Confirm Action**.
5. To stop sign-in with an address, tick it, choose **Mark selected emails as unverified**, run it, and confirm. The Subscribed switch is not changed.
6. **Toggle subscription status** flips the Subscribed switch of every ticked address.
7. To make an address the primary one, tick exactly one address that belongs to a member, choose **Make selected email primary**, and confirm.
8. To delete an address, tick it, choose **Delete selected Contact Emails**, and confirm. Deleting cannot be undone.
9. Click the **Phones** tab. Tick a number, choose **Mark selected phones as unverified**, run it, and type **Contact Phone** to confirm.
10. To bring every number into one format, click **Normalize Phones** at the top right of the Phones list.
11. The preview counts what would change. Nothing is saved yet.
12. Click **Confirm & Apply**. No confirmation word is asked: the duplicates are deleted and the registration phone numbers are rewritten.

## Tips

- The Verified and Subscribed switches in the Emails list, and the Subscribed switch in the Phones list, are saved with the Save button at the bottom of the list. Unlike the actions, they ask for no confirmation word.
- Every action in the menu asks you to type the name of the record, Contact Email or Contact Phone, before it runs.
- Make selected email primary works on one address at a time, and the address must belong to a member. It does the same as Switch primary email on the member page.
- Mark selected emails as unverified stops sign-in with an address. It does not touch the Subscribed switch, which decides whether mail is sent.
- Click an address or a number to open its own page, where you can change it or link an unlinked one to a member.
- Normalize Phones keeps the oldest row of each duplicate number and deletes the newer ones.

## Warnings

- Mark an address verified only when you are sure it belongs to that person: a verified address can be used to sign in.
- Toggle subscription status flips every ticked address, so it also switches on the ones that were off. Tick only addresses in the same state.
- Deleting an address or a phone number is permanent.
- Confirm & Apply on the Normalize Phones preview asks for no confirmation word. It deletes the duplicate phone numbers and rewrites the phone numbers saved on event registrations.

## What the demo could not show

- A phone number can only be verified by a code sent by text message, which needs a real text message service, so it cannot be shown here. For the same reason the Phones list has no Mark verified action.

---
[← All admin video tutorials](Admin-Video-Tutorials)
