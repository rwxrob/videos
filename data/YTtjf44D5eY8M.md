# Active IRL Development: Setting Up Android Studio and the Emulator for Kotlin on WSL

Rob plans the Kotlin Android client for a live-streaming IRL app alongside a Go daemon and a PWA, sets up repo rules for the AI agent, and discusses Claude usage limits and AI slop. Rob then has the agent install JDK 21, the Android SDK and Android Studio on WSL2 with KVM, and gets an Android emulator running and scaled on screen.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Intro and live session notes
3:08 Project status and Android plans
9:00 Licensing and business model thoughts
12:06 Project structure for Kotlin, Go and PWA
21:00 Git rules and agent safety
30:00 Agent rules and first PR
33:00 Goal: get Kotlin development running
36:00 Agent plans Android SDK install
42:00 Claude subscription limits and usage
51:00 Status line and Android versus PWA
57:00 Installer script and dependencies
1:06:20 Chat questions about AI slop
1:15:00 Rapid prototyping versus unchecked output
1:18:10 Back to setup and checking KVM
1:21:00 OpenCode output and shell group changes
1:27:10 Studio launcher in dotfiles
1:30:00 First emulator launch under WSL
1:36:00 Emulator running and scaling in OBS
1:42:00 Wrap-up and dotfiles check

`#android #kotlin #wsl #androidstudio #livestreaming #ai #linux #devtools #activeirl`

## Category

Science & Technology

## Transcription

