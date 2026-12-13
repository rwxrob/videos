# Get Me Linux, Stat!

Surveys ways to get a Linux system quickly, including single-board computers, installing on existing hardware, live booting from USB, dual booting, virtual machines, Windows Subsystem for Linux, the free picoCTF web shell and cloud servers such as DigitalOcean. Also covers microcontrollers and chip architectures, security responsibilities for internet-facing systems, and choosing a beginner-friendly distribution.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Intro and ways to get Linux
6:22 Preloaded hardware and single-board computers
7:29 Microcontrollers versus microcomputers
10:21 Learning electronics and assembly language
15:18 Raspberry Pi, ARM, x86 and GPIO
25:25 Computers with Linux preinstalled
28:45 Installing Linux on existing hardware
32:31 Live booting from USB
34:43 Dual booting, separate drives and old hardware
41:20 Locally hosted Linux and virtual machines
44:55 Windows Subsystem for Linux
49:38 Containers and Docker
50:49 Trying out beginner-friendly distros
52:42 Remote hosting and the picoCTF web shell
59:35 Creating a DigitalOcean droplet
1:02:32 Choosing cloud providers and watching costs
1:06:58 Shared hosts, IP exposure and server security
1:12:10 Recap
1:16:51 Choosing a distro and distro wars

`#linux #linuxforbeginners #wsl #raspberrypi #virtualmachines #digitalocean #picoctf #dualboot`

## Category

Science & Technology

## Transcription

