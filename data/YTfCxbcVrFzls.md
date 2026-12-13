# Do You Need Language Servers (LSPs)? My Take as a Terminal Vim User

From 2022. I may have changed my mind on some of this.

Explains why language servers feel unnecessary for a terminal-based Vim workflow, covering linters, Vim's built-in documentation lookup, setup overhead, and where language servers help, such as deep work in large codebases. Also argues for learning vi and Vim before Neovim, so skills still work on systems you don't control.

They are fine and all, just unnecessary for everything I care about. I am not a fan of automatic code-completion and Go already has a perfect linter that rewrites the file every time I save. I'm a fan of linters but they simply don't require a language server. I find that people who like them tend to be graphic editor users who appreciate tabbing through code and having annoying popups while coding. I just find that too distracting. The overhead is just not worth it to me.

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Language servers are cool, but linters suffice
0:41 Built-in documentation lookup in Vim
1:07 Who tends to like language servers
2:55 Pop-ups, documentation, and code completion
4:00 Renaming symbols and navigating source code
5:21 Why the setup overhead isn't worth it
6:32 Neovim and the default editor argument
9:10 Progressive learning: ed, vi, Vim, then Neovim
10:01 Working on systems you don't control
10:59 Progressive enhancement in web design and learning

`#lsp #vim #neovim #golang #linux #terminal #coding`

## Category

Science & Technology

## Transcription

