# 🚀 Learning to Hack from Zero: OverTheWire Bandit 19-21, setuid, screen vs tmux and Unix job control

Rob works through OverTheWire Bandit levels 19 to 21, explaining how setuid binaries run with the file owner's permissions and using a netcat listener to get the next password from a setuid connect program. Along the way Rob covers daemons, Unix history, process trees and PIDs, GNU screen versus tmux, and job control with signals, kill, strace, background and foreground jobs, and Ctrl-S terminal flow control.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Intro and Bandit notes setup
6:05 Level 19: what setuid means
15:00 Using the setuid binary and ls -l
18:00 Running as bandit20 and extra credit
24:00 Level 20 task and daemons history
30:00 Unix versus Linux and containers
36:00 Figuring out the suconnect task
49:00 Why learn screen and tmux
51:00 Processes, PS tree and parent IDs
1:06:00 Screen versus tmux and job control
1:14:00 GNU screen basics and key bindings
1:37:00 Screen history and tmux caveats
1:51:00 Job control and the kill command
2:00:00 Signals, Ctrl-C and strace
2:15:00 SIGHUP, fg, bg and background jobs
2:30:00 Ctrl-S flow control and terminal history
2:45:00 Redirecting output and tail -f
2:51:00 Netcat listener experiments
3:00:00 Solving level 20 with two panes
3:05:00 Wrap-up of jobs and terminals

`#overthewire #bandit #linux #tmux #setuid #terminal #cybersecurity #unix #hacking`

## Category

Science & Technology

## Transcription

