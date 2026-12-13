# Generate a Markdown Schedule from YAML with Bash and yq

Walks through writing a Bash generate script that uses the Go-based yq tool to turn schedule data in a YAML file into content for a section of a Markdown README. Covers querying and joining values with yq, splitting them with parameter expansion, feeding strings into while loops, and debugging a redirection error caused by using a here-string after switching the script from Bash to POSIX sh. The README replacement step is left unfinished.

Writing a generate Bash script to convert from data.yml into the correct position within the README.md file using the amazing https://github.com/mikefarah/yq YAML query command line utility.

Chapters:
0:00 Stream setup and opening chatter
2:51 Schedule data and the generate script convention
7:31 Replacing Markdown sections without a template engine
9:52 Querying YAML data with yq
12:40 Flat files, comments and whitespace in yq
17:54 Structuring knowledge as data
19:17 Extracting schedule activities with yq
22:38 Searching docs for string building in yq
30:32 Solving it with yq join
32:51 Reading lines with while loops in Bash
35:43 Splitting fields with parameter expansion
38:38 Debugging the unexpected redirection error
44:18 Trying for loops and IFS
49:12 Plans for replacing the README section
51:05 Finding the bug: here-strings fail in sh

`#bash #yq #yaml #markdown #shellscripting #jq #commandline`

## Category

Science & Technology

## Transcription

