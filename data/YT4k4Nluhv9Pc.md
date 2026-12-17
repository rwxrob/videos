# ⚡ Creating bon, a Stateful Command Tree Utility for Go Bonzai

Rob walks through building bon, a helper utility for creating and managing Go Bonzai stateful command trees, kept in its own repository separate from the Bonzai library and rebuilt there from scratch. Covers a command that prints starter Go code from an embedded file, embedded help documentation, Bash tab completion, using go work for local changes, and tagging, releasing and writing a README for the tool.

Never coded Go before? Here are the steps to get started with Go Bonzai for something like a simple snippets tool with embedded templates.

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Why build a Bonzai helper utility
2:47 Keeping bon separate and naming it
7:29 Setting up the GitHub repository and license
13:27 Stubbing the package, command.go, and main.go
21:05 Writing the command summary and help
26:14 Command structure, defaults, and exporting branches
33:31 Subcommand help, composition, and Bash tab completion
38:21 Adding the Go command code string
44:08 Embedding the code template from its own file
51:04 Ideas for help and scaffolding features
58:13 Composing bon into the z monolith with go work
1:01:01 Adding copyright, license, and version info
1:04:48 Tagging and publishing a release
1:10:01 Updating the README and testing the install

`#golang #bonzai #cli #bash #terminal #programming #opensource`

## Category

Science & Technology

## Transcription

