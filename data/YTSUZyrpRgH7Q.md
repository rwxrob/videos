# 🎬 Bash: Set PATH to Nothing to Distinguish Builtins from External Commands

Explains two older Unix practices for safer shell scripts, using an explicit interpreter path in the shebang line and restricting PATH, and demonstrates why putting ./ in PATH is dangerous. Shows how setting PATH to nothing distinguishes bash builtins from external commands and exposes script dependencies, then writes a small no-path script to test this.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Old-school rules for secure shell scripts
0:58 Explicit shebang paths versus env bash
3:44 How PATH lookup and shebangs work
6:58 Restricting PATH and avoiding dot slash
9:38 Demo: hijacking ls through PATH
15:54 Hardcoding PATH in system scripts
18:52 Bash builtins, test, and help
21:22 Empty PATH reveals external command dependencies
24:19 Writing the no-path script
28:17 Counting dependencies and wrapping up

`#bash #shellscripting #linux #security #unix #terminal #commandline`

## Category

Science & Technology

## Transcription

[00:00:00] related to shell environment variables and all kinds of things and security and what not to do
[00:00:06] and and how shell check can save you and all that stuff and while we were doing that we came across
[00:00:11] another thing that we really need to talk about this is not something they'll talk about i try
[00:00:18] to make videos about things that are not going to be commonly discussed and in this case uh i want
[00:00:24] to talk about the olden days back way back when when the unix guys taught me at teleport and they
[00:00:30] were all guys there were women there in other industries but not in that particular take and
[00:00:35] they taught me how to write a secure shell script and they had a couple things that they would have
[00:00:42] us do that are not done at all today they're completely ignored and i want to talk about them
[00:00:49] So the first thing is, typically they would write a shell script like this.
[00:00:53] This is the one we were using before from another program.
[00:00:56] I'm kind of giving away the secret there if you saw.
[00:00:58] But we do bin bash or bin sh, doesn't matter, right?
[00:01:01] We'll say bash.
[00:01:02] And they would say, the first thing would be, you know, you do ls or whatever.
[00:01:07] And they would say, use the actual explicit path.
[00:01:12] That was one of the rule number one.
[00:01:13] So the first rule is, this is from them, not me.
[00:01:19] Okay, so always use an explicit path.
[00:01:24] And I know that people cheat on this constantly.
[00:01:27] I blame the Ruby people.
[00:01:29] The Ruby people were the first people
[00:01:31] who started to do this.
[00:01:32] User bin envbash, envbash, right?
[00:01:38] And the reason they do that
[00:01:41] is because it's more convenient to send to somebody.
[00:01:43] So they write a program or Ruby or Python or whatever.
[00:01:45] They send that program to anyone
[00:01:46] and because user bin env is really established
[00:01:49] and it's not going to move around, it's a binary, by the way, that will run.
[00:01:54] This is exactly the functional equivalent of just putting bin bash.
[00:01:58] However, it's much different.
[00:02:00] What user bin env does when you do this is it actually looks.
[00:02:03] When you run env, it prints out your entire environment.
[00:02:07] And mine's messed up because they've got colors in there and stuff.
[00:02:09] But it prints out everything in your environment.
[00:02:12] But if you use env with an executable, it will run the executable.
[00:02:17] And what it does is it does an implicit which LS and then runs the full path on that.
[00:02:23] So when you do ENV LS, you can't see it, but it's actually the same as running user bin LS.
[00:02:29] It's the same thing.
[00:02:31] And it's one of the kind of esoteric, weird, you know, things about the ENV program, run
[00:02:38] a program in a modified environment.
[00:02:40] And that's what it was designed to do.
[00:02:42] so the fact that people are using user b and env to to search through the path and find the right
[00:02:49] thing to run or at least the first thing to run and we're going to get to why that's bad in a
[00:02:52] second is they do it because they're lazy and they don't they want to send out their program to their
[00:02:58] friends and stuff and they have max and it's user local bin and other here it's over here and like
[00:03:02] you know what i just want the script to work for these people i want them to be able to curl it
[00:03:06] down and run it straight from bash which is a fucking disaster if you're doing that it's so
[00:03:10] insecure um then so so they put it in there and it's stuck and now it's infected the rest of the
[00:03:17] world everybody wants to do this because it's convenient it's a nice way to share your scripts
[00:03:21] it runs anywhere i can put everything that's just wrong and in the old days we actually cared about
[00:03:26] security and specificity and if somebody wanted to change something like that what would they do
[00:03:30] they would come in and change the first line of the script how hard is that how hard is that
[00:03:37] so rule number one use an explicit path for your shebang line if you want to write secure code
[00:03:44] and why is that how does the envy find it how does the envy find ls or bash or anything else
[00:03:50] how does it find it as i said it does effectively it doesn't do it but it does an effective which
[00:03:56] which bash right and what does which do which finds locates a command and again this is it's
[00:04:05] It doesn't do a which.
[00:04:06] It does effectively the same thing.
[00:04:07] But it goes through the path, and it looks through every path,
[00:04:10] and it looks into that path to see if that thing exists.
[00:04:13] And if you don't know what a path is, that's this thing.
[00:04:17] And I have a nice, happy way to see it.
[00:04:20] So this is a path.
[00:04:23] A path says, okay, whatever executable files,
[00:04:26] it can be scripts, it can be commands, it can be whatever.
[00:04:28] Compile code, it will check in each of these things as you go.
[00:04:34] That's the way it does. And it looks at each one. It's like, okay. And the first one it finds,
[00:04:38] anv returns that one and it runs it. Anytime you type ls or anything like that, it's doing that
[00:04:46] every time. Every single time you type a command, it looks at the beginning of the command to see,
[00:04:51] okay, is this a binary? First of all, it has to find it. It's like, well, which ls are you talking
[00:04:55] about? And then it goes, which ls? And then it goes, oh, okay, yeah. And then the kernel or the
[00:04:59] file system, or it opens a file system, that file, and looks at the beginning of the file,
[00:05:03] which you can actually do if you really want to know.
[00:05:05] You can look at the beginning.
[00:05:07] These have been ls.
[00:05:08] You can see it's an elf binary.
[00:05:10] And that's the same number of bytes, by the way, as the shebang line.
[00:05:12] So this says, hey, I'm a binary.
[00:05:14] I'm just going to jam you right into memory and run you.
[00:05:16] But if it's not a binary, so like my zet program, right?
[00:05:20] Which zet, this is a nice tricky way to get to the right program, right?
[00:05:27] Without having to go to that directory.
[00:05:28] And people do like completion and shit with zshell
[00:05:32] because they don't know that simple thing.
[00:05:34] It drives me nuts.
[00:05:34] So there's like, you can see the shebang line, right?
[00:05:39] The shebang line takes up exactly the same number of bits
[00:05:43] that the elf header does.
[00:05:45] And so your program looks at those first bits
[00:05:48] and it decides what to do.
[00:05:49] It's like, oh, I have an interpreted script file.
[00:05:52] And then it reads the rest of this line
[00:05:54] as the binary to send the rest of the file to.
[00:05:59] And then every single line of this file
[00:06:01] is sent to magic numbers yes every single line of this file is sent straight to whatever this
[00:06:07] program is right but in the case of user bin env bash i mean it evaluates this line it actually
[00:06:15] runs it so the first reason that you shouldn't do that is because it's inefficient right i mean i
[00:06:22] i feel like why am i running an extra program to go tell me where the program is when i already
[00:06:28] know where it is on 90% of the machines it's going to be on. There's going to be that one
[00:06:31] Mac user that has his user local, whatever, because they didn't run GNU utilities and set
[00:06:35] up all their paths properly. Why are we cating to the like 0.01% of people who have shit in the
[00:06:42] wrong place and, or people who want to put things in different places and stuff like that. I think
[00:06:48] it's a bad idea. I don't do it. I don't, I don't hate people that do it, but I just, I don't do it.
[00:06:54] think it's a bad idea. And so, and by the way, that was taught to me by the benantic security
[00:06:58] people that I was raised by. Now, the second part of this is the path itself, right? In the old days,
[00:07:06] when you wrote a program, the first thing you put in the program was this, user bin and user
[00:07:15] local bin. And if you are doing any kind of systems Unix scripting, the first thing you did
[00:07:22] to ensure that your script was safe.
[00:07:23] You didn't have shell check back then.
[00:07:25] And a lot of times you're using POSIX show,
[00:07:27] which is really crazy insecure.
[00:07:28] And the first thing you would do
[00:07:30] is you would export and chop down the path.
[00:07:33] Because by doing this,
[00:07:36] even if somebody manages to hack your path,
[00:07:37] and if you don't know what I'm talking about,
[00:07:39] do any number of hacker challenges that talk about this.
[00:07:44] You can go do a hacker challenge
[00:07:46] and in the hacker challenge,
[00:07:46] they will say, break into somebody,
[00:07:50] get permissions for this program, because why?
[00:07:52] because it will look in the path.
[00:07:54] And by the way, never, never,
[00:07:56] I'm just gonna put this, never ever do this.
[00:07:59] I did this as an idiot when I was a kid,
[00:08:01] and I figured out why never to do it.
[00:08:04] Never, ever, ever put dot slash in your path.
[00:08:07] I don't care how annoying it is to type dot slash
[00:08:11] every time you wanna run something in that same directory.
[00:08:13] Putting dot slash in your path is a recipe for disaster
[00:08:17] on a multi-user system.
[00:08:18] But Mr. Rob, we don't use multi-user systems.
[00:08:20] It's all containers and it's just one system.
[00:08:22] I just do everything as root now. I know. I know. I don't like it, but you know, it doesn't mean you
[00:08:26] should just like throw security out the window. Okay. Because hackers are going to look for it
[00:08:30] and they're going to use it. And so what I'm suggesting you do instead is you actually are
[00:08:35] aware of this. So don't put dot slash in your path. CD path. Yes. Regular path. No. If you
[00:08:41] don't know what CD path is, that's another video. But so this path here, if you put dot slash in
[00:08:46] there. If I run LS and there's an LS in this directory or a PWD or a pass PASSWD to change
[00:08:52] the password or anything else, SSH, it will run the one that's in that directory, no matter where
[00:08:58] it is, no matter where I am. And so, I mean, if you want to hack somebody, this is what you do.
[00:09:03] You get on a system like that, you know, with a dumb admin who doesn't know better. And you'd
[00:09:08] have to have a really stupid admin and you get a multi-user system and say, Hey, I need something
[00:09:11] to do something there. So you have them do it as root permissions. You have them go into that
[00:09:14] directory and you have them run password or something say i need to change my password and
[00:09:18] then you make sure it changes the password and like calls the thing but in the medium you like
[00:09:21] you you build yourself like a backdoor while they run it and you boom you just trolled them you got
[00:09:25] full right word access to the system super easy way to troll a really dumb admin and the reason
[00:09:32] for doing that is because uh yeah go go over dot slash uh you go over dot slash so dot slash is the
[00:09:39] current directory right so if i if i have an ls right if i put an ls in here i we're not supposed
[00:09:47] this is i'm trying to show you the dangers of path this is one of them so it's kind of related
[00:09:50] to the conversation so i'm trying to keep it fast though so let's make let's make a file in here
[00:09:54] this is this is my my boost directory i don't know why i'm here let's make a temp directory
[00:09:58] make uh make temp let's just make a temp directory actually make temp dash d how about that so let's
[00:10:04] cd into here. I don't want to screw anything
[00:10:07] up. So I'm in a temp directory
[00:10:09] and I'm going to make a file.
[00:10:10] So
[00:10:11] I'm going to make an ls file
[00:10:14] and I'm going to schmod plus exit
[00:10:17] I'm too lazy
[00:10:18] to type it. So that's what it is.
[00:10:20] ls-shell. Now I've got this runnable file.
[00:10:22] When I run ls, it runs that one, right?
[00:10:24] When I run .sls, it runs this one. There's an init.
[00:10:26] Which is a valid file
[00:10:28] by the way. It ran without any errors because
[00:10:30] an empty file is a valid bash script
[00:10:32] and use the default shell and kind of fold.
[00:10:35] So if I do bin sh, I don't know, bin bash, right?
[00:10:38] So echo mua ha ha ha.
[00:10:41] And then I do exec ls, right?
[00:10:46] Indistinguishable from not it, right?
[00:10:50] Bin ls.
[00:10:51] Is it user bin ls?
[00:10:53] I don't know.
[00:10:55] Which ls?
[00:10:56] Yeah, okay.
[00:10:57] Oops.
[00:10:58] So now we have user bin ls, right?
[00:11:00] So, so now I run an LS and it's fine.
[00:11:04] I run dot LS and I, I can do something evil with the muhaha.
[00:11:07] You know what I'm saying?
[00:11:08] So then I say, uh, and I could like grant, uh, create a file.
[00:11:13] I could put anything in muhaha that I want to.
[00:11:16] I'm not going to put something evil there because I'll get terms of service shut down
[00:11:21] because I'm showing you literally how to hack by doing that.
[00:11:22] But you can put anything in that line you want to.
[00:11:26] And then if the idiot admin has .slash in their path,
[00:11:31] then when they come in here to do an ls,
[00:11:34] they're not going to get that ls.
[00:11:36] What are they going to get?
[00:11:37] Now, my ls is not running this .slash ls
[00:11:40] because they have to do it explicitly.
[00:11:41] But if this stupid admin comes in, let's do it.
[00:11:43] Let's do this.
[00:11:44] Let's say path prepend.slash.
[00:11:49] That's a little program I have now.
[00:11:51] If you run my path, you can see that.
[00:11:53] If you want that program, by the way, here it is.
[00:11:56] Oh, wait.
[00:12:00] That's a script.
[00:12:01] There you go.
[00:12:02] There's a script.
[00:12:03] Here, I'll send it to chat.
[00:12:04] Yeah, cut that to chat.
[00:12:08] Did it go?
[00:12:10] It's going to take forever.
[00:12:11] That was stupid.
[00:12:12] I should have eeked it to you.
[00:12:13] I'm sorry.
[00:12:14] That was kind of stupid.
[00:12:15] I'm so sorry.
[00:12:16] Let me eeked it.
[00:12:17] Let me eeked it.
[00:12:18] I know you all are watching.
[00:12:20] You want to see it.
[00:12:20] Let's pipe it to eeked.
[00:12:23] Eeked is like a paste bin.
[00:12:26] that's a much smarter thing to do
[00:12:28] I'm really sorry I didn't do that
[00:12:29] there you go there's the link
[00:12:31] it won't be there by the time you watch the YouTube video
[00:12:32] but you know what to do
[00:12:34] being an evan
[00:12:35] okay so
[00:12:38] so if you were to do this
[00:12:41] I'm really sorry for that spam
[00:12:43] so now what
[00:12:46] when I run ls
[00:12:46] which one is it running
[00:12:48] which ls
[00:12:50] you see what it did
[00:12:54] I just realized something
[00:12:56] ban spammer
[00:13:00] ban streamer
[00:13:01] is running the evil one
[00:13:03] right
[00:13:03] if I didn't print
[00:13:07] moohaha would the admin
[00:13:09] have any indication that they run
[00:13:11] the hacked version of it
[00:13:12] no
[00:13:13] the only reason that we know is because
[00:13:17] I actually said something moohaha
[00:13:19] run the one from user bin
[00:13:23] no it won't oh yeah so if you okay so if yeah i see what you're saying if you do dots
[00:13:30] yes but it's still dangerous i see what you're saying yes so so let's do that let's um
[00:13:40] let's fix our path first of all so uh i don't know how to do that i i don't have a path take
[00:13:50] off a path thing just have a path here uh echo dollar path if you don't have that command you
[00:13:58] can just do this you do echo path you can say export uh path equals um i don't know i'd have
[00:14:08] to go do it all again i don't want to i could walk off the front of it or something i don't
[00:14:12] actually no let's do this oh i just realized something i can do i can do a
[00:14:15] we can do yes we can do this we can do this i can do this there that should take rid of it um
[00:14:23] echo yeah you could do that too actually no that would inherit the path yeah i'm pretty sure that
[00:14:33] yeah exec inherits it all that's why you do it so and we could test that if you want but there
[00:14:38] that was it so just a little bit of a just a little parameter expansion and boom we got the
[00:14:42] path back to where it needs to be um so let's take a look at at this now so if i do ls um
[00:14:51] and we don't have that okay so and we're good we're good to go um and it's the right one so
[00:15:01] but let's try it by putting it at the end so i have an append path append pretty sure
[00:15:07] yep path appen dot slash you don't actually need the slash um so and we are we are tricking the
[00:15:18] advent why wouldn't he look in the directory because look it's just too dangerous to do it's
[00:15:22] not just an admin it's it could be an admin it could be a script it could be anything right it
[00:15:27] could be a script that was written by somebody else any anything that this is this is a surefire
[00:15:33] way if you if you want to look at ways to break into a system look for things that have dot slash
[00:15:40] in the path because it what it does is it is it allows people to put things in in the path that's
[00:15:46] in the wrong place and so it ends up running running the one they don't expect that's the
[00:15:50] that's the takeaway from this that's the takeaway and i can kind of leave that to rest that's the
[00:15:54] takeaway and that is the fundamental reason for number two thing that the admins would always tell
[00:15:59] me to do. They would say, look, if you want to be protected from any kind of tomfoolery or
[00:16:05] Tammy foolery, you know, if you want to be protected from people trying to screw with you,
[00:16:12] either through messing with your script, you know, how it's getting called or by them just,
[00:16:18] you know, owning you as a bad admin, expressly, if you want to make yourself safe at the cost of
[00:16:25] flexibility. We already paid flexibility by doing an explicit path instead of the user bin env shit.
[00:16:31] So we've already paid for that by doing that, right? There's supposed to be no shebang line
[00:16:39] in prepend. No, you should never have dot slash. You should never have dot period in your path
[00:16:43] ever. You should never have dot. You really shouldn't have dot dot in your path either.
[00:16:47] You should always be forced to run things that are in unexpected locations by using dot slash.
[00:16:53] And it's a pain in the butt to type those extra dot slashes.
[00:16:56] I know if you want to do it for a single session, fine.
[00:16:58] Maybe put it in your session and you're running interactive session so that you can do that.
[00:17:02] But don't put it permanently in your path.
[00:17:05] It's a bad idea.
[00:17:05] And but if you want to be protected from this and you want to make your shell scripts protected from the rest of the world, you can go attempts.
[00:17:14] You can explicitly define the path and say, yeah, so you can say the path is this.
[00:17:20] And now it will only run stuff that's there.
[00:17:23] So let's try this. I'm going to actually run my Z command using this. My Z command is in my own
[00:17:29] home path, and it's not there. Let's see if it runs. Will it run? What do you think? Will it run?
[00:17:35] Will it run? Will it blend? No, because it can't find it. So I can go here, which is that,
[00:17:41] and I can incrementally add all the places that I would support Z. Now, Z is in a local directory,
[00:17:48] So, and you know, I have, I've taken liberties with, with that, um, with, I've added to my
[00:17:53] rather lengthy, you know, interactive path, but, but if this, this is specifically for
[00:17:57] things like, like system scripts and stuff, you know, so, uh, you wouldn't want to do
[00:18:02] that.
[00:18:02] Right.
[00:18:03] Um, so like if you're writing like a system script that needs to run and you're in it
[00:18:09] is going to run as root and it needs to have high security.
[00:18:12] Uh, this is the way, the thing to do, but, but you know, a lot of the people that are
[00:18:16] writing shell scripts and stuff, they, a lot of times when they get asked to write like a system
[00:18:20] level, like shell script, um, that's running as root or some advanced permissions, they don't
[00:18:25] think about these things because they're used to writing their quick and dirty shell scripts for
[00:18:28] whatever thing that they do at home. And that's, that's, that's how I am. I, I, you know, I have
[00:18:32] to kind of switch modes and say, okay, I'm writing secure scripts now. Uh, and this is the kind of
[00:18:37] thing that shell check won't check for you. Shell check, isn't going to say your path is insecure.
[00:18:41] It's not going to say that to you. Uh, so this is one of those things that's not going to be caught.
[00:18:46] Um, but this is cool. And so to the, to the, to the extent that we can, this is actually going
[00:18:53] to protect this, but here's, what's really cool. Um, it's going to make sure it runs, but if you
[00:18:58] can actually write a script that checks the safety and dependencies of your other scripts,
[00:19:03] because sometimes you don't know. So like, what if you did this like echo, right? Is it going to
[00:19:07] work? Well, is echo a script? There is a script called echo, right? But what script, what, what
[00:19:14] echo is going to be used when you're running well echo is a shell built-in but there's also an echo
[00:19:19] command because shell right this is the difference between bash and positive shell compliance right
[00:19:25] like how about this one this guy that's actually a shell built-in in bash but guess what in positive
[00:19:32] shell it's a command it's actually a command you can edit it it's an elf binary and and you can
[00:19:41] read about it it's actually the the documentation on it is man test and you read about it and this
[00:19:45] is the thing all of this stuff was incorporated into bash as a built-in and that's why bash is
[00:19:50] more safe than posix it's not even using the path for half the stuff anymore it's got it all built
[00:19:55] in such as echo uh conditions the double brackets all those things have been built into bash it's
[00:20:00] why bash is more secure than z shell than fish than posix and people will tell you opposite and
[00:20:07] they'll cite shell shock or some shit like that and they don't know what they're talking about
[00:20:10] um so so you go like um yeah and boy yeah man test is like i'm i'm reading man test constantly
[00:20:20] because this tells you this is the fastest way to get to all your commands now frankly i don't
[00:20:25] use a lot of these like if i want to check for the distance of a file or something i might check
[00:20:28] it but that stuff is also in uh yeah it's also in help test help when you use help from the command
[00:20:36] line in bash it it runs through the man page and gives you the section that that matches it it's
[00:20:42] different than the man page so and it's manual it's by the way not women right um so so you can
[00:20:49] do help test and you'll get the you'll get the section from the bass man page that's accurate
[00:20:54] uh man test is looking at the command test which is a different thing they're compatible but it's
[00:20:59] a different thing in fact there's a lot of extra checks that you're going to not see if you do a
[00:21:03] a help if you do the help one. So use help. Help is literally the bash help. And you can look up
[00:21:10] any command using this, including double brackets. It'll tell you about the expression and it jumps
[00:21:17] right to it. So you don't have to scroll through the like 600 pages of bash man page. All right.
[00:21:22] So that's one thing. But here's something cool. So what happens if we get rid of our path
[00:21:28] completely. What happens if we get rid of our path completely? What's going to happen? Well,
[00:21:35] kind of a fun thing happens that I just discovered. This got me wanting to make this video.
[00:21:39] And I actually made a script for this, and I'm going to show you in a bit.
[00:21:42] So you can actually do this. You can say temp foo, right? And you're like, oh, what?
[00:21:51] there's no such file or directory for ls hmm so you can actually identify every subshell in your
[00:22:00] program by and we talked about subshells before and how they they can mess you up particularly
[00:22:05] when you use them with cat never cat a pipe never cat anything and piped it into anything else
[00:22:10] because it shadows variables it's very early subtle and i made a whole video on it but but
[00:22:14] when you're doing this right when you're doing this when you're when you're doing this kind of
[00:22:19] thing sometimes you just might want to say what kind of subshell dependencies do i have how
[00:22:24] efficient is my program do i have 65 000 subshells because i'm using set octr and cut and all this
[00:22:30] shit that i don't need because i could use them for bash parameter expansion as god intended
[00:22:33] or or you know how much dependencies do i have well one of the cool little tricks you can do is
[00:22:40] just set path to nothing and your program probably won't run but it won't run but but here's the
[00:22:45] here's the thing. When it doesn't run, actually, cat and cut, they're both subshells. So watch,
[00:22:53] if I do cat here, is it going to work? Let's see if it has a subshell. Nope, can't find cat,
[00:22:58] doesn't exist, right? So I was able to, now, if you want to, if you want to get really,
[00:23:04] really pedantic, and I don't know if I would even do this. Some people do, though. I've seen code
[00:23:10] that does this. It's so security focused. It has hard coded paths to the places that stuff is
[00:23:18] supposed to live. And that shell script is very specifically for a very specific systems. It has
[00:23:22] fully qualified calls to any binary in the script. And that is kind of a third level of real intense
[00:23:30] paranoia where you don't have a path at all. You know, you explicitly say you're going to go to
[00:23:38] those things, right? And I myself, that's a little bit too much for me even, right? But that does get
[00:23:46] by the empty path. And the other thing you can do with that too is it's like, well, where are my
[00:23:50] dependencies? If you just go into your script, you're concerned about security, go to the top
[00:23:54] of your script and export paths and make it blank. And if you can run the thing in a test-driven
[00:23:58] environment on a container or something, it's not going to blow stuff up because your script is so
[00:24:02] important. You can just do this and then you can incrementally come back and add user bin. You can
[00:24:08] add user bin here. It can say, okay, now I can take cat. Now cat will work, right? It'll work
[00:24:13] because it can find it. And you can slowly and quickly add those back. Now, the next stage of
[00:24:19] this is, I wrote this in a script, in a Zet, which I think I have still up. Nope, no. So I wrote this
[00:24:25] in a Zet post. So this is going to go in the description. And I'm just restating here the
[00:24:32] stuff I've been doing. Set path to nothing to distinguish built-ins. And then I was like
[00:24:37] thinking, you know what? You can actually put this little trick in a script. You can put it in a
[00:24:42] script and call it no path. And you can, this is cheating. It says, Hey, I'm going to look up the
[00:24:47] full path to the first argument, right? I'm going to look up the full path to the first argument,
[00:24:51] and then I'm going to completely zero out the path. And then I'm going to run the program.
[00:24:56] And exec says, replace my current environment. I, you know, I octal everything, all the environment
[00:25:03] variables, everything. Replace my current environment running command with this command.
[00:25:07] That's what exec does, and that's why you want to use exec a lot of time when you can. It's usually,
[00:25:11] it's always the last thing your script will ever do, because it discards everything it was using
[00:25:16] previously, all the memory, and replaces it with all of the same environment variables and hooks
[00:25:21] and everything that came, including open file descriptors, which is really cool, with the new
[00:25:27] thing. And so it opens a new thing, and it runs it. But this time, the child that is just exec
[00:25:34] off doesn't have a path. So the cool thing about this is that when you try this out,
[00:25:39] you can run it on ls and different things. And you can actually just, without modifying your
[00:25:44] program at all, you can just kind of see what it depends on. You can see how many subshells it has.
[00:25:49] And if you want to eliminate the subshells, you can take time to do that. So you can say,
[00:25:54] and I actually wrote this, it's called no path, right? So I can say no path LS. Oops. Did I,
[00:26:01] did I delete it already? I guess I did. I deleted it because I was going to write it together with
[00:26:05] y'all. In fact, let's, let's do that. Let's just go write it. It's not that hard. So I'm going to,
[00:26:10] I have a, I have a program called, I have a program called new X that makes a new command
[00:26:15] in the place that I like to make commands. And I'm going to call it no path and it gets it all
[00:26:20] set up for me. So the first thing is we're going to say, so the actual command, let's say this,
[00:26:25] let's say cmd. So there's a cmd equals, you can use which, use command-v, whatever. And it looks
[00:26:31] up $1. And there's really no reason to do anything else here because there's nothing they can really
[00:26:37] do fancy if you want to put quotes fine. And then what? Then we're going to export path equals and
[00:26:42] zero the path out. And then we're going to exec the command. And that's going to just run the
[00:26:48] command uh truth be told um you know what if we were going to do this right let's oh let's make
[00:26:55] sure to pass it all of the environment variable i forgot to do that into the one i just caught that
[00:27:00] so you make that's how you pass all the arguments on to the next thing that that means all of the
[00:27:06] arguments actually um that were sent to the original um instead of backtick yes you're right
[00:27:12] it is a shell script so good point um so you're right you're absolutely right um and so let's do
[00:27:20] exec command and then and then this is all the arguments that were passed um i think we're going
[00:27:28] to need to shift that though now that i think about it this is new i didn't do this one because
[00:27:33] the first argument is the uh is the the actual command so uh we need to get that off of there
[00:27:40] and pass those, we've already got the command out there.
[00:27:43] We adapted and made the command place come out again.
[00:27:45] We could have done a nifty parameter expansion there,
[00:27:50] but whatever.
[00:27:50] So that should work.
[00:27:51] Let's try that.
[00:27:52] So if I've got that, now I should be able to do no path,
[00:27:54] no path ls and run it just fine.
[00:27:57] I should be able to no path dash l and do that just fine.
[00:28:01] And again, you see that it's working just fine
[00:28:03] because the ls command doesn't need
[00:28:06] a path environment variables at all.
[00:28:08] It's completely independent, right? Another thing you could do is you do no env. You can actually
[00:28:13] eliminate all the env variables and see if it still works. That'd be cool.
[00:28:17] If I try to do this with my ZettleCaster script, it will fail. Why?
[00:28:21] Because I've got dependencies on things like sort and make directory and stuff like that.
[00:28:26] So just by looking at all the ways that it fails, I can count how many subshell
[00:28:30] dependencies I have and I can see where I can maybe make some efficiencies.
[00:28:34] Could I rewrite sort as an internal function in bash and then get rid of that dependency?
[00:28:38] can I make a directory from, from, uh, make directory is, that would be a hard one to replace
[00:28:43] with bash only, but I'm sure it can be done. Uh, I don't know. So, but you may not even know. And
[00:28:49] that's what I'm talking about. If you look at my set script, there's so much code in here. What
[00:28:53] stuff in here is, is actual shell code and what stuff is a dependency. And by the way, if you're
[00:28:59] using a lot of pipes in there, set oc and stuff, you're going to, every one of them is going to
[00:29:02] blow up because it's, it's a, it's a different subshell. So the takeaway from this is if you
[00:29:07] want to count your number of subshells and you want to be able to look start using like highly
[00:29:12] secure shell scripts you need to be able to manipulate your path and you need to be able
[00:29:16] to run some sort of script to test what your dependencies actually are and that's it my dog
[00:29:22] wants to go out for a walk I think I can hear her barking so I'm gonna I'm gonna stop the stream I
[00:29:28] will be back in uh five ten minutes or so and we will we'll we'll keep going with this but uh
[00:29:35] youtube videos should be up um do all the things make sure you come hang out with us
