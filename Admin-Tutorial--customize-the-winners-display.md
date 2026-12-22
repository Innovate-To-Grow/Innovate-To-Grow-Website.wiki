# Customize the winners display

> Hide the track winners, resize the text, add your own HTML blocks that fill in winners and awards by themselves, and reset the look to the defaults.

**Section:** Events & Schedule · **Where:** Events → Current Projects & Schedule → an event → Winners display · **Length:** 2:40

## Watch

[![Customize the winners display – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/customize-the-winners-display-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/customize-the-winners-display.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/customize-the-winners-display.mp4)** (MP4, 7.28 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/customize-the-winners-display.mp4](videos/customize-the-winners-display.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Events**, click **Current Projects & Schedule**.
2. Click the event name, here **Fall Showcase 2026**.
3. Click **Winners display**.
4. The page has one card for each part of the winners section. On a live site the **Preview** on the right draws the winners as visitors will see them.
5. Under **Track winners**, untick **Show the track winners** to leave the track winners off the schedule page.
6. Under **Text sizes**, choose a size for each part: the **Heading**, the **Grand award labels**, the **Grand award winners** and the **Track winners**.
7. Under **Custom HTML**, click **Add HTML block**.
8. Choose the block's **Position**, for example **After the grand awards**.
9. A new block starts with an example. To use another, click one of the **Start from an example** buttons, for example **Big congratulations banner**.
10. Or write your own HTML. Click in the box where a name or an award should go, then click a button under **Insert synced info**, such as **Winner 2's project** or **Award 2**. The button adds a code in double curly brackets, and the site fills in the real value.
11. Use **Move up**, **Move down** and **Remove** to arrange the blocks, and untick **Show this block** to switch one off without deleting it. The table at the bottom lists every code and the value it shows now.
12. Click **Save**. A green message says visitors see the change within about one to six minutes.
13. To start over, click **Reset to defaults**. The heading, the grand awards, the track winners, the labels and the text sizes go back to normal. Your custom HTML blocks and the reveal stay as they are, and nothing is saved until you click **Save**.
14. Click **Save**, then **Back to the schedule**.
15. The **Winners** line sums up the new setup.

## Tips

- A custom block shows only inside the winners section. While Show winners is off, or no winners are synced, visitors see none of it.
- A code such as {{winner 1}} is replaced by the synced value, so the block stays right after the next sync. Capitals, spaces and underscores make no difference: {{Winner 1}}, {{winner_1}} and {{winner1}} all show the same.
- A code that matches nothing in the table, for example {{winner 9}} when there are only two grand awards, shows nothing on the site.
- The site keeps headings, paragraphs, lists, links, images, tables and class names, and leaves out scripts, style attributes, on... attributes and javascript: links. The Notes under the Preview list what it left out.
- A section takes up to ten custom blocks. Blocks at the same position show in the order of the list, and Move up and Move down change that order.
- Every save is written to the schedule's History page, for example Heading text size: default to large.

## Warnings

- A saved change reaches visitors within about one to six minutes. Check the Notes and the Winners line before you leave the page.
- Reset to defaults only fills in the form. Nothing changes on the site until you click Save.
- Reset to defaults does not touch Show winners or your custom HTML blocks. Remove a block with its own Remove button.

## What the demo could not show

- The Preview draws the winners through the public website, which this practice site does not run. It shows Preview unavailable, so the video cannot show how the blocks and text sizes look to visitors. Saving works, and the Winners line on the schedule's settings page shows what was stored.
- The teams, tracks and winners are sample data loaded in advance. No Google Sheet was read, and Show winners stays off, so nothing here is visible to any visitor.

---
[← All admin video tutorials](Admin-Video-Tutorials)
