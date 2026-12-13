# Installing Go, go mod init, First Command, and Packages (Learn Go - #1)

Kicks off a beginner Go series by covering prerequisites, recommended learning resources, and installing Go 1.21 or later, then creates a new GitHub repo with an Apache license and starts the project with go mod init. Walks through writing a first command with package main, comparing it to a shell script, and creating a package with internal directories, exported identifiers, and import aliases. Also critiques outdated Go books and discusses Go's role in cloud-native and enterprise development.

Learn to code in Go (no experience required).

Chapters:
0:00 Kickoff and Why Learn Go
9:02 Learning From Practitioners, Not Books
12:04 Background and Teaching Experience
14:17 Prerequisites: Git, Notes, and Editors
27:15 Why the Terminal Matters
29:14 Organizing Git Repos
32:10 Creating the Repo With gh
36:03 Choosing the Apache License
39:26 Starting a Project With go mod init
40:30 Installing Go 1.21 or Later
50:45 Reading the Go Source Code
53:26 Go in Enterprise and Cloud Native
56:39 Official Docs and Recommended Reading
59:19 Commands vs Packages and main.go
1:01:20 Vim Setup for Go Development
1:09:05 Writing Hello World in Go
1:12:02 Builtin print and String Literals
1:20:46 go build and Why Not Use Make
1:23:34 Benchmarking Go vs Shell With Hyperfine
1:29:25 go install, Environment Variables, and GOBIN
1:33:37 Creating Your First Package
1:34:32 Exporting Identifiers
1:37:57 Package Names and Import Aliases
1:39:59 Idiomatic Go and Naming Conventions
1:45:48 Cross-Platform Builds and Go CLI Tools
1:54:51 Using internal Packages
1:59:03 Vendoring and External Dependencies
2:11:12 Go Community and Training Resources
2:14:13 Problems With Outdated Go Books
2:25:45 Is Software Engineering Right for You
2:31:33 Wrap-Up and Raid

`#golang #go #learntocode #programming #beginners #terminal #vim #softwareengineering`

## Category

Education

## Transcription

