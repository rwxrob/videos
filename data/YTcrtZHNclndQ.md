# Cool Retro Terminal

Tours cool-retro-term and its retro display profiles on Linux Mint Cinnamon, then shows how to install it with Snap after installing snapd. Also covers mirroring a tmux session in a modern terminal for readable streaming, what it's like to code on amber and monochrome green screens, and the display problems seen with Unicode characters in T-Matrix.

Honoring "boomer tech" from the early 80s with cool-retro-terminal on Linux Mint Cinnamon for fun and interesting Twitch streaming with Bash, Vim, TMUX.   -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 War Games music and cool-retro-term intro
1:05 Tour of the retro display profiles
2:34 Readable modern terminal versus retro styles
4:11 IBM 3278 and futuristic profiles
5:45 Why Linux Mint Cinnamon
7:32 GitHub source and installation options
10:15 Installing with snapd and Snap
14:34 Filippo's other projects
16:04 Coding on amber and green screens
19:18 Running it and sharing tmux sessions
21:57 T-Matrix and Unicode display problems
24:31 Repo progress, stream plans, chat and wrap-up

`#linux #terminal #coolretroterm #tmux #linuxmint #retrocomputing #snap #commandline`

## Category

Science & Technology

## Transcription

[00:00:00] Hey yeah this crazy music I think came out in 81 or 82 or something like that came from a movie
[00:00:18] called war games remember that movie so old goodie and yeah it's been fun it's been fun
[00:00:27] playing around with all these retro terminals streaming truly got me thinking about all the
[00:00:31] possibilities and of course everybody brings all their ideas to the table and the idea this this
[00:00:37] time was for uh let me turn this music down was for um a terminal in a retro style with the old
[00:00:48] green screen so before i show you how to make this let's just let me show you what you can do
[00:00:52] with it it's called cool retro terminal a lot of other people have written about it and then
[00:00:58] youtubed about it streamed about it but i thought it would be a fun way to go i mean it's just it's
[00:01:03] the obvious following to the matrix that we did uh and it's a lot of it's a lot of fun but just let
[00:01:09] me show you some of the things so we have we have a a green terminal going on right now uh but this
[00:01:16] can be changed you right click on it and go to the settings and you can take
[00:01:21] change it to amber double click yeah there's the amber one I played with the
[00:01:27] amber one for about 20 minutes in my I gotta tell you it was really hard on my
[00:01:30] eyes in fact got the sunglasses out again today because of the lights I know
[00:01:35] I look really retro but whatever and so you have the monochrome green which is
[00:01:41] the one I was running, and green scan lines, which is slightly different, it's got a little
[00:01:47] color in it. You have default pixelated, which is kind of flat. You can change all these
[00:01:57] things. Apple II, this one's crazy. I mean, look at the bevel on this. Is it bevel or
[00:02:03] is it bezel? I think it might be a bezel. And then you got vintage, which is just completely
[00:02:09] impossible to watch you know it's funny because i do remember working on screens this bad that's
[00:02:14] how but it was always like in the library or something when i was a little kid and um you
[00:02:20] know so god it's come to where it's come today uh ibm dos uh which is sort of the thing uh you'll
[00:02:28] notice that this uh this there's a little little gap on the right that's because every time i change
[00:02:34] terminals Tmux tries to make up for the missed space and I'm going to show you about that later
[00:02:42] I'm actually sharing another terminal and this is the secret it's not going crazy it's still having
[00:02:48] a kind of a fun streaming version I guess is to have another version of Tmux that's attached and
[00:02:56] I'll give you a sneak preview of what that looks like so in another very you know I contrast modern
[00:03:04] terminal my obs literally says modern terminal uh i have this nice pretty thing and so i can read it
[00:03:11] and this is of course what i've been working on uh for the last two weeks since i started streaming
[00:03:17] on twitch and uh i switched actually from solarize to the high contrast and to the 22 point font uh
[00:03:25] at the uh suggestion of some people who were watching it uh my stream on their phone uh from
[00:03:31] the car on the way to work and so i was like wow yeah we've got to got to be good to these people
[00:03:35] so so yeah so this is this is the obviously this is the one that i am almost always going to stream
[00:03:42] with these other ones are kind of fun and when my stream's not really having anything on it i might
[00:03:47] switch over to uh cool retro term that's the actual official name and we'll talk about the
[00:03:53] creator um i think that's how you say his name felipe later felipe uh anyway so a little bit of
[00:04:00] of um jump ahead there but let me show you the other versions so let's see go back to profiles
[00:04:11] we've done vintage we've done ibm dos here's ibm 3278 which is really funny this is this is the
[00:04:17] terminal i used to have to for the mainframe i used to have to log into uh to do anything for
[00:04:24] job searching within IBM it was one of their last systems to transfer over it
[00:04:31] was yeah it was this it was this junk up until that point and I mean it was fine
[00:04:36] it was a green screen is that something I coded for the whole day and the green
[00:04:40] screen and I got to tell you there's something about having a monocle color
[00:04:44] that it does something different to your focus I'm not sure what I felt like
[00:04:50] though it felt like I was slightly better the amber one gave me a headache but and I love amber
[00:04:54] but but but so yeah anyway the last profile to check is one called futuristic which I find
[00:05:02] interesting because this is this futuristic one is is closer than any of the others to the one I
[00:05:08] just showed you where we actually have an x term and it's funny because when you set your preferences
[00:05:15] for Gnome Terminal
[00:05:16] one of the options is Xterm
[00:05:19] and Xterm was one of the first
[00:05:21] ones to do color like really
[00:05:23] well and so it still
[00:05:25] remains and it's funny because when I
[00:05:27] changed back from Solarize to Xterm I considered
[00:05:29] that retro but
[00:05:31] there's obviously several
[00:05:33] levels further back we can
[00:05:35] go for retro. He's like what are you
[00:05:37] going to do next? Punch cards? I think that's what
[00:05:40] Raritan was telling me in the
[00:05:41] chat in the stream.
[00:05:42] So yeah it's a lot of fun.
[00:05:45] Let me show you how to set it up. It's actually not that hard.
[00:05:48] The trick is really getting it.
[00:05:52] If you don't know how to install Linux, I'm running on Linux Mint.
[00:05:57] It's also on Arch and on Manjaro, of course.
[00:06:01] But I'm a big Mint fan, mostly because it just works.
[00:06:07] It's very stable, and I deal with a lot of young people and old people
[00:06:13] who are trying Linux for the first time,
[00:06:16] and I hate having to explain
[00:06:20] why their Linux blew up on them
[00:06:22] because they clicked on the upgrade button.
[00:06:24] So for that reason,
[00:06:25] I recommend the most stable Linux,
[00:06:27] and currently, in my experience,
[00:06:29] Linux Mint Cinnamon specifically
[00:06:31] is the most stable.
[00:06:34] Someday I'll do a whole video about that.
[00:06:37] Oh, here's a question.
[00:06:39] Somebody popped on the stream.
[00:06:40] How do you change the modes?
[00:06:42] I can't seem to get mine to change from the default amber you actually have to
[00:06:47] right-click zeros if you are in if you happen to be in the middle of full
[00:06:57] screen or something like that the right-click might not work for you I
[00:07:00] noticed when I was full screen a lot of times it would not work it wouldn't it
[00:07:04] wouldn't pull up so since we are on the war games thing I'll go ahead and put
[00:07:10] up back on i really i like this little war game so it's i'm sure at this point it's copyright free
[00:07:15] because it's it's been around for so long um if you haven't seen war games you really need to uh
[00:07:20] i might as well plug them since i'm playing their music uh it's it's i think it's considered the
[00:07:25] first hacker movie ever uh and we've we've we've had fun on the stream with it before anyway so
[00:07:32] where do I get cool retro term? So cool retro term is from swordfish 90 on GitHub. So the URL is
[00:07:43] github.com slash swordfish 90 slash cool dash reach retro term. And this is where you go for
[00:07:53] the source code. It's also got some more examples here. And I made a mistake when Zero showed this
[00:08:01] to me the first time i'll give him the uh copyright it's not it's disney you're absolutely right
[00:08:06] acerbic you are absolutely right what am i thinking i'm so silly uh hopefully they will
[00:08:13] not come after me since i have it so low i'll put it even lower so that i don't get
[00:08:17] demonetized before i'm even monetized if i ever decide to do that on youtube
[00:08:22] uh welcome by the way so here we go uh screenshots so there's the screenshots some of the things i
[00:08:29] showed already here's the green one that's actually the really messed up one
[00:08:33] and gosh I mean these are like burn your eyes out and so when I was first
[00:08:39] installing it and I'll just mention this for zero sake because we struggle with
[00:08:42] it because I was late it's late again but back then it was really late and what
[00:08:48] I did was I skipped past the section on just grabbing the app image and or the
[00:08:59] snap is actually in snap now and i looked at the you know they got your pacman and then they have
[00:09:05] you know brew even if you're gonna do it on mac i would look at cathode a lot there's been people
[00:09:10] review cathode um and then uh ubuntu they have this thing here we do all these dependencies and
[00:09:17] then go ahead and do the install um it's actually much easier to do this snap version so i will
[00:09:24] attempt to explain how to do that uh the snap one is tied to i mean it depends on whether you like
[00:09:32] snapper we actually went straight to the compile and couldn't get qmake on here we thought we had
[00:09:36] to i was just really tired if i hadn't if i had read any of the stuff above there i would never
[00:09:41] have done this so it actually was like two steps to get it installed once i read it again
[00:09:46] in the morning fresh uh so yeah note to self don't ever do anything important at night
[00:09:51] um there's lots of stand-up about you know night rob versus morning rob snap is an all-included
[00:09:59] type of magnet package yeah and it's it's kind of controversial some people like it some people
[00:10:04] hate it uh i am kind of you know apathetic uh my kid calls me uh anyway so this is probably the
[00:10:15] easiest is to just go get the app image and run it but app images are generally
[00:10:21] put into snap and if you don't have snap installed there they're actually let me
[00:10:28] see if I can find the same search that I did but I searched for I think this is
[00:10:32] how I actually found it as I searched for cool retro term I'm gonna go ahead
[00:10:40] sheet and search for snap at the same time on good duck duck go and there we go snapcraft.io
[00:10:47] this is the one that popped up for me uh and what it uh it i mean it looked really cool and it's
[00:10:56] like oh hey it's here filippo filippo let's click on filippo he deserves a lot of credit
[00:11:02] this was all created by the way in qt with qml uh which i thought was rather interesting
[00:11:08] uh if you don't know about qt some other uh video i will talk about it qt versus gtk versus whatever
[00:11:17] other you know straight sdl whatever whatever whatever other um graphics widgets library you
[00:11:24] might like so here we are on the cool the the cool retro term it's funny i think snap's kind
[00:11:31] of picking up steam, no pun intended, so you click on install up here and it gives you the
[00:11:40] stuff to do to install it. It gives you the sudo command line, sudo snap install, okay,
[00:11:46] a little retro term. I actually did that and it said, I'm sorry, you can't do that. You
[00:11:51] need to install snapd. So I did exactly the same thing. I did sudo, in fact, I'll show
[00:11:57] you what i did so there's no mistaking it um so from a from a terminal
[00:12:06] uh i did this i did sudo first of all i did the one that they said and it didn't work gave me an
[00:12:15] error which i can't reproduce now because i'm on a new system uh but if you do see if you type snap
[00:12:22] it said it didn't have snap and then I decided sudo install snapd nope wrong thing sorry missed
[00:12:32] apt are you seeing that or no let me see if you're seeing it you know yours I'm still stuck on the
[00:12:39] other style let me change the style back to my to my favorite green so you can see it I promise
[00:12:47] not to punish y'all y'all with uh you know stuff you cannot see until uh i'm just looking at my
[00:12:56] monitor here to check and make sure yep so i'll i mean we'll use the good stuff later but so sudo
[00:13:02] apt install snapd that was the the prerequisite and then after that i could do this thing that
[00:13:08] they they listed I could do the this this sudo apt install cool oh no it was
[00:13:16] sudo snap wait we do it again sudo apt install snap d was the first one it's
[00:13:28] gonna stay it already has it so I'm gonna skip this and then it then after
[00:13:34] that you do sudo snap install cool retro term and when i did that it went ahead and installed it
[00:13:47] and all its dependencies which is what was tripping us up when we were trying to compile
[00:13:51] i'm reading chat here okay so uh zero says i installed the snap on my buntu and it gave me
[00:13:59] a warning this app could operate outside the normal sandbox environments of snap thought that
[00:14:05] was good oh that it warned you interesting i didn't know it did that um and i i have no idea
[00:14:14] whether this was a risk of being trojant or anything i think it's got a pretty good chance
[00:14:19] of not being bad mostly because there's github and filippo looks like such a nice guy i mean come
[00:14:26] does he look like he's a kind of own your system probably not you know so anyway uh he has a bunch
[00:14:34] of other really cool things by the way since we're on him uh let me show some of the other cool stuff
[00:14:41] that he's done uh actually if you just go browse through his um his fire his github uh and i'll go
[00:14:52] back there right now if you click on it he's got some really cool stuff and he looks like such a
[00:14:58] nice guy i want to meet filippo sometime even though he has a like a 1990s hack bad hacker
[00:15:04] movie name i bet you pulled swordfish from what was that oh he's italian okay i don't think i
[00:15:12] noticed that before so yeah you know kudos to filippo for putting this thing together it's been
[00:15:16] a lot of fun he actually forked a term widget just to make this thing work um this uh where
[00:15:23] is this one there's some other god what was i looking at of his wasn't limroid he has this
[00:15:29] other thing that he made where limrito dream let me see if i remember what it was it wasn't
[00:15:38] retrograde android oh crt live coding this thing has to be tried so maybe we could get a
[00:15:45] get him to show up and come to our our stream to help us set this up but i'm gonna give it a shot
[00:15:51] but check this out this thing this thing you can code and it will like visualize the music you've
[00:15:58] got going on yeah it's pretty cool okay i'm reading the chat uh no it's just a terminal
[00:16:04] does the crt actually give you good usability experience can it be a setting for work to be done
[00:16:11] and that was kind of the thing
[00:16:14] I blogged a lot about that today
[00:16:16] I went back and forth
[00:16:18] and I forced myself to use the amber one
[00:16:21] for like two hours
[00:16:22] while I was coding some shellcode
[00:16:24] and the amber one burned my eyes out
[00:16:26] I mean I was like I had a headache
[00:16:28] I don't know if it was because it was coffee
[00:16:29] no coffee or something
[00:16:30] but I could not do it
[00:16:32] I mean it was like no thank God
[00:16:35] I really know because as soon as I saw
[00:16:37] like a 4K font
[00:16:40] i was like please god give me back the 4k fonts and it was so it was just very refreshing i was
[00:16:48] very grateful um however later in the afternoon i was like messing with the green one i think
[00:16:54] zero said green was more was cooler or something so i put i'm talking about zero theory and truly
[00:17:01] a cervix there are some regulars on my stream uh great people by the way and so zero was saying
[00:17:09] Yeah, I do the green one. So I did the green one. I'm going to jump back real quick.
[00:17:12] And it was a thing, you know. And I actually, I think the difference is that I got really into
[00:17:22] coding and I was actually pretty successful. I even wrote that I felt for some reason I was
[00:17:30] more focused with just the monochrome. And when I was doing the amber one, the amber one actually
[00:17:36] let through the colors right so you did have color distinctions in the green one no there's no color
[00:17:43] it's just green you know you got green and you have your you know you have your your variations
[00:17:49] on green and you have light green and then dark green and then really really light green
[00:17:52] and and i just feel like for some reason possibly i have no idea why i was just i was able to focus
[00:17:59] better i don't know why it actually has me wondering if colors might you know people say
[00:18:04] they help you focus on the syntax and all that but you know for a long time like on my website
[00:18:09] I don't have any syntax highlighting in any of my um code fences in markdown I just have black and
[00:18:16] white because that's what you would see on the whiteboard if I if I were going to do a whiteboard
[00:18:20] in class or if I was going to print this out I do black and white and and it just really really
[00:18:25] hyper focuses you on what's there it also forces you to be creative in how you do comments and such
[00:18:30] so and i gotta tell you when i went back to the other terminal and all my comments were red and
[00:18:36] you know my keywords were white and everything that it kind of i don't know why i just kind of
[00:18:41] it wasn't the same and i'm not i don't know if it's worse or if it's better but i i'm still
[00:18:48] trying to put my head around that in fact i might force myself to code in a monochrome color for a
[00:18:55] day on a higher 4k screen just to test it i don't it won't be white um also i think there's something
[00:19:02] about the green that that is that i don't know what it just it just was nicer on my eyes or
[00:19:07] something the amber amber no black and white no way i mean that's just gonna burn your eyes out
[00:19:12] so anyway i mean those are i really i really enjoy like deep diving into those kind of questions but
[00:19:18] so back to how to install it um you know you just go get the snappy thing like i showed you
[00:19:24] can rewind the video and watch that. And you just, you go there and then, but how do you configure
[00:19:30] and run it? Well, when you run it, it's not going to be available as an app. So you're going to have
[00:19:37] to run it from the command line. And just, but just to show you, I'm going to, I'm going to jump
[00:19:44] back to my actual terminal. So here's, here's my actual terminal. And just if you haven't noticed,
[00:19:52] this exactly the same thing that is running in the other terminal. And that was a kind of a cool
[00:19:59] thing I encountered completely by accident. So when you use tmux, you can attach to the same
[00:20:08] session. In fact, you can have another person log in as that account and they can tmuxa and attach
[00:20:14] and they can share. You can actually literally sort of pseudo share a keyboard. And so when I came
[00:20:22] into uh this other terminal session which was still open and still on tmux uh i noticed that
[00:20:29] it was the same thing that was on my retro terminal and i was like oh yeah i was like wow that's cool
[00:20:35] so um i don't know why i would ever torture people with watching you know i don't i don't
[00:20:45] know if i would torture them by watching they get to watch the really horrible you know green screen
[00:20:49] and I get the nice pretty one right but you can do that right so I can I can type whatever over
[00:20:54] here I'm going to do that right now and uh and it will actually synchronize on the retro terminal
[00:21:01] because it's using the same tmux session all right so what did I do to configure everything
[00:21:08] uh all I really did was I installed let me turn the music to something more fun uh all I did was
[00:21:16] i installed tmux um i'm not not tmux i installed the cool terminal and then i i put it in my my
[00:21:26] settings just like every other thing in obs and that was enough to tell you the truth that was
[00:21:35] really it so there's not much more to do that so it's the snap thing is anybody on the chat uh who
[00:21:41] has questions about who had problems installing it with snap maybe i missed something but once
[00:21:46] once i once i found the snap site uh which is in the video i i had no problem installing it
[00:21:51] was really easy and if i mean if you know linux and um after that it was just a matter of right
[00:21:57] clicking ultimate eye crasher run a job to switch themes randomly every two seconds well i tell you
[00:22:04] what i of course i had to try team matrix right uh which uh viable another regular was like you
[00:22:13] can't mix old school green screens from like 81 and matrix they didn't they were not in the same
[00:22:21] time period and i was like because i had it i had that whole filter effect i have another video on
[00:22:26] how to do that again thanks to zeros to helping me get the the um uh the japanese characters i
[00:22:32] forget the name of them they have a special name to run in the background for the other terminal
[00:22:36] it's just high-catching fun stuff i mean this is nothing serious and but yeah he was he was right
[00:22:43] was like, well, you know, they did
[00:22:45] have green screens. Katakana?
[00:22:47] Is that what it's called? Katakana?
[00:22:48] Yeah. And
[00:22:51] did I say that right?
[00:22:52] Katakana?
[00:22:55] Katakana?
[00:22:56] Katakana?
[00:22:58] I think I'd know, but
[00:23:01] I'd love to learn Japanese one day.
[00:23:02] Anyway, so
[00:23:04] there's something to notice, though, is that
[00:23:07] this thing does not do well
[00:23:09] with emojis and things, you know, Unicode.
[00:23:11] If you look really close at this stream that it's doing,
[00:23:14] it's actually pushing over other characters
[00:23:17] because it doesn't have enough room.
[00:23:19] So the fades and stuff are kind of messed up.
[00:23:21] And you can tell because you can see
[00:23:23] like the line on the side.
[00:23:25] Oops, I'm showing you the wrong thing here.
[00:23:27] Let me show you the...
[00:23:28] I'm going to have to redo my keys here.
[00:23:31] So yeah, so you can see over here on the edge
[00:23:34] it's kind of messing it up
[00:23:35] because it's got variable...
[00:23:38] Actually, when I first run T-Matrix by itself without being in T-MUX,
[00:23:46] T-Matrix in T-MUX, it gave me a big old warning.
[00:23:50] The cool retro terminal popped a warning and said,
[00:23:53] hey, you're about to use a non-monospace font or something.
[00:23:56] So clearly it doesn't have support for Unicode, which it shouldn't.
[00:24:00] But whether the Matrix should be used with a green screen,
[00:24:05] If I was like, no, no, no, because the Matrix was on computers that were in the future slash present.
[00:24:11] And when there was a lot of, you know, tech and Neo could never have had run the Matrix on his tiny little green screen.
[00:24:18] He's right.
[00:24:19] So he likes being right, don't we all?
[00:24:23] And so I, I removed it.
[00:24:26] And so we get this, this plain thing, which is fine.
[00:24:31] So I coded, I coded an entire thing.
[00:24:34] Actually, I'm really proud of it.
[00:24:35] I finished a big part of my repo project.
[00:24:38] It will now infer where you are if you don't want to have to type in the repo all the way.
[00:24:46] But that's in another video.
[00:24:47] If you are serious about learning how to code shell or use Linux or code go,
[00:24:53] so in about two weeks, I'm going to be coding in nothing but go for a long time
[00:24:57] because this has mostly been to get my configuration files back in order.
[00:25:02] That's what this channel is mostly about.
[00:25:04] It's going to be mostly coding Go and Linux and learning about cybersecurity.
[00:25:07] So if you haven't checked us out, come on in and visit the gang.
[00:25:12] We have people from all over.
[00:25:13] We have, you know, PhD grads.
[00:25:17] We have neurosurgeons.
[00:25:19] We have, you know, CEOs.
[00:25:21] We have all kinds of people from all over the world.
[00:25:23] And it's been a fun little group.
[00:25:26] So come join our group if you haven't already.
[00:25:28] And I'm going to call that the end for this video.
[00:25:32] Any other questions before I wrap it up?
[00:25:34] I'll be
[00:25:36] highlighting this video and publishing it tomorrow.
[00:25:38] So.
[00:25:40] Can't we write our own
[00:25:42] canon round here?
[00:25:44] We write our own canon.
[00:25:46] As in like, what is canon?
[00:25:48] Is that what you're talking about?
[00:25:50] Like Star Wars canon?
[00:25:52] Or are we talking about
[00:25:54] like potato gun canon?
[00:25:56] What are we talking about here?
[00:25:57] Both?
[00:26:02] you can't just say yes i don't know what you said yes to i can't hear myself
[00:26:06] oh okay mixing matrix and old terminals right right yeah exactly right no that's circa 1981
[00:26:16] you can't do that um and of course raritan was giving me crap about well what are you gonna do
[00:26:22] you're gonna like take pictures of punch cards next he didn't say those exact words but that was
[00:26:26] is the insinuation uh mixed matrix and old terminals writing our own canon yeah uh-huh
[00:26:33] canonical yeah i actually think it's one in zeros no no judgment there uh i'm the worst uh that's
[00:26:40] what i was wondering it's like what do you got in mind you know ion canon you know anyway hey guys
[00:26:48] it's been a lot team team team matrix and punch card tomorrow you know what don't tempt me do not
[00:26:55] tempt me i'm sure there's some way to code in punch card and you if you haven't coded in brain f
[00:27:00] the f stands for fuck uh you should look it up because it's crazy it's like coding in punch cards
[00:27:09] yeah punch cards and qr codes in the same year who knows not we might not what if we made a
[00:27:15] whole language with just qr codes make them like kanji i mean it's possible we could definitely do
[00:27:21] it all right guys thanks a lot for stopping by i'm gonna post this tomorrow so come by and look
[00:27:29] at it and if i did anything wrong leave a comment take care and cut
