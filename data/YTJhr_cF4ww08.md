# 🚀 Move, Copy and Remove Files, Then Sort, Count and grep

Rob continues the Linux Command Line Field Guide series, also called a Linux command line cheat sheet, with the file commands and text tools that come next: tee, tree, mkdir, touch, seq, mv, cp, rm, file, head, tail, sort, uniq, wc and grep. Along the way Rob shows that a text file of commands is already a program, writes a tiny trash command with quotes and a test, and explains why rm has no undo. The grep part covers anchors and the difference between basic and extended regular expressions, and why an agent uses those and not Perl-style ones.

The field guide: https://github.com/rwxrob/linux-command-line-field-guide
Read it online: https://rwxrob.github.io/linux-command-line-field-guide/

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Day two: you are already programming
2:24 Turning a text file into a program
4:44 Where the field guide is going
6:03 tee
12:31 tree
13:06 mkdir -p
14:44 touch
22:17 seq
28:18 mv
33:27 cp
40:04 rm
44:53 Making a tiny trash command
54:20 file
58:06 head and tail
1:06:21 sort
1:08:01 uniq and wc
1:12:15 grep
1:18:02 Basic versus extended regular expressions
1:26:12 Perl-style regex and what your agent uses
1:28:05 What is next: editing files and GitHub

`#linux #commandline #fieldguide #cheatsheet #linuxcheatsheet #bash #grep #regex #terminal #beginners`

## Category

Science & Technology

## Transcription

