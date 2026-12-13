# Q: What’s the best way to learn POSIX shell?

Explains why learning POSIX shell before Bash is no longer recommended, citing ShellCheck, Bash being the default on most Linux servers, and POSIX being rarely required. Points to learning resources such as the Pure sh Bible, a Bash guide and The Linux Command Line, and notes that because even POSIX shell has parameter expansion, sed, awk and tr are not needed as much as often assumed.

First of all, I no longer believe you should first learn POSIX shell for the following reasons:

1.  shellcheck exists, when I need POSIX I can check
2.  bash is the default on most server Linux systems
3.  Usually I’m not being forced to do POSIX

PSA: You do NOT need sed and awk and tr as much as you think! (Because even POSIX shell has parameter expansion.)

-   https://www.grymoire.com/Unix/Sh.html
-   https://www.shellcheck.net
-   https://github.com/dylanaraps/pure-sh-bible
-   https://leanpub.com/bash/
-   Learning the Linux Command Line by William Shotts
-   https://rwx.gg/lang/bash
-   https://mywiki.wooledge.org/BashGuide

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

[ZETID:20210813225908]
https://github.com/rwxrob/zet/tree/main/20210813225908

Chapters:
0:00 Why not learn POSIX shell first
1:49 Books and online learning resources
4:22 Pure sh Bible and Bash guide
5:54 ShellCheck and parameter expansion tips
7:57 Teaching Bash first and when to learn POSIX

`#bash #posix #shellscripting #shellcheck #linux #commandline #programming`

## Category

Education

## Transcription

