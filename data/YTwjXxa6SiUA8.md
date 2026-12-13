# 📞 What Are Stateful Command Trees? CLIs with Tab Completion and Saved Settings

Explains stateful command trees: command line interfaces built from tab-completable subcommands that save preferences instead of requiring the same dashed flags every time. Compares getopt-style tools like GPG with kubectl, git, BusyBox, Podman, ip and Bonzai, covering built-in help and stored variables and config. Also considers how these interfaces could work as chat bot or voice commands.

Stateful command trees are the future of consumable, speakable command
line interfaces, be they UNIX terminals or Discord bots. Trees of
tab-completable subcommands (and no complicated dashes) are the new
normal when creating tools modern tools (git, ip, etc.)

https://github.com/rwxrob/bonzai

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Naming the idea and getopt hell
3:15 Bonzai command trees and saved state
5:18 Stateful defaults in kubectl and ls
8:39 Git, BusyBox and Podman flag frustrations
12:01 Multi-call binaries with symlinks and hard links
14:12 The ip command and built-in help
16:30 Standardizing state and dynamic help
19:29 Touring a Bonzai monolith and completion plans
23:08 Cached variables versus config files
24:56 Speakable commands, bots and conversational interfaces
29:31 Tab completion, help and final term

`#commandline #cli #golang #linux #bonzai #terminal #kubectl #bash`

## Category

Science & Technology

## Transcription

