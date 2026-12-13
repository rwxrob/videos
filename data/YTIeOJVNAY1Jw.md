# Use watch Instead of -w with Kubernetes

Explains why the kubectl get -w flag can be a poor choice, including failing to refresh the screen and only being available on some commands, and recommends the standard Unix watch tool instead. Also shows why making k an alias or function stops it working with watch, and suggests a one-line exec script with shell completion mapped to it.

Just use watch and forget -w exists (unless you really need to watch for only manifest changes). Here are the problems with -w:

1.  Buggy and doesn’t refresh well
2.  Doesn’t do what you think it should (only manifest changes)
3.  Not included in other kubectl commands
4.  Not consistent with UNIX philosophy
5.  UNIX watch has been around forever
6.  Requires one-line exec script (no aliases or functions)

Here’s an example of k so that it will work with watch.

    #!/bin/sh
    exec kubectl "$@"
Thanks sponsors, subs, and followers:

* GitHub: https://github.com/sponsors/rwxrob
* Twitch: https://www.twitch.tv/subs/rwxrob 
* Twitter: https://twitter.com/rwxrob
* Discord: https://discord.com/invite/9wydZXY

[ZETID:20210730202359]
https://github.com/rwxrob/zet/tree/main/20210730202359

Chapters:
0:00 Problems with kubectl get pods -w
0:48 Why watch works with any command
1:12 Why a k alias breaks watch
1:52 One-line k script and shell completion
2:33 Reliable refreshing and the Unix philosophy

`#kubernetes #kubectl #unix #terminal`

## Category

Science & Technology

## Transcription

[00:00:00] All right, so something I've already found out with Kubernetes that is a gotcha that is kind of subtle is that kgetpods, Kubernetes pods, getpods-w has problems.
[00:00:16] And the other day I was using this and it didn't refresh the screen.
[00:00:21] Well, what is it?
[00:00:22] So let's first of all do this.
[00:00:23] So k is kubectl.
[00:00:25] So k getpods shows you the pods, right?
[00:00:28] and when you're doing anything, this is something you want to see refreshed all the time. So they
[00:00:32] added kgetpods-w, right? And it doesn't refresh your screen. It tries to remember where it is and
[00:00:38] everything. And I'm just going to tell you right now, don't use it. I don't think you should use
[00:00:42] it. Here's the two reasons that I strongly feel you shouldn't use it. The first one is that the
[00:00:48] w-switch only works for kget that's supported. Then there's a lot of other times I might want
[00:00:54] to watch something else. So like K get all, right? There's no, there's no, I don't think there's a
[00:01:00] dash W on get all. Is there? Nope. Okay. So, but you know what you could do on everything? You can
[00:01:07] use watch. Okay. So you can use watch and it will just update. I've gotten so used to using watch for
[00:01:12] everything because it's a standard Unix tool. It's been around forever. Now there is one caveat here.
[00:01:17] You cannot use this if you make K an alias or a function. And a lot of people do that. That's
[00:01:23] really recommended by all the documentation out there. And it's a totally bad idea because it
[00:01:28] doesn't allow it to be used as a sub-process. And that means that you can't use it with watch.
[00:01:33] Number one, you can't be inside of a thing where you want to see all the pods, bang, bang, K,
[00:01:39] let's see, K get pods, right? See, that works. If it was an alias or a function wouldn't work,
[00:01:47] but if it was an alias, that wouldn't work because it's not a sub-process. So don't do that.
[00:01:52] make k into a one line. I've made a whole video about this, but this is the reason the aliases
[00:01:58] and functions usually don't do what you think you want them to do. So usually what you want is a
[00:02:02] one line executed shortcut for this kind of thing. And then you can map all of your other stuff to
[00:02:12] it after that, like your completion. So you can go and map your completion to your k program down
[00:02:17] here and get what you would expect. So see like this, you have to add this line to it too. I'll
[00:02:22] give this line to you guys. So you can add that to, to your, to your, to your own thing. Eeks is
[00:02:28] kind of slow lately, but whatever. So, so there's the line if you want to add your own K alias.
[00:02:33] But the main reason for that is so you can use watch, I think. And it also is because now I can
[00:02:38] do, you know, watch K get pods. There's no dash to type. I fucking hate type. Sorry, I shouldn't
[00:02:44] swear on these videos, but I hate typing dashes. I would rather type use completion without the dash
[00:02:49] if I can, and this is very reliable, and it updates the screen properly, and dash W does not.
[00:02:54] Yesterday, I sat around for an extra 10 minutes because I was running a job, and it didn't refresh
[00:03:00] the screen, and it had a whole bunch of waiting on pull image stuff on the screen, and it didn't
[00:03:03] update it. I went into the terminal, and there it was. I was like, oh, I mean, I could have been
[00:03:08] working this whole time, and I was like, ever since then, I will never, ever use dash W again.
[00:03:12] I think it's a bad idea.
[00:03:13] I think they should just drop it out
[00:03:14] and recommend that everybody use watch instead.
[00:03:16] That's what I think they should do.
[00:03:18] I think they should just get rid of it
[00:03:20] because at least your building is false expectation
[00:03:23] and it's going to work
[00:03:24] and you don't have dash W in every other command.
[00:03:26] And why would you build it in every command?
[00:03:28] It's not the Unix way.
[00:03:29] Unix way is to let watch do it
[00:03:31] and you just do your thing with pods
[00:03:32] and then get out of the way.
[00:03:33] That's the Unix philosophy.
[00:03:35] All right, end on that video.
