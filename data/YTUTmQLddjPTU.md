# 💡 Why You Need a GitHub Lab Repo: Learning Happens in the Lab, Not the Lecture Hall

Explains why developers should keep a lab repository on GitHub for trying out new things, including whether to make it public or private. Clones the repo after setting up the GitHub CLI and authentication, then shows how Go generics experiments in it grew into a separate data structures repo. Ends with a note on handling multiple Go modules in a single lab repo.

Everyone needs a lab to try stuff out and go back to it later to run it and modify it, like a notebook with code, a "code-book." Here's how I organize my rwxrob/lab repo on GitHub to help with this kind of thing.

Chapters:
0:00 Why you need a lab repo
1:05 Installing GitHub CLI and authenticating
6:59 Public or private lab repo
8:40 Learning happens in the lab
10:13 From generics experiments to separate repo
14:44 Walking YAML nodes in Go
15:34 Go modules in a single lab repo

`#github #git #golang #coding #learntocode #generics #education #tips`

## Category

Science & Technology

## Transcription

[00:00:00] video is about one of the other repos that you need to have on github and i named the repo lab
[00:00:06] and you can make it private you can make it public but i'm going to talk about why you have one and
[00:00:12] why you need one so here we are over on my virtual machine and you can see if you go into my repos
[00:00:20] directory uh you know github we talk about organizing it so you don't have naming collisions
[00:00:26] and then inside of here we talked about dot files there's a full video on dot files it doesn't go
[00:00:31] break it down but it talks about why to have a dot files repo so this is uh i guess suppose the
[00:00:36] second of at least two videos about the repos i think everybody should have there's probably i'm
[00:00:42] i'm thinking there's probably four essential repos uh and i'll make another video about that but the
[00:00:47] one today is about the something called the lab right and i'm actually going to just clone it right
[00:00:54] away i'm not going to even spend some time if you want to see how to do the clone function there's
[00:00:58] a video on that if i could type it why can't i type today that's not the copy i promise uh-oh
[00:01:06] i have some stuff i haven't installed yet so you need to do github installers so you're going to
[00:01:10] get to see you get a bonus here i'm going to go into my installer i did i talk about this installer
[00:01:14] in the other in the other dot files video please watch that install gh i'm going to run that uh and
[00:01:22] run the password for my local system and we're going to install the github command line tool
[00:01:27] um you know which is a gh is the command name all right so now that that's all installed
[00:01:35] um we can go back to wherever i was um so i guess that's not too far let's go back into
[00:01:43] uh was it repos repos tab tab github.com uh right okay so now let's do that clone um
[00:01:53] again there's a video on clone go watch clone um lab oh it's gonna want me to get a token yeah well
[00:02:06] Uh, I probably should go ahead and do that. So let's try that. GH auth, uh, login, uh,
[00:02:14] probably time for me to do that. GitHub. We're going to use, switch for verge, uh, I want to
[00:02:20] use SSH, generate, uh, a new SSH key and add it to your GitHub account. I mean,
[00:02:26] I kind of want to use the one that's already there, but let's go ahead and do that.
[00:02:32] Um, let me make sure that I'm not doing anything.
[00:02:35] Enter the passphrase for your SSH key.
[00:02:37] Okay.
[00:02:41] Uh, title for your SSH key.
[00:02:44] Uh, log in with a web browser.
[00:02:47] I can't do that because this is not a desktop paste authentication token, paste your authentication
[00:02:53] token.
[00:02:53] So I have to go make one really quick.
[00:02:55] So I'm going on GitHub.
[00:02:56] This will have to be covered in a different video.
[00:02:58] Um, github.com.
[00:03:02] slash rvx rob slash and i'm going to do it really quickly here i wish i could trim this out of the
[00:03:08] video but it doesn't take too long um i'm going into github for me i'm clicking on my personal
[00:03:17] like i think i'm clicking on this is a video let's do a separate video on this clicking on settings
[00:03:22] and then going to security keys ssh gpg keys and actually already have an ssh github cli one which
[00:03:30] was on my other vm um so we're going to go ahead and add a new one you can't add more than one
[00:03:38] obviously a new ssh key uh i'm not going to say what it's called and stuff so um let's see paste
[00:03:50] your authentication token um yeah okay give me a second here whoops i'm i'm mixing up my my things
[00:03:58] i'm mixing up my things this is authentication tokens are different than association tokens
[00:04:03] obviously um generate a new token this has to be a different video but you're gonna have to
[00:04:10] fast forward past this um all right oh is it gonna need my my passkey yeah i think it is
[00:04:18] It is.
[00:04:20] So this here is a passkey.
[00:04:37] This here is a YubiKey.
[00:04:42] I had something to shoot started.
[00:04:48] If you're not using that, you're asking for trouble.
[00:04:51] I'm not showing you what I'm doing
[00:04:55] because reasons, obviously.
[00:04:56] Security key.
[00:04:59] All right, now I'm authorized.
[00:05:08] And expiration date, 30 days or whatever.
[00:05:15] I tend to like mine to expire relatively frequently because, you know, once somebody gets a hold of that key, you can't take it back.
[00:05:24] You can, but I don't know, it just depends on what you want to do and how much permissions you want to give it.
[00:05:30] I could have done this through SSH, but in this case, I'm going to go, I'm using GitHub to do the authentication.
[00:05:38] So I'm using tokens, OAuth tokens for that.
[00:05:41] I promise we'll get to the lab thing.
[00:05:43] The point of this video is actually the lab itself, not the generation of all this stuff.
[00:05:50] So, I'm going to go ahead and paste that.
[00:05:55] It's funny because I use the code from that GitHub prompter for the token.
[00:06:00] I actually use that code someplace in our code to practice the whole printing of the key and everything.
[00:06:07] Let me show you what I mean.
[00:06:10] So let me close these out,
[00:06:13] make sure there's nothing in my base paste buffer.
[00:06:17] Yeah, okay, so here we go.
[00:06:23] So here we go.
[00:06:24] So I went ahead and pasted this in
[00:06:26] and it put it into a different thing.
[00:06:29] And now I can,
[00:06:33] I should be able to do a repo list and stuff.
[00:06:36] Okay, so here's all my repos using GitHub
[00:06:38] and then we can do uh the lookup we already did the auth so let's do the clone lab
[00:06:43] and now clone lab should work uh do you want to connect yes yes i do
[00:06:49] uh it's the first time connecting so that's okay and now we have a lab and i you can look at the
[00:06:55] clone video i mean the clone function video to see why it changed me into lab and everything
[00:06:59] so here we're back on on topic we are doing the lab right the lab directory is under artybex rob
[00:07:05] and this is a repo you can make your own private you can make it public um i having recently seen
[00:07:12] some of the ai that that scores people based on their github profile my i i would tell most people
[00:07:20] to make their lab private um because i mean most people will want their lab to be private because
[00:07:25] they don't want to be judged by all of the things that are going to evaluate their ability to code
[00:07:31] based on their github profile and their pay and the stuff that's out there i don't particularly
[00:07:36] care i've got a great job i'll retire before i leave this job um and you know i already know
[00:07:41] i'm fine and i could get a job but if you are trying to break into the industry then having
[00:07:46] this lab directory in this lab repo uh be private is probably the right thing to do um the you know
[00:07:52] your dot files and your cv and your artifact you know your your account um repo should probably be
[00:07:58] public, uh, for lots of all the regular reasons, right? You want people to go out there and see
[00:08:02] how awesome you are. And you, you don't have a, a, um, you deliberately don't have a LinkedIn
[00:08:08] account for all the reasons that I ranted very loudly about in another video. Make sure you watch
[00:08:13] the video, go out today and watch the video about why having a LinkedIn account can actually hurt
[00:08:19] your career. And I'm going to leave it right there. That's the clickbait FOMO I'm going to
[00:08:25] give you right now. You can actually damage your career by having a LinkedIn account. If you don't
[00:08:31] know what I'm talking about, at least go consider what I have to say about LinkedIn and watch that
[00:08:35] video. Okay. That's the only warning I'm going to say about that. The lab directory is therefore
[00:08:40] much more important than LinkedIn because this contains the things that you're experimenting
[00:08:45] with right now. If you actually curate what's in your lab directory and you make sure that it's
[00:08:51] well, you know, manicured, then it's a good thing to have because you can actually show what you've
[00:08:57] been experimenting with and what you've been messing around with, right? It's kind of like,
[00:09:01] and as long as you put like a big old disclaimer here, unfortunately, AI is never going to see that
[00:09:05] disclaimer. And that makes it kind of questionable about whether it should be public or private.
[00:09:08] But if you trust that a human is going to actually look at it, then you could put,
[00:09:13] this is where the learning happens. Learning happens in the lab, not the lecture hall.
[00:09:16] That's my own quote, uh, based on my experience with calculus, actually upper level 300 level
[00:09:21] calculus in college.
[00:09:22] Um, you know, the lecturer would get up there, blah, blah, blah, blah, blah, blah.
[00:09:27] This is a lecture, blah, blah, blah, blah, blah, blah, blah, blah.
[00:09:30] And then I would go to the lab, I would go to the lab and I would talk to the TA and
[00:09:34] they would help me through the homework and they would help me understand the concepts
[00:09:37] because it was experimenting there.
[00:09:39] And they were super happy to show me that specific technique and sort of flex about
[00:09:43] how awesome they were at calculus.
[00:09:44] The lecturer just wants to flex and hear themselves
[00:09:46] up on the auditorium stage.
[00:09:48] Nobody cares.
[00:09:48] So, you know, learning happens in the lab
[00:09:52] and you can demonstrate that you are actively committed
[00:09:54] to learning by having a lab repo.
[00:09:56] If you have a lab repo, you can go in there,
[00:09:58] you can try different things and, you know,
[00:10:01] you can talk about it in your Zettelkasten
[00:10:03] if you have one of those,
[00:10:04] which is one of the four or five repos
[00:10:06] you should probably have.
[00:10:07] If you don't have a Zettelkasten,
[00:10:08] make sure it's, you know, notes or something.
[00:10:10] And whether that's public or not is up to you.
[00:10:12] It's a separate topic.
[00:10:13] gone back and forth on that a lot um anyway so what is in here okay so the lab repo is specifically
[00:10:22] for you to try out new things so for example today i am about to try out uh i need to do i
[00:10:28] need to practice some some parsing and some looping so i'll carve out a spot in my lab
[00:10:34] and and i'll go in there and i'll try to mess with it so for example let me give you a quick
[00:10:38] example. I was messing with generics like two years ago in Go using the specified generic stuff.
[00:10:44] And you can see me here just, you know, messing around with basic generics just to try to even
[00:10:49] see what it looked like. Right. And I actually, after this, I went on to end up, I ended up cloning
[00:10:55] an entire repo called Awesome Go, which links to all of the further lab exploration. And this is
[00:11:05] kind of uh an important point because you don't have to just put all of your stuff in lab right
[00:11:11] so so my little experimentation there inside of my lab turned into you know an entire series of
[00:11:18] repos based on uh data structures using um using uh generics which are all now built into go
[00:11:26] standard libraries so they're really not useful anymore let me show you give me so if i can find
[00:11:30] it um i think structs is called where are you uh there it is so so there it goes hybrid data
[00:11:39] structures and generics so so why am i talking about yet another repo uh because this is a repo
[00:11:45] and i'll go ahead and clone it because it's so easy to clone with the clone function please watch
[00:11:48] the video uh clone boom boom there my entire repo is down and i can see here that i've i've
[00:11:55] emu i've created several data structures traditional data data types um for my
[00:12:02] experimentational purposes and they're all linked here you can go read them and you know see about
[00:12:06] them uh i would not use them i actually use tree in a lot of things um uh which is a a a this is
[00:12:13] really really freaking cool if you if you want to get into any kind of parsing of uh if you want to
[00:12:18] get into any any language like writing your own language syntax and that kind of thing like i did
[00:12:22] with pegan um then you could you could write it into a tree and i um i have that here um so the
[00:12:29] point is that the that this you know repo we kind of branched off from my lab so i did a lab
[00:12:36] experimentation to kind of get a feel for it that i am happy to share with others in my case um and
[00:12:41] then that became um you know a real full-blown experimentation of use of generics and writing my
[00:12:48] entire, you know, my own, you know, node descent parser, you know, um, uh, node tree, uh, traversing
[00:12:57] algorithms and stuff like that in its own repo. Now this repo was really baked and I made sure
[00:13:03] that it was public and it was published. Somebody's going to look at it and go, why do you even have
[00:13:07] this thing? You really don't need it. It's all sort of built in now. I think, well, because,
[00:13:10] you know, look at the date on it again, GitHub is there to kind of flex a supplicatory to put
[00:13:14] your stuff. And in this case, I can show that I, at least at that moment, I had a really solid
[00:13:19] handle of how to use generics and why generics would actually be a value. That's actually why
[00:13:24] I made this thing. Golang got generics. And before that, I used to kind of poo-poo on generics. I was
[00:13:29] like, why do we need them? We don't really need them. We got, you know, the unnamed, untyped
[00:13:32] interface. And I was like, and then somebody said, well, it's mostly like when you want to do things
[00:13:36] like traditional data structures and algorithms and you want to parse things like, oh, I don't
[00:13:40] know sort a slice or or do you know uh create a node tree create all the code which i have done
[00:13:46] here for a node tree and do all sorts of traversing and walking the node tree without consideration
[00:13:50] for the value uh of each one of those nodes being able to make it a tree of of integers or a tree of
[00:13:58] you know custom structs or a tree of booleans for god's sake doesn't matter so once i was able to
[00:14:03] truly um go through all of this code i was like oh my god generics are awesome thank god we have
[00:14:10] them and and i you know i was able through the experimentation um i was able to kind of really
[00:14:15] get on board with why we needed generics and everybody out there who's a senior software
[00:14:20] engineer is looking at me you know they're looking down their nose at me like uh yeah
[00:14:23] but i'm not a senior software engineer i can write great code and i love parsing code and
[00:14:30] writing code but i'm more of an operations person who knows how to code and i i spent all my time
[00:14:35] coding practical things not things that are going to get me to pass you know elite code interview
[00:14:39] that's just me so yeah i did buy the algorithms book and all that and got into it when it became
[00:14:44] necessary oh i don't know such as when you want to change the value of a yaml type
[00:14:49] that's a little tickler because there's going to be another video about how to do that
[00:14:54] you might that's right did you guys know that yaml has a yaml.node yeah so and you can it
[00:15:05] actually if you can actually walk that thing and and then you can uh print it and it's been it'll
[00:15:12] be marshaled as yaml so if you want to do yaml manipulation it's absolutely amazing for that
[00:15:17] why does this have to do with the lab um because these are all experiments that started in the lab
[00:15:23] okay uh and that sounded like you know an episode of frankenstein's monster or something
[00:15:29] you know but these are all things that started in a lab so the takeaway of this video is make
[00:15:34] a lab repo private or public start putting things in there and a couple little caveats if you a lot
[00:15:42] of times the things you're going to want to test are um designed to be used in a singular repo let
[00:15:49] give you an example of that uh go for example is it can do multiple modules in a single go repo but
[00:15:56] it is not normally idiomatic there are many many mono repos that have multiple go modules in them
[00:16:03] uh and we're not going to get into the fight about whether you should be uh you know mr monolith or
[00:16:10] not uh that's a huge huge debate which we are not going to have right now um but but you but the
[00:16:17] fact that you can have modules you know you have to have one module per go repo right and and even
[00:16:22] one package under that um you know that you can have multiple so if you're doing go development
[00:16:27] um you'll see that there are a lot of stuff in here um now i chose um because just for the sake
[00:16:35] of of ease of of stuff um did i not oh maybe i didn't i don't know i know i think some of these
[00:16:43] have it and some don't let me check the generics out um i mean you don't it doesn't even have to
[00:16:49] be a module right who says they have to install this stuff right a lot of this stuff looks like
[00:16:53] i have not done i'm trying to find if there's a module in here uh git grep you guys know about
[00:17:00] git grep learn about it's really awesome uh you ever you ever try to use grep in a git repo and
[00:17:06] you're like you're trying to eliminate all the stuff in the dot grep directory i need to make
[00:17:10] a video about that in the dot get directory get grip does that exact thing and it colorifies it
[00:17:15] and it sends it to your pager so yeah that needs a video um get grip uh go.mod i i see if there's
[00:17:24] a go mod here it does look like no that's not what i want that's not what i want i want to find
[00:17:30] derp okay uh name go.mod okay so yeah we have a bunch of go mods here so so each one of these
[00:17:38] is a different Go module. So the caveat I was trying to tell you, if you're going to have a
[00:17:41] singular lab repo, is that you might want to just remember to do, if you're going to have separate
[00:17:48] Go modules, you can do that. Sometimes you're just checking out to see whether a function works or
[00:17:51] something, and then you can just try that in a main.go. It doesn't matter. So that is the end
[00:17:56] of that video. Consider having a lab repo, and we'd love to hear you talk about it. Again, plug
[00:18:02] for Beginner Boosts on May the 4th. We generally meet on Sundays. Please check us out. Come on in
[00:18:07] to join our community. Maybe you have a better way to do this. You can let me know. Thank you.
