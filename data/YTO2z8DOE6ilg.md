# Playing the Shell Game: Learn POSIX sh First, Use Any Interactive Shell You Want

Explains the difference between lightweight scripting shells such as ash and dash and feature-rich interactive shells such as bash, zsh and fish, with some history and examples from Alpine and BusyBox containers. Argues that any interactive shell is fine, but POSIX shell should be learned first for scripting, and shows how a bash-style loop can silently misbehave in BusyBox.

Latest reasons to learn POSIX (/bin/sh,/bin/dash,/bin/ash) shell before anything else for scripting, and whatever you want for your interactive shell (bash, zsh, fish, etc.) Which one does BusyBox use?

Chapters:
0:00 Introducing the shell game
1:26 Why your interactive shell doesn't matter
2:12 Default shell in Alpine and BusyBox
4:29 History of Bourne, ash and dash
6:02 Why Debian switched scripts to dash
7:29 Scripting shells versus interactive shells
10:03 Learn POSIX shell scripting first
12:51 Bash-style loops can silently fail
14:54 Choosing an interactive shell and prompt
16:58 Adapting a Bash prompt for Zsh
19:16 Final advice on POSIX and containers

`#shell #posix #bash #shellscripting #linux #busybox #zsh #containers`

## Category

Science & Technology

## Transcription

