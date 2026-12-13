# Screen, TMUX, Multi-wha?

Explains what a terminal multiplexer is and demonstrates using GNU Screen for multiple windows and persistent sessions, then covers tmux panes and a Screen-compatible tmux configuration with Vim-style bindings. Also discusses the tradeoffs of changing tmux defaults, including the key conflicts that arise with nested sessions on remote systems.

True terminal mastery does not just require knowing what a multiplexer is and how to use one, but *why* you should use one and how to configure it to work on *everything* so you never get caught out when on a system that does not have your precious configuration file. TMUX, the descendant of Screen, should be configured to be compatible with Screen so your fingers just know what to do. -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Why learn Screen and tmux
2:56 What a multiplexer is and solves
5:48 Creating and switching Screen windows
9:14 Detaching and reattaching Screen sessions
11:43 Shared sessions and Minecraft servers
14:40 Moving from Screen to tmux
17:15 Making tmux behave like Screen
20:51 Splitting, resizing, and navigating tmux panes
24:39 No status bar, consistent screen management
27:19 Terminal tools as an IDE
28:45 Recap and managing your tmux config
30:23 Chat: remote setups and Vim bindings
32:19 tmux cheat sheet and default bindings
34:55 Status bar and autocomplete preferences
36:38 Nested sessions and remote key conflicts
38:47 Separate terminals for safer remote work
42:01 Why panes beat multiple terminals

`#tmux #gnuscreen #linux #terminal #commandline #vim #bash #sysadmin`

## Category

Science & Technology

## Transcription

