# How Do I Get a Linux Terminal?

Walks through ways to get a Linux terminal: using an existing Linux system, REPL.it, Git Bash, WSL2, a bootable USB drive, Docker containers, a virtual machine, or a bare metal install, and notes that the Mac terminal is not a Linux terminal. Compares speed, difficulty and drawbacks, warns against dual booting, explains why VS Code alone does not provide a Linux terminal, and ends with recommendations and some comments on distributions.

Getting access to a Linux terminal can be as easy as going to a web site, or as complicated as installing Linux only an old or new computer. Pick the method that works for you. Just do not dual boot (you have been warned).  

1.  Just Open It (Linux, Mac)
2.  REPL.it (All)
3.  Git-Bash (Windows)
4.  WSL2 (Windows)
5.  USB Thumb Drive Live Boot (All)
6.  Docker Container (All)
7.  Install Linux as a Virtual Machine
8.  Install Linux on Bare Metal Hardware

Note: VSCode does not provide a Linux terminal by itself.

Chapters:
0:00 Using an existing Linux or Mac terminal
1:14 REPL.it in the browser and its limits
4:34 Git Bash on Windows
7:01 WSL2 on Windows
9:53 Booting Linux from a USB drive
12:55 Linux in Docker containers
16:02 Virtual machines with VirtualBox or VMware
19:23 Installing Linux on old bare metal hardware
21:04 Why you should not dual boot
23:13 VS Code does not include Linux
24:28 Which method to choose
25:49 Distro advice and chat comments

`#linux #terminal #bash #wsl2 #gitbash #docker #virtualbox #linuxforbeginners`

## Category

Education

## Transcription

