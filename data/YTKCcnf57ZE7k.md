# 📰 Reaction: OpenCode Drops Electron for Rust (Rune) - Do I Need to Learn Rust?

Rob reacts to the announcement that OpenCode is replacing Electron in its desktop app with a Rust GUI framework called Rune, reading through the release notes and project details. Discusses what Electron is, the Rust GUI landscape, OpenCode's TypeScript and Rust codebase split, and the move of plugins to a lightweight JavaScript VM. Concludes with whether learning Rust is necessary for extending OpenCode or whether TypeScript and JavaScript matter more.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Introduction and why Electron matters
3:00 What Electron is and how it works
6:02 Rust GUI landscape and terminal engines
9:02 Other GUI widget libraries: Tk, Qt
12:05 Desktop environments and reader feedback
15:00 OpenCode desktop features and language breakdown
18:01 Node regrets and TypeScript vs Rust
24:03 Sub-agents and desktop release notes
30:03 AI-driven browsers and Mosaic history
36:07 Who OpenCode's desktop is targeting
39:00 Plugin runtime moves off Electron
42:06 Browser engine download and Copilot comparison
48:01 Context limits and config changes
51:01 Rust for extensions, embedded and robotics
54:01 Memory safety, government requirements, AI and C
1:00:00 Openness to Rust and Torvalds comparison
1:03:00 Small JavaScript VM for agent scripts
1:06:04 Async/await history and Rust criticisms
1:12:00 Rune: the Rust UI framework announcement
1:15:07 Rune as a Qt-like widget library
1:21:03 Conclusion: do you need to learn Rust

`#opencode #rust #electron #typescript #javascript #ai #linux #programming`

## Category

Science & Technology

## Transcription

