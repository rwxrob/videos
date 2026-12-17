# Start Go Coding Project with GitHub CLI

Rob walks through starting a Go package project: creating a repository with the GitHub CLI, working on an initial branch, writing a README, running go mod init and setting up Go environment variables. Also covers a Git pre-commit hook that blocks commits to main, writing a first test, and implementing the Stringer interface with indented JSON output, including why struct fields must be exported to appear.

Get started with Go in a GitOps way with the new GitHub CLI (command line interface). Also, implement Stringer as JSON to see stuff easier during your testing.

Chapters:
0:00 Creating a repo with GitHub CLI
1:12 Initial branch and README with badges
3:30 Initializing the Go module and lib.go
5:46 Committing and pushing the initial files
6:40 Git hook to block main commits
9:50 Go environment setup in dotfiles
13:26 Writing and running a first test
16:08 Rerunning tests automatically on file changes
17:10 Implementing Stringer with JSON output
22:14 Exported fields, JSON tags, and omitempty

`#golang #github #githubcli #git #json #vim #bash #programming`

## Category

Science & Technology

## Transcription

[00:00:00] What does it mean to get going with a Go project and how do you get started and how do you use the
[00:00:05] new cool things from from git from github the new github command line interface i'm going to go
[00:00:11] through that but i have to have music so i'm going to put the music on and i'm going to do this in
[00:00:16] under 25 minutes so just look at by the end of this you'll be all set up with a go project um
[00:00:22] first things first you need to get yourself a repo i put all of my repos under repos github.com
[00:00:30] and then I do rwxrob here and then we're going to go through we're not doing kubernetes stuff
[00:00:37] right now nope so um and then what so then we're going to do we're going to make a repo so we're
[00:00:49] do GitHub create, do GH create, repo create, sorry, and I'm going to make it, call it Twitch
[00:01:03] Go. This is going to make a new thing for me, and there we go. So now I can CD into Twitch Go
[00:01:12] and do a few things. It's on master, you'll notice. So immediately I'm going to make a new
[00:01:19] branch. We'll call it initial. And so that, by the way, that command branch, it just executes
[00:01:29] branch instead of doing that. So it's just a git branch. So just in case you're wondering.
[00:01:35] And after that, we're going to touch a file, MD,
[00:01:40] and we'll give it a name.
[00:01:43] We'll call it Go Twitch API in Go using--
[00:01:57] what do we want to call it--
[00:02:01] Twitch package module, API package module.
[00:02:05] This is markdown.
[00:02:06] There you go.
[00:02:10] If you want to learn about markdown, here you go.
[00:02:14] So go to rwx.gg/lang/md.
[00:02:20] And I suggest learning basic first.
[00:02:22] And so Twitch API module.
[00:02:24] Then we're going to do this.
[00:02:24] I have a thing here.
[00:02:26] So I'm going to do go badges.
[00:02:31] And I'm going to give it the URL of the repo, rvx rob twitch-go.
[00:02:39] So this is a command for the command line.
[00:02:41] So watch carefully.
[00:02:42] I'm about to execute this as a command.
[00:02:45] So bang, bang, it says the current line down here
[00:02:49] to whatever I say, bash.
[00:02:52] And it replaces it with the output of that command.
[00:02:55] That is something I call VIMagic or XGG, VIMagic.
[00:03:02] You can go read about that.
[00:03:03] Make sure you understand that.
[00:03:04] If you don't know that, you don't know VI.
[00:03:05] And it's the reason you need to learn VI
[00:03:08] and not a bunch of freaking plug-ins.
[00:03:12] So we'll just say here the stuff from the Twitch API that I want to use.
[00:03:26] All right, so then we're going to close that.
[00:03:30] And next, because it's a package module, and even if it were a command, you kind of want to do this all the time anyway.
[00:03:37] There's some people who start you out without doing this, but you really should do this every time.
[00:03:42] Go mod init, github.com, rvx, rob.
[00:03:46] I mean, even if you don't think you're going to need it,
[00:03:47] just make a repo for it.
[00:03:49] It's just easier to start that way
[00:03:51] and manage your source code,
[00:03:52] even if it's a small project this way.
[00:03:54] Just get in the habit of making GitHub repos for stuff
[00:03:58] or GitLab, whatever you want.
[00:03:59] If you do GitLab, though,
[00:04:00] you can't use the GH tool like I did from the command line.
[00:04:02] You got to do something else.
[00:04:03] You got to make your own API script, which I did.
[00:04:05] So, and then what?
[00:04:08] Twitch-go.
[00:04:10] So that creates us a go.mod file. And we need to actually make our first file. I call it lib.go.
[00:04:21] It could be some people will call it twitch.go. If it's a command, it's main.go. If it's a library,
[00:04:26] I call it lib.go as a convention for myself. So package, twitch. And we're going to put a bunch
[00:04:36] of things in here eventually. So let's define an interface. Let's actually just start with a struct.
[00:04:46] We'll start with a private struct for the client. I'm mixing up my C code in my...
[00:04:56] So I don't know if we need the Twitch.client to be a struct or an interface at this point.
[00:05:06] that's going to be hard to say private equals lowercase i know uh i'm trying to i'm just i'm
[00:05:14] contemplating whether to make it lowercase or uppercase um there this book i recently read said
[00:05:21] to use pass interfaces and return structs so we're going to consider that um but i mean we
[00:05:31] just need something basic for right now doesn't matter so this is the minimum you need so let's
[00:05:35] go ahead and add all this stuff. So we're going to add this. This music has to change.
[00:05:46] All right. All right. So here we go. We've got, what's my status? My skit status. I have
[00:05:58] new stuff here. I need to commit that. So let's go ahead and commit. And those are all
[00:06:03] commands by the way they just have alias they're not aliases they're sub command aliases you don't
[00:06:08] want to use aliases aliases don't work with vi magic so don't use them i made a video about that
[00:06:13] if you want to see that video vids aliases that'll show you the video about why you shouldn't use
[00:06:19] aliases um and it's not it's not a popular opinion but i'm telling you just watch it you'll see so add
[00:06:30] uh initial files no punctuation so we'll go ahead and do that and now i can
[00:06:36] uh i guess i could branch this again to main and uh branches i have a thing that blocks me from
[00:06:47] from i have a thing that blocks me from applying the main it's in uh
[00:06:54] So if you watch, I'll show you if I I'll do another video on this.
[00:07:00] I think I actually already did.
[00:07:01] So I have a block that keeps me from committing to Maine because it's such a bad practice.
[00:07:06] So if I were to try to give push this, it will it will it will swear at me.
[00:07:12] Yeah.
[00:07:14] It's probably going to swear at me.
[00:07:18] Nope, didn't swear at me.
[00:07:20] You know why?
[00:07:21] Oh, I got around it.
[00:07:22] I got around it.
[00:07:23] Yay.
[00:07:24] Okay, because, like, watch, if you try to commit to main, it just swears at me.
[00:07:30] It says don't do that.
[00:07:31] So that's why I did that.
[00:07:33] But you should do it anyway.
[00:07:34] Normally, the way to do that would have been a merge.
[00:07:36] So now I have to git branch-ls.
[00:07:41] Yeah, but I don't like that using GitHub for that dependency, personally.
[00:07:47] That's my take on it.
[00:07:51] So I'm going to delete the initial branch because I don't need any more.
[00:07:55] And status, you'll see we're all caught up to date.
[00:08:00] We don't have any tagging or anything going on yet.
[00:08:04] Yeah, well, it would have prevented that cheating right there, yeah.
[00:08:10] Actually, the reason I don't want it is sometimes I want to delete the hook.
[00:08:15] So here's the pre-commit hook if you want it, by the way.
[00:08:18] Committing to main is a big no-no.
[00:08:21] we only have 16 minutes, but, but it's a good topic to talk about. So, um, so here's, here's
[00:08:28] how you stop it from happening. By the way, if you do get, uh, you can do get hooks pre-commit.
[00:08:34] If you put that in your, if you, if you put this in your default template, which is,
[00:08:41] I, uh, how's it going? We're in the middle of a sort of a video here, but we're going for another
[00:08:47] 15 minutes. Git templates, right? So if you put in your Git templates, a hooks file, see this,
[00:08:58] see where it is? It's in my, this is in my dot files and Git templates hooks pre-commit.
[00:09:03] Then every repo you make has it. And you saw what it does, right? It says you can't commit to branch,
[00:09:10] to that branch. And if you have that, then it won't let you, but sometimes I want to delete
[00:09:17] it because I'm like, ah, this isn't that big a deal. But most of the time I don't, I don't want
[00:09:21] it to show that. Uh, so I have a command called, um, if you want that git commit hook, by the way,
[00:09:28] um, let me see if I can get you a copy. Eeks, uh, but my dot files are, uh, here's my dot files.
[00:09:40] if you want to go through them and see all this stuff
[00:09:42] so you can follow it.
[00:09:43] If you don't want the GitCon,
[00:09:47] I mean, we're fine with the GitCon hook,
[00:09:48] but for the most part, we're done.
[00:09:50] We've got our compile done.
[00:09:51] We can go test and see what's up.
[00:09:53] There's no tests.
[00:09:53] We could go install.
[00:09:55] I always do go install.
[00:09:56] So, oh, there's another thing to set up in your environment.
[00:09:58] Okay, so make sure you have the,
[00:10:02] I personally like to, I have a setup script.
[00:10:06] So my bash RC, I know it's a little slower to start up,
[00:10:08] but I like it because of the modularity.
[00:10:10] uh i could have just you know catted this all together but this makes it nice so if you look
[00:10:16] you look at what i set up for the go in my it's also a way to test your changes so this is in my
[00:10:21] dot files if i do um if i go to shell.d and i go to the go stuff golang.sh uh this is the stuff
[00:10:32] that you definitely, definitely want.
[00:10:35] All right.
[00:10:36] So I like having a very precise GoBin directory.
[00:10:41] And once you have this, you can just do GoI,
[00:10:44] GoInstall, and it will put it where it needs to go.
[00:10:48] You could have just done GoPath,
[00:10:50] and then it would have done,
[00:10:51] it would have covered GoBin.
[00:10:52] So if you do GoPath, GoBin is implied.
[00:10:56] So that's kind of redundant.
[00:10:59] Actually, I could probably remove that,
[00:11:00] but I'm going to leave it there anyway.
[00:11:02] yeah I'm just gonna put it there and that's nice and pretty so but this is
[00:11:08] important too so this says go use use private stuff here I have manually have
[00:11:15] to mention dot files whenever you need to use dot files manually have to mention
[00:11:20] dot files I don't know what that means if you you can if you change the dot
[00:11:27] files you can just run it if you want to test it I can do like that or source
[00:11:30] same thing, right? And that tests it. By the way, source is a bash-only thing. Dot is POSIX.
[00:11:37] So this is what you need. This is in my .files. You can go find it. Here's a copy for you if
[00:11:45] you want, though. If you want to add that to your own bash-rc, however you want to do your
[00:11:50] own bash-rc. But this is what gives you this stuff and where to put it. I'm using the
[00:11:58] the open desktop standard to put .local stuff into .local.
[00:12:04] It probably should be .local share,
[00:12:07] but that's usually for other kinds of stuff.
[00:12:10] .local bin is another thing,
[00:12:13] but those are all part of the open desktop standard.
[00:12:18] So it's not good to have stuff in your desktop environment these days.
[00:12:23] So I don't do that.
[00:12:24] That's why it's there.
[00:12:25] And I think that's it.
[00:12:27] let's go back to there's another project that does the same thing let's see let's
[00:12:38] go ahead and write this file exists overwrite yes I'm gonna overwrite it
[00:12:47] okay yeah I live it should be good to go oh where am I twitch.go yeah so oops I
[00:13:02] got rid of it on accident ah sorry guys I'm spazzing out so let's just do get
[00:13:09] check out on that file that I just killed there and now we have the one
[00:13:14] that we started up with which is a nice safety net so you have multiple levels of safety net
[00:13:18] when you're using git this way it's another video to talk about git but you know you can
[00:13:23] always check out stuff which is why you should be committing pretty frequently and keeping the
[00:13:26] commits regular like good for what's there you might be asking well how do you test this so i
[00:13:32] always test i always immediately create a test and this is how i run all the stuff from the test
[00:13:39] and i tend to use um stuff that doesn't match and so to do a test uh you just do test and then you
[00:13:50] follow it by the name so i could do test client uh and then it's always t whoops t testing.t
[00:13:58] uh and then we're gonna a lot of times just to get it to run i'll t log a call to the thing so
[00:14:05] So I'll say, I don't know, we could say client equals a new client and then T log to C.
[00:14:14] And then when I do go test, does it think for VS Code without all the bull?
[00:14:20] Yeah, it is.
[00:14:22] It's okay.
[00:14:23] If you're going to use VS Code, I don't use it.
[00:14:25] So that passed the test.
[00:14:26] And if you do go test dash V, it will print out your output.
[00:14:30] You see there's nothing in there, right?
[00:14:32] so if i wanted to change that go i could go here we're almost done with this video so
[00:14:37] client we could say god i don't know user id uh sorry yeah about this user
[00:14:46] you're supposed to use mix case and go but i hate it
[00:14:52] so i sometimes do this but you can't do that unless you have control of your own project because it's
[00:14:59] not the standard the standard for go is mixed case uh so you know whatever make that a string
[00:15:08] and i mean we're kind of just riffing here at this point wait where's my test
[00:15:15] snake case too i know i don't they're they're all bad i like
[00:15:22] the dash what is it kabob case what has a dash in the middle
[00:15:29] all right so now now what now we have a new client and we can do c dot um actually let's
[00:15:36] just do that one i'm losing my background what the heck i'm losing my background don't can't
[00:15:44] lose my background i've got to see the earth yeah there's yeah i i don't know i tell you the truth
[00:15:51] i usually name myself so small that i don't have to camel case things uh yeah i know
[00:15:58] it doesn't work anywhere so anyway so let's do our go test dash v again
[00:16:05] some people ask me why i don't do this from a separate window i often do i'm just doing this
[00:16:10] for the sake of this a lot of times i'll put the test case over here and i'll do go got which just
[00:16:16] gott is uh it's just it's just this it clears the screen and then if there's detects a change
[00:16:24] it runs gott and gott you have to know my whole infrastructure again it's in my dot files
[00:16:29] uh if you want my dot files you can go get all this but g uh gott is just
[00:16:38] clear go test right and then it passes on its arguments so when i do got like that
[00:16:45] a dash v that runs this anytime there's a change to any file so i can do this and i can say
[00:16:52] uh c dot what is it um uh user as a login equals uh equals something
[00:17:09] um there we go something so i mean you know and then what we can do like a json version of it so
[00:17:17] let's do that i always do that i got seven minutes left so another standard thing i do when i
[00:17:21] initialize a thing is i almost always create a function for it so let's create a function
[00:17:27] for this this is the methods how you do methods uh and actually it has to it can't be a pointer
[00:17:32] in this case. I'm implementing the stringer interface, which returns a string. And so,
[00:17:41] because this is ugly over here, that's really ugly, right? So, you can implement this as JSON.
[00:17:46] Yeah. So, here we go. So, this is what you can do. You can do
[00:17:57] the string error equals json dot marshall indent
[00:18:10] byte actually we need to make a byte
[00:18:19] Byte equals a byte string.
[00:18:25] Actually, yeah, I think I'm doing this wrong, but I don't know.
[00:18:33] We'll see.
[00:18:33] I'm going to do two spaces there, two spaces there.
[00:18:42] And actually, we're just checking for the error.
[00:18:49] We're going to chuck away the error, though.
[00:18:51] So if there's an error, return an empty string.
[00:18:57] So if error is not equal to nil, five minutes, return, empty string.
[00:19:05] Or you can put an error in there or whatever.
[00:19:07] Just use the formatter.
[00:19:09] No, no way.
[00:19:12] Not for this.
[00:19:13] Because I want it to work for anything.
[00:19:16] This little hack will work for anything.
[00:19:17] I have a snippet for this somewhere.
[00:19:19] but so a string byte. All right, so then there we go, mismatch variables. JSON
[00:19:33] returns two variables. Marshall indent, I can't remember. I have to look it up
[00:19:42] probably we'll see s oh it did it enter uh we could do this temporarily
[00:19:54] print error you should never panic in anything in a library ever
[00:20:02] it's actual data oh you're right absolutely right
[00:20:12] Marshall in debt I think I'm doing it backwards yep I'm doing it backwards
[00:20:24] this is by yeah I can't I'm just doing it for memory so yeah actually you can
[00:20:34] look that up if you if you hang over it see right here it'll actually tell you
[00:20:38] what it is.
[00:20:39] Arsenal and Debt
[00:20:41] bite error.
[00:20:43] Arsenal and Debt.
[00:20:50] I don't remember.
[00:20:50] Turns to bite in the air.
[00:21:04] Yeah.
[00:21:07] I don't remember.
[00:21:09] I have to go look it up.
[00:21:10] It's fine.
[00:21:12] It's for error.
[00:21:15] Oh, it's doing it.
[00:21:17] It's just empty.
[00:21:18] Yeah.
[00:21:21] Yep, yep, yep, yep.
[00:21:22] Yep.
[00:21:23] Yeah, it's doing it.
[00:21:26] It's doing, I don't know.
[00:21:31] Interface, prefix indent, martial indent.
[00:21:37] let's go ahead and get it set us to something in the test I thought we set it to something already
[00:21:45] I don't know I don't know I'm gonna have to go look at my other one uh that's what I get for
[00:21:51] doing things live the string client it's it's not I think it's running it though
[00:21:59] print on I have I mean I've done this so many times but now I just have to go look it it's
[00:22:07] because of my job. I don't code go every day. Return string byte. I don't think this is actually
[00:22:14] it. Client. I think this is it, but it doesn't seem to be populating, so why isn't it populating?
[00:22:30] oh you're right mind's eye good catch good catch so i have to tag this if i'm going to do it this
[00:22:37] way this is one of the reasons i don't like non what non non public fields by the way so
[00:22:43] can i just say i use public fields for everything uh so i do
[00:22:56] there we go so there's your there's the thing the way it's supposed to be good catch mind's eye uh
[00:23:02] so if you don't if you don't want it to be that way if you want to have it be internal you can but
[00:23:09] then you have to expose it i think you have to use json it's back tick tags uh and you have to have
[00:23:16] json uh and then what uh was it name colon user
[00:23:25] i don't even think it's going to do it because it's still private right yeah
[00:23:32] yeah i think i don't think it's gonna i think because it's private i don't think it's even
[00:23:39] going to do it yeah it doesn't it won't export it no you can do that to make it force it into a
[00:23:46] a lowercase field. So this is something that some people do. Sometimes they'll do this because they
[00:23:52] want to have a cleaner field, but I don't know, man. I like that. Yeah. So there we go. So name,
[00:24:06] user login. Whoops. Let's get rid of the name colon. I guess I didn't need that. Oh, another
[00:24:12] thing if you do this, you probably want, what is it, omit empty. I think that's it. That's like if
[00:24:25] it's not set and won't print it out. If you don't have that, if you get rid of this, it'll put it
[00:24:31] anyway. See that? It's not doing it. So we need omit empty in here, but I don't remember where it
[00:24:38] goes. I think it might be here. Omit. Yeah, I don't remember. Is it inside? Well, this is why
[00:24:51] I'm making all the mistakes you're going to make, like Mr. Rogers. There you go. Omit empty is all
[00:24:56] good. So that's good for this video. That's how you get started on a project for Go using the
[00:25:04] GitHub command line tool. This is a more modern video than the video I previously did on getting
[00:25:10] started with Go, right? You can look up all those videos here. Start with Go. I'll show you the other
[00:25:19] but I'll be posting this video today sometime thank you bye oh go no all right so we have a clip there
