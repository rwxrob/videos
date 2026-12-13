# Why don't you use Arch Linux? Great for Learning, Bad Pick for Most Beginners

From 2022. I may have changed my mind on some of this.

Explains why Arch Linux is not a daily choice, while noting its value for learning low-level Linux and building containers, and why it is a poor starting point for most beginners. Compares it with Ubuntu Server and Red Hat in terms of job relevance, and covers a Manjaro update that broke a computer lab, Linux Mint for desktops, Arch community behavior and the AUR.

Because I value my time and Arch has nothing I want or need. Why does anyone use Arch? By the way, I have used Arch for building my own security/pentesting container. Arch is better than Gentoo for such things because it doesn't require compilation. Arch is horrible for beginners because they feel small because they can't get it to work. Arch is great if you want to truly learn Linux. Arch reminds me of all Linux in the 90s. Combined with Linux From Scratch (LFS), Arch can give you a solid understanding of low-level Linux. Please stop telling beginners to use Arch without understanding their needs first.

Arch Linux community is unfortunately full of a lot of "those guys" who talk down to everyone even though they really don't know shit.

In short, Arch can be very helpful to learn about Linux, but is generally a bad pick for beginners. Manjaro is especially bad having bricked my computer lab just by students clicking on the "update" button.

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Why not use Arch Linux
1:12 Where Arch helps and where it hurts
2:53 Job skills and Ubuntu Server
6:06 Netplan, cloud-init, the AUR and Red Hat
8:51 Stop pushing Arch on beginners
10:05 Manjaro lab failure and Linux Mint
12:16 Arch community attitudes
13:41 AUR strengths and final verdict

`#archlinux #linux #linuxforbeginners #ubuntuserver #manjaro #linuxmint #aur`

## Category

Science & Technology

## Transcription

