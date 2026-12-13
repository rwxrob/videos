# 🎬 Download and Play YouTube Clips with bash/Go

Builds a Go command-line tool, using the Bonzai library and AI-generated code, to download, cache and play YouTube clips, replacing an earlier Bash version. Covers moving a YouTube download package into Bonzai, converting the clip list to a new format, parsing and testing the data, debugging downloads, adding a delay against suspected download throttling, running into age restrictions (cookie support is left for later), and adding commands to edit, add, list and play clips. Ends with an unfinished attempt at tab completion for clip names, which is postponed.

Fun little project for making livestreams a bit more fun. Can be linked to bot listening to chat to let followers play clips.

https://github.com/rwxrob/boost/discussions/63

Chapters:
0:00 Mic setup and moving to a yt package
7:58 Fixing imports and installing the downloader
18:05 Troubleshooting Bonzai versions, tags and go get
32:57 Choosing a clip data file format
43:43 Break, chat and chair adjustments
1:04:05 Writing and testing the convert function
1:13:02 Convert command with file or stdin input
1:23:58 Adding help and command documentation
1:30:46 File completion and handling unparsable lines
1:41:15 Clip struct with text marshaling
1:45:38 Example tests as free documentation
1:56:28 Loading the clip data file
2:05:24 Go compared with Python, Perl and Ruby
2:12:23 Loader line numbers, blank lines and comments
2:17:06 Writing the video cache function
2:26:56 Cache command and environment variables
2:39:01 Fixing module errors and download options
2:45:38 Debugging unavailable videos and URL normalization
3:04:33 Adding a single clip download command
3:14:40 Finding clips by name
3:25:36 Age-restricted videos and cookie support
3:38:50 Adding delays to avoid download throttling
3:47:00 Fixing the cache directory path bug
3:56:20 Fixing bad clip entries and cache delays
4:07:36 Remaining commands and a break
4:29:54 Adding edit and directory commands
4:39:27 Building the add clip command
4:50:52 List and random play commands
4:59:27 Discussion of AI coding tools
5:06:09 Playback volume and output settings
5:09:43 Attempting tab completion for clip names

`#golang #bash #youtube #cli #bonzai #livecoding #aicoding #mpv #terminal #coding #livestream #coworking`

## Category

Science & Technology

## Transcription

