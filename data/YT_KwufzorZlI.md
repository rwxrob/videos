# What does vic do?

Explains the vic script, which opens a command found on the system path in vi, much like running vi on the output of which. Walks through the POSIX shell code, including why it uses command instead of which and why to end with exec when handing off to another program. Closes with brief thoughts on choosing between POSIX shell and Bash.

It is the same as the following:

    $ vi `which foo`

I just have it as a script:

    #!/bin/sh
    cmd=$(command -v "$1")
    test -n "$cmd" && exec vi "$cmd"

Thanks sponsors, subs, and followers:

* GitHub: https://github.com/sponsors/rwxrob
* Twitch: https://www.twitch.tv/subs/rwxrob 
* Twitter: https://twitter.com/rwxrob
* Discord: https://discord.com/invite/9wydZXY

[ZETID:20210723030205]
https://github.com/rwxrob/zet/tree/main/20210723030205

Chapters:
0:00 What typing vic actually does
0:54 Doing the same with vi and which
1:43 Inside the script and POSIX command
2:37 Why to finish scripts with exec
3:17 Choosing between POSIX shell and Bash

`#bash #shellscripting #vim #posix #terminal`

## Category

Science & Technology

## Transcription

[00:00:00] okay in the in this in the spirit of making new quick quick and dirty videos uh about things that
[00:00:05] people ask questions on i got a question about what this vic does so you probably see me do this
[00:00:10] a lot uh our russ person's still talking he's a new person he doesn't know better
[00:00:15] so your your comments will be permanently saved with this video that's okay
[00:00:20] uh and what i want to say is this type vic right so people see me do this all the time
[00:00:27] i do i do like vic uh what was the one yt right so i have a i have a program called yt
[00:00:33] it does youtube stuff uh it's really ugly and dirty right now we've been playing around with
[00:00:38] this uh trying to do our new our new videos and um and so vic opens this file so if you as you
[00:00:48] can see down here uh if you this is all it does i mean it's not that big a deal right in fact you
[00:00:54] do it you can you want to do it without doing it watch you do vi back tick which yt back tick hey
[00:01:01] look at that so if you don't want to write an alias or whatever my wiki is i think it's actually
[00:01:06] still a script yeah it is probably doesn't need to be i could it could probably be an alias but
[00:01:10] that's all it is honestly that's all it is vi or vim if you prefer space back tick which way and
[00:01:17] then i don't have to go there and edit it if i just want to edit on the file so i can just do
[00:01:22] vic-yt and then it just opens it and i can edit it and i save it and i didn't i didn't have to
[00:01:27] change my current directory or anything like that so if you're going to maintain a scripts directory
[00:01:32] like mine you know and you got a lot of little one-liners or lots of stuff in there um it's
[00:01:36] actually really convenient to have the ability to just you know quickly pull it up um and and yeah
[00:01:43] so here's actually vic vic let's go see what it's in there so this is just a positive shell script
[00:01:48] uh that's what benesh is here and then it just it sets the command uh it's using command instead
[00:01:54] of which you could use which which isn't posix compliant so i was really for a while i was really
[00:01:59] on this posix kick and i literally went in and ripped out anything that wasn't positive i found
[00:02:04] out i was like 52 when i found out that the which command is not posix compliant no kidding and the
[00:02:11] command has to be used so that was one of the moments of insanity where i was like no i'm making
[00:02:16] all my shell scripts positive. I'm stupid. I'm back to bash. I'm fine now. But that's how you
[00:02:21] do it. So this says, take my first argument. And this is clean, by the way, so you don't need to
[00:02:26] quote that. I mean, if I wanted to, I could. It's not going to hurt anything. And then I do a test
[00:02:30] to see if it's on the system. And if it is, I execute VI, which takes over the space, the
[00:02:37] namespace. You always want to do that, by the way. If you are going to be handing off to another
[00:02:41] program, you want to terminate with an exec because that replaces the currently running
[00:02:47] process with the new process and inherits all of the environment, event handlers, and
[00:02:53] everything else.
[00:02:53] So you really, really want to do that.
[00:02:56] If you don't do that, you'll end up with a subshell that won't get your events and all
[00:03:00] kinds of other stuff.
[00:03:01] So if, but you only do that if it's the last thing you're going to do, right, has to be
[00:03:05] the last, the last thing, because obviously you can't come back from it.
[00:03:09] And once you do that, you throw away your parent subshell.
[00:03:10] And so that's what's up.
[00:03:14] Yeah, you guys have fun with me.
[00:03:17] Yeah, just a note on that before we leave.
[00:03:21] I go back and forth between POSIX shell and Bash all the time.
[00:03:25] I don't really think there's any other option on the table,
[00:03:27] given all of the concerns that I've talked about in the past.
[00:03:30] I'll save that for another video.
[00:03:31] But I generally will make something in POSIX.
[00:03:36] And if I need it in Bash, I'll write it in Bash.
[00:03:37] But these days, I just write it all in Bash.
[00:03:39] Because honestly, if you're not running Bash, that's your problem, not mine.
[00:03:42] The only time that I'm going to be running POSIX is going to be if I'm making a container
[00:03:51] that needs it.
[00:03:52] Hey, how's it going?
[00:03:53] There's one of our YouTube friends.
[00:03:54] Welcome.
[00:03:55] I'm going to wrap this video up.
[00:03:57] So that's how you do, Vic, not using Zshell in 2021.
[00:04:02] Yeah, imagine not knowing why you should never use Zshell for any scripting ever in 2021.
[00:04:07] such as, should we start? We'll make a video about that.
[00:04:12] Our new friend doesn't know anything yet. We're going to help him know. Bye.
