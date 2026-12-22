# Member Sheet Sync settings and logs

> See the Member Sheet Sync settings, start a sync from the Members list, and read the Sync Logs. The demo has no Google account, so the sync fails on purpose.

**Section:** Members · **Where:** Members & Authentication → Members → Member Sheet Sync / Sync Logs tabs · **Length:** 1:50

## Watch

[![Member Sheet Sync settings and logs – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/member-sheet-sync-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/member-sheet-sync.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/member-sheet-sync.mp4)** (MP4, 3.09 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/member-sheet-sync.mp4](videos/member-sheet-sync.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Members** and click the **Member Sheet Sync** tab.
2. Click **Add Member Sheet Sync Config**.
3. Type the Google Sheet ID, tick **Enabled**, and click **Save**.
4. Type **Member Sheet Sync Config** and click **Confirm Adding**.
5. Tick a member, choose **Sync ALL members to Google Sheet**, and click **Run**. It always copies every member.
6. Click the **Sync Logs** tab to see every sync attempt.

## Tips

- Only one setting can be enabled at a time. Saving an enabled setting turns the others off.
- The Google Sheet ID is the long code in the sheet's web address, between /d/ and the next slash.
- Leave Worksheet GID blank to write to the first tab of the sheet.
- Auto Sync sends each change in the background. Manual sync, from the Members list, copies every member at once.
- The Google account used for the sync is set by an Admin under Site Settings, in Service Credentials.

## Warnings

- The sheet receives the members' names, emails and phone numbers. Share the Google Sheet only with people who may see them.

## What the demo could not show

- Google cannot be reached from the demo and the demo has no Google service account. The settings and logs are real, but the sync fails on purpose, with the real message. A successful sync cannot be shown.
- The sheet ID in the video is a placeholder, not a real sheet.

---
[← All admin video tutorials](Admin-Video-Tutorials)