[00:00:00] all right we are here doing an active session and i just i just want to say at the beginning
[00:00:09] of this mod that this is a live session and there are probably going to be very few pauses
[00:00:17] so there's going to be big long periods of nothing happening i've decided to keep the
[00:00:24] community chat on the screen for these if something unfortunate happens I guess
[00:00:32] I'll just clip it out but there is some there is some music playing right now
[00:00:38] that's not going into the into the mud we've a lot of a lot of this initial
[00:00:44] design and time has been spent making decisions about how to develop the thing
[00:00:51] where to put it and everything so i'm going to run through a summary of what we've covered already
[00:00:56] really quick at the beginning of the video and and hopefully i can do that in under five minutes
[00:01:03] but we'll see so just as a reminder we are making uh nomad irl into something that's more streamlined
[00:01:16] for active irl there's other videos about this um the architecture we're going to have
[00:01:23] the active irl daemon that's going to run it's written and go it runs next to obs on a desktop
[00:01:27] system uh assuming a desktop system it could be in the cloud as long as it's got every you know
[00:01:33] obs on there and it runs next to obs it it connects to obs over web socket versus v5
[00:01:40] and it authenticates using the using websocket api and json so that means it can control obs
[00:01:48] including restart obs which is critical because obs is frequently gets hung um we decided after
[00:01:56] a lot of debate i mean i i decided not to upload the video that we're going to have two clients
[00:02:04] we're going to have a pwa that already had i've already proven it works i have it
[00:02:09] and that will work on iphone or a web browser um and that will be a really great backup so
[00:02:17] you'll always be able to go to the pwa and and and and mess with it
[00:02:22] the pwa view can also be used inside of other things like like uh like uh an obs doc
[00:02:33] um so if you want to control those things you can run it as an obs dock you know inside of your obs
[00:02:39] if you if you're using a single monitor like i am and you want to have that all that ability inside
[00:02:45] of it and but the primary application will be kotlin and the reason for that is so that we can
[00:02:53] background it and have gps and web sockets still communicate which turn off uh if you don't use
[00:02:59] column. That means that we're going to have to add things that don't exist now, like TTS library
[00:03:08] and stuff like that. And that's it. There's no plan to make an iOS native app. We already have
[00:03:19] go service scaffolding for obs we also have most of the api done uh all the endpoints have been
[00:03:30] created those are just going to come over from nomad that includes admin um which is the main one
[00:03:37] um you know this app this management app lets you change all kinds of stuff topics titles
[00:03:47] categories in fact one of the the coolest pieces of nomad irl is is you get a drop down list of
[00:03:53] previous titles and if you change those titles it automatically changes all the tags and category
[00:03:57] that goes with it um there's there's no tool out there right now that does that that's one of the
[00:04:03] reasons it's nice to have it for management even if you're doing desktop streaming
[00:04:07] we'll be doing gps forwarding to rtl which has already been worked out that code already exists
[00:04:15] um that is coming from the server so the gps comes from the app and then the app sends it off
[00:04:25] there we did an extensive amount of research about what it would take to add
[00:04:31] the biometrics that come from garmin watch or a garmin head unit for example
[00:04:36] this is for active iRL streamers many of whom want to see power and speed and all that
[00:04:43] i talked at length about adding latency uh calculations so that these numbers are actually
[00:04:49] accurate and match the video they aren't in any other solution so far so that is on the list we
[00:04:57] don't have this whether we don't know whether we're going to use garmin iq uh connect uh iq for
[00:05:03] that communication we're going to go directly to the sensors and just pull it into the app
[00:05:09] um that is a a next phase thing um but it is a a very important part of what will eventually land
[00:05:21] in active iril um it's one of the main motivators for making it so the distribution and licensing so
[00:05:31] this this is something that came up yesterday senor i gotta give you credit for bringing this up um
[00:05:39] So, we had somebody notify me that in 2027, which is a month away, app a month away,
[00:05:50] that I'm going to have to pay and sort of dox myself to Google in order to use Android at all.
[00:05:58] And as much as I hate that, I have to accept that, that that's the way it is.
[00:06:08] It's just too much hassle to go against that.
[00:06:10] We got really fired up yesterday and I was ready to throw out Android and iPhone and just make it for some kind of phone that's open source.
[00:06:20] But that is like so 0.01% niche that nobody's ever going to use that.
[00:06:26] It actually did inspire me to potentially make a device for live streaming that is a head unit.
[00:06:37] And I know that I've talked about putting hardware development skills in my skill stack.
[00:06:45] And as a long-term five-year plan, I would really, really love to make a device that
[00:06:58] that sole purpose is to act as a you know the head unit or active IRL streaming
[00:07:08] it just needs to be able to talk to the internet and so there is a possibility that I might try to
[00:07:19] actually make a hardware device a very minimal hardware device that would do that I mean I know
[00:07:24] that's like ridiculously complicated to even begin to think about that but um now that we're starting
[00:07:30] to see all the hullabaloo about getting rid of electron with rune on rust and and other things
[00:07:38] and different platforms and you know it it very very well might be possible for me to produce
[00:07:47] devices for live streaming that are uh tied closer to bella box and and you know develop
[00:07:57] hard actual hardware for live streaming that's got the things that you need the screens on there
[00:08:03] that you need and i mean there's been a lot of experimentation in our community with this kind
[00:08:09] of thing we senior has also been um experimenting with running bella box entirely the the linux
[00:08:16] uh os image for bell box on i think pixel hardware so this is something i'd like to
[00:08:25] consider eventually but for right now i just have to make the kotlin you know client and pay it and
[00:08:30] if people don't want it if they don't want to you know do that that's fine um i've also decided it's
[00:08:35] not here it's a business decision but i'm actually going to charge for the active viral app in the
[00:08:41] play store but i'll also make it available for free so if people want to support me and they
[00:08:48] want the convenience of just installing it from the app store they can pay the two to five dollars
[00:08:52] or whatever it is and and you know that'll be a minor a minor amount for that um i don't know if
[00:09:00] it'll be a subscription or not uh probably will be though and if people that people have problems
[00:09:08] with that business decision you know they can easily find the free version and download it that
[00:09:14] way or they can use the pwa if they want the source code is entirely going to be open um
[00:09:20] i've decided to probably change the license on the software to gpl2
[00:09:27] or three or some form of license that is not that does not allow people to put my application
[00:09:35] in a product um that can be sold and i i really really don't want
[00:09:43] the apple situation where apple stole free bsd and nobody knows it exists and that they made it um
[00:09:52] for this particular application so and this and this is one of the cases where i don't want a
[00:09:58] company to use my stuff i i think you should actually use apache for most licensing because
[00:10:04] that allows you to use your software at your own place of employment if you didn't do that you
[00:10:09] couldn't use your own software because your company wouldn't let you use the software that
[00:10:14] you wrote that you want to use at your company that's why bonsai is apache but if you're making
[00:10:20] something that you own and you really don't want a company to take it over and release it better
[00:10:28] than you you have to do one of the more viral licenses like apero or or gpl v3 um
[00:10:38] so that's kind of where we're at on that anyway so or some proprietary license um
[00:10:48] github releases plus subteniums uh yeah agpl daemon with the app proprietor separately okay so
[00:10:59] um the ferro gpl license says that anything that uses the api uh must also be open so that means
[00:11:09] if somebody else makes a better client for this server and they use this server they've got to
[00:11:16] provide that free and the reason for that is because i don't want a plethora of other clients
[00:11:25] popping up that i don't have control over um because i if that happens there'll be a ton
[00:11:32] of dependencies on the server api that i won't be able to change because it will break all those
[00:11:39] others and they'll complain so i would rather they come to me and work with me on it and if
[00:11:44] they don't want to work with me on it that's up to them i don't care um open question should the
[00:11:50] daemon supervise srt ingest like nomad no so we are not doing ingestion of any kind of srt stream
[00:11:58] srtla that's all coming we're depending on um that coming from someplace else uh most likely
[00:12:06] bottle box srtla relay uh believe it or not i actually do want to support um rational irl even
[00:12:16] though you know i have my own i wish i wish the algorithm were more open but i understand why he
[00:12:23] does that um and that's all all right so let's get to it um i'm gonna i'm gonna pause the video
[00:12:33] for a second to get some more coffee so it's snowing outside in north carolina that's somewhat unusual
[00:12:41] um all right so
[00:12:45] a couple of questions in the chat are we hand coding this no hand coding in 2026 2027 is silly
[00:12:58] And if you're watching this and you want to check out early
[00:13:03] because you think using AI is immoral and wrong and everything,
[00:13:07] you're in the wrong place.
[00:13:08] I don't think it's wrong at all.
[00:13:10] I have, so just making sure everybody knows this.
[00:13:15] In fact, if you're not leveraging AI, you're going to get left in the dust.
[00:13:21] You might as well go, I don't know, sabotage looms.
[00:13:28] in the textile plant
[00:13:34] alright so
[00:13:40] let's do this
[00:13:41] the first thing we need to do
[00:13:43] is we need to figure out
[00:13:46] so okay
[00:13:47] I don't do
[00:13:50] any Kotlin development
[00:13:51] never have
[00:13:52] and that's going to be probably one of the biggest things I have to do here
[00:14:04] it's one of the reasons I'm willing to take this on
[00:14:06] is because I have AI to kind of help me out to learn Colin
[00:14:10] I know how to code, I've coded in Java for years
[00:14:12] I was originally hired to do that for a company in Charlotte
[00:14:17] but as long as it's here, you're a fool not to use it.
[00:14:23] Yeah, that's exactly what I'm saying, LBG.
[00:14:26] My thoughts on AI are irrelevant.
[00:14:31] It is here.
[00:14:33] My thoughts on the internet are irrelevant.
[00:14:34] You know, when I was,
[00:14:36] I could go down quite a rabbit hole there.
[00:14:39] I'm not going to do that.
[00:14:42] But when the internet came out, I had a lot of thoughts.
[00:14:44] I was Mormon at this time,
[00:14:45] and I had a lot of thoughts about the morality of the internet.
[00:14:47] in general and you know had i not used the internet i would have it would have been irresponsible it
[00:14:55] would have impacted the life of my family and everything i if you don't want to do it and you
[00:15:01] don't want to be on the power grid i mean talk about a moral the entire power industry all by
[00:15:10] itself the auto industry i am i am just a surf at the bottom of the barrel trying to survive
[00:15:25] and ride my bike okay back to happy thoughts
[00:15:29] what would be the best way to organize this since
[00:15:34] we have a Kotlin client
[00:15:38] a GoDamon
[00:15:39] and
[00:15:42] a PWA
[00:15:44] I'm thinking we need to have
[00:15:52] separate directories
[00:15:53] no it's SuperWhisperer
[00:16:00] lifetime
[00:16:00] it works on anything
[00:16:04] just give it your code
[00:16:06] this is open code
[00:16:09] this is open code wrapping
[00:16:12] a cloud code
[00:16:14] pro sub
[00:16:15] are we on pause by the way
[00:16:22] yeah
[00:16:22] I'd use one of the following directors
[00:16:26] agentsRD, docs, protocol
[00:16:28] the daemon itself
[00:16:32] android
[00:16:33] internal web the pwa files go inside the daemon okay i love that the i love that my ai is calling
[00:16:40] it a daemon which is a very unix term but active irl d is going to be what we have
[00:16:49] uh looks good one repo three share the same protocol so yeah i think it makes sense well
[00:16:58] especially since the ai i i don't want to split contexts and agents md files across different repos
[00:17:04] so this makes sense um
[00:17:09] video ships inside the daemon embedded with go in bed yep
[00:17:14] um so active rod is one binary that serves s/admin and sws which it already does that's what nomad
[00:17:25] does again this is based on 57 000 lines of nomad irl that already exists in a in a repo right next
[00:17:33] to it so i'm going to be having a pick and choose code out of that and then vet the code
[00:17:38] uh so i can make sure i want to keep it um
[00:17:42] deploying pda means restarting the daemon yep
[00:17:51] so one of the reasons i like this is i can do sort of active interactive development on the protocol
[00:17:58] and the api without iterating on a new kotlin distribution
[00:18:05] uh android is independent to standard gradle project in android it sounds like gradle is still
[00:18:13] a thing uh that's the last i remember gradle being a thing back in the java days when i did
[00:18:17] that in 2010 or so. It has its own build and release process, and the daemon doesn't depend
[00:18:24] on it. Keep the build free if possible, plain HTML. Yep. There's really no reason to do
[00:18:33] all the build steps that we used to do in the web world with agents now. It's kind of
[00:18:39] silly, actually, because you just have their agent build it all. It was just kind of
[00:18:47] interesting that that whole entire ecosystem just kind of went away overnight i guess i guess you
[00:18:52] can have your agent use those tools to do the building but you really don't so um for those
[00:19:01] watching my i used to be even though i was like he's webmaster for three years years ago back in
[00:19:06] the 90s my web skills have gotten really rusty of course my java skills have gotten really rusty
[00:19:12] even though I worked in coding and Java
[00:19:14] for Nike and for Finance District briefly.
[00:19:18] And, but those are years, I mean, that was decades ago.
[00:19:22] So I understand how the code works.
[00:19:25] I just don't, I'm going to have to depend on the AI
[00:19:27] quite a bit for filling in my gaps over the years.
[00:19:30] And quite honestly, it's one of the reasons
[00:19:32] I like taking on a project like this today with agents.
[00:19:35] Practical details, protocol version.
[00:19:38] Include a version in the handshake.
[00:19:40] Yes, absolutely.
[00:19:42] Although it should probably be like v2 or whatever.
[00:19:44] An old app can tell a new daemon apart from the PWA.
[00:19:48] I don't know about that.
[00:19:49] I don't think this is a good idea.
[00:19:50] One workflow per component per path.
[00:19:53] It releases the tag of the daemon in the app separately.
[00:20:02] A pro-call version ties them together.
[00:20:03] And a PWA side of the daemon says yes.
[00:20:06] Naming conventions hyphens and no extends.
[00:20:09] Yes, I already said that.
[00:20:12] Shared code generation, tools that generate code, generate code in Kotlin, types for schema
[00:20:18] add costs, don't want that.
[00:20:19] That's like Apigee and stuff.
[00:20:21] Open API, not doing it.
[00:20:24] Kotlin multiplatform, no reason that iOS is out of scope.
[00:20:29] Yep.
[00:20:29] Do you want me to rename service to daemon, I mean, and protocol?
[00:20:40] The existing message types.
[00:20:41] Hey, Ray.
[00:20:45] There's something else I was thinking of.
[00:20:59] We need to make sure the API has versions in the path.
[00:21:06] So you can do slash v2.
[00:21:10] I'm not sure I'm going to have different version breaking changes in the API and the REST API.
[00:21:22] To tell you the truth, I don't know that I'm going to do any of that
[00:21:31] because it's a WebSocket protocol,
[00:21:33] which means that REST protocols have the V2 and the name and the path.
[00:21:40] Um, and new directories are on track to maybe change the tangent.
[00:21:49] Let's go ahead and commit this to main and then add a rule that disallows direct commits
[00:22:07] to main
[00:22:10] requiring
[00:22:12] a PR for everything.
[00:22:14] That's our scaffolding.
[00:22:18] And I'm actually going to
[00:22:20] hard code this into the repo
[00:22:22] so that the AI
[00:22:28] does not physically have the ability
[00:22:30] to make changes to main.
[00:22:35] You can only merge PRs that I have approved.
[00:22:38] Period.
[00:22:43] And I have to actually do the approval as me.
[00:22:47] I mean, I can code that too, but.
[00:22:48] Use a conventional branch prefix.
[00:22:55] I added four short rules adapted for nomads.
[00:23:01] Conventional commits, no agent attribution,
[00:23:05] live stream restart rules
[00:23:07] no secrets
[00:23:11] I know there are
[00:23:14] I've been using it for five years
[00:23:16] I just have to activate them
[00:23:20] that's what I'm talking about
[00:23:21] you can still bypass them though
[00:23:24] I do it all the time
[00:23:27] I have my agent merge as me
[00:23:29] so if my agent wanted to get crazy
[00:23:34] it could do the merge as me and not ask me unless there's a rule for that so it's not like
[00:23:40] as soon as you have something doing something as you you know the right way to do this which would
[00:23:47] be so painful but you could you could make the entire agent everything run with a separate as a
[00:23:54] separate committer and then you know but that it's just a pain in the ass to do that that is like
[00:24:00] so much trouble it's better that you're look if you're using git you already have the safety of
[00:24:05] being able to roll it back is this true that your agent could go completely nuts and delete your repo
[00:24:11] and eradicate any any view of your repo and i've read potentially mythological stories of that
[00:24:17] happening out there on the internet but i'm not worried about that maybe i should be at it i'll
[00:24:25] learn my lesson this only binds and reads asian md and from push to the main for that get a
[00:24:39] fraction i mean uh i can configure it with get up once the branches on github if you want
[00:24:45] that's what i'm trying to tell you my my agent has access to change the rules on my gator repos
[00:24:56] it is complicated setting up a separate agent
[00:25:03] to do all the commits and stuff instead of me doing it
[00:25:07] yeah it is i'd have to be running a separate team mix window with my agents there with
[00:25:15] their own permissions and keys i'd have to give i'd have to have them have their own uh accounts
[00:25:22] github accounts i mean that that's what i was talking about i mean i i could set up individual
[00:25:28] i don't what is github's policy on that i push main and docs agent rule branch to github and they
[00:25:33] the pull request is open uh nothing is merged per the new rule i'm leaving the mercy i was able to
[00:25:41] do branch partition so it went in and did all the things i know how to click on all the right
[00:25:45] spots, but it did it. GitHub does not yet
[00:25:49] stop direct pushes. Oh, I haven't emailed them.
[00:25:52] Requiring a PR before merging a domain.
[00:25:56] Yes, I want a PR required before merging a domain. Set that up
[00:26:02] with the GH tool.
[00:26:03] With the GitHub.
[00:26:07] You just don't allow it to run GH? No, forget that.
[00:26:12] Fuck that.
[00:26:15] no way that's no no i mean if you if you want to do that be my guest and
[00:26:21] just let it use an ssh key instead of gh and then give it limited permissions on the ssh key
[00:26:31] scope okay okay that's the right way to do it i agree that's the right way to do it that is
[00:26:38] definitely the right way to do it because it's just an api access request at that point
[00:26:42] yep branch protection is now on main and i read i read the settings back
[00:26:50] that is the proper way to do it and i am explicitly telling you i'm not doing it the right way
[00:26:55] don't be me i agree 100 that's the best a better way to do it
[00:27:01] if you are required changes to main have it go through all requests
[00:27:07] there's so many things you shouldn't do that i do you should not give
[00:27:16] your agent access to your twitch account
[00:27:21] you should not give your agent access to your email
[00:27:28] oh i i don't do that by the way that's one thing i do not do
[00:27:32] marriage protection is now for me and i read this thing
[00:27:38] approvals needed zero
[00:27:43] see i could put here that it has to have a has to be approved by me but
[00:27:52] it because it can use ghs me it can approve as me so look i i absolutely know
[00:28:02] that
[00:28:03] the other thing I also know
[00:28:06] that I should not be putting
[00:28:08] that I should not be using SSH keys without passphrases
[00:28:10] there's a bunch of stuff
[00:28:14] that I should not do that I do
[00:28:16] and I don't care if people know
[00:28:18] I'm sorry if you want to judge
[00:28:20] me for that that's fine I understand
[00:28:22] I accept your judgment
[00:28:24] applies to admins
[00:28:26] yes so it binds to you
[00:28:28] okay
[00:28:31] i'm gonna show you once you have checked we'll go to this stuff is all in there from the nomad
[00:28:39] um all right so let's go you want to see the ultimate level of laziness
[00:28:48] open pr on web yeah i just burned tokens to have it open my web browser for me
[00:28:59] just what kind of human being I am
[00:29:01] I absolutely guarantee you
[00:29:07] there's people watching this video that judge me for that
[00:29:09] I promise you that
[00:29:11] and put all your hate in the comments below
[00:29:14] please, it helps the video
[00:29:15] yeah I know that
[00:29:22] because I work with people who
[00:29:23] if they saw me do that
[00:29:24] it was just like
[00:29:25] Add AHSMD with the rule against.
[00:29:32] Let's see how it changes the file.
[00:29:33] Never case domain.
[00:29:36] Branch names.
[00:29:39] Always fetch.
[00:29:41] These are rules from Nomadic copied over.
[00:29:44] Conventional commits.
[00:29:46] If you don't know what that is,
[00:29:47] go look that up.
[00:29:55] Never had anything agent-related to commit messages and co-authorship.
[00:29:58] I hate that.
[00:29:59] For those of you who don't know what agent's MD file is,
[00:30:06] that's how you set up all your rules for your agent for every context.
[00:30:09] So when you reset your context, when your AI starts going loopy,
[00:30:13] it remembers some of that stuff automatically when it starts back up.
[00:30:16] Never commit tokens, passwords, commit files, and databases.
[00:30:21] Oh, well.
[00:30:24] coding style run go fmt no underscores no extensions blah blah okay i mean that's a good
[00:30:30] first pr see then i just do this merge and it's going to do the merge i could click on the button
[00:30:38] or i could just type merge and destroy the rainforest or something pr number one is merge
[00:30:46] with the squash that's another thing is i have merged squash enabled everywhere i don't you guys
[00:30:52] don't know why to do that this this song is was distracting i do not like it
[00:30:59] um i stand corrected
[00:31:06] um if it's a local agent
[00:31:11] i'm intrigued by that though i'm intrigued by you you crunching all your email on a local agent
[00:31:18] That would be cool.
[00:31:19] I mean, I'm intrigued by running local LLMs all by itself.
[00:31:26] It's definitely in my list of things to learn.
[00:31:29] I've got too much stuff in there.
[00:31:34] Pair number one is merged and squashed.
[00:31:38] All right, so...
[00:31:46] Let's research how to best iterate on the Kotlin application development so that I can test it easily and quickly without having to download a new app from the store all the time.
[00:31:59] I don't know anything about Kotlin.
[00:32:03] I know that there's an entire SDK for Kotlin development, but I have never used it.
[00:32:13] You download the inference runtime, download the model, and run it.
[00:32:17] Interesting, really.
[00:32:21] It has to be a model you can download.
[00:32:25] I'm talking about making my own models.
[00:32:27] Or do you even have to?
[00:32:30] I don't know the steps.
[00:32:31] You don't need the store for testing.
[00:32:34] Android Studio can install a debug build straight onto your phone.
[00:32:36] And most settings show up without the reinstall.
[00:32:39] This is from my knowledge.
[00:32:40] Yes.
[00:32:41] I actually slightly remember that from Android Studio.
[00:32:44] Android Studio Live Edits
[00:32:48] pushes Compose UI changes to a running app.
[00:32:50] Compose previews, layouts, and blah, blah, blah.
[00:32:55] Okay, so I know that the studio lets you do this.
[00:32:57] I absolutely knew that.
[00:32:58] I forgot, I guess.
[00:32:59] So we need to set up Kotlin.
[00:33:03] Bottom line, we need to set up Kotlin.
[00:33:06] So let's spend the next few minutes doing that.
[00:33:08] What time is it?
[00:33:11] let's spend the next while i need about another hour and a half or so uh we're going to do the
[00:33:19] the hacker stream later by the way so that's why i'm going to be doing this mostly it's
[00:33:25] totally snowing outside um let's set up kotlin for the next hour because i would really like to
[00:33:34] get Kotlin working okay let's make the next hour session dedicated to getting
[00:33:44] Kotlin for development up and running and training me into how to iterate on
[00:33:52] all of this in a way that allows you to also do the editing in a way that I can
[00:33:58] monitor what's being changed in the Android app.
[00:34:01] I love that people are going to come across my stream
[00:34:20] and they're going to be like, he's not even typing.
[00:34:26] How lazy can you possibly be?
[00:34:28] I love that I have set up the expectation from the very beginning
[00:34:32] that I hate coding.
[00:34:35] I code for what it gets me.
[00:34:41] Apps and money.
[00:34:43] I have no affinity for the process of coding at all.
[00:34:49] Like sitting there typing away, being cool because you put the semicolon
[00:34:54] in the right place. None of that appeals to me. There are entire categories of people who
[00:35:00] love that stuff. They, you know, they code for fun. They like the act. They like the sensation
[00:35:05] of coding and what it gives them and making a really excellent for loop or whatever the hell,
[00:35:10] I don't even know. And I have no desire to do any of that. I want to understand what the code is
[00:35:18] doing so i'm not doing something stupid but i have no desire to write to write code i hate it
[00:35:24] i would rather have the thing in fact i think i was built from the year i was born
[00:35:31] for vibe coding because i i i want to go ride my bike i want to go ski if i could
[00:35:39] i don't want to spend my life in front of a computer screen screwing with code unnecessarily
[00:35:47] i want stuff i can make with code there uh the command line tool chain is installed in your home
[00:35:54] directory with no studio or nothing i haven't built an app or touched your phone yet okay
[00:36:00] yeah this is now my agent's gonna have access to my phone which is oh damn
[00:36:06] install jdk21 timor at blah it's doing a lot of stuff without asking me which
[00:36:14] slightly scares me, but not enough
[00:36:17] to stop.
[00:36:17] Android SDK, platform 36,
[00:36:20] build tools 36, platform tools ADB.
[00:36:23] People will say, well, what's your sandbox?
[00:36:25] I'll say, my PC.
[00:36:26] The command line tools at
[00:36:30] local share Android SDK.
[00:36:32] Okay.
[00:36:35] Environment run
[00:36:36] dot local share Android
[00:36:38] ENV in a shell
[00:36:40] to put them on your path.
[00:36:44] Okay. I'd edit your shell config.
[00:36:47] I want to be careful with this because my .files are designed to be reusable and somewhat agnostic.
[00:37:02] So I don't want to crop them with project-specific configuration.
[00:37:08] So I'm not going to do that.
[00:37:13] I accepted an Android SDK license agreement.
[00:37:15] It's not an interactive way to install these.
[00:37:17] You can read them here if you want.
[00:37:19] Damn.
[00:37:20] How will it work so you can watch my edits?
[00:37:25] Android Studio in WSLG.
[00:37:32] It runs from Linux, so it opens the repo directly for the fast WSL disk.
[00:37:40] What?
[00:37:42] It reloads my files, edits, and saves them.
[00:37:44] So I didn't know this.
[00:37:45] This is cool.
[00:37:45] Phone over Wi-Fi.
[00:37:47] What?
[00:37:48] Wireless debugging works with your mirrored network
[00:37:50] so you can use noise.
[00:37:51] Oh my God, that's awesome.
[00:37:56] That's awesome.
[00:37:58] That is like a new age of wireless Wi-Fi
[00:38:03] over Wi-Fi phone development.
[00:38:05] This was a pain.
[00:38:06] I was regretting getting to this step
[00:38:09] because I knew it required USB attachment
[00:38:12] and blah, blah, blah, and it was going to kill the power.
[00:38:15] Screen copy it.
[00:38:19] It mirrors the phone screen on your desktop.
[00:38:21] I didn't sell that on the window side
[00:38:23] so you can look at what's on your phone at the same time.
[00:38:26] All right, that's a little scary
[00:38:29] because my phone stuff would then be in my live stream.
[00:38:33] How can I prevent that?
[00:38:36] Hmm.
[00:38:42] Yeah, that's going to be tough.
[00:38:44] I wonder if the Android SDK has a previewer of the app that is not even on your phone.
[00:38:54] So you can get it all the way you want it and use it as if it was an Android running on your phone without putting it on your phone.
[00:39:02] I'm pretty sure that exists from what I remember.
[00:39:10] install Android Studio and open the project. Prepare the phone to Merit.
[00:39:13] I am live streaming, so I'd rather not show my phone on the screen in any way, but it would be
[00:39:25] nice to show the application itself on screen. Does Android Studio allow a preview of the app
[00:39:37] that also can connect to the WebSockets protocol
[00:39:41] in order to do that part of the development.
[00:39:45] I'm definitely going to hit my Sonnet limit for the day,
[00:39:57] my five-hour limit.
[00:39:59] As I understand the limits,
[00:40:00] does anybody else have information about this?
[00:40:06] I believe that the Claude Pro subscription model
[00:40:14] is throttled by more incremental timeframes.
[00:40:19] It's not like, hey, you've got to use all your tokens by the end of the month.
[00:40:22] I think it's that you have to use a certain amount of tokens every five hours.
[00:40:27] And your amount of tokens that remain diminishes gradually
[00:40:33] every five-hour period over the course of the month.
[00:40:36] Which is a very intelligent way to manage load, if that's true.
[00:40:43] I don't know that that's true.
[00:40:44] And I need to know that because I want to know how to maximize my use of tokens.
[00:40:51] And, you know, in other words, I think you run out every five hours.
[00:40:58] And if you don't use those tokens within that five-hour period, they're gone.
[00:41:03] So, but I don't know that that's true.
[00:41:06] This is a separate question.
[00:41:08] I need to ask my AI at some point, a separate AI.
[00:41:10] Uncle Camel says, isn't it limited by the context window every five hours?
[00:41:17] That's what I'm saying, yeah.
[00:41:18] I think it is every five hours.
[00:41:21] That's what I'm saying.
[00:41:21] So, I really want to understand this because, first of all, I totally agree with that method.
[00:41:27] But why do you care as a developer?
[00:41:31] If you're a developer, the reason you care about that is that means that you need to plan your development every five hours.
[00:41:37] You can't say, I'm going to block off three weeks of vacation at the end of the month and use all my tokens in.
[00:41:43] And I don't know that that's true.
[00:41:46] And I am going to find a place to talk about that with my AI.
[00:41:50] This is a little bit of a side quest, but I want to know this.
[00:42:01] Help me understand how Claude Code Subscriptions Pro are throttled so that I can maximize my
[00:42:22] time doing development without losing tokens for the month.
[00:42:31] I guess that's going to take a while.
[00:42:42] Let's go back.
[00:42:42] You can also run the user mod command
[00:42:58] so the emulator can use KVM.
[00:43:00] What?
[00:43:01] over WSL, KVM over WSL, that's right you can use XI as I made a video about that.
[00:43:31] Can you create an installer under my .files that is optional and additional with the assumption that KVM will be used?
[00:43:58] Okay, so regarding the Claude Code subscription token throttling question.
[00:44:05] Anthropic does not publish exact numbers of sources I found disagree.
[00:44:10] How throttling works.
[00:44:14] Two limits run at the same time, and either can block you.
[00:44:18] A five-hour session limit.
[00:44:19] The window starts with your first message and rolls forward.
[00:44:23] It isn't tied to a clock time.
[00:44:28] Clear or a new conversation does not reset it.
[00:44:31] And that immediately begs the question,
[00:44:35] can I know when my limit is coming up?
[00:44:38] Like, how do I monitor that, right?
[00:44:41] Number two, the weekly limit.
[00:44:44] It resets at a fixed time each week.
[00:44:46] I've hit this as well.
[00:44:47] And the time is assigned to your account.
[00:44:50] If you hit it, you're locked out until the reset,
[00:44:52] even when your current five-hour session
[00:44:54] still has more allowance.
[00:44:58] Other things to know.
[00:44:59] Shared pool.
[00:45:00] Cloud AI, Cloud Desktop, and Cloud Code
[00:45:03] all draw from the same allowance.
[00:45:04] That makes sense.
[00:45:05] Yeah, Marky, I knew you when you woke up.
[00:45:10] I was telling everybody
[00:45:11] you were going to say something about the snow.
[00:45:12] We have crazy snowflakes down here, too.
[00:45:16] I was just getting coffee.
[00:45:17] Usage, not message count.
[00:45:20] The allowance is a token-based budget,
[00:45:25] long context, big files.
[00:45:28] and agentic loops that make many tool calls
[00:45:31] use much more than short prompts.
[00:45:32] Opus costs far more than Sonnet or Haiku.
[00:45:35] And I've been able to get
[00:45:37] almost everything done in Sonnet.
[00:45:39] I'm not going to go to Opus until I need it.
[00:45:42] I would argue that using a simpler model
[00:45:47] not only costs you less tokens,
[00:45:48] but it makes you a better AI user.
[00:45:50] So there are some tasks
[00:45:55] that Sonnet obviously can't do very well.
[00:45:58] I've already invested $5,000 in tokens on Nomad IRL
[00:46:03] to produce 57,000 lines of Go code and TypeScript and everything.
[00:46:08] So I don't need to pay for that level of complexity again.
[00:46:12] I can use Sonnet to say,
[00:46:14] hey, go look at the other code that Opus made.
[00:46:17] So I think that's good.
[00:46:21] Peak hours.
[00:46:23] One source says that five-hour window drains
[00:46:25] faster on weekdays from 5 to 11 pacific. Interesting. Another says Anthropic removed
[00:46:32] that in May 2027 and doubled its limits. Overflow. You can turn on extra usage credits which are
[00:46:39] paid to keep working past the limit. Pro is also the paid Anthropic caps most tightly for clawed
[00:46:44] code. How to stretch it. Use a smaller model by default. Just mention that. Keep context
[00:46:55] small. The way you keep context
[00:46:57] small is run clear or
[00:46:59] exit out and
[00:47:01] then restart without
[00:47:02] starting a new context.
[00:47:04] For me, I have two commands. I have an open code
[00:47:07] full spelled out command, which runs
[00:47:09] open code, and
[00:47:11] then I have the OC alias that
[00:47:13] attaches to the most recent context.
[00:47:15] And use
[00:47:18] compact when a long session
[00:47:21] is still useful.
[00:47:22] Hmm. Did not know that was an option.
[00:47:25] until just now so definitely going to try that. Be specific. Name the file and function so cloud
[00:47:31] doesn't search through the repo. A good cloud.md saves repeated exploration. I don't ever use
[00:47:39] cloud.md. I use agents.md which works with anything cloud included. Plan for your build.
[00:47:46] Plan mode helps you catch the wrong direction. Definitely do that. Limit subagents, watch usage,
[00:47:54] pace the weekly budget, time your session
[00:47:56] all stuff I do
[00:47:58] if you keep hitting your limits
[00:48:01] Pro is built for light to moderate use
[00:48:03] you can up it
[00:48:05] the power is more expensive during weekdays
[00:48:17] that's why they change it
[00:48:19] you wash your clothes at night
[00:48:22] because it's cheaper
[00:48:22] interesting interesting i don't wash my clothes at home i have to pay 20 30 dollars to do my
[00:48:33] laundry every month yes i do my laundry once a month
[00:48:36] i can also help set up a default model no how can i know when my session limit is coming up
[00:48:52] I have no way to know when it's coming.
[00:48:59] I don't have a lot of clothes.
[00:49:05] I just allow my clothes to get dirtier than most people would allow.
[00:49:11] And I save clean clothes for when I'm going to be around people
[00:49:16] that don't care about my dirty clothes.
[00:49:18] I still shower every day.
[00:49:19] I think most people wash clothes far too often, in my opinion.
[00:49:27] And if you, especially there are some clothes,
[00:49:31] like my stepson would not wash his expensive jeans practically at all.
[00:49:49] you can see a cloud code can show you five your five hour and weekly on the status line
[00:49:59] it stalks to say the data is available for pro blah blah blah it appears after the first
[00:50:03] api response in a session run this inside cloud code status line show five hour and
[00:50:13] seven day rate limit blah blah blah. Wait what? Wait what? How come I stopped pasting?
[00:50:41] This is going on a VOD mark, just so you know, I'm just going to warn you.
[00:50:46] I'm leaving the chat on the VOD, so don't say anything dumb that'll incriminate yourself.
[00:50:53] I am recording this VOD for YouTube as is.
[00:51:00] I set up the status line.
[00:51:03] I tested the script with sample data, and it ran correctly.
[00:51:12] The thing is I'm using OpenCode so that it encapsulates Claude.
[00:51:16] Sonnet 5 hours, blah, blah, blah, blah, this number is here in the window to use.
[00:51:22] How do I make that appear in OpenCode, though?
[00:51:27] No.
[00:51:28] I assume you meant OpenCode.
[00:51:31] for you.
[00:52:01] That's the Mariah Carey song, jazz style.
[00:52:31] am i still sticking with android no i'm doing android and pwa
[00:52:43] so my admins and mods like you can use either iphone or android with the pwa if you if if you
[00:52:55] want to be able to use the app to manage my stream you don't need to have all the extra stuff that
[00:53:05] goes with it like you don't need to have you know the gps and all that stuff right so all the
[00:53:11] advantage of being able to have multiple um moderators using the same app still applies
[00:53:18] with the PWA because it's using the same
[00:53:20] API and
[00:53:22] that means monitoring
[00:53:24] chat, you know
[00:53:26] all of the things that you can
[00:53:28] do, you might want to do through the app
[00:53:30] and
[00:53:32] make clips
[00:53:34] too, you'll be able to make clips
[00:53:36] using the app
[00:53:37] so anyway
[00:53:42] that's what
[00:53:44] will happen
[00:53:45] yeah
[00:53:49] so
[00:53:52] tonight
[00:53:57] Max Blanc
[00:54:02] you watch the twitch pod that's not getting published to youtube i was really unhappy with
[00:54:19] google but i talked about this today earlier already but i'll repeat it i have concluded that
[00:54:27] there's no escaping it if you want an android app you have to do that and i have an android phone
[00:54:37] and i'm not going to have a third phone
[00:54:41] and the pwa the reason rtirl drops you notice you've been complaining about rtirl dropping
[00:54:52] and other things dropping
[00:54:55] is because I'm backgrounding the process.
[00:54:57] When I background my PWA Chrome,
[00:55:00] it stops communicating over WebSockets.
[00:55:04] We should go back to BlackBerry.
[00:55:07] I mean, I don't think we can do any of this
[00:55:10] with BlackBerry, so I don't know about that.
[00:55:13] Okay, so back to installing Android developer mode.
[00:55:22] The branch has no upstream of its own.
[00:55:24] All right, so I need to review this.
[00:55:29] Although it's been said many times, many ways.
[00:55:42] Wait, it already has a PR.
[00:55:52] Wait, did you not?
[00:56:03] Isn't there a PR already for this?
[00:56:09] Isn't there already a PR for this?
[00:56:22] We'll make a PR for it, and open it.
[00:56:38] Here's the POSIX shell script that was written to install my Android development environment.
[00:56:45] It added this to my .files installers.
[00:56:52] a big old note here describing everything it's going to install checks the machine
[00:56:59] asks to accept google's license installs the libraries and emulators adds it to your kvm
[00:57:06] group installs jdk21 installs android makes one virtual phone named after avd name
[00:57:14] installs android studio into local share android studio rights.config.androidenv
[00:57:22] everything except the apt packages and the group changes live in your home directory so nothing here
[00:57:29] touches system java thank god android studio updates itself from inside the ide
[00:57:40] Group change applies to new logins.
[00:57:42] Under WSL2, this means closing every terminal and running WSL shutdown.
[00:57:46] Use it.
[00:58:01] Dot slash config dot Android AMV.
[00:58:05] Android Studio.
[00:58:10] this is kind of like a python uc or is it uv i don't know if i have virtual environment
[00:58:23] and then run android studio run the emulator
[00:58:35] change these to use another phone version or phone name API 36 build tools
[00:58:40] 36 AVD name die why is it calling it active IRL oh it's putting it as a
[00:58:49] default interesting because it knows that's the only Kotlin project I have
[00:59:05] It's checking to see if it's a Linux machine, if it's x8664, and it's making sure it has
[00:59:20] AppGet, which is used to install on Ubuntu, checks the KVM device, which is the graphical
[00:59:27] device for doing graphics under WSL to or frankly any Linux. If you accept the
[00:59:37] license then blah blah blah. The sudo password is asked for once and it
[00:59:43] remembers it. It picks the package. Wow it even disables the shell check for the
[00:59:56] sudo command and then it's going to app get curl unzip tar lib pulse libgl1 lib s there's no way
[01:00:05] i would have remembered all these dependencies lib cursor libx libxt this is one of those times when
[01:00:11] ai really shines libx render libx be common of course i'm trusting that those are the libraries
[01:00:19] it needs without confirming that myself but I'm okay with that
[01:00:25] I was going to do a sudo add user and it's going to set the KVM ad user can
[01:00:40] else have used to set the group. Share equals home dot local share. It's just for the JDK
[01:00:54] Java. I'm glad it's only installing Java locally. Say download a JDK 21.
[01:01:06] makeshp curl f ssl and it's doing the curl demand to pull down
[01:01:14] the eclipse runtime
[01:01:20] and call it jdk.tgz boy does that take me back any reference to eclipse takes me back to 2007.
[01:01:35] um can you realize that's almost 20 years ago yo and in like a month and and less than two weeks
[01:01:44] 2007 will be 20 years ago
[01:01:48] i need more coffee okay
[01:01:55] sky how you doing
[01:01:58] we're making a video for youtube working on active irl as an application
[01:02:06] and we're going to do some hacking in about an hour and finish up our hacking session for newbies
[01:02:25] Right now we're continuing to review the install Android development environment
[01:02:30] script that my agent made.
[01:02:33] This came from Washer Mushroom. Is he gone?
[01:02:38] Did he get his water heater in?
[01:02:55] I just got some fresh snow.
[01:02:58] Okay, so line 128 says,
[01:03:06] if Command 9 Tools Latest SDK Manager.
[01:03:11] I already have it.
[01:03:15] So it's looking for the software development kit
[01:03:17] for Kotlin to make Android apps.
[01:03:24] If it's not there, go ahead and download it.
[01:03:25] Curl is the command to download it.
[01:03:27] This is the command we will eventually learn.
[01:03:29] The libcurl guy actually streams to Twitch.
[01:03:35] Unzip-q, command line zip, move it into the right place.
[01:03:45] Looks like it's downloading the Android thing from dl.google.com.
[01:03:53] Checking for the Java JDK, upon which it has a dependency, I'm sure.
[01:03:57] Checks the licenses out.
[01:04:01] I mean, this is all code I would have had to write.
[01:04:03] I love AI.
[01:04:04] Runs the emulator.
[01:04:11] AVD, the AVD manager lists AVD.
[01:04:16] What is AVD?
[01:04:16] AVD is apparently the thing that allows you to have artificial phones,
[01:04:21] which is going to allow us to do development live on the live stream
[01:04:24] without exposing my phone,
[01:04:28] which I could also do over Wi-Fi, apparently.
[01:04:30] Android Studio.
[01:04:34] And then we install Android Studio.
[01:04:51] It's creating a symbolic link studio.sh
[01:04:57] written by the install android dev local machine never committed
[01:05:07] okay so it's writing the environment
[01:05:13] yeah i see this cat right here
[01:05:21] it's writing that that's the content of the file that is writing to do the environment
[01:05:27] this reports whether it's gonna install okay and then we have a readme update not part of install
[01:05:39] all install twitch install android development install incus incus i don't know how to say that
[01:05:51] Looks good. Let's merge it so I can run it.
[01:06:21] Super secret.
[01:06:37] Good morning, 9-7-FG.
[01:06:45] I imagine you're here for our thing we're going to do here.
[01:06:51] Boy, he's in a cold one today.
[01:07:04] Cold and wet.
[01:07:21] Good background for right now.
[01:07:47] Nice.
[01:07:48] Thank you for joining.
[01:07:51] I think I might need to make more coffee.
[01:07:54] It feels like one of those over-caffeinated days.
[01:08:00] Maybe I should have cacao instead.
[01:08:04] Comment from Starstack says,
[01:08:16] I know you like AI, Rob.
[01:08:17] What do you feel about AI slop?
[01:08:19] Like on YouTube now and then.
[01:08:21] When I search for things, the first thing that comes up on videos that are all slop.
[01:08:26] Define slop.
[01:08:28] That's all I have to say.
[01:08:31] People throw that word around a lot.
[01:08:47] I have created 57,000 lines of slop and I paid $5,000 for the privilege.
[01:08:52] Why?
[01:08:54] Because sloppy vibe-coded AI is one of the best ways to build a proof of concept to test
[01:09:03] an idea out, to flesh out an idea about what you might want.
[01:09:07] It's called rapid applications development in the 80s and 90s.
[01:09:10] That's what we called it.
[01:09:11] And it is fantastic for doing that.
[01:09:14] getting an idea of a thing and the way you want it and doing all the broad strokes it's kind of
[01:09:19] like the storyboard in hollywood of a movie you're like i don't want that i don't want that you know
[01:09:24] like you move the storyboard around nobody would say that the story people would probably call the
[01:09:29] storyboard animations slop not ai slop they'd call them sloppy because they're they're rough
[01:09:35] they're ugly they're messed up they're not the right way they should be but that has a very
[01:09:42] specific purpose creating slop is a part of the design process and i think that it has a very
[01:09:50] solid place in development and i so much so that i spent five thousand dollars of my own money to do
[01:09:57] it and in fact this exact project this active iro project that i'm working on now is the refinement
[01:10:03] of 57,000 lines of slop into the core functions and usable things that I ended up testing over
[01:10:14] the course of a year that I want to keep.
[01:10:15] There's a bunch of extra crap that I put in there because I could with AI.
[01:10:21] It's a little bit buggy or it doesn't work or it was unnecessary, but I was able to test
[01:10:26] it, put it in there and decide if I wanted it.
[01:10:27] And I'm talking about everything.
[01:10:29] I'm talking about moving buttons where they should be.
[01:10:31] In fact, I literally coded, I had the agent code in the ability for me to change the app
[01:10:38] dynamically.
[01:10:39] I created an entire to-do system.
[01:10:42] I would put a to-do and I would say, okay, I want to send this to-do to the agent.
[01:10:45] It would spin a little wheel and go off to the agent.
[01:10:47] The agent would work on it and get a co-pilot.
[01:10:50] And it would come back to me and say, it's ready to go.
[01:10:52] And then I would say, do it and refresh.
[01:10:55] And it would refresh my app live, sometimes while I was riding my bike.
[01:11:01] I could rearrange buttons, I could change colors, I could change the emoji that needed
[01:11:05] to be here, I could change, I could add a new endpoint, I could add a GPS handling for
[01:11:09] RTRL, which is completely brute force to discover all of the interactions with RTRL.
[01:11:15] All of that stuff was done because I was able to really, really, really rapidly develop
[01:11:20] a proof of concept and test all of these things out because of AI.
[01:11:24] And now is the time, it always was the plan that I would come back and I would go through
[01:11:31] that code. I would slog through that slop using AI to help me identify the parts that I wanted to
[01:11:36] keep to clean them up and to properly submit them to me so for review so that I can spend the proper
[01:11:42] amount of time approving this code and using AI to generate slop that's less than slop. That's why
[01:11:49] I asked you about the definition of slop. If your definition of slop is something that came out of
[01:11:54] an agentic AI session, then I don't agree with that definition. The definition of slop to me
[01:12:00] is unchecked AI output.
[01:12:03] That's slop.
[01:12:05] And that would go for anything.
[01:12:09] That would go for a video, a movie, a story, you know, code.
[01:12:14] Sometimes you want to fix your art, right?
[01:12:20] So that's, this is why I have a little bit of a problem
[01:12:29] with the way people throw around the word slop particularly people who are anti-ai people who
[01:12:37] are anti-ai and there's a lot of them and i agree with their reasons for being anti-ai but i am in
[01:12:45] a different mindset i've adopted ai because it's it makes me things that i can really use really
[01:12:50] quickly and that's a positive thing even though i might share my concerns about what ai is doing
[01:12:56] to our world, et cetera. I don't agree with this carte blanche bigotry against AI. I don't agree
[01:13:05] with it. And so a lot of times people will throw the word slop out there pejoratively to attack
[01:13:11] anybody using AI. All you're doing is just producing more AI slop. Yeah. Oh, right. Yeah.
[01:13:18] Now you're going to get paid for it. I'm like, yeah, I am. And I'm going to do it faster than
[01:13:22] you. I'm not going to make more money than you while you're unemployed.
[01:13:24] I didn't make the rules. Those are the rules. I just understand the rules.
[01:13:29] So, you know, stop being a Luddite and learn to use it.
[01:13:39] And that's all. The reason I'm a little bit passionate about this is because I have lived
[01:13:50] through this type of bigotry is a strong word but it really is that where people will throw
[01:13:56] all kinds of shade and hate at you for adopting something or doing it in a particular way because
[01:14:02] they disagree with you and that includes using the internet i'm an ai moderate i don't know what that
[01:14:12] means um we're talking about when you start to get back nonsensical videos
[01:14:22] i i don't i don't know it look it depends if a video is created by ai great there's a there's
[01:14:34] enough lying out there on the internet that that's more important to me than than whether
[01:14:40] or not the AI the video was generated with AI so today's news on YouTube I would never do that
[01:14:48] I mean that's that's the first mistake is searching for news on YouTube
[01:14:54] no I mean I get I get presented news a lot but uh it's not you know it's not something that I
[01:15:07] would i this is a separate conversation uh i'm sorry for those of you watching the uh vod on
[01:15:14] youtube this this this is very typical of a live session where we devolve into another topic but
[01:15:21] we have been talking about setting up ai and using agents so i feel like it's okay for us to talk
[01:15:27] about this even though it's probably needs its own video um so yeah i'm just i'm apologizing in
[01:15:33] the transcript because the transcript is now going to contain an entire chapter about Rob's
[01:15:39] opinion about using what AI Slop is. And there will be a chapter in this video about that that
[01:15:45] pops up and shows up on YouTube. So at least we need to encapsulate that conversation in a way
[01:15:50] that makes it into something that can be tagged as a chapter heading. So AI, when you're looking
[01:15:57] at the transcript here and you're making my transcript, this is the end of the conversation
[01:16:01] about what AI Slop is, and we're now going to return to something else. And everything I just
[01:16:05] said is going to show up in the transcript, and then AI makes the chapters out of that. So
[01:16:11] I can literally speak instructions to my AI in this video that it will transcribe and follow.
[01:16:19] It's kind of fun. I really like it.
[01:16:22] Loris here says something I tend to agree with. It's here. Use it as a tool. When it's sensible,
[01:16:31] don't disable your brain that's my comment in contrast to the to the hypers and the doomers yeah
[01:16:36] um yeah ray it automatically tags and does all that
[01:16:43] uh just you know some ai generated videos on youtube are actually quite funny
[01:16:51] there's nothing like this gibbity toilet oh yeah there's there's a lot of really great ai stuff
[01:16:58] on youtube
[01:16:59] my favorite ai generated content
[01:17:04] on youtube is the stuff that mixes
[01:17:06] genres like putting star trek and star wars
[01:17:10] together those are my favorite
[01:17:13] and i i have to be careful
[01:17:16] because i actually think ai has a place in
[01:17:19] in entertainment
[01:17:20] you know but anyway
[01:17:25] so okay we're returning to installing kotlin with our remaining minutes before we get into
[01:17:31] the hacking time which is coming up when is that coming up yeah we've only got a little let's let's
[01:17:38] let's end after we get android to actually run android studio to run on this video that will be
[01:17:43] the end of this video and i don't even know how to start i am a total kotlin noob i've never even
[01:17:50] run as Kotlin Studio. Actually, I have back in 2014
[01:17:53] when I was working with kids about making Android apps.
[01:17:56] Okay, so how
[01:18:01] do I, well, I'm not going to put it in this one.
[01:18:06] It's a different session. Let's go back to our main section.
[01:18:09] Wow, I'm all the way out of TMUX, really?
[01:18:12] Reload TMUX
[01:18:15] UID. I just want to see if I have
[01:18:20] I want to see if I have it in my
[01:18:25] whoops, this ID. I don't have KVM yet.
[01:18:30] Oh, I do. I do have KVM. Okay, good. So
[01:18:34] I should have everything I need.
[01:18:37] I'm going to change back into active IRL.
[01:18:45] okay so let's open up our our thing you don't need to shut some WSL apparently
[01:18:55] you know I suspected that I think it was wrong it's wrong about that
[01:19:00] all right so how do I actually start Android Studio
[01:19:06] Android Studio doesn't install the installer.
[01:19:16] I wrote it, installs it.
[01:19:18] I just ran the installer.
[01:19:20] I just ran the installer.
[01:19:21] Check again.
[01:19:36] Now, if I wanted to, I could show those commands, guys.
[01:19:38] See this thing right here?
[01:19:40] I could click on that and show that.
[01:19:41] The reason I'm not doing that in general with OpenCode while live streaming
[01:19:44] is because I don't think it's true in this case,
[01:19:47] but following these commands can sometimes dox things, particularly bearer tokens.
[01:19:54] So that's the reason I don't continually have every thought open.
[01:20:02] but I do want to take a moment to show you why it's important that you learn how to read the
[01:20:08] command line. Because if at any time you want to understand what's going on, you need to be able to
[01:20:16] read this command line. Like this, for example, runs the ID, it truncates, it uses the TR command.
[01:20:21] These are all things we learn in the weekend learn to hack sessions. And then it runs all
[01:20:29] these different commands but you know it should be immediately obvious that if you don't know how
[01:20:34] to do linux command line you can't understand what your ai is doing and i made a really short
[01:20:40] short video short on youtube about that but but i i generally do not expand that i leave it like
[01:20:50] hidden so that it doesn't dox anything this is something substantially different from github
[01:20:56] co-pilot i several times using github co-pilot with the co-pilot plugin and the gh tool i would
[01:21:03] dox my tokens and everything all the time they would stream across the screen open code is very
[01:21:10] very good at cleaning up and hiding the noise from you and and that could be a bad thing because
[01:21:19] sometimes it's doing things you're like why are you doing that and you would want to see it while
[01:21:22] it was doing it and you don't want to stop it so like if you if you it's it's less safe because
[01:21:28] you know when you wait when you're sitting there watching the commands pile up two commands three
[01:21:31] commands one thought two thought and you're you're waiting for it to do work and you're waiting for
[01:21:35] it to produce the readable output it's doing things sometimes that you may not want it to do
[01:21:40] this it's over overreaching its sandbox boundaries and if you are concerned with it doing that you
[01:21:48] can expand the commands while they're happening and you can see it happening so you can escape
[01:21:52] out of it immediately rather than doing something really dramatic to your system and i will tell you
[01:21:58] last year when i was learning about how to safely interact with the agentic ai using github copilot
[01:22:03] on the command line there were a couple times when it tried to access areas of my memory and
[01:22:11] disk and everything that it had no business being in and i was like no and i had to shut it down in
[01:22:16] middle and i would not have known that had i not been watching the commands come out of it
[01:22:20] the people that are making the biggest mistakes and blowing away things right now are running it
[01:22:29] an entirely large group of agents with no sandboxing whatsoever and and no commits or
[01:22:36] something and they're they're the ones that are getting into big trouble because they're not even
[01:22:39] watching what's happening and i'm just saying that having it all be hidden behind this you know
[01:22:45] expandable tab is the first stage of disengaging your brain and not watching what the machine is
[01:22:56] doing. And I've experienced that. So that's why I wanted to tell you about it. Okay. So it is
[01:23:05] installed in Android studio, SDK and emulator, the virtual phone, AVD manager. I didn't know you
[01:23:11] could have in virtual phone. That's kind of cool. Environment. Config.Android environment exists
[01:23:16] group. You are in the KVM group on disk. Got it. Not working. KVM, this session doesn't have the
[01:23:21] new group, so dev KVM isn't readable. The emulator's own check reports. This user doesn't
[01:23:29] have permission to use KVM. That's expected until WSL restarts. See, but I showed it as my group in
[01:23:36] the output. So ID showing KVM group isn't enough. Sounds like that's true. The two ID commands I
[01:23:58] earlier different what I read which does which does listen KVM oh really it shows
[01:24:12] the groups of the running process Linux fixes those when a login starts okay but
[01:24:19] I I did rehash a show has to start after the group change to get the new
[01:24:25] group. I just did that. So reload my reload. I kind of want to know this. I've noticed this in
[01:24:47] the past though. I've noticed that it showed my group, but it still had, it didn't, it didn't do
[01:24:51] it. Right? It doesn't work. Replaces the shell, but keeps the same process with the
[01:24:56] same credentials. Interesting. But ID reports are in the group. I have seen that problem
[01:25:01] before. That's good to know. First WSL session. So I'm not streaming from WSL, so I can actually
[01:25:11] do this.
[01:25:12] Yeah, it's
[01:25:17] going to blow away all my sessions though.
[01:25:18] Let's do this. I want to make sure I got everything
[01:25:23] here.
[01:25:23] Yeah.
[01:25:27] All those contacts will be saved though when
[01:25:31] we come back because those are saved in files.
[01:25:33] I'm just going to make sure I'm
[01:25:37] out. I've got everything out of here.
[01:25:40] Okay, so now we need a terminal.
[01:25:44] And it will just run a PSL do.
[01:25:49] It's SliveAid.
[01:26:09] they're doing live in piano if i start western up it should start bash up which is start wsl up
[01:26:16] yeah that's why it's taking so long see yep okay i did it uh tmux
[01:26:26] no it's christmas time at all the cd into
[01:26:39] active. I should be able to complete. Yep, there we go. Bring up the context again,
[01:26:49] starts with the background server. Okay, so, how about now?
[01:26:57] KVM works now, the session is KVM group, emulator works. Next, start Android.
[01:27:09] pick the standard install
[01:27:16] and the first run wizard
[01:27:18] and point out the existing SDK
[01:27:19] how can I make that easy to do
[01:27:25] frequently
[01:27:27] and what should I add to my .files
[01:27:30] to enable that
[01:27:31] did I just add small commands
[01:27:51] to load environments
[01:27:52] none of these names
[01:27:55] class with anything in your bin
[01:27:56] what I would add
[01:27:59] hurtin' and bash
[01:28:00] studio
[01:28:02] it sources the env files and starts android studio
[01:28:05] attached silently so the terminal stays free
[01:28:07] passes any arguments through so studio
[01:28:09] blah blah blah
[01:28:10] this is exactly what I want
[01:28:12] emu it starts the active
[01:28:14] irl virtual phone to attach
[01:28:16] using the env file emu other name
[01:28:19] starts a different one
[01:28:21] damn this is great
[01:28:22] a second one runs blah blah blah
[01:28:25] adb style
[01:28:27] helpers are needed adb is already in the vibraphone
[01:28:29] how about phone
[01:28:35] emu
[01:28:36] I will never remember emu
[01:28:41] plus it's a little bit
[01:28:44] like keemu
[01:28:45] see what I'm saying
[01:28:53] it jumped ahead and started
[01:28:56] writing it
[01:28:56] look at that said line that's why i'm not learning pearl anymore i'm learning said
[01:29:05] we're going to talk about that today um
[01:29:09] yeah so cd into my dot files around around the foamy mood command to see if it had it
[01:29:17] it's running said to do the wait what it's using said to chop out the lines one through 12
[01:29:24] and then of the bin readme file
[01:29:28] and then, oh damn.
[01:29:30] And that's what these lines are here.
[01:29:34] This is so cool.
[01:29:37] I totally forgot about this functionality I've said
[01:29:41] where you can grab specific lines of a file.
[01:29:44] Uh-oh.
[01:29:47] Microsoft Windows Security is going off
[01:29:51] because my AI is doing something it's not supposed to.
[01:29:54] i don't know what it's doing it's doing something
[01:30:02] oh my god there you go what are you guys gonna see it's so tiny how can i how can i increase the
[01:30:13] the size amular is running under nesta virtualization this is not recommended
[01:30:18] it may not work at all
[01:30:21] and typically the performance is not quite good
[01:30:23] never show this again
[01:30:24] okay
[01:30:25] there's my Android emulator
[01:30:29] can you even see it
[01:30:31] is there a way to make
[01:30:33] my KVM stuff larger
[01:30:35] and checking that at boots
[01:30:42] what did Windows Defender have to say
[01:30:45] where are my notifications
[01:30:46] they went away
[01:30:47] there we go windows defender antivirus did not find any threats since the last time i oh okay
[01:30:55] it was just a it was just a report thank god by my cloud agent i thought that's what happened
[01:31:01] but apparently not so now the emulator can see the phone i'm starting with the funny mode check
[01:31:08] yeah it's running a command it's like still running it though where did it go oh here it is
[01:31:15] oh whoa look at that pretty phone y'all can you see the pretty phone wait where
[01:31:24] did my phone go can you see it it's a pretty phone it's a pretty Android phone
[01:31:36] it's very small though I want to make it bigger this is great this is actually
[01:31:43] pull wait i want to open up the web browser on it what is happening make chrome your own
[01:31:51] add account to device uh use without an account i don't even know we're gonna find out okay
[01:32:00] got it uh i wonder if you can watch my stream on it watch watch watch find out about your styles
[01:32:10] how about no cancel i i'm gonna watch my stream on my on my pretend phone but i can't type what
[01:32:19] the hell oh that's right i can't i can't i can't type how do how do i type what do i do
[01:32:29] it's alive what am i making hydrant i'm making an active irl app
[01:32:40] for irl streamers um how do i type oh emojis i can click on emojis um
[01:32:53] where's the keyboard
[01:32:57] oh god what just happened oh
[01:33:07] i'm using a i don't know what i'm using it's not live kit no
[01:33:16] um this is not an actual phone right now i don't know how to type y'all
[01:33:27] I'm trying to figure out how to make it type.
[01:33:30] The Ricky Season 9, I don't care about that.
[01:33:41] Oh, you think that might be the pass-through issue?
[01:33:50] The virtualization of a virtualization?
[01:33:57] It's not even showing that I have a keyboard.
[01:34:10] I think that's the problem.
[01:34:11] Yeah.
[01:34:18] I mean, if I have to run this thing on Windows
[01:34:23] so that it works
[01:34:28] because it's going to be
[01:34:31] connecting over
[01:34:34] I don't know how it connects
[01:34:35] I don't know if it connects over Bluetooth
[01:34:36] or how it connects
[01:34:37] we need to know how it connects
[01:34:39] because it's on a different machine
[01:34:41] does the host machine pass device communications
[01:34:45] like Bluetooth and stuff through it
[01:34:47] you know what I mean
[01:34:50] So, I, saving state, oh, that's cool.
[01:35:07] okay so
[01:35:14] keyboard not working
[01:35:20] it's having thoughts
[01:35:37] mm-hmm said keyboard blah blah Android AV system blah blah blah config oh wow
[01:35:46] it's trying again wait for the home screen then click inside the phone window
[01:35:55] to focus it open any text field and type that's what I want to do I made the
[01:36:01] installer set this to okay comes that phone the phone is booting
[01:36:07] uh-huh so oh my god it's working
[01:36:14] all right all right twitch.tv slash rbchrom
[01:36:21] gosh kimo usb device usb device vendor way to protect that yeah uh chrome notifications made
[01:36:33] things no thanks hey look it's my stream there's me on the stream like moving around stuff and
[01:36:43] everything it's like really slow but it's still doing it oh my gosh hi phone hi android phone
[01:36:53] emulated android phone
[01:36:55] I think that's so cool
[01:37:00] I'm sorry I think that's
[01:37:03] really cool
[01:37:04] oh wait wait wait
[01:37:09] oh hey here's my rules that reminds me I need to
[01:37:11] change my rules
[01:37:12] there's no rwx raw fact anymore
[01:37:14] it doesn't exist
[01:37:15] yo
[01:37:20] streamception
[01:37:25] join twitch today i don't want to join twitch i'm already on twitch
[01:37:33] darn it i can't comment unless i have a twitch account i didn't know that well now i know
[01:37:44] but it does have the chat the chat's all here
[01:37:47] I think this is awesome
[01:37:54] I'm going to save my state
[01:37:57] how do I double the size of it because it's too small for the live stream
[01:38:17] we are running late for the next thing so look at dpi scaling lorsair okay
[01:38:27] scale is obsolete in the current emulator so the window can't be resized from account line
[01:38:34] or two ways to make it bigger drag a corner it keeps aspirated so your screen is blah blah blah
[01:38:40] does it actually resize it what makes the inside the phone bigger
[01:38:46] ADB shell
[01:38:48] intensity 840 doubles the size of everything
[01:38:50] drawn in the app
[01:38:52] default for this phone
[01:38:56] is 420 and 560 gives about
[01:38:58] 1.33x undo it with ADB shell
[01:39:00] blah blah blah
[01:39:02] scale the capture
[01:39:12] nah
[01:39:12] all right i'm gonna try again
[01:39:18] was it phony moo
[01:39:24] all right so
[01:39:33] it doesn't seem to want to scale
[01:39:50] but it's kind of in between
[01:39:52] things it's doing
[01:39:53] oh
[01:39:54] is it going to scale it
[01:39:57] oh my gosh I think it's working
[01:40:03] Wow how about that yo that's a very big phone that is one big-ass phone you see
[01:40:15] it I gotta look at my OBS give me a sec yeah then Santa Claus all right well I
[01:40:28] I don't like the theme, but let's change the theme.
[01:40:34] How would I actually do that if I were using the phone?
[01:40:40] I'm trying to right-click on my phone.
[01:40:49] Where's the settings?
[01:40:54] Wait.
[01:40:55] Whoa.
[01:40:56] Serial console, name, perform to impact.
[01:40:58] Android system.
[01:41:00] No, I don't want that.
[01:41:03] Wait, how did I get settings?
[01:41:04] I want settings again.
[01:41:05] Wait, wait, wait.
[01:41:09] Where is it?
[01:41:10] Is it right here?
[01:41:10] It's usually right up there.
[01:41:13] I can't see because the theme sucks.
[01:41:16] What version of Android is this?
[01:41:26] Is this the new version?
[01:41:28] I can't get to my settings.
[01:41:37] TwitchRBXRob desktop.
[01:41:42] What?
[01:41:44] Do, do, do, do, do.
[01:41:58] I still can't change my settings.
[01:42:00] It's obviously not a real Android.
[01:42:03] Because I can't, I can't, there's no settings to go into.
[01:42:16] It's just, it's just an Android emulator.
[01:42:22] It's just fine.
[01:42:26] It's fine.
[01:42:27] That's all we need.
[01:42:28] okay so i feel like that's a good time for us to stop we got android working uh we haven't
[01:42:37] compiled a kotlin app at all or anything but we're going to be doing our development on this
[01:42:41] um all the changes are in my dot files uh my emulators and stuff
[01:42:50] looks good
[01:42:54] okay
[01:42:55] I just want to make sure
[01:43:00] the status on my .files is up to date
[01:43:02] go give me a star out there
[01:43:05] and if you want to
[01:43:06] go look at my AI generated
[01:43:09] Android development
[01:43:10] installer you can go use it and try it yourself
[01:43:13] at least on WSL
[01:43:17] I haven't tested it on Mac
[01:43:19] or the other, or Windows, or Linux.
[01:43:23] Latest commits, I haven't run anything.
[01:43:27] Check the compare.
[01:43:27] You're now on blah, blah, blah, not main.
[01:43:29] I left you on main.
[01:43:32] I'm not on main.
[01:43:34] And just switch back to main.
[01:43:45] That's going to be the end of me for this video.
[01:43:48] So if you want to join me for some of this active IRL development live,
[01:43:53] please join us on Twitch.
[01:43:55] I don't know when it's coming.
[01:43:59] Sometimes I just do it on the side.
[01:44:01] I'll try to keep my calendar updated.
[01:44:03] But mostly you can just watch it here if you just want to come watch the YouTube video
[01:44:08] and then sit through it with us.
[01:44:09] And that's going to be the end of that YouTube video.
