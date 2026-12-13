# What Is a UNIX/Linux Filter Command? Shell Script Filters, Pipelines, and Vim

Explains what a UNIX/Linux filter is: a command that reads standard input and transforms it, either line by line or as a whole buffer. Demonstrates shell script filters that read lines safely, accept either arguments or piped input, and can be run from within vim, and explains why their composability in pipelines is central to the UNIX philosophy.

A filter (in UNIX/Linux parlance) is a command that accepts standard input with the intent to transform or “filter” the incoming lines or buffer. Modular, composable, filters are the UNIX way, not plugins. Learning to use filters in pipelines and from within Ed/Vi/m are critical UNIX/Linux scripting skills and require a good understanding of the UNIX philosophy.

Filters are superior to other plugin approaches because they so easily attach together into pipelines.

[code snipped]

[code snipped]

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

[ZETID:20210809223847]
https://github.com/rwxrob/zet/tree/main/20210809223847

Chapters:
0:00 What a filter command is
1:06 Line filter script and safe line reading
2:29 Using a filter from inside vim
3:30 Filters and the UNIX philosophy
4:12 Buffer filters and reusable filter functions
7:04 Recap and why filters work so well in pipelines
9:12 Why you need to learn filters

`#linux #bash #unix #shellscripting #vim #commandline #unixphilosophy`

## Category

Science & Technology

## Transcription

