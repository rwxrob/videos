# 📰 Announcing Active IRL: An Open Source App for Active IRL Streamers (Apache License)

Rob announces Active IRL, an open source Apache-licensed app for active IRL streamers, and explains why the earlier vibe-coded Nomad IRL prototype is being replaced. The video walks through the problems with current IRL streaming tools, including chat monitoring, clipping, low-bitrate handling, GPS and heart rate data sync, and remote control of Belabox, and outlines what Rob plans to build first.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Introducing Active IRL and Nomad IRL
3:01 Nomadic streaming background and Starlink
6:01 Sharing the ideas openly
9:04 Safety for streamers on the move
12:04 Problems with Twitch chat apps
15:00 Why clipping matters for IRL
18:03 Low bitrate detection and instant clips
21:01 Lore, Twitch and YouTube support
24:02 Running OBS at home vs cloud
27:05 Producing content and chat on phone
30:06 Timing problems with GPS and clips
33:03 Controlling Belabox beyond its remote app
36:07 QR code watermark for frame timestamps
39:01 Plane bot, weather pane and overlays
42:04 Heart rate and data sync issues
45:00 Overlaying data based on video source
48:02 OBS remote control and networking
51:03 First features and redundancy plans
54:05 Why existing IRL apps fall short
57:06 Privacy and legal streaming concerns
1:00:05 Moblin chat overlay and design problems
1:03:01 DJI cameras and wireless limitations
1:06:01 Wrapping up and next development video

`#irlstreaming #opensource #twitch #obs #belabox #apache #vibecoding #streaming #activeirl`

## Category

Science & Technology

## Transcription

