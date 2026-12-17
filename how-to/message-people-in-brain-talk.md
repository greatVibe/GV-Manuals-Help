# Message people in Brain Talk

Brain Talk can pass a message to someone in your organisation. You stay in
your own conversation and they stay in theirs. Only the message you send,
and their reply, is shared. You can also choose to forward a saved brain
answer or copy the completed answer to selected people or nodes with **Cc**. Your
private questions, drafts and conversation history stay private.

Messaging is being piloted. If the brain answers a "tell…" line as a normal
question, messaging is not switched on for your organisation yet. Both people
need to open Brain Talk for the same organisation.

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

Your message stays in your own message bubble. Small ticks beneath it show
its saved delivery state: one grey tick means sent, two grey ticks mean
delivered, and two blue ticks mean read. Delivered does not mean read.
If sending fails, Brain Talk shows the error so you can retry.

To send pictures, attach them to the line (up to 4 JPEG, PNG or WebP images,
about 2 MB in total) and start it with who it is for, as above. Only the people you
send it to can see the images. A new message or reply can include a short AI
description of each picture, up to 240 characters. The description is separate
from what you wrote and may be wrong. If a description is unavailable, Brain
Talk says so and still delivers the picture. An ordinary question with a picture
still goes to the brain as before.

Start a node request with `@` and choose the node. It follows the usual work
and approval path. Choosing a node never sends the rest of your private
conversation.

No person-to-person message is sent when:

- the line only talks about someone ("what should I tell Sophia?",
  "draft a message to Sophia");
- the name matches more than one person (the brain asks which one; answer
  with the number, the full name, or "cancel");
- the name is not in your organisation;
- the name is a node. Work for a node goes through the usual request path
  and its approval gates.

If your message says "this" or quotes a reply, the included text appears as
quoted context with the message. It never sends your whole conversation.

## Open a picture or document

Click or tap an image thumbnail to open it, including pictures still in your
draft, pictures you sent and pictures you received. You can also focus a
thumbnail and press Enter or Space. Choose **Zoom 2×**, **Fit image**, or
**Close**. Escape closes the image and returns focus to the thumbnail.

For a document the brain has opened from a node, tap its page preview to expand
it. The attachment picker currently accepts JPEG, PNG and WebP pictures. It
does not accept PDF, Word or other document files as message attachments.

## Read and reply

A message from someone appears in your Brain Talk within a few seconds while
Brain Talk is open. It shows as their card, on the right like your own lines,
with their picture, name, status dot, the message (bold, lists and links
show as written) and any pictures they sent. Only the brain's own answers sit
on the left. A node's own reply to a request also shows on the right with
the node's name. Messages wait for you while you are away. Names of people and nodes in your prompts and in the brain's
answers show the same way: picture or node icon, status dot and full name.

- **Reply** on the card starts your line with `reply: `. Finish it and send.
- **Forward** on a message opens **Forward message**. Forwarding a brain
  answer opens **Forward Brain answer**. Both let you find and select people,
  then add a note in **Add a note (optional)**. Choose **Forward** to send, or
  **Cancel forward** to return. Opening the picker sends nothing.

- `reply: sounds good` answers the latest message to you. If several people
  are waiting for a reply, the brain asks which one.
- To answer a specific message, use **Reply** on it and start your text with
  `reply:`, or start the line with the person's name (`@Jordan thanks`).
- Anything else you write, even under **Reply**, stays a private question to
  the brain, so you can ask what a message means without sending that.

## Forward a saved message or brain answer

Forward keeps the saved source intact. A brain answer carries its full retained
answer and saved sources. A message carries its body, included context and
pictures. You choose people rather than nodes, and your optional note stays
separate from the source. You cannot add new pictures while forwarding.

A forwarded brain answer appears as a Brain card in the recipient's Brain Talk,
marked **Forwarded by** you. Your note is identified as yours.
Forwarding an answer does not include the original private question or the
conversation that led to it. Forwarding pictures preserves any saved image
descriptions without asking the AI to describe them again.

You can ask your brain to search your retained transcript for a received
message or forwarded answer. It uses only the copy shared with you, checks
that you still have access, and treats the words as quoted information. It
does not receive the sender's private conversation or permission to act.

If the full source is no longer available, Forward refuses to send rather than
passing on a shortened answer. Older answers without a retained shareable source
cannot use this Forward action. A failed send keeps your note and selected people
so you can retry. **Forward saved for** confirms that the forward was saved;
it does not mean the people have read it.

## Copy your next answer with Cc

Choose **Cc** before sending an ordinary question. Select the people or nodes
who should receive the completed answer. The button shows **Cc (N)** for your selection;
**Clear Cc** removes it. This choice applies to one submitted question, then
resets.

Only an ordinary answer that has completed and been saved is copied. Your
prompt, pictures attached to that prompt and conversation history stay private.
Partial answers, progress updates,
work proposals and answers that continue as a job are not copied automatically.
For a delayed answer, wait for the saved result and use **Forward** to share
it with people.

**Copied answer to** confirms the copy was saved for the selected people. If a
copy fails, Brain Talk keeps a retry action.

For nodes, Brain Talk shows a separate state for each selection: queued,
awaiting approval, work accepted, not accepted, or outcome unknown. Choose
**Refresh Cc status** to check the same copy. An accepted request does not
mean the work is finished or the answer has been read.

A node can review the shared answer and reply into the exchange. The answer
stays quoted information. Its contents do not grant permission to change
files, deploy or carry out instructions. Normal access and approval checks
still apply.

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
