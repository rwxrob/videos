# Learn to Use replace in go.mod

Rob shows how to use the replace directive in go.mod to build a Go program against a local copy of a dependency while developing both at once, including with relative paths. Covers the risk of committing it, builds a Git pre-commit hook to block it, and tests how go install handles a module that contains replace directives.

The replace keyword in go.mod allows you to work on several packages, with different repos, at the same time, or, to test changes locally before pushing them.

Unfortunately, it is rather easy to leave the replace in your go.mod file and forget and commit it. Until rather recently, that meant other projects depending on your module would fail to compile trying to locate your local path on their build machines. These days go won't even compile or install the module if there is a replace in the go.mod file.

Even so, committing to a production repo with replace could be embarrassing so might want to add the following .git/hooks/pre-commit hook (don't forget to chmod +x) to prevent any commit of go.mod that has the word replace in it, which you could easily modify to check that it isn't commented out (// replace should be allowed). This script checks for jq and if not found uses grep instead:

[code snipped]

Tags:

    #golang #tips #replace

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

See http://rwxrob.tv/schedule for scheduled streams.

[ZETID:20211002150304]
https://github.com/rwxrob/zet/tree/main/20211002150304

Chapters:
0:00 Developing a program and dependency together
3:38 Pointing go.mod at a local directory
5:29 Dangers of committing a replace directive
11:03 Using relative paths with replace
13:32 Writing a Git hook to block replace
17:41 Testing and fixing the pre-commit hook
22:05 Testing go install with replace directives
28:28 Recap and keeping commented-out replace lines

`#golang #gomod #gomodules #git #githooks #programming`

## Category

Science & Technology

## Transcription

[00:00:00] And I just started having to add a replace directive to my go.mod and I realized I really
[00:00:05] need to make a video on this.
[00:00:07] I may have already made a video on this.
[00:00:08] It doesn't matter.
[00:00:09] This is one of the most important, most difficult things to know about, not do.
[00:00:16] It's super easy to do, but it's one of the hardest tricks in the book to learn as a Go
[00:00:21] program, particularly as a beginner.
[00:00:22] It took me the better part of six and a half hours or so to find this through searching
[00:00:28] because I didn't know how to construct the words
[00:00:30] to describe the scenario of what the problem was.
[00:00:33] So the first thing I have to show you is the issue, okay?
[00:00:37] So here's the scenario.
[00:00:39] You're coding in Go
[00:00:40] and you're working on two things at the same time.
[00:00:44] You have a program.
[00:00:45] So in my case, I have a command box dash pommel,
[00:00:51] which is a program.
[00:00:53] It's also a library, but it's a program.
[00:00:57] let's actually go into the to this part here so pomo is the is the main.co so you have a program
[00:01:02] here this is using command box which does uh um untagged imports to get side effects and then it
[00:01:09] allows you to make uh composite composite programs out of sub programs by just importing different
[00:01:16] command modules provided they they follow the command box api it's my answer to some of the
[00:01:23] more unwieldy options out there so so you just do this command exec and everything works well right
[00:01:29] well so here's here's the sticker so i changed command i have a dependency here right so let me
[00:01:37] go back to the library so and the library is in command.go so and this is of course this is this
[00:01:44] command box module it's a nice way to you know you can use you can use pseudo markdown to document
[00:01:48] all nice and clean you can set up your function to actually does the action down here your method
[00:01:52] blah blah blah blah we'll talk about that later but the main thing we care about for this
[00:01:56] conversation is this dependency right here so i depend on conf dash go well i just ripped the guts
[00:02:02] out of conf dash go and you know i made sure to do all the tagging and branching right so that
[00:02:07] you know people in go who are continuing to use conf dash go uh will still get the expected
[00:02:12] behavior but when they go to upgrade it's going to break it's a breaking change and i made sure
[00:02:16] to tag as such. So the breaking change is quite simple. I went from using a JSON file to a simple
[00:02:23] delimited file akin to properties in Java, but, you know, key equals value pairs, which is easier
[00:02:29] to parse in a bunch of things like that. But that's the fundamental change in comp-go, and
[00:02:32] that's a big change. So this package that depends on this other one that I just changed, like last
[00:02:40] week, needs to be rebuilt. But I need to do it in a way that ensures that it's not published yet,
[00:02:48] right? I don't want to, I don't, and of course I did everything right. I put it on a different
[00:02:52] branch and I can even push it to that branch now and it's all public. So I'm kind of got a safety
[00:02:57] net there. I got a safety net to hold me if I accidentally push it live, right? I'm not doing
[00:03:01] live development on main. And sometimes that's okay. I think sometimes doing development on main
[00:03:06] is fine. And then having your branches be your releases, it just depends on how you look at it.
[00:03:09] but that, but don't get confused. The point of this is I want to run, I want to build
[00:03:15] command box pomo with a dependency, not on the, the version of conf dash go that's out in the wild
[00:03:24] that I published. Right. But let's say I was, I hadn't released it yet and I just wanted to check
[00:03:29] it out, see if it was all going to work. Then I want to mail, I want to build it on a dependency
[00:03:33] that is on this same computer
[00:03:35] in my Git branches that are here, right?
[00:03:38] So this is where the replace parameter comes in
[00:03:44] or whatever you want to call it.
[00:03:45] Keyword for go.mod comes in.
[00:03:47] And honestly, I had to sift through a bunch of stuff to do that.
[00:03:50] So here's how you do it.
[00:03:51] You do go.mod and then you just do replace, right?
[00:03:56] Now, I tend to do this because I can't remember where I am.
[00:03:59] So I'm going to put a PWD here.
[00:04:03] turn my s keys on so you can see um so so this is the full path to the file right command box
[00:04:10] promo i happen to follow the same structure uh pathing pathing for conf dash go okay so we we
[00:04:17] want to we want to replace anytime i use github.com slash rbx rob slash conf dash go anytime i use
[00:04:25] this okay uh i forgot my operator you gotta use a fat arrow fat arrow has an equal sign in it
[00:04:33] and in the greater than okay so this says when building this package or this whatever command
[00:04:41] or package um use this file directory for any time anytime there's ever an import that says
[00:04:49] import github.com whatever replace any import so you don't have to change anything else in your
[00:04:55] project you can leave everything else in your project as if it would be you know published that
[00:04:59] way so so now when i build it i can do go build and and it should i mean it's going to give me
[00:05:06] different errors right i mean but but these are errors that i want to see uh undefined conf dash
[00:05:11] new it's a different one right but but the point of this little video uh is your local one don't
[00:05:18] use yeah don't use remote repository use the local one yes it's a great way to say that thank
[00:05:23] you. That is exactly what it says. So, so this directive says now, but the, here's, here's the
[00:05:29] real danger. And I want to make sure you hear this. So this is really, really powerful, right?
[00:05:35] This means I can bypass all of the security constraints, all of the check summing, all of the
[00:05:40] caching, all of the things that can ruin your day. And we'll talk about module caching in another
[00:05:45] day, which makes it hard to do development unless you know what you're doing and turn it off.
[00:05:49] These are all really important pieces of Go.
[00:05:51] I'm not slamming them at all.
[00:05:53] They have to be there to make it as safe as it is.
[00:05:56] It's way safer than NPM ever was
[00:05:58] because these things have all been built in.
[00:06:01] But when you add a replace directive,
[00:06:03] there are a couple of dangers.
[00:06:04] So the pro is obviously that you can build
[00:06:08] as much as you want against a local copy.
[00:06:10] It's good for prototyping,
[00:06:14] and this is really good for simultaneous...
[00:06:16] The reason that this is not commonly known
[00:06:19] is because the number of people
[00:06:20] who are simultaneously developing
[00:06:22] on multiple separate Git repo packages
[00:06:26] is probably pretty low.
[00:06:27] So, I mean, I'm just guessing here,
[00:06:30] but I figured the reason they haven't really punched this
[00:06:33] and helped beginners understand it
[00:06:35] is because you probably don't need it as a beginner
[00:06:38] because all your stuff's gonna be in a single package,
[00:06:40] number one.
[00:06:40] Number two, there's some caveats
[00:06:44] that I have to share with you.
[00:06:45] so this is this should only be used in dev the problem with this is is this and there's an open
[00:06:52] ticket on this which has not been resolved and i'm really i'm just like watching like this with
[00:06:55] my popcorn you know whatever because because i don't know how they're going to fix it i think
[00:06:59] this is a really poor i think modules in general were horribly designed i'm not talking the people
[00:07:05] who made modules had this is not rob pike designing models anymore in my opinion this is this is this
[00:07:10] is one of the failures of the new go team uh in my opinion and and i'm not i'm not attacking anyone
[00:07:17] individually but i think that the whole module system has just been a clusterfuck of problems
[00:07:23] particularly for beginners and this is one of the examples i'm about to tell you this is a
[00:07:27] seriously big example. If you do this, right? If you put replace in here like this,
[00:07:40] this will automatically get, if you commit this, this means that anybody who tries to build your
[00:07:47] thing, and it has happened, tons and tons of people have forgotten they put this replace
[00:07:51] directive here, and then they commit it. They go ahead and they commit it, and it gets in there,
[00:07:56] And then the breaks, everybody, everybody's stuff that rebuilds on this stuff is totally
[00:08:01] fucking busted because why?
[00:08:02] Because now they can't, the replace, they don't have that thing locally.
[00:08:05] And the ones that aren't busted, you got to even be more worried about because that means
[00:08:08] they have a localized copy and it's not even using the checksum version.
[00:08:11] So I believe the reason that this isn't covered for beginners is because if you leave this
[00:08:16] in here and you don't delete it before you commit and believe me, I've done it, you're
[00:08:21] going to really screw your, your, your production release out.
[00:08:25] And it is a huge ticket, and I'm not going to go pull it up.
[00:08:27] You can go look at the Go thing about it.
[00:08:29] And there's a massive threat on this to try to fix it.
[00:08:31] And they've tried to put it in a different file, which doesn't get it.
[00:08:34] Because you can't add go.mod to your gitignore.
[00:08:38] You can't add go.mod to your gitignore.
[00:08:42] So people are like really, really afraid of this contains go.mod.
[00:08:47] Let's see.
[00:08:49] The go compiler rejects to compile is go.mod contains go.mod contains replace.
[00:08:56] The go compiler rejects the compiler if it's in there.
[00:09:01] No, it shouldn't.
[00:09:03] It should not.
[00:09:04] Are you having a problem with it right now?
[00:09:07] I mean, I know it works.
[00:09:09] I know it works in 1.16.
[00:09:11] I wonder if 1.17 is going to change it.
[00:09:13] Should we try?
[00:09:14] Let's try.
[00:09:16] i mean my goal builds are failing right now for different reasons um so so yeah i mean i can
[00:09:23] probably do this let's do go let's do go install uh pomo that'll install some stuff directory not
[00:09:32] oh well i mean there's i got other problems right now because this is why i did this i want to be
[00:09:36] able to see those those problems oh i put promo pomo undefined new.conf and go line 48 command
[00:09:45] bugs so this is a different this is a different error um so we're gonna we're gonna take care of
[00:09:53] it there is no conf dash new anymore where's my conf i can go fix that there we go it's actually
[00:09:59] no this is gonna have to change because there's no loading and stuff so that but this is what i
[00:10:04] wanted this is what i wanted so now it's using the right thing and i can go fix this fix me
[00:10:08] fix me uh change uh to change uh to new comp um but it's not i never said it was gonna be
[00:10:18] backward compatible it was gonna be a breaking change and i meant that to be the one so that's
[00:10:22] what it up uh go go mod tidy yes will help clean it up uh go go install blah blah latest it won't
[00:10:31] compile yeah it will did they take the replace click out i don't understand we have a person
[00:10:40] at twitch telling me that uh you can't compile with a replace directive in your magomod and i
[00:10:45] really hope that's true uh you're talking about yeah i'd have to get rid of some of my other bugs
[00:10:52] first so go let's try it go install which is the new way of doing it yeah go mon tidy yes a script
[00:11:03] that is being executed before commit oh yeah right relative path can also be used at the right hand
[00:11:09] side of replace oh my god don't do that no never use relative paths uh i don't know about that oh
[00:11:19] are you talking about in the okay whoa I'm sorry to overreact there I thought you were suggesting
[00:11:24] to use uh oh that was interesting it dropped it oh I'm a different thing the um I thought you were
[00:11:33] suggesting to use it in your imports it's another gotcha we need to make a video about people if
[00:11:39] you use relative paths in your imports you will be screwed over at some point don't do it don't
[00:11:45] do it just don't don't use relative paths here somebody suggested relative paths and i thought
[00:11:50] they were mentioning right here and i was going to be like oh my god you've got to give me more
[00:11:53] information on that uh go go lang allows a push to repo but won't compile uh cargo let's see
[00:12:03] it are you saying it won't allow you to to to push it to the repo
[00:12:10] with a replace
[00:12:12] in it. I hope it
[00:12:14] counts. I hope it catches it. Yeah.
[00:12:16] Yeah, I know, Vikas.
[00:12:20] That I know. Yeah, so
[00:12:22] what I was... He was suggesting you can use
[00:12:24] relative paths there.
[00:12:25] I haven't been using relative
[00:12:28] paths there, but
[00:12:30] if you wanted to, you could.
[00:12:31] I mean, you could. I could... If I knew
[00:12:34] that the rest of my path was the same,
[00:12:36] I could do this probably. I've never done
[00:12:38] that but i guess that's worth knowing about um that i mean i don't understand what that would
[00:12:49] be i guess okay yeah you could do conf dash go like that huh let me try
[00:12:57] so i mean we'll find out here go go build
[00:13:03] yeah
[00:13:08] I need to do a pommel stop on that
[00:13:12] get my other pommel in
[00:13:15] there
[00:13:18] alright so
[00:13:19] so yeah
[00:13:22] it looks like you could do it
[00:13:24] relative is nice
[00:13:26] but it would still break
[00:13:28] but it is possible to put
[00:13:32] private ignore rules and info exclude are you guys are talking about the getting more stuff
[00:13:37] and and and you're talking about some of the pre-hooks and stuff i like your idea for the
[00:13:42] pre-hook though the pre-hook that says hey you have a replace in here that's a great idea i'm
[00:13:47] glad i'm glad you suggested that so so there's some people suggesting that i mean you could just
[00:13:53] do this you could just do just like a grep in there you know grep um grep replace in go.mod
[00:14:02] and if it's true right so god that's i mean that does that doesn't even take that long
[00:14:09] you could do get hooks uh pre everything pre-push or pre-commit
[00:14:17] uh what would we do pre-push right probably what would you suggest a pre-push
[00:14:23] let's do a pre-push um i mean yeah i mean you could just warn them you know pre-push
[00:14:34] yeah you could do something like this you could you put something in here and say hey do you have
[00:14:40] you know do you have it in there uh one is the remote two is the url anyway i mean there's there's
[00:14:48] there's there's push that you can put in there i'm not gonna go do right now it's pre-commit
[00:14:51] yeah if you did pre-commit see here's the thing i i actually would probably be doing a lot of
[00:14:56] commits with it oh right no we would just be for that file yeah yeah yeah yeah that's a great idea
[00:15:01] okay sorry um yeah that's much better yeah yeah yeah let's do that so get hooks dot pre pre-commit
[00:15:09] um sample uh let's see the example this is ripped i haven't done this in a while
[00:15:18] rename this file to pre-commit yeah wait what oh this is just an example
[00:15:24] yeah so we need to say if blah blah blah against equals head
[00:15:31] all non-ascii execute one or two redirect or separate box platform
[00:15:36] i wonder if you just you just return it's just exit one right yeah let's do this right so i
[00:15:45] think you can do this i mean let's try this it might not hurt so let's say but how do we know
[00:15:51] how do we know what our thing is i mean it would be we need we need to get we need to get the get
[00:15:58] hosts i mean we need to get the we need the the um the name of the file is it past the file
[00:16:07] pre-commit yeah but but does it pass the file i know we're gonna use grep in there but but
[00:16:15] get different yeah i guess you could do it for the whole entire git commit
[00:16:23] yeah i haven't thought about that that's a good idea i see what you're saying
[00:16:28] you're saying to just actually do the whole freaking thing
[00:16:30] yeah let's do that so let's do get diff grep replace
[00:16:39] and
[00:16:42] yeah I mean we'll do something here
[00:16:45] we'll say
[00:16:46] get div ref replace and then we could do
[00:16:52] I mean this is
[00:16:56] like really sloppy
[00:16:57] if we
[00:17:00] ref replace then what so
[00:17:01] we could have it be like this
[00:17:04] get div
[00:17:05] no it would be get div
[00:17:08] and
[00:17:08] no no no no what am i talking about your grab replace
[00:17:12] uh and exit one that might be it
[00:17:19] yep that's the only one we would need right there
[00:17:24] um so yeah you think it's important to use cash on a git diff
[00:17:34] yeah well okay yeah that's not something i normally do but i probably should all right
[00:17:41] so let's try to commit this so let's do commit uh go mod well i haven't added it yet right no
[00:17:52] it should add it automatically with commit right yeah commit go.mod uh please enter the commit
[00:17:59] message uh just testing there we go hook was ignored because it's not set as executable whoopsie
[00:18:13] so let me try it again you commit it's like there's nothing commit god damn it all right so
[00:18:24] i'll just i'm gonna kill this branch after this this is interesting i i want to play with this
[00:18:28] so uh god damn it all right so git commit oh look at that
[00:18:38] yeah i think it uh i think it failed yeah and that's the that's the the grep
[00:18:52] yep we got it yep you could do git grep git diff cached go dash mod or we could do the whole
[00:19:03] entire thing i think the go.mod obviously is more precise right i was but see here's the problem i
[00:19:07] don't i don't know no no the git diff okay i got you because the git diff gives you the local
[00:19:14] location i've had problems with doing any git commands from lower repos that are not i mean
[00:19:20] the test of this is going to be can you do this from a subdirectory right and that's been that's
[00:19:25] always been my my problem so if i if i went into pomo i mean i'm pretty sure you can but
[00:19:30] uh some commands don't do this like like add and commit and stuff if you're in the subdirectory it
[00:19:36] will not go up and add it you have to indicate it but the path so so what am i doing go.com mod
[00:19:43] and we'll go change this back and we'll do uh commit which should not do anything because
[00:19:51] there's no change anymore but let's go back and do it all right so commit so git commit
[00:19:57] see i was afraid of this see it it yeah right here forget forget to execute a bit oh yeah i
[00:20:05] definitely do that all the time uh on a hook on a hook i wasn't sure you had to put executable on
[00:20:10] hook i thought it was smart enough to do that on its own git was obviously it's not so um so yeah
[00:20:17] so let's do that so we've got seem i mean there's lots of stuff that i don't know or forget all the
[00:20:24] time though but i don't want anybody to be mistaken on that point so so so it did not catch it um
[00:20:32] i mean that would that would affect any go.mod file so even if you had another go to them i don't
[00:20:39] I don't know why you would do that, but if you did, it was a, I mean, it still works.
[00:20:41] So that's a good, that's a good hook.
[00:20:43] Let me show the hook again.
[00:20:44] And then I want to chase down the compilation question.
[00:20:48] Somebody else, WMW from Twitch is claiming that you can't push anything with replace in it.
[00:20:56] And I have never hit that yet.
[00:20:59] So if that's true, I want to see if that got adopted, when it got adopted and stuff like that.
[00:21:04] That's cool.
[00:21:05] I hope that's true.
[00:21:07] So pre-commit.
[00:21:08] So here's the pre-commit.
[00:21:11] We just repped out the replace of that.
[00:21:12] You can push because you use Git, yeah?
[00:21:16] Oh, the X.
[00:21:19] Lol.
[00:21:19] So here's a little hook you can put in place.
[00:21:29] I'm actually going to put this in the notes for this show.
[00:21:36] If you want to call it that, you won't be able to see it unless you go to the, unless
[00:21:42] you go to the, it'll be chopped out of the descriptions in the YouTube video, but put
[00:21:47] that in there and bash and that'll prevent it.
[00:21:52] So I think that's enough for this one to go install my repo.
[00:21:58] Why would I, what did you do?
[00:22:01] Did you make a copy of a repo?
[00:22:05] Okay, so one more test here.
[00:22:07] Copy link.
[00:22:08] You're saying that somebody else won't be imported.
[00:22:13] I see.
[00:22:14] I see what you're saying.
[00:22:15] You did a GoMod with your place on purpose.
[00:22:19] Yeah.
[00:22:19] So let's try something.
[00:22:21] Let's do, let's make,
[00:22:23] so this is a bit harder to test,
[00:22:25] so I want to test this.
[00:22:26] So the claim, and I believe it's true,
[00:22:28] is that you cannot import anything
[00:22:31] with a replace in the GoMod file.
[00:22:33] That it's now blocked.
[00:22:35] If that's true, then that would mean that the problem has been addressed.
[00:22:38] And that's really good.
[00:22:39] Because otherwise, it would have been worse.
[00:22:43] It would have broke your code and everything, right?
[00:22:44] So let's try that.
[00:22:46] So let's do get clone.
[00:22:50] No, actually, I don't even need that.
[00:22:53] I can just do voo.go and put a main here.
[00:22:59] And we can, what is in there?
[00:23:03] What do you got in there?
[00:23:05] i'm just trying to see what you got in there git clone
[00:23:11] paste
[00:23:15] yeah i i i don't know what's in here first so this is cool i like this test so we got main.go
[00:23:28] so there's a string and and he's got some sort of printer of their own which means i have to
[00:23:37] pull that down to get a good sense of what's in there too um yep get clone yep
[00:23:47] and i guess i i want to see what's in here
[00:23:53] and a bunch of colors and fun pretty printing this regular kind of thing people a lot of people
[00:23:59] make these uh i have my own actually go colorable i don't i don't like that i would rather use is
[00:24:06] this is yeah i'll talk another day about this i think you should use escape strings everybody
[00:24:10] that's using function calls to put colors and shit is like a huge waste but still looks pretty
[00:24:16] pretty sane nice pretty printer uh go.mod so he's got colorable in there there's no dependencies
[00:24:26] 1414 okay let's go back to uh this one and look at the go.mod file so let's go is a tty
[00:24:43] It says replace PP with home, blah, blah, blah.
[00:24:56] Or let's, in this case, do, let's do, well, there's really no way to know that.
[00:25:06] Temp slash PP.
[00:25:09] If we're going to do a true test, I want to do it right, right?
[00:25:13] so pp back to temp and um go fmt error what's up what oh
[00:25:28] there all right so i was right i didn't realize i had a space there okay so so we got that um
[00:25:40] um and heck yeah uh yeah i don't agree with that at all you're talking about pretty printer no
[00:25:54] hmm oh what you're working on i'm working on replacing uh replacing the go mod so so i think
[00:26:06] we need to do the build so who gets the install i mean you know it's it's well i guess i see what
[00:26:13] you're saying so so wait where's my rwx again so this one is the one that has a go mod in it right
[00:26:21] so in order to even get this by the way this is a good opportunity to tell you about the new not
[00:26:28] go get but go install if you do go get it has to be in a module that's already got you know
[00:26:35] checksums and require and everything if you if as i understand it if you do go if you want to tell
[00:26:42] somebody to install your thing without having to do anything extra then you have to tell them go
[00:26:46] install so and you have to put the tag at the end so uh i have to go look up this one again so this
[00:26:52] is your copy of it right so go install this is the new way to do stuff in 1.17 and get beyond
[00:26:59] there's a lot of gotchas for beginners
[00:27:01] unfortunately right now
[00:27:03] wmw9
[00:27:05] slash
[00:27:07] rwxrob so the claim is
[00:27:09] that if you try to install something with
[00:27:11] a replace directive that
[00:27:13] go will say uh uh can't do it
[00:27:15] this is bogus
[00:27:16] and I really hope that this is true
[00:27:19] because it wasn't before
[00:27:21] and that was a huge
[00:27:23] problem
[00:27:23] so let's try it
[00:27:26] so there we go oh this is wonderful uh downloading blah blah blah go install latest
[00:27:36] uh the go mod file on the model provided name contains one or more replaced directives
[00:27:42] it must not contain directives that would cause it to be interpreted definitely then
[00:27:46] if we're in the main module this is fantastic yeah thanks wmw uh this i don't know when they
[00:27:55] added this it makes me want to go back and look at it but i'm super happy you told me that
[00:27:59] i was operating under the old assumption that you were not protected from that you should still not
[00:28:05] include your replace directive right this at this moment by the way if you ever get this error
[00:28:10] you need to immediately open a ticket on the on the library and say you've got a replace directive
[00:28:18] in there dude get rid of it but at least the compiler is like filtering it out and saving
[00:28:23] you from installing software that would do extremely unexpected insecure things. So that's
[00:28:28] good. That's good. I'm really appreciative of that. So that's a couple ways of doing it. So
[00:28:31] number one, don't do it, right? Get it out of there. Number two, if you don't trust yourself
[00:28:37] to remember to do it, then go ahead and create a hook, create a pre-hook, a pre-commit hook that
[00:28:45] checks the cache and see if there's the word replace in there. If there is, it won't even
[00:28:50] don't let you commit it. That way you save yourself from the embarrassing error of committing with it
[00:28:55] in. And if you do on accident commit something with the error in it, you know, just rest assured
[00:29:02] now you couldn't before. That's why I was terrified that the Go compiler will not put, I don't know
[00:29:08] what version it is that does this. I want to say it's probably 1.16 at least, but it won't even let
[00:29:13] you use stuff that has been committed with these errors in it. And that's good because that was not
[00:29:19] the way it was before uh you did it by accident so that's how you know awesome okay so that's that's
[00:29:25] this is great this is one of the reasons i love having a community here to back me up when when
[00:29:29] we go down these paths and i do so rather randomly and ad hoc i don't spend 20 minutes preparing a
[00:29:34] video for you i just go make one and let you guys fill in the blanks so appreciate that that is how
[00:29:40] to use the go replace directive you can use it without fear it it is a very useful way to do
[00:29:47] localized development on several packages at the same time uh it's totally acceptable to do that
[00:29:53] it's meant for that and so don't be afraid of it uh just make sure you you know you do it right
[00:29:59] so i'm trying to show you one that i that i just did again before we we part we part ways
[00:30:06] box pomo so so here we go go.mod.mod and there's i'm sure somebody in the comment section below is
[00:30:15] going to going to add some more insight into this maybe somebody from the go team will chime in who
[00:30:19] knows um but so another thing i learned today is that you can use relative paths here i don't know
[00:30:25] that i would do that but you definitely can do that it's it's easier to remember that than having
[00:30:29] to do the whole you know full path there uh if you use the same thing again the replace directive
[00:30:34] is temporary uh i have commented it out on occasion like this i don't know if it's bad
[00:30:40] practice to leave commented replaces in your go mod file i mean i don't know that that's a bad
[00:30:46] thing either particularly since you're developing on both of them you can just uncomment that and
[00:30:50] work on it so that would probably be like what i would end up doing for that um so so that's that's
[00:30:57] what we had uh yeah it had the go mod has comments for sure so you might want to leave some of these
[00:31:04] around and say you know just please leave these alone these are for localized development blah
[00:31:09] blah, blah, blah. And somebody might want to do that as opposed to making a monolith. You know,
[00:31:13] you might want to actually use an actual Git repo, which tends to be my preference these days.
[00:31:18] So I'm going to end this video right there. Thanks.
