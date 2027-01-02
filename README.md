# Krevaya for Grok

Plan, write, design and schedule social media posts from Grok Bot, with Krevaya as the place they land. Your Bot drafts posts in your brand's voice and puts them in your Krevaya review queue for you to approve.

Works in Grok Bot, Grok Build and Cursor. Krevaya is a product of Gopherlume LLC.

## What you can ask

- "Draft next week from what's trending, in my voice."
- "Turn this article into a LinkedIn post, a Threads post and an Instagram carousel."
- "What's waiting for my review?"
- "Who should I reply to this morning?"
- "Every Friday, tell me how the week went and draft three posts for the next one."

## What's inside

- **Krevaya MCP server** (`https://api.krevaya.com/mcp`): up to 80 tools for drafting, designing, scheduling, analytics, replies and DMs across the 35 channels you can connect today. Which ones you see depends on your plan and the permissions you grant.
- **Seven skills:** `krevaya` (setup and rules), `viral-posts`, `plan-week`, `repurpose`, `review-queue`, `reply-inbox`, `weekly-report`.

The plugin has no hooks, scripts or programs. It is these text files and the address of the server.

## Set up

1. Add the plugin.
   - **Grok Bot:** find Krevaya in the [Grok marketplace](https://grok.com/marketplace/plugins) and choose **Add to Grok Bot**. If it isn't there yet, go to **Connect apps > Add > Custom MCP server** and enter `https://api.krevaya.com/mcp`. That adds the tools without the skills.
   - **Grok Build, in the terminal:** run `grok plugin install krevaya/grok-plugin --trust`, then sign in from `/mcps`.
   - **Cursor:** clone it into `~/.cursor/plugins/local/krevaya` and reload the window.
2. Sign in with your Krevaya account when asked. There is no key to paste.
3. Ask: "Check my Krevaya connection."

The plugin is free. The Krevaya account it connects to needs a paid plan. Some tools (week drafting, repurposing, AI design, reply drafting, video scripts, video edits and Routines) need Krevaya Plus or higher.

## What goes live, and when

Posts are saved as drafts. The skills tell your Bot to approve, schedule, reply or delete only when you say yes, or when the instructions you saved for a scheduled run name that step. Those are instructions to an AI model, not a lock, so keep Auto Review on in Grok Bot. To rule publishing out, leave only **Read** ticked when you sign in to Krevaya. Your Bot can then report on your posts but not write any.

TikTok, Tumblr, YouTube and LinkedIn Page posts always wait for your approval in Krevaya: you get the link to the post in chat, and Krevaya tells you too. If you have turned on automatic publishing for a brand, Krevaya can publish that brand's drafts on its own, so switch that brand to review first if you want to see each post.

## Data

The plugin uses these addresses, all run by Krevaya:

- `api.krevaya.com`: the MCP server and sign-in. Your requests and drafts go to your Krevaya account there, and your brand memory, posts, analytics and inbox are read from it.
- `krevayacmndb7s62lmb6.blob.core.windows.net`: Krevaya's file storage on Microsoft Azure. When you ask your Bot to add a file it holds, `create_upload_link` returns a `curl` command that sends that one file here. The link expires in an hour and can't read, replace or delete anything.
- `media.krevaya.com`: where your uploaded and finished media is served from, when your Bot opens a link to it.

Sign-in happens on `app.krevaya.com` in your browser.

The plugin itself stores nothing. See the [privacy policy](https://krevaya.com/privacy/) and [terms](https://krevaya.com/terms/).

You can disconnect at any time in Krevaya under Settings > API keys & MCP.

## Support

[help.krevaya.com](https://help.krevaya.com) or support@krevaya.com

## License

MIT, copyright 2026 Gopherlume LLC. The license covers the files in this plugin, not the Krevaya service, name or logo.
