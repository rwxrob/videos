# Interpreted vs Compiled Languages: Bash (1 line) and Rust (10 lines)

Compares interpreted and compiled languages using Bash and Rust, walking through a small hello program that greets a command-line argument. Along the way it covers Rust's mutability, types and compiler messages, shebang lines with interpreters such as Deno, and why shell commands count as code. It also briefly touches on static versus dynamic linking.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Intro: Bash versus Rust and the clickbait title
3:05 Which programming languages to learn first
4:26 Compiled versus interpreted languages and what compilers do
9:03 Writing hello world in Rust
14:25 Rust command line arguments, vectors, and generics
18:54 Mutability, argument count, and the need for types
27:08 Go for AI, Rust projects, and C
32:50 Examples of interpreted languages and their interpreters
36:03 Static linking, dynamic linking, binaries and system calls
42:04 Shebang lines, env, and running Deno scripts
51:00 Your shell is an interpreted programming environment
54:00 History between shell scripts and compiled languages

`#bash #rust #programming #linux #compilers #shellscripting #coding`

## Category

Science & Technology

## Transcription

[00:00:00] so let's get going here welcome to uh rwx rob gg again uh this is a another video that i actually
[00:00:10] planned to do uh this is video yes this video is going to involve bash and rust um so if you want
[00:00:16] to watch what's going on i'm using bash as an example of an interpreter language i'm using rust
[00:00:21] as an example of a compiled language uh you could equally do python versus c uh versus is i got to
[00:00:28] tell you versus is is not really it's a little bit of a clickbait title i i admit it uh it's not
[00:00:34] really versus they're two different tools for two different purposes um and they really go together
[00:00:41] we've actually talked a lot about uh sort of the the rapid increase in interpreted language usage
[00:00:47] to over you know from 2000 through like 2013 and then the massive sort of like you know movement
[00:00:55] away from interpreted languages. Now the LLVM came in and then we started seeing lots of compiled
[00:01:00] languages. Go, Rust, Crystal, Julia, a bunch of compiled stuff. And I'm going to save that for
[00:01:05] another video. I have done another video already that covers kind of my take on the history and
[00:01:14] how we kind of moved through interpreted languages. We've come full circle back to compiled languages
[00:01:19] for the most part, but not entirely. I mean, there's still a lot of value in interpreted
[00:01:22] languages. So what does that even mean? That's what this video is about. And so you have scripts
[00:01:29] versus programs. Those are the words people use all the time against each other. And so we're
[00:01:34] going to talk about what that means. I'm not going to go deeply into Bash. I'm not going to go deeply
[00:01:38] into Rust, but I am going to show you the differences between the two. So in fact, let's
[00:01:43] jump right into it. I do have a Twitter post that I just recently made. I'm going to pull up right
[00:01:49] now uh so i just put it to our post here um again twitter.com rwxrob uh there is definitely a reason
[00:01:58] we have interpreted languages and compiled ones so just quickly i'm rather than showing you how
[00:02:02] these work everything i'm going to use these screenshots to show you the difference uh both
[00:02:06] of these programs do the same thing uh in fact i'm gonna go show you what they do i'm gonna look
[00:02:12] into my little challenge directory uh and this is hello world so this is this is this is uh uh i'm
[00:02:19] of giving away one of the challenges so this is something you should know about me we we plan on
[00:02:23] doing uh rwx.gg will have a lot of challenges based on the language i like challenge based
[00:02:28] programming because it's and because it helps you learn in a fun way kind of a gamified way
[00:02:33] and so the first challenge for rust which i was doing the other night uh with uh with gabe actually
[00:02:38] and we were playing around with rust uh we're new to the language so we thought we'd have some fun
[00:02:42] with it and and here let me just write up the challenge for you so you can get an idea of what
[00:02:46] it's about at the same time i'll be going through all the challenges uh walkthroughs of the challenges
[00:02:50] eventually but this is this is what it's doing and then i'll run it and we can see and then we'll
[00:02:55] show you the difference between this language and the other language so we're using an actual
[00:02:58] example instead of just me uh you know talking about it um so uh okay interpretation means
[00:03:05] somebody else's program how many should i know just curious i'm stuck with cc++ and use python
[00:03:10] on do simple scripts that's a big question which language to use if you go
[00:03:13] to rbx.gg/lang I've got a write up there of the languages I feel like
[00:03:20] everybody should learn first and why and so if you want to you know if you want
[00:03:26] to read through that list you can you can understand I believe picking a
[00:03:29] language is largely about understanding how languages work when you're a
[00:03:33] beginner rather than getting a job but it depends on what your needs are right
[00:03:37] If you need to get a job immediately, then maybe you want to learn, you know, just go
[00:03:41] to get that job at that company that you want to work at that has an internship open right
[00:03:44] now or something like that.
[00:03:46] Rust might not be your first pick because there's not as many jobs in Rust.
[00:03:49] There are more now.
[00:03:50] Anyway, so let's talk about what this challenge is and how it relates to the bass one.
[00:03:56] In fact, I'm going to go back to the, well, you know what?
[00:04:00] It's more fun to reveal how easy Bash is compared to Rust.
[00:04:04] So we'll do it that way.
[00:04:06] so install the rust language tool so this is a challenge the hello rust challenge uh create a
[00:04:11] hello world rust command uh using only rust c which is the compiler uh so the first thing to know
[00:04:17] about oh you like those go help us mike thanks uh it's a sure 55 um classic so if you um if you
[00:04:26] know anything about languages you know computer languages come in two styles uh there are there
[00:04:30] are interpreted languages and then there are compiled languages the fact of the matter is is
[00:04:34] that all languages are compiled if you really are pedantic about it. It just depends on what
[00:04:41] you have to do. So as a developer, as a programmer, when you work with a compiled language in
[00:04:49] the common vernacular, that means that you are doing a compilation yourself. You're running
[00:04:55] a compiler and the resulting binary file is what you get. And I'll show you about that
[00:05:03] a second uh when you are using an interpreted language uh you just type the commands and run it
[00:05:10] and it works and in order for that to work though you have to run an interpreter and the interpreter
[00:05:16] is interpreting all of those things for you the interpreter itself was compiled and in some cases
[00:05:22] the interpreter will even compile your language before it runs it such as python uh pearl note
[00:05:29] Oh, actually, Perl doesn't do that.
[00:05:30] Python does that.
[00:05:32] Java does that.
[00:05:33] So compilation is the act of taking, what about, yeah, paralog, yeah.
[00:05:39] So compilation is the act of taking code that you understand as a human, more or less.
[00:05:47] You'll see it's sometimes harder to understand than others.
[00:05:49] And turning that code, your human code, into machine code that can be directly injected
[00:05:57] it into memory given to the kernel and run.
[00:06:00] And even that code is sort of interpreted at the low, low level, but into system calls
[00:06:06] which go into the kernel and tell the kernel to do different things to different devices
[00:06:11] on your computer.
[00:06:11] It's very, very low level stuff, but all you really need to take away is that as far as
[00:06:17] you're concerned, when you use a compiled language, you are using a compiler to turn
[00:06:23] it into a binary, and then that binary can be used anywhere.
[00:06:27] Why? Why would you do that? Well, you're going to see it's actually a lot faster for it to execute
[00:06:32] because it's already been converted into machine language. It doesn't need to be done. It doesn't
[00:06:37] need to be converted every single time that you write it. And that is the single biggest difference.
[00:06:44] So let me just state the single biggest difference between an interpreted language
[00:06:49] and a compiled language is speed of execution and speed of startup. But more importantly,
[00:06:56] speed of startup so uh once the thing gets going like python's very good at this once a thing gets
[00:07:03] going it's pretty fast right because it's already got all of it interpreted into the into the
[00:07:09] computer brain and so it's really fast uh but interpreted languages are almost always way slower
[00:07:17] to start up because the step of compilation that made it in that you did made it into a a machine
[00:07:24] code that could just be run is effectively, effectively, not directly, but it's effectively
[00:07:29] done every time you run it. And that's why there are some languages that kind of fit in the middle
[00:07:34] and we maybe talk about them a little bit. What they do is they actually compile your hard to
[00:07:40] parse code from a human into something that can be compiled even faster later on. It's called
[00:07:47] bytecode yep there you go uh have just time just in time compilers as well right so uh there are
[00:07:54] and so that's what i was kind of getting at i want to make sure everybody understands
[00:07:57] uh that there are languages java is another one that has bytecode python lua
[00:08:02] so there are languages that have a middle ground between being full fully compiled and you know
[00:08:10] into machine code and uh which which has its own runtime and you know and being interpreted having
[00:08:17] every line interpreted and then run as however um the interpreter sends that to the kernel to be run
[00:08:25] um and so but i just so that's that's a lot of talk about let's see what this looks like
[00:08:29] uh and why you care so the reason you care is because you when you pick a language you're
[00:08:35] picking it for lots of reasons uh but if you're picking a language that's robust and it needs a
[00:08:39] lot of speed and it's going to get big uh you might end up reaching for a compiled language
[00:08:45] compiled languages almost always are strictly typed not always and what that means is it's
[00:08:50] harder to make a mistake and there is no language on planet earth that is harder to make a mistake
[00:08:57] with right now i believe than rust in fact it was designed from the ground up to not allow you to
[00:09:03] make mistakes at the cost of clarity it's actually very hard to read and we're going to show you
[00:09:09] you right now uh what rust looks like uh to just do a basic thing okay so we this is the challenge
[00:09:15] the challenge is for us to write a rust program hello.rs you'll notice i have a suffix here and
[00:09:21] you may have watched other videos where i rant about suffixes uh ada might be more safe that
[00:09:26] might be i would have to look um that that'd be that'd be a fun a fun comparison spiel if you
[00:09:31] want to look at that one uh but in terms of like c compatible languages right it is compatible
[00:09:35] anyway so hello.rs so first of all you're going to see this has a suffix don't you hate suffixes
[00:09:41] um fish.sh no okay so first of all this is not the final result for the command
[00:09:49] the rrs identifies it as a source file that can then be compiled and the resulting program will
[00:09:56] be dot slash hello or hello so we can run it that way we just want this thing to print hello world
[00:10:01] so this isn't that big of a deal right uh however after it's got a few other steps in here that
[00:10:05] won't go into unless you want i guess i can probably go into them um which was just c to
[00:10:11] the opposite side yeah c is definitely one of the most dangerous languages to write code in
[00:10:14] format it with rust fmt so rough fmt takes away the hassle of making the tabs versus spaces
[00:10:21] argument just goes away compile it with rust c directly and if you know rust you know that that's
[00:10:26] not common usually people will use cargo for that and run it with dot slash hello
[00:10:33] Then, if possible, add rust.fmt to your editor so that it automatically form once your code to save
[00:10:37] it. It's an extra step I won't be going into here, but I can show you how to add the rust.fmt
[00:10:42] line to your VimRC. I'll do a separate video on that so that your rust code automatically formats
[00:10:47] every time you close it out and save it. Replace world with a variable. Now this is where it gets
[00:10:52] interesting. And now replace world with the first command argument so that dot slash hello space
[00:10:58] first prints hello first and dot space hello space in quotes first last prints hello first last
[00:11:06] finally print hello world if there if there are no command arguments okay so in other words we
[00:11:14] have an if statement we have a condition that says hey i didn't get any command arguments i'm going
[00:11:18] to go ahead and print just hello world as the default so if you know programming this is like
[00:11:24] the most one of the most basic things you can do you may be new to programming so you don't know
[00:11:29] what a variable is if you're if you've done any math beyond algebra you know what a variable is
[00:11:32] it's just a way to store uh some data of some kind and then use it so i'm not going to do any uh
[00:11:38] instruction about programming here other than to demonstrate the difference uh in speed and and size
[00:11:44] so uh this this is a knowledge node that i've written in yaml as i've said before oops i need
[00:11:49] to fix that. And it does have some of the work throughs of how to write this. It's not currently
[00:11:55] available, but it will be soon. So let me show you what this code looks like. So this is the
[00:12:00] final resulting code. So when I run this code, I'll show you. I do hello and it does hello world.
[00:12:05] I do hello Rob, it does hello Rob. If I do hello Rob, it says just hello Rob because it only grabs
[00:12:12] the first argument. And I put the quotes around it and it does the whole thing. So that's all it's
[00:12:16] doing okay i have to show you what it's doing so you can get a sense of how it's doing that
[00:12:21] uh format automatically stuff in the vim auto command buffer hooks uh decent vim plug in by
[00:12:26] rest for now actually i'm gonna i'm gonna jump the gun and i'm gonna show you right now so i'm
[00:12:29] gonna send you the line if you want it so those of you who have rust and want to use vim for it
[00:12:34] here is how you do that uh i'll just give you a bonus since you're in the studio audience
[00:12:38] i do the same thing as go so this is a vim pre-leave command that does any any file that
[00:12:44] Enzy.rs is automatically run through the Rust FMT tool before or immediately after it's saved.
[00:12:49] And then I'm going to, I'll send that to you with the EECS command.
[00:12:53] So there you go.
[00:12:54] Just add that command to your VMRC and you're good to go.
[00:12:57] You'll get automatic Rust formatting.
[00:12:59] It's not too hard.
[00:12:59] All right.
[00:13:01] So back to what we were doing.
[00:13:02] So I, so here's what the code looks like.
[00:13:05] It's a great reveal, right?
[00:13:06] It's, it's, it's pretty intense.
[00:13:10] I gotta tell you.
[00:13:13] i had to look all of this up i mean i had to look it up i was searching like crazy uh uh at every
[00:13:21] stage along the way uh printing hello world is not too hard and in fact i wrote that in the uh
[00:13:26] in the walkthrough here here's printing hello world is pretty pretty easy it's just fn uh and
[00:13:32] then you know main and then you just do printl you know it's called a macro it's not a function
[00:13:36] uh did i get that right rust people correct me if i get this stuff wrong i'm new to rust
[00:13:41] strings must be used inside of functions so so here we go here's the second version it makes a
[00:13:47] string uh and american rust so here we go uh println rust hello blah blah blah and we have
[00:13:56] name there and so that's a kind of like an fmt in python if you know what that is uh or uh um
[00:14:03] was it um was it template template uh i want to say template strings in node in javascript
[00:14:11] es6 added them i really like them i said we don't write syntax in the order of things a lot of people
[00:14:16] don't uh but i'm going to reserve judgment on the language here so here's how it gets a little bit
[00:14:20] easier uh harder so this is this is actually really dramatically different from bash i can't
[00:14:25] wait to show you uh so in order to get any of the arguments from the command line you have to load up
[00:14:31] the entire environment uh which which the environment is the the environment in which
[00:14:36] the applicative command is being run.
[00:14:38] And so you have to go get a vector here
[00:14:42] in case you're wondering.
[00:14:42] I'm new to this,
[00:14:43] so let me show you the other one.
[00:14:44] So a vector is another name for an array.
[00:14:48] If you're a Java coder,
[00:14:49] you probably remember.
[00:14:49] That's what vectors are.
[00:14:51] There's like, I don't know,
[00:14:52] like 12 different ways in Java
[00:14:54] to do arrays or to Python programmers lists.
[00:14:58] There's lists and tuples in Python
[00:15:00] and there's arrays and vectors.
[00:15:04] And they're all different.
[00:15:04] They're essentially the same thing.
[00:15:06] a bunch of things in a line sort of that you can modify and add to and stuff so this defines that
[00:15:12] it's a vector of strings and this is template syntax I mean this is generic syntax sort of
[00:15:17] you might recognize from other languages C sharp and you know C++ and stuff which I'm interested
[00:15:23] to get into because that is a thing this means that you can't mix up the types in this vector
[00:15:30] it says this is only uh a vector is i think it is as in c++ yep so i'm not a big c++ guy but
[00:15:38] so this is like this is um the stl kind of stuff right c++ doesn't have the stl isn't stl from
[00:15:44] c++ i think it is right the standard library yeah so so then we have like a whole bunch of strings
[00:15:49] it says i have a list of strings a vector of strings vector is a fancier word for list
[00:15:53] uh and other in shell it would be called an array and uh and then we have to grab the environment
[00:16:00] arguments and everything, but Rust is going to probably place it. I agree. Mello, I cannot more.
[00:16:05] I cannot agree with that statement more. Even after doing this, it's still better than C++.
[00:16:10] So we're going to keep going here. So in order to change this variable here,
[00:16:19] and that's a little bit of a tutorial on Rust, but that's okay. It'll help you understand the
[00:16:23] difference between a compiled language that is strictly typed, such as Rust. And then C++ would
[00:16:28] be just as hairy by the way but not much less than this uh if compiled languages and strictly type
[00:16:33] languages generally are more verbose there's more things you have to specify and you have to know
[00:16:38] about because reasons and java's the worst oh my god to do this in java would be you know is really
[00:16:45] verbose uh so uh rust seems like c++ and python mix it is it seems it's in pearl even i mean this
[00:16:52] right here the use up here that's straight out of pearl uh and and this is pearl too so there's been
[00:16:57] a lot of things that have been mushed together uh in rust and and you know i don't i'm not i don't
[00:17:02] dislike it i tell you what i really love about rust on my initial impressions i love uh they help
[00:17:07] when you get things wrong and i have a feeling that's because of c uh because of the lvm language
[00:17:13] i've noticed that a lot of the lvm language particularly c lang uh versus gcc right if
[00:17:18] you're doing c coding i'm not i'm not going to say i like one over the other one uh right now but but
[00:17:23] But I tell you what, the LLVM languages have really wicked good syntax help.
[00:17:28] So if you get something wrong, it will tell you.
[00:17:31] I got this if statement wrong.
[00:17:32] Check it.
[00:17:32] So I got this if statement wrong, and I did this with it.
[00:17:36] And I tried to compile it, Rust-C.
[00:17:39] And see what it does here?
[00:17:42] Help, remove these parentheses.
[00:17:44] I mean, look at that.
[00:17:45] It's colored.
[00:17:46] It's really shows you right where it's at.
[00:17:48] It's got one warning emitted.
[00:17:50] It's awesome.
[00:17:51] So my, I mean, there's lots of reasons people back on Rust right now, but that is not one
[00:17:57] of them.
[00:17:57] I really, really love the compiler help.
[00:18:00] And yeah, I mean, isn't that cool?
[00:18:02] If you've done any coding before, G++ help is just as good as the line is even colored.
[00:18:07] That hasn't been my experience.
[00:18:09] That hasn't been my experience.
[00:18:11] But, you know, maybe you know something I don't.
[00:18:13] It wouldn't be the first time, Mac.
[00:18:14] So you can use the standard iterator toolbox.
[00:18:18] Yes, questions, how to access command line parameters.
[00:18:21] uh yeah that might be a different thing thanks for showing us that spiel um i'm i'm just doing
[00:18:28] uh i'm just that that you're talking about assigning it so i'm not there's no doubt
[00:18:36] there's a much better way to do this than rust uh but this is this is what i found through my
[00:18:42] minimal searching about how to do two things uh three actually how to look up the arguments and
[00:18:48] this is the standard way to look up the arguments according to according to what I read and to set
[00:18:54] a variable and this mute by the way this is this is the I probably this is hands down my favorite
[00:18:59] thing about Rust I overwhelmingly love this now a lot of people hate it I love it everything in
[00:19:07] Rust by default is read-only let me say that again everything in Rust by default is read-only
[00:19:13] That means if you want to mess with the thing, you have to explicitly say, I'm a mess with
[00:19:21] this.
[00:19:21] And the thing that's so cool about that to someone who's been coding in lots and lots
[00:19:25] of languages over the years is that you don't ever have a question about whether that thing
[00:19:32] is going to be safe.
[00:19:33] And that's a real simple way of stating the value proposition of Rust is that you have
[00:19:41] to explicitly say no i want this to be a mutatable that mutatable is a fancy word for meaning you can
[00:19:48] change it uh immutable it means you cannot change it uh and it should work well and args are nth
[00:19:55] count works well oh wow thanks for that spills let me let me do that right now uh uh rather than
[00:20:01] getting all the args uh in this case you're saying i could have done it down here probably right
[00:20:06] i'm guessing uh args instead of doing args as a vector i probably could have done
[00:20:13] could i do this well since it got you here we obviously got a rust programmer here which i am
[00:20:18] not uh i'm gonna take my advantage of them i'm gonna use they're gonna use them uh so i guess
[00:20:29] we could say arg i don't know arg name uh i don't know i'm gonna go back to my other one i don't
[00:20:38] want to confuse myself yet but i am definitely going to go look up that that possibility in fact
[00:20:42] i'm going to put it to do in here uh oh i just learned the comments are backslashes and rust
[00:20:47] today today i learned that's just great because that's the way goes are too in fact there's a lot
[00:20:52] of similarities with go i didn't expect to find in here uh so to do uh all right so uh change to
[00:21:00] this all right so you satisfied thanks for the input uh so so so change uh to blah blah blah
[00:21:09] yeah they are pretty standard but you know there's languages that don't do it uh anyway uh so yeah
[00:21:17] anyway so that so this is what i'm trying to tell you is what it does so it has mutability
[00:21:20] the checks to see if the length of that means the number of the list is more than one it has to be
[00:21:27] one because why because the zero counts a lot of people don't know that when you look at your
[00:21:32] arguments that includes the name of the script that was run in some languages will let you change
[00:21:37] it and you can actually pass on status to people looking at the ps output by changing $0 you know
[00:21:43] the first argument in unix and linux systems they used to use that all the time to to give status
[00:21:49] about a running demon sometimes even if you're writing a quick and dirty little string you can
[00:21:57] do that that way oh boy i broke it didn't i thank you very much people you're like no please change
[00:22:02] it back you have a bug now coffee stein yeah i brought that um so anyway so point taken lots of
[00:22:12] code don't let it scare you from rust my greatest complaint about rust when I
[00:22:19] first came to it was this is not a language for beginners and I maintain
[00:22:24] that rust is not a language for brand new coding newbies who've never in any
[00:22:31] code ever in fact a lot of people disagree with me they also think they
[00:22:36] should learn you know vanilla rust is their vanilla arch is their first thing
[00:22:39] as a beginner i disagree uh you know not even you know harvard agrees with that they teach you
[00:22:44] scratch we just had to go through this actually cs50 and then the next thing they learn is c
[00:22:50] and they try to make the case that c is the same as scratch which they struggle with and i can
[00:22:55] attest to that firsthand from people that don't get that uh but the point is that you want to start
[00:23:02] out somewhat easier uh a lot of people think that you should learn uh an interpreter language first
[00:23:07] and i actually am sort of changing my tune on that um because when you learn an interpreted
[00:23:13] language you don't learn about types and you could you could inadvertently learn things so i'm
[00:23:17] even though i don't like java as a first language and that's the common first language for you know
[00:23:21] a lot of education ap computer science in america is is java java java java the one thing that you
[00:23:27] do learn in the java is about types and you learn to think about everything in terms of type
[00:23:31] uh and the one thing that's nice about rust is if a beginner were to learn rust first
[00:23:35] they would think about everything in terms of is it something that is going to change
[00:23:42] and you know mutability and stuff like that but yeah so a lot of beginners who learn python
[00:23:50] and Guido Van Rossum himself this is in the discord said I'll try to quote him he said the
[00:23:57] one thing that you learn over time the sad let's see I think he said the sad reality what was it
[00:24:04] i can't remember but it's that as programs get larger the need for strict typing increases and
[00:24:10] he's he's he says that in terms of he's talking about adding typescript uh you know typing to
[00:24:16] python uh because python needs stricter types and uh not having strict types is is causing python
[00:24:24] programs to become problematic as they grow and i have another big video about that uh about uh
[00:24:30] why interpreted languages are falling out of favor and that's largely the reason um uh unity's for
[00:24:35] example and there's a quick uh you know relevant side note uh unity the game engine originally the
[00:24:42] first came out it had a thing called unity script which was javascript uh and it had another language
[00:24:46] that it supported called uh called uh well c sharp mono and um you talk to you talk to unity people
[00:24:55] today and they're like it actually had a scripting language and like yeah it did so because it failed
[00:25:00] miserably uh i don't think it's i don't think it's a stretch to say that unity script overwhelmingly
[00:25:05] failed because so many people were writing bad code with bugs in it because it was this loosey
[00:25:10] goosey interpreted language built on javascript and i'm not faulting javascript for it uh versus
[00:25:16] a strictly typed language uh yeah they start added types i remember yeah 3.8 is the one
[00:25:21] uh but yeah ai too we're not having a language war here i'm just trying to tell you the difference
[00:25:26] between interpreted and compiled but but so yeah so more and more game developers chose c sharp
[00:25:31] because it's a very strict uh you know sort of traditional class-based object-oriented programming
[00:25:38] uh i don't like calling it an object-oriented program because it's not it's class-based
[00:25:42] programming uh anyway um and so when you see that you see why it won right because larger projects
[00:25:50] do better with compiled slash strictly typed languages languages that force you to to tell
[00:25:57] the computer more about what's going on so that it can help you and protect you from yourself
[00:26:03] you can say no dude you're trying to put us you're trying to put the letter z in you know or the word
[00:26:09] you know the thaw into a number you can't do that and so the compiler can tell you no you're no you're
[00:26:16] bad, bad here. Bad, bad. Don't do this. And depending on the language, it might let you do
[00:26:21] that. You might end up getting really weird results that end up in people dying or losing
[00:26:25] money. And if you don't believe me, Spaghetti Code Kills actually killed people. Toyota Camry
[00:26:32] lost the lawsuit because Spaghetti Code in the assembly had caused deaths. So we actually want
[00:26:39] to make a t-shirt that says Spaghetti Code Kills because it does happen. And why does that happen?
[00:26:42] Spaghetti code happens because you're not thinking about things because you're just adding more to it, more to it, more to over time.
[00:26:48] And so a compiled strictly typed language prevents code maintainers from making really serious mistakes by just tweaking something incorrectly and causing a value to be wrong or something like that that messes up all the code in ways that are very subtle that might not be caught.
[00:27:08] Anyway, Go actually, there's a big Go to, if you, Mello, if you're interested in that
[00:27:13] topic about Go and AI, I was very surprised to find kind of randomly, somebody posted
[00:27:19] a blog about TensorFlow being ported to Go, and now a lot of machine learning people are
[00:27:24] like clamoring to use Go for AI.
[00:27:26] So there's a post in the Go channel on our Discord.
[00:27:29] You can go check it out and read that if you want to.
[00:27:31] I've been predicting for a long time that Go is going to take the place of Python for
[00:27:36] most of machine learning and most of cybersecurity because of its cross-compilation ability and its
[00:27:43] ability to be much more portable than Python. So we won't fight about it, but I'll just mention
[00:27:48] that to you right now. Go is another compiled language in case you were wondering. So there's
[00:27:52] kind of a subtext to this whole video, and that is we are now in the age of compiled languages.
[00:27:59] It's really clear that interpreted languages are being told to stay in their corner and
[00:28:08] to do what they do best.
[00:28:10] But don't you come over here in our corner because we are the kings of large applications
[00:28:16] and complex things that have to be distributed and not break and memory safe.
[00:28:21] And the compiled strictly type languages are kind of like asserting their dominance in
[00:28:25] that space, which is kind of nice, actually.
[00:28:28] C could never really truly do that because it was a fail on so many levels.
[00:28:31] I can't even tell you all the levels C failed.
[00:28:33] And the reason it did is because it was never intended to be written by common people who don't fully understand memory management and all the things that go into coding in C, which has caused C that were dangerous to be used with C, even though it can be done very reliably.
[00:28:52] Brian Cantrell very, very explains this very well.
[00:28:56] And is it time to rewrite the operating system in Rust?
[00:28:59] There's a video where he talks about that and he perfectly nails this topic.
[00:29:04] I just, I won't add anything to what he has to say.
[00:29:06] It's very, very good.
[00:29:08] It's very well worded.
[00:29:09] And the conclusion I'll spoil is that no, it's not.
[00:29:11] Rust has a specific place and it's not there in terms of rewriting operating systems,
[00:29:17] even though Camozo, one of my favorite streamers here on Twitch,
[00:29:21] regularly writes operating systems in Rust in order to do his fuzzing, which is breaking,
[00:29:27] you know, breaking code on purpose to find out how to break it reliably. Anyway, so enough talk
[00:29:33] about compiled languages. If I have lost you, that's because maybe you're new to programming
[00:29:38] and you're like, oh my God, stop scaring me away from programming. This can't possibly be this hard
[00:29:45] and this complicated. Yeah, it's with great power comes great responsibility. That's a great way to
[00:29:50] sale action but um so but what i want to show you is something that's a lot happier okay so we're
[00:29:57] going to leave rust for a bit we're going to talk about my favorite interpreted language on the
[00:30:01] planet uh emulators uh operating systems uh i don't know i saw him writing an os once wait wow
[00:30:10] we can look at that later no he wrote it he wrote a rust os and he was running it in a virtual
[00:30:18] machine on a hypervisor yeah anyway so so uh i'm not look i'm not i don't want to bag on c too much
[00:30:26] i think everybody should learn c as well because it's the most prolific most important language on
[00:30:31] the planet every other language was originally written in in some form of c and then moved on
[00:30:35] from there uh it's also much better if you're doing embedded devices and people still doing a
[00:30:39] lot of coding uh and c although go tiny go and there's a bunch of rust stuff too that's it's
[00:30:44] It's entering the space of IoT, kind of small device coding.
[00:30:48] It's going to be very interesting, particularly because a couple large game studios have announced
[00:30:53] they're not going to do any more C++ development.
[00:30:55] They're doing all their game development in Rust.
[00:30:57] So Rust has not really hit the mainstream yet, but there are a lot of people ramping up,
[00:31:02] announcing version twos of their applications in FluxDB.
[00:31:05] A bunch of others have started to pick up on it.
[00:31:09] So the wave is forming.
[00:31:11] Make sure you're learning it.
[00:31:12] If you're, you know, a prescient technologist and you want to keep ahead and connected with
[00:31:16] what's emerging, so you can catch that wave.
[00:31:19] And that includes me.
[00:31:19] I'm not a guy who chases trends.
[00:31:22] I pride myself on not chasing trends.
[00:31:25] I don't think Rust is a trend.
[00:31:27] And I think you should learn it for no other reason to help you think about how you write
[00:31:31] code much differently.
[00:31:33] Arduino is still very much C.
[00:31:34] Rust for microcontrollers, also Python.
[00:31:37] Yeah, there's all kinds of stuff out there.
[00:31:39] Don't get me wrong.
[00:31:39] everybody, people will squeeze the right tool, what they, their favorite tool into the right
[00:31:45] tool. I mean, everybody uses like big, huge Phillips screwdrivers on and then rips the
[00:31:50] crap out of the screw head, right? Because we're using the wrong tool for the job, but we made it
[00:31:54] work. Dude, it worked. Technologists are really good at doing that. We're really good at taking
[00:32:00] our favorite tool and then just like, you know, everything, you know, fixing everything with a
[00:32:04] hammer instead of the right tool. I'll leave that alone for a bit. So let's look at an interpreted
[00:32:11] language, okay? Unreal does UC++ and Visual. So we're going to go and we're going to look at Bash
[00:32:20] now. Bash is hands down my favorite language on planet Earth because I can get so much done with
[00:32:25] it. It triggered me so hard. I wrote about it in my blog, robs.io if you want to read my blog,
[00:32:30] My personal blog.
[00:32:31] Be ready for lots of swear words and ranting.
[00:32:33] Phish.
[00:32:35] I think Phish is cool.
[00:32:35] We'll talk about that.
[00:32:36] But another day.
[00:32:38] I can't talk about Phish right now.
[00:32:40] We're going to talk about Bash right now.
[00:32:41] So Bash is, this is not really a language comparison other than it's a demonstration of what an interpreted language looks like versus a compiled language.
[00:32:50] And we talked about lots of other examples of interpreted language.
[00:32:52] Let's just name a whole bunch, you know, studio audience.
[00:32:55] What's your favorite interpreted language, right?
[00:32:57] So people who don't know what that means, let's name them.
[00:33:00] So Python is interpreted, Perl, Ock, JavaScript, Dino, TypeScript, Ruby.
[00:33:10] Oh yeah, Ruby's a big one.
[00:33:12] Scheme is, Lisp, all of the shells.
[00:33:17] So ZShell, TCShell, CShell, Phish, F-I-S-H, Bash.
[00:33:22] They're all interpreted language.
[00:33:25] Well, what does that even mean, F-M-M-Pagency?
[00:33:29] Yeah. Okay. So scheme is a good one. So all of these languages have one thing in common.
[00:33:34] They have an interpreter and the interpreter for bash is on the system. You do which bash.
[00:33:42] And if you look at the source code of bin bash, you see, and VI is one of the few things that
[00:33:48] can do this without croaking, you see that it's an ELF binary. By the way, this is another reason
[00:33:54] pen testers and security people love VI because they can look at binary files internally.
[00:33:59] and that's not a thing. In fact, the NeoVim project decided to take away VimDiff. They took
[00:34:06] it out of the source, which is a really stupid decision. So anyway, let's look at that. So that's
[00:34:13] how you can look inside of the code. Obviously, it's not anything you would read, but it does
[00:34:20] kind of help you determine. It's not the best way to determine the type of a file. The best way to
[00:34:23] do that as the file command. So bin bash with file, and we'll see what it is. It says it is an
[00:34:30] ELF 64-bit LSB shared object, blah, blah, blah, blah, blah, linked dynamically linked interpreter.
[00:34:35] Wow, that's quite a bit of information. Let's, by the way, let's look at what Rust C was.
[00:34:40] So to do that, I'm going to do file, and then I'm going to do a which, which Rust C as a compiler
[00:34:46] for Rust. So that, there's where it lives. I love that Rust, by the way, puts its stuff in a local
[00:34:52] binary it doesn't require installation on the main on the on the overall system it's one of the best
[00:34:57] advantage rust rust has really been made by people who like who appreciate uh good coding practices
[00:35:01] and so far i've been really encouraged by that i haven't it is overly complex for a beginner but
[00:35:06] there's a lot of decision really solid deciding decisions they've made um uh learning tree binary
[00:35:13] has been proving helpful so here we go we have rust it's also an l64-bit binary lsp shared object
[00:35:18] dynamically linked uh interpreter uh so it's an interpreter okay and so rust c is an interpreter
[00:35:25] but what it does is it interprets the language and it spits out a binary so that when we do the um
[00:35:32] when we look at the other one and i'll go back really quick uh rust challenges hello
[00:35:37] so then when we do uh when we look at file hello we see what do we see we see that it is also an
[00:35:44] elf binary uh and actually it tells you it's dynamic that's interesting it tells you it's
[00:35:49] got interpreter it tells you what interpreter to use i guess huh actually it's not it's not
[00:35:54] an interpreter obviously it's an elf binary so this is the most important part um that is it is
[00:35:59] a shared object though that's dynamically linked and this is something i want to get into later
[00:36:03] this is more of a in the woods kind of in the in the in the weeds kind of topic uh but to any of
[00:36:08] you you know coders out there who might be beyond being beginners uh i'm super interested to
[00:36:12] understand dynamic linking versus static linking in Rust, because Go is, of course, everything is
[00:36:18] statically linked, and Rust really boasts a small runtime, because it does maintain dynamic linking,
[00:36:24] if that's what you want, but you can't statically link, as you can do with C and C++. So that's an
[00:36:29] advantage of Rust that I really, really want to look at. Makes it much more low-level as a language,
[00:36:33] much more level-level than Go. Go is more of a Python competitor than anything else.
[00:36:39] anyway let me go back to where i was so we're back into bash here let's let's let's talk about
[00:36:43] something uh something else to add to your path yeah well no i'll probably move the program to the
[00:36:49] path at some point um so let's go uh look at the python one though and this is where things get
[00:36:56] really funny uh so the the really great thing about an interpreted language is that interpreted
[00:37:02] languages are simple to write, almost always. If you think about how easy it is to write
[00:37:09] JavaScript, but in this case, Bash is just like really awesome. So all 10 lines of Rust,
[00:37:17] if you take out the shebang line, if you take out the shebang line, which is meant to tell you where
[00:37:22] the interpreter lives, without the interpreter, this code can't run. And I could even go as being
[00:37:28] lazy uh yeah i don't know not not really
[00:37:33] i think the reason go does that is um for practicality mostly yeah and i i'm a big
[00:37:44] go fan so don't go and rust i like them both they have different purposes in my opinion
[00:37:48] uh and but i think i by will as i've said before in my blog uh i i do find that rust and bash are
[00:37:57] kind of squeezing go out and go kind of fits in the middle go and python definitely share the same
[00:38:01] space for me and and so python i don't use it at all there's no need at all anymore i can't even
[00:38:08] imagine a reason to use it maybe if i were back doing automation so this isn't a language where
[00:38:14] i don't want to do that uh but uh so anyway the thing is really great about this i could even take
[00:38:19] this line out why because i'm running bash right because i'm running bash i don't even need an
[00:38:24] interpreter in a shebang line uh so i can just run it so so that 10 line 10 lines of code uh in the
[00:38:31] other language in rust is is one line of code in shill and we'll call it bash because this is
[00:38:38] definitely bash i lost my syntax highlighting that's why you have to have a shebang line by
[00:38:41] the way this is called a shebang line it tells you it's a hint uh to your computer uh to your
[00:38:46] unix or linux computer that says hey there's the interpreter go send this whole file to that
[00:38:51] interpreter line by line and do what it says so it is very much an interpreter it sends each line
[00:38:58] to the interpreter and that line is translated and interpreted by bash which is which i showed
[00:39:03] you as a binary and then that and then it sends that interpreted code as system calls into the
[00:39:09] kernel and you can watch your program running and at that point it's just like any other program
[00:39:13] machine or otherwise machine code or otherwise it's a it's a series of of system calls that go
[00:39:19] into the kernel and then are translated by the kernel to do actual things to the devices on your
[00:39:23] system your file system which messes with files uh you know your screen everything is a file in
[00:39:30] unix and linux and so that and every and every program every every program that runs is translated
[00:39:37] into um system calls at some point and if you become a pen tester uh or or anything a second
[00:39:43] level support guy i did this right in a lot you'll have to watch all of the system calls and find out
[00:39:47] what went wrong and sometimes it's kind of an insight into something that's been compiled that
[00:39:51] you don't have code for so so those are that's just to tell you that interpreted languages are
[00:39:56] a lot simpler uh they're almost always python's horrible for automation automation people write
[00:40:03] python is garbage not portable probably true i don't i can't confirm that i haven't done automation
[00:40:08] with python in since 2011 2011 is the last time i wrote python automation i did it with fabric
[00:40:18] so that was a long time ago php can be interpreted php is not a language that was intended to be run
[00:40:26] as an interpreted language but it can be run as an interpreted language in fact i know that because
[00:40:32] i tried it at ibm on a major project to be a good citizen because everyone else was coding in php on
[00:40:37] the front end i found a massive massive memory like several of them several massive memory leaks
[00:40:43] in the php runtime and it caused me to throw it all away two months of work and rewrite the whole
[00:40:48] thing in pearl which i should have done in the first place and if i had had python at the time
[00:40:53] python was just as was not there but if i had another language i would have done it so there
[00:40:58] are some languages that can be run as interpreted languages that are not particularly designed to do
[00:41:02] so in fact one language very famously what is it what is the most famous not hyperledger nope
[00:41:09] this is a different one uh so what is the most famous language that did not start out as an
[00:41:15] interpreter language on the command line but then became such that's an easy one javascript no pascal
[00:41:24] i don't know i don't know enough about know about pascal so javascript right so so ryan doll
[00:41:32] bless his soul uh love him love love love ryan doll uh make dino you guys need to check out dino
[00:41:38] d-e-n-o dino.land right now he just came up with version one about a month ago and uh which is his
[00:41:44] answer to node which he complains about in his 10 things i hate about node conference talk which is
[00:41:50] so funny i recommend it to everybody uh so the inventor of node uh which is javascript on the
[00:41:58] command line basically fell into it on accident so let's actually write one right now hello um
[00:42:04] js uh so we can do this uh let's see uh user let's see ben dino i wonder where my dino is
[00:42:12] see i used to know this this is i'm gonna get in trouble here uh because i'm gonna do something that
[00:42:17] i normally don't like to do uh which is not yeah see i have to this is this is this is something i
[00:42:25] still disagree with it these guys do all the time they do user bin env do you know which i hate i
[00:42:32] hate doing that it's so indirect it's so unsafe to do that uh but that's what a lot of people do now
[00:42:37] so and then you can do console log uh console.log uh hello and no i don't need a stinking semicolon
[00:42:47] be quiet and and so then i can shmod that uh actually should be shmodable right uh shmod
[00:42:54] zish mod
[00:42:55] u plus x
[00:42:59] hello js
[00:43:01] dot slash hello js
[00:43:02] and you get
[00:43:04] dino
[00:43:05] that's interesting
[00:43:08] or is it valid in this context
[00:43:11] what did I do wrong
[00:43:11] what did I do wrong
[00:43:24] No, no, no, no, no, no, no, no, no, no, no.
[00:43:26] Nope.
[00:43:28] Wow, I'm coding live on something I haven't coded with in a long time.
[00:43:32] Wait.
[00:43:34] I'm sorry.
[00:43:35] All right, give me a sec.
[00:43:39] Magic one command coming up.
[00:43:46] There we go.
[00:43:47] I don't think so.
[00:43:51] I don't think you do.
[00:43:54] if you're gonna tell me that i have to have a js extension to run
[00:44:02] a dino script i will immediately abandon it and never use it again
[00:44:06] well i do know one way this is definitely gonna work
[00:44:19] dino hello.js hellojs are you telling me i actually have to have
[00:44:26] no dino is the interpreter yeah if i put node there it would work right
[00:44:32] which do you know do you know uh this is this is this is gonna get this is gonna get a ticket
[00:44:41] issued right away if this works so ryan if you're out there watching don't you dare make me have a
[00:44:48] suffix please dude that is like so not nice nope that's not it this is a version 1.0 and i'm
[00:44:57] playing around with it in real time on youtube or whatever on the youtube slash twitch um
[00:45:03] what's going on people help me code help me with the codes i don't think it is the dino is a
[00:45:10] javascript interpreter that's what i'm really confused about uh so watch so you can run dino
[00:45:15] like this and there you go console log uh hello hello there you go i mean it does it i know it's
[00:45:26] working no it's not semicolon i just proved it i just proved that it's not a semicolon right there
[00:45:31] so um you know what it is i think it's because we don't have access to console log no we just
[00:45:41] for that that's not true either do you need a shebang this is a shebang and that's the dino
[00:45:47] line right there that's what i'm trying to say that is the dino line uh let's see what's in the
[00:45:53] dino this is good guys oh it's an elf binary so there you go so dino i think i'm doing everything
[00:45:58] right uh is it dino run i think you might have it you think you might have it
[00:46:05] yep that's it okay smart man so dino is not an interpreter who knew i didn't know
[00:46:15] all right so i please please god in heaven
[00:46:21] yes okay good
[00:46:24] all the permissions are people they are executable see uh kapal a little under the hood
[00:46:31] yes that's true uh it is it definitely is and but i and we won't show that i was just trying to
[00:46:36] this does concern me though because this means we can't run command line scripts actually that
[00:46:42] might be consistent though with dino because dino is um you know i didn't mean this to be about dino
[00:46:49] but dino is an interpreted scripts interpret language and we are talking about interpreted
[00:46:52] now i already gave up how easy it is to do it in bash uh i don't think we can add run to the
[00:46:58] shebang line, I thought you would put run on the end of the shebang.
[00:47:02] That seems really weird to me.
[00:47:04] If that's, what is Deno?
[00:47:07] Deno is the replacement for Node built by the guy who made Node called, you know, Ryan
[00:47:12] Dahl.
[00:47:13] You can get Deno.land to read all about it.
[00:47:16] It hasn't taken off yet.
[00:47:17] It's been written in Rust.
[00:47:18] The entire thing was written in Rust.
[00:47:19] It was originally written in Go, and now it's all been written in Rust.
[00:47:22] The entire language interpreter written in Rust.
[00:47:25] It also has a V8 runtime for JavaScript
[00:47:28] that you can put in to go.
[00:47:29] It's pretty damn cool.
[00:47:31] And Rust, they have a JavaScript runtime
[00:47:33] you can embed in your Rust code.
[00:47:36] So you can actually create languages, other things
[00:47:40] that use JavaScript and TypeScript
[00:47:42] as an embedded language within compiled Rust applications.
[00:47:46] Super freaking cool.
[00:47:48] So I know I'm going kind of all over.
[00:47:51] I'm just kind of having fun here,
[00:47:52] but let's do this one now.
[00:47:53] So Adino run, I have a feeling this is going to work, but I kind of don't want it to work.
[00:47:58] So, yeah, there you go.
[00:48:01] So there you have it.
[00:48:04] You can actually have a, and I'm almost positive if I do this, which is, I'm sure Ryan's preference.
[00:48:11] I don't like using user behavior.
[00:48:14] It's insecure.
[00:48:15] And there's lots of other reasons I don't like it, but it's really common to do that these days.
[00:48:21] oh there you look at that that makes me happy that makes me really happy that i can't use
[00:48:30] a mini nv run dino that makes me wicked happy so so here we go uh which uh which uh which do you
[00:48:41] know uh bang bang bash uh and i put this over here i'm gonna add run to the end it makes something
[00:48:49] better than what a vision do you know you know what he has the courage to own his mistakes
[00:48:54] publicly and say please guys give this other thing a try how cool is that i wish we could
[00:48:59] all do that um can you not unix uh yeah so anyway there you go that's how you run it if this had
[00:49:08] been node you know you could do the same thing with node uh in fact i can do the same thing with
[00:49:12] node here or I can just do shebang you guys know about node right uh I don't know where my node is
[00:49:20] though is it nodejs or node that's always a problem uh there oh user bin node so yeah uh
[00:49:30] now that's another one so that one actually should work too uh so far have two shebang lines in there
[00:49:37] doesn't know what to do with it oh it's uh what am i doing such a dummy all right there we go
[00:49:46] so hello yes there we go so dino supports ts yes it does dino has full support how's it going
[00:49:52] for for uh type fruit so i actually think dino has a really bright future
[00:49:59] uh one of the coolest things about dino is that it is the only interpreted script that runs at an
[00:50:05] entire uh dealing as a scripting language interesting um uh dino is the only interpreted
[00:50:13] script i know of that runs in a full sandbox which means you have to explicitly give it access to
[00:50:20] your file system and to your network stack and a bunch of other stuff super cool uh so yeah
[00:50:27] cat what are you doing uh uh what am i doing today i well right now i'm talking about
[00:50:37] interpreted versus cabal languages and we're actually wrapping up the difference between the
[00:50:40] two uh multiple arguments and shebang uh uh yeah i don't know if i want to read it right now
[00:50:47] um all right so the takeaway here is interpreted languages are easier to write they're faster to
[00:50:53] write, but they're also generally less safe, particularly for large code bases. And this is
[00:51:00] a really good example of why you would use an interpreter language. Every time, I'm going to say
[00:51:05] this again, I say it all the time. Anytime you use a shell of any kind, you are coding in an
[00:51:12] interpreter languages. You're writing interactive code. Every command you enter is a line of code.
[00:51:18] And if you put that same line into a file, it becomes a script as soon as it gets an executable permission to allow it to run.
[00:51:26] At that point, you are writing code.
[00:51:29] So your terminal, I actually discovered this a couple of months ago and started changing the way that I teach.
[00:51:35] It's when I started teaching bash as a first language, because anybody who's using the terminal, and they should be using the terminal, everybody should, is already coding.
[00:51:43] Every time you run anything on the command line interpreter, you are running lines of code the whole time.
[00:51:50] So I encourage you strongly to learn, be it Bash or ZShell or Bosix or PowerShell.
[00:51:59] Learn your shell language because your shell, it's named shell, by the way, because it is, you can imagine an outer ring, a shell between you and the inside kernel of the computer.
[00:52:10] The shell interprets the commands from you and from other programs and then sends those, you know, commands to the kernel as system calls and other things.
[00:52:20] So that advances. So that that's how your computer works.
[00:52:24] So next time somebody asks you just to recap as we wrap up today, if you have any other questions, get them queued up because I'm going to ask to answer them.
[00:52:32] But as you can tell, interpreted languages are faster to write, but a little bit less safe, and they don't run as fast in general.
[00:52:45] And they also take longer to run, usually, longer to start up.
[00:52:48] And I do want to show you the stats on this.
[00:52:51] This is a tiny little execution speed.
[00:52:56] and compiled languages uh that are harder to maintain because they are longer to write
[00:53:02] but they're safer to maintain and they are generally more robust they can generally take
[00:53:07] on bigger scopes uh larger projects um and you know as soon as you need a larger language you
[00:53:14] probably should should should trash any of the interpreted languages if you're going to do a big
[00:53:18] project and start to do particularly now because there's so many options uh and this is this is by
[00:53:24] By the way, this is the reason I feel like Python is falling out of favor across the board.
[00:53:29] It's enjoying kind of a heyday it has for the last year or so.
[00:53:32] But I kind of think it's going to get dethroned here because it is really the age of compiled languages these days.
[00:53:38] Easy to write, safe compiled language is really where it's at.
[00:53:42] And that includes Go, Crystal, Julia.
[00:53:45] And on every level, there is a compiled language that is your favorite domain language.
[00:53:52] You know, these are all compiled languages that are much safer and more robust to write.
[00:53:57] But yet you can write in almost as quickly as you can write in interpreted languages.
[00:54:00] So the space between compiled languages like C before and Shell, the original interpreted languages were like Shell and C, and there was nothing in the middle, right?
[00:54:11] In fact, Perl came along and kind of wasn't really intended to be in the middle, and people adopted it in the middle and started using it.
[00:54:16] Python, PHP, a bunch of other stuff in the middle started to evolve.
[00:54:20] And then it kind of moved away from that.
[00:54:22] We had Java in the middle of that, which was both interpreted and compiled, which I'll
[00:54:25] talk about another day.
[00:54:26] And then we're kind of moving away from that because the compiled languages are creeping
[00:54:32] in and the interpreted languages like Bash and Dino are getting more and more powerful
[00:54:36] because you can use TypeScript, right?
[00:54:38] TypeScript is solidly in the compiled space because it's a very strictly typed language.
[00:54:43] TypeScript is strictly typed interpreted language.
[00:54:47] It's one of the first ones ever.
[00:54:49] So the idea of having that, and it's so impressive that Guido himself cited TypeScript as a reason for adding strict typing to Python in upcoming versions, even more than he already is.
[00:55:01] So the world agrees that we need languages that need types, the option of having strict types for larger projects, whether it's interpreted or it's compiled, the world agrees on that.
[00:55:16] so we're starting to see interpreted languages have strict types and we're also seeing you know
[00:55:22] compiled fast awesome languages become easier to write and safer to write and those languages like
[00:55:27] i said include go rust and the gang uh so um yeah no mpm with dino at all uh that's probably one of
[00:55:34] its biggest uh claims to fame dino dino actually took one from go and decided to use direct uh
[00:55:40] direct module inclusion uh from get repos and stuff for its imports which is just exquisite i
[00:55:46] I can't tell you how.
[00:55:46] Cargo Rust, I think, does kind of the same thing.
[00:55:49] I think, though, there's still a repository for Rust, if I remember right.
[00:55:52] I'm new to Rust.
[00:55:53] Don't blame me for not knowing it.
[00:55:55] I'm learning it.
[00:55:55] So this has been kind of an overview of interpreted versus compiled languages.
[00:55:59] Hopefully the journey has been fun and educational.
[00:56:02] I'm going to turn the fish back on and take a break.
[00:56:05] But I'm answering a couple questions here.
[00:56:09] Godot allows C Sharp, too, but a lot of C Sharp tools are about it.
[00:56:12] Yeah, C Sharp is a compiled, strictly typed language.
[00:56:16] um not really much else to read here thanks for your participation thank you studio audience
[00:56:21] and i'm going to take off see you serious rush projects i do too i'm not saying don't use cargo
[00:56:29] i never once said that i'm i'm saying i'm saying to to get to the core of the language and learn it
[00:56:35] i don't think you should jump in with cargo the way the book does personally so my mini projects
[00:56:40] will not have anything to do with cargo uh and then because i want people to get into the habit
[00:56:44] of compiling because then when they go to see they'll understand what's going on cargo hides
[00:56:48] too many of those things from people okay so um let me go ahead and do a twitch mark
