# 👩‍🔧 Dotfiles on GitHub FTW! Set Up a Fresh Ubuntu Linux VM Fast 👨‍🔧

Explains what dotfiles are and why to keep them in a GitHub repository, then sets up a fresh Ubuntu Linux VM using a read-only clone. Walks through running a setup script that creates symbolic links, and using personal install scripts to add commonly used tools and the latest version of Go.

Get everything you need to do work or play on any Linux system in minutes—including the apps you need to install.

Chapters:
0:00 What dotfiles are and why share them
2:23 Getting up and running fast
3:09 Cloning read-only over HTTP versus SSH
6:27 Testing that pushes are denied
10:11 Running the setup script and symlinks
11:35 Fixing the tmux and sudo message
13:20 Using CDPATH and organizing install files
14:40 Why maintain your own install scripts
18:02 Feeling at home on any system
19:30 Installing the latest Go and wrap-up

`#dotfiles #github #linux #bash #terminal #tmux #ubuntu #golang #tips #education`

## Category

Science & Technology

## Transcription

[00:00:00] Okay, it's me again. I decided I'm going to save some time by creating a supplemental video. This
[00:00:03] video is about how to manage your .files, what are .files, and how do I manage mine. I had to
[00:00:09] actually set them up in a VM, so I'm doing this for something that I needed, and I'm going to go
[00:00:14] through the steps to do it as fast as I can, mostly just to show you how to do it and where
[00:00:18] it goes. So you start out by having a GitHub account. If you haven't covered how to have GitHub
[00:00:22] account, you know, cover that someplace else. If you're watching this because it's a part of the
[00:00:27] boost then just go to github.com and go to rvx rob and you'll see that um and how to do this so
[00:00:37] and there's here's my dot files right so uh we're not going to talk about today we're going to talk
[00:00:40] about the importance of having a landing repo it's the same name as your account name we're
[00:00:45] going to do that a different video but this video say shows that one of the pinned dot files the dot
[00:00:50] files are a sort of rite of passage everybody's got them and they are all your configuration files
[00:00:56] in one place, um, so that you can share them. So you're backed up, you can go use them everywhere.
[00:01:00] And that's what we need to do right now. I have this generic, uh, rbxrob at Anton, you know,
[00:01:06] this is a fresh Ubuntu Linux server, 22.2, I think, uh, maybe four. And, and it is completely
[00:01:13] barren. It doesn't have anything on it. So how do we set up dot files and what does that mean
[00:01:18] and everything? So before I can do anything else, I have to be able to get this brand new machine
[00:01:22] to talk to GitHub, right?
[00:01:24] Now, something is,
[00:01:26] this is an interesting branch point, okay?
[00:01:29] Because, oh wait,
[00:01:30] I haven't been showing you anything.
[00:01:31] Here we go.
[00:01:32] Let me go show you the scene.
[00:01:33] Okay, so let me just recap.
[00:01:36] So this is it, github.com.com slash rbxrob.
[00:01:38] You can go click on the dot files.
[00:01:39] And here's the dot files right here.
[00:01:42] You click on the repo.
[00:01:42] I named mine dot.
[00:01:44] Some people named the dot files.
[00:01:45] If you search on GitHub, you'll find tons.
[00:01:47] In fact, you could actually spend, you know,
[00:01:50] all day just looking up everybody's dot files
[00:01:52] and getting great ideas um i actually got a lot of great ideas from jeff sprazzle and and many
[00:01:57] other people brian control there's like all kinds of people that you might want to look at
[00:02:00] um and i'll put a plug in for mine rwx rob slash dot you can go out here maybe learn maybe tell me
[00:02:05] i'm full of it i did something stupid maybe open an issue on my dot files you know dot files are
[00:02:10] right of passage and it's actually one of the ways that employers evaluate you um you know they go
[00:02:15] out there and they want to see do you know how to manage your own linux repo how do you do it
[00:02:19] what kind is your what's your shell preface i mean it's a it's a very personal thing but it's
[00:02:23] also extremely useful okay so i don't have a lot of time here i just need to get this thing up and
[00:02:28] running fast and that is the primary in my opinion property of dot files dot files need to get you up
[00:02:34] and running as fast as possible so when you get on a new system you don't want to screw around
[00:02:39] reinstalling a bunch of stuff and so my dot files actually include an installer here this video
[00:02:44] probably go about 20-30 minutes but i'm going to try to make it fast um but it's going to have a
[00:02:49] lot of stuff to read obviously don't put anything secret in here and that's actually really hard
[00:02:53] we will break down how to do that by going through the bash rc file but we're not going
[00:02:57] to go through every one of the dot files we're just going to go through how to get a dot files
[00:03:00] and why you should have one so you make it dot files repo like this and you know go at it and
[00:03:06] then you have to have a github account of course and then you need to clone the github account so
[00:03:09] here's the point of branching fork decision making that you have to make okay you have to make a
[00:03:13] decision here you have to make a decision here about do when okay so i just installed a new vm
[00:03:19] how am i using this vm is this vm going to be for me just now just for right now just to use it and
[00:03:24] it's kind of a read only thing or is it going to be a vm that i'm going to want to be able to make
[00:03:28] changes to my doc files so potentially you know if i change something it's going to be read right
[00:03:32] or it's going to be read only and the the decision point in my opinion if it's going to be read only
[00:03:39] then i would do git clone http and i would clone the publicly available you know http one because
[00:03:48] you don't have to make a copy in fact you probably wouldn't want to make a copy and then you don't
[00:03:52] have to set up the other stuff so i'm actually going to do that way today um and then of course
[00:03:57] the easy fix for this is once you do that you can actually um set up this machine to actually do
[00:04:03] ssh communication with github and all that jazz which i'll do in another video but if you just
[00:04:08] want to use this dot files on this this docker container that you just pulled down and you don't
[00:04:12] want to screw you know screw with it you can just make uh you can make a place to put it and in my
[00:04:17] case i always have a repos uh directory with an uppercase which is a convention i started a long
[00:04:22] time ago so all my code uses it um and then within here i also make uh uh uh subdirectories
[00:04:29] for all the github services so that there's no collisions of naming and then i'm going to make
[00:04:34] And my scripts are all designed to use Art of X, Robert,
[00:04:38] wherever the username is, is the same as Git repo,
[00:04:41] which can sometimes get in trouble if you're using a different account,
[00:04:43] like I am at work, but there's ways around that.
[00:04:45] You saw my commit comment?
[00:04:50] I was hoping you wouldn't see that.
[00:04:52] Okay, so here we are.
[00:04:55] We're in this place.
[00:04:56] We're ready to do the Git clone.
[00:04:58] So we're not, this isn't about Git.
[00:04:59] You should already know this.
[00:05:00] It used to be HTTP or HTTPS.
[00:05:03] If you do HTTPS, you're going to have to authenticate.
[00:05:05] But I think HTTP is going to be supported.
[00:05:09] Again, this is just a pull.
[00:05:10] Normally, you wouldn't use HTTP for stuff.
[00:05:12] Dot, right?
[00:05:14] And I'm going to download my dot files.
[00:05:16] Again, this is a read-only copy of my dot files.
[00:05:21] So in this case, if I want to make changes to the dot files,
[00:05:24] I'd have to have another computer someplace.
[00:05:26] And this is, by the way, this is something I might do at work, right?
[00:05:29] So at work, I might want to be able to read my dot files,
[00:05:33] But technically speaking, if I make a change to the dot files from a work computer, work owns that change and potentially my entire dot files repo.
[00:05:40] I know that's weird. Go watch Silicon Valley season three. They get into that exact thing.
[00:05:45] So are you supposed to be seeing the screen? Yes. You guys got to remind me to change. I'm a streamer. I'm a failed streamer.
[00:05:53] Please remind me when I don't do that. Thank you very much. All right.
[00:05:57] So let me just recap what I just did. So I haven't had the stream deck for very long.
[00:06:03] give me a break. All right. So here we go, get clone HTTP, right? Cloning into dot warning,
[00:06:10] redirecting, blah. Uh, it does, it did, it did grab an HTTPS, which is fine. Uh, that's because
[00:06:15] they closed that, you know, it used to be the HTTP was the only place you, if you wanted, if you do
[00:06:19] the HTTPS, it would actually prompt you and make you type in your username and password, which you
[00:06:22] don't want to do. Um, and then you, so you enumerate the projects, blah, blah, blah. It's pulling them
[00:06:27] well done. Anyway, so now we have dot in here, right? But what I want you to know is that there's
[00:06:33] no way I can make a change here and commit it, right? If I were to try to change a file
[00:06:38] and get commit readme, I mean, I have commits on main for my dot files. I don't, you know,
[00:06:48] do the whole PR thing because it's my dot files. Testing, this is going to be, oh boy. So,
[00:06:56] i mean let's do this stuff just that you know you know why this isn't gonna work right user dot email
[00:07:03] uh rub rub or x.g all right let me do another one really quick
[00:07:12] i don't even have my seven oh yeah you know how many people don't even know that exists
[00:07:17] so sad and then they use s zsh for some reason or they tell me to use ctrl l and i laugh at them
[00:07:26] um hey look there's me except for i'm not me i'm docs i'm not docs because it's underneath
[00:07:35] where my face is haha all right git commit where is it git commit uh there we go right
[00:07:42] git push denied oh no i have to type in my username and password forget him hell no okay
[00:07:49] so again we're doing a read only doc files clone why would you do this you're at work and you just
[00:07:53] want to pull down you want to remind yourself not to make any commits from work because technically
[00:07:57] your work owns them especially if you do it on a work machine a lot of people do it but it's still
[00:08:02] that legally speaking if you make a change to your dot files on a work machine they own it
[00:08:08] i don't want people owning my dot files so knowing how to clone a repo and just use it
[00:08:16] and by the way if i wanted to make a change to something at work it's a little bit more of a
[00:08:20] hassle but it's legal during lunch i could log into my home machine i can make a machine which
[00:08:25] is what this is and then i can make a change and then i could get committed and then i could go to
[00:08:29] my work machine i could go get pull and that's a read only function and that would great that
[00:08:33] would get the changes so uh a lot of your employer score there's ways to exfiltrate yeah there
[00:08:42] definitely is but i don't want to do them uh yeah anyway so um i mean we could we could go down
[00:08:50] such a rabbit hole there because i mean there's only somebody who's a write certain code uh but
[00:08:55] you know especially a dot file right anyway so this has got to change unfortunately because i've
[00:09:01] made a commit now that i can't just get pulled the latest it'll be like uh it'll be like nope
[00:09:05] sorry actually no it will it will because i have a commit ahead let me just go ahead and do a get
[00:09:12] restore here and see if it'll work i don't think a get restore works after you've done a commit i
[00:09:16] think i have to like repull it i i don't i don't remember that's actually one of the merge things
[00:09:22] i i'm not really good with git please don't think i'm a pro i am a pro but i'm not a pro again if
[00:09:27] that makes sense i don't specify the path okay how about we do what did i just change read me
[00:09:36] all right get status damn i don't know how to take back a commit do you want to know how i do it
[00:09:46] somebody watching this video i'm going to get so many comments on this video
[00:09:50] like oh my god you don't know how to no i don't i don't it's easier for me to do this
[00:09:55] uh get him.com or extra from dot
[00:10:00] and believe me i've done that many times you know what else i've done
[00:10:04] deleted the dot get me the dot kid folder and then i'm very ashamed okay here we go
[00:10:11] so we have it we go into the did directory dot directory um and here's all the stuff now i'm just
[00:10:19] going to run the setup and then i'm going to talk briefly about how to do it but we're not going to
[00:10:22] go through how to set up all the dot files that's something you have to watch the boost for
[00:10:25] um but just my organization of the files is i have one setup script that does everything and
[00:10:33] so this assumes i'm at one point it actually supported mac uh it will detect if it was get
[00:10:38] bash, uh, on windows, Mac, uh, Darwin, or, um, on a, on a Linux machine, I think it might actually
[00:10:44] be broken. Um, it might not do all of that, but this, what the idea is, is that you set up the
[00:10:49] setup file and then you're ready to use it. Now there are tons of other ways to manage your dot
[00:10:53] files. Um, some people really, really hate the idea of creating symbolic links. I don't, I
[00:10:59] absolutely love that idea. And that's what it does. So if you look inside, if you want to just
[00:11:03] know the general approach, this is creating tons of symbolic links. Um, that's what the SF is.
[00:11:08] um don't forget the pwd in there by the way and and we're just linking to all kinds of things so
[00:11:14] now when i do exec bash dash l don't forget the dash l that means it's a login shell otherwise you
[00:11:19] won't get all the fresh a lot of people will like close the terminal reopen it don't do that that's
[00:11:23] a waste of time do exec bash dash l and you get hey look there's my pretty happy command line i
[00:11:30] got my new fresh bash rc everything is good except not everything is there all right so but
[00:11:35] is tmux there? So why did I do this? I did this because I wanted to run tmux, right? So I can run
[00:11:39] tmux from in here. Oh, my tmux command is not here. I don't have sudo installed, but
[00:11:45] to run a command as administrator run sudo command man sudo. Oh no, no, no, no, no, no. That's
[00:11:52] some other thing. Hmm. Why is it doing that? It should not have to do that. Oh, there's like,
[00:11:59] oh, I know there's like something in my login that's, that's new. There's something new in my
[00:12:03] login. I don't know. I'm going to go back home
[00:12:05] and see what's there.
[00:12:06] Oh, you see how it created a scripts directory
[00:12:09] and put all my scripts in there.
[00:12:10] I think it's because
[00:12:13] it's sudo.
[00:12:14] sudo
[00:12:15] sudo
[00:12:16] password.
[00:12:20] Yeah.
[00:12:22] Now I'm at done.
[00:12:24] Why is Tmux doing that? See, I have a bug in my
[00:12:27] .NET files. Oh, no, it's gone. Okay, it was
[00:12:29] because of sudo. Yeah, I know why it was there.
[00:12:31] That's what I thought. It was because
[00:12:33] it didn't have a um what's the dot sudo thing there sudo as m is successful i don't know why
[00:12:39] the first time you do sudo it's like an ubuntu thing you got to have this file in there i don't
[00:12:42] know maybe it's a sudo thing anyway so now my tmux is going to work and i'm good to go it's as if
[00:12:49] it's as if i had my own dot files available to me at any time i just ran setup and it's all good to
[00:12:54] go okay now there are a couple things that aren't here so like for example let me try to do my my
[00:12:58] favorite uh research right so let's let's look up oh i don't know um go go lang uh 1.22 let's go
[00:13:07] look that up on the internet oh there's no links installed uh by the way what is that whole slash
[00:13:13] thing right type slash is an a-list to duck okay v-i-c duck let's go open duck so i have v-i-c now
[00:13:20] right which is a thing uh that i made okay there's no links all right so how do i install stuff and
[00:13:26] this will be the last part of this video so this i'm gonna get crap about this i don't care so cd
[00:13:32] dot by the way look at check this out this is cd path people don't know about cd path i knew z
[00:13:36] shell they've never seen cd path watch this cd dot how the hell did bash know to change me into
[00:13:44] my dot files because cd path read about it love it it's awesome we're gonna do a different video
[00:13:49] about that but that's why i did it so now i'm in dot and inside of dot i can see all the stuff is
[00:13:55] here okay so you see the directory in there called install you go into the install directory
[00:13:59] and i have mac windows and ubuntu because i just like to keep them all in the same place that
[00:14:03] includes for example in my windows i have my terminal settings for uh windows terminal preview
[00:14:07] which is the best terminal on windows in my opinion uh because it's the most standardized
[00:14:11] it's super pretty and it's wicked fast as long as you get the preview if you don't get the preview
[00:14:16] the old one still doesn't have gpu acceleration as far as i know so those are all reasons people
[00:14:21] ask me what terminal to use that's a different topic but but that's where i keep my my settings
[00:14:25] pretty much I keep everything about for setting up my work environment and play environment here
[00:14:30] and I put a little read me in there just to let people know so they're like you know going through
[00:14:35] it all but here's the real you know this is where the goal the money is so so inside of my install
[00:14:40] directory somebody's gonna say somebody's gonna say Mr. Rob why do you have all those install
[00:14:45] scripts who the hell needs that many install scripts can't you just use apt to install on a
[00:14:50] thing the answer is no you can't because every single thing you could possibly get has some
[00:14:56] different way of being installed so if you want to centralize this is not really a dot files thing
[00:15:02] but explains why my install scripts are in here maintaining your own collection of install scripts
[00:15:06] is going to save you so many hours in the long run let me give you an example i need to install
[00:15:12] go right now because that's what i was doing so here is my installer i wrote my own installer
[00:15:19] shell uh in to to get go and what does it do it uses curl to grab down the the it detects the the
[00:15:28] the up this used to be this is declared right here this used to be detected actually um it's not right
[00:15:34] now this is hard-coded but this code was originally written so it could detect from the os and install
[00:15:38] the right one um but anyway so we're using curl to grab the file name that we need and then we're
[00:15:44] we're using curl to to fetch it down from the latest development thing um and that this this
[00:15:49] is guaranteed to always install the latest version of go and we're not just talking about like uh
[00:15:55] see it says install latest go um and that's a separate video the point being you could just do
[00:16:02] apt install go right and you're going to get an ancient one you're not going to be able to tell
[00:16:05] what version it is or you can do this and get your own version and that's perfectly fine and and i
[00:16:10] actually have, um, uh, where is it? Install most stuff with apt. Okay. So I have an install most
[00:16:16] stuff with app. So this is all the stuff that I regularly use. I'm actually going to go ahead and
[00:16:21] run this, uh, probably not right now. Cause it'll take a long time. So this is like for fishies. I
[00:16:26] need C-Turban. I mean, you know, actually that's, this is like my generic. These are all the things
[00:16:31] I need, right? I need build essential curses, autocomp, Ruby, WeChat. Um, and links is in there.
[00:16:37] don't know if you saw links is in there um so so you know let's run our installer so the point is
[00:16:44] um uh-oh no jq so install do we have an install jq no we have an install most things with stuff
[00:16:52] with apt let's do install those things with apt and then my super secret password um this is going
[00:16:58] to actually go get all the stuff we're going to spend a little bit time installing while we watch
[00:17:02] So the point is, by having your own installers and having them in your .files, they come down with your .files repo.
[00:17:10] So there's just one repo to clone.
[00:17:11] Okay.
[00:17:13] So you clone the one repo.
[00:17:15] And in my case, I actually keep all my shell scripts in there as well.
[00:17:18] So, and then when I do setup, I sim link to my shell scripts.
[00:17:23] So my little one-liners and all that stuff, my bash for C and everything.
[00:17:27] Would you like to configure it?
[00:17:30] Automatic, yes.
[00:17:30] okay so it's virtually impossible to um to get you know everything into a single bash rc with a
[00:17:41] bunch of functions right there's almost always going to be a directory where you have all the
[00:17:45] things that you want to run on any given moment uh so let's do another exec bash dash l and we get
[00:17:52] uh we might be able to do fishies we can we have fishies we we actually you know how long it took
[00:17:58] to like just know what cpan library had to be downloaded and everything okay so i took the whole
[00:18:02] point of a dot files including the installers is to save you from the time later to have to do the
[00:18:08] whole thing to set up a system this how long did it take me to customize this 100 thing so this
[00:18:12] video has gone how long maybe maybe 10 minutes 20 minutes 30 minutes you know on average in order
[00:18:18] to get up and running on any system that has internet access through proxy or otherwise using
[00:18:23] a dot files repo in without even setting up ssh i can just go on to that that could be a container
[00:18:29] and i have done this i have been on a container in kubernetes that had access to the internet
[00:18:33] and i have gone into that you know temporary container and done a git clone to grad so i'll
[00:18:38] git obviously but then i had to do git clone and i could download that dot file repo and instantly
[00:18:45] configure my system and i had in a this temporary ephemeral container was you know just felt like
[00:18:49] home so this is why you know i regularly talk about why i think you should be good on any system
[00:18:55] um and this is kind of violating that a little bit because yeah you know i am customizing it
[00:19:01] but i'm able to get to the customization relatively quickly it's also the reason that i think it's so
[00:19:06] important that you learn how to use uh tmux bash and edit in terminal things because everything i
[00:19:10] just did is completely impossible if you're using vs code as your editor you could do with emacs if
[00:19:17] If you're a Emacs, you know, nerd, you might want to do it, but then you got to install Emacs.
[00:19:21] Right.
[00:19:22] So, and, but I mean, that's fine.
[00:19:24] As long as you, you know, it doesn't take that long to install Emacs.
[00:19:27] So this would work equally well for Emacs users.
[00:19:30] And now I can actually do my Go install.
[00:19:33] Let's do that just to be sure it still works.
[00:19:35] Install Go.
[00:19:36] And it's going to grab my latest Go.
[00:19:39] And, and I should be up and running exec bash dash L as usual.
[00:19:46] and I don't, did you see what it did here? I have my bash, I have my go installing into dot local
[00:19:51] go bin. The reason for that is because I might be on a multi-user system that doesn't have access.
[00:19:56] I can't install it to use a local bin and my God, why would you do that on a multi-user system? The
[00:19:59] whole world would collapse. And so, you know, now I can do go dash version and did I do it wrong?
[00:20:08] There we go. Go version. I got 1.22. I'm ready to do go. I'm right. Get it. Ready to go. I'm ready.
[00:20:14] I'm ready to go and I have to go because I'm at work making this video yeah I took a few minutes
[00:20:20] out to let you know how to do your dot files and why you should do the dot files uh plug if you
[00:20:25] don't know about it skill stack beginner boost we start on May the 4th and then we go every
[00:20:28] uh right now it's every Sunday afternoon-ish make sure you check the schedule
[00:20:33] um and it's been fun see you later
