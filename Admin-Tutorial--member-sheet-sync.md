# Member Sheet Sync settings and logs

> Set up Member Sheet Sync, copy the member list into a Google Sheet from the Members list, read the site's report and the sheet, and check the Sync Logs. The sheet is a local stand-in in this demo.

**Section:** Members · **Where:** Members & Authentication → Members → Member Sheet Sync / Sync Logs tabs · **Length:** 2:09

## Watch

[![Member Sheet Sync settings and logs – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/member-sheet-sync-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/member-sheet-sync.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/member-sheet-sync.mp4)** (MP4, 3.96 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/member-sheet-sync.mp4](videos/member-sheet-sync.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Members** and click the **Member Sheet Sync** tab.
2. Click **Add Member Sheet Sync Config**.
3. **Enabled** turns the sync on. **Auto Sync** copies each change as it happens. **Google Sheet ID** is the long code in the sheet's web address. **Worksheet GID** picks the tab; blank means the first one.
4. Type the Google Sheet ID, tick **Enabled**, and click **Save**.
5. Type **Member Sheet Sync Config** and click **Confirm Adding**.
6. Tick a member, choose **Sync ALL members to Google Sheet**, and click **Run**. It always copies every member, whichever you tick.
7. The sheet now holds one row per member: name, email, phone, organization and dates, under a header row. In this demo the sheet is a local stand-in with the made-up demo members; with your real account it is your own Google Sheet.
8. Click the **Sync Logs** tab to see every sync attempt: its time, type, status, rows written and error.

## Tips

- Only one setting can be enabled at a time. Saving an enabled setting turns the others off.
- The Google Sheet ID is the long code in the sheet's web address, between /d/ and the next slash.
- Leave Worksheet GID blank to write to the first tab of the sheet. A GID that is not in the spreadsheet stops the sync with the message Worksheet GID not found in the spreadsheet.
- Auto Sync sends each change to the sheet in the background, about fifteen seconds after it. Sync ALL members, from the Members list, copies every member at once.
- The Google account used for the sync is set by an Admin under Site Settings, in Service Credentials. Share the sheet with that account's email address as an editor.

## Warnings

- The sheet receives the members' names, emails and phone numbers. Share the Google Sheet only with people who may see them.
- Every sync clears the whole tab and writes the header and all members again. Anything typed into that tab is lost, so keep your own notes in another tab.

## What the demo could not show

- The Google Sheet in this video is a local stand-in on the demo computer, filled by the site with the made-up demo members. No Google service was contacted. With your real Google account, the sync writes your real member list into your own spreadsheet.
- The Google service account is made up for the demo. The sheet ID is the stand-in's name, not a long Google code.
- Auto Sync was not switched on, so it was not shown running. A failed sync was not shown either: it stays in Sync Logs with its error.

---
[← All admin video tutorials](Admin-Video-Tutorials)
