# Interactive Git Staging with git add -p: Commit One Hunk at a Time

Shows how to use git add -p (or git commit -p) to stage changes one hunk at a time, so unrelated edits in the same repository or file can go into separate commits. Walks through the prompt options, including skipping hunks or files, and experiments with manually editing a hunk to include only certain lines.

git add -p  or  git commit -p  opens up an interactive "hunk" add or commit. Play around and practice to figure it out. But it is rather useful. It's mostly just a matter of knowing "partials" or "hunks" exist. I didn't.

Chapters:
0:00 Interactive staging with git add -p
0:56 Splitting unrelated changes into separate commits
2:15 Help menu and hunk prompt options
3:38 Trying manual hunk editing
5:32 Choosing which lines of a hunk to stage
6:32 Restoring changes and final advice

`#git #gitadd #commandline #versioncontrol #terminal #coding`

## Category

Science & Technology

## Transcription

[00:00:00] so we got a question here at the top of the hour uh how do you do interactive git staging so this
[00:00:04] is something that somebody told me about i can't even remember where uh but the short answer is
[00:00:09] uh git add dash p now you can actually also do or uh
[00:00:18] git um commit dash p but i i started doing add better um uh opens up
[00:00:30] and interactive hunk, you know, add or commit.
[00:00:39] So let me show you what I mean.
[00:00:41] I mean, I actually just finished some stuff here,
[00:00:43] so I don't think I've got anything ready to do here.
[00:00:45] I just kind of finished it.
[00:00:47] Let's see if I, yeah.
[00:00:50] So you normally do get HTTP.
[00:00:51] Yeah, there's no changes.
[00:00:53] But I'm trying to decide how I could do this.
[00:00:56] If I were to put, like, a change.
[00:00:59] This is useful when you have made several changes
[00:01:04] for different things in the same repo
[00:01:05] and you're because you forgot, which I do all the time.
[00:01:10] I changed this one thing, and I changed this other thing
[00:01:12] over here, right?
[00:01:13] So let's do that.
[00:01:15] So if I had keg.go, and I'll print it on my code base,
[00:01:26] another thing. So if we did git add-p, you get this stage, this hunk. So it's actually one of
[00:01:37] the better things about git is that you can have a single file that's got maybe four or five changes
[00:01:43] in it, and each change is a different hunk. And you can go into that file and say, oh, well,
[00:01:48] that change was related to this one thing I want to commit, and this other change is related to
[00:01:53] this other thing I want to commit. So you can go through interactively and you can find all the
[00:01:56] stuff that goes together with a single commit and then make a commit that has a message that
[00:02:02] summarizes those changes. And then you go back and do it again for as many times as you need
[00:02:06] to get them all in. Now, sometimes there's overlap, you know, and then you just end up committing the
[00:02:10] whole thing and making a summary of that. And I've had to do that on occasion. And if you want
[00:02:16] the help on this. You just push question mark. And where is it? Stage this hunk, question mark.
[00:02:26] I wonder what that, oh, here we go. So stage this hunk, that's yes, that means yes, I want to put
[00:02:32] this in, this one little hunk. Do not stage the hunk, no. I mean, skip it. Quit. That takes you
[00:02:38] out of the entire thing. This will go through every single hunk in every single file that's changed.
[00:02:45] you know one at a time and then stage this hunk and all later hunks in the file so
[00:02:49] if you know that you wanted to leave out one thing and then you want to add everything else
[00:02:56] then it'll just say yes yes yes yes to everything else and that's the trusting that all those hunks
[00:03:00] i don't ever do that because i just don't always know um that all the rest of the stuff is going
[00:03:04] to be the same thing so i'm gonna add um do not stage this hunk or any of the later chunks in the
[00:03:08] file um in this file by the way so i guess that means i guess you know what i got to start using
[00:03:15] this because it looks like this only applies to that file so maybe you want to skip the whole
[00:03:20] file thank you for the follow maybe maybe that's a maybe that's a file that you want to skip
[00:03:27] entirely and i've never done that but i think i need to start because that
[00:03:29] you know you might remember that a lot of your changes were in one file if you've done your
[00:03:34] code organization p just means partial yeah uh parts of the file and manual edit of the
[00:03:41] the current healing hunk so you can do e and that will pop you into to this and then you can go in
[00:03:47] and make changes to that specific thing it's like oh i didn't want that or i wanted to take that out
[00:03:51] um and that might end up not being a hunk anymore in fact i kind of want to try that
[00:03:56] if i what if i do e oh see i i don't oh look at this i've never i've never done this this is fun
[00:04:04] and dangerous i'm gonna take this out no i don't want that i left a print in there oh my god this
[00:04:10] is going to be so cool let's see remove the plus lines to make them blank lines contacts remove
[00:04:14] plus lines delete them i'm starting with with with uh will be removed interesting interesting
[00:04:23] doesn't make sense it will it will ask you to retry it i have never done this part before
[00:04:28] yeah this is this is kind of fun oh your edit your edited hunk does not apply edit again yes
[00:04:34] okay i've never done that i haven't i haven't got into it that deeply so so computer nerds
[00:04:39] to helping me out thank you so so apparently yeah if I don't want that there I gotta do the comment
[00:04:44] huh all right that's cool I never know you know what that's kind of neat because that way I could
[00:04:50] like all those stupid leftover print statements because yeah I use print okay sue me uh for
[00:04:55] debugging I could like just go in there the ones I am while I was doing my commit I could actually
[00:04:59] edit on the fly hmm I learned something today I that's I've never tried that before anyway
[00:05:04] So, your
[00:05:06] edit hunk does not apply. Edit again.
[00:05:07] Oh, man.
[00:05:10] Your hunk does not apply.
[00:05:16] Yes, I guess I want to edit again. How come I can't
[00:05:20] get it safe? Remove.
[00:05:22] Let's see. To remove minus lines, make
[00:05:24] them blah.
[00:05:24] To remove plus lines, delete them. I did.
[00:05:27] Uh, I don't
[00:05:32] understand you're telling it to what to add and what to not add you can't edit the actual content
[00:05:39] oh really damn damn oh i see you can like go in there and say oh i want this line but not this
[00:05:46] other line oh i see okay yeah no i don't want that but i i get your point yeah so i mean no
[00:05:54] i'm going to skip that and no i'm going to skip this right so i don't want to do either of those
[00:05:57] but that that means you can so like if you're if your hunk that's cool because if your hunk
[00:06:02] overlapped right so you have two commits in there and your hunk overlapped because they were next
[00:06:07] to each other somehow you could go into that hunk and like make it no i only want these lines from
[00:06:11] this hunk wow i gotta start doing that more yeah i haven't been doing that i just use it as a as a
[00:06:17] baseline way to separate this stuff but that's super cool i'll have to try that again i'm an
[00:06:21] operations person i'm not a software i mean i have done software engineering by trade but but
[00:06:27] i don't do it all the time every day so i'm always learning something new uh and somebody
[00:06:30] asked the questions without going to it so yeah so obviously in this case i i just want to get
[00:06:34] restore my entire my entire directory i don't i don't want any of those changes i just threw out
[00:06:40] all my changes uh please tell me i didn't commit to anything damn it i i actually i think
[00:06:50] no oh i just haven't pushed my last change okay never mind that's fine that's the last thing i
[00:06:56] just did I just need to push it so I haven't done because I'm making other changes so no no worries
[00:07:00] there uh and ready to commit so I mean that's it so just you know go play around with it uh play
[00:07:06] around and practice uh to figure it out uh but it is rather useful I mean it's mostly just a matter
[00:07:15] of knowing about it um of knowing uh partials or hunks uh exist i didn't i didn't know before
[00:07:28] i didn't uh so hopefully that'll that'll help you out
[00:07:33] and that's really all there is to this video go play with that bye
