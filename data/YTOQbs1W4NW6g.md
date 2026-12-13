# 🚀 HTML5 Game Dev for Beginners: Fork, Host and Hack a Flappy Bird Clone

A live beginner session on HTML5 game development with Phaser, starting from setting up VS Code and a GitHub account. A Flappy Bird clone repo is forked, published with GitHub Pages, cloned locally through VS Code, and served with the Live Server extension. Along the way the session covers browser developer tools, HTTP, localhost and ports, Markdown notes, and editing game settings like gravity, pipe speed and velocity.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Intro and game dev background
1:30 HTML5 games, Phaser and Pixi
3:20 Twitch, tools and the event paradigm
5:35 Installing Visual Studio Code
9:05 Any OS works, launching VS Code
12:40 Browser choice and AI position
18:25 Creating a GitHub account and repo
22:30 Codespaces and Git basics
28:20 Markdown notes in the web editor
34:50 Committing and syncing changes
36:40 Today's goal: mod Flappy Bird
41:20 Making the old repo public
44:40 Forking the Flappy repo
50:50 Enabling GitHub Pages hosting
1:00:00 Break and going local
1:03:50 Clients, servers and HTTP
1:10:40 DevTools network tab and console
1:17:00 Inspect Element and page editing
1:25:30 Reading the Flappy source code
1:36:20 Cloning the repo in VS Code
1:44:30 Installing Live Server extension
1:55:00 Localhost, IP addresses and ports
2:04:10 Ping, curl and DNS lookup
2:15:00 Markdown versus HTML with Pandoc
2:18:00 Running the game locally
2:20:00 Hacking gravity and rotation
2:27:40 Pipe speed and velocity experiments
2:36:40 Local storage high score and wrap-up

`#gamedev #phaser #html5games #flappybird #vscode #githubpages #webdevelopment #javascript #beginners #livestream`

## Category

Science & Technology

## Transcription