[00:00:00] so i have to answer this question i i've answered this question like hundreds of times at this point
[00:00:04] over the last three years streaming but i'm just going to answer it again why don't you use arch
[00:00:08] because i value my time uh and you know arch has nothing i need it really doesn't and i asked i
[00:00:15] always i turn this around and i ask and say like why do you use arch why does anyone use arch
[00:00:22] and you could ask the same question why does anyone use linux right or why does anyone use
[00:00:28] use Linux on the desktop and lots of other things like that. People do it because they're
[00:00:31] hobbyists. They really like Linux. They want to push it forward. And I did in my 20s. I was
[00:00:35] obsessed. The only thing I ever put, I forced my entire family to use Linux. I'm not kidding.
[00:00:39] During the Strong Bad era, I don't know if you remember Strong Bad, but yeah, all my young kids
[00:00:44] and young, you know, young, whatever, they all had to use Linux. I forced everybody in my house
[00:00:50] to use Linux. I was like, no, we are not going to have any Windows in here. I'm just going to be
[00:00:53] Linux and blah, blah, blah. And I've grown up. I've gotten wiser. It's like, use the right tool
[00:00:56] for the job. Nobody's going to die if you're playing
[00:00:58] a game on Windows.
[00:00:59] Okay, so, yeah, I mean, I was much more
[00:01:02] and it might have been a time when I might
[00:01:04] have used Arch before.
[00:01:05] To be fair, I have used Arch, right?
[00:01:12] By the way,
[00:01:15] I have used Arch
[00:01:17] for building my own
[00:01:24] security container
[00:01:25] pen testing container. So Arch is really great. Arch is better than Gen 2 for such things because
[00:01:37] it doesn't require compilation. So, you know, Arch is also, Arch is horrible for beginners
[00:01:48] because they feel small, because they can't get it to work.
[00:01:56] Arch is great if you want to learn Linux, if you want to truly learn Linux,
[00:02:06] because you have to do it the old way.
[00:02:09] In fact, Arch reminds me of all Linux in the 90s.
[00:02:17] I mean, in the 90s, we had to go through and had to do all that stuff.
[00:02:19] Yeah, LFS and Arch to learn Linux.
[00:02:21] That's right.
[00:02:22] So if you're doing like, yeah, combined with LFS, Linux from scratch.
[00:02:29] Oops.
[00:02:34] LFS.
[00:02:36] Arch can give you a solid understanding of low-level Linux, right?
[00:02:46] But that's not, you don't want to start there.
[00:02:47] Or I don't know, maybe you do.
[00:02:49] You know, I don't.
[00:02:53] I don't.
[00:02:56] And I work with beginners a lot.
[00:02:57] And I'm like, okay, again, my priority for a beginner
[00:02:59] is becoming productive as fast as possible
[00:03:02] and learning things that can get you a job.
[00:03:04] March has never gotten anybody a job ever.
[00:03:09] You're going to send me hate mail now?
[00:03:12] You're going to write hateful comments?
[00:03:14] got a job just because i knew large okay i'm going to challenge you if if any of you out there watching
[00:03:20] this right now have got a job specifically because you knew arch linux not linux arch linux if you
[00:03:28] got a job because the job required you to know arch linux i want to hear from you and i mean it
[00:03:34] very sincerely i'm not going to attack you i really want to hear from you because i have never
[00:03:38] in my life heard of any job that requires linux however i have heard of tons of jobs that require
[00:03:45] red hat susie and of course ubuntu server not ubuntu desktop ubuntu server okay so so
[00:03:56] as i've said before my modus operandi the thing that drives me is helping people learn empowering
[00:04:04] skills that will also translate into employment and and some of that stuff is not if you're a
[00:04:12] hobbyist fantastic if you're a hobbyist go knock yourself out go make a new kernel go go invent
[00:04:17] your own new version of linux go make your own distro that's how sidero and talos got started
[00:04:21] right they were experimenting with lfs and they were playing around with linux at the lowest level
[00:04:25] and they were making a new world and stuff and if you're gonna by the way if you're is this
[00:04:30] anything with rust right if you're gonna if you're gonna miss around with the kernel and you wanna
[00:04:33] You want to see how more efficient it is to develop drivers, not kernel, instead of drivers,
[00:04:38] in Rust and stuff versus, see, go for it. Go for it. This is a wonderful exploratory
[00:04:43] thing, and you should do it, and I encourage you to do it. But if your priority is on learning the
[00:04:50] minimum skills necessary to get a job and keep a job in the enterprise or organizations or anywhere,
[00:04:55] then you really need to learn Ubuntu server first, hands down. Pretty much every container,
[00:05:01] every Linux container is Ubuntu server, Alpine, some of them are BusyBox. And I've never ever
[00:05:07] used a, I've never even seen a Red Hat container distribution, although Podman does have a lot of
[00:05:15] those. So that would probably be the one to use. But generally speaking in the cloud native world,
[00:05:19] most, look, these are generalizations, I'm going to get yelled at, but generally speaking,
[00:05:24] the containers are an Ubuntu server, lightweight Ubuntu server, almost always, and cloud as well.
[00:05:30] and i mean i mean and and the host systems the host virtual machines are red hat the red hat susie
[00:05:36] azure uh common containers now i think i think red hat is increasing in popularity containers
[00:05:43] with all the work they've been doing with podman and i'm i've changed my tune on podman a lot i
[00:05:46] really like it especially podman desktop which doesn't require you to pay like docker desktop
[00:05:51] does uh if you're an enterprise that is and so i think there's i think red hat red hat is still
[00:05:56] making as it's always done a lot of movement in the container space but but but it's just so much
[00:06:01] easier my clusters over here it's so much easier to install and manage ubuntu servers and i i hate
[00:06:08] snap i absolutely hate it i absolutely hate it doesn't matter ubuntu server especially netplan
[00:06:13] and people hate it people linux truest they hate netplan i love netplan i absolutely love netplan
[00:06:20] and i i love ubuntu in general more than red hat lately i tried rocky and all of them
[00:06:25] and and i just couldn't get over the installer is just so bad i mean ubuntu's got they they
[00:06:31] pretty much invented cloud in it which is you know vm initialization so i mean cloud in it is the way
[00:06:38] to go i mean it's it that's what all the major providers use uh this is changing a little bit
[00:06:43] with firecracker and amazon and micro vms and all that stuff which is a different topic together
[00:06:48] but but i think um you know in all that conversation over the last five minutes
[00:06:53] there was no mention of arch and the reason is because it's not there there
[00:06:57] so that's that's what i think of arch i think arch is irrelevant i think the aur the most
[00:07:05] compelling interesting thing about arch is the aur um and i actually i actually have some of the
[00:07:10] other stuff here i need to pull in just give me a second here so uh zet aur i did i did some uh
[00:07:18] Oh, God. What's going on here? It's not happy. It's trying to find some stuff. It's not happy. Zet AUR. Let me see if I can grip AUR. I think I have some AUR stuff. Nope. Those are all restaurant stuff. I could have swore I had some AUR stuff.
[00:07:41] nope nope i don't art slender contains bugs requires privilege oh yeah that's another thing
[00:07:47] i don't even want to go there so um that's it that's it that's it that's why i don't use it
[00:07:53] uh glad it's deprecated in the red hat sphere of course it is it's a direct competitor
[00:07:58] of course they do they use their own thing because they they do everything themselves
[00:08:03] lest i bring up system d yeah red hat red hat red hat the hubris at red hat is like
[00:08:10] totally unjustified and somewhat annoying because but that's a different topic that is a different
[00:08:18] topic uh cloud init kicks ass and i plan on using it for a very long time uh mostly because that's
[00:08:24] what the industry is using they're not using red hat sphere nope show me one big company that's
[00:08:28] using it one because yeah they are not using it they're using open shift there's a lot of people
[00:08:36] that are using openshift oh my god openshift is like the default in most enterprises as far as i
[00:08:40] can see uh but yeah clouded it when it comes to like container initialization is like kick butt
[00:08:46] it's really good and i really like it my opinion might change tomorrow but arch isn't there arch
[00:08:51] is irrelevant if you want to play around with it as a hobbyist that's fine just can i ask you for
[00:08:55] one one one special favor please don't tell beginners to start with arch okay that's all
[00:09:02] all I'm going to ask. Or if you're going to do it, make sure you understand what the beginner wants.
[00:09:07] The beginner just wants a job, but they just want to use Linux for the first time. And you send them
[00:09:11] down the arch path, you might end up causing them to get a bad taste in their mouth about Linux in
[00:09:16] general. And then they'll never use it again. And that does annoy me. That annoys me because I deal
[00:09:21] with beginners all the time. And I have dealt with not very many, but I've dealt with beginners who
[00:09:25] have got a bad taste in their mouth because coding was too hard or because of this or that, or because
[00:09:29] linux was too hard and they left it and said no i don't ever want to do it again and they they had
[00:09:33] this really really bad first impression because they were recommended the wrong thing and so to
[00:09:37] me that matters that matters i spent a lot of time with beginners and so uh please stop telling
[00:09:42] beginners uh uh to use uh arch uh without understanding their needs first and and by the
[00:09:51] way if you if you're like a computer nerd here who's got lots of experience doing all kinds of
[00:09:55] operating system installations and stuff, and you're like, I want to understand what's going on
[00:09:59] underneath all of that, then that might be the way to go. That may be the thing to do, right?
[00:10:05] All right. So that's the end of that Arch video. I'm going to get hate because Arch users tend to
[00:10:11] be really annoying. And just for the record, I did try to put Manjaro in my computer lab,
[00:10:17] and it completely bricked everything. Everything. And my entire lab, and I had to almost cancel
[00:10:24] classes that day uh because manjaro and it was because manjaro installation was broken and the
[00:10:32] entire manjaro community erupted uh all the beginner community erupted and said oh my god oh
[00:10:37] my god i can't do anything and my computer's bricked and they and and the arch users you know
[00:10:41] what they said the arch users came up and they said well serves you right you shouldn't have done
[00:10:45] that you shouldn't done the graphic install no one does that dummy that's what he said to me and
[00:10:48] everybody else and i'm like look you're the one who sold us on this easy gooey install thing from
[00:10:53] Manjaro, you sold us on this idea and we all bought into it. And I literally bought into it
[00:10:59] because I literally had kids crying because they were bringing their laptops in after clicking on
[00:11:03] the update thing as diligent little coders. And they ended up coming in and they thought they
[00:11:07] broke their computer. And the people in Manjaro, the users of Manjaro and the Manjaro company
[00:11:12] itself, I will never recommend Manjaro again after this. The Manjaro company itself came out
[00:11:17] on Twitter, tried to push down all the criticisms and everything like that and say how awesome they
[00:11:23] were and and they basically told all these beginners that they were stupid for doing for
[00:11:28] clicking on the install button the reason i picked monjaro for my beginners was because it was it had
[00:11:34] a friendlier beginner interface if i knew they were going to use arch i would have treated them
[00:11:38] like arch users i would have given them linux mint which has never once failed me linux mint
[00:11:42] linux mint has never ever failed me oh you had monjaro's worse than arch i have never ever had
[00:11:51] failure with Linux Mint. I've never had a student have a failure with Linux Mint. Hundreds and
[00:11:55] hundreds of people have used it on the desktop without a problem ever. Pop! OS has failed me
[00:11:59] massively many, many times. Not Mint. If you're going to do the desktop, do Linux Mint. Linux Mint,
[00:12:06] hands down. Kali Linux has never really let me down, but I've never put it really as a serious
[00:12:10] mainstream desktop, so it's been a VM, which is probably where you want it. And so that's my
[00:12:16] take on that but but so i did have to tell you that the thing about majara because because the
[00:12:21] mostly to illustrate that the arch linux community is full of idiots and assholes and i hate that
[00:12:27] arch linux community uh is unfortunately uh full of a lot of those guys uh who talk down to
[00:12:39] everyone, even though they really don't know shit. There's jokes in the industry about these types
[00:12:51] of people, right? And I guarantee you, there's going to be at least one of these Arch user
[00:12:55] people who didn't watch the end of this video. They didn't go all the way to the end. I promise
[00:12:59] you, watch this. Let's see how long it takes, okay? Let's see how long it takes for an Arch
[00:13:03] Linux community user to talk all kinds of shit in the comments section of this YouTube video
[00:13:08] without even watching the whole video because that's how they are and and if you've been around
[00:13:14] the blog long enough you know how to spot and basically smell these types of engineers and you
[00:13:19] just want to walk the other way if they're on your team quit and get a new job or do whatever
[00:13:26] it takes to not work with them nobody wants to work with these people nobody wants to wear i use
[00:13:30] by the way oh great we're going to lunch yeah i got another install here to do i mean there's a
[00:13:35] whole, there's a whole joke series about that. And so, you know, you can do that. It's, it's
[00:13:41] unfortunate because Arch gets a really bad name because of these people. In fact, it's kind of a
[00:13:45] meme at this point. Uh, when in fact, there are many good things in Arch, like the whole AUR,
[00:13:51] the whole democratization, you know, so you don't have to go through, you know, you don't have to
[00:13:55] be blessed. Although being blessed does keep you safer a lot of times, you know, but you can go
[00:13:59] through the AUR, which is the wild west, you know, or you can use a Peru, which I found out about,
[00:14:03] which is kind of a safer AUR.
[00:14:05] I mean, that kind of thing is powerful.
[00:14:08] And it's a free exchange.
[00:14:10] And there's a lot of innovation happening on Arch,
[00:14:13] on the Arch front, because people can go,
[00:14:15] the Arch is generally more up-to-date than Ubuntu,
[00:14:17] which can be less dangerous and more dangerous.
[00:14:19] It just depends on your parameters.
[00:14:21] And it's a great way to learn Linux, bottom line.
[00:14:24] So those are all the reasons that I would use Arch,
[00:14:27] but I don't, because I don't need to do any of that.
[00:14:29] I don't, I don't need to do any of that.
[00:14:31] I need to be productive.
[00:14:33] I'm not hacking the kernel, right?
[00:14:36] Like other great streamers and YouTubers.
[00:14:38] I'm trying to get shit done that doesn't have anything to do with it.
[00:14:41] I just want my operating system to work.
[00:14:43] And that's what I do.
[00:14:45] All right, enough of that.
[00:14:47] Try it if you want.
