# Google Shell Scripting Guide, Yes, Yes, 1000 Times Yes!

Walks through Google's Shell Style Guide, noting points of agreement and disagreement along the way. Topics include when to use Bash, formatting and naming conventions, quoting and variable expansion, double-bracket tests, arrays, arithmetic, and read-only and local variables.

https://google.github.io/styleguide/shellguide.html



Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Finding the Google Shell Style Guide
2:41 Keeping existing code style consistent
4:57 Bash only and shebang line advice
7:55 Exceptions for other shells such as sh and Dash
9:50 When to use shell and script length
12:17 Single-file scripts with subcommands
14:26 Distributing scripts versus Python dependencies
16:12 Replacing a case statement with a subcommand array
18:17 Bash version checks, tab completion, and getopts
24:01 Code complexity and domain-specific languages
25:54 File extensions for scripts and libraries
31:09 SUID, SGID, and error output
32:51 Comments and the function keyword
34:53 Indentation and formatting tools
38:51 Line length limits
41:39 Here documents, pipelines, and loop formatting
44:13 Case statements
47:05 Curly braces in variable expansion
52:00 Naming with underscores and dashes
56:10 Quoting rules
59:23 Passing positional parameters
1:02:23 Unquoted variables, newlines, and printf
1:08:51 Demonstrating word splitting
1:11:51 Arrays, readonly, and quoting
1:14:45 Differences between Zsh and Bash
1:17:25 More quoting practices
1:19:40 Linting with ShellCheck
1:22:15 Aliases, exported functions, and scripts
1:29:11 Why double brackets are safer
1:33:42 Pattern and regex matching in tests
1:43:31 Testing for empty and non-empty strings
1:47:48 Numeric comparisons with double parentheses
1:51:25 Wildcard expansion and filenames
1:54:46 Eval and arrays
1:57:54 Looping over lines without piping to while
2:00:23 Arithmetic and avoiding let
2:02:48 Using declare, local, and readonly
2:08:48 Read-only variables and scope
2:12:40 Function naming conventions
2:15:23 Local variables, main function, and return values

`#bash #shellscripting #linux #styleguide #terminal #programming #coding`

## Category

Science & Technology

## Transcription

