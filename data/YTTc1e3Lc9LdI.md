# Nark, An Open-Source "Tripwire" Replacement Idea

Explores the idea of NARC, an open-source replacement for the old Tripwire tool that reports which files have changed on a system so intrusions can be spotted, prompted by a hacking scare. Considers how find, exception lists, Go and SQLite could be used to build it, with side discussions on resources for learning Go and on licensing.

Powered by Restream https://restream.io/

I've been really missing the old tripwire from the 90s that would let me create regular reports of everything that changed on my system since the last run. I honestly don't know what happened to it. Best I can tell it grew up into the corporate (proprietary) Tripwire that exists today. The world definitely needs a *solid* way to do just one thing: report what files have changed on your system. That's it. Knowing what ports have been used would be nice as well.

Chapters:
0:00 The original Tripwire
1:28 A hacking scare and the search for Tripwire
6:04 Getting hacked, blue team detection and rootkits
15:00 Using file change reports to catch intruders
19:38 Finding changed files with find and porting to Go
26:54 Handling exception lists with find
35:32 Resources and books for learning Go
47:57 Storing file system snapshots in SQLite
51:43 Why GPL3 is controversial
52:44 A SQLite-based Tripwire replacement
53:55 NARC as a learning project
57:03 Git tool idea and stream break
1:02:21 NARC recap for new viewers

`#cybersecurity #linux #tripwire #blueteam #secops #golang #opensource #sqlite`

## Category

Science & Technology

## Transcription

