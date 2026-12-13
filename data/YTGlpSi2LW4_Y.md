# Get on the Terminal: Windows Terminal, Gruvbox, and Nerd Fonts (Beginner Boost - #4)

Covers day four of the Beginner Boost: getting a usable, good-looking terminal on Windows, Mac, and Linux. Recommends the default terminals (Windows Terminal, Mac Terminal, GNOME Terminal) over Alacritty and Kitty, explains the difference between terminals, TUIs, CLIs, and shells, and discusses Git Bash, the Gruvbox and Solarized themes, Nerd Fonts, VS Code's built-in terminal, Vim versus Vim plugins, and WSL2 in preparation for Docker.

https://github.com/rwxrob/boost

Chapters:
0:00 Waiting for stream to start
5:30 Intro and starting on time
12:02 Day four goals and overview
17:17 Nerd Fonts and fixing a broken terminal
24:07 Getting Windows Terminal
30:09 WSL2 problems on Windows
32:01 Alacritty and Kitty quirks
39:09 Just use the default terminal
44:11 Terminal versus command line shell
45:04 History of terminals and teletypes
47:56 Terminal UI versus command line
53:07 Terminal is not the shell or OS
54:52 Do you need Git Bash
58:51 Graphics pipeline and TTY devices
1:02:08 Gruvbox and Solarized color themes
1:14:07 VS Code built-in terminal and themes
1:26:46 VS Code memory use and editor choice
1:32:53 Fat IDEs versus lightweight editors
1:38:20 Why Vim over Vim plugins
1:45:09 POSIX shell plans and minimal vimrc
1:49:09 Emacs, containers, and editor freedom
1:53:17 WSL2 and Docker on Windows
1:59:11 Day five preview and stream length
2:02:59 Docker on Mac with brew

`#terminal #linux #beginners #windowsterminal #vim #vscode #wsl2 #gruvbox #bash`

## Category

Education

## Transcription

