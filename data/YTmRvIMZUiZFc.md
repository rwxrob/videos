# 😯 Fixing Go Private Module Errors from GitHub: SSH, GOPRIVATE, and Checksums

Walks through the common errors that appear when building a Go project that depends on a private GitHub module in an organization, including the need to update the module path and tag a new version after moving a repo. Shows how to fix them by configuring Git to use SSH instead of HTTPS and setting GOPRIVATE to handle the checksum verification error. Briefly touches on CI/CD authentication and mentions Go vendoring as another approach, left for a separate video.

Everyone gets these errors, but few know what the mean.

Chapters:
0:00 Why private Go modules cause trouble
1:13 Example setup with accounts and organization
3:10 Updating module path and tags after migration
4:29 Organization access levels for each account
6:49 Missing dependency and go get errors
8:16 Making Git use SSH instead of HTTPS
10:10 Fixing checksum errors with GOPRIVATE
13:09 Successful build, CI/CD, and Go vendoring

`#golang #gomodules #github #git #ssh #cicd #devops #errors #coding`

## Category

Science & Technology

## Transcription

[00:00:00] common errors you're going to get with Go dependencies on private modules. And this video
[00:00:08] is going to relate to a lot of different things all at the same time. But it's for people who want
[00:00:14] to build Go projects that have dependencies on private modules. I made another video where I go
[00:00:19] through the five different ways to get around this. This one is going to have more hands-on.
[00:00:23] It's going to be more, this is exactly what the error looks like, and this is how you fix the error.
[00:00:28] And we're also going to talk about an option number six, which you may not have thought
[00:00:34] of, called GoVendoring to get around this problem, particularly in the case where your
[00:00:40] entire enterprise is effectively full of private repos now because you are on Go Enterprise
[00:00:46] Cloud, which has turned every one of your otherwise public enterprise server repos into
[00:00:52] private inner source repos under a specific organization, which Go hates. Go absolutely
[00:01:01] hates private things. It wasn't set up to do it. Everything that's ever been done to have to deal
[00:01:07] with private modules has always been tacked on and sometimes in a kind of not so clear way. So
[00:01:13] we're going to go through all those errors right now. The first error is this. So let me summarize
[00:01:17] really quick we have we have a couple of accounts here we have the gh test 2 account which is um
[00:01:25] this is with a you know it's just an account on github where we're creating a an application
[00:01:31] that we want to use our package so we're gonna go use this we want to use this private package
[00:01:40] which has print hello world in it and this is um by the way these um these tmux windows are
[00:01:47] uh the equivalent to separate accounts as if i was logging into separate machines you can see the
[00:01:52] machine the account here and and you can see they're all the same container but it's effectively
[00:01:56] different accounts so pretend like these are different users all right um and the all of
[00:02:01] these users are under the same organization the organization is um uh gh test org 2. so so these
[00:02:12] these repos i'm sorry these users these these github accounts have access read access to each
[00:02:21] other and that's covered in a separate video but they're all under the same organization so so to
[00:02:27] be very precise rwx rob gh test 2 account has ownership and and read and write access to go
[00:02:36] command with priv depth only nobody else in the organization can see that however its dependency
[00:02:43] is and this is why we're doing the video it has a dependency on a repo that was that started out
[00:02:51] owned by somebody else and got moved into the organization as if simulating simulating a
[00:02:56] migration such as under enterprise cloud inner source it has been this private go package was
[00:03:02] migrated into here and we're going to now look at that so here it is um the first thing you'll notice
[00:03:10] is when we did the migration actually i forgot to change the module path line it is very important
[00:03:15] that you understand if you are migrating to a different github location your go code will have
[00:03:23] to be touched it will have to be changed you'll have to change the module line as you can see here
[00:03:29] and you'll have to upgrade the patch level of the version through tagging so you know you can look
[00:03:34] at the tag whoops uh there it is version 002 there's a little pearl arrow there because of the
[00:03:38] container so um so anyway that that that is that's what's up and we uh so so again the the the library
[00:03:50] that we now have a dependency on uh that contains the code we want to run in this private repo is now
[00:03:57] owned by this organization and the ghtest1 user is has because it's you know test one user is also
[00:04:09] the owner of the organization in this case so the rwx rob gh test org 2 is the organizational path
[00:04:17] name for the package but you can see that this is under the gh test one account it's as if this
[00:04:23] account user is just working on this and maintaining this so so anybody with
[00:04:29] right access in the organization I have gh Rob I have Rob test one test two and
[00:04:35] test three all of these people have different membership on the different
[00:04:39] things as you can see this this person has ownership has admin on everything
[00:04:45] because they're the owner of the organization we have gh test two which
[00:04:50] has a bunch of private repos and you can see they have read on everything only by design
[00:04:55] for the record this used to have admin access on private go package because it was transferred to
[00:05:04] the organization by the this this um this gh test2 account originally and i had to take away
[00:05:12] uh the read-only access to that repo um this is probably the content for another video but whatever
[00:05:20] So rwxrob test three, uh, we can see here what access they have, same as the other one.
[00:05:25] They have no, no access to anything.
[00:05:27] So, so this is a simulated organization, um, with, you know, simulated access to the organization
[00:05:34] as you would set up in a GitHub enterprise cloud environment.
[00:05:38] Um, and you can see that each of those accounts has, you know, one of three levels, uh, of
[00:05:47] access to be granted to each repo by default by the way any new uh member of the organization
[00:05:55] has read-only access i don't know if your organization has set up to do that same thing
[00:06:00] i don't even know if my organization is set up to do that same default but that is the default on
[00:06:05] github um so what does this have to go to do with go now right so so we now have this library
[00:06:12] that has been tagged um vic uh i forget what my tag command is actually uh latest and exit no let's
[00:06:23] see test tag f push no uh vic latest i don't remember how to there it is get tag get tag i
[00:06:33] guess that just gets okay so so those are the tags on here um and we had to do that when we
[00:06:38] were doing the migration so this what i'm trying to say here is that this this this private go
[00:06:43] package is private but it is now ready to be used the problem is that it's private it's private and
[00:06:49] so i'm going to show you now the errors that you're going to get that are very very cryptic when
[00:06:53] you're first just coming to go here like what the heck is this error about and you just want to use
[00:06:58] the thing right so the first thing you might do is you write your little program you put your little
[00:07:02] import here um and then you you know you go to build it and you forget that you need to do a go
[00:07:08] get it's very common and you see this error it's like nope you need to get this module you got to
[00:07:14] add it i'm like okay i'm gonna do that so you come over here and you do your go get you know
[00:07:19] cut and paste this and i'm gonna do your go get and you're gonna get this area what the heck is
[00:07:24] this error okay so this this error says basically i have no way to even check on the repo this is go
[00:07:33] trying to use git to get the information by default for this module the module dependency
[00:07:40] the private go package module and it can't do it because it assumes https authentication by
[00:07:45] default now there's two ways to get around this problem the first way you're going to read about
[00:07:52] a lot and that's using a personal access token which is an https thing uh there's there's another
[00:07:58] way some people will say is the official way and that is to use a dot net rc file uh which go will
[00:08:04] observe above beyond anything else before it even gets to get right if there's a net rc file use the
[00:08:10] https credentials in the net rc file it's for a specific domain and it will go get those things
[00:08:16] you can look at those two ways uh the most common workaround for this however is and and this is
[00:08:22] of intuitive is to get um go to use ssh for github because github you know most of the time all of
[00:08:31] you know most of us are using still using ssh keys for that because we don't want it to deal with
[00:08:35] refreshing a pat every 180 days or whatever even though we might be using the github command line
[00:08:40] tool which of course requires a personal access token that is a deep deep rabbit hole we're not
[00:08:46] going to go down now what we want to do is get this to use ssh instead of http so the command
[00:08:53] for that and you can actually type this in but i'm going to show you the command i actually
[00:08:57] queued it up here um someplace there we go this command is is a good one to memorize because you
[00:09:05] can put it in your cicd if you want to put this in your cicd actions you can put it as a run line
[00:09:12] in your github actions and it this will actually tell uh this will tell git itself to use ssh
[00:09:22] instead of https by the way do not forget this trailing slash i must have lost 40 minutes on that
[00:09:30] so by doing that you can add that in there if you want to you can just go in and add it instead you
[00:09:36] You can go in here and add it right here and add those lines just like anything else.
[00:09:41] Okay.
[00:09:42] As soon as you have that, now Go is going to use Git.
[00:09:47] And when it tries to use Git, it will know to try to use SSH instead of HTTPS.
[00:09:56] So this is Go attempting to use Git and then Git seeing its configuration saying, hey,
[00:10:03] for a goodhub.com domain if you get in an https try ssh instead so that's how that's what's going
[00:10:10] on behind the scenes and so then we do our go get and we get another error you're like you're like
[00:10:15] pulling the remaining hair you have out what the hell is this about this is because your git um
[00:10:23] your go is trying to do its regular very secure check of the checksum to make sure that your
[00:10:30] package you're trying to get is the actual package. And so there is a cache out there
[00:10:35] that it protects you. And by the way, this is a good thing. This is a good thing. You should be
[00:10:40] happier getting this error. This means that you're protected. This means that Go is trying to make
[00:10:45] sure that you're actually downloading the thing that hasn't been tampered with, unlike NPM did
[00:10:51] some years ago, which allowed the biggest internet worm in history. So, you know, you want to be
[00:10:56] happy that this exists but right now it's annoying because it's like um you know we are not it's
[00:11:03] trying it's doing some really stupid stuff it's like why what terminal what it's trying to prompt
[00:11:08] you for things this is really just because it's trying to authenticate against the proxy server
[00:11:13] the checksum check and there's a lot of ways to get around this but the most standard way to get
[00:11:18] around this is to set go private and go private uses a glob so you can say for github.com in this
[00:11:26] case we're going to be very precise we're going to say i don't want this thing to um be you know
[00:11:34] i only want this one to be if you if you just put this part without the other part it will do it for
[00:11:40] the entire thing that means it will never check checksums at all there's another there are two
[00:11:47] more uh environment variables there's go there's go uh there's go no sum and go i think no proxy
[00:11:55] and you might want to read about those search about those and understand them uh they allow
[00:12:01] different granularity in in how you do this but for our cases right now we just want to add this
[00:12:07] and definitely you might want to add this to your um this and i mean either you're adding it to your
[00:12:13] cicd and you're setting that environment variable or you're adding it to if you're just doing an
[00:12:18] you know an interactive user you probably want to put that in your um in your own configuration
[00:12:24] file you know your bash rc somehow um but by exporting that now when we try to do that same
[00:12:29] command now we're going to get through and you can see that it went ahead and it added it added
[00:12:36] version 0.0.2 instead of that big long 0.0.0 no you know without a tag by the way please tag
[00:12:43] your please please please tag your go packages i do i have to say this i guess i do people so many
[00:12:50] people don't on major projects they're untagged uh they have dependencies on them and the whole i
[00:12:56] made a whole ranty video about people who not using simber particularly for go and please go
[00:13:02] check that out so you want that right even if it's that level okay so now what can i do can i
[00:13:09] do my build go build this is the success the moment of success i could go build i could go
[00:13:14] install and i could go command blah blah blah right uh and i mean you guys know this right
[00:13:20] i could do actually let's do this let's go uh go build um uh dash show hello i think that'll work
[00:13:28] right dash slash hello yay hello world and that that works right but but here's the problem
[00:13:34] what happens when you want to put all that into CICD of some kind right how are you going to do
[00:13:44] that that gets very very messy and all I'm going to say is go watch the video about the five
[00:13:53] different ways to build in CICD and it talks about the this pretend idea of having multiple users
[00:14:01] right we on the command line we just added go priv but how on earth would you authenticate as
[00:14:08] you know this particular user it's a tough question and there's a 45 minute video about it
[00:14:14] but there's also a much better answer and it involves something called go vendoring which
[00:14:20] should probably have its own video but i'm going to show it to you anyway right here um
[00:14:25] uh every super photo why would you complain in the middle of my video about using linux
[00:14:31] just to troll me i guess um not yet we're doing a video here and and then we'll be done in a
[00:14:38] second okay so so let's do this all right we've got hello here but so let's let's consider a
[00:14:46] couple cases once again what happens when that that person there's a there's many reasons you
[00:14:53] you know what i'm going to do a separate video about go vendoring i'm going to do a separate
[00:14:56] video about go vendoring go watch that other video you ready go watch the video about go
[00:15:00] vendoring because it might help you get past the problem this video has been about how to get past
[00:15:05] those major errors and do your builds and we'll end the video there and i'll make another video
[00:15:10] about vendoring and i'll do it right away