[00:00:00] Oh, okay. So here we are again, we're making more stateful command tree stuff using bonsai,
[00:00:05] rwxrob slash bonsai, B-O-N-Z-A-I, if you want to go to the GitHub and see about it right now. But
[00:00:13] what I've been needing is I've been needing to make a thing, a utility for creating stateful
[00:00:18] command trees easily. So it's like sort of like a tool to write the tools, right? And so we're
[00:00:26] going to call it bond and i'm going to go ahead and go for it we're going to uh work straight
[00:00:30] through for at least 48 minutes this will probably take a little bit longer than that i don't know
[00:00:33] but why would you watch this video this video if you don't know how to start a go project
[00:00:38] then this will this we do this here if you don't know how to start a bonsai project and you don't
[00:00:44] you want to make a bonsai to go staple command tree tool or utility or something we're going to
[00:00:48] be doing that and there's another video on this by the way we did another one the other day we did
[00:00:51] a filter a basic filter took us kind of a while but every time i do one of these you know they're
[00:00:56] usually digestible small things so that i can put them out there and you can watch them if you want
[00:01:01] to get good with making your own tooling uh i created bonsai to replace a ton of shell scripts
[00:01:07] mostly that i don't like and i just want to have a single binary that i can put anywhere and have
[00:01:10] it just work um and so and i went to go make uh some extra stuff today and i i realized that it
[00:01:17] was going to be really nice for me to have uh a tool to like initialize a new bonsai branch so
[00:01:23] here's edit the next I'm just me working on my keg thing and I realized when I wrote this I was
[00:01:29] like oh okay so this is this is all the stuff that you need you know to to start out right
[00:01:35] I mean the basic template right so I want to make a command like a z command or a bond command or
[00:01:42] something so I can just do bone and just do a template and you know use it because kind of like
[00:01:46] snippets tool right now i but i i want i could make a generic snippets tool i thought about that
[00:01:54] i thought about having it be uh this is goling i i thought about having a generic snippets tool
[00:01:59] uh you know so you just do snip and then you know add a snip and then uh you know go in there and
[00:02:06] just just pull your snippets in as you go which is really cool you can do that for sure that's a
[00:02:10] that's a definitely a thing that you might want to do um but i am thinking that uh in addition to
[00:02:18] having a snippet stew which i probably will do eventually as well because i have that in and i
[00:02:22] have a bash script for for managing my snippets already um i don't use plugins for any of these
[00:02:27] things because i use unix i'd rather use a unix command than some you know proprietary specifically
[00:02:34] dependent plugin whether it be neovim or or whatever your favorite id is i would rather just
[00:02:38] have code that that uses unix philosophy and that's that's my approach not everybody likes that
[00:02:42] but you know that's the way i go so but in this particular case i'm thinking okay i definitely
[00:02:47] want a command for dealing with uh initializing uh bonsai branches and bonsai tooling and stuff
[00:02:54] like that and i thought about calling it bonsai and then that's going to conflict with the other
[00:02:57] bonsai branch that already have i mean a bonsai tool name i already have a tool for that for the
[00:03:01] library and i thought well you know i could put the command inside of the bonsai library and i'm
[00:03:06] like, no, that's probably not a good idea because then when I have to increment the version of that
[00:03:11] command tool, that's going to force an increment in the version of the overall repo. So I thought,
[00:03:20] man, this really probably needs to be its own bonsai branch. And so I'm going to go through
[00:03:25] all the steps of that and what that requires. But the goal here is to create a new bonsai branch
[00:03:30] called Bon, B-O-N, that creates one thing.
[00:03:36] It creates, right now all it's going to do
[00:03:38] is it's going to take a Go template that I'll provide
[00:03:42] and it's going to maybe take some commands or something
[00:03:44] and it's going to fill it in
[00:03:46] and it's going to generate this code, right?
[00:03:49] So that when I'm editing a VI,
[00:03:50] I can just do, you know, bang, bang, Z,
[00:03:53] Z Bon, CMD, enter.
[00:03:57] and it will you know put all this stuff in there right and i can it'll it'll dump all of this in
[00:04:03] and i won't have to cut and paste it from someplace else and and and that and in fact it could probably
[00:04:07] even instantiate a next.md file inside of the descriptions directory so that i can go in there
[00:04:12] and write my nice cozy happy descriptions in in in bonsai mark which is you know templated markdown
[00:04:18] uh and that that then all becomes part of my command so you know stuff like this this is like
[00:04:24] you know the help for the z command itself right or the the keg command if i just do the keg enter
[00:04:28] you can see all the all the help so this all this help documentation is all written in the markdown
[00:04:33] files that are here inside of the description so in fact let me show you this main one so so here's
[00:04:37] the markdown that this is the markdown file the bonsai mark file that contains the documentation
[00:04:42] that gets embedded inside of the binary uh and travels with it so that anytime anybody wants any
[00:04:47] help they can just do keg help uh and they they get all that right and then if they just want the
[00:04:52] description they could just do description and it will just give them only the description it'll
[00:04:55] render it for them and so so this is kind of a that's you know i i've done other video other
[00:05:01] videos on what staple command trees are and all that so i'm not going to talk about that a lot but
[00:05:05] but so if you're watching that's what we're going to do and so we have hopefully 43 minutes to to
[00:05:10] initialize a new go project uh to set it up as a bonsai command staple command tree uh or branch
[00:05:17] whatever one you want to call it and it's a tree if it's the top right if it's a branch if it's
[00:05:22] being composed into another, into another bonsai branch or another bonsai tree, which is, you know,
[00:05:27] recursive. And, and then we're going to make a one command and I don't know what we'll name it,
[00:05:33] probably a CMD, bond CMD or bond command. Actually, no. Can I say the word bond to my phone? I always
[00:05:41] test this because I create stateful conversational command line interfaces and the words that I pick,
[00:05:46] if I can't speak them into my phone, I don't use them because I want to be able to use my
[00:05:51] command line interfaces from my phone indirectly if I wanted to as a chatbot or something and if
[00:05:55] my phone doesn't know it bon no it said bun damn it let me try it let me say it like a frenchie
[00:06:02] bon bon nope it did it did damn it what else could I do it's it just it doesn't like those
[00:06:15] words. I'm still going to use B-O-N, but I want to see. Bon. What if I did bonbon? Bonbon.
[00:06:25] All right, I'm going to try again. Bonbon.
[00:06:30] Oh, it did that one. Okay. Okay. It knows bonbon. How about that?
[00:06:36] Let me, I guess I have to say it like an American.
[00:06:40] I have to say it like an American or my phone doesn't know what I'm saying. Okay.
[00:06:45] bon okay it got that one it got it it got it good that means it's a valid term all right all right
[00:06:54] so b-o-n bon i'm gonna call it bon i guess i have to start like bonnie right all right so bon bon
[00:07:01] in french is bull but uh okay so let's do that um
[00:07:07] i'm just trying to think about some other things okay so okay so let's um uh enough is enough i
[00:07:16] mean let me abandon that one for a second and we're going to clear this screen out and clean
[00:07:20] through string out so the stable camp entries um i'm going to close this window too we're actually
[00:07:25] going to close all the tmux temporarily because i'm going to be reinitializing from a new location
[00:07:29] so let's go into our github repo so step one make a github you know get a github account if you
[00:07:36] don't have that gotta have it right uh step two decide how to organize your directories and stuff
[00:07:42] i put everything under repos and github.com uh and then under rdbx rob you know because i have
[00:07:48] sites all over the place okay step three download gh you know the gh tool github command line tool
[00:07:55] and use that to create your repo much faster than anything else gh repo create create a repo from
[00:08:01] scratch repository name bull uh description we're going to put a little tree in here
[00:08:07] a little deciduous tree and we're going to call it uh let's see um bonsai
[00:08:17] tool for
[00:08:32] I don't know
[00:08:35] for bonsai state
[00:08:39] how about this
[00:08:42] create and manage
[00:08:44] manage
[00:08:47] manage
[00:08:48] bonsai
[00:08:50] stateful
[00:08:52] command trees
[00:08:55] there we go
[00:09:00] syntax highlighting
[00:09:03] I'm not using anything
[00:09:04] I don't use zschill
[00:09:05] zschill sucks
[00:09:05] create and manage
[00:09:07] bonsai stateful command trees
[00:09:09] zschill is objectively
[00:09:11] inferior to bash
[00:09:12] on every count
[00:09:14] would you like
[00:09:16] to use a .getignore? No
[00:09:18] I'm using bash
[00:09:20] the default
[00:09:21] would you like to add a license?
[00:09:24] yes
[00:09:25] Apache
[00:09:27] okay then we can say
[00:09:34] this will create Bonn
[00:09:36] as a public repository, yes
[00:09:38] repository creation
[00:09:40] failed
[00:09:41] do i already have one call ball i must i must already have one
[00:09:48] oh i do look at that look at that i already made one damn okay so pretend i did all those steps
[00:09:55] what did i put in here though i don't even know so this is good it's like already done
[00:10:00] well don't worry we'll go over and do it again oh my god official i already started it
[00:10:06] this is my memory i have no memory of anything go build go dist
[00:10:12] go distribution related stuff did i put my go dist stuff in here already
[00:10:19] i guess i did go build go dist go build parameters
[00:10:25] go dist build the build looks for the build.yaml file no you know what i already wrote this someplace
[00:10:33] else damn it did i already rewrite all this i must have done this this stuff is all in another
[00:10:41] program called good oh my god i think i rewrote it i do i do i think i rewrote it let me go check
[00:10:47] wait we're going to tmux in here so tmux we're going to start tmux from here
[00:10:50] uh i take that back let's do this let's do yeah tmux here and then we're going to make a new one
[00:10:59] and let me close this one because that one doesn't have a border and we're gonna make a new one here
[00:11:05] you know what i think i did i think i really i think i did do it i think i did it yeah i do
[00:11:12] uh huh go just build target go windows it looks like i think i wrote all of this code twice
[00:11:24] i think i wrote all of this code twice i do i think i really i looks like you know bill file
[00:11:31] absolute path join preserve revert if missing i wrote all of this from scratch
[00:11:37] yeah i did i already i already had another one
[00:11:43] i already had another i forget things okay so look at i already had this one completely done
[00:11:49] and I read another one which one's better though huh hmm so building for blah blah blah set
[00:11:56] environment arch blah blah blah remove all this um yeah I don't think I'm gonna need this in here
[00:12:05] because I already have this in the other one this is more of a go thing though this doesn't really
[00:12:09] belong in bond because um yeah it doesn't really belong here so anyway we're gonna uh
[00:12:15] we're going to do this
[00:12:19] from scratch.
[00:12:21] Back to spawn provides a Banzai command branch of the same name.
[00:12:23] I mean, you know what we did?
[00:12:24] We did this one from the, this was like
[00:12:27] a templated thing, yeah.
[00:12:28] So,
[00:12:30] and it has a contributing license agreement
[00:12:32] and everything like that.
[00:12:33] So, I mean,
[00:12:37] you know what, let's go ahead and go through the steps
[00:12:39] just so you know, okay?
[00:12:40] So let's pretend like now this is here.
[00:12:42] In fact, we can do that. We can say
[00:12:44] make directory old. I can move all that into old, except for .git. So we'll move old slash .git
[00:12:54] to here again, so that we don't lose our git repo. So this is the same thing as if you're
[00:13:00] going to do it. So go mod init, and it says, okay, I need to do a thing. Go mod init, github.com,
[00:13:07] rwxrob slash paul and gomod tidy we'll pull down uh the gomod thing so now we have a go go directory
[00:13:17] uh and you can go look at the gomod file and you've got you know your 1.18 or whatever your
[00:13:21] default is i i like 18 i don't use anything before 18 because 18 has generics and all the other great
[00:13:27] stuff uh and then then what we're going to grade it from scratch so uh so every command has a command
[00:13:33] has a, I mean, every package has a, this doesn't, but every package should have a package directory.
[00:13:40] I'm going to move old to .old so it's not in the way.
[00:13:43] All right, so we need to have a package directory.
[00:13:47] So let's do that.
[00:13:48] So let's make, let's just edit a file called ball.go.
[00:13:54] And then we're going to change this name to be ball.
[00:13:58] All right.
[00:14:01] And that just doesn't have anything in this.
[00:14:03] But this is like for all the top level kinds of things, right?
[00:14:05] So, I mean, we could like kind of guess that we're going to have a function called, what
[00:14:12] should we call it?
[00:14:13] Should we say, what should we say?
[00:14:18] Should we say we want one called a bone.command.
[00:14:25] So we should say, we should probably have some sort of name that's unique, like template command or something.
[00:14:33] Stub, how about that?
[00:14:39] Stub command, stub CMD.
[00:14:43] We'll say stub CMD, stub whatever.
[00:14:44] And that'll return a string.
[00:14:46] And it takes some number of arguments.
[00:14:49] We don't know how many yet.
[00:14:52] and then we'll say stub, stub, stub command returns,
[00:14:58] returns a,
[00:15:04] a command, returns a
[00:15:09] string containing,
[00:15:13] containing the go code
[00:15:18] for, to begin,
[00:15:22] writing a bonsai uh cmd
[00:15:28] uh struct okay so that's what it is and we'll put a template in here and all of that jazz
[00:15:37] uh you know we could probably start doing it right now but we'll come back to it we just need
[00:15:44] something right so this is gonna be our stub so return blank for now i'm gonna put it to do to
[00:15:50] You might as well come back to it.
[00:15:51] There we go.
[00:15:53] We got our first package.
[00:15:54] So that's actually a package.
[00:15:56] That's actually a Python package.
[00:15:57] I'm sorry, a go-link package.
[00:15:59] And that does stuff.
[00:16:01] Now what?
[00:16:02] We need to make it into a command.
[00:16:06] So how do we make it into a bonsai command?
[00:16:09] Well, we're going to make a command.go file.
[00:16:12] And this is the thing that would be nice to be able to write.
[00:16:16] I want a command so I can just run it and have it do it.
[00:16:19] But, you know, so package, again, package, just the package bar.
[00:16:26] But now we have the standard stuff when creating a bonsai command.
[00:16:33] So we have var cmd, always cmd, it has to be that exact name.
[00:16:38] That's just conventional equals.
[00:16:40] And then we're going to take a reference to a z.cmd.
[00:16:43] This is bonsai.
[00:16:44] And there's our struct, right?
[00:16:46] That is the minimum necessary for a command.
[00:16:48] Now, you probably want a name in there, right?
[00:16:51] So let's call the name bon.
[00:16:52] And you have to have a comma even if you don't have anything else.
[00:16:55] So that is a command.
[00:16:56] That is literally in the minimum necessary for a command.
[00:16:58] My editor's having trouble because it's looking really hard for a Z.
[00:17:02] You can't find it.
[00:17:02] So let's go import it.
[00:17:04] So we have to import bonsai.
[00:17:05] So we're going to import github.com or wxraw bonsai slash Z.
[00:17:14] And that will...
[00:17:17] Come on, guys.
[00:17:18] that will give it to us there.
[00:17:21] So that's it.
[00:17:23] That's the minimum necessary for a command.
[00:17:25] Now, this command doesn't do anything,
[00:17:26] but it doesn't have any help built into it.
[00:17:31] Right now, it's just a command
[00:17:32] with no help built into it.
[00:17:33] But even so, let's see if we can try it
[00:17:37] without the help of it first.
[00:17:38] So now the next thing we need
[00:17:40] is we need an actual command to compile
[00:17:42] to go with our command structure.
[00:17:47] So we make a directory called cmd, and then we make a directory called cmd slash ball to match them.
[00:17:56] That's going to become directory name and go becomes the name of the, by default, of the output.
[00:18:00] You don't have to do dash o when you do a build.
[00:18:02] You can just use the directory name.
[00:18:03] Oops.
[00:18:04] MKJr.
[00:18:06] And then we're going to use the conventional main.go as the name, main.go.
[00:18:11] And then we have our main, right?
[00:18:13] And that gave us, you know, vimgo gave me what I needed.
[00:18:16] and we're going to come over here and we're going to say uh this is all we need actually so we just
[00:18:22] need we're going to do the import it'll do it automatically actually it should anyway so let's
[00:18:26] do we need to do bond bond on cmd.run and this is why we needed to have the cmd name be the same
[00:18:35] right so this input that is it that is it that is all you need in your executable if you do this
[00:18:40] right uh and that's the reason it's so amazing because it just imports everything so we can
[00:18:46] actually test the build here so go install otherwise go away i use ui dot slash command
[00:18:52] bomb and i do that and i like oh we gotta go get it okay so go get we can just do a go get dash u
[00:18:57] go get dash u is is is easier to type it's not always safe to do that though because it does
[00:19:01] upgrade everything you might not necessarily want to upgrade all of your stuff
[00:19:05] in my case i don't know so this brings in all the dependencies
[00:19:10] most of these are because bonsai depends on the other pieces. And so we'll go for that.
[00:19:17] Now, we can try that again. So go install.cmd balm. And now we can run balm. So balm requires
[00:19:31] either call or commands. So that's just a warning because it doesn't know what to do, right? It
[00:19:37] actually made a binary but the binary has nothing to do so this is how you make your your command
[00:19:42] into something right you have to give it something to do uh so let's just give it a command so let's
[00:19:49] do commands uh we're gonna compose in a command and so we're gonna compose in a reference to a
[00:19:56] command as you don't submit command this is a collection of commands and the first one we're
[00:20:01] we're going to do is help dot cmd okay that is we're going to go grab it and it's automatically
[00:20:09] and injects it and now when I build again it will inject the help command command branch into this
[00:20:17] one and now it should have it but now I have to go get it so go get dash u and then I'll go get
[00:20:22] the help command and go redo our build. And now what I do, well, I get better help, right? Because
[00:20:33] the help has been added and it's like, oh, hey, this is what you need. At least it has a command,
[00:20:38] but the command doesn't do anything. That's the only command is help and it just doesn't say
[00:20:41] anything. But at least it shows us the name. And I wonder what happens if I take the name out. I
[00:20:48] haven't done that before let's try it I'm just trying to see if what if it'll break it probably
[00:20:55] will break yeah wait where's my command oh no error name is empty okay well I still ran that's
[00:21:05] fun so all right so let's put it back there we go now we need a summary uh what did I put for
[00:21:14] the other one. I'm going to cheat. What did I put for the other one? Oopsie daisy. What did I put
[00:21:24] for the other one? I don't remember. I guess I'm going to cheat. I did not realize that.
[00:21:29] Official bonsai helper utility. The official. Okay, fine. Why do I have to put TMs in things?
[00:21:35] I guess I don't want people to take my thing. I don't think it even needs to be capital either.
[00:21:44] once i bonsai helper utility
[00:21:47] um i i don't need to make such a big deal about it all right what else we need we need a description
[00:21:56] um we're going to need a big old description so we're going to actually make an embedded
[00:22:03] document for the description check it so we do go colon embed yeah and then we're going to do
[00:22:10] descriptions slash, we'll just say help.md for the main one. And then we're going to make it into a
[00:22:20] string. So wouldn't it be nice if I could just have all of this just generate automatically,
[00:22:24] right? Because I do these a lot. I make them a lot. So we could do var help doc. How about that?
[00:22:33] Help doc. I'm not going to capitalize anymore. I don't like capitalizing. It's too hard to type
[00:22:37] string. And so we have our summary and now our description. Our description
[00:22:47] equals help doc. This won't compile right now because there is no help doc
[00:22:52] there, right? So, but we're starting to get there. Our command still doesn't do
[00:22:57] anything. We're just scaffolding this. This is the thing I'd like to be able to
[00:22:59] do from a command really quickly. And that's why we're doing it. So let's make
[00:23:05] directory called descriptions. Should we call it descriptions or DESC? I was thinking about just
[00:23:11] calling it description, DESC. I think we should probably just call it DESC. Yeah, I think it
[00:23:18] should probably be DESC. It's easier to type. And we're going to, especially if we're going to
[00:23:21] codify it, right? So DESC is the descriptions. And so inside of our description, we can make a new
[00:23:31] file and call it, let me say, help.md. All right, so then we can use Bonsai Mark and you've got to
[00:23:39] learn this, but there's a few, it's a Golang template and there's a command called, there's
[00:23:44] a template variable called aka and that will do, if it has an alias, it will put the name and the
[00:23:49] aliases and parentheses otherwise it'll just do the name command contains let's
[00:24:02] see we'll say branch because it's kind of a branch branch contains helper
[00:24:09] commands, uh, for scaffolding and for creating, for creating and managing, uh, bonsai stateful
[00:24:24] command, uh, branches. Uh, and go. Yeah. I mean, I guess that's fine. So, I mean, that's it. So
[00:24:38] that's, that's our help doc, right? So, I mean, we'll, we can add more docs and we can come at it
[00:24:42] later. And so what? So let's actually try our build now. Where's our, where's our build? Go
[00:24:50] install. There it is. Uh, hmm. Oh, I need the embed directory. That's right. You, this is one
[00:24:57] that it doesn't get automatically injected because it's a side effect import. So you have to do the,
[00:25:05] that the underscore means just in you know put this in here right so uh we have to do embed we
[00:25:13] have to tell it we want to use the embed otherwise it doesn't know about it because it's not being
[00:25:16] directly important so it doesn't know so that's like one of the ones you have to actually type in
[00:25:20] you know the other stuff won't do it and now when we're on volume we enter hey look we have a
[00:25:24] description the description got filled out for us um you know we could put an alias let's do that
[00:25:34] let's do an alias. Aliases, and we can make them, there's a bunch of strings. Okay. Monsei.
[00:25:43] I mean, that's an alias. I just, because that's, I just want them to see that that's what it stands
[00:25:48] for. Uh, bon, enter. So now we say, see there, there's the aliases. It puts an aliases directory
[00:25:54] thing, and then it's the alias down here. All right. So we're good to go. We've actually created
[00:25:58] our first tree, and we're ready to add something, some actual work to it, and we can go from there.
[00:26:14] So, yeah, we have this. What else do we need? We need to have, okay, so it's actually doing this
[00:26:26] command. Now, if we wanted it to have a default command, we would put call here. And call is where
[00:26:33] the work gets done, right? And a call is a first class function. So, it's a function that takes the
[00:26:39] name of, it takes a reference to a Z command, the caller. And it takes a list of optional arguments
[00:26:47] that are passed from the command line. And it returns an error. And return nil. Now, you have
[00:26:54] put a comma after this because it's in here and then this is this is where we can put some stuff
[00:26:58] in here you can present uh would run whatever right so this is the basic so this is the basic
[00:27:07] structure of a bonsai command now there's lots more you can add in here you can add version and
[00:27:10] history and everything and you can go look at that but but but this is a basic one right and
[00:27:17] so now we can just do cmd bomb and whoopsie oh whoops slash you gotta have the dot in there it
[00:27:28] won't work so then we say ball enter and it said would run whatever you see that that's because
[00:27:35] we put a call in if you put a call in that becomes a default right i can still do the help
[00:27:41] but now it's explicit now i have to actually explicit do it if if if if i don't have a call
[00:27:46] method, if I don't have a call method, then whatever the first method in commands is becomes
[00:27:51] a default, right? So those two things are the same. Now, it's not really necessary for me to
[00:27:59] have a call in here because honestly, the bone command itself is more of a branch itself. It's
[00:28:05] going to be containing top level stuff for other commands. And so we're going to break that out
[00:28:12] into another command. This is where having a tool would be nice, right? So I can just yank all this
[00:28:16] and just put it here for the next one.
[00:28:18] But let's say we want another command.
[00:28:21] So let's say we want maybe the CMD
[00:28:26] or like bond CMD or bond template or bond.
[00:28:29] I'm going to be typing it a lot.
[00:28:31] And I can do shortcuts.
[00:28:33] It's another thing too.
[00:28:33] I can add shortcuts if I don't.
[00:28:35] So when you're designing your command line trees,
[00:28:38] it's important that you have,
[00:28:39] it's more important that you have good organization up front,
[00:28:43] even if it's long, because you can add shortcuts later to your monolith or to anything else,
[00:28:50] you can add shortcuts. So that if you want to name it something else to get straight to it,
[00:28:54] you can do that, right? That's how we get around the problem that's addressed with dashes and
[00:28:59] stuff like that in GetUp land. So what is this command that we want to do down here, right?
[00:29:06] this command is what are we going to call it well let's call it um
[00:29:11] we know what what i want to do i i want to create a command when i print this i want this to be a
[00:29:19] command so i'm actually going to call it the command command now by convention uh all of your
[00:29:25] vars end with cmd just as a convention and um if it's lowercase that means that other people cannot
[00:29:32] import this command specifically that means if they wanted to import your bonsai command branch
[00:29:37] they'd have to import the top one and and then they would get everything right so they would
[00:29:42] compose in in this case bond.cmd and they would get the bond command in their monolith in their
[00:29:47] stateful command tree uh and they would and all the other commands would come with it right but
[00:29:53] if you make this public they can actually individually import it so they could do they
[00:29:58] they could just import bonsai.cmd, and they're totally independent of one another. So if somebody
[00:30:05] just wanted one of your sub-command branches from your command tree, they could import that exact
[00:30:11] one if they wanted to, right, if you export it. So if you export it, and that's the way you would
[00:30:18] go about doing it. So maybe somebody just, maybe, you know, I don't know, should I export it or
[00:30:22] should I not? Should I make them use the whole command branch thing so they understand, or should
[00:30:26] to make it so that they can use the command command, right? If they import this, they would
[00:30:31] be doing import, they would import bond.cmdcmd, and then they would get a command called cmd,
[00:30:36] right? And what would that do? It would dump out a command, right? But it wouldn't have the context
[00:30:43] of being inside a bond. If I make it like this, then they would always get bond space cmd. That
[00:30:49] would be what they would be, bond space cmd would be the thing that they would be importing. So I
[00:30:53] think I'm going to make them import the whole thing because I don't want people, you know,
[00:30:57] building, I mean, they can't, right? And that's the other thing too, is that they could actually
[00:31:01] rename it to something else if they wanted to, if you export it. But if you want to lock people
[00:31:06] down that are using your bonsai branches or importing them to taking your whole command
[00:31:10] tree with it, the rest of it, I mean, they're going to get all the code anyway, right? Because
[00:31:14] this is all part of the same thing. So it's not like they're saving space unless you put each
[00:31:19] one of these commands in its own package in a subdirectory which you could do and if you did
[00:31:23] that then it would only it would only take your your binary size would only grow the total amount
[00:31:28] necessary to take in those individual packages because they're all independently statically
[00:31:32] uh compiled they're they'll independently compiled and then they're static linked into the main
[00:31:36] binary but in this case we want to when they when they import we want them to import all of it
[00:31:39] right so so we'll set we'll call this uh command in fact i'm gonna say uh command because again i
[00:31:47] need to be able to speak the command line so this would be bon it would be bon command so if i'm
[00:31:52] going to say it i'd say z bon command and that would you know return that that stuff so i am
[00:31:58] going to give it some aliases of course though so we'll do a cmd will be the alias uh and what is
[00:32:05] this going to say we could say um this is going to be um what do we what do we say well well we
[00:32:14] already wrote that in our in our in our function where's our function where's our where's our
[00:32:19] function did I delete the function oh bond.go bond.go so bond.go returns a string containing
[00:32:26] the go string to begin writing a bonsai command struct
[00:32:29] returns a string to begin writing bonsai command struct that sounds easier right
[00:32:42] let's see
[00:32:45] okay let's see
[00:32:49] I'm going to put that in my docs
[00:32:50] yeah okay so
[00:32:53] code for bonsai
[00:32:59] we went print or output
[00:33:06] output code for
[00:33:13] I think it should just say print
[00:33:14] print or output
[00:33:18] I don't know I guess
[00:33:19] print code for
[00:33:20] bonsai command
[00:33:24] for new bonsai
[00:33:26] bonsai.com
[00:33:26] alright so I guess that's
[00:33:30] that's it
[00:33:31] we have help documentation here as well
[00:33:34] i don't probably need this as a separate thing but i'm going to anyway
[00:33:38] um and we could almost like bundle that but
[00:33:44] i don't know if i want to do that harder to read that way
[00:33:49] yeah we could just bring in the whole entire file system actually
[00:33:54] no because then i'd have to that's harder anyway so go embed we're going to say this is going to
[00:34:03] be command and doc command doc and we have a help and this is actually going to have a call
[00:34:15] so all right now we need to link this one in to the other one right so how do we compose it in
[00:34:26] this is the part I always forget we just need to put it over here so we need to put a command
[00:34:31] cmd and it doesn't need a comma if it's like that when if we wrap it we will so so now it's
[00:34:39] it's composed so now we have a uh a branch with one command in it and we can compile that right
[00:34:46] so let's actually go ahead and write the doc for this so wait did i put the long okay so
[00:34:52] description command.go. Did I do that? Did I do that go? That was dumb. MD. Okay, so the aka
[00:35:04] command prints the go code to create a new bonsai cmd. Now, I could probably get crazy
[00:35:20] and do pre-formatting on this.
[00:35:22] There is no pre-formatting backticks.
[00:35:28] You know what?
[00:35:33] I think I could support backtick now, actually.
[00:35:35] I think I can now that it's in a separate file.
[00:35:39] I couldn't do it before.
[00:35:40] Wow, I think I can.
[00:35:43] I'm going to have to add that.
[00:35:44] Because just yesterday,
[00:35:45] I put all of this stuff into their separate embedded files.
[00:35:48] but before this the these backticks would have got in trouble they would have got it they would
[00:35:52] become a problem because the backticks couldn't be inside of the other backticks yeah so i just
[00:35:57] fixed the problem i was having so that's great because then i don't need to get crazy with it
[00:36:02] okay uh prince to go command to create a new um bonsai command uh and and we'll you know we'll
[00:36:10] update this as we go so goy cmd mom so bon uh tab tab okay we don't have completion yet so let's
[00:36:19] activate that complete dash capital c bonbon bonbon we got our bonbon there it is so bon tab tab and
[00:36:28] now i get my help completion i can show all my stuff here's my help and it has my command with
[00:36:34] the aliases. If I want to get help about the command itself, I can do tab on that. I can
[00:36:43] actually do cm tab, d tab, and then it would expand and do help on that. Now, if I want help
[00:36:53] display somewhere, blah, blah, blah. We don't have a lot of stuff here. Help command parentheses.
[00:36:56] There's our documentation. Now, it did just backtick it. It didn't do it, but I'm going to
[00:37:00] actually put support for backticks i gotta go on that to bonsai mark and that i'm gonna do that
[00:37:04] that's uh yeah let me just add an issue for this add support for backtick backticks now that embed
[00:37:16] is preferred.
[00:37:18] Previously
[00:37:23] back ticks in markdown
[00:37:27] for descriptions
[00:37:31] would conflict
[00:37:35] with the
[00:37:37] multiline string
[00:37:42] back ticks
[00:37:46] required for Go, but now
[00:37:50] that adding such
[00:37:54] things in description
[00:37:56] a file is preferred
[00:38:02] such is
[00:38:06] no longer needed.
[00:38:10] Okay, so there's my issue.
[00:38:12] I need to come back and fix that on Banzai.
[00:38:14] All right, so we are good to go here, and we only have 10 minutes left, and I think
[00:38:21] we're actually going to finish within the hour, because the only other thing we really
[00:38:27] need here is to be able to call our function, right?
[00:38:31] Now, we really don't need the command, so let's put an underscore there.
[00:38:36] We also don't have any arguments right now, so we're going to put an underscore there.
[00:38:40] that means I don't need anything that's this kind of signals to the author we're throwing away this
[00:38:45] stuff we still have to have a signature but it just means I don't care about it right uh if I
[00:38:49] were taking extra arguments to it I would put that there right I'm not right now I just want to I
[00:38:54] just want it to I literally just wanted to print that code to make one of these things and we can
[00:39:00] do that a number of ways um we could make it be a template we could make it just be a string so
[00:39:07] let's use a string right now. Now I don't want to put the string right here because it's going to be
[00:39:11] kind of ugly. So let's go ahead and add a string. Let's add kind of a long, let's actually add a
[00:39:22] constant string. Now this is, I'm really being simple here. I'm going to eventually make this
[00:39:27] a template, but we're just going to make this just for the sake of whatever. We're just going
[00:39:32] to make it a string. So we're going to say a constant command string, whatever, command
[00:39:40] str, it doesn't matter. We're going to use the backtick thing, like I was telling you.
[00:39:43] So backticks and go mean multi-line strings, right? And then we are generally going to want
[00:39:51] it to have, you know, we want it to be like good go, right? So let's make sure it has a tab in here
[00:39:58] and uh you know i'm saying so so let's do that and then let's let's say
[00:40:06] um set no list to turn back off um all right so we have one tab
[00:40:13] and then what and then we're going to have uh let's do actually we can just cut and paste let's
[00:40:20] just do that that's better yeah two so for every one of these we want to have this we want to have
[00:40:25] you know help document and I can just go change it and this is where the template comes in
[00:40:29] so help string and uh we want kind of pretty much all of this right so let's print all that there
[00:40:37] and and we can add some more stuff to it um it's a little bit confused though what is that about
[00:40:47] does it still have that okay good all right so
[00:40:52] wait what
[00:40:55] I'm being overly zealous
[00:40:59] there we go okay so why is it
[00:41:03] getting that I don't know why it's doing this
[00:41:07] it's highlighting that I don't know why it's doing that it's confused my actually I think this is my
[00:41:11] formatter anyway so this will just make
[00:41:15] cmd and we'll say command
[00:41:19] string alias cmd. I mean, these are the things that we can always
[00:41:23] change. Summary, we could put here
[00:41:27] replace, we could put
[00:41:30] a bonsai command
[00:41:34] description, we could put help
[00:41:39] doc, help doc. I mean, these are things that can be
[00:41:43] changed later, so we're going to do an alias for all this stuff.
[00:41:47] And, I mean, you can probably tell where the aliases are going to be, right?
[00:41:50] So, we can use templates for that.
[00:41:52] We're going to continue to have the help.
[00:41:55] I actually also want to automatically import vars and, I mean, we could make it without
[00:42:03] the vars and the command, but, I don't know, we'll see.
[00:42:09] Yeah, yeah, an x and an args.
[00:42:14] I mean, you can see the variations of the template, right?
[00:42:17] So some of them may not.
[00:42:18] Do you have arguments?
[00:42:19] Do you have blah, blah, blah?
[00:42:19] I mean, there's some things I could do
[00:42:20] to get the different template in here.
[00:42:22] And, right, to do.
[00:42:28] All right, so there we have our command, right?
[00:42:32] And that's it.
[00:42:35] I mean, for all intents and purposes right now,
[00:42:39] that's fine.
[00:42:40] So I have a problem probably with the,
[00:42:41] there's something going on with the,
[00:42:47] Line 30. Where are we? Line 30.
[00:42:49] Oh, it's got backticks in it.
[00:42:52] You can't have backticks in the backticks.
[00:42:55] Wow.
[00:42:57] It just blew my mind.
[00:42:59] I have to have those instead.
[00:43:01] Double quotes instead.
[00:43:03] So in Go you can do double quotes and triple backticks,
[00:43:07] but you cannot do single quotes.
[00:43:08] Those are reserved for runes, unlike Python and other languages.
[00:43:11] Not terminated.
[00:43:14] Line 25.
[00:43:17] Where is that?
[00:43:19] Can I not put...
[00:43:24] Oh.
[00:43:27] No, this should be fine.
[00:43:29] I wonder if this line is the part that's having problems.
[00:43:37] Something is having problems.
[00:43:41] Chemistry not terminated.
[00:43:44] Constant.
[00:43:47] uh-huh I don't know what that's doing I wonder if it's because of these because
[00:43:54] it is go you know I think double quotes has to be I don't think you can put line
[00:44:01] returns in there I don't think I think we need to use backticks for this ah
[00:44:08] well I mean that makes it really easy and it makes me want to use an embed
[00:44:15] right away. So I'm going to use another embed. Yep, I'm going to do go embed
[00:44:23] snip. How about this, templates will say snip
[00:44:38] slash command dot go now the problem with that is it'll actually build it
[00:44:47] so we don't want that i think we should probably do go tmpl
[00:44:52] right let's do that i think that actually might even be a type uh-huh i think it is yep uh
[00:45:06] right let's do that so make directory snips i mean i it's already going to be better right so
[00:45:12] command dot go tmpl and then that way i can set it set my type i think tmpl is
[00:45:24] already set in my types let me go check i don't remember let me see command uh command
[00:45:34] Go.tmpl.
[00:45:36] Nope, it's not.
[00:45:40] Oh, there it is.
[00:45:42] Go.html.tmpl.
[00:45:44] See down here?
[00:45:44] Yeah, it thinks it's an HTML template, but it's really Go code.
[00:45:49] Yeah, I'm going to make a new type for Go.tmpl.
[00:45:58] Because I want it to be treated like Go code.
[00:46:00] Does that make sense?
[00:46:00] Let's see how crazy it gets.
[00:46:04] yeah this ought to be interesting uh because my editor will freak out because like you're
[00:46:09] doing go or you're not doing it right go tmpl
[00:46:13] yeah i just want to see what happens if i do this so go lang
[00:46:21] go linter blah blah blah if it's go type
[00:46:26] uh here's my little tricky things there go fmt.go vim pre-leave
[00:46:34] yeah um t tmpl
[00:46:43] yeah
[00:46:47] yeah i want
[00:46:51] um
[00:46:52] set the type
[00:46:56] let's do if it's go tmpl
[00:47:03] set it to type go
[00:47:07] uh-huh i see snippets i had it before i had a snippets directory
[00:47:13] i i definitely want to do a snippets directory again later but i don't
[00:47:17] have it right now so let's see what happens if i open it now
[00:47:21] yay we get go code which is what we want um if i save it it's gonna yell at me though
[00:47:29] and he was like that's not go code you can't do that
[00:47:31] yeah
[00:47:34] this is kind of the downside of it right so it's like you have to test because it is a go template
[00:47:41] snippet snippet uh go template not the good literal not term i say it's giving me the same
[00:47:48] problem because it actually thinks it's go code ah actually you know what though if i oh it's gonna
[00:47:56] to work it's gonna work it's gonna be confused yeah watch when i take this out it's not gonna
[00:48:06] let me out it's gonna keep adding it back yeah watch even when i save it it's gonna add it back
[00:48:13] watch yeah so i guess you know what i could probably switch back and forth between go
[00:48:21] type. I don't
[00:48:23] want to do that, no. So we're going to say
[00:48:25] move command to command
[00:48:29] dot tmpl
[00:48:31] and I'll just leave it as go code
[00:48:35] as template code. So this is
[00:48:37] template code. That is apparently a reserve
[00:48:39] key in templating.
[00:48:40] That's actually kind of scary. I hope that doesn't turn out to be true.
[00:48:43] Anyway, so back
[00:48:45] to what we were doing, snips.
[00:48:47] Actually, I can probably change
[00:48:49] snips to tmpl.
[00:48:51] um and then uh our cmd.go file and go back here and this embed is going to go and do it now
[00:49:03] um i'm going to show you how we can move this uh someplace else but in a second so let's say
[00:49:10] uh go say command tmpl string
[00:49:18] and we're just gonna actually all we're gonna do is print it yep and we're gonna fmb print this
[00:49:25] time because there's no need to chop truncate the the the character at the end we're just gonna
[00:49:30] print it out as is now eventually we're gonna have it be a template and we're gonna you know
[00:49:35] do the whole thing actually let's do that right now well i don't know let's just print it let's
[00:49:38] print it right now and we'll call it uh command tmpl right i mean it's eventually going to be a
[00:49:48] command tmpl right so it'd be command it's not a description oh wait i did the wrong one
[00:49:53] i did the wrong one here we go go command tmpl and tmpl do we want to write templates here
[00:50:04] instead of tmpl tmpl i mean template tmpl is pretty standard so anyway tmpl all right so
[00:50:16] we're just going to print it so command we're not going to like build it or anything we will
[00:50:21] do that but not right now so right now we're going to try our command and try to see what happens
[00:50:25] okay so cmd and where our pomo's screaming at us z pomo stop and we'll we'll be done with
[00:50:34] video for today after this so bon and then we do bon uh tab tab oops complete dash c i haven't
[00:50:43] added to my bash rc yet so i just need to add that line to bash rc for completion to always work
[00:50:49] uh command look at that it works you know why it worked because we have a call and we don't have
[00:50:59] the help so we do command help and there's our help that tells us what it's going to do
[00:51:04] in fact you know what's really cool our help can actually load that template yeah
[00:51:12] that's cool huh the help itself can actually include the template and say here's the template
[00:51:20] it's going to use that is really cool because that because people are going to want to see the
[00:51:26] template and i'm going to see what the code is and they're going to want to view it we haven't
[00:51:29] done that yet though no we need to do that we need to add i might have to add an include support into
[00:51:34] our into our help commands um but you can you can automatically include another template it just has
[00:51:42] to be um it has to be available so i actually think i haven't i just discovered something i
[00:51:53] want to add to the bonsai would that be to the help no that would be to the help to the help
[00:51:59] function uh issue let's make another issue so um add support for tmpl uh detection
[00:52:10] uh now that we are embedding help docs
[00:52:20] it follows that we should be able to include anything from the tmpl directory
[00:52:33] with some template command because I don't think that it does that automatically actually.
[00:52:48] i mean if i do that it would have to be in the file system that actually makes me think we should
[00:52:52] put all of our help files in the same file system and then and then uh just you know do it that way
[00:52:58] yeah okay then we get to do help dot whatever and then and load or something yeah this is actually
[00:53:07] getting really cool it's not something i was planning on but yeah because that way we could
[00:53:12] actually have it be because i need to get it so those templates are included in the other ones
[00:53:17] uh right now i'd have to probably put it in there so but but our you know for the sake of our
[00:53:22] our our our goals we're done right so bond command now so let's pretend like i'm making
[00:53:27] a new you know command i can come in here right so i'm actually oh that's marked down so let's do
[00:53:35] foo.go we're in here and we've got this program uh and we want to add that right so bang bang
[00:53:44] bond command or cmd and there it is there's my command right now obviously the next thing
[00:53:55] after this is going to be some variation on the cmd command that takes parameters so maybe we
[00:54:01] want to have it be like we have it say command and then we say the name and then the name gets
[00:54:07] dumped in here. The description is automatically put here. Hey, how's it going? It's automatically
[00:54:16] put here. And not only that, but when we do it, when we run it from this location,
[00:54:23] it actually creates the description directory and starts a help.md file for us
[00:54:30] so that we can then go in there and it actually precedes that file with the whatever
[00:54:37] command does whatever and then you just go in there and fill in the comments and you're done
[00:54:40] so that's going to make very very short work of extremely powerful help documentation that comes
[00:54:48] from the zed command not from the zed from bonsai uh that's built into it this is by far uh i think
[00:54:56] the most compelling reason for people to use bonsai even above the command completion and stuff
[00:54:59] Because it has such robust, fantastic travel with the binary help support.
[00:55:07] And I mean, extremely rich help support.
[00:55:10] So much so that this idea of keeping your documentation in your command is very, very achievable.
[00:55:18] And that is not something that people do.
[00:55:21] People do not stress out that much about it.
[00:55:23] People hate making documentation, I'll tell you that.
[00:55:26] They really hate it.
[00:55:26] But what they hate more is having to write code that has the documentation is probably like the single most painful thing any programmer has to do is write the help text, especially if they don't speak native English or something like this.
[00:55:43] The thing that's so cool about this approach is that your documentation is separate.
[00:55:50] You're separate.
[00:55:50] And then you can have people, native English speakers or native whatever, foreign language speakers.
[00:55:54] In fact, it was brought to my attention yesterday.
[00:55:56] And we definitely want to do this.
[00:55:58] And we didn't call out to our command.
[00:56:02] We just called out a print command.
[00:56:03] But if we wanted to, we could have called into our internal library.
[00:56:08] We could have done this and said, by the way, we could have said,
[00:56:11] stub command or something like that, right?
[00:56:17] And called into that and then print that.
[00:56:19] I mean, that goes without saying.
[00:56:20] So, but somebody reminded me that if you actually put the summaries in another directory,
[00:56:27] the only thing you have to do to make a project internationalized is change the description
[00:56:35] directory.
[00:56:35] So, the description directory could be changed and it could be written in another language.
[00:56:41] And then all of your embedded help documentation becomes the same.
[00:56:44] Another possibility would be that inside of description, you make a directory called en, and then you put command and help inside of the en directory.
[00:56:57] And now you've got your English descriptions, you know, and stuff.
[00:57:03] And I don't, I mean, I want to call this docs, but the docs directory has already been reserved.
[00:57:10] so we don't want to do that um and so then then you could just do command go and and instead here
[00:57:17] you would put you know embed uh whatever you you cannot programmatically change what the embed line
[00:57:25] says uh that would have to be something that you did during code generation but that would not be
[00:57:30] hard i mean you could you could you could do that pretty easily right you could make that so that
[00:57:36] you have en help and then you just go through your whole thing and change it to include the
[00:57:40] other one or you don't or you just keep it there and then just swap out the directory you know make
[00:57:46] make the directory dsc uh a different directory right and so instead of it being i mean there's
[00:57:53] a million ways to do it but now that you can do embedded files and go uh the dealing with
[00:57:58] internationalization and command help and stuff like that is a lot easier and bonsai just makes
[00:58:03] it even easier so uh i'm super proud of that i'm super happy with it i hope i hope you get a chance
[00:58:08] to try it out for yourself. But we've been going for an hour here, so I'm going to go ahead and
[00:58:13] stop. And that's a bounce-like command. Now, the last thing to do to put this into my own command,
[00:58:20] so I have a Z monolith here. Here's my monolith. And I have all of this code in here. I hope I
[00:58:25] don't have Bon in here already, do I? Nope, I don't. So in order for me to add it, I just add
[00:58:30] another line, and I add Bon in here, and I go look up for my composition line. Remember that?
[00:58:35] there's my shortcuts. I come over here and I can say bon.cmd. And now I just do go get-u to go grab
[00:58:45] it. So, cause it's going to have to download the package and the latest keg, of course,
[00:58:50] I've been working on that a lot. Uh, and then it's going, bonsai is a, bonsai is a, uh, a commander.
[00:59:00] So, and you can go read about Bonsai over here.
[00:59:05] So, here we go.
[00:59:08] So, now if I do this, if I do go install Z, then my Z command will now have Bon in it.
[00:59:14] Takes a while to build because it's bigger.
[00:59:16] And it keeps getting bigger because they keep putting new things in it.
[00:59:19] That's why it's called a monolith.
[00:59:20] And I am building it.
[00:59:23] There's quite a few new libraries that I just imported.
[00:59:27] All of those have to be recompiled.
[00:59:28] So, that's not too bad, though.
[00:59:30] z bond tab tab and uh you see all this stuff there now apparently i already had a bond command so
[00:59:38] let me make sure it's the same one yeah there we go the bond branches for everything for everything
[00:59:43] for help with the development use and discovery of bonsai branches uh this is the leftover one
[00:59:48] from before which makes me interested because i'm wondering oh you know what it did is because i
[00:59:54] didn't save it yeah it's still using the other one remember we had when we first came here we had
[00:59:58] all that stuff on the, uh, we were using that other one. Yeah. So in order to do that, I actually
[01:00:04] have to, you know what, for, for it to use my latest one, let's do, let's show you how to do
[01:00:07] that. Go work. Let's add a go work file, go work in it. Okay. Cause I did all these changes, but I
[01:00:13] didn't save them to get him. That's why I grabbed the last one that was stored to get him. So go
[01:00:16] work in it, go work, use dot, go work, use dot, dot slash bomb. Now when I go build or go install,
[01:00:26] it'll actually grab the more recent one.
[01:00:30] It should anyway.
[01:00:30] And then when I do Z, bond, tab, tab,
[01:00:34] we get the one we've been working on.
[01:00:35] So that pulls in the local one
[01:00:37] that hasn't been committed yet.
[01:00:39] And so then we can do that.
[01:00:42] So there's my bonsai that I've been building.
[01:00:44] And it's probably ready for me to commit.
[01:00:46] I realized that the other one that I did
[01:00:48] that's in my .old directory
[01:00:51] is not up to par.
[01:00:56] it, uh, it's, it's overusing var and, uh, and some other stuff. So I'm probably not going to use it.
[01:01:01] Let's look, let's go at some of the stuff here. So before we do our, uh, our development though,
[01:01:06] our release, we should probably put, uh, some information in here. So, uh, I'm going to go
[01:01:13] ahead and put some inch and, you know, ownership information and stuff. So I'm going to do the
[01:01:18] copyright, just because, so copyright 2022, Rob Mullerstein, and then I can do, I think
[01:01:35] the site is one, right, the site is one, rxrob.tv, I think, I'm trying to remember them all, we'll
[01:01:44] find out. If we try to compile it, it won't compile a cmd. I mean, you can all go read about
[01:01:50] the bonsai stuff, but all right. So then let's do issues. Oh no, let's do source. Sources,
[01:02:00] So sources, git at github.com, colon, rex, rob, slash, pond, dot, git.
[01:02:08] And issues, issues are at, uh, htps, colon, slash, slash, github, uh, dot, com, slash,
[01:02:18] rob, slash, pond, slash, issues.
[01:02:21] Uh, and we need a version.
[01:02:26] So the version. So the version hasn't been tagged yet, but this will be version 0.1.0.
[01:02:33] I'm using some verb, but you can use whatever you want.
[01:02:36] We're missing some colons, some comms. There we go.
[01:02:40] All right. So this is the main stuff that goes for the top of it now.
[01:02:46] And when we compile that in, we'll get that in our help.
[01:02:51] So now we get a legal statement here. Oh, we should probably put our license in there.
[01:02:56] uh-huh let's do uh a license needs to be official license is uh apache uh two which is the way to
[01:03:08] show that let me see keg how did it yeah license 2.0 okay let's i give it to 2.0 all right let's do
[01:03:20] 2.0. 2.0. And yeah, so let's rebuild it. Bond. So now we have our legal. We have a Bond 1.0 copyright. License. We have a place to go to get it. I mean, that looks ready to release, right? So it's got our version. If somebody wants to do our version, they could just do Bond version, Bond help version. And if you do Bond, now we have a default command, so I don't think this will work.
[01:03:50] oh it did good so bomb version and it gives us the version so you know and
[01:03:55] that's the thing that's in there you need to keep that in sync with your with
[01:03:58] your tag your git commits so then let's go ahead and commit it so let's actually
[01:04:02] add a readme you know and readme's are always hard you know because it's like
[01:04:09] whatever actually let's do geoch repo view I'm gonna go cheat and get my
[01:04:17] bonsai branch stuff so this is stuff that i had already written uh i'm gonna just steal it
[01:04:24] yeah oopsie and put that in the readme damn it okay bonsai utility branch um
[01:04:39] yeah and that's fine so uh that's it that's it i mean we really don't need more than that oh let's
[01:04:48] make a release shall we all right so let's go ahead and do that we'll do all the whole thing
[01:04:52] so git add we need all this stuff we need a license file in here we don't have the license
[01:04:57] file i'm gonna cheat because you guys know how to do the license file right so i'm gonna move
[01:05:03] the dot old license file to here. I'm going to move the dot old contributing file to here,
[01:05:08] which is the standard file I use for everything. Uh, developer certificate of origin, same way
[01:05:15] that GitLab does their development. And so there, I have a, I have a repo that's ready to, it's ready
[01:05:20] to push. So, git add, we're going to add it all, git commit dash m reorg, I guess, simplify, how about
[01:05:35] that, because I had stuff in there that was already committed. So, git push, and we'll see what our
[01:05:41] tags are. Okay, this was a not committed tag. So, as you can see, we need to tag it. So, I have a
[01:05:50] if we're at the latest and it does a git tag and then it pushes the tag to tag it this is
[01:05:56] my command for tagging so command 0.1.0 and that'll give us tags and tags shows me all the tags
[01:06:05] here's my tags command very easy stuff just echo local git tag semver sort
[01:06:10] git tag ls remote tags and then pae which is a pearl in place replacement for the semver sort
[01:06:17] output file so you can look at that if you want and uh so we're good to go we've already committed
[01:06:25] we've got our right tag on there and now it's time to make a distribution so we go into the cmd
[01:06:30] directory and we go into the bond directory at least in my case and i'm going to use a tool that
[01:06:36] i've built i'm just going to show you you'll have to do it in another video but it uses a build.yaml
[01:06:41] file to decide what to build, right? And I'm actually going to cheat and grab the one that
[01:06:46] I have from Kag already because I don't want to do it again. This is actually one of the things in
[01:06:52] my bond tool that I'd like to do is just like dump out my build.yaml file so I don't have to go copy
[01:06:56] it every time. But there's the file. It's just got targets, the OS architectures that are straight
[01:07:03] out of the go uh you know dist kind of thing and let's copy that to here and so then we have a
[01:07:14] build.yaml file and so i can do another command this is if you want to go watch about this you
[01:07:19] can go go to the rdbx rob slash good uh command and but here it is so uh z go build uh i i call
[01:07:29] that go goes into its aliases and that'll make binaries for everything for the release. You could
[01:07:35] automatically do this from CI/CD if you wanted to, but this is the way I prefer it. So z go help,
[01:07:43] just to give you a sense of it, this is this command. So it's just basically build using the
[01:07:47] build.yaml parameters file. Build help is, here's the help for it. Here's the documentation for it.
[01:07:54] Again, this is a composable bonsai branch, which you can put into your own if you want.
[01:07:59] Uh, and, and, and that's, I've just put it into my Z.
[01:08:02] Okay.
[01:08:03] So now I'm ready to create a GitHub release and I have all the files necessary to do so.
[01:08:08] So I do GH release, uh, create, and it's going to ask me for this number.
[01:08:14] Uh, I'm, I'm going to write my own template notes.
[01:08:17] I'm going to say, um, changes, uh, uh, to simplify since, uh, other stuff, uh, factored into rwx,
[01:08:29] uh, rob slash good. And good is, is, is go stuff. Is this a pre-release? No. Uh, published release?
[01:08:36] Yes. And so there we have it. You can actually go to that link and check the release out,
[01:08:40] but it doesn't have any binaries in it. So let's add the binaries. So ghrelease
[01:08:46] upload version 0.1.0 build slash star. We're going to upload all of those binaries
[01:08:56] and we should be done for the day. It's a little bit over an hour. It's not too long of a video,
[01:09:02] huh? So let's actually go check it out. Let's go follow this link here.
[01:09:08] and here is our release. It's available for download. Simplify stuff once factored into
[01:09:14] Art of X Goods. So that has a kind of a study there, and then you can download these if you
[01:09:18] wanted to. BoneLinuxAMD64, if you really want to test, you probably should. Let's do that. Let's do
[01:09:27] BoneLinuxAMD64. We'll download it, and I'll go into my downloads directory and try it and see if
[01:09:33] works cd into downloads and do start slash bone this is i have a bone here i should what
[01:09:47] did i go into the right place
[01:09:53] on national xmj64 show a folder oh it's on windows
[01:10:01] i forgot i'm on windows oh you know what let's do let's add the curl line to our readme file
[01:10:08] yeah that's good okay i happens all the time people are like wait you're not on windows you're
[01:10:14] on windows yeah i am so because i'm streaming so anyway we're gonna go to uh uh let me let me
[01:10:20] there's some things we need to add to the readme actually this is probably good information
[01:10:23] so i'm gonna go steal it from my keg file again uh so keg readme has a section for
[01:10:30] doing the install so we're just going to steal this section here uh i mean hell we could install
[01:10:37] the entire section why don't we saw all of it this is again this is some stuff that might be
[01:10:42] good to have in all of your things so let's let's let's let's like flush this out let's flush this
[01:10:47] read me out yeah all right so this this here is you're like hey is everything kosher you know is
[01:10:52] it all good uh that's your your stuff i actually that's it i have that in a there's a command
[01:10:58] called um go uh badges and and so that's a a script that i have it's also now a bonsai branch
[01:11:05] uh so put bone here make sure these all bon bonsai uh this uh uh bon uh bonsai branch
[01:11:17] I'm trying, I'm using lowercase bonsai from lately, contains, contains helpers for creating
[01:11:29] and managing go stateful command, command branches in go.
[01:11:47] You can just download using the release or change this keg word to bond.
[01:11:52] Change that one to bond, change that one to bond, bond, bond, bond, bond, bond, bond.
[01:11:56] Again, this is a candidate for my utility, right?
[01:11:59] Because this documentation is just really a template.
[01:12:02] That's all it is.
[01:12:03] You might want to create a small script for a keg current.
[01:12:07] No, that's not.
[01:12:08] That's a different thing.
[01:12:09] It's a keg thing.
[01:12:10] So we'll get rid of that.
[01:12:12] And then if you wanted to compose it in, here's how you would do it.
[01:12:16] we'll put bond there. Bond.com, tab completion. Again, this could be so
[01:12:24] templatized, right? I need to do that. Yeah, embedded documentation, bond help,
[01:12:32] configuration, map. No, there's no configuration variables, not for this one.
[01:12:36] So, the rest of this stuff. Oh, here, this is actually kind of good. Build and
[01:12:41] release information using the Google helper tool. Or as you go, you can go to
[01:12:45] command keg, command bon, upload tag run. There's the steps to do it. And that's probably good. So
[01:12:53] let's do go git commit, readme-m update, readme with install instructions, install info, how about
[01:13:06] them. Git push. Don't need to upgrade the tag because that's just to read me. But the reason
[01:13:15] I do that is I wanted to test it, right? So let's go into slash temp so we don't break something,
[01:13:22] right? Let's go into slash temp and let's curl that thing. Yeah. Let's go curl it. We're going
[01:13:28] to curl it. I probably have a curl command that does it already. Here we go. So rwxrub filter,
[01:13:34] we did. That's the last video we did. So let's do bon. So bon releases latest download, bon,
[01:13:40] whatever. And we want to call it mybon. And it's going to grab the file and download it.
[01:13:47] And it's already a binary, but it has not had its binary stuff. Bon, bon, bon. Yes. So now we're
[01:13:56] going to have to schmock set, which is schmock plus x, bon. Oops. Mybon, mybon, mybon. And then
[01:14:04] going to run mybond and you see it's got the help uh if i do my bond command uh it'll just print out
[01:14:10] the command and it works right so so our distribution is done we can go check our website this is where
[01:14:16] we downloaded it from we can go check the updated uh readme file uh simplify and we have our release
[01:14:24] over here uh we have our tags that are working these will eventually um go to documentation
[01:14:32] over here uh this is the old documentation so uh this is not the one that i have now um
[01:14:42] and it it's changed quite a bit so that's that's the thing but that was the i'm kind of happy to
[01:14:48] discover i was already here's the instructions for downloading it like we like we did uh and you know
[01:14:55] how to compose it in if you want to help people to use your new branch so that we can make branches
[01:15:00] for each other uh and that's really the goal is to is to be able to share it right maybe go post
[01:15:07] that you did this to youtube or to twitch and post your links to your release and um so so so
[01:15:14] there so go um bonsai uh stateful command trees save changes i guess uh it's kind of a helper
[01:15:31] utility i don't know why that's yeah whatever there you go that's it that's all there is for
[01:15:39] me on youtube so uh that's all you're gonna get from me for a while i'm gonna i'm gonna go ahead
[01:15:44] and stop streaming that
[01:15:46] and go work on some more stuff.
[01:15:47] But I wanted to have something there for you to see.