[00:00:00] Hey, I thought I would do a reaction video to this news that just came out about Electron
[00:00:07] getting taken out of a bunch of things and being replaced by rust, apparently.
[00:00:13] I don't know anything about this at all.
[00:00:15] I have been out of it for a while, but the reason I'm interested in it is because I will
[00:00:23] use anything to get rid of Electron.
[00:00:25] So I don't care what it is.
[00:00:29] And those of you who know me know my version for Rust syntax and stuff in the past.
[00:00:32] But I want to go dive into this.
[00:00:34] So this is 100% a reaction video.
[00:00:36] I haven't read anything about it.
[00:00:38] My chat is here to keep me informed and to fill me in and stuff.
[00:00:42] And I'll turn the Christmas elevator music down so that we can do this.
[00:00:47] This was during a co-working session.
[00:00:48] Somebody brought this up.
[00:00:49] And it's something I want to look at right away.
[00:00:53] So the first thing I need to apologize for is the OpenAI web page, which is absolute crap.
[00:00:59] And they don't know how to do web development, apparently.
[00:01:03] They don't know how to resize, apparently.
[00:01:05] So, you know, that means I'm going to have to figure out how to how to hack this.
[00:01:13] But so I'll show you the title really quick and then we'll hack it.
[00:01:16] So goodbye, Electron Native Desktop on Web on Rune.
[00:01:19] So probably written by AI.
[00:01:22] if you get to a smaller if you get to this size it kind of goes away but it doesn't so if at the
[00:01:29] ultimate small size like this it's fine but then nobody can read it so i'm gonna hack it really
[00:01:36] quick uh off screen so i'm gonna pause the video we did it we did hide element and it's now gone oh
[00:01:43] crap i have to do this one let's do this one let's hide this one too i'll do it really fast
[00:01:48] so whatever this thing is which is totally broken uh in fact this entire header hex box is i'm going
[00:01:56] to say ide element that might get us back thank god so we have to make up for their absolutely
[00:02:05] crappy probably ai slop that doesn't even make a page that can be resized welcome to the age of ai
[00:02:13] um so again i'm reading the announcement from the open code team that is um you know behind
[00:02:20] the whole open code thing i i think this is open code desktop it doesn't make any sense
[00:02:26] for them to replace electron in the the runtime because i know the runtime is you know the command
[00:02:32] line is not so i assume that's not what it's up what's about uh up to 100 times faster as low as
[00:02:38] 40 megabytes CPUs, 90 megabytes GPU on Windows.
[00:02:41] Task Manager, 40% smaller installs.
[00:02:44] We ditched Electron for Rust on Rune.
[00:02:47] First time I've ever heard of that.
[00:02:50] With Fluid Motion, zero chromium at launch,
[00:02:54] automatic 2.51 migration, the same app.
[00:02:57] So just a really brief tutorial
[00:02:59] for those of you who don't know
[00:03:00] what Electron is, really quickly.
[00:03:01] Okay, you can skip over this.
[00:03:02] Electron is a technology
[00:03:06] that is basically a bundled chromium which is a fork kind of of the chrome project uh chromium
[00:03:15] is at the heart of a lot of web browsers including chrome and chromium itself and
[00:03:20] there's what is it open chrome what's the other one and there's another one it's called um
[00:03:25] uh microsoft internet explorer sound familiar it's actually running chromium under the hood
[00:03:30] so the the approach has been for decades at least a decade maybe a little longer to put to bundle a
[00:03:39] web browser inside of your application and there's a lot of applications that have been doing this
[00:03:43] this is why this is massive massive news on the tech front okay um so vs code uh discord um the
[00:03:53] open code i think desktop i think we're going to read about that but anything that's got a graphical
[00:03:58] user interface, a GUI, is pretty much Electron these days. And that came about because
[00:04:05] there was a need for a lightweight graphic user interface that was not as heavy as other
[00:04:13] graphic user interfaces that had come in the past. That was also cross-platform.
[00:04:16] Eclipse is the closest thing that was cross-platform. And if those of you who know Eclipse
[00:04:22] are already like, oh my God, why did we talk about that PTSD? So the GUI world has largely
[00:04:28] been you know uh owned by electron in fact i have run messaging apps uh and vpns that had like one
[00:04:39] box that had to open i won't call them out and it was an entire electron instance so if you count it
[00:04:47] up if you look at the processes running on your machine depending on what you're running you might
[00:04:52] end up with five or six copies of Chrome running on your computer effectively because you have all
[00:04:59] these things running Chromium. And there was an easy way to get around that for a long time. I
[00:05:03] wonder why people didn't do it. You could use a web browser and you could actually broadcast a
[00:05:08] tiny little HTTP web app locally and then just use the existing web browser for that kind of
[00:05:13] thing. I still think that's a much better approach, but there's lots of reasons not to do that,
[00:05:18] including sandboxing and security and some of the things
[00:05:21] you can't do in a web browser with a progressive web app. And
[00:05:25] I've hit some of those hurdles, when using Nomad IRL, my my app
[00:05:31] for managing IRL streams. One of those, by the way, is that you
[00:05:35] can't keep it running in the background. So because that's at
[00:05:38] least I haven't found a way to do that. So creating, creating
[00:05:43] compact, tight, single binaries that have a full GUI engine in them has been ripe for a potential
[00:05:52] redo for a long time. And the terminal space has been one of the places where highly efficient
[00:06:02] graphic user interfaces and widget libraries and stuff like that has really been evolving.
[00:06:09] and Rust has been front and center in all of that,
[00:06:11] starting with Alacrity, Ghosty, and my favorite, Westerm.
[00:06:17] And so it's not news that Rust has been thinking about
[00:06:23] making terminal engines and graphic components and stuff like that.
[00:06:26] That's not news.
[00:06:27] What is news is that the Rust GUI landscape has grown to the point
[00:06:35] where it can replace all of the widgets in Electron.
[00:06:39] everything graphically that you would display an electron and do it in a way that is not detectable
[00:06:45] that means it's probably going to need to support um google material design which is kind of taken
[00:06:53] over as the standard design approach you know and i don't know anything about uh rust on room but
[00:06:58] i'm going to tell you something right now i've said it already i want to repeat it again if rust
[00:07:02] if the rust team has successfully managed an electron replacement sufficient for the largest
[00:07:08] projects that use it, and that would include VS Code. So I think what we're going to be waiting
[00:07:14] for here, I was going to put this at the end of the video, I think with Discord announcing that
[00:07:18] they're getting rid of it, with their, I think it's their Phoenix project, somebody correct me
[00:07:22] if I'm wrong, and with OpenCode, you know, which is a very progressive group. The OpenCode project
[00:07:29] so far, I have not had a lot of time to follow them. I've only been using OpenCode command line
[00:07:33] tool for a month or so um but i gotta tell you that project has seriously impressed me and yeah
[00:07:41] i mean i just so many levels for so many reasons that's a separate video but if that team has
[00:07:46] decided that that they're that that that this rust app belongs in their ecosystem then i am
[00:07:53] i am definitely uh gonna look at it i already love love love western which is one of my you know
[00:07:59] no shame acknowledgements that I absolutely love rust for that kind of thing and so so that's kind
[00:08:09] of where we're going the biggest downsides of chromium somebody's asking are just bloat chromium
[00:08:16] is bloated it's ugly it's got lots of unnecessary stuff in it sometimes you just want widgets you
[00:08:22] want graphic widgets kind of like a kt qt kind of thing like the qts since become fully proprietary
[00:08:28] in there if you have a car with a dashboard you're seeing stuff that's qt this stuff qt uh that that
[00:08:35] entire graphic widget library set that came out of the unix world that entire path towards guidom
[00:08:41] has been taken over by a proprietary manufacturer and they they have granted a perpetual license to
[00:08:48] uh the kde project if you know what that is the k desktop environment and so that has been
[00:08:57] kind of, kind of a place to watch. It's, you know, Python has a version of it. There's,
[00:09:02] there's, there's other GUI widget libraries, TK. This is, you know, the TK widget, TCL and TK
[00:09:08] widget binary library is provided as a part of Python that's still embedded with Python. We
[00:09:14] actually opened up some code projects that I wrote to redo code.org as a command line Python
[00:09:19] using TK. And we, we opened that and we saw that that was still there. So if you're shopping around
[00:09:25] for a graphic user interface library and a widget set,
[00:09:28] you know, there's a lot of them out there.
[00:09:30] There's just tons of them out there.
[00:09:32] Hi, everybody.
[00:09:33] So, you know, but by far the greatest adoption
[00:09:40] of the biggest single library for GUI environments
[00:09:44] is the web itself.
[00:09:45] There's just no debating that.
[00:09:46] The second biggest, largest has been Electron,
[00:09:49] and that was for applications that needed to ship.
[00:09:51] And the cool thing about Electron
[00:09:54] is because it had Chromium in it,
[00:09:55] That meant that people that were coding for the graphic user interface
[00:10:00] in anything that uses Electron could be web developers.
[00:10:03] And they could write CSS style guidelines and all that stuff.
[00:10:07] And it was basically just, it's a big web browser running
[00:10:11] in a way that can be just installed.
[00:10:13] So, I mean, I'm super curious to see what Rust has done with this.
[00:10:19] If they've abandoned the entire HTML, CSS, you know, JavaScript development libraries for something that's a different widget library like QT that you would see or the TK stuff.
[00:10:37] So I'm super duper curious about this.
[00:10:39] And let's go forward and continue to read it.
[00:10:41] But this is where my motivation is coming from.
[00:10:43] And hopefully that gives you a sense of why this is so significant.
[00:10:48] with fluid motion. Okay, zero chromium at launch, at launch. What does that mean? Does that mean it
[00:10:53] pulls it down if it needs it? Hmm. I mean, the first thing that this implies is, one, they either
[00:11:00] have to have a full-blown HTML, CSS, JavaScript engine built into it, if it's going to be compatible
[00:11:07] with the Electron source code, or two, they're going to have to throw out all of that and build
[00:11:14] it on something better and there's another implication here that i want to touch on just
[00:11:19] for a second so uh i forget the desktop environment now pop os i think it is they kind of lost me
[00:11:27] when they decided that they were going to rewrite the entire uh desktop environment in rust uh if
[00:11:33] you've been following the desktop environment gui wars um i haven't but there was a switch between
[00:11:39] like everything was CSS for a while, and they lost everybody on certain OSs, and there's the
[00:11:45] whole wavelength. I mean, the entire GUI widget drama has played out to maximum effect in the
[00:11:52] desktop Linux world. It's one of the reasons I'm not really into desktop Linux at all.
[00:11:57] I don't need it. I just need the server. I'm good. But I would be interested to see if the
[00:12:05] widget libraries and stuff that are akin to KT or QT from Rust are also being used for desktop
[00:12:12] environments such as Populous. I have no idea. I have no idea. If I'm getting it wrong and I don't
[00:12:19] even know what I'm talking about, please leave a message in the comments. I will be reading all
[00:12:23] the comments in this particular video because I'm personally interested in it. If the comment is you
[00:12:27] have no idea what you're talking about, then please put that and show me where I need to go
[00:12:32] you know what i'm talking about because that's why i'm doing this live um this is a really big
[00:12:36] deal to me because i actually want to do some projects i have graphic elements in them and i
[00:12:42] kind of want to know because this might be convincing me to learn rust and everybody knows
[00:12:47] how much i hate rust i just just abhor the syntax and the the i abhor the syntax of rust
[00:12:54] the compilation time and the governance board those are the three main things i hate about rust
[00:12:59] and their entire parallel computing paradigm.
[00:13:05] It's total crap.
[00:13:06] I hate all of that.
[00:13:08] It doesn't matter.
[00:13:08] I'll still do it if it means I get rid of Electron.
[00:13:10] Desktop environment is fragmented.
[00:13:13] My personal favorite is OBC.
[00:13:15] Experimental psychology GUI plugins.
[00:13:19] Extend open code desktop with zero build plain JavaScript.
[00:13:22] All right.
[00:13:26] Well, this already tells you right now that the Electron replacement has support for a web environment.
[00:13:33] Otherwise, you can't imagine putting, why would you put JavaScript in there if you can't control components with JavaScript?
[00:13:38] So they must have added their own HTML engine.
[00:13:44] So also another thing here, OpenCode Desktop.
[00:13:49] We're talking about, as soon as somebody told me this, I'm like, OpenCode, Electron, that doesn't compute.
[00:13:54] OpenCode is a command line interface.
[00:13:56] And I'm like, oh, there's people that use OpenCode Desktop?
[00:13:59] That's a thing?
[00:13:59] I didn't even know it existed.
[00:14:00] Apparently, it's a thing.
[00:14:04] So extend OpenCode Desktop with zero build plan, plain JavaScript, plugins, and plugin.toml.
[00:14:11] I made the Tommel logo, my claim to fame, go look it up.
[00:14:16] I made the Tommel logo.
[00:14:18] So use the same contract, our built-in browser terminal and review plugins run on.
[00:14:24] Install with OpenCode plug-in, add, approve permissions, and live reload with blah.
[00:14:33] Okay, I just don't understand how that's relevant.
[00:14:40] Obviously, I need to do a whole video where I play around with OpenCode Desktop, except
[00:14:44] for I really don't care.
[00:14:47] I don't care.
[00:14:48] I don't use graphics.
[00:14:49] Why would I want to use graphics?
[00:14:51] Someone in the chat put a reason that I would want to use graphics.
[00:14:53] I'm a terminal guy on OpenCut.
[00:14:54] I don't need it.
[00:14:55] Is there some better way of managing sub-agents
[00:14:59] by using the graphic user interface?
[00:15:00] Maybe.
[00:15:03] Maybe there's something I'm missing.
[00:15:04] So let me know.
[00:15:05] I know I keep saying that.
[00:15:08] I have to mention the Toma logo like every time I see it.
[00:15:12] Which, by the way, was a joke, and he went with it.
[00:15:15] Tom went with it.
[00:15:16] I'm like, okay.
[00:15:16] And he accepted it like three months after I submitted the PR.
[00:15:20] It was crazy.
[00:15:23] Yeah, I think it's more what taste you want to accomplish.
[00:15:26] Yeah.
[00:15:26] Automations, workbenches, live edits, managing automations in a full-width workbench,
[00:15:31] showing full scripts and arguments, line, and inspect the sessions automations
[00:15:35] inside the detailed site plan.
[00:15:36] Edit automations in place without losing history or state.
[00:15:41] Set optional timeout now in 30 seconds.
[00:15:44] All right, someone tell me, I really need to know this.
[00:15:49] Does open code command line, what's the language behind it?
[00:15:53] I'm kind of afraid to ask.
[00:15:54] One of the reasons I hate Cloud Code so much
[00:15:56] is that it uses TypeScript as a back end,
[00:15:58] and it's abysmally bad.
[00:16:00] The code is obviously AI slot that they threw together.
[00:16:03] So, yeah, I'm not going to go there.
[00:16:10] I don't know where to go for this question.
[00:16:11] I'm just going to say,
[00:16:12] what is open code CLI written in?
[00:16:23] you're just reading on the change log
[00:16:25] that opened your stream and there it was
[00:16:26] what's that
[00:16:28] first mate he has a new tool now
[00:16:31] but it's kind of
[00:16:31] it's kind of stopping my opinion
[00:16:33] if you're doing games you might want
[00:16:38] something like Blender
[00:16:39] yeah Blender is different dude
[00:16:41] there might be an association
[00:16:45] open code is mostly
[00:16:46] fart
[00:16:47] fart
[00:16:50] are you telling me
[00:16:57] it runs on
[00:17:05] at the core including the server
[00:17:06] the agent logic and tools are error in TypeScript
[00:17:08] the terminal UI has changed
[00:17:13] over time it was first written in Go
[00:17:14] with Bubble T
[00:17:16] and I believe it was later rewritten
[00:17:19] in OpenTui, a TypeScript library with a ZIG core.
[00:17:21] All right, that's not horrible.
[00:17:24] That's the first time I've heard of OpenTui and ZIG as a core.
[00:17:27] I have obviously been out of the loop for a while.
[00:17:31] I mean, you look away for two weeks
[00:17:36] and there's a new graphic user library
[00:17:38] and somebody ports from one language to another in this world.
[00:17:41] Why is TypeScript bad?
[00:17:44] I don't know.
[00:17:47] I just don't like it.
[00:17:49] But I could be convinced to like TypeScript.
[00:17:51] Mostly because it's not compiled.
[00:17:54] That's the main reason.
[00:17:58] So I'm going from memory and I haven't checked.
[00:18:01] Okay.
[00:18:01] The project is open source here.
[00:18:03] The language breakdown is at the page shown.
[00:18:04] I already know what I'm going to see here.
[00:18:07] Wait, why is this a 404?
[00:18:09] Because there's a paren at the end.
[00:18:11] OpenCord is...
[00:18:18] Rust is 42%.
[00:18:20] TypeScript, 33%.
[00:18:22] MDX, they're actually using MDX.
[00:18:24] Oh, my God.
[00:18:26] And TypeScript.
[00:18:27] Okay, so these are very popular picks in the modern world.
[00:18:31] And I despise MDX.
[00:18:33] I despise it.
[00:18:35] There is not a greater example of mixing stuff that should not be mixed.
[00:18:42] But, I mean, this is what people are picking in the modern times.
[00:18:48] Modern times are picking this stuff
[00:18:50] and they don't even understand why it's a bad idea.
[00:18:51] Until they do.
[00:18:53] It's a good idea.
[00:18:57] We'll be rolled out into native JavaScript eventually.
[00:18:59] I think TypeScript is better than JavaScript for sure.
[00:19:03] And I do think it'll take over.
[00:19:04] I completely agree with that.
[00:19:05] I have told people overwhelmingly
[00:19:08] that I am a huge fan of the syntax of JavaScript.
[00:19:12] I am.
[00:19:14] I really like it.
[00:19:14] Especially when you get into fat over functions
[00:19:17] and some of the more functional programming aspects of TypeScript and JavaScript.
[00:19:21] And I could be convinced to write TypeScript.
[00:19:25] I just, the problem is that this entire idea of strong typing,
[00:19:31] I don't want to get into a language war on this particular video,
[00:19:33] but the entire idea of strongly typing had to be tacked on to a language
[00:19:39] that was duct-typed from begin with to horrendous effect.
[00:19:44] the javascript era was one of the most notoriously buggy times of our world and
[00:19:51] and i have watched the the fallout from that over decades so that's been my original exposure to
[00:20:00] javascript and essentially any loosely type language has fallen out of favor with the world
[00:20:09] because of all of the crap we saw in the from the era of of loosely typed languages
[00:20:16] uh duct type languages like pearl and python and javascript um those like ruby included those
[00:20:22] those languages were popular for you know rapid applications development rad for a while but
[00:20:28] everybody realized really quickly that the rapid applications development being done in these
[00:20:34] loosely typed languages was creating tremendous fallout on in the sake of supportability and
[00:20:41] security and esoteric weird bugs because of contact contextual type switching that was just
[00:20:47] horrible for the world you know as bad if not worse than object-oriented programming in general
[00:20:53] this is why typescript was added to javascript um you know the creator of node himself uh made a
[00:21:01] video called 10 things I regret and hate about node trying to convince people to use Dino,
[00:21:06] which I was an early contributor and helper on for the testing. And I, you know, which is a
[00:21:12] compiled language and everybody knows I'm really into compiled go. And I could be into compiled
[00:21:16] rust if it had those same sorts of, uh, type restrictions and things that keep the world
[00:21:21] safe. I mean, the entire premise, I think the biggest premise from rust that people are pushing
[00:21:26] has always been type safety and hey make you know less foot guns for people to shoot themselves with
[00:21:32] um and i i disagree with that premise somewhat but but if you're going to go with that logic
[00:21:39] then typescript should be your only pick if you have to use javascript but you should be
[00:21:45] asking yourself from the get-go why am i writing this in javascript or typescript at all
[00:21:49] uh i can plan about types in 2026 we don't even read the code ai writes and just ship it
[00:21:56] to prod and ai dev process now people keep copying pasting each other's ai responses
[00:22:01] i mean no they don't do that not in any place that's actually professionally employed to write
[00:22:07] code that's not happening that's a myth people have been spreading that myth a lot and i'm
[00:22:12] you can you can say that if you want but that's not what this this is about let's go back to
[00:22:16] um ai is just a tool and it needs to be used just like any other tool
[00:22:22] and the end i don't i don't want to get into the fight about whether ai is bad or good
[00:22:26] not not today so open code is written in typescript typescript is fine strict types are
[00:22:32] awesome um strictly type code is is less readable but it's more important and ais will do a better
[00:22:41] job writing strict types it's because they can lent that they can lent the code much better if
[00:22:45] they're using strip type so at least the whole thing has been done in typescript which is fine
[00:22:50] The only solid, really good reason to pick TypeScript over another compiled language would be if you were having libraries that needed to be shared.
[00:23:01] And this has been the argument for Node from the very beginning, from the same code libraries, same code skills on the back end as in the web browser, front end and back end skills.
[00:23:15] That's where Node comes from.
[00:23:16] Hey, what if we put, you know, the optimize the JavaScript engine on the backend, then
[00:23:21] people can write server side code and front side, and then they can call themselves full
[00:23:24] stack engineers, which I've always hated that term for obvious reasons.
[00:23:28] Anyway, that's where we are.
[00:23:31] So that is a very solid reason.
[00:23:32] And I actually get a sense that that's why OpenCode is doing it.
[00:23:36] I can't prove that, obviously, but I feel like the reason OpenCode is so quick to adopt
[00:23:43] a replacement for Electron is because their open code desktop, I don't know right now,
[00:23:48] but I assume if this is their repo, that the open code desktop is probably largely run off
[00:23:54] of JavaScript and CSS and HTML elements being modified and moved around and stuff. And the
[00:23:59] only way you do that is with JavaScript. So if they're already doing that, and they've already
[00:24:03] written some core logic to handle processing of queries, maybe submitting them off to the API and
[00:24:09] all that and they have those even one library uh that's doing that kind of thing and i don't know
[00:24:14] if they do have this but if they do then and that same library is driving some of the back end of
[00:24:21] the command line interface and also the desktop interface then that makes a pretty solid argument
[00:24:26] to stick with typescript and i would i would actually be there right along with them recommending
[00:24:30] to use typescript for that thing and and i would get over my aversion for uh that i've already
[00:24:36] talked about about why by why you know um languages like or javascript have been bad
[00:24:43] not to mention that that you know they're much harder to deploy and bundle and and all of that
[00:24:48] jazz um so and i i by the way i just to be fully disclosure here i i don't even know if you can
[00:24:55] compile a type of program today i imagine it's probably possible and i just don't know i don't
[00:25:00] know that it can be done that's why i don't i don't i'm not pretending to be an authority on
[00:25:04] this i'm just seeking to understand the decisions so if you if you have any input again in the
[00:25:10] comments to help me understand the decisions behind this and maybe it'll open my my mind to
[00:25:16] writing some typescript um i've written javascript i've said i loved it in the past i it's been
[00:25:21] traditionally a web technology for me but if javascript is the you know and css and html are
[00:25:27] the new languages for gui widget interfaces that are accelerated with rust using whatever on the
[00:25:32] backend and potentially also being used in some of the desktop interfaces for Linux, then I'm in.
[00:25:40] I'm in. It's the right tool for the job if that's the case. So yeah, I don't know how to go there.
[00:25:46] Let's go back and take a look. By the way, I have nothing to do with the comments on the screen.
[00:25:53] I left the chat on the screen. I normally turn it off today, but I wanted to get some feedback
[00:25:57] from people. So hopefully no one will say anything that destroys my video and makes me have to take
[00:26:01] it down. Uh, but so far that doesn't, doesn't appear to have happened, but I do want to get
[00:26:06] feedback while we're doing this. Okay. We're almost done. Uh, here I want to go back to wait,
[00:26:12] what I pick draft battles. That was really funny. Where was I guys? Uh, here we go. Goodbye,
[00:26:18] electron, uh, partners, a Python harness. Nice. Uh, manage automations. Uh, these list defects,
[00:26:29] Like we know, the more we deploy, the less defects are produced.
[00:26:32] Yes.
[00:26:32] Manage automations in a full-width workbench showing full scripts and arguments in line
[00:26:40] and inspect the sessions automations inside the details panel.
[00:26:42] Edit automations in place without losing history.
[00:26:45] Don't know what that is.
[00:26:50] This is a changelog.
[00:26:50] Auto compaction matches official providers.
[00:26:54] Long sessions now compact before they grow slow and expensive.
[00:26:59] and this is stuff related to the right to the general open code release um two levels of sub
[00:27:05] agents by default this is interesting sub agents can now delegate to their own sub agents out of
[00:27:09] the box this is really cool i wonder what that's going to do when when somebody like xqc says swarm
[00:27:14] swarm swarm oh my god uh so rework sidebar navigation top tabs remain the default in
[00:27:23] Streamline navigation now.
[00:27:24] Tab tear outs, reopen closed windows.
[00:27:28] This is all desktop crap.
[00:27:29] I don't care.
[00:27:31] I want to know more about the underlying engine that's being used.
[00:27:35] I'm going to skip past this and see if I can find more about the underlying engine.
[00:27:39] Richer image generation and live video progress.
[00:27:42] So, okay, this actually is interesting because I have been wondering how to do image creation
[00:27:51] and interaction and and how to dump images on on the open code engine i have not done any of this
[00:27:58] yet i've been using ffmpeg to do transcription and cutting and all the manipulation of my videos
[00:28:03] which by the way i took you know 2600 videos down to 337 with the assistance of ai um and open code
[00:28:11] using the cloud pro model cloud code pro uh and sonnet frankly and i've had a lot of success with
[00:28:17] so i strongly recommend that um i am curious to know if the gui desktop for open code offers
[00:28:28] additional functionality that i'm missing out on because i'm such a command line guy
[00:28:32] if anybody has any information about that i'd be really interested to know
[00:28:36] but so far i feel like i can accomplish most everything that i would need to do
[00:28:41] without without that because as long as i have the images i can just tell them
[00:28:46] I can point OpenCode or I can point Claude at the images on my system and have them
[00:28:50] analyze them while I'm doing other stuff.
[00:28:56] GBD 6.3 Astro Prompt.
[00:28:58] Okay, we knew that one was coming.
[00:28:59] We're not going to talk about Astro now.
[00:29:03] I need to do a full video on Astro Analysis and see if I like it.
[00:29:07] Persistent variant with deadline reminders on OpenAPI keys.
[00:29:11] Browser tab, mute controls.
[00:29:14] Oh, that makes sense.
[00:29:16] built-in browser wait what the desktop has a built-in browser it now runs on an isolated
[00:29:22] sandbox with h.264 and hevc playback a mac that's cool yeah a great area of compilation because it
[00:29:37] does compile and will also run native but you need essentially another little computer ahead
[00:29:40] of time transpiling for ts yeah yeah yes arthur vader i love that little comment of yours
[00:29:49] absolutely agree with that uh audible tab show a speaker badge with one one click mute
[00:29:55] so so this this looks like open code is really kind of leaning into the let's just put the
[00:30:03] browser i feel like that there's kind of two things happening at once there's the traditional
[00:30:11] um desktop i see i feel like everybody is racing for the next gen ai driven web browser
[00:30:23] i feel like they're kind of fighting for that space right now because i mean the number one
[00:30:33] thing of your your omnibox in chrome is now basically just a prompt for an ai nobody reads
[00:30:40] past the ai that comes at the top i mean raise your hand if you actually read the urls that come
[00:30:49] after that i mean how much what percentage of time do you actually pass the ai stuff that's at
[00:30:55] the very top you know i i think i think that most human beings are they're either not even going to
[00:31:03] a web browser and you see chat gpt getting more and better and better i mean have you guys seen
[00:31:09] chat gpt work mode it's insane there's an entire video about a guy of a guy it will interact
[00:31:15] directly with your clicking on your web browser and do everything for you so you have you have
[00:31:20] the you have that whole space of let's make chat gpt you know into the web browser the browser of
[00:31:27] choice by people and yeah and then you also go back to uh everything else right you you have you
[00:31:38] have you have chrome trying to do the whole thing by ai mode at the top and then and now you've got
[00:31:43] open code adding a full-blown web browser with tabs and everything into the open code desktop
[00:31:49] it's like just open open code desktop you don't need a web browser we got your browser right here
[00:31:54] it's like a whole new take on the browser wars
[00:31:57] tell me if i'm wrong in the comments tell me what's going what you think about that
[00:32:03] do you what's going on with with this this new battle it's it's a battle for ai adoption is what
[00:32:11] it is but more importantly it's a battle for the tool adoption that integrates with ai
[00:32:20] and those tools they they're all taking this fight from a different angle some of them are saying
[00:32:27] look you can use our tool but you got to use all our models other open code is like we're open we
[00:32:33] don't care i actually think open code is going to be the next mozilla or the next mosaic i'm going
[00:32:40] to say that again I really want this emphasized in the chapter and in this video the way things
[00:32:46] are going I feel like open code is the mosaic of or the or the NCSA browser from for the new age
[00:32:57] of AI I feel like that's where it's going for those of you don't understand what I'm talking
[00:33:02] about when the internet first came out there was a web browser called mosaic um uh and it was a a
[00:33:18] one of the very first web browsers and um there was another one it was called ncsa before that
[00:33:26] so that was the very very first web browser of all time ncsa and mark andreas and i think his
[00:33:31] name is. He made it up. He went on to become
[00:33:33] super rich. I could be getting this
[00:33:35] wrong. No, it was actually
[00:33:37] NCSA Mosaic. It was actually
[00:33:39] NCSA. And then people
[00:33:41] just called it Mosaic after that.
[00:33:43] Back when the internet was fun.
[00:33:45] Yeah, so the point of Mosaic is
[00:33:49] that
[00:33:49] I mean, it was kind of, and then
[00:33:53] for those who don't know, then Netscape came out.
[00:33:55] It was the first proprietary. They decided
[00:33:57] to depart from the standard, do whatever they wanted
[00:33:59] to, starting with the blink command.
[00:34:01] and backgrounds in fact i got a job because i showed a web page with a background i'm not even
[00:34:05] kidding uh and everyone how did you do that because we they would just basically thumb their
[00:34:10] nose at the standard and say we're going to do what we want and and now we're kind of seeing
[00:34:17] this is kind of a user interface battle for between all the ais and i i would argue that
[00:34:25] And the battle for consumer, like average consumer AIs is merging with the battle for development-based AIs.
[00:34:39] And the reason I'm going to predict personally that OpenCode is going to emerge as the all-time dominant hero
[00:34:47] is because it has placed itself independent from any AI engine, to a fault, to a point.
[00:34:53] In fact, I understand from talking with friends that open code ChatGPT mode, which basically makes it so you don't have to use the application, is kind of in a gray area.
[00:35:11] And there's rumors that you can actually have your account suspended if you use that instead of using the application.
[00:35:18] Because ChatGPT has taken the position that we want this and we want you to use our tools.
[00:35:24] We want control over the tool.
[00:35:26] And I think if history has proven anything, it's that at first there's an open standard for the whole tool.
[00:35:35] Everybody uses it.
[00:35:36] And then some company comes along and takes that open standard and really capitalizes it
[00:35:40] and makes a better proprietary version of the open standard that everybody uses from then on.
[00:35:45] Sound familiar?
[00:35:47] how many of you are using Chrome? If you go by the statistics, I think it's something like 92%
[00:35:53] of the internet uses Chrome. And look, I'm not speaking on what I think of that. I'm just telling
[00:35:59] you that's where we landed. And so anyway, OpenCode, I think it's got a shot at doing that.
[00:36:07] So, and basically reading this information about OpenCode's changes to the web browser
[00:36:12] embedded in the desktop, which I have never even used, suggests to me that they're shooting for
[00:36:17] for interactive desktop-ish GUI users, at least in the development space, but possibly greater than that.
[00:36:28] I think most people's first use of AI is Gemini because they're using it in the web browser.
[00:36:34] The second is probably ChatGPT because they want to put it on their phone.
[00:36:36] After that, they're wanting to do serious stuff, and they're trying to look at different models.
[00:36:42] In order to use different models, the best way to use multiple models from different providers
[00:36:47] is open code.
[00:36:48] That's my take.
[00:36:50] RandomDev says,
[00:36:54] on Microsoft Conference 2,
[00:36:56] live install Chrome
[00:36:57] because Edge didn't work.
[00:36:58] You still have an escape box somewhere?
[00:37:02] You have an actual...
[00:37:04] Yeah, anyway.
[00:37:05] Smaller delta updates
[00:37:06] and app image auto-updates.
[00:37:08] Desktop updates now.
[00:37:08] Apply verified binary deltas
[00:37:10] instead of reloading
[00:37:10] a full app each time.
[00:37:11] Okay.
[00:37:12] They're using Linux app images.
[00:37:16] Oh.
[00:37:17] I hate app images, but don't get me started.
[00:37:21] Nix gains native desktop package.
[00:37:22] That's cool.
[00:37:23] They're definitely into Nix, most people are.
[00:37:26] It just chromium underneath, which is weird.
[00:37:28] Why would you have to if it didn't work, right?
[00:37:31] I know, MCP server skills gateway and company sign in.
[00:37:35] Connected MCP servers now expose their own skills.
[00:37:37] Oh, wow, that is really cool.
[00:37:40] For those of you don't know what MCP,
[00:37:42] it doesn't stand for Massacre Control Program
[00:37:45] If you saw Tron, when they named it MCP, they had to, did they, at least one person involved
[00:37:51] in that decision had to see Tron, original 80s Tron.
[00:37:55] Every time I see MCP, I can't think of anything else.
[00:38:00] I have to show you what I mean by that.
[00:38:03] There's the MCP.
[00:38:15] Okay, I can't, I'm going to get demonetized.
[00:38:24] Anyway, I just could not, how's it going?
[00:38:31] All right, we're making a video here.
[00:38:33] We're almost done.
[00:38:34] So, breaking changes, desktop GUI plugins removed,
[00:38:36] PsychoScript ahead of Stable.
[00:38:39] I will go to desktop and the embedded web UI,
[00:38:41] now run on Rune instead of Electron.
[00:38:43] Let's read about this.
[00:38:45] and SolidJS.
[00:38:48] Is that yet another JavaScript framework?
[00:38:52] God, I cannot keep up.
[00:38:54] The beta desktop channel is retired.
[00:38:57] Only OpenCodeLatest and OpenCodeDev publish.
[00:39:01] GUI Plug is moving to PsychoScript.
[00:39:03] As GUI Plug has approached their stable release,
[00:39:08] old Electron and Legacy GUI Plugins now run on PsychoScript
[00:39:10] instead of Electron.
[00:39:11] Electron SolidJS runtime.
[00:39:14] So existing GUI plugins will need to be updated.
[00:39:19] Server and 2A entry points keep working.
[00:39:20] We have no further plans to change the plugin runtime
[00:39:23] and plan to move GUI plugins to stable soon.
[00:39:25] Yeah, right.
[00:39:27] Everybody just groaned.
[00:39:33] All the early adopters just seriously groaned.
[00:39:36] They just had the rug pulled out of them
[00:39:41] and they got to port everything
[00:39:42] because they have a breaking change.
[00:39:43] It sounds like NeoVim development.
[00:39:45] Oh, we promise it's the last one.
[00:39:48] This is the web world, web fatigue.
[00:39:52] I don't even know what SolidJS is.
[00:39:57] I probably should care, but I don't.
[00:40:00] I don't care about these GUIs.
[00:40:01] If I ever start writing a GUI and I need to be able to understand the code that my AI makes for me,
[00:40:06] I will learn it, but right now I don't care.
[00:40:10] Seriously, like how your GUI widgets work
[00:40:12] is one of the most vibe-codable things in the world.
[00:40:15] I really don't care.
[00:40:18] I just want my button to work.
[00:40:19] So Solid is similar to Preact.
[00:40:24] Oh, is it?
[00:40:24] And you remember why Preact was created, right?
[00:40:27] One of my biggest medium posts of all time
[00:40:30] was why you should use Preact instead of React
[00:40:32] because React was not open source software
[00:40:34] according to several resources.
[00:40:35] This is going way back to 2020, 2019.
[00:40:40] and now that that's all changed spell js is awesome yeah yeah spell js is the one i would
[00:40:50] have gotten into if i was going to do a framework but i i i really liked uh the one from mr angular
[00:40:56] who left the angular world what's it called god i can't remember it now i feel really bad it was
[00:41:01] the most progressive you could you could add on to it where you didn't have to bite off on the
[00:41:06] entire react ecosystem uh before it's stabilized yeah that's the web fatigue that's web framework
[00:41:13] fatigue a navigation layout through legacy views okay web links open in default browser
[00:41:19] open on your os default browser instead of built-in browser oh that's interesting
[00:41:25] remember that thing i said about open code trying to become the web browser looks like they gave up
[00:41:32] on that um that makes sense though because people have strong opinions about the web browser they
[00:41:39] want to have used uh so uh hold shift when right clicking blah blah blah wait what if you want to
[00:41:49] open it in the open codes browser this means that they had enough people complain about their
[00:41:53] attempt to take over the browser market that they added a setting and changed the default to open
[00:41:57] the person's web browser but it means they at least attempted it so you guys
[00:42:06] are trying different browsers you can keep doing that that's fine the arc
[00:42:11] browser is gone it was flex oh boy platforms and browser download desktop
[00:42:16] requires a mac os windows and Linux DLC 2.3.1 when browser is enabled desktop
[00:42:22] downloads about a 200 megabyte browser engine
[00:42:29] in the background shortly after launch.
[00:42:31] Okay, so they factored out the browser completely now
[00:42:41] so you don't even have to have it downloaded.
[00:42:45] That's interesting.
[00:42:46] I bet that's probably because of the lighter weightness
[00:42:50] of the new whatever desktop they're doing.
[00:42:52] I mean, their integration.
[00:42:53] Desktop environment variables, open code disabled, blah, blah, blah.
[00:42:56] Web UI, new browsers and cookie-free pairings are required.
[00:43:00] Newer browsers are required.
[00:43:03] The embedded open code serve Web UI.
[00:43:09] Requires WebAssembly, JSPI, Chrome, and Edge.
[00:43:15] You've got to be kidding me.
[00:43:22] Are they writing web components in Rust
[00:43:26] and using them in WebAssembly?
[00:43:28] Disney did.
[00:43:29] Chrome or Edge, Firefox 153, Safari.
[00:43:38] All iPhone and iPad browsers.
[00:43:42] Web GPU is optional.
[00:43:43] You can have...
[00:43:48] running some version of gpu code in your web browser makes me really grown
[00:43:56] repairing browser sessions open code session cookies no longer are i don't care kind of some
[00:44:06] reverse proxy cache okay desktop only file previews okay next cli flake package temporarily omits
[00:44:13] the embedded web UI.
[00:44:15] What?
[00:44:17] Apparently they've removed
[00:44:20] the web UI or they've made it modular.
[00:44:21] That's interesting.
[00:44:24] I wonder if that had something
[00:44:26] to do with the move to Rune.
[00:44:27] Maybe it doesn't have as broad
[00:44:30] spectrum support
[00:44:32] for the web framework
[00:44:34] like Electron does.
[00:44:35] That'd be interesting to know.
[00:44:38] You can say that the
[00:44:43] The OpenCode desktop just provides better overlay if you're running more agents and built-in
[00:44:47] browser.
[00:44:47] Other functionality is the same.
[00:44:49] I do like that.
[00:44:51] And I think that's probably why they wrote it all in TypeScript.
[00:44:54] And for that, I can't fault them.
[00:44:56] I think it probably makes it easier for them to call into the OpenCode, open to the Claude,
[00:45:04] because Claude's all TypeScript, too.
[00:45:08] And, yeah, so, and I used GitHub Copilot plugin for, like, four or five months on a really major project, and I will never touch it again.
[00:45:16] Not after OpenCode.
[00:45:18] After the latest OpenCode, I just won't touch it.
[00:45:21] It's, like, they are so far behind how amazing OpenCode is just from a user experience on the command line.
[00:45:29] I don't even want anything to do with GitHub Copilot ever again.
[00:45:33] And I was a massive, massive fan of it last year about the same time.
[00:45:38] um standard cli builds npm homebrew aur i mean when i found out that open code can
[00:45:46] encapsulate the cloud code pro installation and use my subscription without having to add an api
[00:45:55] to do you know to get which is a completely different billing thing i was a hundred percent
[00:46:00] sold and then somebody told me you can do the same thing with your chat gpt account and and use your
[00:46:05] subscribe account or $20 a month subscription account versus paying for the much more expensive
[00:46:10] API token approach, which you can only do. Copilot doesn't do any of this encapsulation stuff like
[00:46:15] OpenCode does. I was like, I am never, ever looking at anything else again. Yeah. Copilot
[00:46:22] was good at the time, but it quickly, at the time, people were saying, no, OpenCode just doesn't do
[00:46:27] it. OpenCode just doesn't cut it. I remember people in my chat saying, OpenCode's too buggy.
[00:46:32] don't even try. And the acceleration from that time to now is overwhelming. I mean, it's just,
[00:46:40] you know, it's just gone so far. Configure what you need based on the docs. Yeah.
[00:46:51] Yeah. And the fact that the desktop is built on top of the command line and they're using the same
[00:46:57] code base one it justifies typescript completely and two it makes a lot of practical sense from a
[00:47:05] design perspective it means they're going to be able to iterate a lot faster which means they're
[00:47:09] going to be able to stay ahead of of of copilot they are and you know what i one of the things i
[00:47:16] liked about github copilot and the github command line tools is written in go and i really do like
[00:47:19] the interface the fact they pick go for a single binary but that that might end up hobbling them
[00:47:25] when it comes to integration with other tools,
[00:47:26] particularly cloud code.
[00:47:28] I don't know if there's any interactions
[00:47:31] between the underlying thing other than,
[00:47:33] I mean, I don't know if it's inspecting the code
[00:47:34] that it's using or, you know,
[00:47:36] because it's all open and it's not compiled.
[00:47:38] So, or if there's like a layer of abstraction
[00:47:40] or if they're just using the arguments
[00:47:41] to cloud code from the command line.
[00:47:43] I have no idea how that interaction happens.
[00:47:45] I don't care.
[00:47:46] It just works.
[00:47:47] Really, really solidly works for me.
[00:47:53] people just the technologies i agree um people pretending copilot was a fad no people okay
[00:48:01] copilot in the web browser in vs code was a joke i mean it was an absolute joke i don't need
[00:48:07] auto completion of every single bit of open source code that microsoft has stolen over
[00:48:13] 10 years to make vs code work with ai i didn't need that i never needed that the agentic stuff
[00:48:21] yes please i yes please yes hell yes so default behavior and config changes
[00:48:31] cloud and gpt context limits cloud models above 432k now cap at 4300 token access crosstalk
[00:48:36] providers including cloud agent subscriptions auto compacting near to match the tropics default of
[00:48:43] 1M for models. On direct open AI API case GPT sole and Terra cap at 500,000. I've been using GPT
[00:48:53] Luna a lot at work and it's been working fine for operations tests, not heavy duty stuff.
[00:49:07] Yeah, console working space, timeouts, desktop settings, upgrades to CPU floor, open Echo
[00:49:15] plugin.
[00:49:16] I wanted to get through this because I actually want to read more about the Rust stuff.
[00:49:22] I didn't mean for this to be a change log review.
[00:49:26] Yeah, what, what?
[00:49:28] Open experimental API generate speech?
[00:49:30] Oh, my God.
[00:49:33] Word to word, time segments plus custom consoles and real-time providers.
[00:49:36] I'm already using, you guys know I'm using Super Whisperer for all of my text conversion,
[00:49:41] which applies across the board to anything on my system.
[00:49:43] I think that's the preferred workflow.
[00:49:45] I don't think I will ever change that.
[00:49:47] I've got a lifetime sub to that.
[00:49:48] This per tool voice translation stuff doesn't appeal to me as much.
[00:49:55] They're doing a development on the CLI rewrite in Rust.
[00:49:59] Oh, really?
[00:50:02] OpenCode native?
[00:50:06] Does that include the desktop?
[00:50:07] I'm going to click on that.
[00:50:09] This sounds important.
[00:50:16] We've got to read this.
[00:50:16] Why am I reading this, and why am I so important?
[00:50:19] Because I have read.
[00:50:21] There's two things.
[00:50:22] This is the reason.
[00:50:23] I've already talked about this, so I'm going to say it again, though.
[00:50:25] The reason that I am interested in this release more than anything,
[00:50:29] and I'm making a video about it, is because I'm trying to answer one question.
[00:50:33] do I, rwxrob, need to learn Rust?
[00:50:37] That's the question I'm asking.
[00:50:41] And so far, this review has suggested
[00:50:48] it would be nice to learn Rust,
[00:50:50] but it hasn't made it mandatory.
[00:50:51] And we might uncover some things here.
[00:50:56] We might uncover some things,
[00:50:57] like if I want to make a command line plugin module,
[00:50:59] then I'm going to need to write it in Rust.
[00:51:01] If I want to extend a future version of code by write my own skill or write some sort of
[00:51:07] plugin or something, and it's going to use some sort of Rust integration with Tommel
[00:51:10] configuration, I made the logo, by the way, then I am going to want to learn Rust for
[00:51:16] that, but it wouldn't be mandatory.
[00:51:17] There's another reason to learn Rust that has been looming that's a separate topic that
[00:51:22] I'll talk about a lot more tomorrow in my upskilling, and that is embedded computing
[00:51:27] for the AI, the coming AI robotics age, which is the next big thing. I would bet any bit of my
[00:51:39] last salary for the rest of my life on this prophecy, the next big wave, just like the
[00:51:47] internet and PCs and the wheel, for God's sake, is going to be AI driven robotics. It already is.
[00:51:54] And people are doing it just like ARPANET was around in 1987.
[00:51:58] But it hasn't hit mainstream.
[00:52:00] And I think that the biggest place to get a really kick-ass, amazing job
[00:52:07] is going to be embedded device programming.
[00:52:11] I think it's going to be embedded device programming.
[00:52:15] And so I have been focusing all of my skill set on developing those skills.
[00:52:20] Because whether I'm alive or not, I really wanted to do that.
[00:52:23] Plus, I really love embedded development.
[00:52:25] I've been playing Shensen.io and playing, you know, learning assembly or a form of assembly.
[00:52:30] I've been, you know, always intrigued by SIA on the low level.
[00:52:34] And so that has caused me to really, really seriously look at Rust.
[00:52:38] Amazing streamers and other people have been using Rust to do low-level security things,
[00:52:43] writing their own hypervisors that then they can understand how Windows internals are working
[00:52:49] and all kinds of amazing things that they've been doing in Rust at their very lowest level.
[00:52:53] then, of course, we have the whole Rust support in the Linux kernel, which is a thing. For a while,
[00:52:58] it was kind of mythical, and people were talking about it. It hadn't really been adopted. But in
[00:53:03] 2027, we're not quite there yet, but in 2027, you know, Rust is a pretty solid part of the Linux
[00:53:09] kernel. I mean, it's not part of the Linux kernel. It's still allowed for mod probe plug-in
[00:53:16] development. It's not, no part of the kernel is written in Rust. But Firecracker, for the best
[00:53:22] micro vm platform on the planet was written in rust all of the hyper fast super good i mean rip
[00:53:28] grip doesn't convince me right things like that they don't even the terminals don't convince me
[00:53:33] to learn rust that's like really great i'm happy for them you can write that i'll use your tool
[00:53:37] i'll i'll praise your tool i don't need to learn it if if i need to write code you know fast quickly
[00:53:43] and well that can be reused by the skill set across the board and i need to be compliant with
[00:53:49] government of the United States has a requirement that no new systems shall be built in any language
[00:53:57] that doesn't deal with memory safety properly. It doesn't matter what I think about the unsafe
[00:54:01] and all of that and rust. The government of the United States, which is where a lot of
[00:54:05] security software gets written as well, requires a language that doesn't do that. And there's only
[00:54:10] two that do. Go and rust. They're basically saying you can't write anything for us in C.
[00:54:19] So if based on all of that, and everybody knows how much I love Go, and Go is hands down the best command utility tool.
[00:54:27] As far as I'm concerned, it's the best tool for that sort of thing.
[00:54:30] But Rust is definitely the best thing for the lower level stuff.
[00:54:34] And I don't think Rob Pike himself would claim that was ever his intention when he created Go.
[00:54:40] It was to create low level, writing your own hypervisors and OSs and stuff.
[00:54:45] And you can do that in Rust very effectively, apparently.
[00:54:48] You can do it in Zig as well, which I have also considered, but that's not as mainstream
[00:54:52] as Rust, and I don't think that will get the adoption.
[00:54:53] So let's read about the OpenCodeNative preview in Rust so that I can decide if I need to
[00:54:59] start learning it.
[00:55:01] OpenCodeNative is a new terminal client for OpenCode written in Rust from AnomalyCode,
[00:55:08] the same people that did OpenCode.
[00:55:09] It looks at works like OpenCode2E, the terminal UI, and uses the same server, which is included
[00:55:17] in the download.
[00:55:18] Do they have a server behind it?
[00:55:19] That makes sense.
[00:55:20] God, I just love their whole architecture.
[00:55:22] This is a preview.
[00:55:25] We have not run it on Linux 64.
[00:55:26] Mac OS Windows or Linux AMB.
[00:55:28] ARM 64 files are built the same way,
[00:55:30] but we have not tried them yet.
[00:55:31] That's why I have a Linux 64 machine,
[00:55:34] which WSL2 qualifies for that.
[00:55:37] It also means I can play Dota 2 on my computer,
[00:55:40] which I know you can do on Linux, too.
[00:55:42] I don't want to hear about it.
[00:55:44] And Swift, how about that?
[00:55:46] You can't do that on Linux, period.
[00:55:47] I tried it.
[00:55:48] What's new since 0.1.0, preview 5.
[00:55:52] Unified Subagent pop-up and Child Session Chrome?
[00:55:56] Well, this feels like that this project hasn't caught up
[00:56:02] with the desktop stuff happening with Roon yet.
[00:56:04] If I'm guessing, when was this posted?
[00:56:07] Last week.
[00:56:11] Why would they have Unified Subagent pop-up
[00:56:16] and child session Chrome.
[00:56:17] Replaces the inline bottom row
[00:56:21] of floating floor pop-ups
[00:56:22] that is your shell script's terminals.
[00:56:23] Type to filter.
[00:56:26] Child sessions hide the prompt.
[00:56:28] I don't understand the Chrome referencer.
[00:56:32] You said that because of AI,
[00:56:38] Rust is going to become the common language.
[00:56:40] I don't think Rust is easier to write
[00:56:43] with AI than Go is.
[00:56:46] I think the argument that...
[00:56:49] Look, I don't think there's enough data
[00:56:53] to decide whether AI can write Rust better than C.
[00:56:58] Rust is definitely better...
[00:57:05] This is a really big question mark.
[00:57:07] Honestly, I do not have an opinion on that yet.
[00:57:10] In the past, I've thought that the age of AI
[00:57:15] was going to eliminate the benefit of writing Rust
[00:57:19] because an AI can write absolutely safe C.
[00:57:23] The real question is,
[00:57:26] do the AI models that have been built upon C
[00:57:30] automatically account for the limitations of C
[00:57:34] or do they not?
[00:57:37] And the other question remaining is,
[00:57:42] the most important thing about a language
[00:57:44] that an ai can write is that it can be reviewed quickly and the question is can c code be reviewed
[00:57:51] quickly by a human faster than rust code and i don't have an opinion on that yet because i don't
[00:57:58] know either language well enough to scan it um but you know what i'm saying so this is why i think
[00:58:07] python remains the king i mean anytime my agents have to do anything out of the box and i haven't
[00:58:13] done any customization. They always write Python code, show me the Python code and say, hey, can I
[00:58:18] run this? Because they can write pretty complex things with Python and Python is super easy to
[00:58:22] read. The same sort of thing could have been in Perl or even Node, but the AIs tend to prefer
[00:58:28] Python and Python is easier to scan as a user. So, you know, as much as I might not like Python for
[00:58:33] other reasons, it is definitely hands down the easiest language for a human to scan.
[00:58:39] And if you take that same argument to one of the,
[00:58:44] you know, bottom line,
[00:58:45] I think that your selection of a language on a project,
[00:58:48] one of the criterion for that has changed substantially,
[00:58:54] and that is how easy is the language to grok?
[00:58:57] Elixir would be a good one.
[00:59:01] So if you can scan the language and understand it,
[00:59:05] and if the percentage of your developers
[00:59:07] can scan the language and understand it.
[00:59:09] I mean, Python is a no-brainer here.
[00:59:10] Everybody knows Python.
[00:59:12] They may not like it, but they all know it.
[00:59:14] Not everybody knows Rust, and not everybody knows C.
[00:59:18] But the up-and-coming generations, I would argue,
[00:59:23] are going to know Rust more than they're going to know C.
[00:59:27] That's just a hypothesis.
[00:59:29] I have no data on that.
[00:59:33] Based on based on my completely anecdotal contact with people and what they're talking about and how frequently I hear I code rust, by the way, I know that the fascination from extremely intelligent people with rust overseas is extremely high.
[00:59:51] And, you know, so I I feel like I I feel like that is worth considering.
[01:00:01] And in fact, I feel like I'm channeling a little bit of Linus Torvalds when he says,
[01:00:05] hey, we have to make room for new things.
[01:00:07] For that guy who had to put himself into rehab for his anger issues to say we need to open
[01:00:17] our minds here, and when he says that, he's specifically referring to Rust, I need to do
[01:00:25] the same thing.
[01:00:25] And that means if a new generation of coders, really intelligent people, are really, really,
[01:00:30] really into the Rust language for whatever reason, it really doesn't matter. The fact that they are
[01:00:34] into that language and there's that many of them that are interested in it all by itself needs to
[01:00:40] be considered. Because if you're going to make a project, you want to pick a coding language that
[01:00:46] people are going to use and adopt and that smart people are going to want to work with.
[01:00:49] And a lot of really intelligent smart people love Rust. It doesn't matter what I think of
[01:00:55] the syntax. It doesn't matter. What matters is, can the language, what can the language do? And
[01:01:00] is the language going to be able to be supported? And the argument against Rust pretty dramatically
[01:01:05] up until very recently has been, this language killed my project. There's a really great blog
[01:01:10] about this. This guy who tried to adopt Rust for an entire project and ported the whole thing. And
[01:01:16] his team actually had all kinds of psychological breakdowns and stuff because they tried to code
[01:01:22] rust it's absolutely crazy you should go find them i'll find the blog and post it he had he said he
[01:01:27] said i said i watched he was a project manager he said i watched my whole team question their
[01:01:32] abilities and question everything just by switching the project to rust because the language is so bad
[01:01:37] it's just so bad i i wish rob pike had been involved in making rust uh because rob pike
[01:01:44] understands simplicity and compilation time and he's been around since bell labs time i wish that
[01:01:50] he had been around to innovate a language that started in somebody's garage while they were
[01:01:56] working at Firefox. So, you know, anyway, it doesn't mean I won't learn it. Anyway,
[01:02:02] so let's keep reading. Plugins in runtime, move script plugins onto upstream PsychoScript.
[01:02:08] No fork shuts down. Okay, so guys, I have to learn PsychoScript. I don't have to learn Rust.
[01:02:19] What the hell is PsychoScript?
[01:02:20] So let's read PsychoScript.
[01:02:25] That's just an AI to use to communicate and compose software.
[01:02:35] PsychoScript, a small, fast, virtual machine.
[01:02:39] I like the web page, I'm not going to lie.
[01:02:47] They know that a good web page goes a long way
[01:02:50] towards convincing you to use something.
[01:02:52] Okay, so we're doing a quick review of PsychoScript
[01:02:56] since apparently everything on the open code
[01:02:58] is written in it now if you want to plug in.
[01:03:00] A JavaScript virtual machine, not a whole runtime.
[01:03:03] Interesting.
[01:03:05] So it's not like Node.
[01:03:08] This is interesting.
[01:03:11] The first time I've heard about it.
[01:03:12] A small Bico virtual machine for running little scripts
[01:03:15] and agent code mode inside your node or
[01:03:17] bun app. Why does this remind
[01:03:19] me of Lua
[01:03:21] for C?
[01:03:21] Embeds straight into node or
[01:03:25] bun with no WASM, native
[01:03:27] add-ons or workers. Whoa!
[01:03:29] Runs
[01:03:31] little scripts and agent code mode against
[01:03:33] plain host functions. Pauses
[01:03:34] run mid-flight,
[01:03:37] saves the state to bytes and resumes
[01:03:39] anywhere?
[01:03:39] This is
[01:03:43] cool!
[01:03:45] Oh my God, PsychoScript is so cool.
[01:03:47] I want to learn this.
[01:03:50] I already love JavaScript.
[01:03:51] I told you that.
[01:03:52] I love JavaScript syntax.
[01:03:53] I love, unashamedly, JavaScript syntax
[01:03:58] when it's done right.
[01:04:00] People have been saying it's disguised Lisp.
[01:04:04] It's Lisp in disguise.
[01:04:05] They've been saying that since the beginning,
[01:04:07] even including the creator.
[01:04:09] So a promise-first API plus an optional
[01:04:14] PsychoScript effect adapter.
[01:04:16] Oh, so it's taken a hard opinion stance on parallelism.
[01:04:21] I'm sorry, concurrency.
[01:04:23] Parallelism is not present in JavaScript at all.
[01:04:26] And so concurrency, okay, so that's cool.
[01:04:31] Modern strict mode JavaScript async await.
[01:04:33] Classes and generators with timeout TMs and abort signal.
[01:04:39] Okay. Yeah. If you got to learn async await, I detest async await. I really do. It makes the
[01:04:47] so hard to read, but one of the reasons it's so popular, I would argue without any evidence other
[01:04:54] than my own feelings that the reason Rust is so popular is because an entire generation of
[01:05:02] developers were raised on async await writing javascript code and so the use of promises in
[01:05:10] async await in rust as its concurrency pattern pattern you know as has made it preferred over
[01:05:18] the threading architecture of green threads that includes in that you see in go go was written by
[01:05:27] somebody who was right there with ken thompson and they were there they created the whole process
[01:05:31] idea of unix processes and sub processes and sub products and threads of threads and all of that
[01:05:36] and so the use of green threads which are not strictly speaking heavy duty threads and see
[01:05:41] which are very very hard to manage and a heavy weight and lots of ram they split them up but
[01:05:46] they use the idea of concurrency with threads that means you know just like a process tree if
[01:05:51] you know how to use unix you know how threads work or go routines and for somebody who's been
[01:05:58] raised on that, which I was, the concept of async await and promises is like completely foreign.
[01:06:04] And for those who don't know, the reason the async await and the promise thing had to happen
[01:06:10] is because early JavaScript has never, ever been parallel. Single thread of execution.
[01:06:17] How do you deal with a single thread of execution when you want to do more than one thing?
[01:06:25] javascript was never intended to have any kind of multiple thread execution because it was
[01:06:29] intended to run in the web browser and that limited it to other in incredibly inventive
[01:06:34] but hard to follow ways to create this async await you know these ways of basically pausing
[01:06:40] the main thread and saying come back to me later because there's because nothing can run
[01:06:45] simultaneously and it also meant getting extremely creative with how to communicate between those two
[01:06:51] things as opposed to routines, go routines and go or, you know, or any language, grain threads
[01:06:59] they're called in other languages and having them communicate over channels, over pipes within the
[01:07:04] program, which is the same way Unix does it. You have Unix pipes, you have network sockets, they're
[01:07:09] all based on this original Unix idea of communicating over a pipe or channel between
[01:07:14] two running processes. And so they have a, they have kind of a way to talk to each other. That
[01:07:19] does not exist in the async world at all they they have they have emulations of it and stuff
[01:07:27] like that but you've got to figure out you got to use you know temporary variables and put stuff
[01:07:31] over there and have the other one look at the variable and you don't have the same problems
[01:07:35] you have with locking and stuff that you might have with with the whole go routine things and
[01:07:40] you can that's actually a downside of go you can definitely leave that channel around you can
[01:07:45] definitely create deadlocks where then something's trying for waiting for a message and doesn't get
[01:07:49] it those kind of deadlocks i understand i can't say from experience are supposedly less likely
[01:07:56] in the async await world because you only have that one thread of execution but you can have
[01:08:01] one thing waiting around and have it like so it's still possible to get a deadlock it's just a
[01:08:06] different way to to do it the the point of it is is that the approach of javascript to concurrency
[01:08:12] is radically different than other things like Go.
[01:08:17] And one of the fundamental differences,
[01:08:19] if you don't know, if you haven't been following Go and Rust
[01:08:21] and you're trying to make a decision
[01:08:22] between which one to learn,
[01:08:23] I mean, it's a real fundamental difference
[01:08:26] between Go and Rust, the way they deal with concurrency.
[01:08:28] And quite honestly, a lot of people
[01:08:31] who have come from the sea world or something like that
[01:08:35] and they try to do Rust,
[01:08:36] they complain about the concurrency model.
[01:08:39] the two things that like native c developers really complain about the most that i hear
[01:08:44] about rust is it takes too damn long to compile and they hate concurrency they absolutely hate it
[01:08:52] those are the two things that they complain the most about um so not so and i've seen them i've
[01:09:00] seen chris nova complain about that i've seen gamozo complain about that i've seen people who
[01:09:04] are brilliant brilliant technologists and coders complain about those very things while still being
[01:09:08] super big rusa files i'm sorry rusta files is that a thing no timers or event loops okay so
[01:09:17] cycle script is a thing uh that we have to use and that means you got to know javascript um
[01:09:24] so yeah
[01:09:26] sign in and open code go shows connect
[01:09:31] what is open code go about
[01:09:35] And it avoids local model unavailable blocks.
[01:09:43] There must be some interesting way
[01:09:44] that all of this stuff is communicating.
[01:09:46] I wonder if they actually support a different plugin
[01:09:50] architecture, or they have some sort of internal API,
[01:09:53] kind of like HashiCorp did for some of their components.
[01:09:56] They made it so that there's a bunch of little binary
[01:09:58] components, and they'll communicate it over stand
[01:10:00] in, stand out, so that anything could be written
[01:10:02] in any language, and it just communicated over the wire.
[01:10:05] but the wire is just internally connecting the two
[01:10:08] applications together with set in and set out,
[01:10:11] which is more like the Unix way to do it.
[01:10:13] Yeah, so this is extremely interesting.
[01:10:18] I feel like this is the last thing I want to review here
[01:10:20] is I want to see what Rune is all about,
[01:10:24] and I'm going to read about that,
[01:10:25] and then I'm going to call this video done.
[01:10:27] This will be enough information,
[01:10:29] and I will conclude at the end of the video
[01:10:31] with whether this has told me that I need to learn Rust
[01:10:34] Or pushed me closer toward wanting to learn it more than I already am because I want to do embedded programming in Rust.
[01:10:42] Okay, so let's go.
[01:10:46] If that's the thing, I don't even know if that's the thing.
[01:10:49] So let's look for, what is it, Rust Rune?
[01:10:52] There we go.
[01:10:52] Rust on Rune with fluid motion.
[01:10:56] What is that?
[01:10:56] I don't really want to do that.
[01:11:04] I want to search for it, I guess.
[01:11:08] Goodbye, Electron.
[01:11:10] Okay, native desktop.
[01:11:11] Okay, so obviously we're going to go hit Reddit,
[01:11:13] which any self-respecting engineer who is my age never even reads.
[01:11:18] This post has been removed by the moderators of Rust.
[01:11:22] And I just saw the Dash native releases,
[01:11:27] but I thought they were a few days away.
[01:11:29] Wait, what?
[01:11:33] Now I want to know why it was removed.
[01:11:35] Goodbye, Electron.
[01:11:40] Native desktop on WebRuin.
[01:11:43] We ditched Electron for Rust on...
[01:11:45] Wait, what?
[01:11:45] This is...
[01:11:47] Wait, what?
[01:11:50] Why would that Redditor remove it?
[01:11:55] We ditched Electron for Rust on Ruin with Fluid Motion.
[01:11:58] Zero Chromium launch.
[01:11:59] Automatic Fluid Migration.
[01:12:00] That's what we just read.
[01:12:03] Goodbye, election. We just read this.
[01:12:06] Eight hours ago that was made.
[01:12:08] A Rust UI framework, your agent can screenshot.
[01:12:12] There's a presentation on it.
[01:12:17] Well, we need to watch that later. I'm not going to watch it now.
[01:12:19] It is RuneRide for you. Native Rust UI framework.
[01:12:23] Rune is the new Rust UI framework from Anomaly designed for...
[01:12:30] Wait, what? Anomaly made it?
[01:12:33] The same people behind OpenCode?
[01:12:35] Wait.
[01:12:38] Wait.
[01:12:39] Who made Rust Rune?
[01:12:42] I not only made it,
[01:12:44] the team behind OpenCode.
[01:12:47] I'm even more impressed with the OpenCode team.
[01:12:52] Wait a second.
[01:12:58] The same team
[01:12:59] made Rune?
[01:13:03] Did they vibe code it as bad as their web page
[01:13:08] that had the header that wouldn't work?
[01:13:10] I hope not.
[01:13:12] What's it for?
[01:13:16] Cross-platform UI rendering in Rust
[01:13:17] and its own GPU renderer.
[01:13:18] Own GPU renderer?
[01:13:21] Without text and spring animations?
[01:13:23] Use an open code Rust desktop rewrite.
[01:13:26] Wait, wait, wait, wait, wait, wait.
[01:13:29] Open code is also rewriting the desktop?
[01:13:31] Oh, no, open code.
[01:13:33] Open code desktop not pop OS desktop other projects named rune there
[01:13:39] There are unrelated project rust projects the same name for instance the rust native UAI runtime framework with hazma
[01:13:45] What was the rust framework?
[01:13:50] We for pop OS
[01:13:58] Papa West's Rust-based desktop framework Cosmic
[01:14:00] uses LibCosmic, a GUI toolkit
[01:14:02] built by System76 on top of Ice.
[01:14:04] Okay, so they're not...
[01:14:10] Okay, so they're...
[01:14:11] All right, this is very interesting.
[01:14:13] So now we have three different
[01:14:16] Rust desktop environment GUI toolkits competing.
[01:14:19] So we've just found out that
[01:14:24] Anomaly made their own, called Rune.
[01:14:28] that Discord has one they use
[01:14:31] and that Pop! OS has their own.
[01:14:34] So we're going to go to gpu.i.rs.
[01:14:40] So here we go again.
[01:14:45] We're having a framework war.
[01:14:46] It's not as simple as replacing Electron.
[01:14:49] The reason Electron won
[01:14:51] is because everybody could use it
[01:14:54] and they knew what they were dealing with.
[01:14:56] They didn't have to learn
[01:14:57] an entirely new framework the fast lightweight apps by said dev editor team
[01:15:10] yeah and rendered on the GPU software it should be faster to ever get and get in
[01:15:15] the way we build GPU with a goal to be why if you use react until when GPI will
[01:15:24] feel familiar. How can you not in the world? Declarative views, the virtual DOM.
[01:15:31] Okay, so one of the things I like about this right away is that this is not an electron
[01:15:41] replacement. This is a full-blown widget library like Qt. So I'm a super big fan of this already.
[01:15:51] Now, I don't know what rune is, though.
[01:15:54] So let's see what rune is.
[01:15:55] Cosmic is another one.
[01:15:57] Uses the Cosmic.
[01:15:58] Do we cook it?
[01:16:00] So I get the sense that Pompol West is kind of dying on the vine.
[01:16:04] I don't like saying that, but pivoting into tech from nursing.
[01:16:11] That's a question for a different day, probably tomorrow.
[01:16:15] I'm doing a video right now about this rust stuff, but please come back.
[01:16:18] Don't forget about that.
[01:16:20] I'm happy to talk to you about that.
[01:16:22] So,
[01:16:25] quickly code your project
[01:16:28] with module elements
[01:16:28] for a new customization of mine.
[01:16:30] Cosmic Comparison.
[01:16:32] They're using Rust Docs here.
[01:16:34] The one really good thing about Rust
[01:16:35] I'll talk about too
[01:16:36] is the person who's behind
[01:16:37] the documentation team.
[01:16:38] She's absolutely phenomenally amazing.
[01:16:40] I don't remember her name,
[01:16:41] but I believe that her documentation
[01:16:44] for the Rust project
[01:16:45] is one of the biggest reasons
[01:16:46] Rust got so much adoption.
[01:16:47] There was absolutely abysmally
[01:16:50] bad go documentation from the go team from the beginning and the onboarding for new programmers
[01:16:57] in the rust community was top notch and and i want to give like one or two people credit for that i
[01:17:03] should know their names but they are behind uh the rust book and the rust documentation and all that
[01:17:08] stuff and i i really believe that that that you know removing that friction was one of the single
[01:17:16] biggest factors in the adoption of Rust early on, back in 2020. Um, so architecture based on Iced,
[01:17:24] um, I don't want to learn this at all. There's no reason. I don't want to make pop OS.
[01:17:34] I want something that's more generic. Um, if I'm going to learn it at all. So,
[01:17:40] So it sounds like if I'm going to learn Rust and I'm going to, well, first of all, all of these
[01:17:48] applications that we're talking about are graphic user interfaces. And you know me, I don't like
[01:17:54] graphic user interfaces, period. So learning Rust to write a kick-ass, really fast graphic
[01:17:59] user interface is not a motivating factor for me. Had I had to learn Rust to make a kick-ass,
[01:18:07] really amazing plugin for open code, I would have considered it. But we just read that using
[01:18:12] Cycoscript is the preferred method of extending open code. And that's TypeScript slash JavaScript.
[01:18:20] So that makes a lot of sense. I think it's really cool. I think it's really important that we learn
[01:18:26] TypeScript and JavaScript today even more than I used to think about that before. In fact, it might
[01:18:33] be worth putting that on the list of languages for me to regularly learn because things are
[01:18:37] written in it that are not necessarily graphical, um, which is, you know, I won't get started there,
[01:18:45] but, um, but I don't need to learn Rust to extend open code unless I want to contribute on whatever
[01:18:54] the project is for the desktop client, which I don't. Um, if however, I wanted to rewrite an
[01:19:01] application uh such as my nomad irl to run natively and to have a web and to have a graphic user
[01:19:08] interface uh i would possibly consider writing something that would here but my primary criterion
[01:19:14] for that would be how do i make a mobile app that will run and so the real question is can
[01:19:22] rune work for me anyway um let's go look up brush rune which just got announced
[01:19:30] um it's a native ui framework so let's read the ai that says anomalies rust ui framework
[01:19:38] or supports both android and ios from a single rus code base okay so this would be definitely
[01:19:45] a reason for me to learn it and open code has a mobile app as well okay well that that suggests
[01:19:50] that they have a method of converting their type script into an android app which i would be
[01:19:56] interested in. It renders its own GPO-accelerated UI at up to 120 Hz rather than wrapping native OS
[01:20:05] widgets. Holy cow! Okay, that would be a reason to learn it. So my Nomad IRL app currently is a
[01:20:12] progressive web app, which is really slow and doesn't have backgrounding and all these things
[01:20:15] that I've mentioned. So rewriting it in a framework that I can run at the highest performance would be
[01:20:22] better uh i do have to ask the question though uh is there anything in go that is similar
[01:20:31] and to rune and i yes go ui is the closest code code to rust rune for cross-platform gpu
[01:20:41] accelerate my nomad project is already written entirely in go and it's much easier to write code
[01:20:46] for uh like rune it draws its own custom hardware accelerated ui directly from the gpu excellent
[01:20:51] and wrapping the native android widgets are bundled with ci go ggio pakistan so uh it uses
[01:20:57] fine which i already knew about fine fine's been around forever pre-days ruined by what seven years
[01:21:03] so it's got a lot of maturity um yeah i have no yeah android vulcan support is currently an active
[01:21:12] review rather than mature product okay so let's see go gui immediate mode gpu accelerated fine
[01:21:19] Mine is different than Geo UI.
[01:21:21] I didn't know about this one.
[01:21:22] This is the one I was last looking at.
[01:21:24] So anyway, so for me personally,
[01:21:27] this new announcement about Rust
[01:21:29] has really no relevance.
[01:21:32] It doesn't mean I don't think it's cool.
[01:21:34] It doesn't mean I don't think people should learn Rust
[01:21:36] for other reasons.
[01:21:36] It just means I don't need to learn Rust
[01:21:39] because of this announcement.
[01:21:41] There's really no reason.
[01:21:44] It does mean, however,
[01:21:46] that I do need to learn PsychoScript.
[01:21:49] So I'm actually going to end the video with Cycoscript on the screen because this is the thing that has really come out of this.
[01:22:03] And I could be getting this wrong, but this is where I want to end the video.
[01:22:07] So after my review of the new Rust announcements about OpenCode changing and the follow-on comments from people about Discord rewriting their UI to use whatever the other one is, Rust UI or something,
[01:22:28] it would seem that people are accelerating their UIs by writing Rust
[01:22:34] and GPU accelerating them in Rust, which they can do in Rust and Go.
[01:22:39] So it seems like the takeaway from that is that the, you know,
[01:22:46] popular compiled languages these days have taken on the GUI space as well.
[01:22:51] They were kind of dabbling in it back last time I checked about a decade ago.
[01:22:55] And, you know, there was really no winner there.
[01:22:58] Electron was still king.
[01:22:59] But now it seems that both Rust and Go have pretty competitive UI, GUI frameworks that
[01:23:09] fight against using Electron directly, and that the age of Electron has ended.
[01:23:13] I actually think that's fantastic, and I'm really happy to hear that.
[01:23:18] But I am not going to jump the gun to learn Rust to make the next fastest UI.
[01:23:27] I use applications that use Rust as a UI, including Westerm,
[01:23:30] which I don't even know what framework he uses.
[01:23:32] I just really appreciate their speed.
[01:23:34] The ability to refresh the screen really quickly and stuff like that,
[01:23:37] I think does bode well for a language like Rust
[01:23:41] that doesn't have garbage collection by default.
[01:23:44] You'd have to add it.
[01:23:45] So I imagine that Go would be harder to write
[01:23:48] those kind of really high-performing applications in
[01:23:51] because you'd have to eliminate the garbage collection,
[01:23:55] which you can do.
[01:23:56] a lot of people don't know that you can do that with Go. But there's really no takeaway here
[01:24:01] for me to accelerate learning Rust. But it does mean that I should learn Cycoscript.
[01:24:07] Because I have just started using OpenCode a month ago and all the extensions to OpenCode seem to be
[01:24:16] wanting to be written in Cycoscript. I would probably estimate that other applications like
[01:24:22] Discord and others are going to adopt PsychoScript based on this, what's going on with this.
[01:24:27] The idea of having a super fast Java virtual machine that's already preloaded and doesn't
[01:24:32] require everything that JavaScript requires is super appealing to me.
[01:24:37] So I really love the JavaScript language.
[01:24:39] So that's my takeaway from all of this.
[01:24:41] Learn PsychoScript.
[01:24:43] And that's going to wrap up my video for this open code announcement specifically related
[01:24:50] to the Rust stuff.
[01:24:51] I will possibly learn Rust, but it won't be for those reasons.
[01:24:56] It'll be because I want to write Embedded, which I already talked about.
[01:24:59] Talk to you later.
