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
- `@Sophia have you seen this?` (type `@` and the name)
- `at Sophia, can you check the doc` (useful when speaking)
- `Sophia, have you seen this?` (only when the rest asks or tells her something)
- `@Sophia @David standup moved to 10` (several people)

The brain answers with who received it and what was sent. Nothing is sent
when:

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

A message from someone appears in your Brain Talk with a **Message** label.
It waits for you while you are away.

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

Ask `who's online?` or `is Sophia online?`. The brain only knows who has
Brain Talk open or used it recently. "Unknown" does not mean offline, and
messages are kept either way. You can set `set my status to busy for 2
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
