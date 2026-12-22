# Structure a page: numbered steps, sections, a table, proposal cards and tiles

> Add the five structural blocks to a draft page, move one down, and use Show/Hide Raw JSON to copy and edit the page's blocks as text.

**Section:** CMS & Website Content · **Where:** Content Management System → Page Content → a page → Content Blocks → Add Block · **Length:** 2:31

## Watch

[![Structure a page: numbered steps, sections, a table, proposal cards and tiles – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/structured-page-blocks-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/structured-page-blocks.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/structured-page-blocks.mp4)** (MP4, 4.7 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/structured-page-blocks.mp4](videos/structured-page-blocks.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open Page Content in the sidebar, then open a draft page, here Propose a project.
2. Choose Numbered List and click + Add Block. Type a Heading, then click + Add Item for each step and type its text.
3. Choose Section Group, click + Add Block and type a Heading. Click + Add Section, then type a Section Heading and its Body HTML. Repeat for each further section.
4. Choose Data Table and click + Add Block. Type a Heading and click + Add Column for each column name. Type the rows in the Rows (JSON) box, one square-bracket list per row, with every value in double quotes.
5. Choose Proposal Cards and click + Add Block. Type a Heading and click + Add Proposal. Fill in Type, Title, Organization, and the Background, Problem and Objectives boxes.
6. Choose Navigation Grid and click + Add Block. Type a Heading, click + Add Grid Item, and fill in the Title, the URL and the Description.
7. A new block lands at the bottom. Fold the blocks, then click the down arrow in a block's title bar to move it down. Here, move Section Group below Data Table.
8. At the bottom, click Show/Hide Raw JSON to see every block of the page as plain text. Copy JSON selects and copies all of it.
9. Edit the text in the box, for example a heading, and click Apply JSON. The visual editor shows the change. Nothing is saved until you click Save.
10. Click Save and continue editing. Because only the blocks changed, no confirmation word is asked.

## Tips

- Section Group, Numbered List and Proposal Cards have HTML boxes. Write simple HTML there, with each paragraph between p tags.
- Navigation Grid items and Link List items have an External link tick box, for addresses on another website.
- Before a big change, open Show/Hide Raw JSON and click Copy JSON, then paste the text into a note: it is a copy of every block on the page.
- A block you pasted in as JSON is an ordinary block afterwards: fold it, move it or remove it with the same buttons.

## Warnings

- Nothing is stored until you click Save. There is no autosave and no warning when you leave the page, so edits you did not save are lost.
- In a Data Table, the Rows box must be valid JSON: square brackets, double quotes and commas in the right places. If it is not, the editor silently ignores what you typed and keeps the old rows. Read the box again before you save.
- Apply JSON replaces every block in the editor with the blocks in the box, so the box must hold the whole list of blocks, between square brackets. It does not save anything.
- A save that changes only the blocks asks for no confirmation word, even on a Published page that visitors see. Check the Status before you click Save.

## What the demo could not show

- The Preview button, the eye icon on each block and the Live Preview panel load the public website, which is not part of this demo, so the finished blocks are not shown as visitors see them.
- Copy JSON selects all the text and asks the browser to copy it. Whether the text reached the clipboard cannot be checked in the recording, which only shows the text selected.

---
[← All admin video tutorials](Admin-Video-Tutorials)