[00:00:00] good morning that's right it's morning for me it's 10 o'clock in the morning on a sunday
[00:00:05] and we're going to do some game dev so this is something that i haven't done in a while
[00:00:11] uh it'll be really fun i'm really going to be rusty at it and the way we're going to do it is
[00:00:18] the same way that i did for eight to ten years when i taught at my company uh skill stack which
[00:00:26] was a learning community designed on helping primarily young people 13 and
[00:00:30] ages and up learn tech skills kind of indirectly by doing things that were fun
[00:00:35] so I'm a little groggy I was up last night playing Dota 2 until like 4 o'clock
[00:00:42] in the morning I'm still very much a gamer I try to deny it sometimes and say
[00:00:48] I want to do other things but I really do like games we did teach game development
[00:00:52] for a long time. And short story, I actually got into game development after I got divorced. And
[00:00:58] my good friend said, you should come help me teach a game camp. So I taught a game maker game
[00:01:07] development camp that I helped with for about 20 people. And we learned how to make these really
[00:01:13] fun 2D games following along the tutorials of Game Maker, which is a really fun tool still to use.
[00:01:20] But since that time, it kind of became clear that it would be more valuable for people to learn how to do HTML5 games, which is a term, I mean, obviously there's very little HTML in these games.
[00:01:35] I don't know why that has become the way that they're called.
[00:01:37] They're generally 2D games that run in web browsers, but the search term is HTML5.
[00:01:45] They call them HTML5 games.
[00:01:47] So, there are a number of platforms and frameworks to do this.
[00:01:51] The first one is Phaser.
[00:01:54] That's the one we'll be using.
[00:01:56] And then there's also Pixie.js, which is not a full game development platform.
[00:02:03] It is just the rendering engine.
[00:02:06] So, there's no physics.
[00:02:07] There's no handling of events and stuff like that.
[00:02:10] So, we're going to be using Phaser, even though Pixie is a great thing.
[00:02:14] that's probably going to be the first comment question i'm going to get down below please
[00:02:18] make sure to give me all the questions and comments that you want um this video is going
[00:02:22] to be at least uh at least two hours long probably closer to three it is live all of the errors are
[00:02:29] going to be included uh i will take breaks on occasion and answer comments and stuff from the
[00:02:35] people in the chat but if you want to join us live you know please come come join us live on twitch
[00:02:43] I do not live stream to anything but Twitch for reasons I won't get into, but mostly because
[00:02:49] of the interactivity of Twitch and which is generally, you know, just an overall much
[00:02:58] better platform for live streaming, especially game development.
[00:03:01] And there is a huge community in the software and game development category that I encourage
[00:03:06] you to come join.
[00:03:08] So I don't know how old you are or whether you would care if you don't know what Twitch
[00:03:12] is.
[00:03:13] to twitch.tv and give it give it a consideration and if you ever talk to anybody on twitch tell
[00:03:17] them rob sent you so let's get into it we're gonna i know i'm using the youtube terms let's
[00:03:23] get into it but uh so the first thing you're going to need to get is something to edit the code with
[00:03:33] okay now this is really great because this is really the only thing you need
[00:03:39] You need some way to edit the code.
[00:03:42] You need some place to put the code to save it and host the code.
[00:03:47] And that's it.
[00:03:50] You don't need to tell people how to install a game engine
[00:03:54] because the game engine itself, it runs in the web browser.
[00:03:57] So we're leveraging the web browser.
[00:03:59] And you're going to be learning some JavaScript.
[00:04:02] We're going to specifically learn something called the event paradigm,
[00:04:07] which means that when this happens then do this right and it's actually one of the biggest
[00:04:15] advantages of learning game development in general is that when you learn to think in terms of events
[00:04:21] your brain is already ready to think about problems in that way so that when you become
[00:04:30] employed you create models that use those things and i know it's a boring topic but there are
[00:04:38] entire books dedicated to different paradigms that approach different problems in the world
[00:04:46] and how to solve them how to create systems to solve them and in the event paradigm
[00:04:50] when this event happens when this thing happens do this and so the way you do that is you have
[00:04:57] something that subscribes to those events a client and then you have something that generates events
[00:05:03] it's generating all these events and then you have this other thing listening to those specific
[00:05:07] events and when that event happens you write code that runs when that event happens a gaming
[00:05:14] game development is all about events collisions collisions with each other collisions with bullets
[00:05:21] random things happening changes in the weather changes in the environment so
[00:05:26] that is the basis of pretty much all gaming is is this this interactivity and frankly
[00:05:32] it kind of models how the world works right so it's going to be fun to get into that so
[00:05:37] the first thing let's get started that you need to do is install virtual uh sorry visual studio code
[00:05:47] and we're gonna go take a look at that uh don't mind the chat that's gonna be on the screen there
[00:05:53] might be some stuff there so go to your web browser and search for visual studio code
[00:06:02] and i'm gonna get a lot of comments down below this is when everybody chimes in all of the game
[00:06:11] developers like why are you doing it this way there's all these other tools there's good odd
[00:06:16] there's blah blah blah blah just ignore all of that for now if you want to make a recommendation
[00:06:21] in the comments and tell me why we're dumb for doing it this way please go ahead we would love
[00:06:27] to have that feedback but visual studio code is without question or debate the most popular
[00:06:37] editor on the planet for code today. By numbers of people that are using it, it is overwhelmingly
[00:06:46] the most popular. Do I use it? Is it my most popular thing to use? I made a video about this,
[00:06:53] about the two years or the year that I used VS Code and nothing but VS Code and what I learned.
[00:06:57] It is a graphical editor, and for those of you who know me, we do also do have a hacking video
[00:07:04] series where, you know, we live on the terminal and we do nothing but the terminal. That includes
[00:07:11] editing code from the terminal. And that is a valuable thing. And it's worth mentioning that
[00:07:17] at some point you will cross over. You'll stop being somebody who just uses graphic tools
[00:07:24] and you'll start being somebody who also has to know the terminal, even though you're not a hacker
[00:07:30] because you can't run a server and maintain it with a GUI.
[00:07:37] I mean, you can, but it's much, much, much more work.
[00:07:41] So you'll definitely want to learn the terminal at some point
[00:07:44] if you want to be serious about creating and hosting
[00:07:49] and managing 2D games, 2D HTML5 games
[00:07:53] that are running in web browsers.
[00:07:55] You can probably get away with it
[00:07:57] if you want to go down the 3D route
[00:07:59] with Unreal Engine or something like that,
[00:08:01] and stay in the visual world.
[00:08:05] But it's good to learn the terminal stuff anyway.
[00:08:10] So I'm on a Windows machine.
[00:08:13] You might be asking, what kind of computer do I have?
[00:08:15] It doesn't matter.
[00:08:16] Probably one of the best things about HTML5 game development,
[00:08:19] it literally doesn't matter what computer you have.
[00:08:22] I taught this to a private school, after school program.
[00:08:25] There was 40 people, and they had all kinds of computers.
[00:08:28] had one guy with a linux machine uh that he built you know himself we had almost all of the people
[00:08:33] there had laptops that were windows um and i would say maybe maybe 40 of them had max so it really
[00:08:43] doesn't matter which one you have it really doesn't matter what my preference is the reason that i'm
[00:08:49] on a windows machine now is because i am also a gamer my favorite game is dota these days it has
[00:08:54] been since 2012 um so you know playing my favorite video games on it will run on linux and mac but
[00:09:03] not nearly as well i'm also a big cyclist so i would play swift and swift doesn't work on anything
[00:09:09] but windows i've spent a day trying to get to work in linux it does work on mac i have a mac
[00:09:14] laptop at work so i'm a mac and windows guy uh for 25 years no that's wrong that's my whole career
[00:09:22] but for about let's see 10 years that i was at a specific place that i worked i had linux on the
[00:09:29] laptop so i've done it all and i'm just telling you that it's okay for you to use whatever you
[00:09:34] want for 2d game development and you can listen to other people's opinions about about you know
[00:09:41] operating system stuff i'm not going to fight you about that i'm just going to tell you what i use
[00:09:45] okay so if you have windows either way you need to download visual studio code
[00:09:50] once that's on your machine and i don't think mine's even been installed yet so this will be
[00:09:55] oh yeah i put my nine already okay so once it's installed and you guys know how to install stuff
[00:10:01] if you don't know how to install stuff and you don't have access to install which i had a problem
[00:10:05] with that some of these kids in these after school programs did not have admin access rights
[00:10:10] so they couldn't install anything so i had to have them ask their parents at home to install it so
[00:10:15] if that's you you want to ask your parents or whoever right now to give you admin rights and
[00:10:21] so that you can install so it's going to be very painful uh for you to have to go to them all the
[00:10:28] time uh to install something so once you get it downloaded the way you start vs code is you push
[00:10:36] the windows key and you type code and it's the first thing that'll come up you don't even have
[00:10:42] to type the whole thing if you're not using the windows key and on a mac it would be alt space
[00:10:47] i think it's all space on linux as well you never want to search through menus in this modern era
[00:10:55] it's it's very cumbersome to do that we live in a search centric world in fact it's worth mentioning
[00:11:03] besides this once we get virtual studio code going on uh you know i don't use my mouse for much so
[00:11:09] So the other really quick and dirty thing I'll teach you is Alt-Tab.
[00:11:14] So Alt-Tab, Alt-Tab, Alt-Tab, Tab, Tab, Tab, Tab.
[00:11:17] You can go through all your applications really quickly.
[00:11:21] Everything does that, including iPads.
[00:11:24] You can do that with an iPad that has a keyboard.
[00:11:26] So learn the shortcuts.
[00:11:28] So that's one.
[00:11:29] And then, obviously, it has gone ahead,
[00:11:33] and it's opened my last project.
[00:11:35] so i'm going to try to close down all this stuff uh so that you don't have to see it
[00:11:41] uh let's see if we can do a new project when you open it i'm trying to simulate what you're
[00:11:46] going to look what it's going to look like for you i have the terminal running and a bunch of
[00:11:51] stuff you're not going to need the terminal you're not going to need any of that so there okay you
[00:11:56] should see something sort of like this and it might give you some things to do it might show
[00:12:03] you where you can go um one of the things i'll show you right away is the terminal so if you
[00:12:09] actually do want a terminal you can alt alt back tick it's called or you know whatever the thing is
[00:12:17] as those are two keys on the far left bottom and far left top and you can go back and run the
[00:12:24] terminal you will not have this terminal you will have the powershell so this is what you'll see
[00:12:32] from here you can type ls and you can run different commands here including eventually
[00:12:39] a command to run a server and to log into your remote system and all kinds of cool stuff
[00:12:44] if you want to know more about the terminal and how to do this tune in to my other videos or come
[00:12:50] to twitch.tv or watch my upscaling videos which involve a lot of how to set up your windows
[00:12:57] terminal we are not going to do any of that that includes installing bash and
[00:13:04] WSL and talking about Linux we're not going to do any of that in this series
[00:13:09] we're going to assume all you have is VS code a web browser and eventually a
[00:13:15] github account so let's talk about that for a second you're gonna need to put
[00:13:20] stuff somewhere so let's go out to our web browser if you don't have I strongly
[00:13:27] suggest Chrome for lots of reasons we'll get into. These days if you're using Microsoft,
[00:13:33] what is it, Internet Explorer, you're using Chrome. It's running off of Chromium. It's
[00:13:39] the same basic engine underneath. I'm not going to get into a browser war conversation with anybody.
[00:13:45] If you want to debate browsers down in the chat, that's fine with me. I don't care. I really don't
[00:13:51] care i have strong opinions about which browser you should use but it doesn't matter okay
[00:13:58] really you just want to make something so you know go for it um the only thing i'll say about
[00:14:06] your web browser before we leave that topic though is you really have to have the ability to
[00:14:13] deal with all of the developer tools so this is really mandatory if you're using microsoft
[00:14:22] internet explorer or using chrome you're using exactly the same code base so it looks the same
[00:14:29] if you're on a mac safari will not work i have a hard time talking about safari without yelling
[00:14:39] it is not compliant with web standards it has chosen a very very it used to be people would
[00:14:46] complain about internet explorer and that's no longer the true it's now people complaining about
[00:14:50] safari safari does not support something very specific that we will learn about called progressive
[00:14:58] web apps and what that does is it allows your web application to appear as an app on your phone
[00:15:07] without any changes and you can make that and we will get into that it's it's not immediately
[00:15:14] easy to make a progressive web app that's something it's a more of an advanced topic
[00:15:18] that we'll cover much later on down the line and these days you can have any kind of web
[00:15:25] app that you make turn into a progressive web app with one prompt to your ai and while we're on the
[00:15:30] the topic of AI, let's just talk turkey about that. You can make any of the things that we're
[00:15:38] going to make today in less than five minutes with AI, including the graphics. So this is not
[00:15:48] meant to be how to use your AI to make a game. This is meant to be how to learn to understand
[00:15:58] how the web works and how web applications are built and to have fun making a game learning these
[00:16:05] things so that when the AI does it for you eventually you can understand what the AI is doing
[00:16:13] and I'll summarize my position on AI by saying that it's here to stay it doesn't matter what
[00:16:21] you think it doesn't matter how much it's going to impact the world it's not going anywhere if
[00:16:27] you don't learn it, you'll be left behind if you care about that. But more importantly, it has
[00:16:32] actually really enabled a lot of people who normally would not be able to do things. It's
[00:16:38] lowered the opportunity costs, such as making a game that can compete with a AAA game in the Steam
[00:16:46] factory or whatever. I mean, in the Steam store. So I'm a huge fan of AI. I don't like what it's
[00:16:55] to our environment or any of those things, but humanity has gone through problems in the past.
[00:16:59] That's all I'm going to say about that. You have to learn it eventually. But AI is so good at this
[00:17:07] stuff, but people still need to drive AI. They need to drive it. And the people that are driving
[00:17:13] AI still need to understand what it's doing. That means when you read the prompts and stuff that
[00:17:18] it's doing, you need to be able to understand it. So there's still a very important need
[00:17:24] to learn how to code, to learn the paradigms, to learn what the different architectures are
[00:17:30] and the models. The industry isn't going away. It's not that those jobs are being replaced.
[00:17:35] They're just changing. And the people that are keeping the jobs are the people who know how to
[00:17:42] control and run the AIs like a bunch of interns. And those people have advanced knowledge of how
[00:17:48] this stuff works, which means you still have to learn it. And you can use the AI to help you learn
[00:17:52] So that's my position on AI. We will see when we get to the Phaser page after we go to GitHub
[00:17:59] that there is something called Phaser AE, where you can pay money and just pay to have any type
[00:18:08] of game created. And this is about fun. This isn't about getting a job. Some of the beginner
[00:18:14] boosts I've done in the past have been focused on getting a job. This is focused on having fun.
[00:18:19] if you happen to get a job because of something you learned here great that's not the purpose
[00:18:23] if you were just going to get a job making html5 games then the first thing you would want to learn
[00:18:32] is something like phaser ae and how to guide its development and everything and you could probably
[00:18:37] get a job doing that before you understand any of the code but we don't want to do that so let's go
[00:18:41] to github now and switch gears and talk about how to get github installed so we're going to go to
[00:18:49] github.com and i'm already signed in so you are going to want to sign in for an account here
[00:18:58] and pick a name that is going to be professional that people are going to know i have people come
[00:19:06] into my twitch streams often with you know creeper 999 or something else that's totally
[00:19:14] not suitable for work or even mentioning on a live stream. So, you know, please be careful with
[00:19:22] your names. You do not want people to use their former boyfriend's names. Just say no, just pick
[00:19:30] a good name, having a brand and everything. Your name is going to be a part of the URL that people
[00:19:38] go to, a URL is a web address, that people go to to play your game.
[00:19:42] Which reminds me, why are we on GitHub?
[00:19:46] What are we going to do here?
[00:19:47] GitHub is the world's largest source repository collection.
[00:19:53] There are over a million, probably a billion at this point, repositories, which repos are
[00:20:00] called, which contain code about everything.
[00:20:03] All of the major AI development software engineering tools that exist have stolen the code from GitHub on GitHub repos and put it into their models and use it, in my opinion, illegally.
[00:20:17] But the courts have disagreed with me and they have overwhelmingly ruled multiple times that what the AI companies have done by taking all the code from these repos and putting it into their models is legal.
[00:20:31] so that that ship has already sailed doesn't matter what i think i sound kind of defeatist
[00:20:38] and tired i'm sorry so github is where you put your code and that includes your private code so
[00:20:45] if you put we're going to make a repository here in a second and just know that anything you put
[00:20:53] up here can be seen by microsoft so that they can put it into their models they can put it into their
[00:21:03] different places they will tell you that if it's private that other people can't see it but that's
[00:21:08] been hacked multiple times the moral of the story is don't put anything on github you don't want
[00:21:17] the world to see okay that's and that includes private repos so why github we're not going to
[00:21:26] complain about why github uh there's down in the comments put your little comedy chat you know
[00:21:33] complaints down in the comments why you think git lab is better which i thought for many many years
[00:21:38] until get annihilated the competition uh there's other thing called source hut there's all these
[00:21:43] different things. So why is it called GitHub? So there's a tool that we're going to use indirectly
[00:21:49] in VS Code. It's actually down here. You can kind of see it. That's called Git. And Git is a
[00:21:57] tool for managing anything with text in it, primarily source code. And it was created by
[00:22:04] the creator of the operating system Linux, Linus Torvalds. It's Linus Torvalds' second biggest
[00:22:10] claim to fame. He made it because he was frustrated with the existence of all of these
[00:22:16] other tools that did not do what he wanted to do. So he just made one. And it became the world's
[00:22:22] leading source management tool. And people are continuing to debate whether it should be used
[00:22:28] the way it is. But it became popular because every copy of a repo, which is basically a collection of
[00:22:35] is the same so every you can have one somebody else can have a copy of it and
[00:22:41] you know you can actually what's called cloning or forking it and everybody can
[00:22:46] have all of these little tiny bits of code it's worth mentioning as a side
[00:22:51] note that a repo is now kind of the de facto unit of AI development so when
[00:23:00] you are making a new project or something new and you want to use agentic ai to help you do it
[00:23:08] the first thing you do is you put you know a repo out there and then you go into the repo
[00:23:14] in fact you can see it here in mine i'll show you so you can see you can see here whoops
[00:23:22] you can see here here's all my agents and videos so this is where it's processing i have i have
[00:23:29] if you go look at my videos the chapter headings and the tags and everything are created by ai
[00:23:33] and i have a repo that's called videos i have a repo called learning i have a repo called lord pick
[00:23:39] so the point is is that each one of these repos has got a running open code agent uh which is
[00:23:47] using cloud cloud agent mode in that case the sonnet model and that is then tied to a github
[00:23:54] repo, which is why we are adding a GitHub account. This is why you want one. So go add a GitHub
[00:24:01] account, create it, and now it's going to ask you to make your first repo. So you can go ahead and
[00:24:08] make your first repo following the prompts, but if you're already there and you don't have any
[00:24:12] repos, I'm going to show you how to make one right now. So we're going to click on the plus
[00:24:18] up here and we're going to create a new repository and you'll see here I have
[00:24:25] multiple owners and stuff but you can put the repo name here and you can call
[00:24:30] whatever you want you can see that bandit notes that was from the hacker
[00:24:33] class from yesterday so we're gonna make one I'm just gonna call you call
[00:24:38] whatever you want I'm gonna call mine game dev game dev notes okay and you are
[00:24:47] Or you can follow another thing.
[00:24:48] You can say notes.gamedev.
[00:24:52] Now, I actually have followed this technique, this naming
[00:24:55] convention for my different notes.
[00:24:57] Remember I said about the AI locking on to a single repo,
[00:25:01] kind of?
[00:25:02] Well, if you do it this way--
[00:25:06] there it goes.
[00:25:07] OK, I created it.
[00:25:09] And here's what it showed.
[00:25:09] But if you use some sort of prefix,
[00:25:13] you'll get the advantage later of being
[00:25:15] able to browse the repos pretty quickly so if I do gh list let's see pH tell us
[00:25:25] you tell us so I can list all of my repos I have hundreds of them so you can
[00:25:32] see all the repos here right but if you you can you can kind of use a naming
[00:25:38] convention of your own, you know, creation to find stuff easily, right? And you could say,
[00:25:46] I want all the ones with notes. And, you know, I have lots of notes, notes on streaming, notes on
[00:25:51] life, notes on the boost, notes on bikepacking. So that's one way that you can continue to create
[00:25:58] these notebooks. I used to call them code books because we're going to be actually writing snippets
[00:26:04] of code in there which i'll show you that now so so here we are we've got how to get github
[00:26:11] this information here is about how to add these repos to your computer so that you can start
[00:26:21] working in there right um and it's telling you over here how you can download it and get it we're
[00:26:28] going to do it the easy way so you know you can get you don't need to do any of
[00:26:34] these other things if you want to you can open this repo in the web in using
[00:26:41] VS code remember we were using VS code one of VS code's greatest claims to fame
[00:26:46] is that it runs in the web browser as well so you can click on create a code
[00:26:52] space for your repo and you can get a entirely web-driven version of VS Code
[00:27:00] that you don't even have to leave the web browser for that might not seem very
[00:27:05] valuable right now but if you are an educator in a school that only has web
[00:27:09] access then this gives you access to virtual server code without installing
[00:27:14] anything on the system so it's worth mentioning it I think eventually they'll
[00:27:19] charge you extra for it but by having it even has a terminal down here I mean
[00:27:25] it's pretty amazing that you can get a fully functional virtual server code
[00:27:31] environment with a terminal running bash and Linux by just clicking right in fact
[00:27:39] you know it might be time for me to reconsider the whole development idea
[00:27:43] here because the other thing that we need to do is host our games on GitHub. So unlike other
[00:27:53] tracks of videos, we are now going to create another one. Okay. We're going to create another
[00:28:01] one for our game. And this is hard because we have to pick a name. So I'm going to close this
[00:28:10] down here now, but I just wanted to show you really quickly. So this is, again, this is the
[00:28:15] same thing as VS Code locally, right? But we can now change things up. So if we wanted to edit this,
[00:28:24] this is a preview. So we can go find, where's the editor? I'll click on it and we're going to go,
[00:28:32] okay, so here's how we're going to edit. So while we're here, before we go to bringing this down
[00:28:39] to our local computer, let's talk about how to write notes for a second. You're going, I know
[00:28:45] how to write notes. Well, you might think you know how to write notes, but you need to learn
[00:28:49] something called markdown. So one of the notes you could put here is like things to learn. So
[00:28:55] we'll make a header, things to learn, and you can say markdown. Okay. And you, I'm not going to,
[00:29:05] we're not going to go through markdown. I just want you to understand that you can go learn about
[00:29:08] it and you can go out here and say where can i learn markdown some of you already know it
[00:29:16] so there's a markdown tutorial one of them this is a really old tutorial but specifically let's
[00:29:22] say where can i learn github flavored markdown so this is a totally different thing uh and we're
[00:29:34] going to go back here and say you want to learn github github flavored markdown otherwise known
[00:29:43] as gfm i have been really involved in the markdown world for many many years more than a decade
[00:29:52] and i can tell you that github flavored markdown is the most widely accepted as a standard where
[00:29:59] no standard exists so it just means that it works on github what does that mean that means that when
[00:30:06] you make it um you know you can actually make uh you can do lots of fancy things on github that
[00:30:16] will show so it says here learn github flavor markdown they have courses on it i can't believe
[00:30:21] that there's actually somebody teaching a youtube course on it uh i probably should do that and put
[00:30:27] it on Udemy and make some money you can just go read about it y'all so so here it is here's the
[00:30:35] github docs uh learn how to code with github copilot setup git there's lots and lots of
[00:30:41] information github has been one of the better companies to educate their users and how to do
[00:30:47] things you can go learn all about git here you can learn about uh get a flavor markdown and and
[00:30:55] more i don't see get a flavor markdown popping up though so you know you can find your own resources
[00:31:02] there a free code camp has a get a flavor markdown i wouldn't suggest free code camp in general
[00:31:09] but you this is one there's many many online learning tools that's not a part of this
[00:31:15] you can go find that on your own um so get a flavor mark that has tables and all sorts of fancy things
[00:31:25] I think I'm going to just send you to I mean here's one of the resources rwx.gg
[00:31:33] slash markdown and this will take you this is my old this is probably not going to be around
[00:31:39] forever but there's basic common in pandoc but again just search for your own get a flavored
[00:31:46] markdown and you'll you'll find something here's the actual specification
[00:31:53] um i know that they have that github has one so this gives you the basics here
[00:32:01] uh and there i thought github had one but i'm not fine oh there we go no that's the spec
[00:32:10] docs writing on github okay here we go there we go basic writing format so
[00:32:17] what i wanted to show you is that you can find this thing and then you can take notes on it so
[00:32:23] let's say you want this web address URL universal resource locator you want to
[00:32:28] copy that and you want to put that into your editor so get a flavor markdown
[00:32:35] let's say you want to make it into a hot link so you select it it can right
[00:32:39] click on it and you can do all kinds of things but if you just want to type it
[00:32:44] in it doesn't look at it this has it so you're gonna have to actually type it so
[00:32:52] you put this in square brackets this is just we're not gonna learn it right now
[00:32:56] I'm just going to show you an example of why you would want to learn it and
[00:33:00] inside of those parentheses we're gonna paste the URL come on Robert what is
[00:33:10] that block unable to refer the Briscoe part wait what why can't what's going on
[00:33:22] here basic writing copy paste area so it looks ugly but when you get when you
[00:33:37] click off of it, you can actually preview this. This little thing here will show you the preview
[00:33:42] next to it, so you can see that you've got the preview of what the document's going to look like.
[00:33:49] Okay, so that's really great for taking notes. There's lots of different types of Markdown
[00:33:55] editors, and here you can put all of your notes as we go about working on this. If you use the
[00:34:04] built-in web one then you still have to save it but how do you save it right so
[00:34:12] how do you actually save it this is something that's not completely obvious
[00:34:19] it looks like we are not even signed in oh here we go so they have this little
[00:34:31] source control mergey branchy thing we're gonna click on that and we're gonna
[00:34:35] say first read me and we're gonna click commit so yes always so when we save
[00:34:46] with github it's usually a two or three stage process what you do is you commit
[00:34:51] a change and you can actually commit several changes over time and then cue
[00:34:56] them up and then you can make push all of them at the same time up to the
[00:35:01] repo. So it copies it between your remote and your local. In this particular case, it just looks like
[00:35:06] it's all in one place because it's all in your web browser, but it's, strictly speaking, it's
[00:35:10] happening on a tiny little computer in the cloud that's getting pushed to the main GitHub repo.
[00:35:18] So we can click Sync Changes. It can say, okay, don't show again. And now it'll synchronize the
[00:35:25] changes from up there and down and that illustrates the main purpose of git which
[00:35:31] is to have multiple people working on the code at the same time and as long as
[00:35:37] their changes don't conflict with one another directly which is called a merge
[00:35:40] conflict you can make the changes and pull them down at any time so you can
[00:35:46] make the changes at work if it's something that your work would allow you
[00:35:50] to change be careful about that you might give away your product if you do
[00:35:53] that and watch Silicon Valley season the last season so this is how you take notes and stuff
[00:36:00] if you want to do it in here so mr. Rob how do I do all of this from my computer so that is a
[00:36:08] little harder to do so for for today we're not going to do that okay for today we're going to
[00:36:14] stay in the web browser and we're going to continue to use a web browser for all of these changes
[00:36:18] but just for this this kind of source code but we eventually are also going to pull it down
[00:36:28] and let's talk about some of the other things we need to do to get started so
[00:36:34] let's get into the fun stuff let's make a flappy bird clone very first thing we want to do we're
[00:36:43] to mod an existing application and get something that works today like that you can go in and have
[00:36:52] fun with and play around with and show your friends and say that you made it even though
[00:36:57] you're just modding an existing game all gamers know that you can mod a game to death and make it
[00:37:03] essentially into an entirely different game and so based on that let's actually do that for today
[00:37:09] So today's goal is going to be let's mod an existing game and play with it and see how it works and look at how the plumbing works of the web to understand that and talk about that.
[00:37:20] And then by the end of the day, you'll be able to go in and modify that game to your heart's content and own it and all of that.
[00:37:29] And then we'll begin to make our own game from scratch over time.
[00:37:34] We've got lots of weeks to go.
[00:37:36] so and by the way this is a perpetually ongoing sort of thing and we're just going to keep going
[00:37:41] until we're out of ideas and we'll be making tank games and platformer games and uh multiplayer
[00:37:49] agario clones and and things that have a server um you know what and then it's basically whatever
[00:37:58] you can imagine. So let's go to this particular web URL, and this is actually a game that I made
[00:38:07] some time ago that I made while I was working at Skillstack. So the URL is skillstack.github.io.com
[00:38:18] slash flappy. And I don't have my headphones on, so I got to put them on. Just give me a second.
[00:38:27] make sure your sound is on so something about 2d games that does kind of suck is
[00:38:35] that that sound is disabled by default these days so you have to enable it and
[00:38:43] the way you enable is by clicking on it for the first time you can actually
[00:38:46] automate that but it's still really risky hard. So I'm not very good at my own
[00:39:01] game. It's not my game. See how it plays the sound. To the retro gamers out there
[00:39:07] who are my age or Gen Xers who understand Ready Player One at their core
[00:39:13] because that was us our generation invented gaming you're welcome all of
[00:39:20] these sounds have reference to that
[00:39:43] Darn it! How far did you get? Okay. So you're like, I want it. I want to make this game. How do I make
[00:39:53] this game? Okay. So the way that you copy this game, first of all, I want to talk about something.
[00:40:01] So let's put, let's pretend to do what you would do. Let's go back to our notes and let's make a
[00:40:08] thing it's like I don't know what do we want to say here references I'm going to
[00:40:18] say flappy birds mr. Rob flappy bird all right so I think it can probably paste my
[00:40:35] URL here, and it would actually just do it. You know what? I don't even need that. I can just paste the URL.
[00:40:40] And it'll hotlink it. Wait, what?
[00:40:44] Reading over here for retry.
[00:40:49] Why can't I paste for my clipboard? What is that about, guys? I don't even know what that's about.
[00:40:55] That's kind of lame.
[00:40:57] It must be a security measure.
[00:41:04] So HTTPS still stack dot github dot io
[00:41:08] And I have time to fix it right now. I just want to make stuff
[00:41:12] I'll fix it later. You see how it's automatically linked over here, so you can click on it and it'll just go to it
[00:41:18] Now I haven't saved any of this yet. I'm still building up notes. So let's go ahead and commit it
[00:41:22] It can put a comment like
[00:41:26] Added
[00:41:30] Flappy
[00:41:32] I know it's like, why can't I just click save? Well, you can.
[00:41:38] So we're synchronizing the changes. It's up now.
[00:41:41] But you know, like I want to get a copy of it. Well, you already know by looking at it that that repo exists on GitHub.
[00:41:48] However, that repo currently isn't public. I forgot that that repo is private. So let me fix that really quick.
[00:41:55] That repo is private. So if you go to it,
[00:42:02] It's going to call on github.com
[00:42:05] All right, Rob no skill stack skill stack slash flapping. It's you get a photo. Oh wait
[00:42:15] Yeah, okay. It's private. See how it says it's private the little lock up here. That means you can't see it
[00:42:21] However, I got an I made this ten years ago. I haven't even worked on it for since it's been ten years since I worked on this
[00:42:30] can you believe that Wow okay so anyway let's go ahead and unlock this so I'm
[00:42:40] going to go to my settings and I'm going to change it to be visible try to find
[00:42:48] where that is danger zone transfer ownership archive delete okay change
[00:42:56] visibility, change to public. I want to make it public. I understand the code will be visible
[00:43:03] to everyone and they can steal it and fork it. Yes, I understand. If you ever change a repo from
[00:43:08] public to private, you lose all your stars and everything. So make the repository public. There.
[00:43:14] It's going to want me to use my pass key. I have a, don't worry, I'm not going to give away any
[00:43:19] secrets here. I have a YubiKey, which I just have to touch. So I'm going to use that.
[00:43:26] and here we go so this is the name of my old company this this organization doesn't exist
[00:43:32] on github anymore but the repos continue to exist which is something interesting that i found out
[00:43:37] after the fact but this is actually a really good opportunity because i want a copy of flappy bird
[00:43:44] in my personal github so i'm going to do a fork so i'm going to go back to the web browser
[00:43:55] and we're going to create a fork so uh here's my flappy over to clone let's let's now try to
[00:44:05] access the url i seem to have lost it where is it i got so much stuff up here all my over the
[00:44:13] wire stuff is here i gotta get rid of that just from yesterday's thing
[00:44:18] so yeah so Saturdays at 10 we do hacking if you want to join for that and I guess it's not there
[00:44:30] okay well all right so let's go back to get have a calm
[00:44:37] no skill stack slash flappy okay now wait what i spelled it wrong s-k-i-l-s-t-a-k
[00:44:49] all right so now i can see it and you can see it over here it tells you the the url
[00:44:55] uh so let's let's pause for a second and talk about that what is the difference between
[00:45:01] the URL that hosts your web content and the GitHub repo.
[00:45:08] The relationship is something GitHub provides.
[00:45:13] GitHub automatically gives you a web server,
[00:45:18] a way to host and run anything from your own website
[00:45:23] based on what's in your Git repo.
[00:45:27] And the naming convention is when you have a repo such as github.com slash skill stack slash flappy, that the URL, the web address that you tell your friends and family about becomes the name, your name on GitHub.
[00:45:46] which is why I said to pick a good name, because it's going to become a part of your
[00:45:49] permanent web address. .github.io instead of com slash the repository name. So in this case,
[00:46:01] the name is Flappy, so the URL is fieldstack.github.io slash Flappy. And you automatically
[00:46:08] get a website. Now, I don't know that we're quite ready to show you how to make that website appear,
[00:46:16] it's pretty obvious by looking at the content of this repo how to do that you
[00:46:21] can see that I've put the this data in here and that there's really nothing
[00:46:27] else if you click on the assets directory you can see PNG and WAV files
[00:46:31] these are the resources of the game in fact you can click on them on github and
[00:46:36] see them so that you can mess with them and that is the focus of today so I
[00:46:44] don't know how far i will get into this but what i want to show you is how let's say you don't want
[00:46:50] to use my flappy png right maybe you want to use a different a different resource if you can see
[00:46:59] already that the the image has a specific type of layout so that we can use it to create a dynamic
[00:47:09] Animated thing using a single image and
[00:47:12] We'll get into how to do all of that by just changing the assets
[00:47:17] But the goal for now without writing any code at all is to just change these assets
[00:47:23] To your own assets so that you can make it fun and while we're here. Let me just say I
[00:47:31] have seen the most
[00:47:33] entertaining possible mods of this game over the years i've i there's there was a flappy tardis
[00:47:40] there was a flappy pidgey uh from pokemon uh one rather snarky dude made a flappy trump
[00:47:50] with his hair his hair was the wings so uh we've had i mean god we've had so many different takes
[00:48:00] on this. So it's actually really fun. So start thinking about what, how are you going to make
[00:48:05] it your own? What you're going to put in yours? Um, yeah, so, but how do you do that? Right? So
[00:48:12] we need to go back to the repo. So again, here's the repo and here's the actual game. So let's go
[00:48:18] back to the repo itself. We'll go back to the main thing. We'll just click on flappy and we can go
[00:48:25] ahead and click on fork okay see all the forks of your repo it looks like we've
[00:48:30] already had ten people fork it and that's interesting because it was not
[00:48:37] forked before so we're gonna go ahead and click on fork and it's gonna create a
[00:48:45] new copy in your repo so this works out for me because I created it under the
[00:48:52] organization, SkillStack. So as I said, I want to have a copy that is mine, that's in my own
[00:48:59] personal GitHub repo, not my organization. Flapyboard, SkillStack, HTML, game, boilerplate.
[00:49:05] So copy the GitHub pages branch only. That's a tricky one, but it's kind of like leading us
[00:49:17] into a conversation we're not ready to have if you put a game into the gh-pages
[00:49:24] branch that has that specific name it automatically gets published so we're
[00:49:30] gonna keep that on we're gonna keep that on we haven't talked about branches or
[00:49:34] anything yet normally with a github repo for example our basic writing
[00:49:39] formatting repo our notes repo you'll see that this is on the branch main okay
[00:49:46] main is the default branch but spoiler alert if you name the branch gh - pages
[00:49:57] for legacy reasons you get a website automatically so when you do this it
[00:50:05] may actually be published automatically let's go ahead and do it so click on
[00:50:08] create fork and it's gonna fork you you'll get a copy you'll see I'm
[00:50:16] now in rfx rob instead of the skill stack account it'll actually say what it was forked from
[00:50:22] and eventually i may put this into my rfx rob directory since skill stack's not around anymore
[00:50:30] and make it so that you you when you fork it you'll fork it from mine now you can remove the
[00:50:38] association with the fork um if you wish but for today uh you can go ahead and do that in fact i'm
[00:50:46] going to go ahead and do that i'm going to i'm going to drop the fork association so you can
[00:50:51] fork the rwx one rob one for the next time and i'm going to customize it so it's got my information
[00:50:58] in it uh not my company information and then you can fork that one and maybe i'll put my
[00:51:03] you know my gnome emoji in there and then you guys can fork that and start messing with it
[00:51:09] all right so so what are we doing now we're going to go ahead and see if we have a copy of it so
[00:51:16] You'll see here the name is skill stack that is the first thing you probably want to change is
[00:51:20] Where the URL is so let's change this part to
[00:51:24] our to make rob and
[00:51:27] That should be
[00:51:31] I'm going to call it boilerplate because I'm actually going to make mine cloneable
[00:51:38] So we're going to clone that and now let's see if there's actually something there. Okay, so there's nothing there
[00:51:45] That's sad. We get a 404. Why are we getting a 404? Because we need to enable the GitHub Pages
[00:51:51] branch. You'll see it's on GitHub Pages, and we've made that our default branch. If you made it main
[00:51:58] by default, that's okay. We're going to go change some settings in here that you wouldn't know about
[00:52:03] without spending a lot of time on GitHub. Please don't be overwhelmed with all the options. There's
[00:52:08] lots and lots of options on GitHub. It's really easy to get confused, but if you just stick with
[00:52:15] simple stuff for now you'll be fine so here we have the default branch we have our if i wanted
[00:52:21] to make my repo a template i click here which i eventually will do that will allow other people
[00:52:27] to copy it and have it by using a template repo instead of maintaining the fork association with
[00:52:35] the other one what it does is it turns it into a template so that when people fork it they get a
[00:52:41] fresh copy that has no forked association with the original. Why would you want to keep a fork?
[00:52:47] Because if anything in the upstream changes, let's say something, I changed something in the upstream
[00:52:52] fork, you might want that thing. And so you can actually synchronize the change and pull it down
[00:52:58] and put it into yours, provided it doesn't conflict with what you've done. So the decision to keep it
[00:53:03] as a fork or to keep it as a template is up to you. But let's go ahead and figure out how to make
[00:53:09] this a website. So this comes with a bunch of stuff that you don't need. Issues are nice because
[00:53:14] if you can open it, you can open an issue on it that basically I want to add this thing. You can
[00:53:21] track your additional work. That is not a topic for today. You can actually put a sponsor if you
[00:53:28] want to make something that everybody really loves. And there are a lot of games. There's
[00:53:32] one student I have who the principal asked him to shut his game down during school hours because
[00:53:36] was so popular with the people at his school so preserve the repository i don't really need this
[00:53:44] preserved this is going to add it to the art the github arctic program they get saved in in
[00:53:49] some vaults in the arctic we don't need discussions or any of that
[00:53:55] we don't need any of this other stuff let's keep going archives pushes danger zone
[00:54:02] change visibility we already did that archive delete i don't see anything about making a
[00:54:08] publish on that page so let's go find where it is um i don't know it's been a while pages there we
[00:54:17] go github pages i'm going to click on pages github pages is designed to host your personal
[00:54:23] organization or project pages in github build and deploy there's multiple ways to do this
[00:54:29] that have evolved over time in fact they added one based on my recommendation
[00:54:33] once upon a time so we're going to say deploy from a branch so classic pages experience we
[00:54:41] wanted to play from a branch and what is the branch so right now it says none but we're going
[00:54:47] to say they get a branch now it used to be in the past in the past that you know pages branch was
[00:54:54] automatically published but they've changed that they made it so you have to opt in for that now
[00:54:59] so we're going to go ahead and do that the advantage of this is that if you wanted to have
[00:55:05] a main branch where you kept information that was unrelated to this you can kind of have two sites
[00:55:12] in one uh there's some debate about whether that's a thing you should ever do in a git repo
[00:55:17] the idea of branches originally was that here's some code i want to try out but i don't want to
[00:55:24] commit it yet, and then I want to merge the branch back in. But people have taken that idea and
[00:55:30] created branches that are never, ever, ever merged that are used essentially as separate copies of
[00:55:38] something in the repo or, you know, a way to separate things inside of the repo. So this is
[00:55:44] why if you didn't do GitHub pages and you kept main, it would be fine because you could just pick
[00:55:50] main here and you'd be good to go so you pick main and then you change this if you a lot of
[00:55:57] this slash docs this is what i recommended so if you were to say on slash main you could say i only
[00:56:04] want anything in the slash docs folder to be published on my website and for most things you
[00:56:11] will want to do that so by the way if you want to try this on your github notes you can if you want
[00:56:17] to, if you wanted to make your notes public to the world, which I don't recommend, uh, you could
[00:56:23] put your notes inside of docs or at root somehow, and then automatically publish them. And by the
[00:56:30] way, if you put Markdown in there, you don't have to do anything else. It'll just make a website.
[00:56:36] Yeah. And just like that, it'll make a website for you. So this is a really cheap and easy way
[00:56:43] to host what I'm going to call static content. So static content, put that in your notes,
[00:56:50] static content is any web page that has files that don't change. The files themselves don't
[00:56:58] change. Now the files can be scripts that run that are very dynamic, but the thing that gets
[00:57:04] saved is static. That means it doesn't change. Okay, so the dynamic content would be,
[00:57:12] you know, a website that is generated entirely by a program, right? The program runs on the back end
[00:57:24] of the server, and it sends up stuff that turns into a web page. But as far as you know, there's
[00:57:31] there's never a copy of that webpage saved anywhere there's no HTML to go to
[00:57:37] which is the programming language we're going to learn in part four it's not
[00:57:41] actually a programming language I take it back it's a markdown markup language
[00:57:45] there's huge debate about whether HTML5 qualifies as programming it definitely
[00:57:50] qualifies as coding so we'll say that so HTML5 is one of the static resources
[00:57:58] that we're going to put in here.
[00:57:59] You've already seen some of the other static files that we're going to put.
[00:58:04] So graphics files, PNGs, sound files, the markup that contains references to everything,
[00:58:14] that's HTML5, and then the code of our game, which is going to be in JavaScript.
[00:58:19] TypeScript, if you've heard of it, is a variation on JavaScript that has stronger types added
[00:58:25] to the top of it.
[00:58:27] You may have heard terms like Node.js.
[00:58:30] We won't be, strictly speaking, using Node.js or any of those things.
[00:58:35] We're just going to write JavaScript.
[00:58:37] And we're going to write a particular flavor of JavaScript that allows us to make a game using Phaser.js.
[00:58:46] So that's all coming later.
[00:58:49] Let's go back to our Flappy Bird clone.
[00:58:52] so now that I've turned on hosting I should be able to go to the website and if you don't remember it
[00:58:59] You can go to flappy and you can click on that and you can click on the actual web address and you should be able to refresh
[00:59:06] The site is configured. This address does not contain the requested file
[00:59:12] Sometimes it takes a while for it to push. I remember this being a problem. It can take up to five minutes for it to push your changes
[00:59:22] and it seems to be taking time right now doing that so it hasn't shown up and this is one reason
[00:59:32] that we will not be doing live development uh through the web browser on github and there's
[00:59:40] another reason especially if you're an educator running a class doing this and that is that a lot
[00:59:47] of people, if you have 40, 50 people and you have a limited internet connection, you may run out of
[00:59:54] space, right? You won't be able to do all of this. You might, you might not be able to do it and you
[01:00:01] might have to wait around for the hosted site. So, okay, it finally showed up. Okay. It finally
[01:00:07] showed up so I'm going to go ahead and try it and make sure it works so so here we go you can see
[01:00:22] that it's the same exact game it's just now hosted at rwxrob.github.io slash flappy it's
[01:00:29] very loud. All right, so extra bonus points in the comments if you can name where that theme song
[01:00:38] comes from. I'm not going to tell you. So yeah, spoiler alert, it's one of the best games of the
[01:00:51] late 80s ever made, ever made, ever made. It's an amazing, amazing, amazing game. Made in like
[01:00:58] under like 50 kilobytes of RAM. Okay, so let's go back to how to do all of this on your local
[01:01:08] computer. Okay, so we've been at this for an hour, so I'm going to go ahead and take a quick break.
[01:01:13] So go ahead and review all this stuff. I'm also going to read the chat. So again, I encourage you
[01:01:21] to come join me. Join me on Sundays at 10 a.m. Eastern time. If you have questions, maybe now's
[01:01:27] good time to go create a twitch account and come join me uh if you didn't see it this first account
[01:01:34] so you can be with us for the next time and be joining the party um i'm going to turn stream
[01:01:38] avatars on for a second while i take a break so come on in and play some stream avatars with us
[01:01:45] and uh i'll talk to you really quick uh we are back time to send the stream avatars away for now
[01:01:55] And we're gonna go ahead and continue.
[01:01:57] So, where were we?
[01:01:59] Well, we were looking at first a page that didn't load
[01:02:04] and now it does.
[01:02:06] So there's our skill stack game.
[01:02:08] I mean, you know, a copy of it.
[01:02:10] And here's the labby here.
[01:02:11] So, the next hour, we're gonna try to do all of this
[01:02:15] without using the internet at all.
[01:02:18] In fact, the only thing we're gonna do from the internet
[01:02:23] is install VS Code, which you may have already done
[01:02:26] because we started with that.
[01:02:29] And then we discovered we could do VS Code in the web browser,
[01:02:32] so we spent some time doing that.
[01:02:35] But you'll see really quickly that it's the same thing.
[01:02:37] We're just going to do it locally now.
[01:02:39] So it's time to pay attention if you
[01:02:41] want to be able to do all of the development
[01:02:43] to make this game without an internet connection.
[01:02:47] And I'll tell a short story about how I was forced to do
[01:02:53] this because of a bad internet connection in a private school. You'd think they would have had
[01:02:58] the money, but they didn't. And so they, originally we were going to go out to a site called REPLIT,
[01:03:05] which I'll mention here. So REPLIT, and you could go here and build a website.
[01:03:11] And I'm not going to sign in. I think you can do this without signing in.
[01:03:21] Maybe not, but what it does is it actually opens a
[01:03:24] Fully supported we have the same sort of idea, right? But as a static hosting the difference is you can actually run a server on it and
[01:03:34] People would do their editing there and they would type and it was way too slow
[01:03:39] so
[01:03:41] The conclusion of my story is that I had to
[01:03:44] redesign this approach entirely
[01:03:49] Assuming that the people making the games had nothing but their computer, which meant that at home
[01:03:56] they had to install
[01:03:58] VS Code and
[01:04:00] a tool
[01:04:02] plug-in, I'll show you how to do, that would allow them to run their game in their web browser as if it was on the
[01:04:10] Internet. And you might be asking why you wouldn't want to do this. The primary reason to do this is
[01:04:17] simply because you don't have internet. So let's say you're in the backseat coding on your game
[01:04:24] and you're going to grandma's house in Asheville, which is four hours away and it's in the mountains
[01:04:30] and there's no way to get there. And you want to do something that's profitable. You want to work
[01:04:35] on your game, right? You don't always have an internet connection. Your hotspot's not always
[01:04:39] going to be strong enough to do it. So learning how to bring your tools to you on your computer,
[01:04:47] on your local computer, your laptop, is a valuable skill. And I feel like this has been lost
[01:04:54] on current generations and current educators and current product developers because they continue
[01:05:03] to push this idea of cloud-based development and that you can't do any development unless
[01:05:11] you have an internet connection.
[01:05:12] But that's silly to me.
[01:05:15] And it's not just because I'm old.
[01:05:17] It's because it doesn't make any practical sense.
[01:05:20] Why would you limit your ability to develop something to having an internet connection?
[01:05:26] Linus Torvald is the creator of Linux, the most amazing, most important operating system
[01:05:32] of our time.
[01:05:32] also the creator of Git, created Git so that people could work on the Linux kernel
[01:05:38] without an internet connection. They can be anywhere. They have everything they need. They
[01:05:43] have the entire Git repo. They don't have to say, oh, I missed a piece. I better go check out that
[01:05:48] piece from the internet so I can work on it. And then another one, there's no dependency on the
[01:05:54] internet. And I believe that's a very powerful idea. And if for no other reason, then you don't
[01:06:00] want to wait around for something to load, which we already talked about. So when doing this
[01:06:07] development using the static website hosting on GitHub, over the many years that I've done this,
[01:06:13] the most annoying thing about that was how long you had to wait for the site to update. Because
[01:06:21] obviously they have a process that looks at all the new stuff and it updates what's being served,
[01:06:28] but it doesn't do it immediately. And there's a number of ways around that, including not hosting
[01:06:34] on GitHub, hosting someplace else, which we will talk about later on when eventually we're going
[01:06:43] to outgrow this idea of static website hosting. And we're going to need something that has a direct,
[01:06:51] really fast connection to keep everything updated. Maybe it's a tank game and the tanks
[01:06:58] are moving and two people are at different locations on the internet and they want to
[01:07:03] fight against each other. Maybe it's a million different Agario snakes that are trying to
[01:07:07] eat each other. These are, I think I'm mixing up my WebSockets games and that's what they're
[01:07:14] called by the way. WebSockets games are games that require a server, a dynamic server that's
[01:07:19] producing, that's constantly sending at light speed the information necessary for the game to
[01:07:25] render, and then the web browser is only used as a way to show that. Those games completely depend
[01:07:33] on the internet. And by the way, those games can also be developed without the internet
[01:07:39] by emulating the same thing, the internet, basically locally. What does that mean for us?
[01:07:47] That means that we're going to have VS Code to do the editing on our laptop, but we also need
[01:07:52] the equivalent of whatever GitHub Pages is, right? And that is a web server. So we're going to put a
[01:07:59] web server on our laptop. And let's talk about servers and clients for a bit. A client and a
[01:08:06] server. So you can think of this from the restaurant idea. When you go to get food at
[01:08:12] the restaurant, you are a client and you order some food up and the server brings you your food.
[01:08:18] That is the model for the internet, for the World Wide Web at least and for much more than that.
[01:08:24] There's always something requesting and that thing then gets returned.
[01:08:30] In this case, it's an HTTP request.
[01:08:33] In fact, every time you type HTTP at the beginning of a URL, a web address, you're indicating what protocol you want, which is the hypertext transfer protocol.
[01:08:47] So hypertext was a big thing back when Tim Berners-Lee invented the World Wide Web, not
[01:08:53] gore.
[01:08:54] And what it is, is hypertext just means that you can click on text and it does something.
[01:09:00] And I know it's hard to perceive this kind of idea now, but back then, the idea of being
[01:09:06] able to have text on a screen already was a big thing, but then also being able to click
[01:09:11] that text and have it do something to to hyperlink to something else was groundbreaking and i know
[01:09:18] that's very hard to think about but remember that steve jobs had to create presentations to convince
[01:09:24] people why they might want to connect their two computers together and they're really funny by
[01:09:30] the way go watch those youtube videos so when it came out it was a very novel idea that you click
[01:09:36] on this little blue link here and by the way the original hypertext was in blue
[01:09:41] you would have something underlined and that indicated something you could click
[01:09:44] on we just call that a link today but that's called a hyperlink and that's
[01:09:48] where the term h hyper t text comes from hypertext transfer protocol the
[01:09:55] transfer meaning we're gonna transfer this static asset HTML page you know the
[01:10:01] document the image or whatever and that's gonna go from the server and it's
[01:10:05] It's going to come down to your web browser, and your web browser is going to draw it for you.
[01:10:08] It's called rendering, and that is what's happening millions of times, thousands of times a second or so.
[01:10:18] You can watch all this happening, by the way, so this is probably worth talking about HTTP
[01:10:24] because we're about to emulate a server and a client on our computer,
[01:10:28] but it's important to know this concept about having the two pieces,
[01:10:33] even though they're on the same computer as opposed to one's on your computer and one's on
[01:10:36] the internet. The way you can follow this is you can actually go turn your developer tools on in
[01:10:41] your web browser, which everybody does all the time in web development. And you go down here and
[01:10:46] find developer tools. You can figure out what your hotkey is if you want to use that. And here we have
[01:10:52] the source of this page. And I don't know if we're going to do it now. We might do it later. It's
[01:11:01] actually really fun to hack web pages using this method. But the reason I'm bringing you here is
[01:11:09] because there's another thing over here called, I think, is it performance? No. Is it network?
[01:11:15] I don't remember what it's called. Okay. So one of these tabs will show you when you load up a
[01:11:28] website. So if you go to, um, where should we go? Let's go to twitch.com. No, let's go. Where should
[01:11:36] we go? Let's just go to, well, I'm trying to figure out a site we should go to. I know bls.gov.
[01:11:41] That's a fun one. All right. Look at all this stuff happening, right? So bls.gov, by the way,
[01:11:48] is a great place to go figure out if you want a job, where you want to go and all that. But did
[01:11:52] you see what happened? You can see all of the things happening at the same time. There's all
[01:11:57] of the resources being downloaded. So the takeaway here is that the developer
[01:12:02] tools are extremely powerful and useful for all kinds of things. And we're
[01:12:10] actually going to use this to hack things. So actually it reminds me of
[01:12:16] something we used to do as kids. Cookie Clicker. Is Cookie Clicker still a thing?
[01:12:23] wonder if it's still hackable welcome to cookie cooker is original idle game by blah
[01:12:29] um i got a website for lots of other games
[01:12:34] yeah the web is free okay so here's cookie cooker let's do english
[01:12:42] um i imagine they probably fixed it right now uh this is the thing where you click on it and
[01:12:53] You can see all the different things happening, right?
[01:12:55] But I don't want to give it away right now, but you can actually hack this game
[01:13:03] by changing it.
[01:13:06] And I encourage you to go really get into the developer tools.
[01:13:13] I'm not going to get into it in every way that you might want to get into it,
[01:13:16] but like get curious. This is the best way for you to learn.
[01:13:20] Go in here and study all the things that are in here.
[01:13:22] what's this memory tab for example, right? Okay, the heap snapshot, what is that about, right?
[01:13:28] Allocations and timelines. And this is the best way for you to understand how this stuff works.
[01:13:35] In fact, you can, there's a famous scene in Mr. Robot where he remembers his first hack was
[01:13:43] downloading the HTML from a website and owning it and copying it himself. It's not really hacking,
[01:13:48] is just stealing the source code because it's public and it's on the web well that's what you
[01:13:53] can see here you can see all the different things this is I might as well just keep going with this
[01:13:59] idea you can also type things directly in here console tab tab wait I can't even remember my
[01:14:14] JavaScript is really bad, you guys. It's gonna be really fun for me to do this.
[01:14:18] There you go, console.log. This is print. Hello, world. Yay! You wrote your first code.
[01:14:26] So I wanted to show you this because the reason to learn JavaScript is because
[01:14:34] every person in the world who is on the internet, who's using the web, almost
[01:14:38] every single one of them has a very powerful language available at their
[01:14:43] fingertips. In fact, it's so powerful that there are school districts who block the use of the dev
[01:14:50] tools, period. Because you can go in here and modify stuff, and you know where I'm going with
[01:14:57] this, right? And you can experiment with things, you can play with things. I may know a person who
[01:15:07] altered their grades by using Inspect Element and showed them to their parents with them hitting
[01:15:13] refreshed, which would throw away. That actually happened because I showed them how to do this.
[01:15:19] So the point is, is that there's this very powerful JavaScript command line, and you can
[01:15:26] use JavaScript. You can actually write code. You can change everything about it. You have full
[01:15:31] control of anything running in your web browser. You really do. You have full control of it,
[01:15:37] and you can see what different things are happening. I will tell you this, unless they've
[01:15:43] change this, you can give yourself unlimited cookies. So I'm going to give that up, put that
[01:15:50] up there as a challenge to see if you can figure out how to do it. I've had students discover on
[01:15:56] Code Combat. They went to codecombat.org and they identified a way to give themselves free armor,
[01:16:03] like dragon armor, which you'd usually have to pay five bucks for. And they were able to give
[01:16:07] themselves that armor for free because they learned how to hack the game because the game
[01:16:12] was written poorly, so that it depended on local storage, which is right here, or storage,
[01:16:21] memory. It depended on local storage instead of, wait, this is profiling, I haven't seen this
[01:16:29] before, allocation on, it depended on local storage as opposed to synchronized local storage
[01:16:36] with what's on the server side, which you control. So this is all relevant because it talks about
[01:16:41] how you can use your developer tools to learn about static resources and dynamic dynamic resources
[01:16:47] as well as modify them debug them fix them and own them hack them if you want so
[01:16:57] one of the most important things you're going to be looking at is inspect element so
[01:17:03] you know you can go to you know you can actually change anything on this screen
[01:17:12] with this so delicious sprockets bakery let's right click on that and do inspect
[01:17:18] okay so you can see here that this element is not created dynamically or if it is by the time
[01:17:26] it hits our web browser it's a div they call this div soup modern web development has become
[01:17:33] div soup. Div is just a division, a divider. It's just a way to break up stuff. And the way it gets
[01:17:39] rendered on the screen at this level is so disconnected from the original idea of HTML,
[01:17:45] which we will talk about later, that it doesn't even look like HTML anymore. To Tim Berners-Lee's
[01:17:52] great chagrin, he's written a lot about the downfall of the web. And that does lead me to
[01:17:57] quick conversation very quickly about the three main types of web usage you have web documents
[01:18:06] that's they're just basically things you read you and that's the original form of the web which
[01:18:13] i won't get into but it create was created by the cern supercomputing center to help people avoid
[01:18:20] using massive emails and basically putting emails all in one place and being able to search them and
[01:18:25] access them by clicking on them, clicking on a hyperlink and having it go to a different email.
[01:18:30] And fun fact, the underlying protocol for HTTP, the format of those static files is still email.
[01:18:39] And so you have these MIME encapsulated files that are email. It's basically when you look at
[01:18:45] an HTML, if you were to look at an HTTP request, you would see the request for what is basically
[01:18:52] an email and that's had a lot of stuff added to it over the years and which is
[01:18:57] kind of cool if you like that kind of spelunking and where stuff came from and
[01:19:01] you know history but you can right click on this and then you can actually change
[01:19:06] it so we're gonna say edit you can either edit that to read or edit the
[01:19:11] HTML we're gonna go actually let's do edit you can add more edit the HTML okay
[01:19:20] So we can say, a baker can say Mr. Rob's Bakery and click off on it and it will save it.
[01:19:29] And now you can see I just changed it.
[01:19:31] Every time I show this to somebody for the first time, they have a lot of fun with this.
[01:19:35] And we have spent probably more time than we should have playing around with this,
[01:19:40] including going to news sites and stuff and changing pictures to Barney the dinosaur or something.
[01:19:50] You can change it to say anything, and that includes, you know, your site for your grades, apparently.
[01:19:56] So I have discovered a lot.
[01:20:00] I've had kids discover this, and I've discovered it myself.
[01:20:03] There have been a couple of sites out there that are designed.
[01:20:06] Some of these tests, in fact, at the private school that I went to, that I taught at, they use a grading system.
[01:20:16] They use a test taking system where the answer to the test was embedded in the webpage, which
[01:20:24] is a cardinal sin of web development.
[01:20:27] That's like putting a password in your webpage and thinking it's safe just because it can't
[01:20:33] be seen.
[01:20:34] Security through obscurity, which never, ever works.
[01:20:38] So you could go in there and look at the correct answer.
[01:20:44] So the entire school district, instead of buying a product that wasn't absolute crap,
[01:20:49] they decided to shut down DevTools from everyone, assuming that nobody would be able to see the
[01:20:57] answers. But all the people had to do was open the same website at home from a web browser where
[01:21:02] that was not shut down and they could see all the answers and write them down and go back and take
[01:21:05] the test. The level of idiocy that I've seen based on not understanding how technology works
[01:21:14] from people who are spending millions of dollars for software to run in the school district
[01:21:19] is astounding. It's absolutely astounding. So now you know. Now you know how to hack
[01:21:24] software by doing Inspect Element. It's not even hacking. It's not illegal. Nothing about it is
[01:21:31] wrong. So if you happen to find a bug... And by the way, when I told you about those kids who
[01:21:37] found the Code Combat thing, I immediately... I had regular meetings with the people who created
[01:21:41] Code Combat. And I went to them and I said, hey, you got a problem here. People are giving
[01:21:46] themselves, you know, $5 Dragon Armor for free because they know how to go in there and change
[01:21:51] it. And their decision, instead of fixing it, was, oh, that's okay. If they figure out how to do
[01:21:56] that, we're fine with that. And I said, so you don't mind if I use this as an opportunity to
[01:22:01] teach them about Inspect Element? And they went, absolutely, that's fine. So I'm not going to show
[01:22:07] you how to do it because this is a public internet video. And I really hope they've closed that bug
[01:22:13] right now. But this goes for larger sites too. There's many sites that you'll find that have
[01:22:18] got problems with this. And it's probably time right now to push the idea of hacking and security.
[01:22:26] If this kind of thing makes you happy, if that tickles your fancy, if you like making stuff do
[01:22:35] things that's not supposed to do. That's the definition of hacking. And I strongly encourage
[01:22:41] you to join us for the 10 o'clock hacking stuff that we're going to be doing, that we started
[01:22:47] already on Saturdays. And even though that does not cover web hacking very much, if you were to
[01:22:54] go to Hack the Box or any number of these hacker sites out there, you'll see that probably 50 to
[01:23:02] eighty percent of all actual hacking is based on the web so understanding how
[01:23:08] all of this stuff works is really important and there are really advanced
[01:23:12] tools that will pretend it to be clients that can come down and do all kinds of
[01:23:18] amazing things so if that's stuff interests you you can come back for the
[01:23:21] hacking so back to this we I wanted to show you this because I wanted to show
[01:23:24] you inspect element I wanted to show you that this stuff can be served up from
[01:23:28] anywhere. And I showed you a sample page that you can go try to hack if you want to and learn about
[01:23:34] all of the dev tools. But most importantly, I wanted you to see all of the HTTP transfers
[01:23:39] happening as they happen by clicking on network and seeing all of these things. So you see every
[01:23:48] one of these resources is being downloaded. They all have different names. Some of them are kind
[01:23:52] of obvious. You see the different status messages, 200 being a success. That means it made it down.
[01:23:59] It'll tell you how fast it came down and what type of thing it is. These are all important
[01:24:05] things that you're eventually going to need to know. And I hope that was fun. I hope understanding
[01:24:11] what's going on behind the scenes of any webpage is still fun for you. But let's get on with the
[01:24:16] fun of modding or hacking our Flappy Birds. Yeah, that's right. So in fact, let's try one right
[01:24:26] away. Let's see if we can find a resource here. We probably can't. I kind of wanted to open one
[01:24:35] of these PNG files and use it in my Flappy Birds. If it's on the internet, it can be hacked into
[01:24:43] your flappy bird i don't see anyone right now though how about this one what's this okay jimmy
[01:24:49] ruth all right so this is uh this is a static resource that anybody can grab and um let's hack
[01:24:59] my flappy bird so that's the skill stack one let's do mine let's go here and
[01:25:09] we're going to right click and inspect image so here you're going to see the same thing
[01:25:15] we see a very simple web page all this dark reader stuff is coming because it's the black
[01:25:20] background i can actually get rid of that it might make it white though nope it's good okay
[01:25:25] so that's good that got rid of a lot of the extra stuff the plugins when you have it when
[01:25:30] you have an html plugin up here it actually changes what's in here and it was a little
[01:25:34] that over complicated what's here right and here's something cool if you if you go to the console
[01:25:39] There's a special message printed out phaser pixie.js web GL, right? So pixie is is being used by phaser
[01:25:47] And here it says booting the flap compliments of skill stack
[01:25:51] So this is all generate even tells you the line it was generated on you can go in here
[01:25:56] There's the flap diversity. Here's our assets. We have the JavaScript here
[01:25:59] Let's actually open this so we can read it and have some interesting stuff
[01:26:03] This is the very source code that was used. We're going to be writing this code
[01:26:08] But for right now, we're just hacking the code.
[01:26:10] This is where you can see the JavaScript is being written.
[01:26:13] We're using the old school method of boot prototype for JavaScript, which we'll get into a lot later.
[01:26:19] This is not going to be a here's how you write JavaScript from scratch class.
[01:26:26] This is more about using the minimal amount of JavaScript you need to get the game going to make it fun.
[01:26:33] today and we're just modding it but it's intended to be a way to motivate you to want to go learn it
[01:26:38] on your own and there's lots of ways to learn it so you know we will we will learn some of it but
[01:26:44] that's it you can also see that there's this other phaser.js thing here what's that about right well
[01:26:49] this is the actual game engine so this is the the game engine that is from uh it's pretty long
[01:27:00] this is the actual game engine that is loaded up that runs your game there's something very
[01:27:04] important to notice here this is the non-obfuscated version in other words it is
[01:27:11] very easy to read so you can go understand it there is a occasionally when you run across
[01:27:17] javascript on here let's let's let's find a cookie clickers one the javascript will be completely
[01:27:22] unreadable and they do that on purpose they do that so you won't steal it uh but they also do
[01:27:28] it just to save space because everything that downloads takes time and so they want it to go
[01:27:33] faster so occasionally you'll run across a piece of javascript that's really long so here's one
[01:27:39] let's look at this one off-screen document locale uh i don't know if any of these javascript files
[01:27:46] are going to be long but let's go ahead and look uh and see so uh here's the javascript this is a
[01:27:54] requests that shows you what the request was made, how it came in. Oh, that's an extension.
[01:27:58] That's a Chrome extension. Huh. These are vendor Chrome extensions. Where are they coming from?
[01:28:05] These are, these things are from, uh, my, some of my extensions. I think they might,
[01:28:16] they might be, some of them might be following me or tattling on me. You got to be careful with
[01:28:23] plugins because these things run in your browser which means that every single
[01:28:26] website you visit they have visibility to it. So this is now you kind of
[01:28:31] understand that. This is interesting it looks like there's an Adobe thing going
[01:28:38] on here. I mean you want to make a game I know but I'm kind of being pulled into
[01:28:43] this. Preview yeah so here is some more this looks like this code
[01:28:53] was was not obfuscated let's see if we can find something that has been
[01:28:59] obfuscated that's not obfuscated looks like none of it is there might Chrome
[01:29:05] might have added an automatic deobfuscator which takes really
[01:29:09] complicated hard-to-read code and makes it so you can read it the only way for
[01:29:13] us to know that is to actually download that in some other way. And no it's not.
[01:29:26] Here we go. So here's the sources panel. So this is all this stuff. What is up
[01:29:31] with all this Adobe Acrobat stuff? Do I have an Acrobat plug-in?
[01:29:42] I do. Okay. Well, there you go. Let's remove that for right now. Actually, let's just turn it off.
[01:29:49] I'm going to get rid of it. I don't need it removed. All of that code was from Adobe,
[01:30:00] and that's like way more than it should have done. I'm going to reload this page and get rid of it.
[01:30:06] Okay, it's gone now. Dark reader is here now. U block is there, and embed is there.
[01:30:12] Where's the cookie cooker stuff?
[01:30:21] Okay, here we go.
[01:30:38] So that was apparently was just top.
[01:30:40] There's darkreader, cdn.
[01:30:43] Okay, so this stuff is, this is probably it.
[01:30:46] There you go.
[01:30:49] That's the cookie clicker code.
[01:30:50] cookieconsent.min.js.
[01:30:53] Okay, so this is, this looks like they have added,
[01:30:57] this is interesting to me, really interesting to me.
[01:30:59] They have added a deobfuscator so that you can read the code.
[01:31:07] If you were to look at the original code, which is probably this, yeah, there it is.
[01:31:13] This is what the code actually looks like, okay?
[01:31:18] And what they've done is they've squished it into something that's completely unreadable
[01:31:26] so that it downloads as fast as possible.
[01:31:28] And by clicking this, you can see the actual source code, which is really cool.
[01:31:32] I don't believe that was in 10 years ago when I was doing this.
[01:31:36] I think that that view is, I mean, maybe it was, I just didn't know.
[01:31:40] So now you know.
[01:31:42] Now you know how to use this, the dev tools to go in and look at everything that's happening.
[01:31:47] When I first started all of this, I learned really quickly that the best way to learn
[01:31:54] how to make a thing is to study how something works that already exists and learn from it.
[01:32:00] It's way better than reading a book about it.
[01:32:02] So now you know how to do that.
[01:32:05] Let's take all of that knowledge and put that to the test by, first of all, modifying Flappy,
[01:32:13] and secondly, getting this to run locally, and then make a change, make a relatively small change.
[01:32:20] So here's, in fact, this one has, remember I said about being obfuscated?
[01:32:26] So in this case, the phaser.js that's in the game is not obfuscated because I deliberately put the one that was long form,
[01:32:34] so people could read it if they wanted.
[01:32:36] Remember I talked about Pixie being separate from Phaser.
[01:32:39] Pixie is a rendering engine.
[01:32:41] It has no physics or any of the other game stuff.
[01:32:44] That's why Phaser uses it, but Phaser depends on it.
[01:32:47] So then we're going to go to Flappy.js.
[01:32:49] This is the code that I actually wrote from scratch by hand with no AI
[01:32:54] to create the Flappy Bird game.
[01:32:57] And if you go to the top of it,
[01:33:00] You can see some stuff that I deliberately made very hackable.
[01:33:05] So you can immediately go to this page and you can hack all kinds of fun things.
[01:33:12] So you can start by, I don't know, making him, making the Flappy Bird thing go crazy, crazy fast or jump completely off the map.
[01:33:24] These are all things that you can play with.
[01:33:27] We're not going to do all of them.
[01:33:29] want you to have fun experimenting with this this is why i put this together so you could say stuff
[01:33:35] like um let's make the gravity uh slightly heavier let's make it let's make there be 1500 i know
[01:33:45] let's make gravity about let's make gravity 2000. wait why is it not letting me edit it
[01:33:59] it's not letting me edit it why not if it takes too long I'll I'll pause the video I
[01:34:09] don't remember how come it's not letting me do that that's interesting that's new
[01:34:23] they used to let you edit that I wonder if they change that for some security reason
[01:34:27] I need to turn my chat on in case my chat knows the way to do it and they can help me.
[01:34:40] Let me pause and I'll look at this for a little bit and I'll let you know what I found.
[01:34:48] so it appears that they have made it much harder to hack things on the web live particularly
[01:34:57] javascript sorts of things i was able to change the gravity here and not have it pick up and if
[01:35:04] you know how to do this easily i'm not talking somebody has already suggested a whole bunch of
[01:35:09] javascript you can add to your page to make any of these pages editable um i will say that in the
[01:35:15] past, you could go in here and just type in a number here, and that would get picked up, and
[01:35:20] then it would immediately work in the web browser. But then as soon as you reload the page, you lose
[01:35:27] everything, right? You'd reload the page, and you'd lose all your changes, both to the inspect element,
[01:35:31] which we did change successfully, but it hasn't allowed us to change anything in the JavaScript.
[01:35:36] There's probably a way to do it that I don't know, but it's kind of a waste of time anyway,
[01:35:40] because as soon as you hit reload, you're going to lose all that fun work. So let's jump right
[01:35:45] ahead to show you how to make an actual copy of it that you can change. And it's worth noting that
[01:35:53] the Chrome web browser, when I went to make the change, it asked me to create an overlay
[01:35:57] in a different place, which I did. But another way to do that is to copy all of that locally
[01:36:05] and then make all those changes and then synchronize them so that you actually can
[01:36:08] keep your changes around. So let's jump ahead to that. So the next task we have is the original
[01:36:14] task which is to get this game on my computer so we've already installed vs code um and we're
[01:36:22] going to leave these other things alone for now we're going to go to vs code and to our installation
[01:36:28] and we're going to find uh it's still logged into my western thing so we are going to get the project
[01:36:42] and pull it down to our computer. I'm pausing because there's a lot of ways to do this.
[01:36:49] Some of them are graphical, some of them require the terminal.
[01:36:53] I feel like introducing the terminal to you at this time might not be a bad idea,
[01:37:01] but you would have to install some software and stuff. So let's see if we can do the whole thing
[01:37:08] just using vscode from your computer and let's try that so let's make these workspaces workspaces
[01:37:18] in vscode are the places where you're doing your thing that's we're going to have a workspace
[01:37:21] from our game but we need to have that workspace synchronized with something that we made on the
[01:37:28] web okay so let's actually start there let's go up to our github and here's our flappy clone right
[01:37:38] we made a flappy cone now we want to make changes to this so how do we do that we need to pull this
[01:37:45] down and there's actually some hints about this here so here's the code space is saying that we
[01:37:54] were using before where we're editing the whole thing online but because it's too slow and it's
[01:38:00] only in the web we want to do it locally so we're going to go back to local and there are three
[01:38:07] different things you can do here: HDBS, SSH, or GitHub CLI. You can also, if you want to,
[01:38:14] you can just download the zip file, which is a container of a file that has all the files in it.
[01:38:22] You can just extract them and start working from that if you want to. That might be the easiest
[01:38:29] thing to do, but there are a lot of different ways to do it. There is a way, however, to clone
[01:38:43] this, and I'm pretty sure if we go into VS Code, we can find it under a new project.
[01:38:58] I am trying to find that
[01:39:00] right now
[01:39:03] This is the all this stuff is based on my other project, so it thinks I'm in this current project. I'm trying to find a new project
[01:39:11] I'm trying to make a new project and I haven't done this in a while
[01:39:17] the way to do this just that I know how to do is you go to the command line and
[01:39:23] You do github and you get pull the thing and then you open it with VS code and you work at it that way
[01:39:29] But you don't know how to do that because we haven't done the terminal stuff yet
[01:39:32] And I'm looking for a way to do that that doesn't involve the terminal just yet
[01:39:37] I do want to show you how to do the terminal, but I'm looking for an alternative to that
[01:39:42] So it starts with me opening up a new project that is not this
[01:39:50] and if we open up a new window it should it should probably okay all right there we go let's do that
[01:39:54] let's open a brand new window I think that's probably what you have already uh you've already
[01:40:00] got a window like this right so that's not going to hurt us at all um it's really small though
[01:40:08] okay so I'm going to zoom in on it I suspect this is probably what you're seeing uh we don't want
[01:40:17] to open the terminal. We're not going to use the terminal. That's what I'm trying to say.
[01:40:19] Okay, here we go. This is what I was looking for. I'm glad, okay, I got confused because I had
[01:40:24] another project open, but there's a good chance that this is what, you're just open VS Code and
[01:40:28] you're like, Mr. Rob, this is really easy. It's right there. So click here, right here, it says
[01:40:33] clone a Git repo. So we're going to click on clone a Git repo, clone the GitHub from GitHub,
[01:40:39] provide the URL. So we can paste in this URL and clone from URL blah, and it will clone, let's see,
[01:40:49] choose a folder to clone. No, we don't want to do that. We don't want to do that.
[01:40:56] Clone a Git repo, clone from GitHub, remote sources. Wants to sign in using GitHub. Okay,
[01:41:07] So Visual Studio Code wants to sign in using GitHub.
[01:41:09] We're going to click on Allow.
[01:41:12] Select this account.
[01:41:13] This is the account I want to use.
[01:41:15] OK, let's try it again.
[01:41:17] This is all new stuff to me because this was not there before.
[01:41:20] So clone from GitHub.
[01:41:23] All right, hey, cool.
[01:41:24] It even tells us what projects are.
[01:41:25] I knew it was going to be something like that.
[01:41:28] So there it is.
[01:41:29] It found our new game.
[01:41:31] We're going to put that on there.
[01:41:33] it's asking us where it wants us to put it and it says select a repository
[01:41:40] destination so these are the directories this is my home directory I'm gonna put
[01:41:48] it where should we put it if I put on my desktop it's gonna put it in the cloud
[01:41:53] which I don't want so I do have a directory called repos that I created
[01:42:00] let's go in there i have a directory called github.com which you can make and then i have
[01:42:05] a directory called rfx rob i'm going to go into that and then i and here i have another directory
[01:42:10] called dot which contains my dot files so that path if you look at it it's kind of hard to see
[01:42:16] but if you look at the path repos github.com rfx rob those directories those folders uh match the
[01:42:23] url so therefore when you clone different repos over time you don't have conflicts so i'm going
[01:42:30] going to say I want to put it in here, and I'm not sure it's going to make the name or not. I don't
[01:42:39] know if I need to type the name here, so I'm going to leave it at this level and see what happens.
[01:42:42] Select the repo destination. Okay, so it says it's cloning the Git repo, and would you like to open
[01:42:49] the repository? Yes, open. So here is our repo. I don't know what the chat's about. This is AI
[01:42:58] stuff. We're going to close that for now. You can see we've got all our assets here. And I suspect
[01:43:03] if we open up the file, if we open the folder, yes. Okay. So it created a folder next to my other
[01:43:12] folder called Flappy. So the only difference between what I did and what you would do here
[01:43:17] is you probably need to make these directories, repos, github.com, your name, and then go into
[01:43:23] there and boom you can you can have that if you needed to go into that folder for any reason
[01:43:29] uh and and open it which there's lots of reasons for this later that we'll talk about for example
[01:43:36] adding assets you could go in there and open the stuff in there all right so this is not a an image
[01:43:42] editor this is a code editor so we're going to have to deal with images later but for right now
[01:43:48] it's a restriction mode is intended for safe code browsing trust this folder and enable users
[01:43:53] Is intended for safe code browsing
[01:43:55] Trust this folder to enable all features
[01:43:58] Yeah, why would I not?
[01:44:02] Okay, trust
[01:44:04] Add folder
[01:44:10] No, it's it's already trusted, right?
[01:44:15] Yeah, so
[01:44:20] So here we go. We're gonna close this
[01:44:23] and we've got all this good stuff here and we see now the html we see the phaser that we saw before
[01:44:32] we saw the flappy.js here and as you can probably guess we can change the gravity
[01:44:37] to whatever we want now because we it's our own thing okay so we're getting ready to make
[01:44:44] all those changes right now but first of all let's get the game to run on our computer locally
[01:44:49] Yay. Hi, Tanifa. So we're going to run it on our own and do some fun stuff with it. Okay.
[01:44:58] Yeah, this is some other stuff I had from long ago. All right. So what do we, how do we get it
[01:45:07] to run, right? You can't just, here's the HTML, but how do I get it to run? There's no run it,
[01:45:12] right? So for this, we have to add a plugin. And by the way, there's a number of other plugins that
[01:45:19] I already have in VS Code that are providing for the colors.
[01:45:22] Somebody's going to ask me right away,
[01:45:24] how do I change the colors?
[01:45:25] And you can actually change the colors right here
[01:45:28] by going to the themes and then picking a color theme
[01:45:31] from one of the existing ones.
[01:45:33] Or you can add a plugin for themes.
[01:45:35] So we're about to open plugins so that we can view our stuff.
[01:45:39] But at the same time, you can go see some
[01:45:41] of the other plugins that are out there.
[01:45:43] One of the reasons VS Code is so popular
[01:45:45] because of the huge huge ecosystem of plugins that are out there but you know
[01:45:50] be careful out there folks there are a lot of plugins that are hacks I imagine
[01:45:55] they vet them somewhat but so here's the different Groovebox themes and if you
[01:46:01] were to go to my theme selection you would see that my current theme is
[01:46:05] Groovebox dark soft if you wanted to reproduce mine but there's a lot of good
[01:46:09] ones in fact the Flappy Bird game itself is based on Solarize oh my gosh I
[01:46:14] am so sorry for that. It's based on Solarize Dark, not Solarize Light. Where is Solarize Dark?
[01:46:22] There it is. It's based on Solarize Dark. So Solarize Dark is, if it looks familiar,
[01:46:29] that's because that is the theme that was used in the game back when the theme was also my color
[01:46:35] palette for my work. So I'm going to go back and change my theme back to my Groovebox, which
[01:46:40] I prefer, obviously. Uh, oh boy, what is that? Should we do a Christmas one? There's a really
[01:46:48] great red one. There is a really, really great all red one. It's just so gaudy, but it's so fun
[01:46:55] for Christmas. Probably not a good idea. Let's do a Groovebox dark. Did I do soft? Soft. Yeah,
[01:47:01] let's do soft. So, so here's my Groovebox theme. Um, you can add the theme. How did you add it?
[01:47:09] right? So you can search the marketplace for things. You can say group box or if you want to
[01:47:16] search where you find all the group box themes. But we are going to look for a server. We're looking
[01:47:22] for something that acts like a web browsing server. Now, to be fair, there are servers that
[01:47:30] will render this HTML as a document, but they are not the same as running a server.
[01:47:39] And there's some things in Phaser that you can't do unless you have a server.
[01:47:44] For security reasons, it detects whether it's being used as a server or it's being opened
[01:47:48] as a file.
[01:47:49] So we need to have a server, something that looks like a server, at least on our local
[01:47:54] computer.
[01:47:55] So we're going to search for HTTP server. How about this? Let's search for web server.
[01:48:02] Okay, here we go. Preview web page on web server. Now, somebody in the comments is probably going
[01:48:10] to say, they added that years ago. It's built into VS Code. You just don't know about it,
[01:48:14] old man. And I want to know. So please write it there and let me know where it is. But in the
[01:48:19] old days, we would have to go back and find it 10 years ago. So we're going to go find the best
[01:48:24] server html live server this is probably the one that i like uh in my documentation i refer to live
[01:48:32] server a lot um this one has 152k uh likes at four stars uh we have jsp previews got 2k downloads
[01:48:42] this is how many downloads this is how many stars um i'm pretty sure that's the one that we want but
[01:48:48] there are other live servers out there. LiveServerLite
[01:48:52] with auto-reloads, HTTPS support, static web server
[01:48:56] for development and testing. That looks really good. Five stars,
[01:49:00] 5k downloads. You can try the different ones and
[01:49:04] you can always change them up. I think
[01:49:08] this is probably, LiveServerLite's probably the one
[01:49:11] I think the reason they use the name, because I remember the name is LiveServer.
[01:49:16] Okay, this is clearly the one
[01:49:18] This is clearly the one that I used to use. This is 85 million downloads
[01:49:24] And it's been around at least for 10 years at that point and it's got 4.5 and so so we're gonna put that on
[01:49:30] We're gonna install that plug-in. We're gonna trust the publisher
[01:49:34] You know and
[01:49:38] We now have it in our system. It has installing
[01:49:44] It's all on. It's actually running. We don't have to uninstall it. We can read about it if we want, but here it goes.
[01:49:52] It tells you what's up, and it shows you how to preview it. It gives you a preview thing.
[01:49:55] And so here's our website. So let's close this plug-in to go back to our editor, and there's Flappy.
[01:50:03] So here's JS. This is the main HTML page, HTML5 page. We're raw-dogging HTML, absolutely.
[01:50:10] So, we're not doing a lot of HTML. It's mostly JavaScript. So, HTML itself is the language, you know, hypertext. Remember, we talked about HTTP, hypertext HTML, hypertext transfer protocol, and hypertext markup language.
[01:50:33] And I talked about markdown before. Markdown is sort of throwing shade at markup because markdown is much easier to read and it was designed to be readable. It was made by a bunch of writers and artists who wanted to make web pages without having to learn HTML or at least not write it every time.
[01:50:54] So they made markdown, which then gets converted to markup, because as you can see, markup is pretty complicated.
[01:51:00] We've already seen that by inspecting element on other pages.
[01:51:03] And you can see that the HTML of our page here is rather simple, which is somewhat ironic,
[01:51:09] because the vernacular for referring to these type of web games continues to be HTML5 game.
[01:51:17] So, and the reason it's called HTML5 is because HTML5 brought in things called Canvas and these
[01:51:26] elements which allow games to be rendered really quickly, even in 3D, and that was enabled
[01:51:33] by HTML5.
[01:51:34] So, that happened decades ago, but their name still persists.
[01:51:42] You could call it a web game, but it's actually called an HTML5 game.
[01:51:46] And the reason is because it's using an element called a canvas, which is just a section of
[01:51:51] the web page that you then have to set that, and that then becomes a part of the game.
[01:51:58] And then HTML5 hands over, yeah, with, yeah, it made, the HTML5 game hands over that section
[01:52:10] of the web page to the game engine, and then that does whatever it wants.
[01:52:14] And that's all done with Pixie.
[01:52:16] that's what pixie.js does. It's the rendering part of the engine for phaser. And then phaser
[01:52:22] adds things like physics and mouse clicks and all that. All right, so this is very simple,
[01:52:30] HTML, but it's good because it gives you the structure of a document. We have the dog type
[01:52:35] declared up above. Any HTML5 game just uses HTML here. It's not even worth mentioning what used to
[01:52:41] be there before. So here we have HTML as the overall, the head and the bottom one. And then
[01:52:50] we have the head. So there are two parts to any HTML document. There's the head, which is all the
[01:52:56] data that goes into the title. That's the only visible part of the head information. The rest of
[01:53:02] it is just information about the page, about how to go to get things that are going to be used on
[01:53:08] the page. Dependencies, we'll call them. But then usually there's another piece down here
[01:53:14] called a doc. And I'm kind of getting ahead of myself. There's the head and then there's the
[01:53:22] body. And because we're using VS Code, it's like showing us all kinds of things. But I want to put
[01:53:28] this there on purpose. In fact, let's go ahead and comment these out. Let's comment all of those.
[01:53:35] And I believe there used to be, isn't there a comment out?
[01:53:40] Where's that command palette?
[01:53:43] I don't remember it.
[01:53:44] We're going to say add line comment.
[01:53:47] Okay, so, yeah.
[01:53:50] We commented all of that out.
[01:53:52] And you can actually, there's probably a hotkey for that.
[01:53:56] I didn't look at it.
[01:53:56] So that's turned off now, right?
[01:53:59] So now we just have a plain old webpage.
[01:54:01] And I know we were supposed to be modifying Flappy Bird,
[01:54:04] But we're doing this because we want to test our live server in a simple way.
[01:54:09] So let's go ahead and start up our...
[01:54:12] Now, by the way, you see we have a change queued up here, right?
[01:54:15] We're going to come back to that later.
[01:54:17] It's waiting for us to commit the change that we just made.
[01:54:20] So let's go ahead and show this, and let's see how we would do that.
[01:54:25] How would you do that?
[01:54:26] Open an integrated browser.
[01:54:29] That's interesting.
[01:54:33] So there's an integrated web browser, but this is not good enough. I'm so sorry for the flashbang
[01:54:37] I am really really sorry, but you're going to be getting a lot of that
[01:54:40] The thing is take care into account you see that it says file at the beginning
[01:54:45] so
[01:54:47] Anything you can this is a URL. Let's see the three slashes
[01:54:51] You can have just like a web URL HTTP that just says go out to the web to get it
[01:54:56] That means there needs to be a web server, but you don't need a web server
[01:54:59] most web browsers you can just put file and it will open it. The problem with
[01:55:03] that is that that's not secure enough for Phaser. Phaser sees an open file like
[01:55:10] that, it's like, "Nope, nope, you got to have a web server. I'm sorry. If you don't
[01:55:14] have a web server, you don't get to play." So I'm gonna jump ahead and we're not
[01:55:19] gonna do that. We're gonna look for the plugin that we downloaded so that we
[01:55:24] can use that plugin and reopen editor with integrated browser there's
[01:55:30] probably something here to do I think if we right-click on it I'm finding it with
[01:55:35] you open in the terminal open in the browser open with live server what about
[01:55:41] that let's try that open with live server if we'll see what happens oh my
[01:55:46] gosh okay so this is really cool because now I don't have to see all the white
[01:55:52] because it applied the change in my actual server. And you see here, see the address? I know it's kind
[01:56:00] of small, but look closely at the address. 127.0.0.1 colon 5500 slash index.html. Let's talk about
[01:56:12] web addresses and URLs for a moment. And I know you want to get on to seeing the game, but let's
[01:56:18] just talk about what that is doing, okay? So, there's a saying, there's no place like home,
[01:56:24] right? And I used to have a mat at my school that said there's no place like 127.0.0.1.
[01:56:32] So, use that to remember that the address for home, in this case your computer, is 127.0.0.1.
[01:56:46] That IP address, IP stands for Internet Protocol.
[01:56:50] The Internet Protocol is the instructions and the technology that allow things to communicate.
[01:56:57] And basically, you can imagine everything that travels over the web is all getting cut into little tiny pieces called packets.
[01:57:03] And those things are flying over the Internet, over all kinds of fiber and copper wires at light speed.
[01:57:11] And they're landing in your computer and they're getting reassembled to show you your thing.
[01:57:16] And that's what IP is.
[01:57:18] And if you ever hear about an IP packet, that's what we're talking about.
[01:57:23] IP packets are just these little packets that get thrown around.
[01:57:27] And just a little bit more networking.
[01:57:29] Please don't get too bored.
[01:57:30] So, yeah.
[01:57:34] So you have all of these packets flying around, and there needs to be some way to control all those packets flying around, right?
[01:57:42] So you can think of it sort of like an email, sort of like a postal mail system at Lightspeed.
[01:57:49] They all have addresses, they have places they need to go, and not only do they have
[01:57:53] places they need to go, but they have doors on the buildings of the places they have to
[01:57:58] go, and those doors are called ports.
[01:58:00] And ports are, you can think of the French word port, which means door.
[01:58:04] So the port in this case is 5500.
[01:58:09] So there are, what is this, 10 to the 8th, I think, how many total ports are there on
[01:58:16] any given machine?
[01:58:17] And specifically, any given internet device is connected to the machine.
[01:58:22] So on my computer here, I know you can't see it, but when you have anything that connects
[01:58:27] to the internet, that device that connects, so if you're in Wi-Fi, that device connects
[01:58:32] to the internet.
[01:58:33] That's called a network interface.
[01:58:38] You'll sometimes hear the term network interface card or network interface controller card.
[01:58:43] There's a great debate about whether NIC means controller or card, and I'm not going to go
[01:58:47] there, but all of those things connect to the internet.
[01:58:51] And they are basically, those things that connect to the internet have a certain number
[01:58:58] of doors based on this particular protocol, IP protocol.
[01:59:04] There are other protocols, but IP is the only one that matters.
[01:59:08] And IP is traveling over something called the Ethernet, which is the hardware protocol
[01:59:14] that says, okay, this is the signals at the electronic level that are sending things back
[01:59:23] and forth.
[01:59:23] Without leaving this topic, I know I haven't dived too deeply into this already for you,
[01:59:28] but it's really important to understand this, not just for gaming, because gaming, you're
[01:59:33] like, well, what's your ping, dude?
[01:59:34] Right?
[01:59:35] It'll say what your ping is.
[01:59:37] It'll give you a little number.
[01:59:38] that number is how fast it took an ICMP packet, which is a type of IP packet, to travel from your
[01:59:46] computer to the server and back, just like a submarine. That's why it's called a ping.
[01:59:50] So that number, your latency, if you get like a 62 ping, right, that's really great.
[01:59:58] So one little thing I want to kind of entice you here. It's the last thing I'll do, I promise.
[02:00:04] But when you get on the terminal, okay, actually you can do this in your VS Code.
[02:00:08] So you go into your VS Code, open your terminal, which is control back tick.
[02:00:12] You can open this up.
[02:00:14] You can do it in PowerShell.
[02:00:15] I'm in WSL right now, but let's go ahead and do it in PowerShell.
[02:00:18] I'm going to open a PowerShell window so that it looks like you.
[02:00:22] So you can do this.
[02:00:23] You can say, how fast does it take to get to, say, google.com?
[02:00:28] What's the ping rate?
[02:00:29] And you can count how fast these packets travel back and forth, right?
[02:00:34] And there are a lot of other cool, fun programs that you can use to do this.
[02:00:39] So another one is called Curl.
[02:00:40] I wonder if Curl's on here.
[02:00:41] Nope, it's not.
[02:00:42] Okay, it is.
[02:00:43] Okay, so we're going to do curlgoogle.com.
[02:00:47] Yes to all, A.
[02:00:51] All right, so this is all of the content that came back from the,
[02:01:01] remember that stuff we were looking at? Packets are layer three. Yep, I know they are, but we're
[02:01:06] not going to get into that. So somebody in the chat, I knew they would. Somebody in the comments
[02:01:10] is going to say it below. They're like, dude, you're oversimplifying this crap. You can't talk
[02:01:13] about it unless you talk about all five or eight or 10 network layers, depending on which
[02:01:18] division of the network you have. So I don't want to get people too confused by this. They just want
[02:01:27] to make Flappy Bird clone, but I do want to use it as an opportunity to talk about how
[02:01:31] the internet works. That's the point. So curl stands for CURL. That means URL, go get that
[02:01:37] universal locator. It's basically the same thing that we saw happening in our web browser when we
[02:01:42] clicked on the network tab in DevTools, and it had showed all the stuff that was traveling.
[02:01:46] You can do that for one single request with the command called curl, and then you, but you also
[02:01:55] have ping, and that tells you how fast your response time is. And I'm going to give you
[02:01:59] a fun homework assignment. Go try to ping different things all over the world and see
[02:02:07] what the different ping times are. You can bet, I mean, Google, the ping time is 7 milliseconds,
[02:02:13] and that's because I'm on gigabit ethernet in America, and it's Google, right? So it's a really,
[02:02:20] really important thing. Now, so let's go back to that. So you might, the first question you might
[02:02:26] be having about this though is, well, where's the name? There's no name there, right? And I have to
[02:02:34] talk about that. I have to talk about that. So the 127.0.0.1 is the exact same thing as another name,
[02:02:44] host. And in fact you can change it and it will do the same exact thing. So for
[02:02:51] every IP there may or may not be one or more names and the names are called
[02:02:59] domain names and their subdomain names and all this stuff so that's what github.com
[02:03:05] is. You could say if you were going to talk like somebody who knew what they're
[02:03:08] talking about you would say oh in order to get the website you have to go to the
[02:03:12] github.io subdomain or to the github.io domain instead of the github.com domain with a subdomain
[02:03:19] pre-qualified with the name of your user. That's how you would say it in the tech world. So, you
[02:03:27] know, like skill stack dot whatever skill stack is a subdomain of dot, you know, it's actually
[02:03:34] technically not a subdomain, but it kind of is. The bottom line is it's a naming convention that
[02:03:40] layers on top of that. Well, you might be wondering, how can I look all of this up? Well,
[02:03:44] localhost is automatically always, always, always resolved to that number. And you don't have to
[02:03:52] look this up, but if you wanted to, the way you would look it up is you would go to, here we go.
[02:03:59] You could actually, I think, I don't know if there's an Etsy host on here. We're going to find
[02:04:04] out nope a lot of time there's an etsy host file that is it contains all of this
[02:04:12] kind of stuff so there are you know names out there and there are lots of
[02:04:20] ways to look those names up you can look them up from the command line as DNS
[02:04:24] look up yeah it doesn't doesn't DNS is not a recognized name of the command
[02:04:31] it. So PowerShell doesn't know. Wait, why am I doing DNS lookup? That's not a command. It never
[02:04:37] has been a command. NS lookup. Duh. There we go. Okay, so NS lookup. It's a very old command,
[02:04:48] so it's supported everywhere. There's lots of new versions of it. But this command will tell you
[02:04:52] that that name is registered here.
[02:04:55] And it has this-- this is an IPv6 address.
[02:05:00] So they ran out of numbers.
[02:05:04] This is an IPv4 address.
[02:05:08] And there's trillions of devices on the internet.
[02:05:11] And they realized they were going to run out.
[02:05:13] And they're coming close to running out, by the way.
[02:05:16] And so they decided to do an entirely new thing,
[02:05:19] where they created this really long, convoluted number
[02:05:21] that no one's ever going to remember. And that number allows them to have multiple trillions
[02:05:26] apparently for IPv6. Yeah. IPv6 better catch on because we're not going to have enough devices.
[02:05:35] So that name addresses to any one of these numbers. Okay. And when there's more than one
[02:05:43] number associated with a name, the internet itself routes, there's routers that you can imagine like
[02:05:50] little postal offices that decide, oh, this mail doesn't go here. It goes here. They route the mail,
[02:05:55] the packets around, and those packets go to where they need to be. And there's lots of rules for how
[02:06:01] that happens. And when there's more than one number or one address for a given destination,
[02:06:06] it picks one. And it says, I'm just going to put it here. That's called round robin.
[02:06:11] And it'll just pick one randomly and put it there. So it's a little bit of networking for you.
[02:06:19] and you'll end up figuring out a lot more about this as you go but for right now all you want to
[02:06:25] know is why is this why can i use one i don't want to type i don't want to type 127.0.1 on every
[02:06:31] time well you can type localhost instead when you use localhost or use 127.1 the packet never leaves
[02:06:39] your computer it never leaves your computer it's called the loopback interface and it doesn't even
[02:06:46] leave your device it doesn't even hit your device it tells the IP stack that's
[02:06:52] the code on your machine that routes all this stuff it's like oh he's not really
[02:06:58] using the web here he just wants to to loop back and use it like it's the web
[02:07:03] right but phaser doesn't know the difference phaser still thinks it's
[02:07:07] being served up from the web therefore it satisfies the security for phaser.js
[02:07:13] unlike file colon we can use HTTP I know it's not here because the HTTP gets
[02:07:20] omitted from these web addresses these URLs all the time but if you were to type
[02:07:24] HTP s even s is not a thing why isn't s a thing why isn't s a thing y'all s isn't
[02:07:34] a thing because it's not secure what the s in HTTP s means it's secure and that
[02:07:40] What has been used for security has changed over the years.
[02:07:43] It's currently TLS.
[02:07:44] But what that does is it makes all those packets,
[02:07:47] when they're flying around, they're flying around safely
[02:07:50] so that they can't be snooped.
[02:07:53] They can't be looked inside of.
[02:07:54] There's ways to figure out what they are.
[02:07:57] But the easy way to think of it is that all this mail is certified
[02:08:03] and it can't be opened and it's an obfuscated thing.
[02:08:05] Nobody can see what's going on.
[02:08:07] If you don't do that, then all those packets are flying around in clear text, which means
[02:08:13] everybody can see everything.
[02:08:14] And in the old days, there was no HTTPS.
[02:08:17] I remember telling my wife from the other room that she would miss the letter and her
[02:08:22] password because I had a snoop, I had a packet sniffer on, and I was watching every single
[02:08:30] webpage that passed through my computer that had the word password in it.
[02:08:36] And at one point, logging into Gmail or something like that was completely open.
[02:08:41] Anybody with any computer along the way could watch every single thing coming through there.
[02:08:46] I mean, if you had a password, you could sniff it out.
[02:08:48] So there is no HTTPS.
[02:08:51] Our web browsers hide HTTP and HTTPS from us.
[02:08:55] For local hosts, it's kind of a special search circumstance.
[02:08:58] But you might have seen this.
[02:09:00] This is an unsafe web page or something, right?
[02:09:02] That's because something about the S in HTTPS went wrong.
[02:09:06] And it's not either, it wasn't a certificate that it likes or something, but we're not going to get into the security of that.
[02:09:13] Just know that when you're on localhost, there's no reason to be secure because it is locked down to that computer.
[02:09:19] It doesn't even touch the device.
[02:09:20] It doesn't even touch the device that's connected to the internet.
[02:09:23] So you are safe to use localhost with HTTP colon slash slash.
[02:09:28] Or, and I imagine I probably could type that here if I wanted to.
[02:09:32] Let's try.
[02:09:33] So if I wanted to type HTTP, I could type that, and it would go there just fine, right?
[02:09:39] So that's a lot to say about that.
[02:09:43] The 5500 we've already talked about is the door on the computer, on the device in the
[02:09:50] computer that's connected to the internet, and the door normally is 80.
[02:09:55] In fact, some of you, the door has been, these door numbers, these ports have been assigned
[02:10:01] years ago, 25, 30 years ago, for these different protocols. And sometimes you're using a port
[02:10:11] without knowing it. So for example, HTTP, let's go to google.com. You can go to google.com,
[02:10:19] but if you add colon 80 it'll go to something and fail why
[02:10:28] because colon 80 is the default http port not the default secure port the default secure port is
[02:10:39] 443 so we'll go there and now we can see google what i'm trying to say to you is that if you use
[02:10:47] HTTPS, it implies that the port is 443. If you use HTTP, it implies that the port is 80.
[02:10:58] The problem is that port 80 is privileged. That means that on all computers, anything under 1024
[02:11:06] can't be done unless you have really special permissions on your computer. So the way this
[02:11:12] plugin author got around that is they said we're going to pick a random port
[02:11:16] that we know doesn't conflict with popular things and we're going to give
[02:11:22] that number five five zero zero you can probably change the number if you wanted
[02:11:26] to in the plugin configuration and that means that we can open up our game all
[02:11:32] right so back to the game that's a lot to take in about how the web works but I
[02:11:38] promise I'm not going to hit you with a lot more of that until we get to
[02:11:42] web sockets where we're going to reopen that can of worms pretty big. All right, so let's go ahead
[02:11:47] and close our terminal, and we can go back to our web page, and we can do the things we need to do
[02:11:56] here. So we actually commented all of this out. You can see what a comment is. A comment is begins
[02:12:03] with an exclamation point, and then two dashes, and then dashes here. To be truthful, this commenting
[02:12:11] mechanism comes from something called SGML. I don't even know what it means. But HTML was
[02:12:20] developed by Tim Berners-Lee to extend something called SGML. But that is ancient history and no
[02:12:26] longer true in the least. But there are little tiny signs that it was true once upon a time.
[02:12:34] For example, the use of the open, you know, the angle brackets or the left, you know, the greater
[02:12:40] than and by the way greater than and less than signs uh i already did the hyperlink rant so that
[02:12:47] greater than and less than signs are also called angle brackets okay you've got square brackets
[02:12:55] you've got parentheses you've got curly brackets and then you have angle brackets which are uh
[02:13:03] less than greater than. So the use of angle brackets comes from SGML. That's where it
[02:13:10] originated. So that's why it's really hard to read. That's why Gruber and Aaron Schwartz made
[02:13:17] Markdown because they were tired of it. They wanted to type something much more simply. Speaking
[02:13:23] of which, here's a Markdown document, right? You want to see something fun about this? Let me show
[02:13:30] you a little trick really quick. Do I have Pandoc on here? I think I do. I'm going to show you. I just
[02:13:35] want to, this is kind of fun. So yeah, okay, watch this. All right, see this, this is Markdown, right?
[02:13:44] Watch what it looks like when you make it into HTML. Pandoc, and we'll say
[02:14:00] All right, so I ran a converter that turns that markdown into HTML.
[02:14:07] So here's the HTML.
[02:14:08] This is, which one would you rather write?
[02:14:13] They're the same.
[02:14:18] These are exactly the same.
[02:14:20] This turns into this.
[02:14:24] Which one do you want to write?
[02:14:30] so here you go right braces yep so and by the way we can actually look at this
[02:14:41] now on our web page watch open with live server skill stack flappy border plate
[02:14:48] make your own thing asset dimensions you can actually click on these and see
[02:14:52] them pretty cool huh you can also just change this if you want and go slash
[02:14:59] readme.md and you can see the actual text of the markdown so I hope this is
[02:15:06] starting to sink in that the idea of a client server and and how you I'm all
[02:15:11] tabbing back and forth between my web browser and my editor live reload it's
[02:15:18] not possible with that header body that's right I know okay so we're gonna
[02:15:24] actually get rid of this one we don't need it I just wanted to show you about
[02:15:27] that. Okay, so now this is now uncommented, which means we can now open it. Just for fun,
[02:15:36] I'm going to leave this text in here, and you see what happens. I'm going to go to index.html,
[02:15:40] open with live server, and you see my game. But there's the text up there, right? Same exact game
[02:15:47] as before. But now we can make all kinds of fun changes, and I think that'll probably be the end.
[02:15:51] we're running out of time here we only got about 20 minutes left so if we go
[02:15:56] back if we go back here we can get rid of this part we don't need this so we're
[02:16:04] going to save that now you can see here that it's saving automatically that
[02:16:09] doesn't happen by default if you see a circle here where the X is that means
[02:16:13] that it's not saving automatically so you click on file and you go to auto
[02:16:18] save and click on auto save and now that will save automatically. And anytime it does that,
[02:16:23] all you have to do is go over here and this will auto reload for you. You don't even have to hit
[02:16:27] reload. You can, but you don't have to. So the thing that's cool about that is now you have full
[02:16:32] access to edit things. In fact, because it's on localhost, I think you can probably add it here
[02:16:38] and make a change. So we could go to our sources. What the hell? Where's the flapping one?
[02:16:48] Super Whisper. Oh, this is on my desktop. What?
[02:16:51] There's the canvas. Remember I told you about the canvas?
[02:16:57] This stuff, by the way, is all created with Phaser.
[02:17:01] Here we go. So we've got some errors here.
[02:17:04] We're going to spend a lot of time with the console open because we're going to make changes here.
[02:17:09] You can actually do some fun things. You can do config,
[02:17:14] Wait, config, big caps config dot, um, score equals, did it change it?
[02:17:31] Oh, I can't find my icon, that's fine.
[02:17:37] I didn't even get one on that.
[02:17:44] also the score is off the screen for some reason did you see yeah it's not it's not
[02:17:54] writing this one on the screen the screen is broken it's like off the screen i don't know
[02:17:59] that something something broke well as i fix it
[02:18:01] Uh, let's do this, config on score, see it's not reach, it's not picking it up.
[02:18:16] Anyway, this audio gesture, this is what I was telling you about, you have to have it
[02:18:20] moved before it'll do anything.
[02:18:23] Uh, learning XNA Game Studio in high school, it kind of does.
[02:18:29] So anyway, we've got lots of things open here.
[02:18:32] You can see the title is the same.
[02:18:36] First of all, let's change some stuff.
[02:18:38] Let's change it.
[02:18:38] Let's say, let's call it my, let's say, Mr. Rob, let's say my, I don't know what we call
[02:18:50] it, my flappy, my flappy, and it's like recommending things, but I don't care.
[02:18:58] My Flappy Router. I guess, okay, we'll keep it. I don't care.
[02:19:00] Now, it's auto-saved. Oh, there it goes. It hasn't auto-saved yet.
[02:19:04] It should auto-save.
[02:19:06] Did I turn auto-save off? I did.
[02:19:09] When I was showing it to you, I turned it off on accident.
[02:19:13] All right, I really don't have to reload it because it's already going to be here, right?
[02:19:17] But now, up here in the corner, see there it says My Flappy instead.
[02:19:21] Name me things. I know, it's very hard.
[02:19:24] So, there's all kinds of things you can do now.
[02:19:28] This course that's how you don't need that. Just delete that. Delete, remove the recycle bin, don't show me again.
[02:19:34] Yeah, the Flappy.js. Let's do something fun. Let's do something really fun. Let's change the gravity. Now that we can, we can change the gravity.
[02:19:42] So let's figure out, you can actually do no rotate. Oh, this is a fun one.
[02:19:48] This tells you how fast you're flapping. Let's turn no rotate to true. Let's change it to false.
[02:19:54] So I actually know what this one does.
[02:19:56] So let's actually play.
[02:19:59] Now it makes you, like, actually kind of an animation,
[02:20:04] a fly animation.
[02:20:05] The 2D graphics are really struggling.
[02:20:12] It's so quick-slash.
[02:20:15] All right, change that one back.
[02:20:17] Let's rotate back to true.
[02:20:19] And we're going to-- the reason I want you to do this
[02:20:21] is because we're gonna talk about structured content
[02:20:25] and when we start next time.
[02:20:27] The next time we do this, we're gonna talk about
[02:20:29] what is this config file?
[02:20:30] What are these key value pairs?
[02:20:32] Why are the numbers pink?
[02:20:33] Why are some of the things have quotes around them?
[02:20:36] We're gonna get into all of that, but not now.
[02:20:39] Right now, I just want you to experiment
[02:20:41] with playing around and changing stuff,
[02:20:44] and then that includes the assets,
[02:20:47] which we'll talk about at the very end here.
[02:20:49] Down here, by the way, it tells you
[02:20:51] that port 5500 the server is running there's copilot if you want it i have a new notification
[02:20:59] i don't know what that's about uh okay so we have velocity we have the frame we have rotate
[02:21:04] so you can change it okay i was trying to do gravity before but couldn't do it because it
[02:21:07] didn't let me change it so let's find the gravity there is gravity let's change the gravity let's
[02:21:14] make it 2000 all right now let's go try it so it got auto saved wait what's going
[02:21:21] on here why is it doing that what the hell go away oh it's setting it to the
[02:21:32] default oh my my AI is trying to tell me to change the default in the code too I
[02:21:38] don't care about that. So, oh my god, it's so much harder now. It's like I'm on Mars.
[02:21:48] No, Mars has got less gravity, right? It's like I'm on Venus. Goddammit. Has Mars got
[02:21:57] less or more gravity? I don't know. Gosh dang it, I can't do it.
[02:22:08] I suck all right well so so there you go you can play around with those things you can change the
[02:22:18] color you can change the icon let's actually do that let's change it from skill stack png
[02:22:24] I want to change this icon to be to be me now we need to figure out what icon is actually being
[02:22:33] used there. Uh, yeah. So let's actually go to, we got to go back to FlappyDuchess. I want you to
[02:22:47] experiment and look around in here. I'm not going to tell you everything to do here. The point of
[02:22:50] this is for you to have fun hacking the game and figuring out all the different things you can do
[02:22:55] with it. Um, there's really, one last one we'll do before we leave it. You can change gravity to be
[02:23:01] almost non-existent, which is absolutely hilarious if you want to win the game.
[02:23:06] In fact, you want to see me win the game like really fast? Change the gravity to like 10.
[02:23:13] And you're going to change the gravity to 10, okay? And now watch. So...
[02:23:30] Well, watch this now. Okay, ready? All right, here we go. Boom.
[02:23:35] Now, it keeps ending. Now, why does it keep ending?
[02:23:40] Because I had to put protection in there, because if you go off the screen, it dies.
[02:23:45] But that's something else you can hack.
[02:23:48] You can actually hack that, too.
[02:23:51] You can say, scale height, width, out kill.
[02:23:55] If you go outside of the balance, should it kill you? False.
[02:24:00] God damn it. Sorry. It keeps changing. I hate graphic editors, okay? I hate them.
[02:24:10] I hate graphic editors. There. All right.
[02:24:14] It's theest game in the world. Damn, I'm good. I'm so good. I'm gonna make myself better.
[02:24:29] I'm going to make myself even better at this awesome game.
[02:24:32] Alright?
[02:24:33] I'm never going to end at this point.
[02:24:36] Alright, see how long it takes for me to fall back down.
[02:24:44] Here we go.
[02:24:45] No hands.
[02:24:48] No hands, Mom.
[02:24:50] Here it comes.
[02:24:53] It's coming.
[02:24:54] It's going to come back.
[02:24:56] I know it is.
[02:24:56] Maybe it will ever come back.
[02:24:59] Oh, no, you know why? Because it's zero. Oh, wait, wait, wait, wait. I know. I got a better one.
[02:25:04] All right, where's gravity? Let's take gravity back to something normal, okay?
[02:25:08] Let's take gravity back to normal. This is kind of giving away one of the secrets of the game.
[02:25:12] The secrets of the game is that the Flappy Bird isn't moving anywhere.
[02:25:16] It's the pipes that are moving. Yeah, so when I found that out, it was really easy to make this game.
[02:25:24] So just think about that for a second.
[02:25:28] And we're running out of battery again.
[02:25:30] Okay, let's try this.
[02:25:32] This is my watch.
[02:25:32] So I'm missing the pipes.
[02:25:38] But now I still have gravity before I didn't come back
[02:25:41] because it was gravity like 10, so it took forever.
[02:25:44] But now I'll fall back.
[02:25:45] Can I get myself back up into the window?
[02:25:58] I think it's too late for me. Did you see? Did you see me come flying back?
[02:26:04] Yeah, I fell back
[02:26:11] Yeah
[02:26:14] Yep, yep, yep, you're gonna see all that in fact if you if you've changed the canvas
[02:26:19] Which is another thing you can do you can change the entire canvas of the whole game and you can see what's actually happening
[02:26:28] So, see if you can figure out how to do that, but watch this, it's like if you want to give
[02:26:36] yourself like lots of points, the flap is velocity and frame, no rotate.
[02:26:41] So, let's change how fast the game is.
[02:26:47] There's the animation rate, there's the pipes themselves, this is the size of the pipes.
[02:26:54] And then there's the score, high score, game over, all the colors and stuff, I'm trying
[02:27:04] to find it, yeah, it's velocity I think, no, this is the velocity of a flap, we need to
[02:27:19] find the pipe speed. Where is the pipe speed? Offset 100 duration, 700. Two frame
[02:27:33] animation. Oh, that's the thing that's flapping. Let's see, that's a sign. I changed it. There's
[02:27:40] still a skill stack left over. So if, let's go see if you can find it. Can we make it harder? You
[02:27:47] absolutely can make it harder. I already did. I made the gravity harder. And you can make
[02:27:54] it faster. That's what I'm trying to show you. So you can actually make the velocity
[02:27:59] of the pipes faster. And I can't remember the... Oh, there is speed. The speed of the
[02:28:07] pipes is 170 right now but let's make it oh I don't know 500 okay let's make it 500 ready go
[02:28:37] All right, let's make it even harder. Let's make the offset
[02:28:42] I don't think we want to make it 150. I think we need to make this smaller. Let's make it a thousand
[02:29:07] It's too hard.
[02:29:14] Alright, let's make the opposite.
[02:29:16] Like, 50.
[02:29:18] It crashed immediately.
[02:29:23] Untyped error.
[02:29:24] Oh, shit.
[02:29:25] What did I do?
[02:29:26] Oh, I have a space in there.
[02:29:27] What?
[02:29:31] What did I break?
[02:29:35] What did I break?
[02:29:37] broke something. Okay, never fear. Let's go see what we modified. Let's go see what we modified.
[02:29:45] It'll tell me, if I go to this, it'll tell me what I modified. Flappy.js. Okay, I changed that
[02:29:53] to true to false. I broke it already. It's true to false. And then we have, um, all right, 1700
[02:30:03] 500 changed, 500 changed to 50. I changed to 50.
[02:30:07] It doesn't like 50 for some reason. I wonder why. I don't know. I don't know why.
[02:30:15] All right, back to it. Let's change it back to 500.
[02:30:19] It might be because the division is wrong. It could be a bug, like my bug.
[02:30:25] Get it like that, fine.
[02:30:33] All right, screw this, screw this, I'm gonna win, I want to win at all costs, so I'm gonna
[02:30:59] go. I'm going to go, I'm going to do this the really way. Man builds game, can't game. Very
[02:31:08] true. Very, very true. Screw this though. I am going to make gravity 500 and I'll kill
[02:31:19] this off and now watch. In fact, I'm just so bad, I'm so good at this, I'm going to turn
[02:31:26] it up even faster. Yep, because I can do anything. I can do anything. I can do anything I want.
[02:31:33] So there. I'm going to go. Where is it? Pipe speed. 500? Ah, screw that. How about a thousand?
[02:31:44] Yeah? You want to see me pro game this? This is how I game. This is how I game, yo.
[02:31:56] I can't make it! Can't make it! I can't make it! Dammit, okay, it's just a little bit too hard.
[02:32:03] I'm...
[02:32:06] Okay, I'm gonna do this, let's say...
[02:32:10] The speed is a little too much. I need more power! I need more power!
[02:32:15] Where's, where's the gravity? Where's gravity? Gravity...
[02:32:19] 500. How about, how about, let's see if I can make it with 400 gravity.
[02:32:25] Let's see if I can make it with 400 gravity
[02:32:27] I don't think it's physically capable of like
[02:32:35] 4.25 chicken nuggets
[02:32:38] Wait, wait, wait, I need more power. I need more power. I need any more than get gravity. I need
[02:32:43] Velocity. I need philosophy. I need more philosophy, yo
[02:32:48] Let's change it to minus 420. Let's change it to no no no
[02:32:54] One of them is okay. Yeah, yeah, yeah, yeah, yeah, yeah, yeah, we need it to be
[02:32:58] Minus 720. Yeah
[02:33:24] Oh, I finally died.
[02:33:41] That's still not good enough.
[02:33:44] That is still not good enough, yo.
[02:33:47] Where?
[02:33:48] Wait.
[02:33:49] Minus 2,000, this is now a speed run, minus 2,000, okay, minus 2,000, and oh yeah, we're
[02:34:02] going to take this up a notch, we're going to say, where's the pipes, yeah, we're going
[02:34:09] to make the pipes 2,000, and we're going to turn the interval down to 300, yeah, now watch,
[02:34:18] Ready go
[02:34:20] This is a good note. This is not good to know. We need to make it better
[02:34:38] 5,000 with a 200 interval
[02:34:45] But I can see my key. I don't even think I can get it. Okay, ready, go
[02:34:49] Wait, wait, wait, wait, I need more power more power
[02:35:02] My velocity I have to be I know let's make it let's make it 20,000
[02:35:08] 20,000 velocity 20,000 velocity. All right, ready
[02:35:15] Alright, I'm like, I only jumped once.
[02:35:21] I only jumped one time.
[02:35:24] Let's see how many points I can get on one jump.
[02:35:33] I can be here like all day.
[02:35:37] It's loud, I know.
[02:35:45] It's still working.
[02:36:01] Oh, here we go.
[02:36:03] Change the sound location completely off screen.
[02:36:08] That's what I should have done.
[02:36:10] That sounds funny.
[02:36:11] Oh, I died.
[02:36:13] Exactly 250 points y'all at exactly 250 points, but if you want to change your high score, it's even easier than that
[02:36:22] Yeah, we can change
[02:36:28] Where is that memory?
[02:36:33] Is it not memory? What is it? I
[02:36:36] Don't know what these new things are
[02:36:43] Oh, I think it's application actually. Yeah, here we go. So you can go to the application.
[02:36:50] Yeah, so if you do that you can say
[02:36:55] Local storage. Hey, look look at the high score, yo.
[02:37:04] I mean that's too obvious.
[02:37:13] high score 200,000 uh session storage oh dark reader yeah we don't care about that
[02:37:25] cookies did I save any cookies no cookies all right so that's been fun we're coming up on we're
[02:37:34] coming up on one of Glock and I want to stay good with the three-hour mark so my challenge to you is
[02:37:40] go in here and change the other stuff I will be changing some of this stuff
[02:37:46] myself next week but just have fun hacking on the gameplay and the
[02:37:50] different things and reading about how stuff works together these assets in
[02:37:55] here you can change we're gonna be doing that some of that stuff we're gonna
[02:37:59] actually change this you can put your own games in here and stuff so the idea
[02:38:06] is that you just take this game and you make it your own, right? And after you've made all those
[02:38:11] changes, any changes that you want to save, you can then go here and you can commit them and save
[02:38:17] them as we did earlier in the video and they will appear. They will appear live. Not only will they
[02:38:22] appear live, but you can play them immediately. So by next week, if you wanted to, you can post
[02:38:29] into the chat before our session links to your version of the game. You can even put links to
[02:38:35] version of the game in the YouTube comments below. If you put anything inappropriate that's got nudity
[02:38:40] or something like that in it, you better put it in the comments. I don't care if you do that,
[02:38:44] you just have to make sure that we know on it about it before we click on it, okay?
[02:38:48] So, and yeah, people have done that. So you can make it whatever you want. Yeah,
[02:38:57] you can take a Dota. People have done Pidgey, they've done Star Trek, they've done Star Wars,
[02:39:03] They've done everything.
[02:39:04] I mean, there's just so many different ones.
[02:39:06] I think the funniest one was Trump, though.
[02:39:08] There was a guy with Trump, and his hair was the flap.
[02:39:12] He had one with his hair up and hair down,
[02:39:14] and he would flap his hair while he was flying.
[02:39:18] So have fun with it, and put the comments in the chat
[02:39:22] about to the ones that--
[02:39:24] we'll look at the most creative.
[02:39:26] And I'll actually, at the beginning of the video next week
[02:39:29] or whenever, I will put the most creative modded version
[02:39:32] of this up on the stream.
[02:39:36] And I'll record that for people to say,
[02:39:37] Jose, you win the award for my favorite modded version
[02:39:41] of Flappy Bird.
[02:39:43] The goal, of course, of this, for those of you
[02:39:44] who are wondering why am I doing this, it's just fun.
[02:39:47] It's really fun, first of all.
[02:39:48] And the second thing is you're learning a lot
[02:39:51] about how the web works.
[02:39:52] And maybe that'll turn into something else one day.
[02:39:56] So go have fun with it.
[02:39:58] If you want to commit it, you can, but you don't have to.
[02:40:00] And once again, if you've made changes and you're like, I'm afraid, I don't want those changes.
[02:40:05] Like, I made a bunch of stupid changes that I don't want, right?
[02:40:07] You can go back in here and you can see all the changes.
[02:40:10] This is what source management is about.
[02:40:12] This is called a diff.
[02:40:13] It shows you the differences between the two.
[02:40:16] And usually you have an option to throw out those changes, discard changes, open file, stage the changes.
[02:40:25] That means that they're going to be pushed up if you want to keep them.
[02:40:28] And you can actually individually get rid of changes if you want,
[02:40:31] if you don't want to make that specific change.
[02:40:33] That's going to be it for me today.
[02:40:36] So I had a lot of fun.
[02:40:38] I hope you had fun and learned something.
[02:40:40] Talk to you later.