[00:00:00] so I just want to make a quick YouTube video about this because it seems to be coming up and
[00:00:04] it's a really important topic and I don't know how to make it into a question so I mean the
[00:00:10] question I originally was going to have was what what did I just do I you're like I don't know
[00:00:20] uh what are uh contextual rooted command trees and this is my new term i i we thought
[00:00:37] mossy's not here is one of our community members who told me the idea that people were referring
[00:00:41] to this by by saying fluid and fluid apis or fluid command line apis and i have not found
[00:00:49] any reference for that yet so mossy if you're out there let me know put a comment in if there's
[00:00:53] anybody on youtube who knows about this who's got an actual term for this so i'm going to describe
[00:00:58] what it is and i'm going to use my best way of describing it which the community and i have
[00:01:03] recently just kind of come up with uh you know maluba had a you know idea but and i'm going to
[00:01:10] tell you what it is and then you we're going to come up with a name for it because this is really
[00:01:13] becoming spectacularly uh popular and so we're seeing so let me just summarize what's happening
[00:01:21] let me tell a little story so you know if you go back to the boomer days you know a lot of good
[00:01:26] things came from the boomers the internet you know c unix bunch of other stuff but one of the
[00:01:30] horrible things that came from the boomer generation is stuff like this gpg this this this is
[00:01:40] the epitome of boomer get opt hell and i can sit here and hold my finger down and i can you can see
[00:01:48] all the potential options for like for like you know a good 60 seconds there and all of those
[00:01:54] things have dash dash in them and everything else right and it's absolutely horrible in fact there's
[00:01:58] other programs that still use this kubectl being one of them so i mean i mean they they do have
[00:02:07] kind of a top level of of contextual thing but but beyond that right you're like you know it does
[00:02:15] kind of give you contextual stuff a little bit right so but but you still have like a ton of of
[00:02:22] options to deal with and it becomes so unwieldy that you know you just you can't do it you have
[00:02:29] these top level commands and then but beyond that you're you're you're relegated to command hell
[00:02:34] with dashes okay so so so if you go back to the 70s when people had you know constraints on memory
[00:02:43] and everything this thing called getopt was invented all right and getopt is the thing that
[00:02:50] from which all of the modern command lines that not modern but you know semi-modern command lines
[00:02:56] have used it's the idea of having a switch with a dash or two dashes and there's varying and
[00:03:01] there's competing things and this entire hellish world that we live in that's that where everything
[00:03:07] has to have dashes in front of it is finally dying and i can i can i just tell you how happy
[00:03:13] i am that this is dying so you know i have a mantra don't get mad get busy and i was so annoyed
[00:03:18] by this entire thing and i built bonsai and this question isn't about bonsai i'll talk about that
[00:03:22] another day but if you go uh to my github.com slash rbx rob so bonsai is my my way of dealing
[00:03:32] with this uh and it basically it makes very elegant contextual rooted command hierarchies
[00:03:40] or rooted command trees and so instead of having all of these dashes uh like my z command you just
[00:03:45] do z dot tab tab and you get a number of uh composite command trees i call them bonsai trees
[00:03:56] or bonsai branches and by the way you can import them very easily just by with one import command
[00:04:01] from go which is one of the reasons i love go um and and you can also create alternative paths
[00:04:06] through the rooted node graph which is the data structure we're using here and this bonsai bonsai
[00:04:11] is something that came about for me completely independent without knowing any of these other
[00:04:15] products that are doing the same thing. So let me give you an example. So if I go to tab, tab for
[00:04:18] unique, I tap again, and I get all of these variations on, on uniqueness, right? And, you
[00:04:25] know, I can type hex, uh, oops, uh, let's do isosec, isosec, you know, like, Oh my God, that's like too
[00:04:32] much to type. Well, you can create a shortcut through that if you want to, that's just, you
[00:04:36] can create shortcut commands that, that, that zoom right down to the bottom level of the contextual
[00:04:40] thing. And then you deal with, uh, switches and stuff, you know, like whether you want your output
[00:04:46] in YAML and things like that, all of those things that you might actually be able to justify a
[00:04:50] switch for, uh, are now stateful. And, and so that means like if, if I have a command that,
[00:04:56] that needs to say, okay, I prefer YAML as my output, then we have like var and we have a thing
[00:05:02] called var and we have a thing called config, and you can save those things in a stateful
[00:05:06] contextual way that sticks into your home directory. And that's all built in. And those
[00:05:10] are, you don't have to put that into your monoliths, but you can do it. So those are,
[00:05:13] and by the way, this approach that I did with Bonsai is, is elsewhere. So let me, let me give
[00:05:18] you an example. So even kubectl has a hint of this, right? So kubectl tab, tab, you get all
[00:05:24] these options, right? But if you go kubectl config, right? With kubectl config, like, wow,
[00:05:29] look at all these other commands, right? And so then we're going to do available commands.
[00:05:34] what happened all right so get get context so kubectl is kind of doing the same thing
[00:05:40] right but so but it still has dash dash current and all these other things that you have to add
[00:05:46] right but i did want to bring this up i'm i only have one context right now if you're if you're
[00:05:50] so this is an idea this is an example of stateful contexts entering into the mainstream and and it's
[00:05:59] not just here you're having more and more commands that that are expecting uh they're providing like
[00:06:04] a default context or state and i mean this this is revolutionary when it comes to like you know what
[00:06:10] we used to do the idea that you're that a specific command like kubectl or anything would have state
[00:06:17] that's stored in your home directory that you can then change rather than dealing with this switch
[00:06:22] every time i mean because the answer to this up to this moment has been write a bash script or
[00:06:27] or something like that.
[00:06:28] That's got all of the particular, you know,
[00:06:30] options that you want in there
[00:06:31] or an alias or something, right?
[00:06:33] I mean, let me give you an example.
[00:06:35] So ls, right?
[00:06:37] So ls, my ls command is actually
[00:06:39] ls-h color equals auto.
[00:06:41] Color equals auto,
[00:06:42] if ls had been written to be a stateful,
[00:06:46] you know, command,
[00:06:48] then these kinds of things
[00:06:50] would automatically be stored
[00:06:52] in a sort of standard way
[00:06:55] within the home directory of the user
[00:06:57] rather than as an alias, right?
[00:06:59] With these crazy ass, you know, human readable thing.
[00:07:02] Like, and if we actually did this kind of thing
[00:07:05] more frequently, we would have the ability
[00:07:07] to transfer our preferences in a single file
[00:07:09] or a directory under .config or .local or cache
[00:07:11] and like that.
[00:07:12] So this is, I'm thankful to say
[00:07:15] that this is where the universe is going, thank God,
[00:07:17] is that we are allowing state to be added
[00:07:20] to even things as granular as ls
[00:07:22] rather than create these aliases and stuff.
[00:07:25] And we see that in kubectl when we do kubectl config, you know, we could change the context
[00:07:29] and all our commands are based on that namespace or based on that preference or, but unfortunately
[00:07:33] we can't set our default output format.
[00:07:35] That would be fantastic, wouldn't it?
[00:07:37] How many of you would like to change your output format for kubectl to default to wide?
[00:07:41] Probably a lot of you or to YAML or to JSON.
[00:07:45] You probably want for the, for the, for the duration of a session to change that instead
[00:07:49] of having to use that fucking switch on every single time you go back into your history
[00:07:54] and go edit it.
[00:07:55] no amount of z shell or fish you know assistance on the command line is going to overcome
[00:08:00] the bad design that forces you to put that switch on every command line every time
[00:08:06] if that had been turned into a stateful configuration parameter i'm sorry i'm
[00:08:09] swearing i normally don't do that on youtube but this stuff gets me very angry uh yeah ping would
[00:08:14] have a config if if if we if we you know dare to give ourselves permission to give all commands
[00:08:24] state and context and rooted you know command trees the world would become a better place
[00:08:33] and i'm again i'm very grateful to report that this is already sneaking into our world let me
[00:08:39] show you a few examples so the first one i know of is git the first substantial program to violate
[00:08:45] the one one thing uh you know do one thing well uh idea was git and and ironically git still
[00:08:55] fulfills that git is just a a front end there's actually a ton of commands in here
[00:09:00] so you can git add um i mean it used to be multiple commands right so the old days of doing
[00:09:06] one thing well and and uh i mean that still applies that that that refactoring into one
[00:09:13] thing well but but in you know 2022 we've allowed ourselves to say look we have memory we have this
[00:09:20] space it's okay to put these one thing well things inside of monoliths that travel around and that's
[00:09:27] what bonsai is by the way and and then that way you know we have the portability of it all but we
[00:09:31] bring all of that functionality with us so and i mean busybox did this very thing you guys ever
[00:09:37] seen busybox every single command from the from unix all the all the base units commands we've
[00:09:43] been this is not new right it's been used it's been it's been multi-call binaries before but
[00:09:47] busybox busy you know let me do a docker thing so docker you some people might not know this
[00:09:52] actually i have podman on here let me see if this doesn't work a podman uh dash it dash dash run i
[00:09:58] mean how how annoying is it that i have to type all that right isn't it i i i mean i am running
[00:10:05] podman so frequently with these parameters that i would want that to be my default context but i
[00:10:09] can't do that right it drives me crazy why can't i tell podman or docker that by default i want to
[00:10:16] remove the the things after i run them i have to type dash dash rm every time because it has
[00:10:23] no sense of state it should it should and i might actually redo a podman that has it that way but
[00:10:28] unfortunately no so it still has a command so i'm going to do a run and i just want to show you um
[00:10:35] alpine which is the most common was the most popular unix distro uh okay fine a docker uh
[00:10:43] just to get it out of here uh whoops run
[00:10:46] what am i doing wrong exec alpine right
[00:10:52] i i cannot remember my doctor commands right now what am i doing wrong people i'm doing something
[00:11:00] the wrong is it is does it have to be before the flags okay thank you for helping me make my case
[00:11:11] further i mean how annoying is that oh i'm glad that happened on the stream alive because that's
[00:11:20] exactly what i'm talking about the flags are part of the command sometimes they're not though there
[00:11:25] has been several commands where that does not matter where they appear in the command line
[00:11:28] right but some do yeah whatever i mean it's super annoying it's super annoying because i mean how
[00:11:34] many times have i written this command i still can't remember it i should have been able to just
[00:11:39] tab my way through the thing and figure out the syntax if it had had a you know a human friendly
[00:11:45] you know rooted command tree that i would i would already know what to do right and if one of those
[00:11:51] commands has helped then i could i could say okay well this particular command has state and i can
[00:11:55] set the state variables for that thing, such as remove yourself every time, you know, whatever.
[00:12:01] So, so, so here we are on Alpine. Let me just show you what I'm talking about. So if you go to
[00:12:04] slash bin and you do ls-l, you'll notice right away that there's a bunch of stuff that's symlinked,
[00:12:11] right? If you go look at the same stuff on BusyBox, it's hard links. It's actually kind
[00:12:18] of interesting. You want to see the difference? They're all the same file. They're all the same.
[00:12:21] this is called a multicol binary and this is a very early version probably the earliest version
[00:12:27] of a contextual command interface so they maintained you know the one thing
[00:12:36] good kind of mantra from unix and from the unix philosophy but then they hit it from everybody
[00:12:44] by making all of them individual commands and those commands are all in a single binary that
[00:12:49] that binary fits on a floppy disk on a 1.5 megabyte floppy disk that's why busybox was created
[00:12:54] and and you can go back on a lot of people know this but you can go let's do the same thing let's
[00:12:59] run busybox this time assuming i can get the command right and you just go into bin here and
[00:13:06] you'll see uh hard links this time so the way you know it's a hard link because you got 401 hard
[00:13:11] links here they're all exactly the same size binary and they all look like they're actually
[00:13:15] separate no they're all hard links and yeah and so yeah this is this is the modern era though so
[00:13:25] the modern era started with busybox really uh but these days you know the closest thing i mean git
[00:13:31] was the first one git said you know torvald said you know we got memory i'm gonna put all of the
[00:13:36] commands in again now git is almost its own you know thing and strictly speaking these command
[00:13:45] lines that we're using for git or whatever are domain specific languages and you know what if we
[00:13:51] had treated them like that from the beginning we would have a much better command line world today
[00:13:57] and i am happy to report that the world has woken up and decided that creating things that are
[00:14:04] naturally intuitive like git has been i mean i mean obviously there's a lot of selections here
[00:14:08] but but let me give you another step so you can go to any one of these things right but let me
[00:14:12] give you another really good example ip the ip command right same thing it's a it's a it's a it's
[00:14:19] a you want to call it a monolith you want to call it a a command with subcommands whatever you want
[00:14:23] to call it it has that and you can like kind of keep going right you can do address okay i got that
[00:14:30] and i go address tab tab oh look i got i can do address change delete flush and help i really
[00:14:36] really really love this command because i had nothing to do with this command nothing to do
[00:14:42] do with it i did not even know about it and it has the the creators the brilliant people behind
[00:14:48] the ip command have created exactly what i created in bonsai to the letter to the letter now they they
[00:14:56] do allow dashes and stuff like that and but the fact that they put the help command after the
[00:15:03] command that help is a sub command of the main command is exactly what i did with z so i do z
[00:15:10] bonsai right so i do z z um my help is way better than that but if i do z unique right everything
[00:15:17] in bonsai comes with an optional embedded help command so i can type help and i get a man page
[00:15:23] and this has been structured exactly like the man pages and it you get this help documentation for
[00:15:28] free with bonsai it automatically detects the sub commands as they have been uh composed into
[00:15:36] your monolith and at every level in the command tree at every level of the you know the command
[00:15:41] level uh of your of your command tree you you get a different help command that is specific to the
[00:15:49] available commands under that section automatically and i built that into bonsai so the fact that the
[00:15:54] ip people have actually done the same thing and chose to put help there instead of dash h which
[00:15:58] is probably also going to work nope good for you i love the ip whoever designed the ip command you
[00:16:05] are brilliant you're a brilliant wonderful people thank you so much for seat for days and and you
[00:16:11] know there's a lot of other commands so net plan is one i know people don't like net plan but
[00:16:14] people are starting to wake up and we have git you know cubectl is getting better i think it'll
[00:16:20] eventually come around and create you know this this kind of interface um but i just i'm just
[00:16:26] super happy with that now unfortunately uh you know in order to get color here i still couldn't
[00:16:33] set state so guess what i had to do you're gonna see it aren't you i can't set state so the thing
[00:16:41] the thing that the people doing these command line interfaces have not yet fully accepted
[00:16:45] is a way to standardize context and so my term for this and this is going to be the term i'm
[00:16:54] going to propagate going forward is contextual rooted command trees contextual rooted command
[00:17:01] entries or stateful rooted command trees stateful contextual the point is that you should be able
[00:17:09] to set the state of your switches and and do it one at a time so i'm going to go do this one i'm
[00:17:16] going to go do another one and it's not that most of the time when you want dash c on a thing you
[00:17:22] always want dash c on a thing right and like for cube ctl how many times have you just wanted the
[00:17:28] namespace to be for a single command during a kubectl session pretty much never right and so
[00:17:36] you are forced to go up and redo that exact same command line and rebuild it every time
[00:17:40] because there's no command to set the default namespace you can in the context but then you
[00:17:47] have to go through that convoluted context switching crap because because no one has
[00:17:52] really standardized or thought about a simplified way to do it now i have in bonsai so in bonsai
[00:17:57] you can actually do var and var is a generic way to capture variables that are stored statefully
[00:18:07] in a file for everything that uses for everything in the monolith and i really wish that that we
[00:18:15] could standardize on this so and it so the default way to do this is home rbx rob it goes
[00:18:20] into your home directory i don't know can you see that my help description is actually specific to
[00:18:25] my account you know why because i'm running the help command from the command so i have dynamic
[00:18:35] help that detects your current situation that means all that stateful stuff that we're also
[00:18:41] adding guess what you can leverage that in your help documentation so when you go man or instead
[00:18:47] of doing man right you go z whatever help it can actually interrogate the local cache or the
[00:18:53] variables they've already set and it will display them and your help i mean these are things that
[00:18:59] that are like next level when it comes to thinking about these these these type of like very extremely
[00:19:05] human-friendly interfaces and and and i you know just rather than getting angry about it i went
[00:19:09] ahead and built it i i would like to see these things incorporated into more things but being
[00:19:14] able to standardize on dot cache z vars i mean you throw away the you throw away the cache
[00:19:19] oh yeah this is actually probably one of the best use cases for go but you know i mean let me just
[00:19:24] i i it sounds like i'm selling bounds bonsai here that's not what i started on this but bonsai was
[00:19:29] you know of course my solution to this but i have a z monolith that that is here just to show you
[00:19:33] what i'm talking about so um you know and just to show you how easy it is to do this all these are
[00:19:42] all of the the bonsai branches i call them which are just commands with their own trees
[00:19:48] and i just import them and they're here that's the end of it i can create my own uh dynamic
[00:19:57] template variables for my help i can set flags i can create you know if i want to do a multi-call
[00:20:02] i can do that um here is a here is a parent command so this is this is a command is definitely
[00:20:08] i mean you have to get into bonsai i'll do a whole thing about bonsai i'm gonna write a book
[00:20:10] about bonsai actually the reason i'm doing all this keg stuff it's got a lot of books to write
[00:20:13] and one of the books i want to write is is is bonsai the book about bonsai the bonsai guide
[00:20:18] because i think and here's here's the shortcuts here's all my shortcuts through the command tree
[00:20:22] that goes into the monolith so i can bypass some things right um and and stuff um and here it says
[00:20:32] uh and there's i mean here's the example of the help template which just uses the most amazing
[00:20:37] templating system in the world the go templating system is by far the most powerful that's ever
[00:20:41] have been created. Uh, it's so easy to create extensive, extensible, um, syntax for your
[00:20:46] templates and everything. Anyway, so that's it. The rest of this stuff is all pulled in from
[00:20:51] these other things, including local stuff. So the env go, this is a sub command. I just wrote
[00:20:56] really quickly. I was like, Hey, I just want to print my environment variables. And I, you know,
[00:21:00] just some quick command stuff. I don't want to get too much into Buzai. I just wanted to show,
[00:21:04] you know, I wrote some TMUX stuff. I'm in the middle of converting all of my
[00:21:08] bash scripts into a single z monolith that i can copy onto any target system including things that
[00:21:13] running any shell on planet earth because because this is a binary it doesn't care how it's being
[00:21:18] executed at all and one of the things i haven't added yet is i want to add completion so that if
[00:21:24] you i don't have this yet but if i were right now if i just do z enter it shows me the help
[00:21:28] but i am going to add so if you if you wish to you can set up the default shell
[00:21:35] and when you do z enter what it'll do is it'll it'll put you into a tab completion terminal mode
[00:21:40] uh that's supported on any on any shell whatsoever including dos so if and when we get that because
[00:21:50] that library has already been written i mean gh already uses it right so the gh tool already uses
[00:21:55] something to this effect so it'll create uh repo create you're seeing this more and more it has
[00:22:02] this whole terminal interactive it's like a little sort of it's not truly a command line it's an
[00:22:07] interactive terminal session but but but for places that don't have completion uh i want to
[00:22:13] be able to just go z enter and then enter a command and hit tab and have it find the right
[00:22:17] command on anything anything anything whatsoever because because the completion will then be built
[00:22:22] into uh the monolith itself in a very tiny like micro shell if you will um so that that haven't
[00:22:29] built that yet, but that's coming. And to me, that's where we're going. You know, we have these
[00:22:34] other things here. You know, I have my POMO command is in here. And POMO start. And there's
[00:22:42] my POMO up in the corner. ZPOMO stop. Anyway, so that's what I, I don't know, what should we call
[00:22:50] them? Should we call them stateful or contextual? What should we call them? I think we should call
[00:22:55] them stateful rooted commanderies uh that's what i think i think they're stateful i think stateful
[00:23:03] is the right word because because they do have state i mean you know the a sub command might you
[00:23:08] know it switches and stuff might be changed now i also have a config command which is for you know
[00:23:14] that throws you into a config yaml file and lets you change your configuration for your local system
[00:23:19] for your local z bonsai command and that stuff's not meant to be temporary cache and that's the
[00:23:23] of thing you would copy around with you in your dot files uh but the vars the vars uh you know
[00:23:29] bonsai tree those are all optional by the way you don't have to put those into your bonsai tree if
[00:23:32] you don't want but if you do put the vars uh the vars into your bonsai tree you get stuff under dot
[00:23:38] cache but then if you go onto another system and you don't take your cache with you you just get
[00:23:43] the defaults for all your your commands uh unless you you know and that's it's up to you to kind of
[00:23:48] decide whether you want to implement uh your bonsai tree command uh using config uh so which
[00:23:56] you know can use a centralized config by the way one config for an entire monolith um and because
[00:24:02] you know you're able to like drill down and uh versus um you know having having cached variables
[00:24:10] that are that are that are there now you know the amount of time it takes to read from those
[00:24:15] those variables and all that stuff is so infinitesimally small that it's not an issue.
[00:24:21] It's not an issue.
[00:24:22] It might've been an issue in 1976, but it's, you know, it's not anymore.
[00:24:26] So, so that's, that's what that's about.
[00:24:28] That's really all I have to say about that.
[00:24:30] So I, I encourage people to, to play around.
[00:24:34] And if you discover a stateful rooted node tree, rooted command tree somewhere, somewhere,
[00:24:42] um, let me know and we can, you know, put these together. I'd really like to kind of see
[00:24:48] how the world is waking up and throwing get opt out. Thank God. Uh, you know, dashes be damned.
[00:24:56] Uh, you know, I, the other great thing about this is that these interfaces that we're building
[00:25:03] can easily be spoken. If you pick words that are real, if you, I've, I've tested this on my,
[00:25:10] on my pixel my google pixel with natural language so people people are already using command lines
[00:25:16] we have like sales people using command lines because they're using uh slack right so somebody
[00:25:22] writes a slack bot or a twitch bot and you know maybe they put an exclamation point in front of
[00:25:26] it but they put a bot in there and then the bot is is processing natural you know processing these
[00:25:33] messages all the time and those messages are real so so the more realistic and and human that we
[00:25:39] make our interfaces the simpler we make them without all the dashes you can never do this with
[00:25:43] get opt right but but if we actually move to a stable rooted no tree command kind of situation
[00:25:48] all of our commands on the command line can be directly implemented as bot commands with no
[00:25:55] modification and now you can go into your favorite chat app in slack or in twitch or whatever
[00:26:01] and you can speak your commands to the thing and that is really the future now you don't need a
[00:26:09] machine learning algorithm to process every possible thing here you just need the definition
[00:26:14] of a domain specific language so that you can tell your bot or your system or whatever about it
[00:26:21] and then do it alexa's already doing this series already doing this they already have got in fact
[00:26:26] if you go out if you've ever written on alexa uh conversational command i was really into
[00:26:30] conversational ui for a long time about four years ago i created a thing called skizix and
[00:26:36] and SAVA, which is conversational assistant virtual agent.
[00:26:39] But I haven't gone anywhere with that since then.
[00:26:43] But I do believe that the future
[00:26:44] is going to be conversational interfaces.
[00:26:46] So the more we can start using
[00:26:48] stateful rooted node tree commands,
[00:26:50] the closer we're going to get
[00:26:51] to conversational interactions
[00:26:53] with our computerized systems.
[00:26:55] To those, you know, sci-fis in the 1970s
[00:26:59] that we saw where people were talking to the computers
[00:27:01] and telling them what to do.
[00:27:02] Until we create conversation,
[00:27:05] until we get to the point where we're getting rid of get ops,
[00:27:08] I can run an IP command by speaking it into my command line
[00:27:13] if I had a voice interface.
[00:27:14] I can do it.
[00:27:16] I can't do that with GPG.
[00:27:20] Imagine that example.
[00:27:24] I want to create a new GPG key, right?
[00:27:27] Or I want to encrypt something with GPG.
[00:27:29] Can I speak the command to my computer at this moment and have it work?
[00:27:32] No.
[00:27:34] But if I wanted to look up the current IP address for a specific Ethernet configuration, assuming my conversational interface let me spell out individual Ethernet IDs, which would be great if some of the conversational UIs would start to allow that.
[00:27:48] If they would have a keyword that said spell blah, blah, blah or whatever, we could actually start doing that.
[00:27:52] And then we can start using our fancy microphones to write code or to interact with these systems.
[00:27:59] And we will not ever be able to do that until the world wakes up as it has been
[00:28:03] and starts using stateful rooted node command trees.
[00:28:07] Or if you wish, just natural language command line UIs, which is what it is.
[00:28:13] I mean, I kind of think that's probably the better way to say it.
[00:28:15] We should start to use natural language command line UIs.
[00:28:20] and maybe that means that we put you know we we make certain words optional maybe maybe we do maybe
[00:28:26] we say if somebody puts an article in there or something that we you know they don't have to
[00:28:30] talk like a robot to interact with their command line conversational ui maybe maybe we we we use
[00:28:35] regular expressions actually that's that's what skizix and kava were they actually i i wrote an
[00:28:40] app it's i gotta go find it again but i started writing a conversational ui that used a regular
[00:28:45] expression to match any of the root node tree commands and now that I think about it that's
[00:28:53] probably something we could add to bonsai the only problem with that is that right now the the way
[00:29:03] that the the node tree works you have to have a single unique you know thing through it but if we
[00:29:09] could ever create a way to, to add helper words that are ignored, you know, the, or whatever
[00:29:16] without going full-blown machine learning algorithm model, you know, or we could, we
[00:29:22] could actually start speaking in very, very natural ways to our, to our, to our monoliths
[00:29:27] and do things like that.
[00:29:28] So, and, and I, I look forward to the day, I mean, just being able to tab through something
[00:29:32] to me is like, it's like plenty, plenty good for now, because I don't like reading about
[00:29:37] all the help and everything.
[00:29:38] I think you should be able to immediately understand what your options are on any command just by hitting tab.
[00:29:44] I mean, if you can't do that, if you have to go slog through a man page,
[00:29:49] I mean, you should be able to see boom and see all your options and go, hmm, this one looks really good.
[00:29:53] And, you know, to Cobra's credit, I will tell them this.
[00:29:57] I, they, you know, if you tab tab through this, wait, that's not the one I'm thinking of.
[00:30:04] Which is the one that does it?
[00:30:07] There's one that will actually give you a summary, like a very long-winded description.
[00:30:19] Oh, no, GH.
[00:30:20] It'll give you a long-winded description, and it runs it into more and everything when you do this, right?
[00:30:25] And I do find that kind of interesting that it does that.
[00:30:33] The reason is the way it's doing that is it's actually running a shell script in order to get you that.
[00:30:40] And that's that's a bonsai thing.
[00:30:42] And that that's very shell dependent and they have different versions for each shell.
[00:30:46] And I I feel like that's nice and all, but I it's not it's definitely not portable.
[00:30:50] So but I want to show this because it does show how you could break down, you know, the description of what each of the things are.
[00:30:58] But I don't even think you really need that.
[00:31:00] I think you just need to be able to just do Z tab tab and you should be able to get to look at
[00:31:09] you know all of these different things and go hmm what is that one about right and then just do path
[00:31:15] help and you can see the help okay path doesn't have that path must be a shortcut to something
[00:31:21] else and I actually don't know which one it is it is a shortcut I probably should have a shortcuts
[00:31:26] command or something that is that is something that i want to look at so i mean help here will
[00:31:31] show me i think actually my help does show my shortcuts it does there it goes uh it does yay
[00:31:38] i did something good so path path thing is env get path so if i were to do z env uh help
[00:31:46] and that would give me that and you can actually do help help help help i'm being repressed um so
[00:31:55] So, yeah, you can actually, the help command has a bunch of subcommands and it does its
[00:32:00] own parsing of the thing.
[00:32:01] So, I mean, that's all I have for this YouTube video.
[00:32:04] But I encourage you, as I said, to consider, you know, making human-friendly interfaces
[00:32:10] at the end of the day.
[00:32:11] That's what we're talking about.
[00:32:12] And human-friendly these days means conversational.
[00:32:14] And that, in this case, means, you know, a stateful commentary.
[00:32:19] And I'm going to just shorten it.
[00:32:24] I'm going to say stateful command trees.
[00:32:25] And there, we made up a new term.
[00:32:31] Let me know what you think in the comments below.
[00:32:33] Am I YouTube-y enough yet?
