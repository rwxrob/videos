# Go CGO Gotchas: Why I Set CGO_ENABLED=0 (and Why Files Seem to Disappear)

Explains why accidental CGO dependencies are a problem in Go, particularly the loss of easy cross-compilation, and recommends setting CGO_ENABLED=0 by default. Demonstrates with import "C" how disabling CGO can make Go ignore a file as if it didn't exist, without clearly naming CGO as the cause, and shows that os/user can still work with CGO disabled.

Add CGO_ENABLED=0 to your environment variables. You will be glad you did. It forces your Go development sessions to not ever allow CGO without you expressly activating it. Be aware, however, that files that have any CGO dependency will suddenly simply appear to not be recognized by Go at all.   -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 What CGO is and why it's useful
1:04 Cross-compiling and hidden CGO dependencies
2:05 Disabling CGO with CGO_ENABLED=0
2:45 Gotcha: files seem to disappear
5:53 os/user still works with CGO disabled
7:25 Recap and testing with import C

`#golang #cgo #go #crosscompile #programming #coding`

## Category

Science & Technology

## Transcription

[00:00:00] So I'm going to try this video again. I actually, every time I think, every time, every time I
[00:00:07] think I understand Seago, something new comes up to confuse me and to confuse how I help beginners
[00:00:13] learn Seago. So I'm going to try to make this video really short. Bottom line, why do you care
[00:00:18] about Seago? Seago allows you to put C in your programs. And I mean, and you literally put C
[00:00:26] in your programs let me show you so you like import c and then you can actually write c code
[00:00:33] in your go code i'm not going to show you that right now because i'm not very good at it
[00:00:36] but there are lots of packages that do this that allow this is one of the best parts of
[00:00:41] about go is it allows it to integrate very very directly with c code like all the existing you
[00:00:47] know dynamically linked shared libraries uh that are out there as well as you know you can even
[00:00:52] it's just it's just really powerful it's one of the best parts about go it's why it's so tightly
[00:00:58] integrated with so many other systems including why docker uses it and everything um but there's
[00:01:04] some big problems with sego as soon as you see go the biggest problem of all is that you cannot
[00:01:10] cross compile your code that means you can't compile your code for a windows machine from a
[00:01:15] linux machine or a mac or raspberry pi or something you don't you lose the ability to
[00:01:21] cross-compile if you're using Sego. So most of us don't want Sego. Most of us, you know, most of us
[00:01:27] out here replacing Python with Go are writing, you know, utilities and stuff like that. And it's
[00:01:33] really easy to potentially use a Sego dependency without even knowing it. And so I made this video
[00:01:39] really quick because somebody reminded me that something I thought for years was free of Sego
[00:01:45] dependencies uh something called os user uh is actually dependent on seago at least it is unless
[00:01:54] you tell it explicitly not to be and that's user.current um and you know os user i mean people
[00:02:01] use all the time to look up home directories so what do you do to be sure that you're not getting
[00:02:05] burned by it well the first thing you need to do is you need to add an environment variable
[00:02:11] And the environment variable, you need to add your list of environment variables, and I'm not going to go to the other ones right now, but is go enabled.
[00:02:23] I did this and forgot the D the first time I did it, so don't forget the D.
[00:02:27] It's either 0 or 1. 0 is false and 1 is true.
[00:02:31] put it at zero by default and then no matter what the code that you're working on on this computer
[00:02:36] with that export will not compile if you have a sego dependency but there's a catch and this
[00:02:45] is where i got burned and i think other beginners are going to get burned um the catch is that the
[00:02:53] the file uh not only will it it it doesn't give you an error uh when you do that let me let me
[00:03:01] give you a very specific case for this so here i am here's this file right so let's do the file
[00:03:10] without import c so now when i go test i everything passes it's all fine i can do verbose
[00:03:18] and and it actually is using the user.home it's using sego uh even though there's no sego right
[00:03:27] so so like here's my go env i can take a look at that you can see that my sego is disabled so
[00:03:34] you know everything i'm doing in this session right now doesn't get to use sego um and i mean
[00:03:41] you you know you care about that because you don't want that dependency right all good but then you
[00:03:46] you can like emulate, you can force your package, your code to use Segoe by importing C. So Tony
[00:03:54] wants to share that. That's a great way to test whether, you know, your environment is set up to
[00:03:59] catch Segoe dependencies. You know, you just do import C and that's actually, that's how they
[00:04:04] write the code in there and everything. And so when you run it that way, you know, I do the run
[00:04:08] the same exact test and I get nothing. Now, but the thing that's really insidious about this is
[00:04:14] that the errors you get are as if lib.go, in my case, never existed. The errors are like,
[00:04:22] oh my god, I don't even exist. And so all of a sudden, you're like, if you have this on and you
[00:04:29] have some sort of Sego dependency in there that might be not as explicit as this, then there's a
[00:04:35] good chance that your code's not going to compile at all. And then you're going to be like, there's
[00:04:41] a library right there what's going on now again i don't i don't claim to be the lowest level of
[00:04:48] experts in go and there's lots of people more certified just certifiably better than me at
[00:04:53] that particular thing but if you're just trying to replace python and you know or whatever java
[00:04:58] or something and you're just trying to write utilities and stuff you know you want to disable
[00:05:02] sego like we showed in the environment and then um and that'll catch these things but but just
[00:05:08] know that when you actually get the error, it's not going to look, it's not going to say,
[00:05:13] you're invoking Seago. That's bad. You turned it off. It's not going to say that. It's just
[00:05:18] going to throw the file out. And that's going to be very confusing to a beginner. The beginner's
[00:05:25] going to be like, wait, I swear to God, this file is here. What is going on? Right? So don't come
[00:05:31] to me later and say, I turned Seago on and all my files, it's like they don't even exist. Well,
[00:05:36] that's why, because there's no other explicit indicator so far, as far as I know. If there's
[00:05:41] anybody who knows more about this particular topic, please let me know. And we'll be sure to
[00:05:47] add it to the video. So try that out. By the way, most of this still just works despite signal
[00:05:53] problems for most people. However, when you need to interact to avoid signal, it can be tricky.
[00:05:57] Yeah. And that turned out to be the case for user home. So I don't know if you saw this, but
[00:06:06] um we know we know that os user has a dependency on seago by default uh but if you um but it's just
[00:06:16] fine and we actually proved that over here by doing a build here um we did go like oh what are
[00:06:24] we doing so and you go into timer and do go build this actually has a dependency on it right
[00:06:32] and and it's fine and and that let's see exec bash try that again so this timer does no problem
[00:06:41] and um and it i don't we don't know if it has a secret dependency but it shouldn't
[00:06:47] because because look here so if i do go env this one too it's got cgo enables does not
[00:06:54] so and this this this thing is it's got a pretty has got a solid dependency on
[00:07:00] on the comp.go that we've been using right here as it replaces what's doing it.
[00:07:03] So that means that there is no damning Seago dependency going on there,
[00:07:10] even though OS user is claimed to use Seago if it finds it.
[00:07:17] But in this case, we explicitly told it that there is no Seago and it still worked,
[00:07:23] which means something happened internally that made it work.
[00:07:25] the reason we did import c is we wanted to experiment with a c dependency to see what it
[00:07:31] would look like no pun intended so that's kind of a lot to take in the long and short of it is
[00:07:37] add c go enabled equals zero to your environment variables and when in doubt you know add import c
[00:07:45] in there someplace to see what it looks like just know you know the third thing just know that it's
[00:07:51] to look like the file never existed. So don't get confused by that if you have a CO dependency in
[00:07:56] there somewhere. That's all.
