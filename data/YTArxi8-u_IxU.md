# How to Write Better Code Comments (Tips for Non-Native English Speakers)

Answers a question from a non-native English speaker about writing code comments, after a caution about using GitHub Copilot on proprietary code. Recommends starting with minimal comments, skipping ones that restate the obvious, involving native English speakers in review, and fleshing out documentation after refactoring. Also argues against very long identifiers and shows how to look up Go documentation in Vim with Shift-K.

• Start with the simplest code comments possible
• Maybe turn your TODOs into comments
• Don't write stupid comments that restate the obvious
• Have a native English speaker review or write the main comments
• If you are already doing peer review make sure the native speakers do as well
• Avoid the temptation to spend to much time on comments up front
• Avoid the temptation to put your docs into your identifiers
• Write about why it exists, not so much how it works
• Don't forget to include resource consumption considerations

https://research.google/pubs/pub51783/

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 The question and a Copilot caution
1:49 Start simple and skip obvious comments
2:51 Get native English speakers to review
4:17 Don't overspend on comments up front
7:09 Flesh out comments after refactoring and examples
9:18 Don't put documentation into identifiers
11:25 Looking up Go docs in Vim
14:42 Recap of the recommendations

`#codecomments #programming #golang #vim #documentation #codereview #codingtips`

## Category

Science & Technology

## Transcription

