# Q: How do I setup lynx on Windows?

Explains that using Lynx on Windows 10 starts with getting Linux, then installing Lynx with a package manager, and suggests w3m as an easier option for beginners. Walks through a custom Lynx wrapper script and configuration files from a dotfiles repository. Shows how a text browser supports fast research through keyboard navigation, search, bookmarks, and opening pages in a graphical browser when needed.

1.  Windows  is not Linux ;)
2.  Get Linux on Windows 10
3.  Install lynx with package manager (apt install lynx-common)
4.  You may actually prefer w3m as a beginner (better defaults)
5.  lynx is virtually unusable with default config
6.  Find someone else's config and use it
7.  Not an intuitive configuration setup
8.  Originally design for multi-user
9.  Complicated, but worth it (or just use w3m)
10. Be patient
11. Do not confuse with links (which is horrible)
12. It's not about the graphics
13. It's about rapid scanning in visually consistent way
14. Massive in reduction in cognitive browsing overhead
15. Just use , when you want to open in GUI browser

Related:

-   https://github.com/rwxrob/dot
-   "rob reads the Interwebz like the lady in fifth element" (vmttmv)
-   "I use lynx btw (should be a t-shirt)" (vmttmv)



[ZETID:20211024150501]
https://github.com/rwxrob/zet/tree/main/20211024150501

Chapters:
0:00 What Lynx is and Windows 10 requirements
2:14 Installing Lynx and comparing it with w3m
5:49 Why the default Lynx config frustrates
10:01 Lynx wrapper script and user agent
17:01 Exploring lynx.cfg and color styles
20:28 Trying the setup and one-handed browsing
24:51 Speed, tracking, and graphical browser fallback
27:23 Symlinked configs and Linux customization
31:35 Other text browsers and rapid scanning
34:33 Search-centric navigation for faster research
37:43 Saving bookmarks and pasting into Vim
39:48 Opening GUI pages and finding documentation
41:59 Broken HTML and JavaScript-dependent sites

`#lynx #linux #terminal #w3m #windows10 #dotfiles #commandline #bash #vim`

## Category

Science & Technology

## Transcription