[00:00:00] we're gonna learn some go it's time to celebrate that's right it's one o'clock
[00:00:05] on some random Saturday that I don't know what day is it what day is it where
[00:00:14] am I it's Saturday the 16th and we are gonna do the first of what I hope will
[00:00:20] be and I I brought a PBR to celebrate I brought a PBR to celebrate to like set
[00:00:26] the mood a lot of you're like can we just get getting to go to coding go and i'm gonna i'm
[00:00:31] gonna crack this pbr i'm gonna drink it with you and the reason i'm doing this and to those of you
[00:00:36] on youtube are like who the hell is this guy is because i really need to set the tone and there's
[00:00:42] no better way than to drink a 70-cent PBR. A little bit of ASMR there. And is it true that
[00:00:57] alcohol dulls the senses and makes it hard to learn? Yeah, probably. But I want you to know
[00:01:01] that this is casual. This is fun. This is going to be messy. I'm going to make tons of mistakes.
[00:01:09] I am not an expert.
[00:01:11] I am paid very well as a platform engineer to code Go every day.
[00:01:15] I'm obsessed with parsing, and I don't need to go into my credentials for this.
[00:01:20] I've been coding Go.
[00:01:21] The only thing I will say, TJ Hollowaychuk, who many of you may know from the Node world,
[00:01:25] changed over to Go in 2013.
[00:01:30] Was it 2013 or 2016?
[00:01:33] There's going to be a little bit of beer drinking and backstory here.
[00:01:39] If you don't like it, maybe fast forward.
[00:01:40] I'm just going to warn you right now, okay?
[00:01:41] If you want to get to the Go, fast forward, okay?
[00:01:43] We're drinking beer and talking about my story,
[00:01:45] about why I learned Go and how come.
[00:01:47] And we're not going to say bad things about other languages.
[00:01:51] No, we're not.
[00:01:54] And people know me are laughing right now.
[00:01:56] Please don't you.
[00:01:57] Look, there's behave.
[00:01:59] People in the chat, your chat is on the screen.
[00:02:01] I need you to behave, including all the people
[00:02:02] that are going to give me a hard time.
[00:02:03] I got all my favorite trolls in here.
[00:02:06] And they, okay, I'll just tell you, I've become known as a rust hater and I do hate rust.
[00:02:13] I really do.
[00:02:13] I deeply hate it.
[00:02:14] I would never write in it, but, and I believe there's more jobs in it and go than there is
[00:02:20] in rust, but I, I got nothing against anybody who chooses to do rust.
[00:02:23] It's not, I'm not, I'm not hating on you.
[00:02:26] I'm hating on this ridiculously bad language with a horrible governance body.
[00:02:30] The end.
[00:02:31] I don't want to go any more into that, but it's important that I mentioned it because
[00:02:35] i am i have something there's an entire reddit dedicated to me not liking rust so if i don't say
[00:02:40] that someone's gonna someone's gonna say it so i might as well say it uh famous goodbye quotes to
[00:02:46] help you stay for a while and that's not what i'm saying how to say goodbye um okay what was it no
[00:02:51] farewell to no not go so how did i get in to go um so this very famous person tj hollowaychuk who
[00:02:58] created express uh and many many many many other things uh just go search for tj hollowaychuk in
[00:03:04] fact there's conference presentations on whether the guy is real or a hive mind i am not kidding
[00:03:09] because he's so prolific and has been his whole life um he's a big c fan and he changed to go
[00:03:15] in 2014 and i i have been a tj fanboy my entire life um i'm sorry since 2013 when i started skill
[00:03:25] stack and i was obsessed with node and i did because everybody was obsessed with node and
[00:03:30] even copy script at one point and i got nothing against people who do i joke with people who do
[00:03:36] know to type script and it's it's it's meant to be good good you know good nature banter doesn't
[00:03:40] always get taken that way so i've learned to watch what i say but um uh koa is actually one of his
[00:03:46] most amazing projects he's ever written um and so anyway tj is is this like you know hive mindish
[00:03:53] kind of developer he's a really amazing human being as far as i'm concerned he's also a photographer
[00:03:57] uh he's completely self-funded he's never once accepted a dollar from silicon valley
[00:04:01] uh he's the antithesis of of you know the typical bro silicon valley bro wants to get rich and
[00:04:08] turn over uh and and he's really amazing um and and this rust was around at the time so
[00:04:14] rust and go were kind of competing uh and here he says i'm not saying go is the holy grail it's just
[00:04:19] it's not perfect but for the languages that exist today go is a great solution for me
[00:04:23] uh as more of these next generation language sisters russ and julia find a place to mature
[00:04:27] i'm sure we'll have a much more great solution now the thing i really love about tj is he's
[00:04:32] always been very open-minded and used the best tool for the job no matter what that means i mean
[00:04:36] this guy was had become known as like one of the prophets of node and and and he's like well there's
[00:04:41] you know this does it better this does the job that i want to do better and i really don't care
[00:04:45] i'm a photographer mostly who who just happens to like to contribute to open source and i'm really
[00:04:49] good at it um so you know and so he said that and he i know this because he later introduced me to
[00:04:56] crystal which is a compiled llvm version of uh basically ruby and and he supported his a lot of
[00:05:05] his products that he created for his company um he he made those products and uh from scratch and he
[00:05:13] made them so they supported these other languages uh julia is actually one of these really amazing
[00:05:17] lvm languages it's designed for uh number crunching data data analysis stuff it's in the
[00:05:22] in that sort of data space uh kind of overlapping a little bit with python but more with r
[00:05:26] um and yes i am going to take liberties with mentioning languages and occasionally making
[00:05:32] comparisons to other languages not necessarily in a negative way um because because that's what
[00:05:37] this stream is about this this stream is about learning to code first and number two learning go
[00:05:44] okay so and when i say learning to code i'm talking about enterprise coding coding for
[00:05:50] as a platform engineer to get a job coding applications from the command line coding uh
[00:05:56] apis uh using rest and and any of the other solutions out there maybe even some protobuf
[00:06:03] you know we're going to be learning go for the things that people will pay you
[00:06:09] an average of 150 grand a year for um in america so that's i think that's the going great i think
[00:06:16] for uh for most uh mid-level go programmers today uh if you want to be a software engineer and we
[00:06:22] will talk a lot about whether to be a software engineer etc etc etc uh in the coast of in the
[00:06:28] course of these um of these videos uh some of it on purpose some of it not but where's my beer okay
[00:06:39] that's what i'm talking about we're just a bunch of friends here learning how to code go and i'm
[00:06:43] just just imagine that i'm sitting with next to you and and we're writing code together and maybe
[00:06:49] we don't even talk for several minutes at a time and they're like hey how are you doing this and
[00:06:52] that and i'll and i'm just going to kind of show you those things so you can pause the video anytime
[00:06:56] you want um and if you if you really want to get a handle on how i do education everything go watch
[00:07:02] the beginning of something i call the skill stack beginner boost um about time for me to introduce
[00:07:08] this you go to skill stack.io this is the company i started in 2013 and you can read all the happy
[00:07:14] fun things that are out here i do not have a section for learning go yet but i just created
[00:07:19] one so we're going to have a new place to put that my style of education is primarily mentorship
[00:07:29] which means that we do fun projects together and and i kind of lead you through it and then you do
[00:07:34] do it on your own and you riff on it and you say, what about this? And I go, oh my God, that's a
[00:07:38] great idea. That is my favorite preferred method of education. I believe it is the one true method
[00:07:44] of education that humanity has been doing since the dawn of time, which someday I would love to
[00:07:48] write a book about, but other people, a lot of people have better than me have written books
[00:07:51] about this already. So you and I are working together on this. I happen to have some experience
[00:07:56] on it and I'm going to share that experience and you're going to share your experience and your
[00:08:01] feedback as you go and you're going to contribute to the community you're going to by community i
[00:08:06] mean the other people in that are learning with you and you know hopefully you'll pass it forward
[00:08:11] to the next person when they want to learn and that that's my style it's very casual it freaks
[00:08:16] academics out because they're like what the hell you don't have a curriculum you don't have an
[00:08:19] outline you don't have a plan at all no i don't where's my beer i have a beer and i have a friend
[00:08:30] and i have experience you can quote me on that that is the best way to learn as far as i'm
[00:08:35] concerned um not everybody can do that not everybody can deal with that level of casualness
[00:08:41] and if you can't go away and they're saying i will not hate you go away go find somebody that's
[00:08:47] got some like really outdated step-by-step thing to do on udemy that they're going to overcharge
[00:08:52] you for or or or go go play forty dollars for a book that claims to cover go generics that doesn't
[00:08:58] even cover the specification and then have to relearn it later another two years later that's
[00:09:02] a true story i paid 50 bucks for that book i want my money back the best way to learn technology is
[00:09:08] to learn it from somebody who knows the technology who uses it every day who's doing it all the time
[00:09:14] there are other things that are better for you to learn in a different way from a book maybe history
[00:09:20] but not tech and definitely not coding coding should be done in my opinion in a pair programming
[00:09:27] world uh one of my one of my best uh friends and one of the the people that i i'm very grateful to
[00:09:33] have had in my community greg i'm going to pick you i'm going to single you out if you're here
[00:09:36] um i actually learned how to code and do some cool things uh along with the creator of yaml
[00:09:44] and if you know yaml uh while he was working in a company and he's he's docs that's that detail
[00:09:49] about his own life many times but that is how it works it happens by you sharing you're sharing
[00:09:54] ideas you're sharing skills you're doing peer review um and some of you who've watched me on
[00:09:58] the co-working stuff you've seen me uh you know very animated on my my chat my slack chat and
[00:10:06] that's me and my peers that are coding and one in particular that we are spending a lot of time
[00:10:11] building a very central uh enterprise api that is going to be dealing with millions of hits a second
[00:10:19] uh the amount of money and and and product and everything that's going to be passing through the
[00:10:27] code that i am going to write is downright humbling and cool it's really awesome and and i is that a
[00:10:35] flex maybe but i'm just telling you how exciting it is it's just so exciting to be able to
[00:10:42] particularly in platform engineering so let's talk about platform engineering a bit platform
[00:10:46] engineering and that's what most of this coding that we're going to be writing is going to be
[00:10:49] focused on platform engineers are primarily um focused on creating systems that other developers
[00:10:58] can use to make applications that are used by users so as a platform engineer you are architecting
[00:11:06] and you are designing and you are coding things that are used by other teams other software teams
[00:11:12] and i'm very happy to report that the api that that that my peer and i are working on is going
[00:11:18] to be used by some of the the most advanced development teams on the planet that you would
[00:11:23] never know because i work for a very conservative company please do not docs where i work i beg you
[00:11:28] do not docs where i work um it's very important i do not believe that that's a thing weird flex but
[00:11:34] but okay. Yeah. Yeah. I flex, I flex on accident all the time. Where's my beer?
[00:11:41] Are we having fun yet? I hope you're having a good time. Um, am I a kind of guy who likes to
[00:11:52] talk and go down rabbit holes? Yeah, I am. Get used to it. It takes me forever to get anything
[00:11:56] done. I just want to learn how to go. Go just shut up and show me how to go. Okay. Okay. But
[00:12:00] I want you to know where I'm coming from. Is that fair? It's fair for you to know where I'm coming
[00:12:04] from. Like, why should I listen to this dude? Right. Okay. You should listen to me because
[00:12:10] I've been coding goes since 2016. I was influenced by TJ Holloway, Chuck. Uh, I've never, I, I started
[00:12:18] a company, uh, teaching programming to absolute beginners who had no experience whatsoever from
[00:12:23] the ages of eight to 18. I'm very proud to say that I've, I've honest to God, I believe I'm the
[00:12:28] only human being on planet earth who has taught VI them to eight year olds. And I have done so.
[00:12:33] I actually had a $500 bounty to the parents and to the students for anybody who could find anybody on planet Earth that was doing the same thing.
[00:12:40] I'm just going to state, this is more about self-awareness than flexing.
[00:12:46] I have been told, I suppose, that I have a skill for teaching, for simplifying things that tend to be very complicated.
[00:12:54] And if you don't believe me, you can go read the nice things on SkillStack if you want to.
[00:12:58] You can go read the nice comments.
[00:12:59] There's just like hundreds of comments here from people that I've helped out.
[00:13:02] okay this is the first day of this course so this is the one and only time that i'm gonna tell you
[00:13:08] why you should listen to me okay and and you need to make that decision for yourself because it might
[00:13:12] be um it might be that that that i am not the right person for you i'm not the mentor for you
[00:13:18] there might be uh somebody else who can who can um help you better than me and and i wouldn't i
[00:13:24] would encourage you to find a mentor that matches your style um that that does that and and potentially
[00:13:30] pay them and i'm not asking for money it would be nice the subs and everything would be nice
[00:13:35] but but the point i'm trying to make is that please don't take advantage of family members and
[00:13:42] people in the tech industry without at least showing respect for their time so but i do
[00:13:46] encourage you to reach out to people and to do that and sometimes you can do that online without
[00:13:51] having to um uh you know sometimes those people actually stream so so there we go that that i
[00:13:58] i hope that sets the i hope that sets the tone for what we're going to do and now let's actually
[00:14:03] get into the content a little bit more um we we just got done with uh programming and shell so
[00:14:10] the the first thing i need to you need to actually know about is um we need to let's put this in the
[00:14:17] readme so and it's already somebody's asking the question all right so what should you know so what
[00:14:24] are the prerequisites okay prerequisites um you should actually know how to use a computer
[00:14:32] uh i know that's silly but i gotta put it you know uh you should be able to type uh type about
[00:14:41] about uh 30 40 30 words a minute i know you think it's silly but it's true you don't really need to
[00:14:48] type faster than that to be a coder in fact i have a fun story about that really quick one
[00:14:52] When I was doing my CS-101 in college, in Pascal, of all things, there was a guy there that was pretty much legally blind, except for one eye, and he would put his face to the screen and watch every character as it was typed, and he was a straight-A student.
[00:15:09] He was kicking butt.
[00:15:11] He was actually one of the senior people in this situation.
[00:15:15] another quick story when i was um when i was uh when i helped to build teleport internet services
[00:15:21] and i was their cgi guy who built teleport web spinner and a bunch of other things uh back in
[00:15:26] 96 7 or something like that um this is before i was nike's webmaster by the way um i i the guy
[00:15:36] came in that i've been conversing with about coding and everything and he was paraplegic pretty
[00:15:41] much he and not a paraplegic not not probably it was it wasn't a quadruplegic anyway he could he
[00:15:47] could operate his his thing and he somehow was was typing out these emails the point is is that
[00:15:53] coding doesn't require a lot of fast typing speed and i you know i i i smile in in a positive way
[00:16:01] and not not a laughing way when i see uh youtubers and streamers like typing as fast as they can and
[00:16:08] speed running things and all this stuff. I'm like, okay, that's the antithesis of good coding.
[00:16:13] You do not want to write code quickly. You want to think about the code and write code slowly. In
[00:16:21] fact, a lot of my best code has been written on paper while I was breaking down an algorithm
[00:16:27] or thinking about an architecture while I was on the road. I was out hiking. Not everybody's like
[00:16:32] that. Some people want to work through it. I'm not criticizing them. If that's the way you want
[00:16:36] to think if you think with your fingers and, and you do that, that's fine. But, but I find it to be,
[00:16:41] the reason I mentioned it is because I don't want you to think that you have to be fast in order to
[00:16:47] be a good programmer. You don't. In fact, it's the slow methodical programmers who are the ones who
[00:16:54] make more money because they make less mistakes and they think about what they're doing and they're
[00:16:59] not just busting out code. Now there are cases where you get both of those things and that's the
[00:17:05] holy grail it's not me i'm not fast i'm slow i'm methodical it takes me forever people like oh my
[00:17:12] god this old guy all right but but i write good code and i make good money so that's all that
[00:17:17] matters to me i also told you that i'm not a programmer um so know how to use a computer uh
[00:17:24] type that 40 words a minute uh it's like helps helps to know another language uh but but but not
[00:17:30] required so if you know how to code code in shell or bash or python or node or typescript or any of
[00:17:37] that thing you know it might help you actually might work against you c in particular c if you
[00:17:42] know how to code in c go is going to be really easy for you you're probably like why are we even
[00:17:45] here right um so that's really it all right um you need to have something you need to have some
[00:17:52] to edit a code have some way to edit code similar to edit code and that means uh preferably
[00:18:00] uh own computer so this is i'm going to mention this because it's a pet peeve of mine
[00:18:08] people who use the internet to write code are just a problem waiting to happen and the reason for
[00:18:14] that despite how popular it is maybe for occasional pair programming that makes sense the reason that
[00:18:21] git and i'm assuming you know git all right so i'm i am assuming assuming you know git for uh
[00:18:29] at least for backups at least uh for code uh commits and backups and this is all stuff that's
[00:18:38] taught in the beginner boost which i teach you an hour before this um if you don't know git then
[00:18:44] i mean we're gonna do some git here we're gonna do git branching and things like that but if you
[00:18:47] have never used git at all and you know it also needs uh uh you have a github account
[00:18:54] why can't i have gitlab just because you need to get up account the end um
[00:19:00] uh let's see no no git uh enough
[00:19:06] uh enough uh for uh backing up code uh we'll learn the rest
[00:19:17] We're going to learn some stuff about Git as we go.
[00:19:19] You need to have a GitHub account.
[00:19:21] Again, I'm assuming you know how to do that.
[00:19:25] You need to have some way to edit the code
[00:19:28] from your own computer on your own computer.
[00:19:30] I have no bias about you.
[00:19:35] If you want to use Golang,
[00:19:36] so let's talk about editors.
[00:19:38] Let's talk about possible editors.
[00:19:41] And so I'm just going to list them.
[00:19:44] so go land is the one that gets the most uh uh attention it's actually really cool i've never
[00:19:49] used it um uh it's just uh bimgo is is the standard way uh from the terminal uh my preferred way
[00:19:58] and you can you can use whatever you want i really don't care vs code i mean these are all
[00:20:06] things you should probably know but i'm going to mention them because some of you watching this
[00:20:10] don't i am not assuming uh that you know any of this right so it's nice to know helps to know
[00:20:19] language that another language but it's not required i am not assuming you know how to code at all
[00:20:22] so i'm i'm assuming that you know how did you have installed one of these editors and we are
[00:20:29] not going to install any of those editors uh except for vimgo um uh uh popular uh but not
[00:20:39] covering it. And I have no problem with you using something, um, popular, uh, uh, popular, uh,
[00:20:51] popular, um, but not covering. Um, okay. So I'm assuming that, uh, uh, no, uh, markdown,
[00:21:05] uh enough to take and maintain to maintain your own notes
[00:21:11] maintain own notes uh repo you should already know how to make your own notes but again these
[00:21:18] are all things that we go over um and and visual studio code on wsl if you want to use wsl i don't
[00:21:26] care i am not going to in learn go i am not going to tell you what to do with regard to
[00:21:35] how you edit the code i am only going to show you how i edit code and i am going to do everything
[00:21:40] from the terminal and if you want to know the specifics of how i've done everything from the
[00:21:45] terminal uh that is that is what the beginner boost the skill stack beginner boost is for
[00:21:50] and that will get you to this point in fact last year i taught go in the beginner boost and this
[00:21:57] is the first year in 2023 that we're breaking it out because it was clearly too complicated in fact
[00:22:01] we ended on kind of a cliffhanger by just not finishing the Go coding because it was getting
[00:22:06] too complicated. It was definitely outside the scope of all beginners. That includes focused AI
[00:22:12] professionals who don't have any interest in learning Go at all. So the beginner boost covers
[00:22:16] those people. And Go is kind of a, you know, one of the first forays into true programming
[00:22:23] at the enterprise level. And for fun and profit, right? It doesn't have to necessarily be for the
[00:22:29] enterprise um so where's my bear i got a little bit left it'll get me through the next hour
[00:22:38] um what are you gonna i teach jet to junior devs in my company via command line and they can
[00:22:44] and they can use any tool they want exactly what a brilliant idea um so we are gonna you know what
[00:22:50] i'm glad you're here because somebody can help me learn git and we're going to talk about how
[00:22:53] to learn git when to learn git uh we're not gonna do that today we're gonna jump in for the second
[00:22:58] hour and we're actually going to start writing code i know because that's why you're here we
[00:23:01] have 90 minutes left um i'm going to be very strict on the time i just want everybody to know that
[00:23:06] because i got other things to do on my weekend um and i'm doing all this for free so i guess that's
[00:23:10] a good time to mention uh please you know pump up the stream do the subs do the thing uh we have
[00:23:17] discord this is being broadcast to five channels at the same time uh we're going to twitch uh
[00:23:22] twitch kick youtube facebook and twitter all at the same time um potentially and the videos are
[00:23:28] being saved off uh for free i will never charge for anything that i ever do in any of my beginner
[00:23:33] boost or any of my material actually um it's just i just don't do it it's something i do in my free
[00:23:38] time it makes it's kind of my church my way of contributing back you're like what am i getting
[00:23:42] out of it uh i'm getting a really warm fuzzy feeling and so if you actually get something
[00:23:50] from this last night last night while i was on the bike or i was out riding around somebody
[00:23:55] randomly in my outdoor IRL stream said, I just have to thank you again, dude. I got a tech job
[00:24:00] like last year because of you. Thank you so much. That's why I do it. So if something big happens to
[00:24:07] you in your life, I really would like to hear about it. And honestly, I would really like to
[00:24:11] add it to my nice things file. And if you turn out to have superfluous income that you want to
[00:24:19] send my way to buy beer or to sub or whatever, obviously all those things are really, really
[00:24:25] well accepted. I mean, I drink PBR. I don't have that most expensive taste. I'm living in an
[00:24:30] apartment with a popcorn ceiling for reasons I'm not going to talk about now, but all of those
[00:24:35] things are there. So anyway, that's the only, I suppose, sponsorship request that I'll put out
[00:24:44] there um it one of the things that would help me though is uh particularly the follows on kick so i
[00:24:50] can get affiliate over there uh and you know the subs on youtube and stuff like that that pumps up
[00:24:54] the the stream uh so that other people can see that we're actually doing this uh i i one of the
[00:25:00] things that i do not like to hear is i didn't know about you i wish i didn't know about you four years
[00:25:06] ago and and and and i i occasionally i get a comment on youtube like oh my god if people knew
[00:25:13] how much money this content was worth they would all be here why the hell do you not have a billion
[00:25:17] people watching you because i don't market i just come on here with my beer where's my beer
[00:25:23] i got other things to do besides making stupid thumbnails and pumping my stream up but if you
[00:25:33] want to pump it up thank you okay so oh here comes all the here comes all this here comes all the
[00:25:42] happy happies i might have to turn those up during our stream rick is simpani by playing songs
[00:25:49] you know i appreciate the songs and we'll we'll leave the songs we'll leave the songs
[00:25:55] and the stickers for now on twitch um i am i am pausing a little bit because
[00:26:00] there is a scenario at which case it becomes impossible to learn go because there's too
[00:26:04] many people doing stickers but that would be a fun thing so again this is not formal if you
[00:26:11] want formal go someplace else go go play some overpriced go trainer for corporate training
[00:26:16] and they're going to teach you shit that you're never going to use or that you're going to anyway
[00:26:20] that was mean i didn't mean it that way okay i'm also very uh okay all right popular choice is
[00:26:27] better not coming go land vs code if you want to use them great you want to you want to code on
[00:26:31] whatever you want to code in eclipse for god's sake i don't care but i'm going to tell you that
[00:26:36] i'm going to tell you my way of doing it and i'm assuming that you know the terminal that you know
[00:26:40] linux that you're using bash and that you have vim not neovim vim okay and if you want to know
[00:26:49] about the reasons behind every one of those decisions watch the beginner boost that's what
[00:26:53] it's for i am not going to revisit those decisions i'm just going to proceed with that and and you're
[00:26:59] welcome to adapt to your needs and and i'm not going to judge you uh there's many many people
[00:27:04] who use these other tools and and they're good people okay so so that that's pretty much it for
[00:27:10] prerequisites. Let's get into the coding, shall we? Okay. By the way, it's worth saying there's
[00:27:15] certain things that you cannot do except for from the terminal, such as race condition checks and
[00:27:20] stuff like that. So it behooves you to learn the terminal. Does behoove mean requires? Let's ask
[00:27:27] ChatGPT. What does behoove mean? I don't know. Maybe ChatGPT can help me out here.
[00:27:37] the word behoove is a verb that means it is necessary appropriate advantageous for someone
[00:27:41] to do something nice i used it right it implies that it is one's duty responsibility care of
[00:27:45] particular attention you're like how did you just do that chat gpt query beginner boost okay i got
[00:27:50] other videos on that i'm not going to tell you how to do that uh should you use chat gpt to do
[00:27:55] your coding yeah you should you should use chat gpt to help give you hints about what you already
[00:28:01] know what you may have forgotten because you're a 54 five-year-old you know pre-alzheimer's guy
[00:28:05] probably like me or there's a million reasons to use chat gpt i used to be anti-chat gpt i'm not
[00:28:11] anymore uh i do think you should learn it um do i think these things should write your code and you
[00:28:16] should submit it for production without any vetting hell no but you should definitely use
[00:28:21] it to help you remember what you can't do or i don't know comment all that go code you just wrote
[00:28:26] in 20 seconds i i actually wrote an entire package and i had please document my code
[00:28:32] jgbt wrote all the documents or all the comments perfectly in like a minute would have taken me at
[00:28:38] least 25 minutes to do that so uh do you have to know it no do you have to have it no uh if you
[00:28:44] want to have it you can all right let's get into the go coding part of this um and as i said we
[00:28:51] are going to be project based that means we're going to start with some kind of small projects
[00:28:57] that seem sort of contrived because honestly we're assuming that you don't know anything we're
[00:29:04] assuming that you don't know how to code at all uh that you've never had any experience whatsoever
[00:29:08] um and and that can be a tough place to start okay i am assuming however that you have a git
[00:29:14] repo so let's go there if we have a git repo that means what do you need to do so i'm going to tell
[00:29:20] you about mine and you can tell me how you do yours i organize my git repos under a repos
[00:29:24] directory with getup.com and then my art of x rob here uh the reason that i over many you know pain
[00:29:31] and struggles have decided to do it this way is because uh maybe i have stuff on gitlab which i
[00:29:37] do i have a ton of stuff i still need to migrate uh or i have you know uh i don't know source hut
[00:29:42] or whatever you know bit bit why bit was a bit not big word um god what's the other bitly
[00:29:48] why can't i remember what's that other one that that died well it's not worth saying
[00:29:53] my point is that you can put other get repos here and then if there's another rdbx rob you're not
[00:29:57] you're not conflicting with them so this is a good way to organize your repos we talk a lot
[00:30:01] about that in the boost again not here so um so i am all the way down in rbx rob which is the
[00:30:09] special get repo that everybody should have also in big interviews why should you have a special
[00:30:14] repo like that because it's the most important site on the entire internet for your tech career
[00:30:19] Way more important than your LinkedIn.
[00:30:20] Not talking about it here, though.
[00:30:22] So here's all the repos that I have right now.
[00:30:25] These are the different things that I've been working on.
[00:30:27] And I actually have a clone command,
[00:30:29] which will just automatically clone whatever I have down.
[00:30:32] And maybe I'll show you that later.
[00:30:34] But there are several projects here.
[00:30:37] So let's start with a project, okay?
[00:30:41] Now, this actually, this is something about Go
[00:30:46] that I struggle with because Go, I'm just going to jump ahead. Go is brilliantly tied to Git
[00:30:57] rather than invent their own package management system like NPM or Python or PIP or CPAN or any
[00:31:05] of the things that are out there. The designers of the Go language said, let's just use Git.
[00:31:12] And they have hard-coded Git management as the package solution,
[00:31:20] the way to bundle up code and share it into the language.
[00:31:24] Now, normally that's not something I would cover on the first day.
[00:31:28] But it is really important that you understand that going into today
[00:31:34] because we haven't even made a repo yet.
[00:31:36] We haven't even put code out there yet.
[00:31:41] So Arch Linux has been doing that for a long time. Nice. And that the point of leveraging Git and using it as their package management system is both a good thing and a bad thing as a beginner, because you're like, well, where do I put everything? I want to put all of my lab stuff, all my experimental stuff in a single repo. And it kind of makes that hard, right? Because, because, you know, you've got that repo, but is the repo a package? Is it a program? Blah, blah, blah, blah, blah.
[00:32:10] so what we're going to do today is we're just going to create one repo now you can name it
[00:32:15] wherever you want um and i'm actually going to use the github command line tool you use what you want
[00:32:19] uh i am not showing you how to do it though that is something um that we can talk about or you can
[00:32:25] learn on your own um so but i will talk through how i'm going to do it so we're going to say github
[00:32:32] uh actually let me make sure i don't have one already i might already have one nope okay so so
[00:32:37] by the way what do you guys want to know what's in there here's my program uh clone is just uh
[00:32:42] it's just a function why is it a function and not a not a script because uh functions are the only
[00:32:48] way to change state of the existing shell which includes changing into that directory that's why
[00:32:53] it's there um you should know all about that already if you if you want to know um so we're
[00:32:58] we're going to do get we're going to do gh gh create uh and we're going to create one called
[00:33:05] learn go uh oops create repo hello repo create repo create is it repo create
[00:33:14] is it create repo i don't remember oh wait wait wait wait i have to leave the name off
[00:33:21] yeah it's like a weird thing yeah yeah it's maybe maybe i'll remember this at some point
[00:33:29] what is it gh uh repo create uh gh repo create ah i cannot type today or ever uh do you want to
[00:33:42] Screened Reversive Struts, yes.
[00:33:44] Repository Name, LearnGo.
[00:33:47] Artebex Rob, yes.
[00:33:49] LearnGo.
[00:33:54] Stuff.
[00:33:57] Am I going to make my own public?
[00:34:02] Yes.
[00:34:02] Yours is probably, I like, make yours private.
[00:34:04] Why?
[00:34:05] Make yours private because you don't want this
[00:34:08] to, uh, taint, uh, your, what you have out there. Now I'm already ruined, right? My, my content is
[00:34:17] like all over. I got every lab, everything I've ever been expecting. The reason for this is you
[00:34:21] want to, you want to carefully curate your GitHub. And I know this firsthand, I'm just going to spend
[00:34:26] a little moment talking about this. Um, I know firsthand from a senior executive of a high,
[00:34:31] a highly reputed financial tech company, uh, that they paid high dollar amounts for people
[00:34:37] to send them lists of potential recruits
[00:34:39] and those recruits were derived from their GitHub score
[00:34:42] and their GitHub score was derived from their contributions
[00:34:45] and the repos and the significance of those repos.
[00:34:48] If there is one image that you want to manage,
[00:34:52] perception management, whatever you want to call it,
[00:34:55] it's GitHub.
[00:34:55] And I am horrible at this.
[00:34:58] My GitHub is a disaster of collective samples here
[00:35:02] and tests here and all of that stuff.
[00:35:04] Don't be me.
[00:35:04] If you are truly trying to break into the industry
[00:35:07] and you want to represent yourself well,
[00:35:09] only put your best foot forward on GitHub.
[00:35:12] Now, there's going to be people
[00:35:13] that are going to strongly disagree with me on that
[00:35:15] or that already have an established one in the industry
[00:35:17] and they don't give a crap.
[00:35:18] They're fine with people doing that.
[00:35:19] How can you do that?
[00:35:21] You can do that by choosing private at this point
[00:35:23] instead of public, okay?
[00:35:24] So your lab, your lab, your explore playground,
[00:35:28] all that stuff can be a private repo
[00:35:30] and then it's not going to clutter your image to the world, right?
[00:35:36] And we talk about managing your image to the world and get them and all that stuff more
[00:35:39] thoroughly in skill stack.
[00:35:40] We actually haven't got that yet.
[00:35:42] We're going to be talking about that in December or January.
[00:35:44] But when we get there, we're going to talk about that.
[00:35:47] Okay.
[00:35:47] So for you, you can pick private, but I'm going to pick public because you're probably
[00:35:53] going to want to read it.
[00:35:53] Would you like a read me file?
[00:35:55] Why not?
[00:35:56] Sure.
[00:35:57] Would you like to get ignore?
[00:35:59] Yes.
[00:35:59] What kind of language are we going to pick here?
[00:36:00] Go.
[00:36:01] I type G-O and then enter.
[00:36:03] Would you like a license?
[00:36:05] Sure.
[00:36:06] yes uh a pharaoh no apache is the best license period i'm not a lawyer but it just really is
[00:36:12] it's way better than mit you know why because companies love it companies love it they like
[00:36:17] apache better than all the other languages because it gives patent rights uh and that why do you care
[00:36:22] about licensing you're just at the at this point you don't care but i'm just going to give you the
[00:36:26] short long and short of this when you're making projects you want to my opinion you want to release
[00:36:30] it under licenses that are going to allow you to use your code on the job if you release code under
[00:36:35] gpl v3 uh or any of these other tainted licenses the chances of you being able to use the code that
[00:36:42] you wrote on a program for work will go to zero because your work the lawyers at your work will
[00:36:49] not allow you to use your own code you might not agree with the principles of gpl uh v2 and the
[00:36:54] fact that these companies are raping everybody and using all this code doesn't matter if you
[00:36:59] want to use your code use a license that your company likes otherwise you have no chance no
[00:37:07] chance of that code ever making it into any repo that you want to use and if if you're the kind of
[00:37:12] person who wants to do it on the side and then kind of commit it which is usually against company
[00:37:15] policy you're more likely to to not get fired for for generating code publicly and on under one of
[00:37:21] these permissive licenses okay and then you then so that that is a small detail but the software
[00:37:27] engineers out there who are professionally employed to write code need to be aware of this.
[00:37:31] The Apache 2.0 license is by far the most palatable license to corporate enterprise in the universe
[00:37:38] than any other license. There's just no debating that in my opinion. Even more than BSD, which has
[00:37:44] several different versions. Okay, so we're going to name it LearnGo. We're going to put that out
[00:37:47] there. Clone into repository locally. Yes, we're going to do that. You should know how to do all
[00:37:51] these things from the command line. If you don't, learn that. But I'm assuming you do. And so,
[00:37:57] So I'm using the shortcuts, which, as you can see, quite a shortcut, huh?
[00:38:00] Quite a shortcut here.
[00:38:02] Now I got everything here.
[00:38:03] I can go in here.
[00:38:04] Learn Go.
[00:38:06] And I'm going to go put in a moat here.
[00:38:08] Oh, wait.
[00:38:10] Whoopsie.
[00:38:11] Whoopsie daisy.
[00:38:12] Where's my thing?
[00:38:14] Oh, there it is.
[00:38:15] This is a symbol for beginner, by the way.
[00:38:18] Yeah, I think it's Japanese.
[00:38:21] Yeah, that's like the Japanese.
[00:38:24] Learn Go.
[00:38:27] Anyway, so you've got to read me.
[00:38:29] If you don't know Markdown, learn it and stuff.
[00:38:33] Okay, so now we started with a Git repo.
[00:38:37] Let me go ahead and commit that.
[00:38:41] Actually, no, we'll do that a little bit later.
[00:38:44] Default to MIT.
[00:38:46] Nope, don't default to MIT.
[00:38:48] I'm telling you, MIT doesn't grant patent rights.
[00:38:50] The end.
[00:38:50] I'm not getting into licensing with you right now.
[00:38:53] That's not what this is about.
[00:38:54] We're about coding.
[00:38:54] Let's keep it on that topic,
[00:38:56] but that's the reason it doesn't work.
[00:38:58] Yeah, because there might feel like, yeah.
[00:39:02] Oh, absolutely.
[00:39:03] They won't touch that one.
[00:39:04] Can they take your code and patent it?
[00:39:07] No, but they get patent rights to it.
[00:39:09] The beginner surveil will also need to.
[00:39:12] Yes.
[00:39:12] Okay, so I'm not going to read a lot of the comments there
[00:39:15] because it's just going to slow everybody down.
[00:39:17] I do welcome the comments, though,
[00:39:19] as long as they're not inappropriate.
[00:39:20] All right, so because other people
[00:39:24] might have things to offer while I'm talking.
[00:39:26] um how do we start a go project i've done a million videos on this i'm going to do yet another one
[00:39:31] okay every single go project starts with the same thing go mod and it all right uh and
[00:39:40] i know that's weird it's like is this even a module no it's not
[00:39:45] i don't know why but you still need to do it okay um there's gonna be somebody and there's a book
[00:39:51] out there that's like oh you don't really know you're gonna go run above no we're talking about
[00:39:55] starting a project that's going to end up in an enterprise repo at some point and every one of
[00:39:59] those projects starts with go mod init okay go on in it and then the name of the path to get to the
[00:40:06] project that's using github which is why i required it we can do this github.com rwx rom slash
[00:40:12] learn go okay that is the name of the module all right now what did that do we can we can uh cat
[00:40:19] go.mod you can see it's got 1.21 by the way do you not have go installed should i have required
[00:40:26] you to have go installed all right let's talk about that for a second let's talk about how to
[00:40:30] install go uh you know what let's go ahead and write it out here so uh learn go stuff
[00:40:38] all right so we're gonna we're gonna let's do it in order okay so installing go
[00:40:47] um there's a lot of wide-ranging opinions on how you should install govest
[00:40:51] um i again i'm going to show you how to install from the terminal and in a really amazing way
[00:40:56] i'm going to go into my install script uh my install scripts which are in my dot files which
[00:41:00] is already big rob slash dot and we're going to go into uh install ubuntu i'm using cdpath if you
[00:41:09] don't know what that is sucks to be you you'll figure it out eventually um that's why i don't
[00:41:13] don't need z shell um so because i was nowhere near install about you and it went to the right
[00:41:19] place because cd path pay attention go to the boost um all right so now i'm in here ls-l and
[00:41:26] here's all my install scripts i make a habit of maintaining my own install scripts that install
[00:41:30] based on what i care about as anybody who's been around the block enough knows there's usually a
[00:41:35] dozen ways to install any particular thing um and so i like to capture the reason the way that i
[00:41:42] install mine um install go is here here's my go installer script um and i again i'm expecting you
[00:41:53] to sort of know shell um but if you don't know it you can do it in the traditional way okay um
[00:41:59] i i don't know how much we should cover how to install go one of the annoyances i have with
[00:42:05] most books is they don't go into it at all they assume you have it um so i i tell you what i'm
[00:42:10] gonna at least tell you my method okay so i and i'm assuming you know shell at this point um and i
[00:42:17] am now kind of uh on the fence here because i feel like uh i feel like i should actually have
[00:42:26] um i'm gonna put that in my requirements here i i know i'm gonna i'm gonna put that in my
[00:42:33] requirements if you don't know shell i i feel like you need to know shell should i just go for
[00:42:39] what do you guys think uh no that's not valid because it's not going to get the latest
[00:42:45] it's definitely and that definitely will get you enough but it's not going to get you 1.21
[00:42:50] uh it depends on where you are okay so um possible editors uh prerequisites um
[00:43:02] uh you're gonna need to know shell no uh basic uh uh positive shell positive shell uh bash is even
[00:43:12] better okay you i mean seriously if you're trying to code and code and bash and you're doing it
[00:43:20] without a positive shell how can you even do that you can but i just don't think you should
[00:43:30] brew install we'll sell the latest does it got 121 in it all right so um i mean
[00:43:37] how should we cover that my friends how should we cover that this is what i want to know yeah um
[00:43:48] how should we cover installing go uh brew brew install go
[00:44:00] is that it let's let's write them all down real quick all right uh apt uh get
[00:44:06] apt install which is only from the command line you're supposed to use
[00:44:09] app dash get if you're using it from a script you know that right
[00:44:11] it's all goes everyone i every time i like that user on linux mint
[00:44:19] lose the installation what that is very weird uh you can use mansell script if you want absolutely
[00:44:28] yeah uh apt install um go is it go lang help me out here what is it i'm putting them all here okay
[00:44:37] um uh so and then i'm gonna put mine so you can actually run my installer from the internet but
[00:44:49] i don't encourage people to do that so um you know uh uh run my script
[00:44:59] and and i guess um i can just link to it actually no let's do one of these
[00:45:07] see is it going dash go okay so let's talk about that though because um getting the latest one is
[00:45:18] pretty hard uh it's eventu 22.04 lts yeah i mean we haven't made any assumptions about who's
[00:45:27] installing what on when i mean there's got arch people um uh install install it however you want
[00:45:37] but make sure it is 1.21 or above plus.
[00:45:47] Okay, that is like really important.
[00:45:50] Yeah, and the reason,
[00:45:55] note that most of the package managers
[00:45:59] are way behind
[00:46:05] on the
[00:46:07] version
[00:46:08] so you can do any of that
[00:46:11] if you want to run the script
[00:46:13] you can run that
[00:46:15] just give me a second
[00:46:18] gh
[00:46:19] repo
[00:46:20] view-w
[00:46:23] we'll open it in my web browser
[00:46:24] pretty cool huh
[00:46:26] uh i can go find my installer so i'm going to link to the script here so you can pull it down
[00:46:34] and if you know how to run scripts from the command line you know what to do i'm not going
[00:46:38] to show you how to do that uh without talking about it because there's a lot of implications
[00:46:42] about running unchecked pipe to bash which i will never encourage somebody to do unless they know
[00:46:47] what they're doing um if you want to do that fine but that's your choice i'm not doing that i'm not
[00:46:51] writing that down anywhere um it's actually one of the great diseases of the repos out there is
[00:46:59] all the people that are recommending people run unchecked summed on middleman attacked code
[00:47:04] what i mean it's hdps so maybe tls support saves them from that i don't know suffice it to say i
[00:47:12] am not going to tell you how to do it if you don't know how to do it figure it out know the
[00:47:16] implications and or else watch the boost uh install go this is my script i'm going to click
[00:47:21] on raw here uh there we go there's my raw script um i will link to it in the readme though so as
[00:47:29] you look at the readme you can find it um this is my favorite way it's a personal thing that it's
[00:47:35] not official by any means um it's just my way of doing it um i like it because it gets the latest
[00:47:46] one uh without you know too much hassle uh the official way just as i'm going to say it the
[00:47:54] official way to install go uh according to the website unless they've changed it is to go download
[00:48:00] the tarball and extract it in the right spot so they're assuming that you're on a unix system
[00:48:05] period um and you know so i mean it goes without saying that this is a unix centric sort of uh
[00:48:13] application it is true that go programs compile to run as exes on windows um but i think it's
[00:48:20] pretty fair to say that most development is happening um from a shell in in which uh they
[00:48:27] can do this now i have run to a few windows powershell people who are doing go development
[00:48:32] just fine with in PowerShell. And so that's why I'm kind of being careful about saying use my
[00:48:37] thing or go home. And they're fine. They're very qualified. They're it's one of the great things
[00:48:43] about Go is that it doesn't really care what your operating system is. In fact, it goes to great
[00:48:49] lengths to not care about that. That's what makes it such a great language. Okay, so here is the
[00:48:56] actual installer i'll just mention it briefly changes to your target uh those are environment
[00:49:02] variable changes that you would want to do um this use you have to install curl you have to know what
[00:49:07] curl is uh use the jq query against curl to go grab that stuff all of that stuff by the way is
[00:49:12] going to be covered in the beginner boost how to use curl how to use jq uh what structure data is
[00:49:16] all of that we're going to cover all of that um fetch is gonna this is the thing that just goes
[00:49:21] out and grabs a file. It grabs the go.dev download file name. And these are functions which we talked
[00:49:27] about today, actually, in the beginner boost on shell scripting. We're going through bash shell
[00:49:31] scripting right now, POSIX and bash shell scripting in the beginner boost. And this is a short circuit
[00:49:36] to check for those variables, make sure they're there. And then we capture the output of fetch.
[00:49:42] That captures the output of that command into the variable. We're going to talk about that next week
[00:49:46] in the shell and the boost um and then it does the thing i did today we we call the installer
[00:49:52] and we go ahead and install it okay that's guaranteed to get you the latest version uh
[00:49:56] without having to do a build you can actually it's pretty fun actually is to do a um a golang
[00:50:03] uh source code uh copy in fact i think it's i'm just going to take a guess here i think it's
[00:50:09] golang slash golang is it no what is it called uh where uh does the source of of golang live
[00:50:18] i don't i don't remember but it's actually worth doing it right now and you might want to do this
[00:50:24] actually um i mean is it on on github does anybody know jq is another program jq is a program
[00:50:34] i mean jq and curl are programs you're going to need if you're going to run it through my script
[00:50:37] yeah um i'm assuming you have those those things those are free okay goling go so um clone
[00:50:45] golang slash go if you want to take a moment and and and code the and and copy the ghost source
[00:50:51] code uh i strongly encourage no no beginning or uh beginning go class would ever encourage you to
[00:50:56] do this but i do uh reading the go code base is by far i think the most instructive way of learning
[00:51:05] how to code go of any other way better than any book ever um understanding how to get your code
[00:51:12] committed to the standard go libraries understanding what's in the go libraries seeing something as
[00:51:18] simple as how to use uh and when to use like a go-to which people will laugh at but rob pike
[00:51:23] uses go-tos in the compiler you want to write your own parser fine there's like five different
[00:51:27] parsers in the go source code so take a moment to to go look at the go source code and and to
[00:51:35] to to look around in here i'm and and to see what a what a project looks like and to read the
[00:51:41] generators that rob pike who was a primary contributor to unicode you know those emojis
[00:51:46] that you use every day yeah the guy that made golang also made those with the help of thompson
[00:51:53] and others and i don't need to go into detail about how awesome go is but in terms of like
[00:51:59] people who built a bit go was designed by at google by people at bell labs who invented the
[00:52:05] freaking unix operating system rob pike thompson and and donovan huirag you know i don't understand
[00:52:13] why people i mean if i found out that somebody from the original bell labs team was involved in
[00:52:18] creating a coding language i would learn it on that alone just based on that but the fact that
[00:52:23] these people who are um to use brian cantrell's word um bell refugees who went to to google
[00:52:32] they produce this language specifically for extremely high performance extremely high
[00:52:39] concurrency that's very easy to understand and um extremely short in fact the fastest possible
[00:52:46] compile times uh rob pike jokes in a video that they that they came up with go while waiting for
[00:52:53] c plus plus code to compile at google and yeah if if you if you want us to to take those those
[00:53:01] are the considerations of somebody who actually cares about producing software from one of the
[00:53:06] biggest enterprises on the planet if you if you want to take the same priorities uh from other
[00:53:13] languages and you have to ask yourself why did they prioritize this and this and this what was
[00:53:18] the purpose of it and i'm this is what i'm going to fanboy out on go go was developed in and for
[00:53:26] the core needs of one of the biggest enterprises on the planet and people hate it for that right
[00:53:33] they think that go google's got full control over it that they do and they do they gatekeep they
[00:53:38] definitely do but they also but this language has the full support of one of the biggest companies
[00:53:42] in history and you can't say that about any other language the only other language that even came
[00:53:47] close to that was java which had a 500 000 budget from sun microsystems and look at how popular it
[00:53:54] was i mean you can hate on java all you want but in terms of success and adoptability and enterprise
[00:54:01] friendliness of the language java tops the tops the heap it's still the number one or two language
[00:54:07] used on the planet so before you throw go under the bus because google owns it which they don't
[00:54:14] but or controls it consider that that is one of the biggest advantages when you're writing
[00:54:20] enterprise code and i would suggest it's probably the single reason that go go is the enterprise
[00:54:27] standard for code native for cloud native computing kubernetes uh uh helm i mean i
[00:54:33] every time you hear about a really prominent important tool in the enterprise it was written
[00:54:38] to go why do you care because even if you are not going to be a software engineer there's a good
[00:54:44] chance you're going to need to look you're going to get in cryptic error messages in your kubernetes
[00:54:48] logs and it's going to point you to a line of go code in the go source code in kubernetes which is
[00:54:55] horrible by the way the kubernetes code base is disastrously bad um it's just it's exactly what
[00:55:01] you would expect with a bunch of really bad java programmers wrote who are over engineered a bunch
[00:55:06] of code and go who have no idea how to write go um and that's all i'm going to say about that that
[00:55:10] was very negative i'm sorry i can't help myself uh when you run across the 84 character name
[00:55:16] identifiers you'll start to understand what i'm talking about but let's talk about something
[00:55:21] positive the go source code for the most part there's some old stuff in here is actually a
[00:55:27] really great place to go read about go and and you can go like one of my favorites is is a rob pike
[00:55:34] He just goes off for about an hour on the best template language ever created.
[00:55:38] Go templating, which is the basis of Helm.
[00:55:41] There are people who use Helm who have no idea that Go is the language of the Helm charts.
[00:55:48] You want to use Hugo?
[00:55:49] It's a really popular static site generator.
[00:55:52] Guess what?
[00:55:53] They're all Go templates.
[00:55:54] In fact, one of the greatest advantages of Go, period, is writing a template language thing.
[00:56:01] And if you want to see the parser, you can actually go read, um, all of that stuff, um,
[00:56:07] here and, and actually Pike actually gets a pretty, a pretty big, um, Rob Pike has a
[00:56:15] pretty big video on, on this code right here about why he did it the way he did, what he
[00:56:20] picked, when he did it.
[00:56:21] Um, it's actually a really great project to look at.
[00:56:24] So, um, I know you want to get onto your project, but, but at this time it's probably
[00:56:29] worth telling you about go to go source code so you can go uh start digging around in there and
[00:56:34] reading about it okay um another another uh resource that i'm going to tell you about right
[00:56:39] away um is already uh i've already documented this i there's no way i could get away from
[00:56:45] just sounding like self uh promotion uh i created my own awesome go list uh which of course has my
[00:56:51] own stuff in it but not just my own stuff but at the beginning of the awesome go list uh
[00:56:56] artibix.com slash awesome dash go. Um, I list my personal, um, approach to learning it. If you
[00:57:04] didn't have a video to follow along with or something, um, I would start with a tour ago.
[00:57:09] It, it's actually really bad. Um, at some point you're going to give up and then you should read
[00:57:14] how to write go effective. Go so important that you read these tools. We are not going to read
[00:57:18] these together in this thing. I'm expecting you to do this on the side. Um, go one-on-one,
[00:57:23] which is a 600 page book is absolutely fantastic uh i think it's a little bit too pedantic in some
[00:57:29] areas but still it's one of those resources you have available for free um code something with
[00:57:34] concurrency i still think you should use that http or context um we will do that here uh then
[00:57:40] start using go code review comments to see about the style guide read the actual go specification
[00:57:45] at some point which means you're going to need to learn ebnf uh which is a meta language that
[00:57:49] defines the language and you're like why should i learn that because you should learn it anyway
[00:57:53] if you're gonna if you're gonna be even if you're an operations person you should learn how to read
[00:57:57] the languages that define languages uh and i obsess about this particular thing that's why i
[00:58:01] wrote pagan um which is an extension of abnf to degree uh read and learn from the go standard
[00:58:07] library source which i just told you you should be cloning maybe learn uh maybe read learning go
[00:58:12] uh learning go is actually really good uh i do like it but it assumes you know a lot of go it
[00:58:17] does explain things that are not immediately obvious like why should i return interfaces i
[00:58:21] I mean, why should I return, uh, structs versus interfaces, past interfaces, return structs.
[00:58:26] We haven't even got there yet.
[00:58:27] And if you want to, you can start your own bonsai command tree, which we are going to
[00:58:30] do here.
[00:58:31] Uh, we're going to use Cobra and we're going to use bonsai and some of some, at least one
[00:58:35] person snickered there right there.
[00:58:36] Um, because I made bonsai cause I hate Cobra so much.
[00:58:39] Um, but we're going to do both because they're both really important for you to know.
[00:58:43] And that is that.
[00:58:46] So let's go back to where we were.
[00:58:49] Um, uh, let's go back to, uh, we cloned the go code.
[00:58:54] Um, and I, we got the installing go.
[00:58:58] Okay.
[00:58:58] All right.
[00:58:59] So, so as of this moment, we actually have a module.
[00:59:02] Now the next normal thing they would have you do is go mod tidy.
[00:59:04] Uh, go mod tidy is not going to do anything usually, right?
[00:59:09] Uh, because you don't have a package yet.
[00:59:11] You haven't made anything yet.
[00:59:12] So we have go dot mod file here.
[00:59:15] How are we doing time?
[00:59:16] Um, we got one more hour.
[00:59:18] Okay.
[00:59:19] Um, and so now what, right now we need to actually start writing some code. So it's at this point
[00:59:25] that you need to make a decision. Am I writing a package or am I writing a command? And we're
[00:59:32] going to do both right now. We're going to do both within the next hour. So you can make a decision
[00:59:35] about which one. And, and we'll tell you what we end up with. Uh, it should probably be a package
[00:59:41] and I'll tell you why. Um, and there is a ton of material about how to organize your go repos.
[00:59:48] and there's a significant amount of contention
[00:59:50] about how to organize your repos best.
[00:59:53] I'm going to try to touch on that
[00:59:55] without getting pulled into the weeds too much.
[00:59:57] But fundamentally, Go says
[01:00:01] you either are writing a command,
[01:00:03] which specifically means you have a main function,
[01:00:06] or you have a module or a package, okay?
[01:00:11] And since you don't know what either of those really are,
[01:00:14] we're going to start with the command, okay?
[01:00:16] And so we're going to do this.
[01:00:18] We're going to make, uh, we're going to touch a, um, I, now there's a lot of diversity about
[01:00:25] this.
[01:00:25] You can call it main.go if you want.
[01:00:27] Uh, a lot of times I will call it the same as the package name, uh, uh, you know, or
[01:00:35] something like that.
[01:00:36] Um, now this is assuming we want a program called learn go.
[01:00:40] Right.
[01:00:40] Um, and so let's, let's go ahead and do that.
[01:00:43] But I mean, you decide which one you want.
[01:00:46] i uh i think i'm going to call mine main.go all right uh either way right i the truth is i tend
[01:00:55] to use main.go when it's a command to kind of visually trigger the fact there's a command
[01:01:00] there's no rules about this um and i tend to use the name the same name as the package
[01:01:07] when it's a package i've seen people use lib.go as well uh to very immediately visualize the fact
[01:01:14] that you're writing a package so when just looking at it you know what you got right um so now we
[01:01:20] can go ahead here and edit this program so it's now time for us to talk about vimgo and this is
[01:01:26] one of those things where i am not going to go into depth about it but i am going to tell you
[01:01:30] what i installed and i'm going to expect you to pause the video and do all the installation on
[01:01:34] your own because i'm not going to do it okay but let me show you what i'm using and why and how it
[01:01:39] works the way it does and then you can pause and make it happen if that's what you want again i
[01:01:44] told you people are using different ides but i think i owe it to you to explain why mine for
[01:01:48] example has that's going up crossbones where is that coming from uh etc okay so i'm going to just
[01:01:55] show you my vim rc enough for you to understand what's going on um and so i'm not going to break
[01:02:02] down every line of my vim rc i did that under the interviews i'm going to jump right to the stuff
[01:02:07] that's related to what you're looking at if you want to break this down or you have questions
[01:02:11] about it in discord you can ask that um but i'm going to jump right to the stuff that's related to
[01:02:16] go um and here we go where is it install all right so here's my plugins as you can see how
[01:02:24] come you have so few plugins because i don't believe in plugins i think they're bad uh in
[01:02:29] fact the only plugins i can actually justify to myself are those that do syntax and highlighting
[01:02:34] everything else can be done with a shell script and a filter command so you will see very few
[01:02:40] plugins in mind because i don't like building dependencies in my ide uh on extra stuff i want
[01:02:45] to be productive no matter what uh even though software design and development is one of those
[01:02:49] areas that clearly you know some people use emacs for that and i think emacs is probably a better
[01:02:54] editor uh from the terminal for large projects like this um i'm just a big vim guy um i have i
[01:03:00] got there's very amazing uh code coders that use emacs all the time so i just don't right so here's
[01:03:08] the stuff that i have um so i have fatis vim to go uh and i have i have it when i when it when this
[01:03:15] loads it will automatically run the go install binaries uh this pulls down about a dozen different
[01:03:21] binaries that are used for visualization and linting and building and all this stuff um and
[01:03:27] then something that i just started using this year um as something called ale and so i'm using ale
[01:03:33] and then i've set up my sign warnings for ale uh ale is a as a sort of a mentor metal linter for
[01:03:40] everything um and you can i actually overrode uh the go linters to use the go metal linder and the
[01:03:47] go fmt to go build because it was actually doing too much at one point um so i went ahead and cut
[01:03:52] it back to the the main things right so when these things have errors uh it puts it in the margin in
[01:04:00] the gutter it's called uh my vim and if it's a warning there if it's an error it's that and
[01:04:05] that's where that's coming from um the rest of this stuff uh this down this goal link stuff down
[01:04:10] here uh if you use vimgo i really want to emphasize how important it is for you to consider activating
[01:04:16] a bunch of this highlighting i went for several years using vim not knowing that there was a bunch
[01:04:21] of other stuff that i could have been syntax highlighting and it just wasn't turned on because
[01:04:25] it was off by default so i if if that saves somebody years of like you know boring syntax
[01:04:33] color highlighting and go so be it um and so this is this is how i put i have autosave on
[01:04:39] pls enabled which is the language server that's built in um i have the highlight the types
[01:04:45] highlighted operators extra types variable declaration um and i don't even remember what
[01:04:51] they all do um oh forces yeah uh i don't know about this one and i went ahead and disabled that
[01:04:59] one um same ids i mean you can experiment with all those but there they all are for you to go
[01:05:07] consider um i did create a couple leaders uh uh leader you know driven quick things uh i'll show
[01:05:16] you these a bit later but i'm always constantly printing print statements in there so i made like
[01:05:20] a macro for that it's not really a macro but and then the the good old if error equals nil and
[01:05:25] we'll come back to this this is one of the biggest grapes about the go language and that is that is
[01:05:30] definitely there i do have a um another thing here so that if if go is not detected uh if you know
[01:05:38] vim go is not detected on the installer this allows me to take my vim rc file and use it anywhere
[01:05:42] um and if go is on the box it'll i mean actually not if if go fmt is on the box it'll do the right
[01:05:48] thing, whether or not Vimgo and all this other stuff has been installed. Uh, that was pretty
[01:05:53] fast of a summary of how I've set up my Vimgo. Um, uh, and it does extra syntax. I think people
[01:06:02] usually will ask me, why am I doing a code completion? Uh, I'm not going to dive into
[01:06:07] that with you other than to say, I hate it. Uh, I've always hated it, but I could probably be
[01:06:11] convinced to do it if I did it regularly. Um, there's a million reasons to not use code completion
[01:06:17] that that we will talk about um the biggest one being it's already in there and and i i will get
[01:06:25] we'll get into it a little bit later but um vim has a tremendous ability to do things that are
[01:06:31] more powerful than code completion that most people who depend on code completion don't know
[01:06:36] about uh i also don't like fuzzy finders which everybody on twitch is a big fuzzy finder fan i'm
[01:06:41] not i would rather use the find command because i know it's going to be everywhere um does it take
[01:06:46] me a little longer to load files yes but i'm fine with that um uh enabling omni complete
[01:06:54] uh nice docs to use yeah but the documentation like using the docs uh that thing where people
[01:07:01] are like auto docking while they're doing anything i hate that i freaking hate that
[01:07:05] always have all right so that's none of that's really relevant right now because we haven't
[01:07:11] gotten into documentation and all that stuff yet um let me just at least address part of this so
[01:07:17] um so if i'm doing like a project and i'm working on a thing uh a lot of people that are pushing
[01:07:25] for documentation and stuff um they'll you know they'll use completion whatever and let me show
[01:07:33] you some test code really quick just to give you a sense of what i mean here um so here i might i
[01:07:38] want to know the structure of this i can use vim and there's my documentation i didn't have to do
[01:07:42] anything that's already built into vim so i didn't have to do any extra thing plus it's the whole
[01:07:50] if i wanted to jump to the source code of that gd now i have the actual source code of that struct
[01:07:57] the people who push completion and documentation and extra plugins and everything they don't know
[01:08:04] about those commands generally speaking when i ask them about them they've never seen them
[01:08:08] so that's why i do that uh if you want to do fuzzy finding why would you do fuzzy finding
[01:08:15] you want to find an extra program why not just open the program where it is and have it do the
[01:08:20] opening for you and then go back to where it was before with control uh with control zero uh so
[01:08:28] anyway um i i don't want to fight with anybody about their method if you this goes for all the
[01:08:32] the standard go stuff as well uh i use this all the time i would rather look at that and then do
[01:08:38] my own completion of the thing rather than actually have some sort of you know uh sort of
[01:08:44] semi brain dead completion that doesn't have all the information i need i would rather look at the
[01:08:47] docs immediately and then type it out the way i want it than to depend on some kind of uh of
[01:08:53] completion that is my style a lot of people don't like that style that's fine you can do whatever
[01:08:59] you want. I don't care. Uh, but you know that I have to explain myself. Okay. Um, anyway,
[01:09:05] what goes into a program? Let's, let's do this. We're almost done. Uh, we're going to make a
[01:09:11] command and then we're going to make a package. Okay. And then we will end for today. And then
[01:09:16] after that, you can say you wrote your first go program. Um, of course we're going to do hello
[01:09:20] world like everybody, but we have a main.go program. So the first thing you need to know
[01:09:25] is every single file, every single file that ends in .go,
[01:09:33] every single go file must have a package name
[01:09:36] that is mandatory by the compiler.
[01:09:39] So here we're going to have, and they have to agree,
[01:09:43] and if they don't, you can't even run tests or anything.
[01:09:46] So we're going to have package main.
[01:09:48] Now, package main is a special one,
[01:09:52] and this is, if you've done Python or anything,
[01:09:53] you know about this.
[01:09:55] package main is a very special package that is only used by things that get turned into
[01:10:01] executable commands not libraries and packages and modules okay and so within package main and
[01:10:09] this is the same with c right we have a funk which is actually a procedure but it's called
[01:10:14] funk and we talked about functions versus procedures today in bash uh and shell coding
[01:10:19] and i don't want to get into it um there we'll just suffice it to say it's a it's a subroutine
[01:10:24] it's a procedure um and it is not as strictly strictly speaking it's not a function um this
[01:10:31] may be one pascal person out there or sql developer who knows what i'm talking about
[01:10:36] there's a difference between a function and procedure but you use the fun keyword unfortunately
[01:10:40] this is actually one of the things about pearl i really like is it uses sub right and then you can
[01:10:45] you know or python even python uses depth which means you're defining either a procedure or
[01:10:49] function you don't know uh it depends on the nature of the thing that you're defining
[01:10:53] uh in in this language in rust and and and actually nim and a bunch of other ones they
[01:10:59] they they they go all in on the on the function identifier which i really hate
[01:11:03] but it doesn't matter now right away you'll see that there's no like it's very c-like
[01:11:10] um the creators of go uh describe it as being uh an easier c those are their exact words so there's
[01:11:18] a lot of c similarities you can actually write c code in line directly in go code you just have to
[01:11:25] do it in a special way by declaring it i'm not going to do it right now but you can it also makes
[01:11:32] it dependent on a c compiler which we'll see later is a is a bad thing it's kind of an anti-pattern
[01:11:37] if you're trying to write cross compile compilation code that can run be compiled on a mac for a
[01:11:42] windows machine etc which is one of gross grade strings so and we're going to do that right now
[01:11:47] when we compile this so um yeah so hello friend yeah i like i like hello friend let's do hello
[01:11:57] friend hello friend all right we want to get that to print right so how are we going to do that well
[01:12:02] we need to print it and some go programmer just just just lost their mind when i did this
[01:12:09] and i'm doing this on purpose because some some go from are just like what the hell did he just do
[01:12:17] That's right.
[01:12:18] Print Olen and print are keywords
[01:12:19] that are unreserved and unsupported,
[01:12:22] but they are there.
[01:12:23] So these are Easter eggs that you can know about.
[01:12:27] It's actually kind of fun.
[01:12:29] Here, let's ask ChatGPG what ChatGPG says.
[01:12:31] Oh, whoops.
[01:12:33] That was, I did something wrong.
[01:12:35] I, help me, Obi-Wan Kenobi.
[01:12:38] Help me, Obi-Wan Kenobi.
[01:12:41] You're my own hope.
[01:12:42] All right.
[01:12:45] I was going to have it work on this while I do chat GPT.
[01:12:47] Should I use, can I use, can I use println and go link?
[01:12:55] I just want to see what chat GPT says.
[01:12:57] You absolutely can.
[01:12:59] The web code will print hello.
[01:13:04] Oh, that's not, that doesn't count.
[01:13:07] That doesn't count, chat GPT.
[01:13:09] All right, fine.
[01:13:10] Chat GPT is dumb.
[01:13:12] Yeah, this actually works.
[01:13:15] yeah and down here we're gonna we're gonna compile this but we're gonna compile it every
[01:13:20] time we change it and run it actually no let's just run it how about that entr bash dash c
[01:13:25] clear uh go run main.go this this runs it without compiling it and it's simple enough
[01:13:34] that we can do that and we're gonna do main.go all right so oh whoopsie whoopsie daisy
[01:13:42] all right there we go so hello friend
[01:13:46] backtick in double quotes we're going to talk about that uh yep we're going to talk about that
[01:13:52] right away a backticks are the same as kind of the same as single quotes in the show backticks
[01:14:00] are absolute literal constants that means if i were to put this in there i get that see
[01:14:09] um if i do double quotes i wasn't going to do this today but i'll do it i'll go ahead and do
[01:14:15] it anyway well we're doing strings right away but this is going to have its own day uh you can't
[01:14:21] use single quotes because why single quotes are if you're a python programmer javascript you're
[01:14:26] going to be confused right here um it's like nope can't do it because single quotes are only
[01:14:33] for runes. Runes are
[01:14:35] Unicode code points. That goes
[01:14:37] short word for it.
[01:14:38] So, you can't do that.
[01:14:41] I could do this.
[01:14:42] I could do this because that's the thing.
[01:14:45] It'll put a number, right?
[01:14:47] I could put an emoji, actually.
[01:14:49] You want to do an emoji?
[01:14:51] What is my...
[01:14:57] Oh, here it is.
[01:14:57] Wait, there you are. Okay, so let's grab a
[01:15:01] smiley face.
[01:15:03] piece all right uh there you go and it prints out the number right and i mean you can do all
[01:15:10] kinds of things you can actually cast that to a string and now it's a string you can cast it to
[01:15:16] uh a hex a bin or whatever i mean okay so with the point is the point is trying to make
[01:15:23] so uh most people will use double quotes i don't like double quotes because they're hard to read
[01:15:28] uh this is a thing you know and you see it's printing it every time
[01:15:34] um that i change it yeah uh i i tend to use uh the reason i do this is because if you
[01:15:41] if you have like a long string so um stuff equals uh
[01:15:51] yeah this is a line this is a line second line it's actually the third line but you get my point
[01:16:01] right and then we can print this we just do variable assignment which you can probably figure
[01:16:07] out oh right sorry var we haven't done that yet but struff struff is not an identifier
[01:16:13] okay there we go so you see how i put the extra line there and you can probably i mean i'm getting
[01:16:24] ahead of ourselves strings dot uh trim space yeah i mean you know this kind of thing you know what
[01:16:31] i'm talking about right um so so i'm getting ahead of myself here i'm gonna go back so i don't know
[01:16:40] if you saw this but did you see when i did you see when i used the string saying that it
[01:16:45] automatically imported it yeah you definitely want that are they called raw strings raw strings
[01:16:52] versus string literals um that's true but i am hesitant to confirm that exact terminology
[01:17:01] and the reason for that is by the way when you do a print in it like this it prints the standard
[01:17:06] it prints the standard error you should never use that you should use print fm this is a proper way
[01:17:10] to do it this is a this is a proper way to do it this is but did you see how it automatically
[01:17:14] imported it i wanted to show you that there is a thing that doesn't get imported hello friend
[01:17:18] um so there we go hello friend uh if your editor does not automatically import when you use a thing
[01:17:28] you really need to get it to do that it's one of the single most annoying things in all of go coding
[01:17:36] is go code will not compile if you have lines that are unused and people hate it but that is
[01:17:47] a feature according to the go people and i agree um if you if you have a variable declaration and
[01:17:52] don't use it if you import a thing and don't use it it's it won't compile it's like no you don't
[01:17:58] get to write ugly spaghetti code that somebody's gonna have to figure out what where it belongs
[01:18:01] somehow later you don't even get to compile code unless you clean up after yourself and i absolutely
[01:18:07] love that i personally love that but a lot of people hate it uh are still in those backticks
[01:18:13] like you did yeah hard coding html into backticks is a really common way to do it yeah uh usually
[01:18:19] templates will be in backticks um i do my my documentation in backticks um when we see later
[01:18:27] how you can embed variables um i'm sorry embed files uh it's not as important to be able to do
[01:18:34] that but but it it is definitely a way to do we haven't done variables and strings at all
[01:18:38] so so we're just doing our go so the goal here is to just get a get a piece of code to compile
[01:18:43] all right so let's let's actually revisit what i did down here to run the thing so i'm not
[01:18:47] covering the ntr you should already know it and we're running a program clear and then we're
[01:18:51] we're running GoMain, Go.now. We can obviously run that by ourselves. Go run
[01:18:56] main.go. And it runs the program, all right?
[01:18:59] I actually, we had a guy at work
[01:19:03] try to deploy into production a Go program
[01:19:07] doing that. And I just had to shake my head.
[01:19:11] I was like, you know, Go is a compiled language. Yeah, but we don't need it.
[01:19:15] Really? You know what's really funny, fun fact?
[01:19:19] There are benchmarks out there that show that Go Run is faster than Python.
[01:19:25] It's doing exactly what Python does.
[01:19:27] It's compiling interpreted code and then running it.
[01:19:29] It's faster than Python at execution, at startup time.
[01:19:33] Because it's such a brilliantly made language in terms of compilation speed.
[01:19:39] That was Rob Pike's really pedantic thing,
[01:19:42] is he made sure that it was always going to compile as fast as possible,
[01:19:46] which is why that you always have to put import statements on.
[01:19:49] There's some things you have to do at the beginning of the file
[01:19:51] that make it annoying in every file,
[01:19:53] but those tiny little annoyances
[01:19:55] keep you from having to write macros
[01:19:56] and conditional macro code and all that stuff
[01:19:59] because it's always at the top of the file.
[01:20:01] So certain things must come at the top,
[01:20:03] and we haven't talked about it yet,
[01:20:04] but that's what makes it faster.
[01:20:06] In interpreter mode, yeah.
[01:20:10] Well, so normally you wouldn't do that, though, right?
[01:20:14] So normally you would do this.
[01:20:15] So there's the three things you're going to do with go code is you're going to go run main.go or something like that, right?
[01:20:21] That's just going to run the code as is.
[01:20:22] That normally won't work, though, because it only works in a very limited case where all the dependencies can be resolved from the same system.
[01:20:30] It's just like you would do for a shell code or something, which is very unlikely, you know.
[01:20:35] I'm pretty sure.
[01:20:38] So, like, if we had, oh, God, what could I do?
[01:20:40] I could do, like, a terminal dependency.
[01:20:42] trying to figure out what kind of dependency i could do that i could make a dependency on um
[01:20:46] but that just know that that's not normally done instead what's done is go build um and
[01:20:53] if you're familiar with c or make uh it's the same thing and now it's important that
[01:20:58] i mentioned that a lot of go programmers put make files unnecessarily i call them phony phony make
[01:21:02] files um just because they don't want to type go build and if that's you fine i i am not a fan
[01:21:11] of phony uh if you know about c and you know the reason make was primarily made to make dynamically
[01:21:18] look libraries do the linking properly so they didn't have to re recompile all the statically
[01:21:22] you know all the all the libraries and link them together i mean there's very real reason that make
[01:21:26] was made and it was primarily to do c and go doesn't have any of those requirements and so
[01:21:31] every time i see a make file and a go project i'm like they have no idea what they're doing
[01:21:35] nine times out of ten they have no idea what they're doing they're over engineering it's not
[01:21:38] not just me who feels this way my peers at work also feel this way um people generally will make
[01:21:43] make file phony make files and they'll end up inducing bringing on a bunch of heartache and
[01:21:48] and stuff because they have to now write shell code on multiple lines but they have to make it
[01:21:52] all into a single big long line and then they have to use the escaping for the templating for
[01:21:56] the make pile and it's absolute crap nine times out of ten if they had just written a shell script
[01:22:01] they would have been better off um and so it's a pet peeve of mine most of the time you don't even
[01:22:06] need that uh in fact generators have been built into the language in order to take care of some
[01:22:11] of the the rough stuff you can actually do go generate uh which will run the generate segments
[01:22:15] in that code we haven't even got there yet but i'm just telling you as soon as i said go build
[01:22:19] somebody who's a make person is going to go like isn't there a make file can i put it all in a make
[01:22:23] file don't do it i'm just going to ask you politely as a service to the world do not reach for a make
[01:22:30] file until you have a need for a make file phony make files are phony don't do them
[01:22:35] um uh recursion lambda calculus probably i don't know uh okay so so uh or a build.sh a
[01:22:47] build or a build.sh those are my my i'm a fan of those things all right so we're going to do go
[01:22:52] build, um, and you'll see that by default, uh, go build by default automatically builds a binary
[01:23:01] that matches the name of the directory. This is super important. Okay. The parent directory is
[01:23:08] the thing that determines the name period, whether it's a package, a command or anything. Okay. And
[01:23:14] if you're coming from the C world, you're probably like, well, don't I have to tell it what to name
[01:23:18] it you know is it going to be like something.a you know no go automatically infers the name of
[01:23:24] everything unlike c so so you get this program right and then you can now run the program of
[01:23:29] course you have to do that slash learn and you get your hello friend right and by the way the
[01:23:34] time on that the execution time is insane uh uh do i have my benchmarker here hyperfine do i have
[01:23:42] hyperfine here hyperfine uh studio app app install hyper you guys ever use hyperfine
[01:23:50] written in go by the way my super secret password don't look all right i'm gonna run hyperfine on
[01:23:58] this hey thanks for the sub um why are we talking about c world did you see my fishies
[01:24:07] okay fine um i promise i'm not hurting any animals hyperfine dot slash i mean this is
[01:24:21] it's kind of a chatty box so this isn't real but hyperfine is a really amazing benchmarker
[01:24:26] you can actually write benchmark test cases and go um but if you kind of want to have fun with it
[01:24:32] without it um so let me just let's just let's just compare that to a shell script really quick
[01:24:38] okay um so if i write that exact same code and uh what am i gonna say uh i mean greet
[01:24:48] we were doing greet earlier right rei greet uh bennish uh i mean this should be pretty damn fast
[01:24:55] right hello uh friend we even put it in a hell friend um i'll put it in a thing uh and create
[01:25:07] all right so let's try that one hyperfine
[01:25:11] yeah we can actually do both of them i think
[01:25:15] yeah i think we can do both compared to each other yeah yeah there we go
[01:25:25] isn't that cool so whoops um i was trying to zoom there we go all right so benchmark one
[01:25:34] uh summary greet ran 1.61 plus times faster than learn go so almost two times as fast now we're
[01:25:45] talking about something that has very little to do um but it was still you know um it was still
[01:25:53] also we were not doing anything that had to call out to another command which is shell you would
[01:25:58] have to do right like if i the bash code is a little bit misleading no i use dash though which
[01:26:05] meant that it did call out to the program okay so i'm surprised that's actually a pretty good
[01:26:09] performance from michelle script um anyway i mean it wasn't a very long estimation i bet if we did
[01:26:15] it a little bit longer uh it would it would take a little bit a little bit more but the point i'm
[01:26:19] trying to make is that there's a reason that we compile code. And the first reason is that it
[01:26:25] executes faster because it doesn't have to start up an interpreter. And I don't know how much we
[01:26:31] should talk about interpretive versus compiled languages. But I think we need to, how much time
[01:26:36] we got? We got 30 minutes. So let's have that conversation and let's show you how to do this
[01:26:44] without doing that one last thing go build um you can actually give it a name you have to do go
[01:26:51] the help is horrible by the way it's i i hate it they didn't follow posix on the dashes it's it's
[01:26:58] one of my biggest complaints output there it is go build so if you want your c-o other other name
[01:27:06] uh it'll still be other name same thing uh files are the same and they're pretty much the same
[01:27:14] exact file okay so that's all um on that and then um let me move our greet thing
[01:27:20] okay so so that that is how you make a command right now we learned about procedures today but
[01:27:32] let's say you want to make uh you want to do this and you want to put a greet in a function
[01:27:36] this is how you do it in shell like we did today um you need a funk here right and they put this
[01:27:43] here and then you say i put this program here and you get crazy with it we're just going to do
[01:27:50] greet for now because i want to get through this um and that's it there's no semicolon there's
[01:27:56] implied semicolon insertion if you know what that is i'm not going to get into it but you can
[01:28:01] actually but and then and by the way every time you save uh so fmt front line uh other thing
[01:28:08] if i were to do this it'll actually make the line do the right thing um because uh something about
[01:28:16] vimgo is that it automatically lents the code all the time and i today in beginner boost i was
[01:28:22] trying to get that to work with sh fmt for shellcode and i could not do that because it prints
[01:28:26] the standard error output instead of error when it has an error which is a huge bug but go does
[01:28:31] not do that go actually saves it properly vimgo is pretty damn amazing i'm not gonna lie um and
[01:28:39] it's been around forever and it's really highly supported so so so there we go so now i i've got
[01:28:46] this code compiling um oops i already had one of those oops i already had one of those uh where's
[01:28:52] my entr so another thing you could do here is if you wanted to if you want to actually do the
[01:28:57] compilation you can just go build right and then i could do dot slash what is it called
[01:29:04] uh let me go yeah and so now it's running every time i change it load uh hello friend
[01:29:15] let me do that so at that point it's actually compiling it and the difference is it's creating
[01:29:20] a file every time right there is one last thing to show you with regard to commands
[01:29:25] and that is how to automatically compile and install them into your path and this is actually
[01:29:33] really cool especially if you're doing like really active development on something and you don't want
[01:29:38] to have to do that slash you just want to have it available you got to be careful though because it
[01:29:41] will blow out any existing thing that's already in your path when you installed go it automatically
[01:29:48] set up a go path for you and i've been debating about how much to dive into the go environment
[01:29:55] right where all the environment variables are where they live what they do um i'd rather like
[01:30:00] ease you into that and just hit you with it all at once um but one of the things is that and and
[01:30:09] um i'm just going to do this i'm going to do uh so you go env that'll tell you all your environment
[01:30:16] variables right you can read about all these but and i don't want you to be overwhelmed right now
[01:30:20] okay the important one though is go bin which you'll need to set uh i have gone ahead and set
[01:30:27] my go cache because i want to use the xdg desktop standards for that so i put it under dot cache
[01:30:33] which is unlike the default and i put um uh dot config for my going view and so i added some
[01:30:42] specific environment variables these are in my bachelor see if you want to go look
[01:30:45] um uh so here they are uh oh um so i have go bin as in dot local bin uh go proxy direct cgo
[01:30:58] enable we're going to talk about those later um we will i promise uh i do suggest you put cgo
[01:31:05] enable to zero because then if you accidentally compile something that's going to see dependencies
[01:31:09] You're not going to shoot yourself on the foot with C compatibility, cross compatibility compiling.
[01:31:16] Go private.
[01:31:18] This allows you to not go pull down the repos from the internets, right?
[01:31:28] It will actually force it to go look at it.
[01:31:32] And I think all the rest of the stuff is pretty much the normal stuff.
[01:31:38] go private go path go bin okay local bin yeah the reason i want to show you the go bin is because
[01:31:43] whenever your go bin is set to that is where this will work if you do go install uh instead of go
[01:31:50] build it will it will install it into your path so now i have now i have a binary in my binaries
[01:31:59] now again if you're doing this and you have a production version that's already there you
[01:32:05] obviously you just blew it away right uh so so don't do that but if you if you're writing so
[01:32:11] much go that it's kind of becoming like a shell script replacement which i'll show you how i do
[01:32:14] that with bonsai um you might you might like that okay uh i actually have a an alias uh for this
[01:32:24] called i have it sort of called goy the reason i put it in here is so that i could do a little bit
[01:32:28] of logic and um i can execute it from from anywhere uh if you don't know the difference
[01:32:33] between go install and exec go install make sure you read about exec it's super important you
[01:32:37] understand that um but so we're going to go and that just installs my my my learn go okay more
[01:32:47] frequently so everything i just showed you is very specific to making commands right um but
[01:32:55] you know i'm going to go ahead and tell you that i don't use commands very much
[01:32:59] um most of the time i spend developing a package uh that can be used by a single monolith command
[01:33:10] or as an independent command and i i do that in bonsai and in cobra and and cobra actually has
[01:33:16] the same architecture um we're not going to dissect what i just said for a while but the
[01:33:24] takeaway is you're almost never just making a program, right? You're almost always making a
[01:33:31] package and then you want a program that uses something from that package, either to test it
[01:33:37] or is an artifact or something like that. So for the remaining 20 minutes of today, I'm going to
[01:33:43] show you how to start probably 90% of all Go code you would ever start. And the answer is start by
[01:33:53] making it a package so we already have this here right so we're going to leave this function in
[01:33:59] here and we're going to make a new directory called cmd and we're going to make a new directory inside
[01:34:05] of cmd called greet and we're going to edit a file in here called main.go and hey look it did
[01:34:13] the right thing because it knows what it's doing all right now it's going to call greet and it's
[01:34:18] going to bark at me because it's like i don't know where greet is where the hell is greet
[01:34:21] all right so so this is uh where we kind of get into some interesting things and here we have a
[01:34:32] greet function but my command can't see it so the reason it can't see it is because it's not
[01:34:38] exported and i'm going to do something ago that freaks everybody out the first time they see it
[01:34:43] But I just exported Greed.
[01:34:45] What did I do?
[01:34:48] I just exported it.
[01:34:50] I didn't have to put exported or public or anything like that.
[01:34:59] I just changed the letter from a lowercase to an uppercase.
[01:35:02] And this is one of those cute things about Go that people hate.
[01:35:07] They freaking hate it.
[01:35:13] They do. They either love that or they hate it.
[01:35:15] And I've been doing this long enough that I'm kind of on the fence.
[01:35:19] And I'm going to tell you a secret today, if I have time,
[01:35:25] about how you can live in a world where what I just did is a truth, is a true thing.
[01:35:31] Because obviously, let me just put out the argument against this.
[01:35:40] What happens when you want to take that function
[01:35:42] and you've written a true function,
[01:35:44] which doesn't have external dependencies, right?
[01:35:46] And you want to put that function in another package
[01:35:48] and it happens to be private.
[01:35:49] What do you have to do?
[01:35:51] A lot of people hate it.
[01:35:55] I know.
[01:35:56] I'm going to tell you a way to work around this though.
[01:35:59] In fact, I'm going to tell you a way
[01:36:01] that you can export every single symbol if you want
[01:36:04] and still use them as if they're private.
[01:36:06] And I'm going to strongly encourage you to do this.
[01:36:10] And I am going to take all kinds of hate for saying this, but I am going to teach you this
[01:36:15] on day one. I coded Go for eight years before I knew this. And I'm going to teach you this on day
[01:36:23] one so you can save yourself a lot of headache. It is very much too magical. People hate it.
[01:36:28] And I'm going to tell you, so this is my personal opinion. And I get flack from this from people on
[01:36:35] team all the time they don't agree i think personally i think every single function should
[01:36:42] be exported period i think everything should be exported i'm going to show you how to hide those
[01:36:48] functions in a way that does not break code okay uh if you if you're going to change the scope of
[01:36:55] a thing i mean unless you're really sure that it's like some stupid little like podunk thing
[01:37:00] that nobody's ever going to use, right?
[01:37:02] Which in my case is almost never.
[01:37:04] I very rarely do that.
[01:37:05] You can do this.
[01:37:08] All right, so first of all,
[01:37:11] we had to export it in order to be able to see it, right?
[01:37:14] So this now, great.
[01:37:15] Now, this is where Vimgo gets really, really, really magical.
[01:37:19] I save this and it will take a while.
[01:37:23] Come on.
[01:37:24] Do you not know about it yet?
[01:37:26] Oh, I know what's going on.
[01:37:30] Um, I don't want to show you go work yet. It's going to be confusing. So we need, we can't find
[01:37:37] greet. So greet was from learn.go, right? Learn.go is our, is our, you're like, what the hell just
[01:37:42] happened? It's like, I can't find it. Okay. That's because remember we talked about the whole main
[01:37:46] thing. So we're going to, the other thing we need to do, turn this into a package is change the name
[01:37:50] to learn.go or lib, whatever you want. And, and up here, we're going to change this to learn.go.
[01:37:57] so the package name now goes with the pet with the name they don't have to be the same another
[01:38:03] thing i was never taught as a beginner there is no law that says the package name must match the
[01:38:10] directory name in fact often you'll get a go repo to be like learn dash go and then the package will
[01:38:16] be like learn in fact let's try that let me show you what happens when you do that this is something
[01:38:21] i was never taught as a beginner i wish i would learn it um so so we have learn go right and um
[01:38:29] so we have the go.mod and now this is declaring it as learn go right but the package is actually
[01:38:35] learn so let's see if i can get the situation so you can see it
[01:38:40] so i can do this learn there we go you see what it did isn't that cool
[01:38:50] so that imported the package that we needed the mod init line was used that's the one in mod and
[01:38:56] go.mod it used that that is the path that's where to find the code okay and that's the unique
[01:39:02] identifier in the caches and everything so you you definitely want that but you'll see what it did
[01:39:07] it automatically imported an alias so it put an alias up here that says but the name of the actual
[01:39:14] package there is learn and that's not contained in a file anywhere that's just because package
[01:39:21] learn is on the first line of all the files in that package directory nobody ever taught me that
[01:39:28] as a beginner and i wish they had taught me that i used to think that all my stuff had to be my
[01:39:32] package names had to be learn-go and i had like learn-go dot in my code like an idiot so because
[01:39:39] honestly they don't teach you that um and and uh thanks for the going tutorials you're welcome
[01:39:48] um okay so one last thing here about we got we got a little bit of time here
[01:39:53] so so this is how you import yeah so now i'm running a function that's in this package and
[01:39:59] i really want you to see this it is idiomatic what does idiomatic mean uh what does idiomatic
[01:40:07] mean? I'm going to use this word a lot. Uh, if you're going to become a coder of any kind,
[01:40:12] you need to understand what idioms are and what idiomatic means. Idiomatic means expressing
[01:40:18] ideas in a way that is natural to a particular language or culture. So whether, um, it's
[01:40:24] idiomatic to like tap your throat anytime you want to go drink alcohol in Russia, or
[01:40:29] it's idiomatic to go both in France when you don't have an opinion, uh, or it's, it's
[01:40:36] idiomatic to go oppa you know when you like pick up your grandkid in germany those are idioms
[01:40:41] right these are idiomatic ways to to to do things um sometimes sometimes there will be
[01:40:49] an idiomatic way to do the same thing but the idiom is different between the languages
[01:40:54] okay and this is a real big thing in programming programming the idea of idiomatic uh people will
[01:41:01] say it's not the right way to do it. What they really mean is, in fact, sometimes people will
[01:41:07] say that is not the normal idiomatic way to do that in Go. And they'll be like, what does that
[01:41:12] mean? They're like, you're doing it wrong. That's what they're saying. So it's idiomatic in Go
[01:41:20] to not repeat yourself, which means that you use the package name as you're designing your code,
[01:41:27] you use the package name as a part of the identifier right and and that is not the same
[01:41:35] in other languages they they will have big long identifiers and and in general and this is all in
[01:41:41] the go style guidelines by the remember that thing i told you awesome go if you read essential go
[01:41:45] they'll go over this they'll go over all these things uh in excruciating detail and um so it's
[01:41:52] It's idiomatic to name things based the length of an identifier to match the scope.
[01:42:00] So if something is very, very isolated, like an affordable for something, maybe one letter, lowercase, et cetera.
[01:42:07] Right. And then if you've got high level package functions that are going to get called by everybody and you don't want to have them documented all the time, maybe you're going to get 30, 40, 50 characters in there.
[01:42:15] But rarely are you going to get more than that and and stuff.
[01:42:20] It is not idiomatic to chain dots, as you would see in Rust or Node or any of those things.
[01:42:26] The dot chaining that happens in other languages is definitely not idiomatic Go, with a few exceptions.
[01:42:34] For example, the date library, but the date package.
[01:42:38] So what are we doing here?
[01:42:41] So here we have a program that actually runs.
[01:42:43] Okay, so how do I run it?
[01:42:45] Because it's like hiding from us now, right?
[01:42:48] So let's do this.
[01:42:49] say actually i'm going to change learn go to learn.go okay and i want to do my go run i can
[01:42:56] still do that now this is kind of weird you can't do cmb you got to do dot slash uh cmd um what do
[01:43:04] we call greet uh greet is not in the standard library so i can't find you what this this this
[01:43:10] bugged me for a long time you got to put dot slash in there for some reason i do not know why
[01:43:13] you just do um so that's the run version and then the build equivalent is of course the same
[01:43:19] now we have a reet here right according to the thing and the other piece of this is the same so
[01:43:26] go install.cmd.greet right now you can actually install stuff um remotely uh just by providing a
[01:43:37] url but we're not going to do that just yet uh maybe we'll start with that next week it's one of
[01:43:43] the better uh thing i mean installing go programs very frequently on the install page will be run
[01:43:48] this go command you know if you have go installed you just say go install boom and it grabs it off
[01:43:52] the internet installs you're done there's no packaging at all um because you got a standalone
[01:43:57] binary that can do everything it needs to which is the seriously one of the greatest advantages
[01:44:01] of this language um so so here we have you know that same problem so i can type greet here uh
[01:44:10] which greet uh i can do type uh let's see let's do file which greet and see what kind of file it
[01:44:19] is we see that it is an l binary lsp executable it hasn't been uh it's a go build id it's not
[01:44:25] stripped it's got a lot of debugging information in it we're not going to get into this but when
[01:44:30] you get good and you're going to do this is more for your deployment people um at some point there
[01:44:37] you can you can build it so that it's really smaller um and actually the the the binary is
[01:44:44] pretty damn well obfuscated so it makes it a very popular language with um hackers uh
[01:44:49] last year ago had a four thousand percent increase in uh signatures in malware uh because people are
[01:44:57] rebundling uh existing c malware as go and then are obfuscating the signatures and rob pike
[01:45:03] actually officially ask people to stop doing that uh but go is a super big darling with hackers
[01:45:11] because they can put so much into one and actually my bonsai uh project has been used to build root
[01:45:16] kits um i happen to know so um because it's just so easy to to throw any kind of commands you want
[01:45:24] in there and have a single binary that you can obfuscate anytime and rebuild and and have it
[01:45:29] bypass all the signatures so if you're a hacker who writes malware go is your language man it is
[01:45:34] like pike would hate me for saying so but if you're a malware writer uh i mean and it it's just really
[01:45:43] amazing for that kind of thing uh pick the bill for aos yes it does so let's actually talk about
[01:45:48] that for a second we have a little bit of time left um so we built our package we built our
[01:45:53] command in its standard location the cmd is is idiomatic right it's that's not forced on you
[01:45:58] that's just the way we do it right um and now now what so let's actually make a binary that doesn't
[01:46:04] run on this computer yeah this is pretty cool so we're gonna do this we're gonna say uh there's
[01:46:09] two environment variables one of them is um go goss goss uh goss equals windows right and we can
[01:46:17] you go build uh dot slash gmd slash uh greed and now we build a greek command that it's got an exe
[01:46:28] how cool is that you want to see this one blow up there you go can't do it no not gonna do it i
[01:46:34] don't have a windows machine loaded up right now but if this is an executable set it from windows
[01:46:39] uh you can compile for arm you can compile i mean the problem with android any of those is
[01:46:45] there's no GUI right but and there it's graphics applications are not in go sweet spot they never
[01:46:53] will be and they really aren't so however there are a bunch of you can you can embed an entire
[01:46:59] that has an embeddable file system so you can take so you can instead of using electron a lot
[01:47:03] of people do this instead of using electron you can embed all the resources for like a like an
[01:47:08] application of PWA or something like that and you can run that thing and it will use the web browser
[01:47:14] of the host system as the GUI.
[01:47:16] It's absolutely brilliant.
[01:47:18] It's one of the most amazing ways to use.
[01:47:20] It will do RISC-V, yes.
[01:47:22] Fine, I've heard is pretty good.
[01:47:25] But yeah, so people are not picking Go for that, though.
[01:47:29] I really want to be clear on this.
[01:47:31] Go is not, the sweet spot of Go is not GUI applications.
[01:47:35] The sweet spot of Go is microservices
[01:47:38] and command line things.
[01:47:41] for example uh the gh tool the gh command line tool uh repos this thing here uh gh repo lists
[01:47:49] this nice colorful thing um the gh command line tool is written entirely in go
[01:47:55] and it's using uh charm bracelet to to do uh markdown rendering which is what i'm using for
[01:48:01] this so this really amazing markdown renderer uh is also using go so uh and that this is my
[01:48:08] mb command right here that's all it does it just runs glow glow is also written in go and it is a
[01:48:13] it is a command line framework there are a lot of command line frameworks in fact
[01:48:17] as fast as web frameworks come out uh for you know node it's almost the equivalent and there's
[01:48:24] always another you know command line framework of some kind or terminal based ui framework that
[01:48:29] comes out for go go has an extremely rich um ecosystem of terminal based tools tools tools
[01:48:36] we're dealing with like cell-based terminal manipulation, et cetera.
[01:48:39] So, but I think I covered what you were asking there
[01:48:43] about compiling for another architecture.
[01:48:45] I don't think I can overstate how cool that is.
[01:48:50] You know, I wrote enterprise multi-host targeted systems
[01:48:56] in Perl in the 90s and say 2000s
[01:48:58] that ran on 50,000, 52,000 machines for the Fortune 500.
[01:49:02] And we had to use a thing called Indigo
[01:49:05] Perl to exe which compiled the Perl interpreter inside of a tarball essentially and then untarred
[01:49:11] it and ran it every time kind of like to do with Python environments now the idea of having a single
[01:49:16] binary the standard libraries of which are all aware of the different operating system in fact
[01:49:25] we're not going to get into this but you if you add you can actually add pre suffixes underscore
[01:49:30] win and you can have multiple different files that get compiled automatically into the different
[01:49:36] binaries to go for the different target systems um and and i just want to show this off a little
[01:49:41] bit i actually have this in my term library um so so i wanted to determine the window size and go
[01:49:47] and so i deliberately i mean this can be you have to have a if you have a curses um if you
[01:49:55] have ncurses and you know you have a unix system uh it's wind size wind size test um so wind size
[01:50:03] that i'll show you this so so here i have this this build directive here that we haven't gotten
[01:50:07] into but i just want to let you know about it um if this is don't put don't build this if it's an
[01:50:13] aix machine js and plan 9 windows android or slurice otherwise use this right and the reason
[01:50:19] is because i'm using a syscall so this is you know it's this is sort of akin to it's the rust
[01:50:25] kind of stuff right you can use unsafe pointers and there's a whole bunch of like low level unix
[01:50:29] c level kind of things that you can use if you really want to get to those things and a really
[01:50:33] great thing about go and i just cannot overstate how freaking cool this is is that you can have
[01:50:39] conditional compilation of that stuff based on a generator line so when i build this code for
[01:50:46] for a system that does not meet these criteria uh it ignores this and it runs the other one
[01:50:53] and runs my dummy so my dummy just says okay i'm just gonna punt and i'm gonna submit the
[01:50:59] same win size and i'm gonna i'm gonna force these integers to be the same and then i just document
[01:51:03] that in my package um and and and i over here though i can actually query the system using you
[01:51:10] know the the very low level syscalls for this kind of thing that only exists in certain operating
[01:51:14] systems but there are enough operating systems that support it that i can actually include
[01:51:19] conditional compilation just by setting up a generator line and i mean if you have ever done
[01:51:26] enterprise development for cross cross-platform development for multiple targets multiple os's
[01:51:32] across enterprise and not just linux and windows and mac i mean there's a lot more out there right
[01:51:36] especially in the arm world now i think i don't i think you might be able to get the beginning of
[01:51:41] an understanding about why that's that that's so cool we haven't even got to the point about testable
[01:51:47] runnable compilable examples that are automatically included in your documentation um you know so as i
[01:51:53] finish out my fanboy rant here uh about go the reason i'm such a huge fan despite the stupid
[01:52:00] thing with exports which i'm going to end with is because it has been designed from the ground up
[01:52:07] to do what i want to do which is right software that runs anywhere that compiles and it's not
[01:52:15] the stupid lie that java gave us that right once run anywhere this truly is right once compile for
[01:52:22] everything run anywhere that's what it is and the number of os's that are supported you can just you
[01:52:28] can go look at them all up uh and they're constantly adding new ones all the time and you're talking
[01:52:33] about native compilation so this stuff runs at native speeds at c compilation speeds and that
[01:52:40] rival you know other languages that don't have it um if you know enough about languages you know
[01:52:45] that garbage collection is a thing uh very controversially go and decided to keep garbage
[01:52:49] collection in because it decided to be a little bit more like python and less like c in that
[01:52:53] regard uh garbage collection is not a bad thing it usually saves you from a bunch of unnecessary
[01:52:58] complexity which is pretty much what rust forces on you it also forces ridiculously long compilation
[01:53:04] times so there are advantages to that and c++ has got much smaller binaries etc etc but the the
[01:53:12] The reason Go is so appealing to the enterprise is because it's really, it's walked that very,
[01:53:17] very careful middle line between being too bloated and needing an interpreter like Java
[01:53:24] or being too lightweight and too optimized, which is more about game development, that
[01:53:33] kind of thing.
[01:53:33] So that, and if you want to do that, you can.
[01:53:37] And so that's why, I mean, go really goes targets are, uh, go was made at Google very specifically.
[01:53:43] They've said this over and over again to replace, uh, some of the systems written in C++, uh, Python and Java.
[01:53:50] So, so you're going to see a bunch of code bases that come from there.
[01:53:54] In fact, the Kubernetes code base was, is, is a perfect example of really bad go code written by Java programmers.
[01:53:59] Um, and you know, that stuff predates, um, that company for a long time.
[01:54:05] Um, I mean, a lot of the stuff in Kubernetes was written way before it was ever planned
[01:54:09] to be released, which is why I kind of forgive him for that.
[01:54:12] Let me show you, let me, let me end with one trick here.
[01:54:15] Uh, one last trick to go and I'll read some of the, some of the other stuff here.
[01:54:19] Um, uh, is it difficult to land a job and go?
[01:54:25] Hell no.
[01:54:25] No, it's not.
[01:54:27] No, you just have to know how to code.
[01:54:29] I know that because I helped a beginner with a psychology major, get a job and go for a
[01:54:33] hundred thousand starting salary um so it's it's go is one of the most employable languages on the
[01:54:39] planet right now it's not the most employable java and python still beat it um but yeah rust
[01:54:44] is like number 30 on the list um so anyway let's let's talk about how to save yourself from
[01:54:51] exporting what is the problem with this and i'm going to end with this and we're kind of going
[01:54:56] over but let's let's let's end with this what is the problem with exporting greet here
[01:55:01] right what's the problem with this what if i don't want people to use greek so i exported this and i
[01:55:10] made it available to the command right and my command cannot even see it when it's private and
[01:55:16] it's not exported right and i need to do something with that right but what if i want to say i don't
[01:55:25] want anybody else on the planet to ever use this i i'm the only one who wants to use this i want
[01:55:30] that function to be internal now i want any other project i want any other project in this particular
[01:55:39] module to be able to use it right i want to export it for them only but i don't want some person out
[01:55:47] on the internet to import my thing and be create a dependency on it which is a very real concern
[01:55:52] right you should you know there's some people would argue you should never export anything you
[01:55:57] should keep everything private and then have you know very be very careful about your interfaces
[01:56:01] which is what you expose to the world because now you have to maintain that forever right so how do
[01:56:08] i do that how do i make that greet function internal to this module well lo and behold this
[01:56:15] is not covered in any beginner material anywhere so help me god you're very welcome i'm going to
[01:56:22] teach you something that i wish they had taught me on the first day they i'm telling you this is
[01:56:27] not in any beginning content content if you can find this in the beginning content for a go
[01:56:32] programmer i will give you a 20 bounty if you can find it because this is not taught to beginners i
[01:56:38] think it should be taught the first day that they learn about exporting okay you make a directory
[01:56:44] called internal all right and by making a directory called internal anything in the internal directory
[01:56:50] is now locked down right now it's up to you to decide what kind of dependencies you want to put
[01:56:58] here so if you wanted to call internal internal.go which i have done in the past um but that's
[01:57:06] usually not very idiomatic right who wants to use internal.greet you know it's probably better for
[01:57:13] us to come up with a better packaging but let me just show you that this actually works though
[01:57:16] so so i can go in here and i can say internal.greet and now i want to go get it and that will compile
[01:57:24] and build and everything and you can never import it am i still using the advantage of this is i
[01:57:31] haven't done anything so let's say that i had documentation here which we haven't done yet
[01:57:35] but i had all that great wonderful stuff right and and all of my code everywhere is calling
[01:57:42] greet with a capital G, right? And let's say that I decide that I want to actually export that
[01:57:47] function. All I have to do is move that function into a different package, right? Can't do it,
[01:57:53] though, if it's in the internal namespace. So if you truly want to make functions, instruction,
[01:57:58] everything completely flexible so that you can reorganize your code base in a way that if you
[01:58:07] decide to expose some things, like maybe somebody said, man, I would really wish I had access to
[01:58:12] the thing i saw it in your terminal package and i would love access to it like well let's evaluate
[01:58:15] whether we want to have a you know maintain a permanent dependency on this thing you know
[01:58:20] that's actually not too bad a problem yeah let's do that you can actually move it without breaking
[01:58:24] anything and uh i mean it'll break but it won't break in as bad a way as you think
[01:58:32] okay so let me show you what i mean by that it will break because it's going to change the full
[01:58:37] path so it those paths are going to change but but in terms of you maintaining the code it's not as
[01:58:43] bad i still think you should only export the minimum possible to the internet i agree 100
[01:58:50] but um what i would do is if you if you want to have other things use it and you like the uppercase
[01:58:57] convention or you've stolen this i mean it's another very very common practice in fact
[01:59:03] go programmers are very open about this uh pike in particular they think you should vendor code
[01:59:10] more than you should create external dependencies vendoring code means that you go out you find
[01:59:15] something that's under a permissive license you copy the code at that point in time with a cut
[01:59:22] and paste you put it into your code base understanding exactly what the code does
[01:59:27] reading every line of it and then you create a dependency on that code and make sure to give the
[01:59:30] appropriate attribution to the other people. People in the Go world are more likely to vendor
[01:59:36] and create less dependencies on external things. Now, there are some projects that do not do this.
[01:59:40] There are some projects that have like 25,000 external dependencies. It takes forever to build.
[01:59:45] And there's other people that go in. I mean, let's put it this way. The mindset of most of the
[01:59:54] go community as i've as i've seen it is the opposite of node node the node npm people they
[02:00:00] literally say make a smaller package out of it and put it on npm and then leave it there forever and
[02:00:06] never take it down how many times i've tried to take something off npm they won't even take it
[02:00:09] down we don't know if there's an external i promise you there's not it's nothing i was just
[02:00:13] squatting on something so i could have it later and they still won't take it down i think it's
[02:00:19] because they want to have they want to pump up their numbers about how many packages there are
[02:00:22] i know it is the biggest disaster in package management that has ever happened in the technical
[02:00:27] world period that is not hyperbole the biggest worms of the internet age happened through npm
[02:00:36] some of the worst most horrible code ever because they didn't have signing they just threw that
[02:00:41] out there isaac schuler i think i mean ryan doll threw him under the bus you can go watch it
[02:00:48] on 10 things i hate about node i don't have to say anything you can listen to the creator of node
[02:00:53] talk about how npm was a massive fail if you want to okay i'm not going to hate on node and go
[02:00:59] i am hating on the idea of package management being small and increased dependencies on
[02:01:04] everything that is bad for the internet anytime that you can remove a dependency by bringing
[02:01:09] that code that you know is never ever ever ever going to change because of some simple utility or
[02:01:13] something bring that into your code base maintaining yourself read the lines of code that are there so
[02:01:18] So you know what it's doing instead of just importing it into your project, you dummy.
[02:01:23] I'm sorry, I'm getting a little hot under the collar here because the stuff that's happening
[02:01:29] that's violating us in terms of software development and all the hacks that are happening,
[02:01:34] they're happening because people are importing code without knowing what the hell is in the
[02:01:39] code.
[02:01:39] It's happening all over the place.
[02:01:42] And I just, it warms my heart that most of the Go community doesn't like that, that
[02:01:48] They expect you to, I mean, at least you have checksums and everything on it, right?
[02:01:52] From the very beginning, everything is authenticated and it's over HTTPS.
[02:01:55] And they have a, boy, there was just an announcement at 121 where they actually have,
[02:01:59] they have, what is it, code, what is it, code footprints.
[02:02:05] You can, reproducible checksums in the footprints of the code so that you can be sure that the
[02:02:10] binaries haven't even changed.
[02:02:11] They are so concerned with security.
[02:02:13] In fact, there's actually a Rust thread where somebody was dreaming about having that thing
[02:02:19] and then go released it like this month that you actually have it.
[02:02:22] You can go in and check some of your code and everything.
[02:02:24] So not only is it a favorite for hackers, but it's a favorite for people that are interested
[02:02:28] in security.
[02:02:28] And that goes down to the cultural assumptions about the best way to write code.
[02:02:33] And one of those is bring code into, vendor it, bring it into your code base when you
[02:02:39] can.
[02:02:39] But sometimes you can't.
[02:02:41] So one last thing about this internal thing here.
[02:02:43] and i'll leave you alone so uh rather than having me internal let's actually make a good name for it
[02:02:48] so greet uh using packaging a package name called util is a big anti-pattern in the go world
[02:02:54] uh you're supposed to use something that that makes sense so um i mean
[02:03:01] uh how about this how about we make um make a directory called learn let's see internal
[02:03:11] uh oh wait where am i where am i make directory interact
[02:03:17] um and move move internal to interact um
[02:03:29] no you know what we could do we could do like
[02:03:35] you know what oh i got a better one i got a better one
[02:03:40] move interact. Let's change it to
[02:03:43] say. How about that?
[02:03:46] Say move internal to say
[02:03:50] say.go
[02:03:52] and then let's actually regroup this.
[02:03:57] Let's do a little bit of thing here. Let's say
[02:03:58] say hello.
[02:04:02] How about that? Oh, I like it. I like it.
[02:04:06] i like it all right so now we got to go up here and change our code yeah i cmd the bubble
[02:04:12] greet main um uh say hello
[02:04:20] and you know i could have been a struct or something but
[02:04:25] yeah uh goi cmd greet and greet hello friend okay so that's all that's really
[02:04:36] all there is to it um uh and now you know this this this uh dependency is is is is there um
[02:04:44] and this thing can move around right it can move around now what would change if you did move it
[02:04:50] obviously the code that depends on it uh would just change but it's not the big deal it's not
[02:04:56] the big deal in fact watch watch this if i if i were to um a go is really good at finding it so
[02:05:03] So, let's try this.
[02:05:07] If I were to move it to, let's bring it all the way up.
[02:05:14] So, let's say we wanted to actually export that sub package, right?
[02:05:17] So, let's bring it up here.
[02:05:18] All right.
[02:05:19] Now, let's actually, let's go back to our Argo code.
[02:05:21] And if I save it, it should find it at the new place.
[02:05:28] Oh, wait.
[02:05:31] I might have to delete this for now.
[02:05:33] yep there he goes so see now it found it at the other place right and of course if i export it
[02:05:38] there now it's available for anybody to use uh on the internet so the point i was trying to make
[02:05:44] is that when you when you manage the code like this um it's it's much easier to manage refactoring
[02:05:50] later on so you can start out with stuff in internal and you can build your own little
[02:05:55] libraries and it's very frequent actually on our team to to pull in bits of other packages
[02:06:01] uh some people will actually do it'll make a vendor directory i think that's been deprecated
[02:06:06] as a as a practice um i can't even tell you what that's going to do um but but that's actually one
[02:06:15] of the things that that that does that so um hopefully this has been uh somewhat interesting
[02:06:20] to you i i know it's not technically it's not for beginners i keep assuming that you've done a
[02:06:25] little bit of coding i think i'm probably going to make uh the requirement that you know a little
[02:06:29] bit of shell coding um i i really think i probably i'm going to need to do that because people are
[02:06:36] going to be um left in the i mean if you if you if you don't know terminal at all
[02:06:42] um you know it's gonna it's gonna be a little hard so i put that in here have it basically
[02:06:48] way to edit code perfectly on your computer.
[02:06:49] Basic POSIX shell, bash is even better.
[02:06:52] I'm going to say
[02:06:56] have written
[02:06:58] some...
[02:06:59] I don't think it's fair to say that I have written
[02:07:02] no code. Let's see.
[02:07:04] Let's see.
[02:07:06] Have scripted
[02:07:08] basic
[02:07:10] POSIX shell
[02:07:11] bash
[02:07:14] or
[02:07:17] or something
[02:07:19] I mean you gotta know
[02:07:23] what variables are and stuff like that
[02:07:24] I mean I'll cover it again but
[02:07:26] you know
[02:07:28] sound good
[02:07:29] I don't know about GoModVendor
[02:07:32] I've never used it I probably should learn about it though
[02:07:35] yeah
[02:07:38] yeah I don't know
[02:07:43] I honestly
[02:07:45] I don't know how to do that
[02:07:46] uh one of the things i will say about vendoring code and go is that it has a long history people
[02:07:52] have been have changed how that there's a lot of conflicting information on the internet because
[02:07:56] uh the way that they did vendoring they used to have used a vendor directory and then it was
[02:08:00] official and then it got moved out and then they don't do it anymore and it's kind of hard to follow
[02:08:05] it um to the best of my knowledge the way to do vendoring is to just bring the code in
[02:08:12] and figure out a place to put it.
[02:08:14] In our case, we put it under internal someplace.
[02:08:15] And we know by commenting it,
[02:08:19] we put the comments in there
[02:08:20] that this is where it came from.
[02:08:21] And then we put, you know,
[02:08:22] the header is required by whatever the licensing is on,
[02:08:24] assuming we can do that.
[02:08:26] So when you go version pop up,
[02:08:32] right away for a new version of the vendor,
[02:08:35] maybe the general.
[02:08:35] How to upgrade your project
[02:08:37] when you have vendors or dependencies, yeah.
[02:08:39] that that the decision about whether to pull code in from another place using if you're using we
[02:08:46] didn't do any imports so let's we'll cover that next week or eventually but the question you're
[02:08:52] asking is actually better answered by go mod update or go update or whatever when you have
[02:08:58] an actual dependency that's not being vendored so we don't have any of those yet um but when we get
[02:09:05] into the bonsai thing another thing like that when we're starting to build external dependencies
[02:09:09] on go code and we're importing projects from someplace else um the way the normal way to do
[02:09:13] that it'd be go it would be go get or go update right and that what that'll do is that'll fetch
[02:09:18] the most recently versioned version of that and bring it in and it honestly it's probably bad for
[02:09:25] me to have talked about vendoring at all uh without having talked about how to properly um
[02:09:29] build an import dependency um on something else as a package and and uh but suffice it to say
[02:09:37] i'm trying to think of a way that i could do for this um so i guess we could use like a i have a
[02:09:46] terminal um you know what i'll start with one of those next week next week we'll start with a
[02:09:52] terminal dependency and i'll show you how you can start using colors right away by bringing in uh
[02:09:57] one of the modules that i've created to to help with ascii terminal colors um there's many of them
[02:10:02] actually and i'll show you how to do that um but this is what it looks like this happens to be a
[02:10:08] dependency on my own stuff but it's the same sort of thing right and when you do that if it's an
[02:10:13] external thing you'll get a go.sum here and that'll list all of your external dependencies and that's
[02:10:18] actually really nice they all get listed here and the really cool thing about that is it locks you
[02:10:24] down to that version that you included when you first built and that checksum that go.sum file
[02:10:30] does not change so if you want to update your dependency to some other package library you have
[02:10:36] to explicitly delete that line and rerun it or do go mod update or do go mod tidy or do go update
[02:10:42] dash you know any number of ways to go get a fresh copy of that dependency which includes
[02:10:48] a statically compiled version of it that it gets cached by go and when it before it does
[02:10:55] static linking to give you that one module to rule one binary to rule them all um uh there are
[02:11:03] some a few go mentors in here uh elsewhere probably could help you out um that is all i
[02:11:08] have for today so so i'm going to go ahead and leave you on that note um if you're a beginner
[02:11:12] please feel free to ask the questions out there um go has a slack channel that goes without saying
[02:11:18] i would they are very very supportive um there's actually a very supportive go mailing list if you
[02:11:23] want to read the the the the comments from people like rob pike and the other people that are on the
[02:11:29] project those are mostly going to the go mailing list um there is an extremely supportive go
[02:11:35] community um i'm going to go ahead and and talk about the i was actually asked to lead this at
[02:11:40] one point uh in the charlotte region and i chose not to you know just too much work um but if you
[02:11:47] goes to search for something called the go developers uh network um uh the new go developer
[02:11:53] network um this is relatively new uh and uh i'm going to refrain from saying anything too much
[02:12:03] here um i i do like the go developer network uh there's a number of decisions they've made that i
[02:12:08] don't necessarily agree with uh they're for example they've made the official platform for
[02:12:14] go training uh exorcism.io and uh i've actually gone through the go projects on here and i do not
[02:12:22] like them uh well-meaning people doing great things uh you can go out here and i'm telling
[02:12:29] you about this because this is what the go developer network the official developer network
[02:12:32] for the language uh i which i think is headed up by kennedy who runs money uh who makes money off
[02:12:39] of professional training on the site
[02:12:41] as a main income source.
[02:12:43] Great person, by the way.
[02:12:44] I mean, I've talked to him.
[02:12:45] He's done lots of trainings,
[02:12:47] corporate trainings and stuff.
[02:12:49] I don't always agree with the decisions
[02:12:51] they make in the corporate training,
[02:12:52] but that doesn't matter.
[02:12:54] They have a lot of experience
[02:12:56] and you need to know about it.
[02:12:57] So, but if you click on go here,
[02:12:59] there are a number of things you can read.
[02:13:04] And, you know, there's projects here.
[02:13:09] I suspect that this has gotten better in the last year or so since they just declared it officially the the place to go for development.
[02:13:18] And I imagine you can probably find a comment to that effect someplace.
[02:13:24] I can I would I would strongly dissuade you from getting any information from dev.to at all and tell you who received information from other sources.
[02:13:39] My personal experience with dev.to is it is a horrible source of information, and I won't say more than that.
[02:13:46] It's regularly completely inaccurate, even though many of the things I've read there declared themselves as authoritative.
[02:13:55] Somebody could say that about me, and they would be right, but I'm just telling you, go to the Go documentation first.
[02:14:06] go to the go source code first uh maybe go to the go developer network before you go to a dev.go
[02:14:13] dot to go um and be very very careful about the books you get uh there are some really bad books
[02:14:20] out there um uh some that have massive flaws in them including ones that are written by people
[02:14:27] you would not expect and i that's all i'm going to say about that um and just just be careful there
[02:14:33] there is the there's another like warehouse of like all the places you can go to learn about go
[02:14:39] look just i put all my recommendations about go resources and you can decide for yourself
[02:14:43] so go to rwx rob slash awesome dash go at the top of the screen and you can you can make your own
[02:14:50] decisions okay uh and i mean you know what i'm saying right so uh y'all are y'all are you know
[02:14:58] grown-ups here you can make your own decisions and tell me to jump in a lake but here are my
[02:15:04] decisions my my recommendation is to use the official resources from the go project tour go
[02:15:09] how to write go code effective go go 1.101 which has got a community behind it which is really good
[02:15:15] and you'll notice i didn't list any of the go developer network stuff here because i i i find
[02:15:22] it to be um bad at least it was the last time i evaluated it which was two years ago so
[02:15:28] anyway uh the blue book the go programming language this is that's really bad uh don't
[02:15:35] use that i hate that i had somebody throw that book at me because i hated it so bad
[02:15:39] uh i don't i i i'm not recommending that book to anybody so the go programming language book
[02:15:46] written by somebody that should not be writing books and maybe spending time writing code
[02:15:50] um people regularly look you got my opinion that's my opinion okay there you can make your
[02:15:57] decisions um entry-level information about go okay cool content you've heard my recommendation um
[02:16:05] please consider my my one last plea to you is to go to the authorities first
[02:16:14] don't go to the people who are claiming to be an authority or making a blog or doing this including
[02:16:20] me including me go to the tour go go to how to write go go go to effective go go to the source
[02:16:28] code of go go to go review comments go to the program language specification and go to go 101
[02:16:33] that the start there please please please please start there if you want to add all this other
[02:16:39] stuff in fine and i have i have i regularly read really horrible books that i overpaid for and i
[02:16:45] can't get my money back for uh so that i can give you my opinion on it and you can make it your own
[02:16:51] decision the point being that if you haven't covered if you haven't rtfmed if you haven't
[02:16:57] read the actual stuff yourself and you haven't actually looked through the standard library at
[02:17:02] good examples of go code why the hell are you spending money and doing it anywhere else
[02:17:06] and if your answer is because it's too hard then maybe you shouldn't be doing it
[02:17:12] pro go is fucking horrible and it's one of the worst books ever written uh i'm sorry i used the
[02:17:23] word there um i i can tell i have to stop streaming now um yeah no no no this is not
[02:17:34] Just a GoPro.
[02:17:34] What was that?
[02:17:36] Pro-Go-Lang.
[02:17:40] Look, I don't want to talk about it.
[02:17:45] I don't want to talk about it.
[02:17:46] Oh, no.
[02:17:49] I confused this with another one.
[02:17:51] I'm so sorry I said anything.
[02:17:52] I'm so sorry I said anything.
[02:17:54] I don't know this book.
[02:17:57] I haven't read this book yet.
[02:17:58] Maybe this is good.
[02:17:59] I take it all back.
[02:18:01] If you want to pay $3 to do something you could have done by reading the actual documentation
[02:18:05] from the language in the source code, fine.
[02:18:07] And take your chances.
[02:18:09] Guys, the reason I'm so spun up about this topic is I have bought books that I paid $50
[02:18:16] for that claim to cover GoGenerics that covered a proposal from five years ago that never
[02:18:23] made it into the generic specification.
[02:18:24] And so I learned it.
[02:18:27] I learned it.
[02:18:28] I was reading it.
[02:18:28] I was like, this doesn't seem right.
[02:18:29] And then I went and I saw the professional, the official thing.
[02:18:32] And then I saw that they weren't even giving refunds for the book or anything.
[02:18:35] So I'm just saying, I had another kid throw a book at me because it was so bad.
[02:18:47] He knew me pretty well.
[02:18:48] He's like, this is the worst book I have ever read for learning anything ever.
[02:18:51] And the person who wrote it is brilliant, but they can't write books.
[02:18:55] So what I'm trying to say is I have opinions here that are based on my experience, and that's all I'm trying to tell you.
[02:19:01] And I'm sorry, Adam, I don't know Progo.
[02:19:03] I'm kind of tired of reading yet another book about this that doesn't cover the stuff I want to cover.
[02:19:08] The last time I did that was Learning Go, and I have to admit, because it was from O'Reilly, I was like, okay, I'm going to give this a try.
[02:19:14] I read Learning Go, and I was actually really pleasantly surprised from John's book.
[02:19:19] I actually got about halfway through it.
[02:19:21] I haven't finished it.
[02:19:23] There are other books that have, they have,
[02:19:27] make sure you look at the errata
[02:19:29] because the examples in them don't compile.
[02:19:31] And these are from people that you would not expect.
[02:19:36] And that's not even the book I'm talking about.
[02:19:38] There are at least three books that I have tested
[02:19:40] where the examples don't even fucking compile.
[02:19:43] And if you're going to make a book
[02:19:45] and you haven't compiled a code in your book
[02:19:47] to see if it actually works, shame on you.
[02:19:49] Okay, I want to stay on a positive note,
[02:19:51] so I should probably shut up now.
[02:19:53] I should probably shut up now,
[02:19:55] but there's a lot of people making recommendations here.
[02:19:57] And I want you to understand that this rage
[02:19:59] is not aimed at you.
[02:20:00] It's aimed at the people that will do stuff
[02:20:03] and turn it around for a buck at your expense.
[02:20:06] And I'm telling you, read this stuff,
[02:20:09] read the source first.
[02:20:10] And if you don't do it and you get burned by it,
[02:20:13] I've done my part, okay?
[02:20:16] Read the source code, go to the official sources.
[02:20:18] Don't reach for a book.
[02:20:21] Don't reach for an easy way out.
[02:20:23] Read the language specification, you know, go to effective go, you know, do these other
[02:20:28] things that the people who created go recommend.
[02:20:30] Okay.
[02:20:31] And then you can pick sides about what ancient, another one too, is it really go head first
[02:20:36] go is fantastic.
[02:20:37] It covers go 1.12.
[02:20:38] You know how many people tell me about a really great book?
[02:20:41] And I was like, what, what, what, you got a new book about it?
[02:20:45] Like, no, it's like, what book?
[02:20:46] And I look at it up and it covers go 1.12.
[02:20:48] This is like before modules or anything.
[02:20:52] you're not going to get any coverage of go 1.21 at all because it takes forever for the book to
[02:20:56] be written so stay with the source luke stay with the source luke okay okay i'm going to calm down
[02:21:03] i'm going to calm down i'm going to calm down a book that's written about go language programming
[02:21:08] is obviously an immediately out of date and the only way for you to keep up is to join the ghost
[02:21:13] slack mailing list to to read the basics to get that and to try to keep up and and make sure you
[02:21:19] get on the publishing okay that's all i'm going to say about that i i i do not fault anybody who
[02:21:23] writes a book or the people who do except for those of you who claim to put the official generics in
[02:21:28] there made 50 bucks a book made a lot of money on it and lied to all of us god i want to i want to
[02:21:33] call out that person so bad because it just makes me rage it just makes me totally rage that some
[02:21:39] pos actually made a ton of money it's because they had the first book on generics and didn't
[02:21:47] even cover generics and confused the crap out of thousands of people probably tens of thousands
[02:21:52] of people and then had to create an errata and say it and say the version two is even better
[02:21:56] i have no tolerance in my psyche for that kind of behavior i have no tolerance i'm
[02:22:05] really sorry because i'm getting mad um uh that is just so bad um and and i you know the people
[02:22:13] ask me all the time why aren't you writing a book i was like because as soon as i write a book it's
[02:22:15] be out of date you're gonna yell because it's out of date you know why you can't get any good people
[02:22:19] to make good books because they're too busy writing go code or because there's too many
[02:22:24] great resources online and there's too many the people that are willing to write a book unfortunately
[02:22:28] i believe the balance of them most of them are out to turn to make a buck i and i'm not so um
[02:22:38] there you go he's trying he's trying to be less ranty more positive is that what this is um
[02:22:45] yeah that's me trying to be more positive i mean okay i should stop now
[02:22:52] look i is writing writing a good book is damn hard it absolutely is and writing and keeping
[02:22:59] it up to date is even harder which is why i'm going to say it again don't trust books
[02:23:06] The reason Go101 is so good is because it's sourced by an entire community and the entire
[02:23:11] book is free and it's entirely digital and they're updating it constantly with new information.
[02:23:15] Why would you pay $60 for a book that claims to cover generics that doesn't cover it right
[02:23:21] and give some person that money when you could go contribute to a community that's contributing
[02:23:27] live documentation and exercises?
[02:23:30] Why would you not do that?
[02:23:32] Why would you not do that?
[02:23:33] Why would you make a book?
[02:23:34] Why would I make a book?
[02:23:35] Why do I not make a book?
[02:23:35] Because it's stupid.
[02:23:36] it's stupid to make a book it's better to make content that lives organic particularly in this
[02:23:42] space okay and that's a rant and i'm angry and i'm spun up and it's time for me to go have a
[02:23:47] nice saturday so i'm going to say goodbye before i say anything else that i regret um having a i
[02:23:54] don't even want to talk about it um yeah it sounds like you know you know how much time i wasted
[02:24:00] correcting all the errata in that book and they weren't even there and then and then for my own
[02:24:04] curriculum. I bought books. I bought several books for my school and my people were doing it and they
[02:24:10] couldn't compile the examples in the book. So I had to go through and fix them all. And I had to
[02:24:14] produce my own errata for the book just so that I could use it in my school, having already paid
[02:24:19] them hundreds of dollars for the book. And those people are really good people, by the way. And
[02:24:26] that's why I don't want to tell you who they are, because you'll think that it's an attack on them
[02:24:30] personally and it's not it's an attack on anybody who produces a book with code that doesn't compile
[02:24:36] and presents it as a textbook for anything uh don't trust books
[02:24:42] yeah i mean there was look i learned a lot from the experience does it make me angry when i talk
[02:24:49] about it yes i lost a lot of money on that personal money that i could have spent on beer
[02:24:53] or whatever else and so when i rant about it i'm ranting about it on your behalf i
[02:25:00] honest to god i mean this i am telling you go with the resources that are crowdsourced that are
[02:25:05] online that are free and that are properly supported by the go project itself that's all
[02:25:11] i'm really saying and those people are wonderful there's a lot of people there that will help you
[02:25:14] and and they're not trying to squeeze a buck out of you uh i am not opposed to you paying for
[02:25:20] instruction for a good book i'm not i mean god my entire library is full of great books you know
[02:25:26] some of which are really out of date like eunuchs in a nutshell that's like one of my favorite out
[02:25:30] of date books i'm not saying don't do it just just know what you're getting into okay um and and and
[02:25:36] and and that's all uh maybe more of those yes but but the thing is that reading effective go is
[02:25:45] confusing and difficult uh if it's confusing and difficult then you probably shouldn't be
[02:25:50] in this industry and that's not i'm sorry to say that if you look i'm just going to put it out
[02:25:55] there if you if you are learning go you have to ask yourself why if you're learning go for a job
[02:26:02] i'm going to say something it's very controversial if you are not willing or able to read effective
[02:26:10] go or to read the go standard library or to read ebnf specification of the go language then don't
[02:26:18] proceed any further i really mean this if you think that that is hard if you think that that
[02:26:24] this work. It is time for you to get out now. Save yourself. I know this because I have dealt with
[02:26:30] individuals who have gone through giving me lots of money for like a couple of years of programming
[02:26:35] and at the middle of it came to me and said, and I quote, you know, I just really don't like to
[02:26:39] code. I just, I like technology. I said, well, you can do a sales job or something. He's like,
[02:26:43] I just don't like coding. It's just, you know, it's a little bit too hard. I don't like the
[02:26:46] reading. I don't like studying all the different things and keeping up and all that. And I'm
[02:26:50] telling you, I'm telling you from a place of, of kindness, if reading go one-on-one or effective
[02:26:56] go, or any of these things on this list, including the go specification and EBNF is problematic or
[02:27:03] confusing, or you don't want to do it. And it's too much work. I very gently and kindly, I am
[02:27:09] admonishing you to get out now, find something that is not this because you will suffer. You'll
[02:27:17] suffer. I've seen it. I've seen it over and over and over. I have seen people who think they want
[02:27:22] to be software engineer, rock stars, myself included sometimes, and they go down this path
[02:27:28] and they think they're going to make a million dollars and all this stuff. And yet they don't
[02:27:32] want to read EBNF specifications for a go co-compiler. And like, Oh really? Cause it'd be
[02:27:36] even seen the swagger API yet. Nope. I don't want to read swagger API specs and all this stuff.
[02:27:41] That's just too hard. My brain hurts. And they go down that path and it's not that they're dumb.
[02:27:46] they just don't want to do it so i'm telling you right now as on the first day of go programming
[02:27:51] if these recommendations annoy you if they annoy you if they're not fun you either you have to like
[02:27:57] do some soul searching you have to ask yourself do i really want to do this do i really want to
[02:28:02] get into this because you are about to invest a ton of time and energy and not just that you're
[02:28:07] going to have to commit to at least four hours a week to keep up on what's new to read the release
[02:28:14] notes and it's not this like you know set it and forget it kind of knowledge where you can just
[02:28:18] learn it and then move on you're going to have a job and you're going to be expected to keep up in
[02:28:22] that job whether or not they give you the time to do it so if you don't want this is a learn with
[02:28:27] leon who i absolutely love he has a saying this is a culture it's a culture of technology and
[02:28:35] software and you are joining a culture if you do not like that culture there is no shame in saying
[02:28:42] that is not for me what else is there and and sometimes if you want to be involved with tech
[02:28:47] there's this one guy uh that i used to use he's a brilliant guy and he's a beautiful specimen of a
[02:28:52] human being and and he ended up going probably i i don't know for sure but i recommended that he go
[02:28:57] into tech sales which i mean because he's a very personable person he you know he was he's really
[02:29:04] smart so he's able to articulate about the things but he doesn't like living in front of the terminal
[02:29:08] all the time some people live for that crap they want to be there all the time just look at twitch
[02:29:12] there's a whole bunch of them i love you i love you but but there are other people that don't
[02:29:18] necessarily need to do that okay and i know i've gone over and i'm and i probably need another beer
[02:29:23] um and and i'm i'm getting kind of ranty here but but i i i just i just want you to understand
[02:29:29] these things if you think that somebody's going to spoon feed you how to code and go when go is a
[02:29:35] quote simplified C and you have no intention of learning C's or syscalls or or HTTP protocols or
[02:29:41] any of these things or context then it's really it's really good for you to just uh to just you
[02:29:45] know to just know that now okay that's all I'm saying uh after ebnf learn antler no don't learn
[02:29:51] antler learn pegging antler's crap in java learn abnf which is what all the rfcs for the internet
[02:29:58] are written in and then learn pegging which is what i wrote pegging pegging uh the extreme of
[02:30:05] the ebnf and stuff uh i don't think so i don't think so um yes hello there uh open running from
[02:30:14] web books intended ease learning not looking at screen after work also breeding it wake up in the
[02:30:18] puddle me too what if you have no purpose in life and you want to pick something like reading to go
[02:30:23] spec behave books um and you need to understand that simple doesn't necessarily mean easy ronnie
[02:30:32] that perfectly put uh go development is not easy no it is not it is not ronnie thank you that we
[02:30:38] agree on that i like it when we agree on something so i can say so because i disagree sometimes
[02:30:44] by the way i'm sorry the other day for losing myself my crap on you i don't know what happened
[02:30:49] there that was stupid uh i guess my language cares enough about compatible yeah okay
[02:30:53] uh time for me to wrap this thing up um and i mean really i'm on your side honestly i am i might
[02:31:02] get frustrated i might even get angry at you specifically um anybody that's been in my school
[02:31:06] knows this about me um mostly it's because i have high expectations and and i have low tolerance for
[02:31:12] frankly greed and stupidity
[02:31:17] not in the sense of learning
[02:31:19] but in the sense of laziness
[02:31:21] people that are trying to
[02:31:23] so when I see it I call it out
[02:31:25] and other people would find some way
[02:31:27] to put a positive spin on it
[02:31:28] and I don't
[02:31:29] so there
[02:31:31] I'm going to shut up now
[02:31:33] we'll see you next week
[02:31:35] if you still want to put up with this
[02:31:36] which I hope you do
[02:31:38] I hope you do
[02:31:38] I hope it'll be fun
[02:31:39] we're going to be
[02:31:40] next week we're going to be doing
[02:31:42] some of the more traditional things
[02:31:44] with coding that people know about,
[02:31:45] flow control, variables,
[02:31:47] and we'll write a couple simple programs,
[02:31:50] including one for accounting and binary.
[02:31:53] So if that's the kind of thing
[02:31:56] that interests you,
[02:31:56] we'll do that next week.
[02:31:57] Bye.
[02:31:58] We're going to go raid somebody now.
[02:32:00] So those of you that are watching,
[02:32:05] you're going to have to stick around
[02:32:06] for the raid.
[02:32:06] So who are we going to go raid?
[02:32:09] Should we go raid somebody fun?
[02:32:12] uh thank you for that um let's go peace uh uh picked up effective rust returns to library
[02:32:20] links time good for you that's another way go to the go to the library and read the books or
[02:32:26] borrow a book why should you pay for it right i'm not saying don't pay people who spend time
[02:32:30] writing books i'm talking i'm saying uh who else is fun out there uh thank you for the stream you're
[02:32:37] welcome am i gonna be streaming yes so so i'm gonna be what time is it uh uh i'm gonna go do
[02:32:46] my bike ride at 3 30 or so i am i'm gonna go do my bike ride again and hopefully i will be able
[02:32:53] to calm down instead of get more spun up like i tend to do i know some people would not stream if
[02:33:00] they were me because they're too imperfect um and i'm i'm one of them sometimes i wonder if i'm doing
[02:33:06] the right thing but let's go ahead and find somebody better than me to rate there's nobody
[02:33:12] coding and go because they don't do that on twitch i don't know why today's saturday i think
[02:33:19] is algobro here i like algobro i'm not an algorithms person but uh
[02:33:26] yeah that is too real don't say that oh my god there are other people um
[02:33:34] yeah i i'm i'm happy my my preference would be to raid somebody who's doing some sort of education
[02:33:41] thing um uh but you know i i have i have no preference oh old four's on oh he's getting
[02:33:50] raided all four is awesome i don't know if all four likes me but but i like them i mean i always
[02:33:58] i never know there's there's people on twitch who don't like me and then there's other people who
[02:34:01] hate me, whatever.
[02:34:02] I'm going to raid him. If he's doing Go, we're going to raid him.
[02:34:05] Stretching his steps.
[02:34:08] Now, we're going to raid AltF4. AltF4,
[02:34:11] just so everybody knows, is doing
[02:34:13] a lot of stuff in Go, but they have a lot of experience
[02:34:15] in the DevOps and
[02:34:16] sort of cloud native area,
[02:34:18] which is great. HeadTanis is another big one.
[02:34:21] If that's the kind of thing, if you're looking
[02:34:23] for tech work in this area,
[02:34:24] we're going to go ahead and raid him.
[02:34:26] Hopefully, he will approve of the raid.
[02:34:28] I just never know.
[02:34:31] educational stuff as well
[02:34:33] alright thank you and by the way they don't have to be speaking
[02:34:35] English I'm perfectly happy
[02:34:37] rating in international as well
[02:34:39] alright
[02:34:41] everybody thank you and
[02:34:43] we'll see you outside next time I rate
[02:34:45] next time I stream tomorrow
[02:34:46] I will be accepting code
[02:34:49] reviews as a thing called code comments at 1 o'clock
[02:34:51] tomorrow if you want me to do that's the other tech thing
[02:34:53] we're going to be doing the outlive book
[02:34:55] reading tomorrow
[02:34:57] at 11 and tonight and
[02:34:59] tomorrow we're going to be out biking and stuff
[02:35:00] uh we were in a russian school were you there for that damn bye everybody
[02:35:06] that was really funny actually i remember that we raided that kindergartner
[02:35:18] they must have been in sixth grade they should not been streaming on twitch though
[02:35:24] no i wish i had that video of that that was so interesting bye