[00:00:00] And here's another quick video about the best way to learn POSIX shell.
[00:00:04] And I'm glad somebody asked this because we've been talking about Bash today.
[00:00:08] Again, I've been doing a lot of Bash, but, and my position has changed on this.
[00:00:13] So I need a new video.
[00:00:13] Once upon a time, I used to think you should learn POSIX first.
[00:00:19] So, first of all, I no longer believe you should first run POSIX shell.
[00:00:30] And the reason for this is for the following reasons.
[00:00:40] How about that?
[00:00:40] So, the first one is shell check exists.
[00:00:46] Okay.
[00:00:49] Number two, bash is the default, right, on all systems that matter.
[00:00:59] Yes, I'm implying something about Mac by saying that.
[00:01:07] So, I mean, you know, honestly, it's not actually, I mean, you know, that's not completely true.
[00:01:19] on on most server linux systems uh and then uh when i need posix i can uh safeguard myself
[00:01:36] and when it says when i need posix
[00:01:40] i can check so um so where's the best way to learn it
[00:01:49] there are a number of places to learn it one of them is the uh bash bible but this i don't i don't
[00:01:58] i haven't read the whole thing i really really like damon's stuff uh dylan sorry dylan's stuff
[00:02:05] and i i love his writing style and everything lean pub bash it looks like
[00:02:09] this is a really good resource so far now i have not read a lot about that resource so don't judge
[00:02:17] me on that um i might come back and hate it and if so i'll let you know why uh but if i remember
[00:02:25] right he has one of these for uh for shell too uh if i remember right com is it shell
[00:02:40] maybe not interested in this book the shell oh this is different this is by
[00:02:48] oh that's interesting that's by tony riches didn't even know that book existed
[00:02:55] i don't i don't even know if that's a book that i would read but anyway the the other one resource
[00:03:04] i want to talk about because we only have six minutes left i'm going to give you all these
[00:03:07] resources um a number of these resources actually are listed under under my old site
[00:03:14] uh dot gg laying bash this is going to be around for a while but eventually it'll go away
[00:03:21] if if you go there you can read more about my what i say to do with with bash but
[00:03:27] rvxdgg links
[00:03:31] I'm sorry laying a bash
[00:03:32] that will tell you
[00:03:35] about how to learn
[00:03:37] bash and where to go it's actually got
[00:03:38] kind of a survival guide there I don't remember
[00:03:41] if I put sh here
[00:03:43] nope did I do
[00:03:45] did I do POSIX
[00:03:46] nope how about POSIX
[00:03:49] I don't know if I didn't okay
[00:03:52] so the other resource that I was going to tell you about
[00:03:55] though it's still a bash resource
[00:03:57] is Learning the Linux Command Line by William Schatz.
[00:04:13] I love this book, even though it's dated.
[00:04:17] It's one of the only books that takes you all the way through,
[00:04:20] but it's for Bash.
[00:04:21] This isn't for POSIX, right?
[00:04:22] there is a really great
[00:04:24] POSIX
[00:04:25] POSIX
[00:04:27] Shills Scripting Bible
[00:04:29] I'm going to try to find the other reference to this because I haven't seen it yet
[00:04:32] and I heard it's a good one to go to
[00:04:33] if anybody else out there in Twitch land
[00:04:35] has a reference they want to recommend please let me know
[00:04:37] yeah okay so let's do this
[00:04:46] there it is
[00:04:49] PureSHBible that's the one
[00:04:51] let's go here
[00:04:53] I wonder if he has a link to it
[00:04:56] it's yeah but this is
[00:04:59] yeah anyway
[00:05:01] and there are a lot of idioms in here that are
[00:05:04] really valuable like things that you wouldn't
[00:05:06] know like matching substrings
[00:05:08] inside of a string using the
[00:05:10] case statement which is not intuitive at all
[00:05:12] so those are all the kind
[00:05:14] of thing that you might want to get
[00:05:16] with shell
[00:05:17] collection of purebatch
[00:05:20] alternatives, Puristage Bible. Where is the link to the actual? I guess this must be it. I thought
[00:05:28] maybe there was something else here. I guess not. So we're going to go ahead and put that copy in
[00:05:33] there. So that's another one. What else we got? We've got three minutes left. There is a huge
[00:05:40] positive shill like wiki out there that usually pops up in results when you look for it.
[00:05:50] yeah, the bash guide. That's a good one too. I hadn't heard that one.
[00:05:54] Confident link address. So, you know, the problem is, is like, should you use learn bash or should
[00:06:02] you learn shell, posit shell? One of the hardest things about that is distinguishing between the
[00:06:06] two. And that's where shell check is your absolute bestest friend. Seriously, just write code and
[00:06:15] look it up online and then look it up and shell check. And one of the things too, when you're
[00:06:19] doing this stuff uh just i'm going to just put this uh as a public service there psa uh you do
[00:06:28] not need
[00:06:29] sed
[00:06:32] and
[00:06:33] awk and
[00:06:35] tr
[00:06:36] as much as you think.
[00:06:40] You know why?
[00:06:43] Because why?
[00:06:45] Because why?
[00:06:50] Because even
[00:06:52] POSIX shell has
[00:06:54] parameter expansion.
[00:06:55] True.
[00:06:58] i didn't find that out until last year i had allowed myself to do parameter expansion in bass
[00:07:04] bash and and pearl's awesome too i love pearl uh so where's my shell check reference oh i have one
[00:07:13] minute left shell check you gots to have shell check you cannot code without shell check people
[00:07:23] don't even try it it's so good and the wiki is good too what i might recommend is that you
[00:07:28] actually go read the wiki uh it's so well done i mean it's just so well done it's just amazing
[00:07:36] it's it's done in haskell too so which means it's just got kick-ass parsing it's really fast and
[00:07:41] everything it's just so so amazing so make sure you go check out shell check i think i think writing
[00:07:46] code that you want and giving yourself sort of you know challenges and then checking with shell
[00:07:52] check is hands down the best way to learn. If you've never learned how to code at all, then
[00:07:57] that might be a little bit tougher to do. There's the boost out there. I don't know what day of the
[00:08:03] boost it is, but the 2021 boost, we have four or five days where we just do POSIX shell scripting.
[00:08:11] That's it. We do nothing more than POSIX shell. And I'm going to redo that section of the boost
[00:08:18] over the next year to be just Bash. I'm only going to teach Bash from now on. I'm not going to teach
[00:08:25] POSIX at all, because I think it's more important for people to learn Bash because of all its power
[00:08:30] and for the purpose of learning a shell language in the first place. If you're being forced to
[00:08:34] write a POSIX shell script, there's usually a good reason, and that's usually not that common.
[00:08:42] usually you are being forced to do bash, to do POSIX, not the norm. Okay. So if you're being
[00:08:55] told like I was at IBM that thou shalt write code that's going to run on AIX and Solaris and
[00:08:59] everything else, then learn to write POSIX and learn ShellTrack. Otherwise, learn bash,
[00:09:05] just learn bash. It's so much more powerful and safer. I know this is going to sound crazy with
[00:09:10] shell chalk and everything else that is in Bash's history, but it is easier to write safe code in
[00:09:16] Bash than it is in POSIX shell. It's much, much safer. So learn Bash first is the reason I'm going
[00:09:23] to teach Bash first from now on. And if you want to, you know, stay tuned for those videos, we'll
[00:09:27] put that into a series at some point. When I say put it into a series, I don't mean playlist. It'll
[00:09:32] probably be like a Zettelcast and readme.md file that you just click on and it'll take you to all
[00:09:38] the videos that put together all of the shell stuff. But over time, this video will probably
[00:09:41] become a part of that series as well. I think bash is one of the most important, if not the
[00:09:48] most important language people should learn. And that is a very, very unpopular opinion.
[00:09:52] But I don't care.
