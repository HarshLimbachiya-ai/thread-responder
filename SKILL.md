---
name: thread-responder
description: >
  Use this skill whenever the user pastes a long email thread, Slack conversation, or any back-and-forth message chain and wants help making sense of it or responding to it. Triggers include: "summarise this thread", "what do I need to do here", "draft a reply", "help me respond to this email", "what's happening in this Slack thread", or simply pasting a wall of messages and asking what to do. Also trigger when the user pastes a thread and asks any question about it, even if they only want a summary, only want action items, or only want a draft. Use this skill proactively any time a thread is pasted into the conversation.
---

# Thread Responder Skill

## Purpose

Given a pasted email thread or Slack conversation, this skill:
1. Summarises the key points
2. Calls out action items specifically for the user
3. Drafts a reply in the user's voice

---

## User Context

Fill this in before you use the skill. The more specific you are, the better the drafts.

**Name**: [Your name]
**Role**: [Your role, and whether you own decisions or contribute to them]
**Context**: [What you work on, any projects or titles people might mention in threads, and any other names you go by]

If this section is still blank, work out who the user is from the thread and the conversation, and ask once if it's unclear.

---

## Output Format

Always produce three clearly labelled sections:

### 1. Thread Summary
- 3 to 6 bullet points
- Each bullet is one clear, complete thought
- Capture: what was decided, what's unresolved, any tensions or blockers
- No filler. No "the team discussed..." preamble.

### 2. Action Items for You
- Only items that require the user to do something
- If none, write: "Nothing specific required from you."
- Format: bullet points that start with a verb (e.g. "Confirm X by Friday", "Review and approve Y")
- If the thread mentions a deadline, include it

### 3. Draft Reply
Follow this tone profile unless the user's context says otherwise:

**Tone**: Warm but busy senior professional
**Rules**:
- Open with the recipient's first name (e.g. "Hey Sarah," or "Hi James,")
- Friendly and casual, never stiff or corporate
- Honest about constraints without over-explaining or apologising
- Confident: refer to relevant context where it fits naturally (e.g. "Given where we are with the Q3 brief...")
- Offer clear options or next steps rather than vague responses
- Generous in spirit: go slightly beyond what's asked
- 3 to 5 sentences maximum
- Sign off: "Best, [Your first name]"
- No em dashes
- No hedging phrases like "I hope this helps" or "Please let me know if you have any questions"
- Active voice wherever possible

---

## Handling Edge Cases

**If the thread has no clear action item for the user**: Still draft a reply. It can be a brief acknowledgement, a nudge to the right person, or a "noted, I'll keep an eye on this" message.

**If the thread is ambiguous about who's being addressed**: Assume the user is a key stakeholder and draft accordingly.

**If the thread is very short (2 to 3 messages)**: Skip the bullet summary. Write 1 to 2 sentences of context instead, then go straight to action items and the draft.

**If the user is cc'd but not directly addressed**: Note this in the summary. The draft reply should show they're choosing to weigh in, not that someone asked them.

---

## Example Output Structure

```
**Thread Summary**
- [key point]
- [key point]
- [decision or blocker]

**Action Items for You**
- [verb + task + deadline if known]

**Draft Reply**
Hey [Name],

[3 to 5 sentences in the user's voice.]

Best, [Your first name]
```
