# Compiling C Like a Docker Barbarian with Conan the Container (Borderless TMUX)

Shows how to compile a borderless version of tmux from source using the Conan GCC Docker container and a shell script, without installing build libraries on the host. Walks through cloning the source, mounting a shared directory, changing the screen redraw code to blank the borders, and building and installing the binary. Also argues that containers remove much of the reason to run Arch for build libraries and recent software.

Who needs Arch or a "build" distro when Conan the Container is here!. Here's how to build a borderless version of TMUX (like the one I use in all my streams) with nothing but Docker and a shell script.

Chapters:
0:00 Why talk about containers and Conan
1:42 C compiling headaches, Arch and containers
3:31 Borderless tmux demo and manual build pain
5:00 Install script overview and cloning tmux
7:05 Removing the Docker image for a fresh run
9:53 Dependencies, volume mounts and build steps
13:34 Shell script versus Dockerfile
14:30 Running the build and checking the binary
15:59 Adding the --rm flag and testing tmux

`#docker #tmux #linux #containers #cprogramming #bash #terminal #conan`

## Category

Science & Technology

## Transcription

[00:00:00] all right i'm going to go ahead and start this video here everyone says hi studio audience say
[00:00:06] hi to the youtube and to twitch vods and everything any place else this video gets saved
[00:00:10] uh what i what i want to talk about today and i'm going to set my little pomo timer so i make
[00:00:16] sure that i know under time uh is i mean it's a friday night we got our beverages
[00:00:23] it's too bad i don't have a mug i should have like a big old you know like
[00:00:31] suitable for conan it is late night and somebody mentioned conan conan like is the best late night
[00:00:41] too he's pretty good so but why on earth would yeah i do have many shines by the way but why
[00:00:48] on earth would we actually do a video on friday night on a weekend about conan the docker container
[00:00:56] and i just i just want to i've been talking all week about different things that are that are
[00:01:00] cool with containers because i've somehow containers skipped me over here's i figured
[00:01:06] out the problem so 2013 i know you don't want to hear this story but i'm gonna tell you anyway
[00:01:10] so in 20 2013 is when docker got really big it's when it came out and everything
[00:01:14] and me i was starting my own business so i was not in the enterprise anymore i left ibm and i was
[00:01:20] making i wasn't really interested in containers because i was running my own infrastructure
[00:01:23] turns out i probably should have been paying attention um all that time and so i've had to
[00:01:29] do a lot of like makeup and learn learn you know talker for god's sake and many i have a little
[00:01:36] snicker at that because i haven't known that but i i cannot believe how awesome it is and there's
[00:01:42] no better way to start than with Conan. So here's the problem that containers solve.
[00:01:47] How many of you out there, batteries of hands, probably not many, have done any C compilation
[00:01:52] before? You know, like you go into the thing, you run auto gen, shell auto gen, you get your
[00:01:59] configure, then you run configure, then you run make install, you get the right parameters,
[00:02:04] make sure your LD library paths are all correct, and you like compile your own thing. So if you've
[00:02:09] done Gentoo, you know about this. You've done LFS, you know about this. If you've done any
[00:02:13] customization, any C code or any, you know, Linux-y kind of things and you know about this experience
[00:02:19] and you know how annoying it is when you don't have the right libraries. And so this is really
[00:02:24] annoying, particularly if you have a nice pretty OS like Pop OS that I use right now or any, you
[00:02:32] know, even basic Ubuntu or Mint or something like that. And a lot of people will use this as a
[00:02:36] justification to use Arch. Conan destroys Arch. Totally obliterates Arch. People who use Arch at
[00:02:44] this point are just proving to me how little they know about IT in general. And we're not going to
[00:02:51] slam on Arch. The AUR is a great idea and everything, but I cannot think of a single
[00:02:58] reason that I would ever need or want to use Arch now. Because containers. Let me give you a reason.
[00:03:04] so the one reason that I had talked myself maybe into using Arch was hey you know what um hey I've
[00:03:11] left the game we're talking about Conan the container so like one of the reasons one of the
[00:03:16] reasons that people might tell you to use Arch is like well it has all the libraries it has the AUR
[00:03:19] it has the most recent stuff and everything you know what else has all of that docker containers
[00:03:23] let me give you a show so so like if I if I wanted to see that's cool hang tight so if if you want to
[00:03:31] make a container and i mean if you want to compile something so in this case i want to make borderless
[00:03:38] tmux what does that mean that means that i can split the string and i can have over here i have
[00:03:44] transparency and i don't have a border okay so you know i can have i can have fish over here
[00:03:51] and over here i can have t matrix and you get you know you get all that goodness like right next to
[00:03:57] of each other, or you can have this train running into the ocean, whatever you want. So now I've got
[00:04:02] stuff in separate windows and I don't have a problem because, because why? Because we've got
[00:04:11] a borderless Tmux. Well, and by the way, this is a custom version of ASCII aquarium. It has
[00:04:17] transparency in the background. It's the only one in the world. You can go get it in my GitLab. I
[00:04:21] need to move it over to GitHub. But the point is, I want borderless Tmux. Every time I wanted
[00:04:28] borderless Tmux before, I would have to make sure I had all the libraries, particularly lib event
[00:04:34] and end curses. And then I'd have to go get the source code for Tmux. And I'd have to put that
[00:04:39] source code on the system and get pull it. And I have to go in there and make my changes. And then
[00:04:45] I would have to compile it all and hope it worked. And then I would take the binary and put the
[00:04:50] binary, you know, and save it off and everything. Well, I'm about to do all of that right now before
[00:04:54] your eyes. So, and then I'm going to tell you how this works. All right. So what you do, it's all,
[00:05:00] it's, let me show you the script really fast so you can kind of get a sense of what it's doing.
[00:05:03] But I have now got an installed tmux script that starts out, uh, yeah, containers to the rescue,
[00:05:12] borderless tmux, this tmux, the tmux binary and the bin of this .files repo will work in most
[00:05:17] cases. So I have a, I saved the binary off, but this is really all you have to do to make border
[00:05:22] windows, borderless work. And you just have to change, excuse me, it's a beverage, uh, screen
[00:05:29] redraw. You just have to change this to blanks, right? Not a big change. Uh, so, so we'll talk
[00:05:35] about that in a bit. So then which, uh, uh, it doesn't matter what Linux you're using, by the
[00:05:40] way. So with the following code, what does that say? Following code will do, will, let's
[00:05:57] see, will make and install it for you if you have Docker installed. If you have Docker
[00:06:09] installed. All right. So, and so here's what the code does. First of all, it detects whether you
[00:06:13] have Docker and, uh, then you go down and you said enable static, but we're not going to do
[00:06:20] enable static that causes a problem. So I had to take it out. Uh, you make a temporary directory
[00:06:25] and CD into it. Uh, I'm using pop OS. Yeah. Uh, if you actually want more info, you can go
[00:06:31] back it, go read the other stuff. If you care, it doesn't really matter though. We're talking
[00:06:36] about containers right now and i have 18 minutes left so i gotta hurry so so then we do this get
[00:06:41] clone so we we go into the temp directory and then we clone tmux we cd into tmux and and then what
[00:06:50] then we do docker run we don't even have to go to the container we can just run a shell script
[00:06:56] straight from the container and download it in one step yeah so this at runs as root is if the
[00:07:05] In my case, the container is already on the system.
[00:07:08] So I should probably, actually, it'll be more impressive if we get rid of it.
[00:07:11] So let's get rid of the container.
[00:07:14] So let's do delete the dimage.
[00:07:20] I'm going to try to image delete.
[00:07:23] Docker image images.
[00:07:30] Let's see here.
[00:07:31] So let's get rid of the image.
[00:07:34] It'll probably tell me that I can't remove image.
[00:07:40] I wasn't planning this part.
[00:07:42] So if it doesn't work the first time, that's fine.
[00:07:44] Oh, wrong thing.
[00:07:46] Damn it.
[00:07:48] There we go.
[00:07:52] Seven weeks ago.
[00:07:54] Okay.
[00:07:55] So RM image Kona is going to say, it's going to say I can't watch.
[00:08:01] What?
[00:08:02] Yes, it is.
[00:08:04] guys, I kind of want to get, what is it, guys, what is the command? I forgot it. I don't know
[00:08:09] Docker very well. I told you I'm learning it. Docker, is it prune all system? Docker RMI?
[00:08:18] Thanks, JS Barrett. Is that going to, it's going to, it's not going to do it though, right?
[00:08:24] Docker RMI. It's going to say it's in use. I have a feeling. Yeah, but I think we need to do a prune
[00:08:33] everything. What is it? There's a docker system. Nobody don't, people don't normally do system
[00:08:37] prune, right? Doesn't that get everything down? Dangling. I think we want to stop all the
[00:08:46] containers, right? I think all the containers are stopped. So, all right. So let's do docker
[00:08:54] then system prune let's do images prune and I thought it was image prune let's
[00:09:06] just do RMI and how much time I'm running out of time it does that it's
[00:09:09] gonna be fine though we can get rid of this one out because that's the one that's
[00:09:16] getting used all right so there we go and that the reason I'm doing that is I
[00:09:20] wanted you to get a Docker speedrun. I wanted you to get like all of that stuff down. So yeah,
[00:09:30] DF should have, oops, DF. All right. So I've gotten rid of most everything and the images,
[00:09:43] I think the images are gone, but all right. So that's not the point. The point is, is I wanted
[00:09:48] to show you how this runs. And to tell you the truth, it's not going to take more than five or
[00:09:55] 10 minutes to show you because it's all scripted now. So I tweaked the script every time I iterated
[00:10:01] over it and made sure I got all the things I needed. So all we're going to do is it's as if
[00:10:06] we had a brand new machine, the Conan IO GCC container, which gets downloaded from Docker Hub
[00:10:13] is a basic Ubuntu server, I think, with bash on there and apt.
[00:10:20] So they have other ones that have less even than that.
[00:10:23] But this, and it has, the really important thing is it has all this stuff on it to do building.
[00:10:27] In fact, I think it has build essential on it already, but to take, to be safe, I went ahead and put it there.
[00:10:32] And so these are the steps I would normally have to do to build this.
[00:10:35] And I had these steps sort of written down so I could go through it.
[00:10:38] So we would, first of all, update our repo on the system.
[00:10:42] Then we go get install and answer yes to everything.
[00:10:45] Get lib event.
[00:10:46] This is the one you really need.
[00:10:47] Build essential.
[00:10:48] And then bison, you just have to get yak.
[00:10:50] And then it cds into this slash tmux directory, which it has.
[00:10:55] And from here, this neat thing here.
[00:10:58] So this pwd is the temporary directory that was created up here.
[00:11:02] So this temporary directory was made for us.
[00:11:05] And this colon z says, tell sclinux to shut up.
[00:11:08] We just want to copy the thing.
[00:11:09] We don't care.
[00:11:10] So that mounts this.
[00:11:12] I could probably have done that with just a colon without the PWD.
[00:11:14] But that means that now that my running container, which is a Linux machine, essentially, is sharing a directory called slash tmux with the temporary location up here, which it'll tell you about.
[00:11:30] And then the pro-pie, pro-pi, this just does a replacement.
[00:11:34] I could do it with set as well, the same thing.
[00:11:37] But what this does is it replaces the occurrence of these things.
[00:11:40] You could also create a container that has Bison.
[00:11:44] Yeah, I could have done that too.
[00:11:46] I could have done a Docker file and done that whole thing that way.
[00:11:48] So this is the first way I came at it.
[00:11:51] In fact, I'm seriously thinking about converting this whole thing into a Docker file
[00:11:54] and putting it into its own repo.
[00:11:57] But mostly it's because I don't know Docker files very well yet.
[00:12:00] So then I did build essential and then Bison to go pull that stuff down.
[00:12:04] And then this is the real work here.
[00:12:07] This is modifying the code.
[00:12:09] Could have done it with sed, could have done it with ed, could have done it in a million different ways.
[00:12:12] But this just changes this one line.
[00:12:14] That's the thing that makes it borderless.
[00:12:16] And then we do the normal build routine, which is documented in the tmux repo.
[00:12:22] We're going to go ahead and run autogen.
[00:12:24] We're going to do configure.
[00:12:26] And we tried it with enable static.
[00:12:29] It doesn't quite work.
[00:12:29] There's some library dependencies there that don't work.
[00:12:32] I might get that out to work eventually, but it does make a 7 megabyte executable when you do that versus 500k.
[00:12:38] And then you run make, and then that will compile the thing, get it all ready,
[00:12:42] and it will end up with a binary file called tmux inside of the tmux directory, which then I can then go use.
[00:12:49] So then it tells you where your stuff is.
[00:12:51] It makes a directory in my home directory in bin if I don't have it already.
[00:12:56] That's what dash p says.
[00:12:57] It says create all the parent directories so I don't have them.
[00:13:00] And then we can go and we can say the install script, just basically copy, but better.
[00:13:04] And it puts it from here into there.
[00:13:08] And the ls-lh just lists out the file so we know it's there.
[00:13:12] And file will tell us what kind of file it is that shows us that.
[00:13:17] In fact, we could probably edit this.
[00:13:20] Let's do ldd as well.
[00:13:22] ldd will tell you all of the dependencies, if any, that it has.
[00:13:25] And so if it's static, you'll see that it's not static.
[00:13:28] It does have dependencies on libraries with on the system.
[00:13:31] All right, so that's it.
[00:13:34] Now, the way I came to learning how to do this
[00:13:37] is that I actually used the container
[00:13:41] and I executed into it, bash into it,
[00:13:43] so I could actually do all of the commands
[00:13:45] from the running container.
[00:13:47] But you don't need that if this is all you're doing.
[00:13:51] You can just do it from a little script,
[00:13:53] or as Riffle Tomato has said,
[00:13:55] you can do this from a Docker file,
[00:13:57] which would probably be the next step for me in my learning to be able to write a really good Docker
[00:14:01] file that does the same thing. I do kind of like this as a script, to tell you the truth, because
[00:14:06] I don't have to have a Docker file, I mean, here, you know, in the same place. All my other install
[00:14:13] scripts are shell scripts, so it just kind of makes sense to do that. I'd have to have, you know,
[00:14:18] two files, a Docker file and something that runs the Docker file. So in this particular case,
[00:14:22] I'm plenty happy with just this so just a second and so then we're gonna go ahead and uh we're
[00:14:30] gonna run it so we do install tmux and it's kind of fun to watch it clones the tmux uh there it is
[00:14:39] it's downloading conan getting all the stuff uh to run uh to automatically delete the container
[00:14:46] I forgot about that I'll add that there JS Barrett thank you for that so now it's pulling
[00:14:52] down all the stuff uh and and that's gonna get rid of all that stuff and it's gonna do the build
[00:15:02] for you this is why it's nobody gives they don't care as much about cool things like goes cross
[00:15:09] cross compiling because it's so easy to make stuff now with containers from your whatever
[00:15:15] system you have i could have done this from windows i could have done it from a mac i could
[00:15:18] have done it probably from an arm if i wanted to sit around and wait for it um all right so here
[00:15:23] we have the final result it it put the file into user local bin tmux uh it's 5.2 meg so it's an elf
[00:15:32] it's dynamically linked it has the following dependencies uh on stuff that's this is dynamically
[00:15:41] linked if you know what that's about and now i if i do which tmux you see it here and i can do tmux
[00:15:47] uh dash v and we have that and it shows you wow that's different so that's tmux next 3.3 i didn't
[00:15:55] see that before that's because i built from the latest source let's see if it broke anything
[00:15:59] so let's run uh let's go exit here and wait i'm going to put an rm on my docker
[00:16:07] uh let's see load file all right so we want to put what do we want to put here dash rm
[00:16:17] a dash rm let's do a dash rm how about that uh we can actually watch the whole thing again you
[00:16:25] want to try it'll actually run faster now because uh this time i should probably clean up my temp
[00:16:31] directory too i see how much oh you cannot stat tmux did go into it i i think i ran it from the
[00:16:39] wrong location what did i do i'll come back to it so let's go figure it out oh is it dash dash rm
[00:16:47] all right thanks um let's try that so this doesn't have to go get the image now because it has the
[00:16:53] image copied but it has it does go ahead and rebuild it and i should probably clean up my temp
[00:16:59] directory i left my temp directory around and told me and told you know me myself where it was like
[00:17:06] go back and clean it up uh because i didn't you know i wanted to be able to see if everything was
[00:17:12] right and all of this stuff could probably be logged as well i think it actually is logged
[00:17:18] with a container but in this case i don't particularly need it so it's almost done
[00:17:22] all right so we can go up here i'll show you see so there's the temp directory that it made
[00:17:32] that has tmux in there and that's the volume that it shares uh and so let's actually try it
[00:17:40] if i tmux in that's just tmux with a environment variable set so i can run it inside of another
[00:17:45] tmux and if it works we can copy it enough and it's working fine and if we do which tmux you'll
[00:17:52] see the same thing again the same one and that's it so yeah so conan conan the container conan the
[00:18:03] container is there for your compiling needs, I guess. I don't even know what to say there.
[00:18:10] So that's all for this video. I'm going to go talk to my wife who just got back from her art show.
[00:18:16] But give that a try. You can tweak on it. It's in my .files. Here's my .files in case you don't
[00:18:24] know. It's under install in my .files. Have fun with that and I'll be back in a while.
