# 🚀 Learn Hacking from Zero: Linux Terminal, SSH and OverTheWire Bandit for Beginners

Rob gives a beginner introduction to hacking through the Unix and Linux command line, using the OverTheWire Bandit war game. It covers getting a terminal on Windows, macOS or Linux, connecting with SSH or PuTTY, reading man pages, and keeping notes in Markdown on GitHub. The early Bandit levels introduce ls, cd, cat, file, du and find, along with dashed filenames, spaces in filenames, hidden files, inodes and a one-line Bash for loop.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Day zero: learning the terminal to hack
4:09 What hacking and cracking actually mean
5:03 Stream schedule, videos, chat and GitHub repos
9:51 Course plan and OverTheWire Bandit
11:29 Getting a Unix or Linux terminal
16:37 What a command line and shell are
18:06 Browsing OverTheWire with the Lynx browser
21:09 Reading man pages and why it matters
26:13 SSH from Mac, Windows, Linux and PuTTY
31:45 Connecting to Bandit on port 2220
35:19 Taking notes and using AI wisely
37:57 Creating a GitHub repo for notes
41:39 Git man page and Git tutorial
45:14 Editing notes with Codespaces and Markdown
55:32 GitHub Markdown, code blocks and legal scope
1:01:14 Bandit level 0: SSH login and fingerprints
1:07:20 Server load, game rules and tools
1:11:18 Commands: ls, cd, cat, file, du, find
1:23:58 Man pages, bash help and disk usage
1:32:50 Reading the readme and saving notes
1:40:23 Dashed filenames and searching for answers
1:45:00 Logging into level 1 and reading dash
1:48:31 Switching users and handling filename spaces
2:00:08 Quoting, escaping and tab completion
2:01:54 Hidden files, home directories and /etc/passwd
2:07:51 Inodes, everything is a file, and /proc
2:18:00 Using find to uncover files and rootkits
2:22:00 Finding readable files with Bash for loops
2:29:49 Why one-liners matter with AI agents
2:33:22 Wrap-up and practice for next week

`#linux #hacking #overthewire #commandline #ssh #bash #cybersecurity #terminal #wsl2 #github #beginners`

## Category

Science & Technology

## Transcription

