# Use Go if err != nil Idiom

From 2021. I may have changed my mind on some of this.

Explains the common Go idiom of returning a value along with an error and checking `if err != nil` right where the call happens, including why Go has no exceptions. Also covers if statements with initializers, avoiding else blocks, why libraries should not panic, and using the log package to report errors on standard error.

[code snipped]

Using this idiom is common, correct, and clean. People complain, but it forces dealing with the error early. (Exceptions will never be a thing in Go. They've been proposed twice and shot down for good reason.) It is also idiomatic to return at least two value from most functions, the value, and an error. Get into the habit of doing this.

    #golang #nil #tips #errors

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

See http://rwxrob.tv/schedule for scheduled streams.

[ZETID:20210930002005]
https://github.com/rwxrob/zet/tree/main/20210930002005

Chapters:
0:00 Example function returning a value and error
4:15 Why Go functions often return two values
6:08 No exceptions: handle errors where they happen
7:06 If statement initializers, scope, and avoiding else
9:12 Ignoring return values and declaring variables first
10:52 Why you should not panic on errors
15:08 Logging errors to standard error
17:02 Why if err != nil keeps code readable
18:30 Tab indentation and width in Go
20:07 Final advice: when in doubt, return errors

`#golang #errorhandling #programming #go #codingtips #learntocode`

## Category

Education

## Transcription

[00:00:00] lot of extra questions i leave from go coders which is really great i i love that people are
[00:00:04] dabbling and they're getting into it and uh i had a question from uh remember the twitch community
[00:00:10] here about this so if you if you have if you know um you know it's like q equals i don't know
[00:00:21] I don't know, foo equals, I will say, you know, I don't know, bar, I'm just guessing.
[00:00:36] So we write a function, func bar, you guys know the pattern here, you've seen it a million
[00:00:42] times, so bar equals return false, you know, it doesn't really matter, we're just forcing
[00:00:48] to do dumb things and so then we say this we say if you know if if uh so we'll say um false and nil
[00:01:03] how about this how about we say how about we say uh bar and nil and then we say i don't know
[00:01:11] i mean you could do anything here you know and you'd say if some other condition then you would
[00:01:16] return something besides bar and nail. It's very common to return two things from, from a function.
[00:01:22] Uh, in fact, it's one of the more common idioms, uh, in all of, uh, oh yeah, right. Funk bar.
[00:01:30] Sorry. Thank you. So string error. This is, this is really the source of the question. The question
[00:01:36] is about this, is this common and how do you deal with it? And the answer is very go like,
[00:01:44] um, and so you would do bar, and then you just say, and then you would say, error, there's two
[00:01:52] ways to do this, equals nil, and then you do something with foo, so, you know, fmp, println,
[00:01:59] you know, foo, if there's a foo, uh, actually, no, if you would do this, you would say,
[00:02:05] I mean, log dot, oh, I got to talk about this, I want to talk, I'm just kind of shooting for the
[00:02:11] up here but i want to make sure you do this so print alone uh uh and you can just print out the
[00:02:17] error if you want all right so results make sure this code runs how about that um so
[00:02:24] um damn it come on rob you better do better uh temp i mean let's just do go run instead so right
[00:02:38] temp slash food.go one variable return to already right well it's I mean there's lots of ways to do
[00:02:47] this and we're going to talk about all the different ways that you'll see this and and
[00:02:52] I'm gonna this will be a kind of a mini lesson for go food declared but not used yeah that's
[00:02:57] always a problem otherwise okay so if we make it down here and it's another thing too you would
[00:03:04] just do these like return uh people ask all the time is that idiomatic to do that absolutely is
[00:03:10] an empty return um it's actually better to do that and have kind of you know descent logic than
[00:03:18] other things so fmt println and foo we'll print the the value of foo so that now everything should
[00:03:27] be used and anyway i mean it's just totally contrived i'm just doing it really quick
[00:03:31] uh oh right right right i forgot about this this is this is sort of the problem okay so
[00:03:37] uh yeah i don't know about this this is going to be interesting so
[00:03:45] yeah we could do we could do underscore here and yeah all right so so let's let's actually do it
[00:03:54] let's do let's do the two ways that i'm kind of getting into the two different things i want to
[00:03:59] you i'm sorry this is very organized but um so this is working and it doesn't print anything right
[00:04:05] why because um i mean let me do the full screen here all right so let's let's break it down so
[00:04:15] first of all what's up with returning to uh what's up with this right uh
[00:04:29] So what's up with the string error thing? Why are we returning two values? So returning two values is common. It's common in Go. In fact, it's more common than returning something and having to check out what its value is.
[00:04:46] Now, I know there's lots of other languages that do that.
[00:04:48] Some of the languages that will allow you to return any different type.
[00:04:52] There are some languages that will say, you just return one thing and it can either be an array or it can be a tuple or it can be an error condition or whatever.
[00:05:03] And it's up to the people calling it to decide what it is and to unpack it.
[00:05:08] And that's very much not the idiomatic go-away as far as I know.
[00:05:13] So this is very idiomatic go.
[00:05:16] In fact, I tend to do something else.
[00:05:19] I'll do, so like, I'll, if I, the only other way of doing this is like, I'll sometimes do this.
[00:05:30] And this is, I'll return just a string.
[00:05:32] But if I'm dealing with strings, and then I'll return an empty string as an error.
[00:05:37] And then if the, if it's a true state, I mean, if you know something there, I'll return something
[00:05:43] that's not empty. And that is only slightly better than returning two things at once.
[00:05:51] Right. Because why? Because you, you have to check it. You still can't chain anything. So
[00:05:57] a lot of people have been raised in, in languages that are, they like functional chaining, you know,
[00:06:02] call this and then dot like kind of like the date system does for go but that is really not common
[00:06:08] and go this is much more common so the reason for this is because there are no exceptions and there
[00:06:15] never will be there have been exceptions have been proposed at least twice that i know of
[00:06:20] and they've been shot down for good reason idiomatic go said this is idiomatic go idiomatic
[00:06:26] go says deal with the error where it happens and it makes for code that looks annoying and longer
[00:06:34] and stuff but it's better code i promise you it's better code because you know what's up you don't
[00:06:39] have to put off all your hand error handling to the end of the page down in the exception somewhere
[00:06:45] that you may or may not have trapped and that's really bad code to do that it's also extremely
[00:06:51] poor practice to do anything that messes with execution inside of your function and this is one
[00:06:59] of the reasons i want to show you this so uh okay so this is somebody asked about this this is this
[00:07:06] is pretty common you can put in your if statements you can have initializers in your if statements
[00:07:11] that means you can have multiple ones separated with semicolon and it's very common to do that
[00:07:16] One of the reasons for doing that, though, that I want to show you is because that isolates the sort.
[00:07:22] Some people think it's easier to write it that way, whatever.
[00:07:25] But it isolates the scope of everything that's on this line into here, right?
[00:07:32] So I actually don't use this particular way very often.
[00:07:36] I tend to do this instead.
[00:07:38] I'll say, you know, val comma error.
[00:07:41] I mean, I would never use that name, but and I just bar like that, right?
[00:07:46] and and then i will do uh if i have a macro for this even if error equals nil print the error and
[00:07:54] do whatever uh this i want to show i want to caution you about something here so rather than
[00:08:00] do this you will see uh recently for assigning a variable and an expression yeah so and it use
[00:08:08] walrus operator yeah yeah python's trying to play catch up so so what do you got here so right here
[00:08:13] we can return this is this is the sort of descent logic thing you know like only the exceptions are
[00:08:20] the if statements and and you know the end result is what gets returned this is this there's no
[00:08:25] reason to ever write an else statement almost ever and go if you're writing an l statement and go you
[00:08:30] got to really stop and think why are you writing an l statement you know if statements yes switch
[00:08:35] statements yes l statements no i mean if you're writing an l statement you probably came from
[00:08:40] python because python doesn't have a switch statement but writing a big long if else if
[00:08:44] else is like totally not idiomatic go people laugh at you so so so do this and after you've
[00:08:51] seen enough code you'll see it so now in this particular case this return what does this return
[00:08:56] do uh this seems well it absolutely is i like i don't like putting it on the same line personally
[00:09:02] and the whole point of forcing you to handle the error up front is to have readability and
[00:09:07] cleanliness and et cetera, et cetera. And that's why I, this is my kind of way to do it. Now,
[00:09:12] sometimes I don't care about the error. And if you don't care about the error, you put underscore,
[00:09:16] right? Everybody knows this. Sometimes I don't care about the value. Sometimes I want to see if
[00:09:21] there was an error. And you do that, right? So on occasion, you might have to define both of them
[00:09:29] up front. You might have to declare, if you have multiple errors in your file, it's probably a good
[00:09:35] idea to define the error up front, right? To say something like this, to say like, to say error,
[00:09:42] error, and then down here, what is it? Is it a string? So, val or something. And then you could
[00:09:49] do var val, and then this becomes this. At a certain point, just be very, very careful, because
[00:09:56] sometimes this, what is this up? What's up here, right? This has, one of these things has been
[00:10:02] declared and the other one hasn't so this one is going is not going to be a new one it's going to
[00:10:08] overwrite whatever the other one was and this is going to be a new one that one might not compile
[00:10:12] if I remember right go uh run temp food I go there's there's one situation oopsie too many
[00:10:20] return values all right so so here um so here's one here's the oh right right right right sorry
[00:10:29] uh yeah so we would just do actually we don't need i'm keep thinking it's a regular function
[00:10:36] so let me do this we do fmt println and val right and that that will that will probably compile let
[00:10:45] me check yeah so this prince bar right calls bar here uh log dot fatal it seems weird okay so
[00:10:52] so this okay i'm glad somebody asked and then we'll end this video i don't want to get too long
[00:10:57] so you will sometimes first of all i have to absolutely tell you banish this from your
[00:11:03] thinking it is all over in youtube it's all over in the beginner documents it's even in a lot of
[00:11:09] print books that are really totally good and you should never ever do this i don't know why they
[00:11:16] write it somebody along the way thought it would be a good idea to write it this way because it
[00:11:20] made sense just to people who understand go but now we have beginners who've been using this what
[00:11:25] i'm about to do so what i'm about to do is really really bad they'll put a panic here a panic error
[00:11:32] if you ever write this code you should be fired on the fucking spot and yes i used an f word in
[00:11:38] a youtube video seriously don't ever write this code and go ever don't ever write it okay and and
[00:11:46] people people think that that panic is some sort of like you know simplified version of exceptions
[00:11:53] and stuff. And there are ways you can do that that are very convoluted and too magical for my taste.
[00:12:00] I'm just telling you, if you do this, people will yell at you because this, if you write code that
[00:12:06] has a panic in it, there people, especially in a library, okay, in a library, that code will crash
[00:12:13] with a huge, ugly, uncontrollable, unreadable, you know, problem. The only time you should be
[00:12:21] panicking is if you have some sort of like magic going on in the beginning uh if it is with recover
[00:12:28] hell no people do look i'm just telling you my opinion on that is using panic and recover is a
[00:12:34] massive fail so it is a way for you to transfer you know processing to different areas of the
[00:12:40] thing of the program and stuff but in every case it bypasses what you expect especially in a library
[00:12:46] so if if you if you are writing a library that panics without a trap someplace else in the
[00:12:51] library seriously shame on you that is like really bad code um because you you you have people
[00:12:58] are going to be writing like kubernetes operators and stuff with this and all of a sudden boom you
[00:13:02] got to panic and it blows it all to shit now there's a way that you can you can force there's
[00:13:06] lots of ways for you to save your code from from dumb people who put panic in shit that shouldn't
[00:13:11] be there but you just don't do it uh no i mean application if you're if you're in an application
[00:13:18] so a couple places where panic makes sense to me uh uh yeah don't yeah people will python other
[00:13:25] size things and think they're propagating an exception all that stuff that that is not a good
[00:13:29] idea i'm just telling you it's not a good idea it's not just it's just not return an error instead
[00:13:35] you know or or more importantly with something you can do you can do fmt uh i mean you can do log
[00:13:41] log dot uh println uh or you can do log dot fatal if you want i don't like log dot fatal either
[00:13:47] the bottom line you shouldn't be if you're in a library you should not be crashing the application
[00:13:51] you just shouldn't be the whole point of the library is letting the people using your library
[00:13:55] make those decisions if you make those decisions before they get a chance to deal with it that's
[00:13:59] like really evil uh panic in maine i think i don't like panicking i don't panic at all i never panic
[00:14:07] because why panic doesn't provide good information the only time that i will panic is if i have some
[00:14:14] really special go code that has created a domain language syntax of some kind a domain so like if
[00:14:20] i've created my own parser or something right and and and it's it it's the first part of the parser
[00:14:28] has in main right has to like parse through all this code and it gets to a point it has an error
[00:14:34] or it's got some sort of fatal thing like at some arguments there's another one so like if an
[00:14:38] argument if an argument is missing or something that's absolutely mandatory then that you know
[00:14:44] panic anytime you have a situation in the code that's equivalent to having a null pointer which
[00:14:51] is one time when you should always panic but that's not your decision that's usually somebody
[00:14:54] else's decision so so in those cases you know where they you're like checking for making sure
[00:15:00] Your values are coming in, but I usually code by contract.
[00:15:03] I mean, this has gotten really deep, really fast.
[00:15:05] The point is, don't use Panic.
[00:15:07] When in doubt, don't use it.
[00:15:08] Use log println or something like that.
[00:15:12] And by the way, when you use log println, it will print to standard error.
[00:15:15] So any of the output that comes out, first of all, it's standardized.
[00:15:17] They can redirect it.
[00:15:19] The caller of your code can then decide what to do with your output.
[00:15:22] They can say, I want to queue up this output and make it nice and pretty over here.
[00:15:26] I just want to let it spew to the screen because it's an error, standard error, not
[00:15:29] out. I can make them go somewhere else. It's really the standard way to do it. And it really
[00:15:33] bothers me that that's not included in the beginner documentation, because that's the proper way to do
[00:15:38] this. The proper way is to, for example, if you're even writing a basic test case, right, if you panic
[00:15:44] in your test code, you'll have problems because the rest of the test won't run. As far as I know,
[00:15:50] unless I've added some trap or something I'm unaware of, maybe that's possible. So the standard
[00:15:55] and fmt goes to standard out yeah so so uh so log dot println is pretty standard it also puts a date
[00:16:03] stamp on it and everything so if somebody wants to redirect like you can you can easily do this
[00:16:08] this log println is really nice if you're writing a server or you're writing something that's going
[00:16:12] to be running for a long time and you don't want to deal with all the logging formatting and stuff
[00:16:15] in fact when you see a lot of the logs that come out of a lot of the kubernetes and cloud native
[00:16:20] applications and stuff a lot of them are just using plain old log out just log print out println
[00:16:25] Because you can tell because it's always got the same date stamp on it and it's got just a string.
[00:16:29] And then it'll stringify whatever the error is automatically.
[00:16:33] That's just a go thing.
[00:16:34] So the moral of the story here is just remember do println.
[00:16:37] And in my opinion, I think you should break these two down.
[00:16:42] The only time I will usually that I like to combine a condition and whatever is happening over here is when I'm doing things like looking up key value pairs from a map.
[00:16:54] Or I want to see if a thing exists.
[00:16:56] It's a very idiomatic pattern.
[00:16:57] We'll talk about that another day.
[00:16:58] But when we're talking about errors, just catching the nil.
[00:17:02] And the thing I'll leave you with, just get over it.
[00:17:06] People complain about if error equals nil constantly.
[00:17:09] It's like one of the number one things people complain about.
[00:17:12] About, oh, go, you have to like this.
[00:17:13] They keep bagging on it because it's a bad thing.
[00:17:17] And then you have more people have been coding you for a year.
[00:17:21] They come back and they almost always say, oh, man, I remember when I used to bag on if I'm so glad that's in there now.
[00:17:27] Because, yes, it pushes a lot of the code vertically, you know, it makes your code more.
[00:17:31] But what this does is it causes your code to be left justified and easy to read.
[00:17:36] You can scan the main stuff that's happening.
[00:17:39] And that's actually one of the things that's always been a value in the Go community is good, clean code.
[00:17:44] And I can name a whole bunch of reasons that other languages have decided to throw that out the window.
[00:17:51] Their code is completely and totally unreadable.
[00:17:53] You can't follow it.
[00:17:54] There's Go coders who make sure that you can't read their code.
[00:17:58] Believe me, I've seen a ton of it.
[00:17:59] But usually, if you stick with these idioms, you will write nice, clean, left-justified
[00:18:05] code with very little nesting that's just easy to grok right away.
[00:18:08] And that's the Go way.
[00:18:10] The Go way is to make code easy to write, read, sustain, and to work with.
[00:18:15] And that's the priority.
[00:18:16] In fact, that's the priority over other things like, you know, really intense, no garbage collection performance, you know, which you can do that, by the way.
[00:18:25] You can turn garbage collection off.
[00:18:26] People don't know this, but you can't.
[00:18:28] So so that's so that's it.
[00:18:30] My tab with her set at two.
[00:18:32] I don't think there's a standard for that.
[00:18:34] Actually, no, I think the standard tab with this to have with what, you know, you're starting to just tab with his four.
[00:18:46] i think the go standard is two because i'm i'm not doing anything fancy here i don't think
[00:18:52] i don't think we should probably look at that up i don't know i think i think two is the standard
[00:18:57] i think using four is would be good though i i might probably want to start using four again
[00:19:02] um yeah i don't know oh no it's a tab that's right never mind i take it all back what am i
[00:19:11] talking about so this is this is another go thing go go uses um go forces you to have tabs if you
[00:19:19] don't have tabs it's not go it won't compile so uh you have to have tab indentation so you've got
[00:19:27] to be using an editor that understands how to translate your tabs into into into spaces i
[00:19:32] totally forgot about that yeah most editors will just do the format so i forgot i forgot i totally
[00:19:37] forgot about the tab. That's how little it mattered to me, and I've got my tab set here
[00:19:41] to do the indentation. To tell you the truth, you're probably right. I should probably
[00:19:45] increase my tabbing in Go to be 2. It's a little tough for me on this 72-inch screen to
[00:19:53] column, not inch, to pull it up. This has been a pretty long video. Hopefully, this helps you out
[00:20:00] with the if nil equals nil sort of situation and help you understand it.
[00:20:07] When in doubt, return the error, bottom line.
[00:20:09] Sometimes you get away with the string,
[00:20:13] but usually it's fine.
[00:20:15] It's a good idea to do that anyway.
[00:20:16] And then just know that when you do that,
[00:20:18] I mean, even if you have a string,
[00:20:20] they're still going to have to check the value.
[00:20:22] They're going to check if they got a string or not, right?
[00:20:24] So it's no extra work to return the error,
[00:20:27] which allows you all kinds of different ways
[00:20:29] to communicate back to your user.
[00:20:30] So that's what I would recommend to do there.
[00:20:34] That's all.
[00:20:35] I'm going to end this video now.
[00:20:37] Thank you.
