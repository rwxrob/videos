# 🐧🏡 Linux Homelab Init - 😊 Path to Joy and Happiness as an IT Engineer 📖 (also Talos/Sidero problems)

Explains why Talos Linux is a poor fit for a homelab of Mac minis, mainly because of network booting and hardware limitations, and where turnkey on-prem Kubernetes does make sense. Compares Kubernetes, OpenPBS batch processing, virtual machines, Firecracker microVMs and containers, then outlines a step-by-step hardware and software path for people learning Linux and IT engineering.

“It may be the warriors who get the glory. But it’s the engineers who
build societies.” B’Elanna Torres

The challenges of engineering certainly do not appeal to everyone. After
all, engineers are hopeless geeks who are constantly learning new
things, whether they want to or not, two hours of hard research
every day is considered normal in this field. But, to those who feel the
call, the appeal is very real. Whether you want to build a new world,
or just make a lot of money, engineering has been providing
opportunities for both since humans have existed. The world
wants what engineers provide: power. There’s a reason good engineers
are called “wizards.” What they do seems like magic to everyone else.
But it’s not magic, it’s hard work, research, sweat, and lots of failure
leading to those few glorious successes. Engineers — who are very much
scientists — have invented everything important since the world began,
including modern plumbing, agriculture, refrigeration, beer, weapons,
medicine, software, space tech, and the Internet itself. Who wouldn’t
want to be counted among them?

What to get when?

1.  Regular Mac or Windows computer for gaming and Internet (with admin)
2.  Get free/cheap Linux cloud access (DO, AWS, Azure, GCP, replit.com)
3.  Install VMware Player and install different UNIX/Linux distros
4.  Install Podman Desktop and practice using Linux from containers
5.  Acquire an old or cheap laptop or desktop and install Linux
6.  Invest in a refurbished enterprise-grade Linux KVM VM host server
7.  Consider a cluster of K8S physical machines (refurbished Dell OptiPlex)

Also:

* Future is microVMs like Firecracker
* Containerization will diminish, Kubernetes will decline
* Kubevirt is completely idiotic
* OpenPBS is doing more work than most every K8S cluster on the planet
* Rust is perfect for what I'll call "the edge of the kernel" where virtualization happens

https://github.com/rwxrob/engineer

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Why Talos on Mac minis is out
3:04 Engineer book and a viewer email
4:32 iPXE USB booting, DHCP and the air-gapped network
8:24 Talos hardware hassles and NVIDIA drivers
13:33 PXE netboot and rebuilding Talos clusters
20:31 Kubernetes microservices versus PBS batch jobs
27:00 Machine learning and databases on Kubernetes
29:34 Container registries and infrastructure clusters
30:57 Firecracker, microVMs and serverless
36:08 Criticizing KubeVirt and VMs in Kubernetes
39:13 Where Kubernetes fits and OpenPBS wins
44:23 Talos, Sidero and turnkey on-prem hardware
46:55 Planning a Talos cluster and VM server
56:59 What containers are actually meant for
59:50 Giving batch processing and OpenPBS love
1:03:01 Turnkey rack business idea and Oxide
1:07:51 Rust's sweet spot in microVMs
1:11:56 eBPF and containerization concerns
1:15:07 Ansible or Terraform versus Talos clusters
1:17:40 Virtual machine management with libvirt
1:24:11 Homelab path: what to get when
1:30:39 BSD and the return to virtualization
1:35:48 The engineer repo and upcoming book
1:37:49 Cloud SSH, VMs, containers and cluster steps
1:42:39 Podman Desktop versus Docker and Rancher
1:46:36 Path recap, free cloud Linux and Killercoda

`#homelab #linux #kubernetes #talos #virtualization #microvms #openpbs #podman`

## Category

Science & Technology

## Transcription

