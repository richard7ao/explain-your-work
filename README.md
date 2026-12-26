# Explain your work like a 9

My boss told me I need to articulate myself better. Here's a one-minute drill and two ways to explain a bug fix in a meeting.

## 1. One random word, one minute

This is Vinh Giang's drill, for when somebody at work asks you something and you have to think and talk at the same time. [He tells all his students to do it every day](https://www.instagram.com/reel/DCRaoQSotYF/).

1. Open a [random word generator](https://randomwordgenerator.com/).
2. Take the first word it gives you.
3. Talk about it out loud for a minute or two. Say whatever comes. [His own example is a duck](https://www.tiktok.com/@askvinh/video/7684640905462025492): they're yellow, they have a beak, and one chased him round a pond once.

When that gets easy, use a word from your own week, like the name of the bug. That's my suggestion, not his.

Once you're used to it, try his longer one. Record yourself for five minutes without preparing. [Watch it with no sound, listen to it with no picture, then read the words](https://www.youtube.com/watch?v=mXPIJosPsVU). You see what your hands do, you hear how fast you talk, and you can count your ums.

## 2. The bug fix, in a meeting

Matt Abrahams teaches communication at Stanford. He uses [three questions, in this order](https://www.gsb.stanford.edu/insights/one-communication-tool-you-should-add-your-toolkit). This is how I'd use them for a bug:

- **What?** What went wrong, in the words of the people it happened to.
- **So what?** Who it held up, and how badly.
- **Now what?** Whether it's fixed, what stops it coming back, and what you need from the room.

Here's one fix told twice. The problem came up on Friday 4 December. Both versions are practice answers. See what you'd give each out of ten before you get to section 3.

> We were getting rate-limited on the Hobby plan because every push to a preview branch was triggering its own deployment, so the queue backed up. I've moved the previews into a monorepo with one project, set deploymentEnabled to false in the config, and batched it on a cron.

> Thirteen jobs were stuck on Friday. We're allowed a hundred free website updates a day, and we'd used them all by two in the morning. Now all the test pages go out together, at most once an hour, so we can't run out. You don't need to do anything.

It's the same fix. The second one starts with what was stuck, drops the words only an engineer knows, and ends by telling people what to do, which is nothing. It still leaves something out. See if you can spot it before section 3.

Two more things that help:

- **Give the answer first.** Barbara Minto wrote the book on this: "The clearest sequence is always to give the summarizing idea before you give the individual ideas being summarized" ([quoted by Will Larson](https://staffeng.com/guides/present-to-executives/)). How you found the bug can wait until somebody asks.
- **Don't finish on "does that make sense?"** It's easier to say yes. The US health agency AHRQ tells doctors to [ask people to say it back in their own words](https://www.ahrq.gov/health-literacy/improve/precautions/tool5.html), because that checks the explanation and not the listener. In a meeting it's "What will you tell the client?"

## 3. Let an AI mark you

Paste the prompt below into a fresh chat. Then type what you'd tell the room. If you want to compare two answers, start a new chat for the second one.

The test here used text. To practise out loud instead, you could try voice mode or paste in a transcript. If Voice Memos on your iPhone shows a transcript, [open the recording, tap More, then Copy Transcript](https://support.apple.com/en-gb/guide/iphone/iph00953a982/ios).

```text
I'm practising explaining
my work out loud. You're
the one listening. You
don't write code, and
you're busy.

I'll say or paste what
I'd tell the room. Then
answer in this order:

1. Say back what
   happened, in one or
   two sentences, using
   only what I told you.
   If you have to guess,
   say so.
2. Who did it affect,
   and how badly? If I
   didn't say, write
   "you didn't say".
3. What do you need to
   do now? If I didn't
   say, write
   "you didn't say".
4. List every word you'd
   have to look up.
5. Mark me out of 10:
   could you repeat this
   to your own boss? Say
   what lost each point.
6. Tell me the one thing
   to change first. Don't
   write it for me.

Then ask me the one
question you'd ask in
that meeting, and wait
for my answer.

Be blunt. Mark the words,
not my voice or my
accent: you may only be
reading a transcript.
```

In a test on 24 December, AI marked each answer once with that prompt, without seeing the other answer. The first got 3 out of 10: "you never said who was affected or how badly". The second got 7. It never says who was held up or for how long, which is the So what, and "jobs" and "test pages" needed explaining. It also got a question I'd missed: "are the thirteen jobs finished now, or are they still waiting?" So the good one isn't a 9 yet.

There's something it missed in both. The first answer blames every push to a branch. What we know is that each test page went out again whenever it changed. And "we can't run out" is wrong. Once an hour is 24 a day at most, but my other sites use the same hundred, and so does anything urgent. An AI can tell you whether you were clear. It has no idea whether you were right, so check that part yourself before somebody repeats it to a client.

It can't tell you that you mumbled, either, because it only has your words. And the mark can change from one chat to the next, so read the reasons and not the number.

## 4. The free guides worth your time

1. **[Record and review](https://www.youtube.com/watch?v=mXPIJosPsVU)**, Vinh Giang. A minute and a half. Start here.
2. **[What? So what? Now what?](https://www.gsb.stanford.edu/insights/one-communication-tool-you-should-add-your-toolkit)**, Matt Abrahams. A short read, with examples for a job interview, for feedback and for introducing somebody.
3. **[Google's technical writing course](https://developers.google.com/tech-writing/one)**, free. If you only do one part, do [Audience](https://developers.google.com/tech-writing/one/audience). It takes ten minutes, and it's about forgetting that other people don't know what you know.
4. **[Present to executives](https://staffeng.com/guides/present-to-executives/)**, Will Larson. For when the room is senior.
5. **[An example postmortem](https://sre.google/sre-book/example-postmortem/)**, from Google's engineers. What happened comes first and what it cost comes second. The cause is third.
6. **[Write a brag document](https://jvns.ca/blog/brag-documents/)**, Julia Evans. For the other half of the problem: you fixed it, and six months later nobody remembers, including you.

## What this page can't show you

A before and after of me. It's what the people who teach this say, in one place, and it's free.