[00:00:00] Thank you.
[00:00:30] Thank you.
[00:01:00] Thank you.
[00:01:30] Thank you.
[00:02:00] Thank you.
[00:02:30] Thank you.
[00:03:00] Thank you.
[00:03:30] Thank you.
[00:04:00] Thank you.
[00:04:30] Thank you.
[00:05:00] Thank you.
[00:05:30] all right my wife and i had some sort of a disconnect on dinner i was like i'm hungry
[00:05:42] i feel so bad um all right we are going to get going here on beginner boost day four
[00:05:49] so i'm already uh two minutes over my normal time i don't know let me ask you guys really
[00:05:57] quick. This is the problem with starting on time. People wander in kind of late, you know what I
[00:06:03] mean? So if I start on time, this is an age-old problem I've had, even when I've been teaching at
[00:06:09] school and stuff. If I start on time, then people get used to knowing that I start on time, and then
[00:06:14] they end up figuring out that they're late, and then they learn to come early. If I give, say I
[00:06:19] will wait for five minutes for people to come around, people figure out that there's an extra
[00:06:23] five minutes. And so they're still five minutes late. So the way my theory goes on this is people
[00:06:27] are going to be late, are always going to be late, no matter what time you start. And so if you keep
[00:06:34] pushing it back, they'll keep being late for that time and you end up losing the time. So as of
[00:06:40] tomorrow, at seven o'clock, I am going to start with our lesson or whatever it is that we had to
[00:06:47] do. And so if you're not here at seven, like at seven, you can go see the VOD and you won't learn
[00:06:53] anything. There's a really good chance I'll actually start my first video at seven. I'm
[00:06:57] going to try to, I mean, I obviously have a certain amount of administrative stuff that I have to do
[00:07:03] at the beginning, so we'll let that, but I can't guarantee that's going to be the case every time.
[00:07:11] All right.
[00:07:12] How's that?
[00:07:13] Regex Blackmagic.
[00:07:16] Keep it right.
[00:07:17] I know it rears to the zeroth argument, which is the name of the script,
[00:07:20] and I know that somehow cuts away the path and returns its script name,
[00:07:24] but I don't know.
[00:07:24] Are we talking about some sort of script?
[00:07:28] You guys are looking at scripts together?
[00:07:29] Oh, parameter expansion.
[00:07:31] Yeah, that's what that's going on.
[00:07:32] That's parameter expansion, guys.
[00:07:34] That is the same as base name.
[00:07:37] So just let me let you know that.
[00:07:40] So the answer to your question is that $0 thing you posted, that is a parameter expansion that is exactly the same as calling the command base name, which gives you.
[00:07:55] So this is a little bit of fun trivia here.
[00:07:57] We're going to get into shell scripting.
[00:07:59] It's actually the first scripting language we're going to learn to code.
[00:08:02] And there's some cryptic stuff here.
[00:08:05] So one of the things is this.
[00:08:07] So if I did, I don't know, foo equals some bar.
[00:08:18] So there we go.
[00:08:21] If we do foo, right, that'll just echo foo.
[00:08:24] But if I say I want to chomp all the way, I want to chomp everything up to the first slash,
[00:08:30] and you just get bar, which is exactly the same as base name bar.
[00:08:37] same thing difference is is it base name is an executable that has to be invoked with a subshell
[00:08:47] we're going to talk all about that when we do shell scripting that's why that's actually one
[00:08:50] of the reasons i want to learn shell scripting first even though it's very non-traditional to
[00:08:54] start with shell scripting first i think it i think it's going to give you a really solid handle
[00:08:57] on what's going on on the command line you know and you might you might as well just learn the
[00:09:03] if statements and logic and stuff and boom you got a language under your belt you know why not
[00:09:07] so um so that's what's up with that uh all right so let's let's go back and i've been working on a
[00:09:18] lot of stuff today making a workspace builder thing and that's because today we're going to
[00:09:23] be doing a bunch of stuff with um uh we're going to be doing a bunch of stuff with containers i
[00:09:34] believe today for the first time uh and shell can make you feel dangerous it is it's dangerous and
[00:09:39] awesome how's it going deflare welcome everybody um so let's go back to where we are again so if
[00:09:47] you haven't if you're new uh the the source of all truth and knowledge for the boost here's one space
[00:09:54] to go it's in the the this is in the title today but this is where you want to bookmark bookmark
[00:10:00] it star it watch it rss feed follow it if you want to because if anything at all changes here
[00:10:08] you want to know about it if you want to stay up on the boost and i decided to make this a repo
[00:10:13] instead of oops uh i decided to make this a repo uh instead of a what do you mean s command not
[00:10:22] found. Did I break my script? I think I did. Uh-oh. Bad me. There we go. So I've been playing with my
[00:10:32] path today in case you're wondering. So that's the best way, the most efficient way to do this
[00:10:38] because it can search everything. You can go in there and you can search for things that you're
[00:10:41] missing and find it and all that. If I was doing this as a website, that would take a lot more
[00:10:46] effort to keep that maintained. That's actually what got us last week and last time and every
[00:10:50] other times. So I'm in the process of putting all knowledge that I have whatsoever, uh, into one of
[00:10:56] like five repos that are based on Zettelkasten, which we did a video about two days ago. Uh, so
[00:11:02] if, if you're new and you're wondering, you're going to be lost. So I'm gonna tell you right
[00:11:06] now, if you're new, you're going to be lost. You need to go back and watch day zero, day one,
[00:11:12] and day two. Okay. And day three, we are on day three, aren't we? Or did I get it wrong?
[00:11:20] A little learning is a dangerous thing.
[00:11:22] Drink deep and taste not the period in the spring.
[00:11:27] Their shallows draw to intoxicate the brain.
[00:11:29] And drinking literally sober thus again.
[00:11:32] That's cool.
[00:11:36] The sound is quite low.
[00:11:39] That would be inconsistent with the indicators I have.
[00:11:46] Unless there's something else here.
[00:11:49] I'm showing my sound as high.
[00:11:51] Does anybody else have that for that?
[00:11:52] All right, just checking.
[00:11:54] Thank you for the coffee, woman from outside of the screenshot.
[00:12:01] Bye.
[00:12:02] So, I actually think I might have the day wrong.
[00:12:07] What day is it today?
[00:12:09] We're on day four, right?
[00:12:11] Day three.
[00:12:13] Day three.
[00:12:14] Okay. Day three was Linux and Unix. We talked about the Linux approach yesterday and we're good to go. So now we're back to day four, getting on the terminal. And this actually, I noticed I didn't put containers into day four. We might be able to fit this in today, but I don't want to push this really hard.
[00:12:38] So what is the goal for day four? Today's goal is to get a terminal for you working, right?
[00:12:47] And as usual, the purpose of Beginner Boost is not to do it for you, it's to help you get through
[00:12:52] it, help you learn on your own. It's to show you what you don't know, help you understand what
[00:12:57] those things are, and then help you as a community figure out how to do those things. So you're not
[00:13:03] going to see a lot of videos from me showing you step-by-step how to do things because there's tons
[00:13:07] of stuff out there about that. And if there isn't, then we will do it. But in this particular case,
[00:13:12] there's not a lot of stuff to say. So what I'm going to tell you to do right now, if you haven't
[00:13:17] done it, is first of all, if you have a Mac, you need to get a terminal. And I've thought about
[00:13:26] doing this. I actually have the equipment to do it. It's just not set up right now to actually
[00:13:29] plug a Mac in and show you how to use a terminal on a Mac. But I'm going to attempt to do that by
[00:13:34] identifying some resources online, some videos and stuff to show you that you can go watch the
[00:13:38] same thing. But the bottom line is you can just open up a Mac and, and have a terminal and get
[00:13:43] it working. Uh, and same thing with windows, you can just open up a console, uh, you know,
[00:13:51] type CMD and you've got a windows terminal. Now windows is going to take a little bit more doing
[00:13:55] and we're going to get into that. Um, and I'm just overviewing the day and then we'll go through
[00:13:59] this one POMO session at a time for each one.
[00:14:03] And we'll address the questions about VS Code and whether
[00:14:07] the terminal in there is okay and Alacrity and Kitty and all that.
[00:14:11] Let's put Kitty up here.
[00:14:14] All these other great terminals that are out there and what to do about those.
[00:14:18] And we're going to talk about WSL
[00:14:23] actually WSL
[00:14:30] comes down here a little bit farther on
[00:14:32] but we are going to talk about
[00:14:33] actually let's put it in here
[00:14:35] what about WSL
[00:14:37] on Windows
[00:14:40] okay so
[00:14:41] and I've actually had some new information
[00:14:44] on that so
[00:14:46] we'll cover that
[00:14:47] alright
[00:14:50] All right. So that's the overview today. So the goal for today is for you to be on a terminal.
[00:14:58] It might not be pretty. If we're going to spend any time at all today customizing the terminal to
[00:15:04] be pretty and look pretty for you, which isn't always a factor of the terminal itself. Sometimes
[00:15:10] it's like directory colors and things like that. There's some other configurations you have to set
[00:15:15] and we'll get into that but but just the baseline theme stuff like that uh you know what what can
[00:15:21] you do with the theme how can you change it and think um and so so that's that's what that's what
[00:15:27] we're going to cover uh these three here are all about windows so uh
[00:15:40] i'm going to keep these under windows and uh we're going to do mac
[00:15:45] and we'll do mac here mac is actually really easy and is there i mean i don't imagine there's
[00:15:53] anybody out there if if you have linux i don't have to tell you what to do you just click on it
[00:15:58] okay so so i'll get the only videos i'm gonna have to so let's do the linux one really fast
[00:16:05] during this pomo. If you have Linux, just push the command key, super key, Windows key, whatever you
[00:16:12] want to call it, and type terminal and hit enter. There's your terminal. You have a terminal. That's
[00:16:20] all you have to do. And then you can go in and configure your terminal. So actually, let's start
[00:16:23] with Linux before we end this one. So if you happen to have Linux installed, and we're not going to
[00:16:27] talk about whether you should install Linux or not. We talked about that yesterday. Go back and watch
[00:16:31] day three, particularly the end of day three, we talked all about what I recommend you should do.
[00:16:35] You don't necessarily have to install Linux on hardware, but go back and watch that.
[00:16:40] So if, what about, but if you have Linux and you've got it installed, it's pretty easy.
[00:16:47] You just, you know, and you go to your preferences here. I'm using GNOME Terminal.
[00:16:50] We're not going to get into the specific terminals. If you have questions about your
[00:16:53] terminals during the breaks and stuff, let us know. And we're here to help you set that up.
[00:16:58] But I really don't want to lose a lot of time on this because really we just want to work
[00:17:01] the terminal even if it's just black and white now i i do like to have my my terminal colored uh
[00:17:06] even if it is just a talker container uh so we're gonna spend time with that uh you can just go in
[00:17:11] here and change the the themes um if you want to do that if you're on um well we'll get into the
[00:17:17] different themes i uh what's your fonts and everything uh i uh on linux i prefer ubuntu
[00:17:24] mono nerd font uh which you can go install if you want to the installing fonts is outside of
[00:17:29] of the scope of this. We're not going to talk about that. But it's not hard. Most of the time
[00:17:34] when you go out to find a font, you just download it and you double click the file and it says,
[00:17:38] do you want to install this font? And you say, yes. That happens on Mac, Windows, and Linux
[00:17:44] exactly the same way. So as you're out there browsing for fonts, make sure you get a safe one.
[00:17:49] Some of you asked how to get the emojis and stuff in your font. I would strongly suggest
[00:17:55] nerd fonts. Uh, I did a video about called what's your font. Uh, if you want to go watch that video,
[00:18:02] but otherwise, um, if you just go search for nerd font, let me see here.
[00:18:09] Yeah. If you just, uh, Oh, Oh, Oh, Oh, Oh, what have I done? I broke my, did I break my terminal?
[00:18:22] I did. I feel so
[00:18:24] dumb. I'm going to have
[00:18:26] to kill it right now.
[00:18:27] Yeah, I did. I broke my terminal.
[00:18:32] You know why?
[00:18:34] There, that was better.
[00:18:35] Alright, so CD boost.
[00:18:38] Yeah.
[00:18:41] I'm sorry. You know what?
[00:18:44] It's because I was messing with my script path
[00:18:46] until I broke stuff, but it's good to break stuff
[00:18:48] because then you can fix it again. Don't worry.
[00:18:49] Never fear.
[00:18:52] uh so i actually don't need to do much here i can just do tmux live duplicate session twitch
[00:19:00] do we already have one going on okay tmux dash t we're gonna don't worry about this guys
[00:19:06] do do do do do do do do do do do tmux stash is it just t yeah no what have i done
[00:19:22] i'm sorry i'm running i i changed my tmux configure i did a lot of stuff today
[00:19:29] so now i have a problem with this so we're just going to go ahead and tail
[00:19:34] i'm just gonna run wechat down here again i what i did is i moved i moved wechat over to uh
[00:19:41] off the server now it's actually local uh that you don't know what that means but
[00:19:46] we'll eventually talk about that um all right so so so so so
[00:19:51] i don't know why it's doing that it should not be doing that i must have an error in my tmux
[00:20:00] i don't know why that is i don't i'm worried
[00:20:07] i'm i'm actually legitimately worried no what have i done all right so let me try this again
[00:20:18] do do do do do do do do do do uh okay give me a second here we i i should have checked all this
[00:20:29] stuff before i was trying to i was trying to do it too fast and i lost my way can you still see
[00:20:37] what i say hello there irc is not a buffer this is a buffer come on come on come on come on there
[00:20:48] we go this is not a channel this is not a channel and i am now eventified as the right person all
[00:20:58] hey there is that working wait did that not work oh that's rvx uh hey there
[00:21:09] rc this buffer is not a channel i think i broke my twitch irc
[00:21:18] one minute fifty to fix it no no i'm not gonna fix it i'm done
[00:21:25] nope i'm just gonna move on we're gonna move on yeah i'm not gonna waste you guys this time
[00:21:34] but i mean it's stuff i can play with if you guys want to know later
[00:21:38] it's it's for some reason my twitch isn't isn't logging in so and it's not working on my my system
[00:21:44] server i mean i know one way i could do it wait
[00:21:47] did it work oh my gosh it finally worked it took forever
[00:21:54] all right so good well that makes me feel a little bit better there's something going on
[00:22:00] i don't know what i'll figure it out that's what it's all about um i i think i have a problem with
[00:22:09] my my other tmux here and so that's that's kind of the issue here i think i've changed tmux
[00:22:15] somehow to not be happy and i have a feeling it's because it doesn't have a tmux a tmux thing so
[00:22:21] uh yeah i was just gonna say uh unset tmux uh tmux see i don't i don't understand what's
[00:22:32] going on with that something's going on my my tmux is not happy i don't know why so we'll just
[00:22:41] we'll just keep it there uh i don't i don't i don't know what to do i don't know what to it's
[00:22:48] it's i'm quite certain it's because i have i did not change my my team up configuration stuff
[00:22:56] so yeah anyway um
[00:23:01] the crazy thing is is that the is that the b1 is working so we'll just keep down okay fine
[00:23:08] all right that was an unnecessary break so we're going to start a new um uh whatever you want to
[00:23:17] Oh, you want to swap? You guys want to see something cool? Let's see. Swap pane. Swap pane from one to two. There. Fish. There. All right. So next thing's first. Next thing's next. Whatever you want to call about that. You know what else you can do with T-Mucks? You can actually type directly to it. Yeah.
[00:23:47] i know there's a show called fish it's kind of a joke time for us to do a video so um
[00:23:56] and i've already actually sort of done this video but we'll go ahead and do it again
[00:24:01] no not anything yet we're about to do it right now so uh just me messing around so the new topic
[00:24:07] will be let's do a topic called getting windows get windows terminal that is the current topic
[00:24:26] and so get a witness terminal this is gonna be really weird because you're just gonna see me
[00:24:34] with a linux terminal here talking about this uh and i'm i'm not you know i'm trying to keep this
[00:24:40] fast so how do you get a windows terminal well there there are many ways to get terminal so the
[00:24:46] first thing you should know and i'm going to see if i can show you this just through um you know
[00:24:54] pictures. Windows Terminal. And we'll go see what we can find here.
[00:25:02] I'm going to open up this one. And a new browser. So this is the Windows Terminal you want.
[00:25:12] It's really sexy. You want to see the video? It's got a pretty cool video that goes with it.
[00:25:19] I mean, I have nothing to do with Microsoft, of course, but the video is kind of fun. It takes
[00:25:23] like a few seconds the new windows terminal i have yeah i have to tell you this is a big deal
[00:25:27] because uh because it has where is the promo here it is you guys ready i like the music i like the
[00:25:38] music it's like they try to be like all cool like apple you guys ready oh does this make you want
[00:25:46] use windows it might be like oh my god it's like so loud it blew my ears out
[00:25:53] powershell now don't you just want to go do powershell look at all those back slashes
[00:26:16] watch what i do i just got muted for that you watch this video is going to get muted and like
[00:26:26] banned by microsoft and blah blah blah it's an advertisement for god's sake you think they would
[00:26:30] like that i played it for them but youtube who knows what they're going to do actually there's
[00:26:35] a number of things in this that i want to show you that they argue for you to get the new windows
[00:26:40] this is 2019 i actually saw this when they when they did the um the uh what was it uh is it edge
[00:26:47] they call it they have their conference over microsoft uh and that was the first time i saw
[00:26:51] wso2 i watched hours and hours of videos from the internals teams uh i watched the people talking
[00:26:57] about it um who worked on this terminal they talked about all the challenges they had um
[00:27:02] getting off of the old terminal you can understand it with the the command terminal from windows has
[00:27:07] been the same for decades um yeah and well you know it's funny somebody mentioned they like the
[00:27:14] right like right click uh we've been middle clicking from unix forever so i do think it's
[00:27:22] kind of cute that people are like realizing that the way the mouse was originally intended to be
[00:27:28] used you know engelbart that's how he wanted the three button mouse is the original mouse style
[00:27:32] not what Microsoft made and and it it had a right you know it had a middle click to do paste
[00:27:38] you would select and then you would push a button for middle click and it would paste
[00:27:41] and so it's it's funny because a lot of Microsoft people with the new Windows terminal like oh my
[00:27:45] god you can right click and it just pastes you don't have to even use your keyboard like yeah
[00:27:49] that's how it was invented in 1969 and then it took Microsoft to screw it up and cause everybody
[00:27:56] to have to do ctrl c ctrl v for the rest of their lives even though that was you know that's an
[00:28:01] interrupt and all those other reasons uh every terminal has paste yeah
[00:28:05] so this is a terminal you want um i i did make a video complaining about it there is a couple
[00:28:15] of things i don't like about it uh i don't i actually i think you can get it for linux
[00:28:19] i do i think you can get it for windows windows terminal for linux yeah i i thought that was
[00:28:23] really weird it's like how do i sell yeah yeah add terminal and new windows no that's different
[00:28:30] So, this is different. We're going to do this next. Here's why it's awesome. Lots of good videos
[00:28:34] out here. Watch other people. You don't have to watch me for this. So, get it. Go get it. Go get
[00:28:39] it from the store. If you're working in an enterprise that doesn't have access to the store,
[00:28:42] you might have to do some extra things to get it and stuff. So, the Windows Terminal. Windows
[00:28:51] Terminal just did it. And you don't, okay, when you watch a lot of videos about the Windows
[00:28:56] you're going to see things. They're going to tell you, uh, can I get it for here? I don't think I
[00:29:02] can. No, I don't think I want it. Um, uh, you're going to, they're going to, they're going to tell
[00:29:10] you stuff about WSL and Unix and all this stuff. Don't bother with that stuff yet. That's tomorrow.
[00:29:17] Okay. So tomorrow we're going to do that. If you, if you want to take your hand at it, you can do
[00:29:21] it. I'll spoiler alert. Tomorrow, we're going to be installing Docker. And that means on Windows
[00:29:29] that you want to install WSL 2 and then Docker Desktop. And if you have WSL or WSL 2. So,
[00:29:38] see, somebody asked about that. See, you, okay. So, strictly speaking, Windows Terminal is not
[00:29:46] the same as WSL. Not the same. WSL is the Windows subsystem for Linux, and so you just need, you can
[00:29:54] actually install the Windows Terminal and use the command prompt in PowerShell before you ever
[00:29:58] install WSL2. Most people, however, will probably read about it, will read about people setting up
[00:30:03] WSL2 and then installing Windows Terminal, which will show that it has it in there. It'll have a
[00:30:09] little tab, and you can go run Linux from there. And there's a number of problems with WSL2 for
[00:30:15] Linux, some of which I've documented very vocally. I did a big rant about why WSL2 is
[00:30:20] busted, particularly if you're using AnyConnect from Cisco, which a lot of people are from their
[00:30:28] VPN. You can't even connect. There's a big firewall issue. This is the goal for Windows
[00:30:35] people. Windows people have the most work to do for the next two days. You have the most work to
[00:30:42] do. Linux has already got a terminal. Mac's already got a terminal. The Windows people are
[00:30:45] going to have to go through a number of steps. So I'm just going to talk about those steps right now.
[00:30:49] This video is supposed to be about Windows Terminal, but if you want to go ahead and do that
[00:30:54] first, we'll make another video about WSL2. Okay, so I'm going to stop this video right now,
[00:31:03] And you guys just know that that's the end of that one.
[00:31:07] All right.
[00:31:09] So next video, though.
[00:31:12] So let's do this.
[00:31:18] Let's do.
[00:31:18] Okay.
[00:31:25] So, yeah, first of all, if you.
[00:31:27] All right.
[00:31:27] Let me start by saying nobody has to install these things if you don't want to.
[00:31:33] If you-- all right, so let's do a video about that.
[00:31:37] Let's do a video about that.
[00:31:38] So let's do a video about that really quickly.
[00:31:45] OK, so let me do another video.
[00:31:59] Add a stream marker.
[00:32:01] All right.
[00:32:01] So we're going to talk about this really quickly as well.
[00:32:04] So we've talked about installing some of the other terminals, particularly Windows Terminal, which is for Microsoft, which means that they track you and they do different things.
[00:32:12] You can try to find ways to just disable that.
[00:32:14] And it's really up to you how much of that you're okay with.
[00:32:21] But what I'm going to suggest against is something that I used to actually really like, and I don't like it anymore.
[00:32:26] It's a terminal from the Rust people called Alacrity.
[00:32:31] And, um, and there's some other stuff in, I don't know where Kitty's from.
[00:32:36] It's another, there are a lot of alternative terminals out there that run everywhere.
[00:32:40] And the biggest argument for learning, using Alacrity and Kitty is almost always a consistent
[00:32:45] configuration, uh, and a consistent experience across all operating systems.
[00:32:50] So a lot of people like that and they, they push it a lot.
[00:32:53] Other streamers have had people pushing it on their streams as well.
[00:32:57] The guy, Undead Leech, who's one of the maintainers for the Alacrity project, was a regular here for a long time.
[00:33:02] These actually made transparency in our Esky Aquarium.
[00:33:04] But these, I got to tell you straight up that I have run into significant bugs with Alacrity.
[00:33:12] At first, they were just annoyances.
[00:33:13] But the biggest bug that I recently encountered with Alacrity, which they might fix eventually, was on Windows.
[00:33:20] If I was in full screen with Alacrity and I got a notification of any kind,
[00:33:25] It would not only would it not display it properly, it would reposition my buffers and auto-scroll my screen.
[00:33:33] And so every time a notification came up, I had no idea where I was.
[00:33:37] I had to refresh my screen, heal it with Control-L, and I had to go find my spot where I was.
[00:33:43] That is not okay.
[00:33:44] That is a completely unworkable solution.
[00:33:47] And it also doesn't do all of the ANSI terminal escapes and some of the colors and stuff that I like to use.
[00:33:53] it doesn't have its support for Blink. It's just missing a lot of stuff still because it's still
[00:33:59] a beta project. It's not really finished. It's wicked fast. It's GPU accelerated and all of that,
[00:34:04] but these days you really don't notice a difference if you're using a terminal.
[00:34:07] So I suggest to, particularly to the people who are just beginning, to use what's easiest for you
[00:34:13] to install and get going with, and especially for the learning process. I mean, if you are so afraid
[00:34:19] of Microsoft sniffing you, you probably shouldn't even put Microsoft on your computer at all.
[00:34:24] You can't say, "Well, I don't want telemetry in my Windows terminal, but I'm also okay with
[00:34:35] Windows, period." If you're going to drop the telemetry, drop Windows, or learn to use a
[00:34:46] a container and just use it within the container. And when you set up Docker container and stuff
[00:34:50] like that, the terminal's not going to know anything about what's going on in there unless
[00:34:54] there's something in there that I'm not aware of. But when it comes to Alacrity and Kitty,
[00:34:59] I would just say no to that. And that's a really short video that I just tell you
[00:35:04] why I don't like Alacrity and Kitty these days. I do have a configuration for it. I really like
[00:35:09] the YAML configuration that you can set group box or whatever you want. And there's a lot of
[00:35:15] You can change transparency just by changing the file.
[00:35:17] I really, really hate Microsoft Windows' really hidden path to its JSON configuration file.
[00:35:25] It is really, really hard to pull that thing out and put it in and save it someplace so you can do it again.
[00:35:32] You have to use the graphic interface to change the configuration of your terminal.
[00:35:38] You can't just go to the file.
[00:35:40] The file is so buried that you have to use the graphic interface to kind of point you to the file so then you can go get the file from the non-graphic interface.
[00:35:50] It's just crazy.
[00:35:52] But, you know, eventually you can get rid of Windows.
[00:35:55] You don't need to use it at all.
[00:35:56] So my suggestion to you, if you're just starting out again, especially on Windows, is to just use Windows Terminal as is and then, you know, go in there and make your adjustments and that kind of thing.
[00:36:10] we'll talk about the Groobox theme as its own video today as well.
[00:36:15] So this video is supposed to be about Alacrity and Kitty.
[00:36:19] Just the reason I don't think you should use them
[00:36:22] is because they're not there by default.
[00:36:25] They're harder to install and get.
[00:36:27] I mean, they're not that hard to install,
[00:36:28] but they also have quirks in them
[00:36:31] that are enough to get you to have a bad day.
[00:36:35] And so I had discussed some of that.
[00:36:37] So that video was kind of all over the place, but oh well.
[00:36:40] so uh next video um yeah i hate those i don't like honeymoon at all you guys can use those if
[00:36:51] you want so a lot of people like alacrity and there's yeah yeah i've you'd have to look deep
[00:37:00] for the problems on alacrity on linux uh alacrity on linux isn't got very many problems at all
[00:37:05] so let's take a this okay we're going to be we're between videos here so at 7 44 i'll do another
[00:37:12] video you guys have your questions you want to be informal right now is the time to do it um so again
[00:37:18] uh
[00:37:19] my chroma key is my chroma not working what's my chroma doing right now
[00:37:28] did i knock myself out of whack again today has been a bad day man you know what it is
[00:37:39] this thing keeps rotating i have no idea why but it keeps rotating
[00:37:44] thank you for that i might have to write off some of these videos and just redo them they're short
[00:37:52] videos. They're really short videos. So, yeah, let's actually do that. Let's do that. Let's redo
[00:38:00] the video here. Let's do a video. All right, I'm going to do a video. How's my chroma? Does it look
[00:38:15] better? Yeah, you know what I think it is? I think it's the wiggling. It just sort of slowly
[00:38:21] rotates off all right um do do do do i do that video again because it was like all over the place
[00:38:48] All right. Ready, set. Damn it. This is going to be short videos.
[00:38:57] All right. So this topic seems to be pretty popular. So I'm going to redo this topic
[00:39:09] and I'm going to do a TLDR for you right away. For the sake of the boost, the beginner boost,
[00:39:17] I don't think it's worth time messing with your terminal or messing with the new terminal.
[00:39:23] I think you should do that, just like I think you should play around with lots of different
[00:39:27] Linux OSs and stuff.
[00:39:28] But for the boost, I just want to get you boosted, and then you can go play around with
[00:39:33] all that stuff when you have time to do that, and you've learned all the major basic stuff
[00:39:38] first.
[00:39:38] So, by the way, to the studio audiences here, we've got quite a few people in here, there
[00:39:45] are a number of other terminals.
[00:39:46] The reason that I don't recommend use Alacrity is because it has enough quirks.
[00:39:50] First of all, it has to be installed, which is not that bad.
[00:39:52] But anytime you use anything besides what's on there already, you have to do installation
[00:39:58] and futzing, and it takes away time from your boost time.
[00:40:01] And I want to be, you know, it's going to take us a long time.
[00:40:04] We've got a lot of stuff to do.
[00:40:05] So I don't want to bog you down with a bunch of these little details, which includes installing
[00:40:11] another terminal and talking about why that terminal is a thing.
[00:40:13] By the way, this goes the same for window managers, and we're not even going to talk
[00:40:18] about window managers at all, because it's not a part of the boost at all.
[00:40:22] We're going to be just on the terminal.
[00:40:23] All of those things are really interesting things.
[00:40:25] They're just not relevant to the beginner boost.
[00:40:28] You can have talking about this.
[00:40:29] So if you guys want to share terminals with each other and which ones you like to use
[00:40:33] better than the other, go for it.
[00:40:35] But bottom line, I don't use Alacrity anymore because it has a major bug or two in Windows
[00:40:41] that causes it to really screw up with notifications.
[00:40:43] I've never experienced a problem on Alacrity on Linux, except for having it not use all of the ASCII terminal escapes.
[00:40:51] There are a few of them that are missing.
[00:40:52] I actually wrote a library, and I noticed that the Alacrity stuff wasn't there yet.
[00:40:56] And I confirmed with UndeadLeach, one of the committers there, that that was not in there yet.
[00:41:00] So these are still beginner projects.
[00:41:03] They're nice.
[00:41:03] They're really fast for GPU accelerated things.
[00:41:06] But GNOME Terminal works fine for me on Linux.
[00:41:10] And the other, you know, the built-in, the Windows terminal works fine for me on Windows.
[00:41:14] And on Mac, of course, just the Mac terminal is actually one of the best terminals I've ever
[00:41:20] encountered, period, hands down, that's just built in. And there's significant difference
[00:41:26] of opinion about this. Konimu, and there's all these other terminals, iTerm2, and you're going
[00:41:32] to read a lot about people's favorite terminal. The biggest decision you need to make when you're
[00:41:36] deciding what terminal to use is how easy is it going to be to configure and get working no matter
[00:41:43] what. And that's why just use what comes with a computer. That's my take. If you want to do more
[00:41:49] customization, that's fine. I just don't like losing time on that. Okay. So wait, why didn't
[00:41:57] that pop up oh that was a yeah yeah yeah a lot of people use different things there's a lot of
[00:42:06] different stuff that gets used and you can use whatever you want so that this again you're the
[00:42:12] boss of you you use what you want but i'm telling you if you just use gnome terminal and use the
[00:42:19] terminal mac terminal that comes with mac and use the the new windows terminal that comes with
[00:42:23] Windows, the default terminal on Windows is unacceptable.
[00:42:26] It doesn't do anything.
[00:42:27] Then if you use those things, you should be fine.
[00:42:31] OK, so another question coming up about that.
[00:42:34] Let's do another video on that.
[00:42:35] I want to see if I can make sure I got all this in here.
[00:42:42] OK, so VS Code, if you would have a kitty or alacrity,
[00:42:49] or are we talking about that?
[00:42:53] VS Code. Okay. Let's talk about all these other things.
[00:42:55] The boost. Okay. So I was afraid of this. When we talk about... I wonder if we can make this
[00:43:05] into a video. I'm going to make a video about this.
[00:43:23] The terminal is different than the command line.
[00:43:39] I guess I need to make a video about that, because I'm trying to make it easy for people.
[00:43:48] beginners are not going to, I'm not going to get this. So, um, is that under 50 characters?
[00:44:00] All right, we're gonna do another video. Um, so I, this is a tough time. This day is gonna,
[00:44:11] is harder than I thought it would be. But I, so one of the things I need to clarify
[00:44:15] is that the terminal is different than the command line shell.
[00:44:19] All right, and what do I mean by that?
[00:44:22] The terminal is an application that has these little, you know, cells, they're called.
[00:44:32] You know, like this is actually not a big old thing.
[00:44:36] This is actually made out of a bunch of cells.
[00:44:38] You see this right here?
[00:44:39] That's what a terminal is.
[00:44:41] a terminal is an application that uses cells that are twice as high as they are wide to put text on
[00:44:52] the screen. This has been the way terminals have been this way since the dawn of time. And there
[00:44:59] are many, many, strictly speaking, when we say this is a terminal, strictly speaking, it's a
[00:45:04] terminal emulator. Because in the old days, the terminals were real. I mean, you know,
[00:45:11] they were actual green screen terminals. And so, I mean, let's go see if we can find one. It's kind
[00:45:16] of fun. So, I mean, if you want to get really pedantic, so here's like one of the original
[00:45:27] uh terminals here you know you can see it's pretty you know it's an actual terminal and as
[00:45:36] we said terminals had you know where do they come from what are they about well terminals came from
[00:45:42] uh uh came from um teletype machines actually let me give you the history of that really fast
[00:45:48] uh teletype machines so without a full-blown history in computers uh you know which would
[00:45:59] take way too long for us to go into uh we can at least talk about uh the teletype so
[00:46:05] communication started out with you know just little strips you see people like you know those
[00:46:10] little things for like stock exchanges like that and then there was morris code you remember that
[00:46:14] And then you get all the way to something that was a little bit faster than that.
[00:46:22] And people wanted to be able to push the letter D or something and have it send a number of ones and zeros just like as if it were Morse code that would represent the letter D.
[00:46:32] And that was the beginning of digital, by the way.
[00:46:35] That was the beginning of how information, including a letter, could be communicated as a number, as a base two number, a binary number, a digital number.
[00:46:47] And we'll talk about ASCII later, but you need to understand that that's where terminals come from.
[00:46:54] So when we say install a terminal, what we're actually saying is install a terminal emulator.
[00:47:00] and every single terminal emulator that's on Linux or on any computer is still strictly tied
[00:47:09] to the old school teletype. And we're going to have some fun with that when it comes to like
[00:47:13] line returns and carriage returns. Those are things that get communicated to the terminal
[00:47:18] that are not visible but cause it to change. And so I just really want to punch the difference
[00:47:26] between a shell and a terminal. Okay, so the shell uses a terminal. Does that make sense? The shell
[00:47:36] is a program. It's an interactive program that runs one line at a time inside of a terminal.
[00:47:45] And a terminal is what displays all of those letters and numbers and everything. And so it's
[00:47:54] really important too that we understand the difference here because of the difference between
[00:47:56] a terminal user interface and a command line interface. Anybody know the difference? So,
[00:48:06] the terminal user interface just means that you're looking at a bunch of, you know, I'm looking at
[00:48:16] 95 columns by 25 rows of each one of those cells is filled with bits that cause it to display that
[00:48:28] way based on the code that goes for the thing that's being displayed in that spot. And the
[00:48:34] whole ASCII code sequences and the ANSI terminals and everything, that's all been well-defined. We
[00:48:39] won't get down into those weeds. It's really fun, actually. If you want to learn how to do color like
[00:48:43] I'm doing right here, you have to know how to send a special escape, it's called, to the terminal to
[00:48:49] send that to say, hey, the next thing coming is a different color. And we're going to get into that
[00:48:53] when we start coding. And when we start coding in shell and Python and C and stuff, we'll do a little
[00:48:58] bit of that terminal stuff. So that's the terminal. Now, I can do all kinds of things on the terminal.
[00:49:03] So I can run T matrix. Let me ask you a question. So is this T matrix application, is this a terminal
[00:49:09] user interface application, or is this a command line interface, a shell? So this is an application,
[00:49:20] the T-Matrix, which, and my fish, you know, you guys know about the fish, right? The fish is using
[00:49:26] the terminal UI to draw as if each one of those was a big fat pixel, you know, however it wants
[00:49:35] to to the screen. And you can make art that way, you can do whatever. It doesn't have to be.
[00:49:39] Now, but that's, is that a command line or is that, you know, is that a shell?
[00:49:42] There's no shell there.
[00:49:43] That's an application.
[00:49:43] So that's a terminal user interface application, a terminal application.
[00:49:47] But if I say, is it a command line application, right?
[00:49:50] So let's try one.
[00:49:52] So if I CD, if I make a temp directory, oh, I don't know, temp, make temp-d.
[00:50:04] So there's this, we're in a sample directory here.
[00:50:07] And if I am going to use, I can use this tool called GitHub, it's GitHub CLI, and I'm going
[00:50:12] to create a repo in here, repo create, okay, wait, so let's do this, git init, and then
[00:50:19] we'll do GH repo create.
[00:50:21] Now, this looks like it's a command line UI, but you'll notice how when I accept things,
[00:50:29] it lets me change things up.
[00:50:32] Now, watch, I can push my up and down arrow, and I can change what line it's on.
[00:50:37] Now, strictly speaking, this is not a command line application.
[00:50:43] It started up from the command line shell command, but it is a terminal application because it's letting me modify in an interactive terminal way.
[00:50:54] I'm able to access things from different areas.
[00:50:57] You may have used terminal applications before.
[00:51:00] If you ever look at the old school like point of sale things for the stores, the green screens, those are terminal interfaces.
[00:51:07] you hit tab and it moves all around through the screen and stuff. So those are terminal user
[00:51:13] interfaces, whereas a command line interface would be something more along the lines of git.
[00:51:19] So git has no fancy thing. If I wanted to do a command, I want to publish it or clone it or
[00:51:27] something, I have to do a git command like this and I can hit tab and it will show me all my
[00:51:31] different commands. That's a command line interface. So we're going to be spending most
[00:51:34] of our time on the command line interface. But again, the reason that I really wanted to get
[00:51:38] into this is because as we talk more and more about the differences between the command line
[00:51:47] and the terminal, it's important to distinguish that they're different applications. So let's
[00:51:51] end on that. So the terminal is an application that emulates what used to be done on a teletype
[00:52:01] machine let's see if we can go find another better one that's what a terminal is actually
[00:52:05] strictly speaking it's a terminal emulator app nobody calls them that anymore we just call them
[00:52:09] terminal apps you know or you know the terminal application whatever you want to call so here's
[00:52:14] another one see that look see that look at that man you can zoom in on that you can see it so so
[00:52:19] but we don't do that anymore right so instead of printing to paper and then printing out and taking
[00:52:22] the paper with us we're actually printing to the screen so we need to put in an application instead
[00:52:27] of having a teletype machine. And that application for Windows is the best one, is the new Windows
[00:52:34] Terminal, which you can install. For Mac, it's a terminal that comes with it, terminal emulator
[00:52:39] that comes with it. And of course, for Linux, it comes on there also by itself. So that's the
[00:52:45] terminal application. So the follow-on question to this is always, I've got Windows Terminal,
[00:52:51] do I need WSL? And so that brings us to the next question, which is still related to this video,
[00:52:57] and I want to talk about that. So the terminal application has nothing to do with what's running
[00:53:07] underneath. The only thing that it cares about is that the programs that are running know how to
[00:53:15] talk to a terminal interface. That's it. And so when I say that, so you could run that at Phish
[00:53:22] program. It can run the Phish program on Windows. You could run it on Mac. You could run it on
[00:53:26] anything, as long as the terminal application that you run it from is there. Why does that matter?
[00:53:33] Because the next question that I get, particularly from Windows people, is, well, does this mean I
[00:53:39] have to install Linux? Do I have to install Ubuntu? The two are often thought of in the same
[00:53:47] thought, because you kind of want to use Ubuntu Linux from the terminal, obviously. But it's a
[00:53:55] two-stage process. You need to get the terminal installed, and then you need to install Linux
[00:53:59] or WSL or whatever application you want to run or Git Bash. Git Bash is a Linux. Git Bash is
[00:54:07] kind of interesting, and actually we'll do a video on that just now. So that's the main point.
[00:54:14] The terminal is different from the command line shell, and it's different than the operating
[00:54:17] system. It has nothing to do with those things. At the end of the day, it's just an application.
[00:54:22] So just install that application without thinking about what's going to be running in that application for now, okay?
[00:54:28] And then we'll talk about that a little bit later.
[00:54:30] All right, so the next one video I want to do is ship good bash for Windows.
[00:54:42] Let me see if I can do this.
[00:54:45] So let's do this one.
[00:54:52] Okay. So, uh, ready go. Uh, OG mechanical keyword. Yeah. So this is a video about get bash on
[00:55:06] windows. Uh, what is get bash? So get bash is a application that was created so that people could
[00:55:17] use bash on anything and bash is a command line shell and you can't have a command line shell
[00:55:27] without a terminal which meant that the bash team had to build in to get bash a terminal application
[00:55:36] to go with it and by default they put in a terminal application called minty in my in my tty i think
[00:55:44] But Git Bash will work with any terminal application that's installed on your computer.
[00:55:49] So the answer as to whether you should put Git Bash on your Windows computer or not,
[00:55:53] I put it on there no matter what, personally, because it works without WSL2 no matter what.
[00:56:02] And it's really important you understand that Git Bash is a Windows application.
[00:56:09] I know that sounds weird, but Git Bash is a Windows application that behaves like Linux, like Bash.
[00:56:17] It's Bash running inside of Windows, but it's running as an application.
[00:56:24] It's not running any level deeper than that.
[00:56:26] It's not integrated with it like we see with the Windows subsystem for Linux on Windows.
[00:56:32] And should you run Git Bash on a Mac?
[00:56:35] I don't think you should run Git Bash on a Mac at all.
[00:56:37] In fact, it's not really well-supported, but Macs don't need it.
[00:56:41] Macs come with their own terminal and software.
[00:56:44] Macs, underneath the hood, a Mac is a Unix system.
[00:56:47] It's a BSD Unix system that's been changed over the years in many ways, but it is Unix 100%.
[00:56:55] So you don't need to mess with that at all.
[00:56:58] And these days, Windows is also becoming a Linux system underneath.
[00:57:03] And that's what the Windows subsystem for Linux is.
[00:57:07] which still has to be installed as of today.
[00:57:09] But the way they're going, it's very probable that the Windows subsystem for Linux will come by default enabled on Windows by 2022, I would have bet.
[00:57:20] Because the whole world is going Unix, Linux, for all the reasons we've talked about in, I think, day two.
[00:57:27] So should you get GitBash?
[00:57:29] You might as well, but you do not need GitBash for the beginner boost.
[00:57:32] GitBash is just a reliable way to get Bash.
[00:57:36] So if you wanted to do some of the fancier things that you learned how to do from Bash, like, I don't know, find files on your system, and you want to find files on your Windows system using the find command as opposed to whatever Windows comes with that does it, that would be one reason you might want to have that on there.
[00:57:56] However, most people these days are going to put in WSL2 because it's faster, it has quirks for sure, but it is so low level, it's definitely the direction Windows is going in, and it also really, really speeds up Docker Desktop when you put it in.
[00:58:18] So the answer is yes, eventually, but I would say bypass it for the sake of the beginner boost.
[00:58:26] You don't need that.
[00:58:27] So that's a long-winded answer to that one.
[00:58:30] What are you guys asking down there?
[00:58:34] You've got questions.
[00:58:36] Let me take a five-minute break here.
[00:58:48] Where's PUMO? Yeah.
[00:58:51] How does this relate to the graphics pipeline?
[00:58:59] The graphics pipeline is completely different.
[00:59:02] It's completely different.
[00:59:04] Yeah.
[00:59:05] So the, I mean, if you really want to get into the weeds on this, we won't.
[00:59:14] But so in this particular case, we're using something called the X-Window system.
[00:59:18] And so the computer cuts out a pane, a window, an X window, and gives the application control over what it does with each pixel inside of that.
[00:59:32] And the terminal application is responsible for drawing those pixels properly inside of a cell.
[00:59:39] And so the main library for doing that is still endcurses, it's called.
[00:59:44] And it is a really, really low level.
[00:59:48] subsystem that, you know, turns ASCII characters into, you know, something that's displayed as
[00:59:55] pixels on your computer. So that's what's actually going on. How's it going, silly boy?
[01:00:00] Yeah, people are using WSL2 in Windows all the time. Yep. It does have some quirks. So,
[01:00:08] so a terminal executes the shells command. A terminal, a terminal provides the interface to
[01:00:16] the user to type in commands. That's right. Much exactly like the teletype, the old teletype we
[01:00:23] were looking at. So the terminal replaces the teletype. Exactly. That's all it is. It's just
[01:00:29] a replacement for the teletype, literally. In fact, when you go, you're going to see this,
[01:00:33] but inside a slash dev, you're going to see a whole bunch of TTYs. See all these dev TTYs?
[01:00:39] The reason they're called TTY is teletype. So there is still is a reference to the teletype
[01:00:45] machine in unix today every time you get a tty tty is a device it's a it's a it's as if it's a
[01:00:52] stream it's a stream of data to that teletype and so all the data is being streamed around
[01:00:57] uh in in unix system um a digital hipster yeah how's it going uh all right so so what else we
[01:01:12] got here. Let's see if we can get back on track on some other stuff.
[01:01:38] Okay, so I'm just dumping in here.
[01:01:41] All right, so we've got an hour left to talk about this.
[01:01:47] Is there any Unix, any, I mean, we should probably talk about Groobox.
[01:02:08] And I have-- I'm going to do a video about GrooveBox right now.
[01:02:14] All right.
[01:02:28] OK, I'm going to do a video about GrooveBox
[01:02:30] because we're talking about terminals right now
[01:02:32] and the Beginner Boost.
[01:02:33] GrooveBox is the terminal that I'm using right now.
[01:02:37] And terminals have themes, and you can change the colors of them, stuff like that,
[01:02:42] no matter where you want to do this.
[01:02:43] And the colors for Groovebox I've set here, I actually had, there's probably an easier way,
[01:02:49] but in Gnome Terminal, I had to set the current terminals by going and getting the values.
[01:02:54] So let me show you where to get those values.
[01:02:56] You can set them all here.
[01:02:59] And so if you just do a basic search for Groovebox on the internets, you'll find the GitHub site with it.
[01:03:07] And you can pull that up and look at that.
[01:03:11] And this will give you the Groovebox colors that get random different.
[01:03:17] There's a dark mode and there's a light mode.
[01:03:18] It's important to tell you that Groovebox was inspired by my previously favorite theme, Solarized.
[01:03:27] I used this theme for years and years and years, and rumor has it this was invented by a firefighter, actually.
[01:03:35] So Solarize was the first of the dual yin-yang kind of things that capitalized on contrast and colors that could work in both ways.
[01:03:47] And to do that, they had to take some real serious liberties with how colors work in the terminal.
[01:03:55] But it turned out to be popular.
[01:03:57] It created something of a war with pre-builder diehard troop people.
[01:04:02] See all these colors here, all of these grays here?
[01:04:04] These grays technically are supposed to be bright versions of these other colors.
[01:04:10] And so it provided a much more subtle terminal difference.
[01:04:20] but if you but if you but Solarize uh a lot of other Solarize did have problems uh it's particularly
[01:04:27] it's black had problems it would it would turn out to not be visible in some places and so it's had
[01:04:33] people have tried to do better with it and improve upon it and probably the most popular um replacement
[01:04:39] for it is now um is Groovebox and Groovebox as you can see here's the color palette yeah it has
[01:04:47] it actually defines uh a lot of different parts of the palette it does have the multiple versions
[01:04:54] of gray and it kind of uses orange it's it's weird but it this is the place where it's really
[01:05:01] distinctly different because it does still use the old school traditional you know colors uh as
[01:05:07] opposed to giving them all up but if if you want to give them up these are the these are the ones
[01:05:12] you could use it for if you wanted to so and here's the light mode version um and the only way
[01:05:19] so how do you get it well if you what you do is you go into your your whatever your thing is if
[01:05:24] you can't find a therm a theme that already has it you can go in there and you can set the um
[01:05:30] you can set the the number for the color to these colors here and this actually tells you so zero
[01:05:38] one two three four five so depending on your terminal so my terminal i have here i got my
[01:05:43] preferences i've been my colors here here's zero one two three four five seven eight so this is the
[01:05:48] 16 original colors uh and i um uh don't remember don't forget by the way if you do this don't
[01:05:55] forget to uh set these colors up here uh the one for the default color for this is your white for
[01:06:01] most of your text and this is your your um uh real black background that's the background of your
[01:06:06] terminal uh and you'll notice that this color for me is is 282828 it's slightly different than this
[01:06:13] color here because i didn't want stuff disappearing uh and so that way there's always a contrast
[01:06:19] and so i picked that this i can't remember which one this is but this this is a that's one of these
[01:06:25] colors picked from over here and and i just i just set that up myself um it doesn't take
[01:06:32] much time to just put the colors that values in there. And that's how you do that. It's not too
[01:06:37] hard. And that's the GroupBox theme. Certainly, Modern Terminal have presets for popular schemes.
[01:06:43] They do. Solarize is built in by default into all terminals these days. GroupBox is not. GroupBox
[01:06:50] is not built in by default on anything, including MS Windows. So I had to go in and set my own.
[01:07:00] Why is it so popular? The reason it's so popular is because of the muted. For you to really truly
[01:07:08] appreciate something like this, you have to understand that people who have been staring
[01:07:20] at terminals all their life, what do they appreciate? Seriously, if you've been staring
[01:07:26] eternal for 13 hours a day, you appreciate the subtle contrast between the colors without them
[01:07:33] being overly strong. And so it's a very subjective thing, obviously, but the appeal is that it
[01:07:43] doesn't force your eyes to over strain. And you sort of get natural contrast between things without
[01:07:51] them being you know too too stark and and and some people really like the old school traditional
[01:07:57] really really black screen and stuff like that but i have come to one of the things i really like
[01:08:03] about groupbox is i think it really nailed uh the amount of dark so because like if this were black
[01:08:10] i mean you know i can actually change this to be black right now uh and you know some people might
[01:08:15] like it better uh but i i think it's just too strong so this is 282828 but if i go here which
[01:08:20] i actually have to do if i want to do um if i want to do just um so now you know everything kind
[01:08:25] of fades into the background and there's a very strong but but to me it just kind of i don't know
[01:08:31] i i'm i'm really affected by colors so like working in a really really black uh screen all
[01:08:39] the time starts to wear on my soul over time there's just something about the more subtle
[01:08:46] you know colors there's other term there's other there's other they're even more friendly there's
[01:08:52] ones like chalk is another popular one and uh i mean everybody's got a favorite a favorite right
[01:08:57] um but this this is my favorite because it just it's aesthetic as aesthetically pleasing uh it
[01:09:04] it it doesn't get too cheesy with its sort of you know chart you know pastel kind of like
[01:09:10] appeal. Uh, and it just, it just fits for me. So, so that's, that's honestly, that's the main
[01:09:17] reason. Um, there, there has been, how you going by our binary? Uh, yeah, dark gray is much easier
[01:09:24] on the eyes. Yeah. I think that that's what it is. Um, there is a gist of it. Yep. Thank you for
[01:09:28] that. If you have an old display, full black would minimize the amount of light emitted by
[01:09:32] your display. Yes, probably would too. Um, there, there are a lot of reasons to pick a theme and I
[01:09:38] actually had the really traditional Xterm colors on here for a long time if you go back and see my
[01:09:43] other colors. And even more recently, I used to use transparency quite a bit. In case anybody
[01:09:51] wants to do that, by the way, you trade eyesight problems with the feeling of being outside and
[01:09:57] connected. And it's kind of a trade-off, right? Because your eyes hurt more, but you don't feel
[01:10:03] is boxed in because, I mean, you guys have seen me do this before, right? So in order to do this,
[01:10:09] you have to go 100% black background, and then you can set your terminal. You can change your
[01:10:15] transparency and turn on transparent background, and you can go all the way up, and you can see
[01:10:20] everything in the background, right? And it really just depends on what's in your background. And
[01:10:24] I'll give away another secret here. So, you know, I just go get a fancy YouTube video and play it in
[01:10:30] the background so that's that's when i do transparency sometimes when i want to feel
[01:10:34] like i'm outside uh i'll go get this is a crazy one but no that's not i cannot do that this is
[01:10:41] one of my popular ones so i'll full screen it this is not related to groovebox but this is what
[01:10:45] groovebox looks like when it's put into a transparency uh uh i'm gonna turn this off but
[01:10:51] if i go back to here now you can see i've got that on top right and you can you can do that
[01:10:58] sometimes that's nice it's like looking through a window you know what i mean uh and if you like
[01:11:04] the fireplace or the beach and that's fine but uh you really pay for it and as soon as you stop
[01:11:10] doing it that way uh you'll really notice the difference i'm just going to tell you right now
[01:11:15] because i mean this is let's do neofitch again uh so i mean it depends on how dark you go with it
[01:11:22] right if you and and i i've already seen my old videos i'm always tweaking this right
[01:11:27] yes it's kind of a look at you go to light you can't read anything i mean that that would that
[01:11:32] would no just no so so at what point do you know you go you go like this and i just i just want to
[01:11:38] have it there i will say this about groovebox groovebox has done a really outstanding job
[01:11:42] uh once i went i set the background to true you know 100 black uh meshing with every background
[01:11:48] that I've thrown at it pretty much so I I think it's fine for transparency as well in the background
[01:11:53] um and that's I think that's probably one of the main reasons that I still I still gravitate
[01:11:58] for Groovebox uh it is sometimes it's really fun it just depends on my mood uh the main reason that
[01:12:04] I don't do displays like this in the background for the beginner boost is because I want a consistent
[01:12:09] background I want to be able to cut and paste videos in different spaces and not have them
[01:12:13] look like they're out of place because they're in different uh you know one has a beach and
[01:12:18] another one doesn't. So, uh, that's really the main reason. It's also where I wear a black t-shirt
[01:12:23] every time. So, uh, in case you were wondering, so that's why we have a good old groove box here,
[01:12:29] uh, keeping us happy. And, uh, so, so yeah. Um, yep. Any other questions there?
[01:12:43] Um, so let's do, uh, back to the boost here, um, my favorite thing, root box, what about
[01:12:55] the facility on windows?
[01:12:56] I don't know if, let's do the VS code thing.
[01:13:03] Um, let's do the VS code thing.
[01:13:08] I can actually install it on here and I can show you.
[01:13:12] nice i had to finally give in on my uptime uh yeah beginner boost consistent background was
[01:13:19] really important i could because i'm gonna be moving videos around like crazy yeah and these
[01:13:24] these are pretty standard colors they're you know they're they're hopefully they're easy to read
[01:13:28] you know i'm assuming some teachers might put these videos up on the screen and hopefully the
[01:13:34] kids in the back can read the terminal the the the size of the colors and the fonts and everything
[01:13:38] And so visibility is the maximum reason for me doing it this way.
[01:13:41] Yeah.
[01:13:42] And it's, it's, it's pretty, I mean, I know it could be,
[01:13:45] I could probably go bigger with the font, but you know, uh,
[01:13:49] VS code on windows. So let's, let's talk about that for a second. Um,
[01:13:52] um, I, okay. Let's talk about VS code.
[01:14:07] OK, so let's talk about VS Code.
[01:14:10] All right, so another video.
[01:14:23] So what about VS Code?
[01:14:25] So today, it was day four of the Beginner Boost.
[01:14:28] We are doing everything about the terminal, getting yourself a terminal.
[01:14:34] And inevitably, somebody will say, well, why not just use VS Code?
[01:14:37] The whole world uses VS Code.
[01:14:39] And what does VS Code even look like, right?
[01:14:41] You guys, have you used it?
[01:14:43] So this is VS Code.
[01:14:45] I have VS Codeium and VS Code.
[01:14:47] So we'll use the actual code, VS Code, just so you guys can see what it is.
[01:14:51] This is VS Code.
[01:14:53] And nothing wrong with VS Code.
[01:14:57] I really liked it.
[01:14:58] I used it for a full year.
[01:14:59] I made a video about that before I decided to go back to VI for lots of reasons.
[01:15:04] I'll talk about later. And the important reason to bring up VS Code today is because VS Code comes
[01:15:11] with a terminal built in. It comes with a terminal emulator built in. And more importantly, in
[01:15:17] particular, if you're working with young people, you can change the theme. Okay. So you can go over
[01:15:25] here and you can click color theme. So when you're working with nine to 12 year olds, which I worked
[01:15:29] with for a long time in addition to, you know, older people. You see this? It has Solarize already
[01:15:34] in it. So let's say I want to use Solarize Dark. I can put Solarize Dark, and now I've got Solarized,
[01:15:41] right? I got all my stuff there. In fact, I can full screen this, and how do you full screen the
[01:15:49] window? I don't remember. I don't even think you can maximize the panel. Okay, there you go. Is that
[01:15:55] enough for NeoFetch? Probably not. But let's check. Can I shut this? It's a cool way. All right.
[01:16:01] So let's try NeoVim or NeoFetch. So there's NeoFetch. It works fine. There's all your colors.
[01:16:09] So what about VS Code? Honestly, I don't care if you use VS Code. If you want, you are the boss of
[01:16:16] you. If you want to use VS Code, fine. If you want to use the terminal in VS Code, which actually is
[01:16:21] written in JavaScript. It's pretty amazing. That's totally okay. It's still going to meet,
[01:16:26] you're still going to have to install, you know, something to run in the terminal. And in the case
[01:16:31] of Windows, it's going to be WSL2 for, or Git Bash. Git Bash used to be the default, by the way,
[01:16:35] and then they changed it to WSL2, but you have, both of those have to be installed on Windows.
[01:16:39] If you're on a Mac, you get a terminal right away. So, so you get a nice, pretty colorful
[01:16:44] terminal on a Mac without going in and messing with, with the, you know, the terminal theme
[01:16:48] settings the way you want to. And I mean, if you're on Linux, it's the same thing, right? You
[01:16:53] get a terminal automatically. The reason people use VS Code is not because of its terminal. They
[01:16:59] use VS Code because of this. They use it because of all the ways to organize all the stuff that's
[01:17:05] over here. And sometimes, there's my no-mitcher, sometimes I won't lie, I like it better. Sometimes
[01:17:12] I like VS Code, particularly when I'm working with web development or anything like that. It's
[01:17:16] probably one of the reasons that VS Code is so popular, particularly with web developers,
[01:17:19] is because of that. Now, we are not going to be doing web development during the boost.
[01:17:26] We'll do some minimal web development. I'm going to call it web documents,
[01:17:30] so you can get an understanding of that, enough to write notes and stuff, but not enough
[01:17:33] to become a web developer, enough for you to maybe move into the field if you want to. But
[01:17:38] again, this boost, the purpose of this boost is to show you what you might not know,
[01:17:41] give you a sense of the web stuff if you want to go into it, but to focus on
[01:17:45] you know, the core skills, which are really learning how to use your computer, the stuff on
[01:17:50] your computer, primarily, you know, through the terminal, and then build up from there,
[01:17:55] including, you know, eventually web pages and stuff like that. So this is why VS Code is not
[01:18:02] the first thing that we install. But since we are talking about terminals, this is one of those
[01:18:07] opportunities where you can install it. If you are younger, as I said before, or if you're working
[01:18:12] with young people this is hands down the easiest way to get them to be really engaged because they
[01:18:20] can go immediately you might see a really crazy theme this actually i use this theme for like
[01:18:26] probably five months i did i used red i in fact it gives me kind of it kind of gets me all all
[01:18:33] happy inside looking at this theme i used i used this red theme to do all my development in like
[01:18:40] the beginning of 2019 yeah and i did some story games of javascript and a bunch of bunch of
[01:18:45] interactive you know stuff like that it it looks it doesn't it looks kind of it's over it looks
[01:18:50] overwhelming but it's kind of fun to code in i i was like it just kept kind of i don't know why
[01:18:55] reminds me of diablo yes so if you the other thing too about this is oh my god there are so
[01:19:02] many color themes for vs code there's literally probably thousands if not millions at this point
[01:19:08] of color themes. I'm sure finding a Groovebox theme is just a matter of searching really quickly.
[01:19:14] Let's go see if we can find one. Extensions. And this is why VS Code is so popular,
[01:19:20] because of all its extensions, which is also why it's not something I use, because it gets
[01:19:24] bloated really fast. In fact, the base image is really, really bloated these days. So you can go
[01:19:30] get it. Let's see if we can find Groovebox. I just talked about that in another video.
[01:19:36] group box material thing let's go try this one see what it's like and this is why people like
[01:19:40] vs code it's so easy oh look at that look at that i clicked on two i typed one i typed eight
[01:19:46] characters and now i got Groovebox all right so you know if this if you like this better than
[01:19:54] than the built-in terminal that's fine you can go get this and do it this way if you want to do that
[01:20:02] Okay. I mean, nobody's going to judge you. It's really up to you. And pretty much all the other
[01:20:08] streamers and YouTubers use this, but I don't particularly feel inclined to have to use it.
[01:20:15] I mean, I could. It looks pretty fast even right now. Not even going very slow. I'd be curious to
[01:20:19] see how it does the Docker stuff. I'm going to see how it does that. One of the biggest complaints
[01:20:24] i have about this is um uh let's see hard there we go oh i'll get that okay uh probably this
[01:20:33] probably my main major complaint about about rootbox in general is i'm not rootbox uh vs code
[01:20:39] is it never it never gets out of the way it's always got this crap you can you can try your
[01:20:48] hardest to get it out of there and it's always there and and it's a little overbearing it's it's
[01:20:53] much, much easier to do Git management here with creating branches and stuff. If you want to do
[01:20:59] that, you can definitely do that. We are not going to be doing that. We're going to be learning from
[01:21:04] the terminal. But, you know, I go back and forth. Sometimes I really like having a little bit of
[01:21:10] mouse ability, you know, in this stuff, particularly when you're cutting and pasting stuff. You know,
[01:21:15] DAP doesn't always do it. You know, delete the current, you know, paragraph and yank it. Sometimes
[01:21:20] it's nice to have good old cut and paste and be able to do your development this way.
[01:21:23] And so, yeah, I'll let you guys make the decision. That's really all I have to say about VS Code.
[01:21:29] I'm not pushing it. I'm also not pushing you away from it. I just, it's really up to you. I still
[01:21:35] think you should get Windows Terminal installed if you're a Windows user, mostly because that's
[01:21:41] going to allow you to pop off the, you know, the right, the right, well, same, you can do the same
[01:21:48] thing here as well so there's really no no no need even for that uh to get a terminal by the
[01:21:53] way uh is just uh control back tick a couple a couple things uh since vs code i'll tell you
[01:22:00] about that that people don't know about so did you see that so control back tick which you can
[01:22:04] do with one hand yeah you can do that with one hand it'll give you a terminal go back to the
[01:22:08] terminal off the terminal uh this actually is one of the main reasons that i use this instead of
[01:22:12] something like brackets or some of those other editors out there i've done videos about that
[01:22:15] before. But one of the things I really like about this, this is actually, do I have code in here?
[01:22:22] Okay. So this is a tip that not many people know about VS Code. So one of the most powerful things
[01:22:31] about the command line is being able to run around and navigate from the command line very quickly
[01:22:34] instead of having to use your stupid mousing around, right? So let's say you want to go and
[01:22:38] attempt, or let's say you want to make a new directory, okay? So we're going to make, we're
[01:22:43] going to cd into a new directory, make temp dash d. And now we're in this really weird esoteric
[01:22:51] directory. Now let's change the entire workspace context of VS Code from the command line. To do
[01:22:58] that, you just do code, and you can do dash r, I think, or just dot. And that will start VS Code
[01:23:06] from that spot. I believe dash r, I don't remember. I think one of them is like, yeah,
[01:23:12] go ahead and replace it if that's the one. Nope, that's it. Code dot. So, yep, there we go. Actually,
[01:23:19] it is dash r. So dash r replaces the current context, I'm pretty sure. It's code dash r.
[01:23:23] There, that's the one. So that just throws away your previous one and resets it to this one. If
[01:23:29] you want to do without that, it'll make up new VS Code. But as you can see, there's nothing in
[01:23:33] here, right? So I can make a new dot md file and do my stuff here and turn my preview on markdown.
[01:23:41] it's a really great way to learn markdown too because like uh something you know uh here is
[01:23:49] uh the way to do it you know there's there's just so so so many so many advantages to doing
[01:23:58] it with vs code and this is why vs code is still the leading editor you can actually invite people
[01:24:04] uh to join uh your session and and do it collaboratively and a bunch of stuff and so
[01:24:11] for most people in the graphic world and in the developer world they're going to remain
[01:24:16] uh primarily vs code users and that's fine uh i i still prefer my command line but again i'm just
[01:24:22] using it now and i'm like oh that's kind of nice i i i go back and forth i really do i go back and
[01:24:27] forth between the two i'm not just a terminal guy all the time sometimes you know one little click
[01:24:32] is really nice. Source control, you can initialize a repository. One of the things that's bad about
[01:24:38] doing all of these things is graphically is that you forget how to do it from the command line.
[01:24:42] So you kind of lose knowledge. And that's one of my main complaints about it. So I just want to
[01:24:48] just show you that tip before we left. So again, the tip is just code space dash R space dot to
[01:24:53] reset to the current director from the command line and open VS code right there.
[01:24:58] the dash r re-establishes your current workspace and replaces it with the new one if you don't do
[01:25:03] that if you're uh yeah and by the way if you you can be out wandering around and not even have vs
[01:25:09] code open right so let's try that so you can be um you can be out and about um so let's say i'm
[01:25:18] back in um i don't know slash temp all right so let's say i want to open vs code from here code
[01:25:26] space dot and that will open vs code from that location with all of these things that i've
[01:25:33] downloaded here i mean some of them are kind of weird and stuff but you get the point right so i
[01:25:40] got your directories here and there's my new see and and you can actually reset it while you're
[01:25:46] still doing this uh and pull up my terminal let's go back home let's say uh let's go to my dot files
[01:25:53] how about that good oops um review x rob uh dot all right so this stupid annoying thing so let's
[01:26:06] do that let's like reset it let's reset this whole session from here dash r dot and now it's
[01:26:10] going to change the whole session to be my um where i'm at another quick tip make sure you go
[01:26:18] to file and turn autosave on i'm just going to tell you right now those are the two most common
[01:26:24] mistakes people make if you turn autosave on it'll save you hassle because if the thing crashes or
[01:26:29] something it won't be lost uh and that'll that'll cover that for you all right i mean that's really
[01:26:35] all i have to say about vs code if you want to do that go for it um i don't know how that's going
[01:26:41] to complicate your world uh with docker but but i imagine it will be fine another reason not to do
[01:26:46] it is it is yet another electron instruments which is you know another memory hog so that's
[01:26:51] that's really up to you that's all what did you guys you guys have anything interesting to say
[01:26:55] uh yeah bloated about vs code yeah uh it's kind of zippy with zero extensions yeah it is
[01:27:04] and see this is why i had to give it up because i had i had like some really base base extensions
[01:27:11] and it just got slow.
[01:27:13] The slowest thing about VS Code is
[01:27:16] once you open it,
[01:27:17] you don't ever want to close it
[01:27:20] because if you close it,
[01:27:22] you have to wait for it to boot up again.
[01:27:24] So you kind of have to just write off
[01:27:27] that memory for the whole day
[01:27:28] and just leave it running
[01:27:29] and then change the context like I showed you
[01:27:32] if you're going to use that method.
[01:27:33] And that means, you know,
[01:27:34] and you saw how long it took
[01:27:35] to just load up a new context, right?
[01:27:38] From the command line terminal,
[01:27:40] that stuff is instant.
[01:27:41] I go in and out of VI all the time, and it freaks people out.
[01:27:43] Like, isn't it more efficient to stay in your editor?
[01:27:45] And I'm like, it is, but not necessarily.
[01:27:47] VI opens in nanoseconds, so I can reopen it and remember where I was when I left off.
[01:27:52] So that method of editing and stuff kind of catches people off guard.
[01:27:56] And then they're like, well, why are you not using some sort of tree thing inside of Vim?
[01:28:01] Well, you don't need it if you're using VI, particularly VI,
[01:28:03] because it's even smaller than Vim.
[01:28:05] It starts to be even faster.
[01:28:06] But if you're using VS Code, you've got to kind of keep it running,
[01:28:09] and that's one of the reasons I didn't want it around.
[01:28:11] um yeah it does have zen mode that hides stuff but it's it's yeah not not it it probably has a
[01:28:18] lot of a lot of changes yeah and there's a mouse the mouse issue is it ctrl k then z now uh
[01:28:26] to a working directory yeah yeah vs code has a fundamental association between a workspace
[01:28:32] and a directory and you can put configurations for vs code in that directory in a dot vs code file
[01:28:38] So you can, like, say, I only want this one to do this and that, this and such, you know.
[01:28:42] And it's, you know, it's nice.
[01:28:45] The hardest part with VS Code that I had was getting it to save all my settings for VS Code
[01:28:51] in a way that I could save in a GitHub repo and pull them up again.
[01:28:54] And I know they did some progress on that.
[01:28:57] But when I was using it a couple years ago, it was really, really hard to do that.
[01:29:00] You couldn't just, you know, say, I want all of these settings.
[01:29:04] So say I wanted to keep my Groovebox every time, right?
[01:29:07] And the directories that resulted from that were really bloated, and they were making my docfiles really unhappy.
[01:29:13] And that was another reason I left it, is it didn't have an easy way to cache its configuration so that I could start it up from someplace else.
[01:29:22] And people were like, well, why would you want to do that?
[01:29:24] You're just going to be working the same computer all the time.
[01:29:26] No, sometimes I work from different computers.
[01:29:28] So as you can see, that's why I'm building a docfiles container, so I can just pop up workspace any time I want, and I know exactly what I'm dealing with.
[01:29:37] And I don't have to go reconfigure the whole thing every time, let alone install, you know, this.
[01:29:43] So anyway, that's VS Code.
[01:29:46] It's probably really important that I talk about VS Code during the boost because we are not going to use VS Code.
[01:29:52] And people think I'm absolutely out of my mind for not using it.
[01:29:55] But yeah, yeah, space emacs and VIMO.
[01:30:00] Yeah, this is the thing.
[01:30:01] Okay, so why should I use an emulator plugin when I can use the actual thing?
[01:30:07] Yeah, I've even caught myself using VI from the terminal in a VS Code session all the time.
[01:30:15] I'm like, I'm doing VI, and I'm like, oh, wait, yeah, I'm in VS Code.
[01:30:17] There's nothing wrong with that, right?
[01:30:19] Maybe you want to do both.
[01:30:21] Maybe you want to have it open.
[01:30:22] As long as you have autosave on, if you have autosave on, it'll actually pick up the changes.
[01:30:27] If you change them in VI, it'll pick up those changes.
[01:30:29] It'll put them in the file, so then you can keep the graphic from if you're cut and paste
[01:30:32] if you want to do that.
[01:30:32] It's really up to you.
[01:30:35] editing code is your business. It's your business. And I might have opinions about how it works
[01:30:41] really fast for me, and I can share those things. But at the end of the day, your code editor is
[01:30:46] very personal choice unless you're being required to make lightweight containers. And in that case,
[01:30:55] you would not ever bundle VS code with a base container or something like that just so people
[01:30:59] can edit. And that doesn't make sense. But you get my point. It's like, there's a reason that
[01:31:04] VI, not VIM, is built into BusyBox container because it needs to stay light.
[01:31:08] So when you're making these, you need to really draw a distinction, and I'm going to end with
[01:31:12] this. We had somebody kind of get burned. I think maybe having a phone with me, it wasn't actually
[01:31:17] a situation where they got burned, but you need to make a strong distinction between what's your
[01:31:24] own personal workflow and workspace, and what are you standardizing for everybody in your work
[01:31:32] environment. Because you can't force everybody to use VS Code unless you're the CEO. And they have.
[01:31:40] There's people who have said, thou shalt use VS Code in our company or you can't work here. And I'm
[01:31:45] like, bye-bye. I don't want to be here. I didn't say that. But there's no way I would ever work for
[01:31:49] a company that mandated an editor. I think that's just ridiculously stupid. All right. The dog is
[01:31:55] is the dog is trying to get into my room she's like grabbing at my my thing so i better leave
[01:32:01] this here this this topic about vs code seriously the dog is trying to break into my can you hear
[01:32:07] she's trying to break into my door uh any other questions i gotta go let her in all right end
[01:32:13] to that video there what why are you why are you so scared are you scared of the thunder okay you
[01:32:27] can come hide she wanted to hide she was like scared daddy let me come in um you have created
[01:32:36] 32 running in the background and return to it a couple key presses yeah i know
[01:32:41] i i know people love doing that but i i don't that the the look um since we're
[01:32:49] kind of off the clock right now so let me just let me just uh
[01:32:53] five minutes there the idea of going back and forth between your ide and and using it and getting
[01:33:03] in buying more RAM. I've lived through Eclipse. I've lived through Visual Studio, which is even
[01:33:13] worse. It's so bad. These are things that literally thought it was okay to take every
[01:33:19] ounce of RAM and memory and resources from the whole computer because it was based on this
[01:33:24] assumption like we're the only thing running here. And I actually am more of a fan of some
[01:33:31] the lightweight editors these days, you know, any of the stuff from IntelliJ, or what's it called?
[01:33:38] It's not IntelliJ. You know, I think I'd probably be interested to try Goland and some of that kind
[01:33:44] of stuff, but I am not a fat editor fan. I just have never liked it. I feel like it's,
[01:33:51] but if I was, my opinions might have changed if I was editing thousands of lines of code.
[01:33:57] You know, my work history has been, you know, I've maintained thousands of lines of code and stuff, and I've usually been okay with that.
[01:34:05] And to tell you the truth, the fact that I do use a different sort of editing style has changed many of my preferences with regard to how long files are and how organized they are and things like that.
[01:34:15] I actually think I'm a better programmer because I don't use a fat IDE that will let you put 8,000 lines in a file and navigate it without a problem.
[01:34:25] I think that is a serious fail, and other people will disagree.
[01:34:31] So, you know, that's just not how I see the world.
[01:34:35] And what else we got?
[01:34:39] ZShell, and then changing the back to bash.
[01:34:44] No, you can leave it ZShell.
[01:34:45] We're not going to use it.
[01:34:48] We're going to use Docker, Hobnoms.
[01:34:51] So, yeah, we're going to put Docker on there.
[01:34:52] It's not going to matter what your shell is.
[01:34:55] to start it up. Any shell whatsoever. In fact, to tell you the truth, you really don't even need to
[01:35:01] install WSL2 if you wanted to on Windows. You could just start it straight from the command
[01:35:07] line. All you need is a way to be able to start Docker. That's it. And it happens to be easier to
[01:35:15] start Docker from WSL2, and it speeds it up because it is Linux. And so I would suggest that.
[01:35:25] You won't find ZShell on a production server usually. Nope.
[01:35:28] Okay, so we're talking about shells. We're kind of going forward into tomorrow's stuff.
[01:35:36] But for today, the shell that we're going to be learning is going to be Bash.
[01:35:43] But whatever shell you have on your computer right now doesn't matter.
[01:35:47] And your customizations to Mac and getting around ZShell and installing the good new utilities and all those kinds of things,
[01:35:55] They're definitely a part of Boost, but we're going to save them until the very end.
[01:35:58] So the very end of the Boost is going to be, I want to trick out my workstation.
[01:36:05] I want to install Linux.
[01:36:06] I want to turn Mac into Linux as much as I can.
[01:36:11] At least I want to make the commands the same.
[01:36:13] Those kind of questions are going to come at the end.
[01:36:17] For the sake of today, day four, the only goal is to get a terminal working that you like to look at and that will be able to start Docker.
[01:36:29] And everything else will be consistent across the board, across all operating systems because of Docker.
[01:36:37] And that's coming up here in a couple of days.
[01:36:40] So it's easier to emulate Vim in VS Code than to emulate VS Code in Vim.
[01:36:47] yeah probably uh the beast she's terrified there's no way she's coming up here
[01:36:53] she's so afraid she she's like pushing my door down to get in here she thinks she's safer
[01:36:59] underneath my table for some reason i don't know why she thinks somehow i can protect her from the
[01:37:04] thunder she's like shaking oh my god oh honey it's okay it's okay she's shaking like crazy
[01:37:10] she's so scared she gets so afraid of the rain july 4th oh my god it's like people think july
[01:37:19] 4th is a fun holiday yeah unless you have a dog it's okay sam it's okay yeah
[01:37:28] poor girl i'm sad for her now android studio it's a shame does it oh
[01:37:38] it's just getting worse is it really visual studio professional i heard i heard they did an audit i
[01:37:46] read a microsoft blog actually i did they did an audit there was 50 000 unused lines of code
[01:37:50] in visual studio it's just this like behemoth application with so much code and nobody even
[01:37:56] knows what it does massive technical that um i don't do any the problem with okay so dracnet let
[01:38:07] Let me talk about that for a second.
[01:38:11] And actually, I'm going to make a video about this.
[01:38:13] This is an important video.
[01:38:14] So let me put it in the Boost main.
[01:38:20] Why not just use Vim plug-ins with VS Code?
[01:38:30] I get this question all the time.
[01:38:37] and and i want to answer it so um
[01:38:44] i'm going to give this one a nice official answer that i can make a video out of
[01:38:50] so here we go um so uh every time we talk about emulators particularly vs code um
[01:38:58] i am always asked let me shut the door real quick
[01:39:07] All right, I'll start over.
[01:39:10] Every time I get asked a question about why I don't use VS Code every day and why I use
[01:39:16] Vim or VI, inevitably, somebody says, well, why can't you just use the Vim plugins?
[01:39:21] And I did use the Vim plugins for a long time.
[01:39:23] And the main reason is because you can't integrate the shell with plugins.
[01:39:30] And that's a very short statement that has a lot, it's the tip of the iceberg, I know.
[01:39:35] in order for you to truly understand how to use vi properly you will use the least number of
[01:39:42] fault of filters and plugins possible and that includes vim this is why neo vim is a disastrous
[01:39:50] fail because it it capitalizes on the ability to extend vim in ways that are ungodly and unheard
[01:39:57] of and just frankly stupid uh why do you want to write you know node and js plugins and python and
[01:40:05] and all this stuff in Vim.
[01:40:06] To do that is fundamentally against Unix philosophy,
[01:40:09] and that argument applies to VS Code.
[01:40:12] So if I was going to use-- see, using Vim is much more--
[01:40:18] people ask me all the time, too, why
[01:40:19] don't I use the graphic interface or the web
[01:40:21] and just use Vimium, which I do.
[01:40:23] And the reason is because, yes, Vim navigation
[01:40:27] is just one tiny piece of the reason that you use Vim.
[01:40:30] It's not even the main piece.
[01:40:31] It's not even the main piece.
[01:40:33] The main reason that you use VI is because you want to write code that writes code.
[01:40:40] You want to write code that writes code, right?
[01:40:44] Done, right?
[01:40:47] So this is bash code in a script.
[01:40:49] Why on earth would I do that?
[01:40:50] Because I want to send it to the shell and replace it with its output.
[01:40:54] You know, I want to send this to the shell.
[01:40:59] I want to do some complicated, I did this the other day and messed it up.
[01:41:03] So, I want to do 3 times 57, 45 divided by 1.374, I want to be able to do this and send
[01:41:12] that to the shell and get the output.
[01:41:15] Those types of tasks that I just did are not supported by any amount of extension to
[01:41:22] VS Code or to Vim or to NeoVim or anything else.
[01:41:25] They require a fundamental understanding of how VI was intended to be used in the first
[01:41:31] place, which is shell integration. And if you're not doing those things, say I want to put a
[01:41:36] calendar in the middle of my thing here. I'm going to put it here. I'm going to insert right here.
[01:41:39] I'm going to go bang, bang, and replace this type cal. I'm going to replace the calendar. I got it.
[01:41:43] Now, it's got some quirks on it, right? Any number of things. I mean, I can write any code
[01:41:48] whatsoever in any language and have it generate stuff in here. Let's say I want to write some
[01:41:54] markdown. Hello there. I mean, I know you have previewers and stuff, right? But let's say I want
[01:41:59] actual stuff. I don't know. Let's say I want to do a table. How about that? Those are hard, right?
[01:42:03] Let's do a table. So like foo, bar, and I'm going to say three, I don't know, three, five, right?
[01:42:14] So there's my table. So I'm going to have a table here. This is a table on markdown.
[01:42:19] Let's convert this into a whole thing. Let's convert this whole document into a markdown,
[01:42:26] one command line. All right, let's do the whole thing. Sorry. Let's change the whole thing. Now
[01:42:31] I have HTML table rendered in place without even leaving the editor. None of that is doable in VS
[01:42:38] Code. It's not doable in a Vim plugin. And it's the reason that you should spend most of your
[01:42:43] focus, if you're going to be a terminal master, writing tiny shell scripts that are filters.
[01:42:49] Let's say you want to use one to comment code. I'm going to send all of this code to CMT. That's
[01:42:54] going to make my comment just like that i didn't have to do visual mode if i want to do a different
[01:42:59] kind of comment i can do cmt slash slash why because i wrote that filter in shell all you have
[01:43:05] to do is look at it like this let's go look at this thing let's go here's the code that's the
[01:43:09] entire code for it the reason you need to learn them properly and the first language you need to
[01:43:15] learn to code in after vim is positive shell is because if you don't know how to do the two together
[01:43:21] you don't know vi you don't know vim and you don't know the linux command line period you
[01:43:27] don't know the unix philosophy and this is why emacs is an abomination because it decided to
[01:43:32] be all things to all people and it was totally wrong it's why neo vim is an abomination and
[01:43:36] it's why all of the different plugin suggestions are just misguided because they are throwing away
[01:43:41] the most valuable reason to use vi in the first place there that's all i have to say about that
[01:43:49] uh do anybody have a comment about that that we want to put on tape
[01:43:53] so yeah i got the semicolon that time that's why
[01:43:58] no i can't no i can't it comes pretty damn close uh yeah i was i was looking at that with uh who
[01:44:12] was it motion motion and i were looking at that yeah yeah we were looking at that it doesn't
[01:44:19] it comes emax's doom mode comes as close as at closest of anything i've ever met
[01:44:25] to doing it right but it doesn't do it completely right it has it has some other quirks with the
[01:44:33] shell like the shell command line stuff uh only vim too i don't know what that is what is that
[01:44:40] what is this what is only them too oh no no no i saw this one already uh
[01:44:52] yeah i did i i remember looking at this yeah i know that's the one that it actually just
[01:45:00] changes everything yeah yeah i remember that i remember it was non-free and it totally changes
[01:45:06] the whole it doesn't have navigation or anything it's like you have to change everything
[01:45:09] we'll be going into Vim and POSIX Shell
[01:45:11] we're going to do all of POSIX Shell
[01:45:13] yep
[01:45:14] we're going to do all of POSIX Shell here
[01:45:16] because I know of no one else
[01:45:19] covering POSIX Shell
[01:45:19] and if they are they're definitely not covering it right
[01:45:22] because they're teaching locale
[01:45:24] or local which is not POSIX and things like that
[01:45:26] I just ran into that today
[01:45:28] so that's what's going to go
[01:45:30] we only have a few more minutes here
[01:45:32] we've got 12 minutes for tonight
[01:45:34] to go
[01:45:35] before we go is there any other topics
[01:45:38] uh related to to a terminal so if you're wondering what to do today your goal by the by tomorrow is
[01:45:47] to have a terminal of your choice whatever kind of terminal you want i told you my reasons for
[01:45:52] the terminals that i picked and you can make your own decisions because you're your own boss
[01:45:55] uh the link between vi and linux command line gives the perspective of yvm thanks for uh several
[01:46:00] a video later on that. Yeah. You know, ARV, RDVX, the reason that I have to show that about VI all
[01:46:09] the time is because no one knows it. No one. People have been using VI for 30 years and they
[01:46:16] still don't use it right because no one ever teaches you to use VI. They send you through
[01:46:21] the VimTutor or whatever, and then you just kind of struggle through it and learn your minor things,
[01:46:24] but you don't ever learn the power of VI. There is one, I think I remember there was like one blog
[01:46:30] out there that
[01:46:32] was somebody,
[01:46:33] they're kind of playing on
[01:46:36] VI Wizards 3 and it was like
[01:46:37] talking about all the discoveries of when you hit level
[01:46:40] 20 and almost all of the discoveries
[01:46:42] at level 20 and above are just, they're not
[01:46:44] really anything. They're just teaching you how to use shell.
[01:46:46] And by the way, if you want to
[01:46:48] use Node as your command line, I don't care.
[01:46:49] You can even write integrated Node
[01:46:52] shell scripts. You can
[01:46:54] write filters using Node that
[01:46:55] alter the content of the code
[01:46:57] of the stuff. You can write
[01:47:00] it doesn't matter. It doesn't matter what your command line does at that point.
[01:47:04] And here's the other thing. Yeah, the move point, exactly. This is the fundamental purpose of the
[01:47:13] Unix philosophy, the whole idea of filtering stud in and stud out, and all of that stuff that we
[01:47:19] talked about two days ago, yesterday, actually yesterday, the entire point of the Unix philosophy
[01:47:25] is to keep things, to do one thing well, and to use filters, input and output, and all that stuff.
[01:47:30] And the things that thumb their nose at that fail every time, every time.
[01:47:35] I mean, Emacs might be able to do a pretty damn close job to emulate it with Doom mode.
[01:47:40] But think about all the work it had to do just to do what VI already does in like one
[01:47:46] two hundredth of the memory space.
[01:47:48] It's just, it just, it drives me crazy because the people that make the decisions about what
[01:47:55] editor they pick and and and and how they extend their editor in particular i mean i you look the
[01:48:01] best vim rcs are the smallest vim rcs because they don't have a lot of customization syntax yes and
[01:48:09] mine's like 500 lines and there are some things that are nice the syntax vim rc vim and neo vim
[01:48:16] frankly are great for things like syntax and and you know kind of stepping it up a notch kind of
[01:48:21] getting you closer to a VS Code situation going on. But at the end of the day, the less Vim script,
[01:48:30] the better. The fewer plugins, the better. It should be more a matter of how much of this can
[01:48:36] I write a script for, or can I use as a script that already exists. And that includes linting
[01:48:41] and stuff. Do you know what I mean? You can put a linter in there, and all it has to do
[01:48:47] is just on save, just run your whole script through a linter and you're done. That linter
[01:48:52] is a command. It's a command that takes standard input and puts standard output.
[01:48:56] So if you do the Unix philosophy right, you don't have to rethink all of these things.
[01:49:01] And of course, that's the main reason for using BI, in my opinion.
[01:49:09] Yeah. Yeah. After 2020. Look, I, I, I want to say I, I personally am really intrigued, uh, by
[01:49:20] the Emacs workflow. Uh, because I know a lot of people that are far smarter than me. All of the
[01:49:27] people who use Emacs that I look up to are people who never leave their editor. They're in their
[01:49:33] editor all day. They're, you know, Torvalds and people like that. They're usually really, really,
[01:49:39] you know, hardcore software engineers and programmers. And I think the reason that Emacs
[01:49:44] doesn't appeal to me, well, there's two reasons I haven't tried it. I did briefly try it and I was
[01:49:49] like, nope, not doing it. One is I have the muscle memory for VI. Two, VI is on everything. And I am
[01:49:54] a cloud native person, system administrator. So it's more important for me to be productive on
[01:50:00] any number of containers, including BusyBox, which has BI built in, not Emacs, right? If they
[01:50:05] were to put Emacs on there, it would probably increase the size. Let's try it. You want to try
[01:50:12] it? I wonder how big, much bigger the container would be. If you were to put Emacs on a BusyBox
[01:50:22] container, of course, that's not, you should be mind mounting anyway, right? If you're going to
[01:50:26] be changing stuff uh every day for like three weeks before it stops feeling like garbage of
[01:50:31] experience yeah look i i i again i i if i throw any shade at emacs it's because i'm just having
[01:50:37] fun uh i i know a lot of people who use it i really respect um and i just i just i personally
[01:50:43] i don't think first there's there's a tire an entire like sort of subset of tech jobs that i
[01:50:51] think do not benefit from emacs in fact i think they could be harmed by it so anything in pen
[01:50:56] testing uh sre work pen testing work uh cloud native stuff you know containers anything that
[01:51:03] is minimalistic you have to be on really quickly um now the one thing about containers i will say
[01:51:09] that this is kind of nice because we're kind of winding up here the one thing that containers has
[01:51:13] really done is it's opened up the world to people who want to do emacs because you're just bind
[01:51:18] mounting your container you don't care uh i'm sorry this is not beginner material yet i'm just
[01:51:22] kind of riffing on this. If you want to write your Docker files and you, you know, and if you're
[01:51:30] properly losing ephemeral containers and you're like bind mounting, you know, your volume so you
[01:51:34] can work on your code within them and the containers are not doing that, you know, we live
[01:51:40] in the containerization and Kubernetes and everything has created a world where you can
[01:51:44] edit using whatever you want. And in fact, for the first time, I think that we're going to start to
[01:51:49] see people with, you know, Arch Linux on their home systems, uh, even in the container world,
[01:51:55] because they can modify, uh, their container interfaces without, um, you know, having any of
[01:52:01] that turn out to be, uh, too much bloat in any, in any sense, you know? So I, uh, so yeah, in the
[01:52:09] old days I would, I would have been, uh, I, I just think, I think the containerization is going to
[01:52:14] improve things for a lot of people uh because it's gonna it provides a lot more choice uh at
[01:52:20] the end of the day i think that's i think that's gonna be gonna be the good thing uh and uh stuff
[01:52:26] so yeah i i think i'm probably done for tonight uh so you guys have you guys have some questions
[01:52:33] or i can't read them i need to probably catch up here um
[01:52:40] let's see what's the latest verdict on wsl2 so tomorrow we're going to spend
[01:52:49] the whole day talking about that stuff um uh all right one last video on that let's do let's do
[01:52:59] the video on that um since it is kind of it does kind of go here right so let's do it uh
[01:53:08] All right, so let's do a quick one on this.
[01:53:17] So what about WSL2 on Windows?
[01:53:20] At this point in the boost, we're talking about terminals, and I did a video talking
[01:53:24] about the difference between the terminal and the stuff running in the terminal, which
[01:53:29] includes this shell, and that's what WSL2 is.
[01:53:33] It's not just a shell, but it's an entire Linux subsystem, the Windows subsystem for
[01:53:38] Linux. And I've done videos on complaining about WSL2. It has a really fatal, horrible bug
[01:53:45] that keeps it from working with VPNs because of a huge bug in how it handles the firewalls.
[01:53:53] And so I was really mad because it does not work at work. So however, WSL2 on Windows,
[01:54:02] I've come to find out after that, accelerates Docker.
[01:54:07] So this is really a question more not for the terminal day,
[01:54:10] but for the day where we talk about what are you going to run in your terminal
[01:54:15] and getting containers running and all that.
[01:54:17] And so in the case of Windows, at this point, like it or not,
[01:54:24] it's pretty much mandatory that you have to install WSL2.
[01:54:28] And the writing is on the wall in every way.
[01:54:30] Even Docker, when Docker installs, it pushes WSL2 really heavily because they know that they can make everything much faster with it.
[01:54:39] In fact, they give you a big warning if you don't.
[01:54:41] They say, hey, if you don't put WSL2, everything can be a lot slower.
[01:54:43] And it's true.
[01:54:45] And I tested it.
[01:54:46] I tested it on this Windows machine right here for work.
[01:54:48] And so this is my current position on WSL2 as of May 10th, 8.57 p.m.
[01:54:57] It might change tomorrow.
[01:54:59] My current position is that if you're going to do anything with Docker on Windows and you have a new enough computer to do so to install WSL2 first, do all of that, and then, yeah, some Windows 10, they're not even giving you an option now, and then install Docker in that with WSL2 acceleration.
[01:55:22] So that's my current position for that. I did make a video where I recommended GitBash being
[01:55:28] fine for some people, but I think that that's getting a really small amount. And after using
[01:55:36] GitBash for two weeks and starting Docker from GitBash, that is a pain in the butt.
[01:55:45] It's a pain in the butt because of bind mounting and pathing and volumes and all that stuff.
[01:55:50] But it's also so stinking slow.
[01:55:53] I mean, it's so slow.
[01:55:55] It takes seriously like five or six seconds for it to even just come up and give you a prompt from the terminal.
[01:56:01] And WSL just pops right up instantly because it's already in RAM memory and everything.
[01:56:07] And then all the containers that are running off WSL do that.
[01:56:10] So my current solution at work is to install WSL2, to install Docker Desktop, and to create
[01:56:19] what I call a sort of a workspace container.
[01:56:24] And my workspace container, you can watch me building on that tonight if you want, but
[01:56:28] my workspace container is a container that just runs and I can tweak for the work I'm
[01:56:36] doing, and I just leave it running, and I reload that container, and that gets past all the bugs
[01:56:44] in WSL2 with regard to the firewall, because it uses the networking from the host that contains it.
[01:56:51] We haven't talked about containers at all, and so that's going to sound like a lot of stuff over
[01:56:57] your head. The answer is put WSL2 on it. Follow the steps to do it. It's a pain in the butt still.
[01:57:03] getting closer. They're very close to one command line that's going to do it, and I have a feeling
[01:57:07] that even that's going to go away, and it's just going to be installed by default. It might not be
[01:57:12] turned on by default, but it's going to become something in your settings that you're just going
[01:57:17] to click a toggle on your Windows 10, and you'll just have it on when you boot. I mean, that's
[01:57:24] really coming, so you might as well get used to doing it that way, and then installing other stuff
[01:57:29] on top of that. I personally didn't spend any time configuring my WSL2 because I'm spending all
[01:57:38] that time configuring my workspace container so that it does and looks pretty and does everything
[01:57:45] that I want in it. Because I can reload the workspace container anywhere, anytime on any
[01:57:49] computer. And I don't feel like customizing a WSL2 is just going to go away when that computer goes
[01:57:55] away, uh, even though I've gotten around a lot of that by having a GitHub repo, right? For most of
[01:58:00] it. So that's, that's my take on WSL2. Any other, any other input on that guys? Uh, yeah.
[01:58:10] Yeah. Yeah. Yeah. Okay. So, uh, windows is poopy.
[01:58:25] So I think that's all I have to say about that.
[01:58:29] Let me mark that one.
[01:58:30] And we're going to be, I'm going to call it a day here.
[01:58:34] Did I miss anything before I leave?
[01:58:38] So we did, the terminal is different than command line.
[01:58:43] Terminal emulators replace teletype machines.
[01:58:45] We should probably put origins of a terminal.
[01:58:50] Yeah, different than command line shell.
[01:58:54] What about a lacquerie or kitty?
[01:58:55] Shoulders get Bash on Windows, my favorite theme, Groovebox.
[01:58:58] Why not just use Wimplug as a VS Code?
[01:59:01] What about WSL2 on Windows?
[01:59:03] I mean, that's two hours of stuff, so I think that'll get you guys through.
[01:59:08] Day four, get to terminal.
[01:59:11] So day five, before I leave, so you guys can get ready for tomorrow.
[01:59:16] Now, day five, I have not even organized yet.
[01:59:19] So if you guys have to go, I understand.
[01:59:21] Day five, seriously, look at this.
[01:59:25] I have not broken it down at all.
[01:59:26] I'm going to have to do a little bit of breaking it down before tomorrow.
[01:59:28] This is one of those things where we're just going to cover as much as we can and just go, you know.
[01:59:35] And if you want to watch me, I'm going to drop the stream just so I have the cutoff point.
[01:59:45] And I'll be bringing up the stream again, and I'm going to be building my personal .files container six hours when.
[01:59:55] Which one was six hours? Oh, my other videos? Yeah. The videos are long. Please tell me this
[02:00:02] video doesn't have six hours on it though. How long is this video? I should not be. Yeah. Yeah.
[02:00:10] You guys are talking. You're talking. I can see you in the back chat. Okay. Yeah. Yeah. Yeah.
[02:00:17] I'm never going to do more than two hours a day. And even that, if you want to wait around for,
[02:00:22] it's going to get smaller, and I'm going to cut videos out of that so it'll be even shorter.
[02:00:25] So people during the year who want to watch it won't have to. If they want to watch all the
[02:00:31] banter and breaks and talk about dogs and stuff in between, they can, but the Pomodoro has been
[02:00:37] helping me really stay on task. So for tomorrow, what's the container? Why should I care? Install
[02:00:41] Docker. What's the difference between a container and image? Docker basics. Manage the Linux for
[02:00:47] container. I don't know, man. I think we can probably get here, learn to use the Linux
[02:01:01] terminal. Yeah, the terminal stuff is where we start to get really into it. And I already
[02:01:06] did the difference between a TUI and a GUI. Actually, I need to put that up here. I did
[02:01:15] that already. Yay. Sam, are you okay? She's like, can you hear her? She's like panting
[02:01:23] out loud. She's terrified. Yeah, we're just going to be playing with our first containers
[02:01:31] tomorrow. So if you want to get ahead of the curve, install, get your terminal working
[02:01:37] and install Docker Desktop. That's it. That's it. If you have a Linux system, you're not
[02:01:44] going to be installing Docker Desktop. I'm just going to be installing Docker on Linux, which is
[02:01:47] a different thing. Okay. All right. I am going to drop the, I don't know, I guess we could raid
[02:01:58] somebody for fun for a bit. We got everybody here. I'll be gone for about, maybe gone for about 15
[02:02:04] minutes and then I'm going to come back and I'll be coding. I'm going to be doing some Docker work
[02:02:08] actually tonight, building my own .files repo. So if anybody wants to watch that, you can stop by
[02:02:14] and watch it that's I'll be doing a lot of shell scripting stuff like that so yeah oh wow good you
[02:02:28] go. Juanma. Who's that? Oh, Freeman's up. How to build a PC. Code help and advice. Depend
[02:02:42] a bot. Etienne writes code. Those are all great people. On regarde comment marche la
[02:02:51] The desktop didn't work on Mac.
[02:02:59] Docker desktop didn't work?
[02:03:02] Did you get Docker installed from the command line?
[02:03:06] How did you get it on Mac?
[02:03:09] Through the terminal?
[02:03:11] Did you do it with brew?
[02:03:13] That's something I haven't tested yet,
[02:03:17] and we're going to cover it tomorrow,
[02:03:18] so that's why I was asking.
[02:03:21] Uh, I do not have an M1, I'm pretty sure.
[02:03:23] Is it a brew?
[02:03:30] Okay.
[02:03:30] Yeah.
[02:03:31] Well, okay, that's good.
[02:03:34] I mean, that's what I would normally tell people.
[02:03:36] You really can't have a Mac without brew these days.
[02:03:38] I mean, let's just be real.
[02:03:39] You can't.
[02:03:42] You have to have it.
[02:03:43] It's, it's like, I used Mac and brew for three or four years while I was a skill stack for
[02:03:50] everything most of my go to my first go code was on a mac uh use cask uh hmm i haven't used
[02:04:02] cask that much been a while though hot tub subathon no oh wow we got a big thunderstorm
[02:04:11] outside do you see the lights we're gonna lose our power damn hey vera oh my god
[02:04:20] there's like a serious thunderstorm outside right now like really serious like i'm gonna
[02:04:29] get electrocuted i'm gonna get all my coke i have all my stuff is in a in a bar so it'll if
[02:04:35] it blows up i won't blow up you know i'm gonna put the fish on and leave the stream on if you
[02:04:39] I'm not going to rate anybody.
[02:04:40] Because I'm going to be right back writing code.
[02:04:43] So, yeah.
[02:04:47] So, you guys can just watch the fishies.
[02:04:49] And I may even...
[02:04:54] Actually, let me just do this.
[02:04:58] Let me stop the stream so that I have a stream that I can publish immediately.
[02:05:04] I'll be right back.
