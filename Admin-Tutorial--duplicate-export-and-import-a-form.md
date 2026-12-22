# Copy a form: duplicate it, export its design and import it again

> Duplicate a form, save its questions as a design file, create a form from a design file, bring back an archived form and delete a copy you no longer need.

**Section:** Dynamic Forms · **Where:** Content Management System → Dynamic Forms → Forms · **Length:** 2:32

## Watch

[![Copy a form: duplicate it, export its design and import it again – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/duplicate-export-and-import-a-form-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/duplicate-export-and-import-a-form.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/duplicate-export-and-import-a-form.mp4)** (MP4, 5.04 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/duplicate-export-and-import-a-form.mp4](videos/duplicate-export-and-import-a-form.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open **Dynamic Forms** and click the form you want to copy, for example **Event feedback**.
2. Click **Duplicate** in the top bar.
3. Read what is copied, then click **Duplicate**. Responses, files and access rights are not copied.
4. The copy opens in the builder as a new draft that you own, with the same questions.
5. Click **Export design** in the top bar.
6. Click **Download**. The browser saves a file named `event-feedback-copy-design.json`.
7. The file is plain text: the form's address (slug) and title, every question, then the settings.
8. Click **Dynamic Forms**, then **Import design** at the top right.
9. Choose the design file and click **Import**. Type a **New slug** only if another form already uses the address in the file.
10. The new form opens in the builder as a draft that you own.
11. To bring back an archived form, find it in the **Dynamic Forms** list (its status is **Archived**) and open it.
12. Click **Unarchive**, read the page, and click **Unarchive** again to confirm. A form that was published comes back **Closed**.
13. Click **Reopen** when the form should accept answers again.
14. To delete a form you no longer need, open it, click **Delete Dynamic Form** at the bottom, and click **Delete permanently**. This cannot be undone.
15. A form that has responses, uploaded files or a page showing it cannot be deleted. The page lists the reasons and offers **Archive instead**.

## Tips

- Duplicate is the quickest way to start next year's version of a form. The copy is named with (Copy) after the title and has its own address, such as event-feedback-copy.
- A design file holds the questions and settings only: no responses, files, versions, schedule or access rights. Use it to move a form to another site or to keep a spare of the design.
- Every Admin can duplicate, export and import a form. You become the owner of the new form and get every right on it.
- Import checks the file before anything is saved. The address (slug) in the file must not belong to another form: type a New slug on the import page if it does.
- Unarchive brings a form back Closed if it was ever published, or as a Draft if it never was. Use Reopen to accept answers again.
- A form can only be deleted when it has no responses, no uploaded files and no page showing it. Otherwise use Archive: nothing is lost.

## Warnings

- Deleting a form cannot be undone. It also removes the form's versions, access rights and exports.
- A design file can contain your question wording and the message people see after answering. Share it only with people who should see them.

## What the demo could not show

- Saving a file is not visible in a video. The text page shown after Download is a preview built from the file that was really downloaded; your computer shows the same text in any text editor.
- The design file imported in the video is a sample file made for the demo, in the same format as the files that Export design saves.
- Fall 2025 sponsor survey is a sample form that was archived for the demo.

---
[← All admin video tutorials](Admin-Video-Tutorials)
