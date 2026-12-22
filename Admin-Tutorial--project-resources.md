# Project Resources

> Pull past projects from a Google Sheet into the site, read the site's own report, and see what a changed or broken sheet does. The sheet is a local stand-in in this demo.

**Section:** Events & Schedule · **Where:** Projects → Project Resources (Shared Links, Sync Logs) · **Length:** 2:55

## Watch

[![Project Resources – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/project-resources-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/project-resources.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/project-resources.mp4)** (MP4, 5.53 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/project-resources.mp4](videos/project-resources.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Projects**, click **Project Resources**.
2. The **Google Service Account** card shows the account the site reads Google with. Share the sheet with its email address; Viewer access is enough. Then click the name of the configuration.
3. **Google Sheet ID** is the part of the sheet's address after /d/. **Worksheet Name** is the tab that holds the rows.
4. This is the Google Sheet the pull reads: one row per team, with the column names in row one. In this demo it is a local stand-in with made-up sample rows; with your real account it is the sheet in your Google Drive.
5. Click **Pull Project Resources** at the top right. It reads the sheet right away.
6. The green line is the site's own report: how many projects it created, updated and deleted, and how many rows it skipped. The **Project Resources** card shows the count of the last run.
7. Open **Projects** and the **Semesters** tab to see the semesters the pull created. A pull publishes the semesters it creates.
8. Someone edits the sheet: a title is corrected, a team is removed and a team is added. In this demo a script makes these edits in the stand-in; in real use you or a colleague edit the sheet in Google Sheets.
9. After the sheet changes, click **Pull Project Resources** again.
10. The report now counts what changed: the new team is created, the corrected title is updated, and the removed team is deleted. Projects added by hand stay.
11. If someone renames the tab in the sheet, the next pull cannot find it.
12. The site shows the reason in red. Nothing is changed. Fix the worksheet name in the configuration, or rename the tab back.
13. Open the **Project Resource Sync Logs** tab. Every pull is listed with its type, result and counts. Click a failed line to read its error.
14. **Auto Sync** switches repeated pulls on or off and sets the minutes between them. Click **Save** to keep your choice.
15. The **Shared Links** tab lists project lists that members saved from the public Projects page. You can open or delete them.

## Tips

- Share the Google Sheet with the service account's email address, shown on the first card. Viewer access is enough.
- The Google Sheet ID is the part of the sheet's address after /d/. The worksheet name is the name of the tab that holds the rows, and it must match exactly.
- Each row needs a Year-Semester such as 2025-2 Fall (1 is Spring, 2 is Fall) and a Project Title. A pull skips other rows and counts them in the report.
- A pull creates a semester if it does not exist yet, and publishes it. A team is matched by Year-Semester, Class and Team#, so changing one of those in the sheet makes a new project.
- Fix a pulled project in the sheet, not in the admin: the next pull replaces it. A line in Shared Links is a list that a member saved from the public Projects page; staff can open or delete it.
- Project Resource Sync Logs is read only. Open a line to see its error text.

## Warnings

- A pull removes projects that an earlier pull created but that are no longer in the sheet. Projects added by hand or by a CSV file are never touched.
- Auto Sync only holds the settings. The repeating schedule is run outside the admin, by a command your web team schedules.

## What the demo could not show

- The Google Sheet in this video is a local stand-in on the demo computer, filled with made-up sample rows. No Google service was contacted. With your real Google account, the same pull reads your own spreadsheet and the numbers in the report are yours.
- The Google service account on the first card is made up for the demo. The real one is set up by an Admin under Service Credentials.
- The edits to the sheet (a corrected title, a removed team, an added team, a renamed tab) are made by a script in this demo, and the stand-in's page marks them as made by the demo. In real use you or a colleague edit the sheet in Google Sheets.
- Auto Sync was not run: its schedule is a command that runs outside the admin. The two Shared Links are sample entries made for this tutorial.

---
[← All admin video tutorials](Admin-Video-Tutorials)
