---
name: cold-outreach-sequence
description: "Writes a short, lawful cold email and outreach sequence (email, call and professional network messages) for a named business contact, with a real reason to write, one small ask, an opt-out, sensible spacing and sending checks. Use when someone asks \"write a cold email\", \"cold email template\", \"outbound sales sequence\", \"prospecting emails\", \"follow-up email after no reply\", \"cold call script\", \"how to book meetings with prospects\", or wants to reach buyers who have not heard of them."
license: MIT
---

# Cold Email and Outreach Sequence Writer

Cold outreach works when it reads like one professional writing to another about something relevant to them. It fails when it reads like a template sent to a thousand people. This skill writes a sequence of a few touches for one person or one small, well-defined group, and checks it against consent and anti-spam rules before anything is sent.

## Legal check first

Rules on unsolicited business messages differ a lot by country and by channel. Some places allow business email with a clear opt-out and accurate sender details; others require prior consent, or treat individual and corporate addresses differently. Many countries run do-not-call registers for phone outreach. Text messages are often stricter than email.

Before writing, ask the user:

- Which country they send from and which country the recipients are in.
- How they got the contact details, and whether that source allows this use.
- Whether their company has an outreach policy or a legal contact.

Then tell them to check the current rules from the official regulator for those countries. Do not state legal thresholds from memory. Whatever the law says, every message in this skill includes who is writing, a real way to reply, and a simple way to say "no more messages", and the user must honour opt-outs at once.

## Inputs

- The recipient (or group): role, company type, and any research brief from prospect-account-research.
- The one problem the user solves for this kind of person, and proof: a customer result, a peer name the user may share, or a short insight.
- The ask: usually a short call. Keep it small.
- The channels the user is willing to use, and how many touches.

## Sequence shape

A typical sequence is four to six touches over two to four weeks. More is rarely welcome. Example plan:

```text
Day 1   Email 1: reason for writing, one relevant insight, small ask
Day 3   Professional network: connection note, no pitch
Day 6   Call (if lawful for this number), with a short voicemail that points to email
Day 9   Email 2: a different angle or a useful resource, same small ask
Day 16  Email 3: close the loop politely, offer to stop
```

Change the spacing to suit the industry and the user's judgement. Stop the sequence the moment the person replies, opts out, or books a meeting.

## Writing each email

- **Subject:** short and plain, like a colleague would write. No fake "Re:" or "Fwd:". No clickbait.
- **First line:** about them, not the sender. Use the specific reason from research: a hiring push, a new role, a product launch.
- **Body:** one problem, one line of proof, one ask. Under about 120 words is a good target for a first email.
- **Ask:** a question that is easy to answer. "Is this on your list this quarter?" or "Worth a 20-minute call next week?" Not "Let me know a time that works for a 45-minute demo."
- **Close:** name, role, company, and a line such as "If this isn't relevant, reply 'no' and I won't write again."

Example (hypothetical company and numbers):

```text
Subject: support hiring at Northfield

Hi Dana,

I saw Northfield is hiring six support agents this quarter. Teams growing
that fast often find a big share of tickets are the same few questions.

We help support teams answer those automatically from their own help
center. <one real result the user can back up and may share>

Is ticket volume something you're working on this quarter?

Sam Lee, Account Executive, Helpline Tools
If this isn't relevant, reply "no" and I won't follow up.
```

Only use a customer result that is true, current and cleared for sharing. If the user has none yet, use a short, honest insight about the problem instead.

## Calls and voicemail

Write a call opener of two or three sentences: who is calling, why this person, and a permission question ("Do you have 30 seconds for me to say why I called, and you can tell me if it's not relevant?"). Write a voicemail under 20 seconds that names one reason and says an email is coming. Remind the user to check do-not-call lists and calling-hour rules where the person is.

## Checks before sending

- Every claim is true and the user can back it up. No invented customer results.
- No personal details beyond the professional role.
- Merge fields are filled and correct (name, company). A wrong name ends the conversation.
- Opt-out wording is present and the user has a way to record opt-outs.
- The sequence stops on reply. An out-of-office reply is not a reply: note the return date and pause, do not stop.
- Sending setup: the user's email domain is authenticated (SPF, DKIM and DMARC, set up by whoever runs their email), volumes are small and steady, and no bought or scraped lists are used. Large mailbox providers publish rules for bulk senders, such as easy unsubscribe and low complaint rates; tell the user to check the current rules from those providers, not from memory.
- Professional network messages are sent by hand or with tools the platform's terms allow. Many platforms forbid automated connection requests and messages.

## Approval

The agent writes drafts only. It never sends emails, connects with people, places calls or loads contacts into a sending tool unless the user reviews the final text and explicitly says to go ahead, and even then only through tools the user controls. Ask for that OK each time, not once for all future sends.
