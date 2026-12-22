# Project Resources

> Tour the page that pulls past projects from a Google Sheet: the connection card, auto sync, shared links and the sync logs.

**Section:** Events & Schedule · **Where:** Projects → Project Resources (Shared Links, Sync Logs) · **Length:** 2:11

## Watch

[![Project Resources – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/project-resources-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/project-resources.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/project-resources.mp4)** (MP4, 3.67 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/project-resources.mp4](videos/project-resources.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Projects**, click **Project Resources**.
2. The **Google Service Account** card says whether the site is connected to Google. **Configure** opens the Google settings.
3. The **Project Resources** card names the sheet configuration and shows how many projects the last pull handled.
4. **Auto Sync** switches repeated pulls on or off and sets the minutes between them. Click **Save** to keep your choice.
5. Click the name of the configuration. **Google Sheet ID** is the part of the sheet's address after /d/, and **Worksheet Name** is the tab that holds the rows.
6. **Sync Status** shows when the last pull ran, how many projects it handled and any error. Leave without saving to go back to **Project Resources**.
7. **Pull Project Resources** at the top right reads the sheet right away. It adds new projects, updates changed ones and removes pulled projects that are missing from the sheet. Projects added by hand or by CSV stay.
8. The **Shared Links** tab lists project lists that members shared from the public Projects page. You can open or delete them.
9. The **Project Resource Sync Logs** tab lists every pull with its type, its result and how many projects it created, updated or deleted.
10. Click a failed line to read its error.

## Tips

- Share the Google Sheet with the service account's email address. Viewer access is enough.
- The Google Sheet ID is the part of the sheet's address after /d/. The worksheet name is the name of the tab that holds the rows.
- A pull creates a semester if it does not exist yet, and publishes it. Projects it creates from the sheet are replaced or removed by the next pull, so edit them in the sheet.
- A line in Shared Links is a list that a member saved from the public Projects page. Staff can open or delete it, not edit it.
- Project Resource Sync Logs is read only. Open a line to see its error text.

## Warnings

- A pull removes projects that an earlier pull created but that are no longer in the sheet. Projects added by hand or by a CSV file are never touched.
- Auto Sync only holds the settings. The repeating schedule is run outside the admin.

## What the demo could not show

- This practice site has no Google connection, so Pull Project Resources and Auto Sync were not run.
- The configuration, its figures, the two shared links and the two log lines are sample entries made for this tutorial.

---
[← All admin video tutorials](Admin-Video-Tutorials)
