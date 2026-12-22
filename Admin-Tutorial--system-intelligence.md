# Set up and try System Intelligence

> Connect the site's AI assistant to a provider and model, switch it on, ask it a question, and read the answer and its record in the logs.

**Section:** Site Settings & System Intelligence · **Where:** System Intelligence → AI Providers, Assistant Settings, Usage & Logs · **Length:** 3:23

## Watch

[![Set up and try System Intelligence – video thumbnail](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/system-intelligence-thumbnail.png)](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/system-intelligence.mp4)

▶ **[Watch the video](https://github.com/Innovate-To-Grow/Innovate-To-Grow-Website/releases/download/admin-tutorials/system-intelligence.mp4)** (MP4, 6.67 MB, English narration and captions). GitHub cannot play videos inside wiki pages, so the link downloads the MP4 file: open it with any video player.

**In-repo copy (direct download):** [videos/system-intelligence.mp4](videos/system-intelligence.mp4) – the same MP4 file, stored in this wiki's own repository.

_The videos use a demo copy of the site with made-up people and example.com addresses only. Nothing in them is real data._

## Steps

1. In the left menu, under System Intelligence, click AI Providers. The list holds the AI services the assistant may use, with their status and whether a key is installed.
2. To add a provider, click the plus button at the top right. A provider that uses a key needs the key installed before it can be switched on. Amazon Bedrock needs no key, because it uses the site's AWS credentials.
3. Type a name, choose Amazon Bedrock as the provider, switch Enabled on, and click Save and continue editing.
4. Type the word the admin shows, here AI Provider, and click Confirm Adding.
5. Click Assistant Settings, and open Default assistant. It chooses which provider and model every AI feature uses.
6. On the AI Model tab, choose your new provider and type the model's ID, which your technical contact gives you.
7. On the Public Assistant tab, switch the public chat on. Below are the instructions a real model follows and the welcome message visitors see; type a new welcome message.
8. Click Save and continue editing, type the word the admin shows, here System Intelligence Config, and click Confirm Changing.
9. Open the assistant's settings address, /assistant/config/ on the same server as the admin. It says enabled: true and shows the welcome message you typed.
10. Visitors normally ask in the chat box on the website. To ask from the admin side, open the assistant's chat address, /assistant/chat/ on the same server as the admin. The Method Not Allowed note is normal: the page only accepts questions.
11. Type a question between the quotes of the message line, and click POST. The assistant sends it to the language model and shows the reply.
12. The reply line is the assistant's answer. Here it is a canned sample from a stand-in; with a real provider the model writes its own answer from your site's published pages.
13. Back in the admin, click Usage & Logs. The dashboard counts the call with its input and output tokens, by provider and model.
14. Click Conversation Logs and open the conversation. The transcript shows the question and the answer as the product recorded them.

## Tips

- AI Providers lists the AI services the assistant may use. A provider with a key works only when it is Enabled and its key is installed (Install API key, then Test connection, on its own page). Amazon Bedrock needs no key: it uses the site's AWS credentials from Site Settings.
- Assistant Settings chooses the one provider and model that every AI feature uses (the public chat, past-project AI search and inbox scam review). It also holds the public chat's switch, instructions, welcome message and limits. A blank provider stops all model calls.
- After you save, open /assistant/config/ on the same server as the admin: enabled must say true. If it says false, the public chat is switched off or the provider or model cannot be used.
- Usage & Logs shows tokens and calls for the last 30 days. Conversation Logs keeps each question and answer as a transcript; Message Logs lists every question with its outcome: OK, Error, Budget exceeded or Unavailable.

## Warnings

- Only your technical contact should install or remove an API key, or change the AWS credentials.
- Switching the public chat on lets any visitor use the assistant, and its token use is billed by the provider. Keep the limits on the Public Limits tab sensible.
- Questions and answers are stored in the logs. Do not type private information into the assistant.

## What the demo could not show

- The language model is a local stand-in: a small program on this machine that speaks the Amazon Bedrock protocol. It returns prepared sample answers picked by topic words, does not read the site's pages, and ignores the instructions. Its token numbers are its own estimates. With a real provider the answers are written by the model and the numbers come from the provider.
- The answer shown is the product's own reply to the stand-in's text: the question went through the real chat address, the real settings, budget and logging, and the real Amazon Bedrock client library. The model name you type is only a name that the stand-in accepts.
- The practice site has no public website, so the question is sent to the chat address directly (a technical page that visitors never see) instead of typed into the website's chat box.
- The AWS credentials behind Amazon Bedrock are pretend values. Install API key, Test connection and Remove API key (providers that use a key) are not shown working: those providers call fixed public addresses that cannot be redirected to a stand-in without changing the product.
- Past-project AI search and inbox scam review use the same provider and model but are not shown.

---
[← All admin video tutorials](Admin-Video-Tutorials)
