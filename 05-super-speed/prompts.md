# 05 · Super Speed: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly.

Last session you read the code behind it. Now the Director of
Product has asked you for a solution.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, what you found: what your brief
fixes and what it leaves out. Your brief and your prototype are in this
folder as `brief.md` and `prototype.html`. It then saves your work to
GitHub.

---

### 1.

lets start the module 5

### 2.

write me a brief for VEsper on the solution we propose to fix the problem caused by the 4.2 release. In this brief state the nice to have feature that we discussed and the features that we would not be including in. ensure the brief is a one-pager brief which can be shown to helen for decision making

### 3.

build a clickable prototype following the brief.md.

### 4.

recap what i have done until today and whats is next

### 5.

not yet. please show the prototype that we created

### 6.

I want you to play the role of the top 5 heroes and handlers that are using rook. I want them to provide feedback on the prototype. As they are providing feedback i want hero and handler to execute their review using different models (opus, sonnet, haiku) until they are aligned and then come back to me with a prioritised list of improvements we should make to the prototype before we can actually share with the team and customers. Let me know if you have any questions before proceeding

### 7.

push to the main

---

## What I found

**Lab A, the brief:** My brief fixes the miss spiral (a missed ping no longer counts like a "no", scores recover over time, and a one-off reset at launch) for Vesper and the other 3 stuck responders (Farlight, The Undertow, Meteor Mite), and it leaves out changing the 60s ping wait, proximity weighting and overload (The Gale), the Dipped two (Corporal Ashgrove, Halfmoon), the handler phone app, shared cover and Availability Confidence, with "show the drop" to handler and responder kept as a later nice-to-have.
