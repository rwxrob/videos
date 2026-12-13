# LLVM Has Changed the Game, How Interpreted Mania Took Hold, Then Died

Argues that compiled, strictly typed languages, helped by LLVM, are pushing interpreted languages back, and traces the rise of interpreted languages from early web CGI through Python, PHP, Ruby, Node and CoffeeScript to the return of strict typing with Go and TypeScript. Also defends Perl's role as a command-line replacement for sed and awk, criticizes PHP, and briefly discusses Clojure, Scheme and JVM languages.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 LLVM and the shift back to compiled
0:27 From C and CGI to interpreted languages
1:26 Node, CoffeeScript, and peak interpreter insanity
3:14 Strict typing returns after the Java backlash
4:35 UnityScript and the pain of loose typing
5:52 Bundling Perl code for portable distribution
6:38 Why Perl still matters for regex
9:11 PHP versus Perl and the LAMP stack
10:47 Clojure, Scheme, and JVM languages in enterprise

`#programming #llvm #perl #golang #python #php #javascript #regex`

## Category

Science & Technology

## Transcription

[00:00:00] yeah i can't even talk that the python 2 3 thing becomes irrelevant in a modern language and by
[00:00:07] modern language i mean modern languages are now compiled lovm has totally changed the game
[00:00:14] interpreted languages are dead except for bash and little stuff you're going to do here and there
[00:00:22] it's kind of fun to watch the pendulum swing back i i love watching it so the you know when
[00:00:27] It used to be all about the C, right?
[00:00:28] And then the web was invented
[00:00:31] and nobody wanted to code backend CGI web code in C.
[00:00:35] So what do we do?
[00:00:36] And then we started writing shell code
[00:00:37] and everybody got hacked
[00:00:38] because shell's really horrible for that.
[00:00:40] In fact, the example in the Linux command line
[00:00:44] is in shell.
[00:00:45] It's a CGI script.
[00:00:47] And then Python came on this and I'm like,
[00:00:49] oh God, thank you.
[00:00:50] And the whole world went ballistic for Python and PHP.
[00:00:52] And so we put that everywhere
[00:00:54] and all of a sudden interpreter languages were king.
[00:00:56] javascript was being used all over the place uh it's interpreted interpreted interpreted that was
[00:01:01] when all the extra shells came out z shell tc shell fish everything it's all about interpreted
[00:01:06] uh it was all about interpreted interpreted interpreted and and then what and then so and
[00:01:12] then ruby came out and we had ruby was pretty much the climax of the interpreted insanity and
[00:01:16] i loved it i was there with them i was writing wrote the ini library for for ruby i was right
[00:01:20] that long with them i'm not saying that i wasn't a part of it it's yeah it's kind of like the
[00:01:25] centralization versus decentralization and then all of a sudden what and then and all of a sudden
[00:01:29] and then it got really nuts so node came out right ryan doll kind of grabbed node with as much
[00:01:36] thought as notch made minecraft and he threw it out there and now the whole world's using node
[00:01:42] which he doesn't use anymore by the way just released you know and i did it was a long time
[00:01:48] time ago and so then he he he um so yeah he stumbled and what what if we put v8 you know
[00:01:56] in college you know he's experimenting and so and that so so no but it wasn't even node
[00:02:01] it wasn't even node that was the that was the climax of the interpreter insanity it was coffee
[00:02:07] script coffee script which you can almost track i i kid you not if you look if you look at the wave
[00:02:16] all right if you look at the wave coffee script was when good people started making blog posts
[00:02:26] that said you know i appreciate the developers are doing this and everything and in their snowflake
[00:02:30] kind of snowflake kind of way they said but you know i just think we should use javascript right
[00:02:35] there i think we're kind of pushing the boundaries of having an interpreter for an interpreter for
[00:02:39] an interpreter i mean i kid you not that's what it was an interpreter for an interpreter for
[00:02:44] interpreter i mean the interpreter insanity kind of culminated in coffee script and and then what
[00:02:50] happened so i did so why do you why do you do this outside of my of my working hours why why do i do
[00:02:57] this oh uh i maintain a legacy copy i didn't know that but i'm sure you did i did not know that i
[00:03:06] wasn't it this is not a personal attack so so so you know what i'm saying and then what then
[00:03:14] then go comes along and i want to i don't know this for sure go is the first let somebody said
[00:03:20] okay it's time for strict typing again we need strict typing we this interpreter insanity has
[00:03:25] gone crazy we're not going to call it that but we're going to move on let's disinterpret it won't
[00:03:29] tie us through too uh and so we need some strict typing and even i posted in my i posted it in my
[00:03:36] thing guido van rosen said i have learned through sad experience this is exact quote i have learned
[00:03:41] through sat experience that for larger projects strict typing is requirement this is exact words
[00:03:46] i have the quote in my discord you can go look at it um and and he's actually showing how they're
[00:03:52] bringing typescript um into python because the untyped languages are the worst and and so you
[00:03:59] know but you can understand we had java that's what pushed us into the interpreted insanity
[00:04:04] java was so overly strengthly typed and so monstrously bad and so draconianly class-based
[00:04:12] blueprints and so anti-object-oriented programming and it confused the fuck out of everybody and then
[00:04:18] what so everybody's like oh please just give me an interpreter language any interpreter language i
[00:04:22] don't care and then we went crazy with the interpreter languages and now we're coming back
[00:04:26] now we're coming back so the whole world is like we're like okay it's time for me to
[00:04:35] think about my types and you know there's another couple disasters unity for example
[00:04:40] what happened to unity script did you guys see that one that was fun unity script lived for
[00:04:46] maybe what three months you know what i mean oh another one so go to godot godot or godot depends
[00:04:55] how you say it right they had sort of a unit they had unity scripts you don't even know it existed
[00:05:00] unity script was javascript for unity but it was so bad and there were so many errors made with it
[00:05:05] that everybody like overwhelmingly there's still documentation in it uh used the c sharp stuff the
[00:05:11] mono stuff right and so they stuck with that and so basically everyone was getting burned because
[00:05:18] of loosely typed languages and like oh shit what have we done to ourselves i mean coffee script was
[00:05:23] one where they go no man no just no no this is no this is like the worst of python plus the worst
[00:05:30] of javascript and a brand new syntax that i have to learn that i don't even know it's like and it's
[00:05:37] and we totally lost our lost our focus because the job i think i i'm going to blame java and c++
[00:05:43] for pushing us into that because that was the only alternative like hell no i don't want i don't
[00:05:47] want strict inheritance oh my god no and so we're like i want a loosey-goosey language where i can
[00:05:52] actually program object-oriented programming. Writing Perl code that had to run on 52,000
[00:05:57] machines that had to be encapsulated to run on everything. I thank God there was a thing called
[00:06:02] Perl.exe, which basically took the Perl interpreter, bundled it together with the Perl code and
[00:06:08] unpacked the interpreter and ran it as a single operation. If you can think about how wasteful
[00:06:12] that was, but it was the only way for us to distribute our code in a way that was portable,
[00:06:16] period. And you see this kind of shit with Perl virtual environments and stuff like that.
[00:06:21] problem is, is you can't bundle that Perl virtual environment and send it along with Perl. I'm sorry,
[00:06:25] Python. And so that's essentially what you get with LLVM. That is exactly what LLVM is.
[00:06:30] The only downside of LLVM is that the code has to be compiled. That's it. And people want to do
[00:06:38] that anyway. Perl is still very much a thing. Yep. Perl is still a thing, but not for big
[00:06:42] applications for what it was intended. And I'm going to actually do a video on that.
[00:06:45] Perl regular expressions are the industry standard. There's no debating that. There's
[00:06:50] overwhelming evidence of that and the pci lib pcre is included in every other language uh pretty much
[00:06:55] so that's what pearl is an awkward replacement auken said replacement the end it was never meant
[00:07:02] to be more and you can go watch stupid you can go to rwx uh you can go to rwx uh dot gg slash uh
[00:07:09] stupid or slash don't i don't remember what it's called uh slash pearl and i'll give you a big long
[00:07:14] uh article about why pearl uh saying pearl is dead or is a read-only language is stupid because
[00:07:21] it just means you don't know what pro the ability for pearl to even fill in the gap between c and
[00:07:27] shell as a back-end language for web development is proof and testament to its amazingness was it
[00:07:33] meant to be a systems language that had thousands of lines of like enterprise code like python is
[00:07:40] is being used for today hell no it was never meant to do that it's a testament to its amazingness
[00:07:46] that it was ever even to fill that gap and so when people uh yeah people people who slam pearl
[00:07:53] they just they don't know it so just don't slam it until you know what it is and what pearl's
[00:07:57] primary purpose larry's wall's purpose was when he made pearl was to replace said and awk and tr
[00:08:03] and cut and all of these things that are like all different they have different kinds of regular
[00:08:08] expressions all over the place his goal in writing pearl was to write a command line tool that would
[00:08:13] replace those things and synchronize men to this day it still dominates at that thing people who
[00:08:18] use awk and said and don't know about pearl i feel sorry for them because they just don't know
[00:08:24] better and they do it pearl is on every system that's been built in the last 25 years and it's
[00:08:30] right there for you to use from the command line do you need to write a full script on it hell no
[00:08:34] are you a pen tester and you break into a system and you want a powerful thing over there without
[00:08:38] having to ship over a payload. It's there. You wouldn't be writing your stuff in there. It's
[00:08:43] got a full HTTP library. Actually, it doesn't. You got to get that from CPAN, I think, which is
[00:08:47] good. The only downside is it's a little bit slower to boot because it's a little bit bigger
[00:08:52] than AUK. That's it. And that's not an issue today. So, so yeah, but you know, who doesn't
[00:08:57] want to learn the industry standard regular expressions? Most people don't think they have
[00:09:00] any relevance today, but they do. That's another rant. Maybe I'll cut this thing up and make it
[00:09:05] into multiple videos i need to get ready i have to teach at five but um but i do want to say uh
[00:09:11] about the vi thing and the bsd thing uh nasal demons uh and fear is a minus is a minus oh i
[00:09:18] don't know about those pro but php i can do it too um yeah i i can't believe anybody would ever
[00:09:29] compare php to pearl php is a template language gone horribly bad php is a demented monstrous
[00:09:41] unmanaged frankenstein's monster of a mustache library that's what php is that's exactly how it
[00:09:50] came to be by the way absolutely no direction oh yeah php i learned it too i i could a lot of
[00:09:58] things in PHP. Perl and PHP are almost similar in the sense that they both understand regex.
[00:10:03] That's pretty fair to say. That's pretty fair to say. Yeah. Uh, writing a closure in Java. Oh,
[00:10:11] writing closure. See, I, I think, I think I could get into closure actually. I probably could. I
[00:10:15] never done it. People hate the parentheses, but I think I could get into it. Thought with P.
[00:10:20] Well, the P, the fact that PHP, Perl and Python stayed together, that was good because everybody
[00:10:26] could still write lamp stack applications you guys remember that there's still colleges teaching
[00:10:32] lamp stack yep what is it lamp stack impressed myself that i learned coding after php was my
[00:10:42] first impression but you know what it's like it's whatever brings you to it you know and you learn
[00:10:47] the next thing and go from there i'm going to take a quick break uh as a lisper i really just like
[00:10:52] closure why sell it with java because there's a jvm on their enterprise environment and they
[00:10:58] want to get it what's your opinion on scheme um scheme is according to forbes magazine uh scheme
[00:11:05] was one of the two highest paid languages you've never heard of in 2015 uh the other one anybody
[00:11:10] want to guess go uh everybody knows go now it's like it's not not a secret anymore so um scheme
[00:11:19] Even closure and the JVM languages, I think they're, I think they have the, their biggest
[00:11:24] relevance is in enterprise environments that have already invested a lot of money in Java
[00:11:28] virtual machines.
[00:11:29] So they've already invested in the Java ecosystem.
[00:11:32] So those kinds of things, this is why you see Jython too, right?
[00:11:35] We saw a lot of Jython at IBM because, because people have already invested in some sort
[00:11:40] of JVM environment and they just want to put it on top of everything else.
[00:11:47] or did I get that wrong? Am I mixing up closure with scheme? I am. I am scheme. Closure is scheme
[00:11:55] on Java. That's right. I mixed them up. Sorry. You're talking about scheme. Is scheme the one
[00:11:59] that's like Lisp, right? What am I done teaching today? Um, my sessions end at nine.
[00:12:07] Um, and then after that, I, uh,
