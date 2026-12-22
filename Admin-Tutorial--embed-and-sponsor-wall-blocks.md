# Show a frame, a widget and a custom sponsor wall on a page

> Add an Embed (iframe) block that only accepts an allowed host, an Embed CMS Widget block chosen by its slug, and a Customized Sponsor Wall block with picked years and sponsors.

**Section:** CMS & Website Content · **Where:** Content Management System → Page Content → a page → Content Blocks → Add Block · **Length:** 2:08

## Watch

[![Show a frame, a widget and a custom sponsor wall on a page – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/embed-and-sponsor-wall-blocks-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/embed-and-sponsor-wall-blocks.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/embed-and-sponsor-wall-blocks.mp4)** (MP4, 4.08 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/embed-and-sponsor-wall-blocks.mp4](videos/embed-and-sponsor-wall-blocks.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. Open Page Content in the sidebar, then open a draft page, here Spring showcase 2027.
2. Choose Embed (iframe) in the block list and click + Add Block. Type a Heading, the Embed URL (it must start with https) and an Accessible Title.
3. Under the address, the grey line lists the allowed hosts. Click Save and continue editing: an address whose host is not on the list is refused.
4. The message names the block and the host, and your edits stay in the editor. Change the Embed URL to a host on the list, here videos.example.org. To allow another host, add it first under Embed Allowed Hosts.
5. Choose Embed CMS Widget and click + Add Block. In the Widget list choose the widget, here faq-widget, and type a Heading.
6. Choose Customized Sponsor Wall and click + Add Block. Type a Title, then under Whole years tick 2025: every 2025 sponsor is ticked and greyed out in the list.
7. To add a single sponsor, search for its name in the list and tick it. Sponsors without a logo show as their first letter while the box above the years is ticked.
8. Click Save and continue editing. Because only the blocks changed, no confirmation word is asked.

## Tips

- An Embed block starts with safe settings: aspect ratio 16:9, full screen allowed and a standard sandbox. Leave them unless the other website needs something else.
- An allowed host can be exact, such as videos.example.org, or a wildcard such as *.youtube.com, which allows every subdomain. Add or remove hosts in the Embed Allowed Hosts tab.
- Choose schedule-widget in an Embed CMS Widget block and the block also offers a Schedule list, to show one event year. Under Sections to hide you can switch off parts of the widget; the choices depend on the widget.
- In a Customized Sponsor Wall, a ticked year also shows sponsors added to that year later. Sponsors shown through a ticked year are ticked and greyed out in the list.

## Warnings

- Nothing is stored until you click Save. There is no autosave and no warning when you leave the page, so edits you did not save are lost.
- If you remove a host from Embed Allowed Hosts later, every Embed block that points to it stops saving until you change its address.
- An Embed CMS Widget block needs an existing widget. A widget of page blocks only works while its source page is published; otherwise the save is refused with a message naming the widget.
- A Customized Sponsor Wall remembers single sponsors by their record. If you export the page to another site, only the whole years come along: tick the single sponsors again there.
- A save that changes only the blocks asks for no confirmation word, even on a Published page that visitors see. Check the Status before you click Save.

## What the demo could not show

- The frame is drawn by the public website, with content from the other website. The demo runs neither, and the address used here, videos.example.org, is a made-up host that is only on the allowed list. So the video shows how to set the blocks up, not the frame, the widget or the sponsor wall as visitors see them.
- The Preview button, the eye icon on each block and the Live Preview panel load the public website, which is not part of this demo, so they are not opened.

---
[← All admin video tutorials](Admin-Video-Tutorials)