[00:00:00] Do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do
[00:00:30] mm-hmm how to turn off all these previews
[00:00:34] how did the twitch how did the we get this this actually work for once
[00:00:47] don't you love when your code works and not the best it's like my code actually works
[00:00:54] I'm eating dinner, too.
[00:00:56] Oh, God.
[00:00:58] I'm eating dinner and I'm coding.
[00:01:00] I'm eating dinner and I'm coding.
[00:01:02] Mmm.
[00:01:04] Hey, Adam.
[00:01:08] Shout-out to the art eraser at Big Boy.
[00:01:12] Oh, I like Adam.
[00:01:16] Um.
[00:01:24] oh god
[00:01:31] i'm just checking to see this twitter thing work and then i'll get on with the show
[00:01:38] yep yep yep yep you know most of twitter is like nothing i really care about
[00:01:54] tell you the truth keep getting reminded of that uh all right so looks like everything is working
[00:02:01] as planned there i am i have live chat the end okay
[00:02:08] next song i need to put one of those cool things on my on my my twitch so you guys can follow
[00:02:16] all Spotify.
[00:02:17] Hmm.
[00:02:24] All right.
[00:02:24] Two whole viewers on Twitch.
[00:02:32] Not bad on YouTube.
[00:02:34] Everybody's gone.
[00:02:35] All right.
[00:02:38] Well, time for me to do stuff.
[00:02:41] I'm going to turn this down.
[00:02:46] All right.
[00:02:51] Here's what's going on.
[00:02:56] So I have this data.yml file.
[00:03:00] It's got my schedule in it.
[00:03:03] And I mean, it's pretty basic.
[00:03:06] You know, I figured whatever.
[00:03:07] Just create a little bit of a structure file.
[00:03:10] And then what am I going to do with it?
[00:03:16] put it right here. I want to make it so that it sees the weekdays line and puts it in the
[00:03:30] right place. That's the only thing in that section. I want this one to find the weekdays,
[00:03:35] week ends, and put it in the right place. The rest of the file I don't want to mess with.
[00:03:39] So it's basically like poor man's templating, right? But it's just, you know, writing a
[00:03:45] generator file is a thing.
[00:03:47] And I actually added generate to AFK Works.
[00:03:52] I put a plug-in for that tomorrow at--
[00:03:53] what time was it here?
[00:03:56] Tomorrow at noon.
[00:04:00] Noon, Friday at noon, my time.
[00:04:03] We're going to be talking about AFK Works.
[00:04:06] But I just added to the standard proposition for a proposal,
[00:04:10] I suppose, for having generate be the standard word,
[00:04:13] the semi-standard name for the file within a knowledge
[00:04:17] node for generating anything.
[00:04:19] And that means I actually wrote about it.
[00:04:21] So I mean, let me show you.
[00:04:25] So if you're going to do this, g-repo view afkworks/spec-w,
[00:04:34] that will open up--
[00:04:35] GraphQL, repository name afkworkspec.
[00:04:37] Oh, it's S. So here it is.
[00:04:43] it's github.com afkeyworks/spec and this is where I just keep dumping all the
[00:04:50] notes I have over the years and trying to collect them all again in a way that's
[00:04:53] cohesive and version and version all that. So by convention an optional
[00:04:57] generate script can be placed in each knowledge node. Its purpose is to
[00:05:02] generate static content from dynamic sources including you know other files.
[00:05:07] While the while the generate script must must never be executed by anyone but the
[00:05:11] code the node creator being considered nothing more than the text file it does provide localized
[00:05:16] insight into the origin or rendering of all the data within the nodes for this reason it should
[00:05:20] always be included impossible this is one of the things about gatsby that i really really loved
[00:05:24] when it first came out now i've since kind of fallen out of love with gatsby's got a lot of
[00:05:28] a lot of problems um but but the original idea that that we were going to have static site
[00:05:35] generation from data sources specifically graphql when it started uh really was compelling to me
[00:05:41] In fact, to this date, my most popular repo, I mean, I haven't been pushing GitHub repos, but the most popular one I have to this date is this Hugo one where it basically turns Hugo, which is a static site generator, into basically an engine for data rendering.
[00:05:58] And it makes it data-centric instead of blog-centric, kind of like most of the static site generators are.
[00:06:05] And I wrote a tutorial about that.
[00:06:07] You can go leave that if you want, if you're a Hugo person.
[00:06:10] But more importantly, I like this idea of being able to standardize, at least by convention anyway, that generate should be a script.
[00:06:18] It can be, you know, you can run it.
[00:06:19] But the reason it needs to be a script is so you can look into it and you can say, you know, if you're browsing a node or you're sharing a node with somebody else,
[00:06:27] you should be able to go into the node and say, this is where this data comes from.
[00:06:31] So it's kind of like an insight into where that data comes from and how it's created.
[00:06:36] Hey, Chetseez.
[00:06:37] And how do you say your name?
[00:06:40] I can't I will never be able to spit so anyway hi Peter so so this is what we
[00:06:48] got we have a situation with my cozy I want my cozy back so so yeah we have you
[00:06:58] know we have this we have this you know typical situation what's this about oh
[00:07:02] this is a different this is a different thing I need to close that that was
[00:07:07] messing me up i only have an hour between my next before my next mentoring session i had a
[00:07:12] uh a break somebody had an emergency and so i've got a little bit of a break here
[00:07:16] so that explains the sound what are you talking about oh my cozy yeah the fire in the background
[00:07:31] so we have this file it's very common use case where you have a really a really beautiful file
[00:07:47] and you want to replace it but you don't want to like bite off on an entire like template engine
[00:07:50] right so template engines can be messy and messy and nasty and i've actually thought about making
[00:07:56] a tool that uses Golang templates, which are, I want to make a tool for this. I haven't made it yet.
[00:08:02] So, my wish list
[00:08:07] to have a, to have a tool that basically leverages all the power of Golang templates,
[00:08:15] which are the most powerful templates I've ever used, and
[00:08:19] allows you to use it from just a command line like you would yq or
[00:08:25] curl or something like jq i'm just clicking broccoli
[00:08:28] just a potato it's just a potato like me anyway so we want to replace this so sometimes you don't
[00:08:40] want necessarily to do that to do all that reggae i mean to do all that templity stuff
[00:08:44] although i would like to make that easier to do in the future and and um well we'll see about that
[00:08:50] i think if you had a proper tool uh and it probably was one already existed right ago because go
[00:08:56] templates are so powerful they need to be leveraged from as shell scripting tools as well but you
[00:09:02] can't do that uh as long as what we need to have is we need to have a generic yaml and json data
[00:09:10] loader that will then put data into GoTemplates without doing anything else, not having it be a
[00:09:17] part of Hugo or something else. We just need one tool that does that, like GoTPL or something like
[00:09:22] that. There's probably already one out there. But that's outside the point. In this particular case,
[00:09:26] I just have a markdown file. I want to write a quick and dirty shell script that's going to
[00:09:30] generate or that's going to take my structured data in the YAML file, and it's going to put it
[00:09:36] there. Now, already, see, this is why I'm okay with having like a go dependency eventually,
[00:09:41] because right now this generate file is going to have a dependency on the yq command, which if you
[00:09:46] haven't seen the yq command, oh my god, it is so cool. So this actually fulfills a wish that I had
[00:09:52] on my wish list. I was able to remove it thanks to the creator. And I can actually show everything
[00:09:57] in my data yaml file like this and i can query it directly i can say i want uh i want uh i guess all
[00:10:06] the uh let's say schedule uh i'm gonna i'm gonna pass into this you should put it start putting it
[00:10:14] in quotes so i want the schedule right so i'm gonna send the schedule i'm gonna pipe that into
[00:10:18] uh something else and i say look i want the activities so i want the activities
[00:10:27] And I want, let's say, I want the third activity.
[00:10:30] I mean, I'm just playing with this, but, oops, did I do that wrong?
[00:10:33] Let's try this.
[00:10:37] Let's do schedule first.
[00:10:39] So let's get the schedule.
[00:10:41] There you go.
[00:10:42] And then there's only one schedule, by the way.
[00:10:48] And so the schedule has multiple weekdays in it, so we need to do this.
[00:10:54] Let's do this second item, which is the number one list on the index.
[00:10:57] So this is the first schedule that's in the file.
[00:11:00] There's two of them, right?
[00:11:00] There's Sundays and Saturdays.
[00:11:01] I can go for the first one.
[00:11:03] So here it is here, zero.
[00:11:04] And I can actually pipe all of that if I get rid of the number.
[00:11:10] I can pipe all of that.
[00:11:11] And this is the same syntax as JQ, if you know it, which is really cool.
[00:11:15] We were talking earlier today about how JQ should probably be added as a standard,
[00:11:22] just as important as awk or set or anything else in unix now that we have so much
[00:11:26] depending on json and and frankly i think something like yq and this yq is pretty damn
[00:11:30] close to being a jq um i think it should also be loaded up and put into the standard
[00:11:39] um parsing yaml data mark my words is going to be the more important or as important as
[00:11:46] said in awk ever were in our new cloud native world everything is yaml i'm json so those tools
[00:11:55] for parsing that stuff really really easily and reliably are really important i'm about to make
[00:11:59] a script that uses one so if you pipe in the not schedule and you pipe it in now i can take anything
[00:12:06] any item off of this so if i just wanted to put uh what weekdays are we on uh this will actually
[00:12:12] just show the weekdays. I can even show like the first item of the weekdays if I wanted to. I could
[00:12:17] do weekdays zero because it's all stuff. So there's the first item of the weekdays,
[00:12:22] and I have a full query using this syntax. This query syntax, I think, is more important than
[00:12:29] learning Mongo syntax. So if you know MongoDB, MongoDB is a JSON way of querying the database
[00:12:34] using MongoDB. MongoDB is kind of passe now. It's like, you know, hey, 2005 call or seven,
[00:12:40] we'll call it once it's database you know no sql database back these days flat databases are like
[00:12:46] just plain old files are are going to fill that gap because you know you're going to get a decent
[00:12:51] system with a decent cpu you can just use flat files and you know god's striking me down for
[00:12:55] suggesting it but you can actually use flat files and save yourself a lot of headache without having
[00:13:01] to install a database you know and i know docker makes it easy to put a database in everything but
[00:13:05] why you can't version anything once it's in a database you have to have flat files to be versioned
[00:13:10] and have different revisions of all your changes anyway,
[00:13:12] so you might as well just put them in flat files,
[00:13:13] hence YAML and JSON data files,
[00:13:15] specifically YAML if you're just going to be
[00:13:17] maintaining the data by hand,
[00:13:19] and JSON if there's ever, ever, ever going to be
[00:13:22] any application that's going to generate the file.
[00:13:25] YAML is not to be generated by applications.
[00:13:27] It was never intended to do that,
[00:13:28] and it can really screw it up.
[00:13:29] For example, see what it did in my comments?
[00:13:31] And by the way, to the credit of YQ,
[00:13:34] YQ at least keeps my comments in here.
[00:13:37] Do you see this?
[00:13:38] this is this is insane most of these things don't do this i i'm i'm more impressed every day by the
[00:13:43] creator of yq um and this is not the python that was made like years before um so let's watch this
[00:13:50] if i put a comment up here so so here here let's see i want to see if it maintains this line i don't
[00:13:56] think it will here is a comment oh boy uh with multiple lines i'm just this little curiosity i
[00:14:07] have right now so so let's just do yq which is just dot which is like just just draw it and
[00:14:16] we're gonna have to more of that there goes it maintains the lines and it maintained the white
[00:14:21] space now it didn't maintain a white space after it didn't maintain a white space after for the
[00:14:28] comments that come you know in line comments after that but it did maintain the comments
[00:14:31] This is the first time I've seen a YML tool, a YAML tool that could be used for doing this kind of thing.
[00:14:40] And frankly, you should probably avoid inline comments the way I'm using them.
[00:14:43] That was just kind of a fun thing.
[00:14:45] The really cool thing about that is that it did actually crunch some of the light space, though.
[00:14:49] That does trouble me a little bit.
[00:14:51] So, for example, this here, it crunched that line space there, and it should not have done that.
[00:14:56] Let's see if it does it over here, too.
[00:15:01] um yeah i don't like that at all so apparently it like leaves the initial comments alone but
[00:15:07] the stuff after that you know it's fine that means that means it's removing white space and
[00:15:11] stuff and i get why it does that um a lot of people the other thing i really really hate
[00:15:16] about this is that it it tries to indent you do not buy the specification you do not need
[00:15:21] to indent right here and i feel like that's unnecessary a lot of times um uh so it was
[00:15:29] look, it's not the Python shit. Sorry for the swear word. I really have to stop swearing because
[00:15:36] they dropped my ads because I said a swear word on the other video. So anyway, you get my point
[00:15:45] here, right? But this is the thing that I'm getting bludgeoned into doing that I don't
[00:15:55] particularly want to do. And whenever you use one of these tools, it, it, it does things like it
[00:16:01] removes the spaces and it makes it all nice and efficient and everything. And I actually don't
[00:16:05] like that. One of the things I like about YAML, I talked about this a lot earlier before, and I know
[00:16:09] you guys want to see the code, so let's get on with, but I like being able to make things line
[00:16:12] up so I can just read them a little bit easier. And you know what, if you're going to be generating
[00:16:17] code anyway. So anyway, as a little curiosity, I was able to satisfy. And yes, we get the point,
[00:16:26] and I agree. All right. So next, generate. After having consumed his meal, I really do.
[00:16:38] I only have an hour, so I'm trying to get this out and get this done. I've noticed that when I
[00:16:42] stream in blocks of time, I'm much more focused. So I'm going to try to use that as well.
[00:16:47] uh so anyway we have this thing here where we're going to go ahead and do schedules and get the
[00:16:52] weekdays but we don't need that what we need is we need the overall schedule and then i need to grab
[00:16:57] uh the dates and i can generate a schedule out of this all right so uh uh rob also drunk code
[00:17:05] some caffeine pep him up yeah no coke i don't i know caffeine yes but yeah i'm out of coffee
[00:17:11] you know what else i did i had a three-hour sleep nap at one o'clock and it totally worked
[00:17:19] it totally worked yeah we're gonna we're gonna see the final test i talked about sleep schedules
[00:17:25] today a lot i don't have time right now i've got to have an hour but as we talked about sleep
[00:17:29] schedules i was like yeah i was like it was like a but it was only about a two-hour nap
[00:17:33] and and then and then uh the real true test is going to be whether when i go to sleep tonight
[00:17:38] after having done yoga today if i'm going to be able to wake up at 2 a.m like i regularly do
[00:17:42] last time i went to sleep and i did this power nap thing i actually didn't get a good power nap but
[00:17:46] but this time i did and so i'm trying to see if that's going to shave up last time i did this and
[00:17:49] i missed the power nap i woke up at 4 or 5 and i it was it was not it was not anything near a
[00:17:54] double double cycle sleep schedule i'm encrypted to auto build a resume to pdf off to the yml file
[00:17:59] from the yq discusser would you like to see it once it's done hell yeah golden oh my gosh this
[00:18:05] what i'm talking about i'm talking about moving your world into structured data all of your
[00:18:10] knowledge thinking of your knowledge in whatever form your schedules your journal entries your
[00:18:17] reviews your blog posts whatever think of your knowledge as structured in other words you know
[00:18:23] and think of it as something that can be generated into other forms that way when you store all your
[00:18:27] knowledge this massive amount of knowledge that you get you you can yeah definitely learn now uh
[00:18:33] you can gather, you can get all of this knowledge and build it up. And over time, you'll start,
[00:18:37] if it's earlier you start doing this, then you won't get into that situation where you have
[00:18:41] literally, I mean, anybody who's been doing any kind of technology for any amount of time will
[00:18:45] tell you that over time you have like thousands and thousands of pages of data written down in
[00:18:51] blogs and, you know, knowledge that's captured all over the place. And you have no way to make
[00:18:56] any sense of it. And if you really want to get involved with that, I told you tomorrow, AFK
[00:18:59] works at noon, I think, is when we're going to talk about that. But because it's, you know,
[00:19:05] this knowledge worker stuff. But YAML is really one of the key ones, of course, right now. It's
[00:19:09] really emerged as a leader. Whether you like it or not, it's really emerged as a leader. And secondly,
[00:19:13] Markdown and, you know, Pandoc Markdown, we talked about that. So right now, I need to
[00:19:17] convert this into Markdown. So here I have the two things. Now, I don't really need the weekdays
[00:19:23] and information there. That's a given. What I really need is the activities. So let's grab the
[00:19:28] activities. I think I can even do this like this. Yep, there we go. So, you know, what I really
[00:19:37] should do is do one at a time. So, let's do that. So, let's do the first one. So, my first one
[00:19:43] happens to be, I mean, again, this is just a simple generator script, so I don't really need
[00:19:47] to stress about it. And then I need to get the activities, right? And there's actually a way to
[00:19:53] loop using YQ, but I don't know it.
[00:19:55] So I'm just going to use Bash for the rest of that.
[00:19:58] So what we're going to do here is I'm going to get two things
[00:20:03] out of this.
[00:20:05] And I'm going to put my own little delimiter in it.
[00:20:07] Basically, I'm turning it into something
[00:20:09] I can parse easily with Bash.
[00:20:11] And so I'm going to send that to .activities, there.
[00:20:23] It's going to send all my activities.
[00:20:25] And let's actually chop them up, right?
[00:20:27] How do you get the comment?
[00:20:29] I wonder how you get the comment.
[00:20:30] That'd be interesting.
[00:20:31] So I'm going to do this.
[00:20:34] I'm going to say activities, and I'm going to say I want
[00:20:38] the first item.
[00:20:39] So this is where piping gets nice, because otherwise I'd
[00:20:44] have to repeat the whole thing.
[00:20:46] So now I can start as if I was getting it just
[00:20:48] for the first time.
[00:20:49] So then I can say, I want .00 plus, I know this is weird, .01.
[00:20:59] And that'll give me-- oh, wait, that's not what I want.
[00:21:03] I want-- what do I want?
[00:21:06] I don't want that.
[00:21:07] I want something else.
[00:21:08] I want the activities-- oh, I don't want that.
[00:21:12] I want all the activities.
[00:21:14] That's what I want.
[00:21:15] All the activities.
[00:21:17] And then I want .1-- yes.
[00:21:19] that's what we're talking about. Okay. And then we do this plus dot zero one. And now we get both
[00:21:25] of them. Oopsie. Okay. So for this kind of thing, you have to start doing some magic.
[00:21:31] I'm going to have to do this. I'm going to have to do, actually, you know what I think I can do?
[00:21:36] I think I can do a comma in here. Yeah. Yes, I can. All right. So I actually don't want that
[00:21:42] though. I want, is there some other way to do it? I mean, I don't know. Dash one, what's that about?
[00:21:46] i don't know this is actual yq i have to go look it up but um i actually don't want it like that
[00:21:51] i want him to be on the same line so i'm going to do this i'm going to say zero and and this can be
[00:21:56] in in its own little um uh let's do this let's do plus it's plus is like a joiner
[00:22:04] and and then what we can put here i can put like a a bar in between them oh boy and and well i
[00:22:13] i forgot the closer here so god damn it let's see so i know this is right i just have to get it
[00:22:21] better it's like that yes no that's not it it's uh i can i know i know i can use plus
[00:22:32] cannot be added to string it's let's see i don't want to add them i want to join them
[00:22:38] but i forgot how to join them so time for me to look up uh uh let's grab certain types to say
[00:22:44] projects based on subtype say type yes with yq absolutely um yes it totally is but and for this
[00:22:50] you have to look at um you have to jq is the syntax of the language that's being used and so
[00:22:55] it's a very very complicated syntax um and i plan on finding uh i gotta i have to go look up some of
[00:23:04] this. Oh, I'm going to turn this up. This is a good song. All right. So, it is totally doable.
[00:23:10] I'm doing something wrong here. So, I need to look it up. All right. So, we have foo 42.
[00:23:30] We I like this the question mark one. I mean I got it
[00:23:33] I just what I'm looking for is how to build up a string and I forgot how to do that
[00:23:37] So here you go. You got this thing
[00:23:40] There you go two colon four so that grits gets all of them. Oh, let's try that one
[00:23:48] I think it's let's try that
[00:23:50] Back
[00:24:00] dig on your best behavior
[00:24:07] why it's not working that's not working i don't get it it should work
[00:24:12] apparently it doesn't support that syntax yet that's very possible so yq is still trying to
[00:24:19] support all of the jq syntax which is really crazy uh i mean it's really really complicated and
[00:24:25] and powerful, and fast.
[00:24:29] Oh my god, is it fast.
[00:24:31] Some people will think it could be faster.
[00:24:33] I've heard people say it's too slow, but I mean,
[00:24:35] it's never going to be as fast as a database query.
[00:24:38] But that's not what it is, right?
[00:24:39] I'm looking for the joiner stuff.
[00:24:44] Comma bar.
[00:24:53] No, I want the-- there we go.
[00:24:56] Put the light behind it and my hands
[00:25:00] while the walls go by and by.
[00:25:03] Parentheses work as a group operator
[00:25:05] just as any typical grouping language.
[00:25:09] We could do math, too.
[00:25:10] You could use math on all the things.
[00:25:12] It's really great.
[00:25:12] It's basically map filter reduce for YML from the shell.
[00:25:23] you can put things together where's the plus operator come on baby i need to find a plus
[00:25:31] operator that's how you build up strings and that's what i want to do i want to make a string
[00:25:35] it has stuff in it like printf there we go so if you do plus in the wrong way it'll actually add the
[00:25:40] values uh merge that is insert all the key value pairs from both objects in a single combine object
[00:25:49] with plus. If the object contains
[00:25:51] a value for the same key, the object can write with a plus
[00:25:54] wins for recursive merge. Use
[00:25:56] this star operator.
[00:25:57] I haven't used that one yet.
[00:26:00] Subtraction. We're not
[00:26:06] going to do that. Multiplication. Modulo. You can do
[00:26:08] math. It's like crazy. Alright.
[00:26:09] So, um,
[00:26:11] I mean, it's
[00:26:14] not that hard. I don't know what's up
[00:26:16] with that. So let me try it. If I had it, if it had a
[00:26:18] name, it'd be easier. But
[00:26:19] I deliberately kept the names off
[00:26:21] so
[00:26:23] I think I can
[00:26:26] do this
[00:26:26] or not
[00:26:30] so
[00:26:33] 2 and 4
[00:26:35] how do I do that
[00:26:37] why doesn't it do the other one I think that's a bug
[00:26:39] YQ is not written in Python
[00:26:41] no it is not this one is in Go
[00:26:43] it's much better than the Python
[00:26:44] there is a Python 1 that sucks
[00:26:46] It tries to call JQ and does a conversion of it.
[00:26:50] It's totally horrible.
[00:26:51] Make sure you get the latest YQ.
[00:26:53] And I don't know where that lives.
[00:26:55] But it's a guy who starts with M, I think.
[00:26:59] I should probably give him credit or her.
[00:27:01] Let's see here.
[00:27:05] I don't believe.
[00:27:06] I'm trying to make this build up the string here.
[00:27:08] I might be pushing it farther than it's capable of doing.
[00:27:11] So normally, you would just do a plus here.
[00:27:15] And my other one worked.
[00:27:16] And so now I'm kind of mad because it's using an array lookup.
[00:27:19] Yeah, but I found the go.
[00:27:25] And it's also called YQ.
[00:27:25] It is.
[00:27:26] And I'm glad it did.
[00:27:27] I'm glad it called itself YQ.
[00:27:28] It is much more deserving.
[00:27:30] It deserves to be called YQ way more than this.
[00:27:36] This is bothering me.
[00:27:40] Int cannot be converted to a string.
[00:27:42] I'm not trying to convert it to a string.
[00:27:43] You know what it is?
[00:27:45] I wonder if I can convert it to a string.
[00:27:50] How can I convert it to a string?
[00:27:51] Can I cast it to a string?
[00:27:53] I don't know if...
[00:27:55] I've never done that before.
[00:27:55] I'm having a problem because the number is not a string.
[00:27:59] It's a number, and I just want to use it as a number.
[00:28:01] Cast...
[00:28:04] I don't know if you can't...
[00:28:06] The length of the string...
[00:28:08] I kind of want it to be a number, actually.
[00:28:10] You know what?
[00:28:10] I just need to be able to...
[00:28:15] know what i might i might have to make this a little bit easier so if i just grab the activities
[00:28:20] i can probably get it out this way i can do now i don't know let's try it like this data i mean
[00:28:28] that gives me that but then i would i would have to parse that i don't want to i i want to try to
[00:28:33] parse it even even more than that it's actually not that hard though i mean the number i could
[00:28:39] totally do that yeah i could i could i could totally parse that with with bash as well and
[00:28:43] And I can probably even parse it directly with YQ if I do it better.
[00:28:48] I don't know it that well.
[00:28:49] So I'm having a problem making that number.
[00:28:57] Is there a number?
[00:28:58] Is there a date type in YQ?
[00:29:00] Oh, my God.
[00:29:01] That would be so crazy.
[00:29:02] So there's a string.
[00:29:03] There's an array.
[00:29:04] UTF-8 bytes, which you can use.
[00:29:07] Unsorted keys.
[00:29:09] Has key.
[00:29:10] That's cool.
[00:29:13] Map values, path, select type equals Boolean.
[00:29:21] Ooh, you can even select by type.
[00:29:23] Come on, there's got to be casting here.
[00:29:25] There's got to be casting here that I haven't found yet.
[00:29:29] Two entries from entries with entries.
[00:29:35] Hmm.
[00:29:36] A lot of this stuff is done.
[00:29:40] Iterables, numbers, infinites.
[00:29:43] numbers after results error message there's so many crazy things I don't know
[00:29:52] how to cast a string I'm gonna try cast wait let me do another another thing
[00:29:58] here cast a number into a string in y and jq so let's see what we can find
[00:30:10] jQuery, hell no. God, no. JQ command line tool. How do I use JQ to convert a number to a string?
[00:30:22] There we go. We got the answer. That doesn't take too long. JQ dot string dot number. Given
[00:30:32] the following JQ command join. Join! That's what I want. I want join. I wonder if join's enough.
[00:30:39] let's try it it might do the it might do the the casting mob by itself let's try that
[00:30:43] so uh where did my line go did i get rid of it god damn it uh
[00:30:50] no i don't i want it i went out of here um no we need that one i i can't if i had a pains up
[00:31:00] i would be much better off but there we go okay so yq schedule let's do this let's do let's pipe
[00:31:05] this to join we're gonna join dot uh zero with dot one right what do i have to give it
[00:31:18] oh no i can pipe it i can pipe it oh my god okay let's see that let's do join with
[00:31:29] i don't know a bar yes we have success success is in our grasp thanks to the internets thank you
[00:31:39] internets um i'm really jazzed by this so boom now that's so easy to parse i mean that's like
[00:31:49] really easy to parse with parameter expansion i don't even have to use the subshell and bash
[00:31:52] so we're gonna do that right now in fact i can pretty much write this whole thing on the command
[00:31:56] line and then just cat it out, you know, write it out, echo whatever to the, to the shell script.
[00:32:00] So yeah, in fact, it's getting big enough. I might as well do it right now.
[00:32:06] So I'm going to go grab this and put it into the generate file. Yeah, I might as well. Why not?
[00:32:13] Lest something horrible happen to my command line. And there we go. So, so this is the first
[00:32:19] one. So this is, we'll say this is weekdays. This is, yeah, this is weekdays. And this other one is
[00:32:27] weekends. Weekends. All right. So then what? Then we got the data file. And yeah, we're going to do
[00:32:41] some really fancy stuff here we're gonna do this um uh we're gonna do this is what we're gonna do
[00:32:51] and we do while ifs is standard standard while loop you should always do the ifs just to make
[00:32:59] sure you get the whole line including whitespace uh while ifs read uh the dash r line uh do
[00:33:10] done and oops done goes right here done and this uh that reads you can use that to feed a string
[00:33:18] into a thing you should always do that instead of cat if you put cat or echo in front of your while
[00:33:23] loop you're doing it wrong because when you do that you force while into a subshell and it can't
[00:33:28] see the variables in the scope of the script when you do that so and then you'll be like why isn't
[00:33:33] my variable that i set up here on two lines above this while loop working because it can't see it
[00:33:37] Because you didn't export it.
[00:33:38] And while when you do that, when you put the bar, as soon as you do this, you've just put while into a subshell.
[00:33:43] And so it can't see any of the variables in your top thing.
[00:33:45] You're doing it wrong.
[00:33:47] Don't do it that way.
[00:33:48] Okay.
[00:33:49] You should always be feeding in stuff into the while loop using any form of here.
[00:33:55] Okay.
[00:33:56] Okay, so every single time I see a Stack Exchange answer that says cat this file into this while loop or echo this shit into a while loop, it just makes me want to scream because they have no idea what they're doing.
[00:34:10] They don't even know it, and they're introducing bugs because they're going to be like, this variable, you know what happens when you don't have a variable defined?
[00:34:21] What does it become?
[00:34:21] Zero.
[00:34:23] It's like, it's a non-existent variable.
[00:34:24] If you're referring to it and it's not there and you do it within quotes or something, guess what?
[00:34:28] You get an empty variable.
[00:34:29] Now you get a false negative.
[00:34:30] And we get a false negative in logic that you thought was positive.
[00:34:33] Guess what?
[00:34:33] Bad things happen.
[00:34:35] So don't do that.
[00:34:38] All right.
[00:34:39] Okay, so we're going to feed this thing in.
[00:34:43] And now, just to make sure it works, we're just going to go ahead and echo the line.
[00:34:45] And, of course, when you use echo, you should always put quotes around it.
[00:34:48] I'm going to use my new fancy macro that automatically makes those.
[00:34:53] So that's the Google style guideline for variables, whether it be POSIX or VASH.
[00:34:59] And it's relatively easy to follow if you have a little macro.
[00:35:02] It makes it nice and easy to find in your scripts and everything.
[00:35:05] So let's run this.
[00:35:08] Generate.
[00:35:09] Dot slash generate.
[00:35:11] You should never put dot in your path.
[00:35:13] If you put dot in your path, you should be shot.
[00:35:16] Do you have any idea how dangerous that is?
[00:35:21] Don't ever do that.
[00:35:23] OK, next, I do the same thing here.
[00:35:27] We'll get this one done.
[00:35:29] And then what-- all right.
[00:35:34] So it's actually going to be the same exact thing,
[00:35:37] just with a different number in here.
[00:35:39] I could probably put that in the script,
[00:35:40] but we'll figure it out later.
[00:35:43] So all I have to do now is, watch.
[00:35:45] You want to see this parameter expansion at its best.
[00:35:48] So I want to chop everything off the end.
[00:35:51] So I'm going to do two of those, and I'm going to go all the way up to the bar, and I'm going to start.
[00:35:57] That says chop everything going from the backwards, the end of the string, up to the bar, and throw it out.
[00:36:05] And that means the only thing that we'll be printing now is a number, if I did it right.
[00:36:10] Now, you can do the opposite thing, like this.
[00:36:14] You can say, I want to, in this case, I only have to use one hashtag, because I know there's only one number.
[00:36:20] If you use two of the thing, it means be greedy and go up to the farthest one away.
[00:36:25] If you use one of them, it says don't be greedy.
[00:36:26] Go over to the first one.
[00:36:27] And in this particular case, I only need one.
[00:36:30] I could use two because there's just a number and a bar.
[00:36:33] But I have to put the star on this side because I want to gobble up and discard everything
[00:36:39] in the beginning up to the first side.
[00:36:40] So this is going to leave me with what?
[00:36:42] It's going to leave me with the actual name.
[00:36:45] Okay.
[00:36:46] Now I just need to join the two.
[00:36:49] So now I can do all kinds of things because now I can say, in this particular case, I really
[00:36:58] don't need this anymore because I've got these particular, you don't need these for parameter
[00:37:02] expansions.
[00:37:03] So I can do this.
[00:37:04] I can say, you know, we can do local if you want.
[00:37:08] I think I have to do declare because I'm in a while loop.
[00:37:11] I'm not in a, yeah, declare.
[00:37:14] I mean, if you want, you know, it's fine.
[00:37:16] You don't have to do declare.
[00:37:19] it's just a good habit. So I'm going to declare, yeah, I really don't need declare here. It's just
[00:37:23] a tiny little thing. In fact, this whole thing could probably be done with just plain old shell
[00:37:27] instead of bash. Let's try that. So, you know, no need to use it. We don't have to. I'm not afraid
[00:37:32] to use bash. I love it. It's a lot, particularly if we're using if statements and stuff. But in
[00:37:36] this case, let's do this. Let's say, so now I have what? What is the first thing that I chopped
[00:37:40] So this thing is-- what do we have here?
[00:37:43] This variable is the activity equals this.
[00:37:50] And then this over here is the hour, right?
[00:37:55] So hour equals this.
[00:37:57] And then I can just do-- we can printf it, I guess.
[00:38:00] for an F, and we'll do hour and activity.
[00:38:09] Activity-- hour and activity, and we'll just do %s.
[00:38:20] I mean, I already made it into a table,
[00:38:24] but let's say I want to do more with it.
[00:38:26] You know what I mean?
[00:38:28] I mean, honestly, it's already suitable to be a table.
[00:38:32] But I'm just playing.
[00:38:34] In fact, I'm doing overkill here, kind of.
[00:38:36] So let's do this.
[00:38:39] I just want to see if it works.
[00:38:41] So, oops.
[00:38:42] Redirection unexpected.
[00:38:43] What did I do?
[00:38:44] Is it doing it?
[00:38:50] Is this redirection?
[00:38:52] I should not be doing it.
[00:38:53] No, I already checked that.
[00:38:57] what is up uh okay what are we doing here we have uh i don't know what's going on i have an error
[00:39:06] of some kind i don't think that's there where's my error people
[00:39:11] i have an error um i'm just gonna do this right now
[00:39:20] it might be my printf let's check redirection unexpected that doesn't make any sense line eight eight
[00:39:28] what is up what is up
[00:39:36] uh echo hello see see did i break something line nine is serious direction
[00:39:49] why did i do what did i do i broke this somehow please tell me i didn't fix break my data file
[00:39:56] no okay i've broken something generate this is i need a new
[00:40:04] give me a sec here
[00:40:13] Install script nice
[00:40:15] Init tail
[00:40:19] I'm gonna go look at that during my sessions here
[00:40:24] How do you find
[00:40:29] Where's the radio I want to find radio
[00:40:42] go to radio there we go so in love i broke something and i don't know what i broke
[00:40:51] i do not know what i broke
[00:41:00] oh i know what i broke
[00:41:04] no that's not it damn it what did i break
[00:41:12] all right i mean i gotta go back to square one here i broke something and i have no idea what
[00:41:19] it was working fine it was totally working uh all right where you go generate job not found what
[00:41:27] does that mean wait a second
[00:41:34] right get into functions yeah that's good oh yeah if your stuff yeah definitely functions are good
[00:41:46] but stuff doesn't really start out that way right oh wait echo
[00:41:52] so that worked oh look at that wait let me put it in in quotes this is one of the most annoying
[00:42:02] things about echo if you don't put double quotes around it it will just put smush it all together
[00:42:06] um and you know what that's that's exactly what's happening
[00:42:11] i bet you i bet you anything that's because that is exactly what's happening
[00:42:16] yeah i bet you i bet you anything i don't bet you anything but let's try this
[00:42:23] how about we just echo line
[00:42:32] i don't know why that's not working oh i know because it's got the double quotes in here
[00:42:43] maybe that's it try this one
[00:42:47] am i doing the script thing wrong
[00:42:52] that should work man i'm telling you
[00:43:02] I'm telling you, I'm going to have to go in 10 minutes here.
[00:43:05] This is going to be a bunch of dumbass said shit.
[00:43:10] Nope.
[00:43:12] Nope.
[00:43:14] Nope.
[00:43:17] I'm doing it right.
[00:43:20] I know I'm doing it.
[00:43:20] It's like some simple little thing that I changed, and I don't know what it is.
[00:43:23] It's making me mad.
[00:43:24] I don't use Intel very much.
[00:43:27] This is...
[00:43:30] No, this is...
[00:43:31] No, just no.
[00:43:32] Bash wall loop examples.
[00:43:37] Okay, let's look at these horrible loops here.
[00:43:40] Dude, that's a good one.
[00:43:42] That's fine.
[00:43:44] Come on, show me feeding something into it.
[00:43:46] I don't want getopt.
[00:43:47] Getopt sucks.
[00:43:48] That didn't help me.
[00:43:57] List of strings, that doesn't help me.
[00:44:00] Keeping you in a loop before bash, nope.
[00:44:02] No, no, nobody knows this because all this stuff is bad.
[00:44:08] Loop over a string.
[00:44:10] There we go.
[00:44:11] No, no, God, no.
[00:44:15] Oh, passing in a string.
[00:44:18] I could almost use a for loop for this.
[00:44:24] Yeah, I could.
[00:44:27] I could almost use a for loop.
[00:44:28] Let's try a for loop, shall we?
[00:44:30] You know what?
[00:44:32] i i i'm not that married to the way i'm doing it right now let's try it a for loop would also work
[00:44:36] so because i okay so if i do this if i do uh if i do ifs equals you gotta do this with your for
[00:44:43] loop too for uh for a line in the problem with this is then you have to like well you know what
[00:44:52] let's do that let's this is like so we can test it okay so let's put this into a variable say
[00:44:57] okay like read this into a buffer we can say buff equals block and then uh for uh for a line in
[00:45:07] buff buff do echo line done uh that should work let's try it generate do do unexpected
[00:45:24] um for a line in buff
[00:45:27] i'm doing ifs in the wrong place
[00:45:31] i don't know where ifs goes it's not gonna work badly very well i don't know where ifs goes right
[00:45:43] here i might have to do it there see but it it sort of did it wrong no it didn't it did it right
[00:45:52] all right that's fine the problem is yeah no look at it okay that's good i mean it looks like ifs
[00:45:59] was set already i don't i don't know why that is because four is four reads anything in like if
[00:46:06] it's smushed together right and these don't just have single words in them if i had multiple words
[00:46:12] in it i'd be screwed see watch this is the only reason this works is because each one is a separate
[00:46:17] lines so let's i want to show you why ifs is so important so if you go in here and i put i put
[00:46:23] sleep good watch so when i run it now it's gonna have a problem oh wait it didn't that means ifs
[00:46:32] must be set properly all right well that's good that's good to know all right ifs so you gotta
[00:46:37] watch out because it'll it'll lump together a whole bunch of stuff in ways that you don't expect
[00:46:43] um to generate it's uh okay okay we got the line we got the hour we got the activity
[00:46:54] activity boom and oops generate where are you there we go so i mean it doesn't do anything fancy
[00:47:02] look at that it did two look at that it did two job oh it did the wrong thing it loaded all the
[00:47:09] rest of that into a single buffer. Did you see that? So that is IFS. That's the problem I was
[00:47:14] talking about. That's exactly what I was talking about. It slurped up the whole freaking thing.
[00:47:18] So I need to setting Zcat. I don't like Zcat. It's an extra. Zcat is an extra subshell that I
[00:47:27] don't need. It says setting IFS with bash for loops. So it's probably good that I look up IFS
[00:47:36] with four i use it with while all the time but i don't use it with four very much um and for values
[00:47:43] there it is uh come on tell me the ends uh internal variable there it is so they're doing
[00:47:51] the thing where they save ifs off and then they reset it when they're done um i could probably
[00:47:56] just set ifs for the whole entire uh thing but i'd rather there's a way to do it so it only
[00:48:02] applies to this specific execution.
[00:48:05] And normally, you can put that right before the loop.
[00:48:08] So that's why I'm wondering why it's not happy,
[00:48:11] because it should do that just fine.
[00:48:14] I mean, normally, I would do this.
[00:48:15] I would do IFS equals blank, because you want to unset it.
[00:48:20] You can also just unset IFS, but it's more likely
[00:48:24] you're going to see it.
[00:48:24] Because when you put it on the same line like that,
[00:48:26] it only affects that line or that block.
[00:48:29] It doesn't affect everything else after that.
[00:48:31] and if you do it the other way it's really annoying because you if you do it the other way
[00:48:35] if you do like unset ifs the problem with is that this now is that now you are you're gonna get rid
[00:48:41] of the whole thing uh it still has the same problem it didn't even work so let's set ifs to
[00:48:48] blank and try that still has the same problem i don't know what's going on guys it was totally
[00:48:56] working. Now it's not working anymore.
[00:48:58] I want to go back to my
[00:49:02] while loop version.
[00:49:03] I don't know, man.
[00:49:06] I'm almost out of time.
[00:49:08] I will let you experiment. If you
[00:49:10] come up with a solution, let me know. But
[00:49:12] mostly, I don't even need to do that. Because why?
[00:49:14] Because the content is already
[00:49:16] in the format that I want.
[00:49:17] Because tables, let me show
[00:49:20] you, just so you can see how this is going to end up.
[00:49:22] And I'll finish this on my own.
[00:49:23] But all I need to do is replace
[00:49:26] weekdays right and anything up to here truth is i can actually just say i can replace weekdays
[00:49:35] and anything up to here with something else and that's that's most easily done with a pearl
[00:49:41] right in place replacement but i could use send dash o on that or dash i and there's a bunch of
[00:49:46] other ways to get around that um wow food um so i don't i'm gonna i'll try and work on this again
[00:49:55] later tonight when I come back to it, and we'll work on it some more. If you guys want to pick up
[00:49:58] where we left off, I'll leave the same topic later tonight. In the meantime, if you want to play
[00:50:02] around with some shimshell, I'm going to actually go back to my read line. I like my while loop line
[00:50:08] much better. So while ifs equals that, and we're going to do read-r line do, and then we're down
[00:50:22] here we're gonna say actually you know what I can do this buff yep buff and we
[00:50:31] get rid of you for a bit I'll get rid of this too for a bit so that should that's
[00:50:36] how you read from a string by the way into a while loop so let's try that one
[00:50:40] and try maybe we'll get that to work before we go sent that redirection
[00:50:45] unexpected I don't understand that I'm having a problem with that that should
[00:50:55] not be a problem it should not be a problem I mean this that is definitely
[00:51:05] not the way it is it's the three oh i can you see it i feel so stupid
[00:51:14] you witnessed it here 20 minutes of complete idiocy on my part because i tried to go back to
[00:51:32] time for me to end the stream
[00:51:38] in shame
[00:51:39] note this state
[00:51:45] Mr. Rob was wrong
[00:51:46] as Lonmar so enjoys noting
[00:51:49] from a safe distance
[00:51:54] watch it work now
[00:51:56] you know what remember I said
[00:51:58] what things did I change
[00:51:59] I was like it's working
[00:52:01] it's working it's working and now it's not working what did i change people yeah i changed
[00:52:08] i changed bin bash to bin sh and that made it posix compliant every time i come by come by you
[00:52:16] make a mistake it's true i make mistakes all the time you kidding me but i just happen to do it
[00:52:21] for everybody else to see so note to self triple here for strings does not work in posix for that
[00:52:30] you'll have to use that stupid something else i rest my case can you do that a z shell let's find
[00:52:39] out before we before i leave i gotta i gotta go i'm gonna get a call in the middle of it i actually
[00:52:44] have to go right now because i'm gonna get i'm literally gonna get interrupted so uh i have to
[00:52:48] go bye
