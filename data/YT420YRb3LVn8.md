# Choosing the Best Code Editor for You

Compares code editors from heavyweight IDEs through lightweight graphical editors to terminal editors, including Visual Studio, JetBrains tools, VS Code, VSCodium, Vim, Nano and Emacs. Suggests VS Code as a beginner starting point, makes the case for learning vi and Vim for shell integration and remote work, and argues against Neovim, while encouraging viewers to make their own informed choice.

Beginners are constantly told what they should use and do. I'm not. These are just your options. YOU decide and don't let anyone make you feel small or stupid for your choice. But also don't whine about it when you make the wrong pick for certain situations (like never learning vi and trying to become a Unix Systems Administrator.) There are a lot of considerations you may not yet have realized. This is me helping you know they exist so you can make an informed decision.

Editors are roughly listed from heaviest to lightest.

Links:
https://rwx.gg/survivevi
https://rwx.gg/tools/editors/vim
https://rwx.gg/tools/editors/neovim

Chapters:
0:00 Why editor choice is so controversial
2:23 Visual Studio for Windows development
4:00 JetBrains IDEs: IntelliJ, PyCharm and GoLand
6:24 Eclipse and enterprise Java
8:25 Sublime Text and basic text editors
11:02 Atom, Electron and Brackets
13:41 Visual Studio Code for beginners
16:46 VSCodium: VS Code without Microsoft telemetry
18:40 Terminal editors and what terminals are
20:50 History of ed, vi and nvi
23:35 Vim, shell integration and tmux
26:50 Nano as the Linux default editor
28:56 Emacs strengths and drawbacks
32:42 Vi key bindings beyond the editor
35:04 Remote editing and terminal career skills
37:03 Vi survival guide and choosing for yourself
38:59 Chat questions and Vim learning resources
42:10 The case against Neovim
43:49 Remote development and Notepad++
46:00 Plugins versus Vim shell integration
51:51 Plugin managers, vimrc files and wrap-up

`#vim #codeeditor #vscode #linux #terminal #coding #neovim #emacs #beginners`

## Category

Education

## Transcription

