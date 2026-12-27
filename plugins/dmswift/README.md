# dmswift

Run your Instagram professional account and Facebook Page from a conversation with Claude. The plugin connects Claude to [dmswift](https://dmswift.com/mcp), which works through Meta's official API, and adds three skills that show Claude how to do the common jobs and to ask you before anything reaches other people.

## What it does

- **comment-to-dm-campaign:** whoever comments your keyword gets a public reply and one private message with your link. Claude tests the campaign with sample comments and reports.
- **publish-post:** Claude drafts posts, carousels, reels and stories, shows them to you, and publishes or schedules them after you approve.
- **inbox-and-comments:** Claude finds the messages and comments that still wait, suggests replies, and sends the ones you approve.

The dmswift connector also gives Claude your insights, campaign results, contacts and knowledge base.

## Use it

1. Add the plugin.
2. Open the plugin's Connectors tab, connect dmswift and sign in. In Claude Code, run `/mcp`, choose dmswift and then Authenticate. If you already use the dmswift connector, it is the same one.
3. On dmswift's consent screen choose which channels Claude sees and what it may do. Tick "Ask me before anything is published" if you want every publish to wait for you in the dashboard.
4. Ask for what you need in your own words.

You need a dmswift account with an Instagram Business or Creator account, or a Facebook Page, connected to it. New accounts get a 7-day free trial with no card. After it, plans are [starting at $19 a month](https://dmswift.com/pricing).

## Prompts to try

- "Make a campaign on my newest reel: whoever comments GUIDE gets a DM with this link. Show me the texts first."
- "Turn these five tips into an Instagram carousel and show me the draft."
- "Who wrote to me in the last 24 hours and is still waiting? Suggest a reply for each and send nothing yet."
- "Which questions do people keep asking in my comments that nobody answered?"

## Data

The plugin is text and settings only. It runs no code, stores nothing and holds no keys.

When Claude uses the connector, your requests go to your dmswift account at app.dmswift.com: captions, replies, campaign texts, links and media that you ask it to use. dmswift passes to Meta what is needed to publish, reply or send a message, and reads from Meta your posts, comments, messages and insights. The answers that Claude receives can include the names, comments and messages of people who contacted your business.

You choose the channels and permissions when you connect, and you can disconnect at any time in dmswift. What dmswift stores and for how long is in the [privacy policy](https://dmswift.com/privacy).

## Limits set by Meta

One private reply for each comment, within 7 days. Direct messages only inside the 24-hour window, and only to people who wrote or commented first. Personal Instagram accounts and Facebook groups are not supported.

## If something does not work

- **Claude does not see the dmswift tools:** connect dmswift on the Connectors tab and turn it on in the chat.
- **Claude sees no channels:** connect Instagram or a Facebook Page in the [dmswift dashboard](https://app.dmswift.com/app).
- **An action is refused:** you may have connected with fewer permissions. Disconnect, connect again and allow it.

Help: support@dmswift.com. Terms: https://dmswift.com/terms