[00:00:00] try something different with the mic the mic's actually right there it's not attached to me so
[00:00:04] hopefully it won't you won't hear me like swallowing and stuff i'm already kind of
[00:00:11] conflicted about using this mic in the first place because you know i like the the better mic
[00:00:16] but whatever i like totally unencumbered it lets me like type and everything
[00:00:24] all right so we're going to do what do we leave off we left off by creating the package spdl
[00:00:34] which i think i'm going to add to bonsai
[00:00:40] um just because i like to put all of my gob modules in the same model module rather than
[00:00:52] trying to maintain a bunch of independent ones and i kind of forgot that when i when i made it so
[00:00:59] i already have a youtube module from before
[00:01:05] that i have this is like messing with api keys
[00:01:12] uh i don't think i'm going to be using this
[00:01:19] fetch messages from youtube chat id push video id
[00:01:24] i don't think i need this anymore um
[00:01:32] i don't know all this from scratch no this was vibe gutted at all
[00:01:37] but yeah that was kind of where i was going with it
[00:01:46] I'm going to go to the ytdl program and I'm going to move this library over.
[00:02:02] yeah
[00:02:04] anyway uh
[00:02:09] this code has already been written we don't have to mess with this at all
[00:02:20] we just have to migrate it so we're going to migrate it to
[00:02:26] let's put it into bonsai but i don't know where to put it in bonsai
[00:02:32] bonsai is my personal kind of place to put cool stuff that i like
[00:02:38] anyway let's see if we can go find it i didn't turn chat on yet i haven't seen you guys there
[00:02:50] anybody there no just me just me am i streaming it says i'm sure me okay so
[00:02:58] in bonsai we can actually at the top level we can add our library so what i'm going to do
[00:03:05] is i'm just going to move ytdl to here
[00:03:09] now i could make an entire yt without the ytdl
[00:03:16] which i might end up doing let's do that let's actually do that
[00:03:22] let's change the yt what did to ytdl the yt and move everything around
[00:03:30] I have to change the go mod to match
[00:03:36] I don't think we're going to have a conflict with another
[00:03:40] common youtube library let's see if there's already one is there already a well a go module
[00:03:51] named yt
[00:03:53] i imagine there is so go check that out uh a bash call it
[00:04:05] uh big data platform uh almost not almost all go projects use names like ytdl youtube youtube
[00:04:13] or example blah blah those packages avoid yt because it's too short ambiguous
[00:04:20] I don't care uh yeah
[00:04:28] I don't want to make an entire YouTube library honestly so I take everything I said back
[00:04:42] the problem with this as soon as I add this then there's going to be people that have
[00:04:47] have dependencies on including me so i won't be able to rename it later and therefore it's important
[00:04:54] to pick a good name i mean if i were to add a yt library of my own it would have to go in there as
[00:05:01] well i'm just going to keep it yt um just cause again that way it's a kind of a better catch-off
[00:05:10] I want to add something later, I don't have to change the package name.
[00:05:12] Excuse me, we have a lot of dependencies on other stuff here, but I think it's still fine.
[00:05:26] Extract.go, extract the ID ID ID.
[00:05:39] just making sure i'm checking the public interface which is all the stuff that begins with capital
[00:05:43] letters um extract id from a string is one yt.extract id normalize url is something
[00:06:01] okay uh and the yti just says download right download options
[00:06:08] uh we can change download options but we can't change the type i don't think results
[00:06:16] video id title author find found the path mind type
[00:06:22] download context background for the download
[00:06:30] that's progressive uh change it into a slug actually a slug
[00:06:37] that we could make that dependency on something else
[00:06:42] uh
[00:06:48] no i think it's fine
[00:06:58] all right so that's good let's just get this in here the command itself is uh still the same
[00:07:05] though my tdl it just has a single download but now we're going to have a different dependency
[00:07:10] required module provides packages blob so we're going to get a we're going to banzai slash my tdl
[00:07:22] and uh lsdl i'm going to remove the dot git so it's no longer a git repo
[00:07:27] uh because we combined it with this other git repo
[00:07:34] we can change the name to be bonsai slash my t
[00:07:40] and we go back look at the program again bonsai oit
[00:07:52] all right ytdl that means that there's something using it as ytdl down there we got to change all
[00:07:58] those change all those to yt and we're good yep that doesn't have a dependency even uh undefined
[00:08:11] it oh yeah we need to do an import of it yeah it still doesn't know it because we are
[00:08:25] not official i think i need to do a
[00:08:34] what's it called um like go dot
[00:08:39] work
[00:08:44] i think we need to do a go dot work
[00:08:48] no
[00:08:51] yeah there's no work here because it can't see it because it hasn't been committed so i have to
[00:09:01] have to cheat it um
[00:09:04] yeah we need to bonzo it you see important is not used
[00:09:13] the important is ytdl
[00:09:18] is it no oh it is jerk
[00:09:27] robert all right so this is no longer true uh fun packages extract echo wait oh extract
[00:09:37] it's also the wrong package if i rename that
[00:09:40] uh yep okay no more complaints so now we're gonna take a look at
[00:09:56] extract is good, yt.go is good, and I think we're good. Let's try to install
[00:10:08] cmd ytdl.
[00:10:17] and yep so ytdl and we can go grab a youtube video and check any video we'll do
[00:10:25] i'm just gonna grab a video now there's a lot of weird videos hey look there's me
[00:10:34] that's me right there are three whole youtubers watching hi i love you
[00:10:42] should i grab the south park video is it live no i'm not watching i'm paying money what the hell
[00:10:49] uh what should i get
[00:10:53] actually the most extreme biker i saw on the planet i don't have an interest in that
[00:10:59] i'm not right now anyway i used to i hate this chick this new chick on snl i don't hate her
[00:11:08] too strong a word but i don't like her either she annoys me
[00:11:13] she is rather annoying is hard to say gorillas are cool though
[00:11:21] i'm just here to test the url copy
[00:11:26] and paste see if i can get the file should download the file
[00:11:37] downloaded ryan goshling he's pretty cool dude these are local wait these are been open
[00:11:44] because i have another open that's broken right now
[00:11:47] yep that's the one
[00:11:51] close it remove orion of the gosling get status we're going to commit this get add
[00:12:04] wait what what changed the funding
[00:12:07] oh just kidding it didn't change at all
[00:12:16] uh would
[00:12:23] uh what is it not function that implements a command
[00:12:31] the command function signature for command like nothing but also prints the string of provided
[00:12:35] oh cool did i not commit that or would just serve on bonsai would
[00:12:42] how did i get committed oh well okay commit wait get status
[00:12:56] git add oops we got to be up above
[00:13:01] dot git commit i'm getting the main because it's my own branch so there
[00:13:07] so there
[00:13:17] uh m let's see add ytdl
[00:13:24] you can push
[00:13:28] there we go all right so that should be there should i bump the version
[00:13:43] no
[00:13:45] i mean no
[00:13:47] it's not a change of the entire boss i package so
[00:13:52] it's just sub package i don't think i need to bump it actually
[00:13:57] read me
[00:14:00] upgrade from b1 and it should be here by 2025. i actually think it's already done
[00:14:08] i think i already committed it
[00:14:13] let's see 275 move bar driver two bonsai add complete oh that's right i was moving the bar driver
[00:14:19] yeah i kind of left off with that
[00:14:24] yeah i there's some actually some open issues on this and some open prs that i need to go through
[00:14:33] complete for bar project using latest bonsai headshopper built with the latest bonsai
[00:14:42] um make for sister take generics
[00:14:45] oh i'm putting over you done about a year ago
[00:14:51] um i think for the most part this is them people have been using it i kind of this is when i fell
[00:15:01] off the map i stopped streaming because i was working on bonsai and it was it totally tanked
[00:15:06] my health completely because nothing i did was i just coded on that all night every night
[00:15:12] and didn't work and didn't exercise at all or do anything so let's do I mean this is good
[00:15:24] enough for for what we're doing now trying to avoid getting sucked into that so we can
[00:15:33] go ahead and use bonsai from here now
[00:15:42] So main can actually include bonsai-yt, and we can do some fun stuff with this.
[00:15:58] Where's the download one?
[00:16:06] I think we need a download function.
[00:16:09] Let's just add that really quick.
[00:16:12] um anyway we want to download this call this one download
[00:16:19] ouch there's like I have this weird thing on my elbow that causes a problem if I hit it just right
[00:16:29] yeah I can't just from sitting for my entire life
[00:16:35] Let's see here.
[00:16:44] Let's go do the download.
[00:16:52] So download what?
[00:17:05] Oh, I didn't add it.
[00:17:35] I didn't add the the um I didn't add the command to list the command list so
[00:17:47] it's there it's just not being joined here we go
[00:17:51] I still didn't do anything
[00:18:05] we didn't mark bonsai as being upgraded so it didn't go get a new bonsai
[00:18:17] maybe it's been getting white
[00:18:21] oh look
[00:18:21] wait maybe it's doing the old bonsai
[00:18:28] it is
[00:18:31] it is doing the old bonsai
[00:18:35] because I forgot to jump to, I bumped the version and it changed Bonsai.wood.
[00:18:40] Why isn't it going there? There we go.
[00:18:43] Um, I need to make this auto build, but for now this is good.
[00:18:49] Version
[00:18:51] verse
[00:18:53] version of since you see
[00:18:57] um
[00:19:04] just for fun I didn't I didn't bump the version why not we have a command for bumping versions
[00:19:21] a command I cannot remember it uh yeah uh system string text template unicode
[00:19:45] and get wrap dash uh
[00:19:47] what was a test version
[00:19:54] kimono that's what it is kimono is the tool that does all the the incrementing and stuff
[00:20:01] yeah kimono
[00:20:04] uh
[00:20:12] tag there's all the kimono tags
[00:20:16] tag bump there and i don't even know what it did but it definitely bumped the tag
[00:20:25] that's what we wrote for this um chite wrote that
[00:20:32] i'm gonna attack bump i don't even know what changed
[00:20:36] did it commit that did it bump and commit it i think it did
[00:20:44] nope it didn't oh no no it just bumped the tag it bumped the tag so that it'll pull a new one
[00:20:56] now yeah i forgot that's like a that's like a github thing like what was i looking for god it's
[00:21:01] It's like I've never coded Go before.
[00:21:03] You know how long expenses I've coded Go?
[00:21:05] I haven't coded Go in...
[00:21:08] I've been coding Perl and Python and Bash and YAML.
[00:21:11] I think the last time I coded Go was...
[00:21:18] When was it?
[00:21:19] It had to have been June of last year.
[00:21:25] So it's almost been a half a year or so.
[00:21:29] Yeah.
[00:21:31] Oh, right, look at that.
[00:21:34] Get the...
[00:21:37] All right, I think if I do a build now...
[00:21:44] No, if I do a go get, and I go get the new stuff.
[00:21:49] Yeah, and I get the new Banzai.
[00:21:53] It didn't!
[00:21:54] Look at Banzai.
[00:21:57] What?
[00:22:01] I have totally forgotten
[00:22:08] how to code and go
[00:22:09] it's like
[00:22:14] one of my favorite languages
[00:22:15] it's giving Bonsai
[00:22:17] 56.6
[00:22:19] um
[00:22:23] why
[00:22:29] what am I doing wrong
[00:22:31] I need a go coder in here to help me out
[00:22:34] so
[00:22:35] it's getting buzz I would
[00:22:37] but it's
[00:22:42] it didn't
[00:22:43] I guess
[00:22:44] oh I know why
[00:22:46] because of the go work
[00:22:48] yeah that's why
[00:22:50] go work is pulling up
[00:22:52] yeah that's fine
[00:22:53] yeah we gotta turn go work off
[00:22:56] um
[00:22:57] I'm going to tidy to our work, work, uh, off.
[00:23:05] What's your value doing?
[00:23:08] Rewriting Bash and GoLang, yeah.
[00:23:11] I'm rewriting this clip that all.
[00:23:15] So this is a, it's all out there.
[00:23:19] You can go look it up.
[00:23:20] It's under my Artifics Rob slash clip.
[00:23:22] You can go look at the two port to GoLang branch.
[00:23:27] so yeah it's like it's my my quick and dirty uh
[00:23:31] streaming clips downloader and player
[00:23:36] so yeah
[00:23:40] i need to turn that one up
[00:23:54] get on with it
[00:24:02] so this is like a one-stop shopping clips tool it downloads clips everything yeah so
[00:24:18] yeah but it was written in in in bash and if you look at it you can see it definitely needs to be
[00:24:25] upgraded
[00:24:27] go run download something okay there that's what i wanted that's what i wanted because
[00:24:47] yeah i can't see bonsai because it doesn't doesn't have a go get tattoo
[00:24:50] it's still not getting it though i i'm missing something really basic
[00:25:00] i am this is like go 101 and i'm not doing right because i haven't coded in go for a while
[00:25:07] so we have the imports up here it's driving bonsai it's not grabbing the latest bonsai
[00:25:12] And I tagged Banzai, I incremented the tag.
[00:25:15] I wonder if it's because I didn't increment the tags.
[00:25:20] I wonder if that's it.
[00:25:22] Kimono is supposed to do the tags automatically.
[00:25:27] So, yeah, I'm up to 5.7.
[00:25:32] I might have to actually delete.
[00:25:37] Then you can get out some...
[00:25:42] Yeah, it should have Banzai, but it doesn't have version 5, I'm thinking.
[00:25:47] No, it has 5.60.
[00:25:49] So if I go mod tidy, go, what is it?
[00:25:58] Go, let's go get.
[00:26:01] Why isn't it getting it?
[00:26:03] Did I not push the tag?
[00:26:12] let's go see gh repo view on the web so here we have
[00:26:21] let's go see what the tags are in the release
[00:26:28] i mean i don't need to make it a release i can just go look at the tags
[00:26:32] where's tags
[00:26:36] project section discussion pull request issues
[00:26:42] all right here we go view all branches tag
[00:26:47] vars v
[00:26:51] i i'm thinking the tag didn't get pushed that's what i think happened
[00:26:58] nope it didn't so kimono tags it but it doesn't push the tags
[00:27:04] i think the latest version of kimono there's a new version of kimono that actually pushes the tags
[00:27:10] So let's keep push tags, I think.
[00:27:17] Yeah, 56.7.
[00:27:23] Yeah, now if I refresh this, it should have the tags.
[00:27:39] If it is 27, yep.
[00:27:41] Now, if I go get, it should do the right thing.
[00:27:44] And go update that one.
[00:27:48] Hey, Greg.
[00:27:52] I'm in Utah, but I'm probably moving back to North Carolina.
[00:27:57] Well, I am moving back.
[00:27:59] I've already decided that.
[00:28:01] I'll be a little bit closer by you, unless you moved.
[00:28:09] yeah you gotta come over Carolina go to the club with me it'll be fun I think
[00:28:16] you'd like it I think you would I think you'd really like it so all right I'll
[00:28:30] try to run again wait what it did it but it didn't do it
[00:28:39] Would download, it says.
[00:28:41] That's what we wanted.
[00:28:42] The bubble.
[00:28:44] My parents moved.
[00:28:47] Oh, yeah.
[00:28:49] No, we should tell the meetup in Charlotte.
[00:28:53] Anytime you're anywhere close to Charlotte, you have to let me know.
[00:28:55] But I'm not going to be there until September.
[00:28:56] I'm going back to visit in July if you wanted to coordinate a meetup.
[00:29:02] That would be fun.
[00:29:04] But, yeah.
[00:29:09] you know I just found out my raise and my bonus today so
[00:29:18] I'm like thinking about what I'm going to do July already
[00:29:23] what I'm doing is I'm going to save the money and move because I got to pay like three grand
[00:29:28] or something even if you get a trailer anyway so this is a live stream everybody in case you're
[00:29:38] wondering so random things happen on the live streams that don't happen elsewhere you get you
[00:29:45] know people come across my videos like on youtube and they're like that's why i make sure to make
[00:29:51] it all into the live category so yeah we'll have to definitely do that yeah there's not that many
[00:29:58] people in here today this is kind of cool no you're not distracting i need the destruction
[00:30:03] i'm just chilling i'm just shooting this shit at the end of the day no kidding i i have no agenda
[00:30:10] i'm just like i i am i am kind of normally i'd be doing yoga right now i'd be going to do yoga and
[00:30:18] i'm not because i'm still sick kind of so trying to get a few things done
[00:30:22] all righty what is next however my friends my friends i'm not sitting very good am i
[00:30:32] It's...I should probably sit better.
[00:30:35] All right, how's that?
[00:30:37] Yeah.
[00:30:49] I don't know.
[00:30:53] Let's see what we're going to do now.
[00:31:01] yes let's do well we got everything we need now now we need to actually do the download so
[00:31:06] so we can actually get into it let's get on with it so yeah it's 10 o'clock back east right
[00:31:15] it's pretty late for everybody back there on a random tuesday monday it's monday it felt like
[00:31:22] Tuesday. All right, so main.go here we got we're going to do a clip clip has these sub commands,
[00:31:33] and then we're going to do bonsai. We need to edit the file. We need the data file. Okay,
[00:31:42] so first things first, we need to make some Monday Mondays. We need to decide what
[00:31:49] this is weird
[00:31:51] I look like a munchkin or something
[00:31:53] I don't know
[00:31:55] I don't look like
[00:31:57] I don't look human
[00:31:58] I look at your head
[00:32:00] maybe I should do that
[00:32:00] maybe I should just do this
[00:32:02] maybe I should do this right here
[00:32:04] and just have a big old head
[00:32:07] how's that?
[00:32:09] is that better?
[00:32:10] it's like a skin
[00:32:13] big bald head
[00:32:16] all right wait wait wait wait there we go oh no that's not we don't want that
[00:32:24] that's that's only fans content
[00:32:26] i don't know what i'm doing
[00:32:34] yeah but this all right that's probably good
[00:32:40] are you even higher yeah probably fine
[00:32:46] um what to do what to do okay so i don't know which one to do first i think the first thing
[00:32:57] we need to do is we need to organize the data file okay so the data file currently is this mess
[00:33:03] and we don't want the mess anymore we want it to be structured data so um we want this to be
[00:33:14] let's actually create a sample let's do data.yaml
[00:33:21] and we'll make a yaml file we decided yaml because we want to be able to update the seconds
[00:33:32] the number of files
[00:33:36] is not going to require a database or something.
[00:33:41] So I think a single text file is still going to be fine.
[00:33:45] People will get a lot of clips at some point.
[00:33:47] So yeah, I think this is fine.
[00:33:52] So we'll start with the YAML file.
[00:33:55] And Greg, speaking of YAML,
[00:33:57] Greg knows the inventor of YAML,
[00:34:01] Totem Linux. Um, so let's see here. Uh,
[00:34:08] we, we want the, the ID,
[00:34:14] um, let's, let's take an entry from data and like translate it.
[00:34:21] It doesn't matter which one,
[00:34:24] something is weird going on with my wrist. This wrist,
[00:34:30] i heard it doing yoga somehow as it come back do not know what's going on there
[00:34:35] i wanted to start working again old old guy problems all right id okay name
[00:34:46] id
[00:34:50] and what
[00:35:00] the name id clap cap
[00:35:06] id is this thing here well let's do the next thing so the next thing is the volume
[00:35:16] uh and then we have the id
[00:35:30] then we have that the um actually we don't care about the type of video we just want that video
[00:35:41] that's referenced and the type might actually change over time that's been a problem for me
[00:35:47] I actually want to go run it and they change the default the types and that would get greater
[00:35:53] problems so I'm not going to save that at all I'm going to say the first is to start
[00:35:57] and then duration
[00:36:03] we don't want to type duration every time
[00:36:11] how long how about that
[00:36:20] now we could actually make this nice and pretty
[00:36:26] because it's yaml
[00:36:29] so you know structured data is problematic in that it re it's easy to read and manage
[00:36:39] but it's a kind of a waste of space i'm going to have to have one of these entries
[00:36:45] for every single line another thing about it too is that it doesn't import easily
[00:36:56] into a text, a database, because it's not delimited data.
[00:37:05] Now, if I know the field lengths, we could do this in a better way, more efficient way.
[00:37:15] And actually, other things could probably read it.
[00:37:21] The difference is that if I don't do it in this method,
[00:37:29] there are tools to manipulate structured data
[00:37:34] that allow you to edit the values in place for a specific thing
[00:37:40] like using your database, even though it's a flat file.
[00:37:42] If you use your own tab-delimited or space-delimited file format,
[00:37:50] You can't do that.
[00:37:51] You'd have to write your own code to go find that line and change the value.
[00:37:56] And then rewrite the file.
[00:37:59] So the real question is, is there any anticipated need to change these values programmatically?
[00:38:11] Like, let's say that we're doing a clip and we wanted to do something to that clip, right?
[00:38:16] we wanted to to increase it by by one second or decrease it by one second right now i could
[00:38:23] potentially see a command where we would do that right we would say we'd say you know like take off
[00:38:29] from the duration like two seconds or something and then it or half a second and just keep running
[00:38:34] it so you get to the right to the beginning and that would be a lot easier to adjust like one of
[00:38:40] the hardest parts when when dealing with clips like this is you have to really you make a tiny
[00:38:46] little change and then you rerun it make a change and rerun it if we could combine those two things
[00:38:51] together into a single command um that that would make adding new clips a lot easier but that means
[00:38:59] programmatically changing that value as opposed to doing it by hand now the reason that i chose
[00:39:05] to do this by hand i mean to do the yaml was because i anticipated being able to edit everything
[00:39:12] by hand. So then it becomes, the next question becomes, do we want to do JSON, which has the
[00:39:21] redundancy of like the key value pairs? Or do we, you know, we could do that and have it be
[00:39:28] relatively quick to parse because, you know, there's nothing fancy in there. We'd have to
[00:39:36] just make single letter keys. But the key value pairs is kind of a waste at that point.
[00:39:42] because the truth is we just need we just need you know the fields there's only there's a finite
[00:39:46] number it's basically a database table and we can you know we can continue to add on to the table
[00:39:53] by adding new fields to the end of it um and giving them specific meaning the problem there
[00:39:59] is that in order to change a line we would have to rewrite the entire file having changed that one
[00:40:07] line and we have to write that code now that code isn't hard to write i imagine it's been already
[00:40:13] written in fact i could probably ask chloe to write it for me really quickly and say hey write
[00:40:18] me the code that changes this value on this file uh through by iterating through it and i bet she
[00:40:23] should do it like immediately so why am i even bothering talking about this yeah this is a no
[00:40:29] brainer so so that means the first field is clap so we're gonna we're gonna make this thing first
[00:40:36] of all we're going to give it we're inventing our own format here and the format is um actually i'm
[00:40:44] not going to allow comments i'm not going to because they're going to slow down so it's going
[00:40:48] to be space delimited um which is you know this is just in unix people have been doing space
[00:40:54] limited config files forever um if i wanted to make it even faster i could i could say that
[00:41:00] there's only one space between each value um and hell i could you know write that parse algorithm
[00:41:06] myself really quickly so so we're gonna we're gonna do that um before we had the commas the
[00:41:14] thing because we just passed that entire line but now we can manufacture a line it's not too hard
[00:41:18] um so yeah i think i think that's going to be the way to go so uh let's say
[00:41:28] i'm going to tell chloe about it actually it's not yellow anymore uh move data the new data
[00:41:35] new data
[00:41:37] oh did i overwrite it i just did no i didn't
[00:41:44] move data yaml to data new how about that new data
[00:41:52] new data all right so uh i'm gonna send this to pbcopy
[00:41:58] hey copy
[00:42:02] uh-oh
[00:42:05] and i'm gonna tell chloe hey chloe um
[00:42:13] uh write me write a go function that um
[00:42:23] well we don't even have to do that we just do split we can just do expo we'd be done with it
[00:42:33] and we could we could make an enumeration that has the actual number
[00:42:43] yeah that gives the name so the code the code would read better because it would have a number
[00:42:51] it would have a it'd have an enumeration value instead of a number and then just make it equal
[00:42:57] an integer or make it a constant or something yeah I just use the number it's fine
[00:43:05] um
[00:43:13] yeah
[00:43:25] here I have a quick thing
[00:43:30] I'm going to make a convert function
[00:43:35] really quick
[00:43:37] sorry for the copying
[00:43:43] you like robot robotizers I mean
[00:44:13] Thank you.
[00:44:43] Thank you.
[00:45:13] Thank you.
[00:45:43] Thank you.
[00:46:13] Thank you.
[00:46:43] Thank you.
[00:47:13] all right i even started my laundry like a good boy
[00:47:34] oh monday fun day i did i started my laundry like a really like a good boy
[00:47:42] good boy robert i'm making some cacao you guys like cacao
[00:47:49] ah all right
[00:47:57] oh my god that's good perfect perfect what i needed
[00:48:04] alright so
[00:48:09] I'm sure all that message vanished
[00:48:14] I didn't get rid of it
[00:48:16] how you doing Trevor
[00:48:17] what did you write
[00:48:18] I didn't see
[00:48:21] it
[00:48:23] maybe YouTube did something to it
[00:48:29] I don't know do you guys have questions
[00:48:32] between code
[00:48:34] what are we writing well you know what i'm going to do i'm going to buy an ikea table when i move
[00:48:43] there again one of the ones that goes up and down i'm so glad we're going to be buying ikea again
[00:48:48] i didn't realize how much i missed not being buying ikea out here anyway what am i talking about
[00:48:54] we're talking about coding the new data thing so so so so what i'm going to do is
[00:49:03] article function that will convert a file full of lines like this
[00:49:16] data wait what
[00:49:23] what'd you write what's your message say it again was it a bad message
[00:49:32] Did you get auto-modded?
[00:50:02] new data
[00:50:05] wait
[00:50:14] it's just gotten from the office running on fumes
[00:50:25] damn yeah is it late for you
[00:50:32] yep 7 p.m oh really you're in california then
[00:50:44] yep
[00:50:49] thank you my chloe my great chloe god why why do people even learning how to code anymore it's so
[00:50:58] easy that's kind of a joke but not really what if i put this thing all the way down so it doesn't
[00:51:11] bother my arm anymore it's kind of a problem um yeah
[00:51:27] you're being censored for mentioning what are you are you uh are you are you talking about politics
[00:51:35] are you talking about coding and go
[00:51:38] if you're not talking about coding and go then that's probably the reason
[00:51:44] i have no no way to see that
[00:51:57] Uh, my message vanished.
[00:51:59] Rewriting what I'm going.
[00:52:02] Oh, hey, look.
[00:52:04] Predator is here.
[00:52:10] Predator, I didn't see your message earlier.
[00:52:14] Oh, I must, you know why?
[00:52:17] It's because I hadn't put it on yet.
[00:52:19] Yeah.
[00:52:20] Or is this the same one?
[00:52:25] You were being censored for mentioning, are you talking about Iran?
[00:52:29] Yeah, don't bring that up in my chat.
[00:52:34] I don't want to talk about that.
[00:52:38] Thank you very much, Lee.
[00:52:40] You know what?
[00:52:43] You guys are going to have to wait for just a second.
[00:52:44] I'm going to fix something on my chair.
[00:52:47] I'm going to fix something on my chair.
[00:52:48] Go listen to music or something for a second.
[00:52:50] I have a thing that I need to fix.
[00:52:54] i'm going to try something in my chair
[00:53:06] i then want to take the arms off here because it's pinches my arm
[00:53:17] all right wait give me a second talk amongst yourself but don't talk about
[00:53:24] politics for god's sake thank god do i have to do i have to thank you
[00:53:31] how many of these are there hopefully there's only more
[00:53:45] hopefully
[00:53:54] i really don't like this chair a kid got it i'm just reusing it because it's here but i really
[00:54:11] I really don't like it, yeah.
[00:54:13] Shit, my things are from Patagonia, yes.
[00:54:24] No.
[00:54:24] I wouldn't technologists have a good Patagonia mess.
[00:54:33] I mean, really?
[00:54:41] i'm just gonna throw these arms away i don't even care so yeah so there
[00:54:49] it's easier to sit in
[00:55:00] hell i don't like chairs anyway i would sit on the floor if i could maybe that's what i'll do
[00:55:11] I thought this was a go-go stream what the hell is happening I'll tell you what
[00:55:27] I am making adjustments live that's what's happening because I can
[00:55:34] there we go there we go quality
[00:55:48] yes yes queen
[00:56:18] Wait, wait!
[00:56:20] Headed down south of the land of the world,
[00:56:43] Felt my way to North Carolina, staring at the room, pray to God I see headlights.
[00:56:53] Middle coasting, yeah, picking me a bouquet of woodcloths, and I'm open for Raleigh, I
[00:57:07] can see my baby tonight.
[00:57:11] Rock me, mama, like a wagon wheel. I want to be mama, baby, wake up you. Hey, mama, rock me. I want to be mama, like a weekend. I want to be mama, like a southbound friend. Hey, mama, like a southbound friend. Hey, mama, like a southbound friend.
[00:57:41] oh my lord
[00:57:54] bless his heart
[00:58:07] you see that that instagram of me driving out past lake norman
[00:58:24] remember taking that picture i remember taking that picture and thinking i'm coming back here one day
[00:58:30] i was so sad leaving the lake i was riding past this lake at sunset
[00:58:37] and i was so freaking sad i was like no it's time for me to move on
[00:58:53] i'm going back to the lake i'm going back to the lake and i'm taking my paddle board
[00:58:58] i'm gonna get there i'm gonna buy an elevated table and i'm gonna buy a paddle board
[00:59:04] like the first week because it'll be september i'll still be able to paddling
[00:59:10] yeah i'm gonna take greg paddleboard greg bring your swimsuit
[00:59:23] I'm going to get Bellum out there.
[00:59:25] I'm going to get Bellum out there on the lake.
[00:59:27] Battlemory.
[00:59:29] Hell, maybe I'll even go to the meetup I started.
[00:59:35] I started this, the first stand-up Battlemory meetup in North Carolina.
[00:59:42] And then I never, I let it go.
[00:59:45] I still own the domain name.
[00:59:47] If they never run ahead, they'd be like, out of luck.
[00:59:53] We thought the main name would go away.
[00:59:54] Nobody has any way to manage it except for me.
[00:59:56] Almost done.
[01:00:05] Oh.
[01:00:10] Come on.
[01:00:12] Not being difficult, chair.
[01:00:16] I have concluded that I do not like armrest.
[01:00:23] never have they never have liked them
[01:00:27] yeah why isn't that wrist so fucked up it's not carpal tunnel
[01:00:34] his right wrist is really messed up the left wrist
[01:00:53] pretty acute
[01:01:03] at this point
[01:01:06] oh god my cocoa is all cold
[01:01:08] my cocoa is cold
[01:01:10] oh
[01:01:11] alright I'm back
[01:01:13] no one was using it once beforehand
[01:01:19] did you know Twitch hates piping
[01:01:22] other chats to this chat they cry about it's a big chain and I know they did
[01:01:29] write about it but what are they gonna do they say they always say that it like
[01:01:37] distracts from the user experiences bullshit bullshit yeah of course hmm yeah
[01:01:52] yeah but i didn't know that i'm reading through the chat messages here
[01:02:00] now that i'm up here sitting here happy as can be wondering why my wrist is hurting me so badly
[01:02:10] do not know why
[01:02:12] proper use of an llm huh the llm is doing it
[01:02:19] uh just focus on go yeah
[01:02:22] i don't i i was just assuming
[01:02:26] oh you put a i like the letter a i i didn't realize it was at i that's what you were saying
[01:02:34] the whole time i am just now figuring that out
[01:02:38] what's the discussion about balancing work live yeah
[01:02:44] well if you're if you're trying to meet your needs actually i want to make a video about
[01:02:52] mav's love's needs i made one and it's too personal so i had to leave it off
[01:02:57] yeah
[01:03:00] where the specs keep changing oh my god that would be a great one yeah
[01:03:07] having to spell agile
[01:03:10] y'all are funny
[01:03:13] but you got the point
[01:03:16] yeah I maybe prefer the term
[01:03:17] fluid face to face
[01:03:19] define feature but an issue game
[01:03:23] alright so
[01:03:24] now what are we doing
[01:03:26] what am I doing
[01:03:28] I actually think I might have
[01:03:30] triggered
[01:03:31] something in my wrist
[01:03:33] I did a really intense
[01:03:35] uh crow pose like a month ago and it really has never recovered from that
[01:03:44] i gotta tell you you need your wrist for lots of stuff you do you really need them so
[01:03:51] i might have to wear something on it to fix it
[01:03:57] Unless I use mine all the time.
[01:04:03] Alright, so
[01:04:05] as well as I would
[01:04:08] is, okay, we're going to write
[01:04:10] a convert command.
[01:04:12] Convert.
[01:04:18] And it's going to take
[01:04:21] an argument.
[01:04:28] and we're gonna we're gonna go into the uh i guess we could put it in the package
[01:04:33] yeah let's do that package clip let's write the convert down here
[01:04:41] uh we already have a convert function so there she blows converts i don't need this
[01:04:55] converts the reader to the writer don't care where the code goes um
[01:04:59] it's the kind of thing a i can fix later if i want i really love ai for like reorganizing
[01:05:07] codes was more readable great for that uh
[01:05:21] yeah we need to do this though on this so it needs to be
[01:05:24] it's not just webm we need we need it to be
[01:05:28] uh just trim suffix take more than one
[01:05:35] i don't remember how do you read the help i can't remember my vim is out of practice man
[01:05:46] i so much of this stuff is out of practice
[01:05:51] um how do I look look up the help of the function under the cursor in them my fingers used to know
[01:06:07] and I can't remember this this boost is going to be good for me too every time I do it it refreshes
[01:06:11] my knowledge of basic stuff okay of course it is yeah since I saw it I knew it um trim suffix
[01:06:19] returns s stop running trying something okay good so we have to do it all after the mp mp4
[01:06:26] and we have to do mqv that should do it let's actually um let's run a test on the on that
[01:06:39] write a test case for it uh right um
[01:06:44] write a unit tests uh for the convert function
[01:06:51] i do not write code unless i have to now
[01:06:56] um no
[01:07:09] Let's make it an example test because that turns into docs.
[01:07:17] There we go.
[01:07:18] Good girl.
[01:07:20] Yep, that's exactly what I wanted.
[01:07:24] Didn't have to write a single line.
[01:07:25] You know, typing is a real big limiter.
[01:07:30] No matter how fast your typing skills are, it is a serious limiter when it comes to coding.
[01:07:38] And, you know, it's worth mentioning, you know, all these people that are, like, you know, really kick-ass typists, and they, like, make a big deal about being fast, and none of that matters anymore.
[01:07:52] Like, at all.
[01:07:54] So, vids equals blah, rostering, literal, terminated.
[01:07:59] Unmarsal text.
[01:08:01] Wait, what?
[01:08:02] I must have been writing something.
[01:08:08] let's delete that one please clap okay undefined convert now we want it to be um
[01:08:17] uh clipconvert yeah go test please clap did not produce the proper output
[01:08:35] um
[01:08:37] well that's interesting
[01:08:43] paid wait vpkg clip clip.go
[01:08:57] convert where's convert
[01:09:02] videos convert we did that uh convert skin text to scanner text
[01:09:09] wait what oh yeah field sequels line splits parts two
[01:09:20] okay and then id goes trim seconds suffix meta zero why does it say meta zero all right uh yeah
[01:09:32] let's try something else let's try this oops
[01:09:39] uh go test pkg
[01:09:49] mm-hmm okay that passed so
[01:09:54] i mean what are all the suffixes that we have
[01:10:00] we have to look at them all we have a webm we have uh mkb and mp4 that's the three uh
[01:10:13] change converts to trim mp4 and mkv as well
[01:10:22] and that'll be that
[01:10:26] that's exactly what i did it's exactly what i did
[01:10:35] so copied
[01:10:42] she we're on the same page apparently
[01:10:46] clip.go convert daf not dtf although dtf
[01:10:58] uh-huh do another test
[01:11:07] huzzah we are passing now so i don't know why i must have typed something wrong
[01:11:14] uh get status so um what do we want to add here we want to add
[01:11:22] um
[01:11:25] okay now we need to do it for an entire file we need to make a a function that does align an
[01:11:36] entire well i wonder if it does this whole string already let's go look gtf-h
[01:11:42] that needs to be on my t-shirt
[01:11:46] oh or that's a linux con
[01:11:51] that is a great idea for a t-shirt there's a big letters dcf-h
[01:12:06] oh god that's great that is fantastic that's a great idea um yeah
[01:12:12] convert reader writer new scanner scan
[01:12:19] line for line and blah
[01:12:23] wait are we scanning all the lines oh it does it does it it does all the lines
[01:12:35] sheesh sheesh convert from the reader to the writer yeah
[01:12:42] censored
[01:12:45] right um okay so
[01:12:50] what are we doing here we're gonna do
[01:13:02] um all right so we have the function for convert we need to actually call it
[01:13:09] from the main program so that it actually does a conversion
[01:13:13] and then we can put it at a file and it will take the file and then it will convert it
[01:13:19] and it'll output to a new file like oh right okay so so we need to make the i don't know
[01:13:27] bonsai i've got to relearn it i wrote it i gotta relearn it um we need to say
[01:13:34] what do we need to say
[01:13:39] we need to say a name an alias and ops
[01:13:45] uh work down the command itself and it no we don't need an it we don't need we need do yeah
[01:13:57] we need to do, and the first argument should be,
[01:14:04] you know, we should just take, we should just read standard input.
[01:14:12] Read standard input, or the first file, or the first element is the file.
[01:14:27] all right
[01:14:29] okay just a second so
[01:14:38] all right I'm gonna have her help me again this is awesome uh write a function that
[01:14:55] takes variable arguments
[01:15:00] and if there is one assume it is a file path name and open it and pass it through
[01:15:16] the convert function
[01:15:18] and then read all the
[01:15:26] and then output
[01:15:29] the
[01:15:33] the converted
[01:15:38] data to stud out
[01:15:42] If no argument is passed, read from stud in instead.
[01:15:56] If there is any error return it as the only return value otherwise return nil.
[01:16:26] uh I read her I link opens up the I reader in case one open case you defer to the close
[01:16:33] uh expected one or expected almost one argument
[01:16:38] return they'll convert set out error
[01:16:43] oh and it passed that out oh my god this is so brilliant I wouldn't have got that I wouldn't
[01:16:51] that that's that's good she's super smart yep so she she just passed that out as the output as the
[01:17:01] output thing i mean that makes so much sense to me seeing it but yeah so now we can just do this
[01:17:06] we can say args
[01:17:21] a command is what we want we want to exit command all right so
[01:17:28] we want to get rid of that we get rid of this we're going to change this to do
[01:17:35] we're going to change this underscores this we don't care about the command at all
[01:17:41] that's just a convention and then we're going to run all these cases in close off
[01:17:50] if Eric will return nil uh-huh okay so
[01:17:56] oh we have to put a comma after this
[01:18:00] yep yep um oh wait wait wait do equals func it's an anonymous function forgot unexpected equals in
[01:18:17] in composite literal oh dark derp god i'm dumb okay tonight here we go it's a composite function
[01:18:26] we can indent this if we want
[01:18:29] makes it easier to read
[01:18:32] we're still getting we're still getting errors for some reason otherwise it would be oh i know what
[01:18:44] yep i mean a comma it'll reformat everything now so should anyway
[01:18:49] no not that one uh this one there that's what we need it converts and this is now clip convert
[01:19:01] yeah you see how it reformatted everything you know how nice that is that right
[01:19:06] super nice if you ask me
[01:19:13] do function undefined cmd oh what was i cmd
[01:19:23] what do we got so we got os i thought we could open the arg we can actually say that
[01:19:32] one max is arg it's a max of one unknown field max i don't remember if you'll look it up
[01:19:43] It tells it that I have a maximum number of arguments.
[01:19:46] Usage short, long, version of function, min args.
[01:19:51] Okay, it's max args.
[01:19:53] That's what I want.
[01:19:55] Max args one.
[01:20:00] And it gets rid of this need for that.
[01:20:03] All right, so.
[01:20:13] switch the length of args of zero to one make it stud in otherwise make it this defer the close
[01:20:21] do the conversion i think we're done i think the convert function is done
[01:20:25] and that's going to save us a lot of time so so there um we could do go install i guess
[01:20:35] and then we could do oh god which clip i think i just took over the clip command i did
[01:20:43] convert yeah we can do a convert right now so let's do convert
[01:20:54] uh and it's going to wait for a sudden yeah you need to convert data boom you see what it did
[01:21:02] damn that was fast holy cow holy cow that was insanely fast i mean it's just a single
[01:21:13] x files so why wouldn't it be but um yeah so we're gonna convert data and write it out to new data
[01:21:27] sheesh it took me like what five minutes to do all that so much faster as a goder
[01:21:35] with ai it's crazy you know why because of all the typing i would still be typing man
[01:21:42] i would i would still be typing all right so now what we need um
[01:21:50] we need to write another function that will change the we need to write a bunch of other
[01:22:00] functions here we need a function that will increase the length and all that we can add
[01:22:03] I can add those later actually, git status, git add.git commit m add convert function.
[01:22:21] It's all going to get squashed, so that's fine, git status, it's almost not fun to watch
[01:22:31] people coding anymore because i noticed that i was on twitch the other day and i was like
[01:22:37] watching everybody and it was like okay who's using their ai most effectively
[01:22:40] that that's all it is and i mean that's the job now so you know i actually have my manager to tell
[01:22:50] me to use ai today to uh chachapi specifically to and she which is i totally agree with her
[01:22:57] um but i've forgotten to think of it to um ask a sensitive question to uh my workspace about
[01:23:07] some code that was poorly written in the past and needs to be updated in order to get
[01:23:14] to get on to the next level even though a lot of people don't think it does need that
[01:23:18] and i don't know i was just it was just really interesting to me
[01:23:24] uh you know that we would that we would go to that to that place
[01:23:28] yeah anyway all right so back to work here
[01:23:35] um what else are we gonna do we're gonna do
[01:23:41] so now we have the new data in the new format i actually don't even need the old data
[01:23:47] to tell you the truth i don't need it anymore so i can blow it away it's all the server store and
[01:23:52] get anyway get status um so
[01:23:58] the thing is so cool about this is these commands are self-documenting
[01:24:04] yeah i i'm so proud of this so i can do uh i can do help uh convert oops convert help
[01:24:18] Open "help_lossish_bound_directory_lips."
[01:24:20] I need to give it a help command. I need to put documentation on it. Let me do that really quick.
[01:24:30] This is part of bonsai, and I just forgot. So let's convert right here. Okay,
[01:24:38] so then we can say description. I think it's description.
[01:24:48] i don't remember i gotta go look it's um short uh short description and
[01:24:59] it will automatically make usage if you don't do a usage so
[01:25:05] um do i have help here i don't
[01:25:14] yeah undefined help oh i need that's right i have to import the help module
[01:25:19] yep
[01:25:22] um damn it
[01:25:27] i forgot how to import the help module into bonsai
[01:25:40] i forgot i cannot believe i forgot i'm so embarrassed it's my own code
[01:25:44] i'm going to look at these commands these are my sample commands down here kimono is a good one
[01:25:52] uh there it is bonsai commands help
[01:25:58] that's why i did it wrong okay so
[01:26:02] if you have the help command it'll put it into everything
[01:26:08] but you have to explicitly add it so it doesn't bulk up your stuff um help hit me hit me
[01:26:18] bonsai
[01:26:23] help why doesn't it want it
[01:26:28] oh it's helped out cmd
[01:26:35] there we go no we don't want that we want bonsai help
[01:26:41] no required module provision because we have to go get it go get that she
[01:26:51] okay downloading glamour yeah we're bringing a lot of stuff in because of help
[01:27:02] yeah but it's super pretty yeah oh everything has been upgraded recently
[01:27:13] all right knows the job how about there's a clip
[01:27:18] i don't let me clip help oh wait we have to rebuild it go install
[01:27:30] uh wait what
[01:27:34] i just got it oh maybe i just did update that only updates the existing ones
[01:27:40] it doesn't add new ones that's right
[01:27:44] yeah yeah go install
[01:27:49] um now what now we wait clip help
[01:28:00] Tab tab. It should be there. Help is there. Help. There's my help. Look how pretty. Yay. Okay.
[01:28:06] And you see how it doesn't have help or anything else because all the other things are like not there.
[01:28:14] So we're going to do convert. Now this is funny. Why is convert purple?
[01:28:30] I am curious to know...
[01:28:36] main.go.maxargs1.short=convert-file-sudden-of-old-data-to-new.
[01:29:00] okay build go install which is faster than running python it's crazy
[01:29:09] and yep so then current files to send it to old data you know what it is
[01:29:18] it it's the glamour is doing it wrong glamour is coloring it wrong
[01:29:24] for some reason i don't know why
[01:29:30] Yeah, it's passing the whole thing through Glamour.
[01:29:32] It's fine, though.
[01:29:40] Yep, yepers.
[01:29:45] And then...
[01:29:47] Actually, if we do, I think if we do this...
[01:29:56] No, it doesn't have help.
[01:30:00] and it only takes a single argument so
[01:30:04] we would have to actually i think
[01:30:11] i think i think oh this is a good test actually something i want to do i think if i give it an
[01:30:21] argument i can give it a command and if it if it doesn't have the command it'll fall through
[01:30:26] i'm pretty sure it'll fall through if it doesn't have the help command so
[01:30:31] let's try
[01:30:36] yep there you go that worked but okay well i did it let's make sure it still works so if i do data
[01:30:46] oh wow it's not completing oh we need a file completer you see how i didn't complete there
[01:30:53] that is because we do our own completion in bonsai which is kick ass by the way
[01:31:00] yeah we need to give it a file completer so now kimono uh needs a file completer
[01:31:17] comp commands here's the commands define default oh yeah it tells you the default
[01:31:24] if you wanted to have a default you can set that um comp commands okay so the completer is comp
[01:31:32] commands but we want to have a file system completer so what I remember so we have comp
[01:31:42] we want comp
[01:31:44] I mean whatever you want
[01:31:52] I think
[01:31:53] comp complete
[01:31:57] comp completers
[01:31:59] this is like individual ones
[01:32:01] wait what
[01:32:03] oh right
[01:32:09] I forgot he added all those
[01:32:10] wait oh those aren't supposed to be there those are leftovers
[01:32:20] yeah we gotta we gotta this is this is yeah
[01:32:25] i didn't i didn't get him moved
[01:32:30] yep so
[01:32:34] So, Filder, that's what we need.
[01:32:38] We need the Filder Completer.
[01:32:41] We have the Completer's Git and Completer's EMV.
[01:32:46] Completer examples, we have Completer Filder.
[01:32:49] That's what we want, Completer Filder.
[01:32:51] Yep.
[01:32:55] So, yeah, we need to do comp equals...
[01:33:04] comp equals wilder.comp
[01:33:09] pretty sure that's what we want
[01:33:12] let me see
[01:33:16] completers
[01:33:19] come on Robert
[01:33:23] I don't know why we had the higher ones
[01:33:28] wilder
[01:33:34] BonsaiFilderGasFilderComplete I need to look at the example.
[01:33:49] So compFilder.complete Wait what?
[01:33:58] Oh, it's been registered with the bonsai completer, so I just have to do compFilder.
[01:34:03] yay good on me oh i'm so happy
[01:34:08] yep now i should pull it in yep comp folder all right why did i do that because now when i
[01:34:23] when i do clip tab tab it will complete and then if i do convert tab tab it will list
[01:34:31] to all the files in the directory because we wrote that completer.
[01:34:35] God, Bonsai is so cool.
[01:34:37] I don't know why I'm not using it for so many other things.
[01:34:40] I got to get what I and like work on it again.
[01:34:43] This is what got me last time.
[01:34:44] This is how I put on 20 pounds as I sat there and just kept working on Bonsai.
[01:34:49] I love it so much.
[01:34:51] It's so great for making quick and dirty code.
[01:34:54] Clip converts tab tab and I can just put data tab and it'll convert the data.
[01:35:01] at least it should have converted the data it looks like it did not though I wonder why not
[01:35:06] why didn't it process it
[01:35:13] because it was because I did the other one already it didn't fall through and do do
[01:35:19] yeah if I do data it'll do it oh because there's nothing to convert
[01:35:31] oh that's interesting wait wait wait wait wait we just converted all the data already
[01:35:37] so it there was nothing to convert wow
[01:35:43] we need to change it so that if there's nothing to convert it just prints it out
[01:35:49] no matter what yeah that has to change
[01:35:55] clip.co
[01:35:59] continue
[01:36:02] or scanner
[01:36:05] if line equals blank continue
[01:36:08] oh that's why
[01:36:10] it's because it's trying to split here
[01:36:13] and if it can't find the length of 3 it's like
[01:36:15] nope you're not the kind of thing for me to do
[01:36:17] if parts is less than 3
[01:36:26] If we split the parts here, then we're good.
[01:36:40] Then what?
[01:36:44] Continue.
[01:36:49] If it does any of these continues, we should...
[01:36:56] I think we should just print the line.
[01:37:00] Yep.
[01:37:11] Hi, no crash systems.
[01:37:21] How you doing?
[01:37:25] scanner I think we'll just do an f printf so yeah this is this this is a minor change so
[01:37:39] f printf
[01:37:42] it's actually not a printf even
[01:37:48] f println
[01:37:55] all right so
[01:37:59] um
[01:38:03] f pretty line line
[01:38:13] actually we could just do line every time a little redundant but who cares
[01:38:23] We want to, if the line doesn't match, we still want to print it because we only want to convert the lines that are not in compliance.
[01:38:31] Cannot use the line, variable strength type to IORiter.
[01:38:35] O-Rite-T, right-o.
[01:38:38] Does it squash the end of the line? I think it does.
[01:38:44] We're going to find out. That's what we're going to find out right now.
[01:38:48] I think it does. I think, I mean, does it chomp the line? Get rid of the thing.
[01:38:53] I think it does.
[01:38:56] Apparently, it could be good to install before I test it.
[01:39:02] Yeah, there we go.
[01:39:04] That's what I was expecting.
[01:39:06] That's perfect.
[01:39:09] Perfect.
[01:39:12] Convert is done.
[01:39:14] Get add dot, uh, get commit and help and output even if line, uh, isn't parsable.
[01:39:27] Uh, yeah, this is not not hard.
[01:39:33] Get push on that must throw cough.
[01:39:38] That format survive.
[01:39:41] What are you talking about?
[01:39:44] the spaces in between uh anyway so so that is kind of it let's let's do the
[01:39:58] next function what's the next function we need to work on we need to convert
[01:40:03] because I needed to get the file I actually the MK video oh right it was
[01:40:08] still around for a long time so Mike my original files were all that and then I
[01:40:12] was pulling down youtube files and it was it was wrong so that's actually one of the reasons we
[01:40:17] parsed the new format so it does not have a suffix so i had when i originally wrote the
[01:40:21] bash script it pulled down using youtube dl which doesn't exist it stopped existing like months ago
[01:40:27] and so i i hacked my bash script to use uh yt-dl python library and it grabs uh mp4 because it's
[01:40:37] like whatever the latest one was in youtube's actually convert everything up into mp4 these
[01:40:40] days it looks like and so the the second field had a dot web m web d or web m or mkb or something
[01:40:47] and it was like breaking everything it was breaking it was breaking mpb because it couldn't play it
[01:40:52] right it was downloading with the wrong name so i'm just i i rechanged the format so it's it's
[01:40:57] space limited and i've got the identifiers in there and then i can construct the urls however
[01:41:02] and then those identifiers can be used in the cache for when i when i download a youtube video
[01:41:07] cache. So that's where we are at.
[01:41:15] And I need to write some code that inflates a struct from each line.
[01:41:21] I think that would be good for that.
[01:41:26] I'm actually going to do that right now really quick on chat.
[01:41:29] dbt, write a function that inflates
[01:41:34] align one of those lines
[01:41:43] into
[01:41:45] name
[01:41:47] ID
[01:41:50] volume
[01:41:55] start
[01:41:59] and duration.
[01:42:00] Okay, so
[01:42:06] DLSS
[01:42:09] combined community codec pack
[01:42:11] that would get to the VLC player
[01:42:13] mqv support really that was a russian thing huh i did not know that
[01:42:20] uh play to blah blah there we go yep now i played the function first to find a struct
[01:42:31] yep she did she put them all in one piece of code i doubt it okay so i'm just gonna grab this real
[01:42:39] quick coding is so much I told you I don't like typing code I would rather write me like a novel
[01:42:47] or something so pkg clip and we're going to go set up the struct at the top and get rid of this stuff
[01:42:59] now we've got our clip and uh we need our inflate function
[01:43:09] uh which doesn't really need to be called inflate it could be called
[01:43:15] yeah we're I mean this is enough let's go use that okay so
[01:43:20] we're going to say text martial that's interesting okay so let's just do
[01:43:28] and play it, let's say
[01:43:31] what do I want to call it?
[01:43:37] And I don't mind exposing it.
[01:43:42] So
[01:43:42] you know what we could do?
[01:43:50] Holy shit, we could write in a
[01:43:52] Marshaller.
[01:43:57] yeah that's what we should do yes holy cow we should just make it an unmartialer
[01:44:06] you see how this is text marshaller for a video we just have to make a text marsh a marshaller
[01:44:19] for the clip type oh and then let go i love go it is so cool because you just make a type and
[01:44:27] say okay what's its representation in text and then you can have it go back and forth
[01:44:31] and and it'll do that instead of json so oh god this is so cool actually write a
[01:44:45] martial a text martial or write a text martial error and and unmartialer
[01:44:53] instead if she just like busts this out i cannot believe it
[01:45:01] yeah function martial text this is absolutely perfect this is exactly what i want
[01:45:13] and i didn't have to write a line i didn't have to write a single line yep so we're just going to
[01:45:20] write this and okay so is the name is the id yep exactly uh a marshal text clip uh
[01:45:38] yep all right now write the unit test code for that
[01:45:43] yeah okay uh wait let's see if it compiles
[01:45:50] yeah okay uh now write uh two example unit tests uh for the marshalling
[01:46:06] and unmarshalling
[01:46:08] uh okay pkg
[01:46:14] uh clip underscore test go to the bottom
[01:46:19] uh go routines oh yeah go over chains are so much better than async absolutely i cannot
[01:46:29] overstate how much simpler they are
[01:46:33] um yeah if you want a little more polish you can also add strings on personal yes
[01:46:43] we want that we definitely want that i forgot about that i normally write that in all my code
[01:46:49] where i do marshall it says when you print a clip it actually prints it so you can like debug and
[01:46:54] just print so freaking cool um yes sir yes sir uh function clip
[01:47:09] all righty so
[01:47:19] and eliminated the colons who did in javascripts
[01:47:23] javascript finally eliminated the semicolon i've never used them in the first place
[01:47:29] oh someone oh go yeah go just hasn't had the semicolon yeah it's got so many great things
[01:47:39] i'm not even yeah now write two examples okay here are two proper examples uh here are two
[01:47:45] property it's like which one do you like better uh please clap please clap they're the same
[01:47:52] and the unmarshall example
[01:47:55] it's the same example
[01:48:00] these appear nicely to go doc pecto
[01:48:04] uh i mean i guess i like this one better
[01:48:12] all right so we're going to add the marshall text example i love this that it does this
[01:48:17] yeah example marshall text
[01:48:23] and the reason you want to always use example test is to get free documentation out of it
[01:48:30] and people should never write tests with especially testify
[01:48:34] it's just it's unnecessary complexity and you're throwing away free documentation
[01:48:40] i made a big stink about this all the time but i just do clip dot clip uh
[01:48:52] clip clip stuttering a little bit but it's okay
[01:48:59] uh i mean we could have called it video i guess
[01:49:08] no it's a clip because it's a specific spot in the video
[01:49:11] yep let me go test pkg and it'll run our test for us yay now we know the tests are going to work
[01:49:20] because this is hey i wrote the code so that's super cool um the thing is so neat about this now
[01:49:29] is like you can just you think probably saw in the test already you can just print
[01:49:36] on marshal text for a string b uh actually add another for the string
[01:49:47] i just want to show you because this will be that's it and like this just it's this is a
[01:49:55] perfect example test because this shows how easy it is to marshal it all you have to do is print
[01:50:01] a clip if you print a clip type you get it automatically formatted in the line the way
[01:50:07] that it appears in a line so that is super awesome all right so get add get commit add
[01:50:22] add a clip type struct with marshalling
[01:50:27] is that a word with one git push all right so you're coding so bad i love ai
[01:50:37] i do i love it i haven't i mean i've coded some with it but not as not on fun projects you know
[01:50:43] i mean i did i did i did the overlay project twice and so i actually i've been using it a lot but
[01:50:49] i guess not on a go project i've done it on other projects so this is really fun for me main.go
[01:50:57] uh all right so what what did that do we converted the entire thing uh we have a new thing now and
[01:51:05] we can actually tell it that we want to do other stuff so ultimately we want to play them i i think
[01:51:12] the the next thing to do is to cache all of the uh files from youtube using uh the yt package so
[01:51:23] um this is going to be uh super interesting so because it already knows about the other package
[01:51:33] so i can say okay write a function that caches um to the uh okay let me think about this
[01:51:42] we need to read the environment variable uh I think it's clips right um
[01:51:51] oh whoops no we wanted uh clip hold we want to read video we want to have backward compatibility
[01:52:01] if someone's already been using this that's why we're doing the conversion everything
[01:52:04] um clip I think it's clip dir yeah okay
[01:52:10] let's see here and we have a pager built in and we don't need to open up the editor to edit the
[01:52:33] list anymore that's not required we would just we would just make a rename command at this point
[01:52:38] yeah because we're just using that file like a database so clip editor clip volume 50 minus 50
[01:52:47] um
[01:52:51] I'm just gonna I mean I'm gonna go out on a limb here
[01:52:57] uh write the equivalent
[01:53:03] the following and go
[01:53:08] I think it will interpret it as bash yep and it says get envy which is already a thing
[01:53:19] um
[01:53:20] yeah then use it like this
[01:53:25] once you get it home plus blah blah blah
[01:53:29] a full example is getting the function main
[01:53:36] okay so
[01:53:39] I don't think we can do that I think we have to do that in an init function
[01:53:45] you know I don't even know if we want to do that in an init function because
[01:53:55] I'm trying to decide if we should wait and do it at runtime so that the value can change
[01:54:20] between invocations.
[01:54:21] If we did a proper module, that's the way to do it.
[01:54:25] As opposed to doing it all at the top of the script, that should be scoped to the function itself so the functions can change values between invocations.
[01:54:35] So rather than making it global, we should actually pass that stuff potentially as implicit arguments.
[01:54:46] So like if something's not defined in the options, that should be there all the time.
[01:54:55] let's be print a lid clip data
[01:55:02] I mean the first thing we need to do is the first one we're going to need it for is caching
[01:55:14] so we have to figure that out
[01:55:18] So yeah, I'm trying to think.
[01:55:39] We want to cache all the values.
[01:55:41] That's the first thing we want to do.
[01:55:42] So--
[01:55:48] Okay, so write a go function that
[01:55:58] retico function that parses that uses the same way that parses an input of
[01:56:21] no I already know how to do this you just have to unmarish all a different struct
[01:56:28] yep I can write this for myself because it's in the package pkg clip.go we need to do this we
[01:56:39] need to make another type and it should be type clip type data is a an array of clips
[01:56:56] uh list of clips whatever you want to call it um
[01:57:00] yeah it's made an array is it clip references or clips clip
[01:57:07] clip we should probably make it clip references so we can change them
[01:57:12] yeah if it's not references it'll be a little hard
[01:57:24] um oh i don't need that because it's an array hello robert all right so or uh whatever list
[01:57:33] um the thing that's cool about that is i get mercilessly for free automatically
[01:57:39] uh okay so watch uh assuming
[01:57:51] Type data, clip, write an example unit test to read in a file or a set up, stud in.
[01:58:12] And return a rep to one.
[01:58:21] function load equals ioredator
[01:58:27] yep okay let's do that let's add load
[01:58:35] yep it's perfect
[01:58:40] load and then we need package example for your sound output uh please clap blah blah blah
[01:58:50] example load in your reader uh demonstrates again then we add another unit test
[01:58:55] and we'll add that here it reads the stream il reader nice and blah blah blah
[01:59:11] and outputs the value yep go test
[01:59:20] PKG, expected declaration, pound package, oopsie, oopsie daisy.
[01:59:25] How are you doing, Mark?
[01:59:32] Yeah, I've been on a lot lately because I'm sick.
[01:59:37] I have a sore hand.
[01:59:40] I can't really do yoga.
[01:59:41] It's kind of sucky.
[01:59:42] I hope I don't go out of shape because of it.
[01:59:44] It happens so many to so many people.
[01:59:50] get older they get an injury and they can't move anymore then they get out of shape it's really sad
[01:59:54] you could argue that that's why so many people end up dying they fall and they break their leg
[02:00:00] and then they're stuck in bed and the complications kill them you're on new drugs i we have to talk
[02:00:07] about that i want to get out new drugs too you're on the love drug
[02:00:18] uh yeah you really are
[02:00:20] yeah it's kind of gross
[02:00:25] uh misfunction body
[02:00:30] uh that reads the lights and commercials yes
[02:00:39] yeah give me the load give me that sounded bad
[02:00:46] as soon as it came out oh that's not even worse
[02:00:53] uh testing is undefined load
[02:00:59] i got your load right here
[02:01:04] oh my god this is so cringe robert
[02:01:13] all right here we go clip.load doctor tries antibiotics and steroids damn
[02:01:21] go test pkg whoa segfault that's not good evaluate address fuck you uh i-94
[02:01:43] and print lays the data oh there is no data there is only zool oh i can't play that right now because
[02:01:50] if my clip thing is broken i'm writing it this is how essential it is to my existence i live for all
[02:01:57] those clips all right this is the same reason i'm writing my own code because i want i want it so
[02:02:04] badly uh data clip dot load the length of data wait what we can't throw the error away
[02:02:15] claw chloe you bad girl you can't throw the errors away now i can have to write if error
[02:02:22] equals whatever i have to actually write code god damn it uh if error is not equal nil print the
[02:02:31] Fucking error if it's a print on error.
[02:02:37] All right.
[02:02:39] Here we go.
[02:02:40] All right.
[02:02:41] At least this way, I will see a better error or not.
[02:02:44] If I've ever had us.
[02:02:47] Panic.
[02:02:49] Clip test that part we got by 97.
[02:02:54] 97 is bad.
[02:02:57] Why can't it print data?
[02:03:01] Oh, I know.
[02:03:03] No, I don't know.
[02:03:05] I do not know.
[02:03:11] It's actually nil in Goia.
[02:03:16] Invalid clip text.
[02:03:19] Oh, there we go.
[02:03:20] We got what we wanted.
[02:03:25] That means we have invalid clip text in there somewhere.
[02:03:31] The data file's got a blank in there somewhere.
[02:03:39] Huh huh huh interesting.
[02:03:56] did we get any data back
[02:04:01] uh data I don't know we're about to see
[02:04:09] nope we got a nil
[02:04:19] what line is it though
[02:04:26] we need something better
[02:04:33] I can tell Chloe about it
[02:04:36] and she'll tell me what to do
[02:04:37] but I want to see if I can find it
[02:04:39] load
[02:04:42] data scan or any buffers
[02:04:43] chemical scan
[02:04:44] unmarshall
[02:04:45] return nil
[02:04:47] if you can't unmarshall it
[02:04:48] we could actually
[02:04:52] print a counter here
[02:04:54] and put that in the line error.
[02:04:58] Yeah, let's do that.
[02:05:00] Let's put a counter in there.
[02:05:01] Actually, I'm going to tell her to do it.
[02:05:06] Add a line counter to load.
[02:05:14] So the line number is output with the error message.
[02:05:24] i use ytdlp it's all in python that's why i rewrote it last night the piece that i needed
[02:05:29] because i wanted pure python my current bash script uses ytdlp yep but i don't need something
[02:05:39] that heavy and i don't want to use python i fucking hate python i don't use it unless i
[02:05:45] absolutely have to so and that's just my opinion i'm entitled to my opinion i don't
[02:05:54] have to justify it to anyone i'm sorry if i have offended you or anybody who likes python
[02:06:03] python was my girlfriend that split up with me and threw my shit in the street
[02:06:08] i use go bash or pearl
[02:06:14] go is a thousand times better than python because you get self-contained binaries that travel
[02:06:23] everywhere without a fucking python virtual environment you know how many times i've been
[02:06:28] burned by not having to write dependencies go is so much better and it's just as fast to write as
[02:06:37] python especially now with ai and it's easier to read than rust so why are you writing code in
[02:06:44] Python unless you're using Ansible. Seriously, ask yourself that. Every major application in the
[02:06:54] cloud data world was written in Go because it's fast to write, easy to read, and hella awesome
[02:07:00] because it was made by the creator of Unicode and Unix. All right, so you do what you do. You
[02:07:10] you i love you please don't be mad so anyway i love the ai has made language selection almost
[02:07:21] irrelevant lack of enums it has enums and why would you need any of them anyway
[02:07:28] they're like such a stupid little thing to not have to complain about
[02:07:33] given go routines green threads and all that alternative to that with anything async
[02:07:40] pearl in a while actually i should write my next thing in but i i made a whole video about using
[02:07:48] pearl if you want to go watch it yeah i just recently republished a bunch of my videos that
[02:07:53] were unpublished before on youtube if you're a pearl person i strongly i was going through all
[02:07:59] my um um i was going through all my dot files which i still need to go through and i was like
[02:08:06] what the hell in fact that's when I hit the clips program and I actually put it in the
[02:08:13] in the bash playlist I put it in this playlist here here's the project this is the one I wrote
[02:08:17] earlier um wait that's not my playlist I need the whole playlist wait it's like um
[02:08:28] physics or pearl right here this video this is a video you want banishing bash for scripting
[02:08:35] the second language after vision basic as back as a shell i talk about it in the video covers it
[02:08:43] just go watch it it's really good i i finally gave in and accepted that all of my dot files
[02:08:49] which were originally in pearl i i've been alive long enough that i i started out being pearl was
[02:08:55] my first language well besides basic and web step um and i wrote all of my dot files in perl
[02:09:03] and they worked fantastically for you i had a single i had a single uh utils.pm that i used
[02:09:11] for everything for decades a decade at least one decade and then i python came out it was a new
[02:09:17] hotness and i tried to rewrite everything in python i was like this fucking sucks and i never
[02:09:21] really got a flicker then i got obsessed with ruby and like whoa this is way better than perl
[02:09:25] and I wrote the Ruby and i module which got you know whatever and then and then I got really really
[02:09:31] into Ruby because Ruby is was kind of like better than Perl at the time the entire Metasploit
[02:09:36] database uh was in Ruby you had to know Ruby Ruby was the language of hackers and everything
[02:09:42] and then Ruby kind of fell off the map man I mean just like completely uh which because it was slow
[02:09:48] months was really great I actually got to work with him directly a little bit who created it and
[02:09:53] and you know i was writing a ton of java at the time too at work because that was all java
[02:09:58] and uh you know and then i i at the time i never really got good with shell scripting
[02:10:04] because pearl was just so awesome and tiny go is interesting but it i try unless tiny go pick
[02:10:13] your concurrency with go routines i don't want to use it i tried it i tried to do tiny go on a
[02:10:17] Raspberry Pi on a microcontroller, because I wanted to use the async from Go, which is super
[02:10:25] easy to handle instead of writing my own in C. And it doesn't have Go routines, and it just kind
[02:10:32] of falls on its face and doesn't tell you it's not working. So I don't know about that, you know.
[02:10:39] yeah yeah uh i agree with you about go because it learned this from a few years ago
[02:10:48] i embedded embedded go for a minute is there another version of go for embedded i actually
[02:10:54] would really be interested in that i'm no longer married to the person that would be interested in
[02:10:58] it she was she was consigned contracted to do a project where she was three rotating heads
[02:11:03] and uh with a raspberry pi and or a microcontroller and we were trying to get out
[02:11:09] we don't do it and i was trying and i tried to do a resume plan the right micro go uh tiny go
[02:11:16] on there to do it and i could not do it it failed it was really sad it was the moment i realized that
[02:11:21] go routines do not work in tiny go and i was like damn what the hell is it worth that if i can't get
[02:11:27] concurrency to work that's the whole point right otherwise you have to write your own concurrency
[02:11:33] with polling and serialization stuff um stm 32 mostly the moment oh yeah i i would love to look
[02:11:41] at it again i have no need for it but it at the time it was interesting i was also teaching at the
[02:11:48] time so i was helping kids that are obsessed with embedded doing stuff they're still working at
[02:11:53] Garmin now.
[02:11:56] So, yeah, they went on to do great things.
[02:11:59] Anyway,
[02:12:05] to do to do to do to do to do to do to do.
[02:12:09] This is a Garmin Fenix watch.
[02:12:12] I probably probably partially coded by somebody that I taught,
[02:12:15] which is kind of cool to think about.
[02:12:17] I mean, yeah.
[02:12:23] So let's see, I went back to locate the loader is not working.
[02:12:26] We want line numbers and she gave me a new
[02:12:30] she gave me a new function that gives line numbers.
[02:12:33] So let's actually see if it works in our test.
[02:12:37] Okay, there we go.
[02:12:40] Line number one invalid clip text.
[02:12:44] Well, there's no clip text on line one.
[02:12:53] is that because there's a blank line in there
[02:12:56] in the test oh there is there's a blank line
[02:13:04] well we could just make the loader skip blank lines why don't we do that instead
[02:13:10] that's probably better because there's a blank case of blank lines going to sneak in there
[02:13:16] i don't want to i mean
[02:13:19] let's do that plus let's add comments so people can turn lines off
[02:13:26] without yeah let's do that let's have that
[02:13:29] and try to save my tdl the pearl no i don't want that i i first of all i don't want the
[02:13:37] whole ytdlp i just want the piece that downloads the file that's why i rewrote it and go with ai
[02:13:42] last night like that's already written i i tested it everything it works fantastic so and i wrote
[02:13:49] very few lines of code to get that it was super cool i could not believe how easy it was so yeah
[02:13:55] no python for me that i have strong feelings i'm sorry python seriously python was worse than my
[02:14:03] ex-wife uh i hate it not just me that my people at work hate it too thank god
[02:14:12] uh anyway okay so uh change uh load
[02:14:24] to skip blank lines and lines beginning with hashtag octothorpe
[02:14:33] the true name the true name of the hashtag
[02:14:38] fun fact octothorpe
[02:14:51] why am i not integrating it because i'm using my free chat gpt that i'm paying for other than
[02:14:55] paying tokens for it that is the exact reason daf not to be confused with dtf dash h i'm putting
[02:15:07] that on the shirt who i'm giving credit whoever came up with that i want to put that on a shirt
[02:15:12] and go to LinuxCon.
[02:15:13] It gets updated.
[02:15:17] I know.
[02:15:17] I knew that.
[02:15:19] You know how else I can get around that?
[02:15:21] Have my AI rewrite that module.
[02:15:23] I seriously thought about using my TGLP for that reason.
[02:15:28] But in the age of AI, that's a stupid reason,
[02:15:31] in my opinion.
[02:15:32] There.
[02:15:34] I can read.
[02:15:36] I wrote that entire thing using current policies
[02:15:40] from youtube that have been updated in less than 15 minutes if i have to rewrite it i'll just
[02:15:48] rewrite it in 15 minutes again we live in the future people this is crazy this is crazy oh
[02:15:57] look at that it fixed the problem yay i knew it would uh uh get commit
[02:16:06] i cannot wait for python to die it's it's going to stay alive for two reasons
[02:16:12] pytorch ml which is a big ass deal and you know academia they love python because academia and
[02:16:21] uh ansible for you know quick and dirty like writing ansible even though ansible's
[02:16:30] stuff is not written yet you know anyway yeah everything else is for me is go
[02:16:36] and that's fine because i don't have to answer to anybody except for myself and my boss
[02:16:42] i could do whatever the fuck i want so there wait wait i can't play so there anymore no maybe i can
[02:16:54] damn it no because i killed my data file
[02:16:59] now i really have to finish my clips are gone i totally killed my clips i am so sad
[02:17:06] yeah all right so uh let's get this caching going baby yeah here we go so uh all right so
[02:17:17] So we're now completely able to load the file.
[02:17:23] Git commit, add load with comments, and skip blanks,
[02:17:36] git push.
[02:17:37] All right, so now what?
[02:17:38] Now we need to get--
[02:17:43] we need to just--
[02:17:43] OK, so we load the file up, and we get everything in there.
[02:17:46] And then we need to iterate through our list of things and download each one.
[02:17:51] Now, we already have the download code.
[02:17:53] So we have the download function or the cache function, we should call it.
[02:18:01] So the cache function should store everything in a target directory that is passed.
[02:18:11] And I'm trying to think of what the arguments
[02:18:16] to the download function would be.
[02:18:18] I think the only thing we need for the download function
[02:18:21] is a path to a directory, which we can make by default.
[02:18:28] If the directory is not defined, if it's--
[02:18:31] and I do think we need that force to have a function.
[02:18:37] I think we need to make this function explicit.
[02:18:39] We don't want to do a thing where
[02:18:41] have a ton of download options right um no we no never mind we really do because we have to have
[02:18:48] we have to have the time out we have to have the time out and um
[02:18:52] actually we already have all this so we have to have anything that can be passed to the individual
[02:19:00] download function needs to be passable to the entire load function or to the entire cache
[02:19:04] function so we're going to need to take yt download options and we're going to cast them
[02:19:10] this is going to be interesting and i almost feel like we need to make it be an interface
[02:19:20] this is why people instead of doing structs for this they make these these these convoluted uh
[02:19:28] chains of functions uh it's it's kind of a go idiom it's hard for me to describe uh it's hard
[02:19:39] to unpack too uh this is this is the area where python wins because python can take any number
[02:19:49] of argument variables and like a list or a hash or whatever um because it doesn't care about types
[02:19:55] and go does so you have to decide whether you want to use a generic or an what is it called uh
[02:20:04] you know uh a struct that doesn't have a type until it's until it's realized uh
[02:20:11] what's it called again unsigned interface uh empty interface um so
[02:20:20] i'm trying i'm trying to figure out what would the download function look like
[02:20:26] the cache function so we need to have a function that caches you know what i'm going to i'm going
[02:20:32] going to see what the ad comes with uh create a function called cache that
[02:20:42] uh calls yt dl that we wrote the other night i wonder if she remembers it uh
[02:21:00] renamed to it
[02:21:04] and save all the files to a single directory
[02:21:30] So what we're going to have to do is, because the download function is per download, we're
[02:21:39] going to have to take the options and translate them, and that includes, like, so that it
[02:21:47] applies to everything that we're caching.
[02:21:48] So I want to see if she can come up with something.
[02:21:52] If she doesn't, I know what to do here.
[02:21:57] so cache make all directory uh and pop that join so she's just taking a directory
[02:22:05] uh download clip id like you download options output is out yeah this is she's hallucinating
[02:22:20] she doesn't this isn't this isn't going to work this isn't going to work because this doesn't take
[02:22:25] a list of it doesn't load up all the stuff it we it needs to take um a data it needs to load the data
[02:22:42] uh oh here we go cache oh data.cache oh she made it an art she made it a method of data
[02:22:54] oh my god that's awesome oh my god that's brilliant obviously oh god she
[02:23:02] it doesn't even take an argument she she made it in method oh my god that's so cool okay so
[02:23:07] uh air equals data dot cache the cache to that directory boom uh movies clips whatever okay so
[02:23:21] can it be that easy it can't possibly be that easy um
[02:23:26] yeah it is that easy
[02:23:32] papa equals join let's see for clip in range papa join dir clip id clip.id plus
[02:23:41] no we don't want to do that we don't want to do webm
[02:23:51] no we don't even want to do that we want the output to to not have a suffix
[02:23:55] um we want the output to not have a suffix
[02:24:02] so
[02:24:07] so it makes a directory loops through the whole thing
[02:24:14] stats out the data already cached it checked to see if it's already there brilliant
[02:24:21] brilliant chloe good job um otherwise cash this one it didn't work all right that that's 100
[02:24:29] going to work yeah it is and i didn't have to do a thing i had to tell it what i wanted
[02:24:36] this is so fun i love it i am having a blast um pkg clip uh now we know we need to make a unit test
[02:24:48] for this which i don't know if she can do we'll see um
[02:24:55] it's kind of hard to make a unit test for something like that
[02:25:01] right so uh we're going to need to make a dependency here github.com rmxraw balzai
[02:25:15] uh my team the required module uh go wait go get
[02:25:23] bullseye oit
[02:25:27] okay so now what
[02:25:32] um did i give it a version bad rob it doesn't have a version that's why it's doing this
[02:25:45] um yeah okay so how would you even unit test uh movies clips
[02:25:55] uh no extension which keeps things the language agnostic is the pipe yeah
[02:26:01] uh you can make a cache directory configurable environments yes um
[02:26:11] Yeah. So, yeah, in fact, I think I can do this already.
[02:26:26] I'm trying to decide where that would even go.
[02:26:27] That would probably go.
[02:26:32] I mean, I'm trying to decide if I should put that in the load
[02:26:37] function itself or should put it in the caller.
[02:26:41] I tried to put it in the color.
[02:26:46] Yeah, so yeah, we're going to need to make a load function.
[02:26:56] Editor, data, add, download, list.
[02:26:59] Now, download is just going to get one.
[02:27:11] actually no cache cache is going to get all the ones that we don't have
[02:27:18] download gets a specific one we probably just want this to be cache
[02:27:24] um uh uh uh
[02:27:39] and max
[02:27:43] max args one short uh cache all videos you know we're probably gonna get you're gonna be careful
[02:27:56] if I I'm gonna get in my IP black ball if I try to download all the videos at one time
[02:28:01] cache all videos from data usage uh how do we say this um cache videos
[02:28:20] I think we want it to be um uh data now
[02:28:29] Now, I can't remember how I was doing usage and other things.
[02:28:38] Cache all videos from data file.
[02:28:42] All right.
[02:28:46] So, and then to do this, we could probably call, no, we can't.
[02:28:57] We have to have a do function.
[02:28:59] do func we don't care about the command reference but we do care about the arguments
[02:29:07] uh
[02:29:10] args equals string is a whole bunch of string references um no I got wrong
[02:29:21] args string
[02:29:29] Okay, so this is, what are we going to do here?
[02:29:34] We're going to say that if the first argument, then what?
[02:29:44] We want to return, actually, I could have a write me this function.
[02:29:50] I could say, I mean, why not?
[02:29:56] uh write a high level function as if used in bonsai cmd that takes a max arg
[02:30:20] uh it takes a an optional
[02:30:27] single argument
[02:30:33] um and opens and and and and loads it as a data file
[02:30:46] or uh looks uh for clip dir no clip data env if set
[02:31:01] and r is missing
[02:31:10] uh otherwise
[02:31:13] uh weights or stud in or a list of data or incoming data
[02:31:25] and then uh
[02:31:30] loads it into
[02:31:39] data into a data object
[02:31:42] into data
[02:31:49] and calls
[02:31:53] wait it's gonna have to have two arguments right
[02:32:09] Do you want to force it to have the environment variable?
[02:32:14] I think that might be the way to go.
[02:32:15] I think we need to force these to be environment variables.
[02:32:22] They should not be.
[02:32:24] Yeah, I'm glad we're thinking about this.
[02:32:28] So we need to require these environment variables to be set.
[02:32:32] And that way cash can just do its thing every time
[02:32:36] and people can change the environment.
[02:32:39] All right, so write a bonsai.
[02:32:44] Write a bonsai command.
[02:32:49] That's why I spelled it uniquely, by the way, that.
[02:32:54] That requires clip.
[02:33:04] clip dir and clip uh data to be set uh
[02:33:14] and uses them to
[02:33:22] cache all the videos from youtube that are
[02:33:34] in the data.
[02:33:35] I already think I know how to do this.
[02:33:52] I could write the code myself, but she'll write it past me.
[02:33:55] I would just do two ENVs, I would do two ENV loads,
[02:33:58] and then I would hand it off to the load function,
[02:34:00] and i'd fail if any of the variables weren't there and then i would um uh i mean that's it
[02:34:10] there's just nothing there there's not really much there it's probably going to be three lines
[02:34:14] part of the reason i'm doing this is i want to see if chloe knows about my bonsai package
[02:34:18] and if she does i want to really know how she knows about it she must if this is true if she
[02:34:25] actually knows about it that means that she's parsing github that means that that open ai
[02:34:29] is parsing github code and which we already know they're doing but that means that there's
[02:34:36] like a regular inner interval like right now i have a feeling she's having a hard time finding
[02:34:40] bonsai assuming your tree is using a bonsai shape oh my she found it uh
[02:34:52] holy she found it
[02:34:54] she found it that's my old bonsai but she found it oh my god
[02:35:02] oh my god
[02:35:10] oh my god she's using the old version but oh my god
[02:35:22] that is insane
[02:35:24] if your buzzed version uses call instead of do swap just the field even leave the body name yeah
[02:35:34] holy she knows about my source code too oh that is like that i cannot even deal with that
[02:35:46] of course they train on my data if they steal anything public on getup that's been a long
[02:35:52] running point of contention she steals my fucking data and writes it for me
[02:35:57] right she's got the old one though she had the old one this is the new one
[02:36:06] this is no longer summary this is now short i know because i wrote it
[02:36:10] and uh this is usage
[02:36:15] and this is i think this is long now yeah loads the clip metadata and caches every
[02:36:26] refresh youtube review of the clip data this is insane i cannot tell you how crazy this is to me
[02:36:33] uh we don't need any args there are no args so we can get rid of them actually
[02:36:39] we don't need that because we can do no orgs now we can do this we can say no orgs
[02:36:49] yeah I'll show you if I go look at it it'll tell me it's
[02:36:55] yeah no orgs is a balloon no orgs equals one
[02:37:04] true
[02:37:09] is it is it is a boolean it is a boolean right i can't remember it works yeah all right so
[02:37:18] that's crazy that is so crazy to me i don't even think i need this i think i can just do this
[02:37:26] yep um
[02:37:28] yeah data path look up mv clip data error data catch data open data
[02:37:39] oh my god that is so freaking cool and you know what I have all these things set already
[02:37:49] so I bet you if this compiles if this compiles I'm going to be blown away
[02:37:54] nope okay good is it TTY BSD
[02:37:59] uh where is it what I'm missing good at some
[02:38:09] what's going on did i did i include something that doesn't exist anymore
[02:38:12] oh wait wait wait this right here of course yeah i don't need that that was that was a bad me bad me
[02:38:20] god damn it what else did i screw up oh i have two cache programs there's hers is way better than mine
[02:38:31] and i wrote the library um i just didn't blow it away cash bonsai
[02:38:41] yeah no works equals true comment
[02:38:48] why is it compiling it's got a different problem now oh right oh you know why no
[02:39:01] missing go something for module entry go get go tidy go get go get that's you
[02:39:10] I don't understand I look like there's another dependency going on here that I wasn't planning
[02:39:18] on yeah I don't know what's going on with that I should go some for module entry uh I'm just
[02:39:29] going to remove the got some yep go get dash you go get everything again that is a pretty common
[02:39:37] problem I it is kind of annoying yeah there we go so wait what
[02:39:49] oh I think I know why I think my go work is off
[02:39:58] oh I turned it off bad rob
[02:40:02] yeah I can't find the package because I'm in the middle of writing it
[02:40:12] yep so
[02:40:16] if I'm going to start it all down
[02:40:21] yeah to me I guess I got an IT download
[02:40:24] you know what IT download options
[02:40:27] oh she couldn't she didn't remember my my download options last time
[02:40:36] I couldn't believe she remembered it from yesterday she remembered uh an entire session
[02:40:41] I did yesterday to make yt download and she didn't remember I changed some of the things on it
[02:40:47] yeah so I gotta just get the interface to be synced up
[02:40:53] the download call.
[02:40:56] And I could just look this up.
[02:41:00] Yeah, it doesn't know it.
[02:41:01] It's like, no, you're wrong.
[02:41:02] Too many arguments.
[02:41:04] Copy to download, download options.
[02:41:06] Oh, shit.
[02:41:10] Uh.
[02:41:11] So a little download options.
[02:41:15] I'll just download options.
[02:41:20] Wait, what?
[02:41:27] What am I missing?
[02:41:50] gold mark
[02:41:53] yeah I was to that get restore pk g
[02:42:18] No, I'm going to lose my cache function if I do that.
[02:42:20] I don't want to do that.
[02:42:21] I don't know what to pass here.
[02:42:28] What is it?
[02:42:30] What is it?
[02:42:30] What is it?
[02:42:32] Dill options URL output dir, output name.
[02:42:38] Okay, so that's what it is.
[02:42:41] It got changed.
[02:42:42] Yeah, and she didn't know about it.
[02:42:45] That makes sense.
[02:42:47] out equals file path join clip ID the directory so yeah so we want this to be
[02:42:55] the output name is uh is the clip ID
[02:43:03] yep uh
[02:43:14] OK, so that's good, fix that part.
[02:43:17] Now, the other part of the download is the URL.
[02:43:20] So the URL can take it can take an ID as a URL,
[02:43:27] but so but I think it just takes download options
[02:43:31] now if I remember right.
[02:43:33] Yeah, it just takes an ops list.
[02:43:35] So so that's that's what's up.
[02:43:37] So so we just need the URL to be the ID.
[02:43:44] uh clip id this is she just didn't know about these changes that we made
[02:43:47] but she should this should fix it so uh go install and if i download if i load
[02:43:59] okay download can be deleted don't need that anymore it's cash now and load needs to be
[02:44:14] Clip that load.
[02:44:16] Oh, damn.
[02:44:22] OK, this is a moment of truth.
[02:44:24] I'm a little bit nervous.
[02:44:27] What's the worst that could happen?
[02:44:29] Where's my data file?
[02:44:32] I get add dot.
[02:44:36] Get commit.
[02:44:38] uh before testing uh cache command because anything could go wrong it could it could delete
[02:44:52] my data file i i doubt it will but the word i mean if it if it blows away my video cache that's
[02:44:57] not a big deal because i have to pull down a new fresh video cache anyway um env grip clip let me
[02:45:03] see if i have everything set so i have the screen i have the the volume i have uh the clip data it
[02:45:12] has where to put the clip data which is by the way this file right here um and the clip directory
[02:45:24] is the movie's clips okay so worst case scenario is going to put in the clips that doesn't belong
[02:45:29] and i just delete the clips directory all right um so what would you read clip uh clip cache
[02:45:38] and cache as a cache the clip directory clips
[02:45:43] cash bubble about you to youtube let's see get video cannot play this video is unavailable
[02:45:49] you did dl get video
[02:45:56] why is it saying utdl it should not be saying that oh yt missing url
[02:46:05] all right so it might be that the url is bad
[02:46:22] because it's just that it's just that it's just that it's just the name
[02:46:27] all right just a second git add dot git commit dash m uh
[02:46:45] uh get push i think i have to bump the tag though
[02:46:53] but i i think i only have to bump the tag on on yt kimono tag
[02:47:06] list give it a tag bump my tv 101 okay there we go unless uh
[02:47:16] go to mod yep
[02:47:21] okay uh we need to push the tags so
[02:47:32] my git tag I should have yeah there we go so now I have commands I should have a yt
[02:47:37] I should have a yt tag
[02:47:41] which is enough for this yep there we go okay so uh git status
[02:47:55] they get push tags
[02:47:57] shortage of tags and uh okay so it said cache blah blah blah ytdl get video cannot playback
[02:48:12] the video is unavailable so it the url for the video is wrong um
[02:48:22] Yeah, we should probably.
[02:48:24] The video might not exist anymore, to tell you the truth.
[02:48:31] What we need to do is we should probably have the URL there
[02:48:34] so that we can click on the URL and see if the video is actually there.
[02:48:36] Let's do that.
[02:48:38] So if the way to deal fails.
[02:48:42] Yeah, get get video w
[02:48:50] give you a context video, missing URL, no progress three pound,
[02:48:55] create video output, can't create file, wait.
[02:49:01] What's the error?
[02:49:06] What was your error message?
[02:49:09] KPO.
[02:49:12] I know your error.
[02:49:13] OK.
[02:49:14] Get video, let's do a, the URL, yeah we want the URL and then we'll put ops.url.url
[02:49:43] uh gitmad.git commit.m uh
[02:49:49] uh let's see print url in oit
[02:49:59] download error
[02:50:03] uh git push
[02:50:11] uh bump uh kebop kimono bump
[02:50:16] uh
[02:50:20] tag bump
[02:50:25] tags
[02:50:29] uh git poll dash you no git no go get dash you
[02:50:41] Why is it getting new versions of those?
[02:50:47] It doesn't need those.
[02:50:48] Go install.
[02:50:55] Okay.
[02:50:59] Clip cache.
[02:51:02] Fuck.
[02:51:04] I didn't change the error message.
[02:51:11] and it still said YouTube. It's not getting the latest. It didn't push the tag.
[02:51:18] It didn't get it, so now
[02:51:26] where's YT?
[02:51:41] Oh, we get YT.
[02:51:52] OK, well, maybe that'll do it.
[02:51:54] Maybe it sounds like they changed the behavior of GoGet-U.
[02:51:58] But I can't prove that.
[02:51:59] It's still using the old one.
[02:52:04] What the fuck?
[02:52:11] we changed that right
[02:52:14] cache blah blah blah get video cannot play back
[02:52:20] video download are the reasons available ytdl why is this to say ytdl i don't have a ytdl
[02:52:40] not this whole thing it's not getting the right module that's the problem
[02:52:46] still using the old one for some reason
[02:52:49] i do not know why
[02:52:54] i don't have the bulk the entire module i know that so
[02:53:01] i wonder
[02:53:10] commands err get tagged grep uh yt yep so why is it still getting the old one
[02:53:23] did I not do a go install I did not that was the reason
[02:53:35] oh that's another reason cache eclipse directory eclipse cache well i can't get that thing
[02:53:41] now the reason i i need to see the url trying to get i can put it in my my url thing
[02:53:47] it is oh it fixed it though it's doing yt now
[02:53:55] but now it's not printing the url maybe it's because the url doesn't exist
[02:54:04] oh no i did it there is right there oh look at that it's not normalizing the url
[02:54:08] oh that's the problem okay well i know what to do now
[02:54:13] so we need to normalize that url before it ever hits there
[02:54:17] it.go uh uh download download options from space background with uh get video context
[02:54:34] press the video, abstract read, normalize, slug,
[02:54:38] result video, ID, title, author, and subresult.
[02:54:43] OK, um, yeah, it never gets normalized.
[02:54:47] So.
[02:54:49] Yep.
[02:54:55] I mean, that's I thought that means the normalize is not being called.
[02:55:04] what does the actual download let's see context with timeout get video context ops url
[02:55:09] this calls
[02:55:13] a url string all right let's go and see that gd um that takes the url extract video id from the url
[02:55:26] and that gets you an ID.
[02:55:30] OK, so that that's the problem we're not.
[02:55:33] It's trying to extract a
[02:55:38] a just the it's expecting URL and there's no URL.
[02:55:42] So we need to normalize the URL before we call this.
[02:55:47] Which I thought we did already in fact, normalize.
[02:55:57] Is there no normalize in here at all?
[02:55:59] This must be old code.
[02:56:02] They got the slug in here extension for me.
[02:56:05] My first quality quantity score from that.
[02:56:09] The result I oh, no, it's a separate file.
[02:56:14] It's an extract. Yeah.
[02:56:16] So extract ID.
[02:56:19] OK, here we go.
[02:56:20] Extract ID.
[02:56:22] trip spaces it gets it out string contains slash get it url parse
[02:56:26] uh switch contains choreo get boom okay if the string has youtube then get it out of there
[02:56:35] and after you do the whole thing return a blank this is the problem so normalize never gets called
[02:56:46] NormalizeUrl takes any string, extracts the ID, and then adds everything back.
[02:56:54] But it never gets called.
[02:56:59] NormalizeUrl.
[02:57:02] It never gets called.
[02:57:04] So that's kind of a helper function, but we actually want the helper function
[02:57:10] before
[02:57:17] We call it.
[02:57:18] Yeah, so way up here.
[02:57:24] All right, we need to normalize the URL right here.
[02:57:30] So we need to do ops dot dot URL equals normalize.
[02:57:37] I should be able to do that.
[02:57:39] wait yt.normalize url uh and then we want we just want the url url ops.url
[02:57:50] ops.url so this will give us an actual url which ironically is going to get stripped by the youtube
[02:57:59] pro the yt downloader later but this will give us something better to print out so we know what's
[02:58:05] going on i have a feeling the url and we click on it and that's how we know whether it's there or not
[02:58:10] if it's actually there because if the url puts out in the error message then we can click on
[02:58:15] it and see if it's there it's not there then we remove it from our list um we could make it so
[02:58:21] that when we cache anything that can't be downloaded it comments it out in the data file
[02:58:25] it says hey i comment out the ones i can't get anymore that are not there and that would be super
[02:58:30] helpful um so so yeah all right I gotta commit this though so uh yeah
[02:58:45] upset your own because we want to use a normalized URL throughout everything even though
[02:59:00] yeah I think anyway let's try this git add dot git commit uh mobilize all urls
[02:59:11] you know I do download
[02:59:14] it's probably going to patch but whatever git push
[02:59:25] tags, which tags, go get IT, get the latest, I could do this live without doing all the commits and changes if I use go work and put that up as I was I'm okay with bumping everything every time.
[02:59:55] It's kind of troublesome for the commit history, but it's fine.
[02:59:59] So get
[03:00:03] go install.
[03:00:09] And I mean, all we're really trying to do here
[03:00:13] is to get that the actual URL of the thing.
[03:00:15] And there we go.
[03:00:17] So now we can kind of click on it.
[03:00:21] Of course, we don't get the whole thing
[03:00:24] because reasons uh i mean that's that's the actual url i i'm kind of
[03:00:32] i can't even click on it
[03:00:36] i did all that work and i still can't click on it now
[03:00:41] you know um
[03:00:51] could have done this the whole time this video is available anymore oh there you go
[03:00:57] so that makes me think that
[03:01:05] uh
[03:01:09] what i want to say here
[03:01:18] box what does the box say they took down what does the box say oh that makes me sad
[03:01:26] on jimmy fallon
[03:01:30] that is such a good video
[03:01:35] they took it down it's the best version of it although on everything
[03:01:46] this is the one right here somebody else made a new one
[03:01:51] i mean i guess we could change wait what
[03:01:55] this is such a good video
[03:02:01] it doesn't even have the dance in it that's so sad that performance is so crazy good
[03:02:16] That video's gone now.
[03:02:27] Yeah, it was.
[03:02:37] That was so good.
[03:02:38] Oh, man.
[03:02:39] All right.
[03:02:40] Well, that one's not there anymore.
[03:02:41] My code is actually working.
[03:02:45] There was no program there.
[03:02:46] all right so
[03:02:53] I don't regret putting all that extra credit
[03:02:58] but we didn't need to let's try the rest of the cash
[03:03:00] of course it was the first one on the first line
[03:03:04] I wish it would show each one while it's doing it
[03:03:08] oh boy here we go
[03:03:11] wait sorry index continue youtube blah blah blah wait what
[03:03:21] wait what
[03:03:30] is this one also not there
[03:03:33] that was a great clip how come we can't get that what's going on stopped after 10 redirects
[03:03:52] why did I get 10 redirects on that
[03:04:03] Thank you.
[03:04:33] I think we need a download command to just get the single one
[03:04:41] yeah because because when we get it bad we want to see exactly what's going on
[03:04:49] uh use the latest uh bonsai.cmd and create create a download command that just gets
[03:05:12] that just uh ashes a single uh video
[03:05:20] uh maybe clip directory
[03:05:33] god that's perfect
[03:05:37] perfect chloe
[03:05:42] I'm so glad I don't have to do all the typing.
[03:05:52] the single clip directory
[03:05:57] YouTube ID minargs one
[03:06:01] uh yep
[03:06:05] I think it's we could do numargs one
[03:06:09] bonsai we don't need this
[03:06:14] um
[03:06:18] um next name parameters find I think I think we need arg so I don't feel close for the
[03:06:28] little tap ones I okay what what did I do oh this is a deal this is short
[03:06:44] um
[03:06:54] give it
[03:07:13] we just did this we just did the same thing down below
[03:07:15] uh it's outdoor we need to make this the same she doesn't know about this yet we just did up here
[03:07:23] yep we did um
[03:07:27] we need uh outdoor
[03:07:35] is um
[03:07:43] Their name is ID if you use learning yeah instead of sitting oh boy
[03:08:05] learning is by osmosis absorbing it from the desks
[03:08:13] uh all right so we got this one is an error right so let's do this let's do
[03:08:30] um clip download paste missing URL no it's not
[03:08:43] oh i know why
[03:08:54] oh yeah
[03:09:06] Uh, so can't bypass age restriction.
[03:09:23] Uh, and many of this video has been disabled.
[03:09:28] Well, now we know that's interesting.
[03:09:33] Um, you know, so.
[03:09:40] I mean, I probably should take it out of there anyway.
[03:09:46] Shut up.
[03:09:52] Does that mean the other one's got cash already?
[03:09:55] So we don't have play in here yet, so we can't see if they're there.
[03:10:01] Wait, let's see.
[03:10:03] you know what you know what let's do let's like let's like nuke the clipster
[03:10:07] we're gonna nuke it uh
[03:10:12] i got all these new ones coming down why are they 755
[03:10:19] there's a bug there
[03:10:22] yeah i don't they cannot be 755
[03:10:33] there's pet there's shitty permissions in your server there we go yeah okay the directory is 755
[03:10:39] why are all the files 755
[03:10:43] maybe they're not
[03:10:46] oopsie daisy
[03:10:50] no they are actually that's not good we do not want that um
[03:11:03] oh wait those are directories why the hell would it make a directory
[03:11:09] wait what is going on lshl club directory
[03:11:14] slash se k oh my god it put
[03:11:19] yeah we don't want that
[03:11:25] We don't want that.
[03:11:32] Yeah, that's OK.
[03:11:41] So output directory.
[03:11:55] how does it know the directory
[03:12:08] directory equals ops output directory
[03:12:13] but then it adds it on
[03:12:19] to the other directory
[03:12:26] who's adding the bonus directory in there that's what i want to know
[03:12:29] if there's no directory then just use dot no we don't want that
[03:12:38] else makes directory all directory blah blah blah
[03:12:44] i don't think we need to create a directory actually
[03:12:55] The output directory should be the clips directory.
[03:13:07] So that's fine.
[03:13:08] The caller is doing the problem.
[03:13:10] So yeah, we don't want the output directory to be dir equals
[03:13:22] look up putter now that should be that should be right oh okay so we should do is you can create
[03:13:34] the director it doesn't exist I'm just I think that's been that code is old so we're gonna we're
[03:13:47] going to nuke it yep we're going to do an rm-rf clipter which is not something you want to do a
[03:13:56] lot I'm going to make sure there's something in clipter I'm going to delete a lot of other stuff
[03:14:01] Possibly.
[03:14:07] Uh.
[03:14:12] All right.
[03:14:22] All right.
[03:14:23] Now, when we run download, it should make a new one.
[03:14:30] will fail because it can't because it can't bypass that restriction but um
[03:14:35] yeah
[03:14:40] we should also make the download command so it takes a name let's do that right now
[03:14:48] so download download options
[03:14:53] um it can be the youtube id or a name
[03:15:00] We should say or name and all right it's hard to know the name.
[03:15:15] If the name is we need to make a function that returns the name.
[03:15:24] Yep, so what's that?
[03:15:32] So.
[03:15:33] Yeah.
[03:15:37] Um.
[03:15:41] Uh, write a function that does, uh, that searches through.
[03:15:53] data function that takes a name
[03:16:06] and path to data file and returns the first match
[03:16:20] as a data structure up.
[03:16:29] Okay bind, that's prefix hash, all right so pqg clip
[03:16:50] Okay, and the name and the path, and fine, please clap.
[03:17:12] Copy, we'll put that into main then we just do here we say
[03:17:39] download. So we're going to say data equals police clap clip data bind.
[03:17:55] Oh, we only want to do that if the name, if the argument, if argument one
[03:18:09] The ID so find ID if we get data and there's no error.
[03:18:28] Okay, so if data does not equal nil,
[03:18:43] then
[03:18:48] if data is not equal nil then we want to set
[03:18:59] all this stuff
[03:19:02] we want to get the ID from
[03:19:12] the data so they want id to equal
[03:19:19] data dot
[03:19:22] cache
[03:19:28] no we want what do we want
[03:19:33] Returns a reference to clip.data.
[03:19:42] What is clip.data though? I forgot.
[03:19:50] I don't know what it is.
[03:20:03] I put the data Oh yeah oh wait we we don't want it to be data we want it to be a clip
[03:20:26] yeah
[03:20:30] clip data
[03:20:38] yeah we don't want clip data
[03:20:46] we want it to be a single clip
[03:20:49] yeah so that find functions work
[03:20:53] ClipNotBound.
[03:20:59] We don't want it to be data, we want it to be a clip.
[03:21:04] I'm also takes by data equals C.
[03:21:09] Actually, we want to do this.
[03:21:14] Sorry, make mine return a clip rep.
[03:21:23] instead of data
[03:21:24] okay the app
[03:21:40] paste
[03:21:44] uh much better so now
[03:21:53] This is clip.
[03:21:57] Actually no, it will say CL.
[03:22:00] And then if CL equals data, otherwise ID equals CL dot.
[03:22:03] Yeah, that's what I wanted.
[03:22:06] That's why I was wondering why I didn't do that last time.
[03:22:08] Because it was just a list of the collection.
[03:22:11] That's definitely what we want.
[03:22:14] So.
[03:22:20] Yeah, syntax error expected.
[03:22:22] All right.
[03:22:25] So that should actually cover us for the look up for the download.
[03:22:30] So the reason I like that is because we can go we can download it.
[03:22:35] A thing we can look up data like I don't know shit.
[03:22:41] Clip download shit.
[03:22:45] And it'll oh my God, I did it.
[03:22:50] it did it okay so ls why are you so surprised that your stuff works robert i just am
[03:23:00] all right it did it it definitely did it so let's prove it did it
[03:23:10] and it did make a directory those must have been mistakes
[03:23:19] i was afraid of that okay this this is my bug that's a bug in my open command i forgot
[03:23:23] user bin open yep there it is that is of course not it
[03:23:31] that downloaded the wrong type
[03:23:35] it doesn't know what type it is i bet mpv can play it though
[03:23:49] yep that's all I care about so Twitter shoots okay that works that makes me very happy
[03:23:59] so yeah MVV is the way to go clip download that's pretty funny right all right clip
[03:24:16] cache we're gonna let it run i wish you would tell us each time it's downloading one whether
[03:24:22] it works or not like to get video kept bypass restriction okay so we need to add that because
[03:24:29] this is um yeah i i gotta i gotta know if it's downloading or not
[03:24:40] Cache of.
[03:24:41] Foreclip and range.
[03:25:10] I don't want to print this I don't want to clutter
[03:25:18] and it's not worth it let's just keep it
[03:25:32] click Cache.
[03:25:36] Why can't it get past the age restriction?
[03:25:42] I guess I have to get those on my own.
[03:25:51] I wish we could make it so it rewrites
[03:26:02] the file with the ones commented out that are not there.
[03:26:04] That would be so cool.
[03:26:06] I mean, it would not be that hard to do now that AI is a thing.
[03:26:09] Uh.
[03:26:15] Yeah.
[03:26:24] Which one is this?
[03:26:32] YouTube. Hey, a guy. I'm the best at it.
[03:27:02] this guy
[03:27:07] this guy
[03:27:11] this guy box
[03:27:13] this guy box
[03:27:21] these are cool pants
[03:27:28] these are cool pants right
[03:27:30] skybox i love that video i want that video how do i get it without the age restriction
[03:27:46] i love that video
[03:27:50] uh how can we get around the age
[03:28:00] Or yt.download.
[03:28:04] I wonder.
[03:28:07] What do we do instead?
[03:28:13] Use authenticated requests.
[03:28:15] Supply cookies from a logged in browser session.
[03:28:18] This provides you to a viewer as age verified as shit.
[03:28:21] If your Go downloader supported cookies,
[03:28:24] I can send the same session cookies with requests.
[03:28:28] Use an official API or MetaPlayer.
[03:28:30] God, that would be so hard.
[03:28:39] That's why people use YTDLP.
[03:28:42] That's the first legitimate reason they still use YTDLP.
[03:28:51] how are would it be to add the same cookies of mining from browser that ytdlp does
[03:29:21] I want all the cookies.
[03:29:23] Oh, it's time for bed.
[03:29:27] It's 11 o'clock apparently.
[03:29:28] Our part is locating the active profile,
[03:29:32] reliable cross-back Windows and Linux,
[03:29:34] or even a SQLite browser.
[03:29:37] Oh, God.
[03:29:37] Eccropting Chromium, Chromium file,
[03:29:40] because of the platform.
[03:29:41] That's why DLP is so awesome.
[03:29:49] I'd call it a medium to large project,
[03:29:51] not a quick helper.
[03:29:51] Proprietary box is only on one OS.
[03:29:57] User pointing directly at a profile
[03:30:00] and with no fancy profile discovery.
[03:30:02] Doable in a night.
[03:30:05] Chromium only.
[03:30:09] More annoying.
[03:30:12] You have to handle encrypted cookies
[03:30:14] and keychain integration.
[03:30:15] Shit.
[03:30:19] That's a real subsystem, weeks, not hours, if you want to be dependable.
[03:30:22] The practical looper go tool is not to clone all of that.
[03:30:25] Accept and escape, format of cookies, not the user export it with GLP or another tool.
[03:30:33] Worst major strife will reproduce any of the browser cookie.
[03:30:41] For your IT package, the same API would be something like cookie output.
[03:30:50] then your clip tool stays simple and the browser mining mess stays out of the codebase
[03:30:54] i would not really play cookies from browser
[03:30:59] um i like pointing at the cookies
[03:31:19] Um, because then I can just extract the cookie and then be done with it.
[03:31:31] Let's just set the path of cookies file and load it into the HTTP client.
[03:31:42] HTTP cookie.
[03:31:47] Okay, this is cool.
[03:31:48] Okay, now, how do I get the cookies out of Chrome by hand?
[03:32:02] I want cookies.
[03:32:13] Example extensions, edit this cookie, use a browser extension that supports cookies in the escape format.
[03:32:17] Install extension, Chrome, YouTube, I'll log in, open the extension, export cookies, save to something like a blob.
[03:32:26] And your downloader can use cookies. Sweet.
[03:32:29] Yeah.
[03:32:43] We'd have, we'd have to do, um, just cookies.
[03:32:52] We just have a cookies file.
[03:32:53] Okay, so, I mean, I'm down with this as long as I don't have to download all the fucking Python.
[03:33:12] load cookies file download options output and cookies
[03:33:17] all right so yt
[03:33:26] um output your application timeout cookies
[03:33:34] um
[03:33:42] Stream. Okay, then the cookies path. Add cookies. Example requests.
[03:34:12] it. Then in your download, it should be new requests. Whenever you create the request,
[03:34:25] do this. It should be your request. It should be method. Add cookies.
[03:34:42] choose request options cookies
[03:34:44] for the client around a helper near request
[03:34:52] I want to put this in my bonsai generically so I can manage my own cookies because I hate that
[03:35:05] I fucking hate cookies in general but
[03:35:11] that hits youtube can use that helper yeah
[03:35:14] um this is another day i i actually want to do this i want to add cookie support
[03:35:21] to not just youtube but to the entire thing
[03:35:25] um add
[03:35:29] add um an http from bonsai
[03:35:35] the bonsai new request I you know I think we already have like a girl client
[03:35:42] up at the top here yeah we have web um we we already have like made other utility functions so
[03:35:53] webx.json, eml, HTTP error, request syntax error, client.
[03:36:04] It gets to deploy it.
[03:36:05] So web.client.
[03:36:07] See, we could actually add cookies to this,
[03:36:10] and then I could use a web client instead of that,
[03:36:12] and then I could get a thing.
[03:36:13] Yeah.
[03:36:16] This is way better.
[03:36:19] This is basically curl.
[03:36:20] I wrote this a while ago.
[03:36:22] This is basically a crawl thing.
[03:36:26] What's the floating tool name?
[03:36:29] Mac.
[03:36:31] Yeah, so.
[03:36:37] Do do do do do do do do do do do.
[03:36:43] Any or Mac comes with it.
[03:36:50] pwd
[03:36:52] all right so i this is a big project um to get those i think for now we can just comment
[03:37:03] them out so because i want to get the rest of it to work um add cookie dot txt support to web package
[03:37:19] uh yep and then i'll go ahead and add that that'll be a fun to code that'll be fun to code on later
[03:37:26] um what else we got uh i need to go do laundry i think we're i think we're good i
[03:37:38] the caching is working so that's a phenomenally huge thing uh so
[03:37:48] i kind of wish i hadn't disabled oh i did
[03:37:50] fox is gone shut up is
[03:37:55] is uh we can have that back actually let's do that uh restore data
[03:38:08] and i'm gonna fox is gone but shut up i'm gonna come out out uh that's like your opinion man
[03:38:18] um guy is this guy fox so let's do this let's do clip cache and see what the next one is
[03:38:27] embedding of this video has been available can't bypass stage instructions a gi whichever that one
[03:38:38] is uh clip cache see how far we get we could just comment that one's out though for now and then
[03:38:50] and come back and add support uh what's up with the redirects
[03:39:00] yeah l and
[03:39:04] which one was that this one yes
[03:39:08] let's go see which one that one was actually let's just try to download that one
[03:39:16] uh download paste Dorp Dorp Dorp Dorp Dorp don't give us a better error oh it did it
[03:39:37] what's with the redirect i think it must be because i'm hitting it too fast i bet you that's it
[03:39:43] i was wondering about that because it literally does one after the other
[03:39:48] and i think it eventually like fills up
[03:39:52] yeah that's that's going to be my guess watch i'll prove it it's like on this guy
[03:40:01] yeah if I do it individually it's definitely okay so that makes me think we need to stagger
[03:40:16] the download time um yeah
[03:40:23] I wonder what Chloe has to say about this
[03:40:31] She's going to be like, oh, it's rejecting.
[03:40:37] Searching the web.
[03:40:48] Like abusive traffic, bot traffic, and it's bouncing too.
[03:40:58] Google. Sorry. It stopped after 10 redirects. Okay.
[03:41:02] First, make sure you reuse one HTTP client and one transfer for all requests instead of creating
[03:41:09] a fresh client for video. First, the fresh sessions look worse than steady client.
[03:41:14] Second, add throttling to cache. Don't hammer a whole clipless flat out.
[03:41:24] Or it's ticked? Google, sorry. Okay, so
[03:41:28] I use a practical pattern for your downloader. It is. Check, redirect.
[03:41:33] And in cache, do something like this.
[03:41:42] Download one.
[03:41:47] Well, yeah, I mean, we're going to add the sleeper anyway. That's kind of a thing.
[03:41:54] i do these in order add cookies uh reuse one shared client cache sequentially not concurrently
[03:42:03] add 2.5 second pause between videos check sorry um
[03:42:10] let's do this one first
[03:42:15] actually let's just i mean this is super easy
[03:42:24] Yeah, this part is easy, PKG clip, download, cache data, pop has joined, or clip law, range
[03:42:45] d or i if i is greater than zero sleep for three seconds
[03:42:56] um and then download your clip
[03:43:08] yeah um go install
[03:43:13] i mean that's that's a predictable problem so i'm not i do wish we could print the status
[03:43:25] as we're going though but i feel like i don't know how to make that visible unless we do the
[03:43:32] looping and the caller at the top otherwise and then you know because the loop is happening
[03:43:39] inside of the cache high level function and i'm not really treating it as a true high level
[03:43:44] function printing just stood out and stuff if i if i considered it but that makes me wonder
[03:43:52] like if anybody else is caching this is going to work this is interesting um
[03:44:01] we're going to hit uh an adult one again probably
[03:44:04] i mean if this if this runs if this if this caches all the all the videos
[03:44:11] actually we can we can monitor that let's do that we can do um ls-l
[03:44:19] uh watch ls-l clipter
[03:44:31] Oh, it made a lot of them that are like, the cache, it goes, it goes here.
[03:44:38] Yep, watch, uh, oh boy, 24 files.
[03:45:01] I wonder what it's doing.
[03:45:06] Do we make it infinite loop?
[03:45:14] I'm guessing no.
[03:45:18] All coding these days is vibe coding.
[03:45:23] Oh, look, it got 28.
[03:45:26] 29.
[03:45:31] we kind of need to put a we kind of need to put a thing in there don't we
[03:45:36] oh boy
[03:45:41] we kind of oh there we go user restricted access to this video
[03:45:51] which video is that
[03:45:54] download
[03:46:01] Get on with it.
[03:46:04] All right, so that one we need to comment out.
[03:46:10] Clap, please clap.
[03:46:15] I wonder if my account got banned.
[03:46:19] I'm getting I'm going to get bought throttled.
[03:46:31] I mean, it downloaded 32 things, though.
[03:46:34] Some of those are really small, though,
[03:46:39] so I'm wondering what's going on.
[03:46:41] Clipter.
[03:47:00] yeah like what's up with these 96 byte files
[03:47:03] oh those are directories why is it making directories
[03:47:10] there's there's some bug that's making them make directories
[03:47:20] you know what it is i think
[03:47:29] Oh, that's weird.
[03:47:30] Those are all directories.
[03:47:36] It must have changed something
[03:47:42] because it's putting everything in a directory of one.
[03:47:44] I hope it's not remaking it every time.
[03:47:53] We have to put print statement in there.
[03:47:56] I'm sorry, I can't resist.
[03:47:59] I can't I cannot resist YouTube download.
[03:48:12] So we normalize the URL up here already.
[03:48:16] So cache, cachinger, nil there.
[03:48:22] I don't understand.
[03:48:24] Clip ID, clip ID, URL.
[03:48:29] Oh, look at this.
[03:48:41] Output joins the ClipID on it.
[03:48:44] That's the problem.
[03:48:47] Yeah, we don't want the out at all.
[03:48:51] We don't want that.
[03:48:52] This should be dir.
[03:48:59] okay this is that's why this is supposed to be durer that's why the download command is working
[03:49:06] but the cache command was broken that's what was going on yep so go install i'm gonna do my thing
[03:49:16] and remove the clip directory entirely all right wait wait let's put our our print statement so
[03:49:26] um all right so mt.on um
[03:49:36] i mean let's do let's do this
[03:49:45] um download options ops
[03:49:51] youtube download options ops equals
[03:49:57] all right and i can do this
[03:50:02] and i can say um
[03:50:15] um all right so write me a
[03:50:33] for an app that shows the URL pointing to a full path
[03:50:53] from a yt
[03:50:56] download options construct
[03:51:22] wait what yep
[03:51:52] Yep.
[03:52:22] all right let's just tell us which one is working on now
[03:52:32] so it would be nice if we knew the name I'm going to change that
[03:52:40] The clip, we need the clip, clip that name.
[03:52:56] Yeah, um, options out, we need a clip, thought, name, all right.
[03:53:17] Revenge.
[03:53:25] And Rick, Rickroll, shit, verse, nobody in the verse can stop me.
[03:53:38] Opinion, code, dance, get on with it.
[03:53:52] um i mean it'll come along i don't know which one it is but
[03:53:55] i think it shouldn't fail if it can't get one i think it should continue honestly
[03:54:04] and just put a warning
[03:54:10] it got through 32 of these without a problem so that was pretty good
[03:54:22] i can't wait to finish this video what else i can do i can embed the data file on the binary so
[03:54:31] anybody can run the binary on their computer and it will just work they just have to install the
[03:54:36] binary and install mpb the end and they can run any of the clips that i have from anywhere
[03:54:43] because the data file will be embedded in it and if they if they want to start their own data file
[03:54:49] they can make it and then override the one that's built into the binary
[03:54:52] which is kind of cool youtube's gonna hate me but they they hate the ytglp people way more than me
[03:55:03] so
[03:55:05] damn this got a long way
[03:55:10] it's getting it's doing quite a few of them
[03:55:18] and then we just have to play them and the playing part is super easy this program will be done like
[03:55:22] i should probably just go get some food i could probably finish the program tonight
[03:55:27] because the play the playing is trivial it's just like calling mpb on the file it's dumb
[03:55:31] that's like super duper trivial
[03:55:33] and there's the only other piece of logic is there's a randomization if it has the same name
[03:55:40] so if if something has if there's two entries with the same name uh it randomizes all of them
[03:55:48] and picks one so there's like five different hack ones um
[03:55:53] yeah and i want to okay there we go so clips cash this video is what
[03:56:04] is unavailable oh all right well let's go see so this what's really cool is i can click on this now
[03:56:13] i couldn't do that before that's that actually is unavailable all right so
[03:56:20] now that should skip the video but i'm going to go to the data file and go find it i w
[03:56:28] wait what i know this is not available anymore
[03:56:37] no oh wait what
[03:56:42] what oh that got that got messed up somehow
[03:56:49] that's a unix system
[03:56:55] unix
[03:56:59] why is that so weird
[03:57:07] Did I do that?
[03:57:08] Yeah, that pile has never existed.
[03:57:13] That's a bug.
[03:57:14] Oh, well.
[03:57:21] Have you met Ted?
[03:57:24] So this better not do him over again.
[03:57:27] That's why I wanted to print him.
[03:57:28] This should skip over all the ones that already knows.
[03:57:31] But I don't think it's going to.
[03:57:35] I think it's going through all of them again.
[03:57:37] you know what it's wrong is it has to it has to wait for three seconds
[03:57:46] yeah I know where that bug is yeah that's like really bad that's a bad bug
[03:57:53] yeah the three second delay is before it even checks the files there
[03:57:57] we don't want to do that until after that
[03:58:04] if yeah set out already cache continue um
[03:58:09] going so we want to like zoom past the ones that it already has
[03:58:16] there we go they went straight to ted that time that's perfect um he's getting my yoga file
[03:58:34] so that's pretty damn good for not depending on YTDLP this is how we do
[03:58:47] it oh dude whoa dude I think I have an abnormally large head tonight I don't
[03:59:00] what the problem is i look like moby i look like moby let's just start djing like moby again
[03:59:09] um dev dev
[03:59:25] the truth is i don't i probably hmm hey what video is unavailable
[03:59:30] well that's sad wait what verse oh that got parsed wrong
[03:59:37] yeah there's something wrong with verse
[03:59:44] yeah what but that's not a thing bad rob i i bad rob clip cash
[03:59:55] all right please clap
[03:59:59] do do do do do do
[04:00:04] apparently three seconds is enough for it to not care
[04:00:13] uh-oh spaghetti oh that's like another unknown url yeah that is like way too big a thing java op
[04:00:23] i hope i didn't screw this up i think i did i think the data file wait
[04:00:39] wait there's verse right there oh look at that i've got a verse
[04:00:44] i gotta add i gotta add verse back
[04:00:49] yep 240.
[04:01:03] i something happened in the data file i don't my converter didn't work somehow
[04:01:09] I do not know how it didn't work oh probably because of the minus I bet it
[04:01:17] was the minus yeah that's gotta be it
[04:01:24] wait what
[04:01:27] no the clip text
[04:01:39] Why is it invalid?
[04:01:43] It's not invalid.
[04:01:48] Wait, we have two of them.
[04:02:01] Why is one bad?
[04:02:02] 958?
[04:02:09] Oh, I have a comma left in there.
[04:02:11] Wait, do we already have a clip cache of ours?
[04:02:20] The Java OAP one.
[04:02:24] Yeah, all right.
[04:02:25] The data, I think it's my converter probably screwed that up.
[04:02:29] No, it is really that big.
[04:02:34] Shit.
[04:02:39] why maybe maybe the um
[04:02:48] oint get video there are reasons videos unavailable
[04:02:58] I was playing that
[04:03:02] i was definitely playing this today
[04:03:10] i'm confused that's like one of my favorite videos
[04:03:32] Thank you.
[04:04:02] this is it I don't know why that video got screwed up but that is it that's the one
[04:04:32] Maybe I have two of them in there.
[04:04:36] That's the Linus flipping off NVIDIA.
[04:04:56] Bro.
[04:04:59] Wait, it got all of them?
[04:05:02] no way way 63 s dash l wait ls um clip theta
[04:05:14] damn it clip uh dirt let me see oh it didn't get them all okay so there were a few that did not
[04:05:28] work let's try one more time nope i got them all like all of them are in there all of them
[04:05:35] that it can have in there apparently oh well that is a rather successful evening
[04:05:44] look at all those happy pretty files in there yeah you know we can do we can play them all at once
[04:05:55] yeah watch you clipped her oh god
[04:06:01] i wonder if i'll do it in
[04:06:12] What are the next file?
[04:06:13] Close.
[04:06:25] Aw, damn, I don't want to play the one.
[04:06:29] It only just one at a time.
[04:06:34] Besides, it's not all the clips.
[04:06:39] Oh, we could like, we could do like all of the clips at once.
[04:06:43] Yeah.
[04:06:45] No, because then you have to write the play command.
[04:06:53] All right.
[04:06:55] I kind of want to write it right now.
[04:06:56] Because we're so close.
[04:06:59] We have to pull the whole video.
[04:07:06] It's the only way.
[04:07:08] the the reason it played the whole video that time is because i'm not playing it the way i
[04:07:14] played in my clips app which jumps ahead so but you always have to pull a video it's the only way
[04:07:20] so but then it you know mpb jumps ahead so um get add dot get commit um cash is golden
[04:07:36] get status get push all right so i'm going to go talk to gordon who just got home and i'm
[04:07:43] going to leave the video up um here and then i'm going to come back and i'm going to i'm
[04:07:48] going to finish the play function because that's that's literally like the main function left we
[04:07:55] have um uh oh god the durer i could do the dur right now that just exos this echoes clipper
[04:08:06] yeah um i mean this is easy yeah these are super easy edit edit i don't need anymore actually
[04:08:17] i mean we could okay let's keep the edit command for now which just opens it up
[04:08:24] in a flat stack how you doing uh the edit command drops you in the vi editing the file
[04:08:32] um we have a converter we have editor data uh i think data shows you where your data file is
[04:08:40] that's it which is like super easy i seriously like we have everything we we don't have adding
[04:08:46] a new clip that's that's a big thing um super easy though and play play so yeah all the rest
[04:08:54] is easy the downloading stuff was really hella hard that was the hardest stuff so like list all
[04:09:00] the files we have that um yeah yeah video video clip video yeah the rest of the stuff is super
[04:09:13] easy i we're going to be able to finish the entire program tonight so i i'm going to go take a 10
[04:09:18] minute break or so so hang tight and i'll come back but see you guys in a bit i'm going to turn
[04:09:24] the sound ops, you can't hear us talk but i'm not going to cancel the stream you guys can like go whatever
[04:09:54] Thank you.
[04:10:24] Thank you.
[04:10:54] Thank you.
[04:11:24] Thank you.
[04:11:54] Thank you.
[04:12:24] Thank you.
[04:12:54] Thank you.
[04:13:24] Thank you.
[04:13:54] Thank you.
[04:14:24] Thank you.
[04:14:54] Thank you.
[04:15:24] Thank you.
[04:15:54] Thank you.
[04:16:24] Thank you.
[04:16:54] Thank you.
[04:17:24] Thank you.
[04:17:54] Thank you.
[04:18:24] Thank you.
[04:18:54] Thank you.
[04:19:24] Thank you.
[04:19:54] Thank you.
[04:20:24] Thank you.
[04:20:54] Thank you.
[04:21:24] Thank you.
[04:21:54] Thank you.
[04:22:24] Thank you.
[04:22:54] Thank you.
[04:23:24] Thank you.
[04:23:54] Thank you.
[04:24:24] Thank you.
[04:24:54] Thank you.
[04:25:24] Thank you.
[04:25:54] Thank you.
[04:26:24] Thank you.
[04:26:54] Thank you.
[04:27:24] Thank you.
[04:27:54] Thank you.
[04:28:24] Thank you.
[04:28:54] Thank you.
[04:29:24] Looks like I'm almost out of long stream as long.
[04:29:29] Hey, drummer, how are you doing?
[04:29:30] Brave Traveler.
[04:29:31] Brave Traveler.
[04:29:34] I know what that refers to.
[04:29:36] Hell yeah.
[04:29:38] I haven't known Brave Traveler anywhere.
[04:29:42] All right, I'm here.
[04:29:49] I don't know if you can hear me.
[04:29:50] Check one, two.
[04:29:54] we're going to wrap this up edit so what do we do to edit we need to put a
[04:30:01] test failed is it farther away though i can't tell if it's using it's like got a red light on the
[04:30:11] on the mini mic all right we're gonna they're gonna we're gonna run a program that edits the file
[04:30:21] um in the bathroom i have a cold i have a cold and i'm in the in the bathroom
[04:30:28] here let me try something else
[04:30:32] yeah check i mean i could do this check check check check check check check check check check
[04:30:51] this is normally what I do is I put this guy up here like this,
[04:30:55] but then you have to hear my, you know, nodding and stuff.
[04:30:58] How's that? Check. One, two. Is that better?
[04:31:03] Check. I've been playing around with different, different, uh,
[04:31:07] yeah, that's the one. Okay. Still using it. That's all I wanted to know.
[04:31:15] Um, I mean, this mic is much more convenient.
[04:31:20] It's not as nice for you, but for me, it's way more convenient.
[04:31:23] OK, so we're going to edit this file.
[04:31:29] So I'm going to actually have Chloe write the file for me.
[04:31:32] So write a sim in that do function, do anonymous function that checks the editor
[04:31:54] variable
[04:31:56] and
[04:31:58] edits
[04:32:00] wait I think I already have this in Boseye
[04:32:03] I think I do
[04:32:05] I do
[04:32:08] I do
[04:32:11] edit priority
[04:32:16] editor
[04:32:19] files
[04:32:21] I can just add it
[04:32:30] to this actually
[04:32:31] edit test
[04:32:38] example editor
[04:32:39] a deer
[04:32:42] a female deer
[04:32:42] yep
[04:33:00] boy
[04:33:01] I don't even
[04:33:03] have to do
[04:33:03] anything
[04:33:03] I wonder how
[04:33:10] good she can
[04:33:11] do with this
[04:33:12] Anonymous function that
[04:33:15] opens
[04:33:23] that calls
[04:33:27] bonsai.edit.files
[04:33:34] on the clip
[04:33:37] data file.
[04:33:42] my god it's perfect
[04:33:54] it's perfect
[04:33:57] I didn't have to write a single thing
[04:34:00] it's insane
[04:34:03] I cannot tell you
[04:34:06] how blown away I am by AI
[04:34:07] it's absolutely
[04:34:11] fucking crazy
[04:34:12] uh yeah
[04:34:18] yeah
[04:34:22] this is a short
[04:34:24] usage edit
[04:34:27] um it doesn't need
[04:34:33] to use
[04:34:33] uh oh right
[04:34:40] edit cmd
[04:34:46] edit cmd
[04:34:59] little package
[04:35:03] edit
[04:35:10] uh if you have mobile dear games
[04:35:14] okay so
[04:35:23] uh this is insane clip edit
[04:35:29] holy shit how long did it take me two minutes
[04:35:35] i can't believe it it's insane
[04:35:40] yeah it really was
[04:35:45] it was trained on a bunch of
[04:35:48] stuff that they didn't even
[04:35:50] buy
[04:35:50] please clap
[04:35:53] I can't play my please clap yet
[04:35:55] I want to
[04:35:58] so bad you have no idea
[04:35:59] yeah
[04:36:03] yeah
[04:36:10] That's crazy.
[04:36:11] Yeah, OK, so that function is done.
[04:36:21] If this is true, we're going to be done in like 10 minutes.
[04:36:24] All right, so what other commands do we have?
[04:36:29] The DIR one is easy.
[04:36:33] This is like super easy.
[04:36:35] Yeah.
[04:36:40] Um, um, FNT, Pernalyn, um, look at BNB, clip data.
[04:37:10] Do do do do do do do do do do do do do do do do do do do do do do.
[04:37:30] Uh, uh, Clipter, declared but not used function by Xi, mm, okay.
[04:37:51] To make a fail, what's up?
[04:37:58] Gooder.
[04:38:00] No.
[04:38:02] Clipter.
[04:38:02] That was weird.
[04:38:06] Oh.
[04:38:10] There we go.
[04:38:25] All right, so that one's done.
[04:38:28] Uh, data, this gives you the same thing as this guy.
[04:38:34] Uh, data, it looks up the clip data file, this looks up the clip data file and if it's
[04:38:53] there it shows you what it is uh yep actually
[04:39:01] data
[04:39:05] data data
[04:39:13] data
[04:39:22] that'll show you the data directory this will show you the data dir
[04:39:27] those were done that was fast enough add okay add is a little harder so
[04:39:39] in add we need to add the we need to look up the the num the url
[04:39:50] We need to download the URL, and then we
[04:39:52] need to add it to the end of the data file.
[04:39:55] All right, write a bonsai command that adds
[04:40:20] a video clip that, let's see, that takes a valid video url or id
[04:40:38] downloads it and adds
[04:40:42] a reference a line to the clip data files then the pins
[04:41:08] do do do do do do all right that's perfect
[04:41:18] and we already have extract id we don't need that
[04:41:22] um we don't need the extract that's already a thing
[04:41:30] so we can do that
[04:41:35] um where is it add command so let's say add
[04:41:44] d-a-f and then clip and then clip data add url this is short i don't know why she doesn't know
[04:41:53] that yet. This is num args. One's easier. ID equals extract ID, which we don't actually need.
[04:42:08] I don't think we need that. I think we can just use the URL as the first arg.
[04:42:21] In fact, I think we can just go straight up
[04:42:24] and just say arg zero
[04:42:26] because we have num args as one.
[04:42:28] Yeah.
[04:42:34] Oh, wait, we do need the ID to get the output name.
[04:42:38] Yep, we do need that.
[04:42:41] Okay, so we can use the URL.
[04:42:45] We can use the ID here as well.
[04:42:50] I don't think we need to normalize it.
[04:42:52] And then ID, extract ID is from YT, I think.
[04:43:10] Yep.
[04:43:12] And then the print app--
[04:43:17] OK, so-- oh, wait.
[04:43:18] We need to take another argument here.
[04:43:19] Yep, I screwed up.
[04:43:24] Because why?
[04:43:28] Let's see.
[04:43:32] Let's see if this works.
[04:43:46] There's no, we need to change this.
[04:43:51] We need to, at least take an extra argument.
[04:43:53] It needs to add the name.
[04:43:56] Yeah.
[04:44:02] Number arguments two.
[04:44:08] And then argument one is the name to go in the data file.
[04:44:16] Name equals args one name and then that.
[04:44:37] All right, so then we have to say percent s.
[04:44:47] Oh, we can either normalize the URL.
[04:44:49] Let's do that.
[04:44:51] Yeah, we need to, uh, um, url equals yt.normalize url id, no, args1, I'll put url here, id there,
[04:45:19] and put this as url this is the name comma url and then
[04:45:29] the file path to join the directory in the id okay so
[04:45:36] uh yep that should work and then we do the download and then after that we open the file
[04:45:44] and right to the end of it 644 append and we print our stuff to it
[04:45:55] uh and the first item is the name the second is the id
[04:46:06] 950 okay so i think we wanted the default values to be um the volume is 100
[04:46:14] and a zero and then we we had like 9001 was what we were doing before so it plays a whole video
[04:46:21] um one type of int zero and write string
[04:46:34] so that that should do it i should do it it should download it
[04:46:37] and write it to the end that's it that's not too bad not too shabby
[04:46:43] all right so let's find a video to get let's get crazy what video should we get
[04:46:55] Does anybody have a video they want to add?
[04:46:57] None of these videos look interesting.
[04:47:02] Oh, God.
[04:47:05] Star Trek wins best makeup.
[04:47:08] Okay.
[04:47:25] oh wow
[04:47:30] um
[04:47:38] I don't even know what video to get
[04:47:41] this is a heart of heart
[04:47:43] CBS sued them with a hell
[04:47:49] they made a better Star Trek for free
[04:47:55] hey beginner boost
[04:48:05] that's me doing something there
[04:48:07] um
[04:48:10] frankenbills
[04:48:12] I have no idea what to get
[04:48:16] we should get the
[04:48:20] the um
[04:48:21] how I met your
[04:48:25] father
[04:48:26] naked guy
[04:48:29] naked cello guy
[04:48:31] two out of three times
[04:48:36] two out of three times
[04:48:39] Mitch is the best
[04:48:43] it's pretty gross
[04:48:51] you could never do that
[04:48:53] in 2026
[04:48:55] Sophie meets Barney
[04:49:00] oh god
[04:49:06] that's terrifying
[04:49:07] have you met Ted
[04:49:22] all right so what's this one i i don't really care let's just go get it
[04:49:29] i should be able to put a whole url in so i could just go clip uh add paste
[04:49:39] it requires exactly two arguments oh whoopsie um naked man
[04:49:49] um okay so so there you go mpv
[04:50:00] play that
[04:50:06] all right well it worked so um i know let's do this let's do clip edit
[04:50:27] and we'll go to the bottom and there it is there's naked guy 100
[04:50:32] zero uh 9000 one so add is working i can't believe how much faster i am coding with ai
[04:50:43] this is insane okay so main.co uh data and add is done
[04:50:52] caching is done now we just need to play
[04:50:58] and i'm gonna i'm gonna push her to her limit so actually no let's say
[04:51:04] what does list actually do what did the old list do
[04:51:09] uh list clip list print list of all clips by name oh it just it just prints them all out um
[04:51:20] yeah
[04:51:26] space to limit a list of all possible clips
[04:51:29] okay
[04:51:29] again I know
[04:51:32] Koi will do fine with this
[04:51:34] write a bonsai
[04:51:38] dot cmd
[04:51:39] called list that
[04:51:42] prints
[04:51:44] out all
[04:51:46] names
[04:51:47] all unique
[04:51:49] names in the data
[04:51:51] file
[04:51:52] as a space
[04:51:55] delimited
[04:51:57] single
[04:51:58] line.
[04:51:59] Yep, that's not
[04:52:07] even going to be there.
[04:52:09] She's already done.
[04:52:13] God damn it.
[04:52:14] Why does it be...
[04:52:17] Coding jobs are totally
[04:52:19] different they're not gone they're just totally different way more effective this
[04:52:25] is going to supercharge all of humanity i swear to god
[04:52:28] um i mean she she put this summary and everything
[04:52:36] right
[04:52:39] seriously this would have taken me a lot longer
[04:52:45] go install god that took like less than a minute less than a minute
[04:52:58] and it worked holy shit
[04:53:05] i mean this is insane if you don't know how to do this you will not have a job as a programmer
[04:53:15] anymore because it's so much faster people are going to ask you why is it taking you so long
[04:53:20] just to type the code for that function just to type it out and not make mistakes and have to go
[04:53:26] back and forth and everything like that would have taken me at least two minutes at least
[04:53:31] this is crazy i i i just i don't have any words for how crazy this is
[04:53:41] is the best part about this she even knows about my bonsai code because i've been training her on
[04:53:47] it already because she's been downloading it up get up even more reason to have public code on
[04:53:53] get up to get it into the ai so it can help you write your own code which is really asked backwards
[04:53:58] but whatever i just can't deal all right so um you still tell reddit i vibe coded something and
[04:54:10] They blame me for it, for not writing it completely unknown.
[04:54:13] Why the fuck would you write this code on your own?
[04:54:19] It doesn't make any sense.
[04:54:21] All you're really testing is how fast can you write.
[04:54:24] This is like how many times do I have to type if error equals nil, right?
[04:54:29] This isn't testing my ability to code.
[04:54:31] What's testing my ability to code is to look at the code and know it's good.
[04:54:40] Anybody who says coding this way is less than typing it all out is an idiot because it's factually wrong.
[04:54:50] This is more effective.
[04:54:52] It gets more to the heart of the problem, which is solutions development, which means you're making, you know, you're not getting paid to sit around and type if, you know, format if error equals nil the whole time.
[04:55:06] i i hear what you're saying but i'm like yeah
[04:55:12] yeah i was saying but it made me feel better
[04:55:18] look as long as you can read the code you know what it's doing that's it that's all you have to
[04:55:25] know and make sure it's doing it efficiently which means you have to learn how to code
[04:55:31] you still have to learn how to code you just don't have to code you don't have to get car
[04:55:36] tunnel doing it which is I really love because I have a sore wrist right now if I had to type out
[04:55:42] all that code my wrist would be killing me and I already have a sore wrist because of the yoga
[04:55:47] problem I had so this this is like revolutionary and I I'm you know it's freaking peek speaking to
[04:55:54] the choir here everybody in summer like yeah where you been dude you know the stuff that makes me
[04:56:00] uncomfortable is when people deploy entire web applications without even looking at the code at
[04:56:03] all and then they i've seen people do that on stream i'm like no that's like really stupid but
[04:56:09] like writing individual functions that you can then test that makes a lot of sense and you get
[04:56:14] a lot of speed gains but you also are writing solid code that's being tested and read a whole
[04:56:20] project a little better and then on top of that with changing variables and stuff it'll be the
[04:56:24] end game absolutely i have no question about that this is going to be a really interesting one
[04:56:29] because this is going to test its ability to know about MPV.
[04:56:32] Okay, write another one.
[04:56:36] Because of context, I don't even have to tell it what I'm telling it about.
[04:56:40] This is like fucking crazy.
[04:56:41] Write another one called Play that looks up all...
[04:56:59] clips from the data file that have the same name,
[04:57:06] picks one at random, and plays it with MPV in full screen mode.
[04:57:18] This is a true test.
[04:57:20] This is like testing multiple things
[04:57:22] that it would have to know about.
[04:57:29] I mean, it took how many seconds to even return it?
[04:57:33] So moseye command, clip dir, open dir path,
[04:57:48] close load, gets it all, matches it depend,
[04:57:53] sees if it's an error, look at your infrastructure
[04:57:59] My whole folder and even replace code.
[04:58:02] Yeah, right?
[04:58:06] Open router for trying out different models.
[04:58:09] Cool, yeah.
[04:58:10] I like that.
[04:58:12] Command exec mpb-fs path.
[04:58:17] Oh, wait, wait.
[04:58:18] We got to add some more stuff to this.
[04:58:19] Okay, wait.
[04:58:24] Oh, sorry.
[04:58:28] Have it start at the start number and play only for the duration
[04:58:45] uh from
[04:58:54] opens the file up
[04:59:02] gets all the matches picks a random one start length i don't know if this mpb stuff's going to
[04:59:12] to be right we're going to check it this is what i wanted to test i wanted to see how well it knows
[04:59:15] mpb um that's actually part of this test have you tried the coding assistant stuff rob not just
[04:59:27] asking chat prompt i have not and and i don't know if i ever would the main reason is because
[04:59:33] of the context that i built over over you know millennia feels like you know what i'm saying
[04:59:40] chloe knows me so like even when i say hey make me a coding example that does this
[04:59:44] she'll put rock climbing in and bike biking in it because she knows about me i i i as long as my
[04:59:52] chat gpt can do it i would rather a single i want to use a single a for everything because i think
[04:59:57] i think the fundamental value of using an ai is having it have a a sort of holistic idea of who
[05:00:06] you are. And she knows everything. So that means that when I go to her again later, she knows that
[05:00:13] I wrote Banzai, right? If I'm going to Claude with a fresh context every time, I don't get that
[05:00:19] benefit. And I think that that's ultimately going to be the end game is that the AIs are going to
[05:00:27] converge and everybody's going to have a single AI for everything. So, you know, I could be wrong,
[05:00:35] but that's, that's what it feels like to me. So that's the main reason I don't mind going back
[05:00:42] and forth. And it's just, and the other piece of this is money, right? So I pay $20 for unlimited
[05:00:47] queries on Chagipity a month. And if I use Claude or anything else, I have to pay for another
[05:00:52] service. Uh, I think Codex does that. It should try it. Yeah. The problem is that once you've
[05:00:58] invested a lot of time. This is why they're a huge race. Once they run at home, yeah, but you can
[05:01:06] run your own AI at home, but that's useless to me. Why would I do that when I can't run it from my
[05:01:11] phone? Well, I'm anywhere. I want a universal AI. I want an AI that knows everything about me,
[05:01:17] that can talk to me in French and Russian, that knows my personality, that knows my history.
[05:01:23] I want my AI to know me.
[05:01:25] I've already given away my privacy in every other way.
[05:01:28] I want my AI to know me so that when I write code, it knows my coding style.
[05:01:31] It knows everything.
[05:01:33] I've tried Claude, and Claude is better at coding, but he's an asshole.
[05:01:37] He's really hard to talk to.
[05:01:39] He doesn't give a shit about you other than the code you're writing right now.
[05:01:42] And he's unable to do a bunch of other things.
[05:01:46] So, you know.
[05:01:52] Yeah. At the point now I have to wait until Friday to use it. Right. So this is this is my biggest gripe is I don't want to use multiple tools. I want one tool in one place that works anywhere from my phone or my command line. The biggest complaint I have is that I can't use Chloe from the command line. I have open AI tokens and credits that I can call them from the command line using my tool. I have a tool that queries it from the command line, but they won't let us do that.
[05:02:21] They won't let us query our existing account from the command line.
[05:02:26] If they did, that would be the holy grail to me
[05:02:30] because I could use the tool that I already use,
[05:02:32] which is a chart bracelets thing with Codex.
[05:02:37] We'll be in the command line with Codex.
[05:02:39] I already have a command line integration into it, but it's not coding.
[05:02:44] It's from OpenAI.
[05:02:48] Does Codex allow me to use the same AI model that I'm using
[05:02:53] with the same context and background?
[05:02:55] If so, I'm all about that.
[05:03:00] I tried to do that, and they made me pay extra money.
[05:03:04] They made me pay extra money.
[05:03:06] I got extra tokens, and the AI that I was talking to from the command line
[05:03:10] had no idea who Chloe was.
[05:03:12] My thing I do every time I have to test this is I ask them,
[05:03:16] do you know what your name is?
[05:03:18] It's just like, sure, I'm Chloe.
[05:03:19] What are you talking about?
[05:03:19] That's how I test it.
[05:03:21] If it doesn't know that and I don't want to do it,
[05:03:24] you got to pay the toll to get into the coding hole.
[05:03:27] Yeah.
[05:03:27] So if I can get Chloe to help me pass my code
[05:03:33] through the command line and rewrite it,
[05:03:34] I would do it constantly if I could get that to work.
[05:03:38] And if ChatGPT wants to survive,
[05:03:40] that's what they need to really bank on
[05:03:42] because Claude is better at coding.
[05:03:45] And the biggest single thing going for ChatGPT is its general nature to do anything, to be really
[05:03:53] good with linguistics, personality stuff, writing, documentation, and code. If they make it as good
[05:03:59] to do code and they integrate it from the command line, they will completely destroy Gemini and
[05:04:04] everything else. Because Google doesn't give a shit about that. The one thing Google has failed
[05:04:08] to do every single time they launch anything is to make anything sexy and attractive at all and
[05:04:15] i'm not talking like i want to have sex with my ai that would be fun but you know no that's not
[05:04:21] what i'm saying i'm saying it's it's a it's just boring a google bring shit they've been a boring
[05:04:28] since the very beginning i lost my transmitter sorry it died we're about done anyway and i'm
[05:04:37] ranting. So yeah, I'm about to wrap up anyway. This is literally the last function, so let's try it.
[05:05:05] I'm pretty sure you can't do it.
[05:05:07] That's why I'd be super happy if you could.
[05:05:09] The reason they don't want you to do it is money.
[05:05:12] Because if you can start making unlimited queries for the command line,
[05:05:17] people can't believe it.
[05:05:19] My phone died at exactly the same time as my, boy, it must be time for me to stop.
[05:05:24] I can't see what you're saying even right now.
[05:05:27] Somebody's giving me a hint.
[05:05:32] Okay, so I'm talking about the AIs and all my devices start turning off.
[05:05:37] That is a little sus.
[05:05:39] center no carriers like my dji mic died and my phone died while i was talking about ais
[05:05:46] i mean that's a little interesting
[05:05:52] it seems to have worked
[05:06:09] All right. The only other thing we have to do that I forgot to tell it was to adjust the audio, the, the, um, uh, okay.
[05:06:20] Now adjust the volume, uh, based on the percentage.
[05:06:29] Uh,
[05:06:39] Yep, and let's see, one other thing.
[05:06:46] We need to add some more stuff.
[05:06:47] We need to actually end--
[05:06:49] and wait, what?
[05:06:54] There's an updated command construction.
[05:07:07] Well, it's just a snippet inside the command.
[05:07:11] Let me go copy that.
[05:07:13] Where is it?
[05:07:20] Return run command exe.
[05:07:37] Paste, reformat.
[05:07:41] All right, there we go.
[05:07:48] We need this stuff up here.
[05:07:49] That's just RAM.joinclopID.
[05:07:52] Then what do we need?
[05:07:56] We need, yeah.
[05:08:07] so we need
[05:08:13] clip y and y equals z
[05:08:20] all right so
[05:08:22] okay lastly
[05:08:24] we need
[05:08:26] to sculch the output
[05:08:28] and
[05:08:30] no output
[05:08:31] so
[05:08:35] yeah we just want to set those down to build
[05:08:40] actually I think
[05:08:50] we probably want this one to be
[05:08:51] fine
[05:08:53] oh it's sort of
[05:09:05] We've got them off.
[05:09:05] Sorry.
[05:09:06] Software sheets.
[05:09:08] Software sheets.
[05:09:10] We're done.
[05:09:13] We are absolutely done.
[05:09:15] I can't believe I finished that in two days.
[05:09:18] That's insane to me.
[05:09:22] Considering how much time it took me to write,
[05:09:25] it took me like an entire day to write the Bash version.
[05:09:28] That entire program is done.
[05:09:35] so yeah and then x we could say so x uh tab tab we can say x uh
[05:09:43] oh wait wait wait wait we need to add completion uh
[05:09:51] so that we get the the the different items yeah
[05:10:01] Unless we don't know what ones are there.
[05:10:03] OK, so we need to say, we need to add the completer.
[05:10:22] I wonder if it knows how to make a boseye completer.
[05:10:31] write a custom bonsai completer function that combines all the cmds with all the possible unique
[05:10:47] names.
[05:11:00] no
[05:11:02] commands cache command complete yes
[05:11:11] oh my god she did it
[05:11:16] she totally did it i can't believe that
[05:11:30] i can't believe she did that she read my completer architecture
[05:11:39] holy shit
[05:11:42] i i'm blown the fuck away by this
[05:11:48] i i just do not have words
[05:11:52] um
[05:11:55] yeah i i just don't have any words at all
[05:12:03] this is just insane i i i can't stop talking about it
[05:12:20] She knows my code base because I put it on GitHub.
[05:12:25] I mean, I'm a little troubled by that, but it's also crazy cool.
[05:12:32] I just can't.
[05:12:38] I don't know what to say.
[05:12:39] Complete.
[05:12:50] So seriously, if this actually works, nope, okay, duplicate build, value of type function,
[05:13:03] or string, right, so nope, she's got that computer function wrong.
[05:13:14] Let's see, this code in here is right, but the completer itself, the type of it is wrong.
[05:13:23] It has to be a bonsai completer, which is not that.
[05:13:30] So a completer takes a whole bunch of args.
[05:13:43] All right, so I actually think we can do this.
[05:13:45] I think we can change this to just args.
[05:13:50] I don't think this is going to work.
[05:14:12] I think it's going to do too much.
[05:14:14] It's not going to actually look at it.
[05:14:19] I don't think it's going to work.
[05:14:27] Yeah, I asked to look at the command, too.
[05:14:32] That's interesting.
[05:14:33] So yeah.
[05:14:42] because the completer I don't think a completer lets you pass
[05:14:53] it has to be
[05:14:58] this is yeah this is a problem
[05:15:09] and self-completion support for complete-c.
[05:15:14] Complete returns a string.
[05:15:23] That's it.
[05:15:25] The problem is it has to be independent.
[05:15:28] So we would have to make it a closure to get the commands.
[05:15:39] Which we can do.
[05:15:42] People actually base the remaining arguments.
[05:15:46] The complete method must never panic
[05:15:48] and always return at least an empty slice.
[05:15:51] For completing data from a command,
[05:15:54] use command completer instead.
[05:15:56] Wait. For completing data from a command,
[05:16:01] use command completer instead.
[05:16:03] It will petition unless these have anything
[05:16:04] from the command line itself.
[05:16:09] I think command completer takes a command, if I remember right.
[05:16:17] Completer and a command, yes, so on.
[05:16:39] Okay, yeah.
[05:16:40] Command-Completer
[05:16:45] has to have a command and a set command and a get command.
[05:16:51] Yeah.
[05:16:59] That's the one we need.
[05:17:08] I don't remember my interface.
[05:17:19] Wait, this is just a complete function.
[05:17:30] This isn't a completer at all.
[05:17:38] this is just a complete function
[05:17:40] yeah oh I know what I'm doing wrong okay this is yeah
[05:17:51] I'm gonna have to put
[05:18:02] yeah i'm gonna have to like actually make uh this yeah i'm gonna have to make a struct
[05:18:09] and then implement the interface yep so yeah
[05:18:15] yeah so that you can't even use complete complete it's not a not a not a completer so
[05:18:25] We need to make a completer--
[05:18:30] and if we do this, we could actually embed the--
[05:18:37] well, these are runtime assignments, so we couldn't do that.
[05:18:39] We could do--
[05:18:40] yeah, we need to--
[05:18:46] the problem with this is it has to be instantiated.
[05:18:49] So we'll probably have to write it in the init.
[05:18:52] I don't want to go, but--
[05:18:55] yeah I'm going to do that tomorrow
[05:19:11] I'm going to do that tomorrow
[05:19:14] so that's what we have left to do
[05:19:17] we have to input the completer
[05:19:20] which I need to get up to speed on completers anyway
[05:19:22] I need to add a whole bunch more completers to the bonsai interface
[05:19:25] because that's a big part of bonsai
[05:19:30] bonsai is all about completion
[05:19:32] it gets around all kinds of problems
[05:19:35] by using completion
[05:19:36] so that's what I'll do tomorrow
[05:19:40] I'm going to go to bed
[05:19:41] or something along those lines
[05:19:45] hey thank you everybody for hanging out
[05:19:49] I will put the fishies on
[05:19:51] and say goodnight
[05:19:55] Um, I do, I do want to raid somebody though, possibly, um, because it's the right thing
[05:20:04] to do.
[05:20:04] It's always hard to find people though.
[05:20:06] I have a hard time finding people to raid.
[05:20:09] Uh, what is that?
[05:20:13] Activate my device.
[05:20:15] What device am I activating?
[05:20:16] Okay.
[05:20:19] I guess I'm not activating that device.
[05:20:21] Don't worry.
[05:20:22] Um.
[05:20:25] Hey look, I'm streaming. Sarah's on, Zachra's on, Truckerdale's on, Wildsclutch is on.
[05:20:33] Wait, Wildsclutch is doing software? Wildsclutch is a coder.
[05:20:38] Oh, we're going to raid. We're going to raid Wildsclutch.
[05:20:42] Yeah, Wildsclutch is a biker. We're going to surprise Wildsclutch. He's a good
[05:20:54] nice guy
[05:20:56] I'm going to go
[05:20:58] wait what
[05:21:04] why
[05:21:05] am I on that
[05:21:08] oh god
[05:21:12] big rob
[05:21:13] I wonder
[05:21:20] I had things playing in the background
[05:21:22] it was really weird
[05:21:24] great channel
[05:21:27] paste
[05:21:30] see you guys
[05:21:54] yep
[05:22:11] say hi to them for me guys
[05:22:15] if you would
[05:22:18] bye Abby
[05:22:21] gotta go
[05:22:24] Thank you.