[00:00:00] coming in here. How do I set up links on what is 10? So first of all, what is links? Links
[00:00:05] is the thing that I've been using. Every time I do a search on the command line, what is
[00:00:10] links? You can see it pulls up this text based thing, and you can go find stuff in and end
[00:00:18] such. It's like really, really fast tool for really any kind of research. And if you want
[00:00:24] to actually add open for some reason, if you like, here we go. Links the mammal. If we
[00:00:30] go look at the mammal, you might look at the actual web page, you just hit comma, and that
[00:00:35] will open up the web browser for you. It will open in the current web browser. It's really
[00:00:40] great. And I don't want to spend time talking about how to use links right now. The question
[00:00:45] is about how to use it on Windows 10 specifically. And I'm going to stick with that answer so
[00:00:50] I can give you a quick answer. So first of all, Windows 10 does not support Linux. And
[00:00:56] although it's probably it's very possible that it's very possible that links might work,
[00:01:05] but Windows 10 is not Linux. So you can't run it unless you have Linux. So the first
[00:01:13] thing you're going to have to do is install wsl2. I'll put this way. You got to get Linux
[00:01:20] on Windows 10. And there's many ways to do that. I've actually done another series of
[00:01:27] videos out there somewhere. You can go find about how to run links and how to run Windows
[00:01:35] 10. So in fact, I think I'm going to make a different video about that because it's so
[00:01:41] important to get Linux on Windows 10. So why don't you just go look for that other video.
[00:01:46] But the answer is you've got to get Linux first. You can't just run it on Windows 10.
[00:01:49] As far as I know, as far as I know, it's an ancient, it's an ancient links is an ancient
[00:01:53] text based browser. It's been around since, you know, got 80s, late 80s, mid early 90s.
[00:01:59] And I still use it a lot. There's another one too that it's called W3M, which is probably
[00:02:04] better for beginners. And so, yeah, that's the answer. When you get it, then I'm just
[00:02:14] going to say it. So once you get Linux on there, then you just need to do the normal
[00:02:19] install of links. So just install links with package manager. I mean, you should know
[00:02:27] how to install the software at that point, right? So I think, let me see which package
[00:02:33] just belongs to TPKG dash capital as links. Now tell me what it belongs to. Okay. So links
[00:02:40] dash common looks like. So that means, you know, like if you would do, you know, if you're
[00:02:46] a W and based user, which you should be, you should not be using arch if you're a beginner.
[00:02:51] If you want to use arch fine, that's a different video. But you're not going to get a job with
[00:02:56] it. So it's fine. Enjoy it as I'm apt. Install links dash common. Once you get on there,
[00:03:07] that'll get it on the system. And then then you have to configure the thing. And to tell
[00:03:12] you the truth, this is why I recommend W3M. W3M is going to put a note here. You may actually
[00:03:20] prefer W3M as a beginner. Because why? Because better, it has better base defaults, better
[00:03:33] defaults. It has like, you know, better bindings, has been bindings and everything. So you actually
[00:03:38] like VM. They're very, very close to each other. Now I, I tend to tilt towards links
[00:03:44] because I know it and because I have a configuration that uses it. And I like how it, it's, let
[00:03:49] me show you. So why do you like links browser? So let me just say, so one of the advantages,
[00:04:00] you see how it, it, it puts some white space here. You see that? So that's why I like links
[00:04:05] better, just in case you're wondering. It seems to slightly better at, at formatting
[00:04:11] in a readable way. And the whole point of a text based browser scanning really quickly,
[00:04:14] right? So I mean, let's, let's try to do the same thing. Let's try, I can't do that search
[00:04:20] there. I'm probably trying to do a terminal. It's W3M. And then we can do trying to think
[00:04:29] how I would search with W3M. If you guys see, I might be able to fix it really quick here.
[00:04:38] Let me see. This is Knocked.Go. This is the doing thing to do in the searches, right? Oh,
[00:04:43] hey, wait, let's do this. Let's change. I don't know what this is going to do. Let's
[00:04:47] just try it. Let's change it to W3M to happens. Learn how to show script people telling you,
[00:04:52] telling you. Same exact question now using W3M. So here's W3M. A little bit different format,
[00:04:59] but you notice how I can use my arrow keys to navigate right out of the box. You can't
[00:05:04] do that with links. All right. And you can, you can like, you can, it's more intuitive.
[00:05:08] Like you could go right on a thing and you could just click, hey, you know, right, what
[00:05:12] is it? You can enter and it follows it. You know what I mean? To go back though is annoying.
[00:05:16] I like using the back arrow. You have to do something else. I don't know even what it
[00:05:20] is as a B. I don't fucking, I'm sorry, whoops, I swear. I don't know. I'm stuck. I can't
[00:05:28] exit links. But anyway, you might find it more intuitive. But I have to mention it because
[00:05:34] reasons, I don't even know how to quit it. Is it Q? Okay, it's Q. I do control C, control
[00:05:41] D. It's just Q. So let's put that back before I forget. Yeah. So anyway, that's something
[00:05:49] you can do. But so what I'm trying to get at is, is you really, links is pretty much virtually
[00:05:55] unusable with default configs. Okay. So I'm going to say, I just put that here. Links is
[00:06:07] virtually unusable without, without with the default config. Because it has like all this
[00:06:18] cookie stuff, it was made at a time when people really, really, why is every number one? Because
[00:06:24] it's marked down. So, so links is virtually unusable with default config. The reason for
[00:06:32] that is because, because it was made at a different time when people didn't like cookies, cookies
[00:06:37] were like the devil. And so, you know, approving sites that weren't compliant with, you know,
[00:06:43] security, it's like that. So they, it wasn't used. It just wasn't allowed kind of thing.
[00:06:47] So, so, so why, why do you care? Well, because it's actually really hard to use links, you
[00:06:56] know, in any use of mention, well, in fact, I'm trying to give you a, I probably don't
[00:07:00] want to do this, but let me try this. So, so I have a batch for C. And I don't want you
[00:07:04] feeling any shame doing this. But the answer is find, find someone else's config and use
[00:07:15] it. And this is, there's no shame in doing this. This has been a standard thing in the
[00:07:19] Unix community since dawn of time. You just, this is why people maintain a dot files repo
[00:07:25] on GitHub, usually, because they put all their customizations, configurations, these kind
[00:07:29] of things, by the way, you know, drive people like Linus does tech crazy, because there's,
[00:07:33] you know, there's so many options. But still people's dot files is kind of a mantra in
[00:07:38] the Unix in the Linux and Unix world. It doesn't sit well with mainstream computer users who
[00:07:44] will tell you dumb things like, Oh, why would anybody ever use a terminal? You know, it's
[00:07:49] 2021. You know, we've got actual graphics browsers now dummy. The entire community on
[00:07:58] Linus does tech was screaming at us the other night for that. Well, that's another story.
[00:08:06] And so still the dot files. And in my case, there's another, there's another frustration
[00:08:10] I have with links to so I kept saying w3m if you're a beginner, right? The other frustration
[00:08:14] I have with links for beginners is that it doesn't have it's, it's not, it's, it's not
[00:08:21] an intuitive configuration configuration set up. There's no JSON files, you know, not
[00:08:30] in two configuration set. And it was also was originally designed, was originally designed
[00:08:37] to be like for multi user systems. And I know, I know you guys don't know what that is,
[00:08:43] but some of you might has there is anybody in the university right now that that anybody
[00:08:50] at the university who might be using a single unique system for the whole school or something
[00:08:57] like that. Right. So I know that Pico CTF does this, you know, at Carnegie Mellon, which
[00:09:02] is famous for their security training, whatever. But, but yeah, so it's not, it's not, it's
[00:09:10] not an intuitively configured. So when you use it, you're like, well, why does it have
[00:09:14] this thing, you know, because because it was really designed to not allow people to do
[00:09:17] the customization. In fact, we did a project in the 90s to set up, you know, bus schedules
[00:09:22] in different teleport in Portland, Oregon. And people would log into a unique system with
[00:09:28] no password using telnet, which if you know, it's fun. And then it would run it, right?
[00:09:33] Yeah. So, so anyway, so when you knowing that it's going to be frustrating, right? I'm actually
[00:09:41] going to give you a direct link to my files here. I did another video on this too. So
[00:09:47] I don't remember how relevant the other videos are, but I have probably at least two other
[00:09:50] videos on, on, on YouTube, you could do a search for links on all my videos, some of
[00:09:55] them are really old, but they might, they might show you a little bit more about how
[00:09:58] to navigate it. So, so, but, but what I was going to try to get through you is the actual
[00:10:03] bash or C file. So again, it's in my dot files. So let's do that. Let's do, I'm trying to
[00:10:14] figure out how I can do it. I'll give us do that for you. Giver, you're done. So there's,
[00:10:20] this is a link to my dot files. And let's go ahead and do this. So we'll do this here.
[00:10:30] Oh, lots of good questions coming in. This is great. Thanks guys. Welcome. We'll get
[00:10:34] to my promise. So, so, so, so this is my dot files, but you know, there's lots of dot files
[00:10:40] out there. You might want to look around as other peoples. The dot file that you're specifically
[00:10:46] looking for. In my case, I have a script called links, and it's a little bit tricky
[00:10:55] because, and this is why I don't tell beginners how to use my links because it there's, you
[00:10:59] have to understand a lot of basic things about bash scripting in order to understand why
[00:11:03] I do this. So first of all, I keep all my dot files in a GitHub directory, right? My
[00:11:07] dot files directory. Secondly, I actually take over the links command with my own version
[00:11:12] of it. So it's kind of like, you know, a dream within a dream, kind of like, you know, like
[00:11:16] anything. So, and this is, this is my links. This is what actually gets run. And you have
[00:11:22] to know shell. This is a plain old positive shell. But what this does is it says it takes
[00:11:28] over the links path. It changes the user agent. And I can't tell you how important this is
[00:11:32] again, once again, w3m, if you're a beginner, if you're a beginner, and all of this like
[00:11:37] freaks you out and your eyes glaze over, try w3m first. And then when you get brave and
[00:11:41] you know how to shell script and link, I mean, you actually know Linux, maybe give it a shot,
[00:11:46] maybe give this a shot. This is a really great, tiny little, you know, scripting project.
[00:11:51] So you have to set the user agent. The user agent is the thing that is communicated from
[00:11:54] the web browser to the service to tell it how to draw and whether to draw and all that.
[00:12:01] And if you don't add this, things like dev.to, which is the site probably shouldn't really
[00:12:06] read a lot on. But Encore, Encore are actually still broken. But there's a number of sites
[00:12:11] that actually block links because they call it. And this is true. They call a hacker tool.
[00:12:19] Because you can actually download an entire website and do all these fancy things with
[00:12:25] it because links can be scripted. And it has always been. So it's kind of been categorized
[00:12:29] in the, you know, dangerous things category. So if you have to kind of tell it, Hey, I'm
[00:12:34] not really links. Actually, I'm Safari. This is me pretending to be a Mac. Because everybody
[00:12:40] knows Macs are very innocuous. You never get hurt by a Mac. Okay. But I put a little links
[00:12:53] here just to, you know, just to have my kind of an inside joke to all the people who actually
[00:12:57] know. Anyway, so what does the script do? This script says, if there if there's a links file
[00:13:03] in dot config links, which is following the desktop open desktop foundation standard for
[00:13:08] how you should manage your config files, one of the best things about new of them, by the
[00:13:11] way, I say a lot of bad things about new of them. But I really like the new of them started
[00:13:14] following this and putting stuff where they belong. There's a lot of Kubernetes projects
[00:13:18] that don't do that. So dot config links, it says, Hey, if I have a config file, go use
[00:13:25] it. And the way it uses it is says, okay, make this into an environment variable, export
[00:13:29] it. And this is where links gets a little bit weird and old, because it in order to be configured,
[00:13:35] you have to set an environment variable before you run the program. Now you can do that from
[00:13:40] a single command line, if you know what I'm talking about, you can you can set a commit,
[00:13:43] you can set an environment variable and then run the code with that environment variable
[00:13:46] instead of passing an argument. If all of that's totally Greek to you w3m or stick with a graphic
[00:13:51] browser for now, you're not a bad person, you're not stupid. It just just, you know, small
[00:13:56] moves, small moves. That's a quote, by the way. So we've been doing movies on ArtivexRob.tv.
[00:14:04] We've been doing fast movies. It's been fun. So if you want to do it, hey morning, battlefields,
[00:14:09] my bad about bills. So this is what this is. So this this this first configuration file right
[00:14:13] here is general configuration, when they do cookies and stuff like that, to auto accept them,
[00:14:19] etc, etc. And I can, I do think there's a video where I went through all of the configuration.
[00:14:25] I'm not going to do that in this video, right? Because it's pretty involved and I'll show you
[00:14:30] in a second. So right here, we have the config. This is links that has LSS. This is like the
[00:14:34] predecessor to CSS. This is this is setting all the styles for links. This is all your colors.
[00:14:40] This is where I actually, if you don't set the colors, you use default colors, you'll see they're
[00:14:44] not very pretty w3m. Again, better default colors for beginners. And so yeah, so that sets that.
[00:14:53] And then it says, Hey, do I have a binary links? Let me see if I do. And that's what this is.
[00:14:58] That's what X is. Does this exist? Does it fit not exist? How about that? If it doesn't exist,
[00:15:02] say, Hey, man, I cannot find the links binary. I don't know what you're talking about. And this
[00:15:06] was hard coded in here. I probably could have done it differently with like, like which links
[00:15:09] is like you can't actually do which links here, because it with what is it going to do? It's going
[00:15:13] to find my my script, right? So if you know about pathing, the executable pathing. And then we have
[00:15:19] an exec down here, why isn't an exec instead of just running the program? Well, the reason for that
[00:15:23] is because I want it to take over the the memory space and events of the current running pro script,
[00:15:31] in this case, program, that's what exec does. And you should always do that, by the way, if you are
[00:15:37] going to transfer, if your if your whole program is just setting another program up to run in any way,
[00:15:43] then you should always do an exec, because that will throw away the memory and and resources and
[00:15:49] stuff like that, of the previous one, and give them to the new program. So it takes over the name and
[00:15:53] identity and events and everything. If you don't do that, when you try to, when you're running links,
[00:15:57] you try to quit it or something like that, the control C or something, those events will never
[00:16:01] make it to it, because they're buried underneath it in a child process. So so this is this is the way
[00:16:08] to, uh, and then you set the user agent, that's the new thing I wrote to this is send all of the
[00:16:14] command line arguments. That's a standard way to pass all of the command line arguments of this
[00:16:19] script onto the next script. And that's that could probably get its own video. So, so again, this is
[00:16:25] this is my config. I'm briefly going to show you the actual configs, which are also stored in my,
[00:16:30] in my, my, my, my doc files. And again, if your eyes are glazing over w3m, right? So,
[00:16:37] or, you know, stick with your graphic browser, you know, there's other ways to do it. People
[00:16:41] tell me they can search just as quickly with their graphic browser. I disagree, but I had some
[00:16:46] pretty damn mouse video. I haven't seen him in a while. He does have a young child now. So he's
[00:16:51] kind of busy, but he's, he's regularly challenging me. Oh man, I can, I could browse this vest as
[00:16:54] you with my own text. My, my, my graphic browser. I find fine. Fine. I don't care. We're not going
[00:16:59] to fight about it. All right. So, but let me just show you what this file looks like. So, uh, hi,
[00:17:03] Z shell bunny. And, uh, we got lots of people joining in the chat this morning. Uh, all right. So,
[00:17:10] so here we go. We got, um, links.cfg. I mean, this file is so 1990s, even though it, look at it
[00:17:18] shows they've been having modern commits to it and stuff. It's not insecure, anything. But see,
[00:17:22] look, the default file is like an user local lib links.cfg. No. If you want to, actually,
[00:17:28] you can try to sim link or change the master configuration file. That's how I made this,
[00:17:33] is like copied it. And I didn't remove all the comments. It probably could. It probably,
[00:17:37] I probably could simplify this file one day. Maybe I'll do that. Just like remove all this
[00:17:41] extra crap in here. But this is the only place the configurations, uh, are configured. Yeah,
[00:17:46] we've been talking about that. You missed it. You're late. Z shows us, Z shell bunnies asking about
[00:17:50] W3M. We just covered it. Rewind. Be kind. Rewind. Um, we're going to, we're going to bring that
[00:17:59] slaying back. I tell you. All right. So items may be coming. It's out by putting out blah, blah.
[00:18:04] So anyway, if you actually want to understand and links, you, you kind of have to read this
[00:18:09] long ass file that has its own format and everything. Again, if you don't like doing that,
[00:18:14] W3M, right? So, um, but because it's a little bit harder to do, you can, it has included files
[00:18:20] and all kinds of stuff. Um, and, and I just set my defaults. That's my, that's my website,
[00:18:27] or the extra gg, at least the old one. I haven't updated it in a long time. I'm updating my
[00:18:31] Zodelcast, but not that in videos, but my, my website's kind of, eventually it's going to be
[00:18:36] the static generated copy of my, my, my Zodelcast in just case you want to do. So here we go. We
[00:18:43] got, uh, links help here. It sets the default help files. It says you can, you can put the default
[00:18:49] index file. That's the one it'll go to if you just open it with no arguments. Uh, this is a whirlwind
[00:18:54] tour here. I'm sorry. I'm trying to keep the video relatively short. Um, template files and
[00:18:59] shit. I mean, I don't do any of this. Um, but you might, you might, but it supports everything.
[00:19:06] It supports all this different. Oh wait, URL. Oh God.
[00:19:14] Ooh, local char set. Yeah, that's important. So this inherits the char set of your local computer.
[00:19:20] Um, links, I would not use lnks. So well, let's, let's talk about that at the end.
[00:19:26] Ask me that question again. If it gets curled up, I don't think it will, but so, uh, you know,
[00:19:32] read it, read it. You can read, right? I mean, I know you can. You just don't want to, but you
[00:19:37] have to, because it's Linux and Linux you read, you have to read people or TFM. So this is the
[00:19:43] craziest one. This, this, then they even has, them even has special rules for this because it's
[00:19:49] been around for so long. So it'll actually will show you the color based on what the color is,
[00:19:54] which is cool because you can kind of get a sense of how it's going to appear when links
[00:19:58] actually encounters that thing. Um, I, this is super important because some of the base colors
[00:20:03] are like completely unreadable, particularly like Wikipedia and other things like that. So you
[00:20:08] might want to come here and customize it. Now, if you would rather not spend any time at all
[00:20:12] screwing around with a configuration, just copy mine, just copy mine. So, uh, or a friends or
[00:20:19] someone else's who's got a cool one. It doesn't have to be mine. Um, so, you know, you know,
[00:20:24] sharing is caring in, in Linux. So, so here we go. This is, this is the file, right? Uh,
[00:20:34] it looks like it got copied there and it's not a symbolic link. Uh, and that's because I have a
[00:20:38] setup file. And you asked, and so I'm to answering the question, you might not like my answer, but
[00:20:43] this is my answer. I know it's longer than you wanted. Again, what, what's the answer if it's too
[00:20:48] long a complicated use? W3M by default and just be happy. Uh, the majority of my passion is sponsored
[00:20:55] by, uh, yeah. Um, well, we got, we got random people playing steam games on my Linux machine.
[00:21:03] Not on mine, but so I actually wrote a little read me here in my setup. New and approved. Now
[00:21:07] you can test it as a container. Oh, I forgot about this. I'm so glad I made a read me because
[00:21:14] I forgot. I totally forgot. If you want to try out my links config, just do docker run dot it
[00:21:20] dash dash RM artifacts, Rob slash links. You can actually try it and get used to using it.
[00:21:25] It does take my links is designed. Okay. Watch this. My links is optimized for V.I.
[00:21:31] and for a single hand browsing. And I know that sounds really crazy. Like, why would you ever
[00:21:35] browse with one hand with a text browser? Think about that for a second. Um,
[00:21:44] uh, why browse, uh, with links? Right. So the search, uh, my browser with links. So, you know,
[00:21:58] watch coffee. Coffee. I'm reading, I'm reading, I'm going back. I'm going down. I'm reading my
[00:22:09] has not even leaving home row. I'm reading, I'm reading, I'm reading, I'm reading,
[00:22:18] like, there's less stuff there. Let's go back. Go down here, browse links for website. Still reading.
[00:22:27] This has been a simulation of how to browse with one hand and read stuff while drinking your coffee.
[00:22:35] Yeah, it's definitely in the ASCII prom port category. I agree.
[00:22:42] Rom has, oh, I have. I love my computer mouse. Don't you say that? All right. Uh, where's the
[00:22:49] Docker link? You don't need a Docker link, you know. Uh, uh, no, here I'll show you. Uh,
[00:22:57] oh boy, my, my, my, my, my screen key died. I killed my screen key somehow.
[00:23:04] Oh boy, I, I've, I've failed on multiple levels. I've failed. My screen keys did. I don't know why.
[00:23:11] I, it died. I'll, I'll bring it back. So, uh, because links, because Linux, so you, you get the
[00:23:18] point, right? Um, so it's in my doc files. What I was trying to show you is that in my doc files,
[00:23:24] there is a links directory and it has my configurations in it. All right. So here's the,
[00:23:31] here's where if you go to get him robbed at the, uh, artifact shrub slash dot and then you can go,
[00:23:37] which is actually linked from my main page. If you forget it, um, they can't hit my mouse.
[00:23:44] Frank, the king of stale trolling dad jokes. Wonderful. That was wonderful. Uh, so the links
[00:23:52] is right here. If you get it, case, cats are command. Well, I mean, I love it. I want to make
[00:23:59] a t-shirt about it. Frank, you should make that t-shirt. So, um, so links is, uh, is a thing that
[00:24:05] is here and it has a read me and the read me has my doctor file in it. I don't know if it works.
[00:24:12] So you can just do Docker run. And this will actually just run a standard links. The other
[00:24:16] thing about this too, is you can actually, you can go into it and poke around without ruining
[00:24:21] your computer and, and look at stuff about how, you know, where things live. By the way,
[00:24:25] we're going to cover Docker when we talk about link on Linux on Windows. Yeah, we're going to,
[00:24:30] I'm going to answer another questions related to this question called how do I get Linux on Windows.
[00:24:33] In other words, how do I get links on Windows 10, which is a question. Yeah, it's the first answer,
[00:24:38] the answer that is get Linux and how do you get Linux on Windows 10. So there's kind of another
[00:24:43] question going on here. I'm going to get to that. So make sure you watch the show notes for that.
[00:24:46] If you want to link out or do that, uh, the shortest answer is actually not WCL 2 in my opinion.
[00:24:51] It's Docker. So, uh, and maybe the oldest web browser currently under active maintenance, but
[00:24:55] it still stands down the single best browser route research. Links does not even, uh, look at bloated
[00:25:01] image CSS JavaScript when loading and including tracking. There's no tracking. This is why I
[00:25:06] not, I'm not, I don't give a crap. Everybody's like, yeah, being tracked on Google. I'm like,
[00:25:11] I don't care because I do all my research using links. And then if I get to a page that has a
[00:25:17] graphic in it or some shit, the JavaScript that I have to do, I, I, I tap comma and it opens the
[00:25:22] whole thing in my graphic browser. And now I'm there. So I will navigate myself around the web
[00:25:27] as fast as possible using a text based browser links in this case. And then, and then, and then,
[00:25:32] and then when I get to something that has a really fancy chart. Oh, I don't know, like landscape.cncf.io,
[00:25:38] crazy ass site, by the way. And yeah, I have to pull that up with a graphic browser and who cares,
[00:25:42] right? So I do, I'm not against graphic browsers. No, and then no, and then this is, oh, that's going
[00:25:53] to get me banned on YouTube. Okay. So, uh, the fastest possible way to browse the text of websites.
[00:26:01] And when combined with, with duck or Google, this is my command line stuff, which is in another video.
[00:26:05] I've already done videos on that. Uh, command you, you, you feel fined, uh, find resources,
[00:26:11] documentation queries, and technical documentation as fast as it takes to open a local man page.
[00:26:14] You really can. So this has to run setup. So you can get away with just running my setup script,
[00:26:19] as long as you have binaries in the right places, blah, blah, blah. So again, you should learn,
[00:26:24] you know, Linux before you jump into links personally. Otherwise, just use W3M app to install W3M,
[00:26:30] the end, you know, uh, and just works. Otherwise, you got to do some customizations, uh, to ask you
[00:26:36] video. You, there's already, I think there's already one. There's already an ask if you want.
[00:26:40] Yeah, you can play doom and ask you to. There's like crazy things you can do.
[00:26:44] Separate conversation completely. Uh, I, I'm sorry to think that we are the polar opposite
[00:26:49] channel of Linus does tech. We represent the point zero one percent of people who actually like
[00:26:56] the terminal. Uh, I just, I'm still, I'm still filling beat up over that. They were like ripping
[00:27:03] on us, man. They were ripping on the Linux people on that Twitch chest. They're like those Linux,
[00:27:09] they're all mean. They think they're so smart. Mm. Mm. Mm. Mm. Winey, winey, winey, winey graphics
[00:27:15] user on idiocracy. Um, okay, never mind. So, uh, also have a look at blah, blah, blah. Uh, and
[00:27:24] yeah. So this is, this is how it's installed. It's making a, in this particular case, it's just
[00:27:27] making a same link. Oh, I see what happened. It's symbolically linking the entire config directory
[00:27:33] uh, for links, uh, to, to hear. And this is a common practice. This is a separate video as well.
[00:27:39] Uh, I don't know if I have one on this yet, but you know, put all of your configurations,
[00:27:43] your customizations. And if you don't like customizing things and configuring things,
[00:27:46] don't fucking use Linux. Use anything else. Use, I mean, why are you, okay, I'm stopped.
[00:27:54] Breathe Rob. Breathe Rob. Linux is for choice and configuration and, and, and, and, and opportunity.
[00:28:00] That's why you use it. You don't use it because you want some consistent thing that's always going
[00:28:05] to play the games the way you want every single game from every single era. If you want something
[00:28:10] like that, get windows. Oh my God. Get windows. Of course it's the windows. All right, a little
[00:28:14] rant over. Um, so home, art of actual without config links. And it creates a symbolic link. If
[00:28:20] you don't know what a symbolic link is, learn it. If you don't want to learn it, don't use Linux.
[00:28:25] Okay. Am I done now? Did I do that right? Uh, it's my mouse in danger. If I see links,
[00:28:33] uh, links. Oh, because links is a cat. Yeah. Yeah. Yeah. Watch. A lot of people didn't know this.
[00:28:38] Yeah. How many of you knew that links is actually an animal?
[00:28:44] Links the animal. It happens to be a mammal. People search up for links like what? What?
[00:28:51] There's a, there's three, there's three different forms of links, including Bobcat.
[00:28:57] Ooh. I think this video's over. So can I end it now? Uh, if I'm able to use her, uh,
[00:29:09] complicated, uh, but worth it, in my opinion, uh, or just use W3M, uh, or your graphic browser and
[00:29:20] don't let anybody make you feel bad. If you like the grant that you like. Um, so then we can go back.
[00:29:28] So really designed for multi user, uh, I know, while, while according to the, you know, the
[00:29:34] source of all truth Wikipedia, originally designed for multi user. So, so, so there you go. That's
[00:29:41] it. I don't know how much more to say about that. Uh, did I say still from dog files? I find
[00:29:46] someone else can take and use it. Yeah. I did. There you go. Um, what else? So W3M would be a thing
[00:29:54] that you might want to do instead. Um, I'm trying to think, I'm trying to think, but I'm trying to
[00:30:00] think, I'm trying to think. I'm trying to think, um, all right. So complicated, but worth it.
[00:30:12] Not an intuitive configuration. I mean, what does anything else we should say about this? I am live.
[00:30:16] Yes. We are very alive. I, at least I should be. I'm not, I'm not, I don't stream to YouTube
[00:30:22] anymore. That's what you're asking. Uh, uh, done doing that. Um, this video is going to YouTube,
[00:30:28] though. So you can go find it. I don't think there's anything else we have to say about this.
[00:30:33] There's obviously, uh, I mean, you know, there's, there's obviously a, a, a bunch of configuration
[00:30:39] questions like that. Um, and it takes, it takes getting used to, you know, it just be patient.
[00:30:44] All, all of this stuff, you know, it takes patience. Uh, be patient, be past, y'all past, y'all,
[00:30:51] swaggy past, y'all super big. And, and then you can wait around for that. Uh, I really don't have
[00:30:59] anything else to think about that. Oh, we need to do, we do, we need to do another video on,
[00:31:03] on Windows 10. So actually let me make another one right now. Uh, actually, I'll wait for that.
[00:31:09] We'll make it open. I'll, I'll edit this one after it gets done. All right. So that,
[00:31:12] that's all in that video. Come back and hang out with us and, and practice. Uh, so, you know, come,
[00:31:20] come back and, and practice with us if you have any questions and you can't do something. Uh,
[00:31:25] if you need moral support, cause you're having a hard time trying to search for the terminal,
[00:31:30] CLI, the cool links interface. Oh, oh, oh, oh, oh. Uh, thank you for that. That's what I was
[00:31:36] wondering. Yeah. Do not confuse, uh, with links, uh, which is shit.
[00:31:48] Or, and there's, okay. So I'm going to put it out there. There's links, there's e-links, there's,
[00:31:54] uh, LYNX, the original, there's W3M. There are a ton of them in before. I haven't tried that before.
[00:32:02] Uh, or e-links. Yeah. There's, e-links. Everybody has their, their favorite and you, you, this thing,
[00:32:10] there's choice. You can pick your own favorite. I hate all of those other ones. I, I warmed up to
[00:32:14] W3M. Okay. Another thing that I should probably talk about W3M. When first time I used W3M,
[00:32:19] I activated inline, uh, inline image, uh, simulation and as a plugin, people keep telling me to use
[00:32:25] W3M because you want your pictures. So, so, so, so let me just, I'm going to put a note here.
[00:32:32] It's not about the graphics, right? It's about scanning rapidly. Okay. So if you're going to use
[00:32:42] a text-based browser, I'm going to, I'm going to end with this. It's about rapid scanning in, uh,
[00:32:49] visually consistent, uh, consistent way. When you use a text-based browser, you are throwing
[00:32:56] all of the advantages of a graphics browser out the window, but you're gaining an advantage.
[00:33:00] One of the advantages is, is your eyes, I don't know if you saw what I was browsing,
[00:33:03] but your eyes can like glaze over things. You learn how many times to click space to tab down,
[00:33:07] turn me to go down. You, you, you start your, and all the font is the same size. Oh my God. I cannot
[00:33:12] tell you. I cannot tell you. This is like, uh, uh, massive reduction, uh, in cognitive overhead,
[00:33:19] uh, in, in cognitive, uh, browsing overhead. This is amazing. I mean, one of the things I hate about
[00:33:28] the web is that you're browsing it all and everybody's like, hey, do you have to do this font here and
[00:33:34] that font there and people are using artistic creativity, which by the way, it was not part of
[00:33:37] the original web. The original web, the power to, to maintain was more like a Kindle. The, the
[00:33:41] original power for how to represent a page, a web page was entirely in the hands of the user,
[00:33:47] uh, not the person creating the content and a long-come Netscape and everybody like,
[00:33:50] nah, we're going to give content creators more power. And now you got to sit through like a
[00:33:55] 25 page, click next and watch all these fucking ads in order to even get basic content. And that's
[00:34:00] the web we have today because of it, because we gave all the power to the creators and not to the
[00:34:05] readers, which I think was a massive fail, but it was bound to happen because that's where all the
[00:34:09] money was. Um, so the reason that I like links is because it, it levels the playing field when it
[00:34:16] comes to content, all of the content, it might be, it might be, uh, it, uh, run Twitch, no, and
[00:34:23] obviously graphics applications don't, but for data data, yes, it will do data mining stuff like
[00:34:28] that. So anytime you want to research really quickly and you want your paragraphs to look
[00:34:33] similarly, and you know, all of that kind of thing, the other really great thing is adding
[00:34:37] search to it. So I actually have to do this a lot when I do Kubernetes. So if I'm going to do like
[00:34:42] control, uh, plane components in, in Kubernetes, you know, I do control plane components, computer
[00:34:48] and aids. Kubernetes.io is one of these sites that it's actually good. Part, part of the problem
[00:34:53] is it has a menu at the beginning, right? So let's count how many times, how many pages I have to
[00:34:58] hit space, right? So I have to do, you know, I have to do spaces. So I think it's like 16. I've
[00:35:03] almost got it memorized because I have to go all the way down, but you should start to practice
[00:35:07] search centricity. This is the principle of searching, defaulting to search for navigation because
[00:35:14] it's everywhere, right? And to do the default searching here, I could type slash components
[00:35:20] and it will jump in right to that and it highlights it everywhere. And I can look for every
[00:35:23] occurrence of the word component. And if you know what you're looking for, even within the thing,
[00:35:28] that kind of function, the thing I just did, try that in your graphics browser. You can do it with
[00:35:32] control F or with your Vimeo or whatever you're going to modify with, but it's not nearly as fast.
[00:35:37] And so now I can like, I can just scan everything, but you see how my eyes can just glaze over because
[00:35:41] the fonts are all the same. If I go on a different site, now I'm on a completely different site,
[00:35:46] right? Font is the same. Links are the same color. So this cognitive browsing overhead,
[00:35:53] the reduction in cognitive browsing overhead, is I cannot overstate the value of that. And you
[00:35:58] won't appreciate this just listening to me talk about it. You as soon as you start doing research,
[00:36:04] and you start being able to just find things and to do a search, you're like, you just hit your
[00:36:09] pinky on the slash, and you've got that now, right? And you can scroll down to all the results
[00:36:17] and look at things differently. I mean, as you can see, my eyes don't even move. I position my
[00:36:23] eyes on the center of the screen, and I take in everything while I'm scanning. And if you've
[00:36:28] done any kind of graphics browsing, you know that searching for documentation and shit like that
[00:36:32] is tough. It's tough because you have to go to this, and then you have to go to Stack Overflow,
[00:36:35] you have to scroll down, and you're back and forth through your mouse and everything,
[00:36:38] whereas when you're doing this, your eyes just glaze over everything, and you scan with wicked
[00:36:43] fast efficiency. And to me, there's no faster way to do research at all. So I think it's the fastest
[00:36:50] possible way to do research personally, particularly when you couple it with a command line history,
[00:36:55] that this is now in my command. So my search history is now combined with my command line
[00:37:00] history. How's that for cool? Right? So this is my command line history now,
[00:37:04] because I added a cool little thing, and you can look up how I did that in my doubt files.
[00:37:08] And this is the color palette. This is a group box. I did a video on it.
[00:37:12] So if I want to modify my search parameters, I actually just modify, you know, control plane,
[00:37:18] and worker nodes, and I can just enter that. And I don't know if you noticed, but in the
[00:37:24] Twitch every time I do the search, it's sending the link to the search to the Twitch chat so they
[00:37:28] can click on it and follow along in their graphic browser. But you can tell that the results are
[00:37:33] totally different. And so I mean, this is not what you asked. Yes, the person originally asked,
[00:37:38] how do I set up links on Windows 10? This is if you're setting it up on Windows 10, then you've
[00:37:43] got to ask yourself, well, why am I doing this? The first place. So another thing too is it actually
[00:37:47] links has it has a really intense, awesome bookmarking. So and the book already is very, very, very
[00:37:54] simple. It's text based and simple. It's actually a little bit too simple. So you can go to
[00:38:00] links bookmarks. This is not and it's just HTML file, right? And so it's like really old HTML.
[00:38:06] Look at this. But what's really cool about this, I don't know if you've ever seen me do this,
[00:38:11] but so they're like the last one was the malware discovered in NPM, right? So I can actually be
[00:38:16] in the middle of this and I can use a filter command in Vim, which is if you're not learning,
[00:38:19] if you're not using filters in Vim, you're not using Vim period. Okay, so I made a filter command,
[00:38:24] so I can go grab that last entry and and I can go bang bang. That's the filter and type links A
[00:38:31] and that will grab my last that will grab my last URL from my bookmarks list because it's
[00:38:36] just text people, Linux philosophy, and then it drops it in there, right? So so this method of
[00:38:43] bookmarking allows me to like save bookmarks so easy to save bookmarks to watch. Why should I use
[00:38:50] links? I spelled it wrong. Sorry. Oh, that's good. Let's do this one instead. So why should I use
[00:38:57] Linux? How about that 2020? So let's follow this, right? It's like, oh my god, this is such a great
[00:39:01] thread. I want a copy of it in my notes. So you type as a D, I can't ever remember my fingers have
[00:39:09] got it memorized. You ever had that happen? A. So a a adds a new link and I want I can either add
[00:39:15] to the current highlighted link or I can add to the current document. Usually I want document D.
[00:39:19] It gives this thing here and that adds it to my bookmarks list. I go over to my stuff here
[00:39:23] and now I can bang bang links A, which is a filter command that I wrote and and you can just
[00:39:29] pull it in and now I've got the link. This is the advantage. I mean, how fast did I do that?
[00:39:34] If you were doing that in a graphics browser, you'd be cutting and pasting and trying to decide what
[00:39:37] to do and blah, blah, and and and I just I really love that. So that's all part of this wrap up
[00:39:43] conversation about reduction and cognitive overhead. It's just a massive reduction of cognitive
[00:39:48] overhead and and then just use when bailing when you want to open in graphic in GUI browser.
[00:40:04] So that's some really important that you do that. You just use comma if you want to do that. Let's
[00:40:08] try our example again. So let's say this has got quite a thread on it. So I kind of want to read it
[00:40:13] in the graphic browser. So I push again, I push comma and it opens it up in my graphic browser
[00:40:19] and here is is impossible to read website. Look at how tiny the font is. God, if I had to do this,
[00:40:27] I would like shoot myself. I'm sorry. I mean, no offense, but I go insane watching people browse
[00:40:40] for especially for coding documentation. And people ask me all the time, why don't you use like tab
[00:40:46] completion in VIM and and go or whatever. And I'm like, because I can find an answer using links
[00:40:53] with full context faster than most people can get the answer they want in VIM. So for example,
[00:41:00] I could say, could say, go laying FMT, right? So I jump right to the FMT package, I click on it,
[00:41:07] I'm into it. Boom, I got my answers right here. Or I have a stack exchange answer or anything like
[00:41:11] that. If I had just clicked on their tap tab for tab completion, because I wanted to have completion
[00:41:16] of my so this is another reason it's like really fast. And I can also cut and paste everything from
[00:41:22] here. And it's direct and go right in my code. I mean, you can do that in the other ones, but you
[00:41:25] know, you know what I'm talking about if you couldn't paste from a graphic browser, a lot of times you
[00:41:28] get like the art rich text crap, like the bold and end up pasting XML or some crap. No, none of that
[00:41:35] exists here when you're using text based browsing. So, so I mean, it takes getting used to, I'm not
[00:41:40] gonna lie. But it's worth it. And Windows 10. So watch for the video. I'm going to do this next
[00:41:46] video. We're going to do how to run Linux on Windows 10. I'm going to do a really fast overview.
[00:41:51] And then if you want to jump in, dive into setting it up for yourself, you can follow those other
[00:41:55] videos on how to do it. Yeah, since you know what I'm talking about with, with like, with Z shell
[00:42:01] buddy, that's what I'm talking about. The bad thing using links if we do not have HTML style and maybe
[00:42:05] is a bad read. No, it gets it gets around. No, you don't have you don't have styles. No, the only
[00:42:12] time I've ever been burned by that was when someone didn't follow HTML that happened on Kubernetes
[00:42:17] site, actually, the only time I've ever been burned by links. And this happened like last week,
[00:42:22] actually, Peter, I I was on a Kubernetes site that had a code segment that that appeared right
[00:42:32] after another code segment. And it was because the HTML of the web page was bad. And the way they
[00:42:38] had done it, they were hiding the one it was a tab. So you click on one tab and get the Linux
[00:42:42] version, you click it was a, oh, you know, like, apt install or something. And you go back and forth
[00:42:46] between the two. And they were both right next to each other. But one was being hidden through the
[00:42:50] use of JavaScript. And so it didn't flag it as JavaScript and say, Hey, you can't do this. It
[00:42:55] still tried to show it. And it looked like the code was a continuation of them. It's the only time
[00:43:00] I've ever been burned by links in all the history I've been using. The other things like the most
[00:43:04] of the time when you're using links, you're going to run into shit like this. So you're going to go
[00:43:07] to core it calm and you're going to realize what is fucking idiot. I did a whole video on this. They
[00:43:13] are idiots. They are for doing this. They made a text based question and answer site completely
[00:43:20] depend on JavaScript. You can't even open it without it. Who is that stupid? Do they not
[00:43:26] understand progressive web design? And everybody's like, no, they're doing purpose because they
[00:43:29] want money and they can make money if they don't have JavaScript. And so they're forcing you to use
[00:43:32] JavaScript. Okay, fine. But I don't have to use it. I've actually, I actually kind of got a shit
[00:43:37] that's collected of sites that just are such shit. They're they're like blogs that have been made
[00:43:43] to have JavaScript that are unreadable and are not being archived in the web archive,
[00:43:47] because they wanted to put JavaScript in there. I feel better. Hello, I'm still streaming and
[00:43:59] I'm almost done. My wife just burst in. So I have to wrap up this video. I'm done. I'm recording.
[00:44:04] I actually have to wrap up a video that I'm recording. I'll be right there. Okay. Hey,
[00:44:07] okay. Just use comma when you want to use a group resume. All right, I'm done now. You got
[00:44:12] to you guys answer almost done with this question. Does anybody else have a question about this
[00:44:15] specific thing so I can end the video? Yeah. Anyway, so, so growing right about links, you got to
[00:44:22] practice it. It's not for everybody. I'm not saying you have to use it. No one's making you use it.
[00:44:27] Don't be angry. If I use it, don't yell at me for using it. Don't don't don't say that I'm some
[00:44:32] old foggy because I use an old text based browser. Most of the time people say that I accept my
[00:44:37] coffee. Okay. Let me search another 20 pages while you like fuck around with your mouse.
[00:44:49] That's all I have to say about that. Bye.