[00:00:00] time ago, let me tell a story. A long time ago, there was this really awesome tool. I'm going to
[00:00:06] say like 1997, maybe, called Tripwire. And if you search for Tripwire today, security tool,
[00:00:20] you find a bunch of stuff. And before I tell the rest of my story, I want to make sure I'm
[00:00:27] actually streaming am i streaming yes i'm streaming okay well so here's the here's how it
[00:00:34] goes uh so this this tool called tripwire was one of many security tools back in the day when
[00:00:39] a thing called bestie used to be good bestie lbs it's like like a uh word for french word for castle
[00:00:47] or fort and used to use that to like harden your systems and stuff like that and make it you make
[00:00:53] yourself all safe. We're talking, was it probably 98, 99? And these great, there was these great
[00:01:00] security tools. And that was back when I was really into security and doing performance
[00:01:04] assessments on Nike.com and blah, blah, blah. Anyway, yeah. And one of the great tools of the
[00:01:11] day was Tripwire. And someday I'll tell the story again of how I caught a hacker by using Tripwire
[00:01:16] who invaded my system, twice actually, a different hacker. There was another hacker, never actually
[00:01:22] found him. I just re-imaged my system because I hadn't run Bastille on the system. And the other
[00:01:28] one was Tripwire. Now this, I'll maybe back up a little bit and tell you why we're having this
[00:01:31] conversation. So this morning, I had rebooted my machine yesterday because somehow after putting
[00:01:36] Library on, Library, you guys know what Library is? So Library is a streaming service. Not a
[00:01:43] streaming service. Library is a, God, I get roasted for saying that. Library.tv is a platform for
[00:01:48] exchange that uses blockchain and you know i you guys know i don't like blockchain that much but
[00:01:53] it's still um i mean i think i just think it's a flawed technology it's it's got a maximum lifetime
[00:02:00] and blah blah blah but still this is a service for sharing that lets people like organize their
[00:02:04] their video and everything anyway so i come in today and i found out there was a somehow i turned
[00:02:09] on uh some recording somehow and i thought maybe i've been hacked and so then i went and i rebooted
[00:02:15] my machine and stuff and i found um that my yubi key for my password wasn't working and i was like
[00:02:22] oh shit my one swerver for this stream and and i was like this is scaring me and it turns out to
[00:02:29] be nothing i had just it just i just moved stuff around because of my because of my git lab
[00:02:33] identifiers and stuff and so it was it was not a big deal at all um and so yeah i went ahead and
[00:02:42] you know stop freaking out and and calm down and thought you know what I really need I need
[00:02:51] I need tripwire and the reason I need tripwire is because tripwire will tell you whenever anything
[00:02:56] changes on your machine and so then I started looking for it again and I've looked for it
[00:03:00] before and not been able to find it there's a thing called tripwire that you can download
[00:03:05] from apt or arch or however you want to get it but it's not the same thing it's related to post
[00:03:11] fix it's a mail related thing and could be i'm not remember the name right i don't know but i
[00:03:17] remember it as being tripart anyway uh cyber security solutions for the enterprise i think
[00:03:22] what happened is that this tiny little tool grew up into this big old company which happens a lot
[00:03:26] right i mean qt comes to mind right because you know that was this tiny little thing and now it's
[00:03:31] this big monstrous thing that's on every computer you know dashboard and every car everywhere and
[00:03:37] it's like you know just throwing out its open source license now and blah blah blah you know
[00:03:42] it's funny how many open source projects grow up and become greedy kind of like boomers
[00:03:47] so so so when you look at um
[00:03:54] what's going on here uh the bottom line is that there is no tripwire uh oh wow wow wow maybe it's
[00:04:04] good karma i just found something here look at this uh originally by tripwire inc yeah okay so
[00:04:12] there's the answer to this problem this is this is actually what's happening here i really want
[00:04:16] to make sure this is streaming i'm a little bit paranoid that it's not uh because i don't want to
[00:04:21] do it again so i don't want to waste my time so i'm gonna go check bear with me um so yeah there
[00:04:30] I'm actually streaming good everybody's just asleep anyway so so yeah it looks
[00:04:38] like it looks like it is true the the all-powerful Wikipedia has answered our
[00:04:41] question for us I didn't realize there was an open source for fire I hadn't
[00:04:45] searched for that before so this is this is the tool that I used to use once upon
[00:04:49] a time let's see if we can find some more information about it this article
[00:04:58] needs citations for verification okay blah blah blah uh wow when was this posted two years ago wow
[00:05:04] okay um that's it yeah there's nothing here nothing here people oh wait there it is
[00:05:13] the open source tripwire is a free software security and data integrity
[00:05:17] oh wait wait there's a link hey barnzy uh integrity tool for monitoring and learning
[00:05:22] specific the project is based on code originally written by tripwire we actually found one maybe i
[00:05:27] don't need to make one maybe I can just fork this project because I actually want to add some stuff
[00:05:31] to it uh let's do that let's just look at this really quick oh my gosh oh my gosh we're definitely
[00:05:39] gonna save you I'm gonna save you for reading am I already monitoring this I've unread notifications
[00:05:45] okay fine don't want that I don't use this very much I'm gonna star this repo hey look at how few
[00:05:50] stars this is such a great tool man uh s shot one do you feel too good good good good good
[00:05:57] uh clang are you kidding me um you know what i want to rewrite one of these tools in either go
[00:06:04] or rust how's it going barzy i am good i just had a i if you backtrack a little bit in the video i
[00:06:11] talk about why i panicked a little bit this morning because i thought i'd been hacked it's
[00:06:16] inevitable i think it's the universe reminding me that i need to lock myself down if i'm going to
[00:06:20] be doing this much streaming and stuff uh you know so that i'm not you know the number one way
[00:06:26] to get hacked by the way is to download software that's shitty or have somebody in your house
[00:06:30] download bad software and have it infect your whole network you know i have hard lines and
[00:06:35] stuff to protect against wi-fi hacking but that that that's the main reason you're going to get
[00:06:40] compromised anyway i thought i was compromised i thought man i can't even tell if my system's
[00:06:43] been compromised and i was like what have i done how have i allowed myself to become so lax
[00:06:49] uh now that i'm streaming so um it put the fear of god in me and so i'm actually thinking about
[00:06:54] implementing uh some kind of blue team detection methods uh on my systems uh people should probably
[00:07:01] were probably saying well you should have done that in the first place and yeah you're right
[00:07:04] so um so yeah hey paint artist um so here we go generating keys the first step is to generate
[00:07:16] site and local key files uh and this so it looks like the old original uh tripwire is still alive
[00:07:24] and well and then i may not actually need to create my own uh i'm going anyway because i want
[00:07:30] to make it and go uh again i'm not gonna hey yeah it's been a while well stuff's coming around pain
[00:07:35] don't worry quint uh you know lots of lots of social networks yeah and it's actually it's a good
[00:07:42] idea for everybody to do this it's really really fun actually there's really only two things you
[00:07:47] need to protect yourself besides a good password manager of course um you need to be able to tell
[00:07:53] what's changed on your computer and you need to be able to tell in terms of files on the file
[00:07:58] system and you need to be able to tell what's talking i'm not talking about what's open what's
[00:08:04] you know what what what can be scanned and stuff that's a good thing too that's like you know run
[00:08:08] discovery on yourself. But more importantly, what is communicating outward? And if you really want
[00:08:14] to get crazy, you can actually put an outbound firewall and prevent anything from talking to
[00:08:19] the outside world from your computer. And that's the super way to protect you because then you
[00:08:22] can't, nothing can open up a reverse server to you. Have you done any hack the box? I did a
[00:08:28] couple of those where you have to set up a server and then, you know, because you can't directly
[00:08:33] connect to it. So you open up a back door and then you connect to the back door. The back door
[00:08:36] connects to you actually and then you tunnel through that and it's really common way to get
[00:08:41] into a system but you can shut all of that down by having a firewall but more importantly just
[00:08:46] just knowing what's on your system you don't have to really freak out with your firewalls and stuff
[00:08:49] as long as you every day you can or every day or two you can like get a report in your mail or
[00:08:54] something and go say hey what what's changed here has there any new files and this is how i caught
[00:08:58] the hacker who set tried to set himself up in in my uh slash dev and i caught him before he set
[00:09:04] everything up and trojans everything and you know when they trojan you then you can't see anything
[00:09:08] because ls and everything doesn't show up so you want a solution that doesn't depend on any common
[00:09:13] commands because those things are the first things to get trojan when somebody's got a root
[00:09:17] kid on your system so this uh this little you know accidental scare this morning that i had
[00:09:26] by thinking somebody might have invaded my system made me think oh i gotta put this on here
[00:09:31] and frankly i think other people probably should as well um this looks to me like uh
[00:09:38] like tripwire is the same in fact oh tw admin there you go it's it's this is interesting it's
[00:09:44] like flashback in fact when i started this video today i did not uh anticipate finding this this
[00:09:49] was a real lucky find uh on the video i thought it had been gone i thought it had been consumed
[00:09:53] by tripwire inc and this was forever going to not be allowed to be used uh you know because
[00:09:59] had been made into something else. Man, it's got really great reporting. It looks like it's got a
[00:10:07] binary report file. Once again, another reason to make Pagan so that I can write a query language
[00:10:14] for my tripwire results. Yeah. And this is the kind of thing that TJ would probably be interested
[00:10:22] it into with his apex stuff i'd love to probably talk to him about that um testing email configures
[00:10:29] i don't need to do any of this stuff so this has got a lot of extra stuff oh shit it's c++ of
[00:10:33] course and this need this dude okay somebody wants uh you know i'm gonna put it on the wishlist right
[00:10:40] now i'm gonna put on the wishlist right now and i'm gonna make it when i get time and i'm gonna
[00:10:45] start I'm gonna scope it out right now I'm gonna like carve out some space for
[00:10:51] it I bet I doubt very seriously that narc is available on github I doubt it I
[00:10:57] doubts it / narc yeah there's an arc already wired long time cocoa and rails
[00:11:08] coder okay well i mean i'm not gonna judge um you can never judge anybody by their repo anyway a lot
[00:11:19] of times it's so out of date i bet you there's a narc on gitlab though nope there already is
[00:11:26] there's a narc well that's fine um since december 13 2018 relatively new user um anyway so we can
[00:11:36] still make it, right? And I'm going to make it actually, just not right now. But I am going to
[00:11:44] carve out space for it, which I tend to do. Maybe rather than doing that, I'm going to go ahead and
[00:11:48] just make a wish list thing really quick. So bear with me, particularly because I want people to
[00:11:58] See what's out there.
[00:12:00] And maybe start it without me.
[00:12:04] I'm going to mention again, I'm on library now, lbry.tv.
[00:12:13] If you want to go there instead of YouTube or wherever.
[00:12:15] That's kind of a nice backup because, you know, reasons.
[00:12:21] What am I doing?
[00:12:22] I haven't woken up fully yet, even though I've been up for a long time.
[00:12:28] All right, so I'm still making a blog entry.
[00:12:31] What the, Rob, pay attention to what you're doing.
[00:12:34] Okay, here we go.
[00:12:34] So, NARC, an open source tripwire replacement,
[00:12:40] as if I couldn't type that, but all right.
[00:12:43] The original tripwire, oopsie.
[00:12:56] I wonder if I have it in the other buffer. Let me see. Yep.
[00:13:00] The original tripwire seems to be alive and well.
[00:13:05] However, it looks like it could use an update.
[00:13:13] And perhaps a rewrite in a modern language.
[00:13:25] I'd also like to focus on the reporting aspect above all others, above all, and add both inbound
[00:13:50] and outbound ports
[00:13:54] to the monitor
[00:13:58] to
[00:14:03] narc on
[00:14:05] to narc on stuff
[00:14:16] that is not
[00:14:20] supposed to be on my system. How's it going? How's it going, Peter? So there we go. That's
[00:14:36] what I want. Let me build that real quick. Save added NARC to the wish list. And that's really it.
[00:14:52] I'm probably going to drop the stream and come back so I have a new title. I'm going to get back
[00:15:00] to the pagan development a little bit here, but let me just wrap up. So for those who are just
[00:15:05] joining me um once upon a time there was a tool called tripwire that would tell you you could set
[00:15:12] it up to run reports on your system and it would send you an email or whatever uh notifying you of
[00:15:19] any changes to your system and by using this you could detect hackers almost immediately
[00:15:24] um there's nothing you can do you you cannot hack a computer without creating files on the computer
[00:15:31] it's almost impossible unless you'd have to take over an application but those applications would
[00:15:35] have to change unless there's like a running daemon process that that would go away as soon
[00:15:39] as that daemon process is restarted in other words detecting change files no matter where they are
[00:15:44] uh is one of the best ways to detect whether you've been hacked and you don't have to do any
[00:15:49] crazy signatures and all that shit that mcafee does mcafee's a shit by the way go read up on
[00:15:55] what's happening with that whole fiasco uh i'm not talking about the company i'm talking about
[00:16:00] the person um and you know so just being able to detect what has happened on the system is a big
[00:16:09] deal and that's what tripwire used to do and then it became tripwire inc and it kind of faded into
[00:16:14] obscurity and i didn't know it even existed and i just found it on github just now uh but when i
[00:16:19] started the video i was like man we need to make one of these so that's the that's the the rerun
[00:16:24] on all that. I also don't want it to be GPL2. So that's another reason to do it. I'm going to put
[00:16:30] that in my notes here. This is the kind of thing that I think, I mean, I appreciate that it could
[00:16:37] be GPL2, but I want more wider adoption, including by people in the enterprise who can't use GPL2
[00:16:42] through no fault of their own. They're not allowed. Their companies don't allow them to use it. So if
[00:16:47] you were to run GPL2 software as a part of, you know, like global services at IBM for something
[00:16:52] like that you could get in trouble because you know you're well you're getting less trouble at
[00:16:57] ibmg and global services because they they use open source all the time because they're a service
[00:17:01] they're not a product but if you know it's still it's always one of those gray areas to use gpl
[00:17:05] software at all in the enterprise which sucks because it allows apple to rape bsd and not
[00:17:10] tell anybody that they are using them at all um but you know it is a little bit more permissive
[00:17:15] get more adopted. So, uh, another consideration, uh, would be the license. So change from GPL
[00:17:27] V2 to Apache. Uh, that's all. Oops. That's all. And, uh, so yeah, that's all I was doing. I just
[00:17:41] want to talk about it i do want to make it i'm not quite to the position where i'm going to go
[00:17:46] ahead and carve out uh get lab space for it everything like that because we already have
[00:17:51] um we've already we've already proven that there's there's not enough domain space out there to take
[00:17:56] it over it'll have to be a subproject or some other project so i'm not gonna not gonna mess
[00:18:00] with that but uh in short we need a tool that tells everybody what's changed on the system in
[00:18:07] order to catch potential hackers who've gotten on your system such as the one who set up shop in
[00:18:12] my slash dev uh some time ago back when i was a kid a kid a youngun caught him though definitely
[00:18:21] caught him reported him everything so what an ibm de speaking of ibm for ibm cloud and the author
[00:18:32] from the right of the book, practical cloud security.
[00:18:35] Interesting, so at least he's used to using Tripwire.
[00:18:38] It looks like he's probably my age.
[00:18:40] Key Weston, committed to the repository.
[00:18:44] Portland, good old Portland.
[00:18:46] This is where it came from, by the way.
[00:18:49] So the whole tool came from Portland.
[00:18:51] That's where Tripwire is, that Tripwire Inc is.
[00:18:54] There's a lot of good, yeah, there, see there,
[00:18:56] that person's from Tripwire Inc.
[00:18:58] Tripwire Inc's a, it looks like a pretty good company.
[00:19:02] I just wish that everything didn't grow up and become annoyingly proprietary.
[00:19:09] I'm not against proprietary software.
[00:19:12] I just sometimes wish that there were better things out there that weren't proprietary.
[00:19:16] So we can rewrite this.
[00:19:19] We can actually, because this is GPL2, we can completely rip the whole thing and copy its architecture and design.
[00:19:25] Let's save ourselves a lot of time.
[00:19:26] They even wrote man pages.
[00:19:27] We can look at all those kind of things.
[00:19:30] So that's an effort that I definitely want to do.
[00:19:32] I put that in my wishlist.
[00:19:33] If anybody else wants to do this, I don't care.
[00:19:36] I just want it done.
[00:19:37] I just want to be able to run it.
[00:19:38] And you can actually do this very thing with a find command and a shell script, right?
[00:19:43] I mean, you can simulate the entire thing with one find command.
[00:19:46] I wonder how hard that would be.
[00:19:47] So let's do that.
[00:19:52] Let's do it with a single find command.
[00:19:53] Actually, no, because I don't want to have you seal my system.
[00:19:56] But all it would really need to be is it's the same one I did like has changed, right?
[00:20:02] um in fact i already have you know what i already have i already have one
[00:20:07] well it would give me all the file names and then what you have to do is you have to do the
[00:20:11] diff against the file this is a pretty easy shell script to write let me challenge you to write that
[00:20:16] shell script uh so i have um has changed uh i think i do no what is it it's this is the way i
[00:20:28] do my my automatic uh testing stuff on change got vic on change there's on change and then has changed
[00:20:38] has changed is a list of all the files that have changed within a certain directory
[00:20:43] um yep and then changed yeah there it is there's the find so i need all you need to do is make a
[00:20:56] make a file and say okay show me every single file that has changed since this last file changed
[00:21:02] and you just take those two things and dip them and the ones that the ones that uh you just have
[00:21:09] to you have to dip it against an exceptions list so the way tripwire works is uh you run
[00:21:15] you know i can run this right now actually and just run it on my my root directory
[00:21:21] you know let's do that changed and it'll give me all the files that have changed within my directory
[00:21:28] right a lot of them obviously and those have all changed this last time i ran it now watch when i
[00:21:33] run it there's not gonna be anything there why did you see what just happened there here you can
[00:21:40] have this program i'll give it to you free of charge you can have the change program okay all
[00:21:48] it does is it makes a temp file that sees what's changed let's see what's changed and since then
[00:21:55] there you go well man look at all that firefox stuff like updating its cache like crazy right
[00:22:01] so the only other thing you need to add to this script and to have effectively a simple tripwire
[00:22:08] is is an exceptions list and so then you create like a glob star and you pass it into find right
[00:22:16] you say hey okay anything that's in here don't don't include it and and then you can like out
[00:22:22] out log because when you do this on your whole system of course you're going to have syslogs
[00:22:25] and everything i could be firing all the time and so what you say is you just say okay i don't care
[00:22:29] about anything that matches here and here and here but other than anything else i want to see it
[00:22:33] and then you have uh you just turn it on in fact you know you could even put it in a file that just
[00:22:41] sits there you get in a daemon that just sits there and tells you and and you could you know
[00:22:46] you could have you could have that being a file you can come in every morning and see it you can
[00:22:51] have an email yourself every day that's what i used to do um i mean back when proc mail was around
[00:22:56] and stuff um and so yeah it just tells you everything that's changed uh what else do we
[00:23:03] have man look at all that stuff that changed firefox is pretty busy in the background there
[00:23:08] oh look my WeChat changed because I wrote something to it uh oh what's this Skype for
[00:23:15] Linux changed hey I already have a tripwire huzzah turns out I already had it it's just find
[00:23:25] so that is one of the better things about find but it's still worth doing I think I still think
[00:23:31] this is worth you've ever noticed this look at this Firefox all the Firefox and Chrome stuff is
[00:23:36] all using sqlite table i was talking about sqlite the other day yeah this is all using like flat
[00:23:41] file sqlite these are all sql databases i just think that's really cool cool um even your cookies
[00:23:48] are sqlite files now they're all data which means you can access them all using sqlite from the
[00:23:53] command line if you want to go like do searches against your cookies and stuff yeah pretty cool
[00:23:57] Anyway, so I'm running changed, and you can go get a copy of it there.
[00:24:03] What is this?
[00:24:06] Skylib?
[00:24:07] Who's Skylib?
[00:24:08] Skype for Linux.
[00:24:09] Skype for Linux, cache, transfer security.
[00:24:12] So if you want to look at what people are changing and stuff, this is the way to do it.
[00:24:17] So actually, porting that into Go is not going to be very hard.
[00:24:25] that might be like a weekend hackathon project.
[00:24:29] What hackathons do we have that are coming up, guys?
[00:24:32] Do we have any hackathons coming up?
[00:24:34] I don't do hackathons very much.
[00:24:37] I think there's a GitLab hackathon coming up, right?
[00:24:41] No, is there?
[00:24:44] But that means you want to hack on hackathon.
[00:24:47] I want to find like a generic cybersecurity hackathon.
[00:24:50] GitLab hackathon is a virtual event.
[00:24:54] Contributing code documentation, translation, UX, or two more to the GitLab.
[00:24:57] To the GitLab.
[00:24:58] I love using unnecessary articles, definite articles.
[00:25:01] That's why I put the thought in front of everything, in case you're wondering.
[00:25:03] So, yeah, I'm pretty sure Netlify had one, and I know that DigitalOcean is having one.
[00:25:13] Hacktoberfest, right?
[00:25:14] DigitalOcean Hacktoberfest.
[00:25:19] But I don't know what that means, actually.
[00:25:22] I haven't ever really read about it.
[00:25:23] Let's go read about it really quick.
[00:25:24] what i'm looking for right now is is an opportunity to do narc we could start narc as a as a hacked as
[00:25:30] a as a hacktober ish hackathon sort of thing is it hacktoberfest this is the kind of project that
[00:25:36] we could like carve out a day or two and just knock it out you know what i mean you just like
[00:25:42] knock it out and then collaborate on it you know is it is it so they do four pull requests to get
[00:25:50] shirt oh my god well does it matter what open source project it is because i've been trying to
[00:25:56] get people to do that a lot so they think that there are a lot of spam yeah a lot of spam
[00:26:02] interesting uh like painter said a lot of spam well you know i i mean that's actually interesting
[00:26:08] because that's one of the ways that i try to help people when i mentor them is i i try to keep a lot
[00:26:13] of open source projects running so people can contribute to those projects on a smaller scale
[00:26:17] until they can ramp up to some of the bigger projects.
[00:26:19] And that's how Ethan's made Seaview.
[00:26:21] I mean, color pick, whatever.
[00:26:25] Seapick, color picker.
[00:26:28] It's really cool.
[00:26:29] Do I have it on here still?
[00:26:30] I wonder if I have it on here still.
[00:26:31] Seapick.
[00:26:32] Nope.
[00:26:34] See, yes.
[00:26:38] Is it color pick?
[00:26:40] I forgot it.
[00:26:41] I forgot the name of it.
[00:26:42] Anyway, how's it going, Nell?
[00:26:47] uh so yeah here let me see what's changed since now let's go look for change now oh my gosh look
[00:26:54] at that i like go to sleep now obviously i just need to make an exceptions list for my change list
[00:27:00] huh hmm what if i just changed now you now you know what i'm i i'm you guys know what ends up
[00:27:07] happening now right four hours later it's like all i need to do here is make an exception sort
[00:27:17] and i'm good to go three people needs to opt in to participate to october fest does it i see
[00:27:24] so not every repo counts these there these are changes since this year because of spam
[00:27:28] uh that makes sense it makes sense makes sense it makes a lot of sense this is really all you need
[00:27:35] So how can we do this?
[00:27:36] Let's see if we could just make a quick addition here.
[00:27:39] Look, I want everything that does not have the following prefix.
[00:27:45] So yeah, let's do that.
[00:27:50] I mean, I could just combine.
[00:27:57] I mean, it wouldn't be the fastest, most efficient way,
[00:27:59] but what I could do is I could throw that in, combine it,
[00:28:04] And then did unique on the files and then just stick with the files that are unique.
[00:28:08] If they're not unique, well, actually, no, because I'd have to do a said filter.
[00:28:15] Actually, I can think of a million ways to do this in shell right now.
[00:28:20] Then it's really, I'm really fighting back the urge to do that.
[00:28:24] All we really need to do is change these fines and then pipe them into exceptionalist effects.
[00:28:30] I think FIND already has an exceptions syntax in it.
[00:28:36] And I haven't, I mean, FIND is one of those commands that nobody ever fully understands.
[00:28:41] And the more people who understand, I have worked with professional system administrators
[00:28:46] who had no idea FIND existed.
[00:28:48] And they were in their 40s.
[00:28:51] I kid you not.
[00:28:52] And I was like, how have you been doing your job without FIND?
[00:28:58] So, any dash T, blah, blah, blah, FSType, find it.
[00:29:04] So, it's one of those commands that's like its own command unto itself, kind of like GPG.
[00:29:09] Let's see, day start, measure times, no, follow, deprecated, no.
[00:29:15] Test which appear on it, it's coming on, blah, blah, blah.
[00:29:20] Oh, I guess we could do follow and have it just keep telling us what's new.
[00:29:26] Last week with typos, because of this event, really?
[00:29:28] Maybe that's why I got so many Golang project things.
[00:29:34] I think I opened up, I just noticed I got three issues on the Go thing.
[00:29:41] Somebody was asking me if it was an open source project, and I'm like, aha.
[00:29:45] I was like, now I'm starting to put it all together.
[00:29:51] These are mine, though.
[00:29:53] These are all mine.
[00:29:54] so i didn't get a random i didn't i didn't get around it that's all these have all been closed
[00:29:58] i gotta close those not right now though procrastinate uh that's interesting pain i
[00:30:06] mean because you do you're all you're all over those open source projects um i'm wondering if
[00:30:11] we can do the exceptions list there's got to be an exceptions thing and already in find if there is
[00:30:16] we are good to go max depth no ignore re-erase no no leave no mount no don't descend into
[00:30:26] file systems because that would like slam your nfs if you're still using that back in the day
[00:30:32] min depth no before he found out about tab completion oh my god
[00:30:39] do you see why i want to make more content about this about terminal proficiency is the word we'll
[00:30:46] use because people don't know mac is like a a rock star of a c coder and he never knew about
[00:30:53] set dash ovi even though he's a big vi user you know i'm not i'm not i'm not picking on him i'm
[00:30:58] just saying yeah it's like i i had a couple people look three months three months ago i
[00:31:06] discovered cd path because i was trying to see if bash had the same thing z shell had
[00:31:11] it. Never known about it. I use it every day now. And it's not documented anywhere because it's kind
[00:31:17] of controversial, but no more controversial than a regular path as far as I'm concerned.
[00:31:22] I'm not seeing anything here in Find that would allow me to provide an exceptions list. That's
[00:31:31] what I want now. Obviously, I can just pipe it into a thing that compares my exceptions list.
[00:31:36] i can even do it just you know with unique i talked about that but i'm looking for something
[00:31:41] that is in i could do a not regex you can do not predicates with find yeah you can
[00:31:53] find is an entire language man find is you know what oh
[00:31:58] you know what
[00:32:01] oh my gosh
[00:32:02] you know
[00:32:05] what
[00:32:06] I just got another idea
[00:32:13] I have to write this down
[00:32:14] why does this
[00:32:17] not exist
[00:32:18] we need a find
[00:32:25] replacement
[00:32:25] I want to find that with a good query language, the find command, whoopsie, I am not typing
[00:32:48] very well. Defined command is a... Oh, you found it? -iname -finame -txt not iname dot...
[00:33:03] Findtxt but ignores all dot files. Yes. The problem is that we need to derive that
[00:33:12] from... We need to derive the list of files from a file.
[00:33:18] and i'm almost positive it exists uh essential tool for system administration um particularly um
[00:33:36] uh uh disk usage and uh security audits
[00:33:48] But the syntax of the arguments has always been ridiculously difficult to remember, requiring multiple references.
[00:34:18] to the man page wouldn't it be cool that be cool if we came up with a find
[00:34:32] replacement that had a drop dead simple query language that it read either as a
[00:34:49] single string or or passed into standard output or just placed in a file with a
[00:35:09] shebang line pointing to it it would essentially be a link it would be let's
[00:35:22] see it's not essentially it would be an actual language for finding things on
[00:35:32] your system. No, not, like, awk, or said. Alright, so, okay, good resources for Golang.
[00:35:49] No, actually, the answer is no. Not for a beginner. I'm sorry. I hate saying that. I
[00:35:57] I want to make one.
[00:35:58] I've actually talked about it in the books I want to author.
[00:36:01] Here is my list of all the resources I've gathered.
[00:36:06] I'm not saying any of them are particularly good.
[00:36:08] A lot of them are really out of date.
[00:36:10] I started to review them all.
[00:36:11] It just really depends on what you're trying to get out of the language.
[00:36:16] If you already have coding experience, let's see, for what do you want to use Go?
[00:36:24] There you go.
[00:36:26] That's a good question.
[00:36:27] So my standard suggestion is quite simply, go read the spec.
[00:36:34] If you have any coding experience at all, so the answer to the question, is there any
[00:36:38] good resources for a beginner to learn programming for the first time and go as their first language,
[00:36:44] the answer is absolutely not.
[00:36:45] There are none.
[00:36:46] But if the answer, if your question is, I already know how to code and I want to learn
[00:36:51] how to do go a lot um then then writing examples for my juniors that need to use go get uh extensively
[00:37:00] interesting um go get hmm uh well i tell you what this is my standard recommendation
[00:37:09] and uh i i really believe reading the spec the spec is not that hard or grok if you know ebnf
[00:37:18] which you should you can read it and it has the entire spec of the language here it's not by
[00:37:23] example it's like the actual spec it's like telling somebody to read the man page for bash right
[00:37:28] but i still believe in that i believe the best place to get there's things in the man page such
[00:37:33] as cd path that i have never read about anywhere else not on any website not in there's like you
[00:37:39] know parameter expansion not covered anywhere in bash and the same goes for go the go specification
[00:37:44] has things that you might not know uh it has things about profiling that i did not know about
[00:37:49] uh juniors are lazy and i get i get you know yeah your users juniors are lazy i think the best thing
[00:37:55] to do is to is to send them to tour go which obviously i hate because this is it it needs
[00:38:03] javascript to run it and it's also really annoying beginners hate it um because you know
[00:38:09] And then there's how to write Go and effective Go.
[00:38:11] Effective Go is really important.
[00:38:13] This is really good at giving you a sense of, like, the styles and the idioms from Go.
[00:38:20] Not repeat yourself and blah, blah, blah.
[00:38:23] But all this stuff in the Go world is basically like it's been written by C coders.
[00:38:28] And so they expect you to know C already, and that really annoys me.
[00:38:33] There's headfirstgo, which, headfirstgo, headfirstgo is not too bad.
[00:38:41] The problem is it's ancient.
[00:38:43] Ancient.
[00:38:44] This is like ancient.
[00:38:47] And when I was reading the specific, yeah, there's stuff in there that you'll just find.
[00:38:55] I tell the people that too, to go to the whatwg if they want to learn HTML.
[00:38:58] Go learn it from whatwg, which has examples.
[00:39:03] Yeah. Yeah. Yeah. Yeah. So, uh, the problem with all the books is they try to eliminate the stuff
[00:39:10] that they don't think is important. And almost always, that's a bad idea because that's eventually
[00:39:16] going to, you're going to need it and you don't ever, you don't ever come around to getting it.
[00:39:19] So this, this book is very, uh, approachable and fun and everything. Um, and I, I own it.
[00:39:27] It's also inverted right now because I have dark mode on.
[00:39:29] But I'm using MU PDF.
[00:39:33] And this, I mean, I like the approach of the book.
[00:39:38] This is what they're talking about right now.
[00:39:39] But you get back to the end here.
[00:39:41] And this is, you know, go syntax, go playground, do this, right?
[00:39:47] The problem is that it doesn't, it's a nice happy introduction.
[00:39:50] The problem is it doesn't talk about GoMod at all.
[00:39:52] At all.
[00:39:54] Because it's like teaching you Go 1.12, I think, 1.11.
[00:39:58] And there hasn't been a new one out, and we're up to 1.15 now,
[00:40:02] and GoMod is a massive, massive change.
[00:40:04] I did a video on it.
[00:40:06] It's still one of my biggest hits on YouTube
[00:40:08] about how to set up a Go project properly
[00:40:10] because nobody tells you how to do it.
[00:40:11] Effective Go tells you how to do it right.
[00:40:15] Effective Go updated itself.
[00:40:19] I'm going to go ahead and save this.
[00:40:22] Give me a second.
[00:40:23] My KnowledgeNet build routine, which is something I still need to build out.
[00:40:27] This is supposed to be a NARC tripwire thing.
[00:40:30] I'm actually going to go ahead and shut down this video and restart it, so stay with me.
[00:40:34] I'm not going to go anywhere.
[00:40:35] I just need to retitle the video and stuff so that we can have a good break, a nice logical break.
[00:40:40] And so I'm just going to save this here, find replacement idea.
[00:40:47] I'm just publishing my wish list changes for the other thing, and you asked about the Go sources.
[00:40:53] the first hour of doing things to go, yeah, well, and you should, right? I teach GoMod very first.
[00:41:00] It's like, well, do I need it? Yes, you do. Don't try to do anything without GoMod. I mean,
[00:41:05] it should be the first thing everybody does, even if you don't think you need it. And I refuse to
[00:41:10] teach, oh, here's the simple happy way to do it, like go run, go main, go this, because it doesn't
[00:41:16] stick with you. And then you, you know, something that works like package.json and node, well,
[00:41:21] they have that right that's that's what that is i don't like package.json at all it's actually one
[00:41:27] of brian doll's number one regrets about node um so yeah make sure you understand replace by the
[00:41:35] way that took me six hours to find and when i found it i was like rejoicing and i teach it
[00:41:39] everybody first thing because it's not covered replace is what saves you when you're working on
[00:41:43] two things at the same time or you're working on private repos you're working on git repos that
[00:41:47] aren't published and all this stuff and you don't want to use the caching server there's lots of
[00:41:51] around the caching server, but the easiest way around the caching server is to use GoModReplace.
[00:41:55] Just make sure you don't save it in your final project because it'll force everybody else to
[00:41:59] use your locations, your local locations for your additional packages that are listed in
[00:42:04] your required list for GoMod. And if you don't have that, then it will break. And it's actually
[00:42:09] an open bug in Go, which I've complained about extensively. It has no business. Replace has no
[00:42:16] business being in Go.Mod. It should have been in some other file that can be added to a gitignore.
[00:42:21] But somebody made a really dumb decision there and they kept it in.
[00:42:29] Anyway, so if you're looking for a book, this is a good one.
[00:42:33] Yes, it's very junior.
[00:42:36] It's very fun.
[00:42:37] It's very Mickey Mouse.
[00:42:38] People will feel like, oh, I refuse to, you know, I don't.
[00:42:42] Why are they teaching reflection also?
[00:42:44] I mean, I just don't get why they're teaching reflection in the first chapter.
[00:42:51] And it's like, you shouldn't be using reflection anyway.
[00:42:53] But whatever.
[00:42:57] I do like the approach of this book better than all the other books for beginners.
[00:43:02] The problem is it doesn't cover Go 1.13.
[00:43:05] That's also, you've got to pay for it, you know.
[00:43:08] So yeah, here, just running through it right now.
[00:43:15] Valid operations.
[00:43:16] Do this.
[00:43:17] Go to golang.org, which isn't even a thing anymore.
[00:43:21] Uh, no, I'm sorry. GoDoc is not a thing anymore. That's moved. There's a new site for that.
[00:43:25] Um, do, do, do, do, do. If you're going to, it's just another thing that the book doesn't
[00:43:31] encounter, doesn't, doesn't take into account. The number one first place to go, if you want
[00:43:36] to learn go is go.dev. All right. Go.dev is the major source for all things learning about go.
[00:43:45] go.dev is like the new home to take yeah yeah at least read it first yeah
[00:43:53] uh yeah i'm not touching the reflect package man and ever that's why i don't use json tags
[00:44:00] anymore instructs because i i refuse to use reflect unless i have to and it's just some
[00:44:05] quick and dirty thing i would rather it my own marshalling from now on i i just i i hate it
[00:44:11] sorry sorry if you made it irresponsible for it or you like it i apologize i am i am done with
[00:44:16] reflect anyway i can get somebody was telling me that switch uses reflect quint do you know
[00:44:21] do you know oh quint we had we had one of the go compiler team from google on the stream the other
[00:44:29] day yeah i hope he comes back he's really nice dude yeah he started streaming on twitch too like
[00:44:35] he's got like four streams up on twitch i want to i don't know but i want to i want to think that i
[00:44:40] I might have inspired him to start streaming
[00:44:44] because he's been streaming about some of his compiler stuff.
[00:44:46] He's been working on compiler issues.
[00:44:47] Yeah.
[00:44:48] Anyway, so if you want to learn Go, this is the place to go.
[00:44:51] Ha!
[00:44:52] Oh, my God.
[00:44:53] I actually said that.
[00:44:54] He said Go Coffee.
[00:45:01] I mean, this is just the community kind of portal.
[00:45:03] Guess what?
[00:45:06] Uh-oh.
[00:45:07] Are you working at Google while you're on the Go team, too?
[00:45:10] Your name is D Diego.
[00:45:14] Are you the same one Diego?
[00:45:17] I should probably know who you are,
[00:45:19] but I don't.
[00:45:20] Should I,
[00:45:23] should I know you Dan Diego?
[00:45:26] Are you the same person or just with a different account?
[00:45:31] I'm sorry.
[00:45:33] I,
[00:45:34] I don't,
[00:45:34] I don't know all the names.
[00:45:35] I know like the big names,
[00:45:36] but I'm not,
[00:45:37] I'm not that into the go community to know.
[00:45:39] I'm sorry.
[00:45:39] I apologize if I don't know you.
[00:45:42] I'll look you up.
[00:45:42] It bothers me to go.
[00:45:44] Oh, because you're DA Go?
[00:45:46] I see, I see.
[00:45:48] Okay, I gotcha, I gotcha.
[00:45:50] The Dora song?
[00:45:51] I love the Dora song.
[00:45:52] My wife has Dora on all the time.
[00:45:54] My stepson's 21 years old.
[00:45:56] She still plays Dora.
[00:46:00] Behind the map, behind the map.
[00:46:02] Every time I have to work with Go-Lang maps,
[00:46:04] I start singing the Dora song.
[00:46:05] Behind the map.
[00:46:09] I love it.
[00:46:11] I love it.
[00:46:12] That is a good thing.
[00:46:13] It's a positive thing.
[00:46:13] You know what else I put on sometimes?
[00:46:15] I might actually put it on if I wasn't going to get a copyright strike.
[00:46:17] I put, oh God, why am I spacing on the name?
[00:46:23] Teletubbies.
[00:46:24] I refuse to put Barney on, but I will put Teletubbies on.
[00:46:30] My wife will put Teletubbies on.
[00:46:32] There's like no reason at all.
[00:46:34] We're all like, I'm in my 50s.
[00:46:35] My wife's got Teletubbies on the TV.
[00:46:38] In an age of, like, massive social dystopia, what's a little Teletubbies going to hurt, right?
[00:46:48] Anyway, it's probably time.
[00:46:51] Now that I'm talking about Teletubbies, it's definitely time for me to conclude this segment of the stream.
[00:46:55] I'm going to go grab some coffee and come back and do some more pagan programming.
[00:46:59] If you want to get going and go, go.dev.
[00:47:01] Tripwire is a thing.
[00:47:03] Here it is, Tripwire on GitHub.
[00:47:06] Tripwire, apparently the open source version is still there.
[00:47:09] It's just been hiding.
[00:47:09] The Deletubbies segment, yes.
[00:47:12] Tripwire-open-source is still a thing, even though it's in C++,
[00:47:20] and it needs to be, it's got a ceiling here format.
[00:47:23] It makes me interested.
[00:47:24] So they've been playing with that.
[00:47:26] And then I do want to rewrite that as narc,
[00:47:28] and we just realized we probably want to rewrite the find command as well,
[00:47:32] And we may actually already have something to cover what I started getting into, which is, you know, how do you find out when something's changed on your system?
[00:47:42] And here I am.
[00:47:44] I'm going to do changed again.
[00:47:45] Look at all these files that have changed since the last time.
[00:47:47] So I need to add exceptions to that.
[00:47:49] I probably can add that to a shell script.
[00:47:51] Sounds like a weekend project.
[00:47:53] Find replacement wish.
[00:47:55] Just an idea that popped in my mind.
[00:47:57] Since you're working on a large data set, would SQL be a bad choice for searching a file system?
[00:48:02] Something like select file name, file, blah, blah, blah, blah, blah.
[00:48:05] No, that sounds like a great idea.
[00:48:07] In fact, Peter, you know, why make a new language, right?
[00:48:11] Peter, you might be onto something there.
[00:48:15] You might be onto something there.
[00:48:16] We need to stick together.
[00:48:17] If you can work on a weekend, we should do like a hackathon on that.
[00:48:20] What if all we did is we just made a SQLite file, right?
[00:48:27] what if we instead of doing find yeah what if we just just did a sqlite file
[00:48:33] and just you know did the same we basically leveraging this this is i mean look at all the
[00:48:38] sqlite that that mozilla uses i mean so we have these little little flat file databases and we
[00:48:44] use an existing query language and we create the domain fields for it and people already know sql
[00:48:48] they have to learn a new language you're a genius peter peter you're a genius you're a genius i
[00:48:55] would give you a genius credits if I could do that right now uh I mean the modern definition
[00:49:00] of the word genius my autistic stepson has told me that the word genius does not mean somebody
[00:49:05] who's really smart I do I like that idea a lot because why why why why invent something new when
[00:49:11] you don't have to but what we don't have is we don't have what we could do hmm you know what
[00:49:17] you're gonna make me write this down aren't you yes that's I I have to write it down I forget it
[00:49:22] Because I'm 52 and my brain doesn't work.
[00:49:24] It's like, I forget shit.
[00:49:25] Your brain is, the only thing you have to remember
[00:49:29] is how to get to the library.
[00:49:30] Albert Einstein.
[00:49:32] He was the one who told me that.
[00:49:35] Somebody on the stream told me that.
[00:49:36] So the only thing I have to remember
[00:49:41] is how to search and write stuff down.
[00:49:42] That's all I have to remember.
[00:49:44] Replacement for find with a good query language.
[00:49:50] Okay.
[00:49:51] has a drop dead simple query language, maybe even just SQL.
[00:49:57] Okay, so one approach could be simply to create SQLite Flap database files
[00:50:19] files and and and a light weight interface to them so that existing SQL tools could be used
[00:50:36] uh that's really the way to go I think imagine locate might actually do something like that
[00:50:44] already but it's old it's this pre-sqlite so i mean uh this is something that could be done
[00:50:57] rather quickly uh by having different sqlite huh by having different sqlite of files
[00:51:12] created
[00:51:14] let's see
[00:51:17] queries could be
[00:51:20] made across
[00:51:24] databases
[00:51:24] or could they
[00:51:27] across
[00:51:29] databases
[00:51:30] to determine
[00:51:33] changes
[00:51:34] in the files
[00:51:36] in the file system
[00:51:38] yep I like that idea a lot
[00:51:42] We've got to really think about that.
[00:51:43] Why is JPL3 so controversial?
[00:51:45] I spent, you have to go dig through the files.
[00:51:48] I refuse to tag my videos.
[00:51:50] They're just too fucking hard to do.
[00:51:51] But I talked about that a lot on, when was that, guys?
[00:51:58] I think that was Sunday.
[00:51:59] JPL3 is controversial because it's not a software license.
[00:52:05] In short, it's the short and long and short of it.
[00:52:08] It has nothing to do with software anymore.
[00:52:11] I mean, it's related to software, but GPL3 became a hardware license and snuck itself in as a software license.
[00:52:18] That's why.
[00:52:19] That's why Linus Torvalds hates it.
[00:52:20] That's why I hate it.
[00:52:21] And so that's all I'm going to say about that.
[00:52:26] I agree 1,000% with Linus Torvalds on that.
[00:52:30] I actually talk about that.
[00:52:32] You can go watch the whole video.
[00:52:33] One of my videos is someone that got a copyright strike.
[00:52:36] The one that's got me watching Linus Torvalds, that's the one where we talk about that all day.
[00:52:41] We get really into it.
[00:52:41] Yeah, I'm not going to repeat that error.
[00:52:44] I'm going to go ahead and log off.
[00:52:45] But I think we have an idea for our new tripwire replacement.
[00:52:48] You know why?
[00:52:50] Because think about this.
[00:52:52] Our tripwire replacement could just create a SQLite file that's got a bunch of data points in it.
[00:52:58] Peter, if you're still with me.
[00:53:00] And these two ideas could kind of be meshed together.
[00:53:04] And you could create.
[00:53:08] All we have to do is just model the domain really well, right?
[00:53:11] And because these files are being rewritten all the time that, you know, you get one file per scan, so to speak, we don't have all the, you know, the big considerations we'd have to have for maintaining a data store and all that.
[00:53:23] We can just throw it away.
[00:53:24] In other words, you know, we wouldn't have to maintain a data model between things because there's a good chance that the SQLite file is going to get discarded anyway.
[00:53:32] The point being that you could have something that assesses your system and builds a database as SQLite at regular intervals, right?
[00:53:41] And then you can just create other front ends that compare those things.
[00:53:44] And so we can actually implement our Tripwire as a SQLite database.
[00:53:49] And we can prototype the whole thing in Python or Shell.
[00:53:52] You don't even really need to do that in Go or Rust or whatever.
[00:53:55] The more I think about that project, the more I think about how fun that would be to bottle up as a walkthrough project.
[00:54:02] where you can help somebody. It's so much fun to make something significant while you're learning
[00:54:09] how to code. I mean, I don't think anybody here disagrees with that. And when it's something that
[00:54:15] actually is of that, a really great thing about a project like NARC like this is that it's small
[00:54:22] enough to be attainable for somebody who's just learning to code. And yet it's useful enough to
[00:54:30] be cool enough to motivate you to do it if you want to do this kind of stuff so you know TJ
[00:54:35] Hollowaycheck and others have suggested the best way to learn is to go rip apart an existing project
[00:54:40] that's been written by people you trust and respect and look at how they coded it that's
[00:54:44] actually you know the best way to learn uh you know sort of hands-on learning but you've got to
[00:54:49] have a comprehensive angle on it as well but but this is one of those great projects so I'm just
[00:54:55] pausing for a second to, uh, to just realize what a great project it would be. Um, uh, what a great,
[00:55:03] uh, what a great, uh, uh, project this is for learning a specific, uh, language as well.
[00:55:19] It's practical, relatively simple, it's practical, uses tech and techniques that
[00:55:38] are relevant and it's relatively simple to implement. Why are you not happy?
[00:55:48] Did I spell you wrong?
[00:55:49] Langage.
[00:55:52] There we go.
[00:55:53] And you're also not happy because you're spelled with an E.
[00:55:56] I see.
[00:55:56] Okay.
[00:55:57] I mean, I started six months ago, and the CEO of the company put me in charge of the
[00:56:06] Git integration of his application.
[00:56:07] Interesting.
[00:56:08] That's pretty nice.
[00:56:10] It's pretty cool.
[00:56:12] It's a great project.
[00:56:16] I do not, I think you should not use anything with GPL3.
[00:56:21] I strongly believe that.
[00:56:22] I believe that you will hamper your adoption, particularly in an age that is becoming more and more embedded.
[00:56:28] And you are making decisions for the hardware manufacturers that are not your business because you're creating software.
[00:56:36] That's my short answer.
[00:56:38] And that is exactly the same position as Linus Revolts.
[00:56:42] I completely, a thousand percent agree with him.
[00:56:46] uh then don't use it do not use it i'm telling you unless you are if if any of that if any of
[00:56:56] that software ever touches a piece of hardware for a vendor uh to use go get oh libget oh did
[00:57:03] it does really wow interesting yeah i didn't know that yeah it's funny i'm gonna dan stay tuned
[00:57:12] because I'm going to be back in the Git land here pretty soon
[00:57:15] because I'm going to...
[00:57:16] Another project I want to get to eventually is...
[00:57:18] If I ever get to, I've got to kill the stream
[00:57:21] so I can start back up and work on my pegging project.
[00:57:22] But I want to do the GITs.
[00:57:26] I want a tool that talks to all the Git sources.
[00:57:30] And, you know, it talks GraphQL.
[00:57:34] It has all the same stuff as Hub.
[00:57:36] Did you see that Hub, the GitHub command line tool
[00:57:40] is all GraphQL and it's written in Go.
[00:57:44] Yeah.
[00:57:47] I mean, well, I'm sure you know a lot too.
[00:57:50] But yeah, hang out with us.
[00:57:52] I'm not going to be doing anything with Git recently,
[00:57:54] but eventually I'm going to return
[00:57:56] and I'm going to start doing some stuff with the API.
[00:57:59] Eventually I need to get it doing more of the Go API stuff
[00:58:01] for GraphQL and GitLab.
[00:58:03] I wrote a simple little thing called Gits
[00:58:06] just to delete repos on GitLab for right now.
[00:58:10] And I'm not using, the thing of it is, I'm just using GraphQL directly.
[00:58:13] I'm not even using the Git interface.
[00:58:16] And so I don't know what kind of requirements you have there.
[00:58:18] But, yeah, I haven't played with GoGit at all.
[00:58:24] It might be fun to play with.
[00:58:24] Anyway, I'm going to go ahead and save this one.
[00:58:27] I need to rebuild that.
[00:58:31] Save, let's see.
[00:58:39] learning project comment my save is just a git push git whatever just short
[00:58:47] shorthand for all that a functional requirements of the git integration yes
[00:58:51] yes that would be fun yeah I mean you know you could I don't know how much
[00:58:56] proprietary information you're able to discuss but I have we have a discord
[00:59:00] that's got a lot of very experienced people in there if you there's I actually
[00:59:04] I think there's a git channel. Let me go check. Uh-oh, that's not what I wanted. I don't think
[00:59:11] my Discord is open right now. Yep, because I rebooted. Is it totally open source? Oh yeah,
[00:59:19] then hop in there and throw that out. There's got to be a git channel in here, is there not?
[00:59:24] Look, I would tell you something. I am the worst admin ever for Discord. I have no time to do
[00:59:30] anything in here. Who knows what people are saying in here. There could be massive racism,
[00:59:33] and I have no idea it's happening I just can't spend time on it I'm sorry it's just way too much
[00:59:40] stuff but um I wanted to say that I had a git channel in here I guess I don't I do yeah there
[00:59:45] it is so there's a git channel um oh hansky's in here nice hansky he's been on our in our twitch
[00:59:55] channel here talking to us um copy I'll give you guys a copy of that how about that so there's the
[01:00:03] there's the git invite if you want that. And with that, that's a good place for me to take a break.
[01:00:08] It's almost noon here. I'm going to just take about a 5-10 minute break or something. I'm going
[01:00:13] to come back and be doing more pagan coding. I'm going to try to go fast on that. I inevitably get
[01:00:19] distracted. I just accept that. But that's what I'll be doing when I come back. I'm going to be
[01:00:25] working on pagan. Before I drop, I'm going to start my new habit of checking in with YouTube,
[01:00:31] See if we got any comments over here.
[01:00:33] I know I feel sorry for the YouTubers because I don't see them.
[01:00:36] My new habit of checking in.
[01:00:38] Yeah, nobody's there.
[01:00:41] I only have one.
[01:00:42] Oh, we got eight people watching on YouTube.
[01:00:44] That's very nice.
[01:00:44] Thank you for watching, YouTube.
[01:00:46] Here, shout out to you.
[01:00:47] I'm waving to you right now.
[01:00:48] I can't see you, but.
[01:00:49] And the Periscope people, which I seriously doubt there's anybody over there.
[01:00:56] I'm surprised, though.
[01:00:57] I'm getting lots of viewers on Twitter.
[01:01:00] I was really surprised by that, and so I'm just letting everybody know.
[01:01:05] Ooh, terminal apps, stateful terminal apps.
[01:01:11] No, you should use cView for that.
[01:01:13] I don't know what that is, but anyway.
[01:01:15] Do we have Terrascope, Periscope paper?
[01:01:21] This number always goes up, so as soon as I actually publish some things, it starts to come up.
[01:01:28] And then, oh wow, I got retweeted.
[01:01:30] That's scary.
[01:01:31] Where's my Periscope link?
[01:01:34] Am I still streaming?
[01:01:35] I guess I am.
[01:01:36] There's usually a Periscope link on here.
[01:01:39] You know what I'm saying?
[01:01:39] You guys know what I'm saying?
[01:01:41] You can go ahead and do the whole Periscope thing here.
[01:01:44] Where is it?
[01:01:46] You click here and it'll take you to Periscope.
[01:01:47] 5, 4, 3, 2, 1.
[01:01:49] I promise I'm not going to do this every time.
[01:01:51] I just am trying to see if we're picking up.
[01:01:55] There's an API I need to make, an API tool that uses the WebSocket that Restream provides
[01:02:01] so I can watch all my people.
[01:02:05] Hey, Austin.
[01:02:06] Because, you know, there's nothing going on here.
[01:02:11] Apparently, though, the Restream has a lot of that.
[01:02:15] So, yeah.
[01:02:18] Let me just got here.
[01:02:21] Is that linked to NARC?
[01:02:23] Google isn't coming up with anything.
[01:02:24] Because NARC just happened.
[01:02:25] Hi, guys.
[01:02:26] NARC is a tool that we're going to make.
[01:02:28] And I just put it in the wish list.
[01:02:30] So let me just recap before I close since everybody's just showing up.
[01:02:33] It says idea here.
[01:02:36] Let me just put that there.
[01:02:37] All right.
[01:02:38] So, yeah, if you go to – I almost don't want to say this on stream.
[01:02:43] I am extremely opinionated and personal in my blog.
[01:02:46] I don't even like calling it a blog.
[01:02:47] It's more personal notes.
[01:02:48] But I will go here because I have a wishes list right here.
[01:02:53] And my wishes list is two things came up from this video.
[01:02:56] One, NARC, an open source tripwire replacement idea.
[01:02:59] The original tripwire seems to be alive and well, however, and this we found on the stream,
[01:03:03] by the way.
[01:03:03] I didn't find that before I started this video.
[01:03:05] However, it looks like it could use an update and perhaps a rewrite in a modern language
[01:03:09] like over Rust.
[01:03:09] I'd also like to focus on reporting aspect above all and add both inbound and outbound
[01:03:13] ports to the monitor to NARC on get it stuff that is not supposed to be on my system.
[01:03:18] This is how I caught the hacker from Amsterdam back in 2000.
[01:03:23] Any consideration would be the license change from GPL2 to Apache.
[01:03:26] That's another thing, too.
[01:03:28] This could be a great project for learning as well, since it's relatively simple.
[01:03:32] In fact, we almost did the entire project just using find.
[01:03:35] And I will send, I'll give everybody another copy of the change script, which is the shell
[01:03:41] script that does essentially the same thing.
[01:03:43] It just timestamps everything that's changed.
[01:03:47] Watch if I do it now.
[01:03:47] It'll only show me the files that have changed since the last run have changed.
[01:03:52] And that way you can kind of identify things.
[01:03:53] And that led to a conversation about how we could possibly create a SQLite database with all the data from Find because Find is such a pain in the butt.
[01:04:02] And that was another wish I put here as a replacement for a good query language for Find, which is always a trip to the man page to understand it.
[01:04:09] And then somebody suggested, Peter, I think, that it should be SQLite and we could go ahead and combine these two wishes and do that.
[01:04:17] So that's something I do plan to do.
[01:04:18] I did want to make a video on it because I want it done.
[01:04:22] I don't necessarily have time to do it right now.
[01:04:24] It would be a relatively fun project if somebody wants to do it and take it on.
[01:04:28] We checked out NARC is taken on GitHub and GitLab.
[01:04:34] Therefore, I did not choose to make a name for that.
[01:04:37] That was just a name that kind of fell out.
[01:04:39] I was really surprised there wasn't already a NARC tool out there.
[01:04:42] But I like the name NARC.
[01:04:44] I would rather just type NARC, whatever.
[01:04:45] Again, NARC is just a blue team.
[01:04:47] And I like it, too, because it's kind of like, you know, you're a hacker and you have an arc that's tattling on the other hackers who have hacked you.
[01:04:56] So, you know what I mean?
[01:04:59] It's like, I'm going to tell you've been hacked.
[01:05:01] I'm going to tell on them, you know.
[01:05:03] So I kind of like it.
[01:05:04] It's easy to type.
[01:05:04] So somebody make it, please.
[01:05:06] Somebody beat me to it.
[01:05:10] It would not be that hard.
[01:05:11] All right.
[01:05:13] I'm going to put the fishing on and go take a break.
[01:05:16] I will be back again when I come back I'm gonna be working more on the parsing expression grammar
[01:05:20] notation pegan it's a language meta language go to pegan.dev if you want to know I should be less
[01:05:26] than 15 20 minutes all right talk to you
