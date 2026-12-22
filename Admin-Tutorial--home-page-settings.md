# Choose the home page and see the design settings

> Choose which published page visitors see at the main address of the site, and find the design tokens that set its colors, fonts and sizes.

**Section:** CMS & Website Content · **Where:** Content Management System → Page Content → Home Page · **Length:** 2:08

## Watch

[![Choose the home page and see the design settings – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/home-page-settings-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/home-page-settings.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/home-page-settings.mp4)** (MP4, 3.45 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/home-page-settings.mp4](videos/home-page-settings.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Welcome. In this tutorial you will choose the home page of the website, and see where its colors, fonts and sizes are set.
2. Open Page Content, then the Home Page tab. It has one row, Site Settings, which names the home page and its route.
3. Click Site Settings. Under Homepage, the Homepage page box decides which published page visitors see at the main address of the site.
4. Say the Fall showcase should be the front page for a while. Choose Fall 2026 showcase in the box.
5. Click Save, and confirm with the word shown, Site Settings.
6. The list now shows the new home page and its Effective Homepage Route. To go back, choose Home again, or leave the box empty.
7. Open Site Settings again. Below the homepage are the design tokens: the colors, fonts and sizes of the whole site, one collapsed section for each group.
8. Click Design tokens: Colors. Each field is a CSS variable with a color picker, and it shows its default value.
9. A blank field means the default. At the end of a group, the Reset checkbox puts the whole group back to its defaults.
10. Saving refuses a value that could break the site's styles, and shows the problem on its field. A token change needs no new release of the website.
11. The other groups are Typography, Typography on phones, Layout, Borders and Effects. Below them, Custom CSS is for small site-wide fixes. Another tutorial covers it.
12. That is all. To change what a page shows, edit the page itself. Here you only choose which page is the home page, and how the site looks.

## Tips

- To change what the home page shows, edit the page itself in the Pages tab. This tab only chooses which page is the home page.
- Leave the Homepage page box empty to use the published page whose address is just a slash.
- A blank design token field means the default value. Each group has a Reset checkbox that puts the whole group back to the defaults.

## Warnings

- Only a published page can be the home page. If you unpublish the chosen page, choose another one first.
- Design tokens change the look of every page at once. Change one value at a time, and write down the old value before you save.

## What the demo could not show

- The public website is not part of this demo, so the new home page and the effect of a color change are not shown as visitors see them. The tutorial changes the home page choice but no color.

---
[← All admin video tutorials](Admin-Video-Tutorials)