[00:00:00] There we go. So I've been asked a lot what a Linux filter is. This is a word I haven't used
[00:00:06] in a long time. And basically, a filter is a command that accepts any command that accepts
[00:00:15] standard input. So that's the main purpose of a filter. Now, I suppose we should say,
[00:00:26] with the intent to transform or filter the incoming lines or buffer.
[00:00:40] So there's actually two types of filters.
[00:00:44] There's line buffer filters, which are like this.
[00:00:55] And I'm going to show you this, so I'm going to put this in here.
[00:00:57] So this is actually a pretty fancy trick.
[00:01:03] I'm going to go ahead and show you this right now.
[00:01:08] So here's a filter.
[00:01:11] Oops.
[00:01:13] I'll put the colors bash.
[00:01:18] So here is an example of a filter.
[00:01:22] So I don't think that's going to convey into, it's going to be interesting.
[00:01:30] I wonder how that's going to go as a description.
[00:01:33] So this is an example of a filter program, but a simpler filter might be something like
[00:01:39] this one.
[00:01:41] So actually, let me go ahead and read it in.
[00:01:45] Whoops, R temp foo, I already put it in here.
[00:01:51] So, shell script, as you can see, this just reads in standard input.
[00:01:58] And IFS, you always want to do that.
[00:02:02] That changes it to read line returns, not spaces as the separator.
[00:02:07] And dash R says, ignore any backslash crap that might exist.
[00:02:13] You always want that.
[00:02:13] Anytime you do a while line, just always type IFS read dash R.
[00:02:18] You'll just be so happy you did.
[00:02:21] And then down here, it says, whatever the first argument to the script is, let's use that.
[00:02:26] But if it's not there, then let's use hashtag.
[00:02:29] So I can actually use this right now to comment out these two lines.
[00:02:35] So I use the magic wand-y kind of things, right?
[00:02:38] So I type exclamation point and then a right bracket.
[00:02:43] There's a million combinations to get that to work, which just turns it into an ed command down here, which is an x slash ed command.
[00:02:51] x is the new ed, and so, and vi is x, so vi is the standard edder. Anyway, and now I say cmt,
[00:02:59] so that passes the lines one at a time to this program right here, actually, and then what?
[00:03:08] It prints out each line with its replacement, so it puts a line return in front of it, right?
[00:03:15] I can do the same thing with another value.
[00:03:20] I could say I wanted something like this.
[00:03:24] Now it'll do that.
[00:03:26] Much easier than visual mode, by the way.
[00:03:30] Learning to use filters properly is a critical part of mastering Unix.
[00:03:45] Linux and the Linux philosophy. So in fact, this is specifically mentioned. If you go do some
[00:03:55] research, you can look at the Unix philosophy and read about it. You will see that the Unix philosophy
[00:04:00] is full of filters. You should make everything, all your scripts should do one thing really well,
[00:04:06] integrate with everything else, and be filters if they can be. If you want to happily, if you want
[00:04:12] to turn your your subroutines into filters you can do that i'm gonna i'm gonna get this code is
[00:04:19] not i don't believe this code is going to convey we're going to figure it out um so i'm going to
[00:04:25] leave it in here there's well let's say let's say you wanted to grab all of of the stuff instead of
[00:04:33] just like if you're using pandoc or something right maybe you don't want to transform each line
[00:04:37] as you go right maybe you don't want to do that maybe you want to transform like like everything
[00:04:43] maybe you want to take all of the input lines together and pass that as a single argument or
[00:04:49] whatever into pandoc or some other program without the line stuff there is another way to do that
[00:04:56] and i'm going to put that here right now so it's called filter buffer it's actually quite a bit
[00:05:05] easier to do this. And what this does is this grabs all the lines and puts them in there
[00:05:17] instead. And we're not going to get into funk name or any of these things. If you want to
[00:05:23] unpack what this does, I strongly recommend it. But when you use these things, you're going to
[00:05:30] need to have some sort of function so my func uh you know and then you up here you would have it
[00:05:40] you'd have it be uh you'd say filter and then you give it you pass all the arguments and it's really
[00:05:49] important part really important and return uh whatever the filter was so that'll bail out of
[00:05:54] the filter if it matched. Otherwise, it calls recursively into itself, right? So then you could
[00:06:01] say, we could actually make this into our filter, right? So instead of having to do all that code
[00:06:11] up there, we could just do this. You just say echo line line, and this will be called on every item
[00:06:20] that happens so so that's another way to do it and actually no that doesn't we
[00:06:28] don't need we don't need line we need we just need we only want to do one line
[00:06:35] at a time that's what the filter thing is here for so this is a this is kind of
[00:06:40] nice. You put echo, uh, yeah. And then, oh, and then the rest of whatever is passed in. That's
[00:06:51] what this is. So that, that passes in all the arguments. So, so, so yeah, there's a lot to
[00:06:59] unpack there. I mean, you know, stay tuned and keep looking at it. So the answer to the question
[00:07:04] is what is the unix linux filter command a filter command is just a command that accepts standard
[00:07:11] input and transforms each line at a time or reads the entire buffer and then transforms that and
[00:07:17] sends it on its way why are filters better uh filters are superior uh to other plugin approaches
[00:07:30] because they so easily attach together into pipelines, right? And this is a real nice thing.
[00:07:45] If I had done all of this in Lua or something, I could not have made it into a pipeline.
[00:07:52] but because i did i can do this i can say uh i can echo i don't know like blah blah
[00:08:06] here i mean you know let's pretend that right and then send that to
[00:08:10] uh temp foo and you can see it comments it out right so i mean i could even do it so i wanted
[00:08:20] colors the the point of this is that this this script can be combined in any number of unforeseen
[00:08:28] ways that you might it might even it's probably it's going to fix problems you don't even know
[00:08:33] you have later that's the reason to use filters is to build these pipeline items and if it takes
[00:08:39] by the way if if this takes if i do temp foo with with this as an argument it'll do the same thing
[00:08:47] actually no it won't because that one's hard-coded we didn't put the filter in
[00:08:51] there but you know what I'm saying so the the filter that's the advantage of
[00:08:55] that that filter thing so this that filter thing that I showed you the
[00:09:01] reason it's written that way is so that you can do either or either if you pass
[00:09:08] an argument it uses the argument otherwise it'll accept what's coming in
[00:09:12] So that's it. Have fun with that. Take a look at that. You really need to learn how to write a
[00:09:19] filter in Unix. If you do not know how to write a filter in a shell script, you don't know Unix
[00:09:24] and you don't know Linux. And it's one of the most basic, basic tenets of the Unix philosophy.
[00:09:29] So you really, really, really need to learn it. Go play with it. Here comes Eric. Nice to see you,
[00:09:39] Eric, it comes raining in at the end of our video.
[00:09:42] Stop.
