# Disastrously BAD Book, Don't Buy: One Line from Cybersecurity Ops with bash Proves It

Critiques a line of shell code from the book Cybersecurity Ops with bash, focusing on its missing quotes and unnecessary subshells. Rewrites it with Bash parameter expansion to strip carriage returns, tests the output, and compares both approaches with hyperfine. Ends by advising against buying the book and recommending the Bash man page and Google's Shell Style Guide.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 The line that sinks the book
2:40 The first problem: missing quotes
3:28 Rewriting with Bash parameter expansion
4:41 Testing and debugging carriage return removal
8:13 Benchmarking both versions with hyperfine
10:00 Book verdict and recommended reading

`#bash #shellscripting #linux #cybersecurity #bookreview #parameterexpansion #hyperfine`

## Category

Science & Technology

## Transcription

[00:00:00] read the other day um as i came across this book actually this actually is using oh my god
[00:00:08] i have to i have to show you this one okay so please please see please somebody tell me what
[00:00:17] is wrong with this okay all right i'm not kidding you this is in this book i i've got to help my
[00:00:25] gentle viewers understand why this is absolute crappy programming okay so IP
[00:00:32] and all right there's at least ten things wrong with this line that I want
[00:00:41] to go through and and and talk about so it's so bad this line alone is reason
[00:00:53] enough to throw the book in the trash may you never buy it uh i was pretty pretty you know look
[00:01:00] you can go back and watch the video i was pretty hopeful but this is just disastrously bad i mean
[00:01:06] this is so bad i cannot even tell you how bad it is so um why is this bad does it work yeah it works
[00:01:17] probably works uh this book cost me 40 bucks this stupid piece of crap thin little book that i was
[00:01:25] all excited about doing cyber security ops with bash you know what the only thing this book has
[00:01:30] done the only thing this book has done is prove how better python is for cyber security than bash
[00:01:38] if this is all you got which i know you can do more with bash and that's what i was hoping to
[00:01:42] read about if this is all you got to say that you should use bash instead of python you got nothing
[00:01:49] you got nothing yeah okay so bash so let's okay so maybe you can get some value out of this thing
[00:01:57] let me show you i have a couple minutes left uh i can't return it i bought it a while ago to do a
[00:02:03] review of it it's absolute crap it'll go downstairs to sit on my shelf with all the other crap down
[00:02:07] there that somehow manages to get published and this is why I don't write books not so I can throw
[00:02:14] crap at other people's books but because as soon as you write a book it's irrelevant there's like
[00:02:19] something else that's going on bad okay the cover it's going to be backwards but
[00:02:24] it's going to be backwards just deal with it all right
[00:02:30] vera you win the prize for the most creative the most creative uh solution there uh okay so
[00:02:40] the first reason this is bad is that first it's not escaped and and you guys are going to yell at
[00:02:47] me but it actually should be that's i wouldn't even use tr the tr just means you're a posix guy
[00:02:52] not a shell guy all right so there you go okay so that's the first thing you should do you should
[00:02:57] make sure you have the quotes around these uh because other things can happen that you're not
[00:03:01] expecting to happen that's a that google agrees with that it was a good reminder uh so uh it goes
[00:03:08] on the bookshelf yeah i don't you know because i review stuff right so here we have an echo so let
[00:03:14] me show you how you could have done this uh first of all we don't know where it's coming from uh
[00:03:20] actually this is oh my god is it really that bad it really is this bad this is so horrendously bad
[00:03:28] okay so this is what you could do instead uh equals and even i don't understand the thing i
[00:03:35] don't understand about this is they actually there's one section that actually uses a parameter
[00:03:39] expansion really well uh but this is a total demonstration of complete incompetence with bash
[00:03:47] i mean complete incompetence so because this is this is some invoking two sub shells without
[00:03:54] quoting that could be done without invoking any sub shells and a wicked kindergarten easy
[00:04:00] parameter expansion very you're cracking me up dude okay so here we go so you could have done ip
[00:04:07] add and then what guys what else do we need to do to do to do to do to do we're
[00:04:19] gonna do a find and replace we're gonna do a find and replace like that all
[00:04:27] right that's it the end should we check and see if it works I think that's it I
[00:04:35] think that's it you have to do the back tick on it double twice twice to do it
[00:04:41] but that is all it takes my people's so so yeah let's do this let's test it so
[00:04:47] ip add equals two two two two two two uh blah blah blah blah blah blah all right
[00:04:58] so let's make sure that that looks like echo before
[00:05:03] i'm just being lazy all right i should be quoting these blah blah blah i know just give me a second
[00:05:12] actually this one we have to quote it we won't ever see it um and uh this is all just trying
[00:05:20] to make it this is this is clearly giving away the fact that these people are using uh they're
[00:05:26] definitely using uh windows okay so dude you can die because you suck you suck all right
[00:05:36] um and we're gonna go up here and do this uh oh didn't quite get it the way we wanted to did way
[00:05:44] dead way now um do i oh i have to do the dash e silly me because i'm not using printf okay so
[00:05:53] let's do this boom all right so we got our line returns in there all right but what happens if we
[00:05:59] send that to a file so temp i am really really having troubles here bar all right so if we
[00:06:07] open up temp bar we're gonna see there they are the infamous control m's which by the way are not
[00:06:15] a problem anymore it's just this also dates this book this is the kind of thing that doesn't occur
[00:06:19] anymore not even on windows uh but besides if you're on windows you probably use the new wsl2
[00:06:25] but whatever so how do i get rid of that right well so they're trying to get rid of the control
[00:06:30] m that's the thing that's coming from the windows e world and so they're trying to replace it well
[00:06:37] so we have it before and now we have it after echo after this will be a part of uh a big uh
[00:06:45] of beginner boost for bash which will cover parameter expansion i do plan to do a comprehensive
[00:06:51] uh bash lesson like a course an entire course in bash probably be you know 10 12 hours total
[00:06:59] it's going to go through the entire bash man page and um uh all of google's among others um people's
[00:07:07] um uh stuff uh so you know best practices that are not covered in the man page that have to do
[00:07:14] with security uh so that didn't work because that killed everything so we got i know it can be done
[00:07:20] so just give me a second i'm not saying i could do it right away i'm just saying it can be done
[00:07:25] uh ip address what am i doing wrong here people help me out it's not just a chump
[00:07:34] Do do do do do do do do do do do do do do I might have to go cheat I'm gonna cheat
[00:07:42] um
[00:07:45] You're so smart pineapples
[00:07:50] I'm so stupid. I need a break. I need a break. Thank you. All right temp bar
[00:08:04] all right so there you go see that this one has a controller this one does not uh so i mean if you
[00:08:13] want i can benchmark it i don't know if you guys want to benchmark it should we benchmark the two
[00:08:18] do you really want to do that should we try it um let's do that let's use hyperfine and benchmark it
[00:08:28] um actually i don't even need the outputs here anymore so let's do this let's let's benchmark
[00:08:36] both of them actually it's a small enough script that's probably not going to be very
[00:08:40] useful but let's try anyway all right so we'll we'll benchmark this with hyperfine the world's
[00:08:47] best benchmarking tool 905 runs 5.2 milliseconds between 0 and 5.2 and a median of 2.3 all right
[00:08:57] now let's change that and make it use two subshells
[00:09:01] uh all right let's try it this way
[00:09:05] uh okay so 3.4 milliseconds it's you know one to four a thousand thirty i mean it's a it's not it
[00:09:17] has a lot of outliers um well that one gave me outliers that the other one didn't report though
[00:09:22] uh command took less than five milliseconds uh command took less than five mil statistically
[00:09:27] outliers were found it's i mean outliers are caused by me streaming and stuff like that so you
[00:09:32] can't you can't do a true benchmarking unless you're on a system that's totally quiet uh that's
[00:09:37] a closer one though uh what i actually i need to do is i need to get um a system where i can put
[00:09:42] this on like open digital ocean or someplace that doesn't have any um you know uh stuff to get in
[00:09:51] in the way it's slower but it's just one line uh it's actually 80 slower or so um anyway so this is
[00:10:00] the way to do it and that's been a quick little lesson uh thank you for sticking by me uh so the
[00:10:08] the moral of the story is don't buy impressions of cyber security ops with bash uh i plan on
[00:10:14] posting this review to the Amazon review page, maybe I can save some people some money because
[00:10:22] it's a complete waste of money. There is so much wrong with that book. It would be better for you
[00:10:28] to do your own research and to talk to somebody who has actually professional experience using
[00:10:36] shell scripting because that book is so full of crappy shell security practices that I would not
[00:10:43] recommend it um i don't have another book this is why i'm looking okay guys um uh i'm gonna say
[00:10:51] something you're not gonna like i would recommend uh reading the bash man page i know you know crazy
[00:10:58] idea right and the next thing i'm gonna show you uh actually really feel strong this is a new thing
[00:11:05] for me i really feel like everybody should read the google shell scripting guide and i'm not a fan
[00:11:12] of Google. Everybody knows that. But the Google shell scripting guide is very, very well written.
[00:11:18] And it's written by a company who clearly has thousands of people all coding shell scripts that
[00:11:25] need to be interchangeable and understood. And they do little things including like using local
[00:11:30] versus declare in different places so that it's easier and easier to read. So I will be reviewing
[00:11:36] that when I come.