[00:00:00] Okay people, I've had a number of people ask me how to do tmux and whether to use it and what it's
[00:00:07] about and actually some people like me have struggled with the defaults. Don't feel bad,
[00:00:14] a lot of people do, particularly people who have come to it from another terminal multiplexer
[00:00:20] called screen. So I want to first start, I want to talk about screen, I want to talk about the
[00:00:26] very first multiplexer, what a multiplexer is, what screen is, what Tmux is, and why you should
[00:00:32] care, and how you should use it. Hopefully this will go pretty quickly. If I go too fast for you,
[00:00:39] you can always redo it, or you can come get on our stream, rwxrob.live. We'll take you to our
[00:00:45] YouTube, and then you can go to our Twitch if you have a question, and our communities will be happy
[00:00:50] to help you. So let's start out with talking about what it is. So I'm going to pull up a terminal.
[00:00:57] That's a pretty busy terminal. We've been doing a lot of stuff here, so I'll get that out of the way.
[00:01:01] And I'm going to minimize these windows for now. I'll bring them back, don't you worry.
[00:01:09] So we have a terminal here, and I'm going, you can probably see it, but I'm going to go ahead
[00:01:16] and bump up the font just a little bit more, as you can see.
[00:01:20] So this is a standard terminal, it's a standard bash terminal, running bash 4 right now, if
[00:01:26] you have 5 or whatever, what we're about to do will work with any shell.
[00:01:31] So first of all I want to introduce you to something called screen.
[00:01:35] So from a terminal you type, and we're not going to cover terminals today, so we're just
[00:01:38] going to type screen.
[00:01:40] So the screen program comes by default on all Unix's by default, and Unix's anything
[00:01:47] older than 10-15 years, but it's been since kind of removed because it's sort of optional
[00:01:52] and generally speaking, people will use Tmux instead.
[00:01:56] Why does screen matter, isn't this video about Tmux?
[00:01:58] Well it's kind of about both, and this is why.
[00:02:01] So if you ever want to get the benefits of screen, which I'll go into right now, you
[00:02:08] want to always configure screen. Let me get it installed. There we go.
[00:02:18] Big old long password, sorry for that. We're going to install screen.
[00:02:27] However, screen usually comes on most systems and the reason I'm going to tell you about screen is
[00:02:35] because you should learn screen at the same time that you learn tmux because if your priority is
[00:02:41] working uh productively on a terminal on any computer in the world including you know ancient
[00:02:47] sco systems aix solaris all of that then you really need to learn the world's oldest multiplexer
[00:02:56] so what does multiplexer mean plex means screen right uh or and or you know something to look
[00:03:04] look through you can think of like cineplex right multiple cinema screens so a multiplexer is a way
[00:03:11] to deal with multiple screens screen was was the first multiplexer and it was created to deal with
[00:03:16] the situation where you have one you know green cathode ray monitor and you can't do anything else
[00:03:22] on it you only have that one terminal and god help you if you need to do anything else because
[00:03:27] you only have one terminal period um and so i would so you know like right now if i only have
[00:03:34] one terminal i can't really do anything else actually in order for me to properly test this
[00:03:38] i need to fire up a different terminal so i'm going to do that properly so this is this is a
[00:03:43] better simulation it's a little small but this is a better simulation of what you might experience
[00:03:48] in 1978 let's say or you know even all the way through the 90s and early 2000s before tmux was
[00:03:55] invented. I'm trying to make my font sizes increase and I can't remember how to do it.
[00:04:02] Oh, there it is. Yeah, so it's just, this is a lacrity. In case you haven't know, this was
[00:04:07] written in Rust. So I'm going to actually leave it at 80 by 80 on purpose because, or relatively
[00:04:17] close to that, just to kind of give you the simulation of what it's like to just pretend
[00:04:22] you have a terminal only. This big old long prompt is not anything you would ever have at that time,
[00:04:27] but that's fine. In fact, I normally prefer a smaller prompt, but for the streaming, I have a
[00:04:33] kind of fun big long one. All right, we're clearly going to be interrupted a little bit by
[00:04:38] home noises here. I hope that's okay. Okay, so next let's simulate the problem. So I'm doing LS,
[00:04:48] maybe i'm running top my version of top you might know this is more your version of top user
[00:04:56] as a user bin top so you're running top and you know this is old school top you can see
[00:05:01] like something's really pegging my cpu it's probably obs um you know like oh that's really
[00:05:07] great but how do i do something else while top is running you know so in this particular environment
[00:05:12] you have to close something down and then you have to restart something else uh if i want to do ls or
[00:05:18] Or if I want to do, I don't know, ps-ef, and then I want to grep the number for the PID to see what's causing all the hassle.
[00:05:26] So I do, you know, grep 539 so I can find it.
[00:05:29] So that's a pretty standard thing.
[00:05:31] Okay, well, it might have changed in the meantime, right?
[00:05:33] So maybe I want to leave it running and I want to be able to switch back and forth between the two really quickly.
[00:05:38] Well, I can't, unless you're a really fast typist, you know, you can't really do that.
[00:05:42] would be really great if I had two windows or two sort of half windows even if you could do that.
[00:05:48] And that's really the difference between screen and tmux. So screen was the first thing invented
[00:05:54] to create multiple windows and by typing screen you're able to start it starts up and then you
[00:06:00] have to push enter or something and it'll come up and it'll give you um it'll give you your prompt.
[00:06:06] Now it also threw out my colors and everything that's interesting I wasn't expecting that to
[00:06:11] happen. So that means that when you're running under screen, since it is so old, it doesn't have
[00:06:16] support for color, 256 colors, and all the other things that you might normally have support for.
[00:06:20] So here we are, and I have my terminal. At least I have a window. Well, why does this thing? So now
[00:06:27] I can run top. Well, that's really crazy. Why does that top work, right? The other one doesn't.
[00:06:32] I don't know. That's kind of a fun thing. I'll have to figure that out. So user bin top,
[00:06:37] and when we run userbin top we have this but now while this is running I can actually do
[00:06:42] CTRL+A and then type C, pardon me, I don't know if it's safe to talk again, I'll go ahead,
[00:07:03] I'm gonna have to clip the video they don't know when I'm here if I'm torturing them I need a better
[00:07:09] studio alright so when I do this I get no other window there's no other window so that was me
[00:07:19] doing ctrl a a but if I do ctrl a c it creates a new window and I can see all my windows with
[00:07:26] ctrl a w and so down below it says you have there's a windows zero there's a zero and a one
[00:07:33] and i can switch between the windows by doing ctrl a zero ctrl a one you can name them and do
[00:07:41] all kinds of things but fundamentally that's how you get around if you want to toggle between the
[00:07:46] two windows you do ctrl a a ctrl a a and i'm just holding ctrl down and tapping a twice so i can do
[00:07:52] really fast. So if I wanted to, I could go back here and see, okay, 5, 3, 9, 9, I could go over
[00:07:58] here, PSEF, grep, 5, 3, 9, 9, and see what's, whoops, wrong one, 5, 3, 9, 9, and I could go back
[00:08:06] over here and see what's going on. I could even kill it, which I won't do, because I don't know
[00:08:11] what it is, but you know what, you see my point. So I can go through here, I can even add another
[00:08:16] window, Ctrl-A-C again, Ctrl-A-C, and now I can Ctrl-A-W, you can see them all here,
[00:08:22] And I can pick one, so Ctrl A and 1, Ctrl A, what was it, 0, Ctrl A and 2.
[00:08:28] So now I have all of these windows.
[00:08:30] Now, you're probably wondering, well, wouldn't it be great if I could split the window in half
[00:08:35] and then do something with the window?
[00:08:38] And that is where we run into a problem.
[00:08:42] But before we go there, I'm going to talk about that later when we talk about TMUX.
[00:08:45] There are two great advantages for screen, two main reasons that screen was created.
[00:08:50] The first is what I told you, managing screen real estate in Windows.
[00:08:54] So you're able to go back and forth between your windows pretty easily.
[00:08:58] So Control-A is how you go between the two windows in screen.
[00:09:06] And it's always, since the dawn of time, the default of screen is Control-A.
[00:09:10] Okay, and so that's all well and good.
[00:09:14] But here's something you might not have thought about.
[00:09:16] So let's pretend that I lose my connection, okay?
[00:09:22] Let's pretend, now this is going to be a little tricky because I have, I'm trying to put two windows,
[00:09:30] so I'm trying to simulate, so for example, let's pretend I'm remotely connected to a system in New York or something,
[00:09:36] like a DigitalOcean server, or any server really, and so let's pretend like I lose the connection.
[00:09:42] Well, you could either lose a connection by having someone click X.
[00:09:46] You're like, oh crap, I had that background.
[00:09:48] I've been running that compile for the last hour.
[00:09:51] I've been running this background process forever.
[00:09:53] I've been running a backup system.
[00:09:55] And so you're dead, right?
[00:09:58] I mean, and if you're working remotely, that's really, really dangerous.
[00:10:02] I worked remotely for IBM for 10 years, one of the office maybe five times out of that entire time.
[00:10:09] And because of that, if something were to go wrong, in one case, actually, truly, I lost my power during a really important process.
[00:10:17] And if I had not been running screen, I would be sad, to say the least.
[00:10:22] So what you can do is you can do screen-ls, and it will show you all the screens that you have.
[00:10:32] and then you can reconnect uh to that screen by doing screen uh i don't remember the screen
[00:10:39] command i'm gonna have to look it up i use because i know the tmux window uh what is it is it dash r
[00:10:44] guys is it dash r i think it's reattached yep that's it um so now i can do ctrl a w and there
[00:10:51] you see all of my stuff it's still there and and my top is even running still still the same same
[00:10:58] exact process. The process has never stopped running. Now if I want to, if I
[00:11:03] know I'm going to leave and I don't want to just close my window, I can actually
[00:11:06] forcibly detach with a control a d and that detaches from the session. So screen
[00:11:12] -ls. Okay, so you can see I've got a running session. It's a good idea to do
[00:11:17] that no matter what. If you do screen, I think it's -x, I think that will
[00:11:21] automatically connect to the last available screen. That's another one you
[00:11:25] can do. So you can read about screen and all its specifics, but I just kind of want to overview for
[00:11:30] you of how it works. And the reason I'm telling you about screen first is because this is going to
[00:11:35] directly affect how you configure TMUX, and you'll understand why now. So control AD, I'm going to
[00:11:43] disconnect that. Actually, I think I'm probably just going to close down all those screens. There
[00:11:47] is one other advantage of screen that I cannot demonstrate without being on a multi-user system,
[00:11:52] but if more than one person is logged into the same account and they connect to the same screen
[00:11:57] session they literally share a keyboard it's the same they can type the other person can backspace
[00:12:03] it out and so if you're doing any pair programming of that kind or if you're doing any root cause
[00:12:08] analysis or any you know hacking of any kind all of those things can be shared directly or even
[00:12:14] education i've used this a lot for education because i've allowed someone to type something
[00:12:19] and then told them over the phone or over Discord, hey, this is what you need to type.
[00:12:22] So that's a third kind of way to use screen and or tmux.
[00:12:28] But the two primary reasons to use screen and tmux are to manage different windows and real estate
[00:12:34] and to provide a connection that's still going to be running.
[00:12:39] So one practical application of that, by the way, is to run a Minecraft server.
[00:12:43] So Minecraft server, I get this a lot because I deal with a lot of people who like that.
[00:12:48] And Minecraft servers are fundamentally unable to handle, you know, they have a terminal and all that stuff.
[00:12:55] But when they're running from a Linux system or a Unix system of any kind, they don't have a very intelligent terminal.
[00:13:01] So what you have to do is you run screen or Tmux first, and then you start up your Minecraft.
[00:13:08] And then when you want to come back to it, you reconnect to it.
[00:13:10] If you start Minecraft up and you disconnect, you know, you lose it, right?
[00:13:16] And because Minecraft is not a truly integrated server, like a web server or mail server or something like that,
[00:13:22] that's really the preferred way to do it, as opposed to making a full-blown server out of it.
[00:13:28] Okay, so let's move on to Tmux.
[00:13:31] So let me first kill all of my screen processes.
[00:13:34] I'm going to start up screen.
[00:13:36] Dash X, by the way, what happens if I start screen without a Dash X?
[00:13:39] I start up a new session, right?
[00:13:40] This is a really common problem I see all the time.
[00:13:43] people forget to do dash x or dash r and so then they end up with this like where's my session it's
[00:13:49] not there it actually is there now you have two sessions right so i'm going to just do screen dash
[00:13:55] x and to pick up the last session it's like see the screen screen is actually a little dumber than
[00:14:00] tmux it's like i don't know which one you want dude which one do you want to connect to so it's
[00:14:04] like okay so let's do dash r and then we'll do let's see pts pid i'm going to go ahead and copy
[00:14:11] and paste this. I'm going to cheat. You couldn't do that on the old terminals, but so now here's my
[00:14:16] thing, and I'm going to cancel this. I'm going to exit, and I'm going to exit this. I'm going to exit
[00:14:21] here, and now screen is completely and totally terminated. If you haven't noticed, screen doesn't
[00:14:26] give you much indication that you're using it, so you have to kind of check whether you're using it
[00:14:31] or not, and I actually like that. It doesn't get in your way. As far as you know, it's just another
[00:14:36] screen, just another terminal, and that you're going to see is a significant difference from the
[00:14:40] default tmux settings. Okay, so let's move to tmux now. When you're running tmux, you
[00:14:48] have a similar situation. I have a little bit of a problem here because I have configured
[00:14:55] my tmux already, so I'm actually going to break my tmux for a second in order to just
[00:15:01] the default. Let's see, I don't know what it's even called, tmux2goodtmux.com.
[00:15:13] Alright, so by doing that I have broken my tmux configuration. There is a screen
[00:15:20] configuration but I've never seen it used and it really doesn't make sense to
[00:15:25] do anything with screen in terms of configuring it because screen is so
[00:15:30] Universal. Scream does also have some ancient, they probably fixed them all by
[00:15:35] now, but it didn't have some ancient systems situations where it might mess
[00:15:39] up memory or stuff. And so TMUX came along. TMUX is a great project. We should
[00:15:45] probably spend a little time talking about where to get it. For the most part
[00:15:49] you just do sudo apt install TMUX, but these days it's on everything. I'm just
[00:15:53] going to do a quick search on DuckDuckGo for TMUX just to see what's out there.
[00:15:57] so tmux is a multiplexer for unix like operating systems so tmux is basically the descendant of
[00:16:04] screen but there's some pretty significant design problems that the tmux team made that i
[00:16:10] i go back and forth between hating and loving okay so for the most part when tmux came to be
[00:16:18] tmux offers brings two new things to the table one of them is that it allows you to split the screen
[00:16:24] And when you split the screen, you can change, you know, it's designed for screens that are a little bit bigger than our 80, you know, our standard screen.
[00:16:33] So let's make a bigger screen here, and let's examine the value proposition of tmux.
[00:16:38] So if I run tmux, which now should be the default, I can just do tmux, and I don't get it.
[00:16:45] Wait, I think I might still be using my config.
[00:16:48] Let me just check.
[00:16:50] Yeah, I'm still using the, I don't think I've successfully failed to not use mine.
[00:16:58] So I'm just going to finish this video and tell you how to use Tmux by using it the way I have configured it rather than telling you how to use the default.
[00:17:08] So I'll jump right into a description of why I am choosing to use the Tmux configuration that I do use.
[00:17:15] So, where did my tmux configure, what did I rename it, oh goodtmux.com, tmux.com.
[00:17:28] So the reason that I have configured my tmux this way, and you can get, just let me show
[00:17:34] you right away, I've showed this in other videos, but right now it's currently in GitHub,
[00:17:39] it may move to GitLab, but right now under my config, which is github.com/rwxrob/config,
[00:17:48] you can go find my tmux.conf, it's the only file you need.
[00:17:53] And I suggest creating symbolic link from your home directory, which is where it will
[00:17:57] be picked up automatically, and putting it there.
[00:18:05] This one, it does have a lot of instructions in it.
[00:18:10] This is not original in it by any sense.
[00:18:14] This is a configuration that I found about six years ago and have tweaked that made Tmux
[00:18:21] behave like screen.
[00:18:23] And you might ask, well, why would you do that?
[00:18:26] Why would you want to change the defaults on Tmux?
[00:18:30] And that is a really, really interesting question because there's actually strong arguments
[00:18:37] both ways, right?
[00:18:40] If you change Tmux to behave like Screen, then the muscle memory that you've developed for
[00:18:45] using Screen carries over to Tmux.
[00:18:49] So that's the number one reason that I do it.
[00:18:51] So that means that I have, we'll talk about splitting pains and stuff, but it means that
[00:18:56] up, down, left, right. I mean, most importantly, the key for, they call it the prefix key is not
[00:19:04] control B, which is the default. I've changed mine to be control A. And that's a pretty big deal.
[00:19:11] It might be controversial, but a lot of people do that. And the reason they do it is because
[00:19:16] they've been using screen their whole life, or they expect that they will only have access to
[00:19:20] screen on, you know, hundreds of systems when they need it. So this is a
[00:19:25] common way to get around that problem. And then, you know, I've done some other
[00:19:31] binding where control AA does the same thing in TMUX that it did in screen. So
[00:19:35] the long and short of it is this configuration is compatible with
[00:19:42] screen. So screen and TMUX are the same. Everything you do on screen for
[00:19:47] the most part is the same thing in tmux and then anything that's new in tmux I've added other more
[00:19:56] intuitive bindings for example I don't even remember what it is to split a pane in half but
[00:20:03] we're about to see this so I use this I use a bar to split I use a slash to split I use a dash
[00:20:12] which reminds me of a line to split horizontally.
[00:20:15] And I have moved my navigation to use the VI keys.
[00:20:19] So my VI keys are used to both navigate between panes
[00:20:24] and to move a pane, to resize a pane.
[00:20:28] And I'll demonstrate that now.
[00:20:30] And then I, of course, I have no arrow keys.
[00:20:32] I've disabled the arrow keys
[00:20:35] because I don't like allowing myself to be,
[00:20:38] and I work with young people
[00:20:39] that I don't want to pick up the habit
[00:20:41] of using arrow keys because you don't have arrow keys 90% of the time when you're on a system that
[00:20:46] goes for vi as well but that's a different video so i will go back to alacrity and here we have our
[00:20:51] tmux session running our config my configuration of tmux running it's probably good we're doing
[00:20:56] this because i don't even know the default tmux keys anymore i couldn't even tell you other than
[00:21:00] the prefixes um ctrl b so when i split the screen i can do ctrl a and the pipe key or the slash key
[00:21:10] which is right above the return key on my keyboard and that that mnemonic of
[00:21:16] being an up and down line helps me to remember that that's the split it also
[00:21:22] helps my you know nine-year-olds that are learning how to use tmux to remember
[00:21:26] it as well if I want to split one of these in half you know vertically I
[00:21:31] suppose then I do ctrl a and then dash or underscore and there are a number of
[00:21:38] of other things you can do here. Tmux has added quite a bit, but the fundamental addition of Tmux
[00:21:44] to screen is the fact that you have panes. The panes are much more complicated there. I've also
[00:21:49] bound Ctrl-A-W, which we used in screen earlier, to show you what we have. So this shows you all of
[00:21:56] the different Tmux sessions I have running on the system, and I can switch between the windows, but
[00:22:00] now instead of it just being switching between windows, it's switching between sets of panes.
[00:22:06] So, in this case, I have a set of three panes, and there's all sorts of extra fun things you can do.
[00:22:12] So, you can do Ctrl-A-T to show the current time, you can do Ctrl-A-Q to show you what size, let me do that again, it shows you where you are, you can actually swap things out.
[00:22:23] You can script all of these things, too, and you can tell what size your panes are.
[00:22:29] To resize the pane is, for me, is Ctrl+I and then Ctrl+JJJ, that goes down, Ctrl+A, Ctrl+CCCC, or KKK, Ctrl+A, KKKKK, Ctrl+A, HHH, HH, Ctrl+A, LLL, whoops, Ctrl+A, you have to hold Ctrl down, LLLLL, now, and to navigate between the two instead of holding Ctrl down,
[00:22:51] I just do ctrl a h ctrl a l ctrl a let go k ctrl a let go j ctrl a let go h so you can quickly
[00:23:03] navigate around and you can pop off you know as many as you want you can just keep going all the
[00:23:07] way and you can have a lot of fun with this I mean you can make a little time thing down here
[00:23:12] you can maybe do team matrix over here you know you can have all kinds of interesting things you
[00:23:19] You can, like, I don't know, you can make, like, you can ask your, all sorts of things.
[00:23:23] So, as you can imagine, you can really make strong, you can take, and by the way, remember
[00:23:28] that thing with screen where you could add another window?
[00:23:31] We still have that.
[00:23:32] So, if that, if that kind of screen real estate isn't good enough for you, you can still do
[00:23:36] control A, um, C to create a screen just like screen.
[00:23:41] And now I have this one, right?
[00:23:43] And it's a brand new one.
[00:23:45] So if I do Ctrl-A-A, just like screen, it goes back to my other pane set, it toggles back and forth, and type exit.
[00:23:51] You can zoom in on the pane, Ctrl-A-Z, and it zooms in, and then I can do Ctrl-A-Z again.
[00:23:59] I don't recommend that, however, if you want to separate a pane out into its own window, that's Ctrl-A exclamation point,
[00:24:07] and that will take it out, and now it's its own window, so I can go back and forth.
[00:24:12] Usually that's what you want to do, by the way.
[00:24:14] I've learned just through sad experience that most of the time when I want when I think that I want to zoom what I really want to do is have a new pain because I get over here and I forget that I'm in a zoomed in pain and then I try to split and then I get that it splits it and it goes oh yeah yeah yeah okay I was just zoomed so there's a difference between zooming and there's a difference between whether you're doing how come my status bar is not the default.
[00:24:44] My status bar is not the default because I have changed all of my defaults to use tmux.conf.
[00:24:52] So as I mentioned earlier, I'm using my own tmux.conf which also turns off the status bar.
[00:24:57] I am not a fan of the status bar. Again, I want it to behave just like screen.
[00:25:02] And I can pull up anything that I could possibly dream of looking at from just looking at Ctrl+AW.
[00:25:10] I don't need a status bar. A status bar is a distraction to me and it's unnecessary.
[00:25:16] So a lot of people disagree with that, but that's why I don't have a status bar here.
[00:25:21] But this is covered pretty much in a whirlwind fashion.
[00:25:26] What the difference between TMUX is and what the difference between a screen is.
[00:25:31] If you haven't noticed, I prefer this over multiple terminals because of multiple reasons.
[00:25:38] Number one, I can just detach from it, go and do it remotely, so by reducing the ways
[00:25:46] that I manage my real estate on my terminal to one common way, I can use that wherever
[00:25:53] I am.
[00:25:54] So a lot of people spend a lot of time configuring their desktop manager or their window manager,
[00:26:00] and they've got these really great hotkeys, and they move everything around, and I find
[00:26:05] that a waste of time because I can train myself to use TMUX effectively and as long as it's
[00:26:14] screen compatible, if I'm on another system, on another terminal someplace, I can use screen.
[00:26:19] And when I'm using screen over there, if they don't have screen, I can copy TMUX over.
[00:26:24] Unfortunately, I do have to copy my TMUX configure. I'm totally lost. And that's a big argument
[00:26:30] against customizing your TMUX in the way I have.
[00:26:33] You know, purists might argue that using TMUX as defaults is the best way.
[00:26:38] I use TMUX like other people might use Emacs or any other IDEs.
[00:26:45] Therefore, and because it's going with screen, if I'm on a remote system,
[00:26:49] I depend more fully on screen being the same over everywhere it is.
[00:26:54] And so I've deliberately not customized my screen, which you can anyway.
[00:26:57] but I haven't customized my use of screens so that if I'm on a remote system,
[00:27:01] I can at least have the base functionality there.
[00:27:04] And I allow myself the liberty of using Tmux the way I want to configure it in my particular case.
[00:27:12] And so if you like the status bar at the bottom of your Tmux, I'm not arguing against that.
[00:27:16] I'm just saying that that's just not my thing.
[00:27:19] So, TMUX is actually part of four, I believe, critical command line tools,
[00:27:26] terminal tools that make up the terminal master suite, I call it.
[00:27:31] VI, for me, TMUX, Bash, and Lynx.
[00:27:37] And I've done another video on why Lynx is the best web browser, it's how fast it is.
[00:27:42] When you combine those four items together, you have, I believe,
[00:27:47] the most powerful IDE in the universe, and it uses nothing but your terminal. And so when you
[00:27:53] combine those, you have to combine them properly, though. And when you combine them, then value
[00:27:58] propositions of things like Emacs, you know, kind of fade away. And value propositions of things
[00:28:04] like NeoVim, which allow multiple panes, also fade away. I would rather have multiple single
[00:28:09] panes running Vim without needing panes through NeoVim. So my way of managing real estate is
[00:28:16] universal as opposed to not having NeoVim on any given target system. So I
[00:28:21] would rather build a dependency on the tools that I know are going to be on the
[00:28:25] system. Because while I want to have an IDE that's powerful on my local
[00:28:31] system that's terminal based, I also want the ability to get on any system
[00:28:35] anytime and be completely functional, whether I break into that system or I'm
[00:28:40] being paid to administer it. So this is my justification for how I've
[00:28:45] configured Tmux. Just as a reminder, we've talked about, we went into this
[00:28:50] talking about what a multiplexer is and then we went ahead and I showed you
[00:28:56] how to use screen and where it came from and how it's used to manage both screen
[00:29:01] real estate, Windows, and it's also used to keep a connection up, a persistent
[00:29:06] connection. And then we went forward and we talked about how Tmux is added on to
[00:29:11] that by being able to split that real estate even further into multiple panes, even though
[00:29:16] it also has multiple windows.
[00:29:18] And then we've talked about how to integrate that into your development environment and
[00:29:22] a little bit about why you might change the defaults.
[00:29:25] The source, once again, as I end the video here, is github.com/rwx/rob/config.
[00:29:32] And if you look in there, you will find my tmux.conf.
[00:29:35] All you need to do to get that to work is to put that tmux.conf file in your home directory
[00:29:41] here. I'll list mine here now. And /.tmux.conf. And there is mine. Oops, dash L. And I'm going
[00:29:53] to use, yeah. Okay. As you can see, my tmux is a symbolic link that points to the tmux
[00:29:59] in one of my GitHub repos that I manage this way. And I strongly suggest that you manage
[00:30:05] your own configuration files or .files that way so that you don't lose them after you've
[00:30:10] configured them. All right, I hope this has been somewhat helpful and you can
[00:30:16] make sense of it. There's a lot of assumed sort of Linux knowledge going on
[00:30:20] there, so if you need some help you can look at the other videos or you can come
[00:30:23] check with our little community over on rwxrob. And I'm going to go ahead and
[00:30:29] open up the chat now. So let me bring that back. I might have to read back for
[00:30:35] quite a bit, but I'm going to ask us to answer some specific questions here, see
[00:30:39] far back I have to go. All right. Node, more of it stuff. This is essentially what I want
[00:30:52] to set up. Being able to have my dev environment on a remote machine that is always running
[00:30:55] so I can just attach, detach from any of my machines when I want without losing state
[00:31:00] and I power down and close terminals. MTem, that is exactly, exactly why I do this. It's
[00:31:07] exactly why I do it. It's also why I maintain my entire configuration in a
[00:31:12] single file in a git repo so I can run curl, pull the thing down onto any remote
[00:31:16] system, and be instantly back where I need to be, assuming the applications I
[00:31:20] use are on there, namely Vim, you know, tmux, bash course, and links, which is a
[00:31:28] harder one to get installed, but usually I can get away with doing my
[00:31:32] searches and stuff with links on a local system. Shared bindings are very
[00:31:37] useful and can't avoid conflict. This is why most programs share bindings with Vim, right?
[00:31:42] And that's why I have configured my Tmonks to use Vim bindings. My fingers know Vim. My links
[00:31:50] is configured to Vim. My bash history is configured to Vim. I would argue very strongly that the most
[00:31:56] important reason for you to use Vim is because of all the Vim bindings that are built into
[00:32:02] everything else. Every other tool has Vim bindings. And Vim bindings were created at a time when there
[00:32:10] were no mice, but that doesn't matter. It still makes you a thousand times more efficient because
[00:32:15] there's much less travel for your hand to go elsewhere for different things. So this is very
[00:32:19] useful. Thank you. If you can't remember that, just what is this? I'm a little bit afraid to
[00:32:26] click on it. I'm going to go ahead and do that though. Let's see if it comes up. What
[00:32:32] is this symptom? Am I going to be sad? I clicked on it twice so we might get two. We're just
[00:32:44] waiting for this to come up. Tmux cheat sheet. Tmux A. Oh I see. That's nice. Let's bookmark
[00:32:53] that for the crowd. Okay, so MTM has shared with us a link he's found to TMUX Shortcuts and
[00:33:00] Cheat Sheet. Now, we just scratched the surface of TMUX. TMUX has an immense amount of things
[00:33:07] that can be customized, and that's one of the best parts of it. But it does make it very hard
[00:33:14] to learn even the basics. Like, whenever I run TMUX, it's probably really important that you
[00:33:19] understand this, I use a Tmux space A, and what A does is that reconnects to the last thing. I forgot
[00:33:25] to mention that, but that's important. After you create a Tmux session the first time, you should
[00:33:30] always use Tmux A after that, and that will force it to find and connect to the last session that
[00:33:35] was available. There's other ways to connect to different numbers. There you go, A number. Tmux
[00:33:41] LS is the same as screen LS, or dash LS. It shows you all the sessions. You can kill sessions and
[00:33:46] blah, blah, blah. I don't want to bog everybody down with all the stuff you can do, but there
[00:33:52] is a lot that you can do. Some of these pain splitting things here are not relevant to
[00:33:57] me because these are the defaults. So if you want to understand the defaults, here's a
[00:34:02] good link for that. I've never learned the defaults because the first moment I learned
[00:34:06] TMUX, I noticed that the keys were different than the screen and I was like, this is ridiculous,
[00:34:10] I'm not doing this. And I immediately found the other system administrators who had created
[00:34:15] configuration files that were based on on screen and i have never looked back so i would actually
[00:34:23] completely be lost but i'm not afraid because i know that on those systems screen is also there
[00:34:29] so i always have screen as a backup people who use tmux with the default bindings do not know
[00:34:34] how to use screen so if they get on a remote system and all it has a screen they're done
[00:34:40] they can't do anything i mean they'd have to go back and read all the commands for it that's
[00:34:45] also a reason not to use the arrow keys and things like that in vim that's the reason to keep your
[00:34:49] your muscle memory um you know consistent and ubiquitous all right so um what else we got here
[00:34:55] how come my status bar isn't the default because i overrode it and i turned it off that's that's
[00:35:03] less of a thing though i'd be if somebody wanted that they could keep it i don't like giving up a
[00:35:07] full line to status stuff i'm never gonna look at um m2m oh i thought you reverted back to the
[00:35:14] the default. I tried actually. I tried to refer it and I failed. And then I went ahead and for some
[00:35:20] reason it didn't pick up. I don't know why. And when it didn't, I went ahead and just showed you
[00:35:24] my configuration. And I would have probably just flailed around not knowing what to do without this
[00:35:28] cheat sheet you provided. So that's good. I'd like to shut off my status bar, but I also like having
[00:35:34] a visual cue of how many windows I have open. That's fine. And just to give you, I mentioned
[00:35:39] this already but my way of doing that is this i i do control aw and i i like when i want to see
[00:35:45] windows i want to see all the windows you know i don't want like some little like little blurb
[00:35:50] constantly bothering me at the bottom of the screen when i want to know about windows i want
[00:35:54] all the windows i want to do control aw and see them all this uh that way that kind of thinking
[00:35:59] also applies to what i think about intellisense that's when you're using an editor and it it's
[00:36:04] constantly popping up help about what you can tab and get. I absolutely hate that because if I want
[00:36:11] to look something up, I want to look it up. Not like, and I want to get examples and everything.
[00:36:15] I don't want to get constantly prompted and it's super annoying to me. And not just me, I know a lot
[00:36:20] of other veteran developers and systems who absolutely detest any form of tab completion or
[00:36:24] IntelliSense other than the command line bash completion, of course. So, you know, it's actually
[00:36:30] faster to look stuff up using links but that's another video um all right so i like putting
[00:36:38] system information in the status bar yep okay i like having ctrl a on my local tmux and uh and
[00:36:46] having the default ctrl b uh on the remove on the remote servers with the green status bar
[00:36:52] especially useful when i ssh and you know i'm glad casey brought that point up that is the one
[00:36:57] pain point that I regularly have. Okay. So if you, if you do what I'm doing and you get on a remote
[00:37:05] system, if you, if you get on the remote system and it has TMUX, it's probably a good thing that
[00:37:12] it's not using your bindings because if it were, you would, your bindings will get stolen. So it's
[00:37:19] this whole screen within a screen situation or TMUX within a TMUX situation. And I don't know
[00:37:25] how many times I've been burned by that.
[00:37:27] I'm running Tmux locally on my computer to do my development,
[00:37:29] and I connect to another system, and I need multiple panes,
[00:37:32] and it's a remote system, so it lets me pull up another Tmux over there.
[00:37:35] Now when I do Ctrl-A whatever, who gets it?
[00:37:38] The remote system? Local system?
[00:37:41] Well, the answer is the local system gets it,
[00:37:44] and that might not be what you're expecting.
[00:37:45] And so there's two ways to get around that.
[00:37:48] To do what Kieser says, which is, you know,
[00:37:51] go ahead and use the default bindings on the remote system,
[00:37:55] which is probably fair to say is going to be the way it's going to be
[00:37:58] because you're not going to have customized a remote system.
[00:38:00] That would mean it would make sense for you to learn the default bindings
[00:38:05] for TMUX as well as your personal bindings for TMUX locally.
[00:38:13] That's one way to do it.
[00:38:15] Another way to do it would be to not use TMUX remotely.
[00:38:17] Use screen remotely.
[00:38:18] nine times out of 10, when I'm connected to a remote system, I do not plan on splitting the
[00:38:24] pain on that system. So I'm not going to be using the real estate. I'm going to just use screen to
[00:38:29] get multiple windows and that's it. Now that's still a problem because I bound control A. So now
[00:38:36] the control A is gobbled up by my local T-Mux and it never makes it through to the remote screen.
[00:38:40] So that is a problem. In fact, that's a pretty solid argument against the way I do it.
[00:38:47] The third way to work around it is that I maintain two different terminals.
[00:38:52] And so that's the one time when I might have more than one terminal.
[00:38:55] I would have like Alacrity running and then I would have my regular session.
[00:39:00] And to tell you the truth, I like to do that anyway because I like to be very clearly mentally distinguished between my local development environment and my remote system.
[00:39:12] And I have shut down, I'm not exaggerating, I'm a little embarrassed to say it.
[00:39:17] I have shut down corporate mail servers thinking I was turning my laptop off for the night.
[00:39:21] Shut down dash R and out.
[00:39:22] Why isn't my laptop going off?
[00:39:24] I've done that.
[00:39:24] I did that once.
[00:39:25] And, you know, we had to call up Ops and Boulder and have them restart it.
[00:39:28] Yeah.
[00:39:29] So, so I, you know, obviously the way to round that you pay very, very close attention to
[00:39:35] your prompts, right?
[00:39:36] Because all your prompts look the same in command line world.
[00:39:39] And so the system that I'm lurking on locally is the one that I'm all pained up and it's
[00:39:44] all Tmuxed up.
[00:39:45] And so I like to have a very distinct separate terminal for any remote work because unless I'm pulling content down, then I'm clearly doing a context switch.
[00:39:58] So I'm doing control tab to go between my two systems and I'm not at risk of doing that kind of screw up.
[00:40:06] I actually do that same thing on stream.
[00:40:09] So I will have a terminal that is sometimes even a different application.
[00:40:16] In my case, GNOME terminal.
[00:40:17] And I'll use that transparently or whatever on stream.
[00:40:21] And then I'll have another terminal, an Alacrity terminal or something.
[00:40:24] And that will be where I do my private stuff where I'm working with schedules for my students and stuff.
[00:40:30] And that way I have that separation.
[00:40:32] And that's just over the years I've just come to depend on that as kind of a safety net to not make that kind of mistake.
[00:40:39] Because, you know, I work with thousands of systems.
[00:40:41] And so on any given day, I could be connected to any system.
[00:40:44] And a lot of times the systems were in the Fortune 500.
[00:40:47] And so, you know, if I were to do something like that, you know, it could have been much more serious.
[00:40:53] And so, you know, as a professional, I just find it safer to have that separation.
[00:40:58] But that's, you know, in the worst case scenario, somebody has my same bindings on a remote system.
[00:41:04] Well, you know, my Tmux would gobble it up and it would save me from doing something that would remind me that I'm on my local system.
[00:41:10] So I'm okay with that, but it's a solid argument against doing what I'm doing to say, and to just use the default bindings.
[00:41:17] But if you use the default bindings, it doesn't matter, because if you use the default bindings for Tmux and now you're connected to a remote system, how is that any different?
[00:41:27] The remote system has now gobbled up Control-A and Control-B, right?
[00:41:31] So now you're using a local system with control B and a remote system with control B.
[00:41:35] So either way, you'll have the problem.
[00:41:38] At least if you set up one differently in your personal config from the default, like I've done,
[00:41:44] at least you can see that difference somewhat.
[00:41:49] And frankly, that might make it safer for you to use your local TMUX sessions
[00:41:56] to connect to remote systems rather than firing up a full separate terminal for me.
[00:42:01] But I think it's important to remember to take stock of the fact that I'm talking about
[00:42:05] just opening up one extra terminal, not 10.
[00:42:09] And I've seen admins and people, in fact, I've seen streamers who fire up multiple terminals
[00:42:16] and they're talking about the best desktop managers and they're debating about which
[00:42:21] one deals with terminals the best and has managed like six or seven terminals all at
[00:42:26] the same time.
[00:42:26] And I'm just shaking my head.
[00:42:27] I'm like, guys, no.
[00:42:29] it's like, it's so much easier with T-Monks, because not only is it wicked fast, I mean,
[00:42:35] the time of, the type of speed, I'm sorry, hey guys,
[00:42:39] all right, so, so, I'll just wrap up here, so, um, I was just gonna say that, you know, it's,
[00:42:56] You saw how fast it is, right?
[00:42:58] You saw how fast it is to split those with T-Mucks.
[00:43:01] I mean, there's really no comparison.
[00:43:04] Oh, I think I just lost my stream.
[00:43:05] I did.
[00:43:07] So, actually, here we go.
[00:43:11] So, let me go back here.
[00:43:14] So, you've seen how fast it is to just split the stream.
[00:43:18] You know, the amount of time it takes to split a pane
[00:43:22] is way faster than it takes to fire up a new terminal.
[00:43:26] I mean, it's like ridiculously faster.
[00:43:30] And so that's objectively better
[00:43:33] than having multiple terminals.
[00:43:34] And that's all I'm going to say about that.
[00:43:37] So a lot of people disagree with me.
[00:43:39] They have to have, you know,
[00:43:40] different terminals with different whatever.
[00:43:41] Lots and lots of Neovim people like,
[00:43:43] oh, Neovim lets you have multiple panes
[00:43:46] or multiple terminals.
[00:43:46] Like, okay, why would I ever do that?
[00:43:49] I mean, I can open up a new pane
[00:43:50] and open a brand new version of VI
[00:43:52] in less than two seconds
[00:43:54] so anyway
[00:43:56] and not to mention the fact
[00:43:58] that when you get all those hotkeys down
[00:43:59] for your NeoVim
[00:44:00] none of that's going to go with you
[00:44:02] to another machine
[00:44:03] whereas if you have T-Monks
[00:44:05] or screen on another machine
[00:44:07] all those skills transfer
[00:44:08] so