[00:00:00] uh okay we're recording now uh thank you for joining everybody um we are starting
[00:00:08] a series of videos which will probably keep going forever i mean you know me i start to
[00:00:15] stop things all the time but this year we are trying something brand new so you're here on
[00:00:21] the first day day zero we start counting at zero in my world and we are and yeah this is the
[00:00:29] obligatory hoodie just for the hell of it. We're going to start to learn the terminal so that we
[00:00:36] can hack and do things, you know, learn hacking. When I, I've been asked many, many, many times
[00:00:42] throughout my life in different capacities that I, if I would learn to teach people to learn how to
[00:00:47] hack. And usually they don't mean that they want to hack. They just want to do things that feel
[00:00:52] like hacking. So they want to use the command line and they want to use the terminal. They want to
[00:00:57] make magical things happen and other people don't understand they want to be
[00:01:00] that that kitty cat you know slamming on the keyboard with the green stuff
[00:01:04] flashing across the screen and they interpret that as hacking so full
[00:01:09] disclosure if you are here because you're a security professional or you're
[00:01:13] working in the cybersecurity industry and you're like this isn't hacking what
[00:01:16] the hell just understand this is this is a hacking operations introduction for
[00:01:24] absolute beginners because it's fun it's really fun it's fun to learn how to use
[00:01:31] the terminal it's fun to be powerful from the command line and because it's
[00:01:37] fun it makes you want to keep doing it and learn the thing it's more fun when
[00:01:41] you have something to do that's interesting that you want to do that then
[00:01:45] triggers you to want to learn how to do it rather than forcing somebody to learn
[00:01:50] something and then turning around and, you know, not really telling them why for a long time. So
[00:01:59] I'm taking this approach. If you don't know who I am, you can go watch my other videos on
[00:02:04] Twitch and stuff. But the purpose of this is really for me to reproduce what happened for
[00:02:10] 10 years at my, 8 to 10 years at my, at the company that I started to help people learn,
[00:02:16] which is to, you know, I started a way,
[00:02:21] it's kind of a gingerbread house,
[00:02:22] a way of doing it, come learn to hack,
[00:02:24] and then you can learn to code and hack and get a job.
[00:02:28] And I'm very proud to say that well over 500 people
[00:02:32] have started out wanting to set up a Minecraft server
[00:02:35] or a hack and gone on to write firmware and assembly
[00:02:38] and see for Garmin or work for NASA and stuff like that.
[00:02:42] So the purpose of this is actually to educate.
[00:02:49] And I know that's really boring.
[00:02:51] So if you're young and you're watching this, like, I'm not watching this.
[00:02:55] I'm not watching this old teacher dude with a hoodie on.
[00:02:58] Okay, I'll take the hoodie off.
[00:03:00] How about that?
[00:03:00] Really, I'm just an old guy who likes to see people learn.
[00:03:05] And this is my way to trick you into figuring out somebody to do it.
[00:03:09] And by the way, it's really fun.
[00:03:10] It's fun for me.
[00:03:11] It's fun for everybody that I've ever done this with.
[00:03:13] So we're going to follow that approach.
[00:03:15] Put the hood back on.
[00:03:17] Put the hood back on.
[00:03:18] Put the hood back on.
[00:03:19] Maybe later.
[00:03:21] And we're going to jump into it.
[00:03:27] Do it.
[00:03:27] Okay, fine, fine.
[00:03:31] My chat is there.
[00:03:33] My chat is like beating me up because I took my hoodie off.
[00:03:39] I think the hoodie is funny because I have never met an actual security professional who has worn a hoodie with a hood on.
[00:03:46] Ever.
[00:03:47] And I've known a lot.
[00:03:49] I've caught hackers.
[00:03:51] I've submitted them to security departments for the bank.
[00:03:53] I've reported them across the international waterways.
[00:03:58] I've hacked several people that I can't talk about.
[00:04:01] So, you know, that's all I'm going to say about that.
[00:04:06] There's a lot that I can't say, obviously.
[00:04:09] Um, but, uh, this entire thing is really fun. So basically hacking, the term hacking, you'll find
[00:04:18] this, there's tons of stuff about this. Hacking is really making something do something it's not
[00:04:25] supposed to do. That's what hacking really is. And then there's cracking, which is breaking into
[00:04:32] something, right? And, um, I have lots of stories about that. You'll probably get some stories
[00:04:37] through all this and I'm going to throw them in there on occasion. But mostly if you want stories
[00:04:42] and stuff, you're going to have to, I'm going to try really hard. My chat's going to help me stay
[00:04:46] on point here. And I'm going to try to keep the stories to my breaks. So I'll hit the pause button
[00:04:55] on the video or to my coworking or any other time when my bike rides is like that. So this is,
[00:05:03] So let's talk about the other questions when where how and all that so the first thing is when so the current schedule is
[00:05:11] 10:00 a.m. Eastern that's New York time
[00:05:15] To about 1:00 and if you want to join the live stream you have to come to twitch
[00:05:21] I no longer live stream to anything, but twitch for lots of reasons that I won't get into now
[00:05:27] but mostly for the interactivity and
[00:05:33] That's going to be the way it is. Those three-hour streams will likely boil down to anywhere between 60 minutes to all three hours in video that will then be put on YouTube. You're probably seeing this video on YouTube right now.
[00:05:49] And those videos will be processed by AI to produce chapters and transcriptions, full transcriptions, that are available in my GitHub repo at github.com, g-i-t-h-u-b.com slash r-w-x-rob slash videos.
[00:06:13] So if you go in there you'll be able to find references to the latest video
[00:06:16] But mostly you'll be able to just use the video that's been posted to YouTube. It will have chapters
[00:06:22] It will have hashtags and we'll have a title that you recognize and as we keep going. I may add a playlist
[00:06:28] I'm disinclined to add playlists because they sometimes can create a problem
[00:06:34] For people when they get out of order or something like that
[00:06:39] And I know I can probably have the AI help me do that, but I haven't decided on that
[00:06:43] So that's the time. You need to come here for that. That time, the 10 a.m. Eastern time,
[00:06:50] seems to work out for the most people. It works out just for everybody. And so if you can't make
[00:06:59] that time, you probably have already found out that you can come to the YouTube channel and get
[00:07:05] that. If you have questions, though, about anything and you want to come ask them, we do
[00:07:12] not have a discord server and we likely will not have one i don't know if we're going to go with
[00:07:18] that or not so the main way to contact anybody here including me is my live stream on twitch
[00:07:26] i'm generally there anywhere from 3 to 12 hours a day yesterday i streamed for 15 hours
[00:07:33] so you can come in and ask questions depending on what's going on sometimes i can't always read the
[00:07:39] chat so if you have questions you can come in and ask you may not know this
[00:07:46] but the the twitch platform is also fully IRC capable so if you want to use
[00:07:55] internet relay chats to connect to it and just to be you know text only you can
[00:08:00] do that and you can actually see several of the people that are connected here
[00:08:05] some of these people are connected to rc and they're showing up in stream avatars which is
[00:08:10] kind of a fun little thing that we have running in the background when you know doing co-working
[00:08:15] or on a bike trip or something like that are you gonna did you make us all dance you're gonna make
[00:08:22] us all that yeah there you go okay so you know there's lots of reasons to come into the to to
[00:08:27] the rwx rob stream i i hope that you'll come in um i i really appreciate the company and
[00:08:34] obviously the money, which barely pays for my modems, by the way. Still not quite paying for
[00:08:41] that. So I'm still not making any sort of money on streaming, but, you know, please come on in.
[00:08:48] We're going to talk about GitHub as well. I already talked about it once, but if you go out
[00:08:53] to the GitHub site for the videos, you can go out there and like the video. Before, so we talked
[00:08:58] about when, we talked about where. So where is on Twitch and YouTube and GitHub. There's one other
[00:09:04] place to go on GitHub. So this particular series is going to be, the notes for this are captured
[00:09:13] in rwxrob slash learn dash hacking on GitHub. So you might want to go there and star it and
[00:09:24] everything and today at the end of the day we're going to talk about github why you should have an
[00:09:30] account there and and you know how to use the account to take notes and to follow each other
[00:09:36] it's kind of a social uh media platform for all developers so you really need to have an account
[00:09:44] there people have opinions about github versus other things doesn't matter you still need a github
[00:09:51] Let's get going. How are we going to do it? Well, we're going to make a lot of little tiny fun
[00:09:59] programs when we get into the programming part of it. We're going to be programming in Bash and
[00:10:03] potentially Python, maybe a little bit of C as well. The main thing we're going to do is this
[00:10:12] very, very simple website, overthewire.org slash bandit. I don't know who put this together. I
[00:10:20] should probably give them credit. People have been using this thing for 20 years. It has not
[00:10:24] been updated. It doesn't cover all the bases, but it is pretty fun. It's pretty fun to do for your
[00:10:30] first time, and it gives you a challenge to make you want to go do something of it. It's also out
[00:10:37] there available for everyone. For years, I have been working on an equivalent of this that's built
[00:10:43] upon Easter eggs and solving challenges and then getting the clue for the next challenge.
[00:10:49] And at some point, I might actually put together that game.
[00:10:52] I would love for you to come help me do that.
[00:10:54] If you want to help me make a game, and it would have to be a game.
[00:10:59] It would have to be fun.
[00:11:00] It would have to be targeted at people who are 13 and older to make those kind of things.
[00:11:07] Stephen Van Acker is the creator of Over the Wire.
[00:11:09] Thanks.
[00:11:09] Thank you for that.
[00:11:10] So, yeah.
[00:11:13] All right.
[00:11:14] So we're going to go over that.
[00:11:16] And I'm not going to read the chat because they're being jerks again, like they always are.
[00:11:20] They think that all the stuff I just said is a waste of time.
[00:11:23] So I'll let the YouTube people be the deciding factor on that.
[00:11:29] All right, so the first thing we need to do is we need to go get a Unix and Linux terminal.
[00:11:33] And we need to know what that is.
[00:11:35] We're not going to get into a lot of the explanation here.
[00:11:37] We're actually going to go do it.
[00:11:38] So I am on a Windows machine using WSL2.
[00:11:45] And if you are on a Mac, you already have everything you need.
[00:11:49] You really don't need much more than that.
[00:11:52] To get started for this, okay?
[00:11:55] Somebody's going to see that in the comments and they're like,
[00:11:58] you're going to need a lot more than that.
[00:11:59] But to get started, to do what we want to do, you only need a terminal.
[00:12:04] And the terminal that comes on your computer is plenty good.
[00:12:07] And you need to be able to open the terminal.
[00:12:11] That's really it.
[00:12:14] If you have Windows, you don't necessarily have to have WSL2, but you probably should get it.
[00:12:22] You do not need a Mac.
[00:12:25] In fact, I'm doing this on WSL2.
[00:12:28] My preferred platform these days is actually not even...
[00:12:32] I prefer my WSL2 machine over my Mac and also over my Linux desktop.
[00:12:39] The only thing I'm going to say about that is that you have permission to not like Linux Desktop.
[00:12:45] If you are inclined to go ahead and install Linux Desktop and go through all the steps for doing that, fine, that's great.
[00:12:59] It's a great way to learn, but please don't make other people feel less than for just using the terminal that they already have.
[00:13:09] You can't, on Windows you have to get Linux though, and so the fastest way to do that is with WSL2.
[00:13:16] There are lots and lots of ways to get Linux, and this is not the place to talk about that.
[00:13:27] If you want to dive into that question about how to get Linux on your computer, please, that's the purpose of this.
[00:13:37] eventually you'll want to do this.
[00:13:39] I've helped people do it and then they've tried
[00:13:41] six different flavors of Linux
[00:13:43] before the week was over on the laptop.
[00:13:45] Normally, for security of any kind like this,
[00:13:49] we would be putting a virtual machine engine
[00:13:52] like VMware, VirtualBox, or even KVM on the machine,
[00:13:56] and then we would run Linux in that.
[00:13:59] Another way would be to run Linux inside of a container,
[00:14:03] sometimes called Docker containers,
[00:14:06] Although Docker is out of favor these days, so just containers with Podman or something.
[00:14:10] That is another way to do it.
[00:14:13] To set up all of that stuff takes a tremendous amount of time.
[00:14:18] So the only thing I'm going to tell you is you need to get Linux and Unix Terminal,
[00:14:25] and you need to pick which flavor you want.
[00:14:29] Okay, so I'm not going to make that decision for you.
[00:14:34] And I'm not going to put that in the video.
[00:14:36] I'm not going to put that in the video.
[00:14:38] In order for you to get started with me today, you just need to have Linux somehow.
[00:14:45] Linux or Unix.
[00:14:47] Macintosh is, macOS is already Unix.
[00:14:52] So when you open it, you open a terminal on Mac, you are already ready.
[00:14:56] On Linux, if you install Linux, you obviously already have it.
[00:15:00] So just open a terminal.
[00:15:01] On Windows, you don't have Linux.
[00:15:04] or Unix, so you have to install it.
[00:15:06] But it's already on there.
[00:15:08] You just have to enable WSL2.
[00:15:10] And these days, that boils down to opening up your command
[00:15:15] shell and typing WSL space dash dash install.
[00:15:21] And it will go for it.
[00:15:25] So that will get you everything you need.
[00:15:29] And you can use the terminals that come with the computer
[00:15:32] if you want.
[00:15:34] most people will rabbit hole down the path of fixing up their terminal and picking it out and
[00:15:43] fighting over what terminal to use and setting up their colors and all of that stuff. And we
[00:15:48] eventually will get there. We'll talk about all that stuff, but we're not going to require that
[00:15:52] up front, okay? And I've made videos about setting up my computer already. So if you want to watch
[00:15:59] those videos, there's like a four-hour video of me setting up WSL2 on this computer that I'm running
[00:16:05] right now and setting up the colors and setting up was term and coming up with my .files for bash
[00:16:12] and all of that. So if you want to attempt to follow that and understand what I'm talking about,
[00:16:16] you can go find that video. We're not going to do it here. And I'm already kind of over time
[00:16:23] talking about that. Okay, so I'm assuming when you start that you have a terminal and you have
[00:16:30] access to the Unix command line. Okay, so let's go ahead and get to know the Unix command line a
[00:16:37] little bit better. There's a lot of ways to do this. So first of all, what is a command line?
[00:16:46] command line is just a way to execute commands for into the shell so ls will list all the files
[00:16:54] okay that's a command this this you can do this in any language in any form uh that is the
[00:17:01] definition of a command line sometimes called a REPL uh R-E-P-L and that stands for read
[00:17:09] evaluate print loop and we will actually write code that does this um so what it is so
[00:17:16] you the the program the shell it's called the shell is what runs the command line and the shell
[00:17:24] there's a reason it's called shell but it's hard to explain the shell waits for commands it sits
[00:17:31] around and it waits for you to type in something it reads what you typed in it evaluates it and runs
[00:17:38] it it does whatever the command is and then it prints usually to the screen what it did so in
[00:17:47] the case of ls it reads about and it prints it so this idea of the command line is going to be
[00:17:53] fundamental to everything we do and we're gonna there's a lot of ways you can learn more about
[00:17:57] the command line and as we go through over the wire we will read some of those things so
[00:18:06] Let's actually do that. I'm going to open up. I'm going to use a program called links to open up
[00:18:13] overthewire.org slash bandit. And whoops, I think I need to go to overwire myself. All right, so there
[00:18:24] we go. We got over the wire and it's going to redirect me. I'm going to hit enter. Okay, so now
[00:18:28] I have the text version of this program. So I'm using a terminal-based browser. There's two of
[00:18:34] them. One is Lynx, L-Y-N-X, and there's also W3M. Those are the two that I recommend, but you make
[00:18:41] your own decision, and we will eventually configure those sorts of things, but for now, you know,
[00:18:48] those are the things. Why would you want to use it? Mostly I want to use it because it's faster
[00:18:52] to browse, and the text is consistent, so I don't have to sift through different font styles, and
[00:18:59] my eyes can scan pretty quickly. I've been doing this for years, but occasionally you want to see
[00:19:04] something in the web browser so in this case you type a comma and it opens it up
[00:19:10] in the web browser the graphic web browser and you can see that other than
[00:19:14] the advertising they put here they didn't really do much because it's
[00:19:19] supposed to be kind of a hacker site so I'm gonna zoom in a little bit so you
[00:19:22] can see and you can see they have these games that they've been making over time
[00:19:28] if this list has never really grown I think in like 15 years it hasn't really
[00:19:31] grown, which is why I think if you would like to help us build a new version of this someday,
[00:19:37] I think it would be a lot of fun. So Bandit is the one we're going to do. There's all the levels,
[00:19:43] you know, thousands of people have done Bandit. And we are going to just do it. So there's a
[00:19:51] number of things on the screen right away that you're going to see. You're like SSH. Well,
[00:19:55] what is that, right? So we need to be able to connect to this particular place. What does SSH
[00:20:05] even mean? But let's go back for a second to this. The War Games Offer, I'm going to read the text
[00:20:14] version because it's easier to read. So I'm going to go back. Let's go to Bandit. All right, so
[00:20:22] Bandit. The bandit war game is aimed at absolute beginners. It will teach the basics needed to be
[00:20:27] able to play the other war games. If you notice something essential is missing or have ideas let
[00:20:31] us know. Note for beginners. Okay pay attention to this stuff. This game like most other games is
[00:20:37] organized by levels. You start at level zero and try to beat or finish it. Finishing a level results
[00:20:43] in information on how to start the next level. The pages on this website for level x contain
[00:20:47] information about how to start level X from the previous level. The page for level 1 has
[00:20:52] information about how to gain access to level 0, etc. All levels of this game have a page on the
[00:20:58] website and they all are linked from the side menu of the left part of the page, which you can't see
[00:21:03] because we're using a text-based browser. This is important. You will encounter many situations in
[00:21:09] which you have no idea what you are supposed to do. Don't panic. Don't give up. The purpose of this
[00:21:15] game is for you to learn the basics. Part of learning the basics is reading a lot of new
[00:21:21] information. If you've never used a command line before, a good first read is the introduction to
[00:21:29] user commands. And we're going to go read that in a second. Let me comment here. So I can't
[00:21:36] overemphasize this enough. Part of the fun is honestly learning something new. And to do that,
[00:21:43] have to read. Now, I know for a lot of you, you don't like to read, but if you want any hope of
[00:21:51] ever being a hacker, you are going to be reading and digesting information constantly. In fact,
[00:21:57] yeah, my chat has reminded me of a common acronym in hacking circles, in any circles,
[00:22:05] text circles. RTFM, read the fancy manual. And you'll get hackers and people that will tell you
[00:22:15] this. Like, you just need to go read the manual, dude. The red team field manual. Yeah, people have
[00:22:21] made up all kinds of things for that particular thing. One of the things I find the most impressive
[00:22:25] about Over the Wire is that rather than trying to teach you everything and say, oh, hey, here's what
[00:22:32] the command line is, they literally link you to the manual. So if you click enter on this,
[00:22:39] it takes you to manpages.ubuntu.com. And so I've got it open here in the text-based browser.
[00:22:52] And when you look at this, you'll be like, what? That looks like a man page. So what's a man page?
[00:22:58] ManPage is short for manual pages. These things have been around since the Unix days dating back
[00:23:05] to the early 80s, late 70s. And you've got an entire manual. In fact, the very smart people
[00:23:18] who taught me Unix when I first started had printed these things. They had printed the Unix
[00:23:24] man pages and they had them on the shelf. These are free manuals, exhaustive manuals with complete
[00:23:32] detail. They're very dry. They're very hard to digest. They're very dense, but they cover
[00:23:38] everything. And before you put aside the manual and say, oh no, I'm going to go buy some book
[00:23:43] that's easier. Just know that some stuff is not covered in those other books. I've, for example,
[00:23:50] command completion using complete dash capital C,
[00:23:53] I learned that by reading the bash,
[00:23:56] which is one of the shells, man page.
[00:23:58] And that was the only place I've ever read it.
[00:24:00] And I've read hundreds of books about Unix and Linux.
[00:24:03] So don't, you know, not do it.
[00:24:07] Make sure you go ahead and give that a try.
[00:24:10] So, you know, what's funny is I am seeing this information,
[00:24:16] but I don't see it actually on their information.
[00:24:19] I think it, what's going on here?
[00:24:22] Why am I, oh, 'cause I didn't click on it, here we go.
[00:24:25] So like most beginners, here's the levels
[00:24:27] introduced into this command.
[00:24:28] So here's the graphic version if you want.
[00:24:31] And it's, of course, it's taking just as long to load now.
[00:24:34] This is probably because it's running
[00:24:36] on the Ubuntu servers, they're a foundation.
[00:24:40] So this is manpages.ubuntu.com and if you go here,
[00:24:44] this is literally all of the manpages.
[00:24:46] Now, once you get Linux on your system, most of this stuff will already be there.
[00:24:51] And it's important that I make a note here, even though man pages originated from Unix
[00:24:56] and they're also followed over on Linux, what's in those man pages is considerably different.
[00:25:02] For example, the mkdir command, which makes a directory, is different on Unix from Linux.
[00:25:12] And there are very, very subtle differences, but they're significant enough
[00:25:16] that you should know this.
[00:25:17] For example, make-dash-p, which creates parent directories,
[00:25:20] does not exist on BSD Linux, which is what Macs are.
[00:25:25] So, you know, when you're reading these things,
[00:25:28] don't worry because you're going to be connecting
[00:25:31] to a Linux machine from your terminal.
[00:25:34] In fact, because you're connecting to another machine,
[00:25:38] you really don't even need a terminal.
[00:25:41] You could use something like PuTTY, P-U-T-T-Y,
[00:25:45] to connect to that machine and just start learning all of this stuff from the command line
[00:25:51] without even installing Linux or WSL2 if you wanted to.
[00:25:56] In fact, it might be worth doing that today just to show you how you can get started.
[00:26:02] You can pretty much run Putty from everything.
[00:26:04] I don't know. I have kind of mixed feelings about that though,
[00:26:09] because it's probably time for you to get your terminal ready and set up.
[00:26:13] So, here we go. Here's SSH information. It gives you the SSH information, but it doesn't teach you
[00:26:19] how to connect to this. It assumes that you know how to do that. So, you know, how are we going to
[00:26:29] do that, right? So, I'm going to do what you guys would do. It's like, how do I connect to SSH?
[00:26:38] To connect the remote server using SSH, open your terminal and run SSH.
[00:26:42] Gather the connection details.
[00:26:44] Okay, let's do it.
[00:26:45] How do I open a terminal?
[00:26:46] Okay, so if you're on a Mac, you're going to push the...
[00:26:52] Do you guys know on a Mac you can push the Mac in space and it pops up the little thing?
[00:26:57] Then you type in there, type terminal in there and hit enter.
[00:27:00] And it'll pull up a terminal.
[00:27:01] You'll probably want to resize it.
[00:27:03] At some point, you'll want to add colors and stuff.
[00:27:06] But for now, just open the terminal.
[00:27:08] And you'll see, you'll be able to type SSH in there to check.
[00:27:12] And if you want to just check, just type SSH, enter,
[00:27:14] and it will tell you whether it's on there or not.
[00:27:16] It's on every system.
[00:27:17] If you're on a Windows machine, you can type the Windows key and type a terminal,
[00:27:24] and it will pull up a terminal, and you will get PowerShell by default.
[00:27:29] This is only if you haven't done install WSL.
[00:27:34] And then you can do WSL install, I think.
[00:27:38] Yeah, it's already on.
[00:27:41] And then you can put Ubuntu on there so that you can then start to run the bash commands from the terminal.
[00:27:49] And at that point, if you open up the terminal like this, you can type bash, and that will get you into a bash terminal, right?
[00:27:59] But strictly speaking, you don't need that.
[00:28:02] Specifically speaking, you can be in PowerShell, which is Windows shell, which is horrible,
[00:28:07] but you need to learn it if you're a hacker, it's required, but it's not really good for
[00:28:12] interactive shell sorts of things.
[00:28:15] But if you just go to your terminal and get PowerShell, you can do SSH from here and you'll
[00:28:20] get the SSH command, okay?
[00:28:22] So that covers Windows and Mac.
[00:28:25] If you have Linux, you already know, you just open a terminal and type SSH, okay?
[00:28:29] There is another option for the older school people who might not have Windows 11 or might
[00:28:33] not have SSH, and that's a tool called Putty.
[00:28:37] There are still a lot of people that use Putty.
[00:28:41] You can download Putty and put that on your computer.
[00:28:43] I'm going to go ahead and do it really quick just to show people the difference.
[00:28:49] And we're going to install Putty.
[00:28:52] is more of a windows thing but i i can tell you for a fact that lots of people who have been
[00:29:00] technologists their entire lives are still using putty and only putty to connect to a machine that
[00:29:06] has secure shell i'm going to go ahead and say yes finish okay so now it's let's see uh select
[00:29:14] an app to push the phone no i don't i don't want to open any files okay so uh so now you can push
[00:29:20] windows button and push putty and it should pull up the putty app you get this hard to read app
[00:29:26] because of my resolution sorry about that and then here it says put in your host name and the port
[00:29:32] well let's go back to our web page we can do that so over the wire bandit we need to go we can cut
[00:29:37] and paste this bandit labs over the wire copy and we can put that in the putty and whoops yeah no
[00:29:46] And the port, it's got a special port, so you have to change the port.
[00:29:49] Normally it's port 22.
[00:29:50] That's important because if you're scanning for SSH on a system, you want to scan for port 22.
[00:29:56] You don't know what a port is yet.
[00:29:57] A port is like the door to the computer, and the computer has multiple doors, and each door has a number.
[00:30:03] That's what, in the fact, the word port in French means door, so you can think of it that way.
[00:30:07] So we're going to open that door.
[00:30:09] We're going to accept.
[00:30:11] So it's asking you, hey, I've never connected this machine before.
[00:30:15] do you want to remember it and and then so you're gonna say yes that's okay to do that's not you're
[00:30:21] not being hacked or anything and you can actually usually um i can't remember how to do it you can
[00:30:29] definitely resize i just don't remember how to resize i don't remember how to resize putty does
[00:30:35] anybody remember anyway but here it says login as right and all this information is in the level
[00:30:44] So we're going to go back to that.
[00:30:46] So I've covered the three different ways to get SSH, I mean, four, if you count Linux.
[00:30:51] Those are all the different ways that you can start playing Bandit.
[00:30:53] So the reason I wanted to show Putty is because there may be educators out there who want to do some of this stuff with their kids.
[00:31:01] And they don't want to, you know, they don't have Windows Terminal or they don't want to install WSL or they don't have permission to do so.
[00:31:09] You can run PuTTY by just downloading the PuTTY.exe
[00:31:13] without using the installer that I just said.
[00:31:14] You can actually download the .exe file onto your desktop and run it.
[00:31:19] And that does not require you to have admin permissions.
[00:31:22] Is it Control Plus?
[00:31:24] I thought I did Control Plus.
[00:31:26] Yeah, mine's not working.
[00:31:29] Yeah, I don't know why.
[00:31:33] Anyway, so we're going to close PuTTY first.
[00:31:36] Are you sure you want to close this session?
[00:31:38] Again, so, but if you have a command line terminal already of some kind, whether it's PowerShell, it's the same thing.
[00:31:45] We can type SSH bandit.labs.over the wire, and it'll connect.
[00:31:56] You say yes, whoops.
[00:31:58] I say, I want to say yes to this.
[00:32:01] Please type yes.
[00:32:03] Okay, fine.
[00:32:03] This one I can zoom in, though, so let's do that.
[00:32:07] I'm using PowerShell, but I already told you, you're probably not going to be doing that.
[00:32:11] I got permission denied, because why?
[00:32:14] Because I tried to connect to the wrong port.
[00:32:16] So I need to connect a port 220.
[00:32:18] So I'm going to have to look up what that is.
[00:32:21] Now, how would I do that?
[00:32:22] I don't know how to do that.
[00:32:23] Man SSH.
[00:32:25] Let's see if it has it.
[00:32:27] Searching for help.
[00:32:30] It doesn't have it because it's PowerShell, which is dumb.
[00:32:32] But we can do this.
[00:32:34] Let's go back to our over the wire.
[00:32:36] I'm trying to do things that you would do.
[00:32:38] So we're gonna go to how to connect to SSH.
[00:32:42] We got that.
[00:32:43] Where's our over-the-wire bandit?
[00:32:44] Okay, let's go back to the introduction user commands.
[00:32:49] So, oops, we already have that, nevermind.
[00:32:51] Let's go here, and then let's search for SSH.
[00:32:55] And we're gonna search for SSH, it's gonna take forever.
[00:32:59] Okay, there's the SSH man page,
[00:33:01] open shell remote login client.
[00:33:02] Okay, let's click on that.
[00:33:06] -H works, I know it does, but they don't know that yet.
[00:33:10] So the main place you should go for help information
[00:33:13] is to the man pages.
[00:33:15] And since we just started out,
[00:33:17] you don't know about other things.
[00:33:19] So this is where you can go read the man page,
[00:33:21] and here you can see all the commands, right?
[00:33:23] And while you're here, you can see
[00:33:25] that -H is probably supported.
[00:33:27] In fact, almost every program supports
[00:33:31] an argument called -H or -help.
[00:33:35] That'll give you your options, but it's not very useful.
[00:33:38] It's like, well, what am I doing?
[00:33:38] But you really don't need it for anything more than this, the dash P port.
[00:33:42] So now we know to set up the port.
[00:33:44] And, you know, there's so much to talk about here.
[00:33:50] But, again, reading, right?
[00:33:52] What is SSH?
[00:33:54] What does it do?
[00:33:54] If you see here, I don't even have to do dash P.
[00:33:57] You see that there's an option to put the port after a colon.
[00:34:00] And that's a very common thing to do.
[00:34:03] So let's try that.
[00:34:04] Let's try, let's go push the up arrow. I'm pushing the up arrow to go back to my history.
[00:34:09] SSH bandit over the wire, colon, two, two, two, zero.
[00:34:13] Well, now let's try that. I could have done -p, or I could do colon.
[00:34:17] Which is very common. It's very common in Unix and Linux to have multiple ways of doing the same thing.
[00:34:22] So, sometimes it doesn't work out.
[00:34:26] Um, it could be that this SSH doesn't support that, that, that method.
[00:34:31] Oh, wait, wait, wait, if we do that, we have to have ssh in the front.
[00:34:35] sh colon slash slash.
[00:34:37] I didn't read.
[00:34:39] I didn't read it.
[00:34:40] It says ssh user.
[00:34:42] By the way, if you haven't noticed, the brackets in usage information, the brackets mean it's
[00:34:48] optional, okay?
[00:34:49] So that means you don't have to do it.
[00:34:52] So here we are on Bandit.
[00:34:53] You are trying to log into the ssh server with a username that does not match the Bandit
[00:34:57] game.
[00:34:57] Backhand Gibson.
[00:34:59] Okay, so why is it saying that?
[00:35:01] You see here it's trying to do Robma. Where did they get that username from?
[00:35:04] It got that username because that's my user on this computer, which is something to note.
[00:35:09] All right, like where am I getting this?
[00:35:11] Okay, and by the way, let's take a side quest here before we get into Bandit, okay?
[00:35:16] We've just talked about a lot of stuff.
[00:35:19] Thank you for the follows.
[00:35:21] We've just talked about a lot of stuff, and you're like, and I'm just going to say, I hope you're taking notes.
[00:35:26] All right, this is a rabbit hole that's important.
[00:35:30] how do you take notes? How do you take notes right now? Because we're going to be taking
[00:35:39] a lot of notes and we already just had a bunch of notes. I don't care how you take notes.
[00:35:45] You can do a search on the internet for the best way to take notes and you'll get
[00:35:50] religious debates about the best editors and the best way and the best way to organize your notes
[00:35:56] and all of that stuff and AI and all of that. Okay. And by the way, I want to say something
[00:36:00] that I forgot to say earlier. We are not going to use AI for any of this other than searching
[00:36:05] in the web, which has got Gemini at the top and we can't avoid it. And we're deliberately doing
[00:36:10] that. You can solve all of this with AI and you should use AI to help you learn, but don't ask AI
[00:36:18] how to solve the level. The whole point of this is to teach you to think. And using AI, disengaging
[00:36:23] your brain to use AI is a really bad idea because it'll teach you not to validate what the AI is
[00:36:29] doing and stuff and a lot of people have asked me the question well is it even worth learning all
[00:36:34] this with AI absolutely because you have to know what the AI is doing it's like it's like it's like
[00:36:40] being the manager and hiring a bunch of interns to do the work and not being able to direct the
[00:36:46] interns because you don't know what they're doing that's a bad idea so yeah you need to you need to
[00:36:53] learn that something I'm not saying don't use AI you need to absolutely learn to use AI but that
[00:36:59] is not covered in this series. So all of the series I'm doing, I'm doing a game dev series
[00:37:05] tomorrow, 2D game dev, HTML5, and we're going to do hacking, you know, like this. I'm also doing an
[00:37:13] upscaling for veterans, and we're going to be learning C and assembly on microcontrollers,
[00:37:17] if you like that. And in all of those things, we are not really going to use AI. We're going to do
[00:37:24] that. We're going to keep learning it, but there's a different series that I'm going to use this
[00:37:29] about, and I'm going to make that series about how I personally use AI to do my daily job and how you
[00:37:35] should probably learn to use AI to learn, but that's going to be a separate series and I'm going
[00:37:43] to make separate videos on that. Okay. So, um, so this, we're already in bandit. How are you going
[00:37:50] to take notes. And I'm going to go ahead and at this time, I'm going to jump ahead to something
[00:37:57] I was planning on covering later. And I'm going to talk about GitHub. Okay. So let's go to GitHub
[00:38:05] on the web browser, github.com. Again, I'm assuming you've never used it before.
[00:38:11] When you go to GitHub, let's do this in a new browser. So it looks like how it would be for you.
[00:38:19] so uh what do i do open guests or something
[00:38:24] let's see open guest profile so if you go to get don't do guest profile do your actual profile
[00:38:33] go to github oh my god my eyes i'm so sorry everybody so wait what
[00:38:42] oh my eyes okay this is where you need to go now i'm going to close it
[00:38:49] I can't... I know. I know. I'm so sorry, everybody. Apparently GitHub has not caught the memo that
[00:39:02] nobody does white backgrounds anymore. Your whole room lit up. I'm so sorry, y'all.
[00:39:14] Yeah, just say no to white mode.
[00:39:17] Anyway, once you get an account on GitHub, you'll then be able to go there and it'll tell you all the stuff you have and where you are and everything.
[00:39:28] And you'll be able to create what's called a repo.
[00:39:31] And there's many ways to do that.
[00:39:34] But the easiest way to do it, I'm just showing you this right now because this is one way to take notes very reliably.
[00:39:40] Okay.
[00:39:42] You can click on the plus and say, I want a new repo, and you can say bandit notes, right?
[00:39:52] And it tells you whether it's available, and you can put whatever you want.
[00:39:55] Make it visible.
[00:39:56] You can make it private if you want, or public.
[00:39:59] I'd suggest probably making it private so that people don't think that you're a newbie.
[00:40:03] So we're going to make it private.
[00:40:05] And then you create the repository.
[00:40:09] And, you know, I skipped over creating the account.
[00:40:12] And then once you have it, you can start using a code space if you want.
[00:40:16] You can do all of these things to use it from the command line.
[00:40:20] You can actually edit the notes from the command line.
[00:40:22] You don't know how to do that yet, but you'll learn that.
[00:40:26] You'll learn that.
[00:40:27] We're definitely going to go over it.
[00:40:29] And they did that to change the hash algorithm.
[00:40:33] I think they finally did, yeah.
[00:40:34] So you can use post-quantum, yeah.
[00:40:39] Don't put secrets in your notes. Don't put passwords in your notes. Even if it's private, you shouldn't put secrets too much in there. The over-the-wire bandit stuff, you know, putting the passwords for that in there in private is probably fine since it's kind of a public thing. But you would never do that with actual, you know, systems passwords or account numbers and stuff.
[00:41:02] And by the way, if you want to hack, I probably shouldn't say this, but if you want to hack pretty easily, just go search for stuff in GitHub, across all of GitHub, the millions of repos, for the secret, the names of the secrets, and you'll find like several hundred of them.
[00:41:18] Just because no one knows better, all of the other people who literally save their passwords in public on GitHub because they are not you.
[00:41:30] So this is for educational purposes only, so yeah, so it's kind of okay.
[00:41:35] These commands over here, you can read about them.
[00:41:37] Remember, you're going to be doing a lot of reading about it.
[00:41:39] In fact, what is Git?
[00:41:40] Let's go read the man page about Git, shall we?
[00:41:43] Let's go read it.
[00:41:45] Let's read the man page about Git.
[00:41:49] It takes so long because it's running on an Ubuntu machine.
[00:41:53] Probably overtaxed.
[00:41:55] Manning the pages, yes.
[00:41:57] What is Git?
[00:41:57] Let's click on Git.
[00:41:58] So, this stupid content tracker.
[00:42:02] Has that always been in the man page?
[00:42:06] Has that always been in the man page?
[00:42:10] I did not know that.
[00:42:12] That's kind of an Easter egg.
[00:42:16] Look at this stupid content tracker
[00:42:19] that Linus Torvalds, the creator of Linux, made.
[00:42:24] I'm sorry, Linus Torvalds.
[00:42:28] Linus is the youtuber Linus is the guy who made Linux and
[00:42:32] It's pronounced that way because that's how you pronounce Linux and
[00:42:36] By the way, if you want to learn get do the get tutorial hands down the best resource ever
[00:42:42] You're gonna find millions of people out there on the YouTube and everything trying to teach you all this stuff
[00:42:48] Just go to the source my friends go to the source
[00:42:51] Use the source
[00:42:54] So we're gonna go to the source get tutorial
[00:42:58] Oh, I don't have it. How do I get it?
[00:43:01] Well, you can figure that out. I'm not gonna do that right now. I know we will do it eventually though
[00:43:07] I promise so see the good tutorial actually you can just click on it here and read it through the web browser what?
[00:43:12] Reading reading man pages through the web browser
[00:43:17] will get certain people to
[00:43:19] Look at you askance as if you're strange
[00:43:23] Because man pages are designed to be consumed in the terminal
[00:43:28] and waiting around for them to render.
[00:43:31] I mean, they're designed to be consumed anywhere.
[00:43:35] As I said, the people who taught me printed these out
[00:43:38] and had massive, massive,
[00:43:39] and they would like flip through the paper pages to find it.
[00:43:41] So, you know, the brilliant people that invented man pages
[00:43:46] made them in something called RAW for Shroff
[00:43:49] that it was a language that's very, very weird.
[00:43:51] You probably would never want to learn it,
[00:43:53] but it allows these things to be printed,
[00:43:55] to be turned into documentation on the web
[00:43:57] and to work from the terminal.
[00:43:59] So, brilliant idea.
[00:44:01] And it's one of the many brilliant concepts
[00:44:04] behind stuff that's been made for Unix and Linux.
[00:44:06] So, welcome to the community of people
[00:44:09] who think through things well.
[00:44:11] And the hacker mindset,
[00:44:14] which is why we're doing this,
[00:44:16] is helping to develop the hacker mindset.
[00:44:18] Man git.
[00:44:19] Let's see if we have git.
[00:44:20] Okay, there's git.
[00:44:21] This is what a git man page looks like.
[00:44:23] Okay, so I don't have my highlight.
[00:44:27] though for some reason. I normally have highlighting. I lost it. I'm gonna have
[00:44:32] to go tell my .files to work on it. I'm gonna just give me a second here. I'm
[00:44:37] gonna just give me a second. This is a little bit of a side thing. Hey, I lost a high.
[00:44:44] I'm gonna tell my agent to go fix it for me while I'm working on other stuff.
[00:44:54] Okay so here's the man page. Normally I'm highlighting the name synopsis and
[00:44:58] description or gold but I lost it during my last round of installs. So anyway
[00:45:03] that's the same thing so you can learn about git. We will use git later but not
[00:45:08] quite yet. For now if you want to take notes on your wargame work you can just
[00:45:14] go to your bandit notes repo that you made and you can actually run graphically.
[00:45:21] you can run github desktop i strongly advise against that since this is hacker terminal stuff
[00:45:25] and you could also start up a code space uh where you can actually edit in here you click on code
[00:45:34] space create a new code space they'll eventually try to charge you for these um but they are kind
[00:45:41] of a fun way to edit in vs code which is something that can be run from the web or installed on your
[00:45:48] computer. And you can, you know, you can add notes and stuff here. This is, you know, one way to do
[00:45:58] it. So they made you a readme. And if you're used to graphic editors, do you trust the authors of
[00:46:06] the files in the folder trust? Yes. So here's my bandit notes. And I can say, hello there. And it
[00:46:13] says, welcome to Codespaces. And you'll notice that it already gives you a terminal down. Oh my
[00:46:18] gosh what's with that okay you can also change your colors on this this is vs
[00:46:28] code virtual virtual studio code from Microsoft which you can also install and
[00:46:33] use to edit but and if you want to learn all about how to do that come to our
[00:46:39] game dev HTML5 game dev stuff series where we will use graphical interfaces
[00:46:44] for everything we will be using vs code to edit we'll be using the terminal from vs code
[00:46:50] but this is just to show you that you can actually edit files on github using the web only if when
[00:46:58] you start and that's so that you can buy yourself some time before you learn to edit files like a
[00:47:06] hacker using the command line and we'll get into the big fight that always happens about which
[00:47:12] which editor is better on the command line later.
[00:47:14] But that is the only reason I'm going through this
[00:47:17] is so that you have a place to write your notes down.
[00:47:21] So for example, we talked a lot about what I would suggest here
[00:47:24] is putting in here is like use terminal then SSH.
[00:47:33] I'm going to put a plug in to learn markdown.
[00:47:35] Go in here and say learn markdown.
[00:47:39] It'll tell you where to go to learn markdown that is the language some of you know from discord already, but
[00:47:45] What you can do is this you can say I want to put these backticks and now that is going to be a
[00:47:52] Command so use terminal if you want to make it a bullet point you can use a dash or star
[00:47:57] use terminal to ssh
[00:48:00] use putty
[00:48:03] If I can't install anything
[00:48:09] you know, stuff like that, right? So you own this, make this your own. I frequently,
[00:48:14] when I was running Skillstack, I would tell people at this point, they'd be like, where's
[00:48:18] the textbook? Where is, you know, the manual? Where is, what are you going to give us the
[00:48:24] notes? So where's the curriculum? There is none, okay? You make it. You, I used to call these
[00:48:30] things code books. So they're books where you can actually run the code. So you have a little
[00:48:35] snippet in there that tells you what to do. In the old days, every hacker had a black book.
[00:48:40] We had a journal or something that had all our little hacks and our passwords that we got a hold
[00:48:44] of and stuff like that. And we would put them in there and we would reuse them and we would share
[00:48:48] them. In fact, there are still publications you can get called Little Black Book out there
[00:48:54] that have some of the stuff in there. Okay. So the goal of this is for you to create your
[00:49:04] own materials that you can reference and go to and search, so that you don't have to depend
[00:49:11] on anybody else's idea about how to do it.
[00:49:14] The problem is, if you don't write it down, you're going to forget it, and that's why
[00:49:18] I took time to talk about it, because I forget things pretty easy, especially at my age.
[00:49:23] So I have to write stuff down all the time.
[00:49:25] My preferred note-taking tool besides GitHub is Obsidian, if you don't know what that is.
[00:49:31] I was critical of Obsidian for years because they did not follow markdown standards.
[00:49:36] They now do, so just a little side quest right there if you want to install Obsidian.
[00:49:43] I have also noticed that Obsidian is the most popular note-taking tool from people who actually
[00:49:52] hack on Twitch, so that is probably one of the better tools for you to look at and use.
[00:50:01] And it does support Markdown.
[00:50:03] Just a little plug for the Markdown language.
[00:50:07] It is not an exaggeration to say that learning to write Markdown,
[00:50:13] which is just text with, you know, bold here and there and headers and stuff.
[00:50:19] Learning to write Markdown is the most important language you will learn in the age of AI.
[00:50:26] Every repo has agents.md, which tells the AI what to do.
[00:50:31] the AIs, the LLM, large language models are all based on text and they consume and produce markdown
[00:50:38] more than any other text. So that is the new most important language and I've been saying that for
[00:50:45] more than a decade and it has since come to come to fruition it is now true. So make sure you learn
[00:50:52] how to read and write Markdown. Okay, you can use WordPad or Notepad, but I suggest using something
[00:51:02] that understands Markdown for two reasons. When you write Markdown, you can then use that stuff
[00:51:10] to produce a website, whereas you could not do that with Word or Notepad. You can also use your
[00:51:17] notes, to produce PDFs, and you can also eventually capture syntax and mathematics and stuff using
[00:51:26] a sub-language called LaTeX, which you cannot do with standard note-taking. So I think, I
[00:51:33] personally believe it's worth the investment, but you do you. Being a hacker is all about finding
[00:51:39] your own way, so I'm not going to tell you what to do. I'm just going to tell you what I do,
[00:51:44] And then you can ask a dozen other hackers what they do, and you can make your own decision.
[00:51:48] Notepad++ is another great one.
[00:51:52] I used that for years.
[00:51:53] So I've used them all.
[00:51:56] I've used them all.
[00:51:57] I've used the Lime Text.
[00:51:58] I've used the Brackets one from Adobe.
[00:52:00] I've used VS Code.
[00:52:01] I've used NeoVim.
[00:52:03] I've used Vim.
[00:52:03] I've used Ed.
[00:52:04] I've used Emacs.
[00:52:06] I've used literally every editor there is, including Microsoft Word,
[00:52:11] which is required for security reports I hate that that's true but it is so anyway if you do
[00:52:21] it in obsidian you can have your AI produce a Microsoft Word document out of your obsidian
[00:52:26] document your markdown document so you see where I'm going with this if you if you write in the one
[00:52:32] true core language text-based markup markdown and then another thing too is that anything that you
[00:52:39] create is that also rendered on github the same way for example these notes
[00:52:45] right here right so here I have the text editor right but if I open if I what
[00:52:51] is the stunning blah blah blah what is that about so did it save it I don't
[00:52:56] know if it even saves it in Cospaces I don't use this obviously
[00:53:01] "Begin browsing instantly. Chromos are allowed." Okay. I'm trying to decide if
[00:53:09] it's okay. So here's your git stuff. Checkout branch. Codespace is stunning. So
[00:53:15] anyway, let's go back to github really quickly. So if you go back, remember you
[00:53:20] made a new repo called bandit-notes. So I'm gonna go there.
[00:53:27] rwxrob is my username bandit dash notes so here's my bandit notes and it's not there so if you don't
[00:53:41] want to do that big fancy thing you can also just click on the edit file and go here and change the
[00:53:49] file and then hit commit this is another way to do the same thing you can see that my changes are
[00:53:55] on save, which is one of the reasons I was trying to figure this thing out. Normally it looks a lot
[00:54:01] like VS Code. VS Code has an auto save option and it does not appear to be turned on, which just
[00:54:07] proves, okay, so here, this button here, okay, it says we have a pending change. So this is a lot of
[00:54:13] extra crap that you don't need, but you can, you know, try it for now. There are no stage commits.
[00:54:19] do you want to stage always yes okay so then it it used git to make the commit and that's the
[00:54:25] message it produced so it should now be up there if i go to here and i hit refresh it should actually
[00:54:31] have my changes it doesn't i really don't like code spaces y'all i don't like code spaces but
[00:54:39] i thought i'd try it i kind of regret that i tried it now
[00:54:43] "MicroSlop."
[00:54:47] Yeah, I don't use Codespaces. If you don't want to use Codespaces,
[00:54:51] "Commit Message."
[00:54:55] Oh, I forgot to hit the "Commit" button. Okay, there we go. Here's the "Commit."
[00:54:59] I just want to save it. "Stage Changes."
[00:55:03] I just want to save it. This is all GitHub crap
[00:55:07] that you don't need to know right now.
[00:55:11] "Commit" I pushed "Commit"
[00:55:15] It's still thinking, is it doing it? What the hell is going on? "Commit"
[00:55:27] "I don't know how to use code spaces and I have no intention of learning"
[00:55:32] All right, let's do the same thing but without this crap. Okay, there's no hacker
[00:55:39] on the planet that would put up with this crap. So if you want to do this, this
[00:55:44] just makes you want to learn the command line faster, right? In fact, let's do
[00:55:49] that. After we do this, I'm going to show you how to take notes from the command
[00:55:53] line, okay? So we have Bandit Notes. I'm going to click on Bandit Notes and I'm
[00:55:58] going to hit Enter. I'm going to hit Paste. There's my same exact thing, but now watch.
[00:56:03] If I click Preview, I don't get blinded. This is what the markdown looks like. This
[00:56:07] what I was trying to show you is it actually puts you know my stuff like that
[00:56:12] the most valuable usage of this is when you do this this is you're gonna need to
[00:56:18] know this right away you put the kind of code you want here so let's say let's
[00:56:22] put bash here I can say LS something echo echo hello and now and now you can
[00:56:30] put little code snippets and you can preview them and it will actually
[00:56:32] syntax highlight them and that is super valuable you know it puts it in a thing
[00:56:37] if you're depending on where it's being rendered you can actually click on it
[00:56:40] and it'll grab it there's none of this has been saved so we're going to click
[00:56:43] commit changes update blah blah blah yes I want this email commit my changes it
[00:56:50] also renders mermaidjs and LaTeX and all kinds of really great stuff and it's
[00:56:54] this this particular form of markdown is called github flavored markdown which
[00:56:58] has become the de facto standard I've seen people write entire books using this so this is you know
[00:57:06] it's the best way to take notes and diving into note taking this deeply at this time I think is
[00:57:14] appropriate because the number one thing you're going to do while you're hacking is take notes
[00:57:19] and if you don't take notes you'll come back to the same challenges in the same places you want
[00:57:24] to hack and you won't remember anything you'll because it's very complicated and you'll be like
[00:57:27] I did all of that research and I broke through that thing and I can't remember anything and now
[00:57:31] I don't have anything way to know about it. Not to mention the fact that if you're going into this
[00:57:34] professionally, you're going to need to report the vulnerabilities and you're going to provide
[00:57:39] extreme detail about what you did because for lots of reasons, but mostly so that they can
[00:57:44] understand how you broke in, but also so that you can prove that you didn't do anything you're not
[00:57:48] supposed to and you end up going to prison. It's called scope. You need to make sure that you
[00:57:53] follow the scope. Randall Schwartz, a good friend of mine when I was younger, actually was convicted
[00:58:00] of felony hackening for just for helping somebody crack the password file on an account for Intel
[00:58:08] and he was not being paid to do that. He did it as a service and he volunteered the information,
[00:58:13] said you might want to clean up your passwords and they prosecuted him and won. So be careful
[00:58:19] when you're doing your hacking. We're doing this for fun now, but if you actually do start to do
[00:58:23] all of this kind of thing. Just be cognizant of that. So we're going to go back to the overwire
[00:58:29] games and give me back on the command line. I hate this graphic crap. Okay, so create a GitHub
[00:58:36] account to save stuff. Okay, now I'm going to assume that you've done all that setup, right?
[00:58:42] And I'm going to assume that you have a terminal and I'm going to assume that you have learned how
[00:58:49] to get Git and stuff. Well, I won't assume that now. We'll put that on day two. How about that?
[00:58:53] So should we do day- should we do day- should we do day zero? Let's plan- let's plan the next time.
[00:59:00] Then day two, what is this? Day- let's day one.
[00:59:04] Let's do day one. Let's do install git.
[00:59:08] We're gonna install install and use git
[00:59:12] basic basic git, okay, and gh, which is the base as a github tool and
[00:59:23] I don't want to use it. Yeah, I'm using it all the time right now
[00:59:27] But I feel bad because I haven't showed you how to use it yet. I also haven't showed you how to use the editor
[00:59:32] We're gonna use all of that because I know that you guys don't want to use it
[00:59:36] I feel bad because I'm like kind of showing you the graphical way to edit it
[00:59:40] And then I'm spending the entire time editing files from the command line
[00:59:43] And like rubbing it in your face and the truth is it takes a long time to get your head around editors and
[00:59:52] using GitHub and Git for the command line. But if you have a terminal, I'll give you that little
[00:59:58] piece. But I want to at least do one of these days. And I also wanted to put that in there. So
[01:00:07] we're going to do GitHub and Git next time. So for today, you need to make sure you get the
[01:00:18] account. Okay. Once you have the account and then by next week, you'll have the account and we can
[01:00:23] go into the other stuff. Okay. And you'll, if you have a terminal, so the goal for next week is that
[01:00:27] you have a terminal, you have a terminal working, you're able to get onto GitHub, onto over the
[01:00:33] wire to start playing those games. And then, uh, you're, you're set up to start doing your own
[01:00:38] command line stuff next week. And next week, the first command line thing that we're going to do
[01:00:43] is, uh, learn how to create a directory and put, you know, uh, start up with getting GitHub. So
[01:00:51] let's say, uh, we're going to say create, um, create a, uh, directory, but we're going to learn
[01:01:00] all of this stuff in over the wire. So that's why I don't want to do too much of it here.
[01:01:04] All right, so let's go back to day 0, and let's go to over the wire, and let's start with what it says.
[01:01:14] So if I was you, what would I do? I would click on bandit, and now it says level 0. Let's click on level 0.
[01:01:20] Well, before we continue, it says the goal of this level is for you to log in using SSH.
[01:01:25] The host to which you need to connect is blah, blah, blah on port 2200.
[01:01:29] So we already did this level, y'all. We already did this level, so let's follow through.
[01:01:34] The username is banded0 and the password is banded0.
[01:01:37] Once logged in, go to the level one page
[01:01:39] and then find out how to beat it.
[01:01:41] Okay, and then it gives you all the information
[01:01:43] you can read about here.
[01:01:44] This is stuff we already talked about,
[01:01:47] and we're gonna do that.
[01:01:48] So, I'm gonna start up a thing.
[01:01:50] I have, this is my SSH terminal.
[01:01:51] You can use any of the options we talked about already.
[01:01:54] SSH banded.labs.over.org.
[01:02:04] uh, colon, two, two, two, zero. And because I read the man page, I know that I can put SSH
[01:02:12] colon slash slash, and I can put my username, which is bandit zero. Is it bandit one? Bandit zero.
[01:02:20] Bandit zero at. So I can do that. Um, and that'll log me into the remote system.
[01:02:28] uh it should anyway it may take longer than it should that i type something wrong
[01:02:33] bandit.labs.overthewire.org for 2220
[01:02:37] okay that took way too long i do not know why yes you want to accept that that's just asking you
[01:02:45] every time you sign into a new system with ssh uh thanks for the follow what it does is it puts
[01:02:52] your it puts what's called a fingerprint inside of a file so that when you connect to that host
[01:03:01] the next time it knows that nobody has changed it it's called a man in the middle attack
[01:03:07] and that's why the first time you connect to a host it takes a fingerprint of that host
[01:03:15] it actually connects to the host and takes a fingerprint and saves it and if anybody which is
[01:03:20] which can be a problem, like if you are connecting to your own machines and you put a new machine at the same IP address and the same name,
[01:03:26] then it'll give you, it'll say, are you sure? Because last time I connected, the fingerprint was different.
[01:03:32] And that, again, that's designed to protect you from a man-in-the-middle attack.
[01:03:37] So anytime you connect with that name and it says that fingerprint is there, it's like, okay, he's connected to the same machine.
[01:03:43] And so that's what we're doing.
[01:03:46] So, this is the Overwire game server. More information at Overwire Wargames.
[01:03:52] What is the password? Well, we know from the thing that the password is bandit0.
[01:03:56] Bandit0. It does not show it to the screen. I have to say that because I've taught kids before.
[01:04:03] They're like, it's not typing, Mr. Rob. It's typing. It's just not showing you.
[01:04:07] It's not echoing it to the screen, it's called.
[01:04:09] So, this is taking a long time.
[01:04:16] It's like much longer than I thought.
[01:04:17] Is it because of my internet?
[01:04:18] I wonder if it's because of my internet.
[01:04:20] Maybe it's because we're all there at the same time.
[01:04:23] It should not take that long.
[01:04:27] I wonder if it's because it's natting across my network on WSL2.
[01:04:33] Yeah, it should not take that long at all.
[01:04:37] I wonder if the server is down.
[01:04:41] This isn't based on an agent.
[01:04:46] They actually closed my connection.
[01:04:48] I hope that they're available. They might not be available.
[01:04:52] I'm going to do this the other way too.
[01:04:57] I mean, I didn't check to see that this site is still up.
[01:05:04] So it might be that we have to skip over the wire completely.
[01:05:07] And we also had an F.
[01:05:16] I don't see any drop packets at all so over the wire, bandit, wait, yeah.
[01:05:46] Welcome to the honeypot. Yes. Um. Yeah. This is very live, so. This, that should never
[01:06:16] ever take that long that makes me think that there's something wrong with their
[01:06:22] servers this server is sitting around unused like for months so somebody who
[01:06:33] may have hacked their server it should never take that long
[01:06:38] they should come back like immediately I'm trying to figure out another server
[01:06:44] we could connect to that that would be similar. It's kind of sad. We might have to pause the video
[01:06:53] and figure this out. All right, we have eventually made it in. I'll turn the stream avatars off.
[01:07:03] The reason that it took so long is because it was so busy.
[01:07:11] and here we have the terminal that we started up i'm going to scroll back in it
[01:07:16] this is the stuff that printed out when we came in when we logged in okay
[01:07:20] we got into bandit uh it says welcome to over wow you'll find the problems please report them
[01:07:27] the war games the machine might hold several war games if you're playing some game then
[01:07:33] usernames are something at or something zero most levels are stored in here pass or free
[01:07:40] level are stored in Etsy some pass. I don't know what that would tell us all that. Write
[01:07:44] access to home directories is disabled. So you cannot write anything in here. That means you
[01:07:50] can't take notes and stuff. So you need to make sure to take notes in your own system. So that's
[01:07:55] important. Write access is disabled. It is advised to create a working directory with a hard to
[01:08:01] guess name in slash GMP. It doesn't tell you how to do that. It just tells you that's what you
[01:08:07] should do. So, you can use the command, well, I guess it does tell you, read the RTFM Rob,
[01:08:13] make temp dash D in order to generate a random and hard to guess directory name,
[01:08:18] read access to both, slash TMP is disabled, and to proc restricted the users can snoop on each
[01:08:25] other. So, you can snoop on me while I'm doing this, files and directories with easily guessable
[01:08:33] or short games will be periodically deleted, the slash temp directory is ready to be wiped.
[01:08:38] The reason is for that is because other people have solved it, and so other people will cheat,
[01:08:43] and they'll go into slash temp, and they'll see what they did to solve it.
[01:08:46] It's just stupid. Why would you do that? You don't need to do that. You can just solve it.
[01:08:50] Don't leave orphan processes running. That's why the load is so high. Don't leave exploit files
[01:08:57] laying around. Don't end other players. Don't post passwords and spoilers. Again, don't post
[01:09:02] Spoilers! This includes write-ups of your solution on your blog or website.
[01:09:06] Whoopsie!
[01:09:10] Tips! This machine has a 64-bit processor and many security features enabled by default.
[01:09:16] Although ASLR has been switched off, the following compiler flags might be interesting.
[01:09:22] The exec stack tool can be used to flag the stack as executable upwinders.
[01:09:31] network access is limited for most levels by a local firewall
[01:09:34] we have installed the useful tools which you can find in the following locations
[01:09:41] um so gef hugsy jeff that's remember that stuff about github i told you
[01:09:49] well here you go you got all this stuff on github um i can turn my heater back on
[01:09:56] it's getting it's getting cold uh pawn pawn pawn pawn debug uh gdb init pawn tools
[01:10:06] these are all security hacking tools that you can read about that are well known
[01:10:11] these things are on there already for more information regarding the wargames visit here
[01:10:18] for supported questions go here enjoy your stay all right so lest anybody worry i am not going to
[01:10:26] solve any of these levels on stream okay i never was what i'm gonna do i have done that in the past
[01:10:35] but i deleted all those videos and i have a clip uh of me solving the last one in an unusual way
[01:10:41] which made me very happy um so but i will lead you to the spot where you need to be to be able to
[01:10:52] to do it and and off stream i'll be you know doing my own stuff to make sure that uh
[01:10:57] that i have those the solutions so um because i have to i have to solve it myself every time in
[01:11:05] order to get to the next one um and but i will go through the same the same master some of this
[01:11:12] stuff is so easy that i don't feel it's giving up anything including this level okay so let's
[01:11:18] actually go back and read the description. I actually really don't like going back and forth
[01:11:25] between this, which is all text, and this. So I'm going to use the terminal-based browser
[01:11:33] links to do this, but you're welcome to read it that way if you wish.
[01:11:38] So I'm going to go over here, and I'm going to start links over the wire,
[01:11:44] which we already did once before and i'm going to follow this so i'm going to go to bandit because
[01:11:48] i can read it faster from here so here it is um let's go back to the first level
[01:11:57] so actually i think we have to put the level in because it doesn't show the side the side i had
[01:12:03] to do this last time too um so i'm gonna i there's a thing okay so over the wire war games bandit
[01:12:11] bandit0.html so or the wire war games bandit bandit0.html so we can edit this oops wrong one
[01:12:21] uh i forgot to edit the url is it e is it u yeah uh bandit uh bandit zero
[01:12:39] all right so here's band at zero and we're going to read it here the goal of this level is for you
[01:12:45] to log in which we did uh even after some frustration with stuff that was out of our
[01:12:51] control namely the load i'm going to go check to see if the load has come down at all it's
[01:12:56] come down it was at 47 before it's come down to 25 which is still really really high
[01:13:01] uh there's a command by the way you might want to write down uptime uh another command is w
[01:13:08] Shows you the uptime, but it also shows you who's logged in and looks like nobody except for us. That's not true. They're hiding it from us, but
[01:13:16] It's probably true that there's other people there. Let's finish reading commands you may need to use to solve this level, ssh, and
[01:13:23] You can see here that it links you to the man page directly
[01:13:26] If I follow that link, I can go read all about ssh
[01:13:30] Even though it has to take time because the man pages on Ubuntu are really short. I mean are really long
[01:13:37] Another thing you could do there, if you have a terminal up and you want to open another tab in your terminal because you don't know how to use T-Mux yet, you could just do, you could type man and rather than going through this, oh, hey, there's my colors.
[01:13:49] So my AI agent fixed my colors for me.
[01:13:52] Thank you.
[01:13:52] So we have the colors going on.
[01:13:57] SSH client is the thing to connect.
[01:13:59] We already did that.
[01:14:00] So, you know, you know how to do that.
[01:14:03] So let's go back.
[01:14:06] The goal of this level is that once logged in, go to the level one page and find out how to beat level one.
[01:14:11] So I'm going to go there now.
[01:14:12] Now I'm on the level one page.
[01:14:15] So the password for the next level is stored in the file called readme located in the home directory.
[01:14:19] Use this password to log into Bandit using SSH.
[01:14:24] So our goal is to get to Bandit 1 using SSH.
[01:14:27] Whenever you find the password for a level, use SSH port 220 to log into whatever that next thing is to continue.
[01:14:33] So we're going to go back, and we're going to go do that.
[01:14:36] So it told you that it's in the readme file.
[01:14:38] I kind of gave away a thing there.
[01:14:40] So you just learned a command.
[01:14:42] Make sure you put ls in there.
[01:14:43] ls lists what's in the directory, and it shows you what's there.
[01:14:48] If you want to read more about it, man ls.
[01:14:50] And maybe not do that on this really busy system.
[01:14:53] Maybe do it someplace else.
[01:14:57] You know, I can do man ls.
[01:14:59] And there's my ls.
[01:15:01] This is from a separate terminal.
[01:15:02] And you can read this the contents of a directory,
[01:15:04] ignore files, yada, yada.
[01:15:06] You can do ls-l, which will give you a long listing.
[01:15:11] And it shows you everything that's there.
[01:15:14] The colors that it's using are using
[01:15:16] something called .dir colors.
[01:15:19] So you look up that and figure out how to use that.
[01:15:24] We also see over here, we're going to learn all about this.
[01:15:26] But these are the permissions for the directory or file.
[01:15:29] A directory is-- you probably already
[01:15:31] this from using any kind of computer but a directory otherwise known as a folder is the
[01:15:36] thing that holds other directories and folders and files and the that creates a hierarchical menu file
[01:15:44] system that on unix and linux is delimited with slashes but on windows is backslashes so if you
[01:15:53] fire up a PowerShell. Yeah, I'm not doing that. So if you fire a PowerShell, it's backwards, right?
[01:16:01] So just so you know about that. But we're talking about Unity Selenix. So this says to go there.
[01:16:06] Here's the commands it might use to solve the level. CD, cat, file, du, and find. Let's talk
[01:16:12] about what those commands are. LS, list what's in a directory. CD, CDs, it changes the directory.
[01:16:18] cd it changes into the directory cat what does cat do cat will concatenate a file it's designed
[01:16:26] to take two files and combine their output but it is frequently used to just take a file
[01:16:31] and dump whatever's in the file to the screen to something called standard output and then
[01:16:39] the file itself the file tells you what kind of file it is the du tells you how much disk usage
[01:16:45] is happening, and the find command, which is one of the most powerful commands in all of Unix and
[01:16:53] Linux that is far, far misunderstood and not used as much as it could be. These are all fantastic
[01:17:01] commands to read more about. You can use them all really quickly right here. I'm actually not on that
[01:17:09] machine because I don't want to wait around for it, but if I have ls, if I want to cd into the
[01:17:14] repos directory. I cd into repos. And I go in there. I'm going to cd. If I want to cd back to
[01:17:20] where I was, cd dash. If I want to cd, if I want to go to the directory above, I do cd dot dot. I go
[01:17:25] up. If I want to go back, I say cd dash. If I want to cd into, let's cd into repos. Let's say
[01:17:33] like really far down repos. LS to see where we are. I hit tab. By the way, make sure you use tab
[01:17:40] on things so you don't have to spend all the time typing geotab ls i'm in here pwd they didn't tell
[01:17:48] you about that one yet but that tells you where you are and you can see what if i want to get back
[01:17:51] into my home directory oh my god i'd have to go all the way back just cd with no values and it'll
[01:17:55] take you back to your home directory which is symbolized by the tilde character you never need
[01:18:02] to type the tilde to get to your home directory the only time you need to type the tilde is let's
[01:18:06] say I'm back here where I wanted to be, and now I want to go into that, you know, place way down
[01:18:14] there, I can do this. I can type tilde rwxrob, and if I wanted to go into somebody else's home
[01:18:20] directory, I don't have any other users, but if I did, I could do that, and it would take you into
[01:18:26] that user's directory. Notice there's no slash there, okay? That is the most common way to use
[01:18:32] cd. If you look in my .files, rwxrob/dot, you can find a command that I have called cdd if you
[01:18:43] want to install that on your system eventually. And somebody was asking me about it, that's why
[01:18:46] I'm going to let you know. So you see how I was down here in GitHub, Google, whatever? If I wanted
[01:18:51] to cd into that directory, I could do cdd, g-o-l-a-l-a-i, and it would find it. So that actually uses
[01:19:01] the find command to look from that directory below to find the file and then cds into it for me so
[01:19:09] that i don't have to traverse every single file even with tab completion that can be annoying so
[01:19:15] that's nice um and then that also gets cast uh if cd is a is a tool that i wrote with the help of an
[01:19:24] agentic assistant that you can take a look at here um wait uh type cdd so this will tell you
[01:19:33] what the another command in addition to file that you might want to learn is something called type
[01:19:38] type tells you the type of thing it is file tells you what type of file it is um type tells you what
[01:19:45] type of command it is so we haven't learned that yet but you can and this is all written in bash
[01:19:51] which we will learn over time so um i think that's pretty good summary of all that let's try cat
[01:19:58] so cat let's do let's see you back to where i was i'm looking at the pic tutorials here so let's cat
[01:20:06] the license cat license and you'll see how to show you the file and you can you know read it
[01:20:13] it hasn't taught you about pagers yet but in general you wouldn't want to cat a large file
[01:20:19] you'd probably want to more the file, which you'll get, it's called a pager, and you can push space
[01:20:24] and slash to search, which we'll learn later. But you can also just do less. In fact, less is the new
[01:20:33] more. And if you do type more, you'll see that my more is aliased to the less command. So that has
[01:20:42] been a whirlwind summary of commands that you need to add to your notes right now. Take a moment,
[01:20:49] Pause the video, add these commands to your notes,
[01:20:52] and spend the time reading about them
[01:20:55] so you can learn about how they work.
[01:20:56] We didn't try file, so let's do that one.
[01:21:01] So what kind of file is license?
[01:21:04] Tab.
[01:21:05] License is a UTF-8 file.
[01:21:08] Okay, what kind of file is baseline?
[01:21:10] It is a zip archive.
[01:21:13] How do you read about them?
[01:21:17] You go to the man page.
[01:21:19] either you go to you follow the man page on the web or you type man or you do a
[01:21:24] search on the internet any one of those things man file there you go man find
[01:21:31] there you go man LS there you go man cat there you go man CD no manual entry
[01:21:43] for CD you know why because it's under the bash headline so you need to do help
[01:21:47] cd that'll show you the thing now look how it put it all the way off the screen though
[01:21:53] so that might be one you want to pipe into a pager you can do man man here you go uh so
[01:22:02] if you want to do cd you can do help help cd and then pipe it into more which you don't know yet
[01:22:08] but that'll make it so that you can read it all right so uh ls man ls is a command so in general
[01:22:17] this is not covered by the tutorial, but in general, if the command is an actual
[01:22:23] command, it'll have a man page. Some modern commands do not have man pages, so
[01:22:30] they're -h. There are a lot of them, and especially if you're using WSL, but
[01:22:39] in general, it's either -help, help will get you one. Whenever you're
[01:22:46] using help or you're using okay so if it has a command it'll be a man page right if it's not a
[01:22:54] command then it means it's part of the bash shell which means that you have to pull it out of this
[01:23:00] massive massive man page man bash which is how many pages long
[01:23:04] okay so it's that long which is pretty long and um you know you you can do man bash and then search
[01:23:21] for cd but you're going to be searching all day oh there we found it that wasn't too bad
[01:23:27] there's cd what i'm doing to what am i doing to search i'm typing slash and then n to search
[01:23:35] again and then if i want to search up i put shift n okay so then there's cd but if you'll notice
[01:23:42] this section here what you can do instead is if you do any anything in the mad bash man page you
[01:23:49] can do help cd and it will print the same thing suffer you can't read it as well it's not as
[01:23:53] colored. It's the exact same thing. So the help command chops out that piece of the bash man page
[01:24:00] for you rather than trying to find it for you. And most of those commands, it looks like some of
[01:24:06] them don't, but most of those commands will have a dash H or something. And windows, it's usually
[01:24:13] slash question mark but nobody's using that so man ls cat du man du du is decimate disk usage
[01:24:26] this is a very valuable one you'll use this one a lot it'll tell you and if you can't if you can't
[01:24:32] read it do almost always there's a dash capital h will make it human readable
[01:24:37] um i don't know what that one is though let's go look it up human readable okay so dash h for du
[01:24:47] is a lie that's actually not help it's a human readable so then it makes it k you guys don't
[01:24:53] know what a k is yet i'm assuming but a k is is 1024 of a thing so you know 8 times 1024 is how
[01:25:03] big that is. Some of these things are directories. Do doesn't tell you what type of file it is.
[01:25:08] For that, you would need ls-l, and that would tell you what type of file. This also tells you
[01:25:13] the size, so you don't have to do that. So my ls, by the way, if you do type ls, my ls has been
[01:25:21] alias. You don't know how to make an alias set. I'll show you how to do that when we do bash stuff.
[01:25:25] But if you want to type it out, the dash h is human readable. So ls-h, and then this,
[01:25:33] Default human readable is a good question. I don't know. It dates back several years.
[01:25:40] What is the RWX stuff? We're going to talk about that in later things. This is the permissions.
[01:25:46] This is, by the way, where RWX comes from. RWXROV stands for read, write,
[01:25:51] and execute. The D stands for being a directory. The other ones are not directories,
[01:25:56] so they have a sash. And this is for the user, the owner. This is for the group. And this is
[01:26:02] for everybody else, everybody on the system.
[01:26:05] And that's gonna come out in the tutorial,
[01:26:08] but now you know.
[01:26:10] So this section is, so let's see,
[01:26:15] what are we supposed to do here?
[01:26:16] To get the next password, which is the goal of every level,
[01:26:20] we need to, in this case,
[01:26:22] we need to look into the readme file.
[01:26:25] So based on what we just talked about,
[01:26:30] how can you do that?
[01:26:32] I'm not going to do it, but you can.
[01:26:38] If I do it, I'm going to pause the video.
[01:26:40] I'm going to do it, but I'm going to pause the video because I don't want to give it away.
[01:26:43] All right, I changed my mind.
[01:26:46] I'm going to give you this one for free, but this is the only one.
[01:26:48] You got it, Pixel.
[01:26:50] Okay, so we're L-S-ing to see which file is over here.
[01:26:56] God, it takes so long.
[01:26:57] All right, but based on what we know now, how do we look at the file?
[01:27:02] I'm going to close this one.
[01:27:07] We can use one of these commands.
[01:27:16] Which commands can we do?
[01:27:17] You can do that too.
[01:27:20] You can do, there's lots of things.
[01:27:23] Okay, so there you go.
[01:27:31] Congratulations, you're first steps to the bandit game.
[01:27:36] So we just gave it away.
[01:27:39] So if you have bandit and you're saving it,
[01:27:46] remember those private notes?
[01:27:48] You want to copy that, yo.
[01:27:52] And I'm going to do that right now.
[01:27:56] So I'm going to go over here.
[01:27:58] I actually think-- where's my bandit?
[01:28:00] Learn game dev, learn hacking.
[01:28:01] Did I not make one?
[01:28:02] Okay.
[01:28:03] Let's do this.
[01:28:04] Let's do, I need to clone, learn.
[01:28:06] What do we name our repo?
[01:28:11] I can't remember.
[01:28:12] Bandit notes.
[01:28:19] Okay.
[01:28:19] I'm going to clone bandit notes.
[01:28:21] You guys have to go back to the web browser for now.
[01:28:24] You don't know how to do this.
[01:28:24] You can't use the clone command.
[01:28:27] You don't have it.
[01:28:27] You don't know that yet.
[01:28:30] so but you will i'm going to open the editor with a readme i'm going to put my thing in here and i'm
[01:28:36] going to make a section for level zero um and i'm just going to paste the password whoopsie
[01:28:48] i already i screwed my buffer up give me a second so um
[01:28:55] there it is all right so i'm gonna use tmux to copy it because that's what i know
[01:29:03] um enter and go in here and paste it so yeah is this private get a repo
[01:29:18] view. Repo is here. I'm going to dash W to open it with the web browser, and it is
[01:29:31] private. It's got a little lock there, so that's private.
[01:29:37] All right, so we have the bandit notes up, and I've got my password, and I've
[01:29:44] saved it and so that's the only one i'm going to give you the password on for every other thing
[01:29:50] i'm gonna not put that in the video okay do your notes right i am what are you talking about going
[01:29:58] to the graphic things that edit the notes okay if you if you are doing the notes here you go into
[01:30:06] your notes here and you refresh this and you can put your notes in here you can go to where's edit
[01:30:15] area the little icon here you can put it here and you can um yeah ls look in the folder cat file name
[01:30:26] reads the file you can do it oh you're talking about that yeah i i don't need that but you're
[01:30:35] Right, okay, so if you, again, if you wanted to edit your notes like this, this is how you're going to do it.
[01:30:40] But I am going to continue to emulate how I hope you learn to edit your own notes eventually.
[01:30:46] So I'm going to continue to do this.
[01:30:49] So, yeah, so say, okay, so you're right, though.
[01:30:54] I should do my notes better.
[01:30:54] Yeah, so let's, so what is the command you would do?
[01:31:01] you do ls ls to list the files right then you would say cat read me to show content
[01:31:14] of file now you don't know about less so or less uh read me if you want it right
[01:31:27] there you go and then there's your password
[01:31:30] now i'm going to go ahead and save mine uh i have a save command which is really lame
[01:31:38] don't ever do this just just do this on stuff that you don't care about
[01:31:45] what it does is it doesn't get pushed automatically and here's the command so it's in my dot files if
[01:31:53] if you want it, you can go look at it.
[01:31:55] We're going to learn how to code.
[01:31:56] Is that in Perl code?
[01:31:57] Oh, it's Bash.
[01:32:00] Okay.
[01:32:00] So, again, I'm deliberately trying to entice you
[01:32:05] by showing things you're going to eventually learn, okay,
[01:32:07] as opposed to showing you the way that you're kind of required to do it now
[01:32:13] because you don't know about the other stuff.
[01:32:15] You will learn it, so please stay tuned.
[01:32:17] All right, so let's go one step at a time.
[01:32:20] We got our password.
[01:32:22] So, what do we do next?
[01:32:24] We're gonna go to, where's our links?
[01:32:29] Bandit Notes.
[01:32:33] Where's my, did we drop it already?
[01:32:42] Where's my links?
[01:32:43] Oh, there it is.
[01:32:47] Boy, do I have a lot of Windows.
[01:32:52] OK, here we go.
[01:32:57] So here's the over the wire level that we just did.
[01:32:59] OK, let's continue to read here.
[01:33:05] Create a file for notes and passwords on the local machine.
[01:33:08] Passwords for levels are not saved automatically.
[01:33:11] If you do not save them yourself, you will need to start over from bed at zero.
[01:33:16] Passwords are occasionally changed.
[01:33:18] Is there a minute to take notes on how to solve each challenge?
[01:33:21] Oh, well, thank you for Jalopy's recommendation.
[01:33:23] That's what we just did.
[01:33:24] As levels get more challenging, detailed notes are useful.
[01:33:28] And return when you can, left off differences for later problems.
[01:33:33] Okay.
[01:33:33] Now what?
[01:33:35] So we have the password for the next level.
[01:33:38] So we just did level zero.
[01:33:39] So the next level is level one.
[01:33:42] And we can go back to banded again.
[01:33:46] And level zero to level one.
[01:33:50] All right, so here's level one.
[01:33:52] Now we need to go to the next level.
[01:33:54] I wish I had a link from here.
[01:33:58] Let's see, this page for level one
[01:33:59] is information how to get access to level.
[01:34:01] This is something that's kind of a failure on their site,
[01:34:09] I noticed, I remember this last time.
[01:34:11] You can't link to the next level from the page itself.
[01:34:15] They expect you to go to the sidebar,
[01:34:17] which kind of sucks because you have to go all the way back.
[01:34:21] It's actually not that hard.
[01:34:27] So I'm going to go ahead and edit the URL.
[01:34:30] WorkgamesBandit/bandit1.html.
[01:34:36] Oh, that's the one we were just at?
[01:34:38] OK, let's do bandit2.html.
[01:34:41] I'm pressing U every time to edit the URL in links.
[01:34:46] So here's the next level.
[01:34:48] And if you're on the web browser,
[01:34:50] you're just clicking on stuff.
[01:34:51] And the password for the next level
[01:34:52] is stored in a file called dash.
[01:34:54] Okay, so this is tricky, right?
[01:34:57] Because the dash, as you already have seen,
[01:35:00] has special meaning to commands.
[01:35:02] It means that you're providing an option
[01:35:04] or an argument usually.
[01:35:05] And it's located in the home directory.
[01:35:07] Commands you may need to solve for this level.
[01:35:09] Ls, cd, cat, file, du, and find.
[01:35:11] Same commands as before.
[01:35:14] Or you can Google for dashed file name.
[01:35:17] And that is probably valuable, right?
[01:35:20] So let's actually see what it would look like
[01:35:23] if we Google that from here.
[01:35:25] But I'll tell you what it is.
[01:35:27] But I'm going to pretend like you're doing the work.
[01:35:30] It's going to redirect a search here.
[01:35:33] It's doing a horrible search.
[01:35:35] So this is an occasion where you would actually
[01:35:38] do a GitHub search.
[01:35:40] You would go over here, and you would say Google search.
[01:35:42] would say dashed file names, okay? But if you don't want to do it the lame way, you can do it this way.
[01:35:50] You can open any terminal, do this, and do dashed file names. And that's my own command that I've
[01:35:59] made. And what this does is it does a duck duck go search of the internet for that term for so you
[01:36:06] can read all about it and you can go to the things you want to read and hit enter and you can go read
[01:36:11] the Stack Exchange. This is JavaScript though. Don't get me started on people that made websites
[01:36:18] that require JavaScript that are just text. So for that I have to push, I have to bail and push
[01:36:25] comma and go out to stack. God, thank God we don't have Stack Overflow anymore. Nobody uses Stack
[01:36:29] Overflow. So instead of that, let's also do another way to search that you'll eventually learn
[01:36:34] using a single question mark which actually runs it through claude my agentic ai and this is
[01:36:41] actually going to use my ai to ask the question about dash file names and educate me on the whole
[01:36:46] thing so it doesn't render it right now i don't know what's up with that that's i gotta go i gotta
[01:36:53] go scold my agent and get it to fix that it recently broke some stuff so hey hey you stopped
[01:37:03] Highlighting output for ask n.
[01:37:09] So it's going to go fix that.
[01:37:13] I'm working with my agent to fix stuff in the background.
[01:37:16] So this is all markdown, by the way.
[01:37:19] Remember that thing we talked about with markdown?
[01:37:21] So this is my agent produced a bunch of markdown output that I can't read because, well, I can,
[01:37:27] but that's the whole point of markdown is you can read it even though it's source code.
[01:37:31] Damn it, Claude.
[01:37:33] - Okay, so it's, Claude's working on it.
[01:37:38] Dashed inside a file name or find a common conventions,
[01:37:40] blah, blah, blah.
[01:37:41] For a file name though, prefix with dot slash.
[01:37:45] Okay, so what have we learned?
[01:37:48] Dot means the current directory.
[01:37:51] Dot dot means the parent directory.
[01:37:55] So dot slash means the thing in this directory.
[01:37:59] And this is very much required for most things.
[01:38:04] You'll want to do this, learn this a lot.
[01:38:06] But in order to have it see that it's a dash,
[01:38:09] otherwise it's going to interpret it as an argument,
[01:38:13] like dash H was.
[01:38:15] So if you can also do dat, dat, dash, dash,
[01:38:18] which is a trick that says everything after this
[01:38:21] is not arguments, I don't use that very much,
[01:38:25] but that's a really good,
[01:38:25] I've noticed that the AIs use that a lot.
[01:38:28] I've noticed that when I use AI agents that when they are passing stuff rather than trusting
[01:38:35] and checking all the arguments that are being passed in to see if they're going to conflict
[01:38:40] with existing arguments, it's very, very common for an agent to use the dash notation because
[01:38:48] you can just be absolutely sure everything after that is an argument, is an actual data
[01:38:55] field.
[01:38:56] dash is meant to be a part of the file name,
[01:38:59] which we would call a string.
[01:39:01] So their version of em dash is in the terminal.
[01:39:05] Yeah, well, and kind of.
[01:39:07] And then move-- so this is going to say,
[01:39:09] I'm going to move dash notes to notes.
[01:39:11] So this is actually a really good trick.
[01:39:13] And this is a good example of when a good AI,
[01:39:18] particularly a good technical AI, like Claude, in this case,
[01:39:20] just Claude Sonnet, can really help you.
[01:39:24] And, you know, you always should trust AIs the same way you would trust your technical friend.
[01:39:31] You would want to get more than one opinion a lot of times.
[01:39:34] But, you know, this case, I've actually just learned something here.
[01:39:38] I didn't know you could do this.
[01:39:40] I didn't know you could do move.
[01:39:42] Move command renames a command.
[01:39:43] It either actually moves it into a different directory or it renames it.
[01:39:48] It's kind of a double purpose command, which we will learn about later.
[01:39:52] RMS you haven't learned about yet, but that's a remove command people make jokes about it all the time
[01:39:57] So now you can remove that command. So pretty much this this is the answer
[01:40:01] This information is the same thing that you would see if you searched in the web browser
[01:40:08] up here
[01:40:11] So - file names and it would pull up Gemini and it would show you the same sorts of stuff, right?
[01:40:18] So you can see it all here, it gives you the same examples.
[01:40:23] These days the AI overview at the beginning of a Google search
[01:40:26] is way more valuable than anything you would find
[01:40:29] doing a traditional search, including the stack exchange hits,
[01:40:32] which are stack overflows, which are always first.
[01:40:36] And quite honestly, that's why I don't do a lot of the old school
[01:40:41] command line searching that I showed you, which I just did recently.
[01:40:45] So this is actually searching through the internet.
[01:40:54] These are actual web pages.
[01:40:56] And to me, this is kind of an old school way of doing a search.
[01:40:59] Today, most searching happens through an agent,
[01:41:02] whether you do it with Google or your own agent.
[01:41:05] And I've showed you both of those methods now.
[01:41:09] So that's how you get that answer.
[01:41:15] wait what bad cat all right well I'm just my I'm okay so we've searched for dash
[01:41:25] file names and now you understand that having a dash in the file name is is a
[01:41:29] problem I there it looks like there's an advanced batch scripting shell stick
[01:41:37] guide let's go ahead and read this I never seen this before so that might
[01:41:45] be worth reading. Who did it came from? This might be something to go through later. For me,
[01:41:56] I go through the Bashman page, but if this is a thing, we have a nice link to it. Special
[01:42:01] characters found in scripts and elsewhere. You know, I've already paraphrased the issue.
[01:42:09] yeah you can you can escape them with backs with the backslash etc okay so let's go back
[01:42:16] to get me off of the web i hate it um anyway uh whoops i killed my over the wire
[01:42:26] all right so let's go back to bandit wait
[01:42:30] yeah i need to go back to bandit where's bandit
[01:42:38] my bandit notes um
[01:42:40] am i logged into bandit somewhere where oh here we are okay so so what is the goal here
[01:42:48] what are we doing why are we here what are we doing
[01:42:52] uh bandit notes i have the notes already
[01:43:05] is this it no where did my um oh there it is there's bandit there's claude oh here we go
[01:43:15] recording it yes of course bandit um
[01:43:19] yeah so we're back on bandit again so we got to go to level one so i'm going to go level one and
[01:43:28] then i'm going to i'm using links so i'm going to edit the url with you and we already did level one
[01:43:32] so let's do level two and level two says the password is in it says the password the next
[01:43:42] level is stored in a file called dash so we already know how to list that so you do that
[01:43:48] you guys do it go to your abandoned file and list the thing how do we list it you know it already
[01:43:56] DLS, right? But the problem is we are in the wrong level, y'all. We're in the wrong level.
[01:44:04] I had this problem before. I'm like, why does it read me here? I'm supposed to be a file called
[01:44:08] dash here. Well, I'm still, I'm in bed at zero, right? So we know from the first page in the first
[01:44:14] day that we need to re-log in. So we need to SSH. If you have a terminal, you can push it up arrow
[01:44:19] and go back and get the other one that you were on already. And then just go change this to one.
[01:44:25] And I know it doesn't make sense, but we have to go here to get to level two.
[01:44:30] So that can be kind of...
[01:44:33] There's music.
[01:44:36] There's not supposed to be music.
[01:44:40] If there's music, you need to tell me right away.
[01:44:43] Don't screw with me, because you're going to move...
[01:44:54] you're gonna mess up my you're gonna mess up my thing I you're just wasting
[01:45:00] time alright so here we go we're on bandit now and we have the password we
[01:45:06] have the password but remember you can't see the password but you have to type
[01:45:09] the password in right so you need to go cut and paste it from your notes so I'm
[01:45:14] going to my bandit notes read me and I'm actually gonna do a really cool Unix
[01:45:20] filter. I'm going to copy and paste that into my filter using a Unix filter. So I'm going to do
[01:45:25] bang bang and I'm going to do pb copy and that's going to absolutely automatically copy it into my
[01:45:34] my buffer and now I can paste it just by however you paste but in my case I'm going to middle click
[01:45:40] and that's going to put my password in there and it lets me in. So I use a bunch of really
[01:45:47] cool tricks there that I hope that you will want to learn eventually, including
[01:45:51] filters and copy and paste buffers using pbcopy. So that stuff will come
[01:45:58] up eventually. So here is the new one. Now I'm using, you can scroll depending on
[01:46:05] your terminal how it's organized. I'm essentially strolling just using tmux
[01:46:08] for it. And over the wire, here we go. So we're on level one. If you find any
[01:46:15] problems, please report them. Same old, same old. That's just the banner that prints every time.
[01:46:20] Okay, so you see here we're on bandit 1. And we can actually do an ls here
[01:46:27] to see what's here. And you'll see that it's actually the right thing this time.
[01:46:35] So, you know, we can do an ls-l to see it. And we see it's a file. We see it has 33 bytes in it.
[01:46:45] LH, if you want to see exactly human readable what that is.
[01:46:49] Nope, that's 33 bytes.
[01:46:51] And, you know, what kind of file is it?
[01:46:56] We can say file dash, but watch what's going to happen.
[01:46:59] It's not going to be happy.
[01:47:03] In fact, it's like really not happy.
[01:47:08] Why is it taking so long?
[01:47:10] I think it's waiting for me to type something.
[01:47:12] It is.
[01:47:15] oh you know why because sometimes dash means take standard input which is waiting around for
[01:47:22] you to type something so yeah that's interesting i didn't know that so uh dot slash dash we know
[01:47:29] that from looking and we see that it's an ascii text file i don't think i have to tell you the
[01:47:36] rest here okay so i'm going to pause the video for a second while i get the password and save it
[01:47:45] But you know what to do
[01:47:47] All right, so did you get it? Did you get it? You got the password you put it in your notes
[01:47:53] Did you put in your notes how to do it and what the commands are?
[01:47:57] I'm not going to show you my notes file anymore because it's a solution and you should be making your own
[01:48:02] So now you've got it. We're still stuck on bandit 1 now. So let's go read the website about the next level
[01:48:13] Which is
[01:48:15] Not that not that
[01:48:19] This
[01:48:23] Alright, so the next level
[01:48:25] We're going to go to the next level read the next page you click on it on the web page if you want or if you're using links
[01:48:30] Push you go change the two to a three and open that okay. Here's our next one
[01:48:36] As a file for each level yep
[01:48:42] We're hackers
[01:48:44] The project doesn't did the stuff that we're looking at has a URL as a website for each one
[01:48:51] Alright, so the password for the next level sort of fall called dash dash spaces in the file name located in the home directory
[01:48:59] So this is an actual file thing that has spaces in it
[01:49:02] Okay, so we need to log into
[01:49:07] What level are we? We are level three. So in order to log into level three, we need to use the password from level two.
[01:49:15] So we're going to go do that. So we're not in one anymore. We need to exit. You can actually do this from here.
[01:49:27] I wonder if I want to show you this, though. I don't know if it's valid for me to show you. Do you want to see a trick?
[01:49:35] Should I show you a trick where you can login from one user to the next without having to reconnect with SSH every time?
[01:49:43] Let me show you a trick.
[01:49:45] So, what you can do is you can login, and SU stands for super user, or login as that user.
[01:49:52] You can also do login.
[01:49:53] If you do login, it will login as the other user from this machine without leaving this machine.
[01:50:00] And when you do this, you're going to have a bunch of nested users, which is fine.
[01:50:04] But this is how you would do it.
[01:50:06] You'd say log in as Bandit 2.
[01:50:12] And that will probably try to log into the Bandit 2 machine, I think.
[01:50:16] So, yeah.
[01:50:19] But the better thing to do here is SU.
[01:50:23] So you can SU dash, which says log in to, the dash means a log in shell.
[01:50:31] This is new information that you didn't have before, right?
[01:50:34] So this says, I want to log in to Bandit 2 from Bandit 1 without SSHing.
[01:50:40] Normally, you'd go out and then you'd reconnect, but that's a pain.
[01:50:44] So we're just going to do the same thing from here.
[01:50:46] And it asks you for the password, which I've already put into my buffer.
[01:50:54] So I'm going to paste it, and then it's going to not work.
[01:51:02] Probably because I typed the password wrong.
[01:51:04] Let's make sure that that's not true.
[01:51:07] So we need to go in here to band it to--
[01:51:10] it might be that my hack doesn't work.
[01:51:12] So yeah, I'm going to go ahead.
[01:51:16] It could be that I copied the password wrong,
[01:51:19] or it could be that it doesn't let you do that.
[01:51:22] So I'm trying the password this way.
[01:51:24] The reason I don't want to do SSH again is
[01:51:25] because we have to sit here and wait forever for SSH
[01:51:28] to reconnect us, if we're lucky.
[01:51:32] So it doesn't seem to be working at the moment.
[01:51:39] Okay, it finally came through.
[01:51:42] So that means the password is right and they're blocking SU.
[01:51:45] That means they specifically are blocking the SU command, which is fine.
[01:51:49] All right, so we'll just keep doing the SSH thing.
[01:51:52] You can do that trick that I taught you on anything else.
[01:51:57] So we already know from the thing here that the password is in a file in here.
[01:52:04] So we already know how to look for that.
[01:52:06] And there's a file.
[01:52:07] Now that is a very weird file, right?
[01:52:11] It is a very weird file name.
[01:52:14] So you already know how to look up that thing, but how would you do it?
[01:52:20] Google search for spaces in file name.
[01:52:22] We already did that.
[01:52:25] So, let me show you in a different window.
[01:52:30] If you were going to make a file, I'm not going to give you the solution.
[01:52:35] I'm just going to show you in a different way.
[01:52:37] So, if I were to make a file, I would say, one of the ways you can create a file is with the touch command, which you don't know yet.
[01:52:44] You can put that in.
[01:52:45] The touch command either creates a new thing or it updates the timestamp on the thing.
[01:52:51] So you can say touch foo, which I think this is read-only,
[01:52:56] so this probably won't work.
[01:52:57] Nope.
[01:52:57] So you can make a directory.
[01:52:59] You can say make directory temp rbxrob,
[01:53:04] and then you could, that makes the directory.
[01:53:06] They already told you about that.
[01:53:07] And then you could, you probably don't want to do that, though.
[01:53:10] You want to do make temp dir, make temp dash d,
[01:53:16] and that will give you a temporary directory,
[01:53:18] and you just remember the name.
[01:53:20] That's what you should probably do because then it's random.
[01:53:22] Nobody knows it and they won't steal it.
[01:53:24] It's also a useful thing to do when you're writing a script
[01:53:27] and you want to just throw away the temp directory later.
[01:53:29] Anyway, so you can't write anything.
[01:53:33] Normally, you could create new files in your home directory.
[01:53:36] That's normal, but this is a bandit, so they don't want to let you do that.
[01:53:41] So to do that or to make a new file, I can do temp rvxrob slash foo,
[01:53:45] which anybody can see.
[01:53:47] And I can do ls-ltemp rbxrob.com, and you'll see the files there.
[01:53:52] So it says it's readwritable by me, readwritable by the group, and readable by anybody on the system.
[01:53:59] And it tells when it was updated today.
[01:54:01] It tells you the user who did it.
[01:54:05] This is the number of links, hard links to the file, which you don't know about yet.
[01:54:11] And then this is the actual path.
[01:54:14] Anybody can go in there and see that file because that's what those permissions mean.
[01:54:19] But you see how I made a new file there, right?
[01:54:23] Well, what if I were to do this?
[01:54:24] What if I were to touch temp?
[01:54:26] I wanted to make a new weird file, right?
[01:54:30] Actually, let's do this.
[01:54:31] Let's go in there so it's easier to read my command.
[01:54:34] If I wanted to make a new file in here, it's over the wire free.
[01:54:39] Yes, it is.
[01:54:40] So you can do touch, you know, if I wanted to make a file called I have spaces, right,
[01:54:50] what's going to happen?
[01:54:53] It's going to say, no, I don't know what you're talking about.
[01:54:58] So in order to do that, we need to tell the system, I can either push the up arrow,
[01:55:03] I'm going to set dash VI to use VI mode.
[01:55:06] So that's really not, those aren't commands.
[01:55:10] Those aren't arguments to the command.
[01:55:12] An argument is, the command is the first thing,
[01:55:15] and then the arguments are all the things separated by spaces that come after that.
[01:55:20] And some of those arguments are options.
[01:55:23] Those are the ones that begins with dashes.
[01:55:25] So in this case, when I do this command, this is interpreted as an option.
[01:55:33] This is interpreted as just a regular argument, but all of them are arguments.
[01:55:38] And when we get into bash scripting, we're actually going to write some code to show you about this more.
[01:55:43] But in order to make all of that into one argument, and the reason it's misunderstanding is because it thinks this first argument is actually an option.
[01:55:53] So it's trying to interpret it as an option.
[01:55:55] So what we want to do is we want to make all of that into a plain old title, a string it's called.
[01:56:05] a string you can think of a string as being like a necklace with a string and there's lots of beads
[01:56:11] on the necklace and the string has you know letters and numbers and everything on it and
[01:56:16] they're all connected on a single string so a string is the name of that type specifically it's
[01:56:23] a data type so the arguments are string types so what this rep sees is it sees a string here it
[01:56:30] sees a string here, it sees a string here, and it sees a string here. Those are the arguments,
[01:56:35] are strings, and each of those is interpreted differently. And you can also do, no, we're not
[01:56:44] using that right now. So you can also do this, you can put the double quotes around it. You can put
[01:56:52] double quotes or single quotes? Double quotes allow things inside of the string to be changed.
[01:57:01] And a single quote is very, very, very, very strict. A single quote in bash does not let you
[01:57:08] change anything. So anything from the single quote at the beginning to the single quote at the end
[01:57:14] is there. The only thing that would be hard to put in there would be another single quote,
[01:57:18] right? And you can do it, but it's tricky. So right now, if I put those around there,
[01:57:25] now it still has problems. Why is it having problems, right? So that's because it's still
[01:57:34] interpreting those two dashes as a thing, right? So we can use the trick from the last lesson we
[01:57:41] just had, which is, I want to use a path name. I want to use a file name. So we tell it, I want it,
[01:57:48] I want to dot slash by any command is going to be interpreted as a file.
[01:57:53] So now I want to do that, make it into a file, and I should now have a file.
[01:58:00] Now, the really hard thing is how do you deal with that file now, right?
[01:58:06] Because you have this file with spaces in it.
[01:58:09] Speak in a way, never, ever, ever create files with spaces, ever.
[01:58:13] Not on Linux, not on Mac, not on Windows.
[01:58:16] There's never a good reason to put spaces and file names unless you're using Obsidian, in which case you don't have a choice
[01:58:22] Because the title is the file name, which is a really bad design decision
[01:58:27] You never want to do that
[01:58:30] Never want to do that. It's okay to put dashes and spaces. You could also use %20. That's a really clever
[01:58:37] hack to do that
[01:58:39] But a lot of people don't know about Unicode yet
[01:58:42] So that would be, if you know about %20, which is the Unicode character for space, you can use that hack.
[01:58:48] But I'm not going to go into that right now.
[01:58:50] That's a very advanced topic that we'll get into when we get into coding.
[01:58:53] So there you go.
[01:58:57] That gives you everything you need to know to open up Bandit 3.
[01:59:02] So we are in Bandit 2, and I've showed you how to create the spaces here.
[01:59:09] you now know how to create a file that has spaces, but how do you look at that file?
[01:59:17] Well, just change the command, right? I don't have to tell you this, right? So let's actually
[01:59:24] put something in there, echo something. You don't know about this yet, but we're going to do it.
[01:59:28] Now there's something in there, and I can cat that file, and we're going to cat the file,
[01:59:36] and you can see that there's something in there so now you know using what you know now go get
[01:59:43] the password pausing i'm going to pause i forgot to tell you one really obvious trick to this
[01:59:50] and i would be so remiss to not tell you about this all that crap about putting quotes around
[01:59:59] everything, can also be done by escaping it with a backslash. But you don't need to remember any of
[02:00:09] that if you just remember one thing. Use tab completion. If you use tab completion, you do
[02:00:18] cat dot slash dot dot dash dash. Now, I don't want to type all that file name. I never want to do that
[02:00:26] anyway. So I hit tab. And when you hit tab, the tab completion automatically knows that this has
[02:00:40] got spaces in it, and it takes care of it in a different way. Now, you could use the quoted
[02:00:45] method like I just told you and go through all that hassle, or you could just push tab.
[02:00:49] So you know the answer. Go get it. All right. Did you log in to the next server?
[02:00:56] Did you remember how to do SSH to log in to the next one?
[02:00:59] So now we're on bandit 3.
[02:01:01] And, of course, to get in here, you go back up and edit your SSH command again.
[02:01:10] You exit.
[02:01:10] You forgot to exit, right?
[02:01:12] Exit.
[02:01:12] You go back out.
[02:01:14] You SSH in.
[02:01:15] You change to 3.
[02:01:16] Log in to that.
[02:01:18] And then enter the password by pasting.
[02:01:21] You're not going to type it.
[02:01:23] So paste the password that you just put into your notes.
[02:01:26] your private notes, and then you pasted that in, and now you're in. Okay, so now we're going to go
[02:01:31] read the web page for the next one, which is where? Here we go. Nope. Yeah. So, again, I am
[02:01:45] editing the URL. We already did three, so we're going to pass, try to pass four, get the password
[02:01:50] for four, so I'm putting four in the URL and links. You can do this by just clicking on it if you're
[02:01:54] the web browser so the next level the password for the next level is stored in a hidden file
[02:01:58] in the in here directory commands you can use lz lscd cat file do you find same commands super easy
[02:02:07] you type ls there's a directory you already know about cd remember you there's a map page on cd
[02:02:15] right you have to do help cd to read about it but what is it it's this big long thing you can't read
[02:02:20] so you know something they haven't taught you yet so you can do help cd pipe to more or less and
[02:02:27] it'll tell you changing the current working directory change the working directory to dur
[02:02:32] this is kind of interesting this is a bug this here should be all caps dur the defaulter is the
[02:02:42] value of the home shell variable that's the default that's why when you type cd
[02:02:53] enter it just goes there if there is dash then it goes to the old pwd these
[02:02:58] are variables that we'll get into when we get into bash but that means it goes
[02:03:02] back to your old working directory pwd print working directory and then there's
[02:03:09] CD path which you shouldn't use that you can use if you want to but that will
[02:03:14] bypass all of that but there are safer ways to do that so that means from
[02:03:19] reading that I know to get in here I just have to do CD I tab and it
[02:03:27] completes for me I don't have to type because I'm super lazy the fancy list in
[02:03:33] tmux, I use ctrl-a-w or ctrl-b-w, and it gives me my list. That's how I use that. We're going to
[02:03:42] learn tmux later, but that's how you do that. So, and mine's been augmented with icons and stuff
[02:03:51] that show me what my directory is, and then I have an agent in there and everything. If you want to
[02:03:55] learn how to use tmux effectively, the terminal multiplexer for Linux and Unix, stay tuned. We're
[02:04:01] going to go there we're going to finish all of bandit before we do tmux bash vim all the stuff
[02:04:09] that you're seeing me use but we're going to get through bandit and we're going to learn these
[02:04:13] basic basic things and then we'll come back and learn those fun things but i'm going to learn i'm
[02:04:17] going to be using the fun things so that hopefully you'll be motivated to want to stick with me and
[02:04:21] learn those things later including how to script and bash like a power user so here we have cd in
[02:04:28] here. And we're now there. So you already know LS to look. PWD to, I have a, I have a tick. I have
[02:04:36] a habit of typing LS and PWD all the time because I, I feel uncomfortable because I don't know where
[02:04:41] I am. But here's something interesting. Here's where you can see where the tilde is actually
[02:04:45] the home directory, which is right here, which by the way, is in the Etsy password file. If you
[02:04:51] ever want to see, that's where that gets stored. And the Etsy password file, it does not enter
[02:04:58] longer and have passwords as it has passwords in it since 80s but that's what the x is it used to
[02:05:03] have passwords in there so a little bonus bit of information you can actually you can do it with
[02:05:08] less or more you can do more sd password and you can see every single user on the system
[02:05:16] we'll talk about this again later sometime but there you go there's the username here's where
[02:05:22] the password used to be and here is the ID the user ID here's the group ID here is the name for
[02:05:30] the user here is the shell which is the program that's run when you first log in and I'm sorry
[02:05:38] this is the shell over here what is this I am oh that's the home directory duh yeah so this is this
[02:05:49] is where your home directory is. So if we actually do a search through this file and we look for,
[02:05:54] I don't know, we're on Bandit 3, right? We can go on Bandit 3 now. You'll see that Bandit 3,
[02:06:00] Behemoth Level 3, Bandit 3, whatever. Here's your home directory right here. And here is your shell
[02:06:08] that is run. In this case, it's using the default Linux shell, which is Bash,
[02:06:12] which you should use. You may have heard of other shells. I recommend strongly to stick with Bash
[02:06:19] because you'll be scripting in Bash already,
[02:06:21] so why not use it as your shell?
[02:06:23] It's the most powerful shell there is,
[02:06:25] and also the most common.
[02:06:27] So let's stick with that.
[02:06:30] Anyway, I just wanted to show you that for a second.
[02:06:32] You already know how to look at files in the directory,
[02:06:33] so we're going to type ls.
[02:06:35] And you see there's nothing in here.
[02:06:39] All right, well, that's confusing.
[02:06:41] It says there's something in here.
[02:06:43] Let's read the thing again.
[02:06:46] The password for the next level is,
[02:06:48] there's a secret word here,
[02:06:50] is stored in a hidden file.
[02:06:53] So, what does hidden mean to Linux and Unix?
[02:07:00] It means that the file begins with a dot.
[02:07:05] Not to be confused with a directory that is a dot
[02:07:12] for the local directory,
[02:07:14] or the parent directory which is dot dot.
[02:07:17] So dot slash is the local directory.
[02:07:19] Dot foo is a foo file that is hidden in the local directory.
[02:07:25] So I've given you as much information as you need.
[02:07:29] How do you imagine you would figure out
[02:07:32] how to print or list the hidden files in a directory?
[02:07:37] How would you figure that out?
[02:07:40] What command would you use?
[02:07:42] Pause the video.
[02:07:43] Answer that for yourself.
[02:07:44] The answer is ls, you're gonna use the ls command.
[02:07:51] There's many things you could use here.
[02:07:53] In fact, I'm gonna share a little story with you
[02:07:56] so you can do this with style.
[02:07:59] I once caught a hacker who had trojened the ls command
[02:08:03] on my system so that the ls command no longer displayed
[02:08:10] their rat's nest rootkit therefore if i typed ls i would they were invisible i would not see them
[02:08:18] and i suspected i had been hacked so i said let's see if they trojan the most powerful command in
[02:08:25] all of unix find and certainly they did not and i have never run into a rootkit that root that root
[02:08:34] They would have to be a substantial rootkit to trojan the find command.
[02:08:40] So most of the simpler rootkits will trojan ls,
[02:08:43] and they'll take over ls with a command that hides that from you, right?
[02:08:47] But there are lots of other commands to show the files in the current directory.
[02:08:51] So I'm going to show you how to do it the way they want you to do it,
[02:08:54] and then I'm going to show you the cool way to do it.
[02:08:56] So by typing ls-h here, wait, let's type manls.
[02:09:04] why is find the most powerful command read man find read man find and see everything that it can
[02:09:14] do it is you can make an entire tripwire program that detects a hacker on your system with just
[02:09:20] the find command and cron job and we will do that we will write we will make a tripwire command
[02:09:26] that does that very thing um it is and is say insanely powerful plus you can also use it on
[02:09:33] Windows because you can run Unix find on Windows if you know how to do it to get around the find
[02:09:39] that comes with Windows. Anyway, so we're going to do man ls. So ls has, you can see here, help.
[02:09:48] Is there anything in here that we might want? You know what? I really don't want to read it,
[02:09:53] so I'm going to search slash for hidden. Okay, I found a hit. Okay, so hidden dash a says I can
[02:10:02] see all the hidden. And so we're going to do that. So ls-a. Oh, look at that. We see hidden. We also
[02:10:12] see the local directory dot and the two dots for the parent directory. When you do this, what it's
[02:10:21] doing is it's listing the contents of the inode table for this directory. And you're like, what is
[02:10:29] an inode, right? Put this in your list. I'm teaching you stuff that's like advanced. So look up what
[02:10:36] an inode is. So let's say, what is an inode? What is an inode? An inode is a data structure that
[02:10:44] describes a file system object. This is happening under this, behind the scenes, okay? So file
[02:10:51] systems are these directories, the folders with stuff in them. These are systems. There's multiple
[02:10:57] types of them, but they all have the basic same structure, and they're all driven differently
[02:11:02] underneath, but they all have this idea of an inode in common.
[02:11:07] The reason it's important is because you can run out of inodes, or you can exhaust the
[02:11:12] inodes on a system to take it down.
[02:11:14] There are some interesting things about this, but they're all inodes, and the reason they're
[02:11:20] called node is because they follow what's called a graph model.
[02:11:27] and it's a graph design pattern and I don't want to get deeply into what a graph is but
[02:11:33] a graph is a way it's a data structure that you'll eventually learn in data structures you'll
[02:11:38] eventually want to learn link lists and and graphs and maps and all these data structures if you ever
[02:11:43] want to get into software engineering you have to learn it but it's it's it's practical for you to
[02:11:48] understand it in general because this is what's behind the listing that we had so what we are
[02:11:54] are looking at is a single inode entry, and an inode contains all the information about
[02:12:00] that directory.
[02:12:01] It contains, the dot is a pair, is a data set value that contains a link to the top directory.
[02:12:08] The dot dot, I'm sorry, the dot dot dot, the dot is a reference to the current directory
[02:12:12] that other things use, and then the other things that are in there are itemized lists.
[02:12:20] If you were to look at a table, like a spreadsheet, you would see them there, and they would all
[02:12:23] be in there.
[02:12:24] And it would tell you what type of thing it is, what permissions it has, it would be how
[02:12:29] big it is.
[02:12:30] And if it's a text file of a certain size, the content of the text file is actually saved
[02:12:36] in the inode table, instead of being saved in a separate file for quick reference.
[02:12:42] And this is useful information when it comes to storing configuration data and stuff like
[02:12:46] that, and being afraid of how long it's going to take to make these inodes.
[02:12:51] On occasion, if the inode entry for a file is small enough, it doesn't even touch disk.
[02:12:58] The only place it gets written is to the inode table, which is cached at different intervals
[02:13:02] to disk, and the disk drive being the thing where stuff gets stored.
[02:13:06] Okay, so that's what an inode is.
[02:13:10] I just wanted to make sure Geek Unix operating system, each file is identified by an inode,
[02:13:17] which stands for index node.
[02:13:18] Inode has special data structures.
[02:13:20] Now, you might wonder why, in addition to it being called an iNode, why is it not being called an iFile or an iMap or something?
[02:13:29] And you're going to come across this a lot in the Linux world, especially with people that are my age.
[02:13:35] They'll say everything in Unix and Linux, everything is a file.
[02:13:41] And I want you to think about that statement for a bit because it's true.
[02:13:47] The Unix design, the original genius of Unix, is that everything in Unix is a file.
[02:13:54] And I mean everything.
[02:13:56] A running process is a file.
[02:13:58] A device, your sound card, your microphone is a file.
[02:14:03] They're all inodes.
[02:14:06] They're files.
[02:14:07] That's why the file command is so important.
[02:14:10] And while I'm on this topic, I want to show you something kind of cool.
[02:14:14] So, like, if you look in your file system under dev, you'll see a bunch of stuff.
[02:14:18] And by the way, when I got hacked, the hacker tried to disguise his rootkit as, their rootkit,
[02:14:25] as something in the slash dev directory, which are all devices.
[02:14:31] And these things are, of course, not text files, right?
[02:14:35] They're all doing different things.
[02:14:37] You see, std error, std out, std map.
[02:14:38] And they're there.
[02:14:40] But you can use the file command to tell you what type of thing it is.
[02:14:44] And, strictly speaking, what it's telling you, you can say in common vernacular that
[02:14:50] that's what type of file it is, but the truth is the proper way to say that is that's what
[02:14:56] type of inode it is, okay?
[02:14:59] And you have entire file systems and branches that do not exist on disk.
[02:15:05] So /proc, ls/proc, /proc is every single running process.
[02:15:17] This is a virtual directory, but as I said in Unix and Linux, everything is a file.
[02:15:24] Everything is a file or directory, everything is an inode.
[02:15:26] So /proc is an inode that's very special.
[02:15:30] It's very special.
[02:15:31] It's a virtual inode.
[02:15:32] In fact, I don't even know if it technically qualifies as an inode.
[02:15:35] just simulating what an inode is right and the thing that's really cool about
[02:15:39] this is you can look at all kinds of stuff here you can actually kill
[02:15:42] processes you can look at at at who the ownership is you can look at what
[02:15:47] arguments were used and a bunch of stuff in fact you can look at your current
[02:15:51] process we're gonna get into processes later but what is it is it is it what's
[02:16:00] What's the environment variable for the current process?
[02:16:07] I think it's this.
[02:16:08] No, I think it's-- yeah, there we go.
[02:16:11] So that's a special variable that we'll get to later.
[02:16:14] But this shows you you cannot create your own .files.
[02:16:18] Absolutely not.
[02:16:19] You can use the /tmp directory and put all your stuff in there.
[02:16:22] And that's what you should probably do.
[02:16:25] But I would not recommend it.
[02:16:26] I would just recommend doing the minimum
[02:16:28] and doing your other work someplace else.
[02:16:30] So this tells you the process ID of my, we haven't gotten into processes yet, but everything that
[02:16:36] runs on the computer has a process ID and you can kill that thing, you can monitor it, you can trace
[02:16:41] it, you can produce output for it. But if you wanted to see all the information about my process,
[02:16:48] you can go into proc slash 3062372 and you can see all of the information that's available about
[02:16:58] this process, including things like, and these are all files, by the way. So what is this file?
[02:17:06] What is the CWD file? It's a symbolic link. So see, it made a symbolic link pointing to my home
[02:17:11] directory. How about the exe? What is that about? Okay, that is a symbolic link to user bin bash.
[02:17:19] That says what the program is that's running, right? And all these commands can be listed with
[02:17:26] PS and PS-AUX, but these are all things that we're not going to learn today.
[02:17:30] Here's all of the programs that I have running.
[02:17:33] Oh, I'm on my own system.
[02:17:35] I'm not on Bandit, which is fine.
[02:17:37] But yeah, see, there's the process right there that's running the Bandit connection and stuff.
[02:17:42] So, you know, it's kind of a, for system administration and for hacking, you need to know this.
[02:17:47] It's a little bit advanced for the Bandit stuff.
[02:17:50] But I just wanted you to see that the file command and the ls command have a lot of practical usage outside of that.
[02:18:00] Now, let me teach you the trick to see the hidden files.
[02:18:03] So here we are.
[02:18:06] We did the lsha, but if you want to do this in style, do this.
[02:18:11] Find space dot.
[02:18:13] And it will show you every file that's in there.
[02:18:17] And therefore, if the ls command has been taken over like many rootkits do, you can still use the find command to see all the files that are there.
[02:18:26] And if you want to see what files are there and to see what their type are, you can use, is it dash l? Is it dash a? Oh no.
[02:18:38] I'm sorry. You need to do dot dash ls. That's it.
[02:18:42] And that will give you a much more readable, you can probably do human readable and stuff, I don't know.
[02:18:49] And not only that, but with find, you can actually execute things on the file.
[02:18:54] And that's one of the reasons that man find is your friend.
[02:18:58] You will find yourself, get it, using find a lot, especially in a hacker environment.
[02:19:07] And you can use it to, one of the most common ways to use find is to identify files that
[02:19:13] are in a directory that have something in the name.
[02:19:17] It's the best way to search an entire directory structure for something.
[02:19:22] And if you look at my cdd command, I use find for this purpose.
[02:19:27] Let me just do this.
[02:19:34] Let me show you this.
[02:19:37] so here's my cdd command some people have been asking about it and it uses find so um we're
[02:19:49] going to learn all of this you guys you're going to learn you'll be able to understand every single
[02:19:52] thing in this file by the time we're done so um this is so this tells you the usage um it uses
[02:20:00] awk to parse the environment variable which i probably would have done with pearl but my ai did
[02:20:04] it with awk that's fine but yeah there's fine so it uses the find command here and it finds the
[02:20:13] roots it tells it how deep to go and what the maximum depth is and then it produces a list of
[02:20:19] a whole bunch of files but by using a similar function like that you can do here so if I just
[02:20:24] find from here you see all the files there's a lot of files right so but maybe I don't want all
[02:20:29] those files maybe I want to say I only want to find the files that have the
[02:20:35] name that engine go so I can do find dot name and put a star go and with the
[02:20:43] thing and it will show me all the all the go files so this is gives me every
[02:20:48] one if I wanted to count them I pipe it to WC to count them all that means I
[02:20:52] have almost 14,000 files that end in .go in my home directory.
[02:21:00] And you can do a lot of advanced things with this.
[02:21:03] And by the way, there's another subcommand
[02:21:06] called exe exec, which you can execute any command
[02:21:10] on any of the files that match the list.
[02:21:12] You can see where this goes, right?
[02:21:13] And I want to talk about this, because this very much
[02:21:16] emphasizes the power of the Unix philosophy, which
[02:21:18] is to make one thing that does it really well
[02:21:20] and make sure it integrates well with everything else,
[02:21:23] and then tie all that stuff together.
[02:21:25] And you can create extremely powerful combinations.
[02:21:29] And you're going to see this repeatedly
[02:21:31] throughout this exercise.
[02:21:33] So I know we're only on Bandit 3,
[02:21:35] but hopefully this has been useful.
[02:21:37] We're approaching the end of our time here.
[02:21:42] So maybe we can do one more.
[02:21:44] Let's see this.
[02:21:45] So you already know how to look in that file.
[02:21:47] Go do it.
[02:21:48] Go do it and save your password and put those notes.
[02:21:51] Put all of that stuff I just did.
[02:21:53] Pause and take a moment.
[02:21:54] Put all of that stuff in your notes.
[02:21:56] I will be back in just a second.
[02:21:58] All right, did you get all that captured?
[02:22:00] Okay, time for us to go back and go to Bandit 5.
[02:22:03] Bandit 5, the password for the next level is stored
[02:22:08] in the only human readable file and in here directory.
[02:22:11] Tip, if the terminal is messed up, try reset.
[02:22:15] I thought we already did that.
[02:22:18] That sounds like the last one.
[02:22:20] In the only human readable file.
[02:22:23] That means there must be more than one file.
[02:22:25] What do you think?
[02:22:26] Let's go look.
[02:22:27] So, bandit notes, I don't need that.
[02:22:31] Go back, where's my bandit?
[02:22:36] Here we go.
[02:22:37] So, oh shit, there's a password.
[02:22:39] My AI's gonna flag this video
[02:22:43] for having the password in there.
[02:22:46] It's not the password, you guys, it's public.
[02:22:47] so it's fine.
[02:22:48] Besides, you're gonna type that in?
[02:22:53] No, go solve the level and copy and paste the password.
[02:22:56] Okay, so I have to exit this, though,
[02:22:58] and then I have to log in again.
[02:22:59] So I'll push the up arrow, change it to four,
[02:23:02] and I have to paste the new password, which you just saw.
[02:23:10] And that's gonna go in, it takes a while
[02:23:16] because it's a busy system.
[02:23:19] OK, so now we're in.
[02:23:21] And we start out by typing ls.
[02:23:25] We see in here, we already know to go in there.
[02:23:26] We did that last time.
[02:23:27] Type ls again.
[02:23:29] Oh my gosh, there's lots of files.
[02:23:31] Well, let's make sure we see everything ls-a.
[02:23:33] OK, so there are no hidden files.
[02:23:41] But now we need-- actually, I already
[02:23:43] told you the answer to this on accident.
[02:23:45] So it says you need to see the only human-readable file.
[02:23:51] So we need to use some of the more options on ls.
[02:23:54] You already know them.
[02:23:55] Pause the video if you want to try to do it on your own.
[02:24:00] ls-l shows you all the files.
[02:24:03] So all of these files are readable,
[02:24:05] but what does it mean by being human-readable?
[02:24:09] Hmm, what does that mean?
[02:24:13] You'll notice that in the instructions, it said,
[02:24:15] and by the way, here's how you fix your screwed up terminal,
[02:24:19] because we are going to screw our terminals up.
[02:24:23] Somebody earlier talked about %20.
[02:24:25] That is because every one of these characters
[02:24:29] is getting printed out to a terminal emulator,
[02:24:31] which we'll talk about in a second.
[02:24:33] When we do terminal installation later,
[02:24:35] we'll talk about what terminals actually are.
[02:24:39] And they're really terminal emulators.
[02:24:42] And so let's, how do we look at those files, right?
[02:24:46] So we would do the stuff we know already,
[02:24:48] which won't work, right?
[02:24:50] Well, we know this, we know to fix this,
[02:24:51] we can go like that.
[02:24:53] So what the heck?
[02:24:56] What is all that jazz?
[02:24:58] Right, well, cat just like dumped out
[02:25:01] all this crazy stuff to the screen.
[02:25:03] And that's because you don't know, yeah,
[02:25:07] if you wanted to look at all the files at once,
[02:25:09] you could do that, you could do cat star,
[02:25:11] and that'll cat all the files that are here.
[02:25:15] Oh no, you can't, because that expands to the dash dash.
[02:25:18] It doesn't work, nevermind.
[02:25:19] You could do something else though, watch this.
[02:25:22] This is something new, you don't know.
[02:25:24] You do exec on every single file, exec,
[02:25:27] and then we want to do cat on the file,
[02:25:29] so we do it that way, and then we do backslash that.
[02:25:32] That's how you do it in find.
[02:25:33] What that says is for every file in the current directory,
[02:25:36] execute the cat command on this,
[02:25:39] replace these two curly brackets with whatever the thing is.
[02:25:44] And then you have to give it a semicolon at the end.
[02:25:47] And if you do that, then it will print all those files out
[02:25:51] and like be a mess.
[02:25:56] You can see here, though, that one of the files
[02:25:58] has got something in it, right?
[02:26:00] One of the files has got something besides gibberish in it.
[02:26:02] But how do we know that, right?
[02:26:05] How do we know which one it is?
[02:26:08] so there's another thing you can do here if you don't want to use find like that i'm going to
[02:26:14] teach you a little shell scripting that's not taught by the tutorial okay so we we're in here
[02:26:20] we have all these files but we want to do something to each file this is very very common
[02:26:24] one-liner so in the bash shell we can do this we can do for instead of doing just ls on the thing
[02:26:31] let's say we want to do a command on each file ls sal gives us every file but let's say we want
[02:26:37] to do a command to every single file so we're going to make a for loop this is extremely common
[02:26:43] it's a common idiom there's a new word write that in your notes an idiom is like a string of text
[02:26:51] or a way of writing something that's very common in coding so an idiom like if then this this is also
[02:26:58] uh a part of structured programming so you know a for loop a for loop says for each item do this
[02:27:06] Okay, so we're going to say for, we're going to say for, and we need to make up a variable,
[02:27:13] which you don't know what that is yet. A variable is a temporary placeholder,
[02:27:17] kind of like those curly brackets in the find we just did, but it has a name. So we're going to say
[02:27:22] for I, I always use I, especially if you're incrementing stuff. You could use anything here.
[02:27:27] You could say for this file, but who wants to type that? So I'm not typing that. This isn't going to
[02:27:33] be a loop on one line. Now, you can put this on multiple lines, but we'll get into that later.
[02:27:37] 4i in, this is bash that we're writing, bash scripting. And then we need something that's
[02:27:44] going to list every one of those files, okay? We already know that because somebody suggested it.
[02:27:49] There's something called a glob star. It's a star. And if you use a star, that represents
[02:27:54] everything in here, right? So, like, if you do ls star, it'll try it. Now, the reason that's not
[02:28:01] working is because the star tries to expand and it still has the dashes in it. They're not escaped.
[02:28:06] That's because they're all file names that begin with dash. So we're going to get around that by
[02:28:11] making all of this into one command. So for i in and we're going to say star do echo. You don't
[02:28:19] know about this yet, but echo is just print. Echo i, dollar i says, hey, remember this variable we
[02:28:25] over here, use it here. And you indicate a variable with a dollar in front. So, and then you do a
[02:28:32] semicolon, which is the same as a line return. This is as if we've written all of this on separate
[02:28:36] lines. And then we do done. That ends the loop. So that's a, if you saw that written out, it would
[02:28:42] all, you know, be three lines and that would be the end of the loop. So we run this and you can
[02:28:46] see that it does the thing. It prints all of our little lines here. But here's what's cool. Now we
[02:28:51] can actually do other things to it that we can't do on, like as someone suggested, with just a star.
[02:28:57] We can do individual commands. So I can go up in my history, and I'm going to go over here. I'm
[02:29:04] using arrows, because you probably would use arrows instead of VI mode. But instead of echoing it,
[02:29:09] let's actually, let's keep echo there for a while. This is something I love to do. And let's build up
[02:29:15] the command we're about to execute. And then let's print out the command we want to execute. And then
[02:29:19] will take echo out and it will actually run the command. So let's say echo dots that. How about
[02:29:26] that? What is that going to do? Oh, okay, cool. Right. Let's go back up and you just keep modifying
[02:29:31] this one liner. This is one of the most powerful parts about the command line. And we'd be
[02:29:36] programming y'all when you are on the command line from the first LS to the most complicated
[02:29:42] single-line file command, you are coding. And if you don't believe me, go look at the
[02:29:49] agentic AIs, what they are doing all the time. I'm going to pull one up for you just to show you.
[02:29:53] If you pull up one of the AIs and watch what it's doing, it is building these complex commands
[02:29:59] that are, oops, this building complex commands like show me, show me, show me, show me all my files.
[02:30:13] And when you look at it, when you talk to an agent, this is why it's so important that you
[02:30:18] learn the terminal. You can look at the command it's executing. Look what it's doing. Look familiar?
[02:30:24] The agent itself, the agent itself is executing very powerful one-line commands.
[02:30:31] I'm going to say this with extreme emphasis.
[02:30:35] Learning how to make and read powerful one-line commands in Unix and Linux is a mandatory skill beginning with the age of AI, but much before that.
[02:30:48] you cannot comprehend what an agent is doing without understanding how to interpret the command
[02:30:55] line. There has never been a more important time to learn the command line. Okay, so anyway,
[02:31:05] type star doesn't work because, I mean, type might not croak. Let's try that again.
[02:31:11] Type might not croak. Let's try that one. That's a good try. I'm going to try that. It might not
[02:31:16] croak on the dash. The reason the other command croaks on the globstar is the globstar gets
[02:31:21] expanded. You don't know about this yet, but it gets expanded into all the file names, so it's
[02:31:24] the same as if you typed all the file names on the command line. That's why it fails. The type
[02:31:28] command, however, may not care, so it really depends on the command. So let's go back and find
[02:31:34] another command where we're on bandit. Here we are. So we're going to continue down the for loop,
[02:31:40] for thing. But yeah, so this is going to go ahead and echo the thing. Now, instead of this, we could
[02:31:47] actually echo file, and that's going to tell us we already know file. It gives us what type of file
[02:31:53] it is. So this gives us the command it would execute. As I said, my preferred way to do this,
[02:32:00] some of these commands you're going to be doing eventually as root and going to be extremely
[02:32:04] dangerous, and you're going to be doing them to multiple files at once. So my suggestion to you
[02:32:10] is to always echo the command
[02:32:13] because you don't know how I is going to be interpreted,
[02:32:16] you don't know how it's going to expand
[02:32:18] until you get it to the point where the command
[02:32:21] looks exactly like what you want to execute.
[02:32:23] And when the command is there
[02:32:25] and you want to run that on every file,
[02:32:27] then you can go ahead and get rid of echo,
[02:32:31] which just interprets it as a string,
[02:32:33] and you can run it at,
[02:32:34] and it will actually show you the command for each one.
[02:32:38] Okay, so here we can see that we have data file, a data file, a non-ISO ASCII text, a data data, ASCII text, non-ISO extended ASCII text, and the terminators.
[02:32:49] So it looks like we have three different files that we can read that we can now look at, right?
[02:32:55] And we were able to isolate that.
[02:32:57] Just for interest, I'm going to try type star, which does not work for the same reason that
[02:33:03] Echo doesn't work because all the star does is expand all of the file names, which is
[02:33:09] exactly the same as typing type space dash file dash file dash file, which is a fail
[02:33:15] because you have to do dot slash in order to make it work.
[02:33:18] Therefore, the for loop is the better way to go.
[02:33:20] All right.
[02:33:21] So we've learned a lot here.
[02:33:22] Make sure you get that into your notes.
[02:33:26] I'm confident that you can figure out where the password is now that you know what file is a text
[02:33:31] file. So I'm not going to give you further instruction on that. Go ahead and find that
[02:33:35] password and make sure you write those notes down so you don't lose those. So I'm going to
[02:33:41] pause the video. I don't know about you, but I'm running out of steam. So I'm glad you got those
[02:33:48] passwords ready to go. We'll pick up where we left off when we come back on next Saturday at
[02:33:55] 10 a.m. And hey, LaMondra, how are you doing? So come on back and we'll have fun doing Over the
[02:34:04] Wire. If you want to continue working on Over the Wire, go for it. Go for it. Go try Over the Wire.
[02:34:10] But may I make a recommendation for this week? For this week, what I would do is I would focus
[02:34:14] on the stuff that we've talked about and I would get yourself that GitHub account.
[02:34:21] I would save your notes in there, make sure they're saved, make sure your passwords are saved,
[02:34:25] make sure that you're good with SSH, make sure that you've read some of those man pages more
[02:34:31] the way you want to read them, and that you're ready to go for next time. And particularly,
[02:34:35] I think a lot of you are probably going to spend time trying to add colors to your terminal
[02:34:39] and make your terminals a little prettier and all of that. And that would be great. This would
[02:34:43] be a great time to do that. And as I said, I have additional videos in coworking and
[02:34:51] recently I produced a four-hour video of me setting up what you're looking at now,
[02:34:55] this computer running WSL2. So please feel free to go look at all that stuff. It's been really fun
[02:35:02] having you today, so please come back and we'll keep working on it. A little bit every week,
[02:35:07] you'll be good.