[00:00:00] Yeah, I have to write it down. Good evening. We are going to tell you how to get a Linux
[00:00:06] terminal as fast as possible, actually, depending on how fast you want it. So this is it. Just
[00:00:17] open it. If you have a Linux box already, because you bought one from System76 or Purism,
[00:00:27] what is it I think the name or you just making great jokes in the chat I can't read them right
[00:00:35] now you know if you have Linux you might have Linux already and you can just use it chances
[00:00:43] are you don't however if you have a Mac you have a terminal however it is not a Linux terminal it
[00:00:51] is a it's not even a bash terminal anymore it's now a z shell terminal which is not the default
[00:00:57] on every Linux system on planet Earth.
[00:00:59] So it's not the same thing.
[00:01:01] You can make it appear to be the same thing
[00:01:04] by installing all of those things
[00:01:05] if you have a Mac terminal.
[00:01:06] And you can look into how to do that.
[00:01:09] This is just an overview of what to do.
[00:01:11] Each one of these methods we'll go through as well.
[00:01:13] We'll do a video about that.
[00:01:14] So number one, REPLIT.
[00:01:17] So every single one of you can go out
[00:01:20] to Omjot's amazing website that he made.
[00:01:23] This is a guy who got famous by making code.org pieces of it, the Python stuff, container system.
[00:01:31] And then he went on to do great things on the Webback team for Facebook and then on the React team.
[00:01:40] And then he split off and started his own company called REPL.IT, which is now REPL.com.
[00:01:44] And what else?
[00:01:47] He said to himself and his friends, and Amjad's a great guy.
[00:01:53] I've had some exchanges actually consider working there at one point and but now they're you know a
[00:01:59] big big deal they have you know lots of employees that are funded they have venture capital they
[00:02:07] went through Y Combinator and all that jazz so Replit and we're not going to go through it in
[00:02:13] detail but I wanted to show you this one you can go to Replit you can get your account and you can
[00:02:17] Click on new REPL, and you can go to bash, create REPL, and you got your REPL right there,
[00:02:32] booting your thing, Echo World.
[00:02:35] So this is also where you can do shell scripting.
[00:02:38] I kind of like that they use POSIX shell and not bash, even though this is bash.
[00:02:42] It's a bash shell.
[00:02:44] It's kind of weird.
[00:02:44] And they run bash on the console over here.
[00:02:46] So you can actually write bash code over here, lspwd, you know, shmain.sh, you got your terminal.
[00:02:54] Okay, so that is hands down the fastest way for you to get a bash shell running.
[00:02:59] And you can actually embed your shell scripts and your repls inside of other gists and medium blogs or whatever you want to do.
[00:03:07] I'm not a fan of medium, but, you know, you can do that.
[00:03:10] So this is the fastest way to get it if you don't already have it on your computer.
[00:03:16] And that's pretty awesome.
[00:03:18] I mean, all things considered, that's pretty awesome.
[00:03:20] Any questions about that?
[00:03:22] No?
[00:03:22] Okay.
[00:03:23] It also has another 60 or 70 other languages if you want to try out those languages.
[00:03:27] That's why I highly recommend you take a look at it.
[00:03:30] If you're an educator, a little caveat here, if you're an educator and you think that you're
[00:03:36] going to take your class of 40 people and have them all get on Replit because there's
[00:03:40] this great thing and they can do it on their Chromebooks, that is the reason Replit was
[00:03:43] created.
[00:03:44] Omjats told me that directly, but make sure you have enough bandwidth at your school.
[00:03:50] I tried this and crashed and burned the first week and had to redo it all and have the kids
[00:03:56] install something else so it could work because we could not do it with Replit.
[00:04:01] It was just not working.
[00:04:03] It requires a really, really active, fast, snappy internet connection.
[00:04:09] But it's available for everybody and you can do it on a Chromebook.
[00:04:12] hell, you can do it on an iPad. You can use Replen on an iPad, and people do a lot.
[00:04:17] Some people have really horrible experiences as some are reporting,
[00:04:22] so, and it does have random problems, and that's the reason that I fundamentally do not recommend
[00:04:30] that. These are, I'm telling you the ways, and I'll tell you the way that I recommend
[00:04:34] as we get on to this. So, number two, and this is for Windows. If you have Windows,
[00:04:41] The fastest way to get a bash shell and the easiest to do is to just install git bash.
[00:04:50] And this has been, this was the standard way to do this for, was it get scm.org?
[00:04:57] Get scm.org, there it is, get scm.com. Okay, so get scm.com, go out here, click on download,
[00:05:06] it'll say download for windows uh you can get you can you can download the windows version and
[00:05:13] and what this is is this is a bash interactive shell uh that was created for git the source
[00:05:20] management utility uh that is fully functional and is a full bash version so you can use that
[00:05:26] for bash now it is it doesn't turn your windows computer into linux uh that's something else that
[00:05:33] we're going to talk about next but it it makes your windows computer act like linux when you run it
[00:05:39] so this is still the fastest way to get it you click on an msi installer it downloads you double
[00:05:47] click on the installation you accept all the defaults boom you have bash and it's on your
[00:05:52] own computer it'll work in the pub or in the airport when you don't have wi-fi that's fast
[00:05:57] and easy to do and it will get you a Linux bash terminal experience it's not Linux but it's using
[00:06:05] the Linux terminal this technically is Linux even though you're running it through a web browser
[00:06:09] right all right then the third way any comments on that just figured out oh gosh
[00:06:18] is Git Bash available at the Windows Store I wasn't aware of that that's something to look
[00:06:26] into the warning is be sure to check off your chosen lined endings uh not linux directly yeah
[00:06:37] use the git related stuff yeah when you go through installing it we're going to do that we're going
[00:06:41] to install all of these things okay so we're not going to get into the details of that but there
[00:06:45] are some gotchas with git bash that relate to being on windows um kind of like crossing the
[00:06:51] streams in Ghostbusters by putting Bash on Windows. So you've got to watch out for a few
[00:06:57] things, but we'll go through that. It's still the fastest way to get Bash on Windows as far as I'm
[00:07:01] concerned. The way that's really popular right now and becoming super mainstream and powerful
[00:07:08] is to put WSL2 on Windows, which is the standard Windows thing to do. It has quite a few steps.
[00:07:18] They're trying to get it so that from the command line on Windows, you can type WSL2-install, but they don't have that yet.
[00:07:27] And there's a good chance that you're going to have to spend a lot of time wrestling with Windows versions and updating your patch level and running this PowerShell script.
[00:07:41] It's not easy, but it's very rewarding when you get it.
[00:07:45] This is my number one recommendation for anyone professionally using a Windows system that cannot be rewiped and have Linux put on it.
[00:07:57] And that right here, this laptop I have right here from the company I work for, that's exactly what I do.
[00:08:02] And in every sense, after I put the Alacrity terminal on there, it is Rippin.
[00:08:08] It's a rip-in Linux.
[00:08:10] It's actually a Linux kernel running under emulation at the hardware level.
[00:08:16] It's called the Hypervisor's Container.
[00:08:18] We won't get into that.
[00:08:19] It's Linux.
[00:08:20] It's 100% Linux.
[00:08:22] There are some gotchas with regard to transferring files between Windows and WSL, but they're
[00:08:30] minor, minor, minor details that you can get through.
[00:08:33] The hardest barrier for this one is getting through the crap it takes to install it.
[00:08:39] You have to do lots of extra steps.
[00:08:43] There's a couple of guides in here, and I have one too.
[00:08:46] If you follow them kind of by the letter and you don't really know what you're doing and
[00:08:49] you do it anyway, you'll usually end up with something that works.
[00:08:53] But this is the kind of thing that a beginner is not going to want to do.
[00:08:55] If you do the WSO2 method, grab somebody from Discord, from our community, stop by on a
[00:09:02] mentoring open time and just say, hey, I'm stuck on this one part. By the way, make sure you don't
[00:09:08] do it on your only computer. Make sure you have another computer running. It can't really hurt
[00:09:12] your computer per se. I've never had anybody say that it's broken their Windows machine. I've never
[00:09:18] had that happen. I'm not saying it hasn't happened. It just hasn't happened to me. But it's still a
[00:09:23] good idea to have another computer around to connect to the internet and ask questions so that
[00:09:28] you can get the thing back working the way you want it to if something goes wrong. So that's the
[00:09:33] WSO2. In fact, a lot of the solutions that we're getting into in these upper levels, that idea of
[00:09:38] having a computer that works, that's connected to the internet while you're working on your other
[00:09:42] computer is really important because you're going to be, you need a reliable source of information
[00:09:48] when you get stuck. And you can even have our community up there in IRC or Discord saying,
[00:09:53] doing a live thing, and they can talk you through it. The fourth way used to be really popular in
[00:10:00] early 2000s, in the 90s. Actually, early 2000s mostly. In the 90s, it was done from a CD,
[00:10:06] but in fact, the first one that I know of was a Unix distribution called Nopix,
[00:10:12] which then went on to become Kali Linux. It was backdoor, and then it became Kali Linux,
[00:10:19] so you may have heard of that one. But the idea of booting Linux straight off of a thumb drive
[00:10:26] is still possible. It's still doable. It's also a good way to rescue a computer that is unbootable.
[00:10:32] This takes a tremendous amount of skill to set up. Most computers today will not boot from USB
[00:10:42] without a change to how the computer starts up and that means messing with your bios and your bios
[00:10:50] is the thing that the tiny operating system that runs to start your main operating system it's
[00:10:57] usually got you know ameritrans or something it's in my slides all red it it's it's this
[00:11:03] miniature operating system that came with your computer that's you know programmed burned onto
[00:11:09] the chip. And so you have to mess with that and figure out how to change your boot order.
[00:11:15] We may or may not be able to cover this here because testing it is really hard,
[00:11:21] but we can. We could probably emulate it. So this is one of those things where you want to
[00:11:28] have help. You're going to have to have help to make the thing. You're going to have to have help
[00:11:32] to change your boot order. And then you're going to have to have help to know when to press the key
[00:11:38] at the right time to boot into the USB stick. And then you're going to need help knowing how to make
[00:11:46] that USB stick persistent, which means that you can save stuff onto the USB stick and then just
[00:11:54] walk away. But if you get that all working, it's very nice. I mean, you can take a little tiny
[00:11:59] USB stick if you want to be all Elliot Alderson about it. You can take a little USB stick like
[00:12:06] this, right? And this little teeny tiny 64 gigabyte USB stick could have a very well-packed
[00:12:16] Linux operating system entirely ready to boot at any moment from any computer. And yes, this is a
[00:12:24] technique that hackers have used for decades, if not longer, to get immediate access to and bypass
[00:12:30] security on systems, which is why so many systems today require disk encryption and things like
[00:12:36] that. And I know that's going down a rabbit hole, but if you want to be Elliot Alderson and you want
[00:12:41] to boot your Linux anywhere off of a USB stick, including a Mac, by the way, it's pretty damn fun.
[00:12:48] So that's something to consider. That might actually be higher than just installing Linux
[00:12:55] on a computer, so I don't know if it's fourth or sixth or whatever. Level five docker containers.
[00:13:01] So if you don't, these days, everyone on planet Earth that's in technology needs to learn docker,
[00:13:09] and that includes me, and I'm relatively new to docker because of my time away from enterprise
[00:13:16] computing, but there is a lot of reasons to learn docker, even if you are not, you don't think that
[00:13:24] you need it because you're not, you know, you're not interested in it. Man, there's so many weird
[00:13:28] things in here. You can go look. You can look. There's an entire Minecraft instance installed on
[00:13:32] Minecraft Proxy. Every one of these things. But you can go get, like, let's say Ubuntu, right?
[00:13:37] You can go get Ubuntu. There's an entire Ubuntu image. It's very tiny. My favorite image lately
[00:13:44] is Conan. Conan. Conan the container. And I'll do a whole video about it. Conan IO is
[00:13:54] so stinking cool it is a version of i believe ubuntu or debian that is fun is designed for
[00:14:03] building uh software so you can have an entire powerful linux distribution that just runs
[00:14:13] as an application on your computer any computer um that has docker on it right mac linux or
[00:14:19] without putting anything else on it except for Docker. And then you can run Docker and it will
[00:14:24] give you a terminal onto the thing that it remembers as long as it doesn't get deleted
[00:14:30] from your computer. And you can connect to it and run it. And in this case, I like it because I can
[00:14:37] build things in it. They have web servers that you can try out. It's a really, really great way
[00:14:42] to try out Linux. It's also completely harmless because it's all completely separated from your
[00:14:49] computer. So it's fantastic for doing work projects. In fact, my best advice to a computer
[00:14:58] science teacher who's trying to build their own lab is to take the lab they already have
[00:15:04] and install Docker and then install a few Docker images into these systems and allow
[00:15:11] the kids or the students to come in and to use those images and maybe name them for themselves
[00:15:17] so they can go in there and mess with them.
[00:15:19] If they want to snap them back and start all over,
[00:15:22] they can do that with no problem.
[00:15:23] Because containers, that's why,
[00:15:25] containers allow all of that to happen.
[00:15:28] And we're not going to talk about containers right now,
[00:15:29] but just understand that this is a very, very powerful way.
[00:15:32] It's also a fantastic way to test a different Linux distribution.
[00:15:36] So if you want to see what this distro is going to do,
[00:15:41] you can install things and play around with them
[00:15:45] and then throw it away or keep it.
[00:15:47] make a new image out of it if you want to, and then save it. So learning Docker is an essential
[00:15:52] skill. It's also a really fast way to get to a Linux terminal. In fact, I might be able to show
[00:15:58] you. Well, no, I told you I'm going to show you all these things one at a time in another video
[00:16:02] because we're almost out of time. And then last but least, it's definitely not least, just install
[00:16:08] linux um there are two ways to install linux actually uh as a vm a virtual machine and uh
[00:16:18] and seven i guess the golden number seven install linux on your hardware on your computer on your
[00:16:27] hardware in other words on uh was a bare metal we'll call it bare metal hardware
[00:16:35] and I'm going to put another note down here a little bit later. So a virtual machine is
[00:16:42] something like VS Code. So you go to VS Code. Not VS Code, what am I talking about? VMware,
[00:16:49] or VirtualBox. VirtualBox. All right, so VirtualBox is this free software from a company that was
[00:16:59] consumed by Oracle. Not Oracle. Oracle could not have made VirtualBox. They're too stupid.
[00:17:05] So, the VirtualBox was made by a company that was bought out, and you can still use it, and you can download it, and you can put anything on there that you want.
[00:17:19] Now, just keep in mind, you may have a conflict between WSL2 and VirtualBox, depending on where you're at with your computer.
[00:17:27] They've resolved those conflicts, but a lot of Windows computers still have conflicts between the two
[00:17:32] because WSL2 uses, at some level, the same technology as VirtualBox, and they conflict.
[00:17:38] No surprise there.
[00:17:40] So this VirtualBox will work on Mac, Linux.
[00:17:46] You can run it on Linux.
[00:17:47] You can also run it on Windows, of course.
[00:17:51] So there is another more mainstream version that's much, much higher quality.
[00:17:57] but very expensive called VMware, and this is used by industries all over. If you're going to become
[00:18:03] a cybersecurity hacker, investing in VMware is a good thing to do because you will be regularly
[00:18:13] breaking computers that are virtual in order to figure out how to hack them. In fact, it's required
[00:18:21] that you have a pretty hefty laptop to get the OSCP certification for exploit engineer or expert,
[00:18:30] whatever. Windows exploit expert, I think, is the one. And they require you to do this. So VMware
[00:18:36] is the other one. Those are the virtual machine technologies we will be installing in one of
[00:18:42] those and showing you how to do that. I personally used to do this a lot. I don't do it at all
[00:18:48] anymore. It's way too slow. You can have a phenomenally good computer and running a virtual
[00:18:56] machine with Linux on it is just abysmally slow to me compared to either WSL2, which runs almost
[00:19:04] on bare metal, as close as you can get to bare metal, or just running it on bare metal. And that
[00:19:09] includes a USB stick. When you run it from a USB stick, it doesn't boot the other operating system.
[00:19:14] it boots Linux on the hardware. So it's wicked fast. And that's that. So what else we got?
[00:19:23] And finally, I guess, is running Linux on, yeah, Kimu is the thing. People are in the chat are
[00:19:33] suggesting some other ways to run virtual machines on Linux. But this video is about how to get
[00:19:38] Linux on the terminal. And if you are using one of the Zen or Kimu, you already have Linux. So
[00:19:43] that's not relevant for this video. Number seven, if you want to install on bare metal hardware.
[00:19:51] And the easiest way to do this is, I promise you, if you look hard enough in the attic or you ask
[00:19:57] around, do we have any old computers that are not being used? Almost everybody can find a relatively
[00:20:03] usable old computer, you know, sometimes as far back as 2000, that will run Linux with flying
[00:20:12] colors, particularly with the terminal. So it's not going to be slow. In fact, it's really fun to
[00:20:17] breathe new life into an old computer that is struggling to run Windows or anything else because
[00:20:24] they keep putting more stuff in it and bloating it when in fact Linux lets you decide just how
[00:20:29] much to put on there. You can put a really tiny Linux distribution on a computer from 2000 or 2002
[00:20:35] and it will fly like the wind, particularly when it comes to the terminal. So don't count out all
[00:20:41] the old hardware in fact it's so fun i i don't have i'm in the apartment right now but when i
[00:20:46] was in a place i would collect old hardware from people that would donate it and we would put linux
[00:20:52] on there and we would use that to help other people learn like sometimes we would give those
[00:20:56] machines to people who didn't have computers who who thought and then they would become linux
[00:21:00] experts and probably end up making 10 times more than the people who gave us a computer
[00:21:04] so so don't don't count out linux um uh install linux on bare metal um do not dual boot and and
[00:21:16] i should probably do a video all about that it's a very controversial opinion do not dual boot there
[00:21:22] is no need today with containers and virtualization you think you need to dual boot
[00:21:27] so that your screaming windows machine can still play your favorite games but you don't you don't
[00:21:34] need anywhere near that performance for your Linux machine. You don't need it. You don't need it.
[00:21:41] And frankly, if you try it, there's a good chance you're going to screw up your gaming system.
[00:21:47] Mark my words, everyone has done it and will do it at some point. Every single different,
[00:21:54] because what's going to happen is you're going to start doing Linux, and then you're going to get
[00:21:58] excited, and you're going to go out to the Linux porn Reddit page, and you're going to see all the
[00:22:02] other linux things you can do and you're going to distro hop for two weeks and you're going to try
[00:22:07] all the different distros and you're going to notice that those distros don't play well with
[00:22:10] one another in a dual boot and boom you're going to blow out your windows partition it happens
[00:22:15] every time so much so many times i just cannot tell you don't do it do not dual boot don't do it
[00:22:23] if you do it i'm just i'm going to say when you blow yourself up i don't want to hear it
[00:22:27] don't do it keep your windows machine a windows machine you can if you want a new killer linux
[00:22:34] machine spend two hundred dollars on some you know used uh dell of any kind and you will have
[00:22:44] a kick butt linux system okay you don't particularly for the terminal you don't need all the fancy
[00:22:50] graphics and crap for that you don't need it you can have if you want it if you want to get a little
[00:22:55] bit heftier. You can get animated windows and all that sort of thing. But it's not about your
[00:22:59] window manager. It's about the terminal. And that's what my recommendation is. So get Linux
[00:23:07] on bare metal. This has been a 20 minute video or so. So I'm going to wrap it up there. I've
[00:23:13] given you the warning about that. I did want to make one other mention of VS Code. A lot of people
[00:23:18] will tell me that, doesn't VS Code give me a terminal? And the answer is no. The answer is no.
[00:23:25] VS Code gives you the terminal, a Linux terminal, doesn't give you a Linux terminal. It gives you
[00:23:30] whatever terminal is on the system already. That means when you install VS Code, the terminal that
[00:23:36] pops open when you open it up is PowerShell. And PowerShell is not Linux. So it might be fine for
[00:23:44] some people, but it is not Linux. And I need to tell you that because a lot of
[00:23:49] people think that. In fact, when you go to use the terminal the first time, VS Code
[00:23:54] will still prompt you and say, "Would you like to install a real Bash terminal?" And
[00:24:00] it will, up until very recently, it will tell you, "Go download Git Bash." And when
[00:24:06] you download Git Bash, VS Code will see it, and it will set it, if you let it, as
[00:24:12] as the default shell. And every time you open that terminal, you're getting Git Bash.
[00:24:15] Now, these days, it'll also tell you, do you want WSL? And if it sees WSL on there,
[00:24:21] Windows, when it uses the terminal, it will pull that up. Okay, so those are the ways to get Linux
[00:24:28] Terminal on your computer the fastest. Each one needs at least a 20 or 30, 40 minute video by
[00:24:34] itself. If you were trying to pick the method out of all of this, that's the best long-term solution.
[00:24:41] I believe that installing on bare metal is absolutely the best thing to do.
[00:24:47] It's going to take you a lot longer to do it.
[00:24:50] It's going to put off your satisfaction for using Linux for a while, but you will be better
[00:24:56] off in the long term for doing that.
[00:24:58] If you do not have that option and you're in a school environment or you're on a Chromebook,
[00:25:04] I would be rappling it all the way, even though it's super annoying.
[00:25:08] if you're on windows and you're not ready to commit then the fastest solution is git bash
[00:25:13] fastest and easiest solution i recommend is git bash if you are a little bit more windows savvy
[00:25:20] and you're at the latest windows version maybe you're a windows expert wsl2 if you're a pen
[00:25:26] tester and a cyber security nut go for the usb thumb drive thing but this is going to require
[00:25:31] a lot of research and knowledge. The container stuff is fun, but it's not really a sustainable
[00:25:39] way for you to use Linux. You will be using that all the time after you learn Linux,
[00:25:43] but it's probably not the best way for you to get started. That's all I have for this video. I'm
[00:25:49] going to take some comments from the gallery here and read what they have to say. I'm going to bring
[00:25:55] them in here and scroll back. All right. Tego has taken care. He took off. Popolis. I run Popolis.
[00:26:05] Yes, I run Popolis as my distro because it's the easiest to install and it's the most stable that
[00:26:10] I've dealt with. Popolis or Mint. Don't let anybody recommend that you use Arch as a beginner
[00:26:16] unless you want to go through a lot of unnecessary suffering that does not necessarily teach you
[00:26:21] Linux. It just makes you suffer. Arch is a fantastic distro, but I believe its relevance
[00:26:27] is lower than ever because it's not used in any job anywhere at all. So, you know, every job that's
[00:26:38] out there right now is for something that's not Arch. So if you're going to learn it, learn
[00:26:42] something that's going to get you a job, not something that someone's going to say is cooler
[00:26:46] than something else. By the way, I used to think that Arch was really good for people who wanted
[00:26:51] to build, and I love the AUR, don't get me wrong, which is they have this big repository of software
[00:26:56] that anybody can contribute to, which is very, very dangerous and wonderful at the same time.
[00:26:59] CentOS is also good. CentOS has actually been disbanded, so I would recommend something from
[00:27:07] Red Hat besides CentOS. We need to do a video just on the distro all by itself, and that might be the
[00:27:12] next video after this. So we're going to close up now. We're going to have a little distro war
[00:27:16] video after this. So this is how to get Linux Terminal. It's been an overview to give you a
[00:27:25] sense of what's out there. It's not meant to give you the specifics. Obviously, there's a lot of
[00:27:30] questions about distros coming up right now. So we will go back to those questions and we'll do
[00:27:35] those right now. I don't think putting Linux on USB is the easiest right now. Now, compared to
[00:27:43] Compared to downloading Git Bash and hitting the installer?
[00:27:46] Mm-mm.
[00:27:47] No, that's the easiest.
[00:27:49] No, I think I still have some just somewhere.
[00:27:51] Yep.
[00:27:52] WSL2 is using, remember, yes, it is.
[00:27:57] It's only directly into the trap.
[00:28:00] One big, it is a lot of RAM sometimes.
[00:28:04] Maybe.
[00:28:04] Oh, boy.
[00:28:06] Back off, man.
[00:28:07] I'm a scientist.
[00:28:08] I have Bash.
[00:28:10] Install Bash for 10 seconds with the goodies.
[00:28:11] Windows Terminal plus Bash.
[00:28:12] Yeah.
[00:28:13] there you go. The Windows Store, you can install Windows from the Windows Store,
[00:28:19] what, Windows Bash, Git SCM? If there's a Windows Store offering for Bash, I'd love to hear about it.
[00:28:25] I've never used it. But Git Bash, I think, is what is installed systems talking about bad
[00:28:33] experiences with the REPLIT. And there you have it. That's my take on how to get a terminal as
[00:28:38] fast as possible. Arch Linux is for tinkerers who want to explore. So we're going to talk about
[00:28:43] distros right after this.
