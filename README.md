# Thread Responder

A Claude skill that turns a long email thread or Slack conversation into three things:

1. **A summary**: what was decided, what's still open, and what's blocking progress
2. **Your action items**: only the things you need to do, with any deadlines
3. **A draft reply**: short, warm and ready to send in your voice

I built it because I kept losing time re-reading long threads to work out what anyone actually needed from me.

## How to use it

1. Download `SKILL.md`.
2. Open it and fill in the **User Context** section with your name, role and what you work on.
3. Optional: change the tone rules under **Draft Reply** so they sound like you.
4. Add it to Claude as a skill. In the Claude app, go to Settings, then Capabilities, then Skills, and upload it. (Menu names can change, so check Claude's help centre if you can't find it.)
5. Paste any thread into Claude and ask "what do I need to do here?" or "draft a reply".

## Example

You paste a 15-message thread about a delayed campaign launch. Claude replies with:

```
**Thread Summary**
- Launch moved from 3 March to 10 March because creative approval is late
- Budget is confirmed; the landing page still needs final copy
- Priya and Tom disagree on whether to keep the email teaser

**Action Items for You**
- Approve final landing page copy by Thursday
- Decide on the email teaser so the team can move forward

**Draft Reply**
Hey Priya,

Thanks for pulling this together. I'll have the landing page copy approved by Thursday. On the teaser, let's keep it but cut it to one email so we're not stretching the team. Happy to jump on a quick call tomorrow if that's easier.

Best, Sam
```

## Customising it

Everything lives in one file, so it's easy to change. Common tweaks:

- Change the sign-off
- Make replies more formal for client work
- Change how many summary bullets you get

## Licence

MIT. Use it, change it and share it however you like.

Made by [Harsh Limbachiya](https://www.linkedin.com/in/harshlimbachiya).
