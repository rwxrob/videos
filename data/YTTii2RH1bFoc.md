# Origins of Unix Video, MST3K Style, "Mobile" Computers, Unicode

Watches and comments on a classic Bell Labs film about the Unix operating system, covering pipelines, the file system, the shell, redirection and software development. Afterward, looks into the people involved, the origins of UTF-8, and how Unicode runes and bytes work in Go. Near the end, watches part of a Vintage Computer Festival East video in which Brian Kernighan interviews Ken Thompson.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Watching the Bell Labs Unix film
2:13 Building software that tolerates change
5:41 Connecting small programs with pipelines
6:39 Spell checking with a five-program pipeline
12:21 Everything is a file
14:46 How the shell runs programs
17:29 Redirecting input and output
19:37 The C language and why it was created
22:35 John Mashey and the PWB shell
25:55 Replaying why software keeps needing changes
33:03 Programming languages and simple primitives
34:45 Chip design tools and the Silicon Valley show
42:24 Wrapping up the film
43:11 Identifying the people of Bell Labs
48:35 Brian Kernighan and his contributions
51:09 How Pike and Thompson shaped UTF-8
52:40 Iterating over runes and bytes
55:27 Unicode byte sizes in Vim and Go's rune type
1:04:31 Go creators, technologists and artists
1:08:47 Vintage Computer Festival East video
1:14:23 Picking a raid and signing off

`#unix #belllabs #unicode #utf8 #golang #computerhistory #shell #retrocomputing`

## Category

Science & Technology

## Transcription

