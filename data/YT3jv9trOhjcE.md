# Adding Commands to Your Go Package Module with the cmd Directory

Walks through adding a command to a Go module that is primarily a package, using a cmd directory, and starts folding the PEGN command back into pegn-go after copying in a reference version of the spec. Also covers Go install settings, replace directives, avoiding unnecessary dependencies, and handling subcommands with os.Args instead of the flag package.

Powered by Restream https://restream.io/

I need to combine my pegn command back into the master pegn-go module so I thought I'd talk about how and why you would do such a thing.

Chapters:
0:00 Vim Genius for practicing Vim skills
3:14 Adding a command to a package module
6:15 Nested tmux sessions and starting directories
7:46 Preparing the master branch and PEGN spec
12:21 Checking AST files and fixing repo mix-up
19:12 Package conventions and doc.go
22:10 Creating the cmd directory and main.go
24:48 Using go run, build, and install
25:51 GOBIN, GOPROXY, and GOPRIVATE settings
28:57 Using and removing go.mod replace directives
31:51 Why Go culture avoids unnecessary dependencies
35:28 Command documentation and a code generator idea
41:20 The flag package versus subcommands
43:29 Reading command arguments with os.Args
45:50 Printing usage to standard error
49:37 Switching on subcommands and wrapping up

`#golang #gomodules #coding #livecoding #cli #programming #tmux #vim`

## Category

Science & Technology

## Transcription

