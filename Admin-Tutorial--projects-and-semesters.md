# Projects and semesters

> Add a project, import many projects from a CSV file, and publish semesters so visitors can see them.

**Section:** Events & Schedule · **Where:** Projects → Projects / Semesters · **Length:** 2:47

## Watch

[![Projects and semesters – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/projects-and-semesters-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/projects-and-semesters.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/projects-and-semesters.mp4)** (MP4, 4.8 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/projects-and-semesters.mp4](videos/projects-and-semesters.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under **Projects**, click **Projects**.
2. Click the plus button at the top right.
3. In the **Team** section, choose the **Semester**, then type the **Class code**, the **Team number** and the **Team name**.
4. In the **Project** section, type the **Project title** (required), the **Organization**, the **Industry** and an **Abstract**.
5. Type the **Student names**, separated by commas, then click **Save**.
6. Type **project** to confirm and click **Confirm Adding**.
7. Click the **Semesters** tab. A red cross in **Is published** means visitors cannot see that semester's projects yet.
8. To add many projects at once, click **Import CSV**.
9. Choose the CSV file, tick **Dry run (preview only, no changes)**, and click **Import**.
10. The preview lists how many projects would be created and skipped, and warns about any row it cannot read. Nothing has been changed yet.
11. For the real import, click **Import CSV** again and choose the file.
12. Replace the file name in the confirmation box with **import**. Leave **Auto-publish created semesters** off if you want to check first, then click **Import**.
13. The new semesters appear in the list, not yet published.
14. Type **publish all** in the box at the top and click **Publish All**. Every unpublished semester is published at once.

## Tips

- To publish or unpublish only some semesters, tick them in the Semesters list and choose the action Publish selected semesters or Unpublish selected semesters.
- The CSV file must be saved as UTF-8 text. The first row is a header and is ignored. After it, the columns are: semester (written like 2025-1 Spring, where 1 is Spring and 2 is Fall), class, team number, team name, project title, organization, industry, one column that is skipped, abstract, and student names.
- Choosing a file also puts the file name into the confirmation box. Replace it with the word import before you click Import. A dry run does not need the word.
- Separate several student names with commas.
- A row without a project title, or with a semester that is not written like 2025-1 Spring, is left out and shown as an amber warning. At most twenty warnings are shown.

## Warnings

- Publish All publishes every unpublished semester, not only the one you just worked on. Check the Is published column first.
- Visitors see a semester's projects only once the semester is published.
- There is no undo for an import. Try a dry run first, and only then import for real.

## What the demo could not show

- The CSV file in this tutorial is a small made-up sample. A real file comes from the Project Resources sheet.
- The public website is not part of this practice site, so the published projects cannot be shown on the visitor pages here.

---
[← All admin video tutorials](Admin-Video-Tutorials)