[00:00:00] Mum sent us on TV!
[00:00:02] All right, you guys are so funny
[00:00:09] Remotely hosted. I'm definitely gonna put a bullet point for this. I'm gonna put Linux Linux from scratch
[00:00:19] Alright, so
[00:00:25] hello everybody uh this is uh another video yet another video from the rwx gg community
[00:00:32] uh rwx fm or whatever i don't know i always wanted to be a radio announcer can you tell
[00:00:37] um so get me linux stat uh this is not designed to give you a bunch of deep knowledge about
[00:00:45] linux or even to go into what linux is uh this video which is probably going to be about an
[00:00:50] hour long i hope i can get it faster than that we'll try and see but the whole purpose of this
[00:00:55] video is to tell you all the options for getting Linux and there are a lot there are a lot these
[00:01:03] days Linux is everywhere and therefore you can run it in many many different ways and are definitely
[00:01:09] an amazing Christmas tree and as usual I have the hecklers in the audience my favorite people who
[00:01:14] come visit video participate in the videos with us open source product for a framework for updating
[00:01:21] in pc bios okay lots of great stuff uh and i'm i'm again to the live studio audience if i can't
[00:01:28] answer your heckles i'm sorry uh feel free to post anything appropriate to the chat if you want to
[00:01:32] join me to you people watching me on youtube i would love to have you in a studio audience at
[00:01:36] some point sometimes i even give perks to the studio audience it's a new car or maybe just a
[00:01:42] script anyway so what is this about we're going to be talking about linux how to get it the fastest
[00:01:48] possible way with the least amount of hassle. In order to do that, I'm going to have Linux
[00:01:53] from scratch. It's the best distro for beginners. Don't listen. He's trying to get wrecked. He's
[00:01:59] trying to get you wrecked right there. Okay, so we're going to go forward with this and go over
[00:02:04] all these different ways. Eventually, this will be on rwx.g, but as so many other things,
[00:02:08] I cannot publish it right away. So eventually, you'll find this as a boost. This boost will be
[00:02:15] called get linux that's the idea of the boost all one word get linux uh so if you're going to look
[00:02:20] for it later and you want to see all the write-up and commentary and potential forum posts in the
[00:02:24] discord and all that uh it'll be related to that so just as a recap i always do a video and uh
[00:02:30] something to read um that has to do it and generally there's a community forum for it
[00:02:35] eventually if not just in the discord um some point i might even add actual forms to software
[00:02:40] all right so the what is again linux is everywhere it's the operating system you should have you
[00:02:46] should learn it's the basis of of all the stuff that you on the terminal this is all linux uh
[00:02:50] you can have linux in many way different places and ways uh so the first first way to know that
[00:02:55] you do that is to have it on hardware already that you buy you buy a laptop or you buy a server and
[00:03:01] you get it uh the second main way to get it is to replace uh the hardware the operating system
[00:03:07] already on a computer that you have and this is a really great way to breathe the life back into
[00:03:13] a computer and we'll talk about that we'll talk about live booting that is basically leaving your
[00:03:19] operating system alone that's on your computer say your laptop and booting from a usb or an external
[00:03:25] hard drive of some kind and running linux on that so that doesn't even touch the stuff that's on your
[00:03:31] precious windows gaming pc you can actually boot off of another thing use it temporarily and then
[00:03:36] come back to that and fourth i can't make my fourth finger come up this is my my advanced
[00:03:42] graphics here is my fingers uh so number four uh locally hosted so locally hosted means putting uh
[00:03:49] linux as sort of an app on your computer it's kind of a stretch to call it an app but putting
[00:03:55] it on your computer so it's inside your computer you can use it there uh and and there's lots of
[00:04:00] technology to do that these days the two big ones are virtual machines and containers so breeze past
[00:04:04] that. But then you can have remotely hosted. So remotely hosted is where you use Linux on somebody
[00:04:14] else's computer. And usually that computer is in a cloud someplace and you know Amazon, Pico,
[00:04:22] Azure, Google, wherever. And you're using their computer and you're putting your Linux on their
[00:04:27] computer and you're paying them to use it usually. And this is Pico, which you can do for free.
[00:04:33] So anyway, lots of places over there that you can do it.
[00:04:36] Now, there's some caveats for Pico, by the way, which we'll get to.
[00:04:39] You can't use it for free unless you're using it for Pico CTF stuff.
[00:04:42] Anyway, and then the last one, which everybody remind me of, Linux from scratch.
[00:04:47] So our trolls are out here telling you that that's what every beginner should do.
[00:04:51] No.
[00:04:52] So Linux from scratch, first of all, is a book.
[00:04:55] It's a book about how to build your own Linux operating system.
[00:05:03] by installing you know the kernel on all the individual pieces that go on the
[00:05:07] Linux and making your very own which is really cool today because guess what you
[00:05:12] can actually apply this stuff from Linux from scratch to build your own
[00:05:18] where is it locally hosted virtual machine which is super cool and people
[00:05:25] have done that actually I'm gonna put a plug in for another streamer who I
[00:05:28] I really admire, Gamazo, G-A-M-O-Z-O, I believe,
[00:05:32] who has written operating systems in Rust
[00:05:35] that are Linux-like, they're not Linux,
[00:05:38] and he writes them to test software
[00:05:41] through something called fuzzing,
[00:05:43] which is trying to break something.
[00:05:45] And so, these days, you can actually build your own,
[00:05:48] literally build your own operating system much more easier,
[00:05:51] but that's a tangent I love to go down
[00:05:53] because it's personally something I'm very interested in,
[00:05:55] and it's related to Linux from scratch, of course.
[00:05:58] Um, but it's not particularly for beginners, even though, uh, yeah, if, if you can say you've
[00:06:04] built a Linux from scratch, that's like, that's like, you know, the gold star, you know, the,
[00:06:09] the top rank of, of, of Linux coolness, uh, out there, there's nobody cooler than the person who's
[00:06:16] built their own Linux distro, uh, out there in the Linux culture. Uh, okay. So let's go back and
[00:06:22] do these one at a time. I just want to give you a quick overview. Uh, so preloaded hardware,
[00:06:27] single board computers uh pretty much everybody has probably heard of raspberry pi so what is a
[00:06:34] raspberry uh pi and pi by the way so you can buy these on amazon uh i'm gonna go to the raspberry
[00:06:42] pi org site and uh there's a let's let's let them answer their own question raspberry pi is well
[00:06:50] actually i don't even need oh look there's my music okay let's do this let's actually i think
[00:06:55] this one i can actually read oh wow they have lots of weird highlighting uh uh so here we go
[00:07:01] raspberry pi is low cost credit card size computer in fact i have one right here yay visuals so this
[00:07:09] is a raspberry pi um and as you can see it's it's pretty cool it's got you know i mean there's so
[00:07:15] many youtube videos on raspberry pi as you can go look at it the really cool thing about it's called
[00:07:18] a single board computer uh a single board computer means that it has uh the cpu which i'm pretty sure
[00:07:25] is this one right here and then the gpu that's a graphics card right here and they're all on one
[00:07:30] you know computer uh how is this different than arduino by the way does the studio audience know
[00:07:37] what's the difference between an arduino and a raspberry pi ready go i'm gonna take a coffee
[00:07:42] drink all right go chat what's the difference between a raspberry pi and an arduino
[00:07:46] not really arduino is a potato where it's made no different brands no graphics okay arduino is
[00:08:02] actually that's kind of you know okay arduino is a microcontroller a pie is an embedded linux
[00:08:11] system whoo has a pretty damn close answer Arduino is based on a
[00:08:16] microcontroller computer versus microcontroller election perfectly
[00:08:19] answered we knew as a microprocessor yes it's good for the man in the middle of
[00:08:23] tax basically build everything yourself all right so lots of great answers from
[00:08:27] there the the the most pedantic and shortest answer is that this is a
[00:08:33] microcomputer and an Arduino which I don't have with me right now is a
[00:08:38] microcontroller and so then the question becomes what's the difference between a microcomputer and
[00:08:43] a microcontroller and i used to always ask this question to myself and i finally think i figured
[00:08:47] it out if i got it wrong let me know guys but an arduino a microcontroller has everything on it
[00:08:53] so on the chip it actually has its own ram it has everything it needs on a single chip uh it doesn't
[00:09:01] break out all of the the pieces that make a computer up uh and in a micro which is i think
[00:09:07] it's funny that it would be called a microcontroller so um so yeah so a micro micro
[00:09:13] computer has a cpu on one chip and it has ram on another chip specifically uh it has you know
[00:09:20] timers and other sequencers and things on other chips so a micro computer um breaks up the the
[00:09:28] functions of a computer onto different chips um whereas the microcontroller has all those things
[00:09:35] on a single chip and um and that ranges in size and and stuff so you know like microchip pick
[00:09:42] microcontrollers are super tiny uh you know there's basically everything you need for a computer
[00:09:48] so microcontroller is a computer but not in the traditional sense that we think of a computer it
[00:09:52] has everything needed to do computation on it on a single chip which makes it so you can like put
[00:09:57] it in like i don't know like christmas lights or something like that that little chip has all the
[00:10:01] pieces. It needs it as a RAM and everything all built into it. Whereas, you know, a computer is
[00:10:06] a little bit different. I wasn't planning on doing that definition here. I thought microcomputers
[00:10:10] were made for Microsoft. No, no, no. Actually, Microchip is the name of a company that makes
[00:10:15] most of the microcontrollers in our world. And if you really want to get into microcontrollers,
[00:10:21] by the way, there's a product called GulaGum. This is not related to Linux so much. To hardware
[00:10:29] engineers they see both dollars you can save yeah yeah yeah microcontrollers are tinier there's less
[00:10:34] stuff to deal with uh what is ghoulagum so i i this is just kind of a tangent for those people
[00:10:40] who want to get into this so ghoulagum electronics is this really great guy i forget his name uh yes
[00:10:47] um he's down in australia who makes this really great board in fact i might have one
[00:10:52] where is my ghoulagum board where are you where are you ghoulagum board here it is
[00:10:59] i mean i might as well i'm not pushing this guy's stuff i'm not getting profit off or anything so
[00:11:07] actually here is um all right so this is the gula gum board and uh so here okay so here we go
[00:11:17] so these right here you see them all right so this is a microcomputer and each one of these chips
[00:11:25] each one of these chips is a microcontroller. So, you know, people think of Arduino when they
[00:11:32] think of a microcontroller, but that is a microcontroller all by itself. That is a microchip
[00:11:37] pick. Which one is it? That's the 16F. Yeah. So, anyway, computers get really small. I should
[00:11:44] probably do a thing just on that. And this, by the way, this board that goes with it is super cool
[00:11:50] if you want to learn assembly in the most entertaining way possible. So, this is a training
[00:11:54] board is from Google Gum Electronics. Again, I have nothing to do with them other than I really,
[00:12:00] really like what they do. I want to actually rewrite all their tutorials because they're kind
[00:12:03] of like hard to, they're kind of dense. Not in terms of stupid, they're dense in terms of like
[00:12:09] lots of information. And you learn how to code in assembly and then into C. So this is a really fun
[00:12:16] little project. And the way they teach you assembly is you learn like the different chips as you work
[00:12:20] up.
[00:12:21] Not directly related to Linux, but we are talking about electronics a little bit.
[00:12:26] And believe me, that is a real rabbit hole.
[00:12:28] That is a fun rabbit hole to go down to.
[00:12:31] Put that in the chat or you need both one to control.
[00:12:35] Yeah.
[00:12:36] Anyway, so this is called a single board computer.
[00:12:41] There's other types besides Raspberry Pi.
[00:12:44] It does not hold up anymore.
[00:12:47] microcontrollers are more like yesterday's SoC architecture with the big difference being
[00:12:52] performance cores and maybe MMU. That's probably true, Mac. I agree with you that's true for most
[00:12:58] today. Would you agree, Mac, that, because I'm not an electronics engineer. Let me just put it
[00:13:03] out there. So many, Frank, where's Frank? Frank is our electronics engineer. This guy knows his
[00:13:07] stuff. So these microchip pick controllers, would it be fair to say about them? Would that be a fair
[00:13:14] distinction so i mean i don't want to get i don't want to tell anybody wrong and this is i'm going
[00:13:19] to tell you right now i'm not an electronics engineer so i would seek out an electronics
[00:13:22] engineer to ask them about those things but i do feel confident that calling this a single board
[00:13:28] computer is true uh and then it's a raspberry pi you are hardware software yes those are
[00:13:34] microcontrollers old school ones right so the new school ones come with much more on them right and
[00:13:39] so i think you're but we're but as soon as you get an arm as soon as you're talking about arm
[00:13:43] guys right how's it going as soon as you get into arm chips then you're starting to talk about this
[00:13:47] so let's talk about that too uh i don't want to get too deep into the hardware uh a computer can
[00:13:53] run many os microcontroller can't yes that's another big distinction uh generally speaking
[00:13:59] a computer has an operating system uh if you were gonna get really pedantic i'm almost sure one of
[00:14:05] our hardware engineers would let would tell us we're wrong uh but but uh yeah real-time operating
[00:14:11] system and then you're just asking for bad time yeah right um so yeah there's there's there's
[00:14:17] actually uh operating systems that are just basically big loops uh they're big c loops
[00:14:21] and they call them operating systems so at that point you know your definitions of operating
[00:14:25] system get kind of weird you know it's like looking at you know subatomic particles they
[00:14:30] start to behave like waves in one moment and then you know so uh you probably don't want to start
[00:14:35] with arm and that's that's that's actually what i was talking about guys so i'm glad we heard that
[00:14:39] from somebody who knows uh if you want to start i the whole basis of the google gum electronics
[00:14:46] approach to learning uh microcontrollers is to start small he starts with an 8-bit pick which
[00:14:52] barely has anything on it and so the assembly that you learn for that um that that chip is a
[00:14:58] simpler assembly the assembly is different for every piece of hardware that exists um so it's
[00:15:03] kind of fair to say that there's not one assembly language it's really really radically different
[00:15:07] depending on the chip because it's so close to the hardware and the Google Gum approach is to
[00:15:13] simplify the chips and therefore simplify the assembly language code that you're learning for
[00:15:18] that chip and then to move up and so let's talk about let's talk about ARM this conversation is
[00:15:23] important to this to this first conversation about how do we get these single board computers so
[00:15:28] back to Linux if you want Linux you go buy a Raspberry Pi that's one fast way to get it
[00:15:35] uh and we already talked about raspberry pies a little bit uh let's let me just give you the
[00:15:40] like two sentence history of raspberry pi uh so what is raspberry pi uh so uh go to the raspberry
[00:15:49] pi is a series of small single board computers developed in the united kingdom by the raspberry
[00:15:53] pi foundation to promote teaching basic computer science i've as i've heard this story somebody
[00:15:57] can correct me if i'm wrong uh there are a couple guys at oxford uh who shall remain unnamed i don't
[00:16:03] know them uh who were encountering a bunch of people who weren't tinkering anymore and they're
[00:16:08] like well what can we do to promote more tinkering you know like sort of in your garage kind of
[00:16:13] tinkering with electronics um that you know kind of led us to the pc innovation of our day and so
[00:16:19] they invented this single board computer and designed it and that's since become like a
[00:16:24] worldwide success for all kinds of things including you know hacking and and and any kind of automated
[00:16:30] device and pirate radio and all kinds of things like that. But the fundamental thing that allowed
[00:16:37] them to make a computer this big is ARM. ARM is a series of microchips that are full computer
[00:16:46] chips and that were made mostly for mobile devices like phones. And so your phones are running off
[00:16:52] these really low power, low heat ARM chips. But to say them low power, as in low power, not powerful,
[00:16:59] would be a lie these days um the arm chip architecture because it threw out all of the
[00:17:04] old architecture and started new uh is really fast in fact it's getting really really fast
[00:17:10] we're going to start to see um you know personal computers running off arm chips instead of the old
[00:17:16] and busted you know legacy uh intel architecture in fact arm is so powerful and so fast that intel
[00:17:25] themselves have licensed the arm architecture so they can keep up because arm came from amd did i
[00:17:33] get that right let me see if i got that right uh where let's see who invented uh arm chips i think
[00:17:41] i got that right arm architecture from wikipedia arm is from england oh thanks risk-based uh
[00:17:49] architecture so it is risk-based i didn't realize okay uh and i mean i haven't gotten that deep into
[00:17:54] the woods on this uh well arm is dominating the embedded world it will not for long risk five is
[00:17:58] coming interesting uh open source isis for all major that'll be really interesting because risk
[00:18:03] was a big deal back in the mac ibm days so the by the way the beginners out there if you're watching
[00:18:09] we're just talking about different architectures or different ways that these microchips work in
[00:18:15] our computers almost all personal computers today have Intel you know x86 x64 chips in them and and
[00:18:25] they will for a long time but they're really hot and they're kind of kludgy and they have to actually
[00:18:30] once talked to a microchip engineer who worked at Intel while I lived in Oregon and he was telling
[00:18:36] us that it was really hard because they had to make it a hundred percent backward compatible
[00:18:39] forever they didn't ever have a chance so imagine writing a program and never being able to go back
[00:18:44] and change anything you had to leave everything there when you move forward otherwise you break
[00:18:49] everything um and so that was a problem and that level of technical debt that's accrued over time
[00:18:55] has allowed arm to be a really uh fun alternative and so people are like you know smelling the blood
[00:19:00] in the water they're like we need a new chip architecture sounds like risk five might be
[00:19:04] another one uh so if you're wondering what all this is about why you care uh because the raspberry
[00:19:10] Raspberry Pi has an ARM chip on it and allows it to be smaller, but also is very, very low
[00:19:16] power.
[00:19:17] So this is why I went into the chip tirade.
[00:19:22] Raspberry Pi computers are slow.
[00:19:25] Even the newest ones, the four that I just tested, finally it can run a Minecraft server
[00:19:32] with reasonable speed.
[00:19:34] But forget about compiling your Java Minecraft server using build tools with Spigot and that
[00:19:39] I think we don't have to do any more with paper.
[00:19:40] Long story there.
[00:19:42] Watch another video for that on how to do that.
[00:19:44] But my point is, if you try to compile things on ARM chips, be ready to wait a very long
[00:19:53] time because it's just not fast at all.
[00:19:56] I mean, it is, you know, it's not.
[00:19:59] It's not fast.
[00:20:00] So that's the only downside of a Raspberry Pi.
[00:20:05] Lots of cool upsides.
[00:20:06] It's small.
[00:20:07] It's cheap.
[00:20:08] You can put it in the corner.
[00:20:09] You can run a, you know, a minimal server on it.
[00:20:11] Maybe not a Minecraft server.
[00:20:12] You can't on the 4, but, you know, you could be pushing it, right?
[00:20:14] And, you know, you can be cool practicing it that way.
[00:20:18] It will run, it will power your big old screen or your monitor just fine.
[00:20:24] And it's super portable, so you can take it with you, and it draws power off of USB.
[00:20:28] So you can pretty much plug it in, go to your, you know, your neighbor's house.
[00:20:31] Well, not these days, but, you know, you can go to somebody's house and plug it in and try a bunch of things on it.
[00:20:38] But the Raspberry Pi in a few years is going to be a little bit faster for that kind of thing.
[00:20:42] There's all kinds of stuff you can search for on it with a Pi.
[00:20:45] Massive.
[00:20:46] It's kind of like a huge sandbox of things that you can do.
[00:20:49] The thing that's really great about it, so my wife does art,
[00:20:53] and she's coded a lot of stuff that uses the Raspberry Pi.
[00:20:58] We haven't done it yet, but anticipated to use the Raspberry Pi
[00:21:01] because we can code up whatever we want
[00:21:04] and then send electrical signals to these little GPIO pins here.
[00:21:08] And we can make things happen in the real world, you know, like we can run robots with it and we can make art with it that behaves interactively in different ways.
[00:21:18] And so for that reason, yeah, GPIO, for that reason, the Raspberry Pi is like really fun.
[00:21:25] And so you might want to try that.
[00:21:27] So I spent a lot of time on that and I put it first because it's really the easiest way for you to get Linux and get started in Linux.
[00:21:34] There's a really funny video of an English girl pwning her dad using it.
[00:21:41] I'm not going to pull it up, but I'll show you where it's at.
[00:21:44] So it's actually on YouTube.
[00:21:47] Let me see if I can find it.
[00:21:48] Raspberry Pi Girl Owns...
[00:21:55] That's probably not...
[00:21:57] How do I put this?
[00:21:58] Pwned.
[00:21:59] SSH.
[00:22:04] I don't know if I can find it.
[00:22:06] I mean, you can just do a search on the internet.
[00:22:08] I don't want to do all the YouTube searching for you,
[00:22:11] but there's this girl, this English girl.
[00:22:14] I hope this doesn't pull up anything bad.
[00:22:18] So, it's old.
[00:22:24] If she SSHs into, I've got into his computer.
[00:22:31] I should have queued this one up.
[00:22:32] You guys know what I'm talking about?
[00:22:34] raspberry pi ssh girl mac she she she uses a raspberry pi to hack into her dad's mac there
[00:22:48] it is i'm just gonna play for a second i'll stop i'll go back she's so funny
[00:23:04] i got my daddy's permission before i did this i got my daddy's permission before i did this
[00:23:08] because it involves shell i'll put up a few videos about the show to show you to show you
[00:23:13] more about the shell and teach you more about that channel just imagine you got your recipe pie
[00:23:19] you may have got it for christmas your birthday or you may have saved up for one and you've been
[00:23:25] playing a bit of minecraft a bit of connect four and maybe even a bit of scratch and programming
[00:23:34] Like, Python programming.
[00:23:36] Maybe.
[00:23:37] And then you discover the secrets of the shell.
[00:23:41] That night, you're lying in bed thinking if only you had your dad's password,
[00:23:45] you could connect to his shell from your shell and play just the key genie's trick on him.
[00:23:49] That night, you can't sleep, you can't eat breakfast, and school seems to take so long.
[00:23:54] And then you grow up, and six years later, you're working for the intelligence agency.
[00:23:59] She's just so awesome.
[00:24:02] not gonna i'm gonna let you go watch her on your own i don't want to steal away from from her
[00:24:07] from her wonderful uh thing up with the music back on and hopefully i won't blow your ears out
[00:24:11] yeah so let me just say i am like such a fan of that video and the other reason i wanted to show
[00:24:20] you yeah i'll give you the link uh here's the link um sure i'm glad we did this because i'm
[00:24:27] I'm going to go ahead and put this in the, in the, in the document as well.
[00:24:31] Sorry, guys.
[00:24:33] Oh, boy.
[00:24:34] Share.
[00:24:37] Copy.
[00:24:39] What?
[00:24:41] I'm failing you.
[00:24:47] There we go, guys.
[00:24:48] Yeah, somebody else actually got the copy.
[00:24:50] You're fat.
[00:24:51] You beat me to it.
[00:24:52] I'm like, too slow.
[00:24:53] Anyway, why did I spend so much time on that, the Raspberry Pi?
[00:24:57] because the Raspberry Pi is a really great way to get to it.
[00:24:59] I like that video because it shows how easy it is to use Linux
[00:25:03] and how easy it is to get started.
[00:25:04] It's really not hard.
[00:25:05] Don't be scared.
[00:25:06] You can get Linux just by buying it, log in, and use it.
[00:25:09] Okay, so that's the first way.
[00:25:12] And even if you do any of these other ways that we're going to talk about,
[00:25:17] that is still one of the most entertaining ways to get going.
[00:25:20] And we have many people suggest that that's the best way to get going with Linux.
[00:25:25] Okay. So preloaded hardware, you can actually buy computers. And I'm going to quickly go through
[00:25:30] Linux is easier. Some people think it is. And that's kind of a, yeah, a thing that's out there.
[00:25:37] I'm not going to actually visit every one of these vendors. You're smart people. You can do
[00:25:40] that on your own, but I did want to name them for you. So if you want to buy a computer that has
[00:25:45] Linux preloaded on it, you can go to, you can go to System76, Purism, Lenovo, and Dell. These,
[00:25:52] all these companies uh they're the only couples i know of currently that sell hardware computers
[00:25:58] servers desktops all of that with linux pre-installed i'm gonna look at one because i
[00:26:03] gotta show you even though i had a really horrible i actually bought a laptop from system 76 in 2013
[00:26:09] it had a horrible customer service experience uh it was so slow and unusable and it was three times
[00:26:15] the cost of something that i could buy at walmart and put linux on uh and i just did not have a good
[00:26:21] experience and maybe pay a 75 restocking fee uh yeah and system 76 is it's an american company so
[00:26:29] they have to you know charge american prices uh but they make some pretty awesome beautiful
[00:26:33] computers i won't lie uh there's there's there's uh there's one that lets you guys find that that
[00:26:39] has a sort of a wood grain cabinet that's got i think a ryzen in it it's got 64 cores uh so the
[00:26:46] hardware is definitely magnificent. System76, it's been, I mean, what, 9, 10 years since that
[00:26:52] experience I had happened, so I'd love to give them a chance again. They also created PopOS,
[00:26:59] which I really like for beginners. This is something I was a little leery of when it came
[00:27:03] out, and I tried it, and I used it with really young beginners, and they've all successfully
[00:27:08] been able to install it on their own computers, no problem, whether it be hosted or right on the
[00:27:14] hardware which we'll get to so i'm i'm kind of impressed with system 76 lately uh someone says
[00:27:21] here i put mint on my laptop from my wife so she can journal i use it for a couple of weeks yeah
[00:27:25] yeah and i ran linux um i had four very young kids uh the oldest they were the oldest was like
[00:27:31] 12 and they used linux on the kitchen computer for years and didn't even know it uh so it just
[00:27:36] depends on what you're going to be using it for uh okay so i'm going to jump past those different
[00:27:41] computers that you can go get and buy that have it on there already um and most of the time though
[00:27:47] i'm just going to tell you buying a computer with linux on it is is kind of the only thing you're
[00:27:52] really getting for that is you're getting a computer that you know will run linux uh generally
[00:27:57] speaking at least in system 76 and purisms uh you're going to pay more money um a lot more money
[00:28:03] and you know i i feel like so um i feel like you can go down so linus does tech he reviewed
[00:28:10] a walmart special it's a laptop that costs like 200 bucks you can go down and buy that and put
[00:28:15] linux on there and be good to go um and and i've done that i bought acers for 200 300 bucks for
[00:28:22] the mentoring community that i have here and they they are still kicking strong running linux
[00:28:27] um and i so that's the same with lenovo and dell dell i've had mixed experiences with some big or
[00:28:34] some bad the only reason these these manufacturers are listed here is because they actually produce
[00:28:39] hardware that you can buy with linux on it but the point i'm making here is you really don't need to
[00:28:45] buy hardware with linux on it okay you can put it on yourself and that's what this bullet point's
[00:28:51] about replacing hardware on the operating system and this is not a video about how to install linux
[00:28:58] uh this i just want to tell you that it's a possibility and there is another video there's
[00:29:02] tons of videos about how to do this on youtube or other other places um and mine will be one of many
[00:29:08] among them uh nice uh you should dig into it yeah uh looks pretty fun uh so uh in terms of
[00:29:18] hardware on your os though the this is generally how it works uh you download software off of the
[00:29:23] internet uh that is checksum so you can make sure it doesn't get you know you don't get the wrong
[00:29:29] thing and then you flash an image to a usb stick so that means you take a usb drive and put linux
[00:29:35] on it uh create what's called a live boot usb stick and then you stick it in your laptop or
[00:29:41] your desktop and then you turn it on and and then when you doesn't run linux well i don't i
[00:29:47] doesn't really uh a linux support oh wow that's not good i'm glad you're putting it out there for
[00:29:53] us to see so we got somebody with a bad experience with lenovo um but so yeah and then you so you
[00:29:59] boot from the usb stick and you you have to there's the hardest part of the whole process
[00:30:04] is telling your computer to use the USB as your hard drive instead of the hard drive built inside
[00:30:10] of your computer. And so when it starts up, it starts up using the USB drive to run everything.
[00:30:14] And that frees it up so it can actually install. You click on a button or an icon and say install,
[00:30:21] and it will install Linux onto the hard drive. You have to put it onto the right hard drive.
[00:30:25] And then when you reboot your computer, huzzah, you'll have Linux. It's not as hard as most people
[00:30:30] think. I've had people as young as 10 just randomly do it on their own from home when they
[00:30:35] wanted to do a re-image, particularly now that there are tools to help you do that that are very
[00:30:40] reliable. We're not going to get into a debate about that right now, but there's a tool called
[00:30:44] Balena Etcher, which runs on any major OS, which very reliably flashes a USB image for you. So,
[00:30:51] you know, it takes a lot of the hassle out of that that used to exist before with tools like
[00:30:55] Rufus and DD and stuff like that. And please don't debate about that right now. We'll cover
[00:30:59] that on an actual video where we go through all that. My point is, is that you can find old
[00:31:05] hardware. And it's funny because we've had people with our hardware that was made in 2000, even
[00:31:09] earlier. And we had one guy actually boot Windows 98. He had Oregon Trail on there and everything.
[00:31:16] And he, yeah, people always say that Rufus is an option on Windows. And I'm going to strongly
[00:31:22] advise you against that suggestion. And I make my case in a video. The only thing you should be
[00:31:29] using is etcher i cannot tell you how many times rufus has failed to do what it's advertised to do
[00:31:35] uh etcher has never failed me once nor any of the other people i've had to use it rufus has
[00:31:40] failed people multiple times so my recommended tool for that is etcher and we can debate that
[00:31:45] i try to not get that debate going right now usually when we have the imaging debate somebody
[00:31:49] else will just use dd and and i don't want to talk about that right now just understand
[00:31:54] that the process of flashing an image to a usb uh there's some debate about the best way to do
[00:31:59] that right now. And hands down, my recommendation is to use a product called Balena Etcher. I have
[00:32:06] nothing to do with them, E-T-C-H-E-R, primarily because it makes the process easy. It has a full
[00:32:11] checksum validation, which DD does not do and which Rufus does not do. So that makes sure that
[00:32:17] you didn't make a broken USB stick. Those other tools don't do that. So that's why I would suggest
[00:32:22] doing them. There will be a separate video on that, but if you want to jump into it,
[00:32:27] that's kind of an overview of how to do that.
[00:32:29] This might be a shorter video than I thought.
[00:32:30] Well, no, who knows?
[00:32:31] Another method to do it is to live boot.
[00:32:34] And to live boot is when you do all that step up here about replacing your hardware.
[00:32:40] You download an image, you make a USB stick, same thing.
[00:32:44] But instead of, and you do the boot, but instead of running the installer, you just run from it.
[00:32:50] So this is really popular with pen testers and cybersecurity people,
[00:32:53] particularly with Kali or Parrot or something,
[00:32:55] is they will boot their computer off of a USB stick
[00:32:59] or even in a completely external hard drive,
[00:33:01] and they will run off of that.
[00:33:03] And so it doesn't mess with what's on their hard drive there.
[00:33:06] That's really great because that allows you to,
[00:33:09] you know, and I forgot something here.
[00:33:13] I just realized dual boot.
[00:33:15] I should probably put this under thing.
[00:33:19] Dual boot, we'll talk about that in a second.
[00:33:22] So a live boot means that you boot off the USB stick and whether or not you can make
[00:33:29] it persistent, which means that anything that you change during your session stays on the
[00:33:33] USB stick.
[00:33:34] So next time you boot from it, it remembers.
[00:33:36] It's a little tricky to do that, but it's definitely possible.
[00:33:39] Most of the time when people live boot, though, the first really popular live boot was a thing
[00:33:47] called Nopix, K-N-O-P-P-I-X.
[00:33:49] Some people might remember it.
[00:33:51] it was the first time they could boot from a CD-ROM and you could run your entire operating
[00:33:58] system from a CD-ROM. Obviously, you couldn't write back to the CD-ROM, but it was a great way
[00:34:02] to fix things that were broken on a system or to hack into a system because it bypassed all of the
[00:34:07] security of the host operating system. So that's what a live boot is. A live boot means sticking
[00:34:13] a drive or USB stick or something and restarting the computer so that it uses that USB as the hard
[00:34:18] drive and runs off of that. And that's a very common system administration method for fixing
[00:34:25] things that are not working on the system that you can't fix because they're being used. So by
[00:34:31] doing that, you can get access to that. And so that's whether it's for security or just because
[00:34:37] you don't want to take over what's on your hard drive or whatever. That's one way to do that.
[00:34:43] I did forget to mention something that's kind of in between those two,
[00:34:47] which is called dual booting and this has kind of fallen out of favor uh people will fight me on
[00:34:53] this uh dual booting means to rather than replacing the operating system on your hard drive
[00:34:59] that you scoot it out of the way you basically take that hard drive and cram everything that's
[00:35:06] on the hard drive into half the space or so or something and then you so you're messing with the
[00:35:11] hard drive that's on there right and that's where it gets scary uh and you're messing with that
[00:35:16] stuff and then you're making room to have Linux on the same hard drive and you can do dual booting
[00:35:21] with a separate disk and all that but mostly that people refer to dual booting they're meaning that
[00:35:26] they want to boot off the same hard drive and they've made half of the hard drive for Linux
[00:35:31] and half of the hard drive for whatever was there before particularly Windows so this computer I'm
[00:35:35] on right now is actually dual booted it boots to Windows 10 or it boots to Linux Mint and the
[00:35:41] reason that I'm running Mint is because it's a stable OS it's great for streaming and it has
[00:35:45] great support not because it'd be my preferred operating system for development or hacking for
[00:35:49] anything it's just the right tool for the job and that's why I picked this distro at this for this
[00:35:54] purpose and don't let anybody tell you what distro to pick until they ask you what you want to do
[00:36:01] you really need that and we're going to get into the distro war a little bit later on here but
[00:36:05] we'll talk about that so if you dual boot best use two separate ssds for it I agree so if you
[00:36:10] have two hard drives you're dual booting both of the hard drives are in the computer but you don't
[00:36:15] you're not messing with the one hard drive to make room for the other operating system which
[00:36:20] can get really messy so if the other operating system doesn't like it so like this is in the
[00:36:25] old days windows it would say oh you got some foreign thing over here we got to get rid of that
[00:36:29] and it can blow away your linux distro i've had to happen before and the opposite is also true you
[00:36:35] can also have Linux kind of overreach and maybe make a mistake and end up bricking or getting rid
[00:36:40] of your, in this case, Windows operating system. So dual booting is not for the faint of heart.
[00:36:46] The most seamless dual booting process I've ever gone through is Linux Mint, which lets you just
[00:36:53] graphically change it and then just click do it. And it does it pretty reliably. In fact, so much
[00:36:58] so that I've changed my policy on it here with people I private mentor. And if they do have a
[00:37:05] bring me a laptop that's got windows on it i'll say yeah let's set up a dual boot uh if they have
[00:37:10] enough ssd usually um if they don't you know then i i'd recommend against it uh but generally
[00:37:15] speaking it's safer to you know go i swear you will find a computer like in the closet someplace
[00:37:21] or that somebody's not using that you think is no good and you'll put linux on there and you can
[00:37:27] change the linux version linux distro that you put on there uh to to to find a good you know the
[00:37:33] linux that you want to put on there and you can bring new you can breathe new life into old
[00:37:37] hardware which has become something of an obsession of mine back when i had a garage i used to have
[00:37:41] it filled with old hardware and i would my i would take great pride in you know picking the right
[00:37:47] linux for the hardware and you can put all kinds of great hardware uh back to life by just breathing
[00:37:55] new life with linux back onto it because remember linux can run on tiny tiny little computers that
[00:38:00] are so small they can you know run a toaster refrigerator so you can size up and down the
[00:38:05] linux that's running on the thing uh depending on how big the computer is and that's not something
[00:38:11] you can do with windows or apple right macintosh because you don't have the choice they're constantly
[00:38:16] pushing the boundary so they can sell you more hardware and it kind of sucks actually so so linux
[00:38:22] is really great at opening up all those doors for you all right so let's go down here uh again most
[00:38:28] this is for discussion. You can go do the research yourself. You guys are all autodidacts. You don't
[00:38:32] need me to browse for you. Locally hosted. Okay. Dual booting was recommended for people for Linux
[00:38:40] for some time. Yeah, it used to be. And I actually have talked to several people who don't recommend
[00:38:45] that anymore, including some YouTubers that I shall not name. So it's generally not a good
[00:38:54] idea it's it's easier to boot off of another USB drive and there are some
[00:38:57] pretty damn fast USB drives now with USB 3 so if you want to run off you know a
[00:39:04] full UNIX distro off of a separate hard drive you can often do that now just
[00:39:07] with the US with this external USB drive and and and save yourself the pain
[00:39:13] of a dual boot okay get another PC and just jam Linux on it most people still
[00:39:19] recommend that windows machine yeah so much easier uh linux dual booting but when you could
[00:39:25] not game on linux i wouldn't save linux if it bends in my os yeah uh ssds are cheap yeah all
[00:39:31] those reasons are reason to not uh mix the two uh let me give you another reason particularly
[00:39:36] since we're gamers here on twitch um so uh hitachi uh i mean hikari knight if you haven't heard from
[00:39:42] him he has shown overwhelmingly uh that you can pretty much do any gaming on linux now
[00:39:48] uh depending on you know how you're set up including which i want to set up soon uh streaming
[00:39:54] so local streaming so you can have a windows machine and you can stream to your linux machine
[00:39:58] and you can play with full you know fps from the other system because the bandwidth in your house
[00:40:06] is so high uh that you don't you don't have the lag that you would you would uh see so yeah hukari
[00:40:12] night is the whiz on this so so you combine the reduction in cost for external storage you combine
[00:40:18] the speed of USB hard drives. You combine the ability to stream your gaming from another local
[00:40:24] PC in your house, and you put those things together. You really don't need a dual boot anymore.
[00:40:28] So in fact, I have a dual boot here. I never use it. I never booted. It kind of wasted the
[00:40:33] disk space. Probably should have just used it because on an SSD, the disk space is not as big
[00:40:37] as it used to be anyway so um yeah pat yeah so there we go um so locally live local uh live
[00:40:47] posting yeah please check out hikari knight watch his videos uh he doesn't have a lot of people
[00:40:51] watching because because he does stuff that's so high end but he does all this all of his graphics
[00:40:56] pass through he he was doing it before anybody else and he's got he's got like multiple documents
[00:41:00] on it uh but it doesn't have to be that complicated that he also has a video about how to just
[00:41:05] uh um screen you know stream uh which is really awesome and i really want to set that up i haven't
[00:41:12] done it yet anyway so let's keep moving forward uh yeah yeah yeah well yeah uh it's google stadia
[00:41:20] i i don't know about google stadia that's a good lull um so locally hosted so we talked about live
[00:41:27] but now let's talk about this um i'm gonna take a drink of coffee give myself some more energy
[00:41:33] all right we're about to talk about one of the most complicated and amazing technologies
[00:41:42] that we are privileged to experience in our lifetimes and that is a virtual machine hosting
[00:41:50] hypervisor containers all of this stuff it's all related to a fundamental technology that allows us
[00:41:58] to essentially and effectively run one computer inside of another computer.
[00:42:04] And if you haven't heard of this and you're new to the field,
[00:42:07] just understand that it very much is running a computer inside of another computer.
[00:42:15] And the two computers have names.
[00:42:17] The one is called the host and the other is called the virtual machine, usually.
[00:42:26] And people may not know this, but containers of virtual machines are leveraging the same technology.
[00:42:31] I don't want to get into the weeds on the technology.
[00:42:34] I just want to tell you that they exist and that they are a way for you to run it right now.
[00:42:40] This is actually something I do want to demonstrate to you.
[00:42:43] So by running a VMware workstation, I can pull up.
[00:42:48] I do this on stream all the time.
[00:42:50] I can run a workstation.
[00:42:52] You can see here, remind me later.
[00:42:54] I think this might be down.
[00:42:56] So I can actually, this is a frozen system.
[00:42:58] I'm just waking up my Windows system.
[00:43:01] What you're looking at now is a fully functional Windows machine that is running inside of my Linux machine.
[00:43:10] This is PowerShell Windows.
[00:43:12] It's a little slow right now because I'm streaming and everything.
[00:43:15] But as you can see, I can do all my testing here.
[00:43:18] This is an official license.
[00:43:20] Windows is actually pretty cool.
[00:43:21] They give you free versions, free virtual machines to sample everything.
[00:43:26] And they're all pre-packed with all the stuff that's going to be coming out.
[00:43:29] So it's very frequent that I need to show how to use Windows or something like that.
[00:43:36] But as you can see, I was able to turn on a computer and turn it off very quickly,
[00:43:40] many times faster than I could do it if I were doing it with actual power.
[00:43:44] So that is a virtual machine.
[00:43:49] You need to pick some software to use for a virtual machine.
[00:43:52] Actually, IBM invented the technology and something called a hypervisor way back when.
[00:44:00] And I won't get into all of that.
[00:44:01] But the first one to make it commercially viable and to really get fame from it was VMware, which is now kind of falling out of favor.
[00:44:08] It's still very expensive.
[00:44:09] Last I checked, it was still $280.
[00:44:11] That's the one you saw me just use.
[00:44:13] VirtualBox is free.
[00:44:15] it's a technology that is now owned by oracle that they bought that is maintained pretty well
[00:44:19] has some quirks but it's hands down the most popular virtual machine software for a true
[00:44:26] virtual machine we're talking about the graphics we're talking about you know everything that you
[00:44:34] might want networking we had a network engineer ltn bob was telling me that in some cases the
[00:44:39] virtual machines perform better than the host machine in terms of networking which really
[00:44:44] surprised me he had a great explanation of that ltn underscore bob by the way is a twitch streamer
[00:44:49] who does this uh one of my best friends and a great streamer uh with a lot of network background
[00:44:55] uh so windows wsl2 uh is windows wsl2 which is which was just officially released uh i think was
[00:45:05] it may 15th uh it's been around for a long time wsl1 has been around for a long time one and two
[00:45:11] the WSL stands for the Windows Subsystem for Linux. This is a virtual machine. Strictly speaking,
[00:45:19] it's more of a container than a virtual machine. And we'll talk about that in a second. But this is
[00:45:25] the reason I put it first is it's hands down the fastest way to get a true virtual machine
[00:45:31] on Windows because it comes with modern Windows 10. You still have to install it if you've had
[00:45:38] anything any operating system that's older than like a month or so um you know you still have to
[00:45:43] upgrade it and go through a number of steps which i document on rdbx.gg they're not that hard i've
[00:45:48] had 10 year olds go through it no problem uh but you know you just need to know you have to still
[00:45:53] do those steps uh but the world is changing people i mean because you can uh wsl2 yeah wsl2 is way
[00:46:00] way better um uh yeah wsl2 is a is linux that ships with windows uh and the two live together
[00:46:09] um and it still uses the the the hardware uh modifications that exist now and pretty much
[00:46:15] every computer to do accelerated uh virtual hosting you know hypervisor um but it's you know
[00:46:23] it's it oh you still have to do some work to get graphics and stuff uh but it is there but if you
[00:46:30] what if you um uh well a lot of people have mixed feelings about microsoft uh my personal opinion
[00:46:37] of microsoft has radically changed if 90s rob could could hear you know 2020 rob talking like
[00:46:43] who are you uh because microsoft has proven over and over again that it's that its position on on
[00:46:49] Linux has radically changed. And my reason for that is largely come from watching hours and
[00:46:56] hours of videos at the last build conference and the last 2019 build conference where they're
[00:47:03] talking about Linux. They're interviewing the Linux team. They're talking about the terminal
[00:47:07] that they upgraded. They've got a Linux department now. They have several core contributors who are
[00:47:12] real Linux people. These are not people that have been bought in. They've had a relationship with
[00:47:16] Susie for a long time. None of the original leadership is there. The new leadership is
[00:47:22] very heavily into cloud and understands the importance of Linux for the cloud. I could go
[00:47:26] on and on, but I truly believe that, Mike, keep MS more honest, I think there needs to be skeptics
[00:47:34] of Microsoft as with any company. I'm personally more scared of Google than any other company right
[00:47:41] now. But that's another conversation because of what they've demonstrated. Microsoft is not
[00:47:49] perfect by any means. They're still a corporation out for corporate profit. But the things that
[00:47:53] they've done for the Linux community are pretty substantial recently, including shipping Linux
[00:47:59] with their operating system. And that is a big deal. That means that they actively are promoting
[00:48:05] the use of Linux. And I'm not going to fault them for that. People will say, well, they're
[00:48:10] trying to whatever i don't know the then the end result is you buy a you know a windows machine in
[00:48:18] a year it will have linux on it by default uh in addition to the underlying microsoft operating
[00:48:24] system and if you're a beginner hearing this you're like oh yeah i want that i mean and i use
[00:48:29] this constantly with beginners very young beginners uh who are running ubuntu uh as a terminal uh
[00:48:36] within their Windows system without a problem.
[00:48:38] So that is my number one recommended way
[00:48:41] for you to have your first Linux experience
[00:48:44] if you have a Windows system.
[00:48:47] It is the least impact.
[00:48:49] It's the fastest way to get going.
[00:48:51] It's terminal-centric, which is just consistent
[00:48:54] with everything else I've been talking to you about.
[00:48:55] So I still recommend that.
[00:48:57] Up till very recently, I recommended installing VirtualBox
[00:49:01] and then installing Pop!OS, which I still think
[00:49:04] a great way if you want a full unix i mean linux environment that's still a great way to do that
[00:49:09] we won't haven't talked about distros i'll let you have your own distro or make your own distro
[00:49:15] pick that's a separate video all ltn underscore bob as his name yep ltn ltn underscore bob
[00:49:24] so let me just say that vmware is my still my go-to most corporations still use vmware
[00:49:32] for example Kali Linux when you do the OSCP there are things that are they have VMware images
[00:49:38] downloaded you can just download those and use those so let's talk about containers so containers
[00:49:44] are away free from the command line I'm not probably I'm not going to try because I'll fail
[00:49:48] you can just run from the command line you can run Linux on your command line let me just put
[00:49:54] a big disclaimer out here right now you cannot run docker containers and virtual box at the same
[00:50:02] time on a Windows system. There's a pretty big conflict between the two. So I don't recommend
[00:50:10] Docker containers. However, if you're a Mac user, you have to pick, right? So if you're a Windows
[00:50:20] user, you have to pick, do I do VirtualBox? Do I pay the money for VMware? Do I sell for not
[00:50:26] putting Linux on here at all and just using my terminal, which a lot of people do in the Mac
[00:50:31] world or do i put a container on here with docker and you know set it up so that i can use that
[00:50:39] regularly if you're a brand new beginner my recommendation still is going to be put virtual
[00:50:44] box on there and and pick any number of your favorite uh operating systems the really great
[00:50:49] thing about virtual box or vmware frankly is that you can test so many distros out you can test them
[00:50:56] out you can try out uh your different favorite desktop operating system and see all of its
[00:51:01] graphic interface and and how you respond to that uh you might like pop os you might like linux mint
[00:51:07] you might like ubuntu you might like manjaro even though i hate it uh you know you might like
[00:51:13] endeavor os which i would be more inclined to try that's these are all really great beginner
[00:51:17] distros that are out there um that you can try try before you buy kind of thing and then you can
[00:51:22] see whether you like them or not. And even if you have a Mac, actually, you can put, particularly if
[00:51:27] you have an old Mac, you can put Linux on it. In fact, we had a guy that I'm going to be meeting
[00:51:32] with later today, a private mentor. He took an old, I think, 2015 MacBook Pro, and he installed
[00:51:40] Pop OS on it, and it screams, oh my God, it's so beautiful. So yeah, and Odebra is nice too.
[00:51:47] So basically, I want you to be able to pick which one.
[00:51:50] Yeah, use Docker on Linux and VBox on Windows.
[00:51:55] Okay, but why not Docker?
[00:51:58] Waiting for Microsoft to just buy Canonical.
[00:52:01] Yeah, they might.
[00:52:02] I think GitRect, I think they're maybe doing that with Susie.
[00:52:06] I think they have a closer relationship with Susie than they do Canonical, but we'll see.
[00:52:10] Anyway, so those are all the options for you.
[00:52:14] if you're looking for the easiest way and you're a beginner and you have the hardware that will do
[00:52:18] it, I would suggest VirtualBox and then trying one of those five distros that I named. I should
[00:52:24] probably put that on there, but PopOS, Linux Mint, Endeavor OS, which is Arch, and Manjaro OS,
[00:52:34] which is Arch. Those are the four top recommendations for beginners. So yeah,
[00:52:42] so there you go and then we go down here we have remotely hosted so remotely hosted is not running
[00:52:52] your own linux at all when i first started doing private mentoring this is how i did everything
[00:52:59] and i'll show you what that means but that meant setting up a system someplace else so let me just
[00:53:06] show you. So SSH, uh, so skills stack dot a stage. This is a, this is a system. Oops.
[00:53:12] I have to just, oops, I have an alias for it and I'm not going to give away much more than that.
[00:53:21] So, so as you can see, uh, I'm on a computer that is not my computer. It's a different computer
[00:53:28] and I connected to it remotely. So another way to do that would be, uh, to connect to,
[00:53:33] there's a computer that you can get an account on. I'm going to go show you this.
[00:53:37] I'm going to make a plug for this site in general. It's called PicoCTF. P-I-C-O-C-T-F.
[00:53:44] This was introduced to me by a lot of security people and usually high schoolers and college
[00:53:52] people who are doing competitions. So PicoCTF is a site and a capture the flag game that's
[00:53:58] annually run by Carnegie Mellon University, uh, that, um, that includes, uh, a full command line
[00:54:07] shell. Uh, and that's super awesome. I'm actually going to show you that, but you have to go ahead
[00:54:12] and log in and sign in. And, um, I don't know if I want to do that right now on stream because I
[00:54:17] forgot. Uh, oh, I, sorry, I forgot to log in. Give me one second. I'm going to go ahead and blind you
[00:54:23] guys for a second while i do this just in case something doesn't work with my password manager
[00:54:30] all right so there we go um and they unblind you all right there we go um so so this is pico ctf
[00:54:46] if you log into this this doesn't cost you any money uh everything that you do on pico ctf is
[00:54:51] designed for those who want to participate in the pico ctf game which you can do on your own they
[00:54:56] have uh you can click on the challenge problems uh and there are a number of these i'm going to
[00:55:02] actually do lots of walkthroughs on this um it's good good enough i don't know um the point i'm
[00:55:11] trying to make here is that they have this thing so you click on shell and you get a shell and you
[00:55:18] can type in your username and everything and it's a full-blown fully functional shell uh that you
[00:55:24] you know can use for all kinds of stuff uh you can also remotely connect to this to this system
[00:55:30] using ssh so you still have to have a terminal on your mac or your windows machine or your linux
[00:55:36] machine in order to connect to this but this is a place where you can go and get your own shell i
[00:55:41] there are actually 41 000 home directories that means 41 000 users on this system it's one of the
[00:55:46] largest multi-user systems I've ever seen. And it's a remarkable testament to the Carnegie Mellon
[00:55:52] team to maintain that many people on that system safely and in a way that allows them to play the
[00:55:59] game. And it's a pretty awesome game. As I said, I'm going to continue to play more of those games
[00:56:04] as part of a walkthrough. One of the reasons I really get behind this particular one, even though
[00:56:09] I was really triggered by all this Unity interface, there's a version of the game that's
[00:56:13] all Unity-driven, and I was like, really? It felt so kiddy I got really triggered. But once I got
[00:56:18] over that, I was able to show that this has got a lot of really great introductory tech knowledge
[00:56:25] that might not necessarily be related to cybersecurity, but it's more related to the
[00:56:29] command line terminal and to things that you should know in operations space, but of course
[00:56:34] for pen testing. The really great thing about this, though, is their next round is going to be in
[00:56:38] September. And if you win, if you place well, you can make a $20,000 scholarship for an American
[00:56:45] university. So I have nothing to do with this organization at all. I regularly bag on Carnegie
[00:56:51] Mellon for having crappy beginner Linux classes. But I will say this, I'm super impressed by the
[00:56:57] Pico CDF and its ability to promote sort of interest and motivation in young people as well
[00:57:03] was old to do things and to learn and the fact that they've given a free shell account to do
[00:57:10] that work and I really want to say that if you use that shell to practice your shell scripting
[00:57:14] that we're going through on the stream that's fine and that's within the realm of of what you're
[00:57:19] learning that's in their scope of learning because you're going to need to learn how to shell script
[00:57:23] a little bit to pass some of the challenges so that's totally okay but if you try to use it for
[00:57:29] something else you know then you're kind of you're kind of stretching that then by the way there's
[00:57:34] any uh seasoned system administrators over there you should really go over there and look at how
[00:57:38] they've set up quotas and stuff it's one of the few places that i've seen uh quotas actually really
[00:57:42] effectively used normally quotas and stuff like that are not are not deployed uh to a production
[00:57:47] server because they slow things down and things like that but they've actually deployed a lot of
[00:57:52] the old school quotas and stuff that they're associated with unix and linux uh to great
[00:57:55] effect in order to protect the system it's really fascinating to just poke around over there and see
[00:58:00] how they've done that so that will be uh in the video of course i'm gonna keep that in there let
[00:58:06] me get back over here we're about done here so um uh i've gone through uh how you know where you
[00:58:14] would maybe put things the containers remotely hosted i'm going to mention the other big boys
[00:58:19] and again you can do your own research and your own try you are autodidacts when i do videos they
[00:58:24] are not gonna be really detailed videos until we need a really detailed video
[00:58:29] otherwise you're gonna be totally fine doing this on your own but a lot of
[00:58:33] times you don't know it exists so I just want to tell you that these things exist
[00:58:37] so you can go off and and and learn these things on your own and try them
[00:58:40] out and then make a video yourself about how your experience was so Pico CTF is
[00:58:45] the first one I'm gonna list because it's free and you can use it right away
[00:58:47] and it provides a shell by the way which you can then SSH into I won't do that
[00:58:53] right now but um you can actually just ssh and practice using that shell uh there is another
[00:58:58] ctf game called over the wire uh which provides a shell that you can't even edit so it's not worth
[00:59:04] listing here but it does also use the shell uh and um other shells have this feature let's see
[00:59:12] add an alias from the cli yep uh yeah yep yep bash rc will get it actually let me make a note
[00:59:19] uh picoctf if you know what uh bash rc is uh they've locked down bash rc so you have to you
[00:59:25] can provide a bash rc but you have to put it in bash underscore aliases instead and then you can
[00:59:30] use that so if you want a vim rc or a tmux rc or any of these things that are all separate topics
[00:59:35] uh you can do all those things over there digital ocean is hands down my favorite uh way to host
[00:59:42] uh systems and um i think i might even have one open right now um do i have one nope if i don't
[00:59:50] i'm just gonna let you do your own research if i had it open up there's one all right so here we go
[00:59:54] so um so we have that's fine that's gonna go away anyway this shows you my usage you can like
[01:00:02] in fact let me let me make a new project since i have it here so let's say you wanted to create a
[01:00:07] new droplet you click on create a um let's see i'm going to go over here new not a new project i
[01:00:14] don't want a new project i want to do manage droplets uh this is my favorite by far this is
[01:00:20] my favorite way to get a a new linux system and so i'm going to go back i'll actually go back to my
[01:00:26] own account you can also switch accounts so you can have a group to have an account and then you
[01:00:32] You can have an account that's just got its own here.
[01:00:36] It has domain name management.
[01:00:38] You can click on manage droplets.
[01:00:41] I can go ahead and create a new droplet.
[01:00:42] Check this out.
[01:00:43] Watch how fast this is.
[01:00:44] Click on create a droplet.
[01:00:45] And I mean, I have nothing to do with them.
[01:00:49] I'm not getting kickbacks or anything.
[01:00:51] There is a way, I think, to send the referral link that would give me credits.
[01:00:55] But somebody told me that the other day on stream.
[01:00:58] I wasn't aware.
[01:00:59] If there is, that would be nice.
[01:01:01] But here, as you can see, here's the different distros.
[01:01:03] You can go pick a distro.
[01:01:04] You can choose a starter plan.
[01:01:05] I would not do the $40.
[01:01:06] You can go all the way to $5 a month.
[01:01:08] You can add a volume if you want to have a hard drive that sticks around even if your
[01:01:13] droplet dies.
[01:01:14] You can pick it anywhere from all over the place.
[01:01:16] I'm trying to get you the fun part.
[01:01:18] Authentication, you can send SSH keys up.
[01:01:20] I already have an SSH key, which I'll set up.
[01:01:23] And then finalize it.
[01:01:25] You can actually add a whole bunch that are the same.
[01:01:28] give it a tag if you want um and give it a name so uh like delete me is the name and then we're
[01:01:37] going to click on career etsy no no backups create droplet uh and there it is watch how fast it makes
[01:01:44] it look at this to somebody from my generation this is this is downright miraculous i mean this
[01:01:50] is seriously miraculous. You see what I'm saying? I mean, right there. And I don't have my VPN
[01:01:59] running, so I'm not going to try to connect to it. But right now, as you can see, you instantly
[01:02:07] have one you can log into with your SSH keys and start using it right away. And you can use it from
[01:02:11] anywhere. The disadvantage to running a hosted-based system, actually, it's not that much
[01:02:16] harder. This interface, by the way, is so totally worth using DigitalOcean. We talked about WSL2
[01:02:22] already. So DigitalOcean is a way for you to get a system right away that's super easy.
[01:02:32] Linode is listed here. Linode is another provider that I am not particularly fond of. Linode has
[01:02:41] had, uh, uh, somebody's going to yell at me, but they've had a long history. Uh, 2013 was the last
[01:02:48] major one where they were, they were compromised in a way that the account information from their
[01:02:52] users was disclosed. Um, if I got that right, if I got that wrong, let me know, but let me just say
[01:02:57] this officially, uh, they've had security problems in the past. Um, and they continue to be a target
[01:03:03] of attack. And, uh, although I don't have any direct experience with them, uh, when it comes
[01:03:08] a hosting provider it's all about trust and uh you get billed you get billed per hour yep digital
[01:03:14] ocean yep uh you get you get billed per billed per hour you don't get you don't pay for the
[01:03:19] whole month at a time no uh uh you what i don't know um so no that's i actually i really seriously
[01:03:27] consider linode i tried to sign up for them uh they are billed per per month as far as i know
[01:03:32] at linode um and i i went ahead and added back to the list because i know a lot of people really
[01:03:36] love it i've had great experiences with it but i would never use it personally um i've had so much
[01:03:41] expected digital ocean proactively disables this is some people think this is a disadvantage
[01:03:46] digital ocean proactively disables your host if it gets compromised if it gets compromised and
[01:03:51] using any kind of denial of service attack they'll shut your host down and send you a notification
[01:03:55] uh and that can be catastrophic to some businesses and they hate that they hate hate hate that that's
[01:04:00] a thing uh amazon by the way doesn't do that as much as far from what i'm gathering i have had no
[01:04:06] experience with that. Uh, but I've had digital ocean nodes turned off because kids were setting
[01:04:11] them up and had stupid passwords and didn't use keys. And, and they, I like that digital ocean is
[01:04:16] on that stuff. Uh, and my impression is that, that, that they're not on that in some land on
[01:04:21] Amazon. I tell you what, if somebody launches a denial of service attack from your computer and
[01:04:25] doesn't throttle your bandwidth or something, your bill is going to go through the roof.
[01:04:29] And, and I would rather have somebody shut down at proactively detect a problem and shut down
[01:04:35] outbound traffic, then wind up with a $70 bill. And my experience with DigitalOcean and from what
[01:04:42] I'm reading about DigitalOcean is that that is far more of a thing with DigitalOcean,
[01:04:47] almost to a fault, right? That they'll shut it down without asking you than Linodeo or Amazon
[01:04:53] or Azure or Google. These ones, you know, Amazon, Azure and Google in particular expect you to know
[01:04:59] what you're doing and do your own auditing and stuff. And I have heard of people having massive
[01:05:04] amazon bills uh because they just let you do whatever you know they don't really particularly
[01:05:09] audit your stuff i think they actually added a service that allows auditing so somebody correct
[01:05:13] me if i'm wrong but i think that amazon has actually added a a monitored option that that
[01:05:19] kind of proactively protects that protects you from that but that one of the biggest dangers of
[01:05:23] being hacked in this world is not so much they're going to get your stuff that is the thing right
[01:05:27] but that somebody's going to use your computer against your will and you're going to get a huge
[01:05:31] bill uh they're going to do some bitcoin mining over there or something like that so if you pick
[01:05:35] one of these hosting providers uh just be sure that you're ready to do your own um security
[01:05:42] auditing uh and that you you you um have got backup i got a huge amazon azure bill they were
[01:05:49] kind enough to reimburse it lambda became popular because of the bills yeah and so the stuff that
[01:05:54] i'm telling you is just kind of you know the full disclosure stuff just be aware of this if you're
[01:05:59] you're going to host a thing on the internet uh and you're putting it on the internet you could
[01:06:04] be hacked and you could inadvertently cause something to run that that causes you to have
[01:06:09] a very high bill uh although i've never had that on digital ocean ever uh and amazon amazon gets
[01:06:17] annoying because even if you've going got one system and it's not doing anything i'll still
[01:06:21] charge you 50 bucks a month i finally pay that's like we're going to turn you off and they said it
[01:06:26] like for months and because I had one little thing it was disabled forever and
[01:06:30] they finally paid my $6 bill it was no big deal so just be aware that you're
[01:06:35] doing your own auditing and the system is on the internet and that's a big deal
[01:06:39] you really need to be okay with it the reason I listed Pico CTF is because you
[01:06:44] kind of get the best of both worlds first of all you get a server for free
[01:06:48] as long as you're playing Pico CTF stuff and you want to try out your
[01:06:50] terminal and learn it but you also have you know the Carnegie Mellon team behind
[01:06:54] that's backing you up and protecting the system uh there are a couple of things about pico ctf
[01:06:58] that i want to say very and this is the last thing i'm going to say about hosting and we'll
[01:07:02] probably about be wrapping up the video at this point but the there's something that's really
[01:07:07] important when you start to use a remote host and it's particularly a remote host that has shared
[01:07:13] users okay uh when you're using a remote host with shared users you are giving up your ip
[01:07:21] information. Okay. So when you give up your IP information, which I have done so many times on
[01:07:28] the stream, I can't even count. You're putting yourself at risk. And so you need to be prepared
[01:07:36] for that risk. I'm probably more prepared than most for that risk of what would happen if you
[01:07:42] give up. It's called doxing your IP. But if you dox your IP, just know that you will be a target.
[01:07:49] you're already a target uh this is a really uh sort of disturbing thing the first time i showed
[01:07:54] this to somebody and i will make a video about this but we'll go in and just just to give you
[01:07:59] if you guys want to do this it's kind of fun we'll go in you make a digital ocean account like that
[01:08:03] one i just created right and then turn on your logs like go tell your logs in real time watch
[01:08:10] your logs watch the failed ssh login attempts on your logs watch the the port scans watch all of
[01:08:16] the stuff and just capture all that stuff and watch it in real time and you'll probably get
[01:08:20] maybe in in 10 minutes you'll probably get at least 10 maybe 20 uh failed ssh login attempts
[01:08:28] that's how much uh and i'm going to say something else is controversial but it's a fact
[01:08:34] most of the failed connection attempts are coming from chinese ips and that is yep there it comes
[01:08:40] uh you guessed it lakshin uh almost all of the failed uh little robot scanning your stuff
[01:08:45] instantly yep and if you look at where the ips are coming now whether or not the ips are actually
[01:08:51] chinese people attacking uh i don't know or whether there are hackers that are going from there
[01:08:56] uh but uh the only way you can truly grasp this is what i'm describing is to you so you know what
[01:09:01] you're getting into the 10 cent cloud you betcha yep and uh and when you watch it in real time
[01:09:08] When you watch the number of failed login attempts and scans in real time, you realize that it's beyond the Wild West out there.
[01:09:16] If you turn a system on on the Internet, you better be damn ready to take on that responsibility because you will be hacked.
[01:09:25] It's just a matter of time.
[01:09:26] You will be hacked and you need to do things that help you to monitor your system for when it is attacked and to prevent yourself from being attacked because it's just a matter of time.
[01:09:37] and so i i'm trying to tell you that to scare you but i do want to i at least want to put a
[01:09:42] healthy amount of respect for the decision to to to use a hosted system you saw how easy it was for
[01:09:48] me to turn on a digital ocean guess what systems are getting hacked the most if i had so i've had
[01:09:54] a dollar for every form entry that i've read on digital ocean by some kid who wanted to get his
[01:09:58] minecraft server working and all of a sudden he's been shut down because why because he's being used
[01:10:02] to ddos you know netscape or net netflix or somebody um because what happens is they're
[01:10:08] counting it's things like digital ocean are so easy it's so easy to put a computer on the internet
[01:10:13] now that that they're not being managed and so hackers are just loving it particularly chinese
[01:10:19] hackers and so they're getting on there and they're doing whatever they want uh so there's
[01:10:24] there's something you need to know don't give up your ip if you're going to take on a cloud server
[01:10:28] be safe about it. If you use Pico CTF, please, please use a VPN. And if you don't know what that
[01:10:35] means, go watch a video about it. Okay. You can watch it for me or anybody else. Say, I want to
[01:10:41] use a free VPN. How do I do it? If you don't know how to use a free VPN, ProtonVPN is the one I use
[01:10:49] and recommend. What a VPN does is you're using a terminal, so you don't need a lot of high
[01:10:54] performance stuff, which is why I don't use a VPN on my stream. It gets in trouble. It doesn't get
[01:10:58] me in trouble, but it kind of slows and messes with the stream. Actually, I found out just FYI,
[01:11:04] I found out that when I stream while I'm on a VPN, it locks my bit rate. Yeah. So if I stream
[01:11:12] using a VPN, it automatically locks me to 1080p or to whatever my settings are. It doesn't allow
[01:11:20] any transcoding ever. I don't know why that is. It's just, that's my observation is that Twitch
[01:11:26] requires it because of your VPN. Yep. It was because of my VPN election. Yep. I'm almost
[01:11:32] positive that was true. That was a consistent thing every time I did it. We'll know that you're
[01:11:37] browsing, what you're browsing. Yeah. The VPN provider does know what you're browsing. That's
[01:11:42] fine. If you're okay with that, that's always the disadvantage. If you're a streamer though,
[01:11:47] you know, just know that. So if you use Pico CTF and you log in from the command line shell,
[01:11:52] your IP is visible to all 41,000 people on that system. So just know that if you're going to do
[01:11:59] that, you might want to use the web browser because that IP is not your personal IP. It's
[01:12:04] an IP of whatever it is they use to connect their web browser to it. So that's been a lot of
[01:12:10] information. I'm going to wrap it up here at two. And a lot of stuff, I already talked about Linux
[01:12:15] from scratch if you want to build your own uh so let's let's just talk about what we talked about
[01:12:20] and give it back a recap again um so well there are many ways to get linux uh then and each of
[01:12:28] these uh is will be faster depending on your needs uh you can get you can buy a computer that's got
[01:12:34] linux on it uh namely a raspberry pi which i recommend everybody should get no matter what
[01:12:39] because they're just so much fun uh and you know you can play with those immediately not to worry
[01:12:44] about breaking anything or anyone and you can get you can get the board itself for 30 bucks but if
[01:12:50] you get something like the cannakit which is what I bought a lot here you get the case it costs you
[01:12:55] about 80 bucks for a case and a heatsink and a power supply and blah blah blah raspberry pi so
[01:13:01] probably the easiest if you want to actually get a full-blown computer that has Linux you can
[01:13:05] buy one from system 76 purism lenovo or a dell if you want to replace the hardware on a new or an
[01:13:13] old operating system you can download a linux distro put it on a usb stick by flashing it using
[01:13:19] balena etcher uh the boot from that usb stick so your computer thinks that's the hard drive
[01:13:24] and not the one in your computer and then install click on install and install onto the hardware
[01:13:29] it'll kick it all off and override it uh and then you can also attempt to dual boot even though we
[01:13:35] recommend against this where you kind of scooch your your operating system over a bit make room
[01:13:40] for Linux and put it next to the other thing. Or you add another hard drive to your computer and put
[01:13:45] the Linux on that one. And then when you boot, you can just pick which one do you want. Live
[01:13:50] hosting, local hosting means that you're running Linux or any operating system inside of another
[01:13:57] host operating system. And the virtual machines that are most popular right now for Windows is
[01:14:02] WSL2, which comes with it. So now you know what to search for. How do I get it? Next, you have
[01:14:07] VirtualBox. Then we have VMware, which is a much more expensive but more robust offering.
[01:14:16] And then you can try containers with Docker, although they don't play well with Windows.
[01:14:23] That's not something I would recommend to most beginners, but it is
[01:14:27] something you can definitely try if you just want to use something from the command line.
[01:14:32] Remotely remote hosting. So let me go back. So my recommendation for locally hosting your own
[01:14:39] virtual machine, if you're on Windows machine, is use WSL2. Hands down, my biggest recommendation.
[01:14:44] If you have a Mac, I recommend you do VirtualBox with PopOS, Linux Mint, Endeavor OS, and if you
[01:14:52] insist, Monjaro. Those are the ones I suggest you download and try. And if you don't want to do any
[01:14:59] of that and you don't want to mess with anything and just pay to have a terminal someplace else
[01:15:03] you can use picoctf as long as you're playing the game and you can go to picoctf.com or org
[01:15:10] whatever it is you can fire up you saw me fire up a digital ocean system in like 60 seconds
[01:15:15] linode amazon azure or google these are all things amazon's not too bad either
[01:15:20] if you do any of the remotely hosted system options just remember you're signing up for
[01:15:26] all that is included with managing your security for a highly, highly public system. In fact,
[01:15:33] DigitalOcean is well known to be scanned by their IP range, the IP of numbers by China and others
[01:15:40] to hack it. So if you do that, be ready to protect it. And you might not be ready if you're a
[01:15:46] beginner. So I don't recommend remote hosting. In fact, if you're an absolute beginner and you're
[01:15:52] totally terrified and don't want to do, the easiest thing to do is just buy a Raspberry Pi
[01:15:55] play with it i mean that's that's the easiest thing nobody in your household is affected by it
[01:16:00] you know you can either it's just total bliss you can do whatever you want to you can even
[01:16:04] drop it in the trash no one's going to care right um the next pot the next easiest thing for you to
[01:16:10] do is to locally host with a virtual box or wsl2 and put those things on your computer and try them
[01:16:17] all out and then when you're ready uh then what you can do is you can put it um you can actually
[01:16:23] replace your hardware and go get an old computer or a new one for 200 bucks at walmart or whatever
[01:16:28] and and put linux on that and then use that going forward so hopefully this is giving you a roadmap
[01:16:34] i realize you've been staring at text and me talking the whole time
[01:16:37] but that's what this is uh this is pure knowledge um and i expect you to go out and you know do the
[01:16:46] research additionally watch more youtube videos from other people uh make decisions based on your
[01:16:51] own way, you know, they're your best distro. I will do another video on what distro I think
[01:16:58] are the best. In fact, I'm going to make that video probably today or tomorrow because I feel
[01:17:02] like I need to combat some of the counter advice to what I would advise. I will just close by
[01:17:08] saying I think Manjaro is the single worst operating system a beginner could pick. And
[01:17:13] it's very commonly recommended as the best first operating system. And I strongly and vehemently
[01:17:19] disagree with that for lots of objective reasons. And so I'm just going to say that as kind of a
[01:17:25] leader into the next video you're going to get from me. Pick anything but that. Pick a Debian
[01:17:32] based system because that's what you're mostly because that's what you're most likely to encounter
[01:17:36] in the wild and or for any paid job. You're not going to encounter Arch for any kind of Linux
[01:17:43] certification, or anything you might do to actually use Linux to make money. Arch is not
[01:17:50] a host operating system for any server ever, which is why I don't recommend it. I think you should
[01:17:57] pick a distro that's more likely to be the same sort of thing that you would use to host a server
[01:18:03] in the cloud. As you saw, Arch was not an option. A lot of people recommend Manjaro for their own
[01:18:08] personal first desktop distribution. My problem is, is that not a single person who recommends
[01:18:13] Manjaro can back up that recommendation with facts. And, and I'm going to challenge all y'all
[01:18:19] on that. So, um, uh, don't use Arch as a stream server for Twitch as Chris. Yeah. Yeah. So it's
[01:18:26] what I'm trying to say guys. Okay. So you have to pick your right distro. The distro war,
[01:18:32] which this is quickly devolving into is another conversation, but this is mostly for beginners.
[01:18:37] so i'm going to warn you beginners right now if you want the least problems pick wsl on windows
[01:18:43] or pick um uh pick pop os or linux mint or possibly endeavor os uh as a beginner as a
[01:18:52] beginner and then if you don't like that you can put arch on there in fact if you want to put march
[01:18:56] look if you want to put arch or manjaro or march vanilla even on a on a virtual box machine
[01:19:01] awesome guess what you can have both of them on there at the same time you can try it out and see
[01:19:06] why you like it and why you don't like this and why you don't like this uh so and so let's do that
[01:19:12] okay uh yeah i i do i i absolutely hate manjaro so chris gives me a hard time about that all the
[01:19:20] time and that's fine uh you know actually it's funny because chris's video uh chris's awesome
[01:19:25] video about manjaro yeah it's such i think it's one of his best videos i haven't seen a lot of
[01:19:29] but he actually says it finally happened see most of most of the manjaro users out there are are
[01:19:38] people that come from the linux background uh they're not beginners uh and most of the manjaro
[01:19:47] beginners who had problems don't dare to tell anybody they had problems and i've i work with
[01:19:52] beginners so i've seen a lot of beginners who have problems with manjaro like major problems
[01:19:58] like bricking their computer problems because they clicked on the graphic to upgrade their
[01:20:02] computer i had no less than 10 people brick their machines doing that so uh so i'm i'm not i'm not
[01:20:10] saying i'm look you know that's you know i anyway time for me to finish this video obviously because
[01:20:16] i'm i'm declining into random banter uh so it's been great for it to have you guys uh i am going
[01:20:23] to sign off for a bit. Actually, I'm probably going to still be on the stream for another couple
[01:20:29] hours. I may even do the distro conversation next. And again, my stuff is not going to be
[01:20:37] really pretty. It's going to be mostly me talking and writing. But if you want to stick around for
[01:20:41] that, I'll do that next. I'm going to go ahead and put a mark in this one. Take care. See everybody.