[00:00:00] what mail client am i using uh proton mail all right so making a new video about shells the shell
[00:00:07] game and god knows we talk about this all the time there's there's there's like four topics that
[00:00:12] keep rolling around every time uh what is your editor what's your linux distro uh what's your
[00:00:20] window manager what's your shell and so we're going to talk about the shell game right now and
[00:00:26] how the shells literally have been swapped out from under you over time over a little bit about
[00:00:32] the history of shells and what they are what is the shell i put the fish on because shells by the
[00:00:38] way there is a shell called fish this always freaks people out because when they i i've this
[00:00:43] is actually ascii aquarium you give all the credit due but fish which is also a shell very popular
[00:00:48] shell uh in my system doesn't doesn't make a fish shell at all it makes this so um let's talk about
[00:00:58] what that means and why and uh if you can focus while the fishies are on i'll go ahead and just
[00:01:03] talk about okay so first of all a little bit of history and we have 23 minutes here i'm not going
[00:01:07] to use all that i hope but to to tell you about this and why i think you should change to what
[00:01:12] whatever whatever you want uh at this point and that is something of a change from my position
[00:01:17] in the past. If you pull this video up, you search for shells in my video history. I have lots of
[00:01:20] videos about different shells. This is the most recent position I have on it. So it doesn't
[00:01:26] matter. Your interactive shell doesn't matter. Okay. That's whatever makes you happy. Those that
[00:01:34] know me will like fall over or draw drop because I used to say thou shall use bash or not, you know,
[00:01:40] it doesn't matter. And this is the reason it doesn't matter. The interactive shell is for your
[00:01:45] happiness. It's to help you be productive. That's the main purpose of it. To some degree,
[00:01:53] it is a thing that you want to pick a shell that you're going to be able to use reliably on any
[00:01:59] system that you're on. But if you're only on one or two systems, it doesn't really matter even
[00:02:03] less. But if you're doing containers and you're doing stuff like that, then you need to get used
[00:02:07] to whatever the basic regular shells are on the operating system. So let's talk about that.
[00:02:12] The default shell I'm going to show you using containers.
[00:02:15] There is default shell on Alpine, which
[00:02:17] is the smallest Linux distro, is here.
[00:02:23] And we get a shell dash--
[00:02:25] was it dash B, I think?
[00:02:27] I don't remember.
[00:02:28] Anybody remember?
[00:02:31] I don't remember.
[00:02:33] Well, let me just show you which one it is first.
[00:02:37] This is BusyBox.
[00:02:39] So this is the shell that's built into BusyBox, which is the Debian Almquist shell, which is a
[00:02:47] POSIX-compliant shell, very strictly compliant POSIX-compliant shell. I don't think it is.
[00:02:52] Is it? Watch it be the... I mean, who knows? Oh, no, no. It's because it's BusyBox.
[00:02:57] So I don't know which version it is, but it's definitely not Bash. That's for damn sure.
[00:03:06] It's not bash.
[00:03:07] And so that's Alpine.
[00:03:09] That's the smallest thing.
[00:03:09] If you want to actually just use, this is kind of interesting, watch this.
[00:03:12] If you want to run BusyBox itself, so this is BusyBox.
[00:03:18] BusyBox is the smallest distribution container on the planet, the smallest container image possible, short of doing your own command.
[00:03:25] The smallest one with a shell, let's say.
[00:03:27] And over here, you can see it's the same thing.
[00:03:31] Ben is sage.
[00:03:34] this time it's a hard link instead of a soft link instead of a sim link but it's a cool thing about
[00:03:37] busybox we can talk about another day but uh so this is this is a shell it's one of 399 other
[00:03:43] commands and i don't believe this one has it either uh there's certainly no man pages over
[00:03:50] here because these are tiny little containers uh dash l every time i do that it opens up a new
[00:03:58] shell i don't even know what version it is i know that it's debium aqua shell and so we can
[00:04:05] actually go do some research there busy box shell and it'll i'm pretty sure it's gonna say ash
[00:04:09] uh busy box and let's go see here uh uh shell let's go see if i can find it uh shell fix so
[00:04:21] this is all this is a bunch of stuff ash there you go so it is ash so the shell is ash what what
[00:04:28] is ASH? What is ASH shell? So it stands for the Almquist shell, I think. Almquist shell is a
[00:04:36] lightweight Unix shell originally written by Kenneth Almquist in the late 1980s, initially a clone of
[00:04:41] System V4 variant of Born shell. So Born shell, people often think is the original shell. The
[00:04:46] original shell on any system was a Born shell, I believe, and then that became that, plus the
[00:04:55] original BornShell and BSC versions of Unix.
[00:04:57] So that's commonly thought to be the common ancestor for everything.
[00:05:04] Anyway, and then you have Debian Onc with Shell.
[00:05:06] So that's kind of a redoing of that.
[00:05:08] And then you have another one called Dash.
[00:05:10] And actually, if you look hard at your Debian, any Debian system,
[00:05:15] bin dash, and you'll see-- there it is.
[00:05:17] So this is Dash.
[00:05:22] And if you look at bin sh, you'll see that sh is linked to dash and ash.
[00:05:31] OK, so let's talk about that for a bit.
[00:05:33] So we have at the oldest history, so I guess on the top here you have born.
[00:05:38] And then ash was made to be compatible with that.
[00:05:41] And then there was a bunch of other stuff that fractured off of that.
[00:05:45] There was born, there was also k-shell, and a lot of these other shells have adopted things
[00:05:51] from k-shell, including bash, and z-shell, and all of that.
[00:05:58] But in terms of minimal shells, it then became dash, and ash, and then dash, and what's up?
[00:06:03] So Debian Omquist shell was created because bash, born-again-shell, which is a user-interactive
[00:06:12] shell that got really bloated with lots of stuff, and shell shock happened, and lots of
[00:06:15] real bad security bugs on the Linux front, the biggest in history, some of them, happened
[00:06:20] because of bash and so there were two reasons i think that they that bash got dropped by debian
[00:06:27] they'll probably give you other reasons but i think there's two main reasons the first one was
[00:06:31] it was and they said this it was just too damn slow debian was taking way too long to boot because
[00:06:38] every one of those you got to talk we're talking about pre-system d time we're talking about when
[00:06:42] everything was in init script and they were all running bash every single script that had to run
[00:06:46] and all of its sub-shells and pipelines and everything was all Bash.
[00:06:50] Every single one of them had to instantiate a brand-new Bash interpreter,
[00:06:53] which took a long time.
[00:06:56] It really, really seriously impacted startup for Debian.
[00:06:58] And so they said, we can't have this anymore.
[00:07:01] So they very dramatically got rid of it,
[00:07:05] and they said, only Dash from now on for startup scripts,
[00:07:08] which is wicked fast and small and tiny and blah, blah, blah.
[00:07:12] And so for that reason, for Dash for System Scripts, System Startup Scripts, Debian is
[00:07:19] Shell.
[00:07:20] And frankly, so is Busybox, so is Alpine, so is anything significant that has to be fast
[00:07:25] at startup and tiny in distribution.
[00:07:29] The systems that have-- so let's separate these two shells into two camps.
[00:07:34] So we have the shells that are designed to be efficient, compatible, and ubiquitous for
[00:07:40] writing shell scripts.
[00:07:41] you have the interactive shells which are designed to be powerful useful interpreters primarily
[00:07:49] designed for interactivity and being able to do lots of amazing one-line magic uh and and those
[00:07:55] shells are a different class of shell so on the lightweight side you know you and by the way one
[00:08:01] distinguishing factor between these two uh the interactive shells have tab completion the other
[00:08:05] other ones do not. That's the one. I actually tried it for a while. I was like, can I dash my
[00:08:12] login shell? And I was like, oh, hell no, because I had no tab completion. I had nothing. And I was
[00:08:17] like, no. For an interactive session, I want and need and love tab completion. And God knows people
[00:08:23] love that in the efficiency shell world. I didn't even have it in Bash. So it's important that you
[00:08:28] distinguish those two shells when you're making a distinction. And it's also really important,
[00:08:32] by the way, that you don't do something tricky like change the symlink to point to Bash because
[00:08:37] that would be going against the intent of the Debian authors. And we can't even be sure it
[00:08:41] would actually work. You got to remember that everything that uses BINSH on this system uses
[00:08:46] this. That means including all the system startup scripts. If you start messing around with those
[00:08:51] symlinks, you might break your system because your system will boot up with a shell that maybe
[00:08:56] or may or may not be compatible, but it definitely will slow your whole system down at boot up
[00:09:00] because it's going to be using an interactive shell. If somebody tries it with Zshell or God
[00:09:05] help you, if you tried it with fish, you'd probably totally destroy your system. You're
[00:09:08] completely depending on. So don't mess with what the distro authors have decided in this particular
[00:09:15] case, unless you're messing with the distro on purpose. Use one of the interactive shells and
[00:09:20] change it in Etsy password as everybody should. So if you grab my art of X name,
[00:09:28] we're not going to go into how to set your shell up or anything like that. I just want to show you.
[00:09:31] So here we have, here's my user account. It's always 1000, the first user ID on the system.
[00:09:38] And it has your shell. It's your login shell. You can change an Etsy password. You can change it with
[00:09:42] a user mod, whatever you want. Just look it up. It's not that hard. But that is your interactive
[00:09:48] shell. And that's this category, right? The heavy, useful category. But I wanted to describe
[00:09:54] the difference between the two camps of shells, because that's why it doesn't matter what your
[00:09:59] interactive shell is, because it's just about your interactivity. And if you get on a system
[00:10:03] that doesn't have tab completion, you know you're not going to have tab completion, and so you're
[00:10:07] going to have to be useful there, which is why the scripting language I believe everybody should
[00:10:12] learn first is shell, plain old shell. Does it work with Dash? Does it work with Ash? Is it
[00:10:21] posix compliant that's the name for that kind of stuff it's it's it's roughly a synonym for
[00:10:26] works with dash or ash or born but there are some caveats there where that's not completely true but
[00:10:31] you be careful when you do that but bottom line is make your scripts have been sh at the top
[00:10:38] by default by default make all of your shell scripts have been sh at the top and make sure
[00:10:44] they work that way there's lots of ways to check your shell scripts and everything else and we'll
[00:10:47] talk about shell scripts another day. But that is the primary way to be sure that you're picking up
[00:10:54] good habits. Unfortunately, old school POSIX shell has many, many, many gotchas that you'll
[00:11:01] need to learn about in order to do them right. For example, you need to quote every single variable
[00:11:05] in order to avoid globstar expansions like that. The reason that you want to learn the old school
[00:11:14] shell that's on everything by default is because you want to be aware of all those gotchas from
[00:11:18] the beginning and you want to be able to write docker files and other containerization things
[00:11:23] and shell scripts everything that will work anywhere at ibm i was i was forbidden to write
[00:11:29] anything that was not politics compliant so learn to script that way first and that way you'll learn
[00:11:36] all of the caveats and and problems and everything you learn to do it right then when you come to a
[00:11:42] bash or a fish or a z shell or a tc shell or a k shell or something like that you'll be able to
[00:11:47] keep the comparison in mind between the two and say okay this is a not a posix thing and you need
[00:11:53] to be able to distinguish that and i actually did bash for a full year i allowed myself to do it
[00:11:57] and i'm still recovering from that because i still am writing uh shell scripts right now that have
[00:12:02] bash isms in them particularly with a parameter expansion that i didn't know about that i didn't
[00:12:06] didn't know about it. They snuck up on me and got me. So learn the minimum common denominator first,
[00:12:13] in this case is shell for scripting. And then the next thing you should learn should be
[00:12:22] some other more advanced kind of scripting, but we won't talk about that. So learn to script in
[00:12:29] dash, dash, ash, bin bash, busybox, sh, whatever you want, positive shill. Learn to code and shill.
[00:12:36] Right? And then anything you learn by that way, that can happen on the command line. All of the
[00:12:41] command, the interactive command lines support those methods from the command line. So if you're
[00:12:46] on busybox or something and you're trying to make a container, you know, your little for loop or
[00:12:49] something, will work.
[00:12:51] If you do a for loop like this, for i in 0, 1, dot, dot, 0, 20.
[00:12:59] I'll just do 10 of that.
[00:13:01] Let's do that, 10, echo, dollar, i, done.
[00:13:05] Oops, I forgot my for do done.
[00:13:10] All right, so that's a cool little script, right?
[00:13:13] Now, watch what happens when I do this on BusyBox.
[00:13:19] Let's try it. Not the same thing. Also not an error. Pretty damn scary. This is why you need
[00:13:30] to learn the minimum common denominator positive shell first. You see how that's a problem? It
[00:13:36] didn't produce any error, but it also didn't do what you wanted it to do. And that can be dangerous.
[00:13:43] So don't learn any of the extras from Bash or ZShell or Fish
[00:13:48] until after you've learned a script.
[00:13:50] I'm going to harp on that point one more time.
[00:13:52] Learn to script in POSIX shell.
[00:13:55] So we're going to be learning in the beginner boost.
[00:13:57] And you'll be good to go no matter where you go.
[00:13:59] There is another way to do that, by the way, that's compatible.
[00:14:01] It's kind of lame.
[00:14:03] I don't particularly like this way.
[00:14:05] I'm really curious to see if this is going to work on BusyBox.
[00:14:07] This uses something called a sequence.
[00:14:10] And you could do a sequence.
[00:14:12] If you don't want to put those things, you can actually use backticks.
[00:14:14] They're really old school.
[00:14:15] But you could do sequence.
[00:14:17] It's not the same, of course.
[00:14:20] But 1 to 10, it's going to be roughly the same.
[00:14:24] And that'll give you something similar.
[00:14:27] I mean, you'd have to print out that with a, I mean, I don't want to take a lot of time
[00:14:31] doing this.
[00:14:31] But let's see if this one works on BusyBox.
[00:14:34] Run BusyBox.
[00:14:37] Let's see what it does.
[00:14:40] So it does it fine.
[00:14:41] you get the same thing. Now, if I print it, I can make that work. So the point is it's consistent,
[00:14:45] even if it's an extra sub-shell and it's kind of annoying, but that's fine. That's the original.
[00:14:49] That's the original idea. All right. So let's talk about interactive shells for the remaining
[00:14:54] nine minutes or so. So when it comes to an interactive shell, it doesn't matter.
[00:14:59] It just doesn't matter. You can make it as fancy as you want. We talked about
[00:15:05] prompts in another video that I did tonight, the difference between a long prompt and
[00:15:10] a non-long prompt. And again, the reason we're bringing this up is because your prompts are
[00:15:21] going to be where you're going to find the most happiness. Because it's going to tell you what
[00:15:33] you're doing, where you're, you know, make you happy. So you see how this becomes a double prompt
[00:15:38] now, particularly if I go into this big old long monster. So this kind of amazing coolness and
[00:15:48] stuff, I call that an adaptive prompt, that kind of stuff is only available to the interactive
[00:15:59] shells, to the fish and z-shell and to Bash. Now, personally, I prefer Bash because Bash is the
[00:16:06] default on all Linux systems from the dawn of time, and has been for a very, very long time.
[00:16:11] So it's most likely you're going to find Bash on a system. ZShell is now the default on Mac,
[00:16:16] even though it was up until last year, Bash was the default. Very old version of Bash,
[00:16:20] but it still was. And then there's Phish, which is a really, really cushy, interactive shell,
[00:16:27] if you want to do that. So that shell doesn't matter so much, right? And I think now you know
[00:16:32] why that's matter and why I've softened my opinion on the shell picks. And I did try Zshell for two
[00:16:38] days and it's got some curiosities. The reason I, again, I say with Bash is because there's yet a
[00:16:43] different way to do, let me see here, there's yet another way to do prompting. So the prompt
[00:16:58] setup is different in Z shell. Enough to make it annoying to have to deal with, but not too
[00:17:03] annoying. In fact, live on stream here, I think I'm going to go make my prompt script Z shell
[00:17:08] compatible. Nope. Here, let's go up here. So this is to give you an example of one of the reasons
[00:17:18] that they're not the same. Where is it? There it is. We're looking for Z shell version.
[00:17:28] There we go. So watch me cheat right here. Is Bash the nearest to POSIX? No, it is not.
[00:17:36] Dash or Ash is the closest to POSIX. Bin sh. Be careful though, because on some systems,
[00:17:44] bin sh is linked to z shell on bsd or something uh actually i think it's i think it's seashell
[00:17:51] on bsd i can't remember but um but see this guys see this is different right so the way they do
[00:17:58] colors in z shell is different than how they do colors in bash that's that's a significant
[00:18:03] difference that is annoying enough uh to pick one and stay with it right so uh i'm actually
[00:18:09] going to fix this for now. It was just a small footprint compile grouping of base commands.
[00:18:15] That's what it is, yes. That's exactly what I have. I have a command box as well that I've
[00:18:23] been developing. CMDBox, if you want to go look at that. So let's go ahead and paste this here.
[00:18:32] Oops, that was dumb, Rob.
[00:18:33] All right, so if we have a ZShell, and I have to make this positive compliant,
[00:18:44] if the test is for ZShell version, then we're going to do this.
[00:18:54] I think this is compliant.
[00:18:57] We're going to go see.
[00:19:00] Yet, otherwise, we're going to be a little shell scripting.
[00:19:10] So this video is pretty much over.
[00:19:13] I'll keep this on for just so you can watch.
[00:19:16] But the decision is, use what you want for interactive shell.
[00:19:21] But always code in POSIX shell first, at least learn it first,
[00:19:25] so that when you learn the other forms,
[00:19:26] you know what they've done to extend it,
[00:19:28] So you don't get burned by trying to use one of those things
[00:19:30] later when it's not available.
[00:19:33] And that'll make you useful on any Unix system, not just Linux.
[00:19:36] That will help you work on Solaris, or AIX, or BSD,
[00:19:41] or any number of other stuff.
[00:19:43] So here we have--
[00:19:50] I'm going to have to do the red and all that stuff.
[00:19:53] I'll have to do some different colors here.
[00:19:56] I'm going to put it to do to fix this up.
[00:19:59] Build scripts-- I believe build scripts should always
[00:20:02] be in shell, in POSIX shell, particularly in Dockerfiles.
[00:20:07] Dockerfile build scripts are almost always in shell.
[00:20:10] If you have bash, great.
[00:20:12] But most of the Dockerfiles are written in POSIX shell
[00:20:15] because you don't know what you have.
[00:20:18] And so yeah, to match.
[00:20:23] So I'm going to go ahead and close this video up.
[00:20:25] But as you can see, there are differences between the shells.
[00:20:28] Just learn it.
[00:20:29] Learn it first.
[00:20:30] And don't ever say, I can't change my mind, because I did.
[00:20:33] And I believe you can use whatever interactive shell
[00:20:35] you want.
[00:20:35] But I have had an overwhelming confirmation
[00:20:39] that POSIX shell is definitely the first shell
[00:20:40] to learn, because you can use it anywhere,
[00:20:43] and because you can immediately get
[00:20:46] into the container world without a lot of--
