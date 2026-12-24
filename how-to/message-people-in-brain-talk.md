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

You can talk to a node the same way. `@build-node what's left on the
release?` or `@build-node can you see this?` (with a picture) goes to the node
as a message in a conversation with that node, and the node's reply appears
there, even when nothing is running on it. A line that asks for work
(`@build-node, run the tests`) starts work instead, through the usual work and
approval path. Choosing a node never sends the rest of your private
conversation.

No person-to-person message is sent when:

- the line only talks about someone ("what should I tell Sophia?",
  "draft a message to Sophia");
- the name matches more than one person (the brain asks which one; answer
  with the number, the full name, or "cancel");
- the name is not in your organisation;
- the name is a node. The line becomes a node conversation or a work request,
  as described above, and work keeps its approval gates.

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

- **Reply** on a message shows **Replying to Jordan** with the start of the
  message above the box. What you send next goes to that conversation as your
  reply, whether you type it or say it. The brain sees the message you replied
  to in full; a very long one is cut and marked incomplete. Choose ✕ (**Stop replying**) or press Escape to cancel. If the
  reply fails, your words and the reply stay so you can send again.
- **Forward** on a message opens **Forward message**. Forwarding a brain
  answer opens **Forward Brain answer**. Both let you find and select people,
  then add a note in **Add a note (optional)**. Choose **Forward** to send, or
  **Cancel forward** to return. Opening the picker sends nothing.

- `reply: sounds good` answers the latest message to you. If several people
  are waiting for a reply, the brain asks which one.
- You can also start the line with the person's name (`@Jordan thanks`).
- To ask the brain what a message means without replying, write your question
  without **Reply** and without a name at the start. It stays a private
  question to the brain.
- When the brain offers suggested replies under an answer, tapping one answers
  that answer, even if newer messages have arrived since.

## Voice notes and calls: pilot