[00:00:00] all right as I promised I'm going to come back and I'm going to go through a shelf style guide
[00:00:08] from Google revision 2.02 this is something that I found kind of an accident today while I was
[00:00:17] looking for linter tools for for bash and that's largely because I have done that for rust and go
[00:00:29] and other languages where when vi i can show you later but uh when you exit it automatically
[00:00:34] reformats the file and i don't have to deal with having tabs not work or be in the right spot or
[00:00:40] anything and that's a big deal because i i had a brief moment of complete insanity uh where i went
[00:00:48] back to four space indent because that's what rust does and then i realized i could just use the rust
[00:00:55] for fmt tool and have it do the same thing that does for my go when go by the way go the go standard
[00:00:59] is you to choose tabs so i would never actually type in the tabs um it's always better just by
[00:01:05] the way people to always use uh some sort of fmt tool like go fmt or rust fmt and just call it a day
[00:01:14] uh or a linter linters or another linters a little bit different they don't always format the code
[00:01:19] sometimes they check it to make sure it's it's a thing uh and when we go through here there's
[00:01:24] actually a couple of discoveries that i've made um while reading this about bash specifically
[00:01:28] that i did not know um i've only just to be fair i mean i've been programming shell for a long time
[00:01:35] uh but i've almost always been posix compliant because i was required to at ibm because you
[00:01:39] know stuff we don't know where it's running uh and we can't we didn't have the luxury of coding
[00:01:44] in bash uh so i actually allowed myself about a year ago uh to use bash isms and see if they would
[00:01:51] would displace my need for other favorites in that space namely python and pearl uh and for
[00:01:58] the most part bash actually does uh for most of the quick and dirty work i need to do it displaces
[00:02:05] python completely um for that kind of work um other than like you know multiple system you know
[00:02:11] remote kind of stuff that you would use capistrama or fabric for python's still really good at that
[00:02:16] i did a lot of that automation while i was at ibm python still has a solid handle on that automation
[00:02:20] space and probably will forever it's a it's a real solid um lead however uh when i'm talking
[00:02:26] about like using curl interfaces up i'm using bash a lot more for that kind of thing and if you
[00:02:31] stick with me after this video i'm going to be doing a blog review of the weekend and i'll talk
[00:02:37] about some more discoveries i made along the way but it'll be a little bit redundant for this video
[00:02:41] all right so let's go through the style guide why do styles matter well first of all you always want
[00:02:46] when you're doing any kind of coding in any language you want to file the style of the of
[00:02:51] the people who are already before you uh that is the standard whatever it is doesn't matter if you
[00:02:56] agree or disagree make sure you use whatever that is that is the number one rule of coding styles
[00:03:04] always use the style that has you know been before and since most of the time when you're
[00:03:10] dealing with code you're not writing fresh greenfield code you're you're maintaining code
[00:03:14] please always do that uh don't change the formatting or style i'm glad you said that
[00:03:19] so anybody who's been in the business for any amount of time has had to deal with people
[00:03:24] who send pull requests uh or you know or reformat a little section within a file or an entire file
[00:03:33] differently than the rest of the project and there is nothing more annoying there's nothing that'll
[00:03:38] gets you hated by your team faster than screwing around with the style just because you want to in
[00:03:45] that one place and by the way if you do that with python and you switch between tabs and spaces
[00:03:51] so the whole project has used spaces instead of tabs python of course this allows you to use both
[00:03:56] not at the same time though so i have actually had somebody break code by putting tabs into
[00:04:04] their little Python update where there were spaces throughout the whole rest of the file,
[00:04:09] and it actually stops the hood from working in the case of Python. So just be aware that styles
[00:04:14] are a thing, particularly in more serious programming realms, but also in shell scripting.
[00:04:22] In fact, this is the first time I've ever even heard of a shell scripting guideline that wasn't
[00:04:27] POSIX. And we're not going to talk about POSIX today. We're going to talk about Google's specific
[00:04:33] shell scripting guide and I said shell instead of bash because uh the very first thing that they
[00:04:40] list on their on their needs is that bash and I want to double emphasize this
[00:04:47] uh I kind of want to pull this up um in a way that's more readable than this and I may actually
[00:04:54] go back to the terminal because I don't you're going to find this is not going to be as readable
[00:04:57] as we go along strange but it's true um so bash is the only shell scripting language permitted for
[00:05:05] executables uh and i'm going to take a moment here to just give a little nudge to people who
[00:05:12] are trying to decide between bash and z shell uh bash number one bash is the standard shell on all
[00:05:21] linux systems it is the linux standard this isn't somebody's idea this is the linux standard
[00:05:29] uh for the interactive shell by default there's a few distros that don't do it you can't count bsd
[00:05:34] and unix in there those are different things uh and you definitely can't count apple apple just
[00:05:41] changed their standard cell to z shell because they don't want to comply with the gplv3 and i
[00:05:45] I don't blame them on that particular point.
[00:05:48] The GPL3 seriously overreaches when it comes to hardware and the typoization clause.
[00:05:56] I'll do another video on that.
[00:05:57] I've done lots of writing on that and changed my mind a lot on it, frankly.
[00:06:01] But it's very clear that GPL3 is dead, V3 is dead, and it's going to kill GNU, in my opinion.
[00:06:08] All right, so Bash is the only shell scripting language permitted for executables.
[00:06:12] That's it.
[00:06:13] So that's why I put shell scripting and not bash because the first line item in there standard is everything's in bash.
[00:06:19] Another one, this is another one of my pet peeves.
[00:06:22] I actually have a thing on this.
[00:06:24] If you go on RBXGG, you can go read about why using user bin env is bad advice for lots of reasons, beginning with security.
[00:06:35] Don't do it.
[00:06:37] Google agreed, and I'm so happy that they did.
[00:06:40] Use bin bash.
[00:06:41] People say, well, it won't work on somebody else's computer.
[00:06:43] then change it change it you should you should never not know where your shell interpreter is
[00:06:50] that's going to be running a script if you install a script on a computer that does not know where
[00:06:56] the interpreter is you're asking for trouble that's that's my opinion it's opinion of google
[00:07:01] it's opinion of lots and lots of other cyber security experts uh using user bin env is a bad
[00:07:07] practice it is an anti-pattern and there are many people who disagree with that and almost all of
[00:07:13] them don't have any professional experience in the industry dealing with large deployments and
[00:07:18] secure deployments that have very strict requirements in place for that kind of thing
[00:07:23] including ibm where i worked for 10 years so you just don't depend on user ben env for anything
[00:07:29] in a professional setting uh restricting all executable shell scripts to bash gives us a
[00:07:35] consistent shell language that's installed on all our machines all right that's the reason i
[00:07:40] recommend it to everybody that's the reason i recommend it's the only shell you use because
[00:07:43] your your memory and your and all of your other things you learn will apply across the board
[00:07:49] without question um uh does that mean you don't write positive shell code that's not what i said
[00:07:55] what i said is that you know if you're going to stick with an interactive shell use the default
[00:07:59] The only exception here is when you are forced to buy whatever you're coding for.
[00:08:05] One example, Solaris packages with plain born shell.
[00:08:07] And I agree with this.
[00:08:09] And there's actually some other YouTubers that agree that when, you know, progressive enhancement.
[00:08:14] You're going to hear me rail on this on the channel all the time.
[00:08:16] Progressive enhancement means use the minimum necessary technology that's available.
[00:08:21] And then as other functionality is available, add on to that, provided you need the extra functionality.
[00:08:29] And in this case, that means you'll see me write, use bin sh a lot.
[00:08:34] This is not part of the Google guidelines, but you'll see me use bin sh a lot because on WM-based systems,
[00:08:40] bin sh is mapped as an alias for bin dash, which is the Debian Onquest shell,
[00:08:47] which is also um much much faster than bash it's much lighter weight and that is the startup shell
[00:08:54] for for debian based systems um bash is of course a much heavier interactive shell that takes a lot
[00:09:01] of space and that's why it's not included in smaller devices and that's going to become an
[00:09:06] issue more and more so i'm not saying so please don't take don't take my agreement with this this
[00:09:11] policy here uh to mean that you should never use a shell besides a bash particularly for small
[00:09:17] things because for iot you're more and more you're going to have to because bash is you know unless
[00:09:23] you're extending bash i don't it's going to be interesting to see how that works uh with the
[00:09:27] whole gpl v3 thing because you're going to have you know you a lot of times you do need a shell
[00:09:31] of some kind on an iot device to be able to connect to it uh i think there's going to be a
[00:09:36] lot more remote procedure calls and stuff like that going on and it's going to be less likely
[00:09:40] to have a shell even on those kinds of systems as we go forward but that's really into the weeds
[00:09:45] there. And I don't, if you don't know what I mean, that's fine. So anyway, we'll go down to the bottom
[00:09:50] here. It says when to use shell. Shell should be used. And this is an interesting section and I
[00:09:55] largely agree with it. There's a couple of parts though that I might diverge. Shell should be the
[00:10:01] only use for small utilities and simple wrapper scripts. All right. Yes, I agree generally with
[00:10:07] that. It's not, it says, so I'm going to actually read these words. While shell scripting isn't a
[00:10:13] developmental language, a development language. It is used for writing various utility scripts
[00:10:18] throughout Google. This style is more of a recognition than it is rather a suggestion
[00:10:21] to use them. Some guidelines, if you're calling out other utilities and doing relatively little
[00:10:26] data manipulation, Shell is an acceptable choice for the task. Totally agree. Manipulation is the
[00:10:32] key there, not reading. So if you're reading and parsing data, that complicated data, say like
[00:10:38] JSON data, or even YAML data, or XML data,
[00:10:42] reading that data is much easier from the shell
[00:10:45] than manipulating it and rewriting it.
[00:10:47] If performance matters, use something other than shell,
[00:10:50] obviously, if you're writing a script
[00:10:53] that is more than 100 lines long,
[00:10:54] and this is where I kind of diverge,
[00:10:56] or that uses non-straightforward control flow logic,
[00:10:58] you should rewrite it in more structured language.
[00:11:01] Now, right now, what they're trying to say is,
[00:11:04] if you think that what you're doing,
[00:11:06] we said i'm saying don't make your hack too good uh which means that you think you're just making a
[00:11:12] hack and pretty soon you got 3 000 lines in a shell script and you're like and it's being deployed
[00:11:17] into production like where did this go wrong and you don't have a chance to pull back at that point
[00:11:22] you're already you know you're already committed and they're not going to give you you know like
[00:11:26] two months of runway to go rewrite this thing and go or ruby or go ruby python or um you know
[00:11:33] whatever other language rust even um you know it's about a type of content i agree i don't like
[00:11:38] the number and that's where i disagree i think mac uh how do you unit test your bash scripts i want
[00:11:43] to talk to you about that there's a thing called bat that exorcism introduced me to and we can talk
[00:11:47] about unit testing don't let me forget that viable before the end and i can introduce you to a tool
[00:11:51] for that um so uh but i did want to say so i'm gonna try to w something so i have like a script
[00:12:05] here that's 500 lines long right well obviously i disagree with that for a point but this this
[00:12:09] particular guideline does not cover uh something that i think is really important and i'll just
[00:12:17] show you what I mean by that. The modern idiom for dealing with complexity somewhat departs from
[00:12:28] the Unix philosophy of doing one thing well. There's a couple of tools that fall into that
[00:12:33] space. For example, Git. Git commit, Git push, Git this. It's not the only one, though. There
[00:12:39] there are a number of tools emerging that use the command subcommand approach. And so, and I
[00:12:48] actually am such a believer on this that I actually wrote a Go library called tab complete commander,
[00:12:53] a little plug for that, which allows you to set up your own tab completion in your own Go code or
[00:12:59] any code, frankly. But it embraces this idea of having a core tech, a core script, and then
[00:13:08] having multiple subroutine subcommands. So by that I mean this. When I type Twitch and I hit tab,
[00:13:14] I get all of the subcommands that are included within my kind of umbrella core command. And you
[00:13:21] saw that that file was 544 lines long. If I were to divide up any one of those particular subcommands
[00:13:29] into a shell script using the true, you know, hardcore strict Unix philosophy, I would be well
[00:13:35] within that limitation of 100 lines. But I think that this guideline from Google doesn't take into
[00:13:41] account the emerging nature of, yeah, there's a bunch of them. Wow, that's a great list. It doesn't
[00:13:49] take into account this emerging approach of having one umbrella command that kind of keeps a bunch
[00:13:56] of functional subcommands together to allow for tab completion and stuff. It's more of a context
[00:14:02] than anything else it's like under this context run these commands um if i were to break up all
[00:14:09] of those commands into separate um individual files and shell scripting i would i would go so
[00:14:14] far as to say as in from in my design view that would be that would be irresponsible that would
[00:14:19] be way too spread out uh it also makes it impossible for me to do this so i can give the
[00:14:26] studio audience a copy of that entire program and all of the sub commands that i may have added to
[00:14:31] it with one command. So there are modern reasons to keep everything in a file, even if it's a
[00:14:39] shell script. And that is one of them. You want to have kind of a portable way to contain all of
[00:14:46] your interactions with a particular, particularly in this case, for example, the client ID tokens
[00:14:54] and things like that. Those are all read and everything within all of those commands needs
[00:14:58] those things uh if i were to attempt that by making them on individual scripts i would have
[00:15:03] to be doing a lot of convoluted importing uh this is what's really killing python right now is
[00:15:08] there's still a heavy dependency on imported subdirect sub you know modules and things like
[00:15:13] that and so then what in order to distribute i just if i had written this in python and broken
[00:15:17] in all the color library out and everything uh in order to share it i'd either have to make a docker
[00:15:21] container uh or i'd have to you know make a python virtual environment and figure out a way to tar
[00:15:26] that and share that. Uh, or you can mail it as documentation as a doc. No, not a recommended
[00:15:32] Imperial can use use par. Uh, yeah. So there, there are, there are tools out there that allow
[00:15:38] you to combine. Uh, so you have this one thing. Um, uh, but I, I believe that a lot of those tools
[00:15:44] are, are not necessarily the first thing I would reach for. Uh, how's it going? Uh, because I would,
[00:15:50] I would, yeah, requirements, uh, TXT, virtual environment, condo for anyone. Yeah. It gets,
[00:15:55] It gets ugly. So I usually don't reach for those solutions until I have exhausted the possibilities with even a 500 lines script as long as I have, you know, kind of kept everything in there.
[00:16:12] And just to give you an idea what I mean by that, it's like, so this is a pretty fun little thing here.
[00:16:18] So this, I want to tell you, I completely happened on this last year on accident, this particular approach, because I was so tired of using a case statement.
[00:16:28] And so I'm assuming you have some bash knowledge at this point.
[00:16:31] Just forgive me if you don't.
[00:16:32] But this, imagine all of those commands as a case statement.
[00:16:36] It was a big, long, you know, drawn out case statement I didn't really need.
[00:16:40] And so what I did is I embedded a bunch of subcommands and scripts inside of my other command.
[00:16:47] And thanks to the magic of bash, which is not anywhere else, I was able to actually loop through this array.
[00:16:54] This is a completion going on here.
[00:16:56] And if the subcommand exists, now that this is not quoted, strictly speaking, I probably should quote that.
[00:17:06] I'll do that just to not get yelled at.
[00:17:07] But I know what all of the things are.
[00:17:09] I know that there's nothing that needs to be quoted there, so I can get away without that.
[00:17:12] So it doesn't support reflection, but in this case, it does support references, and that's what's going on here.
[00:17:21] So, and this actually should be, you know what, I'm going to try something here that I just read about.
[00:17:27] I'm going to try that instead.
[00:17:29] Okay, so that's actually the standard way to do it, and I have been, this is one of the reasons I like this guideline,
[00:17:37] because I have been on the fence and a couple of things that are hard to understand. We'll get to
[00:17:41] this might be long, but oh well. So let me just show you this. So what I did is I put all these
[00:17:46] commands in here and then I'm able to loop through the first argument. I loop through all
[00:17:52] the commands and then check them against the sub command, which was shifted off of the first
[00:17:56] argument to the overall command. And then I could actually execute that command as and then pass on
[00:18:04] the rest of the arguments uh so this is a this is a a cheap effective way to get around uh case now
[00:18:12] it does you know the more arguments you get the longer it takes uh you could assert bash is greater
[00:18:17] than four yes i have that actually i usually do an assertion viable that's a good idea yep i almost
[00:18:22] always do i don't think i have that in this one but i almost do an assert always always do an
[00:18:26] assertion one of the really great things about bash is that it does incrementally go through
[00:18:30] stuff so you can actually have bash five features uh that you skip when you based on detecting the
[00:18:38] type of of shell script it's at that point you're kind of like out of the scope of a shell script
[00:18:42] right you're trying but you've been having like a like something that detects at the beginning is
[00:18:46] really great and i regularly do that but um down here is the shell completion in case you want to
[00:18:51] know uh this is a very simple shell completion it's it's not um a bash completion and i'll cover
[00:18:57] of that in another video, but just know that all bad tab completion really is, is detecting a
[00:19:02] comp line variable. Uh, if it is set, that means that this script is being executed in tab completion
[00:19:08] mode, which means somebody hit tab instead of actually hitting enter and, you know, running it.
[00:19:13] Uh, and if they hit tab, that means comp line will be set and you can parse out the sub commands
[00:19:17] and get up. Uh, I've tried to do sub commands with get up. I, I get ops. I have, I, there's,
[00:19:23] I go back and forth the love-hate relationship with get ops I think that
[00:19:28] get ops is fine if you take a sub command and then shift off the one and
[00:19:32] then use get ops for the rest I I'm I go back and forth between that my in my
[00:19:39] perfect world their get ops wouldn't exist but I understand it's always going
[00:19:44] to exist it drives me crazy I had to write an entire wrapper for the GPG
[00:19:48] command uh when i was at nike uh when i was ibm sorry um and because why because the gpg command
[00:19:54] is so horribly complicated um and it was impossible for us to remember all the command options and
[00:20:00] everything and it was why it was largely because it was this monolithic application uh that had to
[00:20:07] be monolithic for security um thankfully i mean go has got open pgp libraries now and all kinds
[00:20:12] of stuff so you can bypass all of that. But I tell that story because that really just hit home
[00:20:18] the annoyance I have with GetUp. So there's no way a conversational UI is ever going to be able
[00:20:24] to survive a GetUp world. So on the one hand, you have the world going towards more conversational
[00:20:31] UIs with tab completion, which I really love. And then you have the old world of packing a lot
[00:20:39] of power and a small amount of space with get ops, um, sorts of sub options. And I, I go back and
[00:20:45] forth. So one second, I'll hate it. One second, I'll love it. Um, in my case, I don't have a lot
[00:20:50] of sub things. It's usually just an argument or so. Uh, if I were to integrate get ops with this
[00:20:54] though, uh, I would do it after the sub command gets shifted off. And then that would allow me
[00:20:59] to do the rest. Um, and I believe you can do that. I believe you can do that. I haven't tried
[00:21:04] that yet with get ops. I don't know if that first argument is going to get in prop, going to create
[00:21:07] a problem uh don't use it yet don't use conversational uis yeah uh and so yeah i i i would
[00:21:15] rather not uh build a dependency on get up into my bash code if i can help it um and so i generally
[00:21:21] avoid that that's just my approach uh just because i've seen them get out of control uh honestly if
[00:21:27] you're starting to add a bunch of get up to your shell script uh you know to me that's a that's a
[00:21:34] bigger danger sign than 500 lines in a, you know, monolithic command script, because that means I'm
[00:21:44] trying to do different things that should probably be in a configuration file or script of what I
[00:21:49] probably need to reach for a different language at that point. But I don't know, that's just,
[00:21:54] that's how I feel about that. So the thing I did want to show here, though, is that,
[00:21:58] so this is just, this is doing the completion. And so you can have that, let's get back to the
[00:22:03] it's a topic at hand. Uh, we're doing the, going through the shell review. Um, so, so that's why I
[00:22:10] disagree. Uh, uh, is more widely compatible than echo. Probably true. Uh, I don't mind though. Echo,
[00:22:17] echo is a hundred percent, uh, compatible across the board. Uh, and nothing I'm doing is a violation
[00:22:23] of, of echo. Echo has been around. It's positive compliant. Hmm. Uh, yeah. Well, that's because
[00:22:31] that yeah i would never did i use a backslash in an echo statement did you catch me doing that if i
[00:22:36] did that i'm making a mistake if you caught me using echo with a backslash in then you caught
[00:22:40] me making a mistake yep there we go so um yeah i would never i would never use backslash in an echo
[00:22:49] uh in a cross-platform script of any kind you must use get up with short and long options because
[00:22:55] uh structure and consistency well yeah um so yeah i i again i i tend to avoid get up
[00:23:02] i don't reach for get up unless i really have to and almost always if i'm reaching for get up
[00:23:07] uh um i'm you know i'm i don't need it i need i need a different kind of language right
[00:23:13] and that would be uh consistent with this uh here uh as the script grows avoid time racing and it's
[00:23:21] true you know it's also that whole sunk cost fallacy right it's like at some
[00:23:25] point you should just let it go and write it write it new I will say this
[00:23:30] though I can write so much faster and bash it's just it's crazy how much
[00:23:36] faster I can write and bash then go I've been writing a go for years at this
[00:23:40] point and and I'm just starting to write in rust and rust the the the writing
[00:23:45] time of rust is not going to be anywhere near bash you know pearl people back on
[00:23:50] it all the time, but if you use its context specific syntax, you can actually write things
[00:23:55] very quickly. It's just people can't read them as easily. Same problem with bash. So yeah.
[00:24:01] Well, accessing the complexity of your code. So those are some big domain specific languages. Yeah.
[00:24:07] How do you write a domain specific language and what do you write for that? I think Rust is going
[00:24:12] to be my primary candidate to go to for domain specific languages personally. My at you got
[00:24:18] filtered from chat uh oh did you at me sorry hmm uh yeah so dsls um are a thing and he teaches
[00:24:30] to make a cli script someday with short line arguments shifting etc uh yeah i would love to
[00:24:35] do that um uh that's uh we're there's a bunch of projects on this is kind of a side note uh i'm
[00:24:41] preparing a bash two things i'm preparing a bash boost that has a number of what i call mnemonic
[00:24:46] mini projects uh hello world greet uh waffles a bunch of other silly things that you'll remember
[00:24:52] that are focused on specific um content related to this kind of thing uh i stream every day i don't
[00:24:58] have my schedule up right now i apologize uh i stream every day from 11 a.m eastern time till
[00:25:04] till 2 p.m uh sometimes longer than that um but i'm doing you're basically i'm doing basically
[00:25:11] studio audience stuff during the during the day stuff that so right now you're going to be on a
[00:25:16] youtube video so thank you for asking um during the 11 to um to two o'clock time frame i'll be
[00:25:22] recording videos that will land on youtube within a day or so um okay and they are generally topical
[00:25:27] and they're related to the overall goal i have of capturing all this stuff so today's video again
[00:25:32] to get back to it is reviewing google shell scripting we have quite a bit to go so i don't
[00:25:35] know if i'm gonna be able to finish right at two i'll probably have to go quite a bit longer than
[00:25:39] that but you're welcome to stay with me so file extensions a bug with at in my
[00:25:46] irc script possibly possibly I have to go look we're not gonna get off rails on
[00:25:54] that my file extension and you saw me go off on the book and the other video so
[00:25:59] this this book I reviewed cybersecurity ops with bash from Paul Tronconi and
[00:26:05] carl uh albing phd you should never pay any money for it ever uh it's it's full of horrible shell
[00:26:12] code that'll cause you to learn to code shell in a way that's not anywhere near consistent with
[00:26:18] these style guidelines not to mention insecure uh and i i started out reviewing you can watch
[00:26:23] the video being very hopeful i was really excited and no so um executables should have no extension
[00:26:28] strongly preferred or a dot sh extension libraries must have a libraries must have a dot sh extension
[00:26:34] and should not be executable i can't tell you how much i agree with this statement um it so first of
[00:26:42] all if you add any export of stuff we're going to get all kinds of fights in the chat but anytime
[00:26:45] you add a suffix in unix uh you're causing troubles because you can't link things together
[00:26:51] in the unix philosophy through pipelines and stuff without having to type dot sh every time
[00:26:55] and it gets really annoying it gets really really annoying it's actually one of the things i blame
[00:27:01] windows for because windows forced people to add extensions because it couldn't read because the
[00:27:05] editors and everything were too stupid to read the shebang line at the beginning of the script to
[00:27:10] identify what interpreter was needed and so windows specifically caused people to start putting
[00:27:15] extensions there is a huge exception to that when you're writing a library when you're writing a
[00:27:21] library of any kind particularly a shell there is no shebang line nor should there be a shebang
[00:27:26] line in my opinion. When you're writing a library, it's meant to be sourced into something else. And
[00:27:32] that means you may be actually writing a library, a shell library that can be sourced into Zshell,
[00:27:38] Bash, you know, POSIX shell or whatever. And you shouldn't be forcing, in which case, by the way,
[00:27:44] that shebang line would be ignored. But the idea that there's a shebang line there and that you've
[00:27:49] set the library file to be executable are two conflicting messages when it has to be, no,
[00:27:56] this is meant to be included in another file.
[00:27:59] This is meant to be sourced.
[00:28:01] And in that case, an extension makes a world of difference.
[00:28:04] It's super good idea to do that.
[00:28:06] Number one, because it gives you the syntax highlighting.
[00:28:08] Number two, it says to you loud and clear,
[00:28:10] this is not a command, do not run me.
[00:28:14] All right.
[00:28:15] And so when people use .sh and make a thing executable,
[00:28:18] it really triggers me because that sends a mixed message.
[00:28:22] What are you?
[00:28:23] Are you a library or are you a command?
[00:28:25] Or are you trying to be both like Python does all the time?
[00:28:28] No, okay?
[00:28:30] So just don't put extensions.
[00:28:33] The other reason to not have an extension
[00:28:34] is you may want to swap out that thing.
[00:28:37] I don't know how many times I have changed languages.
[00:28:39] I've had, I think like for example,
[00:28:40] my tstamp command has been at least three different languages
[00:28:44] over the last 10, 15 years.
[00:28:46] You know, at one time it was a shell script
[00:28:48] and then it was a positive script
[00:28:49] and it was a Perl script and it was a Python script.
[00:28:50] And then it was a Golang compiled.
[00:28:53] I always was coming up with different ways
[00:28:54] try the silly things that i would do to try to make my entire scripts library you know my entire
[00:28:59] binary executable tree you know all the same language for some stupid reason uh and but the
[00:29:04] point is is that if i had changed suffixes every time i couldn't have done that right you can't
[00:29:08] swap it you don't care what it's written in that's immaterial that's the whole unix way
[00:29:14] allow yourself to benefit from the encapsulation of leaving off the suffixes okay so let's keep
[00:29:20] going it's not necessary to know what language it is and that's exactly what
[00:29:25] Google's making a point about yeah that's that's atrocious viable however
[00:29:34] for libraries it's important to know what language it is and sometimes we'll
[00:29:37] have different kind of libraries great syntax highlighting that nope nope nope
[00:29:42] you can't cite okay you cannot cite extensions you cannot cite suffixes for
[00:29:48] syntax highlighting because the only case that that's true is on windows and a non-unix system
[00:29:54] and if you're doing windows development for a unix system you have bigger problems
[00:29:58] okay so syntax highlighting is detected through the shebang line and if you don't have a shebang
[00:30:05] line you're not doing unix scripting all right so uh yeah lnd you can definitely sim link i've
[00:30:12] seen people do that, which is stupid, but you can do it. Uh, and yeah. So anyway, yeah. I mean,
[00:30:20] you guys are welcome to do all kinds of stupid things that, you know, gets you talking to on a
[00:30:25] team at Google. Uh, you can do whatever the dumb things you want. I don't care. I'm just telling
[00:30:31] you how people who've been doing this for a long time professionally do it and how Google agrees
[00:30:35] we should be doing it. Uh, only in Nick scripting, I was thinking overall, no, no, absolutely not.
[00:30:41] I do believe I said that. If you are coding on Windows, you have to have that stupid PY extension
[00:30:47] if you're doing Python. Oh my God, is that dumb? I hate it. It's enough to drive people to do only
[00:30:53] Linux scripting and coding just for that. Thank God WSL2 exists. You don't have to ever live in
[00:30:59] that world again. All right, let's keep going. Okay, so let's see. UID, SGID are forbidden on
[00:31:09] shell scripts no kidding in fact you can't even do set uid if you don't know what this is this is
[00:31:13] how you you provide elevated permissions set uid and set gid what they do is they allow a script
[00:31:18] when it runs to run as the owner of the script and not as the person executing the script uh so
[00:31:26] that's what that is it's actually not allowed in um in most shell systems uh there are a few
[00:31:33] exceptions to that pearl does some curious things uh it has a version of itself an interpreter that
[00:31:39] will allow it to to do this um but just don't do it it's a bad idea set your id in general unless
[00:31:45] you absolutely know what you're doing don't ever do it uh it can really give over the security of
[00:31:52] your of your hey guru tricks of your of your whole system all right so what else are we gonna do here
[00:31:59] um so we've got standard standard out and standard error uh little some stuff here
[00:32:06] um now i want to just make a note here that i'm gonna watch your eyes here for a second okay uh
[00:32:12] seriously watch your eyes people uh this is how this page is written and i'm i'm zoomed in so it's
[00:32:18] a little bit easier to read this is why i don't like syntax highlighting uh and i know it's again
[00:32:23] it's a counter uh it's not a culture opinion uh but i think syntax highlighting can seriously
[00:32:29] mess you up when you're trying to just focus on the code um and so i prefer to move away from that
[00:32:34] right here okay so here we go so this is this is just telling you to print out
[00:32:43] error messages okay we got it comments comments are they have a set way of
[00:32:51] doing comments which is cool so then we have they have globals listed in most
[00:32:59] companies will have something like this at the top I do think that's a good idea
[00:33:02] I don't do it but as much as I should but this is a good idea I usually put
[00:33:07] comments a little bit cleaner away I don't I don't necessarily have them all
[00:33:10] blocked out like this but there is an ESLint for bash that's why I found how I
[00:33:15] found this guys is I found one that I'll talk about later they use the function
[00:33:22] keyword which I strongly strongly disagree with that not only is it more
[00:33:28] typing and super annoying. And I guess I could see that somebody could make a case where it's
[00:33:33] easier to find. But first of all, most of them aren't even functions at all. They're subroutines
[00:33:40] or they're procedures. They are not functions. And I refuse to call them functions. They are not
[00:33:47] functions. A function takes in input and returns output. And in many of the earlier languages,
[00:33:52] Pascal and others had that. So what I would do instead here is I would have cleanup, space,
[00:33:59] and then parentheses, and then a space, and then that. And that is a much more standard syntax.
[00:34:05] It's also completely and totally supported by POSIX. The function keyword is not POSIX compliant,
[00:34:11] and we're not going to go into every single case where that's different. But if there's no reason
[00:34:15] to break POSIX compliance, why do it? And this certainly isn't one of those times. I'd strongly
[00:34:21] disagree with this directive from Google about putting the function keyword here. Later on,
[00:34:26] they don't do it as much. Anyway, so this does tell you what's going on here. Delete a file in
[00:34:31] a sophisticated manner. Okay. That's really dumb to do that actually. So anyway, implementation
[00:34:40] comments. Okay. They have a to-do comment. I thought this was a curious thing. They have a
[00:34:44] to-do comment and it says who did it to kind of find the person. That's kind of cool. I'm going to
[00:34:50] keep going down the web version of this just because this one caught me off guard. I won't,
[00:34:53] I won't lie. They have, they have set up a two space indentation limitation. And I want to tell
[00:35:01] you the last two days, I'll talk about this in the blog review. The last two days I've been
[00:35:06] struggling between four and two space indentation because I've been doing a lot more Rust and Rust
[00:35:11] uses the Python PEP guidelines for this kind of thing. It uses a standard two space indent.
[00:35:17] There's a lot of things about the Python PEP guidelines that really annoy me.
[00:35:20] For example, underscores.
[00:35:21] I hate underscores.
[00:35:23] I used to be a huge fan of underscores.
[00:35:25] And particularly in shell code, you will never find a command on the command line that has
[00:35:30] an underscore in it.
[00:35:31] And if you do, it's usually some one-off written by somebody who doesn't do it.
[00:35:34] If you have the need to break up a command on the shell into more than one or within
[00:35:42] the same amount of things, it's almost always got a dash in it, SSH or dash keygen.
[00:35:45] but even that becomes complicated because why because when you're telling somebody over the
[00:35:49] phone or something what to do you're like you need to ssh dash keygen well they think it's an
[00:35:53] argument so they do ssh space dash keygen and you're like they get confused so first of all
[00:35:58] don't do it if you don't have to pick names that are that don't have to be broken up if you possibly
[00:36:05] can do that um if you can't yeah hyphen keygen that kind of thing uh if if you yeah so that's
[00:36:12] that's that's a different thing uh i kind of got ahead of myself that is coming up uh but anyway so
[00:36:17] the two space indent thing i i wasn't expecting to find and i do agree with that i have been using
[00:36:22] that for a long time uh i just used to used to you know throw a lot of shade over at the javascript
[00:36:27] community for using two space indent and i now actually think that that's the way to go i i love
[00:36:33] it uh i went back to four spaces for the last um two days on some of my shell code and particularly
[00:36:40] a YAML code, which is whitespace dependent. Some people hate it, but when you're talking about
[00:36:45] YAML code in particular, you're counting on indentation to provide data structure format,
[00:36:52] which is one of the biggest complaints and pluses of YAML anyway. But as soon as it's four spaces,
[00:36:56] it gets really annoying. So I went back to two spaces and I'm going to stick with that. And then
[00:37:02] I actually added an on save. It's called a Vim pre-leave. There's a Vim pre-leave event and you
[00:37:09] can map formatting your entire file on every save, and then you don't care, then you don't
[00:37:15] care, right?
[00:37:15] Tab should never have been to know, always use four space.
[00:37:19] Well, yeah.
[00:37:20] So the problem is, again, I think you should use the style of the organization that you
[00:37:27] live in and work with, and if there does exist a style guideline for the language, you should
[00:37:31] use that second.
[00:37:32] So the style of the existing project, number one, is your first pick, the style that your
[00:37:38] organization has defined which google has done for its entire organization number two and number
[00:37:42] three the style that's used by the language um and and if the language defines the style go very
[00:37:48] clearly defines the style rust very very clearly defines the style rust fmt but i can write two
[00:37:54] spaces all i want in my tabs with rust fmt and when the file gets exited it gets formatted the
[00:37:59] way other rust people expect to see it same for go uh and i am shooting for that same sort of thing
[00:38:05] uh, for, uh, for shell scripting. And it turns out I found that, uh, in fact, it was while looking
[00:38:12] for that very thing, uh, that I found this style guide because there's a, there's a tool that's
[00:38:17] written in Go. Uh, I don't have it in front of me right now that you can actually set to use
[00:38:21] Google style guidelines and it will, it claims to format, I haven't tested yet, uh, but it claims
[00:38:25] to format your, your code after you, you know, in the same way GoFmt does, uh, or RustFmt does.
[00:38:31] Alright. Yeah, believe me, don't get me started with the underscores. Yeah, so using blank lines, using blank lines between blocks to improve readability. I agree with that. Let's see, line length and long strings. Maximum line length is 80 characters. No, just no. In fact, Linus Torvalds did a huge thing on this. I'll let you do the search. I'm not going to go find it for you right now.
[00:38:57] lennis torvalds made a big deal about not needing 80 characters anymore and he did it like within
[00:39:06] the last two weeks uh basically we work on large you know uh 16 by 9 almost everybody has a 16 by
[00:39:13] 9 terminal at this point we need to stop being i mean it doesn't hurt to try to maintain you know
[00:39:19] minimal line lengths and i do use 80 characters maximum which in my vim rc means that i have a
[00:39:24] maximum line wrap at 73 because I want to have room for my gutter. I want my gutter to work.
[00:39:31] Yep, there it is. There's the one. Thank you for that, guys. So I disagree with this line length
[00:39:38] consideration. I think it's a recommendation. Yeah, but if I keep the tab spaces of eight,
[00:39:43] yeah, me too. He's also really big into using tabs instead of other stuff too. So I mean,
[00:39:52] there's things that I don't agree with. If you need more than 80, then do blah, blah, blah. It
[00:39:55] says don't use a hear doc, which I completely agree with. There's no reason to ever use a hear
[00:39:59] doc like this. In fact, some people were saying to use hear docs as long comments, and I am going
[00:40:05] to strongly suggest you not do that. That invokes so much unnecessary headache on your code compared
[00:40:14] to just straight up comments that it's just stupid. Don't do it. Don't do it. Because as soon
[00:40:20] as you use a hear doc, even if you use like a single quoted version, you're invoking a bunch
[00:40:24] of extra parsing. That has to happen where if it was just a comment in line, it wouldn't even read
[00:40:28] it. Don't follow that. I just found one. I found this. This is a problem when you teach by giving
[00:40:35] challenges. You give challenges to people and say, hey, go figure it out. Like they're completing
[00:40:38] over the wire or some kind of thing like that and finding their own answers. And then they find all
[00:40:42] these crappy answers out there that teach them things like using hear documents for long comments
[00:40:47] in bash don't do that just don't do it please don't do it uh okay so uh any modern can you yeah
[00:40:54] whatever the visual width well we're not gonna we're not gonna fight about tabs versus spaces
[00:40:57] uh that's that's we can have our opinions on that and go our separate ways as long as we have i
[00:41:02] think we all can agree that we need every language needs an fmt tool uh because i've never once used
[00:41:08] a tab and go but every single line of go code that i've produced has all been published with tabs in
[00:41:15] Why?
[00:41:15] Because I use the GoFMT tool.
[00:41:17] I don't care.
[00:41:17] I don't care.
[00:41:19] I can write however I want.
[00:41:20] In fact, I regularly do that.
[00:41:21] I'll just put like one space of indentation and let the formatting take over.
[00:41:25] Super cool because then I don't even have to think about it.
[00:41:28] I can be sloppy in my writing because then I know, and I know you probably shouldn't
[00:41:31] be sloppy in your writing, but if I want to write stuff more quickly, I can save it and
[00:41:35] I know it's going to be formatted automatically for me.
[00:41:36] And I don't, I don't have to worry about it.
[00:41:39] Okay.
[00:41:39] Embedded new lines are okay too.
[00:41:42] So this is, this is the thing.
[00:41:44] Uh, I, I, it says do use here's here documents.
[00:41:48] If you're, if you legitimately need a here document, go for it.
[00:41:52] The reason I don't like here documents guys is that here documents that are, have indentation
[00:41:57] on them have to have a tab.
[00:42:00] They have to have a tab.
[00:42:01] And so what that does is it puts tabs in your text files.
[00:42:04] And that's why I'm a big anti here doc, uh, person if I can avoid them.
[00:42:08] Uh, because, because you, when I do here docs, I, you, and they have to be to the left
[00:42:13] justified. Otherwise, they're going to have big problems. There are ways to make them tab justify.
[00:42:18] You guys probably know it. It's a dash. And if you do that, it will chomp any tabs, any initial tabs
[00:42:24] up to the content. And if somebody knows differently than that, please let me know, because
[00:42:28] I would love to be able to change that to use spaces and to just eliminate all initial white
[00:42:34] space from a hear doc. Nine times out of 10, though, when I want a hear doc, I want like verbatim
[00:42:39] text. So yeah. Okay. Three space code indentation. Nope. I'm not going to be a guy for that. Pipes.
[00:42:47] Okay. So pipes continuing on a separate line. That's no problem there. This one really made
[00:42:51] me happy. This one about loops. Okay. So the one about loops. So it says here,
[00:42:56] did we have a ton of music or we went out of my music? Yes. I need my music back.
[00:43:04] Alright, so this one actually really made me happy because I have seen too many, like, stuffy textbooks put the do down on the separate line and put the then down on the separate line, including the stupid book I just reviewed.
[00:43:19] So I have never, ever liked that. I think it is visually distracting. When I see something indented, I want to see something indented. I want my nests to nest.
[00:43:32] I don't want to have two levels of nesting.
[00:43:35] This is why I hate K&R style where they put the separate curly bracket.
[00:43:41] I absolutely detest that style.
[00:43:44] And thank God there are other rational people in the world who also detest it the same way as I do.
[00:43:51] And, you know, exit affair.
[00:43:54] Oh, gosh, no.
[00:43:55] But so, yeah, that's very much a parolism.
[00:43:59] So anyway, this thing here, some people get really triggered by that.
[00:44:05] I love it.
[00:44:06] I love, love, love it.
[00:44:07] And I'm really glad Google agrees.
[00:44:08] Okay, so that's just the way of doing nesting.
[00:44:12] We'll get to keep going.
[00:44:13] Case statements.
[00:44:14] So case statements, indent alternatives by two spaces.
[00:44:17] I love this.
[00:44:18] It's so great.
[00:44:19] I mean, they nailed my exact style.
[00:44:20] This is exactly what I do.
[00:44:22] It looks like they would like my shell scripts at Google.
[00:44:24] I'm glad.
[00:44:25] A one-line alternative needs a space after the closing parentheses, blah, blah, blah.
[00:44:29] I always, almost always put these on their own line.
[00:44:32] I just think that makes it much more readable.
[00:44:34] Rarely, when you only have like one line of thing, I'll put that on the same line.
[00:44:38] But that's a big thing.
[00:44:40] Case statements are seriously important in shell scripting, particularly in the world
[00:44:46] of like, you know, from a macro command with sub commands.
[00:44:49] You know, not so much a monolith, but, you know, that kind of thing.
[00:44:56] Simple commands.
[00:44:58] Okay, SimpleCast may put on the same line.
[00:45:00] So this is what I was talking about,
[00:45:02] where they put them on the same line with this here.
[00:45:04] Let's see.
[00:45:08] I hate people that reverse order comparisons like,
[00:45:10] oh yeah, a lot of people don't like that.
[00:45:12] That's a seriously big pet peeve for most people, Mac.
[00:45:20] I've learned, I used to like doing it,
[00:45:23] but I've changed my ways.
[00:45:25] I would rather put what's being checked first all the time, short circuit kind of idea.
[00:45:31] Yeah, yeah, it isn't how your brain thinks.
[00:45:35] I completely agree.
[00:45:35] Yeah, too pearlish.
[00:45:37] It is very pearlish.
[00:45:38] I won't lie.
[00:45:38] It is very pearlish.
[00:45:39] And it doesn't make any sense, right?
[00:45:41] It's like exit.
[00:45:42] Okay, when?
[00:45:42] Oh, when you're doing this.
[00:45:44] It doesn't make any sense, right?
[00:45:45] Logically, it doesn't make any sense to process that way.
[00:45:47] So, yeah, I agree with you on that.
[00:45:49] Yes, yes, I totally agree.
[00:45:53] Everybody's triggered by that.
[00:45:55] Well, we all agree. Keep the L value on the L value side. Keep the logic on the left, right?
[00:46:01] Unless you're, you know what? Have you ever wondered, I mean, this is kind of a side note,
[00:46:04] but have you ever wondered what it's like to be, to think like a Chinese person or somebody who
[00:46:11] reads right to left? I mean, that is seriously interesting to me because they're being forced
[00:46:18] to think about things in the opposite way. Now, they already have to do that because they're,
[00:46:23] you know, learning English to write code.
[00:46:25] Uh, yeah.
[00:46:26] Uh, PowerShell commands, uh, to do if, do if, uh, which is why, yeah.
[00:46:32] Huh.
[00:46:32] And never, ever rust.
[00:46:34] MacGyver's got that on a macro.
[00:46:36] See, I, I, he loves slamming my rust.
[00:46:41] Hebrews are reading from right to left too.
[00:46:43] See, yeah.
[00:46:43] So there's a lot of them doing it, which is, which I just find interesting how they live
[00:46:48] in a world where you know english has been pretty much the deciding language for all of this stuff
[00:46:54] uh as to me is when learning arabic is the numbers are a little indian oh interesting okay well let's
[00:47:00] keep going so here we go for most we have the we have the get ops simple commands we did this
[00:47:05] already variable expansion now this is this is something else that i've been called on on the
[00:47:10] stream and i'm going to change my ways uh i'm going to tell you right now um so they make a very
[00:47:16] good case that putting curly brackets around your variable all the time is a good idea.
[00:47:23] And I actually looked at some of my code the other day that didn't do this,
[00:47:27] and it was just a bunch of dollar signs kind of blah all over the place. And
[00:47:32] so there's kind of a cognitive switching that happens when you have all of your variables have
[00:47:41] curlies or in this situation where you have some of them have curlies and some of them don't
[00:47:46] and so i actually want to improve the the you know being able to you know scan quickly my code by
[00:47:53] having all of my variables uh be that way and another reason i want to do that is because i
[00:47:58] want to be able to search through my code using vi search command and say i want to find curly
[00:48:03] var name curly and i absolutely know that i will never find a bit of of of code that has that i
[00:48:11] certainly can't search for dollar it gets in the way anyway because dollar is you know it's often
[00:48:15] used to uh to indicate the end of line and stuff like that in a search but my point being is that
[00:48:21] i really like the the consistency of having uh curly brackets around every single variable i use
[00:48:28] accept these special variables uh which you know are always going to be reliably able to find
[00:48:35] um so so yeah so variables uh so this is this is something that i'm going to start doing a lot more
[00:48:41] uh i wasn't as strict with myself on this particular point but i i agree with it i think
[00:48:45] they make a lot of good good cases here strong recommendation guidelines not mandatory regulation
[00:48:50] nonetheless the fact that is a recommendation not mandatory doesn't mean it shouldn't be take
[00:48:54] lightly they are listed in order of precedence so um there's probably going to be a lot of
[00:48:59] disagreement in this particular point uh so the first thing they say is if it is a regular if it
[00:49:05] if it's a special variable that includes all the argument expansions uh or any of these special
[00:49:10] variables go for it just use dollar we're all good uh and that's fine because if you see a dollar
[00:49:15] you should probably you know immediately want to see the next thing after that but if you see a
[00:49:20] dollar with a curly right after it, you can almost grep-v that out of your mind and say,
[00:49:24] oh, no, that's a variable. Here comes a variable or some sort of parameter expansion. And I love
[00:49:30] that. I love that idea that I can reliably find any variable in my script anywhere by searching
[00:49:37] for dollar curly. And so I'm going to start practicing this. This is something you can even
[00:49:45] do in POSIX if you wanted to. It's not very common in the shell scripting I did for IBM. It was not
[00:49:50] common to encounter that. People would just use variable names. But then again, in POSIX,
[00:49:54] everything's a global anyway, so it's always all caps, and those are a lot much easier to find.
[00:49:58] So anyway, I'm a fan of this, and I plan to use that. I don't think this is a good situation to
[00:50:06] ever be in. Uh, uh, yeah. So, um, so this here is, um, here, here, here we have sort of, you know,
[00:50:18] a, a situation that I don't think I would ever want to see, uh, nine times out of 10,
[00:50:25] if I am going to do something with the arguments, the special variables, you know, for arguments,
[00:50:29] uh, I almost always put those into another variable, usually because I'm doing some sort
[00:50:36] parameter expansion to ensure a default value uh or something else like that or i'm shifting it off
[00:50:41] so i i don't i'm i follow a practice at least i try to of not of like using variables for things
[00:50:50] first of all i use functions for almost everything uh you know uh we call them functions because they
[00:50:55] call them functions they're actually subroutines but whatever and so we put these things there
[00:50:59] uh so that's a very uncommon case and the reason i also don't want to do that is because this would
[00:51:04] be like the one exception to being able to search for dollar left curly and always find every
[00:51:10] variable i think it's really cool about that as if you think about it you can search for dollar
[00:51:13] left curly and you can like you can like end your way through your whole script uh finding every
[00:51:19] single variable that's ever been defined in there and that's pretty damn awesome um so and i don't
[00:51:24] want to mess that up by having a few one two and three you know argument perimeter positional
[00:51:28] parameters or whatever uh you know popping up uh where i would have otherwise expected a variable
[00:51:34] to be uh plus it doesn't give me any information about it so if i'm screaming through the file and
[00:51:38] i'm in an ending it's like dollar one which what is that see another reason to spend a little bit
[00:51:42] of extra time to declare a variable and associate it with a name so when i'm looking at that i can
[00:51:47] i can cue off the name and then just keep going all right so next peripherally style for other
[00:51:52] variables um echo path equals path path equals pwd um a preferred style for other variables uh
[00:52:00] we got that okay so and this is the thing they do make a thing about underscores and the variables uh
[00:52:05] i never ever put underscores the only time i ever use underscores in a variable name
[00:52:11] is if a yeah hey uh the only time is if it's a global and it has to uh in which case it seems to
[00:52:18] to make more sense uh if it's a if it's a small or a localized variable i almost never ever i find
[00:52:24] something to name it that doesn't have to have a space in the middle uh just because it's just so
[00:52:29] annoying to have to go through that uh i do not use camel case for shell scripts but i would not
[00:52:33] be opposed to it uh personally that's me personally i am a fan i didn't always i wasn't i was when i
[00:52:40] was a pro programmer and even i ended the python days i was i was big into underscores and then
[00:52:45] And then after working for years with Perl and Python with underscores and and occasionally having terminals really screw up and not show the underscores, not having to be able to read it.
[00:52:54] Plus, I got older. I've come to hate underscores. I've come to really hate them.
[00:53:00] They're so hard to see. Dashes or hyphens are so much easier to see.
[00:53:05] I wish to high heaven somebody. It's funny. You guys know NIM? N-I-M? Do you know the language NIM? Anybody here done any NIM programming?
[00:53:15] i haven't tried i haven't tried any nim programming at all but in nim it doesn't matter
[00:53:22] yeah i'll kid you not in nim you can put any any kind of in of separator that you want
[00:53:28] in nim you can use underscore dash or remove the whole thing because what it does is it removes all
[00:53:35] those things you can even use camel case and it will crunch the whole thing down into the exact
[00:53:40] same symbol which is a little scary because i mean when i saw the flexibility of that i was like
[00:53:46] oh my god that is like so confusing uh so yeah uh dash confusing to a minus operator i agree
[00:53:53] i agree uh you know viable i agree with you i i i agree i don't like it but i agree with it um
[00:54:02] however if it's a command uh i'm generally going to use the dash instead um because that's there's
[00:54:09] already a precedent for that. There's more of a precedent for using dash as command names on the
[00:54:14] command line than there is to use an underscore as a command on the command line. Underscore as a
[00:54:20] function is pretty common. And as a symbol, as a variable name, that's pretty common all over the
[00:54:25] world in all the languages. It's extremely unlikely to have an underscore in a command
[00:54:31] on the Linux command line. So if I have to split something up, I'm generally going to put a dash
[00:54:37] like SSH-KeyGen does and all the rest.
[00:54:41] However, I even think those are bad.
[00:54:42] I would rather come up with a name
[00:54:44] that is short and sweet and easy to type
[00:54:47] that doesn't have anything like that in there.
[00:54:49] That's just me.
[00:54:51] All right, dash is common in list language
[00:54:53] where there is no dash operator.
[00:54:54] Right, right.
[00:54:55] And I'm more of a kebab case kind of guy.
[00:54:59] Yeah, and I really love actually in YAML,
[00:55:02] you guys are going to shoot me,
[00:55:03] but I really love that YAML lets you use dashes
[00:55:06] uh, or even white space in your keys. Um, and I love that, uh, because I can use dashes when I
[00:55:13] really need them. Uh, and I absolutely hate JSON with underscores in it. I hate it. I hate it
[00:55:19] because I can't read it. It just goes all together. Uh, anyway, so, uh, I mean, I think a lot of
[00:55:25] things are really weird and wacky. For example, Go has convinced me after looking at it for so
[00:55:30] long, Go has convinced me to use uppercase initial caps, uh, on many more things than I
[00:55:35] would have done before and i'm really happy that i have it's made it much more human readable uh so
[00:55:41] yeah it's not an operation it's just another function right uh for classes um i talk about
[00:55:47] well i don't i don't write classes at all anymore a little bit in javascript here and there but
[00:55:53] anyway so uh here we go so dollar dollar uh unquoted bars for single letter special characters
[00:56:00] okay we're gonna get through this we're doing pretty good time i didn't expect this to be a
[00:56:04] fast thing but then i won't have to go over it lots of times uh using using braces in a var is
[00:56:10] not a form of quoting so this is important to to note um when you do the braces it does not quote
[00:56:15] you you still need to double quote and that's a lot of typing but you know whatever you don't need
[00:56:20] to do that if you're writing like a wicked awesome one-liner you're going to hack somebody with
[00:56:24] but if you're you know if you're writing code that's going to exist you're going to have to
[00:56:27] read might as well always quote strings containing variable names this is so so important i'm going
[00:56:32] of spend a little bit longer time on this because so many beginning shell programmers screw this up
[00:56:37] uh to great you know effect uh it's very dangerous to screw this up uh uh so uh always quoting always
[00:56:48] quoting strength containing variables command substitutions uh here listen to this any string
[00:56:54] with variables command substitutions spaces of shell meta characters uh and less carefully
[00:57:00] unquoted expansion is required, or it's a shell internal integer. Okay, we're going to talk about
[00:57:07] that. So if it's a number, fine. If it's anything else, and you'll see me actually over quoting a
[00:57:13] lot of times and having to back out my quotes because I've over quoted. So like, for example,
[00:57:17] if you quote during the assignment to a variable, and then you call that variable on the command
[00:57:22] line later, you don't need to quote it again. And I did all the time. And it's like, I don't know
[00:57:27] what this is and it's trying to look for a command that has a quote in it because i over quote it uh
[00:57:32] you know if you've done initial scripting you probably know what i'm talking about um so i'm
[00:57:37] not uh it's not fully functional but not not class-based object-oriented programming ever
[00:57:43] again uh for reasons that jim coplin explains very well much better than me another video for
[00:57:49] that all right so you use arrays for safe quoting of lists of elements and i love this uh this is
[00:57:56] not something I was doing on purpose, but I love to see this spelled out. And so I want to kind of
[00:58:02] think about this a bit. Using arrays for safe quoting of lists of elements, especially command
[00:58:07] line flags. See arrays below. And there's an example of this below. So basically, he's suggesting
[00:58:12] use arrays more. And I don't think we use arrays nearly as much as we could be using them in Shell.
[00:58:19] And now that we have associative arrays in Bash 4 Plus, that's even a better reason to do that.
[00:58:25] Optionally quote shell internal read-only special variables that are defined to be integers.
[00:58:30] So these guys, Manabash, prefer quoting of named integer variables, PPID.
[00:58:37] So this is actually something I do a lot.
[00:58:40] There's a couple times when you can look up the variable through its long name that's readable or its crazy name, right?
[00:58:50] Actually, it's this one.
[00:58:51] That's the return value.
[00:58:53] And then, you know, so use the one that you can read.
[00:58:55] That's like, that's a no-brainer.
[00:58:57] I prefer quoting strings that are words as opposed to command options, path names.
[00:59:02] Never quote literal integers, which I've done on accident, writing scripts.
[00:59:09] Yes, Haskell is really great for that kind of thing.
[00:59:12] But again, don't use suffixes, right?
[00:59:15] Because you can't switch back and forth.
[00:59:16] Be aware of the quoting rules for pattern matches.
[00:59:19] This is so important, and we're going to come back to this later.
[00:59:23] um use this and you just saw me change something in my twitch script um use this is the one to this
[00:59:30] day i've been coding shell for how many years 15 years i always get this screwed up always i always
[00:59:37] have to look it up uh i'm like what is the difference between dollar star and dollar and
[00:59:43] well even if you can't get your head around the difference uh this guideline is all you need to
[00:59:49] remember use quotes around dollar ampersand unless unless you have one of the exceptional cases where
[00:59:58] you should use dollar star and one of those cases is when you want to slam all the arguments together
[01:00:03] as a single string and let me give you an example of that so every time i search uh what are
[01:00:09] positional parameters in bash okay so that's i'm trying to search for all of that right those are
[01:00:16] all individual arguments. Uh, but I use a dollar star on this because I slam them all together and
[01:00:21] turn them into a single string. All right. And so when it does a search, you'll see this search
[01:00:28] thing. What are the positional parameters? And it puts a parentheses in there. So that's one of the
[01:00:32] very few cases where you would use a dollar star. Uh, so one of the great things I like about this
[01:00:38] little guideline is that it actually says, just use this. Anytime you think you want to, so say
[01:00:45] just shift it off a variable and you want to call a sub command which is a very common thing to do
[01:00:50] in this new sort of you know macro command world that i told you about with the twitch earlier um
[01:00:55] do it like this just if you want to pass all the leftover arguments do it like that and you're safe
[01:01:01] uh and that will that will properly white space quote them and everything uh if for some reason
[01:01:07] you want to smash all those arguments together and make them into a string and then pass
[01:01:10] that on then you would use this and in fact you'd put quotes around it you put double quotes around
[01:01:16] that and when you do that then the whole thing goes off exactly as as expected um uh so yeah
[01:01:23] uh single quotes and there's lots of stuff in my code base that doesn't do that right now so don't
[01:01:29] use that as a basis if you see it uh you just know that that's what i'm changing it to okay we're
[01:01:34] about halfway through i'm going to screw through this for some of this um so here's some here's
[01:01:39] one that I have not been doing and I'm now going to start doing when I use a command substitution
[01:01:47] music when I use a command substitution I generally do not quote it I just have it
[01:01:58] and I can see the reasons for doing that so I need to start doing that and you've got to start
[01:02:07] quoting out any command substitution so that's part of their of their reason and that's a good
[01:02:12] reason to do that because that that helps avoid any kind of shell expansion you might be expecting
[01:02:16] uh it's just as safe as you know commenting out uh sorry quoting quoting a variable as well
[01:02:23] so here's a regular variable uh that we already know we have to do right if you don't do that by
[01:02:27] the way what happens anybody anybody ever try to echo something without quotes around it
[01:02:34] what happens anybody know what what happens if you try to try to echo a
[01:02:40] content of a variable that has line returns in it without quotes
[01:02:44] we lost everybody right this is boring so let me show you
[01:02:54] i'm still gonna make the video anyway so don't worry people you're watching in the studio audience
[01:03:01] no it doesn't watch so all right i'm gonna show you real quick oh or you just don't know okay that's
[01:03:07] fair so what am i doing all right so check this out this is a real big deal so we're gonna say
[01:03:16] name equals uh i don't know mr rob uh moorstein now i've been totally doxxed
[01:03:29] uh now watch this though so echo name
[01:03:34] actually that's a bad idea let's use printf well that's not gonna work either um
[01:03:45] Hmm. Trying to think of an example I can give you. That's not a good one.
[01:03:48] Anyway, so if you put quotes around it, well, all right. So we have to escape it first of all.
[01:03:55] All right. So there we go. But if I take the quotes off, nope, still works. I can't find an
[01:04:00] example. I've just failed on stream. Let me just trust me on this one. Someone find me a good
[01:04:06] example. This is what I'm talking about. So there are many, many cases where if you do not put quotes
[01:04:13] around it it will actually so watch some something nice um it will not it will put everything on the
[01:04:25] same it won't put a space between them i'm trying to figure out a case where where that's been a
[01:04:30] thing i cannot tell you how many times i've been burned by this uh so let me just tell you the
[01:04:34] situation i've been burned by maybe i can find it again um so you just go to echo just like
[01:04:40] something casual and there's a variable in it um and that's not a good example of that i guess
[01:04:48] you know why that's not an example okay so let's do that all right let me try this here we go
[01:04:53] all right all right you're not gonna get this part but i'm just gonna
[01:05:03] let's see there we go that's what i'm talking about you see that i found it i found out how to
[01:05:11] do it because the escaping was getting in the way so sometimes when you have a literal like an actual
[01:05:18] line return not an escape literature and you get this all the time with color uh or escape sequences
[01:05:23] or something like that you see what it did it printed just fine but watch watch this one now
[01:05:31] see that all right so uh that is what i'm talking about i'm glad i was able to do that
[01:05:39] by the way this is uh one of the coolest things about bash i will tell you i love this uh if you
[01:05:46] do dollar single quotes it automatically escapes the content and gives you the actual value so
[01:05:54] the thing that goes into name doesn't have backslash n in it it has an actual line return binary you
[01:06:01] know bit string um and that's not cool so so what i'm trying to tell you is and this is actually one
[01:06:09] of the cases somebody was i think bible was saying the difference between echo and printf uh because
[01:06:14] watch if you this without this the quotes like i just did printf will do the right thing every time
[01:06:19] So, well, print effort also requires, I'm pretty sure.
[01:06:22] I don't know, maybe I'm lying.
[01:06:23] That's interesting.
[01:06:26] It only printed the first one.
[01:06:28] Actually, it just forces you to be more explicit.
[01:06:34] It's really nothing.
[01:06:35] Yeah, that's interesting, too.
[01:06:39] That was very interesting.
[01:06:42] Why did that put them all together?
[01:06:49] hmm i know i mean this is fun i'm just screwing around now oh that's not a thing um interesting
[01:06:58] i don't use print it very much i use it in other languages that actually have more escapes than
[01:07:07] this so that's what's going on uh this actually looks kind of scary to me oh that was a that was
[01:07:16] a revelation that was a did you see what just happened yeah uh you guys got it you guys i
[01:07:23] caught up i didn't quite get the hint just now nothing like thor's lost kitten just showed me
[01:07:28] hmm something sorry yes yes it's true vera so that's curious so yeah so god people make sure
[01:07:44] you quote them variables quote them variables quote them variables uh because it's not the same
[01:07:51] it's not the same you know what it did it like it like it it expanded everything in the name
[01:07:59] into individual that is crazy that means it expanded everything into the name into an
[01:08:04] individual argument holy cow watch this if i actually do dollar one
[01:08:10] mr bell style rubble style what the heck is that that was kind of weird rubble style
[01:08:23] i don't i don't even know what that did in the print string i don't think so i don't think so
[01:08:29] let's try it oh you might have it you've got it you've got it that is that is that I've got to
[01:08:40] remember that I'm gonna take a screenshot that is a great uh I've been trying to get a way to
[01:08:45] demonstrate the difference between quoting and non-quoting and I just accidentally fell upon
[01:08:51] the greatest way to showing that to show that so so check this out so all right so let's do all
[01:08:58] three cases again because I'm going to actually video this. All right. So first of all, we're
[01:09:05] going to assign a name and we're going to assign a name. All right. So and we're doing it this way
[01:09:14] because we want to make sure to put the backslash in and convert that we're using this syntax with
[01:09:18] the dollar because that forces the escape to be resolved and be replaced with an actual line
[01:09:24] return not the you know escape sequence showing a line return. So when we do that now we have a
[01:09:30] variable name and so then how do you print that out right? Well the first thing you might do is
[01:09:37] echo name dollar name and that's like that's not what I have right? So this is the first example
[01:09:46] of what went wrong and what actually went wrong is that you are sending mr rob millstein to echo
[01:09:59] as arguments one two and three and so echo is resolving this if they were all individual
[01:10:04] arguments rather than one thing so what it's doing is this dollar name is not going in as a single
[01:10:11] argument it's being expanded into three arguments into the echo command i'm going to prove it right
[01:10:16] now. So if I use printf, right? Printf specifically calls out each item as a thing, right? And we can
[01:10:27] even put it, you know, like a dash in here and then a dash in here. And you'll know that this
[01:10:33] printf, everybody knows printf, printf would not work unless this has three arguments. Well, this
[01:10:37] is going to work just fine because why because name is not a single argument it's been expanded
[01:10:46] by white space splitting into three arguments mr rob and nullstein so the moral of the story is
[01:10:54] quote your variables because you don't know what it's going to do in fact i bet you i could even
[01:11:01] make it do some other command in there if i really wanted to uh i don't know but it's definitely not
[01:11:07] what you're expecting. You're expecting name to be one big long string and the shell expansion
[01:11:13] is causing it to be three individual arguments. So what we have to do here, if I want to do this
[01:11:19] right, is I have to quote name. And when I quote name, you'll see that it's sending the whole thing
[01:11:27] as a single string and then the other two are empty. So that's what it's doing. So make sure
[01:11:33] I'm going to clip that. That is super important that you understand that. So make sure you quote
[01:11:39] your variables. That is the moral of the story of this Google segment as well. Quote your variables
[01:11:44] and that's why otherwise you'll get that kind of danger. Anyway, so let's keep going.
[01:11:51] Use arrays with quoted expansion for lists. We talked about using arrays. The declare dash a
[01:12:00] says make flags into an array and then this is the uh erase syntax it could have done this on
[01:12:04] the same line uh did i say dollar name sorry about that um um wait what are you talking about
[01:12:15] i wonder oh hey i wonder guys i wonder if i have one one more thing to try let's try this one
[01:12:26] nope still still a problem so that still needs to be quoted and they were making the point about
[01:12:31] that earlier so okay good to know anyway so here we have read only five this is a new this is a new
[01:12:38] uh keyword that i frankly i think i may have seen but i didn't really deeply internalize it
[01:12:43] uh and i'm as of today i'm going to use it a lot and we're going to talk about it a little bit later
[01:12:47] uh read only is a synonym for declare dash r which means make me a read only thing a constant
[01:12:56] and unfortunately you can change it later but you know you can still do it like this as long as you
[01:13:01] have the read-only in front uh uh no idea dude stupac if you can please recreate that please let
[01:13:09] me know because that would be a significant difference between z shell and bash i mean like
[01:13:14] substantial difference in syntax uh what are you talking about your line prints the line return
[01:13:19] stupac can you please make absolutely sure you have these these lines exactly the same i have a
[01:13:25] feeling that this is not supported by zshell yeah so uh guys how about this can you can you even do
[01:13:34] this one i don't i don't think that's a zshell supported uh syntax um so i have a feeling that
[01:13:42] the the parameter expansion and stuff um i have i have a feeling that the the parameter expansion
[01:13:48] is the same but i think the thing that's tripping you up is you don't have this syntax right here
[01:13:53] uh and it works fine for me okay yeah i'd appreciate you guys reporting if you actually
[01:13:59] do find if you could if there's anybody out there who wants to take the time to like fire up a bash
[01:14:04] a shell and then fire up a z shell and compare the two side by side exactly which i will do if you
[01:14:10] don't uh let me know because it'd be one of the many things that i'll document that are different
[01:14:14] between bash and z shell not to say that one's better than the other but there are some pretty
[01:14:19] substantial differences that need to be called out before you go down the z-shell path what is
[01:14:24] this that is already here i ordered this green screen yesterday i know two days ago i ordered
[01:14:33] this green screen two days ago does it work two it's already here must be one of those things
[01:14:40] lots of people order uh z-shell prints the line return really bash does not oh
[01:14:45] guys at least we know you know now we know we know the difference right so you know i keep
[01:14:56] harping on this every every okay so no one thing by itself is really triggering uh about z shell
[01:15:05] i mean there's a lot of things that trigger me but you know not exporting functions is the biggest
[01:15:10] one that triggers me but really what's happening to me with z shell lately is all of these little
[01:15:14] tiny inconsistency somebody was telling me it does floating point math when bash only does uh
[01:15:19] you know integer division and and all of a sudden you know floor division that kind of thing
[01:15:24] those all these tiny little differences are starting to add up uh in a way that that scares
[01:15:31] me a little bit um uh descriptions you show that like anyway well i don't know guys uh but it's
[01:15:38] so that i i it concerns me it concerns me that people are that are they're starting to get
[01:15:45] subtly um you know here's another one that doesn't work on z shell since we're talking about it
[01:15:49] try this somebody actually did this something all right so somebody was told by a youtuber
[01:15:56] i'll show go on unnamed um uh that you could just uh whoops sorry so i could just uh do uh this
[01:16:07] instead of cat temp food okay uh somebody somebody in our discord who was stressed
[01:16:15] uh told me that they were told on a youtube channel that that is that works just fine everywhere
[01:16:20] it obviously doesn't it only works on bash this was the first and probably the i mean i've talked
[01:16:25] about it a lot on the stream and i apologize i keep harping on this one thing but it was an
[01:16:29] example of where a disconnect between z shell and bash is is is serving it's kind of turning out to
[01:16:36] be a disservice to all those they're trying to learn because they're being told things and that
[01:16:40] work everywhere and then they're finding out they don't work in the environment that they're being
[01:16:44] paid to use which is almost always going to be bash and so that is triggering me more than
[01:16:51] anything uh right so so um i just you know i i just think it's a lot of cognitive overhead for
[01:17:01] beginner to pick up bash because they like power line and then find out over time that that the
[01:17:08] stuff that they they learn doesn't work when they go into the scripting arena um if it's possible
[01:17:13] to separate the two that's fine i guess anyway just be careful about that let's go back into
[01:17:18] the z shell thing um bash thing the bash google shell all right so uh we're gonna go some of the
[01:17:25] stuff we're gonna have to go over pretty quickly i don't want this to get pretty long i'm running
[01:17:29] out of time uh so it's okay it says here it's okay to not quote internal string variables uh
[01:17:35] integer variables um and okay so i mean that's obviously a thing we're going to talk about the
[01:17:40] use of double parentheses in a bit uh this is something else that i'm going to start doing a
[01:17:44] lot more uh that i did not do uh before so echo ppid equals ppid right okay uh so this is never
[01:17:52] quote literal strings this makes little integers this is obvious uh when you do that you turn your
[01:17:57] number into a, into a, a string essentially. Uh, so don't do that. Uh, this says, uh, quote
[01:18:04] command substitutions. So doing that for sure. Uh, read only, uh, prefer quoting words, not
[01:18:10] compulsory. Uh, I, I think this is probably good practice. Uh, I don't do it, but it's definitely
[01:18:17] worth doing. Um, process IDs need to be double quoted. Of course, uh, uh, always, always, always
[01:18:24] quote your echo output uh it's a super big reason for that like we just talk print print us actually
[01:18:30] print any quote quote any output of any kind um so uh here we go some graphs here some examples
[01:18:39] uh this is some shell expansion going on there all right what else uh what is this uh we're
[01:18:48] passing in arguments this talks about using this one every time this is uh quite a quite an
[01:18:54] an expand explanation, uh, of, of why you would do that. And I'm gonna let you read about that,
[01:18:59] but we already talked about it. Just, if you don't need to understand the difference between,
[01:19:03] uh, dollar ampersand and dollar star, uh, just, Hey, hi guys, how's it going Raiders? Uh, just
[01:19:10] remember right now showing up. That's fine. Hey Ash, I'm sorry, buddy. I don't have it showing.
[01:19:14] So I'm still going through this YouTube. Welcome. You're on YouTube. You're going to be on my video.
[01:19:18] Uh, we're going through the rest of the shell, um, uh, the shell scripting guide from Google,
[01:19:23] which I encourage you guys to go read on your own. It's really great. Uh, here's the, uh,
[01:19:28] here's the URL for all y'all if you want it. So you can go read it on your own. We're about
[01:19:33] halfway down. Uh, but, uh, and then we'll be going down. All right. So the, the shell check
[01:19:40] project. Okay. So, so I, this finding, you know, doing my own research or reading about this,
[01:19:46] this one thing made it all worth it this one thing so i have never heard of the shell check project
[01:19:53] uh y'all i just y'all y'all hi from spain so i found this project out and i am going to do this
[01:20:02] on everything so all of you guys have been asking about linting and formatting your shell scripts
[01:20:06] put your ears on that's what this is about so uh the shell check project which i just had to do an
[01:20:12] install a sudo apt install in my case i'm on a debian system uh i did not know about shell check
[01:20:17] so i actually ran shell check and my disastrously bad uh twitch uh script which i've been as you
[01:20:24] guys know been hacking on for just like as fast as i can to make a new thing work uh and if you
[01:20:31] guys want actually let me give you a copy of my twitch script that'd be more uh so here is the
[01:20:36] twitch scripts you can look at yourself if you want and see all the things i did wrong um but uh
[01:20:42] so here shell check shell check and then i i'm just doing a witch see now if i was doing this
[01:20:49] properly i would be i'm supposed to be doing this right um which twitch which you know what i might
[01:20:56] start doing but you don't really need it so here's like all of the problems there's like so many
[01:21:02] problems i'm so embarrassed also my less doesn't do color which needs to be fixed uh and you better
[01:21:09] escape yeah you saw me you know what though if you're right if you're coding quickly right
[01:21:16] so yeah so i i escaped it right yeah you know i don't do that normally but um in fact i probably
[01:21:24] you know what just a second i think my vic oh wait type vic yep i'm not look at that i'm not even
[01:21:34] i'm not even following the convention in this in this script right here so i'm actually gonna go
[01:21:38] fix that right now so yep and you know it's good good good test here so i'm going into my dot files
[01:21:46] i'm gonna go into my scripts i'm gonna i'm gonna fix my little thing here i have an alias called
[01:21:53] vic uh which is i mean you saw it it's pretty basic um and what it does is it um it uh it it's
[01:22:04] kind of cool like let's say you have a script right and you forgot to need to tweak tweak a
[01:22:08] thing but you don't want to go find it we can just vi it at its location and now now it's proper now
[01:22:15] i'm doing it right right i had a big problem in there before uh is that a function rather than
[01:22:20] alias for a reason um um i don't know let's try i don't think because i had an argument usually
[01:22:29] always when you have an argument uh it can't be passed in i don't i can't i don't imagine i could
[01:22:35] do that as a as a non-script anybody else have a different opinion of that uh the bash man page
[01:22:44] uh says that you should prefer uh exported functions over aliases which you can't do at
[01:22:49] all with z shell by the way uh and so i mean you could put that as a script too i mean that could
[01:22:55] be a one-line script i've noticed a lot of z shell in fact you'll see me using shell scripts a lot
[01:22:59] more and more uh with i had an issue with using a vin script sometimes not sure yeah um i mean
[01:23:07] there's no reason that this could not be a script uh other than performance would just be a little
[01:23:11] bit slower but you never know the difference on the command line um and in fact you know what i'm
[01:23:16] going to make a command decision right now, and I'm going to make that alias. So this is something
[01:23:21] I've been doing recently. And those of you who saw me streaming like in December and January
[01:23:27] will know that I was like, exported function is crazy. And so, but to my, here's the thing about
[01:23:38] exported functions. To share an exported function with somebody, they have to put it into, I don't
[01:23:45] even need i can use dash on this i don't even need uh to use bash at all um and so but it does
[01:23:54] have an argument so yeah and so you know everybody's like well why would you use a shell script just
[01:23:59] for that uh honestly this this makes a lot of sense as a function and before i had like i had
[01:24:05] like an 8 000 line bash for c file with lots of exported functions in there uh rather than having
[01:24:11] of individual shell scripts. And I mean, I was really railing on the fact that Z shell does not
[01:24:15] have exported functions, even though there's really good reason for that. Uh, it's a debatable
[01:24:20] whether, I mean, there's a whole bash back to R and stuff. This is all bash related. So, um, but,
[01:24:26] but, but the main reason that I personally was convinced to do it, it didn't have anything to
[01:24:31] do with that debate. It had to do with the practical ability to share. Uh, so, so for example,
[01:24:37] Uh, now that this is in my, in my, um, uh, you know, it's here, uh, it is now a script.
[01:24:46] Okay.
[01:24:46] Another reason for that is for any reason, if I wanted to write that as something besides
[01:24:51] a shell script, uh, I could write it as an executable and it would be just a script.
[01:24:56] It's, it's definitely more portable, uh, across the board, across POSIX and everything to
[01:25:01] have, you know, a massive library of scripts, uh, you know, in your, in your script structure,
[01:25:05] your bin directory, than it is to have a bunch of exported functions that, even though you've
[01:25:11] exported them, will work in your subscripts, can't be used in anything else, frankly, that requires
[01:25:18] an executable. And I think I went overboard a little bit on the exported functions back in the
[01:25:23] day. Because, for example, let's say I wanted to have another script that sort of ends by opening
[01:25:30] up by running vic right so in this case i could run a script write a script blah blah blah blah
[01:25:37] and at the end of the script i'd have exec vic file name and it would replace the currently
[01:25:43] running program with the new program open it up with vi and and it would be my new process
[01:25:47] as an exported function that wouldn't have been possible so so by moving into even one-liners in
[01:25:53] my scripts directory and bin directory i've i've killed two birds with one stunt even though i hate
[01:25:59] that expression somebody make a new one um i am no longer uh i'm able to share my code much more
[01:26:06] easily so now i can do this uh give vic and you get the script you know you get the one line script
[01:26:13] uh and i can also um uh be sure that it's going to use no matter what uh when it's used through
[01:26:21] exec calls from any other program, whether or not it has bash installed. And to me, that's well
[01:26:30] worth the crazy amount of overhead that you incur by having it be a separate script. There's a lot
[01:26:38] more runtime. It's almost, it's almost like, I think it's like 20 or 30 times slower to run an
[01:26:43] executable script. I mean, obviously you can't detect the difference, right? So, I mean, it's
[01:26:50] like it's just there see how fast that was nobody could even tell that there was a there was an amount
[01:26:54] any amount of difference uh but there is you know so in fact i need to make sure it gets the command
[01:26:59] one so there we go you guys know about that right so right now i have a problem because i have twitch
[01:27:05] i have vic as a function but if i want to force it to use the version that is a command i just put a
[01:27:11] backslash in front of it and that negates uh any aliases or any um any um exported functions like
[01:27:19] this. So now when I do that, it will use the real one and I'll prove it to you real quick as kind of
[01:27:24] a bonus, I guess. So BIC Twitch and that will actually run using a different method. You get
[01:27:30] the same results. So the only way to really understand that is like if I run top. So this
[01:27:34] is htop. And if I want to run the actual top, which is a binary on the system. So there's the
[01:27:40] top. It's an alias to htop. But if I want to run the actual top on the system, I have to do slash
[01:27:45] top and then that will run the actual top at that resolves uh to user bin top so that's an important
[01:27:52] little like hint tip that i showed everybody actually learned that on the stream from somebody
[01:27:56] uh several months ago so i like to repeat it uh it's not common it is covered in the bash uh
[01:28:03] manual uh but i don't remember seeing it oh well there i am anyway uh let's go back to where we
[01:28:11] where we were i can't have any music soundcloud girls in the soundcloud it's all good all right
[01:28:21] how's it going all right we'll keep going here uh we're moving kind of slowly through this
[01:28:26] shell check is a thing make sure you use it it's really awesome uh all right oh this is a big one
[01:28:33] uh not command substitution so command substitution don't use backticks of course
[01:28:39] uh that's a pretty no-brainer um is twitch experiencing issues or am i still streaming
[01:28:45] yeah i i apparently i'm like really lagging but
[01:28:50] am i lagging it sounds like i'm not lagging but
[01:28:55] anyway okay so am i fine thanks guys all right so we have the back ticks uh
[01:29:07] and so this is this is a big one man how far are we we have to break this up i'm not going to break
[01:29:11] it up though i want it to be one big long thing even if it's really long um so we have whether
[01:29:17] to use single single brackets or double brackets and this is a big deal for me when i came to bash
[01:29:23] after posix coding uh and they basically say use double double brackets for everything if you are
[01:29:31] using bash and they make a really strong argument for it these other ones are of course subshells
[01:29:37] so the two the two back the two bracket version of if conditions is always evaluated within bash
[01:29:45] it doesn't ever invoke a subshell but more importantly it reduces the errors as no path
[01:29:51] name expansion or word splitting takes place did you see that no parameter no path name expansion
[01:29:58] or word splitting takes place.
[01:29:59] So all that stuff we were just doing
[01:30:01] by putting quotes around the variable name
[01:30:03] when we were echoing
[01:30:04] so that we could stop it
[01:30:05] from splitting it up into multiple arguments.
[01:30:08] That stuff happens if you use single brackets.
[01:30:11] If you use double brackets,
[01:30:13] it's automatically disabled.
[01:30:14] So that reason alone,
[01:30:16] which I did not know until today,
[01:30:18] that reason alone is all the reason in the world
[01:30:20] to always use double brackets.
[01:30:22] So double brackets reduces errors
[01:30:24] because there's no path name expansion
[01:30:26] or word splitting.
[01:30:27] all right? It's really, really important. That includes like if you think you want to do
[01:30:34] a glob expansion. This also explains something that I never understood. I would try to do like
[01:30:39] glob expansion or something like that inside of my double brackets and didn't work. That's why,
[01:30:44] because it's turned off by default to be safer. And if you can't use a regex, then life is over,
[01:30:50] right? Actually, that's coming up next. Yeah, I did not either. I didn't. I didn't until today.
[01:30:57] today i learned and now you guys have learned that there is no path name expansion or word
[01:31:01] splitting between double brackets and bash that's huge if you've been a shill scripter
[01:31:06] uh that's a pretty big revelation uh the other thing and actually the the reason uh yeah
[01:31:14] or there's something about fn yeah well that that is a just a general this is you know what
[01:31:20] you know what i think you might have beyond to something there senator because this advice that
[01:31:24] i gave you is based on uh that idea now that this you still need this because if it's empty if that
[01:31:31] string is empty that'll be you'll get you'll get a shell syntax error that says uh you cannot have
[01:31:38] brackets empty equals exit so by putting the quotes around it it it checks whether the empty
[01:31:44] string matches this and sometimes you'll see uh cute shell scripters will put like an x in front
[01:31:51] have you guys ever seen this have you guys ever seen this syntax before so they'll do you'll you'll
[01:31:57] run on if you spend if you're around enough you'll see it eventually you'll see stuff like this you'll
[01:32:02] see if uh x fn equals uh you know equals exit or actually usually that in that kind of code you
[01:32:13] almost always see something like that because they're like not into following any of these
[01:32:16] standards yeah people do this all the time they'll do any elo do xx like that that's just because
[01:32:23] they don't want to type quotes it's totally stupid yeah i hate it i hate it people do this
[01:32:29] all the time though i find this all the time in shell scripts so it's like and the reason for that
[01:32:34] is because they should have done this instead and they would have been fine it's easier it's more
[01:32:40] it's more explicit everything just think they're being cute ryan doll creator of node uh during
[01:32:45] his talk uh 10 things that he hates about node actually says uh yeah yeah they do it all the
[01:32:54] time and he actually says you know all those things you think are cute don't do them you'll
[01:33:01] regret them every time so that's one of the cute things that i have seen all over the place
[01:33:07] in production code i've seen i've even seen that in production code so uh i'm just remembering
[01:33:14] some days at ibm i'm like really all right so we gotta i really want to get through this before
[01:33:19] i have to go to work like the other work um matching windshield scripting uh improves
[01:33:26] matching windshield yes me too modifying a string to prevent expansion compare against
[01:33:29] the string that isn't where your matching is yeah yeah i yeah i don't even get me started
[01:33:34] uh so all right so here we go um so i'm i'm a i'm a i'm all about the double quotes now um
[01:33:42] uh this is you know what this explains something else to me that i never understood that really
[01:33:47] confused me as a shell scripter so put your ears on if you are like me and you were a posix guy
[01:33:51] uh it always freaks me the f out uh to type regular expressions in without quoting
[01:33:59] okay including variables all right so you can actually nest a variable inside of your regular
[01:34:09] Expression here without putting any quotes around that. And that made me so uncomfortable. Every time
[01:34:16] I did that, I was like, oh man, this is going to get expanded. It's going to do all kinds of damage
[01:34:20] and chaos to my regular Expression match. And I understand it now after reading this. Thank you,
[01:34:28] Google. I understand why it's okay. Because there is no expansion happening at all. It's literally
[01:34:36] replacing the exact lines that are that are there so if you were to put a variable in here
[01:34:41] uh it would if there was space in it it would it would have a space in it and that's bad right i
[01:34:46] mean because you it wouldn't match a space it would it would break it up you'd have to make
[01:34:50] sure to do that a different way um or you'd have to escape it or something my point is is that when
[01:34:55] you're doing regular expression matching within bash uh which is pretty damn close to pearl uh
[01:35:00] are pcre but it's not it's different um that you never put quotes around it and i cannot tell you
[01:35:07] how many times i put quotes around a regular expression had it not matched and i was like
[01:35:11] ripping my hair out going what is going on here and it turns out that you never ever put quotes
[01:35:18] around a regular expression match as long as you have uh this operator right here and as long as
[01:35:23] you're using the double back tick which you always need what you have to if you're doing this
[01:35:26] then you're safe. You're safe from any kind of shell expansion. Uh, the variable will appear as
[01:35:31] is and be replaced at that point. Uh, and you got, obviously you got to make sure you quote out your
[01:35:35] name here. Uh, that's stupid. It would obviously not be file name. It'd probably be a variable
[01:35:39] there, but you see my point. So, so that's good news. That's good news on the regex front. Uh,
[01:35:45] and so this is, I found this kind of interesting. Uh, this does not match the exact pattern of
[01:35:51] file name f splat um uh so i thought that was curious too right so uh rhs uh which one
[01:36:02] uh let's see note that the rhs right hand should not be quoted here
[01:36:09] oh this side right here yeah the right hand side so they're saying so they're basically just in one
[01:36:16] line saying what i said in like a paragraph don't put quotes around your regex ever okay so uh this
[01:36:24] actually apparently uh this matches the exact pattern f star this does not expand at all uh
[01:36:36] and it looks like it never will so yeah uh yeah so without fn even if fandom is empty i'm not just
[01:36:46] saying uh are using it on z shell um no you have to make you have to do fn you have to make fn so
[01:36:54] it's not defined even if fn is not set well that's good news if that's true um in a bash script here
[01:37:06] let me try uh that's actually really good news if that's true i hope what you're saying is true
[01:37:10] because I've often wanted that but I don't think it's safe because the Google says to quote all
[01:37:16] variables the end I'm going to stick with that because I want to find the variables but even if
[01:37:22] I wanted to do that outside of that I would I would I would try that so let's do this fn equals
[01:37:26] actually let's do no fn let's do fn equals exit and echo yay yeah
[01:37:40] uh so that would be no error
[01:37:44] i wonder what it does with single quotes
[01:37:48] yep there you go so there you go it looks like it's a that's interesting i just found something
[01:37:58] out today i learned that the the practical reason to comment out the left hand side
[01:38:06] uh is that and then it's a POSIX thing so that's leftover POSIX thinking
[01:38:12] interesting that's super good news now I'm not going to do that but it's really good to know
[01:38:20] that I'm safe if I do because that's a that's a fatal error in POSIX you see this you have to do
[01:38:27] that and again here's the dumb ass way of doing it which i see people do all the time yeah so um
[01:38:40] there you go so so uh i'm still gonna quote my my variables no matter what because i want to be
[01:38:48] able to find them you know what this this is this is just this just that seems like overkill to me
[01:38:55] i maybe i won't be a real strict stickler with that particular google thing because that's like
[01:39:01] such a waste of time to write and now that i know that i can do this now you've ruined me
[01:39:08] standard air you've ruined me because now i can do this and now it'll be fine even if it doesn't
[01:39:15] match uh urinary operator as they're expecting a single variable uh they're looking for this guy
[01:39:22] so it's it's pretty it's pretty complicated slayer but the truth is that this in in bash
[01:39:30] i mean in uh shell is a command it's a urinary actually this is urinary operator um sorry this
[01:39:38] is urinary operator what am i talking about because var could be dash something maybe so
[01:39:43] oh i hadn't thought of that yeah it might be that might be too i don't know i would like to
[01:39:50] find a legitimate reason i've seen x used from situations that were not that this is the urinary
[01:39:54] operator and it's just saying hey you have to have something over here and because there's nothing
[01:39:58] there because the dollar fn is expanding to empty that means it sees this it sees a bunch of empty
[01:40:04] and then it sees urinary operations complaining is because you don't have a left side and this here
[01:40:09] by the way this see this right here this is really cool check this out
[01:40:13] it's a command a lot of people don't know that so in positive shell uh uh so yeah uh
[01:40:29] yeah well maybe there's a legitimate reason to use x that i don't know that i need to learn still
[01:40:35] there's still i as you've seen today there's lots of things that i don't know i've been doing this
[01:40:38] for a long time so but this is interesting so so this this error that's being generated from bash
[01:40:44] here it's being generated because this command is being called and it is giving it's actually
[01:40:49] this command is printing an error it's not part of bash it's printing an error saying hey you this
[01:40:55] equal sign is screwing up because this here seriously it's got us it's got a man page and
[01:41:00] everything i kid you not there it is look at this test check the file so left a left bracket by
[01:41:07] itself is an alias is another word for the word for the test and so this thing here is just an
[01:41:14] argument it just needs this last argument over there somewhere so that that's always people
[01:41:18] always forget when they see that because that doesn't make any sense to somebody who learned
[01:41:21] code in Python or JavaScript is their first language like wait a second you mean I'm running
[01:41:25] a program yeah everything's a program even the left bracket is a program uh in shell um yeah
[01:41:31] you have that man page just do man test man test same one man test we'll do the same thing
[01:41:41] all right so uh is it notation for array manipulation you already mentioned the
[01:41:46] brackets yes it is but it's for everything it's not just for that uh the the curly the curly
[01:41:52] bracket variable notation is used everywhere for everything parameter expansion and everything in
[01:41:56] between and i'm going to have a hard time it's taking me a long time it's about a two hour
[01:42:00] segment i didn't intend it to take this long but it's been very interesting um so yeah let's go
[01:42:06] back so so this has been really useful on here uh yeah and so here we go this gives too many
[01:42:14] arguments here uh as if it is expanded to the content of the current directory so i'm gonna
[01:42:21] say this i ain't never using single brackets ever again there the the safety that is afforded to you
[01:42:29] with the double bracket should make everybody seriously question using single brackets ever
[01:42:35] again. Not just the subshell. That used to be the main reason I would cite for performance,
[01:42:39] but there are so many more advantages if you're coding in bash. So unless you can get away with
[01:42:45] writing a dash script and you know, you have, it's relatively simple and you don't need a bash,
[01:42:50] then I really, really am sold on the double bracket. And thank you Google for kind of
[01:42:55] clarifying all of that for you. And that's why people are asking what alternative do we have
[01:42:59] this dumb book i threw under the bus this is it this is this is a uh you know a professional
[01:43:04] coding guideline uh that's set forth for a whole company that does this stuff all the time uh not
[01:43:10] a phd who's you know so anyway uh do this uh testing strings uh equals some string i think
[01:43:19] that's pretty much a given uh uh run the commands within a single bracket i don't know no i think
[01:43:27] think you're missing the hair and how's it going uh i'm trying to fix finish all the rest of this
[01:43:31] i have like 40 percent left so i'm going to go fast uh dash zero length strings uh and dash
[01:43:38] are not zero are preferred over testing for an empty string yes because that's what i do
[01:43:44] uh uh are preferred over testing for an empty string i do this all the time thank you google
[01:43:51] for validating me uh you know a lot of things i didn't do and i had to add to my my thing
[01:43:56] hey Andrew uh so here we go if if dash z so I do dash z and dash n constantly but I'm more of a dash
[01:44:04] z guy I mean it's pretty much the only test condition I know besides like dash e to see if
[01:44:09] a file exists and if you don't know what I mean you you will someday so dash z is like so easy to
[01:44:17] just put in your head and just say you know if this is there then that's right uh this is okay
[01:44:23] okay blah blah blah it was well ensure quotes are empty but not preferred i would much rather
[01:44:28] do this this this is no i can't read it this is like is it empty or not okay um yeah uh do you
[01:44:36] do dash z and then a regex test uh i don't i just do the regex test personally um that's just that's
[01:44:43] me usually if i need a regex um i if there might be an advantage to do that but i don't know it
[01:44:48] okay here we go not this there you go not this this equals this right just just no just no no
[01:44:59] no to this hell to the no on this all right so here we go see if i can get through this um
[01:45:07] wait wait i'm kind of like cut off i need to sit up tall or something like anyway maybe i need to
[01:45:15] lower my, you know, I think my monitor is going up slowly. Maybe I'm just slouching. Okay. Here we
[01:45:22] go. Uh, Rob-ception again. I know here it is. Rob-ception. Am I sweating too? All right. I want
[01:45:32] to get through this. It's like we're almost through it, but it's been good, right? I mean,
[01:45:36] it's been good. I really consider this useful. So dash N, uh, dash C or dash N. These are the
[01:45:41] two that I use. I use dashen and dash c all the time. I am so happy that they agreed with me on
[01:45:46] that. I was scripting in a shell. I don't use Python. Yeah. Yeah. Well, you know, it's always
[01:45:54] better to program something in the language that you know versus the language you don't know. I
[01:45:57] mean, I'll give you that even for Python. Even if I wouldn't pick that for 90% of what I do on the
[01:46:03] shell uh instead of this okay so um instead of this that is a bad it's a big no i would never
[01:46:11] do that uh style guide is great i really like it for clarity uh yeah so this means equal to right
[01:46:17] this is another reason i don't like single so this is the only place in all of coding that i
[01:46:22] know of i think fortran does it too but i'm not sure where a single equal sign means is equal to
[01:46:29] and i make a big deal when i teach beginners about using double equal sign to test for quality
[01:46:35] and using a single uh equal sign as what i call the assignment operator it's not what i call it's
[01:46:40] what it is and when i tell people that's actually i was teaching a summer camp in 2014 uh for game
[01:46:47] developers and i skipped this part and it screwed them up every time they saw they never coded
[01:46:52] before every time they saw the equal sign they thought it was testing for equality and i was
[01:46:56] like no that's not what this is signing it's putting the right hand side into the left hand
[01:46:59] side like oh so but the one exception to that uh is that shell single single brackets use equal
[01:47:10] sign to test for equality versus this so yet another reason to use double double brackets
[01:47:15] because they very clearly uh help you know what you're testing for uh anyway we are going to get
[01:47:21] down to using uh double parentheses which i'm going to start using a lot more uh does basic do
[01:47:27] that too didn't know uh okay so uh 100 transparent whatsoever is i know linux has it uh this just
[01:47:36] full screen this is just alacrity i'm just using alacrity guys and i'm just in full screen mode
[01:47:41] that's all that's going on nothing nothing fancy all right so let's go down here some more so again
[01:47:48] you can still do greater than three but I don't know why you would oh wait this is the one that
[01:47:54] I actually thought I understood and I it's one of the few times when I think I misunderstood
[01:47:58] one of the core functions so because let's face it double brackets are not POSIX and I was coding
[01:48:05] POSIX most of my life so this is what you want anytime you want to do any value comparison you
[01:48:14] want to use double parentheses and i do not do that i have never done that um this is fine that
[01:48:22] will work too uh but that is this is much better and so i'm going to start doing that a lot more
[01:48:31] uh so so yeah uh yeah uh yeah alacrity oh i love alacrity and so instead of this so this this is
[01:48:41] not a thing i just don't ever want to do that uh particularly this right so it's just disgusting
[01:48:48] i don't want to anyway and this this is uh another probably unintentional so this is what i actually
[01:48:54] think i have done a lot of i'm ashamed to say i've probably done a lot of this this this does an
[01:48:59] unintentional lexicographical comparison which means that it doesn't check to see if the number
[01:49:05] is greater this is such an insidiously dangerous thing and i absolutely promise you i have some of
[01:49:11] it in my code somewhere um this what this does is it says is so this will actually check the letter
[01:49:18] a versus a three and what would a be it will check to see if a is greater in ascii value in the ascii
[01:49:26] table set than three so would it sort lexographically and so you'll get trues that should not have been
[01:49:34] true in a way that is a logic error that's so completely hard to identify. True for false,
[01:49:41] false for 22, true for four. Is learning bash on a MacBook recommended? No, I would get a Linux VM
[01:49:51] or a Docker container. So I cannot tell you how bad my understanding of that has been in the past.
[01:50:01] and i i feel like i have never been really um to tell you the truth i've been so scared of getting
[01:50:10] this wrong that i've been spent i've been doing a lot of that stuff in like using bc or or other
[01:50:15] things uh that have been unnecessary and the the answer to that is to use parentheses the double
[01:50:22] parentheses operator for the win for things that have numbers in them not only that but that lets
[01:50:27] you do it's the same syntax for for loops so when you want to do you know 4x equals 1 x greater than
[01:50:32] 10 x plus plus that kind of syntax is always going to use the the double the double um the double
[01:50:38] parentheses uh yes there are the double parentheses checks that the argument is numeric and it checks
[01:50:44] for the comparison to make a numeric and it allows you to drop the dollar sign so you don't even need
[01:50:49] the dollar sign when you're doing your variable comparisons um that is huge and i'm so glad i
[01:50:55] read that before I went forward with the beginner boost because I would have taught that incorrectly.
[01:50:59] I would have tried to teach some form of this. And again, that's one of the reasons I'm doing
[01:51:03] all of this review because I've only got about a year of experience doing solid bash coding versus
[01:51:08] POSIX. And there's a number of really important exceptions to this. And this is why I absolutely
[01:51:13] don't want to muddy my mind with Zshell because I want to learn bash properly and then understand
[01:51:19] how come bash is different than Zshell in some significant ways, including floor division.
[01:51:25] So anyway, let's go back here to wildcard expansions and the file names.
[01:51:28] So here we have, oh, okay.
[01:51:32] So yeah, this is actually, this is a really good tip just in general.
[01:51:36] Always put .slash in front of everything.
[01:51:38] If you put .slash in front of everything, you'll automatically win.
[01:51:43] And there's at least two levels of Over the Wire, the hacking game, that you'll pass immediately if you do this.
[01:51:52] Okay.
[01:51:53] If you don't put dollar, and this is always a terrifying thing, if you don't put dot slash in front of them and you do a remove dash V, who knows what you just removed, right?
[01:52:03] So another, let me just, I want to stress something here, okay?
[01:52:08] Two weeks ago, somebody actually forgot to put the dot in front of their slash because they were typing fast.
[01:52:16] You know what happened next.
[01:52:20] All right. If, if, if nobody can come running to me later. So you said, put the dot slash. I
[01:52:26] removed my whole directory and my whole root file system. I didn't say put slash. I said,
[01:52:30] put dot slash. If you cannot reliably type dot slash, I don't know. Maybe you're one of these
[01:52:33] Z shell people who needs, you know, your shell to make up for all your spelling mistakes and
[01:52:38] your inability to type actual path names. If that's you, then maybe you don't want to use
[01:52:43] dot slash okay so uh yeah yes actually we're setting oh yes ouch yeah you're one of those
[01:52:54] coffee people who shakes well yeah you just never know just be careful
[01:53:00] they're both scary with the dot slash or without the dot slash they're both scary
[01:53:08] just be careful all right so as opposed to this and that's i i agree with that but i won't lie
[01:53:15] i've missed the dot before okay so i'm i'm not perfect i've missed the dot before uh no remove
[01:53:21] root is that a thing is that a thing aaron i maybe maybe i i need to vip you just for teaching me
[01:53:29] something today is it is it it's probably it's probably a bash uh ish thing
[01:53:38] or is that something you just added i talk about no clubber and i can if you if you remember where
[01:53:48] i place the semicolons yeah yeah yeah yep yep uh i don't see interactive force prompt for removal
[01:53:58] Well, that's actually probably what I should do from it's no preserve.
[01:54:02] Oh, sorry.
[01:54:04] No, I mean, that's worth putting there no matter what.
[01:54:09] Excuse me.
[01:54:12] Do not remove blood.
[01:54:13] Default.
[01:54:16] Oh, that's the default.
[01:54:17] That's new.
[01:54:22] I didn't know that.
[01:54:22] I don't want to test it right now.
[01:54:28] you'd have to turn it off it sounds like do not treat do not treat blah specifically
[01:54:32] it says the preserver is the default uh yeah i i've never seen it before but um i imagine it
[01:54:40] was added because all the reasons we just talked about um interesting yeah let's go all right we
[01:54:46] still got some more here eval you guys know about eval eval is a devil never ever do eval there's
[01:54:53] only one case where eval makes sense to me and that is if a script uh if a program like pandoc
[01:54:59] uh sends you a shell script through a command uh to be embedded and included in your bash rc to
[01:55:06] provide bash completion uh that that's one of the few cases where doing an eval actually makes
[01:55:12] sense that's a very controlled environment um yeah and so that's one of the cases where i will
[01:55:19] use it without worrying. But other than that, no. I'm not trying it. I just don't want to test it
[01:55:26] right now. I'll tell you what, I'll do a VM later and we'll test it that way. Eval. Eval should be
[01:55:31] avoided. Blah, blah. We just said that. Arrays. So arrays are cool. Declare-a. I don't need to
[01:55:35] talk about that. And arrays assigned by using parentheses can be appended to with this. This
[01:55:39] is a hard syntax for me to remember, but I've been, because it's a bash syntax. I told you I'm
[01:55:43] pretty new to bash but i've been doing that a lot really really love it um and um well definitely
[01:55:51] wasn't there when i destroyed my system like 10 years ago i i have done an rm-rf slash before on
[01:55:56] accident i was like what's going on my system's acting weird it's like it doesn't kill it right
[01:56:03] away which is always funny like slowly like chews away at it uh yeah there's a raise for sure yep
[01:56:10] we're not going to get into a racer this is just going through the guidelines i'm assuming you know
[01:56:14] bash a little bit don't use strings for sequences um and and i agree with this uh uh this won't work
[01:56:22] as intended um so yeah i agree to use arrays this is something i'm going to start doing more
[01:56:28] starting using more arrays for that kind of thing uh yeah that was me so sorry for the lag guys uh
[01:56:36] Uh, this has been a pretty long stream. All right. So declare a files LS. Yes. So you can list all
[01:56:43] the files and then make it into an array and then you can, then you get, this is beautiful. I mean,
[01:56:47] seriously, I don't do that nearly enough. That is such a great idea that declares files as an array
[01:56:53] forced to be an array. You don't need to declare dash a on there and just the parentheses would
[01:56:57] have done it. Uh, however, that's just like nice and pretty, uh, it runs it and then it sends it
[01:57:02] sends it all in there uh and then yeah i just i love it uh using arrays there is some negatives
[01:57:08] it says using arrays it leads to misguided attempts to nest uh coding inside a string
[01:57:13] um not using aways can can have quoted nested in a string which is a bad idea right because
[01:57:18] there'd be depending on white space as opposed to an array makes it more python like right aaron
[01:57:23] uh to actually use an array instead of a bunch of white space parsing
[01:57:27] arrays make it possible to safely store sequences blah blah blah i can grow to complex script
[01:57:33] complexity not that much array decisions uh here's what somebody was talking about here's how you
[01:57:39] refer to an array by the way so anytime you're going to refer to array you need that uh if you
[01:57:44] if you don't know this already if you put a if you put a dollar sign in front of the a it'll tell
[01:57:48] you the number of elements in the array um yeah please don't do that at home kids
[01:57:54] so pipes to wild i am so happy i made a whole stupid page about this i'm sorry advice don't
[01:58:00] page that's my new politically correct way to say don't do this uh somebody actually recommended
[01:58:07] this on one of my streams frank is here i'm not going to shame him but he actually recommended
[01:58:11] something about catting some stuff through a wild array and in this guide from google we read very
[01:58:17] clearly why that's a horrible idea and you should never do it's an anti-pattern the reason it's an
[01:58:22] because this invokes a sub-shell which therefore localizes all the variables and environment to
[01:58:28] that so any variables that haven't been exported in your script are no longer visible to your while
[01:58:33] loop. If you don't know what that means, replay it a couple times and figure it out. It's really
[01:58:39] important that you not do that ever. There's no reason to ever do anything piped into a while
[01:58:46] loop. And they give you the alternative here. So while read line do this, it still invokes a
[01:58:53] subshell, but the difference is the subshell doesn't blind you. It doesn't make all of these
[01:58:59] internal variables now part of the subshell and hidden from the process. So because a while loop
[01:59:06] is not subshelled, the sub command is subshelled, but the rest of this is currently in your same
[01:59:13] environment for your running script. It doesn't need exported variables or any of that stuff,
[01:59:17] okay? That is super important. Make sure you read that part. Alternately, use read array. This is
[01:59:23] another common way to do this. If you use read array, you can take every single line and turn
[01:59:28] it into an array and then just loop through the array. I think that's a little heavier on memory.
[01:59:32] I'm not sure, but I don't tend to do that, but you can definitely can do that. This still has a
[01:59:38] a subshell so my preferred way to do it is this way right here this way right here another reason
[01:59:47] for this too is you can actually you can have a command here you can pass a file in that way
[01:59:52] you can actually even do this with a string so if you use one two three less than signs
[01:59:59] the thing that's in here is just a string you can just make it a string and it'll it'll iterate over
[02:00:04] your string as if it was uh coming from a file line by line or coming from a command line by
[02:00:10] line so you can actually loop over strings by line using this method uh and that then so this
[02:00:17] is this is pretty much idiomatic best practice for shell um for bash anyway i don't know how
[02:00:23] much of that is available in z shell you'd have to go look uh arithmetic of course arithmetic
[02:00:28] always goes in pro uh in double parentheses i didn't even know you could do arithmetic this way
[02:00:34] and i never have done it nor will i ever um uh this is this is really weird so this doesn't
[02:00:41] perform numerical comparisons so greater than less than is part of that problem we talked about
[02:00:45] before they they do lexical comparison not numerical comparison which is really dangerous
[02:00:51] uh yeah pineapple you're with me on that um shell script that installs the distribution
[02:00:58] Yeah, I set up an array of all my packages looped through the array, check, are reinstalled.
[02:01:08] Yeah, I think that's, array's fine.
[02:01:09] And then concentrating on uninstalled packages, yeah, I think that's fine.
[02:01:13] I think that's fine, Slayer.
[02:01:14] So, so let's go here.
[02:01:18] We've got parentheses, we have a set, for example, set, oh, I've never used set-e, it
[02:01:26] executes if something does something weird um and see let's see here uh is recommended to avoid
[02:01:33] as a standalone statement and otherwise be wary of its expression of adding to zero
[02:01:37] um oh okay i guess i understand that now yeah i don't i've never done that some people do though
[02:01:43] i i've seen people do this as its own line uh problem is is that that counts as a statement
[02:01:49] um and i don't i've never done that i've always put it into a variable or something else
[02:01:55] um i can't really see a case where i would do that um yeah this form is not portable and
[02:02:03] deprecated so don't do that i didn't know you could do it thank god i'm glad bash documents
[02:02:08] things unlike windows um despite appearances let oh don't use let guys let is dead let is
[02:02:16] use let in javascript save let for your javascript don't use it here ever so use i
[02:02:23] uh i equals expression this is bash isms that are old and unnecessary uh don't it's not a built-in
[02:02:31] don't do it this stack exchange is full of recommendations to do this shit right here
[02:02:35] i did you not it's like in full of it and i'm like you guys just know um aesthetic considerations
[02:02:42] decide the shells built-in investment tickets many times faster yes um using vars use this
[02:02:48] which we already talked about. Now, this is something that is really cool. I'm running out
[02:02:54] of time. It's kind of going fast here. We're getting close though. So I'm just going to
[02:02:58] summarize it really quickly for you. There are three ways to declare a variable. You can do it
[02:03:05] without the local or declare or the type def, which nobody uses anymore, prefixes. And there's
[02:03:13] one more there's one more called read read only so when you're declaring a variable in bash there's
[02:03:18] three things you can put in front of it to which you should pretty much always put in front of it
[02:03:22] according to them and i've done this for a while too uh declare which is the one i've been using
[02:03:27] too much i'm going to tell you why i'm going to start using local uh local which are functionally
[02:03:32] equivalent and we're going to talk about that in a second and there's one called read only
[02:03:36] read-only is exactly the same as declare-r. And of course, you can do it in a POSIX way,
[02:03:45] not do any of that, and just do something equals something. If you do that, it becomes a global
[02:03:50] variable automatically. Everything is a global variable in POSIX. One of the reasons you're
[02:03:54] using bash and not POSIX is because you don't want to have every variable be a global. There
[02:04:01] is no such thing as variable scoping in any POSIX compliance shell. There's not. So if you
[02:04:10] want localized variable scoping, if you don't know what that means, something else we got to learn
[02:04:13] here. So localized variable scoping, thanks Aaron, means you must declare with one of the declare
[02:04:23] keywords I just mentioned declare local read-only and that's it okay now why
[02:04:30] would you use those now when I first went into this and I found this out
[02:04:33] today when I first sent into this I actually read the man page on it and I
[02:04:37] was trying to decide whether I should use local declare local is is an old
[02:04:41] school one that that came about using K shell and all the other shells that
[02:04:44] came after bash okay and so local is has been around for a long time and you'll
[02:04:53] see it in a lot of code, a lot of k-shell code, a lot of bash code. You won't see declare as much,
[02:04:58] frankly, at least I hadn't. So I was trying to determine the equivalent between declare and
[02:05:03] local. It turns out, and I redid this to, so up until today, I was using declare everywhere
[02:05:09] because it was more explicit. I just liked it. And also up until today, I thought that to get
[02:05:15] an associative array, which if you guys don't know what that is, you're going to have to look it up.
[02:05:19] associative arrays are maps, key value pairs, right? And to get them, you have to do declare
[02:05:25] dash capital A. And that's that up until today, I thought was the only way to do that.
[02:05:30] And so a declare dash capital A would give you an associative array. I'm like, oh man,
[02:05:36] that's so worth it. And again, up until today, I thought local did not do that. Today, I read the
[02:05:42] words after reading this suggestion that they're going to give you here to use local and within
[02:05:47] localized scope for functions and stuff and use declare everywhere else that it's a global,
[02:05:50] which I like. And I'll tell you why in a second. But up until that moment, I thought that I could
[02:05:58] not declare associative arrays with local. Well, today I read in the Bashman page that the local
[02:06:03] keyword is identical to the declare keyword in that it accepts the same options, which means
[02:06:11] dash a, which means dash i for integers, which is what you're seeing here, which means dash a for
[02:06:16] arrays and dash capital a for associative arrays so my assumption before today that just using
[02:06:23] declare for dash capital it was the only way to get associated arrays was wrong and i found out
[02:06:27] that i found that out today so that leaves me with the wonderful opportunity to use all three
[02:06:33] of these keywords in a way that makes uh all of the code much easier to read even if all of them
[02:06:40] could be interchanged and so i am going to follow google's advice which says use local
[02:06:47] the keyword local when inside of functions and by the way you can declare functions inside of
[02:06:54] functions using local so it's very python-esque kind of things to do uh or even javascript node
[02:06:59] dino whatever so you can use local from within functions use declare for everything else for all
[02:07:07] all your globals and everything at the top yeah you use local inside a scope there you go well
[02:07:12] said use local inside a scope and use declare at the top of your script usually to declare
[02:07:19] everything else uh and it is it is that's what i found out today i i thought that local was less
[02:07:26] than uh declare up until today and i reread it again and i don't know if it's because i'm on a
[02:07:32] system that has a newer version of bash or not uh but as of this moment on my version of bash
[02:07:38] local and declare are basically aliases there's another one called type def uh which nobody uses
[02:07:44] anymore which is also another alias so when you can look up in the man page you can see those
[02:07:47] so what that means pardon me so what that means is local identifies localized um stuff uh within
[02:07:58] a local scope within a block scope thank god we have block scope and bash right don't have that
[02:08:03] in posix um and and declare i'm using for things that are outside of the whole thing
[02:08:10] and when i'm using a constant rather than having declare dash r uh i'm going to start
[02:08:15] using something i never used before i didn't know about till today called read only so read
[02:08:19] Read-only is an alias is your word, but for declare-r, local can only be used in a function.
[02:08:29] Interesting.
[02:08:29] Okay.
[02:08:30] Well, that makes sense, right?
[02:08:32] They could have a called declare global.
[02:08:34] They almost could have.
[02:08:35] They almost could have.
[02:08:36] And effectively, that's what I'm doing.
[02:08:37] I'm using declare to declare globals.
[02:08:41] I'm using local for local variables.
[02:08:43] And I'm using read-only to identify read-only variables.
[02:08:48] Something else I found out today that I thought was very fascinating.
[02:08:51] When you declare, this is the first time I've ever seen this before, and I don't have time
[02:08:56] to really talk about it, but I'll just give you the short version.
[02:08:58] When I declared something using read-only or declare-r, it blocks the use of that variable
[02:09:05] name anywhere else in the code, anywhere else.
[02:09:09] And that meant including local scope variables.
[02:09:13] And I actually, I didn't believe it when I saw it.
[02:09:17] I was like, that doesn't make any sense to me.
[02:09:19] But let me show you.
[02:09:21] Yeah, because otherwise it would have been exactly the same, right, as all the other stuff.
[02:09:26] So let me give you a sense.
[02:09:29] In fact, that was what this code was before I deleted that.
[02:09:31] So here we go.
[02:09:33] So if I do this, I do read-only something.
[02:09:42] And then, and then down here, I do, um, it was another, uh, do, do, do, do, do, do, do, do, do.
[02:09:53] Echo some, uh, foo echo some, I know I'm not coding this right based on all those things
[02:10:03] we just talked about. I just want to do it fast. Uh, see there.
[02:10:10] wait wait where'd it go oh here we go so there we go uh uh similar it is similar to cost it yep
[02:10:19] it really kind of is so uh read only by the way is exactly the same as declare dash r
[02:10:25] uh something else i found out today too today is if you put an x in there not only will it
[02:10:30] make it read only it'll export it rather than having to do the export keyword i did not know
[02:10:34] that until today so lots to learn out there people um read only variable so basically this argues
[02:10:42] very strongly for the google convention and posix convention of making your global variables all
[02:10:48] caps because if you do that then over here i can do local sum and i'm fine oops
[02:10:55] uh so there we go can you local something in the function yep yep that's what i'm saying here so
[02:11:05] this is the same as declare as well i can also declare it like that um this will work as well
[02:11:11] um another echo sum oh i'll cap some i mean that goes without saying that's going to work great
[02:11:19] so so that's i mean that's that's kind of the pointer so there you go so so you have to declare
[02:11:26] so for me i'm gonna uh put local you know what can you can you do local foo equals bar let's
[02:11:34] confirm this somebody somebody just claimed that you cannot do this true wow didn't know that so
[02:11:41] there you go so you can't even use local in a global scope so what that means is use declare
[02:11:47] for all things global.
[02:11:49] Make sure you have all caps,
[02:11:51] which is good because POSIX people will get it.
[02:11:54] And then use read-only for your constants.
[02:11:57] And that will make you happy.
[02:12:00] So if you want to make an array,
[02:12:02] you can make an array.
[02:12:04] You can make an array like that,
[02:12:06] and you should be fine.
[02:12:07] All right.
[02:12:09] See that?
[02:12:10] So there we go.
[02:12:11] Very happy stuff.
[02:12:13] We're almost done with this.
[02:12:15] I've got to wrap up really quick,
[02:12:16] So I want to finish this.
[02:12:17] I need to assign to a read-only variable either.
[02:12:19] Yeah.
[02:12:20] Yeah.
[02:12:21] Okay.
[02:12:22] So let's go down here.
[02:12:24] We have the plus and the minus.
[02:12:25] We have all the decrement operators and everything.
[02:12:27] This is really great stuff.
[02:12:30] All of the mathematical stuff.
[02:12:32] Please have absolutely useless help text.
[02:12:35] You don't need to even assign a value to the read-only variable.
[02:12:39] Yeah.
[02:12:39] Okay.
[02:12:40] Naming convention.
[02:12:41] Function names.
[02:12:42] So there's the function names.
[02:12:44] My single function.
[02:12:46] If you're writing a single function, you use lowercase.
[02:12:48] I thought I saw a function keyword up there.
[02:12:52] Braces must be in line.
[02:12:53] I didn't know you could even make a package.
[02:12:57] People, I'm kind of embarrassed.
[02:13:00] The function name is supposed to go.
[02:13:03] No space between the function name and parentheses.
[02:13:04] Today, I learned that you can make packages.
[02:13:07] I tell you, we all have so much to learn.
[02:13:13] You never know it all, man.
[02:13:15] I mean, I thought I knew bash.
[02:13:17] There's like so many things that I did not even know.
[02:13:19] This is why my comprehensive bash course
[02:13:21] when I eventually make it
[02:13:22] is going to be go through the man page.
[02:13:25] Like literally, I did not know you can do packages.
[02:13:29] Yeah, so packages just allow you to put them all together.
[02:13:32] The function keywords is extraneous
[02:13:34] when it blows present from the function name
[02:13:36] but enhances quick identification of functions.
[02:13:37] Bullcrap.
[02:13:38] I don't agree with that.
[02:13:39] Yes, it does, but I do not use the function keyword.
[02:13:42] Why?
[02:13:43] number reason i do is because that's that's a change that k shell made from positive born that
[02:13:47] doesn't need to be made i don't i don't buy it i can fight i can find functions just as fast by
[02:13:52] looking for keywords at the beginning of a fact i have a script that does this that functions uh
[02:13:57] keywords at the beginning of a line that have a space and then parentheses boom got your functions
[02:14:01] right there i don't need to look for the stupid function keyword because they're not even functions
[02:14:05] they're subroutines and they're procedures 90 of the time which really triggers me all right
[02:14:11] so for zone there you go variable names we got that down there's nothing new uh there's the read
[02:14:16] only versus hey see here's the here's the constant and the environment variable i was telling you
[02:14:19] about right there isn't that cool today i learned that uh yeah i was just taking a code review where
[02:14:25] i use python to generate my ps1 uh and the best solution is the best top answer again uh yeah i
[02:14:31] would never use python for my ps1 generation that's a subshell invocation for a ps1 do you
[02:14:37] put a prompt command to Aaron? Uh, please tell me no. Okay. So here we go. Um, yeah, I hate that
[02:14:44] they're starting to use FN and func too. They don't need to. They're not functions. It's just
[02:14:48] give us our back, our sub or our def or whatever. So we can at least pretend like their procedures
[02:14:53] and subretains, uh, reverse equals false while get up, blah, blah, blah. All right. We're about
[02:14:59] done here. Thank God. Cause I have a class to teach. Now that's, that's completely inaccurate
[02:15:03] receiving it. I have a private mentored session to attend. CP, by the way. Oh, well, I'm glad you
[02:15:10] found some stuff there. We're trying to get back to it. Read-only variables. We just talked about
[02:15:18] read-only variables. I don't need to do that anymore. Local variables. So here's the thing
[02:15:23] about using a local variable. I'm like, hmm, Google, that makes good sense. Okay, I'll do that
[02:15:27] because now I can search for local and then isolate my variables to all the stuff that are
[02:15:31] within functions. If I had a declare keyword within my functions, which is totally possible,
[02:15:35] I could not search quickly through my script to find all the local variable names. So let's say
[02:15:39] I have a local variable name and I have a global or which you can't do if it's a read-on. You see
[02:15:44] what I'm saying? I can find variables that are inside of functions much faster this way by using
[02:15:49] both declare and local instead of forcing everything to just be declare. Oh my gosh,
[02:15:55] that's so great. I hope you get your OSCP and you can make me jealous again. I need to go get mine.
[02:16:01] So we got local, my variable, my function.
[02:16:03] We talked about that.
[02:16:04] Function, location.
[02:16:04] Okay, so this is actually something I didn't know.
[02:16:10] So when you're using command substitution,
[02:16:14] I got flagged for this when I did my shell check.
[02:16:16] You need to declare your variable separate from this line
[02:16:20] because it stomps on your special dollar question mark variable,
[02:16:25] which gives you your last return value.
[02:16:27] This is not a good thing.
[02:16:31] uh the thank you sorry yeah uh so yeah function location uh oh this is cool too this is convention
[02:16:40] i'm going to start following if you have more than a couple functions they suggest creating
[02:16:43] a main function duh uh so you can find it fast in the code that's that goes exorcism.io does that
[02:16:50] too for all its bash stuff and i agree that's a great idea uh it's kind of python-y but let's face
[02:16:55] Every single language out there has a main, you know, thing.
[02:17:00] It's just either implied or you can, you know, make it explicit and then call it at the end.
[02:17:04] So I plan to do that as well.
[02:17:06] Checking for return values.
[02:17:08] We have that exit one for return values.
[02:17:11] Another thing about doing that is it allows you to use function syntax within your main thing.
[02:17:17] So you don't have to deal with like exit zero versus return zero.
[02:17:20] Anybody ever had that problem?
[02:17:20] So you're trying to decide whether I want it.
[02:17:22] So you write code as a script, and then you try to make it into a function.
[02:17:26] You should always write a function first and then call the function from the script.
[02:17:30] The reason for that is because when you're going to cut and paste that function out someplace else,
[02:17:33] all those exit one or exit zeros are going to have to be changed to return one and return zeros.
[02:17:38] So if you just write it as a function first and then call the function at the end and pass all the arguments, you're good to go.
[02:17:43] Which follows the same, you know, kind of justification they're making for using main, the main function.
[02:17:49] Because even if your main function has return values at the end, then that main function
[02:17:54] could be cut and paste someplace else, and you're just invoking the thing, and you don't
[02:17:56] give a crap about exit.
[02:17:58] And then you can do an exec on that, and then it will actually return the return value as
[02:18:03] well.
[02:18:04] So many freaking caveats for Shell.
[02:18:06] It's because of the way that it's come about, and a lot of Python people don't like it for
[02:18:14] that reason.
[02:18:14] There are caveats for Python, too.
[02:18:17] So don't let anybody tell you that Python's easier than shell to code.
[02:18:20] I've seen Python code that makes this shell code look simple.
[02:18:26] It's all about the coder, mostly.
[02:18:30] So here we go.
[02:18:33] Checking return values.
[02:18:35] There we go.
[02:18:36] Make sure we use the parentheses because we're checking numbers and not lexical comparisons.
[02:18:40] By the way, that is totally a problem in Python as well.
[02:18:44] Go has a gil too.
[02:18:46] I was just doing a thing on that the other day.
[02:18:48] Guilds are not necessarily evil.
[02:18:50] But built-in commands versus external commands.
[02:18:54] This is kind of a thing.
[02:18:57] In conclusion, just be consistent.
[02:18:59] This is the end.
[02:19:01] I'm going to have to take off pretty abruptly.
[02:19:02] Does anybody have somebody for me to raid?
[02:19:06] Otherwise, I'm just going to go ahead and close it down.
[02:19:09] It's been really fun.
[02:19:10] Thank you for going through the style guide with me.
[02:19:13] if if if you didn't learn some shell along the way hopefully you can you know go back and learn
[02:19:17] shell on your own uh but i really really really appreciate uh that list of of guidelines from
[02:19:23] google uh so thanks google and it's one of those things that you have to accept with the good with
[02:19:28] the bad there's a lot of good technical stuff coming out of google there's a lot of bad as well
[02:19:32] but um but yeah uh aquarium for 12 hours let's go you dare me to
