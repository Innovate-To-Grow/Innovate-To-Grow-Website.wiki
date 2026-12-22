# Send tickets and export registrations

> Email every registrant their ticket with Send All Tickets, learn the limit that applies to big events, and export the registrations to an Excel file.

**Section:** Events & Schedule · **Where:** Events → Events & Registrations → Registrations → Send All Tickets · **Length:** 2:50

## Watch

[![Send tickets and export registrations – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-tickets-and-export-registrations-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-tickets-and-export-registrations.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/send-tickets-and-export-registrations.mp4)** (MP4, 5.2 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/send-tickets-and-export-registrations.mp4](videos/send-tickets-and-export-registrations.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Events**, click **Events & Registrations**, then click the **Registrations** tab.
2. Click **Send All Tickets** in the top right corner. The page lists the events that have registrations.
3. Choose an event. If it has more registrations than one request can send, a warning box says that sending to all of them will be refused.
4. If you type the name and click **Confirm & Send** for such an event, the admin refuses and sends nothing: it says how many emails one request can send.
5. For a big event, tick up to that many registrations at a time in the list and use **Resend ticket email**. To send to a whole event, click **Send All Tickets** and choose it.
6. The page counts the registrations, the tickets already sent and the errors. People who already have a ticket receive it again.
7. Type the event name exactly as shown and click **Confirm & Send**. The emails go out one by one, so wait for the message that says the emails were sent.
8. Each registrant receives an email with the event details, the ticket code, a barcode and a calendar file.
9. Go back to **Registrations** and choose the event in the **Event** menu, so the file holds only that event.
10. Tick the box at the top of the table, choose **Export selected data** in the action menu, and click **Run**.
11. Type a file name, choose **Excel** or **JSON**, clear the columns with **Select All / Deselect All**, and tick the columns you need.
12. Click **Export**. The file downloads to your computer, with one row for each registration.

## Tips

- Each ticket email holds the event details, the ticket code, a barcode to show at the door, a View Your Ticket button, and a calendar file.
- For an event with more registrations than one request can send, tick up to that many registrations at a time and use Resend ticket email, then repeat with the next group.
- Choose an event in the Event menu before you export, so the file holds only that event.
- The export column Ticket Email Sent At shows when each ticket went out, and Ticket Email Error shows why one failed.
- Excel opens in a spreadsheet program. JSON is a plain text format meant for other programs.

## Warnings

- Send All Tickets emails everyone registered for the event, including people who already have their ticket. They receive a second email, and a sent email cannot be taken back.
- Click Confirm & Send only once. For one minute the admin refuses a second send for the same event.
- Once a ticket email has been sent, the admin no longer lets you delete that registration.

## What the demo could not show

- The demo has no real inbox. The page that shows the ticket arriving displays the message kept by the demo's local mail server. The message is exactly what was sent.
- The limit of 12 emails per request was the number shown when the video was recorded. The admin works it out from the email channel's current send rate, so it can change, and your live site shows the limit that fits your email provider. Read the number on the Send All Tickets page.
- The browser saves a downloaded file out of sight, so the video shows a preview page built from the real file that was downloaded.

---
[← All admin video tutorials](Admin-Video-Tutorials)