Voice notes and calls require pilot enablement for your organisation.
The controls below are available only where that pilot is enabled. For the
current pilot price, see [Plans, pricing and trial](../reference/plans-and-pricing.md#brain-talk-calling-pilot).
The existing [Talk and listen](talk-to-your-org-brain.md#talk-and-listen)
controls turn speech into a typed question. They are separate from audio
notes and calls.

### Voice notes

Open the conversation's voice-message control. Recording starts only when
you choose **Record** and grant the browser microphone access. A note can
be up to two minutes and 4 MiB. Choose **Stop recording** to keep a local
preview. Nothing is uploaded until you choose **Send voice message**.
Choose **Discard recording** to remove the local recording without sending it.
Closing the recorder, clearing the view or changing organisation discards
an unsent recording. You cannot record a voice note while a call is active.

A sent note is shared with its conversation audience and transcribed.
AI processing and transcription are required for the pilot. Check the audience
before sending; a transcript may be wrong and does not replace listening
when the wording matters. Use **Refresh** to check the saved notes. A sent
voice note has a separate **Delete** control when you are allowed to delete
it; discarding an unsent recording is different from deleting a sent note.

### Join and control a call

The initial pilot supports one active call with up to four people from the
same organisation. Transcription is in English. It is an early testing
service; uninterrupted calls and lossless transcription are not guaranteed.

Open **Call** in a conversation. Opening the call view does not start capture.
Choose **Join audio** or **Join video** and grant the browser permissions
needed for the media you use. Receiving a message does not start the
microphone or camera, and the pilot has no incoming ringing.

AI processing and transcription are part of every pilot call. A quiet,
persistent status shows the transcription state; there is no spoken join
announcement. If you do not want transcription, do not join the call.
An unavailable transcription service is shown as unavailable, not a ready call.

Use **Mute**, **Camera off** and **Leave** to control your participation.
If your browser blocks playback, choose **Enable audio**. Only one call can
be active in a Brain Talk view. Moving or minimizing a window does not leave
the call; a compact bar keeps the call controls reachable. **Leave** stops
your microphone and camera. Closing Brain Talk, changing organisation or
leaving the page also stops local capture. Permission refusals and a lost
call connection are shown in the call view.

On the desktop canvas a video call opens large in the middle with the rest of
the desktop blurred. Click outside the call to clear the blur: the call moves
to the side, and you can drag it anywhere or bring it back to the middle. The
picture keeps its shape, so the window takes the video's proportions and is
never stretched. The controls, names and the transcribing mark sit inside the
video and appear when you move the mouse over it or touch it. With more
people, pictures sit in one row while they stay readable, then form tiles.
The transcript and **Ask AI** are hidden until you choose **Show transcript and
Ask AI**; they open in a linked window, or a sheet on a phone. On a phone or
narrow screen the call fills the screen, with your own view as a small corner
tile. If the person you call is offline, Brain Talk says so and offers a voice
or video message instead.

### Ask about the call and understand retention

Type in **Ask AI about this call** for a written answer about the shared call.
The pilot does not speak AI answers into the call. Transcript access depends
on current membership and the audience for each piece of speech. Joining
later does not give automatic access to earlier speech.

A call question uses only the transcript shared with the people currently
in that call. It cannot use a participant's private Brain Talk history or
dispatch tasks or node work. Ask for work separately in your normal Brain
Talk conversation. Transcription can be wrong; check important wording
with the people who spoke.

Raw call audio and video are not saved. Call transcripts are retained
indefinitely, with no automatic expiry. This pilot has no control for
deleting a call transcript. Leaving, ending the call or closing the view
does not erase it. Voice-note deletion is separate and does not delete a
call transcript.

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

## Conversations

Each set of people has one conversation, like a chat app. Messages between the
same people always land in the same conversation box. A box shows its newest
10 messages; **Show earlier messages** adds up to 20 more. **Chats** in the Brain Talk
toolbar lists your conversations with the latest line, a picture or node logo,
and a dot for unread messages. **New message** starts one.

Tap a message for its actions: **Reply**, **Forward**, **Copy** and **React**.
A reaction shows under the message with who reacted; each person has one
reaction per message, and choosing it again removes it. The sender gets a
notice when someone reacts.

The conversation header lists the **Members**, people and nodes. From there
you can add people or nodes, **Mute this conversation** (the moon icon: the
conversation stays quiet and folds into a short summary of who wrote and the
newest line; mute is yours alone), or **Leave this conversation**. The person who started a conversation can also
**Delete this conversation for everyone**. Deleting removes every message in
it for everyone and cannot be undone.

In a conversation with several people, start a line with names to say who it
is for: `@Sophia @David can you check the mockups?`. Everyone in the
conversation still sees it. The brain can suggest a title for the
conversation, and you can change it.

You can add the brain itself as a member with **Add the brain to this
conversation**. It then reads the conversation and
replies when someone addresses it (`@brain`). Anyone in the conversation can
add or remove it.

### Share a working brief

A conversation's **Working brief** keeps the brain's running notes on the work
you are doing together. Use **Share the working brief** to let up to 20 people
and 20 nodes read it. They can read it but not change it. Until you share it,
only you can read it.

## Let the brain reply for you

The **Auto-reply** switch in a conversation's header lets the brain answer
messages there in your name. It is off until you turn it on, and its replies
are marked as sent by the brain. It replies straight away, but not when you
wrote in that conversation in the last 30 seconds or have already answered the
message. It sends at most 6 auto-replies an hour in your name per
conversation, and stops after 4 AI-written messages in a row. It leaves
sensitive messages and anything that commits you to something for you to
answer yourself. Turning the switch off stops replies that
have not been sent yet.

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

Someone added to a conversation later can read its earlier messages there,
and gets a notice saying who added them. Someone added to a named group later
does not see messages sent to the group before they joined.

## Privacy

- Only the people in a conversation can read its messages. That includes
  people added later, who can read its earlier messages. Starting a line with
  `@names` says who it is for; it does not hide it from the others there.
- **Forget** in Brain Talk clears your own copy. Messages you sent stay with
  the people who received them.
- A message never gives anyone's AI permission to act. Starting work still
  needs your own request and the usual approvals.
