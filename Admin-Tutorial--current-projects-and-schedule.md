# Current projects and schedule

> See where the event-day schedule comes from: the teams, the tracks, the agenda and the Google Sheet behind them.

**Section:** Events & Schedule · **Where:** Events → Current Projects & Schedule · **Length:** 2:19

## Watch

[![Current projects and schedule – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/current-projects-and-schedule-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/current-projects-and-schedule.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/current-projects-and-schedule.mp4)** (MP4, 4.96 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/current-projects-and-schedule.mp4](videos/current-projects-and-schedule.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Events**, click **Current Projects & Schedule**.
2. The **Current Schedule** card shows which event the website is showing, and how many teams are presenting.
3. The **Google Service Account** card shows whether your site is connected to Google, where the sheet is read from.
4. The **Pull Current Projects & Schedule** button at the top reads the sheet right away. **Auto Sync** can read it for you at an interval you choose.
5. The table lists one schedule for each event. Only one is **Active**: the one the website shows.
6. Further down you see the winners, the teams that are presenting, and the teams that are not presenting this time.
7. To open the settings of a schedule, click its event name in the table.
8. At the top are the event name, date, place and description that visitors read. **Is active** decides which schedule the website shows.
9. **Google Sheet Source** holds the ID of the sheet and the numbers (GIDs) of its two tabs: Tracks and Projects.
10. **Agenda items** are the Expo and Awards lines of the day. They do not come from the sheet, so you edit them here.
11. Go back to the list and click the **Current Projects (synced)** tab.
12. Each row is one team. **Is presenting** shows whether it is on the schedule.
13. Open **Schedule Sync Logs** to see every read of the sheet: when it ran, whether it worked, and how many rows came in.

## Tips

- Keep one schedule Active. The website shows the Active schedule, and older events can stay in the list as an archive.
- Agenda items do not come from the sheet. Edit them in the schedule's settings, and a pull never replaces them.
- Auto Sync reads the sheet by itself. Use the Interval box to choose how often, in minutes, then click Save in the Auto Sync card.
- The Current Projects (synced) list has an Is presenting switch for each team. Click Save at the bottom of that list after you change a switch.

## Warnings

- Pulling from the Google Sheet replaces the tracks, time slots and teams in the admin with what the sheet contains. Make those changes in the sheet, not in the admin.
- Only one schedule can be Active at a time. The website shows the Active one.

## What the demo could not show

- The demo has no Google account. The Pull button and Sync from Google Sheets are shown but not clicked. The teams, tracks, winners and sync logs were loaded in advance from sample rows, and the Google Sheet IDs are placeholders.

---
[← All admin video tutorials](Admin-Video-Tutorials)
