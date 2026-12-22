# Approve, revoke and roll back AI assistant calls

> Approve a risky request from an AI assistant, undo what it changed from the call log, and revoke its access.

**Section:** Site Settings & System Intelligence · **Where:** Site Settings → MCP Connections · **Length:** 3:09

## Watch

[![Approve, revoke and roll back AI assistant calls – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/approve-revoke-and-roll-back-mcp-calls-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/approve-revoke-and-roll-back-mcp-calls.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/approve-revoke-and-roll-back-mcp-calls.mp4)** (MP4, 6.87 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/approve-revoke-and-roll-back-mcp-calls.mp4](videos/approve-revoke-and-roll-back-mcp-calls.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, click MCP Connections, then open the Approvals tab.
2. Read the State column. Click Filters to filter by state: Waiting for an Admin, Approved, not run yet, Approved and run, Denied or Lapsed.
3. Choose Waiting for an Admin, open the request, and click Approve or deny.
4. Read who asks, what the call would do and its exact arguments. To approve, type approve in the box and click Approve. Click Deny instead if you do not recognise the request.
5. The assistant can now repeat that one call within ten minutes. When it does, the request reads Approved and run. If it does not, the request lapses.
6. Open the Call log tab. Every call an assistant made is listed, with its tool, its result, and whether it can be undone. Open a call.
7. The Changes panel lists each row the call touched, field by field, before and after.
8. Click Roll back this call, check the list of what will be put back, then click Roll back.
9. To undo several calls, go back to the call log, click Filters and choose Reversible, tick the calls, choose Roll back selected calls and click Run. Calls whose rows were edited later are skipped, and the message names them.
10. Open a skipped call and click Roll back this call. The page lists the later changes.
11. Tick Overwrite later changes only if you accept losing those later edits, then click Roll back.
12. Check the result in Page Content: the page is back, with its earlier values.
13. To end an assistant's access, open MCP Connections, open its line, click Revoke and confirm with Revoke.
14. To revoke several at once, tick them in the Connections list, choose Revoke selected connections and click Run.

## Tips

- An assistant can only ask for a risky action. Approving lets it repeat that one call, with exactly the same arguments, within ten minutes.
- To approve you must type the word approve (any letter case) in the box. Deny needs nothing typed.
- A request nobody decides within ten minutes, or an approval the assistant does not use within ten minutes, lapses.
- Filter the Approvals tab by State, and the Call log by Status, Reversibility, Tool or Connection.
- Roll back selected calls skips any call whose rows were edited later and names it. Roll those back one by one, from their own page.
- Revoke ends an assistant at once. It must be approved again before it can reconnect.

## Warnings

- Approve only a request you, or someone you trust, asked the assistant to make. Read the exact arguments first.
- Overwrite later changes also undoes the later edits to those rows, whoever made them. Tick it only if you accept losing them.
- A rollback puts back database rows only. Effects outside the database are not undone; the call's page says so when there are any.

## What the demo could not show

- No real AI assistant can connect to the practice site, so a small script plays the assistant. It sends the same kind of request an assistant sends to the site's own MCP address, with a made-up access token, and nothing in the admin is faked: the approval, the page deletion, the call log and every rollback are the product's own. A real assistant is first connected by an Admin on the I2G Admin consent page, reached from the assistant's own app. That page is not part of this walkthrough and is not shown.
- The assistants, the earlier requests (denied and lapsed) and the earlier page edits in the lists are made-up examples with made-up times.

---
[← All admin video tutorials](Admin-Video-Tutorials)