[00:00:00] I can't believe I'm doing this.
[00:00:02] I'm putting on my YouTube voice.
[00:00:05] My ex-wife used to call it.
[00:00:07] Active IRL.
[00:00:12] So a lot of you may be familiar with an app that I've been alluding to for some time called Nomad IRL, which I've been using for more than a year.
[00:00:21] had spent more than 5 000 tokens on uh with you know claude to vibe code uh the proof of concept
[00:00:29] first version of the application and i have been having something of a change of heart on it and
[00:00:36] let me hear me out on this so the first thing that i changed my mind on was cloud hosting so
[00:00:48] nomad irl was an application that worked wonderfully in the cloud and depended heavily on
[00:00:54] obs running headless on linux on red hat linux and uh that was fantastic it were it used it
[00:01:01] worked really well for a long time uh it still works to this day i use it every day it actually
[00:01:06] runs concurrently with obs running on my home server here running on windows i you know i run
[00:01:13] WSL2 on Windows. I have Macs, too. I have everything. I have Linux in the cloud. I have
[00:01:18] Linux at home. I have everything. So I don't care about the OS. I want to make applications that
[00:01:24] work for people. And that leads me into the most important summary of why I am considering
[00:01:33] building and releasing what I will officially call and announce today active IRL.
[00:01:42] I've got the domain activeirl.app.
[00:01:45] I'd appreciate it if people want to get other domains at some point that, you know, tie into it, that would be fine.
[00:01:55] But that is the title for the URL.
[00:01:58] This is going to be, as of now, a 100% open source project under Apache.
[00:02:08] And we'll get into why that license will work just fine.
[00:02:13] And we don't need a Faro or any of those licenses
[00:02:15] because the goal of this application,
[00:02:19] which is a slight subset of the application
[00:02:26] that I wrote for Nomad IRL,
[00:02:27] the goal of this application is to make the life
[00:02:30] of an active IRL streamer easy.
[00:02:32] It's kind of apparent from my room
[00:02:35] that active IRL streaming is a big part of my life.
[00:02:38] Uh, this bike right here, I just updated the batteries right here.
[00:02:41] My front left shifter electronic battery went off, right shifter.
[00:02:45] Um, and I regularly live stream bike from the bike.
[00:02:49] I've been doing that for more than seven years at this point.
[00:02:51] Um, and I mean, I, I have lived a nomadic life for years, uh, off and on, you know,
[00:02:59] not, not extended time.
[00:03:01] The longest time I've ever been nomadic was this last year for about six months, six or
[00:03:06] seven months.
[00:03:06] I lived in the car and, you know, lived and worked from the car with a Starlink.
[00:03:10] I was the first, I swear it, I was the first, at least the first on Twitch to stream from
[00:03:16] a, on my bike using a Starlink.
[00:03:21] And that was, God, what was that?
[00:03:24] Three years ago, four years ago?
[00:03:25] And I pulled, it was one of the full-size Starlinks, by the way, and I had to pull this
[00:03:30] thing.
[00:03:31] I bought a $2,000 Jackery battery and a monowheel trailer for it and everything.
[00:03:36] that was actually a really fun experiment. So I've been playing around in the IRL space for
[00:03:40] some time. Hopefully that gives you a sense of why you might want to tune in to my videos and
[00:03:46] help me with this project. That's right, help me. As opposed to Nomad IRL, which I had coded
[00:03:54] to require a subscription in order to use it, I'm going to make this entirely fully open source
[00:04:02] under Apache and I'm going to be aggressively asking for contributors and ideas and opinions
[00:04:10] from others out there. From this last TwitchCon that I watched remotely, it became clear just
[00:04:17] from listening to people talk that the entire streaming space, particularly the IRL streaming
[00:04:23] space, is full of people who have vibe-coded new apps and are like, hey, check my app out,
[00:04:29] check my app out in fact there's there's kind of an app fatigue going on in the irl world because
[00:04:34] there's so much vibe coded new stuff out there but the reason that i still think that there's a need
[00:04:41] for something new and better and improved uh is because the name active irl says it all there is
[00:04:53] no app there is no single app that does everything an active IRL streamer wants
[00:05:00] there's just there's nothing and my desire to create Nomad IRL last year came from being so
[00:05:11] tired of using all of these separate apps on my phone that are all awesome and and you know
[00:05:19] muxable and the gang i mean you know rational irl bill box i mean eric making moblin they're all
[00:05:26] sort of doing things that are in that space but not a single one of them is creating an application
[00:05:35] for somebody who streams like i do which is with up to four modems sometimes in rough mountain
[00:05:44] Outback, you know, nearly breaking my hip on rock gardens on a mountain bike. There has never been
[00:05:52] an application built for active IRL streaming. And what are the requirements of an active IRL
[00:06:01] streamer? Let me put those out there right away. Maybe somebody else wants to contribute
[00:06:04] and start thinking about ideas. Maybe they already want to spin off their own idea. That's fine.
[00:06:10] I've already sort of tentatively agreed with myself that these ideas are okay to share.
[00:06:17] They're not completely, you know, I don't know, innovative ideas.
[00:06:23] They're just statements of the problem, which nobody has fixed so far.
[00:06:27] And so I'm like, I'm going to, in the age of AI, I'm going to fix my own problems.
[00:06:31] So the first one is you need to be able to look at your phone on your handlebars,
[00:06:38] locked down with the with a i should probably get sponsored by them but locked down with this blue
[00:06:45] thing right here i have lost phones i've lost 400 phones because i had a bad mount and uh so
[00:06:55] it needs your phone needs to be there and it needs to stay on it needs to be readable but
[00:07:01] more importantly it needs to have really solid tts that you can put into your ears
[00:07:06] and you need to be able to make it, um, uh, you know, searchable easily from the phone
[00:07:16] and filterable more importantly. So you need to be able to, to, to not just get flooded with stuff.
[00:07:23] Now I, I'm a small streamer. I I've never streamed. It's, it's interesting because most of the people
[00:07:28] who develop all the technology regarding, uh, this kind of stuff, they never top over a hundred
[00:07:33] people on their stream uh gpu live sm9 uh 80th baron uh rational irl eric
[00:07:43] you know a lot of us geeks we don't produce a lot of people in our streams but mushroom sauce
[00:07:52] is another one so you know but we all we all love the technology so we we dedicate a lot of our life
[00:07:58] making it better and making something new and you know so this is hopefully my contribution to this
[00:08:05] and hopefully I can get other people to contribute to but the requirements are that you have to have
[00:08:11] a phone that's running really easily on your handlebars you have to be able to filter TTS
[00:08:17] because when you're on a bike ride you cannot I knocked my front teeth out while I was responding
[00:08:24] to somebody in chat just a momentary hesitation it only took a few milliseconds probably half a
[00:08:30] second and somebody pulled out in front of me and between that and the three beers I'd had
[00:08:36] I ended up knocking my teeth out my bridge and everything and I'm still still working on getting
[00:08:41] it back it's going to be over three thirty thousand dollars of work and so you know an
[00:08:46] active IRL streamer needs to have tools at their disposal that are safe to use and and this was
[00:08:53] with tts in my ears uh but you know the chat was there and i was just a little bit of a glance at
[00:08:59] the chat while you're while you're biking is tantamount to glancing your chat while you're
[00:09:04] driving in a car uh extra emily very infamously got into an accident because she was streaming
[00:09:11] while she was driving and so there needs to be a better active irl application that makes us all
[00:09:21] safer whether we're on a bike whether we're screaming through the you know the through the
[00:09:27] streets like terry b used to do god i wish he would stream again and um or or or mikey who uh
[00:09:34] you know also doesn't stream anymore um and we need something for them or even people that are
[00:09:41] streaming who are in the car and they they need like really quick access to things that are
[00:09:47] happening. Just to give you a sense of how bad that is now, the ecosystem is now, just to change
[00:09:54] a scene. So let's say you want to change a scene. You want to change a scene. Maybe you have a camera
[00:09:59] set on the desk and you have some OBS shots that allow you to zoom in whenever it's on the Bellabox
[00:10:04] camera coming in and maybe it's on your dashboard. Mushroom Sus comes to mind. He regularly, he
[00:10:10] drives, he doesn't change his, he splits his screen. He's got, you know, the top, I think he's
[00:10:14] probably one of the um uh oh god what's the other 3d camera i forget the name of it i'm pretty sure
[00:10:22] that's what he uses because it naturally does that uh through the feed and and that's fine and all
[00:10:27] but there are times when you might want to change the view temporarily um perhaps you even want to
[00:10:35] just change it to be you know i i'm i don't want you to hear i'm ordering i'm giving my phone number
[00:10:42] to whoever at the bank you know there's just a lot of times when you need to change scenes and
[00:10:48] the number one application for doing that right now as far as I'm concerned is Muxable's IRL
[00:10:53] toolkit which runs as a privileged browser source in OBS which gives it permission to change
[00:11:02] all your scenes and everything in OBS you can start stuff to stream and it's super duper easy
[00:11:07] to use. It's big old buttons on the screen. And that was, so that was like the number one
[00:11:12] application that I needed to use. The other application that I needed to use for Muxable
[00:11:16] was IRL, um, uh, real-time IRL, the one that broadcast your, your, where you are at all times,
[00:11:24] also another app. So that's another app that has to be on your machine, on your phone, and you have
[00:11:29] to tap it. And then that's got to tie in and submit all the data and stuff. So those, those
[00:11:34] are that's two apps right and that's that gives you a real-time you know g uh gps data and all of
[00:11:40] that and then on top of that you need an app to monitor chat and this is this is where the world
[00:11:47] of irl apps kind of like has a plethora of offerings you know there's our buddy stream
[00:11:53] buddy there's there's like so many of them uh i mean i've even been forced to use you know twitch
[00:11:58] itself which by the way has gotten better it's gotten much better if you turn off the video but
[00:12:04] the twitch app itself is a horrible horrible thing to use for monitoring chat it just for somebody
[00:12:10] it's almost like somebody has never even used it while they have been irl the number of things they
[00:12:16] throw into the screen they're random like if you post a clip it takes up half the screen to show
[00:12:22] that chat that chat entry and so you don't get to see any of the other chat coming through chat
[00:12:27] Arena is another one. So there, there are a lot of competing chat apps, uh, in that space. Uh,
[00:12:34] some of them, I think like, uh, uh, uh, IRL pro, I don't, I don't know the names. I'm so sorry.
[00:12:40] There's so many of them. Uh, a few of them will allow you to incorporate sounds into them.
[00:12:45] So you can put browser sources that all that'll load up sounds. I've used that as well. Um,
[00:12:51] They all do different things to the sound on your phone.
[00:12:54] So for example, when using one of the apps that had, I think, stream stickers there so
[00:13:02] I could hear the sound come through my speaker, I lost the ability to play Spotify music in
[00:13:09] my ears through the headphones or even in an external speaker.
[00:13:12] So most of these apps are not designed to play well with each other or with the underlying
[00:13:19] you know system itself and so for that reason i'm like i got to make my own and and i addressed
[00:13:26] every single one of these issues and actually added some more uh one of the problems that i
[00:13:32] have had from the very very beginning has been to make clips so and i actually demonstrated this in
[00:13:41] a video short on youtube um but my app my nomad app and i have no idea why this hasn't been added
[00:13:49] like years ago. Okay. So I have a preview in my app. That's a screenshot. You never, ever,
[00:13:59] ever, ever, ever want. I don't care how low the resolution is. Anybody who has done any active
[00:14:06] IRL live streaming for any amount of time knows that you never want an active monitor of what's
[00:14:12] happening on the stream in general. Maybe you need it to debug an issue. Like you maybe have
[00:14:18] robot voice and you need to check that great but in general you don't want that in general you want
[00:14:23] a screenshot you want a screenshot and you want it to be like every one second every two seconds
[00:14:29] so it's showing you what's there because it's way way less battery consumption on your phone
[00:14:33] it's easier to pull up and it also provides a lot of other things like the ability to snapshot
[00:14:39] straight from your phone if you wanted to uh so my app nomad irl has the ability to preview you
[00:14:47] tap a little thing on the side and it pulls that up and it puts the screen there. And when the
[00:14:54] screen comes up, I can left swipe or right swipe to make a clip, a 30-second clip. That has never
[00:15:00] been added to anything. And the ability to make clips to an IRL streamer, especially an active
[00:15:06] IRL streamer, is absolutely critical because you cannot trust your mods and the people who are in
[00:15:13] in there, you know, taking care of you besides your mods to make clips. They just don't. I can
[00:15:21] tell you over six or seven years of IRL streaming that every time I say, Hey, we really need a clip
[00:15:26] of that. Hey, somebody clipped that or whatever. And they don't say it. Plus you've also said the
[00:15:29] words, which ended up making in the clip, which kind of ruins the clip. So another thing you can
[00:15:34] do besides that, I'm like riding along and I'll see some, a really great sunset and I'll pass it
[00:15:39] and I'll left swipe
[00:15:41] and it will count back
[00:15:43] a certain amount of lag seconds
[00:15:45] based on what my estimated lag is
[00:15:47] going through VeloBox all the way through
[00:15:50] because if you do a clip instantly
[00:15:52] it's going to be off by 7 seconds
[00:15:54] it's going to miss the best part
[00:15:55] so you have a 30 second window
[00:15:57] that clip gets queued up
[00:15:58] you go home and you can tailor the clip
[00:16:01] and rename it and everything
[00:16:02] and then post it and do all your stuff
[00:16:04] plus then you'll have the idea of clips management
[00:16:08] uh clips are not cached on on anywhere so the clips are cached temporarily on on twitch but
[00:16:15] twitch has said openly there is no guarantee that your clip will stay there and some of those clips
[00:16:20] are essential to the lore and to the existence of the channel my knocking my teeth out live for
[00:16:26] example if that clip ever died i mean that would be catastrophic to the lore of my stream to lose
[00:16:31] that. So we need a tool that's not just a comprehensive chat app, but it has the ability
[00:16:37] to manage clips, not just make them, but to also categorize them, figure out where they are,
[00:16:45] potentially play them live. My Nomad IRL has the most amazing chat view, clips view. I can scroll
[00:16:52] through all the clips, find the one I want, even search for it with voice, and I can tap on it and
[00:16:57] play it in my stream anytime I want. So I can be out on a walk and say, hey, remember that clip
[00:17:04] with whatever? And I can go in there and find it and tap it and play it. And it plays instantly
[00:17:08] because the clips cache has been downloaded that the videos themselves now live on the same machine
[00:17:16] as OBS. So they play instantly. There's no lag, which means as well, this is also addressing
[00:17:24] another issue when you have low bit rate so i didn't want to say no albs i i'm sorry i i appreciate
[00:17:33] the effort behind no albs and the people who are involved with it but the one app that i absolutely
[00:17:39] despise in the list is no albs i hate that app it has it is the least user-friendly thing i have
[00:17:48] ever encountered in the IRL tool set. And I want something that's better. There are many, many,
[00:17:54] many things that are better than Noelbs. But Noelbs has become a standard thing that's been
[00:17:58] built into everything to recover from bitrate problems and other stuff like that and to play
[00:18:03] low bitrate stuff. The reason I even thought about it is we need to be able, as somebody
[00:18:07] mentioned in the chat, we need to be able to detect low bitrate and then play those clips
[00:18:12] instantaneously. Instantaneously. We don't want to wait around for it to download them off some
[00:18:18] browser service, we wanted to instantly play the clip and then instantly fade back when the thing
[00:18:23] comes back to the point where sometimes people don't know it's a clip. I have to put a big thing
[00:18:28] on there templating the clips, which I also have. I have a template that applies to all the clips
[00:18:34] that says, depending on the conditions, what's going to go on and how to come back up.
[00:18:40] And that allows people to continue chatting and stuff, and they still have something to see. In
[00:18:45] In fact, the problem I have with my clips is that I have so many of them that I don't have, they don't play often.
[00:18:54] And there's another application, really popular trending application right now.
[00:19:01] The service is providing 24-7 clip channels.
[00:19:04] That is a thing.
[00:19:06] It's always been a thing that people have wanted.
[00:19:08] I was doing 24-7 streams like six years ago, and I got yelled at for it because there was music and fishies.
[00:19:15] and people didn't like that, but having the ability to control your stream through mods
[00:19:21] and being able to change your stream to no emojis, to just emojis only, or to chat back and forth,
[00:19:29] depending on if there's a moderator in the chat. These things all depend very heavily on
[00:19:36] server-side integration that is tied to things like your clips and to your being offline.
[00:19:44] So being able to play clips in the same channel that your primary channel is, to me, something
[00:19:52] that I want.
[00:19:52] And now that partner classification and affiliate classification is not based on your overall
[00:20:01] average, but the average for specific streams, it's no longer a factor that works against
[00:20:08] you to stream 24-7.
[00:20:10] And I think a lot of the communities out there, especially the active IRL communities,
[00:20:14] would prefer that people gather and collect and spend their time on the stream making money for
[00:20:21] the streamer passively while they're asleep. Then this is the motivation behind the 24-7 stuff,
[00:20:28] and it's working. SteadyTime has 40 people on her stream 24-7. So, you know, there are a lot of
[00:20:35] people who just want to be in the community and they want to relive those moments of the lore,
[00:20:39] And then you have new people coming to the stream who also want the lore.
[00:20:44] They don't know the lore.
[00:20:45] They don't know what clip that was about.
[00:20:47] And so they'll come into your stream family and they'll start, oh, I don't remember that.
[00:20:53] What was that about?
[00:20:54] And the other people that are veterans are like, oh, you should see it.
[00:20:56] Here's the clip.
[00:20:57] And they don't have the ability to pull all that stuff up and share the lore with others
[00:21:01] and have an interaction on Twitch while making passive income for the Spartanburg Now stream
[00:21:08] free run yes um or the pink panties or the knocking the teeth out i mean my lore i have my
[00:21:15] own lore we all have lore uh as streamers and the the lore exists it doesn't exist on discord the
[00:21:22] lore exists on twitch or potentially youtube depends on where you stream i have no intention
[00:21:28] of making this tool integrate youtube um but there's nothing stopping it from working with
[00:21:36] YouTube. It's just going to be a generic tool for active IRL stream management that runs on the same
[00:21:44] machine as OBS. And I have come to conclude over the last year that running OBS in the cloud
[00:21:54] is largely a mistake. And hear me out on this. So people who mix, the variety streamers who mix
[00:22:05] they're gaming with their IRL are not using a cloud server. They're not. They're using the
[00:22:13] machine that's on there running under their desk or someplace else. I have run in the cloud for
[00:22:18] years. I paid $2,400 for 90 bucks a month for two years of cloud-sponsored hosting on a machine with
[00:22:27] the GPU, that sucks. And so the reason the GPUs are getting more and more expensive. So having a
[00:22:35] GPU that's only there to run your live stream is getting extremely expensive. This is why really
[00:22:42] expensive services, which I strongly suggest against, I won't name them, are charging $150 a
[00:22:49] month. And to use them, you have to spin up a virtual machine. You have to sit there and wait
[00:22:55] 25, 30 minutes for the thing to come up instead of just being able to change your scene when you
[00:23:02] go outside. So for the last two weeks, I have been getting ready for my bike stream, everything,
[00:23:10] putting all my gear on, putting my IRL stuff on so people can see it, the people who care anyway.
[00:23:15] And then I've been walking out the door and I've been going up the street far enough away from my
[00:23:22] address that people don't know. And then I've been changing the scene and turning on IRL toolkit
[00:23:26] and the stream just switches over and it teleports me onto my bike. You cannot do that with a cloud
[00:23:34] server unless you're sending all of your streaming to a cloud server, which is an extra latency step
[00:23:40] that you don't need if you have OBS on a machine running a powerful GPU. In fact, the level of GPU
[00:23:48] power that I have running here, which will run anything on Ultra, would be absolutely wasted if
[00:23:54] I used an absolutely minimal GPU to try to compose multiple layers and send potentially a 4K stream
[00:24:02] at some point. So the argument to run your own OBS on your desktop machine at home for IRL is
[00:24:10] overwhelming. It's also much more cost effective because you already put that money into a great
[00:24:16] machine that you can play games on and stuff instead of paying close to $1,000, half of the
[00:24:22] cost of a really good gaming machine to a cloud machine that you hardly ever use. It makes no
[00:24:28] financial sense as an IRL streamer to do that. In fact, the reason when I started, the reason I
[00:24:35] didn't release it is because I wanted to try this entire workflow for a year and see if it worked.
[00:24:40] And that's how I know that there's a big flaw in the assumption about cloud hosting.
[00:24:45] Well, how do I keep my stream up so that, you know, when it doesn't go down, when blah, blah, blah, right?
[00:24:52] The biggest downside of this is that I know I no longer can be 100% nomadic.
[00:24:58] I now have to have this computer hosted someplace.
[00:25:02] It's got to be either with a friend or with somebody who's, I can leave it in my apartment.
[00:25:08] Somebody's got to be able to come in and touch it and turn it back on.
[00:25:10] and there are a number of things you can do to protect yourself against that
[00:25:14] and run your really crappy Microsoft Windows machine as a server at home
[00:25:19] with rebooting and restarting and security updates.
[00:25:23] How do you get OBS back?
[00:25:24] How do you get into the thing?
[00:25:25] What happens if power goes out?
[00:25:27] Is it going to come back on when the power goes out and I'm in Spain?
[00:25:29] Those are all problems that can be addressed
[00:25:31] and I already have addressed them.
[00:25:34] So you actually can run a sustainable stream using a very powerful gaming machine at home.
[00:25:42] And then you can also use that gaming machine to do other cool things, including high-end
[00:25:49] gaming, but also high-end machine learning modeling, video transcription, full-blown
[00:25:56] video transcription, which I am not going to add in Active IRL, but I have other videos
[00:26:00] about this.
[00:26:01] If you go check out my rwxrob videos directory,
[00:26:04] you can look in there at some of the scripts and stuff that are there
[00:26:06] that provide high-end transcription,
[00:26:09] GPU acceleration of my videos
[00:26:13] and provide automatic chapters, automatic hashtags,
[00:26:16] automatic title suggestions, and automatic...
[00:26:19] You probably shouldn't put this video up.
[00:26:21] Recommendations because it transcribes the whole thing.
[00:26:25] So this is an entirely separate topic for IRL streamers
[00:26:28] or any streamer, frankly.
[00:26:30] and they need to get get get get get good with managing those videos um and i mean that when it
[00:26:37] comes to vods and manipulation of that you can actually have ai help you uh assess the your vods
[00:26:45] you can even have uh ai go through your twitch vods analyze the transcriptions of them isolate
[00:26:52] places where it thinks you should have a clip and create a proposal for clips and then create the
[00:26:57] the clips for you. That is a separate topic, but using AI to do what an entire streaming,
[00:27:05] you know, editing team would do for you is should be on your to-do list to go figure that out.
[00:27:10] But, but for me, I have to produce the content first. So the content has to be produced from
[00:27:15] some kind of application. I'm actually looking at Nomad IRL right now on my phone, right underneath
[00:27:19] the camera. I have it on my phone and it's running my chat so that I can do other things on the
[00:27:26] screen with just a single monitor and i don't have to have multiple monitors and that that works very
[00:27:30] well into the whole nomad irl sorts of things uh the budget for the machine i bought i bought i
[00:27:36] bought this high-end machine running a uh radeon i'll actually put my specs out there but it it
[00:27:43] will run any game i care about on ultra including gta but i don't like gta which are three uh i have
[00:27:50] an AMD GPU on purpose because I was able to get a much, much higher grade performance instead of
[00:27:58] NVIDIA. NVIDIA is way too expensive, and I paid $1,800 for this computer. So yeah, I got it from
[00:28:07] Micro Center. You can hit me up elsewhere on the stream if you want to ask me those questions about
[00:28:11] the computer I ended up going with for this. But I'm really happy. I'm running WSL2. I got about
[00:28:17] two nvme uh gigabyte uh terabytes of ram to to dual boot into ubuntu turns out i don't need to
[00:28:23] i can do full gpu pass through with wsl uh two and thank you to senor who told me about that
[00:28:30] um because now i don't have to dual boot and i made a video i made a quick video about why you
[00:28:35] don't need to do a bit anymore uh on my youtube uh list you can go check that out um yeah make
[00:28:40] sure you do a like and subscribe and all that jazz if you want to follow along in this i will
[00:28:44] be creating a specific playlist for this. I don't know if I'm going to feature that playlist on the
[00:28:53] front page, possibly, but that playlist will be called Active IRL Development. And I'm probably
[00:29:03] going to do something like Collaborative Development because I would like to get more people on here.
[00:29:06] So we left on the list of requirements and things that the app can do with clips creation. I
[00:29:13] mentioned briefly about the latency offset. So I think one of the reasons that clips creation
[00:29:18] doesn't exist in the existing apps is because it's inevitably broken. Because if you anytime
[00:29:24] you make any kind of clip using the API, the command to create the clip is wrong because it
[00:29:31] comes in early by whatever amount of time it takes for your process BellaBox signal, I will
[00:29:40] assume or Moblin to get all the way there and we'll talk about Moblin later by the way there's
[00:29:46] a lot of things Moblin does great and so many it does it horribly and I think Eric would say that
[00:29:50] he agrees on most of them so a great guy I love him so that I love what he's doing with Moblin
[00:29:56] but if you look at the time latency that latency offset is destroys any active IRL stream it just
[00:30:06] destroys it. And people see this problem all the time. And not just for clips, right? If I was to
[00:30:12] make a clip, it would be always wrong. It would always be chopped. But more importantly than that,
[00:30:17] if I'm using any of the really great tools and data fields from, what is it, RTIRL, including
[00:30:26] speed estimates, which are on a sampling of like every 10 seconds or five seconds or something,
[00:30:32] and GPS coordinates, they're all wrong. Because all of the GPS coordinates and everything are
[00:30:37] coming in as fast as your phone can talk to the internet. And there's no concept of being offset
[00:30:46] by the latency of your stream, which is usually 6 to 12 seconds. Not to mention, it doesn't allow
[00:30:54] you to provide additional latency on purpose if you want to which you can do with obs if you add
[00:31:02] in obs latency because you don't want people to know where you are at that exact minute you want
[00:31:09] to maybe even provide like a two-minute latency maybe maybe you're someone who's streaming from
[00:31:15] a place that's very urban and you you know you're a huge streamer and you don't want people to you
[00:31:21] want it you want to have like a 10 minute latency i mean to do that kind of thing you would lose your
[00:31:26] ability to interact with your people on the stream but there's there are chances there are cases where
[00:31:30] you might want to do that but there there is no generic way to offset all of the commands of your
[00:31:36] management app so that the commands are relevant to that timestamp and uh yeah so there there are
[00:31:48] already, there are already latency settings that you can do in OBS. And those settings are available
[00:31:55] to you if you have OBS in front of you, but you can't change those settings remotely, right? You
[00:32:01] can't. So let's say, let's say you're, you're doing something that's particularly, you know,
[00:32:06] demanding latency. You want extra latency. And by the way, if you add more latency, you also have
[00:32:12] more likely, more likely solid stream because Bellabox, if you add latency to Bellabox, you
[00:32:17] know the buffers get bigger there's a bunch of things that have to change right so there's you
[00:32:22] know in in the perfect world not only would i be able to change the latency setting in obs remotely
[00:32:28] with the command on a management app but i would also be able to change the latency in bellbox
[00:32:33] buffering so that it's even more performant because it's it's it's having more time to
[00:32:38] reconstruct the packets if and there's there's a limit to how far bellbox goes up with that but
[00:32:44] I'm not putting out of my mind the possibility that something like this could integrate with
[00:32:51] those settings for Bellabox. All the other apps have. Rational IRL has worked really well with
[00:32:57] other people to help them get auto-configured and stuff like that. It's very possible that we
[00:33:03] could figure out a way that a management app like this could actually send something to Bellabox.
[00:33:11] And by the way, so the Bellabox does have a management app.
[00:33:15] It has a remote, a Bellabox remote, for which you pay $10 for each one of these remote connectors.
[00:33:21] And I'm just going to say it.
[00:33:24] It is really, really annoying that the only way to control your Bellabox is through that app.
[00:33:32] If I have a way to do it better or something, I can't extend the app.
[00:33:36] I can beg for that I make a change.
[00:33:38] I mean, even the position of the statements have pushed the stuff.
[00:33:42] Sometimes I'll put the app in a window and the notifications will push down the bit rate
[00:33:48] so I can't see what my bit rate is for each modem.
[00:33:51] All of that stuff, all of that data is available.
[00:33:53] And if we get a big enough crowd behind this, it just might work out that some of these
[00:34:00] statistics can be adopted and put into something more generic.
[00:34:04] And we know that because Bellabox Rational IRL has already added bit rate as a stream stats
[00:34:11] statistics from Bellabox Cloud.
[00:34:13] Then there's also the question of, do I even need Bellabox Cloud?
[00:34:19] And I have to tell you right now that this active IRL is going to assume you are using
[00:34:28] Bellabox Cloud.
[00:34:30] Um, and as much as I disagree with the decision to go proprietary with the backend and, you
[00:34:38] know, rationals, if you do the math, the guy's swimming in money.
[00:34:41] I mean, he's just, he has to be, if you do the math and just at $10 a sponsorship and
[00:34:47] there's over like four or 5,000 sponsors.
[00:34:49] So, I mean, I, I think that's wonderful for him and, you know, he's brought us Bella box
[00:34:55] for the most part.
[00:34:56] And there's been a lot of clones and people that are trying to use different protocols
[00:34:59] And for the most part, you know, the Bellbox cloud servers are still the best thing.
[00:35:04] They're the most reliable.
[00:35:05] As much as I hate his resistance to allowing other people in and to change, I also acknowledge
[00:35:11] that systems that are resistant to change tend to be more reliable, such as BSC Unix.
[00:35:17] And I accept that.
[00:35:20] But it is a little bit annoying.
[00:35:22] And maybe we can build a case to have some more integration for things like bitrate.
[00:35:27] So we can already get bit rate.
[00:35:29] We can get bit rate.
[00:35:30] We can get all the, you know, a number of viewers and everything.
[00:35:32] That's all easily attainable through APIs.
[00:35:35] The GPS we can get from the phone, that's another thing, okay?
[00:35:39] So when you're running RT-IRL with GPS, you're getting the immediate GPS value, and you're
[00:35:48] getting the speed value, and it's not being offset.
[00:35:49] So we already talked about latency.
[00:35:51] I'm just recapping.
[00:35:52] And now it's time to say, okay, well, what can we do with that latency?
[00:35:57] How can we have something that allows us to change the latency, but also captures that exact latency in everything?
[00:36:07] And the way to do that is to add an embedded watermark QR code with the timestamp of that frame of video.
[00:36:20] that is the only way to make sure that everybody in the entire chain knows exactly at what time
[00:36:31] that thing happened in order to calculate latency in order to do anything else now you can do the
[00:36:37] you know people can still put the date and time stamp on their videos if they want to as you know
[00:36:42] um you know more than a watermark so that it shows what time that happened like for example
[00:36:48] if I didn't have the timestamp in knocking my teeth out video, I would never know the exact
[00:36:52] moment that that happened. So it is nice to have that, but not everybody wants to pollute their
[00:36:57] screen with the exact timestamp of that information. So Active IRL will include a single overlay,
[00:37:05] the one overlay to rule them all, that has a watermark with a date timestamp in the corner
[00:37:11] that's virtually invisible and any number of components that can go into that layer so that
[00:37:20] it is just a single layer in OBS. And what that allows us to do is to integrate other tools
[00:37:27] later. So like if we want to have any of the regular, you know, browser source kinds of things
[00:37:34] can be integrated into it eventually as plugins.
[00:37:38] It could be, but if for somebody who wants to maintain use of,
[00:37:43] for example, a stream stickers scene, they can do that.
[00:37:49] They can continue to do it independently.
[00:37:51] So it's not directly attacking any of those applications.
[00:37:55] At one point, because I am so annoyed by setting up OBS all the time
[00:38:00] that I wanted to make it easy to set up
[00:38:03] all those things in OBS automatically.
[00:38:05] And I feel like that was a little bit
[00:38:07] out of the scope of Nomad IRL.
[00:38:08] I did a lot.
[00:38:08] In fact, Nomad IRL will automatically compile
[00:38:11] new features that I asked for by voice
[00:38:15] and make them available to me live
[00:38:18] and I could restart it
[00:38:19] and it would actually give me my new thing.
[00:38:21] And I was literally changing the layout of my app
[00:38:24] while I was on my bike sometimes
[00:38:25] using GitHub Actions and AI
[00:38:28] and a bunch of amazing, cool things.
[00:38:30] because it was a proof of concept it was vibe coded as a proof of concept which is the appropriate
[00:38:35] way to use vibe coding and and it was always kind of a a thought experiment about well where is this
[00:38:41] going to go and that include incorporating additional plugins like bellum's bellum's
[00:38:45] in the chat now bellum's plane bot which would look at your gps and and with a plane command
[00:38:51] would show you uh the plane that was exactly overhead within a certain distance he's the only
[00:38:57] one who has ever created that i've been telling him he needs to present on it at twitchcon it's
[00:39:01] absolutely really cool um i actually incorporated something similar to his plane bot while vibe
[00:39:06] coding that would auto detect any planes that entered the airspace and automatically talk about
[00:39:12] it turned out to be way too chatty when you live underneath an airport because it was constantly
[00:39:17] telling you every destination and every every plane um i also incorporated a full weather pane
[00:39:23] that had the latest weather updates it had uh you know the radar for the area and you know it would
[00:39:30] go back and forth um the reason i put all of that into separate views in my app in my normad irl app
[00:39:38] is because i was sick and tired of switching different views i would have to go open my
[00:39:44] chrome browser and then go to this other thing and go to this other thing in fact i i opened
[00:39:49] a view and I embedded the Bellabox management remote manager console inside of my app so that
[00:39:55] I was just in this single app and I had all my buttons and I could just tap them really quickly
[00:39:58] because the goal of IRL active IRL streaming is ease of use and to the to the effect of like
[00:40:07] the IRL toolkit pro you know what is it called muxables thing it's got you know six big old
[00:40:15] buttons and you just tap them and it gives you your options. It's really awesome. Uh, and you
[00:40:19] know, right when you're switching to it, uh, you know, but then he's got another app that's just
[00:40:23] for turning on and off RTIRL messages. It's an entire app. It's like, does that have to be a
[00:40:30] separate app? Couldn't that have been? And I guess, I guess, you know, switching between those apps
[00:40:34] makes sense, but you have to go find it. And then I used to have them all in a little folder inside
[00:40:38] on my, on my, my mobile and I would open them up and I would switch them around and stuff.
[00:40:44] Um, and I guess, I guess, you know, I'm back to sort of doing that somewhat, um, for now,
[00:40:49] but I would like to, to add some of these other things.
[00:40:51] Um, so that's a summary of all the main features that I want to add to Nomad IRL.
[00:40:56] Um, there's some, a lot of extra things that I'm going to drop.
[00:41:00] So I actually was streaming to wrist for a while.
[00:41:04] Uh, I had my own SRT, uh, LA relay that I was using for a while.
[00:41:10] Um, I had a bunch of overlay stuff.
[00:41:14] I had which direction I was going, the little mini map.
[00:41:17] I had, uh, the active title.
[00:41:20] I had the active region, all this stuff that, um, uh, RT IRL provides, but it was all offset
[00:41:27] by what was showing.
[00:41:30] So let me, let me, one of the case for the offset for an active IRL streamer.
[00:41:34] So there are a lot of bike streamers out there.
[00:41:37] And one of the appeals of bike streaming is looking at the person's heart rate and looking
[00:41:44] at their speed and incline at that exact moment in that frame of video.
[00:41:50] And those things are always off by at least eight seconds.
[00:41:54] And it got so bad, I eventually took it off my stream because my heart rate would spike
[00:42:04] and I would be getting ready to do a climb.
[00:42:06] I'd be getting ready to do a really hard climb and my heart rate would blow up and I'm at the
[00:42:13] bottom of the hill and nobody even sees it. And then it comes all the way down. The heart rate
[00:42:18] comes down before I got through the end of the hill. It's all wrong. It's all completely off.
[00:42:23] It's not tight at all to the whole thing. The thing that really stinks about that is all of
[00:42:28] that live real-time data is available outside of even using those apps because I'm using Garmin.
[00:42:35] So, a lot of you guys know, I helped mentor a kid who's now working for Garmin, he writes
[00:42:42] firmware for them, and I have been wanting for a long time to explore Garmin Connect,
[00:42:46] which is an open API that your apps can speak to, to get real-time Garmin data.
[00:42:53] And that includes the Garmin data that GBS has, it includes the speed, it includes any
[00:42:59] of the data points from GPS, which is pretty much everything you could ever care about,
[00:43:04] including heart rate so people use things like pulsoid because they you know they can do they
[00:43:10] can show their heart rate and all that but if you're integrating with garmin connect which you
[00:43:14] obviously are if you are doing anything active and you're putting it on your screen then you should
[00:43:22] be getting the data directly from garmin from the app so the only communication that happens is
[00:43:26] between the management app and that's that's running garmin connect and and you know you
[00:43:34] that's it. And then, and then, you know, that's, that's it. That's all you need. And then, but then,
[00:43:41] but then that data then needs to be offset and not sent. It needs to be not sent by the management
[00:43:48] app until the, the video timestamps synchronize, or at some point the timestamps need to be
[00:43:55] synchronized. And you can do that. You can do that on the Damon side with OBS, or you can do it not
[00:44:02] on this side. So one of the ways that I envisioned to do that is to capture all of the Garmin
[00:44:10] Connect data, which already has a timestamp, and to buffer that, send that in a buffered way
[00:44:17] to the daemon, the server, running on the machine with OBS. And then it waits around,
[00:44:25] and it waits for the time
[00:44:26] the daemon running on OBS
[00:44:29] can see every frame
[00:44:31] that's being presented
[00:44:33] in the video
[00:44:34] and those incoming video frames
[00:44:37] particularly if you use some of the new sources
[00:44:39] they also have timestamps on them
[00:44:41] and their media source has been broken for a long time
[00:44:45] that's why you get robot voice
[00:44:46] and all kinds of sketchy weird things
[00:44:48] because there hasn't been timestamp synchronization
[00:44:51] well now the timestamp
[00:44:53] synchronization is happening real time
[00:44:54] for those, you know, IRL sources that are media source
[00:44:58] and any of the other flavors of that,
[00:45:00] we now have the ability to look at the current source
[00:45:05] and estimate which data needs to be overlaid at that time.
[00:45:11] And all of the technology exists to do that today.
[00:45:15] You know, we have, and by the way,
[00:45:19] Even if we don't want to depend on the date stamps for the frames of packets that are coming in for the media source or the IRL source, we now have that timestamp in the actual video overlay itself, right?
[00:45:36] So when a frame is being sent, we know exactly what the time is there.
[00:45:44] You know, and we can offset that time or the current time with the time and the thing.
[00:45:50] And we can make sure that that data doesn't show up on the screen until it's already, you know, it's already there.
[00:45:56] And we can actively monitor what the latency is turning into over time.
[00:46:01] And then we can just make estimates on that and adjust it dynamically as we go.
[00:46:05] So those are the main things that I want to put into Active IRL.
[00:46:11] If it works out, we will be able to do a lot of really amazing things in the overlay.
[00:46:17] And that's just the initial call to arms for those people who want to help me on activeirl.app.
[00:46:27] And so I'm going to talk a little bit more about the justification and the licensing now and why I'm deciding to go this way.
[00:46:36] And then I'm going to take a break here for a bit.
[00:46:39] The main reason that I'm going with an open source license is so that people can run this
[00:46:46] software with admin privileges running as a web service that is ultimately available
[00:46:53] to the internet by somebody who's running an app that's got an authentication on their
[00:46:59] app that eventually makes its way to your home desktop machine.
[00:47:04] And obviously, that requires a lot of security consideration, because if there's any way
[00:47:09] to break out, you know, they would get access to whatever the privileged permissions are
[00:47:15] running on your machine of that service, you know, and that's just scary all the way.
[00:47:20] I'm, you know, I'm a pretty seasoned developer and security professional, so I know how to
[00:47:25] make this safe.
[00:47:26] You know, spoiler alert, it has a lot to do with a second party interface, you know, where
[00:47:34] you go out to another thing and then that thing proxies for you and it's of course it's all
[00:47:38] encrypted but it is it does have to be real time so that's kind of a big part of it um there are
[00:47:45] things that are already doing this with obs so for example the the muxable thing you actually give
[00:47:53] admin obs full access and you provide a browser uh source that has full full permissions to it
[00:48:02] which is kind of the backward way to do it, but it works.
[00:48:03] And then what that does is any of the commands
[00:48:06] that it allows to be done in its OBS sandbox
[00:48:09] can be controlled externally as long as you have the app.
[00:48:12] And I have to look into how they're able to actually,
[00:48:17] you know, get through the entire network communication
[00:48:19] at that point, but I have a feeling it's, you know,
[00:48:22] it's brokering the communication somehow
[00:48:24] to a third party out to something else.
[00:48:26] And then that thing is in communicating to the app.
[00:48:30] So it is, you know, you're handing over control of your app to potentially an intermediary
[00:48:38] third party, and you have to trust Muxable for that.
[00:48:40] And the worst thing they could do is they could really mess up the control of your stream.
[00:48:44] They could, you know, they could do all of that, or they could break out and, you know,
[00:48:49] run as OBS on your machine.
[00:48:52] Those are still, both of those things are still largely sandbox.
[00:48:55] I don't know the security model for that entirely.
[00:48:59] But there are points about that that do make me somewhat uncomfortable, beginning with
[00:49:03] the idea that I have no idea where this stuff's running and where it's coming from.
[00:49:07] Because I can't see.
[00:49:08] I can't see inside of it.
[00:49:09] It's not open source to that point.
[00:49:11] I don't think I can actually look into it.
[00:49:12] So I would rather have software out there that everybody can scrutinize and say, oh,
[00:49:18] hey, here's your problems.
[00:49:19] You don't want to do this.
[00:49:21] This would have let these people do this and this.
[00:49:23] But I also like the idea of having an application that is babysitting my entire streaming
[00:49:29] situation, including restarting OBS. And if I had not had that with NoBad IRL, I would have been
[00:49:36] completely stuck multiple times in the middle of nowhere. Everybody knows how buggy OBS is,
[00:49:43] and OBS regularly hangs for reasons that are completely outside of our control.
[00:49:48] And there's no way to restart OBS inside of OBS. You need an external service that is running that
[00:49:57] can start OBS and stop it and babysit OBS and communicate with OBS. And that is what I had with
[00:50:04] Nomad IRL. I know that that requires an independent service that's running, that's managing all of
[00:50:09] that, and that has some form of API so they can be communicated with and control OBS. Not just OBS,
[00:50:16] but potentially other applications on your system. So you're talking about putting basically a root
[00:50:23] kit which i've written root kits you're basically putting a a benign protected sandbox root kit
[00:50:32] onto your machine to control things about your machine that you want quick access to
[00:50:38] that may or may not stream avatars there's another one stream avatars get hug gets hung
[00:50:43] all the time you want to be able to start and stop that got to do it you know from something
[00:50:48] that's outside the scope of any one of the applications i mean it's got to be its own
[00:50:52] service. And if you're going to do it really, really, you know, with a concern for high
[00:50:57] availability, then you would also put another thing out there that watchdogs that thing
[00:51:03] and make sure that it doesn't go crazy and that if it dies, it also gets pulled.
[00:51:08] Then you have like double layers of redundancy and it's like watching out for it. So it's going
[00:51:14] to be quite a big undertaking. The only things that I'm going to build right away are going to
[00:51:19] be, I'm going to replace the most common tools that I use every day, changing scenes remotely,
[00:51:25] starting and stopping a stream remotely, changing the game remotely, and, you know, the category,
[00:51:31] changing hashtags, titles, and making clips, and TTS, TTS, being able to play text-to-speech,
[00:51:39] which has worked well in Nomad IRL as a progressive web app, which has access to the
[00:51:46] voice tts that is built into every chrome instance but the problem with that is that it can't work
[00:51:51] in the background so when you put your um when you put your when you put your uh your phone in
[00:52:01] your pocket and you minimize it because you don't want everybody to see around your phone
[00:52:04] you lose the ability to hear what the chat is saying and even if it's just in your head
[00:52:09] earphones and that's actually one of the biggest annoyances i tried really hard to lock the screen
[00:52:15] so that brushing up against the screen wouldn't screw me up
[00:52:18] or something after I minimized it.
[00:52:19] But the only real true way to do that
[00:52:22] is to make it into a proper app and then background it.
[00:52:25] And that's what everything else does.
[00:52:26] So I don't know if that's going to impact sound in general
[00:52:30] by holding on to the sound resource and blocking Spotify,
[00:52:35] which other apps have done that do this.
[00:52:38] So we'll have to work around that
[00:52:41] if that turns out to be a problem.
[00:52:45] I've noticed that there's two different apps, both of which I've turned TTS on.
[00:52:48] And when I turn TTS on in those apps, I can't use Spotify.
[00:52:53] And as soon as Spotify comes on, the app will stop doing TTS and they interfere with one another.
[00:52:59] And I don't know what's going on there.
[00:53:01] Currently, the application is designed to run as an Android app.
[00:53:08] And I have no intention, as of this moment, we're going to go through this.
[00:53:13] But as of this moment, I have no intention of making an iPhone version of this app.
[00:53:16] I'm going to write it in Kotlin, most likely.
[00:53:20] I was going to use one of these, you know, React Native or something.
[00:53:26] But I don't believe that is the right way to go here.
[00:53:31] Given how much interaction I want it to have with the phone,
[00:53:35] the tightest integration with the phone that you can make is Kotlin or Swift.
[00:53:40] And I have no intention of stepping into the space with Moblin.
[00:53:45] So before I go, let's talk a little bit about Moblin.
[00:53:48] And the question is, doesn't Moblin do all of this?
[00:53:51] Yes and no.
[00:53:53] Okay, so the biggest, I tried Moblin for more than two years.
[00:53:56] And my biggest complaint with Moblin is that mostly it does not provide the redundancy you need.
[00:54:05] It just doesn't.
[00:54:06] It doesn't, the communications that's happening,
[00:54:09] they're just, there are a lot of really valid attempts
[00:54:15] to try to do things, but my experience is,
[00:54:18] and I think there's many other people
[00:54:21] that have had experiences with this.
[00:54:22] And I remember Terry B just giving it up like overnight.
[00:54:26] In fact, I think, I can't say this for sure,
[00:54:28] but I'm pretty sure that his use of Moblin
[00:54:31] is one of the things that led to him stopping streaming
[00:54:33] because it's just so complicated,
[00:54:35] even though he loves a challenge.
[00:54:36] Adding multiple phones with Wi-Fi interference.
[00:54:41] I need a whole video about the things
[00:54:43] that are wrong with Moblin
[00:54:44] and why I'm back to Bellabox.
[00:54:46] The things that are right with Moblin, obviously,
[00:54:49] is if you have really strong signal,
[00:54:51] you just walk around with your phone and nobody knows,
[00:54:52] which, you know, why are you doing that?
[00:54:55] You probably shouldn't be doing that.
[00:54:59] People should know they're being streamed.
[00:55:00] I know that, you know,
[00:55:03] when i when i have my ghostbusters back on people have a good guess that they're getting streamed
[00:55:07] when i walk around and i can see on their face right away um so the very premise of stealth
[00:55:12] streaming with moblin which is super easy i've streamed inside casinos i've streamed uh anywhere
[00:55:17] i've streamed you know walking into to pubs and stuff and i've you know i've anyway i've streamed
[00:55:25] a lot of stuff in a stealth mode that after the fact i felt so guilty about that i was like that
[00:55:31] is not right. I do not want to live in a world where everybody is streaming me without telling
[00:55:36] me, even if it's legal. And so I have abandoned that entire approach to IRL streaming. And quite
[00:55:44] honestly, I wish a lot of other people would too. I think if you're carrying around a camera
[00:55:49] on a thing, people kind of know that you're streaming and that if you're on a New York
[00:55:54] street, they can avoid you. I have stream, I've had my camera on my chest on my bike on the trail
[00:55:58] and i've had moms cover their kids faces or move it because they can see the camera coming
[00:56:03] but if you can't see the camera coming i feel that that borders on unethical not really borders
[00:56:10] that's like it is unethical it is not ethical to stick a camera and live stream someone i mean
[00:56:18] it's it's one thing to go take pictures of art you know or to make a selfie video everybody knows
[00:56:25] you're doing tiktok because i can see you doing it it's another thing to like casually walk around
[00:56:30] with your phone this is how you do it by the way you hold your phone right here if you hold your
[00:56:35] phone right here you get a perfect thing you just look like you're folding your arms you can't even
[00:56:38] see your camera and i know how to still stream if i had to do it again i could do i've i've still
[00:56:45] streamed by putting like a running jacket and putting a gopro inside of a mesh pocket and i
[00:56:51] stream people like two feet away. They had no idea they were being streamed. I think it's a bad
[00:56:57] idea. And I need to make a separate video as a call to all IRL streamers to stop streaming people
[00:57:06] without them knowing it. Unless you're in a very public place. If you're on a public street riding
[00:57:12] a bike, if you're on a public street walking down a main sidewalk, if you're in a restaurant that's
[00:57:19] semi-public that's kind of a gray area because it's private property um you know so that you
[00:57:27] know you shouldn't be streaming in some places it's illegal and i'm going to be very unpopular
[00:57:31] with the iRL streamers by saying all of this but after doing it for a long time i'm just telling
[00:57:36] you i have no desire to do stealth therefore the idea of carrying around a camera to me is is is
[00:57:42] you know moblin the very appeal of moblin just goes out the window the simplicity of moblin is
[00:57:47] really nice but a couple of the other things about moblin the assumptions about moblin uh which i
[00:57:54] think are made by people who don't actually stream is one is that you want to see the picture on
[00:57:59] there right you want to see the picture on there there's like all kind of cool things you can like
[00:58:04] draw on the picture you can like uh zoom in you can do all these fancy things as if as if it were
[00:58:11] there and i think the reason all of it exists can be summarized by one comment that eric made that
[00:58:17] i heard live he said you know you don't just have to use moblin on your phone and that comment really
[00:58:25] made me pause i was like oh part of his appeal in making this and i love eric i absolutely love him
[00:58:35] he's a really great guy he's making a great tool he's very authentic and open about what works and
[00:58:40] what doesn't i i just absolutely love watching his streams but the assumption in his head
[00:58:46] you know it seems to be that you should be able to do all of this streaming without obs
[00:58:54] i think you know like he he might be actually competing with obs for you know like mounting
[00:59:01] your moblin phone and doing some streaming and then like writing on the screen and carrying it
[00:59:05] around your room and everything and that's all well and good but you don't need that if you have
[00:59:09] an iphone if you have an iphone and you're in the mac ecosystem you can turn your your iphone
[00:59:13] into a camera a live camera webcam for any mac anytime and just walk around and it's it's already
[00:59:23] done and it's a direct and then you can have that going to obs and do all your overlays you don't
[00:59:26] need all the stuff that moblin adds if that's your target the point is i don't know what problem
[00:59:31] moblin is trying to solve so that's my biggest that's my biggest problem with moblin it does
[00:59:38] not solve the active IRL problem at all. I have tried at least five times with great anticipation
[00:59:46] and hope to be able to live stream mountain biking with Moblin. And every time it's been a disaster,
[00:59:53] it's been so bad because it just doesn't synchronize the timestamps properly with
[00:59:59] between the different devices. If it doesn't, you know, it's on your phone there, you can kind of
[01:00:05] see it, but the chat overlay is stopping you from being able to see the video. So you either want to
[01:00:10] really look at the chat or the video. You don't want both, you know, and so it's just, it's, it's
[01:00:17] just got a lot of problems and the problems are all based on the assumptions. It's trying to be
[01:00:21] all things to everyone. And it's just very open about having people put in their best thing in
[01:00:25] there. Uh, and it's got IT IRL pro built in, it's got TTS built in, but you know, considering that
[01:00:31] I have it around my neck and it's secure.
[01:00:33] I can't even see the screen.
[01:00:34] So at that point, it becomes just a camera to me.
[01:00:36] Well, now I still need to chat.
[01:00:38] I need to see the chat and everything.
[01:00:40] Moblin makes one huge bad assumption, in my opinion,
[01:00:46] that you are going to be looking at the screen of the phone
[01:00:51] that is also your camera.
[01:00:52] I think that is a disastrously bad assumption
[01:00:56] and it only covers a very tiny percent of IRL streamers.
[01:01:00] And you see them, though.
[01:01:01] they're walking around and they're doing dual cam mode
[01:01:03] because they got their mobile and their one thing is there
[01:01:06] and, you know, they've got the one camera on
[01:01:09] and then they got the whole thing.
[01:01:09] So there's definitely people that want that kind of IRL streaming
[01:01:12] with a phone like that.
[01:01:13] But in doing that, they're giving away tons of other capabilities
[01:01:18] because, first of all, they have to do all of their redundant modems.
[01:01:23] You know, they get one Wi-Fi signal, which is, you know, remote.
[01:01:27] It's not Cat5 cabled in, so it's subjected to interference.
[01:01:31] from like a concert or something and then anyway i could go on and on and on with what i think is
[01:01:37] right and wrong about moblin but mostly i just want to say that it does not fit my needs and i
[01:01:44] have spent thousands of dollars trying to make it work to come to that conclusion and this is where
[01:01:50] i'm back to good old-fashioned bella box with wires the more cables you put in there even those
[01:01:56] cables come apart and they go bad and everything they are not subjected to wi-fi interference and
[01:02:02] if you are an urban streamer or you want to stream concerts or anything uh or you know you're gonna
[01:02:09] hit interference that way at some point um and so anyway that that's the reasons that i um pulled
[01:02:16] out the test going yeah it's like there there's just so many things that can go wrong uh the bad
[01:02:25] cables is the notorious problem for bella box that we've faced uh in addition the minecraft
[01:02:31] mode on the cameras and all the dji issues but that those issues also come to play with moblin
[01:02:36] which tries to be able to do cable-less uh cameras with dji which i gotta tell you is absolutely a
[01:02:44] stroke of genius that they were able to make dji cameras pair with the moblin device so easily um
[01:02:52] i mean i i was able to climb and just have the camera wirelessly from my phone
[01:02:56] from my head my head my my forehead and that was the primary thing that being able to carry the
[01:03:01] phone around but being able to have a disconnected dji cam here's the thing they've already tried
[01:03:07] that they've already tried to do disconnected dj cams with bellbox they tried that four years
[01:03:12] before moblin was even a thing and it had all the same problems dji cameras produce different
[01:03:20] video quality when they're doing uh wi-fi over wi-fi uh sorts of streaming um and you know rtmp
[01:03:27] there's rtmp has had has problems forever and then you have all the interference issues and
[01:03:32] you get too far away and you get the out of sync voice and it's just all of the same problems that
[01:03:38] that pretty much tanked the idea of wireless rtmp streaming from any camera just got revisited by
[01:03:45] moblin moblin took care of the problem of setting it up easily i mean we're talking like i used to
[01:03:51] scan qr codes with my gopro that's how committed i was to getting it to work and then getting dji
[01:03:56] to work in a similar way and i'm just telling you the only completely bulletproof way to stream from
[01:04:04] a camera from dji is webcam mode and it has to be either an action 4 or a dji pocket 3
[01:04:12] as of this filming. Those are the devices that I know absolutely work solidly with a cable. So you
[01:04:19] just have to make sure the cable is really good. And it's important that you know that because all
[01:04:23] the assumptions about active IRL that I'm making are based on some of those hardware assumptions.
[01:04:29] And that includes, you know, video quality, timestamps, and all that other stuff. So
[01:04:35] this has been a very long video. I hope that the chapters have helped you make it through it.
[01:04:41] I'm going to leave this video kind of here for a bit.
[01:04:44] I'm going to take a break and then I'm going to come back
[01:04:46] and I'm going to actually start doing some code on this
[01:04:48] and kind of working through how to make this.
[01:04:52] In fact, the rest of this video series is going to be making this thing live
[01:04:56] and calling on people who want to come in and take a peek at it.
[01:05:00] I'm also going to be changing my category on Twitch to,
[01:05:05] I'm probably going to put it under science and technology
[01:05:09] because there's multiple components in this.
[01:05:11] um, instead of software, but we'll see about that. And I mean, I, I don't know, maybe, maybe this is
[01:05:19] more of a software and game dev. We'll, we'll see. So stay tuned. Uh, if you're watching the video on
[01:05:24] YouTube, thank you for making it through any portion of this video. And if you'd like to
[01:05:29] contribute or you have something, uh, bad to say, uh, about this whole active IRL, uh, streaming
[01:05:38] thing um you know please let me know and i am okay you can i have a thick skin i'm gen x you
[01:05:45] can hit me with how i was wrong and all the things i said wrong and all the mistakes i made in my
[01:05:49] typos give it just give it to me i don't care in the comments it'll help promote the stream and and
[01:05:55] maybe it'll help me to to fix some things here um you haven't seen anything technical in this video
[01:06:01] because i wanted to be kind of in a headspace where i could talk through uh they call it rubber
[01:06:06] ducking the issue. And I'm also kind of running out of voice. So I'm going to end this video now.
[01:06:13] I will make a new video with the first active session of getting into Active IRL and doing
[01:06:19] the development. So if you want to learn how to make an application, a real application for
[01:06:26] beginning to end, that has multiple components, that includes an Android app, a server daemon
[01:06:32] that's running on your home machine
[01:06:34] and all the pieces in between,
[01:06:36] including the WebSockets protocol,
[01:06:38] REST APIs, all of that jazz,
[01:06:40] this application development
[01:06:42] is going to be very open.
[01:06:43] And any of you who want to participate
[01:06:46] in the development of Active IRL
[01:06:47] and actually make an approved PR contribution,
[01:06:50] whether you're using AI
[01:06:52] to make that contribution or not,
[01:06:53] I don't care,
[01:06:54] can receive contributor credit on the repo
[01:06:57] and therefore use that in your application.
[01:07:02] for jobs and stuff like that so this has always been something that i've done at skill stack some
[01:07:09] of you know this i started a um a learning community some years back and a big part of
[01:07:15] that community was having side projects so that we had a we had a a segment in the class called pro
[01:07:20] skill stack pro and it had kids and adults in it and the class was just building stuff and we created
[01:07:30] a new API, I mean, a new protocol entirely for a reimagining of what the World Wide Web would
[01:07:35] look like. I mean, we created all kinds of fun things collaboratively in a learning environment
[01:07:41] that we felt could also contribute to the world if it ever got picked up. And with this idea,
[01:07:48] it's very much in line with a lot of the idea behind, I think, Google's original Fridays that
[01:07:54] they would give over to people to work on their passion projects. And they would make those
[01:07:59] passion projects into product offerings, including Gmail, Google Maps and such. So this is my passion
[01:08:06] project. And I would love to have other people involved in the passion project. As such, it
[01:08:12] qualifies for my education time at work, which is what we do on Fridays. And I believe I will be
[01:08:19] rebranding Friday upskilling to be working on active IRL and making this my ongoing project
[01:08:27] for this sorts of stuff.
[01:08:29] And then any other upskilling that I need to do
[01:08:32] with regard to Kubernetes or Slurm or something
[01:08:34] will have its own category
[01:08:36] and its own one-off videos related to that.
[01:08:40] So in terms of like how my videos are gonna show up.
[01:08:43] So that's all I'm gonna say for this video
[01:08:46] and I'm gonna publish this video now
[01:08:47] and then I'm gonna take a break
[01:08:50] and we'll talk to you in a bit.
