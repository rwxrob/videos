# Use os.UserHomeDir(), NOT user.Current().HomeDir in Go Code

Rob explains why os.UserHomeDir() is a better way to find a user's home directory in Go than user.Current().HomeDir or the older go-homedir library, including cgo and cross-compilation concerns. Also covers the related os.UserConfigDir() and os.UserCacheDir() functions, the XDG directory convention, and the testing and security tradeoffs of relying on environment variables.

You would think looking up a user home directory would be pretty easy and it is, unless you want it to cross-compile (but even that is unknown at the moment). Avoid the confusion and just use os.UserHomeDir() (and family) and stop using u.HomeDir and [https://github.com/mitchellh/go-homedir](https://github.com/mitchellh/go-homedir) which is ancient and irrelevant since 1.12. You should know that the modern way depends on environment variables and not the locked-down home directory from /etc/passwd (or whatever).

Chapters:
0:00 Outdated advice on Go home directories
4:19 Cgo and cross-compilation problems with user.Current
6:59 How os.UserHomeDir works
8:46 Custom config directory code and XDG
10:47 UserConfigDir and UserCacheDir replace custom code
13:02 Environment variables: testing versus security risks
16:21 Final recommendation

`#golang #go #programming #crosscompile #cgo #xdg #linux`

## Category

Science & Technology

## Transcription

[00:00:00] so me and the studio audience here over on twitch are having a nice easter sunday uh just playing
[00:00:07] around with stuff and saying hi say hi studio audience if you want to say hi um uh and
[00:00:14] so we've we've gone through this a couple times it's about time for me to make a video on it to
[00:00:19] clarify for everybody there's a lot of misinformation out there right now
[00:00:24] about the simple thing as simple as looking up a user's home directory with go so you're coding
[00:00:31] and go and you want to do something very simple you just want to look up the user's home directory
[00:00:37] that's it right it seems to be a nice easy thing and you want you to do a search on the internet
[00:00:43] and what you end up finding is you know a bunch of wrong answers and you don't know they're wrong
[00:00:51] when you find them though and that's the problem so there's one on stack exchange
[00:00:56] uh the following is the best way user get in via home right well it's actually not wrong that's
[00:01:01] dead wrong and that's a five that answer is nine years old uh but however that was an answer that
[00:01:09] was created in response to some really serious bugs that started popping up and uh darwin at
[00:01:17] first and in docker you can read this entire thread uh it's issue 6376 on golang um and you
[00:01:25] go read the whole thing and this will this was actually this brought up this was come up some
[00:01:29] months weeks back when i started doing this and somebody told me no you need to go use you need
[00:01:34] to go use the github so and this is by the way the the twitch uh command line api which is absolute
[00:01:41] trash uh was you just read the commit history if you want to have a real good laugh it's just
[00:01:47] hilarious it's so funny anyway but if you want to go find uh so it's i think it's go-homeder this
[00:01:55] was made by a very reputable programmer on the hash core team and has become recommended as the
[00:02:02] way to do it you don't need it you don't need it okay so if you're if somebody recommends you to
[00:02:08] use this. They don't know what they're talking about. They're not current anymore. And I found
[00:02:12] this out the hard way because I got a lot of different opinions. I knew immediately I had to
[00:02:17] make a video about this. So here's the real deal. And I imagine a lot of the misunderstandings
[00:02:23] because this is the first hit on Stack Overflow. So you get this answer, and then you get this
[00:02:28] little thread down here that says, it doesn't work when cross-compiled. Here's the issue. That's
[00:02:33] the thing I just linked to. So if you need to find all this stuff on your own, you can do that.
[00:02:37] it's probably hard for you to read, userhomeder. Okay. And the thing that really sucks about this
[00:02:42] is that this is, as usual, the second answer to StackExchange. It still happens to be the right
[00:02:47] answer, but it's the second answer. Okay. And this is the actual right answer. And it's right
[00:02:54] for lots of reasons I'm going to get into, but that's the right answer. There was another link
[00:02:59] here and I'm not saying, oh, here it is. It is also, so the number two answer, so the number one
[00:03:05] answer is this, which is absolutely, I mean, if you have to do it, fine. As usual, Stack Exchange
[00:03:11] Stack Overflow is full of crap and wrong. But there's a lot of answers here, so we're going to
[00:03:16] talk about them. This thing here, which is also the same thing that is in Go By Example. So if
[00:03:22] you search for how to search for home directories, this is directly quoted from the Go By Example,
[00:03:30] which is also dead wrong and has no references whatsoever to the right thing.
[00:03:34] And this is the plight of coders in general, but it's particularly the plight of Go coders.
[00:03:40] Because Go, like Rust or any other language, is moving pretty quickly and it's had a lot of
[00:03:45] changes. And those changes are not represented in the body of content that's out on the internet.
[00:03:50] It's one of the massive plaguing issues of our time is not having current knowledge. And I
[00:03:55] personally, I would like to address that with the Association for Federated Knowledge Work,
[00:03:59] using the knowledge exchange grid, where knowledge can expire. That's another issue. But if you want
[00:04:03] to go to that rabbit hole with me another day, we can do that about one proposed solution to get over
[00:04:08] this problem of expired knowledge. But this is wrong. This is just dead wrong. In fact, this is
[00:04:14] so wrong that the reason that this library was created was because it was using Sego. And I
[00:04:21] believe even that problem has been fixed now because I tested that last week. I'm not positive
[00:04:25] about it i've tested it uh mediocrely but you don't even need it anymore because we found another
[00:04:29] solution um so so this is user.current grabs the information from uh you know assumedly underneath
[00:04:38] the hood we look at the code it's grabbing it you know using c calls to get the home director
[00:04:43] which is part of the etsy password file on unix blah blah blah and uses use a cgo and you don't
[00:04:50] You don't want any Sego dependencies because, as you can read very verbosely in this thing,
[00:04:55] it breaks all kinds of stuff, including Docker.
[00:04:58] In fact, Taniwa, where is he?
[00:05:00] People can prefer Rust over Go if you want.
[00:05:04] You've got to have a reason to prefer.
[00:05:06] We're not going to talk about Rust and Go right now.
[00:05:07] So, yeah, I mean, you can prefer it all you want.
[00:05:12] It's just not going to get you a job.
[00:05:13] So make file is broken, right?
[00:05:17] So, actually, Taniwa, who did some coding for Docker,
[00:05:21] no GMP 42.
[00:05:22] So, this use of this broke.
[00:05:27] It broke cross-compilation,
[00:05:29] which is one of Go's greatest claims to fame.
[00:05:31] You can compile code for Windows on a Linux machine
[00:05:34] or a Mac or anything, and that's what you do,
[00:05:36] unless you do this.
[00:05:38] And so, apparently, for over a decade,
[00:05:40] people have been citing this as the problem to not use it.
[00:05:43] Now, I believe it's been fixed since then.
[00:05:44] There's actually a build flag that you can set
[00:05:47] that will protect you from that,
[00:05:48] but you don't need any of that.
[00:05:49] I mean, that was a lot of hassle that I went down
[00:05:52] and I just want to save you the hassle of going through it.
[00:05:54] I spent more than a day researching
[00:05:56] if using this was safe for Sego compatibility
[00:05:59] and I looked up the build code.
[00:06:03] It's very deeply buried someplace.
[00:06:06] I don't even know where to find it now.
[00:06:07] Again, there's like a generator build flag
[00:06:12] that you can put in there
[00:06:12] that will force it to do the right thing
[00:06:15] and not do Sego if it's not there
[00:06:16] and it makes it basically you do all that crap
[00:06:18] just so you can use user.homedry
[00:06:20] and look up the user's home directory.
[00:06:21] Shouldn't be that hard, right?
[00:06:23] And I don't know if you noticed this,
[00:06:24] but the number one solution to all this
[00:06:26] is just use the environment variable.
[00:06:27] That has its own problem.
[00:06:28] So we're going to get there hopefully in 17 minutes.
[00:06:29] But that is the standard, not this one,
[00:06:32] a variation on that, this variation right here.
[00:06:35] Okay, so, and if you want,
[00:06:39] you can use this really ancient library
[00:06:41] that was updated, you know, it was tweaked.
[00:06:43] The GoMod was added in 1.13,
[00:06:44] but the actual code was not updated very recently at all, and it's probably been changed under the
[00:06:51] hood to use, why not just use your built-in package requirements to go ahead. This is no
[00:06:55] longer, I don't believe this is true, and I confirmed it. It doesn't matter, though, because
[00:06:59] you shouldn't use that either. This is what you should use. You should use the one, we're going
[00:07:06] to, actually, I think I have a link here to it, so we just go ahead and use it. So you should use
[00:07:11] this as a go 1.12 we're on 1.16 now and if you're on anything pre 1.13 you need to change
[00:07:18] now because 1.13 is the new modules they already they're getting ready to deprecate use of mods
[00:07:23] and there's another number of reasons to get off of it um is 1.16 deprecates all of iotil as well
[00:07:30] it's completely deprecated if you're using anything in iotil it's old and you need to get
[00:07:35] rid of it and get off of it and learn what's different and but one of the pieces that changed
[00:07:38] 1.12, 1.13, was the addition of user home dir. And user home dir returns the current user's home
[00:07:46] directory. On Unix, including macOS, it returns the home environment variable. On Windows,
[00:07:51] it returns user profile. On plan 9, it returns home environment variable. So everything in OS
[00:07:56] is guaranteed to be cross-compilation safe. So you can use stuff in there, and you'll be good to go.
[00:08:03] And you don't have to worry about it.
[00:08:04] You can actually go look at the code here and program what you enjoy.
[00:08:10] Fine.
[00:08:10] That's fine.
[00:08:11] Unless your boss tells you otherwise.
[00:08:12] So here's the actual code.
[00:08:16] It says, go look it up.
[00:08:17] It's basically the same as OS get ENV.
[00:08:18] It looks up, you know, whatever those environment variables are.
[00:08:22] On some geese, the home directory is not always defined.
[00:08:26] I guess geese and goose.
[00:08:30] Aha.
[00:08:30] Hey, there's a joke there in the code.
[00:08:33] So case Android, blah, blah, blah.
[00:08:36] Case iOS return, blah, blah, blah.
[00:08:38] So this is user holder.
[00:08:40] This is in 1.12.
[00:08:42] And what I want to show you is that there's actually some more stuff.
[00:08:46] And we're going to talk about that as well and why this is the way to do it now.
[00:08:50] Now, I have to change all my code.
[00:08:52] I want to show you some code that I wrote very recently, probably within the last month,
[00:08:55] called ConfigDirt.
[00:08:57] And all I was trying to do was come up with what I understand to be the free open source
[00:09:03] Desktop Foundations, the Open Desktop Foundations specification for where stuff should go.
[00:09:10] And if you don't know about it, you should learn about it today because it's really important,
[00:09:14] not just for Linux and containerization and everything, but just in general across the
[00:09:17] board.
[00:09:17] This is across all OSs.
[00:09:19] This is how files should be organized in your home directory.
[00:09:23] And they've had opinions about Etsy and all this other stuff for years, and now they finally
[00:09:28] have good opinions about how your desktop should be organized.
[00:09:32] And it's not slash bin, by the way, home bin.
[00:09:34] It's like home.localbin, et cetera.
[00:09:37] So go learn about it.
[00:09:38] And so I had a need to reliably come up with a configuration directory to write config files,
[00:09:43] et cetera.
[00:09:43] And so I followed this thing.
[00:09:45] I said, if there's an xdgconfig, go use that.
[00:09:48] If there's not, use the default.
[00:09:50] This is assumed to be the default for xdgconfig home.
[00:09:52] So you can safely assume that default if you want.
[00:09:54] Otherwise, go here.
[00:09:56] Now, that's something I added, but the config directory is going to be, this is, you know,
[00:10:02] so, and this is all well and good, but I'm showing you this because obviously this is
[00:10:07] implied that there's a home directory here.
[00:10:08] Well, how do you look up home, right?
[00:10:10] And so when I built this the other, you know, a couple of weeks ago, I was, this is when
[00:10:14] the controversy came up.
[00:10:16] By the way, I always use follow path joins so you don't, so you get cross platform compatible
[00:10:19] joins for your paths.
[00:10:20] And this is when the controversy about whether I could use home directory or not came up
[00:10:25] and I did a bunch of testing and confirmed it was okay.
[00:10:26] I now realize that all this code has to be ripped out.
[00:10:28] Because why?
[00:10:30] Because it's not using the new standard.
[00:10:32] So the new standard for this,
[00:10:34] which I just barely found out today,
[00:10:36] is to do os.userHomedir.
[00:10:40] And it does look up the home environment variable.
[00:10:42] And I still want to come back to the problems with that
[00:10:45] so you can be aware of it.
[00:10:46] But I think they're acceptable problems.
[00:10:47] But the more important reason to use userHomedir
[00:10:50] is that there are two other, you know, siblings to this function, user configter and user caster.
[00:10:59] All right. Now, these go together. You notice this one was added in 1.1.1. This was added in
[00:11:07] 1.12, 1.13. I think 1.13 because this is really, really popular now. If you look at the source code
[00:11:12] for this, it does exactly what mine does, basically. It says get the whole environment variable
[00:11:18] um and then in plan 9 it's lowercase home uh get here we go on unix oh it must be unix only for
[00:11:25] that i didn't realize so get xdg config home if it's there uh if it's not get the environment
[00:11:32] variable home and then grab that uh in which case add on to the config form add dot config
[00:11:39] because this is a default uh and if neither of those are defined don't do anything in my case
[00:11:43] I'm going to also add in, you know, dot whatever.
[00:11:47] Somebody's still old school and does like dot tmux or dot vim or c or dot whatever.
[00:11:51] So this code is already there.
[00:11:54] And so there's no reason for me to have a dependency on my own code.
[00:12:00] It doesn't hurt anything, but there's no reason not to use this.
[00:12:03] I'm going to just end this video more or less by saying use os.userhomder, userconfigder,
[00:12:11] and usercacher.
[00:12:12] Now, just know that that exists.
[00:12:16] The example is wrong.
[00:12:17] The Go HomeDirr is wrong, in my opinion.
[00:12:21] Using the user current, and if you get that and looking up their HomeDirr, not only is
[00:12:28] it a pain in the ass, because it's multiple lines to do that, but it's wrong, arguably,
[00:12:35] with the Segoe thing.
[00:12:36] If I miss something, it's possible that there's still Segoe problems with that.
[00:12:40] So don't use it.
[00:12:42] And they'll also stop you from having people telling you, hey, you need to do that.
[00:12:45] You can't use that because it's dangerous because somebody read that old thread years
[00:12:49] ago and now, you know, and they recommended go home directory.
[00:12:52] Now you can be the smart one and you can say, or the current one, and you can say, no, don't
[00:12:56] use that.
[00:12:57] That's the wrong thing.
[00:12:57] As of 1.13, there's a user config or no, or there's a user home drive.
[00:13:01] I should be using that.
[00:13:02] Oh, and then usually if they're going to retort back to you at that, and this is the last part
[00:13:06] of this video, what is the danger of using environment variables?
[00:13:12] so you can change the home variable anytime you want anything right and and every process
[00:13:19] that sees that change to the home environment variable uh is going to operate on that different
[00:13:25] environment variable now i happen to think that that's fine in fact i think that that actually
[00:13:30] helps with testing because if you use if you use home one of the things i've struggled with
[00:13:35] in writing this config director thing is being able to test the situation where one of these
[00:13:40] environment variables is not set. But if I use this, then I have control, complete control
[00:13:46] over the environment. So I can change the environment during my test cases without
[00:13:50] resulting, you know, going all the way to a container for testing and stuff like that.
[00:13:54] So my suggestion is to just stick with these. And then you can, not only can you
[00:14:01] alter the environment variable during testing so that you can mock those home directories without
[00:14:06] affecting the current system, but you also have a consistent approach for ConfigDir and Cacher.
[00:14:14] But it's really important that you understand that those environment variables are the source
[00:14:19] of that information and that those environment variables can be changed. The only argument,
[00:14:24] valid argument, that I could see for using user.current and homedir from that is because
[00:14:30] that information comes straight from the home entry, the home directory entry in Etsy password
[00:14:37] that is protected by the system. That cannot be messed around with. It's also impossible to test
[00:14:44] it because you can't change it. Well, it's not impossible. You have to make a container to test.
[00:14:48] It's one of my biggest gripes about it because when you use that, it's very, very safe because
[00:14:54] it's guaranteed to be the entry from Etsy password. In the case of Unix, I don't even know what it is
[00:14:59] the case of you know other systems it's it's guaranteed to be from etsy password which means
[00:15:05] it's safer than the home environment variable the home environment variable can be manipulated for
[00:15:10] better or worse that means you can use it for testing and all kinds of fun stuff but it also
[00:15:15] means that if somebody gets access to your account and to control that thing or they can mess with
[00:15:19] your environment before your script runs with elevated permissions or something god help you
[00:15:24] right then then they they might be able to cause you know this this information caster configure
[00:15:30] and home dur is usually the thing that indicates where your secret tokens are going to be written
[00:15:35] or where you know uh stuff like that you know and if you're not using you know some sort of
[00:15:41] encrypted you know trust list kind of uh approach to this for disk you know we could debate that
[00:15:47] all day some people feel like that's overkill some people feel like nothing should ever touch
[00:15:50] disk that's not encrypted uh that has a password on it and everything and and i don't want to debate
[00:15:56] that right now but just be aware um that using home as an environment variable as your source
[00:16:04] for the home directory on any of those systems is subject to an easier hack attempt than the one
[00:16:11] that's tied to the system directly in the user account that's been stored in the registry etsy
[00:16:17] password, or whatever it is for Windows.
[00:16:21] All right, that's all I have about that.
[00:16:23] And I'm sure people probably have opinions there.
[00:16:25] Short answer, the TLDR, at the very end of the whole video,
[00:16:28] is just use UserHomeder, use UserConfigder,
[00:16:32] and use UserCaster, and call it a day.
[00:16:34] I have to rip up my code and change it up to use these things.
[00:16:37] And ever since I know that now, I'll
[00:16:39] be using that from now on.
[00:16:40] It's available from 1.13 on.
[00:16:41] So that's the thing to do.
[00:16:44] Bye.
