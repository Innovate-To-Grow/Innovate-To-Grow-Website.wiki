# Tour of System Intelligence

> See where the site's AI assistant keeps its provider, its settings and its usage numbers.

**Section:** Site Settings & System Intelligence · **Where:** System Intelligence · **Length:** 2:11

## Watch

[![Tour of System Intelligence – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/system-intelligence-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/system-intelligence.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/system-intelligence.mp4)** (MP4, 3.97 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/system-intelligence.mp4](videos/system-intelligence.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under System Intelligence, click AI Providers.
2. This list holds the AI services the assistant may use. Each line shows its endpoint, its status, and whether an API key is installed.
3. Click Example AI provider to open it. At the top, Install API key and Test connection prepare it for use.
4. Enabled switches the provider on. It stays off until a key is installed.
5. Click Assistant Settings. It chooses which provider and model the assistant uses.
6. Click Default assistant to open it. The AI Model tab picks the provider and the model. The other tabs set the public chat's prompts, limits and logging.
7. On the Public Assistant tab, the public chat is switched off. Visitors cannot use the assistant until it is on.
8. Click Usage & Logs. It shows what the assistant used in the last 30 days: tokens in and out, and calls.
9. The charts below show each day, so a busy day stands out.
10. Conversation Logs lists each visitor chat or AI search, with its message and token counts.
11. Message Logs lists each question and its outcome: OK, Error, Budget exceeded, or Unavailable.

## Tips

- AI Providers lists the AI services the assistant may use. A provider works only when it is Enabled and has an API key installed. Amazon Bedrock uses the site's AWS credentials instead of a key.
- Assistant Settings chooses the one provider and model every AI feature uses, and holds the public chat's switch, prompts, limits and logging.
- Usage & Logs shows tokens and calls for the last 30 days, and lists the visitor chats and AI searches that were logged.
- A blank provider in Assistant Settings stops all model calls.

## Warnings

- Only your technical contact should install or remove an API key.
- Switching the public chat on lets visitors use the assistant, and its token use is billed by the provider.

## What the demo could not show

- No AI provider can be reached from the practice site. The provider, the settings and every usage number shown are made-up examples.

---
[← All admin video tutorials](Admin-Video-Tutorials)
