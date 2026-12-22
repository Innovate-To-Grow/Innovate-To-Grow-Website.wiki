# Import members from a spreadsheet

> Upload a spreadsheet to add many people at once, review what each row would do, and confirm the import.

**Section:** Members · **Where:** Members & Authentication → Members → Import Excel · **Length:** 2:31

## Watch

[![Import members from a spreadsheet – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-members-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-members.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/import-members.mp4)** (MP4, 5.16 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/import-members.mp4](videos/import-members.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Click **Members** in the left menu.
2. Click **Import Excel** at the top right.
3. If you need a blank sheet, click **Download Import Template**.
4. Prepare your sheet: one person per row, column names in row 1. Only **Primary Email** is required; a new member also needs a first and a last name.
5. Write TRUE in **Primary Verified** only for addresses you are sure about.
6. Click **Choose File** and pick your .xlsx spreadsheet.
7. Leave **Default Password** empty, and keep **Update them** for rows that match an existing member.
8. Click **Review import**. Nothing is saved yet.
9. Read the counts: how many rows are ready, and how many need a decision.
10. A row that needs a decision starts on **Skip this row**. Its card shows who owns the address and why.
11. The rows under **Ready** are created unless you tick **Skip**.
12. Click **Continue to confirm**.
13. Type the word **import** and click **Import**.

## Tips

- Try a sheet of two or three rows first, and read every line of the review before you confirm.
- To update people who are already members, start from a file made with Export Excel, so the names and addresses match what is stored.
- Download Import Template gives you a sheet with the right column names and an Instructions tab. Delete its example row (John Doe) before you upload, or it is imported as a member.
- A blank cell, or a column you leave out, never changes what is stored.
- Delete the spreadsheet from your computer when you are done: it holds personal data.

## Warnings

- An import cannot be undone from the admin. Before a large update, take an Export Excel so you can compare.
- Put TRUE in Primary Verified only for addresses you are sure belong to that person. A verified address can be used to sign in. A new member whose address is not verified cannot sign in with an emailed code yet.
- Leave Default Password empty. A shared password would let anyone who knows a member's address sign in as them.
- The file must be .xlsx (not the old .xls) and at most 5 MB. One import takes at most 2,000 member rows.

## What the demo could not show

- The spreadsheet shown in the video is a preview page of a sample file that was generated for this demo, not a real spreadsheet program.
- The click on Download Import Template saves a file on the computer; the video does not open it.

---
[← All admin video tutorials](Admin-Video-Tutorials)