[00:00:00] you go okay so here's one how do you what do you recommend so let me actually read you the full
[00:00:03] question okay this is just a short version of the question so the title is easier but
[00:00:07] the question is actually a lot longer than this um let me see here okay here we go uh hello i'm
[00:00:14] good streaming i have a question i am a non-native speaker when i code i spend less of time refactoring
[00:00:19] my code comments uh i was using github copilot which helps me a lot on the code side but not
[00:00:26] commenting do you have any recommendations i'm going to really really avoid making a comment on
[00:00:34] github copilot other than to say use of github copilot for an enterprise project is probably
[00:00:39] illegal because it has we it has been proven to have cached proprietary code and any enterprise
[00:00:48] that has any amount of requirement for legal pedigree on code that's been committed will if
[00:00:54] they find out you're using copilot the legal team will come after you and if i know this is true at
[00:01:00] ibm i don't know about other companies but i'm do not use be very careful about using copilot on any
[00:01:08] proprietary enterprise project that you don't own because it's very likely that somebody's finally
[00:01:15] going to sue somebody over use of it because they should because it's got tons of of code
[00:01:21] illegally obtained code inside of it embedded in it including stuff like it's it's got illegal like
[00:01:27] you know code tokens and that'll like allow people to break into systems
[00:01:35] because they didn't care they just pointed it at a huge code base on github without doing any
[00:01:40] checking whatsoever on the code i was i didn't want to make this about copilot but i'm just
[00:01:44] telling you make absolutely sure that you know you know about that so comments let's get back to the
[00:01:49] comments thing all right so the code comments the only rule of recommendation i can tell you is
[00:01:55] don't start with the code comments so i would say start with simple start with the simplest
[00:02:01] uh code comments uh possible and you know what maybe maybe uh turn your to-dos into comments
[00:02:12] right i would say don't write stupid comments uh that restate the obvious i hate this
[00:02:24] i hate this uh i get that i read that all the time just don't do that right don't if you think
[00:02:31] you have to have code coverage or you have to have you're gonna get some rank that's wrong
[00:02:36] because you don't have a comment so you write a file like i mean the people who do that should
[00:02:38] really be slapped i mean you should be slapped they should be taken in a corner and slapped
[00:02:43] not really not really i'm not i'm not i'm not saying there should be violence involved
[00:02:50] metaphorically
[00:02:51] i just it just drives me crazy okay but i have i have okay let's see have a native english speaker
[00:03:06] uh review or write the comments
[00:03:10] i mean this goes without saying right i don't know how many times i have read stuff from people
[00:03:19] who don't speak native english and they put comments and they get it gets into production
[00:03:23] code and nobody cares and it just makes it i'm like this doesn't have any semblance of reality
[00:03:29] And they didn't even have, look, look, if you are, if you are already doing peer review, which you should be doing, make sure that the native speakers do as well.
[00:03:50] I mean, if you should at least have one native language speaker on your team, if you don't have a native language speaker for that target language, then you're doing it wrong.
[00:03:59] i'm sorry you can get mad at me and i i feel so bad for the people who have to learn english in
[00:04:05] addition to everything else that work in tech i didn't make the rules and i got born in america
[00:04:10] which is not really english right it's american english american i speak american but you know um
[00:04:17] and and you know so another thing to avoid avoid the temptation
[00:04:22] to spend too much time on comments up front.
[00:04:26] And I'm going to throw some shade on myself here.
[00:04:31] I cannot tell you the fact.
[00:04:35] There's definitely somebody in the Twitch stream right now
[00:04:37] who's going to laugh at this
[00:04:38] because I know they've seen me do this.
[00:04:40] I love to write and I think while I write.
[00:04:45] So when I'm working through an algorithm
[00:04:47] or I'm working through a code that I'm going to write,
[00:04:49] I will write it out.
[00:04:50] So I'll say, well, fine, I'm going to write the comment.
[00:04:52] so i will write a comment for a function which ends up needing to be like three functions or you
[00:04:56] know a structure with two methods in a function and maybe another package function and some default
[00:05:01] instance of that function right but that's not how it starts out it starts out as a comment
[00:05:07] and so i say fine i'm gonna write the comment first i'm gonna do a comment driven development
[00:05:10] right and so i start thank you for the following i'm like writing the comment like i'm tapping out
[00:05:15] my comment and and then i get this all comment done and it's all beautiful and everything and
[00:05:20] i don't have to tell you how hard it is to write i mean you have a really great ide comments are a
[00:05:24] pain in the butt no matter what language you're doing them in because you're writing markup it's
[00:05:29] like a language it's syntax right you gotta you gotta have the title and the header in the right
[00:05:32] place you gotta do indentation for certain things i mean you end up writing all this great code but
[00:05:36] you end up throwing away the comp so i cannot tell you how many times i have over spent my time
[00:05:43] writing the comments which i would like to tell myself was worthy worth it mentally because it
[00:05:47] it helped me get my head around what I was doing and making better code in the long run. Maybe so,
[00:05:51] but most of the time I feel like it was a waste of time. I feel like I just totally, totally
[00:05:55] wasted my time. I just needed the basic to-dos. Okay, this is what it needs to do and this is
[00:06:00] what it needs to do and this is what it needs to do. And then, you know, don't, I do think that
[00:06:04] you should take kind of a fluid approach to your coding and you shouldn't spend too much time in
[00:06:09] analysis up front. You should just start writing it. And then when you get the code done, you'll
[00:06:13] be like, okay, now I see where this is going and it needs a layer of refactor early. Kind of very
[00:06:19] agile to do that way, right? And it needs a layer of refactor. So then we refactor that before we
[00:06:23] make a release of it or something. We keep it all in a separate PR or whatever, separate branch.
[00:06:28] And then you can just kind of let it flow and just move around. I don't like analysis paralysis.
[00:06:36] Oh, thank you. I mean, I've been, for the sub there, I mean, I've been paralyzed by
[00:06:41] overthinking how code should be or what a name should be uh so many times and many times people
[00:06:48] have actually seen that wow two subs thank you and you know people see these things and they're like
[00:06:53] oh you know they they uh three subs we're gonna get a hype train um so i i just have to say that
[00:07:02] this has been one of those those things that i just have to own up to so i honestly i am not a
[00:07:10] comments person early on these days what i like to do is i like to come at it i like to do the
[00:07:16] minimal comment up front so i know what i'm doing god so many subs and then and then after that what
[00:07:24] i do is i'll come i'll come back to the code and and and and after the code has been refactored
[00:07:31] ever since i started changing to do this and i have to admit it's probably been about the
[00:07:35] beginning of this year um especially my go code i've noticed that what ends up happening is my
[00:07:40] code gets refactored out right and by the time it comes to right making my example tests and
[00:07:44] everything okay i'm like now i'm ready right so because once you have an example test you're like
[00:07:49] okay this is a consumable piece of code that that that a user is going to read about or developer
[00:07:54] is going to read about and they're going to they're going to understand it and so when i'm
[00:07:57] writing the example then i'm like okay now now it's time to flush out that comment of what this
[00:08:02] thing is doing and that would be the time to bring in a native speaker it could be an intern
[00:08:08] that you're not even paying you should pay your interns by the way but you know it could be
[00:08:13] anybody you just bring in somebody else and say here's an example of the code this is how it's
[00:08:18] working now write our code documentation for us you know go flesh out what these algorithms are
[00:08:24] doing and and by the way if you're an intern you feel like you're getting you know stepped on by
[00:08:28] being asked to do this think again because you're being asked to review the code base and learn in
[00:08:33] the process i mean that everybody will tell you how do i learn go or whatever right that you you
[00:08:37] read go you read go you read good code you go in there you evaluate it so you know becoming a qa
[00:08:43] person or an intern or an evaluator or somebody who's just just making sure their code's been
[00:08:47] been written well has good documentation it's a wonderful opportunity particularly for beginners
[00:08:51] to learn about code so if you're you know the junior don't use that word by the way use entry
[00:08:56] level or something. Don't call yourself a junior ever. So if that's you, then just accept it and
[00:09:04] go for it. And if you're a foreigner, then you don't speak the language. You can go to that
[00:09:09] person and you can get them to input and then you can talk back and forth with them and make
[00:09:12] a good friend and get them a beer or something and you're good. You're good to go. And lots of
[00:09:18] subs. Thank you. So that's all I really have to say about that. But I can't overstress this last
[00:09:26] one i'm not saying don't write comments see there's there's there's there's there's there's
[00:09:32] too much of a good thing my friends there's too much of a good thing i mean you you might think
[00:09:41] you know that really freaking long names is a great thing right because it makes i don't have
[00:09:46] to write comments i got really big ass long names that i have to and i have a really big fat bloated
[00:09:51] IDE that can automatically complete my 50 character long identifiers or I can I can go in and redo my
[00:10:01] my comments all the time so you you might think that these things are a good idea but but um and
[00:10:07] one of those things that I've always been you know rough on myself and others about is like
[00:10:10] oh you don't have comments in your code you suck you're a bad person and like you know actually I
[00:10:15] would rather have smaller identifiers that are more to the point that make the code easier to
[00:10:21] read and if anybody if anybody this is sort of related right but so like uh i'm gonna put this
[00:10:26] to avoid the temptation uh to put your documentation your your docs into your identifiers
[00:10:36] uh people hate huge identifiers they do i they can they can say they like them all they want
[00:10:46] oh the the names i don't i have the proper names i don't need to do no that's bullshit
[00:10:50] because because unless you're gonna like rename the struct you know so i guess i guess it depends
[00:10:58] on the local localized scope you can probably get away with that right and uh just just make sure
[00:11:04] you don't you know i'll keep that one out of there that's kind of mean but but just just you
[00:11:08] know avoid the temptation to put to use really really really really long names as a as a replacement
[00:11:14] for your document for your for your good documentation because it's just it's just
[00:11:19] nobody wants that they just don't they don't want that they they any any ide if you hover over the
[00:11:25] name it will give you the entire documentation let me show you so like if so you know you're
[00:11:29] talking doc stuff right so here i'm doing keg let me go in my command here and this is all
[00:11:34] document related i promise so file path join hmm i wonder how to document that shift k there it is
[00:11:41] right there file path join blah blah blah blah file joins blah blah blah now what would you have
[00:11:45] rather had. Join the string with the thing and the thing here, like, you know, some like big ass long
[00:11:51] thing. And the other thing I like really about Go is that they put, they incorporate the package
[00:11:56] name is something called don't stutter into the thing. So file path join, right? If join were just
[00:12:03] by itself, it would be like join file. If you had some generic package, it would be some generic
[00:12:08] package name dot join file path, right? But the thing, one of the things I really love about Go
[00:12:15] is that the culture, the idiomatic go way to do this is to create packages that have
[00:12:20] meaningful names that can be, that then the verbs and stuff, the things and the verbs
[00:12:27] can be, they become, you know, qualified because they've got the package and then the package
[00:12:32] can be the other stuff.
[00:12:34] But so I don't need a long identifier for this because I can look it up anytime.
[00:12:38] And this is Vim for God's sake.
[00:12:40] I mean, people give me a bad time because I'm using Vim all the time and I don't have
[00:12:43] a big powerful ID.
[00:12:44] well i don't need it because i have capital k by the way this works this has worked in vim
[00:12:48] for more than two decades people don't know about this they don't know that almost every language
[00:12:54] that supports it has oops renders not supported because oh that's because i haven't imported it
[00:12:59] yet it will that will be there as soon as i import it i mean but it works for anything like
[00:13:03] this one even you can like look at this one there it says what that is fs okay so that's that one i
[00:13:08] haven't got yet i haven't imported that one yet but it's once it's imported it'll like show you
[00:13:12] some of them aren't documented some of them are is equivalent to blah blah blah i'm using this
[00:13:16] constantly and by the way this is why i don't like tab completion for this stuff because when i want
[00:13:22] to look at the syntax of a thing i don't just want to hit tab and guess which one's the right thing
[00:13:27] i usually want to see the little bit of notes that come with it so i've got the full signature right
[00:13:32] there and i can read all this stuff and it's just as fast as if i had a tab and it doesn't
[00:13:36] fucking annoy me by popping up all the time so this is a separate video i'm kind of like doing
[00:13:41] two videos at once so i'll stop but it's again it's another reason that you don't need to have
[00:13:46] excruciatingly long names and you can just put the comments but do make sure you have the comments
[00:13:50] because you know for all those reasons we just covered there's the current say has to stay here
[00:13:55] because so that's interesting because this is this is an internal function and that comment that's on
[00:14:00] that function uh it was was was there you know automatically that that that's interesting because
[00:14:06] because that's a private, that's a, that's a, I didn't realize that it was even going to highlight
[00:14:10] like that. That's really cool though. Invalid type error. Anyway. So yeah. I wonder why it said
[00:14:19] invalid type. Here's a long one. That's probably the longest you're ever going to see me write.
[00:14:22] I choose decks with, and that, that, that is a pretty big ass name, I have to admit,
[00:14:28] But that, you know, that is better than, you know, a shorter one with an options list.
[00:14:37] You know, I guess I could do that.
[00:14:38] That'd be another way to go.
[00:14:39] That's about the longest you'll see me write.
[00:14:41] And that is pretty damn long, I'll admit.
[00:14:42] So anyway, let's go back.
[00:14:45] What were we looking at anyway?
[00:14:46] We're looking at this.
[00:14:47] Okay.
[00:14:47] So yeah, start with simple code comments.
[00:14:49] We're kind of, don't make them too big.
[00:14:51] Don't go crazy with your identifiers.
[00:14:52] Do make sure you write the code.
[00:14:53] Write enough of it in line so it prompts you to remind you during your development what
[00:14:58] it was for.
[00:14:58] especially if you have an ID like mine, like Vim,
[00:15:01] that'll show you what you're doing, why you're doing it,
[00:15:03] so you can remember what it was, why you named it that.
[00:15:04] And then have somebody review it before you publish it.
[00:15:07] That's really it.