[00:00:00] I started recording, hey, so the question here I got,
[00:00:02] what do you think of language servers?
[00:00:03] I think I've answered this before.
[00:00:04] It's not that I'm against language servers.
[00:00:07] I actually think they're super cool,
[00:00:08] the technology behind them.
[00:00:10] I would really love to make one.
[00:00:11] Go has a phenomenally awesome parser
[00:00:15] and language server built into the language.
[00:00:17] And that's what their linter uses.
[00:00:20] And so I use the linter.
[00:00:22] I'm a big fan of linters,
[00:00:23] which reformat your code and keep it clean and all that.
[00:00:26] I love that.
[00:00:27] I use it all the time.
[00:00:28] I use it extensively in Go because I like to just write the stuff out
[00:00:32] and then just hit save and have it just do the right thing.
[00:00:33] I could be convinced to like tab for code completion.
[00:00:39] I could be convinced to like that.
[00:00:41] So when I'm doing my coding sessions,
[00:00:44] I like being able to hover over a thing.
[00:00:53] A lot of people don't know this, but, you know, VI, Vim, NVI, automatically comes built in with documentation.
[00:01:00] So I pressed Shift K, so uppercase K, and I was able to get documentation on that thing.
[00:01:08] And so just to go back to the main point here, the people who tend to like language servers tend to be, in my experience,
[00:01:16] they tend to be people who like to use graphics browse graphics editors and they like to have all
[00:01:22] the suggestions pop up for them all the time uh they also tend to use z shell uh which i despise
[00:01:28] i despise z shell i tried to use it and it just drives me crazy it keeps thinking it's smarter
[00:01:33] than i am and and i i want vi access to my command line and be able to search for things like that
[00:01:39] um yeah c for a change word in vi rather than yeah uh if you're gonna change a word throughout
[00:01:47] your whole entire document base um yeah but i mean there's look people have been doing development
[00:01:53] without language servers for decades and this is it's going to make me sound old but
[00:01:58] but there's to me i don't see the benefit and unless somebody sees uh yeah so if somebody has
[00:02:09] i mean there's there's like there's uh what is that command there's a command that i've never
[00:02:12] really learned to use and see that allows you to see all the um the symbols and to change them
[00:02:19] automatically and stuff like that um and and and so those are those are all things so the the people
[00:02:26] who tend to like language servers tend to be uh the educated ones and we're not talking about the
[00:02:32] sheep who just do whatever they're told because there's some cool person that they like on youtube
[00:02:35] or twitch uses it and we're talking about the people who have actually evaluated this um they
[00:02:41] tend to be people who like graphics browsers and they tend to be people because that's what you
[00:02:45] know i guess you can make the case that microsoft invented language service so that vs code would
[00:02:50] work and they tend to be people who like tab completion for stuff and they tend to be people
[00:02:55] who are okay with pop-ups if if my code if my code editor starts popping shit up in the middle
[00:03:01] of it while i'm writing i will throw it out the window i hate that i've always despised that i
[00:03:05] think it's completely inefficient to do it however sometimes it's useful to be able to go get to the
[00:03:10] documentation faster and that as i said is already built into vim right so vim automatically has
[00:03:16] built-in documentation highlighting by language by language so you may not even know that you have
[00:03:23] this and you just you hover over something if it's the right thing you get the syntax you get
[00:03:27] the signature and you get the documentation that goes with it and by the way all those code
[00:03:31] completer things that are enabled by language servers they don't give you the documentation
[00:03:35] they don't they give you they give you the idea of it they give you the thing that says okay go
[00:03:40] do this thing but they don't you know they give the omni function i don't even know what that is
[00:03:45] i don't know what it is and you know so that's that's just my style and you know somebody asked
[00:03:52] so that's my description uh i'm not putting you down if you like it but i i don't think you should
[00:03:57] change your editor because it doesn't have language server support i think if you're using
[00:04:00] improperly you don't need it at all and uh the one time i will say that uh i think language i
[00:04:08] don't know if it's a language server support that enables it but an ide like an emacs ide or or vs
[00:04:15] code allows you like if you have a symbol to change across you know 3 000 files um you know
[00:04:22] you can do that right you can you can do that much more easier than you could do with vim you know i
[00:04:27] I use Perl, you know, PIE and things like that
[00:04:29] to find out all those things.
[00:04:30] And I combine that with Git
[00:04:31] to see which ones they changed
[00:04:32] that shouldn't have been changed.
[00:04:33] These are very arcane methods
[00:04:37] for changing symbols across an entire code base.
[00:04:40] And C coders have been doing this.
[00:04:42] They have actual better tools
[00:04:43] than just random Go developers.
[00:04:45] And I believe there are other ways to do that.
[00:04:47] I was actually told by the guy that I work with
[00:04:50] that Go has something that I haven't configured it.
[00:04:54] I need to find it.
[00:04:56] that you can actually, when you go on this,
[00:04:57] there's some quick key that you can use
[00:04:59] that will actually navigate to that source code
[00:05:02] and it will open the file up.
[00:05:04] And so then you can go like do multiple package development
[00:05:08] at the same time.
[00:05:08] And I don't have that enabled right now.
[00:05:11] I usually have multiple windows up
[00:05:12] and I just pull it up and stuff.
[00:05:13] Am I slower?
[00:05:15] Yeah, I'm probably slower.
[00:05:16] I mean, you make a decision for yourself.
[00:05:17] You watch me and you decide if I'm slower
[00:05:19] than people that have language servers.
[00:05:21] But the overhead that you have to add
[00:05:23] to add a language server is just not worth it to me.
[00:05:26] uh that's the main point the overhead is just not worth it because you have to install it you
[00:05:32] can't use it everywhere it's all okay i want a lightweight editor that i can take with me
[00:05:36] anywhere i'm talking about potentially bundling them inside of my bonsai monolith so that i can
[00:05:41] take it with me wherever i go so i have my exact version of him that i want to use every time
[00:05:45] and and i like alpine does but i you know that's a different need i want to be productive on as
[00:05:50] many systems as quickly as possible i don't want to have to spend a half an hour configuring my
[00:05:55] editor on some target system that I'm on that I might not have access to after 20 minutes.
[00:06:00] And it's very much a hacker mentality, or an operations mentality. But developers,
[00:06:05] people who get really deeply into specific code bases, and they are really going deep and hard
[00:06:11] into those code bases, they benefit from a language server more than I would. And I am not
[00:06:17] going to say anything bad about that. If that's people who are using Emacs with language servers,
[00:06:21] or they're using VS Code or NeoVim with language server.
[00:06:24] I mean, people use language servers as a justification for using NeoVim.
[00:06:28] And I'm like, well, Vim's got support for it too.
[00:06:30] And, you know, so you should just go ahead and do it.
[00:06:32] Yeah, there's a lot of people who use NeoVim.
[00:06:35] When people come to me with NeoVim, I always ask them the question,
[00:06:39] why do you use NeoVim?
[00:06:40] They're always like, why are you not using NeoVim?
[00:06:41] And I'm like, no, the burden of proof is on you.
[00:06:44] I don't want this to become a NeoVim rant,
[00:06:45] but the burden of proof is on you.
[00:06:48] vim is a default editor on literally billions of systems at this point millions probably at least
[00:06:54] and if you are going to tell me that i am wrong for using a default editor
[00:07:00] you need to make the case i don't i don't have to make a case for using the default editor on
[00:07:08] millions of systems but you know since for over three decades and this doesn't have anything to
[00:07:13] do with being old and gray-bearded this has to be this has to do with being the industry standard
[00:07:19] so if if you're going to come at me with but it has lua
[00:07:22] they have vi and not vim yeah absolutely thank you for that clarification they have vi
[00:07:29] and this is another reason that i don't let vim isms too many of them i have actually let some
[00:07:34] creep in but i have not let vim isms creep into my vi sessions because if you get on alpine
[00:07:40] some of those things that i that i do including my my beloved you know uh double double exclamation
[00:07:45] point you know filters are not supported in vi on alpine so you have to really think about what
[00:07:52] your goals are in terms of like editing but a language server is like an unnecessary complete
[00:07:56] first of all language server the stuff that it gives you even if you have the time to configure
[00:08:01] it on your own system does not compel me to want to use it all by itself all by itself but even if
[00:08:07] it didn't have that they'd be like well you know what is your other what are the other reasons for
[00:08:11] using an editor right so so i find and i have to talk about this a lot i get you know i i love teach
[00:08:18] by the way and and the prevention and i have come to come to terms and you know i think i i really
[00:08:23] really do think you have the choice to use neo vim and in terminal mastery uh in in um terminal
[00:08:29] velocity in the book i will cover neo vim and i just don't use new of him if you want to use
[00:08:35] the other than fine use it but just know that you're making a conscious decision to not be able
[00:08:41] to use your editor on another system so so you are going to burn into your muscle memory if you use
[00:08:48] new of m i beg you don't burn muscle memory stuff into your hands that is not going to work on a
[00:08:55] system that only has member vi or or at least know the alternative before you only learn new of m
[00:09:01] okay and this this was about language servers but i think it was kind of a you know kind of
[00:09:05] a hidden question about new event why aren't you using new of them and that's why that's why so i
[00:09:10] i have no problem with people using new of them i use it all you want if you want to use it if it
[00:09:14] makes you more effective as a programmer fine but i strongly encourage you to learn vim first
[00:09:20] frankly learn vi first frankly learn ed first and that's how we do it in the terminal velocity boost
[00:09:25] we learn ed first and then we learn vi which is visual mode of ed vi is ed the standard unix
[00:09:32] editor that is the tagline and then we learn vim right and we allow some vim isms and i go through
[00:09:38] what vim isms those are and then after that if you want to learn neovim and next year we might do
[00:09:42] that actually next year we might learn a couple things from neovim like language server completion
[00:09:46] you know coc and all that stuff that that that some people might want i don't care about it but
[00:09:51] some people might want it the point is that it's a progressive learning and you maintain the skills
[00:09:56] of all of the other i don't have it kind of situations so that you're not you know
[00:10:01] thumbling around because you don't have new of them and you certainly aren't going to ask your
[00:10:04] bastard operator from hell who's in controlling your jump box into your entire kubernetes cluster
[00:10:08] hey can i please install neo vim on here why isn't there a new vim on here they'll laugh you out of
[00:10:12] the room they still have vim 7.1 when i got here two years ago and they still they just barely
[00:10:20] upgraded to like eight so the point is is that if you have total control of your environment
[00:10:26] mostly the people that are in software development then fine go to town do whatever you want but but
[00:10:32] if you don't if you have the risk of having to use the system that you don't have full control
[00:10:36] and no ssh or remote editing of files is dangerous it's horrible it's a bad thing to do don't do it
[00:10:43] so but people you know that's that's the way to do that in my opinion my opinion is would be for
[00:10:48] you to uh to get good with the tools that lead up to it and then if you have to you know fail back
[00:10:55] to those things you can use those and and that's a concept in web development called progressive
[00:11:00] web design it's where you support the least amount of technology that the browser supports
[00:11:04] and that by the way includes having a text-based version of your site that does not depend on
[00:11:08] javascript if you have a documentation site not an app i just want to put that out there
[00:11:12] and then you add on right oh hey we got javascript okay let's do that oh we have like full react
[00:11:16] support oh we have this and so you you kind of like amp up it's kind of like it's kind of like
[00:11:20] a really old modem and it sound if you've ever heard like go back and listen to this stuff from
[00:11:26] like the 80s and the 90s of initial modems like the the it would first of all the modem would have
[00:11:30] one sound and then it would realize oh my god yes i can go i can go i can go longer i can go faster
[00:11:36] and it would change the sound and then it would change the sound and it would progressively add on
[00:11:40] uh you know to its capabilities without assuming the top level of capability would progressively
[00:11:46] add on i suggested that fundamentally is a great way to approach everything whether it be your own
[00:11:52] learning or your design for an application you don't make assumptions at the highest level you
[00:11:57] make assumptions at the minimal level like this person doesn't have eyes they can't see right so
[00:12:03] guess what we need to if we're gonna have pictures there we need to have a description of the
[00:12:06] the pictures right i mean if you're not doing that you might get sued and lose like like pizza
[00:12:10] did um so so that's that's that's where i stand on that uh didn't uh did you mean the overhead
[00:12:18] is just not worth it oh did i whoopsie yeah thank you for that correction so that's that's my
[00:12:25] thoughts on that please don't feel attacked do what you need to do but that's my explanation of