[00:00:00] okay so here we are on another day of zero to hacker including everything on the terminal and
[00:00:07] everything necessary we're working on over the wire uh i think we'll finish the upper layer
[00:00:12] upper levels today i don't know for those of you who haven't seen the video series before just
[00:00:17] finding this video first just know that these videos are very messy uh they are full of failures
[00:00:23] and stuff, and they are live, so if you want to join me on twitch.tv slash rvxrob, please
[00:00:31] come over there.
[00:00:31] We'd love to hear from you.
[00:00:33] The goal being education, not necessarily hacking, and doing it in a way that's pretty
[00:00:40] fun.
[00:00:40] Today, I decided before I do anything to get going, to just show you what a terminal looks
[00:00:47] like straight up.
[00:00:49] I want to do this to entice you to stick with me because we are eventually going to, after we do the overwire of this stuff, all of the tools that I'm using to do it, including the shell scripting, TMUX, Vim and NeoVim, and, you know, command line searching and any AI integration, including OpenCode and Cloud, all of those things will eventually be done.
[00:01:14] but I mostly just want you to see me using them first
[00:01:17] so that you might be inspired to want to try to use them eventually
[00:01:21] or stick around so you can learn how to use them.
[00:01:22] There's plenty of places you can learn all this stuff online.
[00:01:25] I'm not unique at all.
[00:01:26] I just wanted to do it my way, and I'm having fun.
[00:01:31] Yeah, cue that song.
[00:01:32] So anyway, so this is me, Art of X Rob,
[00:01:37] logged into my local WSL2 Ubuntu Linux operating system running under Windows on a machine with a
[00:01:48] Radeon card on it that I use for all kinds of stuff, including GPU accelerated transcription
[00:01:53] of videos and Dota 2. There's no evidence. Actually, no, I put one clip, one short up on
[00:02:02] YouTube of me playing Dota 2, but I do really enjoy that game. I have enjoyed that game since
[00:02:07] 2012, and I've been really enjoying returning to it. So if you want to stop by with me and another
[00:02:12] couple dozen people just watching Dota 2 and having fun smurfing, we'd love to have you for
[00:02:17] that. All right, so where are we? I don't even remember where we are. I don't remember what
[00:02:23] level we're on, anything about it. So the first thing I'm going to do is go look into my repos
[00:02:29] and see what's there and cdd in case you're wondering is a script it's actually a function
[00:02:39] that cds into something that's been cached and we'll actually understand all of that later
[00:02:46] and learn how to write it but for right now we're just going to go ahead and do this
[00:02:50] um all right so we're going to cd we've got so as you can see i'm in my github rbx rob
[00:02:58] location where all of my repos GitHub repos are and we have the bandit notes we definitely need
[00:03:05] to go into there so bandit notes and let's go ahead and open this up this has my passwords in
[00:03:16] it so these passwords are the ones that you would type in to go to the different levels
[00:03:23] and this repo is private
[00:03:24] they do ask you to not share
[00:03:28] how to do these walkthroughs live
[00:03:30] but
[00:03:31] I'm not doing
[00:03:35] you don't have to watch it
[00:03:37] you know you're not
[00:03:40] so we're on level 19 it looks like
[00:03:42] we're working on level 19 to get to level 20
[00:03:45] so we'll keep this open
[00:03:46] in a tmux window
[00:03:47] oh I didn't start tmux
[00:03:48] that's a bad thing
[00:03:50] All right, so I'm going to go ahead and exit this.
[00:03:54] I'm going to start up was term w z term.
[00:03:58] There we go.
[00:04:01] And so I'm going to start tmux at the root level
[00:04:04] of my home directory.
[00:04:05] And now I'm going to see into bandit notes.
[00:04:10] And from here, I can open up this file
[00:04:13] that I'll be editing on.
[00:04:13] Let's make a new terminal that was leader C in tmux.
[00:04:19] Hey, thanks for the follow, Joe.
[00:04:20] And here we got, what are we learning today?
[00:04:24] We're going to hack on over the wire.
[00:04:27] And I just summarized everything we're working on today.
[00:04:30] So hopefully that, well, you can catch up with that.
[00:04:35] If anybody who's new as well just comes in,
[00:04:37] you can always go back and look at the other two videos from before.
[00:04:40] So we are in the home root directory again.
[00:04:46] Okay, so we have a thing that's open that tells us what level we're on.
[00:04:50] Now we need to open up a shell.
[00:04:52] We need to open up some way to read about that level.
[00:04:56] So we've already got the password for 19, so that means we need to learn about 20.
[00:05:00] So I have in my history, I probably have a links command that goes to the one that we want.
[00:05:07] We'll just do this.
[00:05:11] Okay, we'll go to the Overwire Wargames, OverTheWire.org.
[00:05:16] We're going to go to the bandit levels and from here we'll go to level 1 and then alter
[00:05:24] it with the proper URL.
[00:05:28] So I tapped U to edit the URL and links, L-Y-N-X.
[00:05:33] There's videos from me telling you how to do this.
[00:05:36] We know we want to go to bandit level 20 because we already have the password for 19.
[00:05:41] So we're going to go to 20, and that shows us the same thing you would see from a web
[00:05:48] browser.
[00:05:49] In fact, if you wanted to open your graphic web browser in L-I-L-Y-N-X, links, you just
[00:05:53] hit comma, and it opens the same page up in your local web browser.
[00:05:58] So we're going to talk about links and why you would want to have a text-based web browser
[00:06:01] ever.
[00:06:02] But here's all the levels.
[00:06:05] You can see we need to go all the way up to 34, and we are on 19 to 20.
[00:06:09] All right, so I'm going to close this down and just use the written version.
[00:06:13] To get access to the next level, you should use the setuid binary in the home directory.
[00:06:17] Execute it without arguments to find out how it is used.
[00:06:21] The password for this level can be found in the usual place, etsy-banded password,
[00:06:25] after you have used the setuid binary.
[00:06:27] I am going to describe to you what setuid binary is,
[00:06:32] but we're actually going to open up the setuid description on Wikipedia
[00:06:35] and read that together because that's what you would do.
[00:06:38] So read the manual.
[00:06:39] With respect that this request is automated,
[00:06:43] if so, contact our robot policy.
[00:06:45] So like many websites that are fully text-based,
[00:06:49] they are now being blocked for not having JavaScript,
[00:06:51] which I think is a cardinal sin against the Internet.
[00:06:54] Why on earth does your site compose
[00:06:58] of entirely text-based documentation require JavaScript?
[00:07:02] Well, it does.
[00:07:07] Lucky for us, if we push comma, we can open the same page up in a web-based browser, which has this.
[00:07:13] And I don't have to tell you how much that chaps me that I can't browse Wikipedia unless I have JavaScript.
[00:07:23] Okay, so we're going to read this.
[00:07:31] The Unix and Unix like systems, Unix and Linux and Linux access right set UID and set GID short for set user identity and set group identity allow users to run an executable script or compiled program.
[00:07:44] We talked about that before with the file system permissions of the executables owner and group perspective of to the change of behavior and directories.
[00:07:51] They are often used to allow users on the computer to run a program with temporary elevated privileges.
[00:07:57] This is the key to take note of right here.
[00:08:01] As a hacker, those words should make you slightly get excited a little bit.
[00:08:08] Elevated privileges is pretty much the goal of hacking, right?
[00:08:13] And to perform a specific task, while the assumed user ID or group privileges provided are not always elevated, at a minimum they are specified.
[00:08:23] Okay, so what this says is that when you run a program, any program, scripts, compiled,
[00:08:33] whatever, if it has the setUID bit on it or setUID bit, the permissions of the running
[00:08:41] program or the ownership of the running program is the same as the program, not the user running
[00:08:51] the program. Let that sink in. When setUID is set, the program runs as the owner of the script
[00:09:04] or program, not the user running the program. So the reason for that is so that you can run
[00:09:13] things as other people as yourself. And one of the common ways to do this is a lot of times they
[00:09:23] will be, it's very, very, very dangerous, but in the old days, things like mail daemons would run
[00:09:30] as root with setuid. That meant they ran with root permissions and anybody could start them up,
[00:09:36] any admin could start them up, but then it would depend entirely on the code inside of the program
[00:09:42] to change its permissions, uh, as allowed. And if, and so a set UID root program, which I'm sure
[00:09:51] they'll get to later is crazy, crazy insecure, because if there's any problem with that program
[00:10:00] at all, you can run as root, which means you can change into any user at all. And, um, things like
[00:10:08] the the send mail daemon back in the day had to do that they had to be able to change into the user
[00:10:14] so that they could then add mail to the user's uh mail spool and all kinds of stuff like that
[00:10:20] most of you today are not ever going to encounter that and but this is very much used in the wild
[00:10:27] still uh to escalate permissions um at my place of work there is uh one application that runs from
[00:10:35] the web that needs to have more than their restricted web permissions to do some things
[00:10:41] and so it runs as setuid and it elevates that permission and calls only a certain script or two
[00:10:48] so the the reason it's extremely important that you understand setuid that you stand setuid
[00:10:56] both so that you can know how to create them safely but also so that you know how to exploit
[00:11:05] them. The last thing I'll say as a detail about setuid is that it must be on a compiled binary
[00:11:15] program. And it says it right here, the setuid and setgid have different effects depending on
[00:11:24] whether they're applied to a file directory or binary. The setuid and setgid flags have
[00:11:30] an effect only on binary executable files and not scripts. And this is a reference that will
[00:11:39] describe probably the problem with, there was a massive bug discovered that allowed scripts to
[00:11:46] change their permission. So they were disallowed from having set UID set sometime back in the 80s,
[00:11:53] I think. And they can no longer do that. So you cannot run a program set UID unless it's a
[00:12:01] compiled binary. We spoke about the difference between compiled and interpreted programs last
[00:12:07] week. I'm not going to go into that at all today. Just know that you have to compile it.
[00:12:13] You may ask the question, well, how do I run my script with elevated permissions then?
[00:12:19] you create a set uid wrapper and what that is is a binary program written in c go rust anything
[00:12:27] that compiles and you put it on that and then that knows to run the one and only path through the
[00:12:34] file and then it doesn't bother checking that file to see what's in it it just trusts that
[00:12:39] you're indicating the right file and it will run that file and pearl at least has as tools that
[00:12:45] will create you a safe setuid binary that you can compile that will call the file in the same exact
[00:12:53] directory with the same name, but that's a shell script. Okay, so that's kind of the overview of
[00:13:01] setuid. And we can go back out of here. All right, so again, we need to log into 19 in order to do
[00:13:15] this so let's open up a new shell and we're gonna find my SSH commands from
[00:13:22] previous commands which is still in my history so I'm gonna go to bandit here I
[00:13:28] need to get the password and I'm gonna go get the password wait what oh I must
[00:13:38] have I must have incremented that on accident by in mark that and vim if
[00:13:43] There's a command that will actually increment the number you're on.
[00:13:45] I think I did that on accident.
[00:13:46] So we're connecting just as before, except for this time we're going to connect to 19.
[00:13:53] And we don't need any of this stuff, but we're going to leave it on there.
[00:14:00] We're going to leave the identity file stuff on there because of reasons.
[00:14:05] And then we're going to type the password in, paste it in.
[00:14:11] All right, so now we're at 19, and let's read the instructions again.
[00:14:19] I can't really tell if that's instructions, so I'm going to change the title.
[00:14:24] I'm just going to put Bandit up here.
[00:14:29] How about this?
[00:14:33] How about Bandit Docs?
[00:14:37] Okay, so how about this site?
[00:14:43] That's better.
[00:14:45] Okay, so here's our remote shell.
[00:14:48] And let's read it again.
[00:14:52] So to get access, you should use this AOD binary in the home directory.
[00:14:57] So that means in the directory is something.
[00:15:00] How do you list files?
[00:15:01] Remember?
[00:15:02] LS.
[00:15:03] There it is.
[00:15:06] Whoa, that's a weird-looking file.
[00:15:07] Ls-l gives us the full directory listing.
[00:15:10] We can see the file here is rws instead of x.
[00:15:14] That's because it's going to execute with setUID permissions.
[00:15:18] It only has an x for the group.
[00:15:22] Therefore, it does not have setGID.
[00:15:25] It only has setUID.
[00:15:27] It's red because reasons, right?
[00:15:32] It's red as a warning.
[00:15:33] like, "Hey, this stuff is dangerous. Be careful how you run it." If we wanted to, we have access
[00:15:40] to look at the file. Do we have an eye on this machine? Yeah, I think we do. You can see that
[00:15:47] the file is compiled if you open it up with Vim. You'll see that it's an Elf binary up at the top
[00:15:53] here. And if you were to run strings on it, I mean, these are all things we've already tried before.
[00:16:02] that is so so slow um strings strings will give us all the strings inside of the file
[00:16:12] so any passwords in here no all right so we already know that i mean i'm just reminding you
[00:16:18] of stuff we've already done um so we need to run the program well can we run it let's see
[00:16:23] okay it says run a command as another user example bandit who am i
[00:16:32] okay so this this is so totally insecure you would never i'm going to emphasize this
[00:16:40] you would never ever ever create a set your id program that does this i don't want anyone
[00:16:50] to somehow confuse this with something you would actually do this is so wildly insecure
[00:16:59] that you're just given access to anyone on the system to run anything on the system as bandit
[00:17:10] 20 you would never ever ever ever ever make a program like this if you made a program like this
[00:17:18] you would be fired for it unless you were asked to do as a part of some test system
[00:17:22] i'm telling you just just be i don't want anybody to mistake it it makes me so uncomfortable even
[00:17:29] looking at this thing and showing you that it exists because somebody created it even for the
[00:17:34] sake of a tutorial that maybe somebody's going to misunderstand and think this is a good idea i want
[00:17:39] to be really really clear here this is a wildly insecure failure if you were to ever encounter
[00:17:46] this in the wild, and here's why. So you're going to be able to do anything on the system as bandit
[00:17:53] 20. Now, my user ID is bandit 19. Anybody who's logged into this system can go in here and run
[00:17:59] this program. And not only that, it gives you a little example of how to do it. I kind of want
[00:18:06] to decompile the C code and see what it's doing. Okay, so who am I? This is going to run. It's
[00:18:12] going to say, hey, I'm banded at 20, but I'm not
[00:18:14] banded at 20. It says right here I'm banded at 19.
[00:18:16] If I do it like this,
[00:18:18] it says I'm banded at 19. Oh, you're banded
[00:18:20] at 20. When that program is running,
[00:18:22] it's running as banded at 20.
[00:18:24] Have I made my point?
[00:18:27] Yes, Rob, you made your
[00:18:30] point.
[00:18:31] Oh.
[00:18:34] Okay, so, well,
[00:18:36] this does make you wonder, then.
[00:18:38] There's something else on here that's got
[00:18:40] the password.
[00:18:42] So it said that the password was in the normal spot, which is, I think, Etsy bandit password.
[00:18:50] Again, this is just for the sake of this silly game that we're doing.
[00:18:58] None of this would ever exist in the wild.
[00:19:00] Bandit pass, sorry.
[00:19:04] All right, so we have all of these bandit passwords.
[00:19:08] Let's actually display them all.
[00:19:09] It's funny because it said in the normal place.
[00:19:12] But we've never known that Etsy bandit pass existed.
[00:19:15] We didn't know that until this level.
[00:19:17] This is the first level in the docs, actually, in the site,
[00:19:20] it mentions that this stuff exists.
[00:19:22] So, you know, that's where it is.
[00:19:28] Now, if we could get root access here,
[00:19:34] we could look at everything in this entire directory.
[00:19:36] All the passwords, all the way up to bandit 33,
[00:19:41] I guess that's the maximum.
[00:19:42] So you'll see, though, that they're all owned by the user and group, which is the way it
[00:19:47] should be, and that these were created on October 25th, which means that they must be
[00:19:51] automatically created through some sort of regular process of rotating passwords.
[00:19:55] All right, so let's go ahead and look at ours.
[00:20:00] So, I mean, I don't have to tell you that you can do this, right?
[00:20:08] You can look up your password for bandit19 since we are bandit19.
[00:20:13] Hey, Trooper, how you doing?
[00:20:15] So bandit19, that's our current password.
[00:20:22] That's the one we logged in with.
[00:20:23] But if I try 18 or I try 20, I can't do it.
[00:20:29] But now that we know we have a program that will run anything that we want,
[00:20:33] you know what to do.
[00:20:35] Go do it.
[00:20:38] I'm going to do it, though.
[00:20:39] So I don't have to tell you what to do here.
[00:20:42] I can do bandit do, bandit 20, do cat bandit 20.
[00:20:50] Oh, I can't find the command.
[00:20:51] I wonder why not.
[00:20:52] Because it's in the current directory, not in the path,
[00:20:54] which you don't know about yet.
[00:20:56] But we need to do dot slash to do that.
[00:20:59] And now, boom, there's our password.
[00:21:01] So does anybody want extra credit?
[00:21:06] How could you do that entire thing without even logging in to bandit 19?
[00:21:10] See, do anybody want to figure out how to do that?
[00:21:17] I mean, I can just go copy it now because I'm in already.
[00:21:19] But now that I know that, what if I wanted to make it a part of an automation
[00:21:22] that gets the latest one every time?
[00:21:24] This is extra credit.
[00:21:25] Okay, so we could do this.
[00:21:29] And let's get rid of the identity.
[00:21:31] We don't need that.
[00:21:34] And we could say cat, wait, we could say dot slash bandit 20 dash do cat Etsy band, same
[00:21:44] command, pass bandit 20.
[00:21:47] Okay, so it's going to ask me for the password, which I already pasted into, and it's going
[00:21:55] to ask me, it's going to run the program.
[00:21:56] Boom, there's my password.
[00:21:57] You want it to be even cooler?
[00:22:02] I can load the password directly into my cut and paste buffer with pbcopy.
[00:22:08] So I just replaced my current buffer with the password.
[00:22:19] Now I can go into my notes, and I can paste it.
[00:22:23] Oops, wrong one.
[00:22:25] God damn it.
[00:22:29] Sorry for the swerver.
[00:22:31] I have two different buffers.
[00:22:32] I guess not.
[00:22:34] I guess I did it wrong.
[00:22:36] Oh, I know why.
[00:22:37] I'm sorry.
[00:22:40] I keep forgetting that I can't do pbcopy.
[00:22:43] You can't do that.
[00:22:45] I mean, it's fine.
[00:22:46] We'll just hack it.
[00:22:46] We could just print it out.
[00:22:47] Actually, I could do this.
[00:22:49] Oh, I have something.
[00:22:51] Where am I?
[00:22:53] Am I in my notes?
[00:22:54] No, I'm not in my notes directory.
[00:22:55] If I was in my notes directory, then I could.
[00:22:57] I broke some things.
[00:23:01] my buffer doesn't have the thing anymore in it wait wait wait wait wait a second guys
[00:23:10] oh there it is it is there why didn't it show up
[00:23:16] oh is it because i'm not i wasn't insert mode what the hell
[00:23:22] i don't understand that something's going on with my western buffers i don't know what
[00:23:29] so forgive me for that i'm just using terminal uh team up cut and paste which works everywhere
[00:23:35] no matter what that's why i love it the only time it doesn't work is when you have
[00:23:39] here's your turn and line returns at the end of a screen of text and those things come with it
[00:23:43] all right so we're on to 21 i did lose my buffers i did
[00:23:52] all right so next all right we got that one let's do the next one so i'm going to edit this i'm
[00:24:02] going to change the 20 to a 21 uh there's a city binary in the home directory that does the following
[00:24:07] it makes a connection to localhost on the port you specify as the command line argument we talked
[00:24:12] about localhost before reads the line of text from the connection and compares it to the password
[00:24:17] in the previous level, bandit 20.
[00:24:19] If the password is correct,
[00:24:21] it will transmit the password for the next level, bandit 21.
[00:24:24] Try connecting to your own network daemon
[00:24:27] to see if it works as you think.
[00:24:29] So this is back to netcatting and all that stuff.
[00:24:32] It's funny, they introduced Tmux now.
[00:24:36] Tmux wasn't there before.
[00:24:37] It also introduced Unix job control and screen.
[00:24:40] Interesting.
[00:24:47] why would they mention screen and tmux on this level
[00:24:52] and job control all of these are methods of doing some more than one thing on a computer
[00:25:04] without leaving the computer but they haven't been listed as things that might help before now
[00:25:12] Wow. So in tradition, I talk to you sort of ad nauseum about these things that are listed and
[00:25:25] things that can help you so that you can make a decision about that. But I feel like it's kind of
[00:25:30] premature to introduce these as in, you know, unless they have some purpose. I think what
[00:25:36] they're trying. It says, try connecting to your own network daemon to see if it works as you think.
[00:25:45] Running where? Running on my own machine? Running on that machine?
[00:25:53] What is a network daemon in the first place?
[00:25:57] So these are all questions that I imagine you would ask. So what is a network daemon?
[00:26:06] I'm asking the internet
[00:26:12] through Claude
[00:26:13] it's the same basic idea
[00:26:16] a network daemon
[00:26:20] is a program that runs in the background
[00:26:22] usually without a user at the terminal
[00:26:26] it's like a daemon
[00:26:28] a daemon that's doing your bidding
[00:26:31] these things I think got their names
[00:26:36] from the fact that
[00:26:38] I don't know
[00:26:39] I'm going to ask another question
[00:26:41] because I don't know
[00:26:42] where did the name
[00:26:46] yeah Damon come from
[00:26:48] I think it's
[00:26:54] MIT has a demon
[00:26:56] BSC
[00:26:57] FreeBSD which is made by
[00:27:00] Berkeley sorry
[00:27:01] their mascot is a
[00:27:04] little demon
[00:27:05] it came from the MIT in the early 1960s borrowed by Maxwell's demon in the story programmers on
[00:27:14] project mac each used daemon for background processes that quietly did useful work
[00:27:20] while you were asking it is interesting somebody in the chat mentioned that oh you mean like agents
[00:27:27] yeah in fact agents are a more we call them sub-agents now and agents but they are a more
[00:27:36] direct reference to what daemon was doing daemons are just doing stuff in the background
[00:27:44] the difference between a daemon and an agent is agents are doing intelligent stuff in the background
[00:27:49] a thought experiment from physics
[00:27:52] in which tiny
[00:27:53] being sorts fast and slow
[00:27:56] molecules in the background
[00:27:57] they named it
[00:28:00] after Maxwell's demon
[00:28:02] the program sits unseen doing
[00:28:06] sorting and housekeeping
[00:28:07] interesting
[00:28:08] why the spelling demon
[00:28:10] it's an older variation of demon
[00:28:13] from the Greek daemon
[00:28:14] meaning a spirit or helper
[00:28:17] that isn't evil
[00:28:18] that I did not know
[00:28:21] I did not know that until today
[00:28:24] a lesser daemon
[00:28:30] the spelling suited the idea
[00:28:34] of a helpful background spirit
[00:28:36] Unix inherited the term
[00:28:38] which is why SSHD, CronD
[00:28:40] everything's got a D
[00:28:41] in fact active IRL D
[00:28:43] I was just working on that
[00:28:44] in a separate stream
[00:28:44] I'm making an app
[00:28:46] that talks to a daemon that runs on my machine
[00:28:49] talking to OBS.
[00:28:50] So it is kind of the chaotic good.
[00:28:56] No, it's kind of the lawful good version of daemon.
[00:28:59] Did not know that.
[00:29:02] I did not know that until today.
[00:29:03] I'm glad I asked my agent.
[00:29:04] I'm glad I asked my daemon about daemon.
[00:29:07] Bacronym.
[00:29:09] Some people say it stands for
[00:29:12] disk and execution monitor.
[00:29:14] That was invented later for the word, but it isn't the original.
[00:29:17] The mascot, the red, this is what I thought.
[00:29:19] The red BSD daemon, a cheerful cartoon devil with a pitchfork,
[00:29:24] is a pun on the same word.
[00:29:27] It's used for free BSD and other BSDs.
[00:29:30] So BSD Unix, which derived originally from the original AT&T Unix
[00:29:34] more directly than Linux did.
[00:29:36] At the same time, by the way, as Linux,
[00:29:38] they just didn't even know each other.
[00:29:39] Linus Torvalds is very famously quoted as saying
[00:29:41] he probably wouldn't have made Linux if he had known about BSD.
[00:29:44] but there was no internet.
[00:29:46] So they both were created at the same time.
[00:29:50] BSD became the basis of the next cube,
[00:29:55] which Steve Jobs made,
[00:29:56] which then became the basis of Apple Mac OS,
[00:29:59] which everybody's using today.
[00:30:01] The largest Unix distribution in the world is Apple
[00:30:05] because it is Unix.
[00:30:07] And you know the path for Linux.
[00:30:09] Linux was really fractured and has a lot of things.
[00:30:12] that's why wikipedia and places like that say unix like it's also the reason that i tend to
[00:30:18] use the word unix instead of linux because unix predates linux and uh bsd unix which
[00:30:26] keeps the same name so people are sometimes confused when i say unix they say do you mean
[00:30:31] linux i'm like no i mean unix it just so happens that linux also doesn't um yeah so the demon
[00:30:40] mascot there there there have been just as a really really side note to this is a kind of a
[00:30:45] fun side note there have been really radical christian groups who have been super triggered
[00:30:51] by the demonic references of unix and lennox in general and they have created entire distributions
[00:31:01] that banish anything that sounds that they don't approve including any reference to demon
[00:31:10] a daemon the kill kill a process right um so apparently there are some people who
[00:31:21] are so hardcore that they cannot even use a daemon and now as of today i understand that
[00:31:28] they're just clueless because if they knew a demon is a helpful, basically the equivalent of
[00:31:34] an angel helping you, like a positive fairy, but they don't like that stuff. They also cancel Harry
[00:31:39] Potter. So whatever. Um, and I'm not going to go there. If that describes you, you're probably not
[00:31:47] interested in my channel. So where a cheerful cartoon devil helping you out with a pitchfork
[00:31:55] is totally okay it's among the most benign things that happen on my live stream
[00:32:00] all right so i i'm super clue i'm super glad we looked into that that's a really fun little story
[00:32:07] at christmas time it makes me want to get a bsc daemon as a stuffed animal and put it under my
[00:32:11] christmas tree because i really love bsc i i really do i i wish that lxc containers you can't
[00:32:20] have containers if you haven't heard about containers just a quick side note on containers
[00:32:24] You cannot run containers on anything that's not Linux.
[00:32:27] And if you could, and I've asked people that know Unix BSD really well,
[00:32:34] if they could port the whole thing.
[00:32:35] If you could use LXC on BSD Unix,
[00:32:40] I would probably be not using anything but BSD Unix instead.
[00:32:43] I just prefer it.
[00:32:46] And for lots of reasons that I don't want to get into,
[00:32:49] but mostly based on the core architecture of the two.
[00:32:53] and the architectural decisions of how the kernel was made and stuff like that.
[00:32:57] So that's a really, really side note.
[00:32:59] But the summary of the side note is I actually prefer BSD Unix.
[00:33:05] The problem is you can't use BSD Unix in the modern world to do anything at the enterprise level
[00:33:11] because you have to have containers.
[00:33:12] And you can't have containers unless you have Linux.
[00:33:15] And yes, when you're running containers on Mac and Windows,
[00:33:20] you're running a teeny tiny little version of linux in order to do it which is why it's always
[00:33:25] better to run containers on actual linux all right enough of that let's get back to the thing
[00:33:31] so these references to screen tmux unix job control all suggest that this level thinks that
[00:33:39] we should be able to log into the system and do more than one thing at a time during the same
[00:33:46] remote session that's what they're suggesting and before i dive into an explanation of those things
[00:33:53] i want to be sure that's true because that is a very long explanation um so let's be sure
[00:34:01] um so we're gonna go ahead and log in to level what are we on 19. now we need to go back into
[00:34:13] we want to log into level 20. We'll put 20 here. I'm not going to run that program.
[00:34:24] Paste in the password. I should still have it in my buffer.
[00:34:28] Okay, so we are logged into level 20 now. Let's reread the descriptions. There's a
[00:34:35] COD binary in the home directory that does the following. Okay, so let's look for that.
[00:34:40] there it is ls-l we can see here it is su connect so the su the s rws means that this program runs
[00:34:51] as bandit 21 even though even though it's owned by the group bandit 20.
[00:34:57] that's interesting i wonder why they didn't change that as well i guess i guess that's fine
[00:35:04] um so we can go ahead and run this um now it says from the description that if we run it and we
[00:35:17] provide the password which is still in my paste buffer to level 20 that it will give us something
[00:35:22] i have no i see no reason to introduce screen tmux or unix job control at this time
[00:35:32] Because all he's really asking us to do is run su connect.
[00:35:35] I'm going to deliberately run it with no password.
[00:35:38] Watch.
[00:35:38] The program will connect to the given port on local hosts using TCP.
[00:35:42] Oh, you have to give it the port number.
[00:35:46] If it receives the correct password from the other side, the next password is transmitted.
[00:35:50] Okay.
[00:35:50] So we just have to give it the right port.
[00:35:54] Does it tell us what port?
[00:36:00] It makes a connection to Locos on the port you specify as a command line argument.
[00:36:04] It then reads a line of text from the connection and compares it to the password.
[00:36:10] Oh, okay.
[00:36:12] So this is interesting.
[00:36:21] What I don't know is if there is already another process running
[00:36:31] that is listening on a port.
[00:36:33] I'm trying to figure out if they're wanting us to list all the open ports
[00:36:38] or they're wanting us to make our own server
[00:36:44] that runs using that setUID permission listening on a given port.
[00:36:51] I think that's what they're doing.
[00:36:59] That's why they listed Netcat.
[00:37:00] So we know from previous levels that Netcat will run a program.
[00:37:08] I mean, it will attach to something, right?
[00:37:21] So the first thing I want to do, I don't want to overthink this.
[00:37:25] I want to see if there's already something listening.
[00:37:28] So we know about NetStat.
[00:37:30] We did all of that.
[00:37:32] Tuna.
[00:37:35] We did this all previous levels.
[00:37:37] So we have these things listening on all of these different ports, right?
[00:37:41] What was the other one that shows what the actual program is?
[00:37:46] Is it P?
[00:37:48] Program ID.
[00:37:50] Okay, so there's no, it doesn't tell us what things are listing on what specific port.
[00:37:56] I mean, this is SSH.
[00:38:04] These are all variations on SSH.
[00:38:06] Those are all the login sessions.
[00:38:07] This is the actual SSH they use to manage the system.
[00:38:17] These are the higher level ports that are used in the previous level.
[00:38:22] It does not look like they have a listener up and running that we can connect to.
[00:38:27] I feel like they're wanting us to make our own.
[00:38:30] It makes a connection to localhost on the port specified as a command line argument.
[00:38:41] It then reads a line of text.
[00:38:43] I wonder if it blocks.
[00:38:46] I think it might actually block.
[00:38:48] And, oh, now I understand where the backgrounding comes from.
[00:38:51] Because they're going to want us to run a server.
[00:38:55] Watch, watch, I'll show you.
[00:38:56] So there, I get where it's coming from now.
[00:39:00] They want us to run SU Connect, which is basically running a little server, a little daemon.
[00:39:05] Right?
[00:39:06] We're running, SU Connect is a daemon.
[00:39:08] It's like sitting there waiting around to do something.
[00:39:11] It's a server, daemon, whatever you want to consider.
[00:39:13] A daemon runs in the background and does work.
[00:39:16] a server is something that's listening for connections that's the difference they both
[00:39:22] are processes that are running on the system without an interactive owner so if i do 3000
[00:39:28] let's say 3000 right there's nobody else listening on that so could not connect to 3000
[00:39:33] that's interesting so it's trying to connect to something so okay so it wants us to make
[00:39:44] a process that's connected to it that then sends the information so this is interesting because
[00:39:53] this introduces something new for netcat that we have not used before which is to use it as
[00:40:00] a server so we can run netcat as a server let me show you uh you could do nc-h and read through all
[00:40:09] this um and how how would you do this if you were just coming at it though it's like how can how can
[00:40:19] i let's see
[00:40:23] how can i make nc into into a server i'm trying to word my questions the same way you would if
[00:40:33] of a brand new beginner.
[00:40:34] You could say, answer a client request or whatever.
[00:40:41] So, okay, so here you go.
[00:40:48] This is my AI.
[00:40:50] It's helping me to serve a file.
[00:40:51] Anything you type on the side shows up on the other,
[00:40:59] so it works as a simple chat.
[00:41:02] Okay, so this is, we already know this, right?
[00:41:05] We already know this because we did this.
[00:41:08] Of course, blah, blah, blah, blah.
[00:41:10] So if I say netcat nclocals, blah, blah, blah,
[00:41:14] it'll try to wait to connect to a thing that's not there.
[00:41:18] And it'll sit around trying to connect to it.
[00:41:20] It'll probably block waiting to try to connect to that thing.
[00:41:23] And then when that thing is available,
[00:41:25] it'll connect to it and then both of them will close.
[00:41:31] i don't think and here we have keep listening after the client disconnects okay i forgot about
[00:41:38] this so by default when you do a netcat server it just does one line and that's it then it closes
[00:41:45] but if you wanted to hang around and keep answering questions every time a new line of something comes
[00:41:50] in then you need to put the uh dash k for keep open i forgot about that so that would be a server
[00:41:57] um if you run netcat in that way without that you you basically you have a server that does
[00:42:04] one thing it answers one request of text and i see where this is all plugging in now because now
[00:42:12] su connect is going to fire up on a given port and it's going to wait for a client connection
[00:42:19] to come into it actually no it's assuming a client connection already there this is why i'm
[00:42:23] confused because as you connect is a client it's just looking for something that's there to go send
[00:42:30] the thing on but it's like it's almost like you have two competing servers with each other normally
[00:42:35] you'd have one thing that's just a really you know listening server and you'd have different clients
[00:42:40] attached to it so that's why this is a little a little a little tricky because it's um you know
[00:42:46] you can't do this, right? You can't do SU Connect 3000, 3000. Oh, yes, you can.
[00:42:57] Wait, what was wrong with 3000? What was wrong with 3000? Why did 3000 work?
[00:43:04] Guys, what is going on? Was there somebody already there?
[00:43:16] I said, I tried to make SU connect into a server before
[00:43:21] and it wouldn't hang around.
[00:43:22] Okay, this is very confusing.
[00:43:26] Why did it accept 30,000?
[00:43:31] I thought the privileged ports were only under 1024.
[00:43:37] That is weird.
[00:43:46] Okay, but this is a whole reason for needing to background a process, right?
[00:43:50] If I wanted to, I can do this.
[00:43:53] I can open up a new SSH connection, right?
[00:43:56] What are we on?
[00:43:59] 19?
[00:44:00] I can't remember.
[00:44:01] We're on 20.
[00:44:03] So 20.
[00:44:04] Let's do this.
[00:44:07] And then I paste my password again.
[00:44:10] And now I have another process.
[00:44:12] I have two processes running on 20.
[00:44:14] So all of that, like multiple things on one session,
[00:44:17] that's how to avoid having two remote SSH things
[00:44:21] at the same time,
[00:44:23] which may not even be possible
[00:44:25] because it's a separate environment.
[00:44:29] I do want to see it, though.
[00:44:32] Netstat NLP.
[00:44:35] So there's nothing listening on 3000,
[00:44:41] if you can't tell.
[00:44:44] Um, and I seriously doubt that if I netcat to local hosts, uh, free 30,000, anything's
[00:44:54] going to happen.
[00:44:55] Huh.
[00:45:07] I think it's working.
[00:45:11] So if we, it's in my paste buffer.
[00:45:14] and
[00:45:17] it didn't do anything
[00:45:20] I wonder if it already closed out
[00:45:27] wrong
[00:45:32] enter the correct current password
[00:45:34] 3000 must be something else
[00:45:36] it must be part of another program
[00:45:37] okay so
[00:45:40] we've got two different
[00:45:42] there's a few things to do here
[00:45:44] And we clearly want to talk about screen and TMUCs and processes.
[00:45:54] I have a feeling that's going to take most of the day today based on that, because that
[00:46:00] is a lot to cover.
[00:46:01] But I feel like since they've introduced it, it's time to start talking about that.
[00:46:06] So let's dive into that.
[00:46:08] Let's talk about how to manage running multiple things at the same time
[00:46:14] from a single session, a single remote session.
[00:46:18] And the first thing we need to do to talk about here is screen.
[00:46:30] So we have to go, I have to tell you kind of a story about this.
[00:46:36] So back in the old days, screen was the only way to have multiple terminals running at the same time on a single session.
[00:46:46] And that's why it was called screen.
[00:46:48] And this was way before graphic user interfaces even existed.
[00:46:51] So let's demonstrate screen.
[00:46:54] Most systems don't come with it.
[00:46:56] My system might.
[00:46:58] I don't know which screen.
[00:46:59] Yeah, okay, we have it.
[00:47:04] now I'm running a terminal let's let's uh let's deliberately use Microsoft
[00:47:12] terminal for this because it's gonna mess up my western so here we have a
[00:47:17] terminal the default Microsoft Windows shelf terminal on a Mac you'd have the
[00:47:21] terminal application and most of the time if somebody wanted to do what we
[00:47:26] just did they would click plus and they would have a new tab and there are a lot
[00:47:32] of people that still use multiple tabs whether it's putty or terminal or anything this is a thing
[00:47:40] in fact most of the people when they argue about what terminal software is better they talk to you
[00:47:45] about how many tabs you can open and all the hotkeys to go back and forth between all the tabs
[00:47:50] and whenever they start talking about that stuff i'm just shaking my head working on my gen z stare
[00:47:56] because I just cannot imagine wasting that much time
[00:48:02] screwing around with a terminal-specific set of hotkeys
[00:48:05] when you could just learn screen and Tmux instead.
[00:48:08] So hear me out.
[00:48:11] Instead of having multiple tabs
[00:48:15] and having each one have its own connection,
[00:48:17] you can have one connection, right?
[00:48:21] So we can do it here.
[00:48:24] I'm actually going to connect to my WSL machine on the local host
[00:48:34] just to show you what I'm doing because it's faster.
[00:48:37] So I'm going to type bash, which is going to automatically throw me into,
[00:48:41] I'm going to have to zoom this in.
[00:48:42] I'm sorry for the, this is an absolutely not configured terminal session.
[00:48:50] So, it does give me my prompt that comes from that, but as you can see, it automatically
[00:49:00] put me into users' rob, which is the Windows idea of home, even though when I CD, it will
[00:49:06] take me out of there and take me to my actual home.
[00:49:09] That is more, we'll talk more about that when we talk about WSL as, you know, a way to do
[00:49:17] Unix in general, and Linux.
[00:49:20] So here I am in the same thing that you'll see here, same exact place, just a different way of
[00:49:28] getting there. Okay. Um, and I have a single terminal session and I want to do something
[00:49:37] like they said we, what they want us to do is they want us to start up a server that's going to block
[00:49:41] and it's not going to allow us to type anything interactively in anymore. And then that means,
[00:49:45] well, how are we going to do anything? We got to do something someplace else. Well, where is that
[00:49:49] other place it's not another tab because we only have one we're only allowing ourselves one remote
[00:49:54] connection so enter screen so now what do you do here is you type in screen and it starts up this
[00:50:04] is the same screen from ancient days and i'm going to tell you why it's still relevant in 2027
[00:50:13] to know about it later so stay tuned for that um in the world of tmux and tabs why would we
[00:50:20] care about screen i promise you there's a reason so when you come in here it says okay what am i
[00:50:26] going to do and you hit enter and you'll notice nothing changed right everything is still the same
[00:50:32] you know you type ls it's like well what actually happened right and if you try to type screen again
[00:50:40] you actually can. So this is one of the reasons you use CMUX instead of screen, because you can
[00:50:45] have a screen inside of a screen. And this is where the introduction of understanding processes
[00:50:52] comes in. And that has a lot to do with, you know, two things at once. So I want to introduce you to
[00:51:04] some ideas and some concepts about how the Unix system works. We've already seen this before.
[00:51:10] But there's a program you can put on your computer called PS-Tree, and if you
[00:51:16] haven't installed that, go ahead and install it. Now if you don't want to do
[00:51:20] that, you can do PS-EF, and you'll see all of this stuff that's running. Now when
[00:51:27] you look at this stuff that's running right now, you can see that you have
[00:51:30] these process IDs, and then you have the parent ID. This is the actual
[00:51:35] process ID, and that is the process that's running. We talked about this when
[00:51:39] looked at the file system, this information all comes from /proc, which is a listing of all the
[00:51:48] processes with all their parameters. Everything's a file, everything's an inode in Unix. We talked
[00:51:53] about that on the second day. So these are all processes. Anything that's running on the computer
[00:51:58] has a process. And the main process is at the top. And that process number is always one. And so you
[00:52:06] You could actually do PSEF grep one,
[00:52:10] and you would see that the number one top process
[00:52:15] on this system is WSL Pro Service, which runs as root,
[00:52:20] and then that kicks off the process two.
[00:52:24] We want to find anything whose parent is one.
[00:52:28] It looks like that's the only one, interesting.
[00:52:30] And then we have init.
[00:52:32] So normally init will be the process one.
[00:52:35] On some systems, it's not init.
[00:52:37] It would be systemd, which is a long story.
[00:52:39] But PSAF is similar, but it's not the same.
[00:52:45] Yeah, yeah.
[00:52:48] PSAF will get you some of the tree.
[00:52:52] There's a lot of different commands.
[00:52:55] In fact, PS, I've talked about this already once,
[00:52:57] but the PS command is one of the most notoriously confusing to keep straight
[00:53:02] because it has gone through so many iterations.
[00:53:05] um it is different on Solaris it's different on AIX it's different because it's directly related
[00:53:10] to how the processes are displayed and and it doesn't do any process management it doesn't
[00:53:15] kill them or anything it's just frequently used to show them in happy ways and uh Brad just shared
[00:53:21] another way PSEF to show this so AEF is a really common way to do it you can kind of tell how
[00:53:29] somebody grew up by which command they do, right? What's the other one? There's like AUF is another
[00:53:43] one. Lots of variations on the PS command, but all of them display the processes. And then there's
[00:53:50] a very modern PS3, which is just the same thing, but without all the other clutter. And if you
[00:53:58] pipe that to more, you can see that the root process is systemd in this case, which is what
[00:54:04] I would expect to see. That wasn't apparent. That wasn't very obvious from the process trees with
[00:54:09] PSAF. Interesting. This is a WSL2 specific thing. So this shows you that effectively all the processes
[00:54:16] on the system are coming underneath systemd. They are child processes. And you're going to hear terms
[00:54:22] like child and zombie and daemons.
[00:54:26] A zombie process is one that has lost a connection
[00:54:28] with its parent, and it's no longer doing
[00:54:31] what the parent says.
[00:54:33] And you do get them on occasion.
[00:54:35] So you just kind of have to watch for them
[00:54:37] if you're doing system administration and debugging
[00:54:39] and things like that.
[00:54:41] But the best way for you to get a logical sense of what
[00:54:43] is actually going on is to do PS3,
[00:54:46] and then look at what's running.
[00:54:47] So here we see that open code, open code PTY,
[00:54:51] is running under Systeme. This is my open code agent. This is a service, a daemon, whatever you
[00:54:58] want to call it, that's running in the background. Every time I run open code, it sends messages and
[00:55:02] stuff to that, and that responds quickly. And the reason for that is because otherwise it would have
[00:55:10] to start it up every time. So that's one reason to have a daemon process running in the background
[00:55:16] is to maintain connections to other things to speed up whatever you're doing.
[00:55:21] And then we've got all these other processes you can look at.
[00:55:25] Cron, which we'll talk about later, that's a Cron job that runs every X minutes or hours.
[00:55:31] It'll run whatever's under it.
[00:55:32] And we have the whole init system.
[00:55:35] And this is the init system.
[00:55:38] The old Unix used to have init, and there's like five or six different init levels,
[00:55:44] init one, init zero, they make common references to these in the Mr. Robot series, init, init one.
[00:55:50] Init one means, you know, I just want to run with no system networking attachments. And so they have
[00:55:56] these different startup start states that you can have that will allow you to debug problems in the
[00:56:03] system by setting up how much of it do you want to actually start up, you know, at very granular
[00:56:09] layers. And we're not here to talk about that right now, but that's what init is.
[00:56:14] and in the systemd world uh and it gets started up by systemd and systemd is the one daemon to
[00:56:21] rule them all that runs everything else which angers uh linux users all over the world um but
[00:56:27] that's what it does so and then you've got all these other things you've got the network daemon
[00:56:33] dispatcher rsyslog daemon systemd daemon um and yeah so that's kind of a a a an x
[00:56:44] explanation of everything that's running on the machine you can't really see anything here
[00:56:47] um but what i'm what i'm getting at is that these processes are running and you actually have a
[00:56:54] process and there's a special environment variable called dollar dollar and if you echo that that
[00:57:01] will tell you your process id so you can see the process id now it doesn't seem like they've talked
[00:57:08] about killing and starting processes and stuff but anytime you start a new program you get a new
[00:57:13] process ID, right? You can also echo the parent ID. Is it PID? No. Is it PPID? Yeah. Okay. So this
[00:57:24] is the parent process of this process, right? So you could do PSPPID, I think. No, I got it wrong.
[00:57:34] is it dash p i don't remember but so the ppid is the the process uh yeah of the of this of the the
[00:57:44] one that's the owner of this one so like if we were to look at um you know the psef let's do that ps
[00:57:53] grep 29068
[00:58:04] Oops, I forgot the nine.
[00:58:05] Oh, boy.
[00:58:08] I did the wrong command.
[00:58:12] Okay, so there we go.
[00:58:21] So, let's see.
[00:58:22] Oh, my grep command is the one that's showing up.
[00:58:24] I guess you can't do...
[00:58:28] Huh.
[00:58:32] Oh, it's because it's doing a grep 29.
[00:58:39] I don't know.
[00:58:44] Somebody have a better option on there?
[00:58:45] You should be able to grep the process for all of this stuff.
[00:58:49] All it's doing is just finding its own process.
[00:58:52] Yeah.
[00:59:01] Oh, wait, that's not what I want.
[00:59:02] Let's do AOX.
[00:59:08] I had an extra zero.
[00:59:15] Oh, there we go.
[00:59:18] Okay.
[00:59:18] Am I running under screen?
[00:59:23] I am.
[00:59:24] Okay.
[00:59:24] So that's good to see.
[00:59:29] So you can see that I am actually running screen under 2908.
[00:59:34] So bin bash is my current shell.
[00:59:37] So I told you when you log into a system, you get a shell.
[00:59:40] So that's the shell that was used to log in.
[00:59:42] If I were to type W or was it last?
[00:59:49] Is it last?
[00:59:52] What's the one that shows the last logins?
[00:59:53] Is it you?
[00:59:56] I can't remember.
[00:59:58] I haven't done it in forever.
[01:00:01] W is who?
[01:00:03] Is it who?
[01:00:05] All right, so this is who I came in on.
[01:00:08] This is fun for me.
[01:00:10] Print system, login processes, column,
[01:00:14] headings, print dead processes, same as print.
[01:00:16] OK.
[01:00:17] I mean, it will show you your process
[01:00:24] ID of the one that came on.
[01:00:27] Print active processes spawned by initD.
[01:00:29] Short time.
[01:00:33] Print last system time clock users.
[01:00:36] Hue dash hue.
[01:00:37] It's been a while since I used these.
[01:00:41] I thought it was last.
[01:00:55] It must be W.
[01:00:58] So there's information about users on the machine.
[01:01:00] The remote host name field, that's what I want.
[01:01:08] It was last, last time you used it.
[01:01:11] Did they just not install it anymore?
[01:01:12] That's a very generic question.
[01:01:25] util linux in most distributions if it's missing a solid package.
[01:01:28] This is WSL Ubuntu.
[01:01:32] Yeah.
[01:01:34] On WSL last often shows a little or nothing because there are no normal logins.
[01:01:40] It's not even here.
[01:01:42] Anyway, so those are users. What I was trying-- there we go.
[01:01:47] Why is W better now? You see what it says? It says what it's running.
[01:01:55] that's because of the bash thing here this is what i'm trying to show you i was trying to show you
[01:02:01] that it's it the process is running bash the login shell is bash and then that login shell all of its
[01:02:06] children are the same process and so if you kill the parent you're supposed to kill everything
[01:02:17] under that unless it's been set up to run as an independent daemon or it becomes a zombie
[01:02:25] So that's really important that you understand that.
[01:02:27] So when you're doing PS3 and you're looking at all this stuff here, right?
[01:02:31] I'm actually going to do this on my Western because I have a better way to do it.
[01:02:36] So here's a very, you know, a better way to, here's, okay, here we go.
[01:02:41] So here's systemd and that's running a bash process that I logged in as.
[01:02:47] And that bash process is running Tmux.
[01:02:51] But that process is also running a Tmux server next to Bash.
[01:02:55] So when I logged in, I ran the Tmux command and it launched a Tmux server as a separate
[01:03:00] process in the background.
[01:03:01] And that process is then now controlling all of these other processes.
[01:03:07] We have, this is Bash inside of which Nvim is running and Node is running.
[01:03:12] God, I need to find that one.
[01:03:14] There's Bash, there's the two links processes and another links process.
[01:03:17] these are all processes that are running within the other process.
[01:03:22] And so then we have the bash ps3. This is the command I just executed, which is right here.
[01:03:30] And this is other things that came in on this are bash screen screen. So this is a secondary
[01:03:38] login. So when I opened up, so this, this is Wes term. This one here is Wes term. When I started
[01:03:44] my west term this is all running under western and this one here is running under the windows
[01:03:52] terminal that i started up in the other one there but they are both on the same system they're both
[01:03:57] on the same wsl system but i did this because i wanted to demonstrate the use of screen inside of
[01:04:04] i think we have a screen inside of a screen by the way i think i think that's what's going on
[01:04:07] there i need to get out of here yeah okay so you see how it says screen is terminating now if i run
[01:04:13] on that same command again. Let's do it. So now you see it's just bash. There's nothing under there.
[01:04:19] It's just bash. That means I've got one interactive shell and there's no multiplexer,
[01:04:26] which is a new term. A multiplexer more or less means multiple screens. And there's multiple
[01:04:34] reasons for a multiplexer. The primary one being that you can do two things at once without having
[01:04:41] a new SSH connection into the system or a new terminal tab. And in doing so, you can get a lot
[01:04:51] accomplished with that single connection instead of having to depend on multiple connections. That's
[01:04:55] the primary reason. The secondary reason, which I think is every bit as important, is to restore
[01:05:02] a connection in the event of a remote network connection loss. And I cannot overemphasize
[01:05:09] how important this is, especially in the age of AI. Having a robust session that can be
[01:05:19] reconnected to in the age of flaky internet, but heavy dependency on long running processes,
[01:05:26] including developing large language models, running significant queries with agents on a
[01:05:33] remote system that has a horsepower and GPU capacity to do it. That's not your machine at
[01:05:37] home or your laptop. So that's a very specific, very useful use case. I am at work. I am on a
[01:05:45] really crappy laptop. I need to log into a system and I'm going to perform multiple work with
[01:05:50] multiple sub-agents or I'm going to build a big, big process and I'm going to do it over there
[01:05:56] and I don't want to lose it. But I also don't want to install an entire batch processing system
[01:06:01] like slurm that I do at work is to be able to run all of your work so you basically just want
[01:06:10] something running a very applicable like real world but casual application of this is to run
[01:06:17] a very poorly programmed and architected minecraft server minecraft servers by default don't have the
[01:06:24] ability to run in the background so when you and that might have changed it's been 10 years since
[01:06:30] I did it. But when you go into Minecraft, you go onto a system, a remote system, you want to run a
[01:06:36] Minecraft server that everybody can connect to, you go in there. And I used to use this. I would
[01:06:40] give everybody a Minecraft server who came to my school because I wanted them to learn how to
[01:06:45] manage their Minecraft server and learn all of these skills in the process. And they would go
[01:06:50] onto their Minecraft server and they would start it up and then they would close their terminal and
[01:06:54] then they would try to connect with Minecraft and it wasn't there. Why? Think about why. You should
[01:07:00] understand why now they logged into the server they started a process they started minecraft
[01:07:07] server and it was sitting there and it was logging to the screen and doing everything they wanted
[01:07:11] and then they closed the window what happened if you if you don't understand what happened you don't
[01:07:18] understand unix so they closed the window and when the window closed the child process it was it was
[01:07:25] a child process like we just showed the minecraft server was running as a child process of that
[01:07:30] interactive login session. And when they shut down the terminal, it closed the session, killed the
[01:07:36] parent, and the parent automatically killed all his children, including the Minecraft server.
[01:07:40] So the Minecraft server was then dead. And now they would go to connect to it,
[01:07:44] and they couldn't do it.
[01:07:46] So the secondary reason to use a multiplexer like Screen or Tmux is to keep stuff running
[01:07:58] interactively. It's very important that I add that word. The difference between running
[01:08:04] interactively and running in the background as a daemon is that you can reconnect to the session
[01:08:10] and continue to interact with it. So when we looked at the things that were covered
[01:08:18] in Westerm here in the summary, that describes why these two things go together,
[01:08:26] and I'm going to talk about that in a second. In a nutshell, Tmux is a better screen. The end.
[01:08:31] Unix job control is, however, a very different topic. We haven't even talked about process jobs
[01:08:40] yet. We've just talked about processes. And we'll talk about what a job is. And this is not to be
[01:08:44] confused with the cron job, which is another thing. They're all running processes, but they're all
[01:08:51] being managed in different ways all of this unix job control stuff is non-interactive
[01:08:57] so if you were taking notes about this today uh you need to be really sure that
[01:09:05] screen and tmux there's a big old interactive sessions and unix job control is non-interactive
[01:09:18] okay so and and i'll talk to you about what that means so but let's finish up with screen so we're
[01:09:24] going to go back to screen so we've got no screen running here and if i was to run a loop in fact um
[01:09:30] let me let's let's demonstrate this um let me see if i can demonstrate this uh so
[01:09:38] let's go ahead and say uh be nice in the chat by the way you guys
[01:09:46] i'm just reading some of the chat comments um yeah so i i i'm about to demonstrate something
[01:09:55] that has saved my butt before doing a backup process and having them cut the power at my house
[01:10:02] this actually happened when i was living in mooresville i was in the middle of doing a
[01:10:06] backup process from a remote session with ssh connection just like we're doing all day and and
[01:10:12] bam, they cut the power. And if I had not been running under a screen session, that very important
[01:10:18] backup process would have gotten not just stopped, but it would have been interrupted in the middle,
[01:10:23] which, you know, is a bad thing. I mean, can you imagine upgrading firmware? And when it warns you,
[01:10:29] it says, be careful, don't turn the power off on this thing while you're doing this. Well,
[01:10:32] that equivalent is something that regularly happens remotely in the real world. You would
[01:10:37] never ever ever want a process to die because you know well and if you're trusting the safety of
[01:10:45] your internet connection it could i mean your your hamster could chew through your network
[01:10:49] you'd be surprised what the stories i've heard so you just you just want to have something backing
[01:10:57] you up so a lot of people will hear about screen and tmux because of how cool it makes their window
[01:11:04] and and the pains and all that jazz and we'll get into that but the the more important reason really
[01:11:11] is to maintain your interactive session even if something goes wrong and this is going to lead
[01:11:18] into justification for a few assumptions I'm going to tell you later regarding screen and
[01:11:23] tmux so the first one is learn screen okay I don't care what you read on the internet or what
[01:11:31] youtuber is your favorite who says oh you just need to use this and this and oh my tmux and blah
[01:11:36] blah blah learn screen can anybody guess why you need to learn screen
[01:11:41] do you think that sun os or aix or freebsd is going to come with tmux
[01:11:55] I guarantee you they don't.
[01:11:57] And in the age of containers, often even screen won't be installed anymore.
[01:12:08] But if you aspire to be a system administrator in the modern era, and that includes managing AIX systems.
[01:12:17] I know you don't think they exist.
[01:12:18] They do.
[01:12:19] And it's not just an old system.
[01:12:22] It's an actively maintained operating system.
[01:12:24] even though IBM bought Red Hat and was run by the leader of Red Hat as the president
[01:12:31] for a very long time, AIX is still a thing. There are still other Unix variations out there
[01:12:37] that do not have Tmux installed and they don't have screen installed. And some of those things
[01:12:42] will have screen, but they won't have Tmux. So I understand that a lot of people are going to
[01:12:48] chafe on my recommendations about learning screen first because they're so used to tmux and they
[01:12:55] have everybody's got their own preferences and configurations but the reason that i'm telling
[01:13:00] you to learn screen is because it doesn't hurt for you to learn screen first and then you can
[01:13:05] configure tmux to work with with it and then if you don't have tmux you know what you're doing
[01:13:09] when you go to screen for some insanely stupid reason the people who created tmux changed the
[01:13:17] defaults from what screen uses for key bindings. Now, let me describe what I mean by that. So when
[01:13:23] I run screen, it's just going to run a thing, and you can't even really tell that anything's
[01:13:27] different. There's actually a lot of things that are different. Okay, you see how down at the
[01:13:32] bottom it says zero bash, right? And did you see how I did the same keystrokes that I would do with
[01:13:38] Tmux, and it worked? Which, by the way, is not control B, it's control A, and I've switched mine
[01:13:44] to use screen compatibility.
[01:13:46] Yes, so you can do control A, zero.
[01:13:51] So in Tmux, I'm just going to give you
[01:13:55] the really whirlwind idea
[01:13:57] of what to do with screen in Tmux.
[01:13:58] We are not going to,
[01:13:59] there's going to be a full session on it later.
[01:14:00] And I suggest you go learn about all of that.
[01:14:03] But learn the defaults on screen.
[01:14:07] You can't even change them.
[01:14:08] There's no way to change the hotkeys on screen.
[01:14:10] You can do, I think, H.
[01:14:14] Is it, I don't even remember what it is.
[01:14:16] Does anybody remember?
[01:14:16] Screen, let's do man screen.
[01:14:19] Okay, so screen, you get the options.
[01:14:23] You can connect, so you can reconnect
[01:14:25] to an existing process ID, PID.
[01:14:27] We know all about that now.
[01:14:29] Screen is a full screen window manager
[01:14:30] that multiplexes a physical terminal
[01:14:32] between several processes.
[01:14:33] Now, it says a physical terminal.
[01:14:35] This used to be true.
[01:14:36] This is a very old man page.
[01:14:38] It used to be true that this was the only way
[01:14:41] to use a green screen terminal with multiple screens period this was it so it still exists
[01:14:48] each virtual terminal provides the functions of a deck vt100 i love it and in addition several
[01:14:55] control functions from iso64 uh blah blah there's a scroll back history buffer for each virtual
[01:15:00] terminal let me show you so you see i can go back you see how i i'm scrolling up and it shows
[01:15:06] everything okay so um yeah so let's go back here when screen is called it creates a single window
[01:15:16] with a shell in it and then gets you on your way so you can use the program as you would normally
[01:15:21] then at any time you can create a new full screen window with other commands in them
[01:15:24] notice it says full screen window some of you already may know that tmux does panes instead
[01:15:32] of windows screen only allows separate windows okay so other programs including in it okay um
[01:15:39] uh kill existing windows view a list of windows turn output logging blah blah blah so there's
[01:15:44] a lot of little things that you can do here everything you type is sent to a program backing
[01:15:48] the thing it says screen does not understand the prefix control dash to mean control although this
[01:15:57] This notation is used in the menu for readability.
[01:15:59] Please use the caret notation, Ctrl+A instead of Ctrl+A
[01:16:03] as arguments develop.
[01:16:04] OK, so CA is the control key plus the letter A.
[01:16:12] And then after that, you press what you want to do.
[01:16:15] In this case, list the screens.
[01:16:17] There they are.
[01:16:18] There's only one.
[01:16:19] OK, the other command, we'll teach you one.
[01:16:22] The standard way to create a new window
[01:16:24] to type Control-A-C. Control-A-C. Now I have a new window. Type L-S. Actually, I could type,
[01:16:31] if I had a program that was running, anyway. So now if I do Control-A-W to list all the windows,
[01:16:38] you see that there's two windows down there. And yes, it's true that you can make that thing stay
[01:16:43] there all the time, but for the most part, you're just going to do it like this and you're going to
[01:16:47] see those things, right? Now, how do I change back to the other one? Oh, I don't know. That's
[01:16:54] a tougher one, right? Okay, so there's another quick key. It's called, it's when you do Ctrl-A-A
[01:17:01] twice, and that will toggle you back and forth between the two. Okay, so then you can go back
[01:17:09] and do your thing um and so i'm gonna just put space here so we can keep reading this
[01:17:16] uh screen emacs blah blah blah this is really old man page um with a custom blah blah blah
[01:17:24] okay control okay so leader i call it leader when you're reading documentation about tmux you'll
[01:17:30] read it as leader but anytime you see ca sometimes they'll write it in tmux they'll write it as an l
[01:17:36] for leader key uh and really that's just whatever your leader key is but but in in screen land and
[01:17:43] you can't change this it's control a all the time which you can probably guess spoiler alert my tmux
[01:17:50] has changed my leader key to control a so that it matches screen that's why i know how to navigate
[01:17:54] screen right now otherwise i'd be totally lost so uh this will not run another copy of screen
[01:18:00] but one sets apply a different command line to the window manager to give you another STTY.
[01:18:06] Okay, so etc. Before you begin, you'll need to use screen. You'll need to make sure you have
[01:18:14] correctly selected your terminal type. None of this stuff matters to you anymore, guys. It used
[01:18:18] to be you had to set up your term info, term cap. You don't have to do that anymore. Okay,
[01:18:25] so control A, here we go. If you don't remember your help, do question mark. Okay, that's what
[01:18:30] I forgot. Okay, so here's the question marks I did. Control A, question mark, and that gives me
[01:18:35] all of the commands that you can do in screen. And I strongly encourage you to memorize these,
[01:18:43] because once these are burned into your muscle memory, I mean, at least the main easy ones,
[01:18:50] they will follow over to Tmux
[01:18:52] when you configure Tmux properly.
[01:18:53] And I said properly, I mean the way I use it.
[01:18:56] But there are tons of people who don't do this,
[01:18:59] and I feel very sorry for them.
[01:19:01] Because they're completely useless
[01:19:04] when they have nothing but screen on the system.
[01:19:06] And one of the times that they would need screen
[01:19:10] is to manage an old system
[01:19:11] that they have no idea what to do,
[01:19:12] and they want to keep a concurrent connection to it.
[01:19:14] And then they're completely lost.
[01:19:17] So here we go, break.
[01:19:20] I've never had to do that before.
[01:19:22] Clear-- oh, that's cool.
[01:19:23] What does that do?
[01:19:25] What does that do?
[01:19:26] Oh, it clears the screen.
[01:19:27] So lowercase c makes a new screen.
[01:19:31] Capital C-- I've never done that.
[01:19:35] I've never done it before.
[01:19:36] What's going on here?
[01:19:38] I'm doing a W. OK, so I have to--
[01:19:42] I'm going to do question mark again.
[01:19:44] OK, here we go.
[01:19:45] So to tell you the truth, I don't know-- oh, it's just capital C.
[01:19:48] Interesting. Is that a thing? I've never done that. Command key A literal is A. I don't know
[01:20:00] what this is about. Okay, so you can lock your screen, which I have definitely done on accident.
[01:20:07] Makes you type your password in. I've never used log. Okay, what have I used here? I don't think
[01:20:14] you should memorize the whole thing. I take that all back. I think what you should do here is
[01:20:18] learn the one to list windows w right why does that say that oh i see i think this is either
[01:20:29] shift w oh no no no no no no no no no this is either control w or w and the reason for that
[01:20:34] is so that you don't have to take your your finger off so like if you what did i say about doing um
[01:20:40] AA. Where is it? So that's what it's saying. Occasionally, it'll say B or B. And the reason
[01:20:51] for that is because like AA, I'm holding the control key down with my pinky, and I'm hitting
[01:20:57] AA twice, and it's going back and forth, right? So what they're saying is instead of doing control
[01:21:03] a and then w i can do ctrl a w and let go but i could probably also do uh ctrl a and then w yeah
[01:21:14] that also works so if you accidentally hold the ctrl key down while pushing the w that will also
[01:21:20] work so um let's do it again so uh previous okay so this is a big one so you see how it has h and p
[01:21:31] for navigation. I really hate that this is true, but in the old school Unix, H was left
[01:21:38] and P was right or previous. No, I'm getting that wrong. I don't remember these because I've
[01:21:47] changed mine in Tmux to do the Vim keys, which definitely breaks my finger compatibility and
[01:21:54] memory from screen, but in a way that I love. It's very fast. So that's why I'm having problems
[01:22:01] because I can't switch back.
[01:22:02] So there's two ways to switch windows.
[01:22:04] The first thing you do is you do Control-A-W,
[01:22:06] and it shows you all the windows, and you push the number.
[01:22:08] And you can say, so if I make a new one, right,
[01:22:10] I can do W, and I want zero.
[01:22:12] So I can do Control-A-W, and then zero,
[01:22:14] and that'll take me to zero.
[01:22:16] And so now I'm looking at zero,
[01:22:21] and you can see the star is by zero.
[01:22:22] That means I'm there.
[01:22:23] If some activity happens in a window, by the way,
[01:22:26] it'll put a little thing saying that that window wants attention.
[01:22:29] And if you look at my VS Code, I mean, my Tmux windows, they're much cleaner.
[01:22:36] And I've extended these to actually interact.
[01:22:38] You can actually change this.
[01:22:39] And they interact with agents.
[01:22:41] And when the agent needs attention, it'll put a little bell emoji in there.
[01:22:44] It's super cool.
[01:22:45] So, you know, Tmux is very much alive and well in the age of AI.
[01:22:52] So anyway, if I wanted to change the two, I do Control-A, two, and that'll go straight
[01:22:56] to two and get me there.
[01:22:59] that's probably the main way to do it. There's obvious limitations to this. You can definitely
[01:23:04] do 11, but it's very hard to type 11. So you're either doing 0 to 9 usually, or you're doing
[01:23:10] go left or go right, which I honestly don't remember how to do on screen. So we'll keep
[01:23:15] looking until we figure that out. But for me, I do this and then I do the number or in
[01:23:22] my in my team like so i'm going up and down through the windows lists um so anyway let's go let's go
[01:23:28] back to our question mark to see the rest of them so uh okay the copy the copy and paste um
[01:23:38] i'll just tell you really quick so it's control a left bracket and then you can walk around um
[01:23:46] if you're in a terminal we're not right now but if i'm in a terminal you can go around you can
[01:23:51] look see how my cursor is up there and then i can hit space and i can cut that stuff and i push enter
[01:23:57] that is the original way to cut and paste the first use of cutting and pasting in the history
[01:24:06] of humanity was screen cut and paste like i just did why should you learn use that in 2027
[01:24:14] because it works everywhere.
[01:24:17] It works everywhere.
[01:24:19] It will cut and paste anything from anything.
[01:24:22] I get people complain all the time,
[01:24:24] well, I use NeoVim panes to do cut and paste
[01:24:26] between paste buffers and stuff like that.
[01:24:28] There's definitely reasons to do that,
[01:24:31] primarily if you've got line returns and stuff in there
[01:24:34] and visual mode and all that stuff.
[01:24:35] There's definitely reasons to do that in Vim and NeoVim,
[01:24:38] which I'm getting ahead of myself
[01:24:39] because you haven't learned that yet.
[01:24:40] But having the ability to copy from a screen or Tmux window and paste it anywhere someplace
[01:24:48] else, like we've been doing with the passwords, still has relevance in 2027, in my opinion.
[01:24:53] And for example, how are you going to cut and paste those big, long-ass passwords from
[01:24:59] that document to paste them at the password prompt?
[01:25:02] Are you going to do it with your mouse?
[01:25:04] Not all mice are created equal.
[01:25:07] Not all systems are created equal.
[01:25:08] They all cut and paste differently.
[01:25:09] I have found that out live several times in the course of even today.
[01:25:13] You can't always trust the buffer from your mouse and your host OS,
[01:25:19] but you can always trust the buffer from Tmux.
[01:25:21] So that's how you do that.
[01:25:23] It's listed right here.
[01:25:25] That's this one and this one.
[01:25:27] You can actually do colon commands.
[01:25:30] So what does that one do?
[01:25:34] Oh, okay.
[01:25:36] So this does allow you to you can actually it doesn't do tab completion, but there are commands, some commands that you can do from by the team, the screen command line.
[01:25:47] And Tmux has this extensively. So you'll definitely want to learn that the copy and paste that I talked to you about detach.
[01:25:55] OK, so detach will detach the screen. So it's running. It's still running in the background and you can reattach to it.
[01:26:05] But another way to detach from that is to just close the shell.
[01:26:07] Watch.
[01:26:08] Let's pretend that all of a sudden my internet got cut.
[01:26:11] Okay?
[01:26:13] Let's pretend that if my internet got cut, what would I do?
[01:26:18] I'm closing my terminal.
[01:26:19] Okay.
[01:26:20] Oh, no.
[01:26:20] What's going on?
[01:26:21] So I'm going to start up a new terminal.
[01:26:23] And now I want to reconnect to that system.
[01:26:27] Let me zoom it in a little bit.
[01:26:31] I should have it in my history, so I want to run bash again.
[01:26:34] Okay, so here I am, but where did all my work go?
[01:26:37] Where is everything going that I was working on?
[01:26:39] Well, I can type screen-ls, and it says-ls.
[01:26:44] It shows me I have a screen that's been detached.
[01:26:46] So by default, when your terminal dies or anything,
[01:26:51] your screen still stays there, it just detaches.
[01:26:53] And you can explicitly do that with the D,
[01:26:56] the control D that we showed,
[01:26:58] but reattaching is something I always have to look up.
[01:27:03] So, to reattach to this, I can do screen, and I think it's dash R, is it R, is it dash
[01:27:10] capital R?
[01:27:11] I don't remember it, I always have to look it up.
[01:27:14] It's dash capital R, and you can put the whole thing.
[01:27:17] Okay, so, and another cool thing about this, this is kind of a third reason to use it,
[01:27:21] but you can use, you can use this to have multi-user sessions, and screen.
[01:27:30] Screen is the first thing ever that allowed people to share screen sessions interactively
[01:27:39] where both of them are typing at the same time.
[01:27:41] So you can start up a Tmux or a screen session and somebody else can log into the same system
[01:27:46] and you can allow them to log into the same screen session and you're all sharing a screen
[01:27:51] interactively.
[01:27:51] And that includes all of your windows and panes.
[01:27:54] So that is the first truly collaborative way to do that.
[01:28:00] So, yeah, RDD is probably more safe if you know you're going to be detaching.
[01:28:05] So we're going to do screen-ls to get the name again.
[01:28:11] Screen-...
[01:28:12] Now, if you only have one session, it'll connect to it.
[01:28:16] I remember that, too.
[01:28:18] And let's type ls here.
[01:28:22] If we see how many screens...
[01:28:24] So you see now I have all my screen sessions back.
[01:28:25] All I did was type screen-r because I only had one.
[01:28:29] And it knew which one to do.
[01:28:31] Now, you would need to kind of hunt and peck for the one
[01:28:33] that you exactly want to connect to if you've
[01:28:36] got multiple screen sessions running, which you probably
[01:28:38] wouldn't, or if you wanted to do multi-user
[01:28:40] and you wanted one person to connect to it.
[01:28:43] So now I've got all of these things.
[01:28:46] I can do 0.
[01:28:47] I want to go to 0.
[01:28:48] I want to go back to-- I mean, there's my 1 and my 2.
[01:28:55] Looks like I-- yeah.
[01:28:58] So I've been typing, I've been exiting out of them.
[01:29:00] So they're all there.
[01:29:02] You can actually rename them.
[01:29:05] So I just did a comma there.
[01:29:09] And that gives you this kind of stuff.
[01:29:11] I'll do the question mark.
[01:29:13] All right, so we have paste.
[01:29:16] I told you paste is the right bracket.
[01:29:19] That's how you cut, copy, and paste.
[01:29:24] can detach explicitly. This shows you all of your displays. I don't do that very much.
[01:29:35] Where is it? Where is it? Oh, wow. I have never used that before. Okay. So, I mean,
[01:29:51] can play with this. Fit, flow, focus. Okay, so flow control, that's like locks your terminal up. Don't
[01:29:57] mess with that. Focus, help, history. Don't think you need that. Info. Oh yeah, that's a good one.
[01:30:07] That will tell you what you are set up for. Kill. Okay, so kill will kill your current session.
[01:30:16] So if you do K, it'll say, you really want to kill this window?
[01:30:19] Yes.
[01:30:19] So that closes that window and any process that was running in the window in a hard way.
[01:30:26] So unless you put some sort of job protection on the thing that's running in there, it's
[01:30:32] gone because you just closed the window.
[01:30:34] And it disappears from the windows list.
[01:30:36] So you make a new one, C, and now it'll show up in the window list.
[01:30:40] And we'll do question mark.
[01:30:42] So that's kill.
[01:30:46] Um, last message, license, lock screen.
[01:30:49] I've locked my screen on accident, so it's probably good to know that.
[01:30:53] That will require you to type your system password in order to unlock it.
[01:30:56] Uh, meta.
[01:30:58] So, um, I don't know about that one.
[01:31:04] Wait, is title capital A?
[01:31:06] I didn't realize that.
[01:31:09] Okay, so I definitely have this mapped to something else.
[01:31:16] but in fact, I think mine's comma.
[01:31:18] But you can go down here, you can say something else,
[01:31:21] and then that will show up with a different name there.
[01:31:24] And that is sometimes useful.
[01:31:26] I've never done that in a screen session.
[01:31:28] I do it in TMUX sessions all the time.
[01:31:30] So let's go back here.
[01:31:34] Redisplay it.
[01:31:35] This will clear up your terminal.
[01:31:36] If it's got junk on the terminal,
[01:31:37] it'll display it properly.
[01:31:39] I don't know.
[01:31:42] Okay, so next, yeah, it's N and P, right?
[01:31:46] Yeah, so N and P are frequently encountered
[01:31:51] as previous and next in Unix all over the board
[01:31:56] in terminal sessions.
[01:31:57] They are not similar to Vim bindings,
[01:32:01] but they are very, very common.
[01:32:03] So if I wanted to go left one,
[01:32:05] let's actually add another one.
[01:32:08] So if I want to go from two to one,
[01:32:12] and then zero, it looks like I can do CTRL A, N, and now I'm there. And then I can, oh,
[01:32:17] that went all the way. That went all the way there. What if I do P? And it went all the way
[01:32:25] to the other side. Oh, it's because I went to the next and it round robined around. Okay, I'm wrong.
[01:32:31] N is next, of course, yes. So P goes back, and P goes back again. There we go. And then if you
[01:32:39] And if you go P again, it'll wrap around and go to two.
[01:32:44] So I do that a lot in Tmucs, but I have remapped those to the Vim keys, because I just prefer
[01:32:53] the Vim keys for that.
[01:32:56] But you can make a strong argument not to do that, and just keep the standard screen
[01:33:01] keys.
[01:33:02] Um, uh, and I guess that N tells you what number you are, capital N. This is window two. Okay.
[01:33:10] I didn't know about that. Um, I don't know about these other things. Uh, it used to be,
[01:33:17] there's one that will tell you the dimensions of the screen. Um, oh, that's, that just made another
[01:33:25] one select silence split wait there's split now when did screen get split I must have had it for
[01:33:36] a long time and I didn't know that's a that's a when did screen get split I don't know how to get
[01:33:47] to that pain I know how to do that in teamwork so I don't know how to do it in in screen at all
[01:33:52] can i just say don't do that and and this is something me and the primogen actually strongly
[01:33:58] agree on um it's very rare that you want to have two pains doing things at the same time you just
[01:34:07] have enough room it's almost always better to make a new window and then you work in that window
[01:34:13] not to mention the fact that it really complicates the listing down below right because you know how
[01:34:20] do you show a paint teamux is good at that but still it's always it's just better to navigate
[01:34:25] if you just commit to an entire window and then get good with switching back and forth between
[01:34:29] windows and um it was actually the primogen who said that and i was still in the middle of
[01:34:36] splitting pains up in teamux and i started doing that i'm really glad i did it was vegan bot who
[01:34:40] started using uh w for navigation instead of the numbers uh and and just leaving that off the
[01:34:49] screen. So, you know, those are the people I'm going to credit for influencing my decision. You
[01:34:57] see how it's kind of cramped now? I don't like that at all. And I can't even close out the other
[01:35:02] pane. I'm going to close out my whole screen session. I'm going to close up another one.
[01:35:06] Okay, so, call on to enter direct commands. Yes, you can. Same with, you can do call on to enter
[01:35:13] direct commands if you know the names of these commands down here. And you can do that with
[01:35:19] TeamX. TeamX has probably 200 more commands for all kinds of things. I am looking to see
[01:35:28] if it has one that has the time, which I find useful. Let me show you. I don't even remember
[01:35:36] which one it is i okay so that's i yeah there's the time so i actually kind of find that useful
[01:35:48] sometimes when i'll i'm working on a project sometimes you can cut up over here and then you
[01:35:53] can make this one down here be the time and you can resize it and you can be up here like working
[01:35:59] on stuff and you have the time down there if you if you want um you know it's it's just something
[01:36:06] you can do um what else we got last message info history help hard focus focus i'm trying to figure
[01:36:14] out where it's obviously not t silent split screen reset
[01:36:20] number no next no remove visual bell
[01:36:28] our status always last name show bottom yeah you in screen you can make it there's configurations
[01:36:37] i'm going to let you guys go figure out on your own for putting the status at the bottom so it
[01:36:42] shows all the time i hate that oh there it is it is t okay well how come it's not doing it oh i
[01:36:49] just put it down below it's it's not as it's not nearly as cool there's a time down there if you
[01:36:56] want to see it uh tmux is superior to screen uh i talked about that already jalopy a lot
[01:37:04] and this is getting recorded so you have to go back and watch the bod um i did a whole basis for
[01:37:11] why you would want to use screen instead of tmux all right so you can change your right buffers and
[01:37:16] everything, you're wrapping everything. So there you go. You can learn screen and that will give
[01:37:22] you multiple processes. You can come back and connect to it. And then the next, the version of
[01:37:28] that though, is tmux. So the natural tmux though has, are we on screen still? Yeah, we're in tmux
[01:37:38] inside of screen. That's interesting. Okay, so now let's actually run tmux and you can see the
[01:37:43] differences. And so there you go. So this is all of the options that Tmux has. Okay, and these are
[01:37:58] how they're configured. Many of them are the same, but you can see that Tmux has a pain splitter.
[01:38:08] It has many of the same things.
[01:38:09] So my w, this is my w, right?
[01:38:13] I don't use next.
[01:38:16] Well, I do use next.
[01:38:18] Let's do that.
[01:38:20] So if I were to say, okay, so n goes to the previous and p goes to the same one, same as before.
[01:38:29] If I go to n and you see I'm on, yeah, it does the same thing.
[01:38:34] But I have an additional binding when I do this so that I can go to back and forth between things
[01:38:42] without using N and P. But I am actually in an unconfigured Tmux right now. So it is doing those
[01:38:52] things. Yeah. And I'm kind of screwing up my Tmux session because I'm reattached to that.
[01:39:01] You can actually have two different separate Tmux sessions
[01:39:03] and attach to one separately.
[01:39:05] You can even have Tmux inside of another one.
[01:39:07] You can do a screen inside of a screen.
[01:39:09] And they have the meta key.
[01:39:10] The meta key is the one you press to send the command
[01:39:13] to the nested Tmux.
[01:39:14] At that point, stuff gets very weird.
[01:39:16] So I'm going to leave a conversation about the rest of that
[01:39:22] for another day.
[01:39:23] But if you want to dive into this,
[01:39:26] if you don't want to wait,
[01:39:27] and you want to learn all about Tmux,
[01:39:30] then you can go look in my .files at my tmux directory and you can see my config that's here.
[01:39:38] So it is in config tmux and there's a setup here. This tells you how to set up tmux.
[01:39:47] I have a tmux configuration file that I maintain in here, tmux.conf.
[01:39:59] so this is mine it's copyright free you can use it you can do whatever you want here um but there's
[01:40:06] a very there's a very real justification for all these settings my biggest advantage the biggest
[01:40:10] advantage of using tmux is how configurable it is a lot of doobies when they come to tmux they
[01:40:16] do it because they want something called oh my tmux which allows them to use these exhaustive
[01:40:21] really slow plugins that tmux allows you to use i don't use any of that i think it's a waste of
[01:40:28] time it slows down my tmux screen starts us and everything so i don't use it but my tmux
[01:40:34] configuration has one primary goal make tmux act like screen and that was it so change the default
[01:40:42] meta key to the same as screen turn pane sync on and off and panes are splits so that's splits now
[01:40:49] i change my split key to be the dash and underscore because me mnemonically it's easier for me to
[01:40:56] remember because it's a line. So I do a minus, right? Be very careful when you jump into your
[01:41:03] Tmux stuff because you are permanently impressing into your muscle memory this thing and you're
[01:41:09] going to use it constantly. You're going to use it constantly. So if you get on a system that
[01:41:15] doesn't have your Tmux comp, you're screwed. You're going to have to remember what the leader
[01:41:20] key is and you're going to have to go back to square one. And in my case, the most
[01:41:25] likely a way that that would happen is I would have to only be able to use screen, which is why
[01:41:31] the main, most important commands that I have to do are bound to the same combinations as screen.
[01:41:38] Yeah. What? I mean, a directory mounted over slow of NFS. Yeah. Yeah. Yeah. And there's,
[01:41:51] there's a bunch of things so my status lines are yeah there's just a bunch of stuff here um
[01:41:57] so yeah you got to be careful with tmux because it is so amazing that it's a little bit too amazing
[01:42:04] and then you end up bloating the crap out of it i have a little pomodoro application that
[01:42:09] actually runs in tmux uh down here yeah when when pomo is on right now is my pomo on
[01:42:17] I don't think it's on.
[01:42:20] Give me a second.
[01:42:23] This is all related to the level, I promise.
[01:42:27] Install.
[01:42:29] Where is it?
[01:42:32] I don't know where it is.
[01:42:34] My little pomo timer.
[01:42:36] This is very much something that you can do with Tmux that you might not want to do.
[01:42:41] Latest module, terminal prompts disable.
[01:42:44] Let's see.
[01:42:47] I'll have to fix that.
[01:42:59] Anyway, how about this?
[01:43:02] Pomo is a little application that puts a little tomato
[01:43:08] down in your Tmux window.
[01:43:10] And that's what that config does.
[01:43:13] So, yeah.
[01:43:17] I don't know how deeply you want to go into this.
[01:43:19] I've got to be careful not to.
[01:43:20] I'm actually super proud of my TMUX config, so it's hard for me to shut up about it.
[01:43:25] But this is one of the things you can do.
[01:43:28] So in TMUX, you can actually run a program and have that be in your status line.
[01:43:34] And there's people that put the weather, you know, all kinds of stuff.
[01:43:38] And based on that, there's an entire plugin ecosystem for customizing this.
[01:43:44] and there's entire nerd fonts that have been generated
[01:43:48] so that this stuff looks really cool, right?
[01:43:51] It's got all kinds of fun stuff to show you
[01:43:54] when really you just want all that stuff off the screen.
[01:43:56] You just wanna see how to get
[01:43:57] to the next thing that you're configuring.
[01:44:00] So if you wanna have a lot of fun with this,
[01:44:02] so here's one example.
[01:44:04] I have a window flag set to a bell
[01:44:07] if the bell has gone off in that window.
[01:44:12] So this is extremely useful when I have, you know, an agent running and it's, it needs my attention
[01:44:18] because it just finished a query and I've got five, six agents running at the same time and
[01:44:21] they're not sub agents. They're actually independent agents. And so I need to look at
[01:44:25] my list of windows and I want to see what they're working on, what their status is and whether,
[01:44:30] you know, they have it. Oh, I pushed, I pushed, I pushed uppercase on accent. So, you know,
[01:44:35] that's a very good way to organize your status and everything. And that's, you can set the window
[01:44:43] status. That's what I have here. That's what's going on with this right here. Okay, so we are
[01:44:51] not going to run down how to set up Tmux more than that. The takeaway of this is Tmux is a better
[01:44:58] screen. Somebody in the chat asks, why would I ever use screen? I can just use Tmux. The short
[01:45:04] answer, once again, is Tmux isn't always on the system. Screen almost always is. And the screen
[01:45:11] bindings are valuable to keep in your head to some degree. And it's up to you to decide how much
[01:45:19] you want to default from, you want to change from that. I will be, I will give you a note of caution
[01:45:24] here when you're dealing with Tmux, is that the colors and what type of terminal emulation it does
[01:45:29] gets confused pretty frequently. And so you end up losing millions of colors because it thinks
[01:45:34] it's a vt100 that only has eight colors these are all problems that i've solved in my tmux config
[01:45:41] if you want to just go use it and look at it and if you want to contribute to it please send me an
[01:45:46] issue or something on github on my dot files uh you're welcome to use any of this without any
[01:45:51] attribution just however you want but give me a star on my dot if you want um so so that's that
[01:45:58] let's go out of that. There is one last thing we have to cover. I told you this was going to take a
[01:46:05] long time. So we have to cover non-interactive processes and jobs management. So we covered
[01:46:15] screen, we covered Tmux really briefly, and now we need to cover Unix job control. Okay, so in a
[01:46:24] nutshell bg will show you what commands what jobs have been put in the background fg will bring a
[01:46:34] job to the foreground jobs will show you all of your jobs that are running at all and jobs a job
[01:46:41] is a process that has that is being managed as a job and that and then you have and if you add the
[01:46:49] ansign after any command a space and then an amp and an ansign you'll get that process will run but
[01:46:59] it will run in the background and depending how the program is written it will write it will still
[01:47:08] write to your terminal it will write output to your terminal so in some cases in most cases you'll
[01:47:15] want to redirect the output of that backgrounded job to a file so you can see what's going on
[01:47:20] because you have no way of knowing what's going on until you foreground the thing again. And when
[01:47:26] you do that, it's not going to suddenly buffer up everything that it was writing and show it to you.
[01:47:31] So, and I think, I think that the backgrounding and foregrounding of jobs and all this stuff
[01:47:37] predates screen by a lot. I can't, I don't know that. That's probably an aging question.
[01:47:44] Yeah, what came first?
[01:47:48] FG, BG, or screen?
[01:47:51] I imagine that FG and BG came first.
[01:47:54] FB and GG came first.
[01:47:59] This is from memory, so it is for approximate job control.
[01:48:01] Bill Joy added it to the seashell.
[01:48:03] Interesting.
[01:48:05] It started in the seashell first.
[01:48:07] Wow.
[01:48:07] In 1980.
[01:48:09] That's crazy.
[01:48:13] GNU screen, first release in 1987.
[01:48:15] Wow.
[01:48:18] That's so, there you go.
[01:48:20] That's super interesting.
[01:48:23] I didn't know that history at all.
[01:48:24] Yeah, so BG and FG have been around forever for job control.
[01:48:29] And they were like, we're sick and tired of this.
[01:48:31] We want to have separate screens.
[01:48:34] And then Control-Z.
[01:48:37] So, you know, I'm going to have such a hard time holding back on this.
[01:48:46] So, let's just dive right in and do it, okay?
[01:48:50] Now, you can do all of this from Tmux or Screen.
[01:48:53] It's fine.
[01:48:53] So, I'm actually going to stop this Windows PowerShell.
[01:48:59] This was only to demonstrate Screen.
[01:49:00] So, let's go back to my happy...
[01:49:03] uh, I don't know if you saw that I, I was connected to the same session from two different
[01:49:09] places. And I used to do that. If you go back and watch my early, early videos on YouTube,
[01:49:15] I used to have a retro terminal running that I was controlling from a terminal that I could read
[01:49:21] because I had both of them were sessions. They were both screen set, durable teamwork sessions.
[01:49:26] And the one of them was displaying on the retro terminal and was really hard to read,
[01:49:32] look cool and the one that i was reading was as clear as you're looking at right now and so i
[01:49:38] could use that one and still the the effect was that you could it looked like i was on a 1970s
[01:49:43] ancient vt100 deck terminal or something and you know a lot of people have discovered it since then
[01:49:47] including chris nova who thought it was really cool i i was doing that you can go there's very
[01:49:51] it's one of my very first videos you can go back on youtube and see it um and it might be worth
[01:49:56] doing for fun one day uh but the the the the the fun of that wears off very quickly
[01:50:02] you never want to be staring at that all day it just hurts your eyes so here we are um what
[01:50:11] are our goals again so uh here we go i mean that's why it's a retro terminal we're like
[01:50:20] We already did that.
[01:50:21] We're not doing anything.
[01:50:21] So, the Unix job control.
[01:50:24] So, jobs, bg, fg, and control z.
[01:50:27] All right, so let's do this.
[01:50:32] So, you know, we're going to make one.
[01:50:34] So, if I want to make a process that's running.
[01:50:36] So, first of all, we need to make a process that's running.
[01:50:39] Okay?
[01:50:40] And for this, I'm going to have to simulate this by, I'm going to write, I'm going to
[01:50:43] really quickly write a process.
[01:50:45] tempfoo, and I'm going to say, while true, which is forever,
[01:50:53] do echo 1, echo n plus plus, sleep 1, done.
[01:51:11] All right, so let's do tempfoo.
[01:51:13] whoops, schmox tempfu, that's my own alias, tempfu, I got my shell wrong, I think, is it
[01:51:27] two brackets, of course it is, what do I think, that's, I'm sorry guys, I think the posters
[01:51:35] need to be in there, yeah, I'm just showing you how little I know how to do math, how
[01:51:42] bad my bash skills are. There we go. Okay, so that's running, right? But I want to do something
[01:51:50] else. Now, this is one of those cases where a new pane would be nice, right? I could do a pane. I
[01:51:55] could split it. I could have something else go over here. I could run Neo over here, and like,
[01:52:00] just for fun, right? And I could have that running, and then I could go back over here, and go back
[01:52:06] to this pane, and then go back over to this pane, and do Control-C, which you already know kills
[01:52:11] something control c sends so they would have me just explain control z and call it a day i feel
[01:52:19] like that's it's wrong i think i need to tell you about signals because if you don't understand
[01:52:27] signals you don't understand control z you don't understand control p you know you know you don't
[01:52:32] you don't understand any of it so i'm about to explain to you something called unique signals
[01:52:38] and signaling and inter-process communication, and I'm going to not get deep, deep into how to
[01:52:45] send data between different running processes, which you already know about, but what you really
[01:52:50] need to understand is that all of the processes that are running are designed to do different
[01:52:56] things based on sending them a signal. And so the Unix operating system in general is sending signals
[01:53:04] all the time to each of its processes, and those programs respond differently to those signals
[01:53:11] based on what the signal is and how flexible the use of that signal is. And that's going to become
[01:53:19] important later. So when you send a control C, you're sending an interrupt. It's an interrupt
[01:53:27] signal that has an actual name. So you could say, and by the way, these are all on a man page.
[01:53:34] this is not covered at this level, but they want me to tell you about control Z. And I'm not going
[01:53:39] to tell you about control Z without telling you about the rest. I'm just not. It's just, to me,
[01:53:43] it's irresponsible. So man, man signal, it can do man kill if you want. Wait, what? Oh,
[01:53:50] so man kill. So they told you how to, we've learned a lot about starting up processes,
[01:53:57] right? But we haven't talked at all about how to stop a process. So if you have the process number
[01:54:02] and you have permission you can send a signal to that process using the kill command and i this
[01:54:10] this command is really named wrongly because it doesn't always kill something this is the unix
[01:54:19] command that sends a specific signal to a specific process and by default that signal is sig int
[01:54:29] interrupt. But you can have it send any signal you want. You can have it send any signal you want,
[01:54:36] and it's very common practice to send signals to other processes and have a process send other
[01:54:41] signals as a form of really simple communication. So the default signal for term and for kill is
[01:54:49] term, I'm sorry, sig term. It's not sig int, sorry. Sig term, not int. I'm so sorry about that.
[01:54:56] Use L to list all the available signals.
[01:54:58] We'll do that in just a second.
[01:54:59] Particularly useful signals are hup, int, kill, stop, continue, and 0.
[01:55:02] Alternate signals may be specified in three ways.
[01:55:07] Dash 9, sig kill, dash 9, sig kill, or kill.
[01:55:10] Negative PID numbers must be used.
[01:55:13] Okay, blah, blah.
[01:55:13] So we're going to briefly go through the list of signals that are the most popular.
[01:55:19] And the way to look those up is kill dash L.
[01:55:22] And that'll show you all the signals.
[01:55:25] So I'm going to describe the signals to you,
[01:55:28] but you can also read about the signals
[01:55:30] in the Signal 7 man page.
[01:55:31] So you can do man signal.
[01:55:32] This is the reason this is in Cisco language.
[01:55:37] This is written in C.
[01:55:38] This is an explanation of the signals as are,
[01:55:41] because this is all coming from the operating system.
[01:55:43] Therefore, they are documented in the C libraries of Unix.
[01:55:47] And that's where you can go read extensively about them.
[01:55:52] But kill-L gives you all the different signals,
[01:55:55] which we'll go through now
[01:55:56] and you can ask your agent about or whatever.
[01:55:58] Okay, the most important one is a term,
[01:56:03] SIG term, which I thought CTRL-C sent.
[01:56:07] Did I get that right?
[01:56:12] I think I'm confusing int with term.
[01:56:15] Does CTRL...
[01:56:20] int or term.
[01:56:27] It's sigint?
[01:56:28] It is int, right?
[01:56:29] OK, so you remember the control Z?
[01:56:37] Here we go.
[01:56:37] So control Z is sig stop.
[01:56:40] That means suspend it from operating.
[01:56:48] and there are a couple of these control things that you can hit on accident that will really
[01:56:54] ruin your day and i for more than a decade i would just kill the terminal and restart it so
[01:57:00] pay attention when we go through the signals um we've got the main one sig int control c
[01:57:08] sends a SIG interrupt to the currently running process.
[01:57:14] And that process can be our loop.
[01:57:19] It can be a Go program.
[01:57:23] It can be the running shell.
[01:57:25] And Control-S is the one.
[01:57:29] I already did.
[01:57:31] I already asked you why it's in there.
[01:57:32] So yeah, Brett is actually hinting at Control-S,
[01:57:36] which is the devil.
[01:57:38] So I've seen kids lock their turtles so many times.
[01:57:42] So apparently SIG term,
[01:57:45] when you send a kill signal to something,
[01:57:48] it sends a SIG term,
[01:57:49] which I thought was a SIG int.
[01:57:51] Apparently it's not.
[01:57:52] But if I wanted to send a SIG int,
[01:57:54] I could do it with kill.
[01:57:56] And I could run it and look at the number
[01:57:58] and tell it what signal I want to send it, right?
[01:58:01] So SIG term is the one sent by the kill command.
[01:58:05] SIGINT is what's sent to a process with control C.
[01:58:08] And the only really major other one,
[01:58:15] if a pipe, remember those pipelines?
[01:58:19] If something goes wrong in a pipeline,
[01:58:22] a SIG pipe will be thrown
[01:58:24] because it has to say,
[01:58:26] oh, something from the upstream pipe,
[01:58:29] we haven't done pipes other than more and less,
[01:58:31] piping the output to more or less.
[01:58:32] If the program had a problem,
[01:58:34] it would end with a SIG pipe instead of a SIG int or a SIG term.
[01:58:37] And a SIG alarm is also useful, which we'll talk about later.
[01:58:44] A SIG stop is a Z, control Z.
[01:58:47] And what that does is that stops, it freezes the program.
[01:58:51] It stops it and holds up onto its state so that you can then background it
[01:58:57] and then restart it if you wanted to.
[01:58:59] So that is a regular workflow that people do that I have never done.
[01:59:03] What they do is they take that running program--
[01:59:06] in fact, let's try it.
[01:59:07] I'm going to try to get good with this, OK?
[01:59:10] They'll take that running program--
[01:59:13] let's do it.
[01:59:13] Let's do my term foo--
[01:59:16] temp foo.
[01:59:17] They'll take that running program, and they'll instead--
[01:59:19] like, if I do a Control-C, it stops it, right?
[01:59:22] That sends a Control-C, which is a sig int.
[01:59:25] And my program, by default, interprets that as a terminate,
[01:59:30] which all programs do, all shell programs
[01:59:32] that by default. Yeah, there's lots of fun, fun things to do with different
[01:59:38] signals, which I will get into at the very end here. So we're gonna run it
[01:59:42] again, but this time I'm gonna do a Z. So I do a control Z and that stops the
[01:59:48] running process and it sticks it in the background. So if I type jobs, you see
[01:59:52] that I have a stop job in the background. Jobs have numbers that are different
[01:59:56] than their process ID numbers.
[01:59:58] But they still have process IDs.
[02:00:00] So-- oh, I guess not.
[02:00:05] What is it, AUX?
[02:00:09] I don't remember, guys.
[02:00:11] What am I doing wrong?
[02:00:12] It must not have that in the--
[02:00:17] how could you list process stuff?
[02:00:25] I think you can, but anyway, there's something in there
[02:00:32] that I can't make sense of.
[02:00:34] I don't know.
[02:00:35] So here's all of them.
[02:00:36] I'm going to BS3 is faster.
[02:00:41] Bash sleep.
[02:00:46] Oh, there it is.
[02:00:47] Oh, so it's just a bash process.
[02:00:50] Interesting.
[02:00:54] It didn't have a name on it or anything.
[02:00:56] Yeah.
[02:00:59] Why is it six star, though?
[02:01:02] What's that about?
[02:01:03] That's what I was saying.
[02:01:05] This is stuff I normally don't use.
[02:01:07] I was just trying to find the process to show you.
[02:01:11] But we see that there's a running job there, right?
[02:01:15] Now, that job is not advancing at all.
[02:01:18] And I can actually bring it to the foreground with FG.
[02:01:20] And now it'll just keep running, just like before.
[02:01:23] I can stop it again, Control-Z, and foreground it, and it'll pick up a 10, and I can Control-Z it again.
[02:01:30] But here's the problem.
[02:01:32] What if I wanted to run in the background?
[02:01:35] We'll give the PID.
[02:01:38] Okay.
[02:01:39] I want to get it from the background.
[02:01:41] Is it jobs-l?
[02:01:44] I did not know that.
[02:01:45] There we go.
[02:01:47] So there's the process.
[02:01:47] That's what I was looking for.
[02:01:48] I was trying to grab that out of the PS output like an idiot.
[02:01:51] That's much better.
[02:01:52] Thank you for that.
[02:01:53] So that's the process ID.
[02:01:57] And if we were to look for the process ID in the job tree,
[02:01:59] that's what we would see.
[02:02:02] And you can see that it's not doing anything.
[02:02:03] And if you were to trace the job, which is another reason
[02:02:06] to know the PID, especially as a hacker,
[02:02:08] if you want to see what that thing is actually doing,
[02:02:11] you can trace it.
[02:02:12] You can trace it and watch what it's doing.
[02:02:14] In fact, it might be fun to do that right now.
[02:02:18] Is it trace or is it trust?
[02:02:20] Guys, what does the name of it change to?
[02:02:23] When S-Trace is not found, did you mean S-Trace?
[02:02:26] What is the modern EQUIV of S-Trace?
[02:02:32] Is it still S-Trace?
[02:02:35] Is it still S-Trace-B?
[02:02:38] Brad, I think that might be old, though.
[02:02:40] I think you're old like me.
[02:02:42] Is it BSD that has S-Trace?
[02:02:46] S-Trace is BSD.
[02:02:48] Okay, I'm confused.
[02:02:50] um so it's still s trace on on here okay uh which s trace do i have it on here
[02:02:57] i don't um
[02:03:01] uh i'm gonna start my agent doing something really quick guys
[02:03:07] um wait what's going on here
[02:03:20] Why is it doing that? What have I done? What have I done? I broke my select pane
[02:03:32] somehow. I did. I definitely broke something. Oh, I turned caps on again. Gosh
[02:03:44] damn it. You know how many times I've done that? Because you can't tell when
[02:03:49] you hit the caps lock. I hit caps lock on that. I need to install it. It's probably an extra thing
[02:03:56] that I don't want, but S-Trust is, I mean, there are other tools that will do S-Trust better,
[02:04:02] but S-Trust is the one that's everywhere, everywhere. So yeah. Yeah. Okay. So
[02:04:12] So I was going to add this as something that I want to install.
[02:04:23] But it goes in pretty quickly.
[02:04:27] So I do think it's going to be kind of fun to show you.
[02:04:33] So if you go over here, so we can strace the PID
[02:04:40] and call it 322880.
[02:04:45] And we got that PID with jobs-l.
[02:04:48] So now you can see--
[02:04:51] oh, wait.
[02:04:52] We have to do this as root because we're
[02:04:54] looking at other processes.
[02:04:55] So sudo strace p.
[02:05:00] OK, so you see how-- this is really cool.
[02:05:03] in fact this is one of the best ways to see what a program is actually doing i cannot tell you
[02:05:10] how many times a program has been just sitting there and i had no idea it was waiting on file
[02:05:17] system io but you can tell because you can read what's going on in the s trace watch what happens
[02:05:23] when i restart it so now i'm going to restart that guy um and let's let's give it more room to see
[02:05:29] because we're going to, over here we don't need a lot of room. I'm resizing the pane in Tmux.
[02:05:35] All right, so now we're going to clear this screen, and we're going to do foreground.
[02:05:42] Now foreground is running, and you can see every one of the processes is running, and all of this
[02:05:48] stuff is written in sudo C code. These are all sys commands that are happening at the OS level.
[02:05:59] it's sending different things uh sig proc mask set mask block child and you know lots of fancy
[02:06:06] stuff that you could like read about all of these things are stuff that you can read about by the
[02:06:10] way in the man pages if you care to understand the os at that level um you know and if you're
[02:06:19] a hacker you should so okay so i control c in my program at that point so i killed it so we have
[02:06:25] to start it over again. So I'm going to go back and run it. Where is it? Okay. Here we go. It's
[02:06:32] counting. Let's go back and trust it over here. I'm sorry. Trace it. And oh, we have a new process
[02:06:40] ID. So I have to figure out what process ID that is. So let's do that. Let's suspend it or stop it.
[02:06:46] Z to stop it. And then we'll do jobs-l to see what ID it is. We'll go over here. We'll trace
[02:06:52] three four uh two nine seven and that will you'll see the process is stopped and then we'll foreground
[02:07:02] it and run it again okay there's all of our stuff and we can let that run and we can say well what
[02:07:07] is that command about and then we can man rt sig proc mask and that will give us the system calls
[02:07:16] man page entry of c code for the exact thing that is happening and this i can't tell you how cool
[02:07:26] this is um yeah if you want to see what config files something is checking right right right
[02:07:34] um if you want to see any kind of system io and if you suspect something is a rat's nest or it's
[02:07:42] ventrojant you can watch what it's doing if it's trying to phone home on the network you can trace
[02:07:48] it and you can see it attempting to reach out to the internet you don't have to set up a some sort
[02:07:54] of proxy ip thing you can sit there and watch every single thing that program does at the lowest level
[02:08:02] as a syscall and so you know i know today's um activity was more simple than this but to me you
[02:08:11] can't talk about processes without talking about this, especially in the context of cybersecurity
[02:08:16] hacking. Because the best way for you to understand what's happening is to look at this. In fact,
[02:08:21] there's a video on my former Skillstack webpage, my Twitter account, of somebody in a cybersecurity
[02:08:29] camp who was watching a nefarious program that had broken into our honeypot. And we were S-tracing
[02:08:40] the program to see exactly what it did and it showed it was really fun to watch because it would
[02:08:47] show that it would it would it would uncompress this rat's nest it would do something and then
[02:08:53] it would delete the whole rat's nest again and then it would phone home and then i mean it would
[02:08:57] phone home and then it would delete the rat's nest and we could see from the running process
[02:09:01] that it was it was unpacking something doing a bunch of shit and then and then cleaning its tracks
[02:09:07] after it reported up and we could tell everything that it was doing by just watching the s-trace
[02:09:12] and thank you for the follow so it was really really fun to see that happening in real time
[02:09:19] but you can start with that it's not just for hacking you can use this technique to understand
[02:09:26] what software is doing particularly when software is blocking so let me let me let me show you an
[02:09:31] example of this, right? So let's say, let's do this one last thing. If you go here and you want
[02:09:38] to say, let's make another program here. I'm going to zoom out on this. So I'm zooming. That's
[02:09:45] the Z command in Tmux because I want it. So I still have the windows there, but now that one's
[02:09:50] just zoomed out. So I want to change my program. I know I need to hydrate. I haven't hydrated for
[02:09:59] long time hmm so here's our little loop that we were running you're like why aren't you okay well
[02:10:09] let's let's it's not pretty so let's do bin bash uh is there a bin bash i don't i don't care about
[02:10:18] nv on this all right so we'll comment that out for now and now we can do uh let's do something
[02:10:29] else. Let's say, let's say, read from temp bar. It's going to say there is no temp bar. Oh wait,
[02:10:45] we need dash r. That little thing that it showed me, that's my shell checker running in real time.
[02:10:54] i'll show you how to configure that so we can run that
[02:10:58] it's a bar oh the top bar is not a valid identifier whoopsie um oh what am i talking about uh
[02:11:11] read line from bar line appears unused okay echo line double quote okay fine it knows i'm writing
[02:11:22] a bash code. It makes me write it right. All right. My program's broken. It's not doing anything.
[02:11:31] What's going on? Well, let's do this. Let's background it. So I'm going to control Z it
[02:11:39] because I don't want to kill it. I don't want to kill it. I still want it to be there later.
[02:11:43] But in order to do that, I have to do that to get the process ID. I can do jobs dash L,
[02:11:48] And then I can foreground it again.
[02:11:50] So it's 34940.
[02:11:51] Okay, foreground it again.
[02:11:53] And then in another window, I kind of want to rotate.
[02:12:02] Is it in?
[02:12:04] No.
[02:12:06] I don't remember how to rotate it over.
[02:12:11] Okay, so here's our stuff running over here.
[02:12:15] I want to, here, I forget.
[02:12:18] I want to do this instead.
[02:12:19] It's easier to read.
[02:12:20] Actually, no.
[02:12:22] I want to do this.
[02:12:23] Okay, so it's running in this window.
[02:12:26] Let's actually open up a new window.
[02:12:31] You can't really tell, but here's the window here.
[02:12:35] All right, so we're going to run our strace.
[02:12:39] strace-p349.
[02:12:45] Oh, wait, let me show you something.
[02:12:46] I'm going to cut and paste with Tmux.
[02:12:48] So I'm going to go up here, and I'm going to go over here, and then I'm going to go down
[02:12:57] here, and I'm going to do paste, and I'm going to paste it.
[02:13:00] Let's see.
[02:13:02] So there we go.
[02:13:03] We've got strace operation not permitted, so I need a root on this.
[02:13:08] All right.
[02:13:11] So it says, look at that.
[02:13:13] What's it waiting on?
[02:13:16] It's waiting to read from zero.
[02:13:21] We already covered this in a different video.
[02:13:24] What is file descriptor zero?
[02:13:27] So it's trying to read from something that doesn't exist.
[02:13:42] So I'm wondering why my program's not working, right?
[02:13:46] Because the thing doesn't exist.
[02:13:48] So I can actually mess with this.
[02:13:52] Okay.
[02:13:54] Process.
[02:13:55] All right.
[02:13:59] That's interesting.
[02:14:01] Okay, so it finally output the buffer.
[02:14:06] So it's trying to read zero.
[02:14:09] Zero is not the file descriptor.
[02:14:11] I don't remember what read is.
[02:14:12] Let's go read it.
[02:14:13] Man read.
[02:14:15] OK, so this is reading from the file descriptor.
[02:14:17] OK, so it says, read zero bytes from blah, blah, blah.
[02:14:22] Read attempts to read the counted bytes from a file descriptor
[02:14:24] into the buffer starting at the buffer.
[02:14:27] If it's zero, I think it reads until-- if the count is zero,
[02:14:29] read may detect errors.
[02:14:30] And in the absence of errors, it just keeps reading.
[02:14:32] I'm pretty sure that's what it does.
[02:14:35] But again, that's why you have to be able to read C code,
[02:14:38] even if you don't think you have to.
[02:14:39] So there are at least the descriptions of what's going on.
[02:14:44] And the file isn't there.
[02:14:47] Now, I'm pretty sure that if I make the file exist,
[02:14:52] echo something to temp bar, that it will still fail.
[02:14:58] Because it's still trying to read it, and it's not there.
[02:15:02] Now, I'm pretty sure that I can send it a hub signal
[02:15:05] and cause it to redo it.
[02:15:06] But I don't know.
[02:15:08] Let me try.
[02:15:09] kill-hub to--
[02:15:19] I can either job1, I think.
[02:15:24] No, I think it's a different scale.
[02:15:28] 34940.
[02:15:34] All right, so I sent a hangup, and the default behavior
[02:15:38] for a hangup is to die.
[02:15:40] Killed by a Sighhub, and it tells you exactly what happened.
[02:15:45] But let's try it now that the program has something to read.
[02:15:50] Let's run the same program.
[02:15:53] And apparently, it's not--
[02:15:55] read dash line-- oh, echo line from temp bar.
[02:15:59] It should be fine.
[02:16:05] Is it because bar doesn't have a line return in it after?
[02:16:08] Oh, that's why.
[02:16:09] I think that's the reason.
[02:16:12] Nope, it's not working.
[02:16:17] Hmm, I'm doing a debug here.
[02:16:19] Anybody have any ideas?
[02:16:21] Did I have it in the opposite order?
[02:16:22] Oh, I hope I don't.
[02:16:25] Yeah, I think I do.
[02:16:26] Help read.
[02:16:35] Yeah, I think I have it in the wrong order.
[02:16:37] I'm sorry, I did that too fast.
[02:16:38] I file descriptor.
[02:16:43] Name reads the line from the standard input and splits it into fields.
[02:16:49] Yeah, I don't know why I thought it would read from a file.
[02:16:52] You have to redirect, of course, Robert.
[02:16:55] So it's trying to read from both of those files, and there's no file name line.
[02:16:59] So, line from temp bar.
[02:17:14] I don't know why I did that so wrongly.
[02:17:18] There we go.
[02:17:19] So, but if there wasn't a file there, I think it would just fail, actually.
[02:17:25] But let's do that.
[02:17:29] I'm trying to make it a situation where a thing is blocking on file.io, which is really, really
[02:17:34] common. And so it says the file's not there. It just, it executes, it dies. And we don't even get
[02:17:41] to see the trace at all because it just dies right away. But it's very common to see a running
[02:17:47] process waiting on IO, input and output, waiting on a file input, waiting on a network connection,
[02:17:54] waiting on a fin wait, waiting on whatever.
[02:17:57] And the way to see that is to run strace against the process.
[02:18:01] And if you want to get the process ID, you can do that.
[02:18:04] OK, so we've learned how to foreground and background things.
[02:18:06] The one thing we still haven't shown
[02:18:08] is how to run something in the background.
[02:18:11] And we are going to do that now.
[02:18:13] So I mean, we showed you how to background it with Control-Z.
[02:18:19] Before we leave the signal thing, though,
[02:18:22] There's one last command.
[02:18:23] I really, really want to show you.
[02:18:27] Oh, you got one for netcat?
[02:18:29] Yeah, that's a good one.
[02:18:30] Yeah, strace-fnc-lp port 1234.
[02:18:38] Waiting around on that.
[02:18:39] Yeah.
[02:18:40] And then you can connect from another window.
[02:18:42] That would be a really good idea.
[02:18:44] Well, that's funny, because that's
[02:18:45] exactly what we have to do to finish this WarGames level bread.
[02:18:49] So let's definitely do that when we get to that, which is coming up in a second.
[02:18:53] I do want to explain the problem of, what level are we on, 21?
[02:19:00] I don't know, we're on 21.
[02:19:03] I want to explain the problem with Control-S now.
[02:19:09] So my .files have basically made my interactive sessions immune from this problem.
[02:19:18] after more than 25, 30 years of being just baffled by this problem.
[02:19:26] And before I get into it, I want to show you what's happening,
[02:19:31] and I'm going to explain to you how to fix it,
[02:19:32] and I'm going to tell you why it's happening,
[02:19:35] and you'll understand the terminal better than 99% of people in the world.
[02:19:40] So what happens when we do our program again?
[02:19:45] Let's go back to my TempFu program.
[02:19:48] And we're going to re-enable this other one here.
[02:19:51] We don't need this anymore.
[02:19:53] So I'm going to run Temfu, and it's just going to sit here and count, right?
[02:19:58] And let's say that you're doing a bunch of stuff, and you're activating your panes,
[02:20:02] and you're in Control-C, and blah, blah, blah, and accidentally do this.
[02:20:06] I can't even do it anymore because mine's been disabled.
[02:20:11] I need to re-enable it.
[02:20:16] Actually, I need to log in to something without my bash RC.
[02:20:19] Yeah.
[02:20:22] How can I do that?
[02:20:24] I bypass, I could log in to PSH or something.
[02:20:28] I mean, my ZShell is even going to read my bash RC, isn't it?
[02:20:34] Is there ZShell over here already?
[02:20:36] Okay, I'm going to install ZShell, which I don't have configured at all,
[02:20:41] and that'll cover it, I think.
[02:20:46] It might not, though, because it might have happened.
[02:20:48] The Teamworks is running under Teamworks, and I think the command is already there.
[02:20:51] The stty is already there.
[02:20:52] Switch stty and then switch back to bash.
[02:20:55] Yeah, I think you can accomplish this by putting another shell in.
[02:21:00] I mean, it's a long way of doing it, because what I needed to do is to not load my login shell.
[02:21:06] Actually, I think, well, no, because if I do exec bash, it's going to adopt everything that came from the parent.
[02:21:12] Let me try.
[02:21:14] Exit bash.
[02:21:15] Oh, it doesn't do it.
[02:21:25] It doesn't block it.
[02:21:26] Yeah.
[02:21:30] I'm going to put zshell.
[02:21:34] I think zshell doesn't see my config, so I think it'll work.
[02:21:37] I normally don't install zshell.
[02:21:41] I don't use zshell, but a lot of people do.
[02:21:43] It's the default on Mac.
[02:21:44] So I think it's a way to do this.
[02:21:48] I don't think running it under here
[02:21:51] is going to work, though,
[02:21:52] because it's going to be a subshell.
[02:21:53] So I actually have to run a different...
[02:21:55] No, I love backseating.
[02:21:58] So let's do a terminal here,
[02:22:02] and then let's do...
[02:22:05] Z this stage.
[02:22:09] Is that even a thing?
[02:22:10] No.
[02:22:11] Yeah, well, here's the problem.
[02:22:14] When I load bash, it's going to lose these automatically.
[02:22:18] Yeah.
[02:22:19] Yeah.
[02:22:23] Because that's my default shell every time.
[02:22:26] Everything is going to have bash.rc from that point on,
[02:22:28] which is going to fix the TTY problem.
[02:22:30] There's no way for me to get around this
[02:22:31] unless I start an entirely SSH lesson.
[02:22:34] OK, I know.
[02:22:36] I know.
[02:22:36] Let's try a remote bandit connection
[02:22:40] and see if that breaks.
[02:22:44] Let's try that.
[02:22:45] I'm bad at 20 level.
[02:22:50] Where's my passwords?
[02:22:53] Where's my passwords?
[02:22:56] Did I close them?
[02:22:57] Where's my bad at passwords?
[02:23:10] Oh, is it in here?
[02:23:11] Damn, I must have really killed it.
[02:23:16] Wait, wait, wait, wait, wait.
[02:23:20] It's on the same screen.
[02:23:21] I don't care.
[02:23:23] I'm kind of in a hurry.
[02:23:24] Wrong.
[02:23:31] Enter the correct current password.
[02:23:32] Enter is right there.
[02:23:33] Password.
[02:23:34] Again, these passwords are totally okay to display.
[02:23:40] I don't know if that's the 21.
[02:23:42] It might be a different one.
[02:23:42] Wrong, please.
[02:23:47] It's only for professors.
[02:23:51] OK, there we are.
[02:23:53] What I was going to show you is this.
[02:23:55] So let's make the same program.
[02:23:58] So I'm actually going to copy the program using this,
[02:24:05] using tmuc copy and paste, which uses Vim navigation.
[02:24:12] And I'm going to write that into a temp rbxrob.
[02:24:17] Is that a thing?
[02:24:19] Nope.
[02:24:20] It's director, make, make, uh, zero dash, make temp dash d, temp, temp dot w, cd temp, temp dot w nine, oopsie, uh, w nine, whatever, please complete, god, you're going to make me type all that shit, k, j, h, k, i, r, f, q,
[02:24:49] All right, temp foo.
[02:24:51] All right, so schmachs mod plus slash foo.
[02:24:58] All right, so now I'm going to try to close it down.
[02:25:06] And we're going to do control S.
[02:25:13] It's still not doing it.
[02:25:18] that's actually super cool i really love that because that that means that i've really made
[02:25:28] my sessions immune from having the tty suspend um normally what that does my friends is it stops
[02:25:37] the output and um i'm having a hard time showing you this because even though my terminals are
[02:25:47] registering remotely, it's not showing up.
[02:25:52] Let me see if my agent has some input on this.
[02:25:55] How can I turn on Control+S again to demonstrate
[02:26:05] why it is so bad?
[02:26:08] Yeah.
[02:26:17] Control-S to terminal appears to freeze.
[02:26:19] Control-Q to resume it.
[02:26:22] Remember that whole thing about Control-Z?
[02:26:25] This is actually one of the reasons
[02:26:26] that I recommend people not use nano initially,
[02:26:28] because nano encourages you to experiment
[02:26:31] with different control commands, same with Emacs.
[02:26:34] And I have seen more than a dozen times,
[02:26:38] when I'm teaching particularly young people,
[02:26:40] accidentally hit Control-S while they're experimenting.
[02:26:45] So they'll do Control-S because they think it's going to save their work
[02:26:48] and end up suspending their terminal and losing everything.
[02:26:51] And I really want to stress this.
[02:26:56] So this is one of the reasons I like VI so much
[02:26:58] over all of the things that use Control characters for different things.
[02:27:02] A demo that makes the problem visible.
[02:27:04] Set to the IXON sequence 1 to 1000.
[02:27:07] Press Control-S while it scrolls.
[02:27:09] Then, yeah.
[02:27:10] Whoa, I didn't know I could do sequence 1 to 1000.
[02:27:12] That's a much faster way to do it than my way.
[02:27:15] um so i x on okay so let's do that let's try that um so s tty i x on so this this tty is your
[02:27:25] terminal and we're going to talk about that in a second so so now i'm going to run tempfu
[02:27:31] and now when i do uh s it freezes okay that's what i wanted to show you
[02:27:38] when you freeze your terminal you're like typing all kinds of stuff and everything right you're
[02:27:43] what's going on oh no here's what's happening anybody want to guess what's happening it's still
[02:27:51] running it's still running you just can't see it you have told your terminal to suspend output
[02:28:00] and suspend means suspend the output not the program control z stops the program and then
[02:28:09] you can put it in the background of the foreground and run it again. Control S, which looks like
[02:28:15] Z, does not stop the program. It's still running. Watch, I'll prove it. Because if you do Control
[02:28:22] Q, everything that you typed is still there. Now, interestingly, that looks like it did suspend
[02:28:32] in the program?
[02:28:33] No, I'm really curious.
[02:28:39] So it definitely suspends the output of the terminal.
[02:28:43] Does it stop the program as well?
[02:28:49] We're going to find out.
[02:28:49] Let's do Control Q. Oh my god, it picked up where it left off.
[02:28:53] Interesting.
[02:29:00] OK, so I was wrong.
[02:29:02] I was wrong.
[02:29:06] I'll tell you what it will do, though.
[02:29:08] So, like, if you print out a really, really, really, really large number, right?
[02:29:15] It can have already sent that entirely huge buffer.
[02:29:24] So, let me see if I can break my terminal.
[02:29:28] So I'm going to cat dev-- this is really bad.
[02:29:36] Don't do this.
[02:29:37] This is probably going to break my terminal.
[02:29:42] This is just catting dev random, which generates random stuff.
[02:29:52] Now, if I wanted to stop it from doing that, I could do Control S.
[02:29:57] Now, the command has been suspended, but the whole point of it is that it will continue
[02:30:04] to...
[02:30:04] This file has no end because it's not a real file.
[02:30:08] It's as if you catted this big-ass file and it just keeps running.
[02:30:12] But you want it to suspend the output temporarily.
[02:30:14] If I wanted to say I want to have the terminal print out the rest of the output, it'll still
[02:30:19] keep putting out more output.
[02:30:21] So today I did learn, now control C obviously kills the terminal, and I have a really, really
[02:30:29] good terminal application, so it was able to survive that.
[02:30:32] A lot of terminals would not survive that.
[02:30:33] They would completely go nuts, because it's trying to print binary data to the screen,
[02:30:40] to terminal.
[02:30:41] The point is, is that control S suspends terminal output, and today I learned it also suspends
[02:30:50] the program.
[02:30:51] So it's the same as doing control Z, except for it also works when there's just a lot of terminal output that is still going to come at you.
[02:31:01] And this is important because the reason this was created, and this leads into the inevitable conversation about where terminals come from, which I have to have with you.
[02:31:14] And I know we've only got to go through one level, but I'm basically giving you the entire Unix thing here.
[02:31:20] so once upon a time and i'm going to end with this today once upon a time there was uh terminals
[02:31:27] uh original unix terminals
[02:31:31] and a lot of you're not going to care about this you're going to say how do i hack it well tough
[02:31:41] you can skip it so the original unix terminals uh and there's a lot of old farts in my stream
[02:31:50] that are going to have a lot of fun with this. So this is a VT100. This is the very first deck.
[02:31:56] And there are a lot of really fascinating things about this particular computer.
[02:32:00] And the digital VT100. You're going to see VT100 emulation everywhere. This became
[02:32:07] the standard terminal emulator. But you can't really understand terminals without understanding
[02:32:12] where they came from. And I already talked about this on the first save, and I'm going to keep
[02:32:15] talking about it today because now it's really important. First of all, I want you to notice
[02:32:20] something on the the the command down here so you see where the shift key is you see where
[02:32:26] the caps lock key is you see the control keys over here you see that the tab key was in a totally
[02:32:30] different position and escape was up pretty high there are terminals that have escape way lower
[02:32:38] and caps link was not a caps lock was non-existent if you go back far enough um and so a lot of the
[02:32:45] key placement, you know, is up for debate about when people remap stuff. By the way, if you want
[02:32:51] to use a retro term, there's a retro terminal emulator, which is really fun. You'll be really
[02:33:00] cool for like two days. You can go create a retro terminal emulator and it will actually run using
[02:33:06] your terminal and it will give you all the crap that we had to live through. I don't recommend it,
[02:33:12] But it is pretty damn cool.
[02:33:13] Is it down to
[02:33:15] studio apt install? Please tell me it's not.
[02:33:17] Oh god, we gotta do it.
[02:33:19] We gotta do it.
[02:33:21] They actually have it down to a...
[02:33:26] It didn't used to be.
[02:33:27] Yeah.
[02:33:34] Yeah.
[02:33:39] I'm a little bit
[02:33:40] distracted here, but I'm sure some of you
[02:33:42] want to do this. Bring back the night
[02:33:44] is interterm log. If you look at my, I
[02:33:46] posted about this in 2013.
[02:33:48] So,
[02:33:50] cool retro
[02:33:52] term. Okay, here we go.
[02:33:54] Oh, hey, look, it's literally an X version
[02:33:56] of the cool retro term.
[02:33:57] I kind of like that it's being
[02:34:00] run from here.
[02:34:02] You want the
[02:34:04] green screen version? Which one do you want?
[02:34:06] Profiles,
[02:34:08] view settings,
[02:34:10] terminal effects, we need brightness, we need frame size, it's got to be way higher.
[02:34:16] We need, I need to make the size bigger. Where's the fonts?
[02:34:22] I need to make the fonts bigger. Scaling, there we go. Yeah, 245.
[02:34:31] So, I don't know why you would do this to yourself, but you can.
[02:34:40] there's a green screen here
[02:34:47] if you want green it's here
[02:34:48] where is it monochrome green
[02:34:51] there you go
[02:34:53] there's your fishies on a green screen
[02:34:57] welcome to the 90s
[02:35:01] the dream of the 90s
[02:35:03] there you go
[02:35:07] you can do cow say
[02:35:08] Ooh, I wonder what Neo looks like.
[02:35:10] There you go.
[02:35:11] Bazinga.
[02:35:16] Why are you even using this ring turn on?
[02:35:21] Yeah, I wonder what Sunrise does.
[02:35:25] Is it set?
[02:35:26] Oh, no, no, no.
[02:35:29] It's, uh...
[02:35:31] I know, it's not.
[02:35:34] I forget the name of it.
[02:35:35] I can't remember.
[02:35:37] Anyway, there's green.
[02:35:40] There's like, oh, God.
[02:35:41] What is that?
[02:35:44] CRT candy.
[02:35:48] Absolutely.
[02:35:49] Why would you force yourself to look at that all day?
[02:35:52] I don't know.
[02:35:53] Original DOS.
[02:35:56] Futuristic.
[02:35:58] Oh, yeah.
[02:35:58] Do you remember them when they went to line art now?
[02:36:01] This is actually kind of cool.
[02:36:07] we did we definitely did yeah i know there's like a million things you can change here you
[02:36:13] can change the opacity you can change it's actually kind of fun but no just say no just
[02:36:21] say no friends anyway so all right back to the story so terminal emulators um became a thing
[02:36:31] well why are they terminal emulators and i did talk about this on the first day but i have to
[02:36:35] to come back to it now, because now we're talking
[02:36:37] about control sequences.
[02:36:38] And I skipped over all of this the first time.
[02:36:41] But Control-S, you can't understand Control-S interrupt
[02:36:45] and those things until we talk about this.
[02:36:49] So this is actually not the first version of Unix.
[02:36:52] The very first vernix of Unix had a teletype machine.
[02:36:56] So if you search for a Unix, original Unix teletype,
[02:37:02] before this, the only thing that existed were punch cards.
[02:37:08] And that's, I mean, we're going back a long ways.
[02:37:13] This is why Unix is so important.
[02:37:15] Because the original version of Unix ran on something like this.
[02:37:26] there was no terminal there was no screen at all it was just a teletype machine and people would
[02:37:37] type in commands and they would print they would literally print it was probably video of it
[02:37:42] someplace they would type in commands and they would print while they were typing on the paper
[02:37:48] on the paper they would watch it printing on the paper and then the paper uh and then the program
[02:37:55] would do something and then it would print something out and if you go back long enough
[02:37:59] if you see some of these movies that emulate the 70s you'll see them you know ripping off streets
[02:38:06] of paper all the time because that's how they communicated with the computer um see here we go
[02:38:11] is that a deck i think it is oh it's the altar yeah look at that it's an altar this is really
[02:38:19] cool. The ASR 33 was an affordable terminal for an Altair 8800. If you are into retrocomputing,
[02:38:28] and Brian Cantrell from Giant, he's like really into retrocomputing. This is like,
[02:38:33] this is porn to a retrocomputer guy. This is an Altair 8800. It's one of the very first. In fact,
[02:38:42] I think it is the first personal computer available ever. And all it did was had things
[02:38:49] that you could flip, you could program, you had to program it, you had to program it in binary
[02:38:53] and assembly, and you'd have to change the little things, you push them up and down,
[02:38:58] and there you get your thing, and it would, it would put the output to the, to the teletype
[02:39:02] machine, and then later on, they made it so that you could actually type in commands and watch them
[02:39:08] print on the screen, and every time you type that command, it would, that letter that you typed
[02:39:14] would be, instead of flipping the switches, it would send that letter to the computer and then
[02:39:21] it would add it to memory and then it would add the next one to memory and then add the next one
[02:39:24] to memory. We're talking about programs that took, you know, weeks to write and they would do this,
[02:39:31] but this was still better than punch cards because before this, they had to do punch cards. They had
[02:39:37] to make a punch card for every single byte. Every single eight bit byte had to be on a punch card
[02:39:42] and it had to be loaded in and read and you had to set your cards at the outside of the room and
[02:39:49] you weren't allowed to run the program. It took an operator wearing a white coat who would take
[02:39:54] your cards and load those cards into the computer and it would shift through them and it would enter
[02:39:59] in those commands for you, which is just really, really cool. And you don't have to be an old fart
[02:40:04] to appreciate this stuff. It's actually really interesting where it came from, particularly if
[02:40:07] you want to get into assembly and you want to get into low level embedded programming and all that
[02:40:11] stuff, which I do. And you've dropped many, many decks of those kind of cards. Paper stopping the
[02:40:19] teletype bell ring, ringing a key story in the Andromeda's train was funny. Yeah. So you can't
[02:40:28] understand the terminal and the control sequences, the interrupts and all the stuff that we've just
[02:40:33] talked about, unless you understand this. This is why I'm going here. You can't understand any of
[02:40:40] that in the context of modern computing until you understand that the existing tty devices which
[02:40:47] stands for teletype came from this and they are still prevalent at the core of everything that
[02:40:55] happens and it will always be prevalent every time i see a star trek where i see another race
[02:41:02] interacting with their computer i always wonder what was the origin of their computing like did
[02:41:10] did it come from a teletype as well? I mean, how did their computing evolve? Because what pieces
[02:41:15] of the evolution and the genetic sequence of how their modern computing came to be,
[02:41:19] what pieces of that are left behind, right? And there are tons of pieces of this evolution that
[02:41:26] are left behind that give their signs all the time. And guess what? Control S is one of them.
[02:41:33] The reason that suspend exists is because if they accidentally ran out of paper, they
[02:41:43] couldn't see what was printed.
[02:41:44] So let's say that they spent forever putting a whole program into their computer and then
[02:41:49] they would run it and it would start, it would spread out all of its stuff.
[02:41:53] Let's say they put in some really complex accounting thing, which was common back then.
[02:41:57] It would be printing out the spreadsheets of this critical data, right?
[02:42:01] And they would run out of paper or something on accident.
[02:42:03] or something would get jammed like like the paper would get jammed and it couldn't output anything
[02:42:07] guess what that program is still running and they'd have to restart it again it would cost
[02:42:11] thousands of dollars to restart the program to run again so things like suspend exists so they
[02:42:17] can do control s and that would suspend the terminal output that meant that the terminal
[02:42:22] would stop the program would still be there and everything would still be there but it still
[02:42:27] wouldn't be able to print to the screen. So they could buy themselves some time to fix their
[02:42:34] screen, their screen being a roll of paper, and they could get the printer ink, they could change
[02:42:38] the ink or whatever they needed to do, and then they could do control Q on the keyboard, and that
[02:42:44] would resume output. It would resume the output again, and it would start printing again. So the
[02:42:51] next time that you accidentally, now you won't, by the way, if you set stty-ixon in your shell
[02:43:00] profile when you log in, you'll never have this problem. But if you don't do that, you will have
[02:43:05] this problem. You will say, where's my other one? I'm trying to figure out which one I have.
[02:43:15] OK, so temp foo.
[02:43:19] So it's printing, and I do Control-S.
[02:43:21] And it ignores the Control-S suspend, because I turned it off.
[02:43:25] But if I want to turn it back on again, S-T-Y-I-X-O-N,
[02:43:28] which is the default, and I try to run the program again.
[02:43:32] And then I do Control-S, and it will suspend it.
[02:43:35] I'm like, what the hell is going on?
[02:43:36] I want my terminal back, right?
[02:43:38] And if I type 4G, I can't type foreground.
[02:43:41] Nothing happens.
[02:43:41] So I have to do Control-Q.
[02:43:44] And that will resume the output.
[02:43:46] But if you don't want to mess with any of that, you put STTY.
[02:43:49] I mean, that's a long description of that.
[02:43:51] And that's different than Control-Z, which we already know,
[02:43:55] sends an interrupt, I'm sorry, a stop, a SIG stop.
[02:43:59] So it stops the process from running.
[02:44:00] And we watch the process actually be stopped.
[02:44:04] And then you can do BG, and it'll run in the background.
[02:44:07] So here's another one.
[02:44:08] Let's do it.
[02:44:08] So we're going to run it.
[02:44:10] And now it's running, right?
[02:44:12] And now we're going to suspend it.
[02:44:13] Control-Z.
[02:44:15] Now it's stopped.
[02:44:16] Now we're going to put it in the background
[02:44:17] and let it run again.
[02:44:19] So it's still running in the background,
[02:44:20] but do you see how it's still outputting to the foreground?
[02:44:23] That's because we didn't redirect the output,
[02:44:26] which kind of sucks, right?
[02:44:27] Because you're like, where's that output coming from?
[02:44:30] I can do all kinds of stuff here.
[02:44:32] And you're like, where are these?
[02:44:33] What?
[02:44:34] What?
[02:44:35] It's because the process has been in the background.
[02:44:38] And it's because you didn't redirect the output, like a noob.
[02:44:43] OK, so it's still doing it.
[02:44:44] So how do I get rid of it?
[02:44:46] Control-C, I'm trying to cancel it.
[02:44:48] I can't stop it.
[02:44:48] It won't stop.
[02:44:49] Why not?
[02:44:50] Because it's in the background.
[02:44:53] So you need to foreground it.
[02:44:54] Now you can say, I want to stop it.
[02:44:57] And you can't pause it and tell it to write its output
[02:45:00] someplace else.
[02:45:01] I wish you could.
[02:45:02] So you have to just kill it and then do it the right way.
[02:45:04] You can say, OK, I want to run temp foo,
[02:45:08] But I want the output to go to, I don't know,
[02:45:13] temp/foo.out.
[02:45:18] OK, so now it's actually writing that.
[02:45:20] How do I know it's writing that, by the way?
[02:45:23] tail-f.
[02:45:24] So tail normally gives you the end of this stuff,
[02:45:26] but tail-f will give you the output of the whole thing.
[02:45:30] And it gives you the last ones, and it just keeps following it.
[02:45:32] So it's the same thing as if the program we're running,
[02:45:35] but it just keeps printing it out.
[02:45:36] And you can end that, and it'll be just fine.
[02:45:39] Now, I can background this.
[02:45:41] It's kind of hard to know what it's doing,
[02:45:43] and how would I know what it's doing, right?
[02:45:44] I can do jobs.
[02:45:46] Uh-oh, it's not a job.
[02:45:47] I can't look up its ID.
[02:45:48] So let's actually go look up its ID.
[02:45:52] How do we background this?
[02:45:53] Control-Z, right?
[02:45:54] Jobs.
[02:45:54] I'm going to do jobs-l, and I see that it's there.
[02:45:59] And I'm going to go down here.
[02:46:01] And I'm going to strace-p39324.
[02:46:08] And that's going to tell you that I can't do it.
[02:46:10] So I do it as root.
[02:46:13] And it says it stopped.
[02:46:14] OK, so let's actually foreground it again.
[02:46:16] But we're going to restart it in the background
[02:46:19] so I can do other things now.
[02:46:20] So now you can see that it's writing down here.
[02:46:22] And I have this terminal now.
[02:46:23] And I can do all kinds of things.
[02:46:25] And I can say jobs are here.
[02:46:27] And you see this here?
[02:46:30] Now, it automatically added the ampersand there
[02:46:34] as if I had done that at the beginning, but I didn't.
[02:46:39] I just did that through the FG and BG commands.
[02:46:41] But if I wanted to do it that way, let's do it.
[02:46:44] So I can go foreground this and kill it, okay?
[02:46:47] But instead of doing it,
[02:46:48] let's say I want to do that whole entire thing
[02:46:50] and not have to BG and FG anything,
[02:46:53] which I never do, by the way.
[02:46:55] You don't even have to think about Control-Z.
[02:46:57] I can put an ampersand after that.
[02:46:59] Now that entire thing is just going to, it gives me the process ID, the job ID one.
[02:47:03] It's all there for me to look at.
[02:47:05] If I ever want to, I can go down here and change this number to 626.
[02:47:11] Those roll around, by the way.
[02:47:15] And it's going to show that it's waiting.
[02:47:18] It's spending a lot of time in wait state, and then it writes it again.
[02:47:23] And it actually tells you what file it's writing it to.
[02:47:27] Oh, no, it doesn't because it's redirecting to sit out.
[02:47:31] It's not doing that.
[02:47:33] Yeah, that's interesting.
[02:47:36] It looks like it's setting up its own alarm.
[02:47:42] Oh, by the way, with SIG alarm, if you send a SIG alarm to something,
[02:47:45] you can set a listener for an alarm that goes off in a certain amount of time.
[02:47:49] And those are very useful for different things.
[02:47:52] So look into signals just so you know how that all works.
[02:47:55] All of this stuff that we're talking about
[02:47:57] is a part of inter-process communications.
[02:47:59] There are other ways to communicate between processes
[02:48:02] besides standard input and output
[02:48:05] using Unix pipes and things,
[02:48:07] but we're not going to talk about this today.
[02:48:08] The fundamental of Unix interaction
[02:48:11] is the foreground, the standard out, standard input,
[02:48:14] foregrounding, backgrounding,
[02:48:16] and signals between processes.
[02:48:18] So I think that really kind of wraps up
[02:48:22] um, you know, what the, the, the level is asking us to understand. Uh, and of course I, I went
[02:48:29] really deep into it because it's just an opportunity to talk about, to talk about all
[02:48:34] of it. Um, because, you know, understanding job control is critical to, to hacking and to all
[02:48:42] system administration. Um, you will use this stuff every day, all the time. Um, I do feel like I owe
[02:48:51] you a finished example here. I am going to take a quick little break since I've been here. I don't
[02:48:56] know how long. What time is it? And then I'm going to rest my voice for a bit. And when we come back,
[02:49:02] we're going to take all of that new knowledge that we have, and we're going to try to use that
[02:49:07] knowledge to finish this level and as many of the levels that are super easy to finish because
[02:49:13] they're using the same knowledge. They usually reuse that for two or three levels. So I'll be
[02:49:18] right back. All right, here we are back. We had a fun time going down memory lane. Shout out to
[02:49:24] HetTanis, H-E-T underscore T-A-N-I-S, another amazing technical streamer on Twitch. If you have
[02:49:31] not discovered HetTanis on Twitch and you're watching this YouTube video right now, why are
[02:49:37] you not on Twitch watching HetTanis? He has full-blown course material for everything you
[02:49:45] could possibly imagine plus gobs and gobs of actual real real experience working for big
[02:49:50] companies that matter so we were just i was just explaining why i had to explain uh the history of
[02:49:59] unix teletype machines uh and all spun off of control z so we're now returning back to the over
[02:50:08] the wire, uh, challenge, which as I've said, openly is just an excuse for me to teach you
[02:50:15] about Unix. So, so I'm sorry if these deep dives are too much information, but I can't do it any
[02:50:23] other way. I, you have to know everything. The essence of good hacker is understanding how things
[02:50:28] work and where they came from and the origins and motivation of the original creators. To me,
[02:50:33] that is the definition of hacking, so just a repeat reminder on that.
[02:50:38] We're now stuck again. So we have a setuid binary that will send the password to the connected
[02:50:48] socket if, and only if, it reads one line of text that has the password from the previous level.
[02:50:57] That means we're going to have to have two things running.
[02:51:02] We have to have something running that is listening
[02:51:05] and another thing that's connected to it.
[02:51:07] We've talked about that before, but this is a little tricky
[02:51:09] because it's using Netcat in non-server mode,
[02:51:12] which means that Netcat by default only reads one line.
[02:51:16] And I think it will block waiting for that line
[02:51:19] for something to connect.
[02:51:22] And I want to test this out actually really quick.
[02:51:25] So, if I say netcat localhost, and I want to connect to, I don't know, 4000, okay, and
[02:51:35] over here, I do nclocalhost 4000, but I send one line to it, okay, so let's actually send
[02:51:50] one line to it. Echo. Hello. Is that going to work? Oh, I said 400. Nope. 4,000. Nope.
[02:52:03] I'm doing something wrong. I'm doing something wrong. Wait, wait, wait, wait, wait. NC localhost.
[02:52:20] I think both of those are trying to connect to it and see we already looked
[02:52:31] this up and I can't remember it alright we can close this one we already looked
[02:52:42] it up once. Where is it? Here we go. Okay. Oh, it's L. It's L. Duh. Derp. Yeah, serva files L. I forgot.
[02:52:51] I forgot that. I always forget that. I should not. A hacker should never, forever, ever, ever forget
[02:52:56] that. It's so important to know. Wait, what just happened? Did I have a Tmux inside of a Tmux
[02:53:06] an accident. I think I did. I think I did from all of that, like, sub shell stuff. Tmux ls.
[02:53:15] Yep. I have, like, there's one. So Tmux a will reattach. There we go. So remember that thing I
[02:53:23] was talking about, about losing your connection? Well, there you go. So netcat-l. So let's go see
[02:53:29] where that lives. That one can go away. We don't need this guy anymore.
[02:53:36] we need that though. Okay, here we go. So, okay, nc-llocal is 4000. And then over here,
[02:53:52] NC local is 4000, hello, was, so the one is a server over here, NC-L is a server, and it keeps
[02:54:06] reading, and the other one keeps reading until it closes the connection. And if I, if I close the
[02:54:12] connection with a control C, which will send an interrupt to NC, which will then close the socket
[02:54:17] connection it should close the top one as well there we go now if i want netcat to not do that
[02:54:25] if i want it to stay up i do k and then i can come down here and connect hello there but then
[02:54:34] when i control c it doesn't stop the connection it keeps it up so next time i connect i can say
[02:54:41] are you still there it will still print it out and it maintains a server connection that's what
[02:54:47] what the dash K is about.
[02:54:49] So it's not just Control-R that cancels it out.
[02:54:53] It's the actual closing of the socket terminal
[02:54:57] that stops net cap from listing anymore with the dash L.
[02:55:01] So that's all good to know.
[02:55:03] But how does that solve this problem?
[02:55:07] Well, let's connect to 20.
[02:55:11] Are we connecting to 20?
[02:55:12] I think I still have it.
[02:55:17] hmm I don't remember if that was the password selected I'm gonna have to go
[02:55:23] get it again I'm going to the notes there's all the passwords from previous
[02:55:29] levels I'm copying this with tmux like we talked and does not like it so how
[02:55:38] about that one you like that one better you should
[02:55:47] Sometimes I've noticed that over the wire it gets a little congested.
[02:55:55] I think people do things to it.
[02:55:57] There we go.
[02:55:58] So we're connected now.
[02:55:59] Now let's say we got this SU Connect program that runs and listens on a port.
[02:56:04] So connect, connect 4000, let's see 4000.
[02:56:11] We already covered this earlier, so whoops.
[02:56:14] all right so it could not connect to 4000 so this is expecting something to be up and listening
[02:56:25] from 4000 and here comes our good old multiple process things right so we can run if we run
[02:56:33] screen over here we're already running in a terminal uh in a tmux terminal so it's going
[02:56:37] to be a little, I'd have to use the meta commands to do that. So I'm going to do the non-interactive
[02:56:45] stuff. Let's try that. So let's start a netcat-lk and well, this would actually be better as a screen
[02:57:01] session because because one of them yeah let's do screen okay so let's do
[02:57:16] So, nedcat-lk localhost 4000, and I'm going to split this, oops, I need to do meta, what's
[02:57:35] the meta key what's this send command through i don't remember it there's this there's a special
[02:57:48] sequence that will send through the the the wrapping screen to the underlying screen
[02:57:55] i don't remember i don't i don't hear i don't ever use it
[02:58:04] but i i want to remember it so
[02:58:08] because sometimes you do have to do this right because we made leader this is actually one reason
[02:58:15] to not make leader the same because if you're working with teamwork and screen then the leader
[02:58:19] keys don't conflict. One's
[02:58:21] control B and the other one's control A.
[02:58:23] Actually, I think I made
[02:58:25] mine control B.
[02:58:26] I think I did.
[02:58:28] No, I guess not.
[02:58:41] Select the paint above.
[02:58:49] Wait, is there Tmux over-- what's the default-- oh, you know what?
[02:58:54] Oh, that's another reason to have it be that because the default is B. Yeah, I forgot all
[02:58:59] about that.
[02:59:00] That's why I do that.
[02:59:01] Okay, watch, watch, watch, watch.
[02:59:03] Because this is going to use the default Tmux and the default Tmux uses control B instead
[02:59:07] of control A like screen, over here I can use Tmux.
[02:59:11] So if I use Tmux over here, it's not a nested Tmux.
[02:59:15] This is a Tmux without my configuration, which means since I know control B is the
[02:59:19] default leader key i can still do all the fun stuff i just got to remember the original keys
[02:59:25] which are super hard to remember for example splitting the pain is percent i think
[02:59:31] uh yeah which makes no sense yeah there we go okay so we're in a full-blown raw tmux session
[02:59:41] right now. Which is great. So now we can run our programs. And I just reminded myself in
[02:59:50] next and previous, so we can do that. So let's actually run... Wait, is this going to work?
[02:59:56] Oh, shit. How do I go to the other pane? What's the default binding to go to the other pane in
[03:00:03] Tmux? Someone's going to slam me in the comments to say, this is why you should memorize the
[03:00:08] default key bindings for T-Mux.
[03:00:09] And they wouldn't be wrong.
[03:00:12] I don't know how to navigate
[03:00:18] between panes, so I'm going to go look.
[03:00:20] Break pane into a new window.
[03:00:24] I just did it.
[03:00:25] No, I didn't.
[03:00:26] I displayed pane.
[03:00:27] Moved to a previously active pane.
[03:00:30] A semicolon?
[03:00:31] Okay.
[03:00:34] B semicolon.
[03:00:36] I didn't know that was a thing.
[03:00:38] Okay, well, now I do.
[03:00:39] All right, it wasn't that hard to look up.
[03:00:40] All right, so now what?
[03:00:42] Now we need to run our program.
[03:00:44] So NC-LK to run it as a server, localhost, 4,000.
[03:00:52] Now, I'm pretty sure we're going to have to redo this
[03:00:54] and send the password to that, but I don't know.
[03:00:59] We'll see.
[03:00:59] So if I come over here now, let's see.
[03:01:03] Whoopsie.
[03:01:03] All right, so now we're going to run SU Connect.
[03:01:08] which is in there.
[03:01:11] And we're going to attach to 4,000.
[03:01:13] Okay, so now this is attached to 4,000.
[03:01:17] Hello.
[03:01:18] How about if I put over here?
[03:01:21] What happens if I put hello over here?
[03:01:23] Hello.
[03:01:25] Error.
[03:01:26] Does it match your current password?
[03:01:27] Please contact your administrator.
[03:01:29] Whoa.
[03:01:31] Wait a second.
[03:01:34] It tried to run the command.
[03:01:38] This is a reverse shell.
[03:01:41] They actually gave us a reverse shell.
[03:01:43] People, this is extremely insecure.
[03:01:49] All right, wait, wait, wait, wait, wait, wait.
[03:01:51] That is kind of fun.
[03:01:55] All right, so let's do this.
[03:01:56] .suconnect4000, which is running SetUID as UserBandit20.
[03:02:04] One.
[03:02:05] Wait, who is it running as?
[03:02:08] Yo y'all, what is it? Who is it running as? I can't remember. L slash L 21. So this is running as 21, right? Yeah. So, so, so, so, so, so, so, so, so, so, so, uh, mama, mama, mama, mama, mama, mama, mama, mama, mama, I'm thinking of a command that I can run that it will actually work.
[03:02:30] How about just ID?
[03:02:33] Yeah.
[03:02:34] Okay, watch.
[03:02:35] I'm going to go.
[03:02:36] I'm pushing the up arrow because of reasons.
[03:02:38] So, CDK 4000.
[03:02:40] So, I'm going to go over to the other side.
[03:02:42] Now, I'm going to actually execute a command.
[03:02:47] Yeah.
[03:02:50] I think it just has to be a basic command.
[03:02:56] So, I'm going to do ID.
[03:02:59] error does not match RAID ID. This does not match the current password. So what it wants is,
[03:03:06] it wants me to connect and it wants me to paste the password for 20, which is still in my buffer,
[03:03:11] my Tmux buffer. So we can do that. So we're going to come back over here
[03:03:17] and do this connection again and go back to the other one. And now we're going to paste
[03:03:26] the buffer the password for exit level 20 that we use to log into the system and this should dump
[03:03:34] to the screen the password for level 21. yep passwords matches sending next password
[03:03:42] well i don't see the next path oh it put it out on this shell there it is it's right here
[03:03:50] okay so send it back so there you go um now i'm using tmux here i'm using my
[03:04:01] the interesting thing here is i'm using see this is kind of funny you see how i went through
[03:04:06] between panes why because i'm using the tmux that's on the outside of this tmux yeah there's
[03:04:13] two tmuxes here one on the remote system and one on the local system and the one on the local system
[03:04:18] is going to let me do this uh 21 dot paste so now i've got 21 covered and we can go on to the next
[03:04:28] level now i don't know if it's related to this but it might be worth looking up before we get rid of
[03:04:33] it okay so let's change the level here i'm in links i'm going to change the site to 22.
[03:04:40] uh we're hackers and we're good looking we're the one percent
[03:04:45] a program is running automatically as regular intervals from cron okay well it's it threw away
[03:04:52] all of the other fun stuff that we were doing with all of the netcat and job processing and
[03:04:56] everything so that means it's obviously a good time for us to end this stream because the next
[03:05:02] level has nothing to do with any of the process uh uh job management that we went into but
[03:05:08] unfortunately you have all that information to process and play with uh and i encourage you to
[03:05:15] to go through that and play with it in your own way um in order to get the to the next level um
[03:05:22] but i don't feel like we should dive into cron and crontab in this session uh i think our session
[03:05:31] is gone pretty long at this point and we will pick up with that tomorrow so you won't have to
[03:05:38] wait too long out there on youtube for the next one we're going to do uh these sessions on saturdays
[03:05:45] Sundays until we cover pretty much all of it. So just as a recap of what we covered today,
[03:05:51] and I'll zoom out a little bit to say goodbye to you. And we've covered
[03:05:56] all of the job processing stuff. We covered screen, we covered Tmux, at least the initial
[03:06:04] part of Tmux. And we covered job process management, Unix jobs, what they are,
[03:06:12] how they where they came from where the signaling system came from where are these you know control
[03:06:19] z suspends stuff how to avoid all of that we covered a lot with regard to the terminal and
[03:06:24] how the terminal works we still have more references to make to why a terminal is just
[03:06:31] a big teletype machine particularly when we do echo and we come into line endings and stuff
[03:06:36] we did allude to that a little bit earlier on in the series but we will come back to it a lot when
[03:06:41] when we start to write our own code.
[03:06:44] So I do wanna kinda let you know
[03:06:48] that the plan after we finish Bandit
[03:06:51] is to set aside the hacking for a second
[03:06:54] and to actually make some code
[03:06:57] and to write some code in Bash and Python
[03:07:02] and maybe even a little bit of C code.
[03:07:05] We're not gonna dive into Rust just yet here.
[03:07:07] So those are the three main languages
[03:07:10] that you must understand to become a hacker
[03:07:13] and to know how things work on Unix.
[03:07:17] And if I haven't made that case by the end of today,
[03:07:21] I don't know how I can make it any better.
[03:07:23] We pulled up man pages and inter-process signaling
[03:07:28] and system calls that were all written in C code,
[03:07:32] which you would not understand
[03:07:33] unless you understand what a C function looks like.
[03:07:36] The man pages, the documentation on syscalls
[03:07:39] is literally written in C, which was created to create the Unix system, which I've talked
[03:07:45] about before. So I'm actually really excited to get into that. And I think you'll see pretty
[03:07:50] quickly that some of these little low-level programs that we're going to write get really
[03:07:56] complicated really fast when you write up in C. But it'll be fun. It'll be a fun exercise.
[03:08:02] And hopefully that gives you a preview of what's to come after we finish Bandit.
[03:08:08] For anybody who's keeping tabs, they know that this has probably been the longest playthrough of Bandit that I've ever done or that anybody else has ever done.
[03:08:18] And that's because it's just an excuse to teach you how Unix works and how to hack Unix.
[03:08:23] So that's going to be it for me today on this particular video.
[03:08:28] Stay tuned for the videos tomorrow.
[03:08:30] Also, I encourage you to come in.
[03:08:32] i will still be doing other things on stream besides this including today right after this but
[03:08:38] i'm going to be taking it casual for a while as we prepare for another irl bike ride and you know
[03:08:47] talking about just life in general so thank you for joining me and we'll talk to you later
