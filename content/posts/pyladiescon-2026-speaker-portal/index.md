---
title: "The PyLadiesCon Speaker Portal: Built for the Conference, Owned by the Community"
subtitle: "No spreadsheet, no Drive folder, no waiting for the features organizers asked for"
slug: "pyladiescon-2026-speaker-portal"
date: 2026-12-02T09:00:00-08:00
draft: false
description:
  "PyLadiesCon 2026 is this weekend, and its whole program ran through a speaker portal the community owns, instead of a
  Google Form, a Sheet and a Drive folder. A tour of what it does, and of the features organizers asked for along the
  way."
images:
  - /posts/pyladiescon-2026-speaker-portal/pyladiescon-2026-speaker-portal.jpg
hero: /posts/pyladiescon-2026-speaker-portal/pyladiescon-2026-speaker-portal.jpg
tags:
  - PyLadiesCon
  - PyLadies
  - Django
  - Open Source
  - Conferences
  - "No more spreadsheets"
---

The [PyLadiesCon 2026 schedule](https://2026.conference.pyladies.com/en/schedule) is published,
[registration is open](https://pretix.eu/pyladiescon/2026), and the conference is happening this weekend, 5 to 7
December, online as always. Workshops, panels, and PyJam performances. Go have a look, and subscribe to the calendar
while you are there.

This year is a little different for me. I am not organizing PyLadiesCon. I took part as an open source contributor and
maintainer of the [PyLadiesCon portal](https://github.com/pyladies/pyladiescon-portal), and what I built for this
edition is the speaker portal: the place where every speaker on that schedule was invited or proposed their session, and
where every session was tracked, scheduled and published.

With the program now public, this post is a tour of what the speaker portal does this year: how speakers are invited,
how videos and transcripts move, how the schedule is published, and why it matters that the community owns it. First, a
little context on why it needed to exist.

## How it used to work

In the editions I organized, PyLadiesCon ran a real call for proposals on pretalx, with almost 200 proposals. Once the
program was accepted, though, the speaker data was exported into spreadsheets, and that is where the team actually
worked. Recorded talks and other files went into a Google Drive folder.

This year is a [special edition](https://conference.pyladies.com/2026-special-edition/). There is no call for proposals,
and there are far fewer speakers, so the team could not justify running a pretalx instance. The first plan was Google
Forms: one to collect details from the workshop speakers, one for the PyJam performers, one for the chapter videos, with
the answers landing in a spreadsheet and the files in Drive. But hadn't I just given a whole talk at PyCon US about
running PyLadiesCon without spreadsheets?

## The form optimizes for the wrong person

Here is the thing about a Google Form: it is a very good tool. It makes data entry painless for the dozens of speakers
who have to fill it in. That is exactly its problem. It optimizes the one part of the process that did not need
optimizing.

A speaker fills in the form _once_. It does not matter much which form you put in front of them: a Google Form, a
Typeform, a page in a portal. They type their bio, attach a photo, hit submit, and they are done with it for the year.
Making that one moment 10% smoother buys almost nothing.

Meanwhile the organizers are the ones who live in this data. They open the sheet in the spring to plan, in the summer to
chase bios, in the fall to schedule, in November to build promo cards and run post-production, and in December to send
the final emails. They answer "did she send her photo?" twelve times. They find out that the form field was free text
and now there are four spellings of the same timezone. The form made the speaker's two minutes easy and handed the
organizers the other eleven months.

## What the spreadsheet could not do

A form collects data. A spreadsheet stores it. Neither of them _manages_ anything. There is no application layer, so
every step in between was a person.

Here is what "a person" meant:

- **Status lived in cells.** "Bio received", "promo done", "scheduled", "video uploaded" were columns, and whoever
  touched the speaker last was supposed to update them. They often did not, because updating a spreadsheet is nobody's
  actual job.
- **Speakers could not see any of it.** They had no idea whether we had their bio, whether their promo card was in
  progress, or who was working on it. Every question was an email, and every email was a thread with three organizers
  CC'd.
- **Files lived somewhere else.** You cannot attach a video or a photo to a spreadsheet row. Speaker photos, slides and
  recorded talks had to be uploaded to Drive, and then someone had to track them in the spreadsheet: a link pasted into
  a cell, or a "photo received" column ticked by hand. And every link anyone shared, in the sheet, in an email, in
  Discord, was a string like `https://drive.google.com/file/d/1aX9kQ7vZpL3mT0bWcY8rHnE2uJ5sDfGq/view?usp=sharing`.
  Nobody can tell from that whose talk it is, or which version. The file and the row that described it were two separate
  things, kept in step by a person. If a speaker deleted their file, or uploaded a new version, the spreadsheet had no
  idea. Which one is current? Is the link still good? Has anyone looked at the new one? Nobody could tell without
  opening the folder and checking.
- **The video pipeline was manual all the way down.** A speaker uploaded their recorded talk to a shared Drive folder.
  Then one of us downloaded it, ran Whisper on a laptop, cleaned up the transcript, and uploaded the transcript back to
  Drive. Then we updated the spreadsheet. Then we tried to remember who had been told.
- **Every message was one to one.** "Your transcript is ready, please review it." "The final cut is up, please approve
  it." "Your slot moved." Each of those was an email, written by hand, to one speaker at a time. For the first few
  speakers that is fine, even nice. But updates rarely go to just one person. When the same news has to reach a dozen
  speakers, each with their own session, their own file and their own timezone, writing them one by one stops working.
  Someone gets missed, someone gets the wrong link, and the spreadsheet is supposed to say who was told, if anyone
  remembered to update it.
- **The schedule was another copy.** Once the program was settled, it was typed again into the website, and every change
  after that was a change in two places.
- **None of it scaled.** With a handful of speakers, a spreadsheet is fine. You copy a row from the form responses into
  the working sheet, paste a bio into the website, drag a row up so the sessions stay in order, and it all fits in your
  head. That works only to a degree. Every new speaker adds another row to copy, another cell to keep in sync, and
  another place for a paste to land one row off. The work grows with every record, and so do the mistakes.

Every one of those steps is small. Together, across dozens of speakers, they are an entire volunteer's conference.

## What the speaker portal does instead

The portal is the system of record now. And because it knows what a speaker is, it can do the repetitive work itself, in
a way that scales. When the schedule is confirmed, each affected speaker gets one email about their own slot. When the
team shares a file, the speaker hears about it in their next daily digest. Each person gets their own notification, only
when there is something for them, whether there are five speakers or fifty.

### Speaker outreach

In this edition, speakers are invited directly, one by one, instead of through a wide open call for proposals. To be
honest, even when we run a CFP, we still end up inviting speakers individually to submit their proposals. It is one of
those things conference organizers know in their heads: the most effective way to get speakers to your event is to
actually invite them.

**So we need to optimize the process of inviting speakers and reaching out to them.**

Do you know how we did this before? Yes, you guessed it: through a spreadsheet. Every conference I have helped organize
has had this spreadsheet. A list of the speakers we want to invite, with a column for who should write to each one. The
assignee writes the email by hand, from their own inbox, and then is supposed to come back to the spreadsheet and mark
that it was done. Sometimes they do.

![A mock-up of a spreadsheet with made-up names, titled "Speakers to invite (FINAL) (copy) (2)". Columns are Speaker, Email, Invited?, Who emails, When and Notes. The Invited? column says yes, Yes, no?, TODO, x, or nothing. Dates are written four different ways. One speaker appears twice with two addresses, and the notes say "who is doing this one", "I think Sam emailed her? check with Sam", "reply went to Lena's personal email" and "moved up from row 14". The tabs at the bottom are To invite, Confirmed, Old - don't use, and Sheet7.](images/invite-spreadsheet-mock.png)

In the portal, organizers only need two things: a name and an email address. They add the presenter, write a personal
note if they like, and press Send. That is it: one click, instead of going back and forth between their inbox and the
spreadsheet. The speaker then clicks a link and signs up.

![The presenter page for Daniela Ruiz in the portal, shown with sample data. Below her name and email address, a card says "Not invited yet." with a Send invitation button, an "Invite to" choice set to the conference in general, an optional role, and a personal message box with a note inviting her to run a workshop, followed by a Send button.](images/invitation-form.png)

**This solves two problems at once:** reaching out to speakers, and keeping a record that we did. Sending the invitation
and recording it are the same action, so nobody has to come back and tick a box. The presenter's page says when the
invitation went out, whether it has been opened, and whether it has been answered, and it can be resent or cancelled
from the same place.

![A presenter page in the portal, with sample data. A status card says "Invited on 2 December 2026, 22:31 UTC, not yet accepted. Not opened yet." with a Resend invitation button. Below, an Invitations table shows the invitation as Sent on 2 Dec 22:31, with empty Opened and Answered columns, and Resend and Cancel buttons.](images/invitation-record.png)

And instead of the spreadsheet, there is the Presenters list. Same people, but every status in it is kept by the portal,
not typed in by whoever remembered: who has not been invited yet, whose invitation was sent, opened or accepted, and who
on the team is looking after each of them.

![The Presenters list in the portal, shown with sample data and the same made-up names as the spreadsheet mock-up. Columns are Name, Email, Session, Discord, Invitation and Liaison. The Invitation column shows a green Accepted, a yellow Opened or Sent, or a dash for not invited yet, and the Liaison column names the organizer or volunteer for each speaker.](images/presenters-list.png)

Speakers can also propose a session themselves, and an approved proposal works just like an accepted invitation.

### Speakers upload videos to their own session

Some sessions at PyLadiesCon are presented live, but many arrive as a video: pre-recorded PyJam performances, the
PyLadies chapter highlight videos, and this year the panel discussions too
([here is why panels are pre-recorded](https://conference.pyladies.com/2026-panels-prerecorded/)).

Before, speakers uploaded those videos to Google Drive. But Google Drive is not a video player, and we have one more
constraint: every video has to fit within a time limit. To be honest, in the past we have had to speed up a speaker's
video to 1.2x because what they sent was too long. There was no way to know until one of us downloaded the videos one by
one, checked how long each was, and wrote to the speaker about it, often long after they had uploaded it, when there was
no time left to record it again.

And the video pipeline itself lived in a spreadsheet: one row per talk, and one column for every step a recording went
through. That is 26 columns, and every one of them a step someone had to remember to update by hand.

Here is an example of what that spreadsheet looks like. I have fictionalized the data, but the column headings are real.

[![A mock-up of a very wide spreadsheet titled "PyLadiesCon program + video tracking (MASTER - do not sort!!)", with the real column names from a previous year and made-up data. The 26 columns are Duration, Start_UTC, End_UTC, TYPE, PRETALX CODE, MAIN STREAM, SPEAKER/S, Lang, Status, Raw Vid, MC recording, Video Check, Captioning, MC Captioning, Captioning check, Post Prod upload, Final vid check, Name of Live MC/Moderator, Youtube link, Video URL, Video Card link, Talk Captioning Link, Final captioning link, Final Video link, VCA and Notes. Rows are a mix of green ticks, yellow "in progress" and "waiting", red "too long" and crosses, and empty cells. Notes include "said she uploaded it to Drive but I can't find it", "new version uploaded?? which one is final. ask in #video" and "WITHDRAWN - don't delete row, formulas break".](images/video-spreadsheet-mock.png)](images/video-spreadsheet-mock.png)

"Oh, this is too small, I can't read anything on it!"

Yes. That is exactly the problem. **You cannot attach a video or a photo to a spreadsheet**, and past a certain number
of columns, you cannot even read it.

Now, the speaker uploads the video to their own session, and the portal does the first round of post-processing on its
own the moment the upload finishes. It checks the length against the limit within seconds, and it starts a transcript
(more on that below). If the video is too long, the speaker sees it right away on their session page, "over the
10-minute limit. Please upload a shorter cut.", instead of waiting for one of us to get to it.

![A performer's "Your video" card in the portal, shown with practice data: performance.mp4, 8.3 MB, with a Download link and a Preview fold. A green bar shows the length against the limit, "2 min 00 s of 10 minutes", above a "Replace it" upload form and a "Delete my video" button.](images/video-upload-panel.png)

The [video upload announcement](https://conference.pyladies.com/2026-video-uploads/#see-how-it-works) on the PyLadiesCon
blog has short screen recordings of the whole flow: uploading, sending a new take, and removing a video.

The part organizers noticed first is that **the video can be watched right away**. It plays in the browser, streamed
from storage, not downloaded first. Nobody has to download a multi-gigabyte file just to see whether it is the right
one.

Much of what those 26 columns tracked now lives on the session's files, and organizers see it for every session in one
list, without opening a single file: a thumbnail of each video, which version is the latest, how long it is, whether a
final cut exists, and which sessions have not uploaded anything yet.

![The Sessions list in the portal, filtered to PyJam performances and shown with sample data. Columns are Title, Type, Presenters, Status, Slot, Videos and Liaison. The Videos column shows a thumbnail of each uploaded video next to its details, per session things like "raw v1 · 6 min 12 s, no final cut", "raw v2 · 9 min 48 s", "raw v1 · 8 min 42 s, final cut v1", or "no raw video" for the one session that has not uploaded yet.](images/sessions-videos-list.png)

The post-production editors, who work on their own machines, get a bulk download instead of a Drive folder: a
predictable folder layout plus a `manifest.csv` with every session title, presenter, version, duration and reviewer
note. A CSV is an export here, not a working document. The spreadsheet is something you get _out_, never something you
type _into_.

### Transcription is one button

This is the one I am most happy about. When a video lands, and the edition has automatic transcription switched on, the
portal's own worker extracts the audio, runs Whisper on it, and writes a WebVTT transcript back as a new file on the
session. An organizer can also press "Transcribe this" on any video. If something goes wrong, the error is on the page,
not in someone's terminal history.

![A session's Files tab in the portal, shown with sample data. The raw video row is open, with a thumbnail, Preview, version history, title and reviewer note fields, and a "Transcribe this" button. Below it is the machine transcript of that video, a WebVTT file at version 3, tagged with a yellow "machine draft · faster-whisper/tiny" badge.](images/transcribe-this.png)

The transcript is marked as a **machine draft**, with the engine and model on it, so nobody mistakes it for a person's
work. A reviewer downloads it, fixes it, and uploads the corrected version. That becomes the next version of the same
file, and the draft is superseded, not lost.

Whisper (faster-whisper, on CPU) runs inside the portal's own worker, not through a hosted API. A hosted service would
be faster and better at hard audio. It would also send performers' recordings to a third party, need a paid key, and
have to be disclosed in the performer guide. This way, no recording ever leaves the portal's infrastructure.

### Speakers get told

When the team has something for a speaker to review, a transcript to check or a final cut to approve, we do not write
them an email. We press **Share** on the file. That one click puts it on the speaker's session page under "Files from
the team", and the speaker gets an email about it in their next daily digest, listing everything newly shared with them.
Every email the portal sends leaves a record that the person it went to can read, so "did we tell her?" has an answer
that is not "I think so".

![The "Files from the team" card on a performer's session page, shown with practice data. It lists the final cut with the intro and outro, a transcript reviewed by the team, and a poster for the performance, each with its kind, version, file name, size and date, a Download button and a Preview fold.](images/video-team-files.png)

The video upload announcement also has a recording of the speaker's side of this: finding the files the team shared, and
approving the final cut.

### One schedule, published everywhere

Organizers build the program in the portal, on a grid of Discord channels and time slots, then confirm it with the
speakers and publish it. The [organizer guide](https://pyladiescon-portal-docs.netlify.app/user/organizer_schedule/) has
a short screencast of each step.

Once it is published, the schedule is never typed in again anywhere else. The portal is the single source of truth, and
it hands the program out in whatever form someone needs:

- **A JSON API**, read-only and open to anyone, under `https://portal.pyladies.com/api/v1/2026/`: `schedule/`,
  `sessions/` and `presenters/`, plus one session or presenter by its slug. Only published sessions are in it, and only
  the bios of presenters who have not opted out.
- **Widgets** for a website: one script tag drops the program into a page, or an iframe where scripts are not allowed. A
  change in the portal shows up without a rebuild.
- **Calendar feeds**: `schedule.ics` for the whole conference and `sessions/<slug>.ics` for each session, so a
  subscription moves when a slot moves.

That gives anyone who wants to show the schedule the freedom to display it their own way. If the built-in widget is
enough, they drop it in and they are done. If they want a custom view, they build it themselves from the API. The
[PyLadiesCon 2026 site](https://2026.conference.pyladies.com/en/sessions) does the second: it is a static Astro site
that reads the API when it builds and renders the schedule, a page per session and a page per speaker in its own design.
Each room carries its Discord channel id, so a bot can post into the right channel without keeping its own mapping.
However it is shown, it is the same schedule.

Here is the custom view, on the [live PyLadiesCon 2026 schedule](https://2026.conference.pyladies.com/en/schedule/): the
calendar buttons, a link per kind of session, and the program laid out by day and room, all drawn by the site from the
portal's data.

![The top of the PyLadiesCon 2026 schedule page on the conference site. A "Subscribe to the whole schedule" box offers Google Calendar, Apple Calendar or Outlook app, Outlook.com and Download .ics file buttons. Below are links for the full schedule and for each kind of session (Sponsor Talk, Panel, PyJam performance, Workshop, Sprint), links for the three days, and the start of Day 1 with Main Stage and Workshop columns: the opening, a sponsor talk, a panel and a PyJam performance, each with its time, kind, title and presenters.](images/conference-site-schedule.jpg)

## Meaningful addresses, on purpose

You may have noticed there is no id number in any of the session or speaker addresses in this post. That is a decision I
argued with myself about.

Nothing a speaker or the public can see is addressed by a number. Look at the conference site: a session lives at
[/en/session/python-ai-and-cybersecurity-securing-the-autonomous-future](https://2026.conference.pyladies.com/en/session/python-ai-and-cybersecurity-securing-the-autonomous-future),
and a speaker at [/en/speaker/lais-carvalho](https://2026.conference.pyladies.com/en/speaker/lais-carvalho). Not
`/session/42/`. The portal and the API use the same slugs, so a session has one name everywhere: its portal page, its
API entry, its calendar feed, and its page on the conference site.

Our ecosystem goes both ways on this. PyCon US addresses a talk by number, as `/2026/schedule/presentation/101/`. PyCon
AU uses a short code, `/program/37HNHZ`, the kind pretalx generates. EuroPython, on the other hand, uses the title, as
in `/session/a-tour-of-the-module-itertools`, and so does PyTexas, as an anchor on its talks page:
`#hot-pathlib-not-string-paths`. Numbers and codes are perfectly reasonable engineering choices: they are unique, stable
and cheap. But I had two reasons to go with names.

The first is the one you would expect: **the whole point of leaving the spreadsheet was to stop sharing gibberish
links.** If a speaker pastes their session address into Discord, it should say what it is.

The second reason is quieter. A numeric id is a creation counter. `/session/42/` tells a speaker that forty-one sessions
were thought of before theirs, and a low number reads as "first" or "more important" whether or not anyone means it. A
presenter should see their own name in the address, not a number that hints at their place in line.

So sessions and presenters carry a slug, unique per edition, derived once from the title or name and never rotated when
the title changes, so an edit never silently breaks a link. Organizers can correct a slug, and the form says what that
breaks. Non-Latin names are transliterated rather than dropped, so 李华 is `/presenters/li-hua/` and nobody gets a
numbered placeholder for having a name outside the Latin alphabet. Numbers stay in the addresses nobody shares: the
button actions, the organizer-only pages, the invitation tokens.

## Built for this conference, owned by the community

There is a version of this story where PyLadiesCon signs up for a hosted conference platform and adapts its process to
whatever that platform does. Plenty of conferences do that, and it is a fine choice when the platform's way of working
is your way of working. PyLadiesCon's way of working is its own: the rooms are Discord channels, the post-production
pipeline is the team's pipeline, and the code belongs to the community.

The portal and the conference site are still getting pull requests, even today, days before the conference. Most of them
started the same way: an organizer ran into a bug, an issue or a limitation, told me about it, and a few hours later the
thing they needed was up. A few from this past week:

- **Mark as accepted.** Some speakers confirm in a Discord DM or in person and never open the portal's invitation email.
  The portal had no way to record that. Georgi asked in the afternoon; the button was merged that evening
  ([#479](https://github.com/pyladies/pyladiescon-portal/pull/479)).
- **Sprints as one block.** Several sprints run at the same time, each its own session in its own room, the same shape
  as PyCon US's poster session, as Cristián pointed out. This morning Abigail told me the schedule made them look like
  they happen one after another. By the afternoon the site showed them as a single sprint card that links to the list of
  projects, and each kind of session had its own schedule page
  ([#16](https://github.com/pyladies/global-conference-2026/pull/16)).
- **Rooms without the admin.** Organizers can add, edit and retire rooms from the portal itself instead of the Django
  admin ([#481](https://github.com/pyladies/pyladiescon-portal/pull/481), merged this evening).

Here is how two of those went, straight from Discord.

![Discord conversation on 28 November 2026. Georgi Ker notices that speakers who did not accept their invitation are not shown, though they were present, and asks whether to change their status in the Django admin. Mariatta replies that ideally they accept from their own account, but it can be changed in the admin. Georgi answers that there seemed to be no option to change the status, adding: "But the schedule looks great!"](images/georgi-mark-as-accepted.png)

Solved in [#479](https://github.com/pyladies/pyladiescon-portal/pull/479), merged about three hours later.

![Discord message from Abigail Mesrenyame Dogbe at 10:01 AM: "do you think it is a good idea to add '(Happening Concurrently)' to 'Sprints Sessions' on the schedule to help people know that they are happening at the same time. Listing it on the schedule in a manner that has time on the left side is making people think they are all happening at different times on the schedule, even though the time period it is clearly stated at the top."](images/abigail-sprint-question.png)

![Discord message from Mariatta Wijaya at 1:51 PM: "what about this alternative. The schedule shows the Sprints as one block, and shows how many sprint projects. Then when clicked, it will take us to another section showing just all the sprint sessions. I think this will scale better with more sprint projects." Two screenshots show the schedule with one sprint card, and a row of sprint project cards.](images/sprint-card-proposal.png)

![Discord message from Mariatta Wijaya at 4:23 PM: "Ok great. This is now live", with a link to the schedule.](images/sprint-card-live.png)

Solved in [#16](https://github.com/pyladies/global-conference-2026/pull/16), the same afternoon.

![Discord message from Abigail Mesrenyame Dogbe at 4:29 PM: "I really appreciate you working on this. The portal has been such a great tool to work with."](images/abigail-thanks.png)

And here is what it looks like on the live schedule: one Sprint Sessions card next to the workshops, and the sprint
projects listed below it.

![Day 3 of the live PyLadiesCon 2026 schedule. Main Stage has the closing remarks, the Workshop column has three workshops, and the Sprints column has a single tall "Sprint Sessions" card from 8:00 AM to 4:00 PM with "Sprint projects: 3" and a "See all sprint projects" link. Below, a Sprints section lists the three projects as cards: Learn to contribute to Django, Skrub Sprint, and Sprints for the Python Community and Conference Organizers Toolkit, each with its presenters, a short description and a Read more link.](images/conference-site-sprints.jpg)

With a tool you do not own, each of those is a feature request, and then you wait, or hope, or pay for a higher plan. In
an open source community like ours, we do it ourselves. It helps that the community owns both sides, the portal and the
website, so a fix can go wherever it fits best. Mark as accepted was a change in the portal. The sprint card was a
change only on the website, because the portal's API already had everything the site needed.

Requests like these are too specific to one conference to ever make it onto a vendor's roadmap. That is exactly why they
matter. They came from the people running this conference, about how this conference works, and when the community owns
the code, that is reason enough to build them.

## Spreadsheets and forms are not how you run a conference

This is the same argument I made at PyCon US this year, in my talk
[No More Spreadsheets! Building PyLadiesCon Infrastructure with Python and Django](https://www.youtube.com/watch?v=bU_6lovnre0)
([recap here](/posts/pycon-us-2026-recap/)). A form is a way to collect a fact. A spreadsheet is a way to store it. A
shared folder is a way to hold a file. None of them know what a speaker is: what they still owe the team, what the team
still owes them, or that their video has been sitting there for a week with no transcript. Someone has to remember all
of that, and that someone is always an organizer.

That works for a small event with a handful of speakers. It does not scale. Running a conference is not simple work:
dozens of speakers, each with their own session, files, deadlines and timezone, and a small team of volunteers keeping
all of it moving at once. Every speaker you add means more rows to copy, more emails to write and more things to
remember, and the spreadsheet does none of it for you.

PyLadiesCon ran that way for years, and it worked only because volunteers absorbed the cost. They gave their time to
copying rows, downloading files one by one and writing the same email again, instead of giving their skills: designing,
programming, mentoring speakers, building the community. This year, the portal carried much of it instead. 🙅‍♀️

The portal is open source at [github.com/pyladies/pyladiescon-portal](https://github.com/pyladies/pyladiescon-portal).
It is a Django app, on Python 3.14, and it runs on the PSF's Cabotage infrastructure.

So where do all those videos, photos and transcripts live, if not in Google Drive or Dropbox? In a DigitalOcean Space: a
private bucket that only the portal can read and write. Speakers upload straight into it, and every preview or download
is a short-lived link the portal signs for that one person. It costs me $5.60 a month.

<div class="callout"><strong>Disclosure:</strong> if you sign up for DigitalOcean with <a href="https://m.do.co/c/68b3b7813ea8">my referral link</a>, I receive $25 in credit once you have spent and paid your first $25.</div>

The full design is written up in the portal's docs: the
[speaker portal architecture](https://pyladiescon-portal-docs.netlify.app/architecture/speaker-portal/), including the
parts built differently from the plan, and the shorter page on
[session and presenter addresses](https://pyladiescon-portal-docs.netlify.app/architecture/session-and-presenter-addresses/)
for the slug decision above.

## What's next

As developers, if someone writes the same function three times in a pull request, we block it and ask them to refactor
it into something reusable. Now think about conference organizing. As I said earlier, every conference I have helped
organize has had the same spreadsheet. Every community has its own copy of the same forms and the same sheets, copied
and pasted again for next year, and the year after that. **Why are we not holding our community organizing to the same
standard we hold our code?**

So I am taking what I learned building this portal and working on making it repeatable and reusable for other events
too. Here is a hint: the next event on my list is the Maintainers Summit at PyCon US. I have some special news to share
about that next week. Stay tuned. 👀

## Thank you

Thank you to the PyLadiesCon 2026 organizing team: Georgi Ker, María José Molina, Abigail Mesrenyame Dogbe, Naa
Ashiorkor Nortey, Vicky Twomey-Lee, Denny Perez and Cristián Maureira-Fredes. Thank you for using the speaker portal for
real, with real speakers and real deadlines, and for telling me every time something was missing or confusing. Every one
of the features in the "owned by the community" section above started as one of your messages.

And thank you to the speakers, for bearing with us. I know the portal is a brand new tool, and I know you are used to
filling in a single Google Form for other events. Accepting an invitation, signing in and uploading a video is a little
more work than that. But trust me: on the organizers' side, it simplifies things a lot. As of today, the portal is
tracking 30 published sessions on the program, from 9 workshops, 8 PyJam performances, 6 panels and 3 sprints to the
opening and closing, and 48 presenters with a public page. Sixteen of those sessions arrive as a video. That is a lot of
rows nobody had to copy.

And thank you to the PSF Infrastructure team for hosting the portal on Cabotage. They have been very supportive since
the very beginning, and the portal would not be running without them.

See you at [PyLadiesCon](https://2026.conference.pyladies.com/en/schedule) this weekend!