[00:00:00] that's some good stuff
[00:00:03] hey there welcome to the stream today I'm gonna do a little stream about which
[00:00:15] editor you should use first for coding and this is because I have been trying
[00:00:20] to make the decision about what editor to use on the stream as I go forward
[00:00:23] with the rest of the beginner boots and I think it's a big big topic I've never
[00:00:27] covered it before. I've covered little pieces of it all over the place, but I've never
[00:00:30] tackled the topic at large, the huge topic. So before I even let the crew of hecklers and
[00:00:38] debaters and, you know, outlying intelligent people to come on here and like make all their
[00:00:44] cases for whatever thing they use, I just wanted to talk to you for a second about you making your
[00:00:48] own decision about what to use. And God knows I'm a very opinionated guy and I have a lot of
[00:00:54] specific opinions about this uh but i wanted to just go ahead and run it all by you first of all
[00:01:01] though let me just make one change there we go much better cheers
[00:01:14] a little bit of spike coffee there to get me through this actually chai um the topic of the
[00:01:27] topic of an editor is a really controversial topic everybody argues about it all the time
[00:01:31] everybody's right everybody's wrong and the bottom line is that it comes down to what is
[00:01:36] the best tool for you and so today we're going to talk about uh three specific types of editors
[00:01:43] types of tools that you can use for editing code. A lot of these editors you could use
[00:01:48] just to edit whatever you wanted to and they fall into three categories: IDEs, what they call
[00:01:55] individual development environments, lightweight graphic editors, and terminal-based editors.
[00:02:01] If you know me at all, you know terminal editing is my preference. But I want to talk about all of
[00:02:08] them so that you can kind of speak intelligently about which one is the best to use for a particular
[00:02:13] task. And if you're watching this video live stream right now, you're probably going to see
[00:02:19] a graphic for a while, but there's going to be other graphics inserted in here to talk about this.
[00:02:23] So the first editor I wanted to talk about is one called Visual Studio. And we can go ahead
[00:02:31] and look at where to get this and everything. So Visual Studio, let me just put my thing back on.
[00:02:41] Visual Studio is the default for most C++ development on Windows and for Microsoft.
[00:02:52] And you just do the search for Visual Studio, you'll find it.
[00:02:56] It's really important that you understand that Visual Studio is not Visual Studio code.
[00:03:03] And we're going to talk about that.
[00:03:04] That's when that gets under the lightweight category.
[00:03:07] This is a great tool for what it's designed to do, which is largely work on very big Microsoft applications.
[00:03:15] And some people swear by it, and they use it all the time.
[00:03:17] I hate it.
[00:03:18] I've had to use it on occasion.
[00:03:19] And it's a fun fact.
[00:03:22] There's somebody who did some analysis on it from Microsoft who discovered that something like 50,000 lines of code are never even used in the code base.
[00:03:31] It's the epitome of Microsoft bloat, but it is a mandatory tool if you're going to be doing anything in C Sharp or C++ for Windows.
[00:03:41] It's just really not worth trying to do it in any other way.
[00:03:44] You certainly can use other editors for that, but it's really not worth attempting that.
[00:03:49] And so that's one of your choices.
[00:03:53] If you're going to be doing Unity development or you're going to be doing something C Sharp, you might want to pick this editor if you're going to use that.
[00:04:00] There's another popular editor that's been around for a long time.
[00:04:03] By the way, Visual Studio has been around forever.
[00:04:05] Another editor that's been around for a while is called JetBrains.
[00:04:08] It's actually so much an editor as it is a company.
[00:04:14] JetBrains has become famous for specifically their IntelliJ editor,
[00:04:23] which has been around since the 90s.
[00:04:24] It's a really good one.
[00:04:25] But this is your decision whether you want to use this or not.
[00:04:30] um personally if they have a they have they i think they're the ones who did pycharm
[00:04:35] uh this is a little bit lighter than a traditional you know integrated development
[00:04:41] environment than some of the other ones that are out there uh but it is it is a thing that you can
[00:04:46] use and uh you can give it some some consideration there's python developers who absolutely swear by
[00:04:51] pycharm i would never ever use it um but you know it might not that might be you um i want to say
[00:04:59] There's another one in that branch that's called Goland, which is the other thing, too, is you get language-specific IDEs.
[00:05:06] Yeah, there we go.
[00:05:07] Goland is JetBrains' IDE.
[00:05:09] This is one I've heard rave reviews on.
[00:05:13] T.J. Holloway Chuck really loves it.
[00:05:15] One of the most famous converts from Node to Go.
[00:05:20] He uses it.
[00:05:21] He was raving about it.
[00:05:22] A lot of people really like it.
[00:05:23] It's got great theming and everything.
[00:05:26] And frankly, if you're going to be developing in a specific language, in fact, somebody who recently got a job with a company that does GoDevelopment, this is their go-to editor.
[00:05:36] It's not mandated, but it's really encouraged that you use it.
[00:05:39] I happen to be a fan of the idea of having, if you're going to have a graphic editor, that you have a graphic editor that's highly customized for your whatever it is that you're developing.
[00:05:52] And so this would be one you might consider if you're going to do GoDevelopment.
[00:05:55] PyCharm is that way.
[00:05:57] And frankly, JetBrains as a company has made kind of a business out of creating editors for specific languages,
[00:06:04] the first being IntelliJ, which was a worldwide hit.
[00:06:08] I believe IntelliJ then went on to become the standard native application development tool for Android.
[00:06:13] And, you know, with 39% of all Internet traffic going to Android phones with Chrome, you know, that's a significant choice.
[00:06:20] So if you're going to pick an editor, you might want to consider Jeff Reigns for that.
[00:06:24] There's one that I have to mention that I absolutely despise, mostly because I had to
[00:06:29] use it.
[00:06:30] I was forced to use it.
[00:06:31] This got really popular.
[00:06:33] It's called Eclipse, and there would be groans in the audience if you could hear them right
[00:06:37] now.
[00:06:38] Eclipse is probably one of the most notoriously bloated and horrible integrated development
[00:06:45] environments on the planet, as far as I'm concerned.
[00:06:47] However, it is everywhere.
[00:06:50] uh there's an eclipse foundation and there's i mean it's been everywhere since the 90s because
[00:06:54] eclipse got really popular because it was the really the first substantial java editor written
[00:06:58] in java and it's eclipse itself has gone on to be embedded in applications because of its framework
[00:07:05] uh ibm for example same time their chat client is an entire eclipse instance with java built in
[00:07:12] it's one of the most bloated pieces of crap i've ever used um and not just that but lotus was the
[00:07:18] same way. And you see a lot of things around that still use Eclipse for lots of reasons. And you're
[00:07:25] likely to encounter it if you're doing any Java development. And particularly even in Minecraft,
[00:07:30] if you're doing Minecraft development, if I had a choice and I was going to be doing Java
[00:07:33] development, which I would never choose to do, I would probably be reaching for IntelliJ over
[00:07:39] Eclipse. Again, you might not have that choice. And Eclipse is super famous for having all the
[00:07:45] things integrated into it and it's really popular with enterprises so so they've developed a lot of
[00:07:50] enterprise tools that use it a lot of times i'll mandate that use it when i was at ibm i had to
[00:07:54] use eclipse and i figured out ways to get around that and use vi under the hood so that i could
[00:07:59] just use eclipse for the things that eclipse had to be used for for like committing code into the
[00:08:05] source tree and stuff like that so again we that's those are the those are the only individual
[00:08:10] development environments i'm going to cover um just to give you an introduction to them so you
[00:08:14] know about them. This is beginner boost material here, so I'm assuming that you don't know anything
[00:08:19] about editors. You maybe have heard somebody say, you need to learn this, and you need to learn this,
[00:08:22] and hopefully this will help you make your own decision. The next category of editors was actually
[00:08:28] the lightweight text editors. There was something of a revolution started by Sublime, and it was the
[00:08:36] first. So I talked about this before. I'm doing it again, though, because I feel like it's important
[00:08:41] to do it in a more succinct way. So Sublime Text is still, I believe, the fastest visual
[00:08:49] lightweight editor in class. There's still people who really love it, but it has fallen out of favor
[00:08:55] for two, well, three main reasons. The first main reason is that it's highly proprietary.
[00:09:01] You can use it, but you're supposed to buy it. Number two, you can't extend it. And there's
[00:09:07] almost like yelling at each other flame wars in in the support forums because the person who
[00:09:13] maintains it which i shall not name can't doesn't listen to anybody does whatever he wants and and
[00:09:18] and and the people are trying to expand it and do their own thing uh just can't and they're just so
[00:09:23] frustrated that this project this pot this product which is so great uh is just completely not
[00:09:29] available to anybody to extend or use now you can write python plugins and things like that a lot
[00:09:34] people do that. Um, and, uh, the third thing, uh, the fourth thing is it's, uh, it's all Python,
[00:09:40] it's Python and C. And so extending it is, is, you know, even if you could, it would be really
[00:09:45] tough to do it. Uh, I think it's C++ actually. Um, but fastest editor on the planet for a very
[00:09:52] long time, uh, in the graphics category, um, you know, short of like really simple ones. And we'll
[00:09:57] get to those too. Uh, this is a little bit of a cross between, you know, the, whatever the editor
[00:10:03] is on your computer. And I don't need to tell you that about, you know, notepad or simple text or
[00:10:08] whatever the editor is that comes on your computer, just a plain old text editor. Uh, which by the
[00:10:13] way, uh, Jennifer recommends in learning web design, you just use that. And that's actually
[00:10:16] how I learned web design, uh, in like what 95 or so I actually coded my first HTML using simple
[00:10:23] text on a Mac. And that's totally fine. It didn't have any syntax highlighting. Um, you know, it was
[00:10:30] whole world opening up to me after that point. So don't feel bad if that's all you know. And if you
[00:10:35] have Pop OS or Linux of any kind, the built-in graphic editor is pretty dang good, the text
[00:10:41] editor. So we're going to stick with those that are all lightweight, but that's really ultra
[00:10:45] lightweight, right? So in between ultra lightweight, which is just text editing and nothing to do with
[00:10:50] code and the big fat behemoth IDEs, you have this lightweight brand of editor called Sublime Text,
[00:10:58] which is the first one. And I'm very quickly going to go through the history of that.
[00:11:02] So after Sublime Text came out and had its problems that I mentioned, people ran to Atom.
[00:11:07] And Atom was GitHub's answer to Sublime. It was an editor developed by GitHub before they
[00:11:18] were consumed by Microsoft. And it was designed entirely to use JavaScript. In fact, the entire
[00:11:25] Electron API, which people love to bag on now because it is responsible for Eclipse, Slack,
[00:11:32] God, however many more. I mean, there's so many applications that have Electron built into them
[00:11:37] now. And Electron is the framework that was built to build out of them primarily. Oh boy,
[00:11:44] what did I just search for? Electron. So we have Electron here. I probably should say
[00:11:52] engine or something. No. What should I say? Framework? Electron gets a really bad black
[00:11:59] eye these days because so many people make very simple applications that have an entire Electron
[00:12:04] framework built into them. Electron, just so you're wondering, is a combination of the Chrome
[00:12:10] web browser and a web server that by default I think is Node and the stuff to talk between the
[00:12:20] two. So it's basically like you have a little miniature web server and web browser all built
[00:12:24] into one. And that way you don't, you know, it's, it's, it's kind of like a web application.
[00:12:30] So, so you'll get, you're going to hear a lot more about Electron. I actually have done a video
[00:12:33] on Electron. If you can go search it up on my YouTube. Uh, but it's important you understand
[00:12:37] that Electron was created to make Atom. And as soon as Electron came up, you know, everyone's
[00:12:43] like, well, maybe we can do better. So, and it was JavaScript. It was really slow compared to
[00:12:49] Sublime. It's still slow compared to Sublime, but Atom was really lighter than the IDEs,
[00:12:54] and it was extensible using JavaScript, which made it really popular with a lot of people
[00:12:58] really fast. It's still really popular, actually. And then you have Brackets. So Brackets was
[00:13:08] Adobe's answer to this. They said, hey, we want to make one. And I'm almost positive that it's
[00:13:16] running off the electron editor but the electron framework but i can't confirm that right now
[00:13:20] and it basically the same idea it's just adobe style uh different approach you know that adobe
[00:13:28] i guess wanted to do their own for some reason uh i don't i've never met anybody who uses brackets
[00:13:33] who's not a big diehard adobe fan fanatic and you know what i'm talking about they are there
[00:13:37] uh but that exists and so that's one of the other one of those uh and then uh sometime after that
[00:13:44] microsoft decided to get into the game and they said you know what let's make uh code dot visual
[00:13:51] studio code vs code uh so that's code dot mike let's see code dot visual studio i think it is
[00:14:00] yeah code dot visual studio.com now this you know they could they had an opportunity to really clean
[00:14:06] things up but they didn't and they named it visual studio code instead of visual studio and this has
[00:14:13] created crazy confusion for beginners. I don't know how many times somebody's downloaded Visual
[00:14:17] Studio instead of Visual Studio Code because the icons are similar. They wanted to just carry on
[00:14:22] their branding and maybe, you know, make people think that Visual Studio is actually not the
[00:14:26] horrible bloated piece of crap that it is. And so they, you know, they added code on the front
[00:14:32] of it. And it's really tough, but just make sure you go to code.visualstudio. This is the number
[00:14:36] one editor on the planet right now, hands down by every measure. This is where most code is being
[00:14:42] written in uh microsoft does know developers and they they're pretty good at making editors and so
[00:14:47] they released they they did a lot of things that weren't very microsofty at the time in fact you
[00:14:51] could argue that this was the beginning of the new microsoft uh under sanjay that you know really
[00:14:56] really embraces open source and as far as we know and they uh released this uh to the world and said
[00:15:04] here's our version and we're using electron and ours is faster than atom and we still use some
[00:15:09] techniques that are the same. They have their own plugin architecture, which is very, very rich
[00:15:14] right now. And people go crazy over this thing. There's people who love date completion. I despise
[00:15:21] that. And there's, you know, it's just really popular with a lot of people. This is the editor
[00:15:26] that I usually have beginners use. So if you're just coming to the booths for the first time
[00:15:30] and you've never done any editing and you don't particularly want to, you know, rack your brain
[00:15:35] learning a more difficult editor that I'm going to talk about in a second, this is the editor that
[00:15:39] recommend you pull out. Either this one or Atom. Chances are, though, that VS Code is going to be
[00:15:45] more fun for you out of the gate. One of the things that VS Code does very, very well is it
[00:15:50] integrates with other services that Microsoft now owns. Microsoft bought GitHub, and that meant that
[00:16:00] they also bought the Atom editor. It's open source, but, you know, and they bought Control
[00:16:04] all VS Code and they got all the 10 million developers or so that were, you know, committing
[00:16:10] to GitHub all the time. And that's $7.8 billion they paid, I believe. And that was a very
[00:16:15] controversial decision. And that was after GitLab came out, but I'm going down kind of a rabbit
[00:16:21] hole there. But just understand that this is still under Microsoft's control. The future looks pretty
[00:16:26] bright for Visual Studio Code because Microsoft does control it, other than the fact that they're
[00:16:30] probably going to bloat it out like they do everything else it it it is integrated very
[00:16:35] tightly with with github which is the world's leading uh source repository even though it's
[00:16:39] not my favorite and that's a separate conversation i use gitlab for everything and um so that's i'm
[00:16:46] going to kind of conclude on that except but one other thing uh visual studio code has microsoft
[00:16:51] telemetry that's embedded in it that you have to actively go in and find and turn off and nobody
[00:16:55] does by default so i can't recommend uh enough that you at least give vs codium a try uh vs codium
[00:17:05] and um you can go find it it's actually uh if you're using pop os like me you can just search
[00:17:13] for it and it'll it'll you know it this is what it looks like it's exactly the same uh we're not
[00:17:19] going to run it right now but so so that's what we're looking at and uh you can download uh vs
[00:17:26] codium all vs codium is it's exactly the same project thank god for open source right it is vs
[00:17:32] code in every way it's just had all of the telemetry the tracking and privacy violation and
[00:17:37] stuff that it is activated by default in microsoft's tool there are some things that don't work in it
[00:17:44] I've heard. Uh, but for the most part, I think you're going to be fine, uh, to use this. I have
[00:17:50] not, well, other than the other day, I haven't given a lot of work, but I have used VS Code for
[00:17:55] more than a year and a half. At one point I was a total convert to VS Code and I actually gave up
[00:17:59] my favorite editor of all time, Vim for VS Code for a good year and a half. And I did a video on
[00:18:04] that. Uh, ultimately though, I concluded that even a lightweight text editor for me, uh, is,
[00:18:10] just too heavy and too slow. And people take great exception with that. But I am not a graphic
[00:18:17] editor guy. I never have been because the terminal is always going to be faster. I could argue all
[00:18:24] day that the terminal on every level is faster than any graphic application, period, just from
[00:18:29] the trips that you have to make over to the mouse all the time. However, to use a terminal editor
[00:18:34] today is a craft. You have to practice it just like the piano or something. You can't just
[00:18:40] jump in and use it. It's pretty hard. So let's shift our gears now to the terminal editors. And I
[00:18:45] want to talk about those and a little bit of the history of the terminal editors.
[00:18:48] The terminal editors are my favorite. And after that year at VS Code, it was my own people,
[00:18:55] then my own community reminded me that it was still faster to start up files and everything
[00:19:00] with VI. And it is. It's just better. So based on that, we're going to go back and I'm going to
[00:19:07] pull up the chat. I'm sure we're going to have all kinds of people in the chat talking right now. But
[00:19:11] before we do that, I just want to tell you about them. I think I can probably go pull up. So I have
[00:19:19] to give you a quick history on the editors here. So just let me go back to the title screen for a
[00:19:22] sec. All right. So when it comes to terminal editors, you have to go back into the history
[00:19:29] of terminal editor and know what a terminal is. So first of all, a terminal is the thing
[00:19:33] uh that you get when you fire up i'm firing up one right now so you guys can see
[00:19:41] uh so this is a terminal editor and i'm gonna show you this actually give me a second i'm
[00:19:51] gonna make it a big screen i'm gonna change this one to be uh so that it hides stuff
[00:19:59] and i'm going to go into preferences and the thing about terminals is that you can set their
[00:20:05] colors and everything and i just i just want to set that to something that's very readable for
[00:20:09] right now instead of the transparency just so you can read it i mean i love transparency don't get
[00:20:15] me wrong but it's still hard to read sometimes all right so so we'll do that and then we'll bring
[00:20:21] this guy, make this thing full screen. All right. So actually, yeah, let's do that. So if I bring
[00:20:30] you back, if I bring us back to, um, to here, you see, you just get a plain terminal. There's
[00:20:36] nothing going on. It's just a terminal and terminals can be really scary. If you don't know
[00:20:40] about them, you haven't used them before, but they're very powerful. And we're going to talk
[00:20:44] about terminals at another time. We're going to talk, not going to talk about terminals right now,
[00:20:47] But I did want to introduce you to different kinds of terminals.
[00:20:50] So the first terminal is ED.
[00:20:52] And it's actually, you could argue that it was the first terminal ever made.
[00:20:56] X, I think, predates it.
[00:20:59] And ED is a line editor.
[00:21:02] And I mean ED like this, ED.
[00:21:04] And it lets you, like, you can set in commands, and those commands will adjust each line of a file that's coming in.
[00:21:13] And I don't want to spend time with any of the editors showing you because I know it'll take too much time.
[00:21:17] But the second editor after Ed was an editor called VI, and VI stood for visual mode of X or Ed.
[00:21:27] So the other one just allowed you to change one line at a time, and VI let you have a whole screen to just let you see what that looks like.
[00:21:36] so uh i mean where are we right now we could probably do temp sum.md and you see you get you
[00:21:45] get this screen this is actually vim and we're talking about that but you get this screen and
[00:21:49] you can type stuff in here and save it and and such right and so that was visual mobile you see
[00:21:54] how it took out the whole screen um so vi and actually there's another i don't think i have it
[00:21:59] install but uh let me do this really quick install nvi and you got to do my password there
[00:22:09] and there we go we'll install this really fast aren't packages great package systems
[00:22:16] all right so so now i can do the same thing i can do nvi and this is this is nvi is is the
[00:22:25] original vi there is no you can't get the original vi usually these days it's really hard to find
[00:22:30] unless you're using a really old computer most computers come with a command called vi which is
[00:22:36] aliased to a modern version of it called vim uh vi improved um but the original vi is is is
[00:22:44] represented in a program called nvi not to be confused with neo vim uh and we'll talk about
[00:22:49] a Vim and new Vim in a second. So NVI is a bug for bug compatible version of the original VI
[00:22:56] that came on Unix systems from the dawn of time. And it continues to be the default editor right
[00:23:03] here on BSD Unix, which is a different, you know, kind of operating system we're not talking about
[00:23:08] today. But all this terminal stuff originated with Unix, actually Minix, and we can go back,
[00:23:14] but for all intents and purposes, Unix was the very first time, you know, in college campuses,
[00:23:19] this was sort of used and then linux came about this isn't a terminal history class right now but
[00:23:23] we'll talk about that later so so this the question comes up well so what should i use should i use vi
[00:23:29] and um you know or should i use vim so the next generation of editors that came out after this
[00:23:35] was a thing called vim and vim uh is just improved vi and and and then into an attempt to improve
[00:23:44] upon that, yet another version of Vim came out called NeoVim and rumor has it there's another
[00:23:50] one called SpaceVim now, which I am not interested at all. I'm not interested at all in NeoVim and I
[00:23:54] actually strongly discourage you from using it for reasons that I can describe, I can send you
[00:23:59] to my blog post about why you might not want to use it. Vim, however, is my favorite and because
[00:24:05] Vim gives you all the power of customization of your command line terminal and why would you use
[00:24:11] terminal on the command line. The single biggest answer to that is, in the case of VI or Vim,
[00:24:17] is because you can fully integrate your computer's terminal power into your editor.
[00:24:24] And while you can pull up a terminal in VS Code, that is not necessarily the case, right? It's a
[00:24:33] lot harder to do. You can do it, but it's not as obvious. So, you know, if you learn VI and you
[00:24:40] don't learn or vim and you don't learn how to integrate the shell commands and be able to write
[00:24:45] really quick little shell scripts in order to do things or you don't learn how to use macros which
[00:24:49] i took a long time to do because i was a sort of a vi purist for a very long time uh you know you
[00:24:55] haven't really learned them and you're not going to really understand a lot of its advantages you'll
[00:24:59] just be frustrated because you can't exit you can't escape which is you know a big joke out there um
[00:25:04] so but if you do allow yourself to do those things you can you can you you can make the most powerful
[00:25:10] editor you could imagine. In fact, when combined with a really amazing shell like Bash and a
[00:25:17] terminal multiplexer, which allows you to split your screen up into pieces like Tmux, you have
[00:25:24] what I believe is a far more powerful individual development environment without the bloat. It's
[00:25:30] the most efficient way to do editing of all time. Not only that, but it works everywhere. And so
[00:25:37] before we go to the other terminal options, I just want to say that. VRVim is installed on every
[00:25:44] Unix and Linux system for the last 50 years. And so if you are going to be in a situation where you
[00:25:53] just need to attach to a cloud machine with headless, that means it doesn't have a graphic
[00:25:56] user interface, and you want to be able to apply what you're going to do there, you just want to
[00:26:02] learn Vim or VI. And you just do because that way you can be effective anywhere. If you're going to
[00:26:08] be a hacker, you really need to learn VI. If you're going to be a hacker, you need to learn
[00:26:12] Ed also because a lot of times when you break into a system, you don't even have that big fancy
[00:26:16] screen. All you have is one line at a time. And therefore, Ed comes in really handy because Ed
[00:26:23] allows you to edit files. There's other ways to edit files, but that's a really strong case for
[00:26:29] to learn ed. If you're just like wanting to be a web developer, or you're wanting to just write,
[00:26:33] you know, some go code for some reason, or, you know, or for whatever, you know, edit pod files
[00:26:39] for Kubernetes or something that, that is, you know, not necessarily a reason to learn ed, but
[00:26:44] VI doesn't hurt because it works everywhere. Uh, but that brings us to the next option. Uh, but
[00:26:50] speaking of defaults, uh, some time ago, the Linux foundation and all the Linux people decided to get
[00:26:57] rid of vi as the default they didn't take vi off but they they stopped making vi the default editor
[00:27:03] and they started using something called nano which i actually despise but i understand why people need
[00:27:10] to use it uh to get going the reason i despise this editor and you see me using my my my my just
[00:27:17] you know like writing and then pushing backspace and stuff like that uh this this nano is by the
[00:27:22] is a newer version of Pico, which has been around for a while. And these got really popular because
[00:27:29] they were used for mail processing back in the day when you would use a terminal for mail. So
[00:27:35] people remember them. And it is definitely more intuitive to a beginner, but you really have to
[00:27:40] span the arrow keys. You can't navigate around. You can't really integrate your shell. You sort
[00:27:45] of can. And the most annoying thing of all here is that it encourages you to use control X to exit
[00:27:52] it. And, and the, just the, the, the, see all these things down here that begin with a carrot,
[00:27:57] uh, those are all, you know, control things. And, and I just, I just really don't like the use of
[00:28:03] control characters, but now I've been overruled. Everybody, everybody on the planet thinks nano
[00:28:08] should be the default editor on Linux now. And now, now it is, uh, to be fair, sometimes you
[00:28:14] would do something that was really important. Like you'd be editing, uh, you know, a scheduler
[00:28:19] file and cron job and you would go to edit it and it would throw into vi and if you didn't know vi
[00:28:24] you were in trouble because now you couldn't exit because you didn't know how to exit there's no
[00:28:27] help there's no menu you couldn't get out of it and that's like a long time you know joke in that
[00:28:33] in that world in the world of of uh vi so so that's why nano is there um i can't in good
[00:28:41] conscience recommend nano if you're going to use the terminal uh because the whole reason for using
[00:28:46] the terminal is to make it take advantage of the terminal and its integration with the shell uh and
[00:28:51] so that brings us to yet another option which is very popular with with academics and and and hard
[00:28:57] hardcore coders and linux torvalds who made linux and uh many many other really you know uh
[00:29:05] substantial developers and that's emacs and and i actually do not like emacs i i i played around
[00:29:11] Ralph that was Emacs curious for a while. The reason I'm going to, before I get into Emacs,
[00:29:15] I don't even think I could operate it. I don't even know if it's on here. Let me check and see.
[00:29:20] Nope. It's not even on here. I have to install. I'm not going to install. I'm not going to waste
[00:29:26] your time. I would be totally lost using it. Some people swear by it. People joke and say,
[00:29:32] oh, Emacs isn't an editor. It's an operating system. And the reason for that is because Emacs
[00:29:38] was developed primarily by a guy named Amritur Stallman who wrote most of the C code for the
[00:29:44] utilities that use along with Linux, the GNU core utilities. He's the guy who says you should call
[00:29:51] everything GNU Linux instead of Linux because he believes his contribution outweighed the Linux
[00:29:59] kernel itself as well as everybody else's contribution to the whole Linux system,
[00:30:03] which I totally disagree with, but he, you know, made Emacs and Emacs is still popular.
[00:30:09] Most of all, he's using something called micro Linux, apparently.
[00:30:12] And the attraction from Emacs is that it can be customized.
[00:30:17] It's basically the heaviest possible terminal application you can run for editing anything.
[00:30:26] And it's not just editing.
[00:30:27] You can change your file system.
[00:30:30] They've got so many plugins to make it do so many different things.
[00:30:33] they've even got stuff that makes it behave like vi if you want and and for some people they really
[00:30:38] love that you got to understand that that was a thing when terminals were the only thing in the
[00:30:43] house emacs was like really powerful i mean it was really powerful back then there was no tmux you
[00:30:49] couldn't split panes up you had screen which allowed you to have different windows and cut
[00:30:53] and paste and text back and forth but but a tool like emacs at the time was i could see how it'd be
[00:30:59] really compelling, particularly because there was no network yet. So, you know, even before networking
[00:31:04] existed, Emacs existed, right? But nowadays, when we pick a terminal editor, I believe you're picking
[00:31:11] a terminal editor because you want to be fast, you want to integrate the shell commands, and you want
[00:31:16] to be able to use your editor anywhere as fast as possible. You don't want to wait up for things
[00:31:21] to start up. And by the way, that means that you can't take your big fancy Emacs configuration with
[00:31:27] you, you've got to know how to edit files on remote systems without all that. It doesn't take
[00:31:33] very much to copy over that to a system, but you might not even have permissions to do that in
[00:31:37] certain enterprise environments. You have to have a change ticket to do that. And so that's my take
[00:31:43] on it. Becoming proficient with VI first and then Vim, allowing yourself to use the extra Vim-isms,
[00:31:49] which i finally gave in on um allows you to be you know have the the efficiencies of of emacs uh
[00:31:57] locally but and you know and build an and basically an ide by combining bash you know vim and and um
[00:32:05] you know tmux but it also allows you to be to use the same uh fingers and operations uh you know
[00:32:13] think muscle memory on any system anywhere and emacs doesn't allow that you'd have to install
[00:32:18] it as you just saw on all those systems to be able to use it. So I believe that's a big strike
[00:32:23] against Emacs for anyone who wants to use more than one computer. If you're going to spend one,
[00:32:28] you're just doing, you're an astrophysicist, you're going to just work on one computer the
[00:32:31] whole time, and you want to be able to write your own plugins and everything and all this stuff,
[00:32:34] and then Emacs might be your option there. And by the way, another reason to use VI is because
[00:32:42] the bindings for VI are built into everything. So the use of HJKNL for navigating through the
[00:32:48] history is the thing, right? And by default, the terminal in Linux is set to back to Emacs mode.
[00:32:56] So it's as if you're interacting with an Emacs session. But if you do set dash OVI, you can use
[00:33:02] that. You can use VI mode. There is no nano mode or anything like that. And you'll come to really
[00:33:06] appreciate that because your fingers will memorize things from the terminal that carry over into your
[00:33:11] editor. And that then goes into like terminal browsing. Like when I browse, you know, when I
[00:33:18] browse the website, I'm using one hand and I'm using the same VI navigation keys because those
[00:33:22] are, once again, built in. And it's very common to encounter terminal software that has Vim
[00:33:32] bindings. You can even do a thing called Vimium, which can work in Chrome as a plugin and allow
[00:33:39] you to navigate your graphics browser without touching your mouse at all. You can just stay
[00:33:43] there and do VI sorts of things. I'm sure similar things exist for the Emacs kind of people,
[00:33:48] but as I've said from the beginning, you know, there's different stages here, and if you're just
[00:33:53] starting out, and you don't know what to use, and you don't want to use text edit anymore,
[00:33:57] you know, the first pick, I would say, is BVS code. It's very intuitive. It uses the mouse.
[00:34:01] It's what you see is what you get, but if you want to, you know, move into the terminal,
[00:34:06] you're eventually going to have to move into the terminal. There's just not very much,
[00:34:10] not even in the web development front-end world, there's not very much that doesn't force you at
[00:34:14] some point to go onto a terminal to do something. And I'm not going to go into all those reasons you
[00:34:21] would have to use a terminal. But these days, using a terminal is sort of mandatory skill for
[00:34:26] a technologist, and particularly in the cloud environment, because it's just ubiquitous. It's
[00:34:31] just everywhere. It gives you so much power. And so if that is true, you know, and you have to use
[00:34:37] it, you might as well, I think, you might as well learn the best editor for the terminal on any
[00:34:43] terminals so that you can be productive no matter what. And if you want to take it up a notch and
[00:34:48] use Emacs, some people use Emacs and VI. There's a couple of really great BSD people in here who
[00:34:55] use, they'll use Emacs and they'll also use VI depending on what system they're on. And that's
[00:35:01] only two terminal editors to learn. That's not too bad. There's no way you're going to be able
[00:35:04] to do a VS Code on that. By the way, just say no to all of the remote editing crap that's coming
[00:35:10] out in vscode and all these graphic editors that are claiming to be able to integrate remote file
[00:35:15] editing what they're doing is under the hood they're copying down a file copy allowing you
[00:35:21] to edit it and then they're synchronizing up that copy to the server there are so many things that
[00:35:27] can go wrong with that i just can't even begin to comprehend all the possible things that could
[00:35:34] go wrong with that and if you are in charge of editing files on a remote system first of all
[00:35:39] why are you doing that? You should be staging it. If you are somehow doing that, one of the
[00:35:45] legitimate reasons to be doing that would be responding to an emergency, as I did many times
[00:35:49] working as a system administrator. And when you have to remotely connect to a system and edit
[00:35:54] files there, the last thing you want in the way is a visual editor that's run by Microsoft. I mean,
[00:36:01] I can't even begin to imagine the terror of trying to be a system administrator and do that.
[00:36:07] So, you know, just if that's where you're headed in cybersecurity and system engineering and even, you know, full stack development as opposed to just run in engineering, then I would eventually move off of VS Code.
[00:36:21] You can still use it, you know, if you want to do, you know, big web projects is really good for that.
[00:36:25] But if you're going to start, you know, getting serious about development, C development is pretty much all on the command line.
[00:36:31] That's kind of the culture.
[00:36:32] You can do it in VS Code.
[00:36:34] But, you know, you're using make files and all this stuff.
[00:36:36] you're going to need to learn the terminal. So I would say probably 70 to 80% of all the careers
[00:36:43] in technology involve the terminal. And of those careers, probably 50% of those careers involve
[00:36:50] using a terminal on multiple computers without having an editor installed on them that you
[00:36:55] install. And therefore, my justification is learn VI and then learn Vim. And if you want to do that,
[00:37:03] I will do videos on how to do that, how to learn VI.
[00:37:05] A little bit of a spoiler here, though.
[00:37:07] If you want to just jump right in with VI,
[00:37:09] you can actually go read a little guide I made called VI Survive.
[00:37:14] So you can go rwx.gg slash visurvive.
[00:37:18] And this is just the minimum you need to know to get around a VI.
[00:37:22] And this does, or Vim, and this does make use of the arrow keys
[00:37:25] because if you're using Nano and you want to get started with VI
[00:37:28] and not start with Nano, this is the way to do it.
[00:37:31] This is the way to do it.
[00:37:33] rwx.gg/visurvive, and that'll talk you through how to just use VI as if it were nano,
[00:37:41] and then you can slowly add on more skills. That's how VI learning works. I'll do different
[00:37:47] videos on VI specifically as part of the Terminal Mastery series, but I just wanted to do this one
[00:37:53] on editing. All right, so that concludes this video. I'm going to turn and take some comments.
[00:37:58] I'm sure the forums are full of the comments are full of people raging about different things that
[00:38:03] I've said here and as I've said all along be your own person be a critical thinker do your own
[00:38:10] analysis for your own needs and make your own decision don't take my word for it don't take
[00:38:15] their word for it don't let any pedantic argumentative jerk decide for you what's best
[00:38:22] for you and that includes me because I can be that guy so you make your own decision but taking
[00:38:27] a bunch of information, make an informed opinions and be ready to change your opinion when you have
[00:38:31] new opinions, when you have new information. But don't, don't let anyone shame you because you're
[00:38:36] using the wrong editor. And by the way, if I ever do that, I'm always joking, right? I do. I have
[00:38:41] fun. We all have fun, but, but, and that's, that's fine. That's the part of natural, natural, healthy
[00:38:46] debate. But, but, you know, just take that with a grain of salt when we do that. I'm going to turn
[00:38:52] to the chat now at potentially what will be my peril. So I'm going to put that on here.
[00:38:59] So here we go. Pico came with Pine. Oh yeah, Pico was Pine. Pine was the mail editor.
[00:39:05] No Nano. Yeah, I made a thing about Nano.
[00:39:08] Emacs always makes me picture Emacs. Mindy, the problem with Emacs is the same as Eclipse. People
[00:39:18] already making emacs-based applications are they really didn't know that um when i browse the
[00:39:24] website i'm using one hand uh yeah i know that sounds pretty funny doesn't it uh pg just quoting
[00:39:32] i walk into those things all the time obviously i didn't mean it i'm browsing a text-based website so
[00:39:40] yeah text uh uh oh you're vimium you're thinking you're talking about vimium okay
[00:39:47] uh why no neovim uh neovim is a disaster that never needed to be made uh and and has been
[00:39:54] completely superseded by all of the additions that have been made um and i'm gonna just if you
[00:40:00] want to get my my full story on them uh let me just on on neovim uh i can give that to you here
[00:40:09] So if you go to Notepad or Noob, GVim, I'm not a fan of GraphicsVim.
[00:40:16] Somebody informed me the other day that you can interact with the shell using GraphicsGVim.
[00:40:23] But to me, that defeats the whole entire purpose of using Vim at all.
[00:40:27] If you're using Vim, you want to integrate the shell.
[00:40:31] And if you're using Vim on Windows with no bash shell, I think it's a waste.
[00:40:37] So that's not the way God intended it to be used.
[00:40:39] Let's put it that way.
[00:40:40] Many have keyboard shortcuts, yes.
[00:40:43] Have Vim shortcuts, yes.
[00:40:46] I like using a terminal,
[00:40:47] but never really use terminal editors
[00:40:49] for anything other than reading manual pages.
[00:40:50] Well, that's not an editor in the first place.
[00:40:53] You're not using an editor to read a man page.
[00:40:56] You're using a pager, like less or more.
[00:40:59] I think remote editing is sometimes used
[00:41:02] for working on a machine that is much more powerful
[00:41:04] for huge code spaces with specialized hardware.
[00:41:06] I could see that, right?
[00:41:07] That might be fine.
[00:41:09] That might be a use case for that.
[00:41:11] Otherwise, I'm not a fan of that.
[00:41:13] Pretty calm here.
[00:41:14] Yeah.
[00:41:15] Are there good resources for learning via Vim by the sounds of it?
[00:41:19] You can't just dive in.
[00:41:19] There are many.
[00:41:21] And I listed them on RWX.
[00:41:24] I'm going to do the whole thing on that.
[00:41:27] RWX slash, I want to say Tools Editor Vim.
[00:41:31] I don't remember.
[00:41:32] Let me go check here.
[00:41:36] boop, boop, boop, boop, boop. Let me see here. Can't find Vim. There we go. Editors, Vimgo,
[00:41:44] Vimisms. So there's your link. Well, I'll just do this. Rnbx.ggtools, editors, Vim. I have a number
[00:42:01] of things you can use there. The VimTutor is probably the best, even though it's out of date.
[00:42:06] uh, I, I would never use anything but the Vim that, that is managed by the original creator of
[00:42:13] Vim. One of the complaints against Vim, the reason NeoVim was created is they, the two biggest
[00:42:17] complaints against it were, it was not, it was not, uh, conducive to community development,
[00:42:22] which I believe is BS. And number two, that they didn't, uh, have concurrency and that was
[00:42:30] immediately fixed. So if anything good came out of NeoVim, it was the pressure for,
[00:42:35] for Brahm to add that, and he did. And I believe something as important as Vim needs to be managed
[00:42:40] by one person or two, and that's it. I've seen committees destroy applications, and I've actually
[00:42:48] put my advice about not using NeoVim out there. In fact, I could probably find that for you right
[00:42:53] now. The biggest one is all the things they just ripped out without even asking anybody.
[00:42:59] There's like tons of changes that they made. They didn't even ask anybody, but they made it so you
[00:43:05] can use plugins with node i mean it all of the technical and architectural decisions behind neo
[00:43:09] them are almost one after the other a testament to horrible technical design and architecture
[00:43:14] and i just i cannot overstate that i hate it i hate it i just i really hate it it's it's just
[00:43:22] really bad hi i want you to come see i can't i'm in the middle of a of an actual educational video
[00:43:28] but i'll be right there i'll be right there um okay so so that's my uh my complaint against
[00:43:37] neo vim um if you want to know and so all right what else we got here uh new follower here hey
[00:43:49] how's it going what editor can i use if i have to develop on a remote computer like a linux cloud
[00:43:53] machine vi the end i just made a case for that use vi or vim that's why you should learn it
[00:43:59] uh-huh and the way to learn that is use vim tutor uh if you want to you can use uh eventually you
[00:44:04] can use vim genius online um there's um open i think it's open vim which is another one that
[00:44:12] kind of gets you started on it there's a number of them they're all listed on my
[00:44:14] on the vim editors uh url that i posted when it comes to graphical editors i always have no
[00:44:21] plus plus besides the other more powerful ones it is just the fastest graphical one yeah i agree i
[00:44:26] mean notepad plus plus is really great uh it i i still think notepad notepad plus plus i didn't
[00:44:32] mention it all uh notepad plus plus fits between uh notepad and sublime i believe it it's really
[00:44:40] fast uh but it you know and it is graphical it's very intuitive because you're just using your
[00:44:45] mouse uh and it's got a little bit of more oomph in it besides just a plain old notepad
[00:44:50] particularly it understands utf-8 you know that that's a thing um so so that's you know you might
[00:44:56] want to might want to give that one a try too i know people that still love notepad plus plus
[00:45:00] and and i use it for a while a long time ago but i'm i'm pretty much a if i have to use a windows
[00:45:06] machine that would be the thing but these days linux is so prevalent on on windows that i've got
[00:45:14] you know a linux terminal at my fingertips i don't i don't need to use any any you know windows
[00:45:18] only kind of editor for any reason. Did I miss the 2020 dumpster? Yeah, it's gone. We'll do that
[00:45:27] again. I'm glad it was a hit. Which one? Yeah. And so, yeah, thanks for the 2020 dumpster. We'll
[00:45:36] come and do that again. I am going to wrap up the stream for right now. Thanks for participating in
[00:45:41] our little dialogue about this. If you have any specific questions that, you know, you want to go
[00:45:48] into, ask them in the Discord. You can ask me directly if I'm available. But, you know, we have
[00:45:55] a whole Discord just for this kind of thing, asking questions, getting in there. But I really,
[00:46:00] really felt like I needed to go break this down because for the rest of Vim, NeoVim and Vim
[00:46:10] plugin will be a support I felt like how you do when you Envin came out but I'm seeing more and
[00:46:15] more Envin plugins these days yeah no they they stink if you're first of all okay I'm glad you
[00:46:20] brought that up if you are searching to use a Vim that allows a lot of plugins if you're picking
[00:46:30] a Vim editor because of it uses more plugins or because it's prettier you're picking it for the
[00:46:35] wrong reason. You might as well just use VS Code or a graphic editor at that point. And I strongly
[00:46:41] believe in that. If you're seeking to use to do plugins instead of integrating shell scripts,
[00:46:45] you're not doing it right, in my opinion. You're doing it wrong. Look, if you're going to reach for
[00:46:52] a plugin, at least before you reach a plugin, learn how to use VI properly. If you don't know
[00:46:57] how to, if you don't know how to use the exclamation point in VI, and if you don't know what I'm
[00:47:00] talking about. It's just making my point. You don't know how to use VI on Vim. You're not in a
[00:47:06] position to make a decision about stop using it because it doesn't have plugins. And you need to
[00:47:12] practice doing the standard way of using Vim integration into the shell before you start
[00:47:18] punting and looking for every plugin under the sun and picking a tool that will allow you to
[00:47:24] make a plugin in 50 different languages. Sometimes specificity is a thing. Sometimes you don't want
[00:47:30] 50 options. Sometimes you don't want to have a configuration file in 20 different formats.
[00:47:34] Sometimes you want limitations on your types. Sometimes you want strict typing. So all of those
[00:47:39] architectural principles apply to Vim. You don't want too much choice. You want the right choice.
[00:47:45] And that's why Python won over Perl because it was one best way, right? So my biggest complaint
[00:47:51] against NeoVim is this idea that we should expand the crap out of it and put whatever we want in
[00:47:56] and rip out stuff that's been there for years.
[00:47:59] And it's not just because I'm an old guy.
[00:48:01] It's because the entire approach is broken.
[00:48:03] The entire architectural mindset of the NeoVim team
[00:48:06] is just totally bork.
[00:48:09] And that's my opinion on that.
[00:48:12] If you disagree, that's fine.
[00:48:13] Go use it and have fun.
[00:48:14] There's lots of really respectable, awesome people
[00:48:17] who disagree with me very strongly.
[00:48:18] Primegian comes to mind.
[00:48:20] Beganbot comes to mind.
[00:48:22] These are great people.
[00:48:24] They're great human beings.
[00:48:25] I love them.
[00:48:26] really glad that i get to be count myself among the streamers with them but there's no way i will
[00:48:31] ever be okay with neo vim uh unless i'm presented with new information that that you know contradicts
[00:48:36] what i've just told you uh what i see them doing is bloating the crap out of them in ways that are
[00:48:42] unnecessary and defeat the purpose for vim in the first place the reason that you're picking vim in
[00:48:47] the first place above all is ubiquity you want to use vi everywhere you want to be able to go here
[00:48:53] and use it. In fact, I feel guilty using some of my Vim-isms, but I'm okay with it. And by that
[00:48:59] argument, you can almost say, well, fine, I'm going to use all the plugins I can, and I'm going
[00:49:02] to let myself go crazy as long as I remember the fundamental navigation elements of VI and stuff
[00:49:08] so that I'm effective on an AIX machine or a Solaris machine or anything else that I had to
[00:49:12] administer while I was being paid to administer machines. And those jobs still exist. So my point
[00:49:18] is that if you know before you give in to the to the tendency to expand and bloat your stuff out
[00:49:25] uh for questionable reasons at least consider using what's already there and that includes
[00:49:32] learning shell integration when you learn shell integration with the exclamation point i call it
[00:49:36] vi magic here go read this um uh rwixigg vi magic will teach you what i'm talking about the specific
[00:49:45] thing. When you understand how to use true VI magic, then you're in a position to say, well,
[00:49:52] this plugin covers something I don't have. I want the Groovebox thing. I want whatever. I do have
[00:49:59] plugins. I do. I use plugins, but I'm very picky about the plugins because they have to be
[00:50:04] downloaded on every system I'm going to use them on. You need to make really sure that you're using
[00:50:09] a plugin manager that can be turned off or disabled if the plugin manager is not on the
[00:50:14] system. And all of those are things that are not an option for NeoVim. If you use a NeoVim
[00:50:19] specific configuration, you've just blown away your ability to use that configuration on any
[00:50:25] remote system by default. You better have a damn good reason to do that if you picked Vim because
[00:50:31] you want to be able to use it on multiple systems. And I don't think there's ever a decent enough
[00:50:36] reason for that. Vim, however, is everywhere. So you can actually port your, you can SCP in one
[00:50:42] command your vimrc over to any other system, use that, edit your files over there without a problem.
[00:50:48] If you've used NeoVim-isms in your vimrc and haven't done it properly, you've just blown away
[00:50:53] your ability to customize any remote system on the fly because you cannot install NeoVim on that
[00:50:58] cloud machine without approval from your higher-ups for an exchange ticket. Just say no to NeoVim.
[00:51:04] I'm telling you, say no. Vim is the standard editor for this kind of thing, and if you do go
[00:51:12] with NeoVim, be damn sure you know what you're doing. Make sure you know how you get to use the
[00:51:16] shell. Make sure you know that those plugins need to be encapsulated in some VimRC code that keeps
[00:51:23] them from being unusable on a remote system. And if you don't know anything about what I just said,
[00:51:29] you have no business using NeoVim. But the reason I get so spun up about this is because they hear
[00:51:33] from somebody on some switch stream or somewhere that they should just go throw that on. They end
[00:51:38] up throwing it on and they destroy their ability to be a performant administrator and
[00:51:42] developer on a remote system because they somebody told them neo vim was the thing that they should
[00:51:46] use i spoke in my piece i think it's probably enough for me uh i think the plugins are an
[00:51:54] interesting aspect of how vim has grown over the years i agree i agree and i'm not and plug is
[00:51:58] amazing right uh plug is um i mean plug the plug is the plug i i i wish that the native plugins
[00:52:06] within Vim were good enough, but they're not. And the Plug Plugin Manager is amazing. It keeps all
[00:52:13] your plugins in a separate directory. If you look at my VimRC, by the way, I'll send that to you guys
[00:52:17] if you want to see it. It's in rwx.gg. I'm sorry, it's in my GitLab. So just go to rwx.live
[00:52:26] and click on GitHub or GitLab. You can go to my .files and you can go find my VimRC if you
[00:52:32] want to spelunk it and by the way it is very common it's a common rite of passage to to steal
[00:52:38] somebody else's vim rc and and to just use it and understand it but make sure you go through the
[00:52:43] lines and get a sense of what it's doing because everybody's is highly customized and it's actually
[00:52:47] it's kind of a rite of passage to be a terminal user to do that uh along with you know understanding
[00:52:52] your own bash rc uh not to mention a full-time hobby just playing with your configuration i
[00:52:57] I cannot get enough of of of that I constantly love tweaking my terminal config it's it's really
[00:53:04] fun I enjoy that more than messing with my operating system uh people ask me all the time
[00:53:08] well what manager are you using window managers and goes whatever one is going to get me tmux
[00:53:12] because I don't care about the window manager I have a pain so there'll be other videos on that
[00:53:17] I have already done some videos about it but I'll be redoing them um these videos are all going to
[00:53:21] be edited polished and you know scrubbed and put up on Vimeo for subscription if you'd like
[00:53:25] but the raw YouTube video that I just made here will will remain standing for
[00:53:30] as long as YouTube allows it to stay here and I really appreciate you guys
[00:53:34] coming by and spend some time here and I'm gonna go ahead and I think we made
[00:53:40] that through that pretty well didn't we guys we didn't argue too much by I'm
[00:53:47] gonna come back in 10 20 minutes then we're gonna do some more web development
[00:53:55] Thank you.
[00:54:25] Thank you.