[00:00:00] is this thing on is this thing on like all the chat from the last time i wonder if the chat will
[00:00:06] just continue to like add on it probably will probably will um when you get here if you get
[00:00:13] here when you get here uh welcome and i um let me just jump right into this as you know i'm never
[00:00:20] really very formal on here so i'm just gonna kind of you know stumble my way through a few things
[00:00:25] that I need to do, and in the process, hopefully, maybe I'll learn something. Something I just
[00:00:30] wanted to mention before we get going, this is something that has been coming up a lot in my
[00:00:36] private mentoring sessions. When your Vim skills get pretty good, you might want to go try Vim
[00:00:43] Genius. I have nothing to do with them. I almost do advertising spots for people for free sometimes
[00:00:49] because it's stuff I believe in. I'm not being paid, of course, for any of these,
[00:00:53] But this is a project that the person who makes it, and I don't know who that is actually, I should probably look it up, but I like doing these kind of things when we start out and we're waiting for people to kind of trickle in.
[00:01:03] So I actually think I'm going to start making this a habit of mine when I start a new video is to start out with some sort of small talk focused on helping you out before we get into the main work of the day.
[00:01:20] This talks to you about how to do Vim macros, which I, of course, didn't learn until two weeks ago, having done VI for 20-something years.
[00:01:26] Arglist, Vim intro, it's like, it's just cool.
[00:01:30] And the other thing is really great.
[00:01:32] I'm trying to find the guy's name who made it so I can give him proper credit.
[00:01:36] Developed by Vic, Vic Ramon, and designed by Rye Mason.
[00:01:40] These guys and girls are, these people are really fantastic.
[00:01:45] I actually, I believe it was Vic that I reached out to to have them correct a few things some years back.
[00:01:53] It was probably five years, about five years ago.
[00:01:54] And because they did not have colon X and they did not have ZZ on their save changes.
[00:02:04] And so they added that and almost within a week.
[00:02:07] I mean, it was like they were right on it.
[00:02:09] I don't know that it's, that this is something that's, and they do recommend Vimter.
[00:02:15] i don't think this is open source i don't know we'll go find out and the other thing too is they
[00:02:19] had a control left bracket if you are a non-international keyboard user control left
[00:02:24] bracket will work for you better than escape usually um anyway so so that was the thing
[00:02:29] and i wanted to just mention this um do do do do do do do do do where is it here we go
[00:02:39] at hashrocket let's go let's go talk about what hashrocket is too i want to kind of see
[00:02:42] tutorials and lessons from goodness hash rocket what's hash rocket i don't remember seeing that
[00:02:47] last time oh solid user-friendly software built on time within your budget wow i'm giving you a
[00:02:53] free ad because i love what you did although they're using stuff i would never use elixir
[00:02:57] yay let's just focus on the good uh yeah i look i know the world is all stuck on react anyway
[00:03:04] i and i i started learning it i was like can't do jsx i was like hell no yes i know you can do
[00:03:10] okay back to the main event uh if you're here for the main event i only have about 40 minutes to talk
[00:03:16] today i'll be probably back online tonight do some more coding but uh but what i want to do is i want
[00:03:23] to show you uh how to integrate a command into your your package module so so what does that
[00:03:32] mean so if you generally speaking if you are making a um when you i've talked about this in
[00:03:38] starting a go project right there's a video out there it's pretty popular you can go watch that
[00:03:42] one on youtube um that talks about you know setting up modules you go mod in it and all that
[00:03:47] um but but then the next question is well what do you have you know you either have
[00:03:52] at the top level some people there's you know i don't want to get sucked into that part of it too
[00:03:57] much i i talk about how to set the module up and how to decide whether you have a package focus or
[00:04:02] a command focus or you have like a if you have like a seriously complicated bit of software that
[00:04:08] writing you might actually want to have both in which case you want a pkg directory and also a
[00:04:13] cmd directory well what i want to show you today so i have this project out here uh under under
[00:04:19] pagan that originally i decided to make its own its own command and that's that's that's that was
[00:04:24] all done for all the right reasons oh gosh come on run um this was done because i didn't want to
[00:04:33] you know burden the package with you know command code um but it's a tiny enough command it's not
[00:04:40] going to be have a lot in it it's the only so putting it in the actual core it's not it doesn't
[00:04:46] qualify as a mono repo so to speak but it it at least gives you something to use so if you don't
[00:04:50] want to run the tests or something like that let's say you you just wanted to try pegging out uh you
[00:04:54] could just do go install on the um on the command from pegging and it would it would give you that
[00:04:59] as well as the library so you can then start writing writing code um using you can try out
[00:05:04] the library uh you know the package that's included as well as as the um as the command
[00:05:09] that comes with it uh another reason that i did not want to do that um was because i didn't want
[00:05:15] to force this package to have a dependency um on an external package which mine does because i i'm
[00:05:24] currently using tab complete commander which is a which is a package that i've written some time
[00:05:30] ago for using tab for having dropped that simple tab completion i've since heard that um the rumor
[00:05:36] is a core cobra which i don't i haven't liked in the past but maybe it's better now another couple
[00:05:41] other um packages do that but but but i'm probably going to make my commands not have any dependencies
[00:05:48] on on any external packages whatsoever and um that's kind of a big goal i mean so i'm going to
[00:05:53] going to be doing that move as well. We'll see if we can do that all in 40 minutes. So the first
[00:05:57] step to do here, learning C, good job. So the first step for doing this is to make a CMD directory.
[00:06:09] Okay. Now to me to do this, I actually, first of all, I don't want to be working in the pick and go
[00:06:14] project. That's the one I've been working in all day, every day. It's on a different branch. So I'm
[00:06:18] going to close these, this TMUX session down. There's another little, little, little hint for
[00:06:22] you on Tmux. Just in case you're wondering, I'm running two versions of Tmux here. I'm running a
[00:06:28] Tmux that's containing our chat down below, which I can operate with control B and then up and down.
[00:06:35] And then I have another leader key, control A, for my Tmux, which I generally use for everything.
[00:06:41] So that way I can have two different leader keys or whatever you want to call them for operating
[00:06:47] the different Tmux sessions. And I actually have one Tmux session nested within another,
[00:06:51] which in order to do that you have to unset the tmux environment variable it actually tells you
[00:06:55] that when you try to do it because it's generally not something you want to do and a lot of times
[00:06:59] you forget you got tmux session running and so you go ahead and do tmux and there's one already
[00:07:02] there it says you have to unset it well in my case i actually wanted to do that uh for the main
[00:07:06] reason that um i want to be able to have a tmux session that does not get rid of the the window
[00:07:11] down here so uh the tip here is to get to where you want to be and then start tmux i know that
[00:07:19] seems really obvious but to a lot of people but but that is not necessarily always the first thing
[00:07:27] a beginner thinks about so once you get to the right place then start tmux why because now when
[00:07:32] i fire off a new window i'm in the right place i don't have to cd into that place it's a small
[00:07:36] little tip but i tell you what it'll save you gobs of time all right so so here we are we've
[00:07:45] got, um, we've got our, um, we're all set up, uh, to do this, um, and I think what I'm
[00:07:54] going to do is, uh, navigate to the command directory over here, which I've already pulled
[00:08:01] down from Git, and as you can see from the reference here, pagan-go master, this is my
[00:08:07] master branch, um, and you know what, I should probably have a sub-command for the spec here
[00:08:12] as well there's a couple things i want to do why am i doing all this if you've been following me
[00:08:16] through all this craziness um you might want to know why i'm all of a sudden feeling this desire
[00:08:22] to to do something to the master branch which you know i've talked about a lot is going to get
[00:08:25] replaced and the main reason for that is because as i'm getting ready to retire the master branch
[00:08:31] uh it's still always away but as i'm getting ready to do that and switch the master branch over to
[00:08:35] something else another brand of the branch name uh and then have you know all the new work i'm
[00:08:41] i'm doing become uh the new the new master branch uh and i don't intend to um to frankly to to break
[00:08:50] out the repos again i'm just going to keep them together and try to manage my branches properly
[00:08:55] but the reason so this is what's got me thinking about doing this because because if i as i'm
[00:09:03] getting ready to like retire the master branch i want to make absolutely sure it's pristine when i
[00:09:07] say good night you can go not be archived necessarily it'll always be there as a branch
[00:09:11] so you can come back to i just never ever ever want the pegging command to stop working because
[00:09:18] why because that is i'm actually going to add a sub module here um because because the the the
[00:09:24] pegging command currently is the safest way for me to get to the spec and that is really really
[00:09:33] important. So even through all this development I'm doing right now, the thing that keeps generating
[00:09:38] my AST for me in JSON format is the original parser that we wrote some time ago. And I must
[00:09:44] keep that thing working and up at all costs. And it's always a nice backup. Because why? Because
[00:09:50] this AST is like, this JSON AST is like super important for all the other code generation that's
[00:09:57] coming and if i mess this up or i mess the ability to create this from the grammar then i'm really
[00:10:04] messed up because then i can't i can't jump ahead and start writing code that generates from the
[00:10:09] grammar.pegan which is essential to eventually getting a final version that will generate
[00:10:13] the ast um you know for any grammar that's specified which which is what we have right now
[00:10:19] anyway so so yeah let me go back to here and we're gonna so the first step so i'm got two
[00:10:26] two major to do's here the first to do is i i just remembered i want to make the spec a sub
[00:10:32] module of this so that um i can refer to it i actually don't need it for any reason um but i
[00:10:42] want it to be present so somebody comes across this you know they uncover it you know indiana
[00:10:48] jones uncovers it in like 20 years they'll know what's going on and why this exists and what the
[00:10:53] original spec was, and so that will all be saved with the sub-module. I almost think I should,
[00:11:00] I almost think I should copy a version of the spec at that given date as a reference point
[00:11:09] instead of doing a sub-module. If I do a sub-module, that will, that will progress and
[00:11:18] update and it's not locking it down particular version so uh so yeah i think i i think i want
[00:11:28] to do that so uh again this is again this is for archival purposes so i'm going to go ahead and
[00:11:33] make a directory called spec here which will not be included in anything because it's just a
[00:11:39] subdirectory. If I had a Go file on it, it would be. And I'm going to, I think I'm going to go ahead
[00:11:55] and just copy the other one over. Again, I'm trying to, this is important because this is my
[00:12:00] way of diffing it. So if I change the spec, which I have done in the past and got it out of sync
[00:12:05] with the actual thing that's been parsed,
[00:12:08] I'll know about it.
[00:12:09] So I'm never going to,
[00:12:12] the main spec is not ever going to be combined with this,
[00:12:15] but having a copy of it,
[00:12:16] I'll just put a read me in here
[00:12:17] and it explains what I'm doing.
[00:12:18] So grammar goes into spec.
[00:12:21] I'm also going to copy the two AST files,
[00:12:24] JSON files, into there.
[00:12:29] Emitting directory AST.
[00:12:31] Oh, wait, wait, wait, wait.
[00:12:33] That's right.
[00:12:35] we did, we did put them into, oh man, I think I got a problem on this spec, so I, yeah, I
[00:12:41] got, well, I'll go fix it later, this is not something I'm working on right now, but this
[00:12:44] is, I forgot that I made a directory for the different specs for the ASTs, and, man, I
[00:12:51] have them both at the top level, because for a while I was doing that, and this, these
[00:12:53] two needed, so I'm stuck to that, out of sync there, but I'll, I'll fix this, that's a,
[00:12:58] that's a different just a different problem so so yeah that didn't copy uh yeah so this is these
[00:13:06] are all good uh we won't we can we can know that just by by looking at it um and ast.long
[00:13:13] uh we can see here we have this we could actually let's check or let's check id let's check um
[00:13:20] That was the one that was not in LL.
[00:13:23] Right.
[00:13:24] No, LL arrow.
[00:13:26] Pardon me.
[00:13:29] LL arrow.
[00:13:32] Did I get that right?
[00:13:35] I mean, here we go.
[00:13:39] NLine, Walrus, REST token ID.
[00:13:41] Right now.
[00:13:42] Yeah, okay, so this is the right.
[00:13:43] Wait a second.
[00:13:45] This is not the right one.
[00:13:48] God damn it.
[00:13:50] I found a problem, I found a problem that must be rectified immediately, okay, so there's a problem in the spec, that I, oh god, come on Rob, I don't have that much time, I want to get this done, alright, so, we have a situation in Houston,
[00:14:09] Let's see, this is why I'm doing this.
[00:14:12] A pagan grammar.
[00:14:15] And you'll notice this one has the arrows correctly done.
[00:14:21] Yep, yep, yep, yep.
[00:14:23] I thought I fixed that.
[00:14:24] I'm going to say AST long dot.
[00:14:32] I've got to make sure to get this right.
[00:14:34] Otherwise, it's because everything else is built on it.
[00:14:37] I thought json.new.
[00:14:40] diff ast-long with the ast-long.json.new.
[00:14:48] Yeah, I thought so.
[00:14:50] Hmm.
[00:14:50] It looks like I had not fixed it.
[00:14:55] You know, but all this is supposed to go away anyway.
[00:14:59] So, actually, I put these all under the ast.
[00:15:02] Oh, this is, no, no, no, no, no.
[00:15:04] I'm confusing something here.
[00:15:06] So these things here are what the grammar of the AST files is.
[00:15:13] So that's a different thing.
[00:15:14] All right, so I just need to move AST-long.new to AST.
[00:15:20] I'm glad I caught that because that would have made my day bad later.
[00:15:28] I'm almost positive that the, I think the reason for that is because I already did the short form,
[00:15:36] which is the one I've been using for creation and stuff, and I'm almost positive of that.
[00:15:41] So I'm just doing a comparison here, and temp ast.json, let's do that.
[00:15:51] And then this is just the ast.json from the temp ast.json.
[00:15:57] This should have no differences.
[00:15:58] Wait, it does have a difference.
[00:16:00] That's not good.
[00:16:01] Why are there differences?
[00:16:03] Get status.
[00:16:06] Get pull.
[00:16:09] I can't.
[00:16:13] Oh, I know what's going on.
[00:16:14] I know what's going on.
[00:16:17] I feel silly.
[00:16:20] I feel really silly, okay, well, this is the problem, I have two repos, and I forgot to pull down the repo from one, and the other one is a submodule of another project, and that's the one I've been updating, so, yeah, everything was good, the world is rosy, I just have these two copies of this, and I forgot to pull down, watch, it'll fix it,
[00:16:48] there we go all right so the moral of the story there is do not have two versions of the same
[00:16:53] repo even if one's a sub-module of another repo so remove rf spec uh you are now permanently
[00:17:01] banished from my collection of repos because i would rather use the one that's the sub-module
[00:17:06] of pagan-go because that's where i tend to make more of my errors i don't use sub-modules in
[00:17:11] general but i and that one i really have because there's a lot of work going on with it and that
[00:17:15] will play to our benefit later when we start to build from it. But to get back to our command
[00:17:24] invocation thing, so let's do this. Let's copy those modules over from the right place.
[00:17:31] We're going to copy them from spec this time. We'll copy them from pagan-go. Not master.
[00:17:38] so this is the, you know, sort of master branch, um, after spec copy, pegan-go, spec, oh, that didn't go all well, um, to, I don't know, let's see, lst, pegan-go, slash, spec,
[00:18:03] Wait, oh, I'm in the spec, duh.
[00:18:05] Oh, God, I feel dumb.
[00:18:09] There, okay, so we don't want the AST directory.
[00:18:13] Let's go in the spec, and we should know that first run.
[00:18:18] What did I check, by the way?
[00:18:19] So there's our arrow, and there's our res token ID,
[00:18:23] which is what we're supposed to do, and this is the res token.
[00:18:25] So that means we have the right one, and that's ready to save.
[00:18:30] should probably um frankly i should probably add the grammar again because i don't know if i have
[00:18:35] the right one so we're going to copy the spec grammar over this was not the main event for
[00:18:41] tonight but this is definitely important so i'm going to do this before this gets saved off once
[00:18:48] again i'm preparing the master branch for archiving eventually by kind of locking into it a certain
[00:18:57] state uh that is very reliable i'll just come back to it um
[00:19:03] ast-json we have that yeah we already checked that all right just double checking
[00:19:12] okay so here comes the good part this is the part that i wanted to show you how do we make
[00:19:18] a command that's also a part of a module that's primarily a package right and how do you know
[00:19:23] know it's a package first of all so there's a pattern it's convention pattern whatever where
[00:19:28] you you name you don't look if you have a command you generally name it main it's just it's just
[00:19:35] kind of a convention um there's no rule that says you have to do that but it's kind of a convention
[00:19:41] the other convention is that if you are a library um generally you have um other files in here in
[00:19:49] In fact, more specifically in this case, I don't have one, but generally speaking, you should have a pegging, you know, a library, a file that matches the name of the package.
[00:19:59] I've seen people use lib before, just to kind of tell everybody that they have a lib.
[00:20:04] I'm missing a couple things here from the package, which is traditionally found here.
[00:20:11] So one of them is doc.go.
[00:20:13] This is usually where people document their packages
[00:20:19] and they'll put, because the convention is that you have a comment that starts before,
[00:20:25] and then people who have particularly long packages are doing like this,
[00:20:29] like it always has to start like this, your package pagan is the, is what, you know, blah, blah, blah.
[00:20:37] And you just write, it's a big old long duck.
[00:20:38] Okay, so that's something that's usually here.
[00:20:42] The other one that's not here is usually pagan.go.
[00:20:48] And this one doesn't have one because we end up separating it out into other things.
[00:20:53] I'm going to go ahead and make one anyway.
[00:20:55] You know, if you really want, I could probably just, sometimes people will do, you know,
[00:21:03] if you don't have a lot of stuff that's going in the main file, it doesn't make sense to
[00:21:08] put in the main file because it's like Node and Scanner and all this stuff that goes into
[00:21:11] So in subpackages, you can just use your doc as your pagan.go for the top level.
[00:21:17] So this is pretty common.
[00:21:19] Bottom line, when you have a library module, so there's the terms, there's modules, libraries, and commands.
[00:21:28] And modules can contain one or more packages or commands.
[00:21:36] So a package has to, you know, they all have to have all the same package name.
[00:21:41] So all the files in here have the same package.
[00:21:44] And if you ever move files around between sub packages or something like I have here,
[00:21:47] you get a problem because, you know, it says, I don't know what you are because I can't infer what package you are.
[00:21:52] It doesn't look at pega.go to decide what the name of the whole thing,
[00:21:56] nor does it look at the name of the directory.
[00:21:59] And you might think it does, but it doesn't.
[00:22:01] it it would definitely okay but commands on the other hand they do look at the directory name to
[00:22:06] decide what they will be named when they get compiled so let's move now to commands okay so
[00:22:13] how do we do commands commands are traditionally in a cmd directory and as i said earlier if you
[00:22:20] have a big big project that has lots of packages and lots of commands and also a lot of documentation
[00:22:27] extra stuff at the top level that that that would kind of get confusing as you can see here we have
[00:22:32] contributing cto license also so you can't you know kind of starts to get noisy in there and
[00:22:37] you can't really see what's going on in which case you might want to make a pkg directory
[00:22:41] but when you do that you really make it hard for people to import your thing because now they have
[00:22:46] to do import blah blah slash pkg and that's just a bad i would say that's even an empty pattern to
[00:22:53] to do that. So if you plan on having your packages imported by others, the way to do this is to have
[00:22:59] the package be the top level and just keep it small. People that use PKG are generally making
[00:23:05] an application and they're just using kind of a monorepro post and all the other packages are in
[00:23:10] there. All right, so how do you do the commands? And I've covered this before. So I'm going to go
[00:23:15] how to make one. Under the CMD directory, we will make one directory for each command that we want.
[00:23:24] So in my case, I'm going to make a pagan command. And if you wanted to have several, you could do
[00:23:32] that. I've seen people use the command level as a package so that they can put their really,
[00:23:38] really, really high level user functions at that level. So if other people want to write commands
[00:23:43] and they want to rearrange the commands in their own way,
[00:23:45] they can just import the CMD package and then rearrange them
[00:23:50] so that they, say they want to use a different type of commander or something,
[00:23:53] then they can still call into the really high level,
[00:23:57] highest possible level of packages.
[00:23:59] And so they'll sometimes put all that up here.
[00:24:02] I tend to put that in the top level of my package,
[00:24:04] not necessarily in the CMD stuff.
[00:24:06] But that's just stuff to consider.
[00:24:08] So we have a pagan directory in here.
[00:24:10] We're going to go in here.
[00:24:12] And then we make a file called main.go.
[00:24:14] And this is really strong convention.
[00:24:16] That says, I am a command package.
[00:24:20] And let's go ahead and open it up.
[00:24:22] Package main.
[00:24:24] You have to have a package main for a command, which must have a main function.
[00:24:30] This is must, must, must.
[00:24:32] This is not optional.
[00:24:33] And, I mean, we could just do an import here just to prove it's working.
[00:24:41] hi from pagan now I'm gonna be taking over now you probably know about
[00:24:48] installing if I just want to just run it you know you can go run main this is I
[00:24:51] don't recommend doing this very much but you can do that I could just build it
[00:24:55] right here go build and that will just build me a pagan because it looks at the
[00:25:01] directory name and I can do that so it's pagan and you'll see that it runs this
[00:25:05] one if I run pagan without that it will run the pagan from you know my my install
[00:25:11] And if I want to take over that pagan and throw it out and replace it with the one that I have now, which I'm okay to do with because I'm working on getting this to be the new main one, then you do go install.
[00:25:22] And when you do that, which pagan, you'll see that it's now the same pagan, but it's running something different.
[00:25:29] So, moral of the story there, when you make commands, absolutely make sure that you're not installing commands that are the same name.
[00:25:38] because you cannot use the go method of installing things that even goes for go get so if you do go
[00:25:45] get actually no that's true if you use go get it will it will go grab the command and put it into
[00:25:51] your binary your go bin directory wherever you have that defined by the way mine is defined in
[00:25:56] as it go path or go bin yeah my go bin is here because i have go path set to
[00:26:03] to here in my in my bash rc let me go show you so if you don't do that the default is going to be
[00:26:11] the go directory in your top level home directory um i strongly encourage uh creating a dot local
[00:26:18] for that kind of thing uh it's pretty much the modern convention for unix
[00:26:22] and let me go see if i can tell you how i set that i don't know if this is in my public or not
[00:26:32] so we'll find out yep there it is so I have oh there's a number of things to
[00:26:40] configure for your go I wasn't going to cover this I'm going to cover it in a
[00:26:42] different video so let's focus here okay so I have my thing makes a go bin
[00:26:50] directory if it doesn't exist already just ignores the air if there's no error
[00:26:54] there and I make a go bin directory where to put everything and then I do go
[00:26:59] ahead and set a go bin if you have a go bin set when you go install it will put
[00:27:02] into the bin file wherever it is and if you have a go path i also put that under there for extra
[00:27:10] because i didn't i didn't like having it could have had that be the default and then bin could
[00:27:13] have been some other place and that's totally fine you don't need this level of granularity
[00:27:18] um and in these other two settings i won't get into too much detail right now but please take
[00:27:22] note of them go proxy direct is really important during development um go proxy says i don't want
[00:27:30] to use the your cached copies of all of the new github and gitlab stuff and that can cause a
[00:27:37] problem during development when you're trying to import other external packages um you know go
[00:27:41] modules and they're they're they're not there this this is less secure and slower um and you might
[00:27:48] want to change it later on in definitely production you would never have that um but it's it's nice
[00:27:53] when you're doing development there's another setting for development go that's really valuable
[00:27:57] um go private this i i won't do this is really important um what this says is it says these i
[00:28:06] want to allow the use of private external repos on these two servers and you could set this to be
[00:28:12] if you're on inside of an enterprise or something you probably know about this already because you
[00:28:15] have had to have set these to your internal company corporate servers in order to pull
[00:28:21] from those repos if you don't have that it won't allow you to pull private ones now they might be
[00:28:26] public and within your enterprise you wouldn't have to put go private but this this does allow
[00:28:30] me to use private repos on both of them and um uh which i find is fine sometimes the reason i do
[00:28:37] that is because i'll have i'll have a private repo that i still want to commit on stuff maybe i want
[00:28:44] to pull from it uh it's to tell you the truth it's not that essential to have a go private repo
[00:28:49] because environment variable if you know i did that before i had discovered uh go uh go mod
[00:28:57] replace and i'm going to come back up from away from this for a bit and show you what i mean
[00:29:00] uh so there's no go my replace in here but if if you if you wanted to say okay i want to use
[00:29:08] something you might want to put a replace directive in here and um i actually have a
[00:29:13] project that uses that uh i can think if i can find one um i think i probably even use it in
[00:29:19] the old pagan project let's check um yep there it is so this um that what this does is it says
[00:29:28] these replace lines which this is an open issue on this because this gets saved if this gets
[00:29:33] saved in your production directory unless every single person who installs using exactly the same
[00:29:39] repos, it will fail. So, but this is a way to say, Hey, I don't care about even going out to the
[00:29:47] internet, even for private repos. I don't care this. Anytime you find import gilab rwx command
[00:29:53] tab, I want you to use my local one. The end. Don't do anything else. You should never, ever,
[00:29:58] ever, ever, ever have these lines in production code ever. You probably shouldn't even have it in.
[00:30:03] The only thing it should be really in is in branch code. And the problem is, is you can't
[00:30:08] set a git ignore on this file because you have to have it in order for the thing to compile
[00:30:12] so if you add this and you're branching and you're doing some testing or something make
[00:30:17] absolutely sure you take it out before you commit it or you do your pull request otherwise you're
[00:30:21] going to break the entire package because it's going to it's going to put those replacements
[00:30:26] then people can put them on their systems they're not going to have these files and they won't
[00:30:28] compile won't install it won't work so so be really careful with replace but replace um saves
[00:30:37] you the hassle of even setting a private like we were just showing. So you don't even need to go
[00:30:44] private because why? Because it doesn't matter what it is. As long as it's on my system, I'm just
[00:30:49] going to go use it. All right. So that's really, really valuable. I really like that. All right.
[00:30:56] So back to our commands. And what do we got here? So that was my sample. Let me close that down.
[00:31:07] Alright, so back into the cmd directory. We're going to descend into the depths. You don't have to do this, but you can stay up high if you want. So I'm going to make a main command. I am going to try to do this the way that everybody else does instead of using my crutchy command that I come really used to using.
[00:31:27] My command tab completer does some really, really interesting magic with init, which some people really hate.
[00:31:34] There's nothing wrong with it. It doesn't slow anything down.
[00:31:36] And it's a command, for God's sakes. It's not like a high-performance library.
[00:31:40] But what it did allow was the use of command completion pretty easily and the way to document different subcommands.
[00:31:48] So that's something I'm going to leave out there.
[00:31:51] The reason that I'm kind of shying away from using even my own commander is, honestly, I am really, really anti-dependency right now.
[00:32:01] I am just like, and I finally am kind of adopting the position that the Go culture has in general.
[00:32:09] And that is, thou shalt not build unnecessary dependencies on anything else.
[00:32:16] And I just, I want to say that kind of explicitly because that is the antithesis of the node
[00:32:21] community. The node community makes the, you know, the culture of the node community, the ethos of
[00:32:28] the node community is small packages and lots of them. And by the way, not check some to any of
[00:32:34] them. And yeah, that's how you get the Lodash worm. So it's the absolute opposite ethos. You
[00:32:42] It's more likely to have somebody on a go list tell you, why aren't you just cutting and pasting
[00:32:47] that particular bit of code and putting it into your own code so you don't have an external
[00:32:51] dependency? Are you ever going to need it again? And so there's this FUD that you're going to end
[00:32:55] up missing out on somebody else's update, right? Well, that's the same kind of thinking that got
[00:33:00] us into the fucking Java object-oriented programming mess, right? So, oh, well, what if
[00:33:05] somebody updates this class? I want to get the latest one. Yeah, you want to do that, but you
[00:33:08] want to do it under a controlled circumstance you don't want to have somebody update the package
[00:33:12] and then have you go update and boom or whatever break everything so so the culture behind go
[00:33:18] development which is yet another reason i love the go community is to make sure you know what is in
[00:33:26] the code in your application think about that for a second it's kind of funny that somebody has to
[00:33:34] tell you that. You should actually know what the lines of code are in your application. It's okay
[00:33:40] to like, you know, there are certain times when you have to say, no, I'm going to take on this
[00:33:46] library. But every time you take on a dependency, you are answering for every line of code in that
[00:33:52] dependency. And when it breaks and kills somebody or something like that, there's just too much code,
[00:33:59] i know particularly for node but but here's the thing here's the thing you should at least look
[00:34:06] i i get it right you can't there's millions of lines of code out there and but if it's not in
[00:34:11] the standard library you better be damn sure it's a well-used package and then and give it some but
[00:34:16] you know what lodash was so lodash everybody you know they signed off on it millions of people said
[00:34:23] oh yeah i want to use lodash and it was the source of the greatest worm ever deployed in history from
[00:34:30] a repo in fact they're still recovering from that error and you know because there's no check something
[00:34:36] really my point is is that the the the lackadaisical attitude that kind of comes out of this yeah just
[00:34:42] write a lot of packages and just import them automatically and not have a lot of dependency
[00:34:46] is is an anti-pattern in the go culture the go culture is like you need to at least try to know
[00:34:53] what you're putting in here you know at least think about it don't don't don't go out and look
[00:34:57] at a a 0.8 you know package that i'm on this that you know a 0.8 package you know version in and go
[00:35:06] that has what you think has in it and you see what it needs and you're ready to read me and
[00:35:09] now it's massive it's in your it's in your production environment with no testing so i
[00:35:14] you know look that's all i'm not going to rave on that but but i'm explaining why
[00:35:18] that i'm going to drop my own dependency on my own library that i love uh and that really provides
[00:35:23] some awesome command completion automatically but i'm going to drop that and i have only a few
[00:35:28] minutes to do this so that unfortunately means that i have to do things a hard way and so there
[00:35:34] there are uh the easiest hard way of the two hard ways is to use flags if you want to do documentation
[00:35:43] but if you if you really don't care about a lot of extensive documentation so there's two ways to go
[00:35:48] here my tab complete commander takes the assumption that you should bundle your documentation about
[00:35:54] your command inside of your command and some instead of as a separate man page you should
[00:35:59] bundle the code that takes care of tab completion within your command instead of another shell
[00:36:04] script that you should take make you should really make your commands independent of any other any
[00:36:09] other messy stuff that they would have to install that would require them to be you know like a full
[00:36:13] a full uh package you know module like apt install or arch pacman thing because why because you don't
[00:36:20] you just want to be able to send somebody the command and as long as they check some of the
[00:36:23] command to make sure they have the right one they got everything they got their documents they got
[00:36:27] all and i believe in doing that and i still think that there is um there's a better answer than the
[00:36:33] existing options that are out there um without adding extra external dependencies and and i
[00:36:38] would like to explore what that is so with the last 15 minutes here i have here i'm going to go
[00:36:42] try to have when I go ahead and try to port my existing my existing peg command to that so so
[00:36:50] using my old command I had this is all I had to do I said import from command tab and set up set
[00:36:58] up the default command as peg and then and then as there's one file name for each one of the main
[00:37:04] commands pagan is the main command and I do the documentation of the command here and I get this
[00:37:09] version of the sub command I can set the defaults and I mean I really like this
[00:37:13] thing I do I just it's just so nice I get I just whoops I just get so much
[00:37:18] stuff for free from it let me go let me show you this difference here so go
[00:37:24] build that'll give me a command so I can do pegging help you can see I get all
[00:37:28] this really awesome documentation for free so it's really hard because I kind
[00:37:33] in fact um my new no dependencies uh ethos has got me thinking that i might want to re this never
[00:37:41] made it into an official uh production release i've i've been using a lot for little projects
[00:37:47] that i have um but i'm i'm actually thinking that because i've been kind of in code generation mode
[00:37:53] going you know so much with this pegging stuff that i might actually turn this into utility for
[00:37:58] generating the code um and you know what i'm saying so like like stubbing you know create
[00:38:06] there's the the use of a generator is a really common thing in the go world you have stringer
[00:38:11] you have you know a number of other generators um and so creating a generator utility uh i think is
[00:38:18] is a more you know more in line with the goal culture for dependency management uh in which
[00:38:24] case rather than having to use my commander and and evoke all that extra overhead for the init
[00:38:29] when you start up you would actually make uh you know you would you would write maybe write a readme
[00:38:34] maybe write a yaml file or i'm i'm thinking i'm actually really seriously thinking about doing
[00:38:39] to readme but anyway there's another there's another possibility out there that that would
[00:38:42] be better for the world um than forcing everybody to have a dependency on on corba or cobra or
[00:38:50] whatever. And, um, so, but, and mine and having a dependency on pulling my module and I don't even
[00:38:56] want you to have that. So, so yeah, I think there's a utility to be made there, but, but, um, and that
[00:39:01] would include something that it, that helps you do your own bash completion. So, right. So you
[00:39:04] would run, you would, you would add the tool to your tool chain and you would say, okay, I'm going
[00:39:09] to run this generator and I'm going to end up with bash completion built into my application without
[00:39:14] a dependency on external module. And that, that is like really awesome. The other cool thing would
[00:39:19] be with that is okay this just all makes me want to make pegan an easy mark because if i if you
[00:39:24] bundle read me with it so one of the biggest complaints i have about go uh when you're getting
[00:39:30] into the command creation and stuff is where do you put the docs right do you do you put that you
[00:39:36] can't put it in the main command you can but then who sees it people who do go doc right they don't
[00:39:41] really need to see it because it's command so do you make a man page for it well then that only
[00:39:45] addresses half you know the universe that's going to be using your thing do you do you put a really
[00:39:50] really long-winded um context-based comment inside of your command it well if you're anybody in the
[00:39:56] standard library all the standard tool chain that's what they do totally ugly you know it's
[00:40:01] it's it's it's you know it doesn't take any advantage of color or anything this is where
[00:40:05] rust really kicks ass on on go in terms they really adopted you know this idea of detecting
[00:40:10] the term same with node any of the node community you guys know this right you know i don't know
[00:40:14] how many times that SID's like chalk command has been used even though long story there anyway so
[00:40:20] now and then but I really think there's something waiting out there where you could actually have a
[00:40:26] readme file that that documents the commands and it just uses a particular structure if not a readme
[00:40:33] maybe a yaml file and it does have a really nice documented structure for the command that can then
[00:40:38] be used to generate the front-end interface and the front-end interface code which I'm about to
[00:40:44] write by hand all right so so I'm glad I kind of uncovered that while I was going through this
[00:40:49] because I do think there's another option out there but it's going to depend on parsing and
[00:40:54] some other thing so what I really need to do is get this main function the main the main commands
[00:40:59] there is a default command I don't know if you saw that but the default command right now is print
[00:41:04] um and all print does is print just does this all right so we have to copy all this code over
[00:41:12] uh this is actually also reading the first argument uh from args it gets passed in so
[00:41:18] i'm going to attempt to do this uh without any um i'm not going to use flags let's put it that way
[00:41:25] don't like flags um if you guys don't know what flags is flags uh is a it's a package that's
[00:41:34] they're just sort of help you but it's it's it really forces you to use dashes and and i don't
[00:41:42] necessarily want to use dashes um so yeah flag int blah and it gives you a little help message here
[00:41:49] this is a standard library so this doesn't just doesn't invoke any other requirements if you want
[00:41:55] to do it this way um but you have to use dashes and i maybe i'm reading this let me see if i've
[00:42:03] missed something someplace along the way um i've never known it to not have dashes the following
[00:42:08] are permitted um you know see flag dash this and this and the people who made this in the standard
[00:42:15] library are very much from the era of you know get opt the get up world with you know dashes
[00:42:20] and then they have the whole terminator it's very common most of the tools have the two dash
[00:42:24] terminator in it this is very very get out you know um stuff but it's not very sub commandy and
[00:42:31] you know i prefer a sub command approach um that doesn't necessarily have to have dashes in it so
[00:42:36] that means i have to take more fine grain control over over how this stuff's being parsed i'm not
[00:42:41] against dashes for other people they want to use them i just i just don't i'm personally i i'm
[00:42:47] tired of it and that's why i made tab commander if you want to read about it or um because it it
[00:42:52] assumes a world where we actually use something closer to natural language which by the way also
[00:42:58] translates really well the conversational interfaces if you have access to a command
[00:43:01] line from your phone or something you can actually call these commands just by speaking them to your
[00:43:06] phone which you cannot do with any of these dashed options which makes me think the time of dashed
[00:43:10] options um you know is is maybe gonna change a little bit it's not going away obviously since
[00:43:17] so many people use it um but it could you know some interfaces don't need this and mine certainly
[00:43:22] doesn't so um that's a rant about flag that's why i don't want to use flag so i'm going to go ahead
[00:43:29] and um uh attempt to do this which is plain old args and and this is how you would do it so this
[00:43:36] is the first thing you need to do is go get your args. So we're going to do that. I only have about
[00:43:41] eight minutes left to do this to get it started. So I'll try to get this one done. So the first
[00:43:46] thing we need to do is you're going to get the args. So I'm going to do args equals os.args.
[00:43:51] I'm pretty sure. Is that it? Yep. And then just for fun, we just do fmt println. We can just
[00:44:00] print all the args out just to see what's going on. And I'm going to split this down here and go
[00:44:06] ahead and um cmd uh nope yes yes all right so here we are i'm going to go i'm going to go install
[00:44:18] and and this is a little annoying when you're doing testing against a command you have to set
[00:44:23] up your own kind of loops to to just keep running the thing um and that's fine you know peg in so it
[00:44:29] just prints out the arguments that's the first argument uh arg zero is always uh the argument
[00:44:34] that is the command if i do dot slash pagan um which pagan so this is important so if i
[00:44:40] if i actually executed the full command um this is more of a unix programming lesson than a go
[00:44:47] lesson right now but so that shows you the whole thing you can actually do some pretty amazing
[00:44:51] things with this we used to do this for daemon code uh code that runs all the time and we would
[00:44:56] change arc one arc zero dynamically in order to change what was being displayed in the ps table
[00:45:06] to give status when someone did a ps to see what what status the thing is in so they didn't have
[00:45:10] to send it a hub signal or something like that to get the info from it that's a you don't know
[00:45:14] what that means don't worry that's more of a unix thing people but it is a cool little thing you can
[00:45:18] do with the dollar zero or you know the first argument so so as you can see I can put anything
[00:45:25] here and it'll print out the argument right I can do a dash here and you get the dash argument so
[00:45:30] this is this is you know where where you're going with this and and that's the first the first thing
[00:45:37] obviously we're gonna have a lot of switch statements or that kind of thing and thank god
[00:45:43] we can do that so you can just switch if you don't want to use the method I'm using you can
[00:45:48] just switch off the first argument so first of all before we do any of that we need to make sure we
[00:45:52] have enough arguments so if the um if the length of arguments is less than one uh let's see if the
[00:46:02] length equals one the length of args is less than or equal to one which it should never be less than
[00:46:08] but whatever then we're just gonna bail right so uh and for now that just means i'm gonna
[00:46:19] bail and i should probably be printing this to standard error um i have enough time let's go
[00:46:26] look how to do that um you know i'm ashamed to admit i don't know how to do that right off the
[00:46:34] bat um go i know it's a print print f but uh i think there might be a faster way uh printing to
[00:46:41] standard error i'm i'm almost positively going to tell me to use print f but we'll see uh how
[00:46:50] to print to standard air with go without without there's a question right there good old stack
[00:46:53] overflow um there it is standard error write string message is this no that's not good that's
[00:47:01] not a parental n you can't use parental n no that's not even a supported keyword they just
[00:47:07] left it in is that what it is is it f per nf are you telling me i have to use f per nf
[00:47:11] arg i was afraid that was the answer i thought there might have been something faster
[00:47:15] but if you say so um yeah it is f per nf there you go confirmed um all right so i'm gonna do f
[00:47:26] I, you know, which is what it would be in C, by the way, I don't think, I think,
[00:47:30] OS dot standard, thank God standard error is already defined for you, right,
[00:47:34] and you have to use a printf, which is, you know, whatever, so usage, and then I get to
[00:47:42] pretty colors and all that stuff, we're just going to say, peg in, and then one of a command,
[00:47:49] and for right now we'll just put the print command and yeah and then what and then you have a
[00:47:59] mandatory there's a syntax for this by the way and you can actually use that syntax there's a
[00:48:04] kind of wish I can remember where it is there's a whole project where you can just write your
[00:48:08] entire usage right that but for this and it'll actually create the thing for you from the usage
[00:48:12] statement how cool is that maybe that's the thing that needs to be built is a generator that looks
[00:48:17] at your usage statement. Hmm. That might be nice. So, so then we go here and then what do you have
[00:48:24] over here? You have, I like to use the brackets. Uh, some people, the old Unix way, sometimes I'll
[00:48:29] do something like that. They'll do like, they'll like file or something like that. Um, that's more
[00:48:34] traditional. I, I like this method. Um, I don't know. I just do. Anyway. So we also have to os.exit
[00:48:42] one to get the proper error message to to play with unix well all right so down here uh go build
[00:48:51] or go install and we can do uh pegging anything and we do pegging with nothing it should give us
[00:48:59] an error gives us usage oops i need a line return in there all right and um and yeah
[00:49:07] i'm gonna do go install peg in yeah yeah whatever all right peg in and it'll say usage and there's
[00:49:17] no color or anything uh and that of course if you're gonna start adding color you should detect
[00:49:20] tolerant color you should make sure you should detect you're not in a pipe and all that jazz
[00:49:24] uh and all that work really makes sense to have a generator for all this to kind of thing because
[00:49:29] you don't want to have to think about that every time you have to write it
[00:49:31] um you know if you want those pretty colors so so there what and then and then i have to do
[00:49:37] and about done today you just need to pick a command and in my case I already have the command
[00:49:43] I'm going to need to do let's see so if I have standard out here I am doing command usage and
[00:49:49] everything I'm going to just jump right ahead to the main event I'm checking for suffixes and blah
[00:49:54] blah blah I'm going to go right into read a file and then go ahead and print it so here's the print
[00:50:03] command, I can actually include that command in here. This is what gets really hairy, is that
[00:50:08] your main command can get really long. And so, yeah. So let's do this. Let's say, so now we're
[00:50:15] going to switch, we're going to switch on the command and we can switch on os.arg, args, wait,
[00:50:25] i already got it os args ah we can switch on args uh one uh and we can do case actually we could put
[00:50:37] a default so let's just do usage down here i mean this is the same standard stuff right that you
[00:50:45] would do even in a shell script i wonder how fast i can do this two minutes i don't know if i can
[00:50:50] make it we'll see if I don't make it I don't make it all right so length return if nope don't need
[00:50:58] that just need this um okay get ready here um usage and done yeah usage all right that'll exit
[00:51:17] the system just fine you know basic stuff you guys probably have done this many times so you
[00:51:26] go programmers out there uh still have an error here what's going on um switch oh default usage
[00:51:34] so the default is usage
[00:51:40] Um, yeah, and, uh, case, so if the first word is, uh, print, actually the default could be the print command, and so I could say print, right, and the problem is, is, is, is, um, I need to call it something else, uh, uh, I don't know what to call it, uh, uh, print, uh, grammar, how about that, print, how about show?
[00:52:10] I don't know. I don't know.
[00:52:11] Fine, I'll do this, because I'm almost out of time.
[00:52:17] Actually, I'm going to get interrupted here.
[00:52:19] We're going to get a call.
[00:52:20] I think you guys can probably figure out the rest.
[00:52:22] It's not hard, right?
[00:52:23] So all you need to do now is just put the code in here and call it,
[00:52:27] and you've got your argument.
[00:52:28] Now, what about documentation and all that stuff?
[00:52:31] Well, you'd have to make a command for it.
[00:52:34] But by doing this, we get to the next level.
[00:52:40] So case print, let's just go ahead and print.
[00:52:44] I can leave that off and just have it be to default, because why?
[00:52:48] Because, you know, fall through even if I wanted to.
[00:52:53] But I can have case help, you know, print help or something.
[00:52:59] would print help
[00:53:05] and then print here
[00:53:07] func print
[00:53:09] and I'm going to go ahead and do this code
[00:53:13] so node equals a grammar
[00:53:15] I'm going to go ahead and print it out
[00:53:17] I have to parse the whole thing
[00:53:18] those all have function commands now that I can do better
[00:53:21] this is why I'm doing this
[00:53:23] because I realized that I have my external interface
[00:53:25] for my pagan packages a lot better now
[00:53:27] I don't have to create an AST grammar
[00:53:29] and then print it
[00:53:30] and I can actually just call
[00:53:31] at the top level of the
[00:53:32] the top level functions of the API
[00:53:34] alright so that's what I'm going to be doing
[00:53:36] I'm going to close out today
[00:53:37] hopefully that's been helpful
[00:53:39] if you have questions let me know
[00:53:41] and we'll talk later