[00:00:00] All right, so I do want to report, and I'll repeat, some of you have heard this already.
[00:00:04] I'm going to go ahead and repeat this.
[00:00:05] I just discovered what a hassle it's going to be to run Talos on my Mac minis, and I
[00:00:14] have mostly decided not to do it, and to go back to just running Ubuntu server on them.
[00:00:22] How's it going?
[00:00:23] And I want to tell you why.
[00:00:25] I want to justify my thinking on that.
[00:00:28] and i'm kind of disappointed because i was super excited about talos um but having rethought all
[00:00:36] of this it's not entirely sour grapes to say i'm kind of glad that i went through this because
[00:00:42] i think talos is the wrong pick for the hardware and the situation that i have been setting up
[00:00:51] let me describe why. Let me start by saying that I think I found the optimal Talos deployment.
[00:01:00] And if you go, if you, by the way, Talos has got, just before I start saying why I don't want to use
[00:01:06] it, there's still a lot of reasons to use Sidero. And they have a really great, where is it? They
[00:01:17] have a a really great page called use cases and i if so i am not giving up on scenario and talos i
[00:01:24] just am not set up to do it right now they have i strongly suggest that you read uh internal
[00:01:31] kubernetes platforms uh kubernetes at the edge kubernetes for regulated environments which
[00:01:36] includes the air gapped environment that i'm building at home um in the in the previous video
[00:01:41] by the way to this one i did an hour-long explanation of why i think air gapped are the
[00:01:46] only option for a home data center without impacting your entire family. And I strongly am
[00:01:54] an advocate for AirGap now. In fact, the more I talked myself through it, I was like, oh my God,
[00:01:58] there's like so many things I didn't even think about that I kind of discovered as I was talking
[00:02:01] through it. So AirGap environment is where it's at. And that's what they mean by regulated
[00:02:06] environments. Portable Kubernetes clusters. In other words, you can just move with your cluster
[00:02:10] and hybrid Kubernetes. So make sure you read all those use cases. There are a lot of good
[00:02:15] ones there um and so so so yeah so here we have what i had before now i've i've revised all of
[00:02:26] this uh quite a bit and i'll talk about it later and i i don't i mean i just if you haven't seen
[00:02:32] this i have the air gap this is the the conceptual air gap data center lab uh which i am going to be
[00:02:39] including in my uh write-up about you know the path of joy and happiness to it engineering career
[00:02:46] because this is having one of these having the different components of this maybe not the whole
[00:02:51] thing but having the server after you know moving progressively evolving your your home lab as you
[00:02:59] evolve as an it engineer is a part of the the thing it's a part of the path so i think that's
[00:03:04] what I actually started out streaming about tonight. I'm writing that book, The Path of Joy
[00:03:09] and Happiness as an IT engineer. And I'm getting ready to write that so I can help people from very
[00:03:14] early age, as young as 10. And I'm going to go ahead and reread the email that I just got really
[00:03:20] quick since I wasn't planning on doing this. But since this is going to go on YouTube, I do want
[00:03:24] to have this on YouTube. And believe me, this relates to the whole Talos thing. Hey, Mr. Rob,
[00:03:31] how's life with you? I wanted to check in and make sure you're doing well these days. Are you still
[00:03:34] uh teaching we found a replace we have never found a replacement for you and what you did for dj's
[00:03:39] uh life as an education you are still his favorite teacher i just i just asked last week he's at
[00:03:44] unc early college now and still hasn't loved the teacher as much as you if you're doing anything
[00:03:48] with the kiddos right now please let us know there's nothing good out there the coding programs
[00:03:52] i've seen for his age are so beneath his potential based on how you taught him they will only bore him
[00:03:56] and seem like something else he has to do anyone any who thanks for the thanks for uh thanks in
[00:04:02] advance now this so what i'm trying to say here is that this particular kind of infrastructure
[00:04:09] building this out is more valuable to help people even you know young people or old people learn
[00:04:16] than anything else we're heading into the convention stuff and so so i'm i'm getting
[00:04:22] sidetracked but i want to before i throw this diagram at you i wanted to show you that that's
[00:04:26] why i was so excited that this was going to be my talus cluster so the the long and short of it is
[00:04:32] why no talos um these mac minis do not do ipixi very well and even if i i did get it to work it
[00:04:42] was a pain in the butt it's probably something i could still debug um so let me let me just tell
[00:04:47] you my story and you can kind of make your own decisions so i i tried it on an optiplex which
[00:04:53] is one of these guys on the top and then i tried it on these other one of these other mac minis
[00:04:57] uh, mini one actually. And I had to burn a USB stick from, uh, the Pixie site, which you can go
[00:05:05] find, um, trying to find where the Pixie site is. I mean, if you search for iPixie, you can find it.
[00:05:12] Uh, and, and then, uh, so this is a firmware site. And in case you're wondering, iPixie is
[00:05:20] GPixie. There's lots of blogs out there about GPixie. iPixie is now that you can click on the
[00:05:25] back. I'll tell you right here. Um, how does it relate to Gpixi? Ipixi is official replacement
[00:05:31] for Gpixi. So, but as I was reading through this, it became obvious that, that it's, I don't have
[00:05:40] any very many options on Mac minis. Um, I, in fact, I was super happy that I was able to even
[00:05:46] install, you know, Ubuntu server on there, uh, which works by the way. And, but so I burned
[00:05:55] an ipixi to call it a chain booter bios um or firmware onto a usb stick and i booted off the
[00:06:01] usb stick you know using the option to boot from stick and and it did it but it waited around it
[00:06:08] took about 10 minutes for it to get off of the checking all devices screen and my best guess on
[00:06:20] that is that it didn't have a DHCP server to go to. And so it had this like excruciatingly long,
[00:06:26] uh, timeout pulling, you know, window where it was trying to get DHCP resolution and it couldn't
[00:06:34] find it. Um, and, and since I went back to this air gap network, there is no DHCP server on this
[00:06:39] network at all. Uh, however, the last time I did this, uh, when I did it on the Optiplex,
[00:06:46] it popped up right away and it gave me the ipix command prompt and you can go into there
[00:06:52] uh what storage use we don't have we don't have any storage yet the storage is just going to be
[00:06:59] nfs for now and local local attach storage there's no nas in here the plex is an omni is an opti
[00:07:05] plex still and these these have terabyte drives i'm probably going to put them in a sf cluster
[00:07:09] or something. We'll talk about that later. So, um, anyway, so, so the mini would not
[00:07:17] get to the IPICC prompt. The really cool thing about IPICC is when you run it, you can actually
[00:07:24] interrupt it and you can get a command line and you can get a DHCP lease and you can see all the
[00:07:32] other stuff and you know you can you can actually pull down uh something from the internet and and
[00:07:39] run it uh but the minis minis just had no luck um and and i personally believe it's because it's
[00:07:47] something to do with the hardware um but but i don't know so and and then i mean as i started
[00:07:54] thinking about what it would take to do this and where i was going and i i was getting ready to set
[00:07:58] up the DHCP server over here so that I could try it again and see if that slows everything down.
[00:08:02] I mean, if it speeds it up, that slows it down by having a DHCP server to go to. Maybe if it has
[00:08:07] a, if it gets this DHCP IP address, maybe it'll get me to the command prompt faster. I don't know.
[00:08:12] I didn't get there because the thought process I went through as soon as I figured out all these
[00:08:17] problems was related to, it went something like this. So I was like, well, okay, in a perfect
[00:08:24] scenario. If I do get this to work, this is what I'm going to have to do to make Talos work. Now
[00:08:32] Talos, you got to remember, Talos is supposed to make your life easier, right? It's supposed to
[00:08:38] make your life easier by combining all of the infrastructure management into the cluster API
[00:08:48] stuff and basically turning your entire machine into a Kubernetes node that can only be
[00:08:54] managed by cluster CTL and by Talos and all that stuff and hiding you from all those pesky details
[00:09:01] like, you know, NVIDIA drivers, which only have beta support in Talos and other stuff like that.
[00:09:07] So that got me thinking about some things. And this is what I want to, this is my thought process
[00:09:13] as to why I think Talos is a horrible pick for these Mac minis. So when I thought, oh yeah,
[00:09:22] that would be great so um if i okay so in a best case scenario i would have and i almost did this
[00:09:33] i almost bought i mean i have a whole bunch of eight gigabyte usb sticks right because there's
[00:09:38] no cd-rom on these or anything everybody all the ipixie things tell you to burn a cd-rom and have
[00:09:42] it be permanently in your device so that when it boots it boots off the cd-rom which which tricks
[00:09:47] it into doing its thing that it should have done anyway if it was a modern device and had to and
[00:09:51] had netboot right so all of that stuff is to get around the hassle of you're not having netboot
[00:09:56] because you have old hardware or you know stupid apple hardware and so that's already a huge huge
[00:10:04] exceptional amount of work just to get pixie even on it so i would have to i would have to burn 20
[00:10:11] i would have to burn 23 uh usb sticks i would have to permanently have them attached to the devices
[00:10:20] When I booted the device, every time I booted the device, I would have to go in there and
[00:10:24] hit B on every device to get it to boot from the Pixie Boot because you can't set that
[00:10:30] as your default boot path because Mac doesn't let you do that.
[00:10:33] By default, Mac always boots from the...
[00:10:36] It's so annoying.
[00:10:37] But you cannot go in there and say, I want to boot from this USB stick every time.
[00:10:42] In order to boot from USB...
[00:10:43] And by the way, there's a lot of Mac...
[00:10:45] the newer Macs don't even do,
[00:10:47] they do EFI boot versus this other kind of boot.
[00:10:50] So there was a whole bunch of people
[00:10:53] complaining about the modern Mac hardware,
[00:10:55] not even booting from USB at all, like at all.
[00:10:57] And then I'm starting to regret my criticism
[00:11:03] of Red Hat for not supporting Mac Linux stuff.
[00:11:06] You know, like, hey, how dare you?
[00:11:08] You should always support Linux
[00:11:10] no matter where it occurs.
[00:11:11] And I still agree by that.
[00:11:12] And Ubuntu runs much more cleanly
[00:11:13] on these Mac minis than Red Hat.
[00:11:15] did i had to do a bunch of other crap and extra steps to even get red hat to install and run on
[00:11:20] their ubuntu server just went right on it worked no problems at all so you know count your lucky
[00:11:25] stars for that and and because i don't want to throw away these machines these are left over
[00:11:30] this whole way i have them otherwise i mean it's you know i was like it's it's it's like twenty
[00:11:34] twenty three thousand dollars with computing hardware i'm not gonna i'm gonna use it for
[00:11:38] something instead if this is mac minis and they never get recoup the cost so i'm like hmm okay
[00:11:44] uh boycott apple yes oh i agree i agree with apple apple's very predatory yeah
[00:11:50] and and i um look i i am not an apple fan i don't know how many times i've had to say that
[00:11:57] i am not an apple company fan uh i happen to use their hardware because it's i would much rather
[00:12:02] have a mac pro than a windows machine at work um mostly because they're usually higher better value
[00:12:11] and and they actually work as opposed to the windows thing they gave me couldn't run a vm on
[00:12:15] it and anything uh and you know they're they're just amazing devices it's just the company itself
[00:12:22] is horrible so all what's the reality the reality is if i'm if i even was going to get this hack to
[00:12:29] work i would have had to purchase 23 8 gigabyte or whatever uh you get this the smallest you can get
[00:12:36] these days uh usb sticks make them permanently attached i would have to burn all of those
[00:12:43] have those attached and then every time i had a power outage right now until i get my usb which i
[00:12:47] i mean my uh my universal power supply ups um and even if i did have a ups in order to boot
[00:12:55] these again to get them to get the new os which is pretty common by the way right so in order to
[00:13:00] get the new os on these things what do you have to do you have to reboot them right so what i'm
[00:13:06] telling you is that based on my interactions with the mac stuff i could not so let's say okay so so
[00:13:14] talos i know enough about talos to know uh uh not to put to put me to work on a mac of a practice
[00:13:23] because near zero yeah so um that was our problem too so so the the whole appeal of talos and this
[00:13:33] This is, I think I really saved myself a lot of time
[00:13:35] by making this decision early.
[00:13:36] The whole appeal of Talos is that I'm supposed to be able
[00:13:39] to reconfigure the hardware,
[00:13:42] including partition tables and stuff.
[00:13:45] I mean, Talos will do all that internally
[00:13:47] by restarting, by just restarting.
[00:13:50] The whole appeal of it is that you go into the BIOS
[00:13:53] on these machines and you set them and forget them.
[00:13:55] And then when they reboot, they automatically get all of their,
[00:13:58] they get a brand new Pixie boot image
[00:14:00] that's been customized for that device.
[00:14:03] That's the whole idea behind the HTTP PIXI server.
[00:14:05] So you have an HTTP PIXI server for Talos
[00:14:08] that is managed by Talos.
[00:14:10] I'm sorry, by Sedaro.
[00:14:12] It's managed by Sedaro.
[00:14:13] And while you're setting up Sedaro,
[00:14:15] then when you boot from the Mac mini,
[00:14:18] the idea is that you go into Talos CTL or whatever
[00:14:24] and you reboot and it grabs all the new configuration
[00:14:27] you know pops your your device and restarts it and it grabs a new version of its os that it then
[00:14:36] downloads from pixie all in the background now that assumes a lot that assumes that you are able
[00:14:45] to set tftp booting or pixie booting as a default method for booting for your device in the bios and
[00:14:51] i can't that means that the very value for talos is completely negated for me because that means
[00:14:58] that i would have to like let's say i was to go into the talos thing which i didn't get that far
[00:15:02] but if i were to get into the talos configuration stuff and i was to go change up some some
[00:15:06] variables or add beta support for nvidia drivers or something like that and then i wanted to start
[00:15:12] my talos cluster over again i could do a thing that would go to all of my talos hardware nodes
[00:15:18] but every one of them would be rebooted
[00:15:20] and it would send them a reboot signal.
[00:15:22] And so it would reboot
[00:15:23] and its idea is it's supposed to be rebooting
[00:15:25] and then pulling down the Pixie OS,
[00:15:28] the latest Pixie OS.
[00:15:30] Alpine also tells us, no, it doesn't.
[00:15:34] So it, I mean, you can,
[00:15:40] I can probably install Talos on the operating system,
[00:15:43] but I don't know.
[00:15:46] maybe that's I don't that still doesn't get past the pixie boot part you know what I mean because
[00:15:52] you cannot change the operate the whole point the whole entire point of Talos is managing
[00:15:59] as far as I know and I could have this wrong it's managing all the hardware
[00:16:04] and you can't manage the hardware unless you've booted from something else that's
[00:16:09] not dependent on on the underlying hard drive and stuff like that I mean it's very possible
[00:16:14] that I could just put Talos on all of these things
[00:16:16] and on all of these machines
[00:16:19] and then just reboot, right?
[00:16:20] Because Talos is the OS that
[00:16:22] Sidero boots into.
[00:16:23] That's the OS that it puts on there.
[00:16:25] But the, I don't know.
[00:16:29] I might be missing something.
[00:16:31] I hope I am.
[00:16:31] Because at this moment,
[00:16:34] I don't think that I can boot.
[00:16:42] I don't think I can put PixieBoot on here at all.
[00:16:45] And we know that Talos has a hard, hard, hard requirement on PixieBooting.
[00:16:53] Very, very hard requirement on that.
[00:16:55] And so that is enough.
[00:17:01] You know, all I have to really say is in order to PixieBoot for a Mac Mini,
[00:17:08] number one, you have to have a USB stick, period.
[00:17:10] You can't even do it without it.
[00:17:11] Number two, when you read the reboot, you have to touch a key every time, every time.
[00:17:15] And you would have to boot into Pixie.
[00:17:18] And then the rest of the stuff could be done through DHCP or stuff.
[00:17:21] But the best possible scenario, I would have to physically reboot every machine and touch
[00:17:27] the keyboard anytime I wanted to make any change to any of the configuration in my cluster.
[00:17:31] And I'm not doing that.
[00:17:32] I'm not doing that.
[00:17:35] That negates the entire point.
[00:17:38] The whole point of Talos is to get out of your way
[00:17:40] and just have it be this black box transparent thing.
[00:17:43] Well, it's not a black box.
[00:17:44] It's a bunch of Mac minis that are silver
[00:17:47] that don't want to play nice.
[00:17:52] So you know what the Mac minis are really great at doing, though?
[00:17:56] Running a bunch of server.
[00:17:57] They run a bunch of server.
[00:17:59] They sing along just no problem.
[00:18:01] They have no problems at all.
[00:18:02] And they obviously have been taking a bunch of configurations through Ansible.
[00:18:06] So my conclusion is that if you want to do Talos, and I probably still will do a Talos
[00:18:14] cluster, I don't have any room in my rack for it at the moment, but if I were to actually
[00:18:19] do a Talos cluster, what I would do is I would buy three or four or five Dell Optiplex
[00:18:25] machines and I would put Talos on those and then I would make them so that they do a TFTP
[00:18:33] properly. And that's the kind of thing where you would just set them in the corner and you can run
[00:18:39] the entire three and two talus and you wouldn't have any problems with it at all. So that is an
[00:18:46] option, but it's not going to be, or if you're doing Raspberry Pis or something like that, but
[00:18:50] it's hard to get a Raspberry Pi these days. There's no courses. I recommend you do the boost.
[00:18:55] That's what I recommend. We're going to be, we're going to come back to that in a bit.
[00:19:02] And we're going to talk about that.
[00:19:03] I also have a recommendation on my learn thing.
[00:19:07] That tells you what I would learn.
[00:19:08] So we're actually going to cover that.
[00:19:11] But I just wanted to finish this video about why I'm no longer using Talos.
[00:19:15] And I think that pretty much covers it.
[00:19:17] So instead, what are we going to do?
[00:19:20] We're going to put, we're going to keep a bunch of server on here.
[00:19:24] We're going to manage everything through Ansible.
[00:19:28] We're going to make HPZ 640 just a regular mainstream server.
[00:19:33] It's going to have a container engine on it, a Podman container engine, and it's going
[00:19:37] to have a virtualization engine on it.
[00:19:38] By the way, this is what got me to wanting to write this book today.
[00:19:41] This is the most important piece of your home lab after you set up Linux on your first laptop
[00:19:48] or desktop, but preferably a laptop.
[00:19:53] And that's going to get me back to what I was writing, the path of geekness as you build up
[00:20:01] your home lab to something like this. It doesn't have to be this. And what are you going to do and
[00:20:06] how are you going to learn it? What are you going to put on there? So this includes, so this thing
[00:20:09] is going to be running Libbert KVM. I'm not going to run Proxmox. Why? Because Proxmox is
[00:20:15] irrelevant in the industry. It's nice for home labs, but it's irrelevant in the industry. It's
[00:20:19] actually more important that you learn how to fire up a virtual machine using ansible or terraform
[00:20:25] than it is the ever learn proxmox so i'm going to get back to that but but this is now so what is
[00:20:31] going to go on these boxes these minis we're going to be back to doing kubadm init on there
[00:20:36] uh i haven't decided i'm probably going to keep kubadm init on this and this will be my only
[00:20:42] kubernetes cluster i am toying with the idea i'm just going to put it out there i'm toying with
[00:20:46] the idea of actually not putting kubernetes on my other cluster and having this become a pbs batch
[00:20:53] processing cluster uh because it's designed to run long-running jobs it has they have fantastically
[00:20:59] huge gpus and that that is not something that lends itself well to kubernetes so these machines
[00:21:05] with the big old gpus on them are more designed to be you know like part of a batch workflow uh
[00:21:15] But that's what we have at work, actually, by the way.
[00:21:17] At work, we have a Kubernetes cluster that does microservices that ephemeral, they come
[00:21:22] up and down and very little persistence at all in there.
[00:21:24] And then we have, you know, PBS, which is running all of our really high power machine
[00:21:31] learning jobs.
[00:21:31] And they run for a long time.
[00:21:33] And then you have to chime into them and talk to them and everything.
[00:21:36] And I actually want to run, I want to write some software that interfaces from Kubernetes
[00:21:43] into the PBS system to provide a PBS REST API,
[00:21:47] which is something like what we've been writing at work,
[00:21:50] but I want to do it in an open source way
[00:21:51] so that you can manage PBS workflows
[00:21:53] for larger machine learning jobs
[00:21:54] from a Kubernetes application,
[00:21:56] which puts everything doing its right thing.
[00:21:59] You know, it's actually bad architecture
[00:22:02] to have long running, highly CPU intensive jobs
[00:22:07] in Kubernetes cluster.
[00:22:08] That's not what it's designed for,
[00:22:10] particularly if there's a lot of persistence
[00:22:12] And like if something, you know, people are sad if all of a sudden, you know, your terabyte data model is corrupted or something like that.
[00:22:21] So that's not what Kubernetes is for.
[00:22:24] Kubernetes is for microservices, which are really, you know, one hit quick running things that are making incremental changes to reads, a lot of REST and GraphQL APIs and stuff like that.
[00:22:35] It's not designed to do a lot of long running crap.
[00:22:38] I love stateful sets.
[00:22:41] I think stateful sets are one of the greatest additions to Kubernetes, but let's admit it.
[00:22:46] Stateful sets are kind of making up for a bunch of failures in Kubernetes to do what people want.
[00:22:56] And I think the reason stateful sets were most recently added, I mean, they are absolutely the most recent significant resource added to Kubernetes.
[00:23:05] The reason they're added is because Kubernetes is kind of waking up and going, oh, state's actually kind of a thing.
[00:23:10] I mean, storage has been a second class citizen in Kubernetes since the beginning.
[00:23:15] And persistence and all that stuff, state in general, has been a problem.
[00:23:23] So I'm not against stateful sets.
[00:23:26] I think you need to have them for sure, obviously.
[00:23:28] I think it's going to really change what Kubernetes becomes.
[00:23:31] But you're never going to turn Kubernetes into a batch processing system.
[00:23:35] It's just not designed for it.
[00:23:36] It's not.
[00:23:39] It's designed to handle lots and lots.
[00:23:43] It's designed to be highly, highly available, highly, highly concurrent, and serve up lots
[00:23:50] and lots of requests and answers and the occasional crunch job of some kind.
[00:23:56] That's not its primary IT purpose.
[00:23:59] It never has been.
[00:24:00] I mean, Kubernetes came about because they needed to create some way to make sense of
[00:24:06] all these microservices that they were independently popping up as daemons in vms all over the place
[00:24:11] that's what they were doing they were putting them in containers all over the place and they're like
[00:24:14] god there's so many of these things you know we need these things up and running and answering
[00:24:17] questions and communicating with each other and this is talking to that and all that so borg when
[00:24:21] it came about at google that's the purpose in my opinion uh the whole it must it all must be a
[00:24:27] funeral but it's not true in real life things do need state they do they do need state and so
[00:24:33] So, you know, and frankly, one of the biggest failures, I don't know if it's a failure of
[00:24:40] Kubernetes itself as a project, or if it's a failure from the community, thank you for that
[00:24:46] phone, to understand the purpose of Kubernetes. And the fact that stateful sets were the most
[00:24:53] recent thing added, it tells you a lot about that, right? Because at some point, it's like,
[00:24:59] it's all ephemeral, it's just a thing, it's just answering this thing from this database over here
[00:25:02] that doesn't even live in Kubernetes for a long time.
[00:25:03] For a long time, all the microservices and everything,
[00:25:06] the databases and stuff were outside of Kubernetes.
[00:25:09] So Kubernetes was just a big fancy web server, really.
[00:25:12] I mean, that's really what it was.
[00:25:13] It was a big way of dealing with all these containers
[00:25:16] that are running different bits and pieces of middleware
[00:25:18] that are all communicating with each other.
[00:25:20] Oh, did you find the Borg paper?
[00:25:23] Oh, fantastic.
[00:25:23] We need to go read that.
[00:25:27] And so, yeah, I think that Kubernetes is really, really good at keeping stuff around.
[00:25:37] I mean, it's got lots and lots of my DBs in Kubernetes, too.
[00:25:41] Everybody does.
[00:25:41] Now we've got people running virtual machines inside of Kubernetes, which is just so stupid.
[00:25:47] I think it's so stupid.
[00:25:49] I'm just going to say it.
[00:25:50] I'm going to get all kinds of hate mail for saying that.
[00:25:51] It's absolutely stupid to do that.
[00:25:55] and frankly I'm going to say something else is going to get me in big big trouble especially
[00:25:59] with the Talos people I don't think Kubernetes has any business managing your hardware that's
[00:26:05] not its purpose and could it do it perhaps I mean it does seem like the hardware is just yet another
[00:26:13] resource but you talk about state an operating system is the most stateful thing I mean you can
[00:26:19] make the OS kind of ephemeral and do that whole booting and pixie booting thing I don't I don't
[00:26:24] know i i am i am not convinced at the end of the day kubernetes is a glorified web server that does
[00:26:34] a bunch of microservice communications between different things it's a big glorified middleware
[00:26:39] deployment thing and and that's what it should be kept as if you if you try to keep crossing the
[00:26:46] streams or adding more state or anything with persistence you're going to get burned and uh
[00:26:52] And so, I mean, yeah, so like, for example, Harbor, let me give you an example.
[00:26:57] So Harbor is a container registry system, right?
[00:27:00] So no more AI and ML.
[00:27:04] Well, I'm definitely going to try it.
[00:27:06] I'm definitely going to try it, but I don't know.
[00:27:09] I'm definitely going to try AI and machine learning on Kubernetes.
[00:27:12] And by the way, this is something that my team at work is in charge of doing.
[00:27:17] So we have people running machine learning jobs in Kubernetes right now.
[00:27:20] the fact of the matter is we don't know how many of them are actually doing that i think honestly
[00:27:24] i don't think they're doing very much of it i haven't been able to prove this yet to my team
[00:27:27] because we don't know what's running in our cluster at all we have no way we have no visibility into
[00:27:32] what's running in our cluster at all it's one of my biggest complaints and i can't talk about this
[00:27:35] because i get really i get in trouble by even saying this uh when you resize your volumes yes
[00:27:42] yeah there's somebody i just heard about another team that's throwing stuff out on their head
[00:27:46] uh yeah yeah uh podcasters who i most respect keep wanting to run their post-growth instances
[00:27:53] in kubernetes he'll say i asked him if he would recommend database dbc he emphatically told them
[00:27:59] not to do it and to just pay amazon yeah look it's because databases when you have something
[00:28:07] as stateful as a database it doesn't make sense to put it in kubernetes um now it does make it
[00:28:14] kind of nice because then you don't have competing Postgres versions, right?
[00:28:17] So by the way, in my architecture, the way I plan on addressing that, and these things
[00:28:23] kind of go together, right?
[00:28:24] So VMs, you can, VMs in containers, containers without Kubernetes, containers without Kubernetes
[00:28:32] do a pretty good job at databases and stuff like that.
[00:28:35] But then even more than a VM, running a VM that's got Postgres on it that you've configured
[00:28:41] and it has stayed in everything.
[00:28:42] You know, at the end of the day, the database,
[00:28:45] if you look at most of the early diagrams
[00:28:47] of like database integration with Kubernetes,
[00:28:49] the databases are always outside of the scope
[00:28:52] of the Kubernetes cluster.
[00:28:53] You're running VM queries with KubeVirge.
[00:28:56] Yeah, I know, we're not doing that.
[00:28:57] I just talked about that.
[00:28:58] I'm never doing that.
[00:28:59] It's truly stupid.
[00:28:59] This mania to put everything into Kubernetes
[00:29:03] is very misguided.
[00:29:05] And the fact that Hightower says the same thing
[00:29:07] just increases his cred with me phenomenally
[00:29:10] because it's not designed to do that.
[00:29:12] It's like, oh, if it's good, if this is good,
[00:29:15] we must have to do it for everything.
[00:29:18] Store my media library has an erasure code pool.
[00:29:22] Yeah, wires are on, triple-applicated SSDs.
[00:29:26] Right, okay, so if you, yeah,
[00:29:30] so the whole storage question is the real thing.
[00:29:34] So let's go back to the Harbor example.
[00:29:36] So I am gonna deploy Harbor to Kubernetes
[00:29:40] because it likes to be in Kubernetes even though Getty has a registry and I don't even know if I
[00:29:43] need Harbor now. I'm probably going to do Harbor because Harbor has Trivi which does scanning of
[00:29:50] your containers for security vulnerabilities and I want to get good with that and be able to do some
[00:29:55] security scanning using Harbor and Trivi which comes with Harbor. But the preferred Harbor
[00:30:01] deployment, it'll deploy as a standalone NIVM or you can deploy it as a cluster in a Kubernetes
[00:30:07] cluster. And then the problem though, is that now you have a Kubernetes cluster that's dependent on
[00:30:12] a registry that runs in the Kubernetes cluster. And then the way that people address that is that
[00:30:20] they will fire up an infrastructure cluster, which I'm still considering doing. Originally,
[00:30:27] I was going to have this be the infrastructure cluster and run all my high performance stuff
[00:30:32] there, right? So that would be Elastisearch and Grafana and, you know, all of those kinds of
[00:30:38] things. And then to, you know, and then have this, you know, have my other clusters depend
[00:30:45] on the registry running in there. Well, another thing that I could do for that,
[00:30:51] I'm going to get a bit of a tank with a person.
[00:30:54] Yes.
[00:30:55] So,
[00:30:57] so one of the things that I'm considering is first of all,
[00:31:06] I think,
[00:31:06] I think that the VM thing needs to be re-examined.
[00:31:10] I think that virtual machines have come a long way,
[00:31:15] particularly with the KVM technology.
[00:31:16] And I think it's fair to say that,
[00:31:20] that the ecosystem for virtual machine management particularly micro virtual machines such as the
[00:31:26] ones using used to fulfill lambda like firecracker and stuff like that these are super duper
[00:31:31] tiny instantly booting uh virtual machines not vagrants i didn't say vagrant firecracker
[00:31:38] so the technology with regard to virtualization yeah the technology with regard to virtualization
[00:31:45] i i have not read ever i've seen at the beginning of it and it's a rust project and it's really
[00:31:50] great the the load that the load times that i read about in firecracker are so substantial i
[00:31:58] mean it can it can bring up an entire vm in less time than it takes kubernetes to allocate a pod
[00:32:05] that's how fast it is and that technology is going to take a huge chunk out of the kubernetes
[00:32:13] ecosystem, in my opinion. Because at the end of the day, I don't want a container. I don't want
[00:32:19] a complicated pod with a bunch of ephemeral shit that has persistent volumes written all over
[00:32:26] creation. I want a VM that I control, that I know the storage and where it's at. And I want to be
[00:32:31] able to replicate that VM instantly. And that's exactly what Firecracker is. It's about VM. So
[00:32:38] this is what i'm going to predict kubernetes is going to see i mean it's already starting to see
[00:32:44] um kubernetes is already starting to see a a drop in now when you read the firecracker stuff this is
[00:32:52] the thing i have to keep reminding myself so firecracker is primarily for lambda which means
[00:33:01] that you're going to read a lot of references to uh serverless computing and all that and
[00:33:07] serverless has been wildly dismissed as an as an it architecture it's just got too many problems
[00:33:13] as a fundamental architecture and i don't want to get into that right now but it's it's a fail
[00:33:19] it's a massive fail for many reasons um that usually have to do uh uh yeah the so if you think
[00:33:26] of firecracker the the word you should think of when you think of firecracker is micro vms
[00:33:31] So micro VMs are faster, safer, and more independent than, and you can put BSD or Windows
[00:33:40] or whatever you want on there, than containers.
[00:33:42] In fact, one of the other things I like about micro VMs is that micro VMs actually allow
[00:33:48] the full integration of BSD Unix systems in addition to all the other stuff.
[00:33:54] The containerized world is 100% dependent on Linux, and I don't like where Linux is going.
[00:33:58] I think this stuff happening with BSD, with Unix, and other stuff like that is going to go in different places.
[00:34:06] And I think that the future is going to be micro VMs and VMs, so micro VMs versus containers.
[00:34:12] And here's the thing.
[00:34:14] As micro VMs become more powerful, we're talking about, I mean, you can do things with micro VMs.
[00:34:19] Containers can't even dream of doing.
[00:34:21] You can virtualize the entire network layer.
[00:34:24] You can virtualize the entire storage layer.
[00:34:27] You can Pixie boot and TFTP boot and all that.
[00:34:30] You can do things that containers can't even dream of doing.
[00:34:33] And you do it all without the hassle, particularly if you have, they can run as non-root.
[00:34:39] Yeah, exactly.
[00:34:40] So to me, the future is actually not Kubernetes.
[00:34:46] I'm going to say it.
[00:34:49] The future to me, Kubernetes, I think, is going to fade away.
[00:34:55] I think it's, I know we're right in the beginning
[00:34:57] of KubeCon coming up here.
[00:34:59] And what I'm trying to tell you is that I'm kind of glad
[00:35:03] that I went through all this hassle with Talos
[00:35:05] because Talos is in a very convoluted, wonderful way
[00:35:10] is good for Netflix.
[00:35:13] It might be good for Netflix for what they want to do
[00:35:15] if there's lots of microservices, right?
[00:35:17] There's one thing that Kubernetes is really, really good at.
[00:35:20] Orchestrating containers.
[00:35:21] That's it.
[00:35:24] If you have a bunch of containers and you've chosen...
[00:35:26] And by the way, most of those containers contain applications.
[00:35:29] Yeah, there's Fargate using Firecracker.
[00:35:34] Right, so I think what's going to happen...
[00:35:38] I like the sound of virtualized networking layer.
[00:35:40] Oh my God, yeah, it's totally...
[00:35:42] It's the stuff that you can do...
[00:35:44] So the virtualized network layer allows you to do VLAN tagging
[00:35:47] and all kinds of shit.
[00:35:48] Try that with a container.
[00:35:53] try try to create try to create if try to create a vlan as a service
[00:36:00] deployment on containers no just no and by the way the idea of running a vm inside of kubernetes
[00:36:10] is fucking laughable cube cube vert or cube libium or whatever the fuck that is is the stupidest
[00:36:17] project that's ever came out of the kubernetes world i hate it i hate it and it flies in the
[00:36:22] face of practical thinking and i just don't understand why somebody anybody thought that
[00:36:27] would ever be a good idea the only reason it exists is because somebody was annoyed
[00:36:31] that they couldn't run their vms because they were only given access to kubernetes
[00:36:35] and they're like shit what am i going to do here i can only use kubernetes okay
[00:36:39] well let's see if i can bypass everything run uh you know a vm with privilege mode
[00:36:45] in a container and get to get to the underlying os it's totally stupid it's absolutely stupid
[00:36:52] i'm sorry if you know you i think the people are probably wonderful people i'm not attacking you i
[00:36:57] just think that project is totally brain dead and the the projects uh linux net s maybe already
[00:37:05] virtual exactly so so i i think uh file does a lot of the ecs like workloads but they already
[00:37:13] to push a new machine product based on firecracker i i think i think that micro vms uh you know
[00:37:22] forget about serverless okay micro micro vms all by themselves destroy containers as an
[00:37:30] architectural deployment model destroy it i like completely destroy it the the what's what we're
[00:37:37] seeing with firecracker is the beginning of micro vm existence and orchestration and that
[00:37:44] is going to make kubernetes look like your old decrepit you know
[00:37:51] 1970s uh you know mainframe you're still probably going to need it though you're going to be totally
[00:38:01] dependent on it so uh uses runc directly in the middle areas yeah well and there's there's a
[00:38:09] there's a bunch of stuff that's using runc directly these days and i still think containers
[00:38:13] are a thing obviously uh is eppf is a network layer yeah i don't know about that yeah i mean
[00:38:23] the real question is whether that all of the hacks to networking that are happening in the
[00:38:29] eBPF space are going to ever catch up with virtualized networking that already exists
[00:38:37] in the KVM space because they've already covered, they've already figured this problem
[00:38:42] out for the virtualization world.
[00:38:44] They've been doing it for years.
[00:38:46] So why are we reinventing an entire network layer in eBPF just because we want containers
[00:38:53] to be able to play because containers are in user space, containers are in user application
[00:38:57] space?
[00:38:58] Why not focus our energies on the stuff that we're already good with, which is virtualization?
[00:39:02] And why don't we turn virtualization into, you know, slim it down, put it on a diet?
[00:39:08] Because before, you know, ESXi was nowhere near what you're going to get with micro VMs.
[00:39:13] So I think, bottom line, if you're doing anything with microservices and containers,
[00:39:19] you need orchestration and high availability, and you want a lot of pieces of middleware
[00:39:23] and a lot of moving parts, including stuff that has internal databases, then Kubernetes is fine.
[00:39:28] Kubernetes is not the place to do mainstream machine learning.
[00:39:31] Most mainstream machine learning is going to need a much longer runtime, a much higher
[00:39:36] stability in terms of runtime, but not concurrency, right?
[00:39:42] We don't need a lot of concurrent access to batch jobs that are processing really big
[00:39:47] machine learning jobs.
[00:39:48] The architecture doesn't make any sense in Kubernetes to do that kind of thing.
[00:39:55] You can do it to a degree and we are doing it.
[00:39:57] I'm currently being paid to help maintain a cluster that that's apparently where we I still, as I said, I don't think there's almost I don't think there's practically any machine learning jobs that are running in our Kubernetes cluster.
[00:40:08] What they're doing is they're running them in our batch cluster, our big old, big ass PBS, massive 20,000 node.
[00:40:16] I'm not even exaggerating.
[00:40:18] One of the top five biggest in the world if it was made public, which I can't talk about.
[00:40:22] That's why I can't tell you the name of my company.
[00:40:26] And it is running, almost all of it is running large, large, large batch jobs for machine learning all the time.
[00:40:35] And then we have Kubernetes that ties into that to get the data to report on what the batch jobs are doing and all of that stuff.
[00:40:44] And that's what Kubernetes is for.
[00:40:45] Kubernetes, in that sense, is a great big piece of middleware to the other big, I mean, in the macro sense,
[00:40:52] The batch processing is like the underlying chugging along hard work of machine learning.
[00:40:57] And then you've got dealing with the models and testing the models, the output of the machine learning models, the output models, not the input data.
[00:41:07] They have that stuff.
[00:41:09] You can use TensorFlow.js and make that available to anybody online, but that's providing a service.
[00:41:17] And that's like a microservices thing, and that's a Kubernetes thing.
[00:41:21] So I got to tell you, I've been pretty good at predicting things over the last few years.
[00:41:38] The only thing I didn't predict well was virtual worlds, which strangely enough kind of failed.
[00:41:44] And then they came back in the form of online video chat now.
[00:41:49] So now they're really huge again.
[00:41:51] and i i soaked like three years into getting into second life and building out worlds there and
[00:41:55] everything i was really into it but i picked i predicted the internet stuff a good six years
[00:41:59] before it happened and i got ready and i started learning how to bottom line i know how to pick
[00:42:04] tech and i'm telling you the core architecture of kubernetes is flourishes when you're dealing
[00:42:12] with containers and microservices as soon as it's it's just a it's at the end of the day
[00:42:18] it's just a big middleware engine that's what it is uh and if you're using it at anything other
[00:42:23] than that you're probably outside of the boundaries of stuff and you should probably look for something
[00:42:30] else so machine learning should probably be in the be going in the extremely unsexy open pbs
[00:42:36] uh and i cannot wait to play with this nobody's talking about these big ass batch processing
[00:42:43] systems right now because they are the workhorses of the world and they're getting shit done all
[00:42:48] over the place uh as an it engineer i think there is yes so let me get back to that actually uh so
[00:42:55] let me uh i'm gonna i'm sorry i kind of got on a tangent i was writing here and then i kind of
[00:42:59] got distracted uh by this explanation of of why i'm moving off talos so let me just wrap up this
[00:43:06] video so there's several reasons for getting off of talos the the first one is it just doesn't work
[00:43:13] on the Mac minis is too problematic with Pixie Boots. I mean, that's the main reason, right?
[00:43:20] And it might work for other things. But the second big reason that I've been really thinking about
[00:43:28] hard, this is really, this is the whole point of this exercise is it causes you to think about
[00:43:32] your tech decisions as if you were doing them for a company. So you can really dig into them and
[00:43:38] and understand why you're doing this and what is going to use it, right?
[00:43:43] As opposed to just, oh, hey, look, we can run VMs inside of Kubernetes.
[00:43:46] Isn't that cool?
[00:43:47] I don't give a shit about cool.
[00:43:48] I give a shit about productivity for specific types of applications and use cases and case
[00:43:54] studies and things like that.
[00:43:55] And I personally do not think that Kubernetes is the best place to do anything but microservices.
[00:44:03] So that's fine.
[00:44:04] That means if you're CPU bound, great, right?
[00:44:07] Do I have the reason I that I'm going through this is I was like, oh, no, I can't do machine learning on these Mac minis because they're just CPUs.
[00:44:13] They don't have GPUs on them. Right. Well, the more I've been realizing that that, frankly, honestly, I I I am not prepared to do this yet,
[00:44:23] but I'm on the edge of pulling my recommendation for Talos entirely because I think it's based on a fundamental flaw in architectural meta trends.
[00:44:36] And I do not think that the industry will ever go for having all of your infrastructure managed by Kubernetes.
[00:44:47] I do think that there is going to be a niche group of people.
[00:44:52] And for this, I would be willing to possibly get on board with this.
[00:44:57] And this is one of the reasons I still like Talos and Sedaro.
[00:45:00] If you want turnkey Kubernetes, Talos and Sedaro are the way to do it.
[00:45:04] The problem is that you have to have the hardware to go with it, and I don't mind telling people my business idea that I had before that I was going to maybe throw at Talos is, and if they're not already doing it, is to ship, you know, do an oxide computing and to ship Talos on hardware already or say, okay, here is a preferred list of, you know, hardware devices that you could put a Talos cluster on easily.
[00:45:31] you know you go turn it on uh the immutable os i think the immutable os promise is i think
[00:45:39] they're on the right path i still think they're on the right path but i don't know that it is
[00:45:45] going to be as significant as the micro virtualization is going to be and i it's kind
[00:45:52] of a race isn't it it's kind of a race because if the micro virtualization it turns out that it's
[00:45:59] just so easy i mean seconds to fire up a thing then what's the whole point of of all those case
[00:46:05] studies for the talus and scenario stuff what's the entire point now you've got kubernetes that
[00:46:09] you can take with you anywhere you want and and and that is really the only way i would use talus
[00:46:15] now if i was going to do talus again this is what i would do um if i was going to do talus again
[00:46:21] what i would do is i would say because the whole idea is that everything's taken for you is black
[00:46:26] box, right? That means whether they want to admit it or not, because they just barely had a beta
[00:46:30] support for NVIDIA, because they don't do GPUs. They're like, why are you needing a GPU on
[00:46:34] Kubernetes? It's Kubernetes, it's microservices. It's not, what are you doing, machine learning
[00:46:37] model? You're probably doing it wrong, right? So the base of that architectural decision in making
[00:46:41] on Talos and Sideros part is already well-founded. They're like, why are you doing that? It's
[00:46:45] probably not the place you should be doing that. I think the safety and reduced attack service is
[00:46:50] fine. So this is where I think Talos could really be interesting. So let's say, and I still want to
[00:46:55] do this, right? I don't have the money for right now, but I want to buy, I want to do a series on
[00:47:01] building a Talos cluster where you start by picking the hardware. So I want to buy like,
[00:47:07] I don't know, maybe six or seven, eight, um, Tal, uh, Optiplex, uh, you know, there you can pay,
[00:47:15] you can, you can create a really kick-ass, highly performant, uh, Talos cluster on six
[00:47:22] Optiflex is for under a thousand dollars under a thousand dollars and it would kick butt against
[00:47:27] the Raspberry Pi equivalent and and then what you do now you have a hardware that already has
[00:47:34] um god you know what I almost have that
[00:47:37] I'm just thinking about this
[00:47:43] I just had a breakthrough I gotta act on this thought before it leaves my brain because because
[00:47:50] i'm old what if we did this what if we did this oh my god i only need two more
[00:48:05] i only need two more
[00:48:08] what if we did this where am i going to put all this hardware though
[00:48:17] Actually, I know exactly where I'm going to put it.
[00:48:18] Oh, as I said, I think Talos has a sweet spot
[00:48:23] and its sweet spot is, you know, turnkey Kubernetes on-prem.
[00:48:30] And that is its sweet spot, right?
[00:48:34] Kubernetes is still going to have relevance
[00:48:36] and having turnkey Kubernetes on-prem
[00:48:38] is still very, very valid.
[00:48:40] But check it.
[00:48:44] What if I did this?
[00:48:47] What if I did that instead?
[00:48:49] As my training cluster.
[00:48:52] As my Talos cluster.
[00:48:54] I could make a separate Talos cluster out of it.
[00:48:58] I already dropped the money on these Optiplexes here.
[00:49:02] And I have the three Optiplexes that I have to have.
[00:49:10] I bought these to manage the mini Kubernetes cluster
[00:49:12] because they have 3,600 IOPS.
[00:49:14] You have to have disk ride speed to do control planes properly.
[00:49:17] So I have to have those.
[00:49:18] All I need, if I buy three more Optiplexes, I actually don't even need three.
[00:49:24] I could get away with two.
[00:49:25] I like having at least three nodes, though.
[00:49:28] It's really not useful to have less than three nodes.
[00:49:31] So, damn.
[00:49:35] If I bought three nodes, I have the network space over here in this unmanaged
[00:49:44] switch if i buy three more nodes and i put pbs on here without having it's good pbs doesn't need
[00:49:49] a control plane holy cow i think i just figured out a way to do this so we can still do talos and
[00:49:58] do it properly so talos is not going to work on a mac mini no surprise there everyone's like no
[00:50:05] dummy but i thought i would try because you know so um this would mean that plex 3 would be
[00:50:19] would just just be trident 1 through 6 and and trident is what they exactly what they sound
[00:50:24] like big hefty gpu systems with lots of terabyte space they're they're custom made for pbs batch
[00:50:29] processing that's exactly what those gaming systems are going to be fantastic for and all
[00:50:33] that GPU can go to go to good use so I can put PBS on there PBS doesn't have a really high
[00:50:40] performance you know massive HA top front end as far as open EBS as far as open PBS is concerned
[00:50:46] as far as I know because it's it's it doesn't that it doesn't do that that's what kubernetes
[00:50:50] is for it so you know I can build interfaces into to kick off my batch jobs and stuff
[00:50:55] um and talus is a linux distro for uh talus is a special linux distro to run
[00:51:02] sidero labs which is the thing that's going to run on on a thing so so i i am
[00:51:08] i'm for my wife's going to kill me i actually have space for that i have space for that because
[00:51:16] i just need those last three so that might be the read the revival of you know if we do that
[00:51:24] then we'll actually have two clusters too you know what else we could do with that
[00:51:27] we could make the talos cluster which is going to be really this is going to be super duper
[00:51:35] highly performant because it's going to be all on ssd all the disk is going to be ssd if i do
[00:51:40] local attached storage or if i set up a storage class that combines these we can make this the
[00:51:45] talos cluster and and then this because i still want to do turnkey okay so let me just cut to the
[00:51:52] chase again the best possible way to do cedar labs which on metal is is i think on multiple
[00:52:02] relatively humble uh machines and that have netboot tftp right and if i do these optiplexes
[00:52:15] this way i can have these things do the netboot and then it gets past the mac mini problem
[00:52:19] the Mac mini problems, which can't boot up Pixie. So then I, I don't even need to put Pixie on here.
[00:52:24] That's what's so cool. I don't have to do the, the iPixie chain boot or anything. I just go into
[00:52:31] the BIOS. What I need to test on this. In fact, I just, I just realized I got to test this like
[00:52:35] immediately. So before I buy more of them, um, if we put, if I've set up the DHCP server, which
[00:52:42] is the original plan, that's why I have one of the reasons I have air gaps. So I can run two
[00:52:45] different DHCP servers, one from OpenSense for my family and then one for my internal lab and then
[00:52:50] and not have them overlap. If I set up a DHCP server on here, oh, we're going to go, we're going
[00:52:55] to go, I just, we're going to go back to that. I got kind of double sidetracked on this. So, so we
[00:53:01] can actually put Talos on here. We can put Talos on these three systems. That'd be my Talos cluster
[00:53:05] and we can test that out fully. And then we're not, we're not crossing the streams. We're not,
[00:53:10] we're not pushing talos outside of what it's supposed to be good at another thing about that
[00:53:16] too is we can you know i can just see already i'm going to need another machine bigger than this
[00:53:24] i need to add more ram here yeah i have 28 cores here i i should i should probably put more core
[00:53:31] more ram in here and bump this up so we can put firecracker on here to run micro vms and then we
[00:53:38] to play around with micro vms versus talos so talos is like turnkey kubernetes um on-prem and and
[00:53:45] i do have room in this server to add so i'm thinking about how i'm going to grow this server
[00:53:52] i could put i mean right now it's got 28 cores 120 gigabyte of ram it has up to 26 gigabyte ram
[00:53:58] so if i double the ram which i think is like 12 bucks it's like old ram if if i added more ram to
[00:54:04] to it is i could i could probably push that up to i'm guessing like 120 130 uh vms and especially
[00:54:11] micro vms right and micro vms that have fractional cpu by the way and they're no it's the rr ram
[00:54:18] actually i take it back um i don't know i need to figure so i'm going to keep building up this
[00:54:24] vm server and then we'll have a talos server as well uh talos is all about running on you know
[00:54:31] Kubernetes on Metal. That's the whole point. So, you know, it's like, which one's going to cost us
[00:54:36] more? This is going to cost more money for sure. In fact, I mean, the $400 it takes for me to get
[00:54:41] three of these nodes for the Talos server is going to be way more than the RAM and additional CPU to
[00:54:47] run some VMs from a Firecracker, you know, micro VMs on here. It's going to be way... Again, I'm
[00:54:53] just coming to a conclusion here that's supported by the facts of my experimentation. And that is
[00:54:59] that the future is very likely going to be micro VMs over containers they'll be together for sure
[00:55:06] but um when it comes to architectural deployment for an enterprise uh
[00:55:13] i mean the entire cloud is based on um yeah i i'm glad you said that i the the entire cloud
[00:55:25] industry uh is based on um turning extremely performant virtualization and and there's big
[00:55:36] big money in that technology so that's why you see amazon doing firecracker and things like it it's
[00:55:42] it's there's a lot of lot of attention on it because because they know it uh also is tracking
[00:55:49] along those lines i think she is too actually and i think you can hear you can hear i mean i know
[00:55:54] that she's this way she's into the rust thing lately and firecrackers on rust um my that's the
[00:56:00] thing so the micro vm concept is relatively new i mean i i don't think firecrackers even been out
[00:56:07] more than a year but people are seeing i i think the industry has seen that virtualization beats
[00:56:14] containerization hands down and i mean you you you even see remnants of this architectural
[00:56:21] actual reality in the fact that podman makes sure to include systemd and a proper system ctl in it
[00:56:29] to its containerization because as they said and i read this exact thing some people who run
[00:56:33] containers want to simulate an actual machine well there's nothing better than a microvm to compare
[00:56:38] that to when you have a microvm you have a fucking machine and so i i could see uh this virtualization
[00:56:48] going uh you know the fact that amazon's on board with this is is already a huge thing i mean you
[00:56:55] you definitely will have both i'm not saying it has to be either or i'm saying that it's sometimes
[00:56:59] containers at the end of the day containers are for applications can we just can we just admit
[00:57:04] that right containers have been abused so much and turned into so many other things besides what they
[00:57:12] are the containers are for applications the best possible container you can have is a front from
[00:57:18] scratch binary that has a very minimal docker file to even make it right that's it and they're
[00:57:25] they've always been about simplifying applications and bringing together the pieces of an application
[00:57:29] the fact that it happens to run an operating system and feel like a separate machine
[00:57:34] has always been an add-on or an extra and i feel like the whole industry has come to depend on that
[00:57:41] including me i mean last year i was all about making workstation containers and i was teaching
[00:57:46] the Linux beginner boost from podman and i was saying okay hey look this is your fastest way to
[00:57:51] get a linux terminal and it is to this day it still is in fact when we do the boost next year
[00:57:56] that's what we're going to do we're going to do all the four different ways to get kubernetes to
[00:58:00] get linux i'm sorry to get a to get a unix command line you know from your command line
[00:58:05] on a mac from a vm from a container or in the cloud ssh those are the main ways to get to get
[00:58:11] a hold oh and installing on your own machine i think that's five so the five ways to get
[00:58:15] get linux that's that's going in the boost by the way so um that's going to be uh in next year's
[00:58:23] beginner boost uh that's we're not going to go programming it we have its own boost so um and
[00:58:29] this is real this is related to the title this is like where you should you know what you should
[00:58:32] learn next um and and i do think rust is going to be here to stay um i i think as i've said i've
[00:58:41] always said i've always said this people are going to say but you hate rust and i do hate rust i
[00:58:46] mostly hate the rust community because they're just full of liars but there there is definitely
[00:58:51] going to be something like a vm hub there will be i don't know how i think cloud init is going
[00:58:56] to be really huge in that space something like cloud init um is already playing in that space
[00:59:04] it's another reason that i think red hat's going to fall out of favor i still think red hats go
[00:59:07] there, but Ubuntu, Canonical's cloud in it is huge in the containerization space and virtualization
[00:59:15] space. And it's entirely, it's, it's, it's whole focus has not been on containers and stuff. It's
[00:59:19] been on, it's been on how do we get our Ubuntu server up and running the fastest way possible.
[00:59:25] And, and that's where, I mean, whether you like it or hate it, that's where cloud and it comes
[00:59:28] from. And I feel like Red Hat has really bought into this whole open shift Kubernetes view of the
[00:59:36] world perhaps more than they should have frankly uh because the stuff that they're doing with
[00:59:42] virtualization right now just completely dwarfs what's possible with kubernetes um so so yeah i i
[00:59:50] kind of see the right and and then you know the machine learning in me guy in me knows that
[00:59:55] kubernetes can do machine learning but it's not the best place to do it the best place to do it
[01:00:00] is to put it on a big ass machine and let it run for a long time and that's batch and i think batch
[01:00:05] processing needs to get some love and and i am going to set up open pbs and i am going to spread
[01:00:11] the love for open pbs that nobody talks about or knows about uh because it's big and boring nobody
[01:00:18] cares the biggest the biggest infrastructure in the world and nobody even talks about it
[01:00:24] uh they don't even talk about this this runs open pbs runs the biggest compute node collections in
[01:00:35] the fucking world and nobody knows about it.
[01:00:37] So
[01:00:38] Scalebit supports millions
[01:00:41] of cores with fast job
[01:00:43] and minimal latency tested beyond
[01:00:44] 50,000 nodes.
[01:00:46] 50,000
[01:00:49] nodes!
[01:00:50] You can't even run 300
[01:00:55] Kubernetes nodes without it
[01:00:57] falling on its face.
[01:00:58] And everybody reminds me in here all the time that
[01:01:01] the practical limit for a Kubernetes node
[01:01:03] is about 300 or 400. And then
[01:01:05] And even then, if you're doing stupid shit like, you know, Cubevert, you're, you know, who knows?
[01:01:10] You can't even do that.
[01:01:11] And the overhead and the complexity of the networking and everything is so high that it's just not really worth it.
[01:01:19] I think Excalibur, yeah.
[01:01:21] Yeah, I actually need to make a link to it.
[01:01:23] I have several, but I'll give you this one.
[01:01:31] Copy.
[01:01:34] yeah you can if you go over there by the way you can actually like
[01:01:37] uh susie has a micro van manager they already have one
[01:01:41] wait firecracker it's not from susie what is that they have a firecracker manager
[01:01:48] virtual machine monitor for creating micro bms yeah i'm telling you man i think micro bms are
[01:01:56] the future I do and I mean by in hey there you are anybody wants it's kind of fun isn't it you
[01:02:04] kind of look around and see where you are isn't that fun yeah and I um I mean my job my job is to
[01:02:16] do kubernetes and and I told my manager point blank the other day I know this is going to sound
[01:02:21] really weird, but I think we should work to get off of Kubernetes. As many of our applications
[01:02:28] as possible, I think we should push people off of Kubernetes. I think we should push them to go
[01:02:33] to batch, which they're already using, to go into the cloud. If they want Kubernetes, the cloud is
[01:02:38] great for that. But we should dissuade them from doing things like Tekton, because Vertex AI and
[01:02:45] on or better in the cloud anyway. And if they want a truly on-prem cluster, you know, if they
[01:02:53] want a true on-prem cluster, they should consider Talos for that. It's a turnkey solution. And the
[01:03:01] business model that I now probably don't want to participate in is, I don't know, I mean, I'll go
[01:03:09] ahead and say it. Well, at one point recently, I was thinking, man, there is a business model here
[01:03:15] to sell turnkey talos hardware to anyone so you could take turnkey talos hardware and set it all
[01:03:27] up so that it net boots and take a rack and get it all set up and sell that rack to companies
[01:03:34] and sell them an on-prem kubernetes cluster and if but if you look at oxide computing they're doing
[01:03:38] exactly the same thing but they're doing it with virtualization and i'm pretty sure they're using
[01:03:44] a firecracker. There's no way to know that. But they're doing the same thing, but they're doing
[01:03:49] it with virtualization and not Kubernetes. So if you want Kubernetes, and you probably do want
[01:03:53] Kubernetes, even with all this other virtualization stuff going down, it still does orchestration of
[01:03:57] containers better than anything else. Then selling a Talos on-prem Kubernetes cluster,
[01:04:03] I think is a very valid business model. You want Kubernetes? Here we go. We got your Kubernetes in
[01:04:08] a box. How many nodes do you want? You put all the nodes in there. You build it all up,
[01:04:14] the hardware for them. You get it all set up so that Talos just runs down there. All they do is
[01:04:18] turn the key when they get to work, and boom, they got a full on-prem Kubernetes cluster,
[01:04:23] just like that, with an API already defined. That, to me, is a valid use of it. And that is,
[01:04:32] by the way, data coming back home as well. Yeah. Well, I think on-prem, I've been saying on-prem,
[01:04:39] i i think i think on-prem is totally coming back and this has been a huge pendulum in the industry
[01:04:47] since the 70s you know decentralized centralized decentralized on-site off-site it's it's it's if
[01:04:54] you've been around the block long enough you've seen this like swing it just it just keeps swinging
[01:04:59] and everybody has they all a whole bunch of innovators are made and get awards and everything
[01:05:04] and they blah blah blah and then somebody else gets innovation for saying to go they go back
[01:05:08] it's like flares coming in style and going out in style every every like 20 years
[01:05:12] yeah so so and i mean you already see the trends companies have lost control of their
[01:05:18] cloud billing absolutely they have no idea what they're paying for and now in this tight economy
[01:05:22] that we're in they're like what the hell are we paying for right and like why can't we just run
[01:05:27] that on site and then enter a company like oxide oxide's like hey we got you right we got you you
[01:05:34] Do you want to run that big, fancy, expensive cloud at home
[01:05:37] where you pay once for the hardware
[01:05:39] and then you pay for the power?
[01:05:40] We got you.
[01:05:41] I mean, this is Brian Cantrell.
[01:05:44] So Brian, this guy's a fucking genius.
[01:05:45] I mean, talking about architects who predict the future,
[01:05:47] he's been tracking history on this thing
[01:05:51] for a very long time.
[01:05:52] And he's like, no, it's coming back on-prem.
[01:05:54] He made a whole company, bet it on it.
[01:05:56] This is all running off rust internally as far as we know.
[01:05:58] So I'm kind of interested in on-prem as a service.
[01:06:01] Actually, Basecamp, you guys know about Basecamp, right?
[01:06:04] uh yeah just rouse brian oh yeah yeah it's like you know this there's a really great article about
[01:06:14] oxides formation on i think bloomberg there's a guy out there who said that he literally said
[01:06:20] i would give brian cantrell money to do venture capital to do whatever he wanted and he took him
[01:06:25] up on it it was like he said independently and i it's kind of i have to find the article
[01:06:30] and I said okay this is what I think it's going to do this is where it's going to go
[01:06:33] so he's like oh it's going back on-prem uh and I'm but we're all watching them with great
[01:06:41] interest I want them to succeed but look at this man these are all vms do you see any containers
[01:06:45] in here nope these are all vms my friends and they're probably running micro vms and the key
[01:06:52] oh I haven't seen it I'm super interested in it so they have the whole networking layer and
[01:06:58] everything so basically this is like hey you know all those virtualization thingies with storage
[01:07:02] we're going to give you that in a box here you go here's your box it's nice and pretty uh oh that
[01:07:08] looks kind of cool too yeah so yeah i i think i think what i'm trying to say is i think that this
[01:07:19] is a thing oh there's my there's my neck here that's my vlan i did port based vlan um
[01:07:28] they have a Golang SDK, I know.
[01:07:30] And Oxide's going to have a Rust and a Golang SDK.
[01:07:33] So this, I mean, this is where it's going, right?
[01:07:37] So, and things like Firecracker are designed.
[01:07:40] In fact, I'm pretty sure Oxide is using Firecracker internally.
[01:07:43] I can't prove it, but I'm pretty sure that's what they're doing.
[01:07:47] And because they've been watching the Rust stuff a lot.
[01:07:51] There's the, and this, the reason that Chris is interested in Rust,
[01:07:55] my opinion is because of all this activity uh in the micro vm space with with regard to rust and i
[01:08:01] and i can't fault that that that is the sweet spot for what rust could be doing and just as
[01:08:08] long as people don't lie about linux being rewritten in rust and like that that's not
[01:08:12] what's happening what's happening is that they were being able you know rust is enabling uh
[01:08:17] enterprise scale development in the c space for development of micro vms and virtualization i
[01:08:22] I think Rust could be a really kick-ass language in the virtualization space because it has everything that it needs.
[01:08:31] When you're talking about really, really tiny footprints and you're talking about kick-ass speed and low-level management and all the things that Rust people love to talk about,
[01:08:40] who gives a shit if it's running as WebAssembly in a web browser someplace?
[01:08:44] i mean that's fine and all but where it really really comes in powerfully is as you know a new
[01:08:53] virtualization technology when i found out that core os and that kind of thing and that they tried
[01:08:58] to to rewrite docker and go i was like no no no no no that's a rust space it's very clearly
[01:09:04] a rust space let the rust people have their fun there let those people who love the over engineer
[01:09:08] shit and get all crazy let's let them play in that space because they will make us the most
[01:09:13] tiny and elite kind of micro vm kind of stuff and that's exactly what firecracker is uh see to
[01:09:20] describe rust enterprise scale c that's what rust is and look i can i can rag on the rust community
[01:09:28] and and all those other things and they do rub me the wrong way but this is where rust sweet spot
[01:09:34] is and to see chris jump into that space because of that when she says things like rust is the
[01:09:38] future. It annoys me because she doesn't qualify that. And so some middleware programmer who's
[01:09:43] writing Go applications for running containers is going to see that and go, oh, I'm going to write
[01:09:47] all my containers in Rust instead of Go. That would be a huge mistake, right? So Rust is the
[01:09:55] right tool for the job. And definitely Rust is absolutely the right tool for the job for this,
[01:10:01] for Firecracker. It's absolutely the sweet spot. This is why I have been watching the Firecracker
[01:10:07] project and oxide computing like a hawk because these two areas are the absolute killer apps for
[01:10:14] rust of all the things that and gamosa's fuzzing gamosa's fuzzing where he writes operating systems
[01:10:20] really fast uh and rust that he's sure are correct fuzzing like low level low level kernel level
[01:10:28] fuzzing and stuff like that this is by far the absolute niche sweet spot for rust because you're
[01:10:33] absolutely guaranteed not to make mistakes while you're doing your phasing fuzzing and getting
[01:10:37] false positives because you're the one who screwed it up because you wrote nse i i cannot i cannot
[01:10:42] overstate my support for fuzzing with rust like camoza does that is the in my opinion that is the
[01:10:49] number one killer app best niche use of rust i have ever seen you want to eliminate you want to
[01:10:56] absolutely eliminate any possible mistakes that you make um in order to get a solid test
[01:11:05] of low-level stuff in the kernel and things like that by writing your own operating systems and
[01:11:09] virtualizing that and that's what he does and by the way that's in the virtualization space as well
[01:11:13] so if virtualization is going to take over from the container space to back in the it architecture
[01:11:17] space rust is right there because right rust comes at the nexus of the kernel and the virtualization
[01:11:23] layer that's that's that's that's why we should be excited about rust being anywhere near the
[01:11:30] linux kernel because because it fits that and control talks about this in is it time to rewrite
[01:11:35] the operating system in rush which you know spoiler alert no he says but the layer that
[01:11:40] integrates with the kernel right there at that layer that boundary and and that you know creates
[01:11:47] things that are testing the kernel or integrates into the kernel that whole ebf ebpf space probably
[01:11:52] better to not write eBPF stuff maybe you should write rust stuff instead that's that's still in
[01:11:56] the kernel space and not in user land eBPF was forced onto the world basically because of
[01:12:02] containerization in my opinion and you know if we because they're like hey we want access to all
[01:12:09] this kernel stuff and now they've done it and they've made a huge mistake and i mean just watch
[01:12:12] chris own how many times has chris done a stream on owning clusters with eBPF vulnerabilities now
[01:12:19] you know so i yeah i this is this has been a fun thing to talk about for me but if nothing more
[01:12:25] this um has given me a yeah you can see your your cursor there thanks to our visitors there i see
[01:12:33] you there um uh i i it does it makes me stoked to killer money because because because here's the
[01:12:41] thing i have been pegged i'm rather famous for being a rust hater and i just want to say it
[01:12:49] if rust is synonymous with micro virtualization which i gives me goosebumps to think about it
[01:12:55] but i think it is i think rust is synonymous with micro virtualization
[01:13:01] and you know micro vms and that's my very layman's you know terminology for the thing somebody like
[01:13:08] chris could explain it much better than me but if that's true then one that's very exciting time to
[01:13:16] be a rust developer if you're gonna if you're gonna be in that space of virtualization and and
[01:13:20] two we need to be watching these micro vm things like a hawk because they're gonna take a significant
[01:13:27] chunk out of everything that's being deployed in kubernetes right now because all the that does
[01:13:32] no business being in kubernetes like cube vert for god's sakes is and all the networking hassles
[01:13:38] and all that stuff and you know metal will be and and all of that all the load balancing stuff you
[01:13:44] know by the way i've decided i am not using uh uh cube vert uh cube what is it cube vpn vpn anymore
[01:13:54] i'm not and craiger is going to really take exception is he listening is craiger there
[01:13:58] craiger is going to hate me for saying all this stuff because craiger craiger is craiger is hugely
[01:14:04] into the do all things Kubernetes space,
[01:14:06] one of the contributors and participants
[01:14:08] on the cluster CTL.
[01:14:09] I think the entire cluster CTL movement is misguided.
[01:14:13] I think the entire thing,
[01:14:14] I now feel I can safely say,
[01:14:17] I feel like the entire cluster CTL movement
[01:14:20] is off the rails on the wrong track.
[01:14:22] And I still think that it needs to happen
[01:14:26] because we have these Talos kind of things
[01:14:29] happening over here.
[01:14:30] That's what these things are, right?
[01:14:32] I still think we need to have turnkey Kubernetes solutions that are going to require the management of hardware.
[01:14:41] And you're going to start to see, I mean, if Talos is not already using eBPF to manage the kernels on the machines that it runs on via Talos Linux, I would be really surprised.
[01:14:54] And there's going to still be a need for that.
[01:14:57] There's still going to be a need for that eBPF.
[01:14:59] So eBPF is probably valid, but I feel like that it's going to remain a niche space.
[01:15:07] And we're going to actually find out here because we're going to make a decision.
[01:15:14] Is it easier to do Terraform or Ansible and fire up an entire Kubernetes cluster and
[01:15:21] pre-configure it through, you know, infrastructure as software from Ansible, or is it faster to set
[01:15:30] up a Talos cluster? Which one's faster and more likely to be secure? You know, Talos, so we're
[01:15:38] going to test that. We're going to test that, so stay tuned, I guess. I mean, not tonight, but
[01:15:43] immutable clusters, immutable clusters are not a bad thing, but in order to have immutable
[01:15:51] clusters, you have to have the eBPF layer long term. Because how else are they going to deal
[01:15:56] drivers and stuff? How are they going to communicate with the kernel? How is it going to truly manage
[01:16:00] that hardware? They've got to manage that hardware and they've got to create driver support
[01:16:05] and all of that stuff. They've got to do that. Yeah, I think there's a few people that are
[01:16:13] thinking this way and Tony Faust is one of them. And by the way, I am not like shitting on
[01:16:18] Kubernetes. I'm just saying, it's like what I do with Rust. It's like, use the right tool for the
[01:16:22] job. Kubernetes is not the right tool, in my opinion, for large, long-running machine learning
[01:16:29] jobs and for highly persistent applications. It's just, it never was the right tool for that job.
[01:16:35] And, you know, there are other tools out there that people have been ignoring and
[01:16:40] uh, to have the, to have this, well, I, you know, uh, it's funny because when Nova got on the rust
[01:16:47] thing, I was kind of annoyed and, um, and I, I, it still had not come around to, I don't even know
[01:16:56] if she's thinking about the micro VM thing. I think she might be though. I haven't seen her say
[01:17:00] that, but, but just for my own experimentation in a home lab. And so let's like bring this full
[01:17:05] circle. I wouldn't have had any of these insights myself if I had had really created a diagram and
[01:17:14] started drawing out my own architecture and thinking as an infrastructure engineer, what
[01:17:20] makes more sense, right? So what is easier? How can I be lazier? And you don't have those thoughts
[01:17:29] unless you have a system that you care about. I mean, the whole air gap thing was a huge part of
[01:17:35] that um you know the tells so as you start to think about these things you're like god why don't
[01:17:40] i just i mean when i came to the realization it's just easier for me to run an actual kvm with lib
[01:17:44] vert not even using proxmox or anything and i can do that remotely you guys have seen this right
[01:17:48] i'm really proud of this but i can go i can go over here and i can run my vert my vert manager
[01:17:55] from here and it pops up over x11 and i have my liver i didn't need proxmox or anything
[01:18:02] i can double click on it i can open up this is my my virtual machine over here and now i've got it
[01:18:08] if i don't want libvert uh over here i can just run uh uh vert uh vision uh viewer and on number
[01:18:16] eight and just pull up my my thing right away this this kind of stuff that i just did
[01:18:21] there's no way a container could ever be involved with this so you know i mean
[01:18:28] no, it's like so much simpler to deal with this kind of thing using these methods. This is a
[01:18:36] machine that's like four hops away from the Windows machine that I connected to it from.
[01:18:39] And yet that display was just showing up on XL. Now I could use VNC, support VNC and all those
[01:18:47] other things. But the reason I brought up that example again is because I would not have seen
[01:18:52] the laser option had i not tested things so the takeaway there's a lot of things here i've talked
[01:19:00] about but but the takeaway in terms of being an accompanying infrastructure engineer and i did
[01:19:04] start writing on that book what i do that i do want to write some more on before i go to bed
[01:19:07] um is that a big piece in your evolution of of of your engineering education is an investment in
[01:19:16] your own home lab and an investment in asking questions, uh, about what would be a more efficient
[01:19:23] way to do it. And the more that you experiment on your jalopy, you know, in your corner over here,
[01:19:30] um, the more you're going to discover things and you're like, wow, well, why don't I just do that?
[01:19:36] In fact, I, I told the story before, but I got pegged to be the corporate mail administrator
[01:19:44] because I was running my own mail server at home in 2000, 2002 or something.
[01:19:48] And they lost their guy.
[01:19:51] And they had me, they said,
[01:19:53] has anybody got any SMTP mail, send mail experience?
[01:19:55] I said, well, I'm running my own send mail server at home.
[01:19:57] And I went, you're the guy.
[01:19:59] And so because I had a home lab
[01:20:00] and I had been experimenting with these things,
[01:20:02] I was able to get that job and step up.
[01:20:05] Honestly, it just meant more responsibility for the same pay.
[01:20:08] But whatever.
[01:20:12] I mean, eventually, I want to hope that I got more out of it later, long term.
[01:20:16] But it definitely meant that I was able to do it.
[01:20:18] And, you know, I did get, you know, good reviews and stuff at that company.
[01:20:23] I always did.
[01:20:23] But so having a home lab is a part of that.
[01:20:27] And another thing I just want to, before I end the YouTube video here, is, you know,
[01:20:34] just in the process of talking through this with this community, which is really great.
[01:20:37] If you haven't found, I used to go to the Linux meetup and we would bring rigs in.
[01:20:42] We would bring our rigs in to the meetup and talk about them.
[01:20:46] And we would talk about what we had done and stuff.
[01:20:47] And we were basically doing what we're doing on Twitch just without the ability, you know, just in person.
[01:20:54] So if you haven't found a community to run your ideas by, you need to, I would suggest probably finding one.
[01:21:01] Look at these cute icons from all you guys.
[01:21:03] It's fantastic.
[01:21:04] I'm so glad you could come on in here and share your icons there.
[01:21:07] Whoever, again, whoever gifted me, I don't know who did it,
[01:21:11] but somebody gifted me a free year of Excalibur.
[01:21:13] And I just want to really thank you for that.
[01:21:14] That was like an $80, $70, $80 purchase.
[01:21:17] And I really appreciate it.
[01:21:18] I absolutely love this.
[01:21:19] And I'm actually going to get rid of my whiteboard over here.
[01:21:21] I am.
[01:21:22] I'm going to put a fireplace on the TV in the back, in the background or something.
[01:21:29] And then that whiteboard will go away.
[01:21:32] We spent all that time out doing an IRL stream
[01:21:34] to go buy the whiteboard,
[01:21:35] and then I'm going to get rid of it now.
[01:21:36] This whiteboard is just so much better.
[01:21:38] I love it.
[01:21:40] You can draw things so easily on it.
[01:21:41] So I know.
[01:21:44] I have like five tablets someplace.
[01:21:48] I got to go find them and get it in here.
[01:21:50] Then I could just do the tapping thing.
[01:21:53] But you know what's so crazy is these use Bezier curves,
[01:21:56] so they're not even that hard to administer by yourself
[01:21:59] just using your mouse.
[01:22:00] They're really, really easy.
[01:22:02] I love it.
[01:22:03] It's one of the greatest tools I've ever seen.
[01:22:06] And I was a big Drawdio fan,
[01:22:08] but the reason I like this more is it's more loosey-goosey.
[01:22:11] It's more artistic.
[01:22:11] And I actually really appreciate that personally.
[01:22:14] So I think that's probably the end of this video for right now.
[01:22:18] Maybe the end of the stream.
[01:22:20] But I did want to talk about this some more
[01:22:29] and explain why I'm dropping towel.
[01:22:31] Actually, by the end of the stream, I'm already concluded I'm going to be adding Talos back.
[01:22:35] Let's go ahead and add it on here, shall we?
[01:22:37] Yeah, let's add back a Talos cluster.
[01:22:42] So, we'll surround this guy.
[01:22:46] I mean, I don't know if anybody wants to watch this, but we're going to go add another box.
[01:22:53] We'll add another box around this.
[01:22:56] This is going to be my Talos cluster.
[01:22:57] I'm actually going to do it.
[01:22:59] i'm going to drop another 400 bucks just to test talus because i i want the turnkey talus thing to
[01:23:04] be a thing actually as i said i still want to be able to make them build a rack of a talus server
[01:23:09] if you could like basically duct tape these optiplexes good night jw uh apple sells these
[01:23:17] called air tags they no longer lose those devices air tags oh right air tags really that's a thing
[01:23:27] um yeah so this is going to be the talus cluster and it will be my final cluster i promise
[01:23:38] so i don't know where we're going to put it this is going to be talus so that's cool because then
[01:23:47] we could have pre-made icons oh i know they do they have a lot of great icons i just i like
[01:23:53] making my own icons that's half the fun so um i don't know where to put this i'll find some ways
[01:24:01] to put this later um but this is going to be talos and it's going to be properly managed talos
[01:24:07] with like turnkey stuff because i actually do want to go through the process for people that
[01:24:11] want to build a kubernetes cluster what i was going to say in the evolution path so let me let
[01:24:16] me finish up on the evolution thing so the first thing you should buy so uh you know what uh to get
[01:24:24] when and i already wrote this but i'm gonna i'm gonna write it again so the first thing you need
[01:24:29] is a computer so the first thing you need is just a regular computer uh you know regular uh
[01:24:37] Mac or Windows computer just for, you know, for gaming and, you know, computing and internet and
[01:24:50] all your needs. If you don't have that, then with admin, you should have admin access to it, okay?
[01:24:57] That's the first thing you should do. And so if you're nine years old, and I told you I read that
[01:25:02] thing from that kid who was nine years old when he started, and I had to convince his parents,
[01:25:06] hey, he needs a computer. And it can be a laptop. It can be not. And frankly, it should probably be
[01:25:15] a Windows machine. And let me tell you why. So this is a true story. I started with this guy
[01:25:23] and he had, we put, for the last three years of Skillstack, I made everybody have to have a
[01:25:31] computer before they could come to me because we wanted to put Linux on there. So we installed
[01:25:35] linux on there by hand and he did it um but eventually uh they would start to get annoyed
[01:25:41] they were like i can't play video games except because they're young and another guy actually
[01:25:46] got a really expensive gaming system and and then he was like well if i put linux on there i can't
[01:25:51] play all these games right so so um so i i truly believe that in order to be a balanced engineer
[01:25:59] uh infrastructure engineer you actually need to learn mac windows and linux unix and to some
[01:26:08] linux people that is an absolute heresy to say that thank you for that paul um it's an absolute
[01:26:15] heresy to say that oh my god all you need is linux and no if you're going to be a successful
[01:26:20] it professional today you have to be able to operate a mac or a windows computer and i believe
[01:26:28] a unix or linux computer as well now most people in their first years are all mac or all windows
[01:26:35] and they have big fights about whether they're a mac person or a windows person which is
[01:26:39] completely irrelevant and stupid and they're just a tool and you need to learn the tool
[01:26:44] and the best tool for gaming and streaming is windows i'm sorry solidworks you want to do any
[01:26:49] 3d sort of thing windows um you know it just is it just is and and i i'm not going to debate that
[01:26:56] with anybody. There's overwhelming evidence of that. So the best possible tool for, I believe,
[01:27:03] for particularly software development and sound engineering is a Mac and for engineering. If all
[01:27:09] you're doing is software development, if all you're doing is like straight up 24-7 software
[01:27:15] development, particularly in the front end and in the front end world. So for example, Rob Pike,
[01:27:19] who invented Go, big Mac user, been a big Mac user forever. Do you think he cares that
[01:27:25] about Apple, no. It's just BSD
[01:27:28] and he's used to Unix and it's got, you know,
[01:27:30] Mac is, like it
[01:27:32] or not, Mac
[01:27:33] computers are the number one Unix
[01:27:36] distribution in the world.
[01:27:37] Far outstretching Linux.
[01:27:39] Привет!
[01:27:40] Я должна переключать на русский
[01:27:44] при разговоре
[01:27:46] or better speak English.
[01:27:48] Вы можете на русском
[01:27:50] если вы хотите, мне все равно
[01:27:52] оно, все равно.
[01:27:54] Okay, so somebody's just asking if it's okay to talk with anybody in Russian here.
[01:28:02] And I'm just saying, yeah, that's fine.
[01:28:03] But maybe they won't understand you.
[01:28:05] In the consumer space anyway, yeah, it is.
[01:28:09] Yeah, I mean, it's not even counting AIX or Solaris or anything.
[01:28:12] But the point is, right tool for the job, right?
[01:28:14] So, yeah, you start with a Mac.
[01:28:17] Now, then I think you should get, personally, I think you should acquire an old or cheap laptop or desktop and install Linux.
[01:28:35] Okay, so I've written this before and I'm writing them again.
[01:28:44] Before you even get there, though, you could install VMware Player and explore different Unix distros.
[01:28:57] I'll put Unix slash Linux.
[01:29:00] And you can run VMware.
[01:29:03] You can run VSD Unix on VMware and give it a chance to see what it's about.
[01:29:07] Very very very.
[01:29:09] I have accent.
[01:29:13] American accent.
[01:29:19] Accent.
[01:29:21] I can't say anything.
[01:29:27] I can't say anything.
[01:29:29] I can't say anything.
[01:29:35] it america key america key america key the конечно конечно конечно же уже все это
[01:29:42] забыл но было давним давно я каждый день говорил по-русски
[01:29:50] в это время нет у меня не такие возможности разговаривать на русском
[01:29:58] языке по-русски по-русски или на русском на русском на русском и так он
[01:30:03] he says in Russian, when it's written.
[01:30:10] In Russian, he says so, when he says, "When you're writing some guidebook, yeah."
[01:30:24] So we're writing a guidebook, yeah, and I'm about to wrap it up.
[01:30:27] So acquire, okay, so install VMware player and export different Linux distros, acquire
[01:30:30] and older, cheap laptop and desktop install Linux.
[01:30:33] Invest, and then this is the last one.
[01:30:37] These are all ones because reasons.
[01:30:39] Use the devil, there's BSD.
[01:30:42] Absolutely, I love BSD.
[01:30:43] I absolutely love BSD.
[01:30:45] I do.
[01:30:46] And I was actually really enjoying reliving BSD
[01:30:51] on my ISSH into my OpenSense router.
[01:30:54] Yeah, my OpenSense router is running BSD.
[01:30:56] And so that's actually why, I don't know if you saw,
[01:30:59] but I changed the boost.
[01:31:00] The boost is now the Unix boost.
[01:31:02] It's no longer this Unix beginner boost.
[01:31:06] It's no longer the Linux beginner boost.
[01:31:08] And that's specific because of that.
[01:31:12] Because I think you should learn all Unix,
[01:31:14] especially now.
[01:31:15] Because here's the thing with virtualization.
[01:31:17] The other reason I'm really a big fan of virtualization
[01:31:20] is that we won't have to care
[01:31:22] about what the OS is anymore at all.
[01:31:25] We won't have to care.
[01:31:26] So you can run BSD.
[01:31:29] and this this whole containerized containerization lock into lxc is a huge problem and i don't like
[01:31:37] it i don't like it i i like that virtualization frees us from specific uh distributions and
[01:31:45] specific unix types virtualization let's let's the landscape of free and open source
[01:31:52] system software flourish to the maximum lxc linux containers do not allow that in fact if the entire
[01:32:02] spirit of free and open source software is the promotion of of innovation and ideas across the
[01:32:07] board then micro virtualization is a much better future than lxc containerization which is the one
[01:32:14] that's winning right now which is linux only you have to learn it it's definitely a positive thing
[01:32:18] But can you imagine a world where the next BOS might get involved and might get invented?
[01:32:24] People can write their own OSs.
[01:32:26] People can experiment with their own OSs if we get into this virtualization space.
[01:32:31] Gamoso does it all the time.
[01:32:32] And the way we stand right now, unless virtualization continues to move forward, we're going to
[01:32:39] be stuck in this containerization world and we're going to be stuck on taking whatever
[01:32:43] the people who come after Linus Torvalds gives us and using it because it's the only
[01:32:48] thing we'll be able to use. And I do not trust the Linux. The Linux community has done us well
[01:32:52] for a long time. But as of this moment, I don't trust the Linux community at all. I think that
[01:33:00] the stuff that's coming out now and will be coming out after Torvalds is gone is going to cause a
[01:33:08] huge resurgence in BSD and System 5 and all of these other operating systems. And that is going
[01:33:15] to drive and be driven by a focus on virtualization over containerization again, a return to it. And
[01:33:22] I, I am super happy to be a part of that and I want to be a part of that. So, um, so you should
[01:33:28] learn virtualization pretty, pretty early on. Um, Blair stream, I got your life is really fun. Thank
[01:33:34] you. Uh, did you have great creative videos? Yeah. I, I, I made some video games. They were
[01:33:40] blame i made flappy birds and a bunch of stuff uh for other kids i got um i did uh
[01:33:46] uh i i mean i don't make games in general because unless it's to trick somebody into learning how to
[01:33:54] code so they can go do something more important i know i just i just alienated the entire software
[01:34:01] and game development category by saying that but i have there's i get look when i was young i made
[01:34:07] video games i made video games when i was 14 uh on my atari i made these really horrible like missile
[01:34:13] command knockoffs and i got that out of my system and now if i'm making something i usually want to
[01:34:19] make something more significant than that nothing wrong with making video games um but and i but
[01:34:25] you know and and i love them i've been having a lot of fun with overwatch 2 lately actually
[01:34:30] i i people hate overwatch 2 i love it i love it i love the escape of it uh dota 2 as well the
[01:34:36] international starts next week. I look forward to that. All right. So if you're, what, what should
[01:34:40] you get? So this is the last step here. So after you, you've got the old cheap laptop with Linux
[01:34:46] on there and you practice installing that, then you should probably invest, uh, invest in a
[01:34:51] refurbished
[01:34:53] invest in a
[01:34:58] refurbished
[01:34:59] enterprise grade
[01:35:01] server tower
[01:35:04] VM
[01:35:05] host server
[01:35:08] tower
[01:35:09] tower server whatever you want
[01:35:12] and
[01:35:14] this is this piece
[01:35:16] right here so
[01:35:17] this piece
[01:35:19] right here the central piece of my uh system here um is this right here and that's gonna
[01:35:30] i'm actually the more i've been looking at investing in virtualization and trying firecracker
[01:35:33] and stuff um i don't know if i have to install firecracker as an operating system or not i think
[01:35:39] i might have to actually do that and i might end up as a separate firecracker server separate from
[01:35:44] this or if i can actually run it on the same system but suffice it to say and i think hit
[01:35:48] tennis would agree with me on this um uh to just see the plan what plan this plan or this
[01:35:58] uh the unix engineering plan that's no i'm writing it right now that's i'm actually writing it at
[01:36:08] this moment this is uh yeah this this is a this repo is in uh if you want to follow the writing
[01:36:16] on. This is actually going to be a book. Uh, it's, it's part of the book I've been wanting
[01:36:21] to write for a while. So if you go to, um, engineer, that's going to have the plan in
[01:36:28] it. Okay. So, uh, and I've just barely started it and I know what's going to go in it. I've,
[01:36:36] I've known this for a long time. Um, there's a hint of this. If you go into my home lab
[01:36:40] directory already. It's in the README. I actually wrote something about
[01:36:47] this in here already. It's at the top here. Hardware summary, planned use cases,
[01:36:57] infrastructure stack, design decisions, no free IPA, no Proxmox, no VMs. No, I'm not
[01:37:07] doing that, uh, stacked within Kubernetes, so, no, we're, that's, that's completely wrong,
[01:37:26] we're using stacked Kubernetes, um, we're not using that either, I need to redo all this,
[01:37:35] So quickly log in.
[01:37:37] I'm not doing that.
[01:37:38] I want to do that.
[01:37:39] I'm not doing it yet, though.
[01:37:40] No disk encryption.
[01:37:42] That's a given.
[01:37:44] Anyway, so here's the personal lab with SSH to cloud server.
[01:37:49] So actually, I forgot that step.
[01:37:54] So that's just learning how to use a computer, right?
[01:37:58] Then we can say SSH access to a cloud server running Linux.
[01:38:10] So that's actually relatively easy to get and costs you $5 a month and gives you a bunch of immediate access.
[01:38:19] Installing a VMware player is also something you can do kind of at the same time as that.
[01:38:27] You really need both. Get an old laptop and install it. So, so far that's three
[01:38:32] of the five ways to get Linux, right? The SSH new cloud server, locally on a
[01:38:37] VMware server, bare metal installed on a machine, and what was the third one? Oh,
[01:38:45] Oh, inside of a container. Yeah, install Podman desktop and practice using Linux
[01:39:03] from containers. So that's the third way, or the fifth way. Did I get that right?
[01:39:12] And getting an old cheap laptop, a desktop, and install Linux, invest in refurbance, enterprise VM, host server, KVM.
[01:39:24] So that, and then after that, after this, you probably start wanting to get a switch.
[01:39:32] I think you should probably try to do maybe a Talos cluster.
[01:39:39] You know, you can set up a cluster, could be, there's many free solutions out there on the cloud.
[01:39:47] SSH access to a cloud server, yeah, cloud server, we should probably put obtain, right, free or cheap cloud server running Linux.
[01:40:04] Um, this is not really obvious to absolute beginner, but it is something they can do.
[01:40:11] It can be careful telling people to do that because it's really easy for them to get the
[01:40:14] costs models wrong and end up having to pay all kinds of money and their parents get mad
[01:40:18] at them.
[01:40:18] I've had that happen before.
[01:40:19] I had, I had a kid set up a digital ocean server account and I told his parents and
[01:40:25] everything, what it was going to cost.
[01:40:27] And, and he bought a, a name, you know, a DNS name that he paid, uh, like, like, I don't
[01:40:34] know 50 bucks a year for he got they got a bill and i got a complaint from the parents it's like
[01:40:38] you didn't tell me that they were going to charge me 50 bucks every year for this names
[01:40:41] this stupid dns name i'm like oh my god woman get the fuck out of my face i was i was done with her
[01:40:47] after that i was like i helped your son or daughter i can't remember who get set up you know
[01:40:54] with it with a dns name and they have their own website and they're like 12 and you're complaining
[01:40:59] because you have to pay a little bit of money every year for them to have their own domain name
[01:41:03] really buh-bye um meanwhile you know you get these other amazing parents who send me these emails
[01:41:09] saying they wish i was still around for their kid but i'm on twitch now
[01:41:15] so anyway uh
[01:41:20] random story um invest in refurbish and raise linux vm host server and then after this it's
[01:41:30] kind of like, you know, at that, after that point, I think you kind of need to build like a physical
[01:41:33] cluster. To consider a cluster of physical machines refurbished. And you notice there's
[01:41:53] no Raspberry Pis in here. Raspberry Pis are not worth the money. And frankly, they weren't worth
[01:41:58] the money when they were cheaper uh because they don't do anything they're super cool and they're
[01:42:05] really great for doing projects and stuff like that and you should they're really really fun to
[01:42:09] play with and we had them as a core part of skill stack but you don't get as much as you think out
[01:42:16] of them uh mostly because they can't be re-imaged with many different types of linux they're really
[01:42:23] locked down to the m1 type of linux so um uh optiplex um so and podman and not docker because
[01:42:39] podman desktop runs on all oses including mac m1 and whatever uh docker desktop is proprietary
[01:42:46] software that you have to pay for if you use it in any capacity that matters um and they try to
[01:42:53] document i am philosophically opposed more to docker these days than i've ever been before
[01:42:58] i will not recommend them to anybody uh they their docker did a a pretty nasty bait and switch
[01:43:07] they got the entire world hooked on docker desktop and then two years ago they said psych
[01:43:14] you have to pay now it was never free and but it's you know it's not everybody we don't want
[01:43:20] to get too mad at us engineers and small companies, but it's you big fat cats that have been like
[01:43:25] stealing our stuff and using it for free all this time. You have to pay up and you have to pay up
[01:43:29] big. Companies, the corporations that had to turn over the money for that were paying in order of
[01:43:36] tens of thousands, if not hundreds of thousands of dollars a year in subscription fees overnight.
[01:43:40] And overnight being about a year, you know, lead time for them to, to, oh, we'll give you some time.
[01:43:46] I'm going to give you a grace period to become compliant.
[01:43:48] And they sprung that shit on the corporate world
[01:43:51] like at the last minute.
[01:43:52] And if you deal with people
[01:43:53] in the corporate enterprise architecture space,
[01:43:56] you know what a shitty thing it is that they did.
[01:43:57] I'll never go there again.
[01:43:59] In fact, companies are going to ask the email.
[01:44:03] Oh yeah, Docker has just proven
[01:44:07] that it's completely lost its way.
[01:44:10] It kind of lost its way
[01:44:11] when it didn't play nice with Kubernetes
[01:44:13] and Kubernetes had to do the Kubernetes shim
[01:44:15] all that time.
[01:44:16] and then they say well you know because they wanted to build they wanted to enforce everybody
[01:44:20] to be dependent on the docker container engine and then red hat everybody's like oh fuck no we're
[01:44:24] not doing that and so they come out with the open container initiative and they got rid of it and
[01:44:28] now it's completely banished from almost any kubernetes cluster anywhere in fact i don't even
[01:44:32] use the word docker anymore people used to say docker containers like they say you know um i
[01:44:39] don't know but and i i won't i won't use the word docker anymore ever and and i i am not a huge
[01:44:45] red hat fan but the one thing podman does do that i have tested is it works on windows mac
[01:44:52] and linux obviously and and it just works out of the box the docker desktop works out of the box
[01:44:57] in fact it works so well that and as i understand it rancher desktop does now as well when when i
[01:45:02] tested rancher desktop it was a disaster uh but i tested upon my desktop two weeks ago and it worked
[01:45:07] on everything it even automatically installs wsl uh on your windows box not wsl2 it doesn't work
[01:45:13] WSL2, which is crap. And so having PubMed Desktop is, in my opinion, is a must. So we're actually
[01:45:23] going to test this hypothesis because one of the requirements is to, like for Talos CTL,
[01:45:32] which I still want to do, as I said, is to run it inside, in the tutorial, is to run a container,
[01:45:41] a Docker container engine.
[01:45:42] So I'm actually going to install Podman on HPC 640,
[01:45:46] my VM server, and it's VM slash container server.
[01:45:50] And I'm going to use that.
[01:45:52] And I'm going to follow the Talos CTL instructions
[01:45:55] and see what it gives me.
[01:45:58] I don't know if it's going to work.
[01:46:00] We're going to find that out.
[01:46:02] OK, so consider a cluster of physical machines.
[01:46:08] Yeah, so of Kate's physical machines.
[01:46:15] Now, you know, when you get the cluster of physical machines,
[01:46:19] you can go ahead and start to experiment with Talos or KubeADM from scratch.
[01:46:27] And you have to know how to do that things if you're going to get into the Kubernetes space,
[01:46:31] at least until something better comes around.
[01:46:33] But, I mean, that's really it.
[01:46:36] So I think that that's kind of the, you start out with just a computer, and then you start
[01:46:41] out with some free or cheap Linux access through SSH, which doesn't take much.
[01:46:46] That's not hard to learn.
[01:46:47] And I've done that.
[01:46:48] I used to, skillstack.sh used to be free access for people who want to shell access.
[01:46:51] And I mean, there's a lot of free access to stuff now.
[01:46:56] Install VMware Player. So, I would say DO, AWS, REPLIT. Those are all ways you can get free Linux access if you want in the cloud.
[01:47:16] And then you should probably install VMware Player and export different Unix, Linux distros.
[01:47:24] install um different linux distros and you should probably maybe play around with podman
[01:47:30] desktop and practice using linux from containers then you should get an old laptop and install
[01:47:35] linux straight on it uh killer coded stuff is super cool too yeah i had this i didn't really
[01:47:41] look into it that much um i do think it's cool we should probably put that on there too
[01:47:46] So, yeah, get free, cheap, cloud server running.
[01:47:54] Linux cloud access, let's say.
[01:48:00] I like it, but the problem I don't like about it is
[01:48:06] it's designed for interactive learning
[01:48:10] instead of exploration.
[01:48:13] I think that's probably my biggest critique of Killer Koda.
[01:48:16] uh replit is not a replit is just a machine you just go on there and play with it and it's
[01:48:25] designed for coding but you can actually bypass um the the coding interface and go straight to
[01:48:33] the shell if you want um but you know digital ocean aws uh or any of those are azure actually
[01:48:40] it's got a free wind uh gcp they all have freebies um that are different levels actually
[01:48:48] oracle oracle has a um quad core cpu 16 gigabyte free oracle's trying to get people to use their
[01:48:59] service and they're giving away a really really big free instance uh being for interactive focus
[01:49:07] um yeah i think killer code is is great for teachers but if i were just starting out i don't
[01:49:15] know that i would want to it's not the whole point here is that you're gonna go get your hands dirty
[01:49:20] so um a bit harder than that to do that you know um so yeah anyway uh that's pretty much it for
[01:49:30] tonight i i don't really have much more let's go ahead and just head on let's go raid mr hat
[01:49:35] tennis if he's on uh oh the dota ti is on
[01:49:41] 135 000 people are watching dendy play dota
[01:49:47] uh oh uh what's her face is on dial jess is on too
[01:49:54] no it's not on right now what are there what are there uh do you guys want to
[01:49:58] watch techies or you want to go to the music as to as for youtube goodbye youtube
