# Current projects and schedule

> Pull the event-day schedule from its Google Sheet and see what changes: the teams, the tracks, the winners and the sync log. The sheet is a local stand-in in this demo.

**Section:** Events & Schedule · **Where:** Events → Current Projects & Schedule · **Length:** 3:03

## Watch

[![Current projects and schedule – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/current-projects-and-schedule-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/current-projects-and-schedule.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/current-projects-and-schedule.mp4)** (MP4, 7.41 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/current-projects-and-schedule.mp4](videos/current-projects-and-schedule.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Events**, click **Current Projects & Schedule**.
2. The **Current Schedule** card shows which event the website is showing and how many teams are presenting. The **Google Service Account** card shows the Google account the site reads the sheet with.
3. Scroll down. **Winners** lists the winning team of each track. **Current Projects** lists the teams that are presenting, and **Non-Presenting Projects** lists the ones that are not.
4. The schedule is kept in a Google Sheet with two tabs: **Tracks** (each track with its room, topic and winner) and **Projects** (every team, with its track and order). In this demo the sheet is a local stand-in with made-up sample rows; with your real account it is the sheet in your Google Drive.
5. Click **Pull Current Projects & Schedule** at the top right. It reads the sheet right away and replaces the schedule's tracks and teams with what the sheet holds.
6. The green line is the site's own report: how many sections, tracks and slots it built, and how many slots matched no team. The **Current Schedule** card shows the new count of presenting teams.
7. Scroll down. The new team and the team that moved are in the **Current Projects** list now, and **Non-Presenting Projects** holds one team fewer.
8. Open the **Current Projects (synced)** tab. Each row is one team; **Is presenting** shows whether it is on the schedule. Changes made in the sheet show here after a pull.
9. Open **Schedule Sync Logs** to see every read of the sheet: when it ran, whether it worked, and how many sections, tracks and slots it created. Errors show here too.
10. Go back to the list and click the event name to open that schedule's settings.
11. **Google Sheet Source** holds the ID of the sheet and the numbers (GIDs) of its two tabs: Tracks and Projects. Share the sheet with the service account so the pull can read it.
12. **Agenda items** are the Expo and Awards lines of the day. They do not come from the sheet, so you edit them here.
13. On the main page, **Auto Sync** stores how often the site should read the sheet by itself. Tick **Enabled**, choose the minutes in **Interval**, and click **Save**. The repeating run is scheduled outside the admin.

## Tips

- Keep one schedule Active. The website shows the Active schedule, and older events can stay in the list as an archive.
- The Pull button at the top reads the Active schedule. A schedule's row menu has Sync from Google Sheets to read any other schedule from its own sheet.
- A team whose Track cell holds a season in brackets, such as (Spring), is listed as not presenting. A team needs a track number and an order to be on the schedule.
- Agenda items do not come from the sheet. Edit them in the schedule's settings, and a pull never replaces them.
- Auto Sync only stores how often the site should read the sheet. Use the Interval box to choose the minutes, then click Save in the Auto Sync card.
- The Current Projects (synced) list has an Is presenting switch for each team. Click Save at the bottom of that list after you change a switch.

## Warnings

- Pulling from the Google Sheet replaces the tracks, time slots and teams in the admin with what the sheet contains, so a change made in the admin, such as an Is presenting switch, is lost at the next pull. Make those changes in the sheet.
- Only one schedule can be Active at a time. The website shows the Active one.

## What the demo could not show

- The Google Sheet in this video is a local stand-in on the demo computer, filled with made-up sample rows. No Google service was contacted. With your real Google account, the same pull reads your own spreadsheet, and the teams, tracks and numbers are yours.
- The Google service account on the first card is made up for the demo. The Open Google Sheet button in a schedule's settings points at Google, so it is not clicked here.
- Auto Sync was saved but not run: its repeating schedule is a command that runs outside the admin. The two older lines in Schedule Sync Logs were made when the demo was set up, from sample rows.
- Winners and the Winners display page have their own tutorial.

---
[← All admin video tutorials](Admin-Video-Tutorials)
