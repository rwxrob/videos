# How to Start a Golang Project Right

Rob walks through starting a Go project, from setting up a repository with a license and README to running go mod init. Covers how to run, build and install a command, create a library package with exported functions, try code with a test file, and place commands in a cmd directory alongside a package.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Repository, license, and README setup
3:07 Using go mod init and replace
6:41 Creating a basic main.go command
8:00 Using go run, build, and install
12:53 Making a library package
18:59 Exporting names with capital letters
22:05 Trying code with test files
25:18 Adding commands in a cmd directory
28:51 Installing the command and troubleshooting

`#golang #go #programming #gomodules #vim #gitlab #coding`

## Category

Science & Technology

## Transcription

[00:00:00] So as usual, I've just been making videos about stuff as I work on it.
[00:00:03] You can see a lot of people in the chat with me on this glorious Sunday
[00:00:08] Father's Day. Happy Father's Day to everybody out there.
[00:00:11] I am just going to be making a new, a new project.
[00:00:17] And so I thought I'm going to do it.
[00:00:19] I thought I'd go ahead and talk to you about what's going on and what I'm doing.
[00:00:22] As you can see, I've got a number of things already stored in my GitLab.
[00:00:27] And the first thing I need to do to get started a project is to create a GitLab repo.
[00:00:33] If you're on GitLab or GitHub, but preferably GitLab, go read about that.
[00:00:39] GitLab, actually, you can create a directory and you can actually use that
[00:00:43] directory to just set it right up to GitLab and start a project right away.
[00:00:48] In fact, GitLab is the only place that you can start a project without any,
[00:00:54] without even touching the website. So super cool.
[00:00:57] This is, I mean, I have a license in here.
[00:00:59] Of course, the standard stuff you would have in most GitLab repos.
[00:01:03] And I put the new general public license, version two.
[00:01:07] I'm a big proponent of that particular license.
[00:01:10] It's probably important for you to put a license in here and you can do this
[00:01:13] through the GitLab repo, I mean, through the GitLab tool, if you want to do that instead.
[00:01:17] But having a, having a license from the very beginning is kind of important.
[00:01:21] Make sure you know what you're going to do.
[00:01:22] If you want a permissive license, I strongly recommend Apache 2.
[00:01:26] It's by far the most trusted open source, you know, progressive license akin to MIT
[00:01:34] or BSD, which, you know, those, those both have problems.
[00:01:38] There's lots of code released under VIT and BSD.
[00:01:40] But, but if you're going to do a permissive license, there's a lot of really good
[00:01:43] argument to use Apache and that's a separate video.
[00:01:46] But so, so then you got the license in there.
[00:01:50] I always think you should have a read me and your repo.
[00:01:54] This talks about my knowledge management tool.
[00:01:57] I can go ahead and update it.
[00:01:57] This is all a markdown.
[00:01:59] So lots of videos are marked down out there, including some for me.
[00:02:03] It talks about final permutation of Rust, which is no longer a thing.
[00:02:06] I just decided to dead in another video to throw Rust out the door.
[00:02:11] Rest is just not fast enough.
[00:02:13] Sorry. You can, it might be runtime might be a little bit faster, but writing
[00:02:17] and Rust takes a ridiculously long time.
[00:02:20] Not just because I don't know it because the language syntax is really
[00:02:23] dense, hard to learn and unnecessarily complicated.
[00:02:27] So I'm coding and go knowledge management creation.
[00:02:30] So there I'm going to get rid of that little thing.
[00:02:33] Here's some of the ideas for this tool, what it's going to do.
[00:02:36] Can edit blah, blah, blah, a number of these these individual things.
[00:02:39] So I took some time and made a read me about actually what I'm doing on the project.
[00:02:43] That's not specifically related technically to how you're going to go ahead
[00:02:46] and create a go project.
[00:02:48] However, I do feel like it's really an important step.
[00:02:53] In fact, I'm strong believer that you should actually write if you if you can,
[00:02:58] you should write the test code first to kind of decide what it's going to do
[00:03:02] and how to organize that.
[00:03:03] And I'm going to talk about that in a bit here more.
[00:03:06] So there's a few.
[00:03:07] I mean, there's so many things we can talk about, how to start a good project.
[00:03:10] But the first thing you need to know is mod init.
[00:03:13] So go mod init.
[00:03:15] And this is not covered in any book currently because it was a part of 1.13 and go.
[00:03:20] And none of the including head first go, which I recommend up to date on this particular thing.
[00:03:25] There are no good books on this.
[00:03:28] But you know, you can, I think it was called essential go.
[00:03:31] Is that right?
[00:03:32] I can't forget the name of it.
[00:03:33] There is one other resource for that.
[00:03:34] I can look those up for you later.
[00:03:36] But so go mod init.
[00:03:37] So go mod init and then you have to give it the path that it's going to use
[00:03:43] on the Internet and that usually matches your repo here, which I have.
[00:03:48] This long repo visible for you guys to read, read here, so you know what's going on.
[00:03:52] So that creates a creates a go mod file.
[00:03:56] And this go mod file tells, you know, what module it is, what version of go you're using.
[00:04:01] I've got the latest here.
[00:04:04] And eventually this is going to be a place to list your dependencies and things like that.
[00:04:08] There's also a really important directive.
[00:04:10] And if you don't, if you forget, you later on when you need it and you hear about me
[00:04:13] saying it in this video, you'll remember it.
[00:04:15] So making, you know, a note that you probably will need something called a redirect.
[00:04:22] And what it does is it or replace, sorry, it's a replace keyword.
[00:04:26] And what it does is it allows you to do multiple concurrent package development
[00:04:33] efforts at the same time without requiring you to pull down public repos and stuff like that.
[00:04:39] There's some other things you can do there to allow private development that are not the defaults.
[00:04:44] And this is, this is something beginners trip up on a little bit, particularly advanced beginners.
[00:04:49] That's a thing where, you know, you're trying to develop more than one package at the same time.
[00:04:53] And I tend to fall into that category.
[00:04:56] And I didn't know about replace for a very long time.
[00:04:59] So I'll do a separate video on replace when we need it.
[00:05:02] But right now, just know that that's a thing and remember to come back on it.
[00:05:07] So yeah, guys are arguing about languages.
[00:05:12] We're not going to talk about that right now.
[00:05:14] So subpoena gal, I don't bother them.
[00:05:17] They're good people, though.
[00:05:22] When are we not?
[00:05:25] This is what makes this little vibrant community so great.
[00:05:29] We can respect each other and disagree revetly until we arrive at a good point together.
[00:05:35] So here we go. I'm going to go ahead and we got everything ready to start our application.
[00:05:40] We got our license to read me. We have this thing.
[00:05:43] There's no concept of like an SRC directory.
[00:05:47] You'll see some package management documents out there.
[00:05:51] And there's actually one GitHub repo that, you know, professes to be like the, you know,
[00:05:57] the end all example of things you might end up putting in your go directory.
[00:06:01] Part of the reason that this all exists is because there is no canonical, you know,
[00:06:05] a specification for how you should put stuff where, other than the go mod, right?
[00:06:10] And that leaves some room for adjustments.
[00:06:16] Yeah, for science's name, it's thank God.
[00:06:18] Just that reason alone is enough.
[00:06:22] And so let me just say there's basically two things you're kind of making here.
[00:06:26] You're either making a command, a quick and dirty go command,
[00:06:29] which usually would use shelf war or something, in which case you're almost
[00:06:32] going to have a main.go in here, in my opinion, or you're going to make a package.
[00:06:39] And I want to show you how to do both of those real quick.
[00:06:41] So the first of them is to just make a basic main, you know, command main.go.
[00:06:47] And when you open it up, you'll get, you know, you'll get your main.go.
[00:06:53] You can do a package main main and I don't have my do I?
[00:06:57] Yeah, no, but I haven't.
[00:06:59] So then, you know, you can just do your funk main, I'm going to screw this up
[00:07:03] because I've been coding a show for the last two weeks and then Russ for the last
[00:07:06] two days, it's going to be hard.
[00:07:09] But and you'll see that I'm I've got a two to two space indent again.
[00:07:14] Yeah. So that the first thing I'm going to notice is that when I tab, that's
[00:07:18] the two I have two space and then set the standard requirement for all go code
[00:07:23] is to use tabs, but never fear nobody ever types the tab into their code.
[00:07:29] And so so here we go.
[00:07:32] We've got package main and there's a real, you know, a secret here.
[00:07:36] There's actually a Printerland statement.
[00:07:38] It's buried and unsupported and go, but we can go ahead and use it for today.
[00:07:42] So hello world.
[00:07:44] I use this Printerland all the time when I just want to, like, you know,
[00:07:47] put a quick and dirty print statement in there that I really don't want to leave
[00:07:50] in my code long term because then I can quickly find them, search for them and delete
[00:07:54] them later.
[00:07:55] I use Prince Samus for debugging a lot.
[00:07:57] I think a lot of developers do even though they don't like to admit it.
[00:08:00] So how do I build it?
[00:08:02] So go build.
[00:08:03] If I wanted to just run it, I can do to go run main dot go and that'll just run
[00:08:06] the command.
[00:08:07] I just, you notice it compiles and runs faster than a Python script go,
[00:08:12] the go community and the go developers are original designers are very proud of
[00:08:17] their compilation speed.
[00:08:19] In fact, so much so that they rather than using angle brackets for generics that
[00:08:22] are coming, the leading proposal right now has parentheses because it's easier
[00:08:26] to parse because they've already, they've already worked it out into their
[00:08:29] tokenization of the thing, which is just crazy that they would like make a decision
[00:08:34] like that based on how fast the code compiles.
[00:08:37] Yeah.
[00:08:38] So, so you can actually go ahead and just run stuff like that.
[00:08:41] And then nothing wrong with that.
[00:08:43] Another thing though, if you wanted to build it is to go build main dot go and that will
[00:08:47] build out a program that matches the file name, which is unlikely to be what you want.
[00:08:54] In fact, that's, you saw it, I run pretty fast too, right?
[00:08:57] In fact, go runs so fast with go run, there are people who write go scripts,
[00:09:03] a kid you not, they write go scripts and they run them with shabang lines that
[00:09:09] are go run, which I can't recommend to you.
[00:09:11] That's not the way it was designed, but it's really interesting that that's still
[00:09:14] faster than Python.
[00:09:16] So, anyway, we're going to go ahead and remove this one.
[00:09:20] So if you just do go build by itself, go build.
[00:09:24] That will build out a binary, as you can see, that matches the name of the parent directory,
[00:09:30] the containing directory.
[00:09:31] So now we have hello world and it just runs.
[00:09:36] Another thing you can do though, and this is, this is so easy, as you can do go install.
[00:09:43] And so for long as you've got your go set up, which we're not going to talk about here,
[00:09:46] but if you got your go set up properly, it will put it into your binary and then I can
[00:09:49] search for kn, and you'll see that the kn that lives in local go bin kn is the one that's
[00:09:56] going to going to go.
[00:09:57] And that happens to be in my go path, which I have set in my environment, and it's really
[00:10:02] the only thing you need to set.
[00:10:04] If you set a go path, it will definitely, it will look for the bin directory in there
[00:10:07] and set that.
[00:10:08] So that's something you might want to, you might want to add to your, to your environment.
[00:10:12] Well, I've done it.
[00:10:13] I might as well just talk you about it.
[00:10:14] So if you want to set up your environment properly, let's see if I can find mine.
[00:10:20] Ooh, the bin go, I've got my install, come in, directory, nope, nope, nope, oh, well,
[00:10:30] I'll do it in another video and I'll just, I'll just cut this part.
[00:10:35] There's another here, there's another, these are going to be hard to read.
[00:10:41] Yeah, forget I, forget I say anything, so it's like my broken environment, because it's got
[00:10:46] all my colors in there.
[00:10:49] Clip, all right, I'm going to clip that part, new program, which I learned as a higher level
[00:10:55] language, Python, go for sure.
[00:10:57] Go and bash for my recommendations, JavaScript, bash, go, those are my major recommendations.
[00:11:03] Eventually you need to learn C and Rust.
[00:11:05] All right, so there you go.
[00:11:10] Try control out.
[00:11:11] Are you serious?
[00:11:12] Oh, look what control all does, people, yeah, just set up C via clear your screen.
[00:11:17] That's one of my pet peeves, that's why it's having fun with me.
[00:11:20] So here we go.
[00:11:22] So here, here is your main, before we leave this, so I might just recap.
[00:11:27] So to run it, you can just do go run main.go and it doesn't create any artifacts.
[00:11:32] You can build it as it is and it will build it with the name of the file, which is very
[00:11:36] unlikely, usually you're going to need dependencies to be built into it so you can't do it that
[00:11:41] way and that requires you to do it this way.
[00:11:44] Go build, which will then pull everything that it depends on in and make you a .kn directory,
[00:11:50] I mean file to be run, but if you don't want any of those artifacts there and you want
[00:11:53] it to automatically install it into your go path, which you've set predefined when you
[00:11:58] installed go, then you can go ahead and do go install and that will show you that you
[00:12:04] have a .kn tool living in your binary directory, all of which can be run.
[00:12:09] I tend to stick with go install.
[00:12:11] In fact, I have an alias for go A, but it's not on right now, just because I type it so
[00:12:18] much and I don't use a different kind of IDE or anything.
[00:12:26] I use Tmux plus VI for all my development.
[00:12:29] So that's covered in a different video, but that's why you'll find me doing this.
[00:12:33] I'm always, I was raised on command line development and I, even though I used the VS code for
[00:12:38] two years for a lot of web development, I've returned to VIM a little video on that if
[00:12:42] you want to watch that.
[00:12:43] So this is just kind of how to get gone with go.
[00:12:47] I know that's like, so I am right, all those like puns, but it's valuable.
[00:12:53] There is one last thing I want to tell you about though, and that is if you're not making
[00:12:57] a command, if you're not making a command, then generally speaking, so let's say I want
[00:13:01] this to be a library, okay.
[00:13:04] So we're going to, first of all, if you're, I'm just going to remove it.
[00:13:09] So we're starting out, we want to make a KN library.
[00:13:12] That means it can be imported with the go, you know, the import statement, it's an import,
[00:13:16] getlab.com/rvx.gg/KN.
[00:13:19] I want to import this knowledge node thing.
[00:13:24] How would that happen?
[00:13:25] Where would you get it from?
[00:13:32] Do here, as we can do, usually for that case, we would make a file.
[00:13:39] There's a lot, again, there's no canonical way to do this, but very commonly you'll see
[00:13:46] a file that matches the name of the directory, because the directory is going to take, generally
[00:13:52] speaking you want to keep the package name the same as the directory, although there's
[00:13:56] no requirement to do that.
[00:13:58] You can name the package something entirely different, and we're going to do that now.
[00:14:03] So KN.go, so instead of package main, which every command has to have, we have a package
[00:14:08] only this time we call the package KN, all right.
[00:14:12] Now I could have that package be George, right.
[00:14:15] And I could import getlab/rvx/gg/KN.
[00:14:19] That would be my import, but when I'm going to use the package, I would have to type George
[00:14:23] dot for everything, right?
[00:14:25] So in this case, I don't want to do that.
[00:14:27] I want to type package KN, because I want it to match.
[00:14:32] Sometimes people will do like KN dash go, or something like that.
[00:14:38] There's no rules there.
[00:14:40] The main thing you just need to know is that you generally have a package instead of main,
[00:14:45] well, you always have to have that, but you don't have, I like to keep the package name
[00:14:50] the same as the directory name.
[00:14:52] Some people will say, we'll do lib.go, because that gives you a visual representation.
[00:14:57] You should write away that it's a library, and that's the main, so lib is basically the
[00:15:04] main, you know, name for the file, you can have multiple files.
[00:15:09] By the way, in a go, you can have as many files as you want, and all the files that end in
[00:15:13] .go are all as if they all existed together in a single large file.
[00:15:18] There's no scope separation or anything like that that exists in other languages.
[00:15:22] So it's just the only purpose for separating out a file is for functionality and maintainability
[00:15:29] and maybe to match up with test cases, which we'll cover in a different video, which are
[00:15:33] built in to go, by the way, anything with underscore test is considered a test for a
[00:15:39] specific thing for modularity.
[00:15:42] So that's what you've got here.
[00:15:44] So in this case, there wouldn't be a funk main, right?
[00:15:47] Because that doesn't make any sense because it's a package.
[00:15:50] So what I could do here is I could make something a library, you don't, you don't have to have
[00:15:56] a directory structure to make something a library, no, absolutely not.
[00:15:59] You can't, no, you absolutely don't.
[00:16:03] In fact, a lot of smaller libraries will just use the top level.
[00:16:07] Here's why, because when someone goes to, I'm going to show you, we're going to do it.
[00:16:11] But if somebody goes to use your library, they're going to have to type all of that
[00:16:14] path in.
[00:16:15] So you need to really give a lot of thought to what that path is because people are going
[00:16:19] to be hard-coded into your dependency path.
[00:16:22] It's also a reason for you to give a lot of thought about where you host your library.
[00:16:27] So if you're just making a command, you're going to use, that's one thing.
[00:16:29] People can pull down your command and use it.
[00:16:31] But if you're making a library that people are going to build dependencies on, give a
[00:16:34] lot of thought about what you name it, where it lives, when you're ready to tag the thing.
[00:16:40] And those are all stuff outside the scope of this video.
[00:16:44] But there are super important things to consider beginning with what you name the thing.
[00:16:48] And I'm going to show you why.
[00:16:49] We're going to make this a library.
[00:16:50] So even though I don't like the funky word because it's a procedure, a subroutine, I'll
[00:16:54] get over it.
[00:16:55] We're going to go ahead and make it here.
[00:16:57] We're going to say, I want to say, I don't know, let's say greet, okay?
[00:17:02] So we'll have a greet function, it's your first introduction to functions.
[00:17:06] I think teaching goes, you have to throw everybody right into functions right away because, you
[00:17:11] know, everything you have to have a main function.
[00:17:13] There's no like teaching variables and assignment and data types and all that stuff before functions
[00:17:17] because you can't even code without a function.
[00:17:20] So we have a function here, I'm going to go ahead and put in a greet, I'm going to say,
[00:17:26] in this case, well, I'm pretending here, I'm going to throw this away, this is not part
[00:17:30] of my actual project.
[00:17:31] But if I was going to have a greet, I want to say, well, let's just say, for simple sake,
[00:17:37] we're going to say, I want to just say, print hello, there's no void return or anything.
[00:17:42] It's just if there's nothing there to return, it'll be fine.
[00:17:45] And you don't need a return statement at all if there's no return value.
[00:17:51] And there's no sort of last line is your return return value, which is my greatest pet peeve
[00:17:56] with rust.
[00:17:57] Out of all the things rust could have done, that is the one thing that I'm the most triggered
[00:18:01] by.
[00:18:02] Anyway, I do need an import, yeah, but it's going to add it automatically, hopefully.
[00:18:07] So I'm going to do FMT, print a land and hello world, I don't know if my, my Vim plugin
[00:18:12] is configured properly right now, but normally, there you go.
[00:18:15] See, I saved it.
[00:18:16] See that?
[00:18:17] Pretty cool, huh?
[00:18:18] So normally when you use a package, if you have the right Vim file, and when you watch
[00:18:23] this, it'll actually take it in and out.
[00:18:26] See that?
[00:18:27] So, and then I comment out that that so go is very picky about unused imports.
[00:18:35] It won't compile if anything is being imported.
[00:18:37] That's not being used.
[00:18:38] You have no idea how valuable that single feature is of turning on and off imports automatically
[00:18:48] for you.
[00:18:49] It's super valuable.
[00:18:50] All right.
[00:18:51] I'm using Fatiz Vimeo, yes.
[00:18:54] So, so you've got this going on, you're doing your hello world.
[00:18:58] And that's fine.
[00:18:59] So how do I run the thing?
[00:19:00] First of all, a couple of things you need to know, because if I had made this lowercase
[00:19:04] greet, nothing could use it, because this is something really, really cool about Go,
[00:19:09] that kind of falls into the cute category, but it totally works.
[00:19:14] So when you type a capital G, that automatically exports that symbol.
[00:19:23] And I say symbol, because in this case, the symbol is a function.
[00:19:27] For those of you who know computer programming, symbols can be anything, variables, you know,
[00:19:32] computers, whatever, anything that's, you know, got a name basically.
[00:19:37] And so to export, rather than like in Java using, you know, export, there's nothing to
[00:19:43] type there.
[00:19:44] You just make it a capital.
[00:19:46] I mean, how cool is that?
[00:19:47] I love that.
[00:19:48] It makes it easier to read and believe me, if you use any other language, you know, one
[00:19:54] of the big savings in developer time, just that one really intelligent decision was,
[00:20:00] you know, God bless those three, you know, Pike and Thompson, that's the wrong way of
[00:20:05] forced names to text.
[00:20:06] Oh, man, I love it.
[00:20:09] I love, love, love it.
[00:20:11] Yeah, a lot of people, I don't like that because they've been writing other languages
[00:20:14] for a long time.
[00:20:15] I think that is one of the most brilliant decisions ever made, because it is, you know
[00:20:19] why?
[00:20:20] Because it makes me a faster programmer, and it makes my code much clearer to read that
[00:20:25] people, a brutal type of make, yeah, it is a brutal type of, thank God, right, a visual
[00:20:33] basic syntax.
[00:20:34] I wouldn't know.
[00:20:35] I've never coded visual basic.
[00:20:36] I coded basic, but not visual basic.
[00:20:37] That's my first language.
[00:20:38] So anyway, so, yeah, I did not, there's a lot of things about go that I didn't like
[00:20:43] it first.
[00:20:44] And now I like, I'm in fact, it's influenced me so much that I actually now use upper cases
[00:20:49] in my yaml.
[00:20:50] And you guys are going to yell at me, but I don't care.
[00:20:53] I use yaml with initial caps, unless it's a localized thing.
[00:20:59] And I can't tell you how useful that is in terms of maintenance, and you can disagree
[00:21:03] with me all they want.
[00:21:04] It's a free world.
[00:21:05] I can do what I want.
[00:21:06] And so I use uppercase for all of my yaml data that is meant to be used by others.
[00:21:13] If I have like inconsequential, stupid little things, I leave it lowercase and I put XU
[00:21:17] in front of it.
[00:21:18] That's a convention that I've used in my massive amount of like no yaml data to keep
[00:21:24] good track of what it is.
[00:21:26] Another thing that's really nice about this is because I'm using the uppercase, I don't
[00:21:30] have to do any tag association in GoLang.
[00:21:34] And we haven't even got there yet.
[00:21:35] But by doing that, I can actually import and unmartial that yaml data directly into structures
[00:21:42] with no function calls.
[00:21:45] Yeah, no function calls.
[00:21:47] So I can just, it just unmartials automatically right where it's supposed to be.
[00:21:52] And it's super great until it's not.
[00:21:55] Sometimes you like miss a thing and you'll get an error and it won't be a marshal.
[00:21:57] And you're like, well, what's, what part am I missing?
[00:22:00] So you know, this all stuff that we'll get to eventually, I've been doing a lot of code
[00:22:04] on stream.
[00:22:05] So anyway, we have, we've got this greeter code and I don't know how to test it.
[00:22:09] So I'm actually going to teach you the fastest way to test this and I want you to get used
[00:22:12] to doing this that your first instinct might be I need to make a main program that uses
[00:22:16] it.
[00:22:17] No, your first instinct should be write a test case just to test this one little thing.
[00:22:24] Even if it all it does is run the thing.
[00:22:26] And so the first instinct should be I want to make a little bit of code to test a decision.
[00:22:31] Generally speaking, nine times out of 10, you want the package to be the same name as a
[00:22:35] package with the word test on after it.
[00:22:39] That is just to create an independent package from the other one.
[00:22:43] And the reason you're doing that is so that it forces you to write code that looks like
[00:22:49] somebody would be writing.
[00:22:52] So when something, this is another one of the brilliant things about the Go design that
[00:22:55] has nothing to do with a syntax, it has to do with the workflow that these guys have
[00:22:59] really thought about.
[00:23:01] So what it means is that when somebody comes to your code, they can immediately look at
[00:23:05] the underscore test files and see exactly how your code works immediately.
[00:23:09] So much so that you can even use a special keyword called example, and you can write
[00:23:14] runnable examples, which are also test code, which can also be play run dynamically through
[00:23:21] the playground on a website that's documenting your code.
[00:23:25] It is so amazingly well thought out.
[00:23:29] I just can't tell you.
[00:23:30] And it makes you a very effective, very fast programmer, which trumps runtime speed in
[00:23:35] my book.
[00:23:36] All right.
[00:23:37] So we're going to do this.
[00:23:38] But so how am I going to do it?
[00:23:40] So the most basic test would be that's not an example, which I'll do another day.
[00:23:46] I'll just do a basic test.
[00:23:47] Oh, you see how?
[00:23:48] Oh, God.
[00:23:49] I didn't know they added that.
[00:23:50] So there's a there's been a longstanding convention.
[00:23:52] Yeah, it's thanks for it.
[00:23:53] Thanks for catching that.
[00:23:54] It's been a long-standing convention of adding a blank space between imports and the native
[00:23:59] libraries on the top, which is very nice because a lot of sorts all that for you and
[00:24:03] everything.
[00:24:04] And this is doing it for me.
[00:24:05] Check this out, too, it actually made this into a tab.
[00:24:08] I have two space tabs to offset.
[00:24:10] I have not typed a tab the whole night, nor have I typed, in fact, even if I type a tab
[00:24:15] with two spaces there, it'll either insert a tab.
[00:24:18] Actually, if I tease them, it's putting a tab there for me instead of something else.
[00:24:22] But even if you use spaces, when the thing exits, it'll write it properly and it'll put
[00:24:28] the tabs where they need to be.
[00:24:29] You don't need to be really afraid about that.
[00:24:31] It's one of the biggest complaints people have against Go is the use of tabs, with awesome
[00:24:36] bandwidth.
[00:24:37] They're kidding me.
[00:24:39] I am so sorry, people.
[00:24:42] It's not called an underscore too much.
[00:24:43] I'm going to leave that in just so you can see how dumb I am, just like the rest of us.
[00:24:49] So this should work better.
[00:24:51] All right, much better.
[00:24:53] Hello World Pass, and I went ahead and printed it out.
[00:24:56] I didn't have to run print.
[00:24:57] I didn't have to make a command to run it.
[00:25:00] All I had to do was make a test case, and the test case runs the thing.
[00:25:06] There's t.log and there's t.fail, which are really great for just doing this kind of testing.
[00:25:13] You can actually do some other testing, but that's going to be its own video.
[00:25:18] All right, so sometimes, and this is the last thing I'll put here on starting a project,
[00:25:22] sometimes you want to actually, I do have a, yeah, thanks for the check, sometimes you
[00:25:26] might actually want to combine a package with a command.
[00:25:29] This is a rather common thing, and there's a number of ways to do this, but what I feel
[00:25:36] is probably the most standard way to do it, because you might actually want to have more
[00:25:40] than one command included in what you're doing, and so it's, even though I said it's
[00:25:48] not canonical, that means it's kind of your own thing to do.
[00:25:52] You go ahead and type, make directory CMD, and so the CMD directory has become sort of
[00:25:59] an idiomatic way of putting in commands, and so then you also, within there, need to make
[00:26:06] the name of a, because, you know, when you're building it, it uses a directory name to give
[00:26:10] the name to your application.
[00:26:14] You can go ahead and make a name in here, so I'm going to make a KN in there, and in this
[00:26:18] case, I'll have both a KN package and a KN command, and so when you do this, you can
[00:26:24] go ahead and put it in here, and inside of your tree, CMD, you can see you've got a
[00:26:29] thing there, and so you may just tree the whole thing.
[00:26:33] As you can see, you know, it's kind of buried down there, it's not particularly easy to
[00:26:37] get to, but it doesn't make it possible for you to have commands that are also with everything
[00:26:43] else, so what you would do is you would like, and you can do what we did before, which is
[00:26:48] CMD.
[00:26:49] I'm going to edit it from up here, just you'll find out later, it's just easier to build
[00:26:54] from here, and then you can do main.go.
[00:26:58] So from up here, you have it now, did you see that?
[00:27:03] Did you see that?
[00:27:04] Did you see how it made this automatically for me?
[00:27:06] I didn't make that.
[00:27:08] I mean, that is what the VIM plugin will do for you, if you follow that convention.
[00:27:15] It will detect that you want to make a command, and it will take care of a lot of the extra
[00:27:19] work for you.
[00:27:20] It's the kind of thing you're probably used to seeing in VS Code.
[00:27:23] By the way, Go has a very, very healthy VS Code community.
[00:27:28] Recently, I had a friend that had been mentoring, helping out, get hired for a company that
[00:27:33] does go programming, I won't say which, but the guy that interviewed him ran VS Code
[00:27:37] from Go, and he used them.
[00:27:40] So, it's one of those things, the really great thing about Go is you're getting people from
[00:27:45] all over coming to it, including even machine learning.
[00:27:49] I just read a whole blog about how it was the best pick for machine learning.
[00:27:52] Yeah, not Python, and from a guy who was in machine learning, like one of the core people.
[00:27:57] Because TensorFlow is now available in Go, I think, and a number of other reasons.
[00:28:01] In fact, Go is displacing Python on a number of fronts, because of its ease of use, ease
[00:28:07] of writing, and wicked fast, sees speed, static linking, cross compilation, I could keep going
[00:28:13] on and on and on and on.
[00:28:19] And that's why I like it, and I just, I don't like it.
[00:28:23] I love it.
[00:28:24] I keep forgetting, every once in a while I get attracted, that meme where the guy's looking
[00:28:28] over his shoulder, well, that was me with Rust for the last two days, and then I'm back
[00:28:32] to my Go, man.
[00:28:33] It's like, yeah, it's Julia, yeah, oh God, yeah, Julia is a fantastic language to challenge
[00:28:39] Python on the science front, right?
[00:28:42] Yeah, so it's going to be great to be really great.
[00:28:45] So, this has been sort of just to kind of get you going kind of thing.
[00:28:51] One last thing, though, let's actually compile and install our command, so I can just do
[00:28:56] Go, install, but this is a little bit trickier, I have to do a dot slash here.
[00:29:00] If you don't do that, you'll get a problem, and you just have to indicate what folder
[00:29:04] you want, but you see how I can't find it.
[00:29:07] So I need to do this, I need to go into dot slash, and that, well, I should load it.
[00:29:14] No, what did I do wrong?
[00:29:20] Go install should have worked, oh, slash, no, what's going on, people?
[00:29:28] I got a problem, I got to fix it right now, fmt, poor main, then go, print and go.
[00:29:38] I don't know what's going on, why is it not building?
[00:29:42] Can't load package, can't, oh, I know why, no Go files in, yes, oh, I think I know what's
[00:29:49] going on, command and kn, command, kn, no Go files in, what is going on?
[00:29:59] I know it should work, it's like freaking me out, why is it not working?
[00:30:05] Keep working, I know that works, I just don't know why it's not working right now.
[00:30:11] No, it's not going to install, somebody out there smarter than me, remind me, oh, I never
[00:30:21] saved a file in there, silly me, silly me, you know what, it can't compile it, because
[00:30:26] it's not there, I'm so stupid sometimes.
[00:30:32] So you know what happened, I got all, all excited about the fact that, that this automatically
[00:30:38] added a thing, I forgot to do save, such a scrant, let me make sure it's there, yes,
[00:30:46] there it is, okay, so now I can do that, so here we go, there we go, let's see here,
[00:31:00] I see a language war about to erupt, let's see if I can get my Go command to build, there
[00:31:05] we go, and I can do KN, and if Prince Vemgo, which is what, you know, the Vemgo utility
[00:31:10] decided to put in there, that's it, this is how you create a Go project, how you get started,
[00:31:18] it's actually relatively easy, there will be, if there's not already, there'll be a separate
[00:31:23] video on how to install Go, and do all of that, and then this video will be a follow
[00:31:29] on to that.
[00:31:30] I'm going to go ahead and put a mark on this, see you later, if you stay tuned, keep coming
[00:31:34] back, if you want to have some more Go programming with us, or maybe you want to join one of
[00:31:37] our open source projects and put that on your resume, we would love to have you, please
[00:31:42] consider it, we can remake the read me world, a world not dependent on JavaScript for knowledge.
[00:31:50] All right, talk to you later.