[00:00:00] All right, here we are. We're doing this day two of the Linux command line field guide. And here's
[00:00:05] the commands for today. And as we get into it, I want to start with one thing. And I'm going to say
[00:00:09] this all the time. You are already programming. Somebody asked me, is it required to learn
[00:00:15] programming? Or can I just learn enough to get past the job and learn AI on the job?
[00:00:18] The answer is no, you can't. You've got to learn the basic Linux command line interaction and the
[00:00:29] Linux command line is bash. I'm going to say this again. I've said it a million times. I'm going to
[00:00:36] say it again. Every single time you execute a command on the Linux command line, you're writing
[00:00:42] a line of code. And I want to demonstrate this really quickly at the beginning of this video
[00:00:47] before we get into it, okay, to demonstrate what I'm talking about. But what I'm trying to convey
[00:00:51] is that you are programming. You started programming on the first time you typed ls and
[00:00:57] You got a terminal prompt.
[00:00:59] The first time you came onto the terminal,
[00:01:02] you were coding on that day.
[00:01:03] That is your code birthday.
[00:01:05] Write it down so you can celebrate it every year.
[00:01:07] You're a coder.
[00:01:11] You're a coder.
[00:01:12] Let me prove it to you.
[00:01:13] You remember last time when we learned a bunch of commands, right?
[00:01:15] We learned, I think we learned LS back then, right?
[00:01:18] And we learned PWD, right?
[00:01:20] What happens if you put those exact same commands?
[00:01:24] I think we learned CD.
[00:01:25] No, we didn't learn CD.
[00:01:26] Did we learn CD?
[00:01:27] I can't remember if we learned cd.
[00:01:28] I think we did.
[00:01:30] What happens if you put those exact same commands in a file?
[00:01:33] We'll name the tile temp foo, which is ls.
[00:01:37] I'm going to put the command ls in a file, all right?
[00:01:41] I'm going to put the command cd in a file.
[00:01:43] I'm going to cd into slash temp.
[00:01:46] And then let's do this.
[00:01:48] Let's put another one, pwd.
[00:01:49] We know all that.
[00:01:50] pwd lists the current working directory.
[00:01:52] We're going to ls.
[00:01:52] We're going to cd into temp.
[00:01:54] And then we're going to ls.
[00:01:55] And then we're gonna cd back into our home directory.
[00:01:59] And then we're gonna ls and pwd again.
[00:02:02] I mean, it's a really poor program, but it's a program.
[00:02:05] Watch, tab foo.
[00:02:07] Oh no, it didn't run.
[00:02:10] There's two things you need for a program
[00:02:12] from a text file that's got a bunch of commands in it
[00:02:16] to become a program, two things.
[00:02:19] One is it needs to have permission.
[00:02:21] We haven't learned this command yet,
[00:02:22] but I'm gonna cheat and show it to you early.
[00:02:24] chmod plus x. That gives it executable permissions. That means that the permission on the file,
[00:02:31] again, I'm kind of ahead of myself, but those little x's in the left, rwx, that's where my name
[00:02:37] comes from, that means that that red file can be run. It's executable. That means the computer says,
[00:02:42] oh, this has permission to be running. Let's see how to run it. So the next thing it needs
[00:02:48] is, so there's the commands running, right? There's all the commands running. We did echo
[00:02:53] last time. So that is the program running. And by default, when you run a file that's got a bunch
[00:03:01] of stuff in it, the computer, the shell, assumes that those are the commands that you want to run
[00:03:08] right now. Right now. Those are the commands you want to run. And so it runs them using the current
[00:03:14] shell. Now, if I wanted to make something different and I wanted to put commands in a different file,
[00:03:21] I could do one step further and I could make sure it knew exactly what I wanted to run.
[00:03:26] And that's where the shebang line comes in, which is just kind of way advanced for you.
[00:03:30] Bin sh, right?
[00:03:33] So that's going to use the posic shell to run the same commands, right?
[00:03:37] There is another one, user bin bash.
[00:03:42] That's the bash command line.
[00:03:44] We'll run that same exact thing.
[00:03:47] I don't know if you can see here, but it's getting me all kinds of stuff like,
[00:03:50] oh, you're doing this wrong.
[00:03:51] You know why?
[00:03:51] Because my editor, I'm using Vim, my editor, NeoVim, is telling me that these lines have
[00:03:58] problems and that they need to be checked out.
[00:04:00] That is a precursor to what we're going to talk about when we talk about the bash command
[00:04:04] itself, which is one of the last commands we're going to talk about.
[00:04:07] But when we do, we're going to talk about how to write bash scripts.
[00:04:10] But as we go through the Linux command line field guide, incrementally, we're going to
[00:04:15] talk about not just the commands and the aliases and the functions that are there, but the actual
[00:04:20] keywords, things like if and else and stuff like that, so that you can look at all of those things.
[00:04:26] I'm going to talk about variables, which I think we already talked about somewhat, okay, and standard
[00:04:32] input and standard output. So that's kind of where we're going. So you are a coder. You're a coder
[00:04:38] today. You're already writing code, right? And you can know that as we go into it.
[00:04:44] Okay, so this is me talking to my agent about whether we should do agentic yet.
[00:04:49] I decided to do the rest of the series on the field guide first.
[00:04:54] Okay, so here's what we covered so far in the field guide.
[00:04:57] So we covered type, man, help, info, more or less, t, cat, echo, printf, xargs, pwd, cd, ls, and bash.
[00:05:06] So that's kind of a review of those things.
[00:05:09] Let's go back and study the rest of the stuff that we're going to cover today.
[00:05:14] And we're going to talk about them one at a time.
[00:05:19] Extremes are serious.
[00:05:20] We're going to do these kinds of things.
[00:05:25] File forensics, we're not going to do that yet.
[00:05:27] Yeah, those are all much later.
[00:05:29] So I'm using an AI for all of this to help me develop the stuff,
[00:05:33] but that's not going to be covered in any of this series.
[00:05:36] This is just about the commands.
[00:05:37] All right, so let's talk about the next one, cmd table.
[00:05:42] T, we're going to talk about pagers.
[00:05:44] So the reason T is on the first of the list here
[00:05:46] is because we should have covered this before
[00:05:48] when we covered more and less, but we missed it.
[00:05:50] All right, what does T do?
[00:05:52] T does one thing, man T, you can go read about it.
[00:05:56] Copy standard input to each file
[00:05:58] and also to the standard output.
[00:05:59] So we talked at length about standard input and output.
[00:06:03] Pause the video, what's the number for each?
[00:06:06] Do you remember it?
[00:06:06] You should.
[00:06:07] And the only thing tee does
[00:06:10] is it copies the standard input to a file
[00:06:15] in addition to keeping it going in the pipeline.
[00:06:18] So let me, why would you want something like this, right?
[00:06:20] So let's say you're making a,
[00:06:24] I'm going to kind of make a contrived example.
[00:06:26] Let's say, well, oh no, let's see.
[00:06:30] Let's see, while I'm making up an example,
[00:06:33] I'm not going to cover any of this,
[00:06:34] but while true, that gives us an infinite loop,
[00:06:38] do echo, let's see, plus, plus, sleep, one, done.
[00:06:51] All right, so that's just, we just made a stupid loop, right?
[00:06:57] But let's say that I have a loop that's, I mean, whatever, it's printing out stuff,
[00:07:03] right but it's running it's running okay and we don't necessarily want to wait for the whole thing
[00:07:10] to to write to a file so if i were to take the whole thing and write it to a file temp uh log
[00:07:17] right it's like but i can't see what it's doing what's it doing mr rob i don't know what it's
[00:07:23] doing it's actually doing stuff i promise i promise it's doing stuff but you can't see it
[00:07:29] until you cancel it right and we haven't talked about all the process management stuff i we
[00:07:34] definitely need to i don't know when but we definitely need to talk about that that is uh
[00:07:40] all early in the over the wire bandit stuff so we probably should talk about it probably next time
[00:07:44] but we can't see what it's doing so i just canceled it control c and i know i have this
[00:07:50] big old file well i can look at the file you know more already right you guys already know this
[00:07:54] command and it got up to 35 before we killed it but what if you wanted to see that output
[00:07:59] while it was also writing it to the log.
[00:08:02] And there's lots of reasons for this,
[00:08:03] but that's where T comes in.
[00:08:06] So let's actually zero out that file.
[00:08:07] Here's a secret.
[00:08:09] That's how you can zero a file without having anything in it.
[00:08:13] Remember that whole redirection, indirection thing?
[00:08:15] By the way, I've done that on accident before.
[00:08:19] And if you don't have no clobber on, it's a very sad day.
[00:08:26] Has any of our veterans actually zeroed out a file before?
[00:08:31] It's very, very bad.
[00:08:35] So anyway, so yeah.
[00:08:39] All right, so this is empty log, right?
[00:08:42] So let's go do our thing again.
[00:08:43] Here's our loop.
[00:08:45] It's just adding one to the log and rewriting it
[00:08:47] to temp log, right?
[00:08:48] But instead of rewriting it to temp log, what if we did this?
[00:08:51] What if we write T?
[00:08:53] We pipe it to T, and then we write to temp log, right?
[00:08:58] I don't even think it needs the redirect, actually.
[00:09:02] I think it's going to be fine like this.
[00:09:03] Yep.
[00:09:05] Oh, my gosh, it remembers where we were.
[00:09:08] You know why?
[00:09:09] Because C, the variable C, is still in the current environment.
[00:09:14] So I remembered where we were and kept logging.
[00:09:17] I could have just made it a pen and said.
[00:09:19] So Control-C.
[00:09:20] so if i do more temp log what's in there okay so now temp log has all of those lines in it
[00:09:27] and we were also able to watch it okay so so that is what's up with that that's what the command t
[00:09:37] does uh it allows you to write to standard output and to um you know also see it so a lot of times
[00:09:50] that's what people will do. I think you could probably, I think it would actually have been
[00:09:54] a mistake to do a redirect here because I think that would have redirected T's output
[00:09:59] and also tried to write a file. I think that's a mistake. Yeah, see, that's a mistake, right?
[00:10:05] So you wouldn't just, you'd want to get rid of the redirection at that point because T's already
[00:10:09] going to do the redirection for you, okay? So that's the tee command. I don't think there's
[00:10:16] really anything more about tea that you ever need to know besides that um that's just that's the
[00:10:21] purpose of tea so we'll we'll wrap up the tea conversation there uh for a second all right
[00:10:28] i'm going to pause the video really quick all right we're back um all right so i had to take
[00:10:33] a moment to like talk to my chat and see if we should actually jump into what a job and a process
[00:10:38] and all that stuff are i think that we're going to save that until after we talk about how to edit
[00:10:45] files. So today, all of these commands are largely about files, handling files, specifically text
[00:10:54] files mostly. And so let's get into that. Last week was mostly about navigation and how to get
[00:11:00] around. This week is mostly about files and how to do stuff with them without editing them.
[00:11:08] And I assume probably next week we'll talk about how to edit files as a big topic.
[00:11:15] But we'll get into it.
[00:11:17] So we covered T already.
[00:11:18] The next thing let's talk about is tree.
[00:11:20] So we talked about LS last week.
[00:11:26] This is another one that kind of got missed.
[00:11:28] Tree is a command that has to be installed.
[00:11:33] So if you're on your Mac, that's brew install tree, I think.
[00:11:37] uh i don't know how to install tree on on on ubuntu i think it's uh it's in my dot files rwxrob
[00:11:45] slash dot install and you can go look and see how to install it if you want it but i did want to
[00:11:50] mention it really quickly because what it does is it shows you all that whoa like too many because
[00:11:55] there's git there um it shows you all the the files in the current directory where you're at
[00:11:59] so if i went into my uh temp i guess we'll go here and i did tree it'll show you all the files
[00:12:06] that are here and the subdirectories that they're in and stuff like that none of that is private so
[00:12:12] don't worry but it does give you a file structure on the terminal command line now of course that
[00:12:18] went clear off the screen so i'm going to pipe that to more and that's going to show you all
[00:12:22] the individual items that are there um and so that that's it that's it for tree um uh we're
[00:12:31] we're going to go through these pretty quickly. So tree is just a better way to navigate and look
[00:12:37] at the tree. There are lots of other options related to that. When we get into the find
[00:12:46] command, you can see that that is another alternative. If you want to make a note about
[00:12:49] that right now, find dot will show you all the files without a tree. And you can just look at it,
[00:12:57] you know directly um and you know so that'll that'll give you that um back to the command table
[00:13:06] okay so make dir so directories and files we're gonna have to talk about what they are really
[00:13:14] quickly before we get into this you already kind of probably have the an idea about what a what a
[00:13:19] folder is or a file a directory a directory is just a thing that holds files in it and those
[00:13:25] files can be all different types of files which we won't necessarily get into here but in general
[00:13:30] they are text files uh compiled uh you know binary files and uh other different types that
[00:13:39] can be called out with this command right here file which we'll get to later so the first command
[00:13:46] is make dir what that does is it makes a folder right where you are at the current location and
[00:13:53] And then you can put stuff into it.
[00:13:56] On Linux, makedir has an option called -p, which will create a parent directory for each
[00:14:04] directory in the list.
[00:14:06] And most of the time, you're going to want to use this.
[00:14:08] This is not supported on Mac by default, because Mac is BSD Unix, it's not Linux.
[00:14:14] what it does is -p some long path here so so now I have this you know long path
[00:14:29] here I have this big long file directory and I'm gonna put a D there and you can
[00:14:35] see that that is a directory I can CD into that I can make stuff in there and
[00:14:38] that'll that'll make those things and let's actually make a file in there so
[00:14:44] So let's use the next command, touch.
[00:14:46] What does touch do?
[00:14:47] Touch either makes a new file, a text file specifically,
[00:14:52] or it updates the last modified time on the file.
[00:14:57] So we're not going to talk about the stuff here
[00:15:01] in the file listing just yet.
[00:15:02] We'll come back to it in a bit.
[00:15:04] But for right now, let's just make a new file there.
[00:15:07] So let's touch some tab, tab, tab, tab.
[00:15:11] And then we're going to say somefile.txt.
[00:15:14] So now we have the file there, ls-l.
[00:15:19] And we can see that the file is there.
[00:15:22] It's brand spanking new, made on January 1st.
[00:15:25] That's right, it's New Year's Day.
[00:15:26] And it has read-write permissions.
[00:15:29] We'll get into that.
[00:15:29] But you can see all of this stuff, right?
[00:15:31] See this little timestamp right here?
[00:15:33] Watch what happens if I do the command again.
[00:15:35] Now it's updated the timestamp to be something new.
[00:15:41] This technique of creating a file that's got a timestamp update is very useful when comparing
[00:15:48] a point in time.
[00:15:51] So remember touch, it's very nice to, there's two reasons that I use touch in practical
[00:15:57] sense.
[00:15:57] A lot of people don't use that at all.
[00:15:59] The first one is just to make a new file.
[00:16:03] You just want a new file, like why would I use touch?
[00:16:06] The reason you would use touch is because I have been burned more than one time
[00:16:09] by making a new file in a place that I don't have permission to write.
[00:16:14] And I know that's a tough thing to describe.
[00:16:19] There's at least one veteran who understands exactly what I said out there.
[00:16:22] If that's you, please put a commiserating message below.
[00:16:28] Has anybody ever started to make a file and they opened up their editor
[00:16:32] in a place that they don't have access because they forgot to change to root access or something?
[00:16:36] And now they're editing this really long script
[00:16:38] and they're making this great file
[00:16:39] or this new configuration change
[00:16:41] and then they go to save it and they can't do it.
[00:16:42] And they're like, damn it, I'm in the wrong place.
[00:16:47] I didn't check my permissions.
[00:16:48] I can't change the file or I made this new file.
[00:16:50] I can't even edit it.
[00:16:51] Because all of the editors,
[00:16:54] all of the text-based editors will not,
[00:16:56] they'll let you open up and edit a file,
[00:16:58] make a new file without having permission to save it
[00:17:00] into the place that you want to save it
[00:17:02] until you go to save it.
[00:17:04] And then you go to save it and you can't save it.
[00:17:06] because you have permission like well now what do i do if i exit out of my session i lose all of my
[00:17:10] work well the answer is you need to like write it to some place that you can save it slash temp
[00:17:16] probably and then you need to like use the mv command which we're going to learn and you move
[00:17:20] it back over the place but who wants to do that so the way to avoid that is make the file first
[00:17:27] using the touch command so you're in the directory you think you're in a place just as a matter of
[00:17:33] course, just go touch new file or touch whatever. That'll make the new file. If it has a permissions
[00:17:37] problem right away, it'll tell you, oh, you're in the wrong place. And I'm like, oh, yeah, yeah, yeah.
[00:17:41] Okay. Souter root. Now touch. Right? Now you can make the new file or whatever, and you don't get
[00:17:46] that problem. I know it's a very tiny thing, but I got to tell you, I use it all the time.
[00:17:52] Some people think it's an unnecessary extra step, but I tell you what, all of that extra time spent
[00:17:58] using that unnecessary extra step
[00:18:00] is definitely worth the time you would have
[00:18:02] lost reorganizing
[00:18:04] files or punting
[00:18:05] and end up losing the whole thing and rewriting it again
[00:18:08] which I have also done
[00:18:09] so
[00:18:11] so yeah just use touch first
[00:18:13] yeah and yeah touch me
[00:18:15] somebody's gonna do a Samantha
[00:18:18] Fox story I met
[00:18:20] Samantha Fox I was invited to her inner posse
[00:18:22] on a Russian cruise ship when she came to
[00:18:24] on concert and she tried to set
[00:18:26] me up with her manager but
[00:18:28] that's a story for another day. It's a true story. So, okay. So touch. Touch is the command to
[00:18:36] touch a file. The other really neat thing about touch that you can do is you can use it as a line
[00:18:44] in the sand chronologically. So let's say you wanted to write a tripwire clone that will detect
[00:18:50] all the files that change on your system from a given date. Then when that program runs, the last
[00:18:55] thing you can have the program do is touch the file in your cache someplace and that file's
[00:19:00] timestamp can then be used to compare against every other file and see which file is newer and
[00:19:06] that makes the use of find to compare two files like here show me the file that's newer than this
[00:19:12] other file is is very easy to do with the different tools out there including find to say I want to
[00:19:19] see this other file, right? Which one is newer? And that gives you kind of a way to put a
[00:19:27] chronological line in the sand. It's a very useful technique. So a lot of people would say
[00:19:32] the touch has no value. I think it has a tremendous amount of value. It also allows you to set the
[00:19:39] date of a file in the past. So just a little caution here, if you're a security person,
[00:19:48] that you can use touch to lie about when the file was made.
[00:19:51] There's ways around that to detect that that's been messed with.
[00:19:54] But you can actually retroactively change a file
[00:19:58] to look like it was made a year ago.
[00:19:59] And you can see all the kinds of problems with that, right?
[00:20:02] One, you should never trust the timestamp on a file, period.
[00:20:05] Because it could have been manipulated by somebody
[00:20:08] that could have changed it.
[00:20:09] Two, you can do that if you want to,
[00:20:12] to make it look old.
[00:20:14] All right, so that's touch.
[00:20:16] Let's move on to some other things that I feel like maybe got skipped.
[00:20:22] But before we do that, let's do some fun stuff with touch.
[00:20:26] I want to introduce you to a new many-at-once kind of thing.
[00:20:33] As we've been going along, I've been introducing elements of the command line
[00:20:37] regarding arguments that are not necessarily commands themselves.
[00:20:41] And the one I want to show you right now is a form of argument expansion that is really cool.
[00:20:48] So let's say I want to make 10 files in there.
[00:20:51] Instead of doing touch some file, what if I do some file and I want 0, 1 to 10.
[00:21:02] I want to make 10 different files in here all at once without writing a loop.
[00:21:05] Boom.
[00:21:06] Now watch.
[00:21:08] We have ls-l at directory.
[00:21:11] Whoops.
[00:21:12] And we can look inside of the directory,
[00:21:15] and we have 10 files created with the exact numbers that we wanted.
[00:21:19] There are a lot of people who don't know about that.
[00:21:22] I am going to tell you for sure,
[00:21:26] there are a lot of professional system administrators
[00:21:28] that live their entire lives on the command line
[00:21:30] and have no idea about how to do that.
[00:21:32] Another really cool thing to do with that would be,
[00:21:36] we're going to do this with MV later,
[00:21:37] But you could actually create, well, there's just all kinds of possibilities here.
[00:21:43] It doesn't necessarily have to be a series.
[00:21:45] It can also be a comma list.
[00:21:47] So you can touch some file, foo and a bar file, and that will actually create both of
[00:21:55] those files, foo and bar, at the same time because it expands it into two separate arguments.
[00:22:00] And you learned something new today.
[00:22:03] Nice.
[00:22:04] Okay, so I do try to throw those little things in there on occasion because they're not always
[00:22:09] obvious to everybody. And maybe somebody will pick up one of those ideas. You can do something
[00:22:17] like that with the next command, which is called sequence. So sequence is an old school POSIX
[00:22:25] command that will actually run through the sequence of numbers. So 1 and 10, and it will do
[00:22:34] it will print out all of those numbers. I'm not sure if it has a tab. It does not.
[00:22:41] I don't use sequence very much, but it's worth mentioning right now because if you're forced to
[00:22:46] write a POSIX script that doesn't have that little argument expansion that I did, that is a bash
[00:22:51] only thing. Bash and a little bit of Z shell, but it's bash. That's where it was invented.
[00:22:58] The equivalent of doing the same thing in the old days was using the SCQ command, which
[00:23:04] takes you from the first to the last, and increments, it does look like there are separators
[00:23:10] and equal width and printf formatting.
[00:23:12] I've never done any of those things, okay?
[00:23:15] I just mentioned it because it's a thing.
[00:23:21] So, oh, it says print every third number from 5 to 20.
[00:23:25] Most of the time when people do this sort of thing,
[00:23:28] they're doing something like this.
[00:23:30] Let's do bar.
[00:23:34] Yeah, and then let's do this.
[00:23:36] Oops, this is going to be hard.
[00:23:39] It's got to be escaped.
[00:23:40] Okay, so there you go.
[00:23:41] You see what I'm saying, right?
[00:23:43] I don't know that you could do that
[00:23:45] with the other method that I did with Bash.
[00:23:47] So I guess that's a valuable way to use SEQ instead
[00:23:51] to be able to create the joiner, the joiner character.
[00:23:54] That's kind of a cool little usage of it.
[00:23:56] Mostly, though, you'll see it like this.
[00:23:58] You'll see for i in 1 to 10, do echo i done.
[00:24:07] And, I mean, you know, that's kind of the equivalent, right?
[00:24:10] Or if you wanted to do the thing that we just did,
[00:24:17] you can kind of get it like this, but then you have the one on the end,
[00:24:19] so it's not really joined, right?
[00:24:21] That's not really the same thing.
[00:24:23] But if you wanted to do that in POSIX shell,
[00:24:27] the only way to do this would be with SEQ.
[00:24:34] So, and the way you would do that
[00:24:37] would be something like this.
[00:24:38] You do, instead of this, you would make it a subshell,
[00:24:41] which we haven't talked about yet, I don't think.
[00:24:43] But we do sequence 110,
[00:24:49] and then that would take you through all the numbers.
[00:24:52] And you see this idiom, and idiom again is an exact snippet of code that's commonly repeated.
[00:24:59] You'll see that idiom a lot in POSIX shell coding that is non-BASH.
[00:25:06] And this is not the place to talk about it, but at some point you need to make a decision
[00:25:12] when it comes to writing a script.
[00:25:13] Do you want to write POSIX-compliant Unix that's compliant with everything on the planet,
[00:25:20] Or do you want to use the advantages of bash, uh, and, or Z shell, which are sort of related,
[00:25:26] um, to write, you know, a modern, uh, bash script. Uh, I don't need to tell you that
[00:25:34] bash is far more powerful and secure, uh, than anything else. And pretty much everything has
[00:25:39] bash these days, but there is an occasion where writing POSIX is, is better. Um, I have done
[00:25:47] extensive number of tests and bash is not measurably less efficient than posix uh i know
[00:25:55] that's crazy but in the modern era it's it's so negligible it's not even worth really thinking
[00:26:00] about and the security features and advantages of bash are really you know a single convincing
[00:26:06] argument uh most of the shell code that all agents have been trained on has been bash code
[00:26:11] that's another reason to consider that all right let's go back to our list uh where's our command
[00:26:17] table. I'm looking for my command table. Okay, so we've done makeDuro, touch, SEQ, sequence if you
[00:26:25] want. Okay, now it's time to move those files around. So let's say that we have tempFu, right?
[00:26:34] I have that tempFu file I made. And I don't want it to be tempFu. I want it to be called bar.
[00:26:40] First of all, let's see if there's a bar file.
[00:26:42] And there's no bar file.
[00:26:45] The reason for that is because if you move a file,
[00:26:48] if you MV a file and you rename it,
[00:26:52] and the other file exists,
[00:26:53] unless you have set no clobber,
[00:26:56] which I think we covered last time,
[00:26:57] it will very quietly blow that file away.
[00:27:01] Raise your hand if you're a veteran
[00:27:03] and you have blown a file away
[00:27:04] by moving another file on top of it
[00:27:07] without being prompted to see
[00:27:08] if you wanted to destroy it or not.
[00:27:10] there are many many ways to destroy things in unix and linux there's a lot of power on the
[00:27:15] command line and a lot of those safeties and and safety nets are not there for you by default
[00:27:20] so you need to be very careful as there's a lot with great power comes great responsibility and
[00:27:26] i gotta tell you this is one of those times so i can do this i can do move temp foo to temp bar
[00:27:33] but let me ask you now that you know about parameter expansion or argument expansion
[00:27:39] how can i do this in a better way you already know the answer you already know the answer
[00:27:46] foo comma bar
[00:27:50] think about that what is that doing that's expanding the argument into temp foo and a
[00:27:58] temp bar so it's moving from the one to the other if you do that make sure you get the order right
[00:28:02] so slash temp and you'll see that we have a a bar that's red because it's executable
[00:28:11] and we no longer have a foo okay now uh probably time to do the next one
[00:28:18] so okay so mv does two things that you really need to care about one it moves files
[00:28:27] into another location, and two, it renames files. In this particular case, because both files are in
[00:28:35] the same location, it renames it. But what happens if I do this? Var, and I want to move it into my
[00:28:43] home directory. Now what? The second argument is a directory. So if the second argument, or the last
[00:28:50] argument is a directory, it'll move it into the directory. So now when I ls my home directory,
[00:28:56] you'll see a bunch of stuff here, but you can see now that the bar file is in my home directory.
[00:29:02] The other thing to keep in mind is that when doing it that way, when using mv to move a bunch
[00:29:09] of files into a directory, the last argument has to be a directory. But if you want to move a whole
[00:29:14] bunch of files in there just be careful because if that last file is not a directory it's a file
[00:29:21] it does very odd things it does very odd things let me show you so if i go into temp let's do
[00:29:28] this let's say let's make a directory called um uh i don't know what all that stuff is but let's
[00:29:36] Let's say, makeDirectoryTargetD, and let's make a whole bunch of files.
[00:29:45] Let's say, touchSum1 to 10.txt.
[00:29:53] Okay, so now we got all these files, right?
[00:29:55] Now what?
[00:29:57] How do I move all those files into my target directory?
[00:30:03] sum and I could type them all out if I wanted to or I could do this I could say
[00:30:09] I want all the files that have dot txt and I put this glob that's one of the
[00:30:17] first patterns you've seen that says whatever just put whatever here and and
[00:30:23] then that will move all of those things into some all right so now everything is
[00:30:29] now in sum lsm it's all there right and uh wait why is there why is there a long thing in there
[00:30:40] what did i do i don't think that should be in there
[00:30:45] why is long in there
[00:30:50] i didn't put that in there oh there's another directory oh i must have had some directory in
[00:30:59] there already. What am I talking about? I totally screwed up. I did. I made a sum directory from
[00:31:09] before, and then I want to move all of my sum files. This is a good example. I actually made
[00:31:16] a target d for that, and I put it in the totally wrong directory. Dumb me. All right, so now it's
[00:31:21] where I wanted. Sorry about that. So now everything's in there. I was like, what's that
[00:31:26] other thing so now we have we have this directory that's got everything in here okay um it's worth
[00:31:33] mentioning now that we can actually uh be more precise with that um so like if i wanted to do
[00:31:40] this if i said i want some if i wanted to uh move some nine uh nine dot let's see whoops
[00:31:47] target d.
[00:31:51] If I move some 9 and I want it to be,
[00:31:55] let's say we want it to be backed up somehow, right?
[00:31:59] We can say some 9.txt.back.
[00:32:03] Okay.
[00:32:04] And that's actually a type of file.
[00:32:07] So, you know, is that going to be included?
[00:32:10] Right?
[00:32:11] If I was to move it around, make directory another d,
[00:32:16] Move target d sum, all the sum files.
[00:32:21] I want all the sum files except for back.
[00:32:24] And, you know, I go to sum.txt.
[00:32:28] Is that going to get the back or no?
[00:32:31] It's not.
[00:32:33] Why?
[00:32:33] Because it has a thing on the end of it.
[00:32:37] So if I wanted to move all the files except for the dot back,
[00:32:42] I would leave it like that.
[00:32:44] But if I wanted to get everything on the end of it,
[00:32:46] then I also need to do that.
[00:32:47] And that's going to say, the file can be named any of these things.
[00:32:50] It doesn't matter.
[00:32:51] And I put that into other, whoops.
[00:32:53] Where am I?
[00:32:56] Did I not make a directory called?
[00:32:58] Oh, another.
[00:33:00] Okay, here we go.
[00:33:00] So, and then we can list another D and we have all the files there.
[00:33:04] Okay.
[00:33:04] This use of argument expansion is going to be something you're going to be doing a lot.
[00:33:10] Argument parameter expansion, they kind of are similar.
[00:33:13] I'm calling it argument expansion though.
[00:33:16] as opposed to parameter expansion.
[00:33:19] So that's been a summary of that for MV.
[00:33:25] So the other commands that are really easy to get into
[00:33:27] is a copy command.
[00:33:29] So copy is the same as MV, except for it actually
[00:33:34] makes a copy instead of moving it.
[00:33:37] In every other way, it's the same thing,
[00:33:40] except for you can't do it on multiple things, I guess.
[00:33:43] So like if I wanted to CD into another,
[00:33:47] we want to copy some, some, we want to copy.
[00:33:51] So, yeah, I did the MV, right?
[00:33:56] So what I, let's do this.
[00:33:59] So let's do, let's move it back to the way it was.
[00:34:01] So move, move, ah, move some nine.
[00:34:05] Okay, here's, here's the trick.
[00:34:06] Watch this.
[00:34:08] Movesum9.txt back to watch this to the same exact thing with no extension.
[00:34:15] Yep, and then, yep.
[00:34:19] So what did that just do?
[00:34:21] I promise you there's a veteran who just saw that.
[00:34:24] He has no idea what I just did.
[00:34:25] Think about it.
[00:34:29] I saved myself a ton of typing.
[00:34:38] So, I said move it, and move it so that it doesn't have a suffix anymore.
[00:34:46] And, okay, so now let's do, let's actually make a backup using the copy command.
[00:34:52] Copy sum9.txt to sum9, and this is where it's actually really useful.
[00:35:03] Let's say we don't want to blow away our txt extension because we want to still be able
[00:35:06] to read it and you know files you know systems look at the extension but we want to actually
[00:35:11] change the name so it has backup this is really fun so they can say back you can say i want to
[00:35:17] copy this into uh dash back dash backup or whatever and now we do an ls and we get that
[00:35:31] dot backup and we actually change the name think about what you would have to type to get that to
[00:35:36] work without doing that little trick. So, you know, there are still things to be learned out
[00:35:43] there. I'm telling you, these are like fun little, little things that you, I learned way, way, way
[00:35:47] too late in my career. So hopefully some of this is helping out the beginners out there to do some
[00:35:53] really cool things. I promise you, if you type something like that on the command line in front
[00:35:56] of a presentation and you, a bunch of veterans, they'll be like, oh my God, what's this magic?
[00:36:01] Because they won't have seen, it's the kind of thing you would see in a Mr. Robot episode,
[00:36:06] even though it's, you know, pretty common, easy. Now you understand it. Okay, so we'll do, let's do
[00:36:12] cmd table. So we've done mv, we've done copy, copy, again, copy just, just copies it. You can read
[00:36:21] all about the copy command. There are copying and preserving permissions. There's, if you want to
[00:36:27] copy it recursively, let's talk about that. So this is probably the biggest one besides just the
[00:36:32] regular copying of a single file. Um, if you want to have a directory that has a bunch of files in
[00:36:38] it like this, and you want to copy all of that to something else, you have to do something kind of
[00:36:43] special. So let's say I wanted to copy everything in another directory. I want to copy the whole
[00:36:48] directory, right? So you can't just do other directory to yet another, uh, D and it's like,
[00:36:57] it can't do it it just does not know how but it gives you a hint it gives you a hint it says dash
[00:37:06] r is not specified emitting directory another um and if you do dash r it it will do it but it
[00:37:13] might not do what you think so now we're going to ls yet another directory we can do tree on yet
[00:37:21] another directory and look at what's in here and we see that we've got all the files in there right
[00:37:25] but but do we still have them in another directory let's go see
[00:37:30] yep they're still there okay so it copied the whole thing now what if we did this
[00:37:37] what if we copied another directory and yet another directory
[00:37:42] i was not even put the directory things in there that's just because i tabbed
[00:37:46] and we put uh non-existent
[00:37:49] it's like nope can't do that there's no directory called non-existent not going to make it
[00:37:55] let's make it. Make dir. You already know how to do this. Non-existent. And we're going to copy
[00:38:02] those into there. Now what is that possibly going to look like? Oh my god. What the hell?
[00:38:06] So now we have two directories inside of the other one. So the same rules apply for directories
[00:38:16] as for files recursively if you do dash r. I promise you you're going to do dash r a lot.
[00:38:24] and you're going to be tripped up because in some commands it's dash capital r in fact i think it's
[00:38:28] mcp uh i think scp is the one that has dash capital r yeah when copying two remote hosts
[00:38:36] if the uri format is used a port cannot be specified on the target if the dash r option is
[00:38:40] used um so let me look for it i can't remember which one it is there we go uh copies between
[00:38:52] two remote hosts by default.
[00:38:54] This option instead copies between two remote hosts
[00:38:58] by connecting to it.
[00:38:59] No, I guess not.
[00:38:59] Oh, it is dash r.
[00:39:00] It's lowercase r.
[00:39:01] Okay.
[00:39:01] Copies an entire directory.
[00:39:04] I can't remember which one,
[00:39:06] but there's a command out there
[00:39:07] where you would intuit that it is dash r.
[00:39:10] It's actually not.
[00:39:11] It's capital R.
[00:39:11] I can't remember which one it is.
[00:39:12] It's not SCP, though.
[00:39:14] So it's probably worth mentioning.
[00:39:16] We'll mention it later
[00:39:17] when we cover this command with all the SSH stuff,
[00:39:20] But there's a command called SCP, which is the CP command from one machine to another.
[00:39:27] And the biggest mistake people make is they leave the colon off and then using it,
[00:39:34] SCP app operates just like CP if it does not know it's a remote host.
[00:39:40] And it will think the remote host is a directory.
[00:39:42] And you'll end up with a local directory that's a full copy of what you try to copy out of the remote host
[00:39:46] instead of an actual copying to the remote host because you forgot the colon.
[00:39:50] I guarantee you, you will do that at least once in your career, so anyway, this is why I think
[00:39:59] you should watch people who have made the mistakes that I have made, because I actually
[00:40:04] do this, I'm not just talking about it, all right, so MVCP and RM, so RM, which happens
[00:40:15] to be my initials. And this is the one that everybody loves to make jokes about. Okay.
[00:40:24] They absolutely love to make jokes about this command. And I am going to talk about some stuff
[00:40:31] about why the joke isn't funny, not just because of what it potentially could do when people try
[00:40:36] to troll you, but because it's wrong. All right. So the RM command, the RM command gets rid of
[00:40:42] things right so you remember that log file stupid log file right let's get rid of it rm log i mean
[00:40:50] come on you notice it doesn't tell you that it did anything you have to do an ls-l to see that
[00:40:54] the log file or whatever is not there anymore right uh and you say nope nope i can do ls log
[00:41:00] is it there nope it's gone you killed it so by default rm just removes the file
[00:41:06] it will not remove a directory so uh the sum directory let's go ahead and try that remove some
[00:41:13] like nope it's a directory can't do it and a lot of people right here would suggest
[00:41:21] that you go ahead and do rm-recursive and delete the entire directory this is when you get the very
[00:41:29] very very dangerous command i have destroyed an entire system with this command on accident before
[00:41:35] uh hey how you doing happy new year so they'll do rm dash r right and then they'll do f because
[00:41:44] they want to force it on top of that they don't want to be prompted right it's like so by default
[00:41:49] force is usually not enabled but a lot of times they'll put an f there what does f do
[00:41:53] the f says force it force it if it's not there go ahead don't prompt for it a lot of times
[00:42:00] The prompt, it will do it.
[00:42:02] So I, wait, where's my sum?
[00:42:05] Okay, so watch, watch, watch, watch.
[00:42:11] So if I, so let's do tree on sum.
[00:42:15] I want you to see this.
[00:42:16] So you see sum is a path here, and there we go.
[00:42:21] It's got the whole entire path.
[00:42:22] And we've got sum long path here, and we tried to remove it,
[00:42:28] And it did just fine, right?
[00:42:30] But a lot of times, rm will be aliased to dash i.
[00:42:34] And you might want to do this to be safe,
[00:42:36] because it'll say, cannot remove sum as a directory,
[00:42:40] first of all.
[00:42:41] But even if you were to do an r, it'd be like, no,
[00:42:44] do you really want it to descend and delete it all?
[00:42:47] And the f would actually force it to not do that.
[00:42:51] So you can just know about these different commands.
[00:42:54] But you'll see people joke all the time about this.
[00:42:57] It'll say rm-rf slash, which is supposed to delete your entire root file system, but it
[00:43:06] doesn't.
[00:43:06] It doesn't.
[00:43:09] First of all, you don't have permission, right?
[00:43:12] It is dangerous to operate recursively on slash.
[00:43:17] Use dash dash no preservative word to override its failsafe.
[00:43:20] This is why this joke doesn't work.
[00:43:23] You can even be root and try that, and it will give you the same error.
[00:43:28] So before you go launching into the, oh, just do rm-rf in some chat and reveal the fact
[00:43:34] that you don't know what the hell you're talking about, now you know.
[00:43:38] Okay, it's not, the joke's not as funny if you type dash dash no preserve root.
[00:43:43] If you want to do that kind of thing, do the fork bomb.
[00:43:46] You know what I'm talking about.
[00:43:48] That is accurate and is very fun.
[00:43:50] Yeah.
[00:43:53] back in the 90s, yeah, the Dell command was really dangerous for other things. True. Yeah.
[00:43:58] So there you go. So that's, but that will remove it, uh, without asking you. So if you do
[00:44:06] recursively remove something like that, you've removed everything and it is not recoverable.
[00:44:11] If you have not been using Git and GitHub to preserve all your stuff, or you don't have
[00:44:16] Snapchop on your file system, which is very uncommon these days, then there's no way you're
[00:44:21] going to get that data back it's gone short of like doing like fbi level forensics on the disc
[00:44:27] you're done so it's gone um and and that's it's just important that you know that that's the truth
[00:44:34] that's like it's not like people the reason people need to understand this is because a lot of people
[00:44:39] come from the world where it's not really gone it's in the trash i can go grab it out of the
[00:44:45] trash. There's no trash in Unix and Linux. There's no trash. You can make it. You can make it.
[00:44:53] By the way, how would you make a trash command? You know everything necessary to make a trash
[00:45:00] script. You want to do it right now? Let's do it. Let's do it. I'm inspired for you to write
[00:45:05] your first script. Okay? I'm inspired to have you learn how to write your very first script.
[00:45:11] We already learned how to put commands. You know every command necessary to make a trash
[00:45:15] command. Okay, let's start with this. Let's make a command. Let's write it in temp for the hell of
[00:45:20] it. Touch trash. All right. What are the commands that we would need to do instead of deleting it?
[00:45:27] Right. So let's say, let's be simple. Let's do it with the file or a directory.
[00:45:34] All right. So let's do this. I'm going to edit the file. You don't know how to edit files yet,
[00:45:39] which if you want to try this right away on your own, just do nano. That'll help you. You can learn
[00:45:44] nano a little bit okay i'm not going to use nano because i can't use it i hate it i'm going to use
[00:45:48] vim though so so what happens happened in trash so you take the first argument right so let's start
[00:45:56] out by just i'm going to use commands that you already know we're going to echo the first
[00:46:00] argument which is uh one zero is the path name to the thing let's just run our program
[00:46:07] and you don't know tmux either but i'm going to do this to help it be easier
[00:46:11] okay i'm going to run the trash command dot slash trash it's not going to work but oh no
[00:46:18] it's not thing so schmox schmod plus x on trash this is a very simple script if you're a veteran
[00:46:25] please don't please don't i'm doing it simply on purpose okay they don't know all the things
[00:46:30] you want to tell them right now just just bear with me so so there they're running it says echo
[00:46:36] dollar one there's no dollar one remember all that stuff about argument expansion well yeah
[00:46:41] they all have a number. So this is where we introduce the idea of argument numbers. So you
[00:46:47] can say trash echo trash trash some. And it echoes that, right? If I say some thing here,
[00:46:55] it's like going to do something that doesn't echo thing, right? Here's something fun. What happens
[00:47:00] if I put quotes around it? You already know about quotes. We talked about them. What happens if I
[00:47:03] put quotes around it? Now it works. Why? Because it's all a single argument that you can get split
[00:47:08] by white space so you can do it with single quotes you can do a single quotes whoops
[00:47:14] all right you can actually make it a variable which i think we did already
[00:47:20] thing uh thing equals uh some thing trash thing
[00:47:29] oh i didn't export it oh i'm sorry that doesn't work unless it's a binary program
[00:47:38] I forgot about that.
[00:47:39] So for that, we have to export it.
[00:47:41] Yeah, that's more than you know.
[00:47:44] Oh, man.
[00:47:45] We got burned on that.
[00:47:48] Why did we get burned on that?
[00:47:49] Oh, boy, that's good.
[00:47:52] I'm glad we got burned on that.
[00:47:53] What happened?
[00:47:56] This expanded without double quotes.
[00:47:59] This would not work in a shell script.
[00:48:01] A shell check would yell at me.
[00:48:06] No, I'm, I'm, I'm, am I learning?
[00:48:08] Yes, I am learning.
[00:48:09] I also just froze my terminal.
[00:48:10] God damn it.
[00:48:12] I'm, I'm being lazy.
[00:48:19] So you see how I was putting just some, why is it doing that?
[00:48:22] I want you to know, understand why that's happening.
[00:48:25] It's super important to understand that.
[00:48:26] It's because it's not being quoted there in Outworks, right?
[00:48:31] What if I use single quotes here?
[00:48:36] okay so I don't know how much of this we've already covered but it's good that
[00:48:42] we're covering it now so this is how you do variables I realize it's probably a
[00:48:48] little bit I don't know out of scope to show you this right now but let's just
[00:48:56] do one variable all right so we're echoing one thing right well what if we
[00:49:01] wanted to move it. Let's make a new directory. Make a new directory. Make dir in our home
[00:49:09] directory. And we're going to make directory that's called .trash in our home directory.
[00:49:15] And then we're going to move the file, $1, and we'll put quotes around it just to be safe.
[00:49:23] And we're going to move that into $.trash. There we go. There's our trash script. The end.
[00:49:31] that's it that's it y'all all right so so now now what let's do let's try our new trip
[00:49:40] so let's like touch some
[00:49:43] and we'll do trash some well let's first prove it to this
[00:49:51] so there it is right let's trash it dot slash trash or something i have to do dot slash for
[00:49:57] reasons we'll get into later but that says right here in this directory right in front of me run
[00:50:01] this command in the local directory, and then we do ls-l, actually the same command, so we can do
[00:50:07] the arrows. It doesn't exist. Where did it go? ls-l tilde dot trash. There it is. So it moved it to
[00:50:15] our trash directory for us. That's cool, right? The only other thing you have to do to make this
[00:50:20] reusable, which you don't know yet, but it would be to make the file so that it knows what program
[00:50:29] to use we don't even need bash here bin sh this is all shell stuff and we need to put it someplace
[00:50:36] that it'll get run all the time and we don't know about this yet but that's your path um uh that's
[00:50:42] that's your path so one of these directories needs to be where it goes so i have lots of
[00:50:48] places to put this uh where it looks for different bin directories in my in my system um this is all
[00:50:57] the places that get looked at and we'll cover this later but again but uh so one of the places
[00:51:02] in dot bin so if i were to put that in a bin directory uh that i have uh i think i actually
[00:51:12] have dot local one yep uh move trash into um tilde dot local slash i think i have a local bin
[00:51:23] don't I have a local bin oh this this this might be a good example of an error if this changed the
[00:51:30] name of the file nope there it is so I have a bunch of stuff in there so I say which trash
[00:51:35] okay it's in there and I can say trash right and it doesn't it needs an argument it's just
[00:51:42] going to do nothing it's like oh trash exists I can't make a new one all right well let's let's
[00:51:47] fix that so let's change my program you don't have that command I'm just going to do that so
[00:51:53] So we're changing the program.
[00:51:56] We want to say if it doesn't exist.
[00:51:58] So you don't know test yet.
[00:51:59] I'm doing more than I should do right here.
[00:52:01] So I think I can actually do dash f.
[00:52:08] Yeah, I think I can.
[00:52:11] I think I can do--
[00:52:13] So we'll do testif-d tilde dot trash or.
[00:52:23] It means test to see if trash exists, and if it doesn't,
[00:52:28] or make it.
[00:52:29] So if this is true, then nothing else happens.
[00:52:33] If it's false, then it does this.
[00:52:37] It's an if-then statement, but it's in line.
[00:52:39] Let's try it now.
[00:52:40] Trash.
[00:52:42] Uh-oh, what did I do wrong?
[00:52:44] Trash, trustee, doesn't make this first.
[00:52:47] Oh, because there's no argument.
[00:52:49] Uh-huh, yeah.
[00:52:53] Yeah, trash, oh, let's see, touch, sum.
[00:52:59] This is very dangerous.
[00:53:00] You probably want a lot of more secret stuff.
[00:53:02] I don't know if I should even do this.
[00:53:04] All right, that worked.
[00:53:06] So the reason it got mad at me is because there's no $1, right?
[00:53:12] so we could do that we do the same thing we could say test if was it - II I can't
[00:53:26] remember I always have to look it up the length of the string is nonzero and that
[00:53:32] means that that means you have it so test - n dollar one and if that's true
[00:53:41] then do this if this is true continue that means do this all right so now we
[00:53:47] won't get an error when we just do it by itself so if we do sum it'll like nope
[00:53:52] there's no such problem so I mean maybe you can say that you scripted something
[00:53:57] and you did short-circuit logic this could all be written differently with if
[00:54:00] statements that we'll get into later when we do the test command. But I wanted to give you a little
[00:54:05] sense of how scripting kind of starting to take form. So I know that's premature, but let's go
[00:54:12] with that. So let's go back to command table and see what's next. So we did move, copy, remove, and
[00:54:20] now we're coming to file. So file is really good for hackers, but really for anybody in discovery.
[00:54:28] What it means is I want to know what kind of file that is.
[00:54:31] So file target, target D.
[00:54:36] What is that?
[00:54:36] Target D is a directory.
[00:54:38] What is file target D's, wait, file, yet another, do we have something here?
[00:54:46] What is someone.txt?
[00:54:48] You see that it's an empty text file, which means we don't know what kind of file it is.
[00:54:57] It doesn't have anything in it.
[00:54:58] Let's put something in it, shall we? Let's do echo something into, whoops, echo
[00:55:08] something, and we're going to write that in the file. Now what kind of file is it?
[00:55:13] Okay, it's an ASCII text file, right? What if, what if we lied? What if we lied
[00:55:19] and we copied a binary file? Yeah, so we already know how to find binary files,
[00:55:25] right or different files like let's take the LS command itself what type of file
[00:55:30] is that so we could do file and I don't want to type all that crap so I'm going
[00:55:35] to do which LS okay so what happened here by the way take a moment to make
[00:55:41] sure you know what happened the output of this became the argument that's
[00:55:44] called I saw what is that command substitution and so it said bin LS is a
[00:55:53] a symbolic link to this. Okay. Let's say, okay, well, let's say, um, um, I don't know. Lib cargo
[00:56:04] bin and core utils. How about, how about go? Okay. So the go binary that is in home rwxrob for local
[00:56:13] go bin is an elf binary, right? And if we wanted to edit that thing, you can actually edit with
[00:56:20] vim and we'll get into this you can edit binaries like that yes you go this is what a binary file
[00:56:25] looks like inside it's got the elf stuff at the top make sure you don't save this you kill your
[00:56:29] binary but that's a binary file so there's lots of different types of files and that's what the
[00:56:34] file command does so it'll tell you what type of file it is uh there's lots of slides and slash
[00:56:42] proc these are all running process files in a virtual file system and we can do things like
[00:56:48] this. We can say file slash proc slash dty is a directory. And inside of there, what do we have?
[00:56:57] LDisk is a directory. I'm trying to find one that is useful.
[00:57:02] IRQ, how about that? That's a directory too. These are all directories, but they're special
[00:57:10] directories. So they're going to report wrongly by the file command. But sometimes if it's a
[00:57:15] binary, if it's, oh I know, let's do this. It's like a compressed file, a targz or something like
[00:57:21] that. It'll tell you exactly what kind of file it is. So that's the file command. I really don't
[00:57:25] think we need to talk more about that. That's it. I don't want to belabor some of these points,
[00:57:31] but I do want to show you some of the outside ways to do that. It's generally better to look
[00:57:38] at what kind of file it is before you open it. Sometimes if you open a binary file, at least in
[00:57:42] the old days it will mess your terminal up because it's displaying stuff in your terminal that it
[00:57:47] can't do because it's binary data instead of text data so those days are kind of over most terminals
[00:57:53] are strong enough to not get screwed up by that but but um you know so you might want to do file
[00:57:59] first on something if you don't know what it is uh and even rather than you know trusting in suffix
[00:58:06] all right so head and tail these show us portions of a file they kind of should have been covered
[00:58:12] with pagers remember the more and less stuff that will show us the whole file and if there's
[00:58:16] fewer lines than necessary it'll show you some of it so like for example um let's do let's make
[00:58:24] another file so uh printf i'm gonna try to do stuff you already know uh printf uh something
[00:58:33] I'm going to put 10 lines, and we're going to print 10 lines here.
[00:58:40] I'm going to print 10 lines into, oops.
[00:58:47] We're going to print 10 lines into some file.
[00:58:53] How about foo?
[00:58:55] TXT.
[00:58:57] Okay, so that wrote 10 lines to foo.
[00:58:59] We can see that with WC, which you don't know yet.
[00:59:01] You're going to learn it later.
[00:59:03] So it's got ten lines in it.
[00:59:04] Oh, wait.
[00:59:06] I only wrote one of them.
[00:59:07] What did I do wrong, Robert?
[00:59:09] What did I do wrong?
[00:59:11] Oh, I forgot the S.
[00:59:14] There we go.
[00:59:26] Okay, so if you don't know what that did,
[00:59:29] make sure you go back and watch the video about printf.
[00:59:31] so that expanded the argument and it did that printf once for each one of the arguments and
[00:59:37] that gave us 10 lines um and so now we have a file and but let's say we if we want to do more
[00:59:47] of the file we have lots of stream room on our screen so but if we cut our screen in half
[00:59:52] and we do the same thing, more, what is it, foo, you see how it stops us, and it keeps
[01:00:02] running, right, that's because we're using a pager, in this case, the more pager is alias
[01:00:06] to less, same exact thing, and that helps you solve one, we covered that already, but
[01:00:11] that's what a pager is, but let's say you wanted to just look at exactly the first line
[01:00:17] the file which is the most common thing head dash one something uh foo that gives you the first line
[01:00:24] let's say we want to look at exactly the last line tail that gives you line number 10.
[01:00:32] let's say we wanted the first two lines you see this all the time in your agentic output all the
[01:00:38] time so we wanted those two lines right and then let's say we want oh that's the last two lines
[01:00:43] sorry. You can also, this is some weird stuff here, but you can actually do head plus one.
[01:00:52] Oh, is that not it? What is it? There's a way to use head so that it will skip past.
[01:00:59] Is it tail? One of them will actually skip past the first two lines and then print the rest.
[01:01:08] And I can't remember which one it is.
[01:01:09] That's it.
[01:01:10] It's tail.
[01:01:10] Okay, so tail plus two will say start on the second line and go down.
[01:01:15] So you have head and tail and the last thing you need to do.
[01:01:21] That's it.
[01:01:21] That's all there is to know about these commands.
[01:01:23] You can do other fancy things with it, but that's nine times out of ten.
[01:01:26] That's all you're going to do.
[01:01:26] There is one other major thing that you're going to do with tail.
[01:01:31] And that is tail-f.
[01:01:34] That means follow the file.
[01:01:38] that keeps the file open and keeps writing to it so why do you care so like if i'm up here and
[01:01:44] i have another file let's do my for loop where's my for loop let's do um that's my while true loop
[01:01:53] where's my wallet okay so while true i'm making do echo something
[01:02:02] some let's see echo some i'm going to add on some lines i'm going to make this uh
[01:02:11] sleep for a second don't if you don't forget to sleep you'll you'll you'll know it
[01:02:16] oh it's picking up from 39 where it left off okay so we're going to write that to uh the foo file
[01:02:26] wait is that right food.txt all right so it's right into the file and it's not it's not teeing
[01:02:32] it so we can't see it we already covered that but i guarantee you this file is being written to but
[01:02:36] we can't see it if i do tell that if i do tell foo i just see the last default which is like i think
[01:02:42] well we know what is it however many that is but let's say i just want the last line right now i
[01:02:48] want it again and again and again but this is getting really tiresome this is getting really
[01:02:54] tiresome so you do this dash f and it just sits there and it shows you what's being written to the
[01:03:00] file you'll use this command all the time almost daily uh when you're checking logs or you're
[01:03:07] watching what's going on and you want to like keep track of a thing you're going to be using
[01:03:11] that command all the time so make sure you memorize tell dash f um all right so now let's
[01:03:19] let's actually dabble in a one little bit of uh i don't know if i want to show you this yet i'm
[01:03:27] going to wait and show you later just spoiler alert there is a way to say i want to look
[01:03:33] at lines 15 to 20 and then lines 25 to 30
[01:03:39] but it's not ted head and it's not tail and if you're a veteran put down in the comments what
[01:03:47] command would you use? And I got to tell you, if you want to understand what your agent is doing
[01:03:52] and you want to get good, look at how your agent goes to specific lines inside of files and
[01:03:59] extracts them. It's absolutely amazing. And it's based on, you know, centuries at this point,
[01:04:05] it seems like, of Unix code that's been written out there that they were trained on.
[01:04:09] And I'm not going to even mention the commands that are used for that, but for text and editing,
[01:04:15] processing and reading. Those are some really fun topics. We definitely need to talk about how to
[01:04:21] edit text first. We've just opened up the file thing, but I guarantee you we're going to cover
[01:04:27] a lot of that because it's really fun. And it's a really, really, really core part of understanding
[01:04:34] how your agent works um you're okay so okay guys we are going to um we're in the middle of the
[01:04:45] video thank you for the comments everybody um and uh but we're closing closing the end of the video
[01:04:51] i'll be able to talk to you guys about other stuff so um so we've got head and tail you already saw
[01:04:57] let me use WC. WC just counts this in the file. That's it. Um, so, and you'll notice WC change
[01:05:04] here. Um, you see how it's 157, now it's 158. Okay. So that's because we still have that program
[01:05:12] running up here. This one-liner program is running up here, outputting that data to the file.
[01:05:17] But if we, now it's stopped and we see that it's stopped at 166. Okay. So the WC command just
[01:05:24] counts it's just it stands for word count it just puts the counts the lines that's it that's all it
[01:05:29] does now what if we were to mess up the lines right like what if we were to say um you know
[01:05:40] we were to have a whole bunch of stuff in the file that was like like different order of stuff
[01:05:48] so let's actually have let's do that food txt some say I'm gonna put random
[01:05:56] stuff here so all right so we have numbers we have add signs we have all
[01:06:07] this stuff right let's say we wanted to organize that so that we could see the
[01:06:10] whole thing in order so everything that begins with some is down here below
[01:06:16] because why? We have lots of files in here. Okay. So you see how I put the numbers first and then
[01:06:21] I put the symbols and then I put the other numbers. That's because it's doing a lexicographical
[01:06:26] order, which is the order of ASCII. And so number, no, it's not true. It's not the order of ASCII.
[01:06:34] I'm sorry. I misspoke on that. It's lexicographical order, which means that
[01:06:40] sometimes I think underscore appears first. Let's try one.
[01:06:46] let's try one, let's do an underscore, let's do underscore, let's do dot, alright, let's
[01:06:58] sort that whole thing, and just look at the top of it, with head, alright, so here's how
[01:07:05] they all get ordered, and am I using all of them for projects, yes, tons, a lot, for everything
[01:07:12] all the time. And dot sum 243 underscore underscore sum. So you can see all sort does is it puts
[01:07:21] things in order. Okay. Now we do have a bunch of lines in this file that have the same
[01:07:27] number. Okay. Let's do that. So now when they sort, get rid of that for a second. So now when
[01:07:37] they sort what's going to happen all right so we have some of these things there's a lot of lines
[01:07:43] in here but some of these lines are the same 69 we have lots of them right wouldn't it be great if
[01:07:47] we could make crunch it down so it's just the unique lines well that's where unique comes in
[01:07:53] in fact these commands are almost always taught in the same in the same combination so we sort them
[01:08:01] so that they're together and then we call them unique and here we can actually count them you
[01:08:06] can see the difference, right? If we sort them like that, there's 172. But if we sort them in and make
[01:08:11] them unique and then make a WC, you can see there's several less lines, right? Well, what if we want
[01:08:17] to actually see the count of how many there are? Very common thing. So then we go to dash C, and we
[01:08:23] see the count of all the lines, right? And now we can pipe that to more, and we can see exactly how
[01:08:30] many there are of everything in the line. Now, the problem here, though, is, oops, I forgot my count.
[01:08:36] All right, so the problem here is, you notice it's not showing us which one has the most
[01:08:43] in them.
[01:08:43] So then we have to sort it again, right?
[01:08:47] So you can sort it again.
[01:08:49] Out here, you can do another sort, and then you can do more, and you can see that the
[01:08:53] numbers come up, right?
[01:08:55] So you see where all the numbers come up, right?
[01:08:59] And you can look at all the details about this.
[01:09:04] You can actually do most of it together.
[01:09:06] Sort does actually have, I think, a unique sub command, but I never use it.
[01:09:13] Numeric sort is important.
[01:09:17] You have month sort.
[01:09:18] There's lots of different variations on the sort command.
[01:09:21] So you'll need to deep dive into that when you need one of those variations
[01:09:25] instead of just trusting me on that.
[01:09:27] But sort and unique go good together.
[01:09:29] And then WC gives us the counting.
[01:09:32] One of the most common uses of Sorted and Unique and all that kind of thing is one like establishing a really common way to do this was use the DU command to find out how much disk usage you have.
[01:09:41] And then you need to sort out which of those numbers is higher than the other ones.
[01:09:47] And so you can identify who's wasting the most memory on the system.
[01:09:50] I'm sorry, storage on the system.
[01:09:53] And so that's actually a really common, popular use of all that stuff combined, as opposed
[01:09:58] to some of the contrived examples in Bandit and Wargames and all that, where they have
[01:10:03] you do the same sort of thing.
[01:10:04] You will use that stuff a lot.
[01:10:07] But when it comes to soaring and unikening, and I mean, there's other things that you
[01:10:12] kind of want to do with that.
[01:10:13] What if we want to add everything in all of these individual lines and have it be separate
[01:10:20] totals and stuff in sort of a functional filtered way, we're going to get there, but not with those
[01:10:26] commands. These commands are very basic. The most advanced command in this list that we're going to
[01:10:31] talk about at the end of the day is search with grep. And what grep is, anybody know the origin
[01:10:38] of the word grep? If anybody wants to go, Ken Thompson talks about it. If you could search for
[01:10:45] the origin of the word grep it actually comes from unix and it's it's g-r-e-p and these are
[01:10:57] commands that are executed from the ed editor which was the first editor ever made the first
[01:11:02] first terminal editor on the planet and we're not going to learn ed but we will learn sed
[01:11:10] so said stands for stream ed
[01:11:14] so when you learn said you are learning ed
[01:11:19] you're just learning it you're learning it in a way that will operate on a stream of text
[01:11:24] that's what the s in said stands for
[01:11:27] and you can go ahead with that
[01:11:31] yeah grep global regular expression print
[01:11:35] yeah so so it's actually not using a we have to get into the conversation about patterns
[01:11:45] um we've already talked a little bit about all the different types of patterns that there are
[01:11:50] so argument globbing patterns are not regular expressions um and grep will also search for a
[01:11:58] keyword. And so yeah, vim is x and x is ed, is a superseded ed. Okay, so grep is technically the
[01:12:10] most common thing a lot of people would do with ed when they wanted to just grab stuff out of the
[01:12:15] output. So we've made this big old file foo.txt, right? So let's just grep all of the words sum
[01:12:24] out of the file very common thing okay so every single time how many of them are there let's count
[01:12:30] them 172 instances of the word of some let's actually grip out all of the lines that don't
[01:12:37] have the word some in them oh they all have the word some in them let's mess out with our stuff
[01:12:43] so that some of them don't have the word some we'll say let's make some of them misspelled how
[01:12:48] let that all right let's do that now we have four lines let's look at what they
[01:12:54] are okay so those are our lines so by default the best way to think of grep as
[01:13:00] a beginner is just it looks for the keyword in the file anywhere now the
[01:13:05] really important thing is you got to remember here is that you've got to
[01:13:10] almost always add dash i so what that does is that makes it so because like if you don't have that
[01:13:19] let me let me you i forget dash i all of the time all the time by the way how many of you know
[01:13:26] to how to fold case in vim i have to keep throwing my veterans some bones here
[01:13:32] how do you fold case in vim what's the command stroke
[01:13:35] all right so that was an advanced thing so okay so sum all right now uh let's see let's grab i
[01:13:49] for sum and let's count those 168 let's count that without dash i 163 uh-oh what happened
[01:14:04] we didn't get it
[01:14:07] yeah
[01:14:10] grep is probably one of the most dedicated commands
[01:14:13] I agree, it's like you use it all the time
[01:14:15] you're always trying to find things like
[01:14:16] grep rob out of etc passwd
[01:14:19] oh no
[01:14:20] I'm going to show you my password
[01:14:22] I'm not really
[01:14:24] so I wanted to find
[01:14:26] that, I want to find a number in there
[01:14:28] I want to find everybody that uses
[01:14:31] bash in there
[01:14:32] okay
[01:14:33] so that's the basic use of grep and um the next thing would be you know and grep-v is the opposite
[01:14:46] so everybody that's not using bash these are all the lines that don't use bash now i can tell you
[01:14:51] this this actually goes really well when you add it with a pipeline so you have a pipeline you want
[01:14:57] to just pick out some of the lines you want to filter out the lines that match that's what grep
[01:15:02] is for, and it's used everywhere for that. Now, I have to introduce you to the concept
[01:15:10] of expressions now, and we will end with that. Suffice it to say, I am not going to go into
[01:15:20] everything about regular expressions today. I'm going to help you with the basics.
[01:15:28] Okay, so what if we wanted to search for two different things in this file, right?
[01:15:38] So then it becomes a question, well, I want to find Susie and Sally in whatever, right?
[01:15:45] So let's use Etsy Pastor for this.
[01:15:49] So this is the file that has all the users on the system.
[01:15:53] Let's look for every single thing in this file that ends with a D as the username.
[01:15:58] All right.
[01:15:59] So let's see.
[01:16:00] I want to, if it has D colon, how many of them are there?
[01:16:06] There's another one, right?
[01:16:07] That means it's a daemon or something special.
[01:16:09] I want to find them all.
[01:16:10] So I'm going to grep.
[01:16:12] I can't just grep for D out of its password.
[01:16:14] We get everything, right?
[01:16:15] I can grep for D colon.
[01:16:16] That's a pretty damn good one, right?
[01:16:20] But we still have other things that are not right.
[01:16:23] like this here is wrong right it's not a it's not strict enough it's matching over here
[01:16:29] so we need to get we need to say well it needs to be the first word okay so let's say i uh i want
[01:16:38] it to be the first word so then we need to have something like this that means lock it down to
[01:16:44] the beginning and have it be any number of characters um and this is not going to work
[01:16:51] because I'm making a point here.
[01:16:53] This is Perl.
[01:16:55] So that still is not completely correct
[01:17:00] because it's not this.
[01:17:03] I might actually be missing this up
[01:17:06] because I...
[01:17:09] Let me look at something.
[01:17:11] Nope, that's it.
[01:17:12] I think I have to use eGrip.
[01:17:15] I hope that this makes the point
[01:17:20] I'm trying to make here.
[01:17:22] It's being greedy.
[01:17:23] It's going all the way for all the whole thing.
[01:17:24] Yeah.
[01:17:26] I was afraid of this.
[01:17:27] This is one of the reasons I like Pearl better.
[01:17:30] Yeah, because it's actually not being greedy.
[01:17:33] I can't make it un-greedy.
[01:17:35] It's going for the second one every time.
[01:17:36] Well, I mean, there's a lot of other things you could do here.
[01:17:41] We could actually split the lineup.
[01:17:42] But I'm actually kind of hell-bent on this one.
[01:17:50] We only want to find the first colon.
[01:17:52] Actually, no, it's always an X after that.
[01:17:54] Okay, so let's cheat.
[01:17:56] It's always going to be the one that has an X after it.
[01:17:59] All right, so this is actually going to get it.
[01:18:01] That's going to get it.
[01:18:02] There's actually a website called Regex Golf,
[01:18:06] and you can actually get good with writing different forms of regular expressions.
[01:18:11] It doesn't need to be quotes.
[01:18:13] No, it's a Regex.
[01:18:14] I don't think it does.
[01:18:15] So that gets us what we want,
[01:18:18] But I want to go for it without the x.
[01:18:20] I wanted to find the first one.
[01:18:23] And that's supposed to anchor it to the beginning of the file.
[01:18:28] And this here is supposed to be anything.
[01:18:31] The problem is that it does match anything.
[01:18:33] And that includes another d.
[01:18:35] And extended regular expressions and basic regular expressions
[01:18:39] are greedy-- or you can't make them non-greedy by default.
[01:18:42] So they're automatically greedy, which
[01:18:44] means they'll match the farthest one.
[01:18:46] This is actually one of the reasons I
[01:18:47] like Perl so much, because to get around that, you would just put a question mark after that,
[01:18:53] and it would make it non-greedy. But instead, it's trying to match a thing there. Okay,
[01:18:58] are we getting there? I don't know. We're going to find it. So, the biggest problem between basic
[01:19:06] expressions and extended is one of them has backslashes, and the other one doesn't.
[01:19:11] And it is very annoying because, you know, Grep by default uses it, I'm pretty sure.
[01:19:18] So I'm struggling here on this, but I'm doing it on purpose because I have been using Perl my
[01:19:27] whole life and I know Perl regular expressions are a lot easier than this. But I want to learn
[01:19:31] Grep set and awk because they are the way my agent talks to me and they are more common.
[01:19:38] So that means that I have to bite off and accept the inferiority of basic and extended
[01:19:44] regular expressions and the confusion that entails, and that's what I'm having a problem
[01:19:48] with right now.
[01:19:49] So I'm deliberately going to try to go through this.
[01:19:51] There's a whole bunch of ways that this is not working, but what we wanted to do is we
[01:19:56] don't want to just match a D with a colon.
[01:19:58] We wanted to match some number of letters up to that.
[01:20:02] Now, I could do something like, I think this, two, three.
[01:20:08] If I wanted to match four, five, let's do that.
[01:20:12] I don't think it's, I think it has to be e-group.
[01:20:23] Why isn't that working?
[01:20:25] One, two, three, four, five, six.
[01:20:29] I'm trying to incrementally build it up.
[01:20:31] Four, five, six.
[01:20:33] Those are supposed to be any character.
[01:20:38] in pearl they are and i i i don't know and i don't know if they're not extended or something
[01:20:43] okay okay this is still matching though because that has six characters in it
[01:20:57] and this has six characters in it so both of them technically are matching
[01:21:01] now if i put it at the beginning of the this is supposed to mean the beginning of the
[01:21:05] the beginning of the value okay that got it that got it okay so that said okay so lock it down to
[01:21:14] the beginning only return if i take one out it should get the next one there we go um so let's
[01:21:20] do this so i want to say any character but this means that means an unlimited number of characters
[01:21:29] if i want to say uh i think i have to i think i have to i don't i don't actually i don't think
[01:21:36] this is going to work four or five
[01:21:41] i think this is where extended regular expressions come in okay that worked
[01:21:47] seven okay that got both of them
[01:21:57] Yeah, so, yeah, that found him.
[01:22:07] So this is a basic regular expression.
[01:22:12] Let me see if I can do it this way.
[01:22:13] Nope, it has to have E on there.
[01:22:17] So grep and egrep, these all go together.
[01:22:25] And they have different patterns in them.
[01:22:29] Debian also includes variants, variant programs,
[01:22:35] egrep, fgrep, and rgrep,
[01:22:37] which are the same as grep-e, grep-f.
[01:22:41] F is, I think, a keyword, and grep-r.
[01:22:45] These variants are deprecated upstream,
[01:22:49] but Debian includes macro compatibility.
[01:22:51] Okay, so it's grep and egrep.
[01:22:55] If you want an expression, then you have to do that.
[01:22:58] Now, this is using, I wonder if RGREP is, nope.
[01:23:05] This is file directory.
[01:23:11] I have no idea what, EGREP is the one you would use.
[01:23:18] egrep and um wait what oh
[01:23:29] one of them doesn't require the escapes of the special characters
[01:23:37] all right so um another thing we could do is this we could say
[01:23:47] Again, this is just giving you a sample of how regular expressions are.
[01:23:52] There's no way we can cover them.
[01:23:53] But let's say I wanted it to be any letter between A and Z.
[01:23:58] But it needs to be more than one.
[01:24:02] So we do that.
[01:24:05] So there you go.
[01:24:08] That says any letter between A and Z followed by a D.
[01:24:13] If you wanted to find numbers, you can do numbers.
[01:24:17] there are actually uh extended sets so like this you can say uh alpha and that'll say any
[01:24:26] alpha numeric character that includes underscore uh a lot of people don't know that that's any any
[01:24:32] letter uh upper or lower uh any number and any underscore and um so yeah uh you see you see these
[01:24:43] kind of expressions all the time generally speaking though it's usually safer to do this if you want
[01:24:47] that a to z zero through nine and that would give you the same exact set thanks to mac um i understand
[01:25:00] that when we talk about regular expressions that you feel it feels really overwhelming
[01:25:04] i already mentioned regex golf you can go look at that and practice that we're going to be using
[01:25:09] regular expressions constantly throughout this field guide and you need to really really understand
[01:25:16] them because they are really commonly used in agentic output so if you want to see the output
[01:25:24] and how it's manipulating all the stuff uh it's super important that you understand how to parse
[01:25:30] things um if you do it wrongly you can end up making insecure code so spend some time learning
[01:25:36] them this is not the time to teach you regular expressions uh you're going to need to go about
[01:25:42] learning that as you saw i already had to go through and remind myself how to do it i am
[01:25:46] actually if i sound annoyed it's because i'm really really annoyed by the fact that because
[01:25:52] of ai i have to go back and learn uh grep set and auk expressions when i was using pearl for all
[01:25:59] these years uh people a lot of times i will throw shade at pearl but pearl was primarily developed
[01:26:05] to replace all of the different expressions
[01:26:08] and everything and create one standard,
[01:26:09] which has become the standard for regular expressions
[01:26:11] without a doubt.
[01:26:12] Perl-compatible regular expressions,
[01:26:14] lib-PCRE is embedded in every modern programming language,
[01:26:18] Python, Ruby, Rust, Go, everyone, JavaScript,
[01:26:24] they all use Perl-compatible regular expressions.
[01:26:28] Your agent doesn't.
[01:26:30] Your agent uses regular expressions
[01:26:35] that work on the shell command line which means it uses basic regular expressions and extended
[01:26:43] regular expressions and the fundamental difference between those two you can ask an agent to describe
[01:26:47] it to you but the fundamental difference is needing to escape the special characters like
[01:26:52] i just did and that always always always trips me up and you're going to see me tripping a lot on
[01:26:59] this as I go through the series because I am trying to retrain myself to use the inferior
[01:27:05] expression syntax because that's what agents have decided to use. So it doesn't really matter that
[01:27:13] Perl is better. I could try to tell every single one of my agents to use Perl, but I've since
[01:27:18] decided to move away from Perl and learn sed, og, grep, and all of the variations on the different
[01:27:24] regular expressions that are there. This is probably a good point to end the field guide
[01:27:28] for today. So I will add eGREP to GREP, but it kind of is implied as was said in the man page
[01:27:36] there. GREP dash capital E is the same as eGREP. Just learn that GREP is a filter for regular
[01:27:45] expressions. That means take all those regular expressions out of the global input of the filter
[01:27:51] g for global re for regular expression expression and p and print it out so those are the exact
[01:27:57] commands you would execute in ed if you were using it to filter um this has been a long video i
[01:28:05] understand that hopefully it's been valuable to you and again all that like and subscribe stuff
[01:28:09] make sure you do that um please make sure you give me uh stars uh on github and if you want
[01:28:15] to sponsor me in any way sponsor me on github is the best way to do it um i will be completing the
[01:28:21] Linux command field guide interactively, uh, over probably several hours of total content.
[01:28:27] Um, and unfortunately that's just the way it is, but by the end of it, you'll have something that
[01:28:32] you can query and potentially build into a progressive web app that you can run on your
[01:28:36] phone. If you want to look up those little individual files and you don't remember where
[01:28:40] they were. Um, I am toying with the idea about making a flip chart. Uh, I'm sorry. Uh, uh,
[01:28:46] what i want to say a sort of interactive trainer and helping you make your own so that you make it
[01:28:54] you can say that you made it as opposed to depending on mine but that's actually a kind
[01:28:58] of a fun little project take your little you know the stuff that you're putting together in your
[01:29:02] linux command field guide for yourself and turn that into an app that runs on your phone with
[01:29:08] nothing more than a web browser that can you can load up and it will train you and memorize help
[01:29:14] you memorize the different commands and ask you the questions about them and and potentially use
[01:29:18] you know use agentic development to help you train yourself and and how to learn these specific
[01:29:24] commands um these commands are not intuitive when you first start out and i have to keep reminding
[01:29:30] myself that i've been doing it every day for 30 years so you know when you're first starting out
[01:29:35] there's like an overwhelming number of commands like what's that command to rename so don't don't
[01:29:39] be overwhelmed there's just no way to not be overwhelmed by unix and linux but think of it
[01:29:44] in a positive way. There's always something more to learn. There's always something more to learn
[01:29:50] in this world. And, and particularly if you're going to get into Linux and, and Unix. So on that
[01:29:56] note, I'm going to go ahead and end this, this video and publish it. So stay tuned for the next
[01:30:01] one. I am also working on several other videos, including how to use OpenCode, you know, and
[01:30:09] agentic terminal velocity. I've been promising that for a while. In fact, I started doing the
[01:30:14] first video of that and realized I needed to finish a few of these videos for the field guide first
[01:30:20] so that we can refer to them. That includes two more weeks of these videos, one about how to edit
[01:30:27] files, which is coming next, and then how to save all that stuff on GitHub. So those are the next
[01:30:35] two videos that will be coming in the Linux Command Field Guide series and that will unlock
[01:30:41] the terminal agentic velocity because I'll be able to refer to those videos about how to set
[01:30:49] up GitHub instead of like doing it again in there. It's very hard to know what order to learn things
[01:30:55] and I hope you'll stay with me to help me if you have any suggestions as to the order. I am
[01:31:00] preparing a diagram, uh, similar to the one I already showed you specifically for people who
[01:31:06] have done nothing before and just want to know the first thing to do and then what video to watch
[01:31:11] next. Stay tuned for that. I will be working on that. That's what I'm working on on my New Year's
[01:31:16] Day. Talk to you later.