[00:00:00] I had never seen this, the Unix operating system. God bless the YouTube.
[00:00:06] I love calling it that. This is the greatest video of all time.
[00:00:15] That is not hyperbole at all.
[00:00:24] and and thanks to the wonder of the internet we're able to see watch the
[00:00:35] pauses as he reads the teleprompter big team of people working in close
[00:00:38] coordination listen most of the time this works surprisingly well but it does
[00:00:44] have its problems and large projects tend to get done poorly they take a long
[00:00:51] time they consume an astonishing amount of money so everybody in the computing
[00:01:02] business is constantly searching for ways ways like it he's talking like a
[00:01:13] 1970s vt100 terminal over a modem solutions we try even more ambitious
[00:01:18] objectives but there are some things that can be done to make life easier for everybody on a large
[00:01:24] programming project a good programming environment helps a lot and in the next few minutes we're
[00:01:32] going to show you some of the properties of the unix operating system we're going to show you some
[00:01:36] of the properties of the unix operating system in bell labs as in many industries almost everyone
[00:01:43] has some kind of involvement with software okay john producing software and that is their job
[00:01:50] or they are look at those case statements where or they use those bash positive case statements
[00:01:56] about 50 of the people are actually producing software and everyone else has some kind of
[00:02:00] involvement with it in fact that's one of our worst problems today there is a crying need for
[00:02:06] useful software to do effective jobs we just do not have enough people to write all that software
[00:02:13] Keeping large amounts of software working and keeping it working. But you know, it's crazy
[00:02:18] What's crazy is how much how much one seat of Unix cost like $300 or something
[00:02:26] You may have to fix it because it breaks
[00:02:30] I just love I love these like smug 70s
[00:02:36] AT&T Bell Labs guys
[00:02:40] but people do that of software all of the time i'm smarter than you continual demand for changes
[00:02:47] enhancements new features that people find necessary once they get used to a system
[00:02:52] in other words we put the system out there people get used to it their jobs change they come back
[00:02:58] hey look there's paper there's paper on that guy's desk features in the system the result is there's
[00:03:04] no way to get perfect requirements in the first place and that means that we have to build the
[00:03:09] software to be very change tolerant agile programming invented in 1970 after we wrote it
[00:03:16] was it like 900 oh my gosh was it to make the software very clear and easy to read and
[00:03:23] understand and change and you do that with some of the current popular structured programming
[00:03:29] techniques another way is to write many many small modules of code that way small modules of code
[00:03:36] guys. Those commands that we write all the time. I got to do it. This has got to be a
[00:03:43] tradition. I have to like. Look at the keyboard. Look at the keyboard. I'm like, what is this
[00:03:55] for? I'm like, what is this for? Thousands of lines of code.
[00:04:06] months Fred Brooks estimates there you go 5,000 staff years of effort to produce
[00:04:11] the operating system for IBM's 360 series computers 5,000 man years nobody
[00:04:17] is going to do that sort of thing very often certainly not for every new type
[00:04:20] of hardware or for every new class of application so where he is that software
[00:04:26] is the smartest guy in the whole show and to me this conveys this picture of a
[00:04:30] great wall of software up there that here he is come to get anything done the
[00:04:34] god of eunuchs anyway if you stop to look many many operating systems seem to spend at his height
[00:04:41] fraction of their time and effort not in helping you but in impeding you in making your job
[00:04:47] difficult sort of providing obstacles to be overcome when ken thompson and dennis ritchie
[00:04:51] started building the unix system they found a structure which simplified when ken thompson
[00:04:59] to dennis ritchie between computers and people oh i know richie were aiming to keep their system
[00:05:05] simple and they found there they are primitives that enabled them to do a great deal with a very
[00:05:10] few primitives what a bunch of nerds the unix system is made up sort of of three layers if you
[00:05:15] like the central layer the kernel is the thing that controls the resources of the machine then
[00:05:21] wrapped around that it is is it not conceptually is something called the shell which is the
[00:05:26] interface between most users and the kernel part it sits there and waits for you to type commands
[00:05:31] at it and then it interprets them and then around that sort of a yet another there's the shell guys
[00:05:35] useful programs this is still a useful video compilers for programming languages and document
[00:05:41] formatting programs it took two days to render that graphic by the way and what you can do is
[00:05:48] to think of these unix system programs basically as in some sense the building blocks with which
[00:05:54] you can create things building blocks the thing that distinguishes commands from many other pipes
[00:05:59] the degree to which those building blocks can be glued together in a variety of different ways
[00:06:04] not just obvious ways but in many cases very unobvious ways to get different jobs done that's
[00:06:10] what made these that's what made units brilliant brilliant it's so funny because it's so common
[00:06:15] now fundamental contribution that the system is so common now take we take it for granted
[00:06:20] It's a bunch of programs, two or more programs, and stick them together end-to-end so that the data set would close from the one on the left to the one on the right.
[00:06:27] And the system itself looks after all of the connections, all of the synchronization.
[00:06:31] Standard error and standard error.
[00:06:33] It's a part of every computer ever built since then.
[00:06:36] And it had to be invented.
[00:06:39] Let me give you an example of how this works.
[00:06:43] My favorite quote is coming up.
[00:06:46] is used a lot for document preparation kinds of things programs for helping you type letters or
[00:06:53] produce technical papers or write books in all of those things of course people when they're
[00:06:58] typing into machine make spelling mistakes so let's see how we could use some of these building
[00:07:02] block notions in practice to help you develop a program for finding spelling mistakes suppose i
[00:07:07] take a sentence this is a sentence which is in a paper that's going to show us how to do unix
[00:07:13] with those boots
[00:07:14] some years ago now
[00:07:15] all the greatest geeks are like outdoors guys
[00:07:19] couple of spelling mistakes in there
[00:07:20] now suppose that we wanted to find
[00:07:22] the spelling mistakes using
[00:07:24] we gotta find those spelling mistakes
[00:07:25] well basically what we would do
[00:07:27] the simplest thing I can think of
[00:07:29] is to split
[00:07:30] Alexa
[00:07:30] sentence there
[00:07:32] into words
[00:07:33] how do I spell
[00:07:35] the words against a dictionary
[00:07:36] and every time we find a word
[00:07:37] which is in that sentence
[00:07:39] but not in a dictionary
[00:07:40] it's at least a plausible contender
[00:07:41] for being a spelling mistake
[00:07:43] I know he could wheel it out, which is what I'm saying.
[00:07:45] Gluing together existing Unix programs.
[00:07:52] He means commands.
[00:07:54] There's a pipe.
[00:07:57] Look at that prompt.
[00:07:58] I want to make a prompt like him.
[00:08:00] All right, wait.
[00:08:00] I'm going to make my prompt like his prompt.
[00:08:03] He simplified his prompt for you guys.
[00:08:07] He didn't want to confuse you.
[00:08:09] I for input.
[00:08:11] There.
[00:08:13] doesn't have any capitalizations and so words like bell and unix now i have ken richie's which
[00:08:18] show up as spelling mistakes unless i did this are ken thompson i'm ken thompson's next thing
[00:08:22] i want to do my dictionary make it blue make it blue yes dictionaries are oh gosh so it's a lot
[00:08:27] easier for me to compare the words of my document to the words in the dictionary if they're sorted
[00:08:33] so i'm going to run them into sort all right how's that and finally if you look at it carefully it
[00:08:41] doesn't show up very easily. Oh man, it's too dark. But there are in fact, there is a duplicate word
[00:08:47] there. Systems appears twice. And in a real document, words like T-H-E would show up many
[00:08:52] times. So we'd like to get rid of duplicates. So let's throw that through another program called
[00:08:56] Unique. That has a U and an E on the end. What we've done so far is we've got the words of my
[00:09:01] document, in this case the sentence, one word per line, lowercase, neatly sorted, and all of the
[00:09:07] duplicate words thrown away, so there's only one word, one instance of each different word.
[00:09:11] And then what I'm going to do is run it into one last program called Mismatch, which will
[00:09:16] simply print all of the words that came down this pipeline and print out the ones that
[00:09:22] were in...
[00:09:23] I'm going to use RGB can, is that okay?
[00:09:24] So what we have here is five separate programs cooperating to do this job, and in one giant
[00:09:35] pipeline.
[00:09:35] Now, if you look at the list that came out, you'll see that, indeed, we got laboratories and provide, which were our two spelling mistakes.
[00:09:40] Of course, we got two other words as well, and this tells you not only what's good about the approach, but also what's bad about it.
[00:09:48] Timesharing is not a spelling mistake, but it's a perfectly fine example of technical jargon, the sort of thing that means something to everybody in the computer business.
[00:09:56] It means nothing whatsoever to people who are not computer types.
[00:09:59] In other words, Unix is a fine example of something that's not going to be found in a normal dictionary.
[00:10:05] Uh-oh.
[00:10:05] So, what do we do?
[00:10:06] First, we take the misspelled words and we go back to the original document and we correct them so we don't have any spelling mistakes.
[00:10:13] Secondly, we take the words that, like timesharing and Unix, that are not spelling mistakes but which showed up here,
[00:10:19] and we put them back into our dictionary so that the next time somebody has a document that contains Unix or timesharing,
[00:10:26] they don't show up as spelling mistakes.
[00:10:27] So we've not only done our own job, but we've improved the tool that we're using in the process.
[00:10:33] So you notice that I did that whole job without writing any programs at all.
[00:10:36] The whole thing is cobbled together out of programs that already existed.
[00:10:39] And all I did was to use the fact that the system provides this mechanism of the pipeline
[00:10:44] so that I can take programs and stick them together one after another to get my job done.
[00:10:48] And I think this is one of the reasons why the system is so productive,
[00:10:52] that there's a large collection of things that people have already built that we use.
[00:10:58] And as we build our new things, then they become part of the repertoire.
[00:11:02] It's the Unix philosophy, people.
[00:11:04] Not build some big, massive, piece-of-crap program
[00:11:09] that can load Node.js plugins.
[00:11:11] Ooh, pattern-matching, guys.
[00:11:16] Algorithms.
[00:11:19] By studying automata and language theory.
[00:11:26] Automata is a big old word.
[00:11:29] That'll scare them.
[00:11:32] take this knowledge and package it in the form of unix programs and we can spread these unix
[00:11:38] programs the entire community very quickly very quickly yeah they're teletypes
[00:11:46] man so much money in there serious swagger unix systems has many features which oh here we go
[00:11:54] make it easier for this is this is my favorite quote coming up these include here's my favorite
[00:11:58] quote formatless files the hierarchical directory structure the ability to pipeline the output of
[00:12:06] one command as the input of another creator of c device independent io all of these things
[00:12:13] considerably easier than on most other systems the heart of the system is really the file system
[00:12:21] everything's a file in unix and everything's a file one of the reasons the system works
[00:12:27] as well as it does is yeah you do and by that guy and that guy and many systems you have to
[00:12:32] say an awful lot about a file he actually can still alive he helped write where it is and how
[00:12:37] big and unicode what kind of information it's going to he was on the go project all kinds of
[00:12:42] like and basically completely irrelevant here you don't have to do any of that the file is as big as
[00:12:48] it is it doesn't matter where it is as long as you know what it's called and so you basically don't
[00:12:53] have to think of any of those complexities that you have in other systems when you want information
[00:12:58] in the file you put it there when you want it back you get it out again and you don't have
[00:13:01] to think about size or number of records or number of fields or anything like that
[00:13:05] for most purposes it's utterly wrong a file is simply a sequence its main attribute is its size
[00:13:15] by contrast in more conventional systems i think i got this wrong uh file has dozen or
[00:13:20] so attributes to specify or create a file it takes endless amounts of chit chat if you want
[00:13:26] a unix system file you simply ask for a file i'm sorry he looks so scary wherever you want a file
[00:13:31] yeah i'll give you like the unix system consists of a hierarchy of directories a directory is
[00:13:37] simply a file that contains the names of either other directories or files and this whole thing
[00:13:43] goes wrong when you log into a unix system sorry normally you're sitting in a place that's called
[00:13:48] your home directory or your user's directory and i can say pwd which means print the name of
[00:13:53] pwd where i am it says at the moment that i'm in user still relevant guys that's where i start when
[00:13:59] i log in now i can go up a level in that i can change it parent level and now if i print my
[00:14:07] working directory i'm in slash user and i can go up one more level to the root of the whole file
[00:14:12] system let me go back down to bwk and i can list the direct the files that i have in that directory
[00:14:19] and i find there among other things a directory called tv and i can list the files that are there
[00:14:28] and i'll find among other things the sentence that we printed in the spelling mistake finding program
[00:14:34] let me look at that and sure enough look at that see look he alias p to echo hierarchy
[00:14:39] you see that possible for users to organize information into a total grouping and to go up
[00:14:46] or down quickly and easily the unix system interface for most people is through a program
[00:14:53] called the shell or the command interpreter basically it's simply a program the command
[00:14:57] interpreter watches what you type and he does that stuff for his time to run particular programs
[00:15:04] he's really making sense the way he talks running programs the programs that you run
[00:15:08] are actually just the names of files in the file system the shell searches in the file system in
[00:15:14] a particular way to find a file whose name is the name of the program that you think you're running
[00:15:19] and it yeah come on give me my favorite quote where's my quote i'm gonna have to watch it and
[00:15:22] i'm gonna like mark it possible for you as a user just by executing a program to tell
[00:15:28] how that particular program look at that look at that swagger it might have been written in
[00:15:32] Look, it has a keyboard on his lap.
[00:15:36] Let's go if you hear the spinners of smoke expression.
[00:15:46] All put in a single file.
[00:15:48] Hear yourself.
[00:15:52] There you go.
[00:15:58] Ooh, look, here we go.
[00:16:02] using a pipeline facility using a pipeline facility the number of big
[00:16:11] words being used all of these commands in a file for simple things we use all
[00:16:16] the time when I type the name of that file I want you to execute the commands
[00:16:21] that are inside execute the commands here's an example we have a program
[00:16:26] called spline which fits uh curves to a set of data points and i've got a set of five data points
[00:16:35] that we're going to see what the curve looks like i'm going to run spline through a program that
[00:16:41] turns this is pretty i was impressed by this i'm going to run that through a special program
[00:16:47] that turns the graphic language into uh something specific for this terminal i only need to type
[00:16:55] probably blow your terminal today because inside the file plot is this
[00:17:00] she has a dollar sign check it look at this isn't that cool actually plots it
[00:17:06] on the terminal everything did you just hear her not the dot sh suffix and you're
[00:17:16] doing things that are not the interpreter space or Python space
[00:17:22] makes our life much easier and allows us to tailor our environment for the way we want to work.
[00:17:27] Yeah. Oh, here we go. Here we go.
[00:17:29] Another nice feature of the Unix programming environment is the concept of input-output
[00:17:33] redirection. Normally, when you type a command, the output from it goes to your terminal and the
[00:17:40] input comes from your keyboard. It's so funny how relevant this is.
[00:17:42] However, the shell can be told by a simple notation that when you run a program, you wish
[00:17:47] the output to be directed into a file or that the input be taken from a file for
[00:17:52] example to print the output of my spelling program this is like this is
[00:17:55] like high-end corporate training right they probably had a line printer to pay
[00:17:58] to watch this terminal all I have to do to do shell redirection say my spell
[00:18:03] my spell sentence greater than greater than device line printer there I'm gonna
[00:18:07] do it I want to do it sentence and the output goes into a file what looks like a
[00:18:11] file except that it's actually a file that causes the line printer to spring
[00:18:14] but I don't have my line printer attached device on the line printer I could send it to my any
[00:18:21] systems redire audio of input and output is literally impossible because the programs have
[00:18:27] wired into them the notion that they have to read or write the user's terminal I don't even
[00:18:32] know way to matter otherwise we don't have to do that here that is not the case here any programs
[00:18:39] Tmux is my window manager.
[00:18:40] Because the input and output redirection is handled not by the individual program, but by the shell.
[00:18:46] And so that way it applies to all programs without any exception at all.
[00:18:49] And in fact, this goes a little further than you might expect,
[00:18:52] because not only are parts of the disk files as they are in the system,
[00:18:58] but in addition, the I.O. devices, the peripheral devices connected to the computer are also files in the file system.
[00:19:07] For example, the line printer and the tape drive
[00:19:09] and even the thing that dials telephone numbers
[00:19:10] are all devices in the file system.
[00:19:13] Isn't that cool?
[00:19:14] The same program that will copy information
[00:19:16] from one disk file to another disk file
[00:19:18] will also copy information from a disk file
[00:19:20] to the line printer
[00:19:21] or from the magnetic tape drive to the printer.
[00:19:23] Watch.
[00:19:24] I can use a FIFO.
[00:19:26] Echo.
[00:19:28] Comes the guy who reads from the teleprompter.
[00:19:37] systems development dennis ritchie created the c language c is a very nice high level language with
[00:19:43] many modern program right there from his own mouth what did he call it c is a very nice this is going
[00:19:52] in my quotes this is going in my quotes right there c is a very nice high level language
[00:20:00] in 19
[00:20:04] sex whatever this is 70
[00:20:06] okay wait that's gotta go in my
[00:20:08] quotes where's my quotes
[00:20:10] I gotta put that in right now
[00:20:12] I'm like I know
[00:20:14] for the win
[00:20:16] quotes Dennis Ritchie
[00:20:18] wait here we go
[00:20:22] C is a very nice
[00:20:26] you heard his own mouth
[00:20:28] say it
[00:20:29] it was back then it was like assembly oh yes he did this is like c is a very nice high level language
[00:20:42] tennis ritchie did i spell his name right i don't want to get it wrong i think i did
[00:20:52] i think i got it wrong i feel bad i should know i mean no disrespect he's dead now but
[00:20:59] is it see i you can tell thank you for that jenny
[00:21:07] you probably know him or somebody probably knows him it's gonna get mad at me
[00:21:12] there we go dennis ritchie uh they made java to be a higher level language than c
[00:21:18] yeah it got higher every year
[00:21:20] I mean you got to understand
[00:21:21] they wrote C to write
[00:21:24] Unix
[00:21:25] yeah that's a
[00:21:28] fact they
[00:21:29] wrote the first version of Unix
[00:21:32] entirely in assembly
[00:21:34] think about
[00:21:36] that for a second they wrote the
[00:21:38] first version of Unix
[00:21:40] entirely in assembly
[00:21:42] and they
[00:21:44] they're like man we can't do this and then
[00:21:46] they wrote the C language
[00:21:48] to write Unix
[00:21:50] and they wrote Unix
[00:21:52] with C because it was much
[00:21:54] higher level than assembly.
[00:21:56] I gotta hear it again though.
[00:22:00] Here it comes.
[00:22:02] Magnetic tape drive. We saw those yesterday.
[00:22:06] Good operating system. Pause.
[00:22:12] It's easiest.
[00:22:16] Along the way in the course of the Unix system's development, Dennis Ritchie created the C language.
[00:22:21] C is a very nice high-level language with many of the modern programming constructs in it.
[00:22:27] The thing that's very important about it is that it lets you avoid the details of the machine when you want to.
[00:22:35] I got foiled. I was foiled.
[00:22:38] Ritchie didn't actually say that.
[00:22:40] This guy said it, who is probably important that I don't know.
[00:22:43] Damn it.
[00:22:46] Oh, I cannot do the quote attribution.
[00:22:49] My quote attribution is invalid.
[00:22:51] Who is this dweeb?
[00:22:55] This pedantic bearded eunuchs looking down at me, dweeb.
[00:23:01] He has a name.
[00:23:04] Wait, where are we right now?
[00:23:06] I'll come back, I promise.
[00:23:07] 1946.
[00:23:09] Okay, so.
[00:23:10] John R. Mashie.
[00:23:15] I should probably know who he is, but I don't.
[00:23:17] John R.
[00:23:21] You think Linux users are bad?
[00:23:25] Talk about 1970s C programmers.
[00:23:28] You think Arch users are bad?
[00:23:30] Some poor hairy guys.
[00:23:33] New Dennis Ritchie.
[00:23:40] I've been defeated.
[00:23:42] I was so defeated.
[00:23:44] John Mashey, he's a big deal.
[00:23:45] You're going to prove to me that he's a big deal
[00:23:47] and I'm going to feel like shit.
[00:23:48] John Mashey, 1946.
[00:23:52] Director and entrepreneur.
[00:23:55] PhD in computer science.
[00:23:57] Of course he does.
[00:23:58] That's why he talks like that.
[00:23:59] The assist assembly language teaching software.
[00:24:02] Does this still exist?
[00:24:04] I want to use it.
[00:24:05] He worked at PWB Unix operating system
[00:24:08] at Bell Labs from 283.
[00:24:10] Authoring to PWD Shell.
[00:24:14] mashy shell. There's a mashy shell.
[00:24:16] Silicon Valley, of course.
[00:24:18] Jeff
[00:24:20] Goldblum. He kind of does.
[00:24:22] He joined MIPS.
[00:24:24] Oh, wow. He was working for MIPS.
[00:24:25] Okay. MIPS Risk Architecture. I bet
[00:24:28] Dennis would know him. We should probably talk to
[00:24:30] Dennis. He could do similar work for Silicon
[00:24:32] Graphics. Holy cow. He's a Silicon
[00:24:34] Graphics guy. A Numa Flex
[00:24:36] Modular Computer System Numa Link
[00:24:37] ended as VP and she's scientist.
[00:24:40] Mash was one of the founders
[00:24:41] of Spec.
[00:24:44] AMCM, IEEE Micro, Hotchips Venture Capitalist, of course he did, and a trustee of the Computer
[00:24:53] History Museum in 2008.
[00:24:54] Well, that's nice.
[00:24:56] Lifetime Achievement Award for Musenix.
[00:24:59] Holy cow.
[00:25:00] That's awesome.
[00:25:03] Skeptical Inquirer.
[00:25:05] He sounds like a skeptical.
[00:25:07] Global Warming.
[00:25:10] Man actually blogs on, oh wow, he's still blogging.
[00:25:14] Hey, let's go read his blog.
[00:25:15] Wait.
[00:25:17] Founded him to the blog.
[00:25:21] Global Warming.
[00:25:22] Okay, but I want to read it.
[00:25:23] I want to read the blog.
[00:25:24] Oh, there it is.
[00:25:26] Please be up.
[00:25:29] There it is.
[00:25:30] Wow, so Mashie is still around.
[00:25:34] Look at that.
[00:25:35] Thursday, June 18th.
[00:25:37] Well, I know because Thompson is in, I mean,
[00:25:41] still around.
[00:25:43] i hope they're watching this they're gonna like say bad things about me i don't mean any
[00:25:48] disrespect guys you have no idea how grateful we are for your work seriously we're just having fun
[00:25:55] uh so so yeah and then you have so almost everyone has some kind of involvement with software
[00:26:04] software they are actually producing software and that is their job or they are you can almost use
[00:26:10] this video as a training video about how to hold your body if you want everybody to think they're
[00:26:16] looking down on you everyone else has some kind of involvement with it fact that's one of our
[00:26:21] worst problems today there is a crying need for useful software to do he innovated use of the
[00:26:27] dollar sign seriously that's pretty that's pretty cool jenny keeping large amounts of software
[00:26:34] working and keeping it working in the face of change is a big job takes a lot no mouse there
[00:26:39] to do this now software is different from hardware when you build hardware and send it out
[00:26:46] seriously seriously seriously do you see it's almost like if you wanted a training video about
[00:26:51] how to to if you want a condescending body language training video this is it watch how
[00:27:00] he shakes his shoulders i mean watch this watch how he holds himself takes a lot of skilled people
[00:27:06] to do this now software is different from hardware when you build hardware and send it out uh you may
[00:27:14] have to fix it because it breaks but you don't demand every he's like oozing i am smarter than
[00:27:21] you you don't demand that a piece of hardware suddenly do a completely different function
[00:27:26] people do that of software all of the time all of the time fully pronounced
[00:27:31] Changes, enhancements, new features that people find necessary once they get used to a system.
[00:27:38] In other words, we put the system out there, people get used to it, their jobs change,
[00:27:43] they come back with more demands for different sorts of features in the system.
[00:27:48] The result is there's no way to get perfect requirements in the first place.
[00:27:52] And that means that we have to build the software to be very change-tolerant
[00:27:57] because we do not want to throw the software away the year after we wrote it i don't i don't know
[00:28:02] what i like more the the guy who reads like with with literally five second pauses off the unix
[00:28:09] teleprompter who has like a sort of like a a friendly demeanor the guy who's like talking as
[00:28:16] fast as he possibly can down to everybody there are a couple ways to do that one is to make the
[00:28:23] The software is fairly clear and easy to read and understand and change.
[00:28:28] And you do that with some of the current popular structured programming techniques.
[00:28:33] Another way is to write many, many small modules.
[00:28:37] Oh, God, you guys are cracking me up.
[00:28:38] That way, when you have a change, perhaps you only throw out a few small modules or make changes in a few modules rather than in thousands and thousands of lines of code.
[00:28:48] Thousands and thousands.
[00:28:49] in the computing business is trying to raise the level at which we work so that a programmer
[00:28:55] can write a few lines of code this is this is what i want to do okay if in my in my imaginary
[00:29:03] fictional science fiction i would take mr mashy and i would have him meet like oh i don't know
[00:29:09] one of the like one of like the really killer kick-ass coders for for like witcher 3 or
[00:29:15] something like that who's written like thousands of lines of code and and just have them like talk
[00:29:21] to each other oh that would be so funny it's like okay who can who can out con let's the
[00:29:34] condescension it's like okay in this corner we have and over here we have okay oh
[00:29:45] Oh, the condescension's coming up.
[00:29:47] The levels are coming up.
[00:29:49] It's a condescend-off.
[00:29:52] Oh, Neal Levis, we're fighting about how to figure out calculus.
[00:30:00] That's how routinely taught to high school kids.
[00:30:02] Right, you know, but it's the kind of thing.
[00:30:06] Yeah, we need this kind of stuff.
[00:30:09] I'm not saying we don't need to make.
[00:30:10] many instructions in the machine that way when changes need to be made one just changes a few
[00:30:16] lines of code i meant to go back here and i forgot to do that because i was having so much fun
[00:30:19] watching them in the mythical man month programmer to use if the programming language fits with the
[00:30:27] style of the system the pauses so along the way in the course of the pauses okay we're almost done
[00:30:33] i gotta go to bed c is a very nice high-level language with many very nice high-level language
[00:30:39] the thing that's very important about it is that it lets you avoid i love new york in a corner
[00:30:47] when you want to but when you need to and sometimes when you're writing an operating
[00:30:51] system you really do need to you can get at the because i wrote one and control everything but
[00:30:57] you're not forced to do that and that's important because that means you can write operating systems
[00:31:02] in this language and still have
[00:31:04] something that can be portable
[00:31:06] to other machines
[00:31:07] the Unix has been moved to many many
[00:31:10] different kinds of computers
[00:31:12] again that means that people
[00:31:14] can ignore the details
[00:31:16] port
[00:31:16] wait wait wait
[00:31:19] so portable
[00:31:22] portable cuts to
[00:31:24] portable cuts to that
[00:31:26] port
[00:31:28] port
[00:31:31] i know no it's not it's like portable cuts to this thing man
[00:31:37] it's like two-bit color it's got it's green it's got screen burn in
[00:31:47] but it's portable it's got five cords coming out of it an r a g and a b it's actually no it doesn't
[00:31:57] even have RGB. Look at the pencil
[00:31:59] shirt over here. Look at this thing, man.
[00:32:01] It's like an old-school
[00:32:03] phone right here. I mean, I'm just having
[00:32:05] fun, but, you know, I lived through
[00:32:07] that time, so that's why I can laugh.
[00:32:08] It's the 80s portable event the size of a large
[00:32:11] suitcase.
[00:32:11] Oh, God.
[00:32:13] Many, many.
[00:32:17] Again, that means that
[00:32:19] people can ignore the details
[00:32:21] of what a machine
[00:32:23] is underneath and get on with
[00:32:25] their job. Dude, she's like...
[00:32:26] No, it's not a spreadsheet.
[00:32:28] She was writing an assembly.
[00:32:30] She was writing an assembly.
[00:32:32] Yes.
[00:32:35] Cool Retro Term.
[00:32:38] I actually did a video of all the Cool Retro Terms.
[00:32:42] They're super fun.
[00:32:44] I did that in December.
[00:32:46] You know what you can do with Cool Retro Term?
[00:32:49] You can run Tmux from another window and nobody will know.
[00:32:56] Oh my god, look at the monitor!
[00:33:03] Algol, Lisp, Fortran, Lisp, Basic. Almost every language you can think of exists on some Unix system somewhere.
[00:33:09] What's important about the Unix system is not so much what Richie and Thompson put into it, as what they were able to leave out of it.
[00:33:15] I wonder what they're actually saying, because they know I'm being filmed.
[00:33:18] Rather than produce a large number of primitives, each one complex, they were able to choose a small number of simple primitives,
[00:33:25] which could be fitted naturally together to accomplish complex tasks.
[00:33:30] Well, he made C, so he just may be a center of color.
[00:33:33] The video. Yeah, it is, actually.
[00:33:40] For example, as the scale of integration...
[00:33:42] Look at how fast the screen draws.
[00:33:44] This is...
[00:33:45] This actually blew me away.
[00:33:53] Yeah, we're gonna, I'm kind of over this, but, look at how fast it takes the screen to draw.
[00:34:01] Both invented unix, yeah, top mix, this is actually super cool, so, okay, what did he say?
[00:34:21] Using shell what?
[00:34:22] Using shell what?
[00:34:24] Did he say functions?
[00:34:29] Procedures.
[00:34:35] Do you guys even know what one is?
[00:34:36] Procedures.
[00:34:38] Pause.
[00:34:45] Steve Johnson is one of the people who has been involved in this effort.
[00:34:48] This code is actually pretty cool.
[00:34:52] How's it going, Cypher?
[00:34:53] He's doing logic circuit designs.
[00:34:56] This guy is awesome.
[00:35:00] He actually...
[00:35:04] They took a program and they made it so that it would automatically find the best position for the logical circuits on the circuit board.
[00:35:12] So they wrote code to find the best place to plot where the circuits on the circuit board are going to end up.
[00:35:19] Like, back then.
[00:35:20] That's like, that I still think that's, it may have taken forever for the thing to render.
[00:35:23] But, he doesn't have a beard.
[00:35:28] Oh, okay, now I figured it out.
[00:35:31] He's a developer, guys.
[00:35:33] It's like Ganesh and Guilfoyle.
[00:35:37] Dinesh and Guilfoyle.
[00:35:38] Yep, he's Dinesh.
[00:35:42] This is Dinesh.
[00:35:44] This is not Guilfoyle.
[00:35:46] Guilfoyle is the other guys.
[00:35:50] Except for the guy who made C.
[00:35:52] But he kind of expands the bar.
[00:35:54] Because he made C so he could make Unix, you know, with the other guys.
[00:36:00] He has no tie, though.
[00:36:06] More's love would be slower without it.
[00:36:11] Yeah, it's guys. It's pretty. Silicon Valley is pretty rated M. Here we see the
[00:36:16] Boolean equations
[00:36:19] Down here we have the equations for the I can't see anything on that screen
[00:36:27] Some I don't I don't I think he's the least stoned in them all in the middle. We have some
[00:36:37] No, I don't guys Silicon Valley actually makes me cringe. I love Silicon Valley. Don't get me wrong, but there
[00:36:45] There are some bits in Silicon Valley that the whole time I'm like going oh my god
[00:36:51] Do I really have to watch this? It's like so out of bounds. I mean, it's like
[00:36:55] Not fun to watch so I can't know
[00:36:58] Now wait till you're in college
[00:37:01] And then watch it
[00:37:04] it didn't know he did not blink he definitely did not blink like I mean
[00:37:10] seriously you'll you'll you'll you'll you'll be happy you waited I mean there
[00:37:14] is some stuff in that show that it's just so cringy in front of the first
[00:37:18] scene actually there's there's some dialogue that's not very good you gotta
[00:37:21] understand the people who wrote Silicon Valley are the same people who wrote
[00:37:25] Beavis and Butthead for MTV yeah you guys know Beavis and Butthead yeah so
[00:37:33] So, yeah, yep, yep.
[00:37:37] Who want to put up the ads of free account?
[00:37:42] We're almost done.
[00:37:44] We would like the two inputs on the left side.
[00:37:46] Oh, yeah, that's true, you could.
[00:37:48] The carry in on the bottom.
[00:37:49] I can't see anything.
[00:37:51] The carry out on the top and the output on the left side.
[00:37:55] And I'm pretty sure he didn't use Emacs to edit that.
[00:37:58] The input equations first have to be processed.
[00:37:59] This just makes me want to learn logic circuits.
[00:38:01] So that they can be more easily represented.
[00:38:03] That's the
[00:38:05] Simpsons guy, right?
[00:38:07] Nice.
[00:38:10] See, you guys know this stuff.
[00:38:12] I don't.
[00:38:13] Yeah, similar.
[00:38:14] Yak?
[00:38:18] Do you guys know Yak?
[00:38:19] Lex and Yak?
[00:38:21] Lex and Yak?
[00:38:26] Lex and Yak.
[00:38:29] This is why I like peg parsing
[00:38:32] because it's like the next generation
[00:38:33] when we actually have memory.
[00:38:35] It builds a small finite state machine
[00:38:37] which is able to control
[00:38:39] the actions of the program
[00:38:42] which reads the input.
[00:38:43] That's how they would write languages.
[00:38:44] He dropped it from the year 2020.
[00:38:50] Yep, YACC.
[00:38:53] Yep, Lex and Yak.
[00:38:54] There's peg and leg now, by the way.
[00:38:58] It's then necessary to worry
[00:39:00] about the geometric
[00:39:01] layout of the circuit.
[00:39:03] This is done in the next two
[00:39:07] portions of Elgen.
[00:39:09] The first program worries
[00:39:11] about the ordering of these columns.
[00:39:14] I love this guy, but you can tell
[00:39:15] he's saying, can I please just go back
[00:39:17] to coding?
[00:39:18] Can you
[00:39:21] please take the camera away?
[00:39:23] I really just want to code.
[00:39:25] What is in fact an extremely difficult problem
[00:39:27] in theory.
[00:39:29] after the columns have been ordered then the tracks where the signals run are laid out as well
[00:39:36] it's pretty cool though this program he wrote is pretty cool for the time
[00:39:40] for the time since we now have the circuit designed and it's simply a question of realizing
[00:39:46] it with the particular rules for our fabrication process uh and that is done by a fourth program
[00:39:53] did you see him did you see him he looked off camera we have an example he looked off camera
[00:39:57] of taking a very complex
[00:39:59] problem, dividing it into pieces
[00:40:01] representing each piece
[00:40:03] with a separate program
[00:40:04] and then using the facilities
[00:40:07] of the Unix system to glue the pieces
[00:40:09] together into a coherent whole.
[00:40:11] Computing is going to be more and more
[00:40:15] interwoven with people's lives.
[00:40:17] That was the greatest comment ever.
[00:40:19] You guys missed that.
[00:40:25] That's the best comment ever. I've got to pull that back up.
[00:40:27] that that perfectly captioned that thought that totally perfectly captioned it where is this was
[00:40:35] the gym we're not giving your your bonus scotch unless you finish your film for marketing no
[00:40:42] seriously look look look look at his like watch this watch his like his like his watch him look
[00:40:51] off camera like he's looking for the dog treat i swear to god he does he pulls a straight up sam
[00:40:57] our dog when the dog is like looking
[00:40:59] away is like okay we done now
[00:41:00] watch just like right here
[00:41:03] so great here
[00:41:05] come on come on
[00:41:06] so once again we have an example
[00:41:09] of taking a very
[00:41:11] complex problem dividing
[00:41:13] it into pieces representing
[00:41:15] each piece with a separate program
[00:41:17] and then using
[00:41:19] the facilities of the unix system
[00:41:20] to glue the pieces together into a coherent
[00:41:23] whole again can we stop
[00:41:25] now computing is
[00:41:27] It's going to be more and more interwoven with people's lives as the years go by.
[00:41:30] Oh god, that's so much funny.
[00:41:32] So computer technology is going to have to evolve to be easier for people to use.
[00:41:35] Someone's like...
[00:41:36] The Unix system is not the end of the road in this regard.
[00:41:39] But I think it's a good step along.
[00:41:41] Oh.
[00:41:41] Yeah.
[00:41:43] Oh, look at this graphics.
[00:41:45] I mean, this is pretty amazing.
[00:41:48] 3D animations.
[00:41:49] Dude, this was not CGI.
[00:41:51] There's no, like, green ping pong balls glued all over people.
[00:41:57] He's like real 3d
[00:41:59] He's definitely Carl Sagan. Oh my god. He's such Carl Sagan. So I said you have to watch the beginning when he when he has like a
[00:42:05] five-second pause
[00:42:07] In between every line on the on the VT 100 teleprompter that he refuses to like memorize
[00:42:14] He's like waiting for their text to draw next line. Oh
[00:42:24] all right well that was fun i'm going to bed because i want to have a nice sunday um
[00:42:30] uh i stepped away from the mic to breathe i don't i probably should i'm sorry did i breathe
[00:42:37] in the mic and hurt your ear what are you talking about yeah that guy all right guys that was a lot
[00:42:44] of fun we made it all the way through the whole movie how long was that 27 minutes wow that's
[00:42:50] got to be that's got to be a tradition that is definitely got to be a tradition we have to make
[00:42:55] we have to make more funny jokes for it so like get your jokes ready and we'll like have like some
[00:43:00] special day you know what you know what when is the anniversary of the creation of of eunuchs so
[00:43:06] we can do it on that day that would be that would be fun this is a great video too by the way it's
[00:43:11] not one we're gonna watch right now but and here's uh brian kernigan this is this is the same guy
[00:43:18] oh my god the theme of today for this silly task so then i turned that's brian kernigan
[00:43:24] there's an image that's the same guy that was in the video
[00:43:28] that's him no wait they get that right yeah that was the guy with like the
[00:43:39] holy cow wait wait wait wait
[00:43:42] yeah we need to do mystery science i'm telling you we need to do we need to do tech mystery
[00:43:49] science no londay's londay song good night let me see if i can find
[00:43:56] wait wait wait wait wait wait wait i want to find i want to find
[00:44:08] not mashing we don't want to see him
[00:44:11] anymore wait
[00:44:12] that's it i think
[00:44:15] that's him which one is which
[00:44:16] they don't say
[00:44:19] anything they don't let the coders talk
[00:44:20] they don't let the coders
[00:44:23] talk apparently
[00:44:24] i think
[00:44:31] i swear i think that's him
[00:44:33] i think this is
[00:44:35] him but i don't know do you guys know
[00:44:36] Thompson and Ritchie
[00:44:42] Oh wait that's not
[00:44:44] That's Kernighan
[00:44:44] What am I talking about?
[00:44:45] Ken Thompson
[00:44:49] No one of them is Kernighan
[00:44:52] One of these guys is Kernighan
[00:44:53] I think that's him though
[00:44:58] I think that's him right there
[00:44:59] I think that's him
[00:45:01] Is that Ken?
[00:45:03] Yeah
[00:45:04] Many aspects of the interactions between computers and people.
[00:45:07] Well, that's Ken Ritchie.
[00:45:08] That one I knew.
[00:45:09] I don't know why I blew that.
[00:45:10] So that means he's not Kernighan.
[00:45:12] That's not Kernighan there.
[00:45:14] Or is it?
[00:45:16] This is definitely Ken Ritchie.
[00:45:18] I recognize him because I remember seeing his kind of thing.
[00:45:21] Ken Ritchie.
[00:45:24] I have to use a graphic browser.
[00:45:27] Kenny Ritchie.
[00:45:28] Kenneth Thomas Ritchie.
[00:45:29] This is not who we want.
[00:45:32] Ken Ritchie, i.e., duh.
[00:45:34] I know, I'm sorry.
[00:45:38] I forget.
[00:45:43] I get these guys all mixed up all the time.
[00:45:47] I really apologize.
[00:45:48] He looks like Charles Smith.
[00:45:50] Brian was earlier in the movie.
[00:45:53] Oh, Brian was earlier?
[00:45:54] Which one was Brian?
[00:46:02] Because I feel like I can get some use out of this.
[00:46:05] There's Mashie.
[00:46:07] We don't know who that guy is.
[00:46:09] That's Ken Thompson right there, is it not?
[00:46:13] I kind of want to know.
[00:46:17] It's a Bob Raid.
[00:46:20] Who's coming?
[00:46:22] Hi, guys.
[00:46:24] We're just watching the Unix OS and making fun of it.
[00:46:26] This is Kearney.
[00:46:28] Okay, that makes sense.
[00:46:30] Now, yeah, I definitely recognize him now.
[00:46:32] i don't know why i mix those guys all up so kernigan so here he is here and here he is here
[00:46:40] he hasn't changed at all and he's going to tell us why we should all use awk and nothing else ever
[00:46:45] yeah but he hasn't changed much he's still the same guy and then so that that leaves uh and he
[00:46:53] yeah he lost weight a little bit i wish i could let some weight myself because he's sitting as
[00:46:58] stupid oh people okay um what else we got so i i have to i have to put i've i have gotten these
[00:47:09] guys mixed up so much through my whole life because their names come up all the time so like
[00:47:14] ken thompson uh ken thompson was one of the guys who helped rob pike uh on go
[00:47:24] since Ted.
[00:47:27] I don't know.
[00:47:29] You're going to get in trouble.
[00:47:30] Don't say stuff like that.
[00:47:31] I agree, but...
[00:47:33] Ken Thompson and Rob Pike
[00:47:37] and Rob Greismer.
[00:47:38] So, this is Richie here
[00:47:41] and this is Thompson.
[00:47:43] So, Thompson's the serial killer.
[00:47:45] Ken, we don't mean any disrespect, my friend.
[00:47:52] We just, it just, I hope you can laugh at that.
[00:47:55] So, my stream froze?
[00:48:02] Did my stream freeze?
[00:48:05] I shouldn't have, I hope I didn't freeze.
[00:48:10] Did I freeze?
[00:48:11] I'm sorry if I'm frozen.
[00:48:13] No, oh, okay.
[00:48:22] people keep saying that scare me now i'm like all over the place uh all right so so so let's
[00:48:30] get our guys right let's at least make something educational here the paint had let it back in
[00:48:35] hey bob how's it going um so kernigan um so brian kernigan who made awk
[00:48:45] and C. He and Richie
[00:48:48] made C together, but
[00:48:50] his claim to fame is Auk and I think
[00:48:52] said, but actually
[00:48:54] Kernighan helped with the Unix operating system.
[00:48:56] So I've always
[00:48:58] look, I've known about these guys forever
[00:49:00] but I always mix them up. I
[00:49:02] always, always mix them up. So I'm trying to get my head
[00:49:04] around this since we're doing it. We're having fun
[00:49:06] with them. So here he is. Here's
[00:49:08] Brian Kernighan and he's very
[00:49:10] actually there's a really fun video from him about
[00:49:12] the origin of the word grep.
[00:49:15] Yeah, about where it came from.
[00:49:17] It's on ComputerFile, if you want to watch it.
[00:49:19] And he thinks everybody should still use AUK,
[00:49:22] and I think AUK is disastrous too bad.
[00:49:25] The Kernighan.
[00:49:28] So, okay, so wait, wait, wait.
[00:49:30] Who are these guys?
[00:49:31] Who are these guys?
[00:49:33] These guys.
[00:49:34] Ding, ding, ding.
[00:49:35] For 25 points, who is this dude?
[00:49:39] I'm pretty sure that's Dennis Ritchie.
[00:49:45] yep in fact i almost know it is now that's ken thompson there because he's a serial killer
[00:49:51] see there he is right here ken thompson with dennis ritchie so there's ritchie with no glasses
[00:49:58] here's thompson this is later in the years so thompson actually has done a lot of things
[00:50:03] including uh known for unix the b programming language the bell chess machine apparently he
[00:50:11] made a chess machine plan nine so he actually helped do plan nine with Rob
[00:50:17] Pike and that's Rob Pike did did plan nine if that if that if that thing looks
[00:50:27] similar that's because that's where the Rene French Rob Pike's wife made the
[00:50:32] logos for go grep for president yes Ken so this is definitely Ken
[00:50:41] um and he did uh yeah so he made grep he's the one he made grep and go goes is famous he also
[00:50:50] uh was really instrumental in utf-8 yep there it is um so yeah he plan i'm from bell labs yep
[00:50:59] so so richie richie passed on he was i think he was the primary c developer um
[00:51:09] But yeah, UTF-8, Pike and Thompson had a really big hand in the UTF-8.
[00:51:16] Actually, there's a fantastic email that was sent to one of the email lists from Rob Pike
[00:51:22] describing the creation of Unicode, or at least their modification to the IBM spec that
[00:51:27] they asked for input on.
[00:51:29] And so, as the story goes, I'm really paraphrasing, but Thompson and Pike came up with the whole
[00:51:37] idea of, of, uh, variable, uh, length, uh, Unicode code points, which means you have,
[00:51:45] have like eight, you know, eight bits and then you have like, you know, 16 and so on.
[00:51:52] Actually the original ASCII only had seven bits because it was unsigned. Uh, and then,
[00:51:59] and then, but in order to get the full, uh, complement of Unicode characters we have today
[00:52:04] that include, you know, planes for Klingon and all kinds of things. Uh, they had to have four
[00:52:10] bytes. So, uh, a Unicode character code point has 32 bits. So is that right? So you have four
[00:52:18] bytes. And, um, I think I got that right. That's an int 64. I got that right. Anyway, so they
[00:52:29] actually made it so progressively add more and thanks to them you have your smileys and your
[00:52:34] emojis and we have the entire Chinese language and things like that so you can thank them for it it's
[00:52:40] also why go completely dominates uh when it comes to internationalization uh it's got really really
[00:52:50] great unicode support in fact i am just about to hit that problem in my little rust program
[00:52:55] because I need to iterate over the characters.
[00:52:58] And if I cannot iterate over the Unicode code points independently,
[00:53:02] I'm going to have trouble because I'm going to have to write my own algorithm
[00:53:06] to detect whether, I'm sure it exists in Rust, it has to.
[00:53:09] Because if it doesn't, I'm going to have to write my own algorithm
[00:53:12] by reading each byte,
[00:53:14] seeing if that byte is a part of a Unicode code point plane
[00:53:18] that's bigger than that.
[00:53:19] And if so, read another byte or four.
[00:53:22] That's how Unicode works.
[00:53:25] And if you don't have a library, oh God, yeah, it's crazy.
[00:53:28] If you don't have a library to iterate over it, it's insane.
[00:53:34] And so one of the greatest advantages, since I'm on this kick,
[00:53:38] one of the greatest advantages of the Go language is that the fundamental unit in the entire language is what's called a rune.
[00:53:45] And a rune is automatically Unicode aware.
[00:53:50] So when you for range over, you know, a text field or something, it automatically is Unicode aware.
[00:53:58] And so it will increment appropriately based on that.
[00:54:04] Yeah, or three, right?
[00:54:06] But you have to, if you don't, if you want to actually use characters instead, you know, bytes, instead of runes, you have to, you can go let you cast them.
[00:54:20] So you can cast them as bytes, and then it'll just iterate over the bytes itself.
[00:54:24] And I haven't encountered that in Rust.
[00:54:27] One of the reasons I wanted to do this slug converter is because I want to see how easy
[00:54:34] it's going to be to iterate over individual runes in Rust, and if there's a library for
[00:54:39] that, if it's built in.
[00:54:40] I know it's kind of jumping into the deep end, but it's really important because if you
[00:54:45] can't i'm almost positive it'll be fine but it's supposed to be a low level c like language and one
[00:54:51] of the biggest problems with c c this kind of thing you have to use the library if you don't
[00:54:54] have a library you're screwed because you have to write that algorithm yourself the thrust you can
[00:54:59] turn a string into an iterator of shards with shards yeah but can you can you make them unicode
[00:55:04] aware okay how do you how do you range over a unicode field that's the problem right because
[00:55:11] a unicode so for example if you have an emoji in the middle of your of your string
[00:55:17] um you cannot range over your charts it won't work so you have to be able to detect that one
[00:55:27] of those characters is in it's in a different field because it occupies in fact people don't
[00:55:33] know this about vi and a little bit of fun stuff to know about vi um if you have trying to find
[00:55:39] something that has emojis in it. What do I have that has emojis in it? I think I have some stuff
[00:55:49] here. Give me a second here. I have to set my opacity back. Opacity back to like, I don't know,
[00:55:59] more than that. Eight. How about that? Oh, seven. All right. So, what am I thinking? I'm just going
[00:56:07] go back here all right so if you stack I have some emojis I'm gonna go get you
[00:56:14] guys some emojis here so I have an emoji sheet ancient
[00:56:23] the people that knows but this is actually one of the nicer parts about
[00:56:26] Vim and VI. Nope. Emoji. Unicode code segment. Yep. Yep. Yep. Yep. And that's actually really good. So
[00:56:37] here's a markdown page that I have that has all the emojis in it. By the way, this is why I don't
[00:56:44] ever use Putty anymore. Putty does not have emoji support. Somebody was saying, we don't need emojis.
[00:56:49] There's a sad day when they added emojis to the terminal. And you can tell that this font I'm
[00:56:56] using it's completely the emojis is completely dependent on your font on your system um but they
[00:57:01] do pretty good uh i don't know i don't know jenny that'd be interesting to find out i haven't i
[00:57:06] i only got i only had about about an hour and a half i was doing a hack the box no um i was yeah
[00:57:12] i was doing hack the box and i was i had an ed situation so we learned it like in an hour
[00:57:17] so i still i need to learn more ed uh you know yeah so what i'm trying to show you here see this
[00:57:25] code down here check this am i in the way can you see this down here can you see this right here
[00:57:31] am i covering it up there how's that so you see how um i'm probably right on top of it
[00:57:40] i think i'm probably right on top of it you know what i can do i can actually here i'll fix that
[00:57:45] there we go better so so here we are um so look at this you watch that number jump in fact the
[00:57:53] only time in history that i've ever seen the number jump was when i started editing with emojis
[00:57:59] this little dash that pops in there you see that dash that jumps in there that's showing you
[00:58:07] the actual offset in bytes versus code characters so nine is the number of bytes and four is the
[00:58:17] number of runes so watch position one two three actually three four because and that's another
[00:58:27] thing about these so emojis take two bytes if I got this right yeah and to display emojis take two
[00:58:35] bytes to display uh two two positions two cells two curses cells or whatever um which can really
[00:58:43] missed your terminal by the way i mean i've i've been i've been putting them in blogs before it
[00:58:47] gets really crazy um and then but yeah and then it's but even that it's actually a lot more in
[00:58:52] bytes so as you can see it jumped up nine bytes you see that so it goes from byte two to byte nine
[00:59:02] in one hop in one hop everything else is ten and it all goes up by one after that i wonder how
[00:59:12] much this one is? Yep, four. So that's another. There are some that aren't as big. I'm trying to,
[00:59:20] like this one, I think. Yep, two, eight. So that one's only three long. Yeah, this is UTF-8. All
[00:59:27] this is UTF-8. So you see this one? This one's smaller. See how it's smaller? That one's four.
[00:59:33] That one's three. Wait, wait, wait. This is fun. I've been wanting to do this. So some of them are
[00:59:42] on a different plane uh emojis in the terminal is bad were you the one yeah so so if you go to
[00:59:49] two three you see that look at that it goes from position two to nine that's seven bytes
[00:59:58] seven bytes how can that be seven but yeah oh right because it's because it because in 64
[01:00:11] I can't I can't remember this. I think it's I think it's unsigned. It's an you in 64.
[01:00:17] That's what it is. An unsigned in 64, which is which is.
[01:00:21] That would be to the eighth, right? Yeah, I think I finally got it.
[01:00:28] I'm such a bad. I'm so bad. Dennis last miles. He gets this stuff in his sleep.
[01:00:34] I'm not them. So that just that's interesting because this one is not as big.
[01:00:39] look you see that that one's not as big this one only goes up that one goes from two to six so
[01:00:47] that's just four um that's only four four bytes and this one is seven bytes because well yeah
[01:00:59] well we know that's due to fate but what i find interesting is that this one is different
[01:01:02] dennis's breathing code he definitely does uh dislike this concept
[01:01:10] you could segmentation listen um i missed some comments that i'm reading back i'm going to bed
[01:01:18] um so wait here two five so
[01:01:23] what why is it on 20 oh that's i spazzed for a second all right so
[01:01:32] two to five
[01:01:35] so that's three bytes long
[01:01:39] so this emoji is three bytes long
[01:01:41] and if you
[01:01:43] look at the Wikipedia for Unicode
[01:01:45] code planes, seriously
[01:01:47] it's really interesting stuff. I love
[01:01:49] that stuff. So you can go look
[01:01:51] at the Unicode code planes and
[01:01:53] they have different planes based on
[01:01:55] the number
[01:01:57] of characters you can use
[01:01:58] exactly because it used to be
[01:02:01] variable code length right when we talked about that earlier um oh bakari corona oh gosh which is
[01:02:11] somehow like python is using emojis uh hi hi bakari como se va so here we go we have so that's
[01:02:21] five two to five three four five so that's the three bite so the coffee is three bite
[01:02:26] that's three bite this is the biggest one this wins the cake that means that that ribbon
[01:02:33] uh yeah yeah i'm sleepy too i'm going to bed so the ribbon is one of the latter additions to the
[01:02:41] emojis because look at the stuff that's new uses almost all four bites every time i mean that's
[01:02:49] not right all eight bytes 64 bits all 64 bits so that would be yeah yeah I mean it's really cool
[01:03:01] hey look at you so that one's six that one's that's four that one's four this one is interesting
[01:03:09] that one's three it's probably why it's not supported eight no eight is two to eight is seven
[01:03:18] Wow. So that's four bytes. Another four bytes. Four bytes. Four bytes. Four bytes. Zany is four
[01:03:36] bytes. These are all going to be 40 because these are like standard ones. Yep. Anyway.
[01:03:40] Is it in 32? It is in 32. Thank you. I got it wrong. I thought it was a 64. It's a
[01:03:48] uint32 in Golang. A rune is exactly the same as a uint32, unsigned in a 32-bit integer.
[01:03:54] And so, yeah, I did a lot of work with that because I was making a language protocol that
[01:04:02] used Unicode as segment separations, much like vt100 escape sequences, sometimes called
[01:04:13] and see escape sequences the proper term is vt100 apparently uh the guy got turned into a squirt gun
[01:04:19] and there is still no official skateboard emoji yeah um yeah unico's 32-bit yep that makes sense
[01:04:31] that that makes me all right i mean this has been a real fun trip down memory lane uh i still can't
[01:04:36] tell you who is dennis ritchie and who's brian kernigan uh actually kernigan i'll be able to
[01:04:41] recognize now but richie i know has passed and so thompson is still kicking and made go uh with
[01:04:50] pike pike was a was with them uh at bell labs for some time and i don't know i think pike was kind
[01:04:57] of younger than them if i if i follow their association with each other and that kind of
[01:05:02] guys that talk about it a lot on on the youtube but but uh but yeah so where's pike there he is
[01:05:12] and then grissomer it was the young buck and he's the java guy and i don't think he has a thing nope
[01:05:19] yeah he doesn't have a thing he's pretty young uh he's the java guy grissomer came from the
[01:05:25] Java background.
[01:05:26] Of course, Ken Thompson
[01:05:29] started
[01:05:31] Unix
[01:05:32] with the other guys.
[01:05:35] But Richie invented
[01:05:39] the C language.
[01:05:40] Pike's a Canadian programmer and author.
[01:05:43] He's best known for his work on a Go
[01:05:45] programming language at Bell Labs
[01:05:47] and at Bell Labs.
[01:05:49] He was a member of the Unix team
[01:05:51] and he was involved in creation plan 9 from Bell Labs.
[01:05:55] so so yeah and rob's really really great i love listening to him talk his wife is the one who made
[01:06:05] um the the go-go for he's super you know what's funny is how many really great techs
[01:06:14] technologists have married artist wives and they just get along i i have there's so many
[01:06:20] similarities to the relationship between he and my my wife and i my wife's an artist
[01:06:25] um kernigan didn't work on going no tamp thompson did yeah thompson is it not funny i gotta say
[01:06:35] for some reason technologists get along really well with artists and so if you can find i don't
[01:06:43] i can't completely fully explain it but there's some natural pairing uh
[01:06:50] yeah
[01:06:53] I think that's what it is
[01:06:55] I think it's that you don't step
[01:06:57] on each other's toes
[01:06:59] but at the same time
[01:07:01] you are both creative
[01:07:03] and your brains work kind of
[01:07:05] in the same way but in different ways
[01:07:07] enough for it to be interesting
[01:07:08] or it's just that they're both bipolar
[01:07:11] could be two sides of the same
[01:07:13] late night with David Letterman
[01:07:16] I don't
[01:07:17] he was actually on the television with late night
[01:07:19] I remember. Author and illustrator
[01:07:22] in the U.S. and Australia.
[01:07:25] Hmm.
[01:07:29] I think it might be. Hey, there's the midnight
[01:07:32] hour ringing to go to bed.
[01:07:35] Tell me to go to bed. Now, Richie's the one that I can never
[01:07:39] spot, though, in a crowd.
[01:07:41] I guess I don't.
[01:07:48] Richie's gone, though.
[01:07:49] What am I talking about?
[01:07:50] Ken Thompson's the one you don't see around much.
[01:07:52] Does he ever get around?
[01:07:54] Does our friend who looks like a serial killer get around much?
[01:08:00] Yeah, it is time to go to bed.
[01:08:03] Hey, Bob.
[01:08:04] See you later, buddy.
[01:08:05] I'm going to bed myself.
[01:08:07] I was searching for Bob because I thought of you.
[01:08:11] I want to search for Ken Thompson.
[01:08:16] i've never seen ken thompson speak ever i i've talked i love the youtube because i can
[01:08:22] he does look like guilfoyle i almost wonder if it's modeled after him
[01:08:25] because he's like very low-key and everything i mean kernigan's all over the place talking to
[01:08:30] everybody um ken thompson interview
[01:08:41] brennan kernigan interviews ken thompson thank you he still looks like a cellular killer
[01:08:47] the vintage computer federation thank you what a bunch of geeks because of 40 50 60 volunteers
[01:09:03] year-round that this happens i could do nothing alone i used to and that's like when i did it
[01:09:08] alone i had hair uh um so our hashtag throughout the weekend is vcf east please use it and that's
[01:09:14] our website uh hashtag nerd jokes
[01:09:21] we gotta love it t-shirt touch in the belt classic so dan roganthe was one of our original
[01:09:32] members of our group like in 2005 uh last year he couldn't make it here because he was fighting
[01:09:37] stage four cancer and unfortunately he did pass away his daughters are here I
[01:09:40] know he'd be very proud of that Dan used to design our old t-shirts all the
[01:09:44] awesome t-shirts oh god my friend Dan interpretive artists not so much this
[01:09:51] is probably true special thanks to InfoAid Science Center for hosting us
[01:10:02] hackaday our sponsor a few days we're called a Vax 9000
[01:10:06] whoo-hoo computationally and physically largest computer deck ever built there
[01:10:12] were about three dozen ever made and we got the last one it was in service six
[01:10:17] months ago by an Air Force defense contractor in Colorado
[01:10:20] holy house what they did with it our policy is we only accept donations we
[01:10:25] Oh, my God.
[01:10:28] Because tomorrow is Joe DeCure from Atari.
[01:10:31] A little, you know, mule log or something like that.
[01:10:37] Okay.
[01:10:38] Yeah, we don't need that.
[01:10:39] They got the last one.
[01:10:40] Damn.
[01:10:41] So Ken and I were at Bell Labs together a very, very long time ago.
[01:10:46] He arrived at Bell Labs in the mid-60s.
[01:10:48] I'll let him say more about that.
[01:10:50] That would be fun.
[01:10:51] He arrived as a summer in a system that we all know and love and have used for a very,
[01:10:55] very long time um he's been recognized for that with all kinds of awards and i will not embarrass
[01:11:00] him by going through too many of them uh but it includes things like the uh he's like he's like
[01:11:07] your original gray beard and yeah he looks like he wants to kill you
[01:11:12] eat the marrow of your bones to power his eunuch's brain
[01:11:21] I mean he's he's a wonderful guy probably but I yeah I have no doubt short fire
[01:11:31] bear with long the collar versus long library Richard so he's literally has
[01:11:38] exactly the same hairstyle who's judging me somebody's judging me oh yeah t-shirt
[01:11:46] oh yeah i i was in school in berkeley and i was uh berkeley of course i don't know can i just say
[01:11:55] something people who go to berkeley are automatically like overcharged with condescension
[01:12:00] i have no idea why this is i keep running into people from berkeley who all have a similar
[01:12:07] attitude it is just insane um still has a a boatload of swagger he really does does he not
[01:12:14] applies but i was a professional student yeah i just i just drifted along that's yeah you know
[01:12:19] enrolled in class i got a electrical engineering degree but it was easy because uh i was an
[01:12:26] electrical hobbyist for essentially 10 years before that and uh but i consumed computers you
[01:12:36] know i loved them you know yep uh he we just there it's confirmed right now he just said he
[01:12:42] He ate computers and small children.
[01:12:44] I'm just having fun.
[01:12:48] I'm just having fun.
[01:12:49] Oh, boy, please, no.
[01:12:52] So it was being invented, and there's big recruiting towards the end of that year where all the companies come.
[01:13:02] All right, time for us to go.
[01:13:04] I need to watch some more videos.
[01:13:06] and somebody just wander over, look in, and choose, you know, any one of the combinatorics
[01:13:14] to find out who you're going to fight, and twice over was kind of the budget.
[01:13:17] Who you're going to fight, did you hear that?
[01:13:19] We got it before, you'd type one, two, plus, and it would say four, you know, whatever it was.
[01:13:25] McElroy sat there.
[01:13:28] Oh my gosh, I've got to watch this.
[01:13:30] Just not tonight, I'm going to post late.
[01:13:34] what did you do on your saturday night oh i sat and watched a bunch of old
[01:13:40] old farts talking about
[01:13:44] i'm not saying anything bad about him i'm just i was just we were just having
[01:13:50] bob you need to know it was kind of a running joke because because in the other video in the
[01:13:55] 70s he looks like scary he's obviously a very kind man and so yeah i can
[01:14:02] the post wrote a story on it
[01:14:04] it was a very good story
[01:14:06] I'm more scared of
[01:14:08] I can never say his name
[01:14:11] how do you say C++ guy's name
[01:14:14] I can never say his name
[01:14:18] I try so hard
[01:14:19] it's time for me to go to bed
[01:14:23] who should we raid
[01:14:25] or at least relax
[01:14:27] besides being here with you
[01:14:29] nut balls
[01:14:30] um who should i who should i read i was joking oh right right uh uh me uh i know i'm late too
[01:14:40] i we're not watching the c plus plus guy no
[01:14:43] jordan he's he's really funny but my god he's exactly like the language
[01:14:53] no offense um all right so annular solar eclipse
[01:15:01] 35 minutes later vikari um all right is there anybody we can uh left worth rate yeah let's
[01:15:10] please rate a gamer somebody find us a gamer worth rating i don't even care i don't even care
[01:15:15] twitch top these are just all the top gamers i mean all the top oh strager's got a high
[01:15:21] watching Raid down there.
[01:15:23] Yeah, Strager's much more interesting
[01:15:25] than watching a bunch of old farts.
[01:15:27] We should rate Strager.
[01:15:32] He's like, oh.
[01:15:33] Yeah.
[01:15:37] Who else we got?
[01:15:39] I kind of want to...
[01:15:40] I mean, I loved Hikari Knight.
[01:15:42] I loved Raiding him the other day.
[01:15:43] Can we please not Raid...
[01:15:45] Can we Raid somebody not in Science and Tech?
[01:15:47] Who is Summit1G?
[01:15:50] I don't know who that is.
[01:15:52] Summit1g
[01:15:56] is...
[01:15:59] Oh, God. Really?
[01:16:00] You guys won't get to say anything
[01:16:03] if you go in there.
[01:16:03] I mean, I'm not opposed to it, but...
[01:16:11] Who should we raid?
[01:16:14] Twitch.tv
[01:16:16] to end out this day.
[01:16:19] Actually, I kind of want to find some...
[01:16:22] I mean, they're just going to go to bed, too.
[01:16:23] There's not very many Unix streamers, to tell you the truth.
[01:16:27] Just in general.
[01:16:29] I've noticed that's a problem.
[01:16:31] Following browse.
[01:16:35] No, I don't want to browse.
[01:16:37] Failed to load module.
[01:16:39] What does that mean?
[01:16:40] Firefox.
[01:16:42] Science and Tech.
[01:16:45] Burke Black?
[01:16:47] Who's that?
[01:16:49] oh wait there's me being silly i'm like laughing and i'm like hey that's me
[01:16:56] um who else we got over here uh 1.4 brooke black
[01:17:06] all right i trust you since i don't know how to raid from twitch
[01:17:15] I'm not kidding.
[01:17:16] I have forgotten completely how to raid from Twitch.
[01:17:19] Bob Ross.
[01:17:22] He's not here anymore, is he?
[01:17:24] Ba-ba-ba-ba-boo-bee-boo-boo-doo-doo.
[01:17:29] Dresses like a pirate.
[01:17:32] Means Twitch devs are bad.
[01:17:35] I have to click here so I can do the raid.
[01:17:41] 43 viewers are ready to go.
[01:17:45] hey thanks for joining me for this crazy day i may be back a little bit tomorrow but for the
[01:17:51] most part i'm going to be off tomorrow reading books and stuff i'm going to read some more of
[01:17:56] my innovators book and uh maybe writing in the morning guys have a great night have a happy day
[01:18:03] tomorrow to all the fathers out there happy father's day apparently it's father's day i am
[01:18:09] a bad son i need to get to my father tell him hello uh and we'll take care and see you later
[01:18:39] He's funny.
