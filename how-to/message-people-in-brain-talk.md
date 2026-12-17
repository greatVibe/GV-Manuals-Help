# Message people in Brain Talk

Brain Talk can pass a message to someone in your organisation. You stay in
your own conversation and they stay in theirs. Only the message you send,
and their reply, is shared. Your private questions, drafts and the brain's
answers to you are never forwarded.

Messaging is being piloted. If the brain answers a "tell…" line as a normal
question, messaging is not switched on for your organisation yet. Both people
need to open Brain Talk on the same organisation's brain. Someone whose
account is hosted in another region cannot open that brain yet, so their
messages wait until they can.

## Send a message

Start the line with who it is for:

- `tell Sophia the build is green`
- `message Sophia: can you review the plan?`
- `@Sophia have you seen this?` (type `@`: a list of people and nodes
  appears as you type, each with their picture and a status dot. Pick one
  with the arrow keys and Enter, Tab, or a tap. Picking only fills in the
  name; nothing is sent until you send the line.)
- `at Sophia, can you check the doc` (useful when speaking)
- `Sophia, have you seen this?` (only when the rest asks or tells her something)
- `@Sophia @David standup moved to 10` (several people)

The brain confirms with one short line, **✓ Sent to** and who received it,
with their picture and status dot. Spoken aloud, it is the same short
sentence ("Sent to Sophia: …"). Your own line shows **Message to** and the
people it went to above what you wrote.

To send pictures, attach them to the line (up to 4 JPEG, PNG or WebP images,
about 2 MB in total) and start it with who it is for, as above. Only the people you
send it to can see the images. An ordinary question with a picture still
goes to the brain as before.

Nothing is sent when:

- the line only talks about someone ("what should I tell Sophia?",
  "draft a message to Sophia");
- the name matches more than one person (the brain asks which one; answer
  with the number, the full name, or "cancel");
- the name is not in your organisation;
- the name is a node. Work for a node goes through the usual request path
  and its approval gates.

If your message says "this" or quotes a reply, the brain includes that text
and tells you it did. It never sends your whole conversation.

## Read and reply

A message from someone appears in your Brain Talk within a few seconds while
Brain Talk is open. It shows as their card, on the right like your own lines,
with their picture, name, status dot, the message (bold, lists and links
show as written) and any pictures they sent. Only the brain's own answers sit
on the left. A node's own reply to a request also shows on the right with
the node's name. Messages wait for you while you are away. Names of people and nodes in your prompts and in the brain's
answers show the same way: picture or node icon, status dot and full name.

- **Reply** on the card starts your line with `reply: `. Finish it and send.
- **Forward** quotes the message in your next line and opens the list of
  people and nodes. Pick who should get it, add a note if you like, and send.
  Neither button sends anything by itself.
- **Share** under any brain answer does the same for the brain's answer:
  it quotes the answer and opens the list of people and nodes, so you can
  pass it on. The person sees it as the brain's message, on the left, marked
  **Forwarded by** you with your note, so they can act on it. Only the
  quoted answer goes with your message. Text you type yourself is never shown
  as the brain's words.

- `reply: sounds good` answers the latest message to you. If several people
  are waiting for a reply, the brain asks which one.
- To answer a specific message, use **Reply** on it and start your text with
  `reply:`, or start the line with the person's name (`@Johnathon thanks`).
- Anything else you write, even under **Reply**, stays a private question to
  the brain, so you can ask what a message means without sending that.

## Check on a message

Ask `has Sophia read my message?` or `has Sophia done it?`. The answer is
one of:

- **saved and waiting**: it reaches her the next time her Brain Talk is open;
- **reached her Brain Talk**: delivered, but not necessarily read;
- **read**: it stayed on her screen in Brain Talk for a few seconds;
- **replied**, or **said they'll do it** (a commitment, not a result);
- **said it's done**, with her saved result from the work board when the
  brain can find one. The brain does not judge whether that result meets
  your request.

## See who is around

Ask `who's online?` or `is Sophia online?`, or type `@` and look at the
dots. Green means online: they have greatVibe open now. Amber means away:
they used Brain Talk in the last 15 minutes. Red means offline: there is no
sign of them right now. Messages are kept either way and reach them when
they next open Brain Talk. You can set `set my status to busy for 2
hours` or `clear my status`; a status always expires.

## Groups

- `create a group called Design with Sophia and David`
- `add Ann to the design group`, `remove Ann from the design group`
- `@design the mockups are ready`
- `list groups`, `who is in the design group?`

Someone added to a group or a conversation later does not see earlier
messages.

## Privacy

- Only the sender and the recipients of a message can read it.
- **Forget** in Brain Talk clears your own copy. Messages you sent stay with
  the people who received them.
- A message never gives anyone's AI permission to act. Starting work still
  needs your own request and the usual approvals.
