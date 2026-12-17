# 🥰 I love log/slog (but functional options annoy me): Go Structured Logging

Rob reads through the Go blog post and documentation for the log/slog structured logging package, covering handlers, log levels, attributes, groups, performance and deferred evaluation. Includes criticism of functional options and context arguments, both later partly reconsidered, and ends with a commitment to using slog for future logging.

Watch the ending if you watch the ranting, *please*. After reviewing log/slog I'll be using these in everything (slog.Info instead of log.Printf).

Thanks tippers, sponsors, subs, and followers:

• Tips: https://streamlabs.com/rwxrob/tip
• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Why look into Go's slog package
2:46 Observability and structured key-value logs
6:05 Default logger output and handlers
12:05 How the Go team designed slog
13:27 API changes and a rant on context
16:01 Alternating key-value args vs functional options
21:01 Beginner simplicity, Rust and the slog release timeline
22:49 Reaction to a Better Stack slog guide
29:35 Keeping code and concurrency simple
36:01 Text and JSON handlers
42:12 Log levels and handler options
44:25 Grouping attributes in text and JSON
47:02 Context methods and context misuse
55:10 Attributes, type switching and config maps
59:12 Attribute efficiency and logging performance costs
1:09:23 Reconsidering functional arguments and two logging APIs
1:14:52 Attribute constructors and wrapping output methods
1:18:06 Writing handlers and cloning records
1:19:17 Source line info and reflection cost
1:27:33 Argument evaluation and deferring expensive work
1:36:17 Documentation writing style
1:41:29 Looking at another logging library
1:43:06 Final verdict on using slog
1:47:52 Clarifying functional arguments and Go 1.21 compatibility

`#golang #slog #logging #structuredlogging #programming #go #coding`

## Category

Science & Technology

## Transcription

[00:00:00] All right, so I decided to go ahead and do a video here. Welcome, YouTube.
[00:00:03] And we're going to cover S-Log.
[00:00:07] So S-Log has been in the news a lot lately because it's been out long enough now that people are starting to write blogs about it and write, you know, everything about it.
[00:00:15] And I was asking my team if they want to consider moving our logging to S-Log and Go in our API, the platform engineering API that we have.
[00:00:26] And I don't know anything about S-Log.
[00:00:28] i i've heard about it for good things i know it's about it's it's generally kind of like you know
[00:00:33] log4j without the bugs uh and stuff like that i apologize for my lack of front teeth uh if you
[00:00:41] want that story you're gonna have to go watch the other videos i'm picking up my police report today
[00:00:45] by the way if you want to stay tuned on that um but i'm just going to be reading a lot and i figured
[00:00:50] i'd do that kind of this kind of learning just interactively so if you're in here if you want to
[00:00:55] join me on Twitch, you know, you can come on in. If you have, if you have comments, you want to
[00:00:58] suggest the things that I missed on YouTube, please do that. Um, this is a regular habit I
[00:01:03] have of learning things, uh, for the first time live, you know, so that I can, uh, get feedback
[00:01:11] from people and you can like put this on while you're doing your work and maybe catch up and
[00:01:14] instead of having to do all of it, uh, or you can listen to it. So I am going to make this
[00:01:18] audio friendly and it will be posted in the uh golang playlist um which is not featured on the
[00:01:29] web page right now on the youtube so so anyway that's what's going on so we're going to start by
[00:01:34] reading this blog that came across uh my feed the 22nd of august john from jonathan absterdam
[00:01:40] structuring structured logging with s log a new a new log s log package of go 1.21 brings
[00:01:47] structured logging to standard library just so you know it's go 1.21 we did a full two and a half
[00:01:52] hour review of all the changes in go 1.21 you can go watch that video go back and look at that
[00:01:58] if you want to um and it goes through the same kind of things just commentary on all of it
[00:02:04] so the standard library now has s log and from what i hear log slash s log is the new normal
[00:02:12] so you know doing log.printf and stuff like that that people will still be doing that but in terms
[00:02:19] of like including logging into an application this is the new standard the standard library
[00:02:24] is going to use it i understand there's going to be a lot of restructuring with existing packages
[00:02:28] which is really great i mean if you know if you worked with any applications that
[00:02:33] use logging like kubernetes which is heavily heavily dependent on logging
[00:02:37] um you can probably answer that question pretty easily for yourself about the value of of this
[00:02:46] um observability is one of the biggest downsides uh that people cite when they talk about use of
[00:02:54] kubernetes and cloud native and that kind of thing because they can't see your traceability
[00:02:58] observability is one of the hardest despite grafana and all those other great things that
[00:03:03] out there, Prometheus, it's still one of the biggest problems. And there has not ever really
[00:03:08] been a standardization on the log format. And one of the things that, you know, kind of a spoiler
[00:03:12] alert here, but one of the things that appeals to me the most about the logging with S-Log is the
[00:03:18] ability to add key value pairs of your own definition to any log entry. So you can set up
[00:03:26] your own sort of tagged system
[00:03:31] for identifying log entries of a specific kind.
[00:03:35] That means you can filter through logs
[00:03:36] really remarkably well.
[00:03:37] And I got to say,
[00:03:39] this is, I don't know about the other languages
[00:03:41] where they stand with regard to logging,
[00:03:42] other than Java, obviously.
[00:03:44] But this is a really big thing.
[00:03:47] So it continues,
[00:03:49] structured logs use key value pairs
[00:03:51] so they can be parsed, filtered, searched,
[00:03:53] and analyzed quickly and reliably.
[00:03:55] for servers logging is an important way for developers to observe the detailed behavior of
[00:03:59] the system and often the first place they go for debugging it logs therefore tend to be voluminous
[00:04:04] and the ability to search appeals to them is essential i don't know how much i could overstate
[00:04:09] that go is the undisputed winner in the cloud native development language uh group it is you
[00:04:20] you know every major cloud native application was written in go so and most minor you know side
[00:04:28] applications were also written in go and the when you're talking cloud native you're talking about
[00:04:35] a server you're talking about microservices and they the only way to deal with them is through
[00:04:40] the logs so this is a really really big deal the standard library has a logging package log since
[00:04:46] Since Go's initial release over a decade ago, over time, we've learned the structure of logging is important to Go.
[00:04:50] It is consistently ranked highest in our annual survey of many packages in the ecosystem.
[00:04:54] Some of these are quite popular.
[00:04:56] One of the first logging packages, called LogRUs, is used by over 100,000 other packages.
[00:05:02] Obviously, I think that might be the one that's used by Kubernetes.
[00:05:08] I do not know.
[00:05:09] With many structure logging packages to choose from, large programs will often end up including one or more.
[00:05:16] uh, more than one, uh, log package because of their dependencies, the main program might have
[00:05:21] to configure each of the logging packages differently. Oh, I don't even want to think
[00:05:26] about that. By including structure logging into the standard library, we can now provide a common
[00:05:30] framework that all the structure logging can use. Yay, team! Go, go! I am so happy about that.
[00:05:37] Uh, a tour of s-log. Here are the simplest programs. That package main, imported log s-log,
[00:05:44] uh function main s log dot info hello world so this is going to be the new normal and you know
[00:05:50] what that's actually easier to type than log dot printf i like that i like the logging levels
[00:05:59] particularly so you can like turn it down and turn it up and stuff like that um as of this writing
[00:06:05] uh oh thank you for the follow uh as of this writing it prints info hello world oh my god
[00:06:13] god look at how beautiful this is that's like syslog format it is it's syslog format that means
[00:06:19] we're going to be able to reuse all the syslogs uh tools that we've had over the years the info
[00:06:24] function prints message to the info level log into the default logger which is used in the case of
[00:06:28] default logging log package same logger you get when you write log.printf okay that explains why
[00:06:34] the output looks so similar only the info is new out of the box slog and the original log package
[00:06:38] work together to make it easy to get started besides info there are functions related to three
[00:06:43] other levels debug warn and error anybody that's done anything with s log over the last three
[00:06:48] decades knows about that uh with system log i imagine that's where the s came from uh as well
[00:06:56] as more general log function that takes that level that takes the level as an argument
[00:07:00] huh in s log levels are just integers so you aren't limited by the four named levels for
[00:07:08] example info is level is warning four info is zero warn is four if your logging system
[00:07:16] has a level between those you can use two for that unlike with the log package we can
[00:07:22] easily add q-value pairs to our output.
[00:07:23] S-like info, hello world, user, comma, get env user.
[00:07:30] Oh, damn.
[00:07:32] Oh, snap.
[00:07:33] That means that they're taking two arguments at a time.
[00:07:36] But what if we want to add more than that?
[00:07:39] Oh, my God.
[00:07:40] This is really great.
[00:07:40] What's that?
[00:07:45] Yeah.
[00:07:47] You're watching your program.
[00:07:48] This system is where Kubernetes runs.
[00:07:49] Yes, exactly.
[00:07:52] so so here we go we have the output now looks like this info hello world user
[00:07:58] equals JVA as we mentioned it's like top-level functions use the default
[00:08:02] logger we can use what I want to know is how do I add two key value pairs do you
[00:08:07] just keep adding them is it one of this like variadic function signature things
[00:08:11] I guess it must be every top-level function corresponds to a method of s
[00:08:14] logger the output is the same as before initially s log output goes through the
[00:08:19] default log dot logger producing the output we've seen above we can change the output by changing
[00:08:24] the handler for the logger sli comes with two built-in handlers a text handler which emits all
[00:08:28] log information and form key value pairs this program creates a new logger using a text handler
[00:08:34] and makes it blah blah blah okay uh now the output looks like this uh level time equals blah level
[00:08:43] equals blah message that means you can make it if you want to change your logs into to json you
[00:08:48] could everything has been turned into a key value pair for json output install the built-in json
[00:08:54] handler instead which is already built in cam damn it has built-in json logging by default
[00:09:02] all you have to do is change the handler uh that is pretty damn cool hey hi um you are not limited
[00:09:11] to build-in handlers anyone can write a handler input except for this like handler interface
[00:09:15] uh a handler can generate output in a particular format blah blah blah the alternative key value
[00:09:21] syntax is uh for attributes that we've been using so far is convenient frequently executed log
[00:09:26] statements it may be more efficient to use the attribute type and call log attributes method
[00:09:31] these work together to minimize memory allocation there are functions for building attrs out of
[00:09:37] strings numbers and other common types uh this call to like attributes produces the same thing
[00:09:44] is a lot faster.
[00:09:45] S log log attributes, context background.
[00:09:49] God, I hate context.
[00:09:51] S log level info.
[00:09:54] S log dot string.
[00:09:57] Oh, this is that good old pass.
[00:10:04] This is this good old, God, I hate this.
[00:10:08] It's such a, it's a really prominent Go idiom,
[00:10:10] but I absolutely hate it.
[00:10:11] it's where they pass multiple options as a function i don't like functional arguments
[00:10:18] i don't um there's a lot more s log as as the call the log attribute shows you can pass the
[00:10:23] context context and log functions exactly the same as trace ids you can call logger with a
[00:10:28] this is extremely uh performant and and uh valuable though so not not complaining about it
[00:10:38] attributes can be combined into groups they can be added more structure you can control how value
[00:10:42] appears uh we want s like to be fast for large scale performance gains we designed the the handler
[00:10:48] oh no we designed the handler interface uh to provide optimized opportunities uh the enabled
[00:10:56] this is the hardest part with logging is performance this is why i'm really glad they
[00:10:59] did it to the core library then you have to have any questions about performance
[00:11:03] because obviously they're going to get the they're going to eke out the best possible performance in
[00:11:06] it. Uh, you, you don't always get that with a third party, right? You don't, you're not sure
[00:11:10] growing your own, like growing your own logging is a really bad thing to do because you're not
[00:11:15] going to get it as well as they could probably do it. The enabled method is called at the very
[00:11:19] beginning log event with attributes, with group method, uh, with once rather than each.
[00:11:28] The preforming can blah, blah, blah. I'm just skipping here to inform our performance
[00:11:35] optimization work we investigated typical patterns of logging in existing open source projects we
[00:11:39] found that over 95 percent of calls to logging methods pass five or fewer attributes we also
[00:11:47] counterize the types of attributes finding that a handful of common types accounted for the majority
[00:11:51] we then wrote benchmarks that captured the common cases and used them to guide to see
[00:11:55] what time went that the greatest gains came from paying careful attention to memory allocation all
[00:12:00] right so the fact that they even did that benchmarking as a part of the core team project
[00:12:05] really really you know good the design process um uh the s like package is one of the largest
[00:12:16] additions to the standard library since go one in 2012 we wanted to take our time to design it right
[00:12:21] uh by april 2022 we had gathered enough data to demonstrate the importance of structure logging
[00:12:26] ago we began looking at how to do it uh it never was the goal to replace the existing third-party
[00:12:33] logging packages they're good at what they do we divided our api up into the logger the handler
[00:12:41] uh handlers are written or in progress for many common logging packages including zap
[00:12:48] logger and hclog wow it sounds like they've been doing this for a long time we shared our initial
[00:12:55] design of the go team and other developers had extensive like experience we made alterations
[00:12:58] based on the feedback by august 22 2022 we felt we had a workable design that was last year one
[00:13:05] full year ago on august 29th we made our experimental implementation public and began
[00:13:09] a github discussion um thank you for the insight two months about that out of 300 comments later we
[00:13:16] felt we were ready for an actual proposal and accompanied this with the design doc proposal
[00:13:21] issue garnered itself over 800 comments and many many many improvements to the api here are two
[00:13:27] examples of the api changed both concerning context on context thank god god i hate it
[00:13:33] uh originally the api supported adding loggers to a context oh god i'm so glad they didn't do that
[00:13:39] i am so glad they didn't do that many felt that this was a community way to plumb a lager easily
[00:13:45] no that's a horrible idea that is such a horrible idea thank god i got shot down
[00:13:50] but others felt it was smuggling in an implicit dependency making the code harder to understand
[00:13:54] you think oh my god thank god they didn't do that thank god they didn't do that this is why
[00:14:02] i like go because the people that make these decisions about what goes in the standard library
[00:14:08] take multiple years to decide what to do and then they put it in sometimes context got kind
[00:14:14] of jammed in there really quickly by the way it was horribly designed and forced on everybody i
[00:14:19] hate it uh the the idea that they would have done the same thing and made an implicit dependency as
[00:14:25] is cited by the blog here would have been just a disaster you do not want to force a dependency
[00:14:31] on context on context unless you have to ultimately remove this feature as being too
[00:14:36] controversial yay yay yay yay good good good i'm so glad they did that they took it out uh we also
[00:14:44] wrestled with a related question of passing a contest to logging man the hell no hell to the no
[00:14:49] trying a number of designs we initially resisted the standard pattern of passing a context good
[00:14:54] good the stupid ass pattern of passing a context of the first argument is one of the stupidest
[00:15:00] motherfucking things ever put in the go language and i wish if i could take it back i would if i
[00:15:05] could opt out for using context in anything and go i would do it tomorrow i hate them
[00:15:11] all right there i passed all my f-words in one day right there i hate context okay so
[00:15:19] the first it's such a bad design as the first argument because we didn't want every logging
[00:15:23] call to require a context you think good but ultimately created two sets of logging methods
[00:15:29] one with a context and one with that i swear to god rob pike had nothing to do with the adoption
[00:15:35] of context context i can't i don't know that that's true i can't i i but i have a feeling he
[00:15:41] he had nothing to do with it this is one of those things that kind of snuck by him because he has
[00:15:46] too much no he would never let that in the whole language that's not the kind of thing he would
[00:15:50] have ever let and if he did tim we have to only one okay one change that we did not can make it
[00:15:55] okay calm down rob one change we did not make concerning the alternative key value syntax for
[00:16:01] expressing attributes uh input message key one value one key one value two all right that's good
[00:16:08] many felt strongly that this was a bad idea that why is that a bad idea they found it hard to read
[00:16:14] oh they were gonna force they were gonna a bunch of people wanted functional arguments instead of
[00:16:20] key value pairs thank god they lost they lost that argument because they're idiots i'm sorry
[00:16:29] i didn't mean that i didn't mean that they're not idiots they're wonderful people with a
[00:16:33] differing opinion better better right that is so stupid i cannot believe people were pushing for
[00:16:43] this s log dot s log dot street it should be all functional you know what shouldn't be that
[00:16:49] you know what functional arguments are one of the worst designs patterns to be pushed on the go
[00:16:56] community you know why because they can't be persisted this whole idea of changing out the
[00:17:01] whole config objects that can be persisted to functional arguments which cannot be persisted
[00:17:07] is stupid it's totally stupid and it takes this idea away it's like yeah it's functional and it's
[00:17:14] all nice and all but until you try to persist your arguments oh i don't know maybe you want
[00:17:18] to save your configuration data into a file oh i don't know like a yaml file yaml programmers
[00:17:24] unite right wouldn't it be great if you could just you know persist the same configuration data
[00:17:30] that's going to be passed to your functions and stuff like that into a file so you can put all
[00:17:34] that stuff into a file and then load it up and then send it on its way and print it out you can't do
[00:17:39] any of that with the functional arguments functional key value functional like arguments they are
[00:17:45] shit they're horrible they should never have been existed they should never be a thing you can do
[00:17:50] all the same thing with a simple config map and you can accomplish the same things i absolutely
[00:17:57] positively detest functional arguments and i keep running into them all the time and all these really
[00:18:03] smart people like bill kennedy built you know they continue to push this bullshit because they're not
[00:18:08] operating in the real world where you have to persist configuration data and argument signatures
[00:18:14] elsewhere persistence the one reason you should never use functional arguments ever there's a very
[00:18:22] rare use case for using functional arguments most of the time they're cute and you shouldn't do cute
[00:18:27] things why is this hard to understand you just have to make sure that you count it even numbers
[00:18:31] one two one two this is absolutely super super that's super easy to understand you know what
[00:18:36] would be even better if they had an alternate to the comma like pearl does with like equals greater
[00:18:41] than then you could actually change the comma out and just have it be key value pair and the syntax
[00:18:46] would be the same and one of those another way that pearl rocked pearl rocked pearl would let
[00:18:51] you simplify your function signatures by just simply swapping out a comma with an equal sign
[00:18:56] and a greater than sign because they had equivalent meaning but by doing that you could associate two
[00:19:01] two arguments with one another syntactically while you're reading it but as far as the argument
[00:19:06] signatures are concerned it's still the same argument signature now that might be something
[00:19:09] to propose but that will never make it in because that would slow compilation time and unique you
[00:19:13] can't slow compilation time and go the go project will not allow that but we felt that the lighter
[00:19:18] syntax was important to keep go easy and fun to use where are you i want to give you a big hug
[00:19:24] and a kiss with my toothless grin for making the right decision log who where are you i'm
[00:19:31] going to remember this person's name because next time i see him at a conference if ever i'm going
[00:19:35] to come up to them give them a big hug and a kiss jonathan amsterdam you and your team made all the
[00:19:42] right decisions so far design ways rah rah you you made it simple you kept it easy you told those
[00:19:49] over-engineering pieces of shit to shut up and get in line.
[00:19:53] And I'm, you know what?
[00:19:54] You can call me non-politically correct for saying so.
[00:19:56] I don't give a fuck.
[00:19:57] I am so glad that somebody had the courage
[00:20:01] to stand up to those overly self-important people
[00:20:05] and say, we want simple.
[00:20:07] Because that has been the problem with Go
[00:20:09] since probably kind of like not really involved anymore.
[00:20:13] All right, I'm done.
[00:20:14] Keep going, here we go.
[00:20:15] I'm just so happy.
[00:20:16] I am so happy.
[00:20:17] This is such a beautiful package.
[00:20:19] that was weird okay so all right immortal I I I I got it I got to keep going on here
[00:20:26] all right wait wait wait I passed it I passed it where was I oh I'm so excited
[00:20:32] this is so beautiful it's so well designed I love it I love that they asked
[00:20:36] the the community and then they went you know what we're gonna do the right
[00:20:39] thing they really did they really did okay so wait where is it tour vlog we
[00:20:44] that already i i'm so excited i've lost my place what else is new um and here we go
[00:20:51] initially s logs output goes through the detail blah okay we talked about that
[00:20:57] uh performance okay the design process here we go
[00:21:02] uh here we go to keep going easy and fun especially for new go programmers hey let's hear it for
[00:21:11] people who actually care about new go programmers this is not rust and i am going to pause there's
[00:21:19] not going to be a restaurant here try to teach a beginner the rust syntax good luck it's not that
[00:21:27] hard it's not that hard we also knew that several go logging packages like logger go kit log and zap
[00:21:33] with his squared logger successfully uses alternate keys and values which added a vet check to catch
[00:21:39] a couple of mistakes. I did not change the design. Very nice. On March 15, 2023, the proposal was
[00:21:47] accepted, but there were still some minor resolved issues. Over the next few weeks, 10 additional
[00:21:51] changes were proposed and resolved. By the way, if you still want to know why I don't like Rust,
[00:21:55] I still stand by all the stuff in my other Rust videos. You can go watch those. Rust is a great
[00:22:01] language that is pretty much irrelevant. There's no jobs in Rust. There's tons of jobs in Go.
[00:22:06] the end if you want to play around with rust which does have good opportunities
[00:22:09] for certain applications great but they're very niche not go go is a much more general
[00:22:15] purpose cloud native language i said it's the cloud native standard there's no debating that
[00:22:20] so if you want to learn the most important language of our time learn go if you want to learn
[00:22:24] the most controversial edgy politically motivated language then learn rust by early to july
[00:22:31] the log s log package implementation was completed along with the testing s log test package for
[00:22:36] everything uh and on august 8th 20 go 1.21 which was earlier this month uh it was like it was it
[00:22:45] was released so we can now use it big thanks to everyone who participated in the discussion all
[00:22:49] right resources documentation for the s log package can be complained here wiki page is here uh there
[00:22:55] is another blog here a comprehensive guide to logging with s log this was written by better
[00:22:59] stack i don't know who these people are this was written seven days ago so we're going to actually
[00:23:03] go look at that uh yeah um yeah structure logging involves producing log records in a well-defined
[00:23:13] format usually json um this is usually json no it does not i don't i don't want to read anything
[00:23:23] more this person has to say no structured logging hasn't meant json for over two decades it only
[00:23:32] started learning meaning json in 2003 or so this person does not know what they're talking about
[00:23:40] i don't want to read the rest of it i'm going to skip it it will delve into the world of
[00:23:43] structured logging with go no i'm not i'm not reading this not to mention the fact that they're
[00:23:49] using no no no no this person does not know what they're talking about they're documenting the old
[00:24:07] logging system who cares we don't want that we want the new one log levels structure support
[00:24:14] we'll go with this this is one of those cases where the best thing to do is read the effing
[00:24:19] manual the fancy manual you read the did you read the blog post from jonathan amsterdam who totally
[00:24:26] rocked it nice and succinct and then says hey go read the actual docs i'm not going to go read
[00:24:32] somebody's interpretation of the actual docs you should probably do that too turn my video off right
[00:24:36] now and go read them yourself make your own decisions like most logging frameworks go as
[00:24:41] the slog package, blah, blah, blah.
[00:24:42] I mean, this isn't showing me anything that I need to see.
[00:24:48] This is somebody experimenting with the slog package.
[00:24:51] And I guess that's fine.
[00:24:54] Oh, my God.
[00:24:57] They're actually choosing to use functional combinations of arguments, too,
[00:25:04] which is so...
[00:25:05] I thought they said they didn't do that.
[00:25:06] Oh, it's because it's a log attribute.
[00:25:09] Yeah.
[00:25:11] they did it they they added wait
[00:25:16] this this there you go this isn't great because the propriety property misalignment could lead
[00:25:22] to bad entries created you may not know about this uh blah blah blah balance types are correct
[00:25:26] to prevent this you should use strongly type contextual attributes as shown below
[00:25:30] no you shouldn't you are a total idiot i never want to work with you on your team
[00:25:36] you piece of shit, pro-functional person.
[00:25:39] I Lulush, Isaiah, stay the hell away from me.
[00:25:43] Oh my God, I don't want to read anything more you have to say.
[00:25:46] Yeah, let's make it overly complicated for no reason.
[00:25:49] No, no, no, we're not doing that.
[00:25:52] You should do this instead of knowing how to fucking count.
[00:25:55] Oh my God, I am, I'm done.
[00:25:59] You guys didn't want to rant, but you got one.
[00:26:02] I'm sorry, this person is clueless, I'm gonna say so.
[00:26:06] in my blog right now i'm gonna say it right now i'm sorry you didn't want this bike
[00:26:12] it's like uh first impressions of uh log s log and go uh stay the hell away from
[00:26:27] This idiotic blog that promotes over-engineered functional arguments while simple arguments are the default.
[00:26:57] Do, do, do, do, do, do, do, do, do, do.
[00:26:59] Better stack.
[00:27:01] Of course, it's...
[00:27:03] The more you're likely to hear from somebody,
[00:27:05] the less than you are, I think.
[00:27:06] Warning.
[00:27:11] I'll take idiot out.
[00:27:20] How about that?
[00:27:20] Is that nicer?
[00:27:25] so happy with the tough design decisions
[00:27:30] from the go from the log s log team in order to preserve simplicity for beginning
[00:27:45] go programmers and all go programmers
[00:27:55] over the
[00:27:57] completely
[00:27:59] brain-dead alternatives.
[00:28:08] Functional arguments
[00:28:17] which can never be persisted.
[00:28:25] Are one of the stupidest things ever forced on go programmers
[00:28:33] By people who don't actually use it
[00:28:38] I am every time I have to
[00:28:48] Construct an entire package the only argument for functional arguments is that they're easier to document
[00:28:55] that is it that is literally the only argument everything can be accomplished
[00:29:00] with a very simple function config map which by the way is what Python has done
[00:29:06] and Perl and everybody all the other language Java has done for decades
[00:29:11] all right just say no
[00:29:20] all right structure logging with S log we already read this one right I know
[00:29:26] this is this is I don't I don't want to read this person anymore there I caught
[00:29:31] myself let's actually go read the documentation shall we that's always a
[00:29:35] good thing to do it'll make me a lot less angry this is by the way the reason
[00:29:41] that I don't officially work in a senior software engineering group anymore I was
[00:29:45] employed as a senior software engineer for years and IBM I wrote some of the
[00:29:49] you know most significant software of my career over there that runs on tens of thousands of
[00:29:54] computers to this day and i know how to do it i just i and i've said this before so so you can
[00:29:59] like easily kind of dismiss me i'm not a coder i am an operations person kind of a hacker who likes
[00:30:05] to code i only code enough to get something out of it that means if you overly complicate code
[00:30:11] because you think this is better or this that's better or for some other reason i have i have spent
[00:30:16] most of my career in the software development world pushing back against dumbass designs that
[00:30:23] were overly engineered and unnecessary time and time and time again there's something about
[00:30:29] particularly intelligent people that they make code that's hard to read and then you come up with
[00:30:35] a method of doing it that's nice and easy to read and they're like well that's for some reason it's
[00:30:39] like because it's simple to understand it's like less valuable it's the same reason people use arch
[00:30:45] for no reason and it's the same people code in rust when go would have totally done the exact
[00:30:49] same thing just fine because there's this sickness in it that and i believe a lot of it i believe i
[00:30:57] believe like the the main host of this sickness is google that you go look at anything google's ever
[00:31:03] done the thing that takes down most of their big projects that they have to cancel eventually
[00:31:08] is overly engineered crap stuff coming from extremely intelligent people who don't understand
[00:31:14] that their software and APIs are going to be used by people besides them. And it sucks to be them
[00:31:19] because, gosh, if you can't understand it, you must not be a really good Go programmer, right?
[00:31:23] No. No. You want to make whatever you make, whether it's the English language or it's software,
[00:31:32] you want to make it as simple to use as possible. The more simple a thing is, the more easy the API
[00:31:37] is, the more intuitive the application is, the more elegant the construction and the more time
[00:31:43] it takes to do it it's actually there's an old saying out there and i'm going to end my i'll go
[00:31:47] back there's an old saying out there if i'd had more time i would have written you a shorter email
[00:31:53] and the reason is because it takes time to convey meaning in a simpler way it takes time and thought
[00:32:04] to do that it's very easy to put a whole bunch of in fact i just spent a week and a half ripping
[00:32:10] code out of my multi-host ssh client concurrent ssh client for multiple hosts and i was like
[00:32:17] ripping stuff out of it and then i made it so it could be persisted so that my configuration
[00:32:22] variables could be loaded in the initial and i added an initialization package and and the final
[00:32:27] code is actually a lot simpler and it didn't give me pause for a second so i'm going to be like
[00:32:31] i'm going to be delivering this and someone's going to look and i go that's it i'm like yeah
[00:32:35] but it took me a long time to get here i had a lot of overly complicated
[00:32:39] you know versions that worked and then and then i factored those back and i pulled stuff out
[00:32:45] it is a lot harder to pull stuff out than it is to put it in so if you're a coder just take a
[00:32:50] moment here the more comp don't be proud of complicated code complicated algorithm
[00:32:55] implementation maybe but the more that you can take something that's extremely complicated and
[00:33:00] make it simple let me give you an example of this golang go routines versus async await and promises
[00:33:05] in rust which one is easier for a average person on the street to understand i guarantee you it's
[00:33:13] go routines every time and that's why they decided to do that thank god promises async await they're
[00:33:21] understandable but they take a considerably longer amount of time to understand concurrent
[00:33:26] programming using those than they do with oh well you just have like a thread of execution that goes
[00:33:30] over here because you can actually draw a go routine on a piece of paper and show it to you
[00:33:35] know whoever right you can't do that with async await and promises you can't and if you ever try
[00:33:41] to diagram it's completely hard to understand it's not intuitive intuitive things do not mean that
[00:33:47] they are less valuable or that they don't require i think it basic bottom line it just takes smarter
[00:33:52] people to write simple code that's one of the reasons i like go so much the people that i like
[00:33:58] to hang out with and have beer with or whatever they like go because it's unsexy they like it
[00:34:02] because it's unsexy right they're the same this is recent python one over pearl it's it's less
[00:34:08] expressive because they you don't want people to be showing artistic expression in their language
[00:34:13] you want them to be confined you want them to write things in a simple way that's that gets a
[00:34:18] good segue back into s log s log is a confinement that we should probably all consider putting
[00:34:23] ourselves in because now everybody can use it all right so let's actually read the doc
[00:34:27] package s log provides structure logging in which log record uh message very low okay we know that
[00:34:34] it defines a logger which provides several methods such as logger info and logger error
[00:34:37] for reporting events of interest each logger is associated with a handler we know that
[00:34:43] uh let's see an s log and s like s like info hello count three all right um uh creates a
[00:34:52] record canadian i don't understand where the arguments are coming that these that these key
[00:34:57] value pairs like this are going to be out of sync people are saying that could be a problem no it's
[00:35:01] not it's not especially if you're passing if you're passing because the function signature
[00:35:09] is gonna bark at you if you don't have two now it would be a runtime error to be fair so i see that
[00:35:14] that's still really the only argument for doing the the key value pair combos like they've been
[00:35:20] doing because because this it's going to bark at you but it would bark at you at runtime i see what
[00:35:25] they're saying okay create a record mccain call uh that's why they added the vet tool so you can
[00:35:30] catch it before compile time uh i imagine i imagine that the s log info stuff because it's
[00:35:37] it's in the standard library that's going to be going into go vet right away i bet you anything
[00:35:41] that goes into go vet and you'll see it you'll see it in your ide or your vim go or whatever
[00:35:47] you're using you'll be you'll be see if you're out of the counts off bet you i bet you they they
[00:35:52] have that i bet you they have that built into the vetter that that will put a little thing next year
[00:35:56] if it if it doesn't work uh the input top level function calls input logger dot info method
[00:36:01] the default method blah blah blah all right we know that already we just read about it s log
[00:36:06] you can make your new
[00:36:09] text handler
[00:36:10] if you want control over the output format
[00:36:13] okay you do your own
[00:36:14] we got that
[00:36:16] so they have
[00:36:19] a text handler
[00:36:21] text handler output
[00:36:23] is a sequence of key value pairs
[00:36:24] so they have a key value pair sequence
[00:36:27] I assume that
[00:36:29] it quotes the key value pairs
[00:36:31] but we don't know that
[00:36:32] let's read this for a second
[00:36:33] text handler
[00:36:36] key value pair sequences separated by spaces and followed by a new line. Well,
[00:36:42] what happens if we have values in the string? If a records time is zero, the
[00:36:49] time is limited. Otherwise, the key is time in quotes and the time and the value
[00:36:54] is blah. Add source. The message is key is message to modify these attributes
[00:37:01] remove the output blah if a value implements text marshall or the results of text marshall is
[00:37:08] written otherwise the result of sft sprint is written key value pairs are quoted with quote
[00:37:14] if they continue to code
[00:37:15] i hope that it doesn't uh overly escape kanji characters and emoch like the json reflection
[00:37:33] api does that's a horrible thing it makes it makes anything that's written using that
[00:37:38] virtually any json that's written with it virtually unreadable unnecessarily because
[00:37:43] json does not require the escaping so i that's something to look at i definitely want to make
[00:37:50] sure that if we do the key value pair i i kind of want to test that right now i have a feeling like
[00:37:56] if you put an emoji in your logs that it will escape the emoji as ascii text even though it
[00:38:01] shouldn't need it to um yeah if they okay so keys and values are quoted with string conversion quote
[00:38:11] if they contain Unicode space characters,
[00:38:14] non-printing characters,
[00:38:16] or quotes or equal signs of their own?
[00:38:22] Hmm.
[00:38:23] Did it say Unicode space characters?
[00:38:28] Okay, so that answered the first question.
[00:38:31] So, all right, but I want to read this.
[00:38:34] Quote returns a double-quoted go, string literal.
[00:38:40] oh there's the emoji all right good it did not here i'm going to test this right now it's got
[00:38:46] a playground thing so uh give me a second here let's go grab a smiley face
[00:38:54] paste and see what happens oh good good good good good good good good deal good deal
[00:39:06] they did not unnecessarily
[00:39:08] we should probably try a conjugary character
[00:39:09] well, I'm confident that they don't do that
[00:39:12] that makes me very happy
[00:39:13] alright, so that's good to know
[00:39:16] back to where we were
[00:39:19] Slog, okay, text handler, got it
[00:39:26] JSON handler
[00:39:28] we'll do JSON
[00:39:29] now, which JSON handler is it using
[00:39:32] is the question, is it using the same one
[00:39:34] reflection that automatically escapes less than and greater than because they're unsafe which is
[00:39:39] absolute bs it's one of the biggest warts in all of go the the escaping of angle brackets in json
[00:39:47] marshalling in the reflection api because it's dangerous which is complete bs because it's only
[00:39:53] dangerous if it's being rendered to a web page which it's not nine times out of ten for and that
[00:39:59] also forces json to escape every single non-ascii character it's one of the worst forts in the entire
[00:40:06] language uh you can always transfer no you can't why does it matter because when you're looking at
[00:40:13] logs as a human being and you're not using some application to dump the logs and filter them for
[00:40:18] you and and show you what it is like for example when you're writing json output right to a file
[00:40:25] i don't want my json output to have a bunch of escaped kanji characters and if i'm chinese i
[00:40:29] can't read it it was i'm serious it's like one of the biggest mistakes ever done in the go language
[00:40:36] and it just it's very short-sighted it's one of the reasons that people don't like using json
[00:40:41] reflection um because it's so broken i people read there's a million versions of of the json
[00:40:47] and marshall or that that take its place because of that so this is um so the question is whether
[00:40:54] s log uses what kind of uh json does it use is it going to uh do this stupid escaping of angle
[00:41:02] brackets on necessarily in emote characters and kanji characters or is it going to do the real
[00:41:06] thing uh this is both text handler just can be configured with handler options
[00:41:10] uh these are options for setting a minimum level uh with the cause yeah the the people people who
[00:41:19] say oh it doesn't matter we should be able to escape everything okay why don't you just escape
[00:41:23] all the ascii text too then why don't we just write a bunch of you know hexadecimal because
[00:41:28] we want data in a persistable format that's readable by humans that's the whole point of
[00:41:31] json that's the whole point so why would you overly escape something that's not required
[00:41:36] by the specification some attributes are common to many log calls for example you may wish to
[00:41:42] to include a URL to trace identifier.
[00:41:44] Huh.
[00:41:48] The arguments to with
[00:41:52] are the same
[00:41:53] Kibai arguments.
[00:41:55] Results is a new logger
[00:41:58] with the same
[00:41:58] handler as the original.
[00:42:01] Now this is the use of
[00:42:03] pseudo-functional arguments
[00:42:05] that I'm kind of okay with.
[00:42:12] i mean that yeah anyway levels levels is integer it's a number uh it jumps by four apparently
[00:42:19] so you have like three levels in between for free if you want to uh s log new json handler
[00:42:26] handler options level program level you see this is this i find this completely here's somebody
[00:42:34] using here's somebody passing handler options using non-functional arguments right
[00:42:42] and people don't like that because they think it's too verbose but that is persistable
[00:42:49] that could be that could be persisted to a file and then you just pull it in and then you just
[00:42:53] pass it um i mean i find this interesting because there's also functional arguments
[00:43:00] elsewhere in this log thing so if they mix the two i don't know about that but i haven't seen
[00:43:06] it so far program level set now the program can be blah actually this can be this is at the s log
[00:43:13] source code is going to be a very interesting one to study because it is doing a lot of things that
[00:43:19] people who write apis programmatic apis not web apis uh might want to do it it's it's going to be
[00:43:26] a good example of when to pass a context how to avoid using context it's going to be a good
[00:43:31] example of passing you know variadic functions uh functions i'm sorry variadic uh function
[00:43:37] signatures that can include multiple values whether you pass it as an options argument which
[00:43:42] is typical or you do functional arguments whatever i i think it's going to be a very fun people ask
[00:43:47] me all the time how should i learn go and i'm going to add reading the s log source code to the
[00:43:53] list of tasks to do to learn go because the way that they have implemented this api uh i can already
[00:44:00] tell right now, they've used a lot of the common idioms in Go that are not covered by books.
[00:44:05] And so, you know, that's the kind of thing you would want to read if you want to be a good Go
[00:44:10] programmer. Now the program could change it. And the fact that they made the right design decisions
[00:44:15] when it came to simplicity just really warms my heart. So I'm looking forward to reading the
[00:44:20] source code. Now the program can change its logging level with a single statement.
[00:44:25] debug level okay groups what attributes can be collected into groups damn
[00:44:32] they didn't even they didn't just add key value pairs they had key value pairs in groups
[00:44:40] wow a group has a name that is qualified as a qualification depends on blah
[00:44:45] h group h group to create a use group to create a group um
[00:44:55] from the name. How does it get rendered when they do that though? Text handle would display
[00:44:59] this group as blah. Huh. JSON handle would display it as, oh, wow. Wow. Okay. So, wow.
[00:45:13] That just blew my mind. So they, not only do they allow key value pairs, but they allow groups of
[00:45:24] key value pairs. And if you pass them to the built-in text handler, it prefixes them with
[00:45:30] dotted notation. So request.method equals get, request.url equals url. But in JSON, it makes a
[00:45:39] struct. It makes a JSON object to be very precise with my language selection. I hate that the word
[00:45:46] object applies there, but that is what that is called. That is an object, a JSON object.
[00:45:53] Otherwise known as the key value pairs, you know, combination, hash, whatever, map, whatever.
[00:45:58] Use logger with group to qualify logger's output group name.
[00:46:01] Use logger with group to qualify all the logger's output with a group name.
[00:46:07] Oh, my God.
[00:46:08] You can take a logger.
[00:46:09] You can have one of your loggers and you can qualify.
[00:46:13] Oh, my gosh.
[00:46:14] This means people can have multiple loggers.
[00:46:16] Can they combine loggers?
[00:46:18] Calling with group on a logger results in a new logger with the same handle as the original,
[00:46:22] it with all its attributes in that group. Wow. This cannot prevent duplicate attribute keys for
[00:46:33] large systems. That is brilliant. That means if you have multiple loggers, especially if you can
[00:46:41] load up the handler up front, you could actually have multiple loggers and then say, hey, I want to
[00:46:44] add a logger for a particular key value subset. That is so snake and cool. Passy system, subsystem.
[00:46:52] When parsed log input, blah, parser.
[00:46:55] Its keys will be parsed with parser.
[00:46:59] So even its common key ID will be distinct.
[00:47:02] Context.
[00:47:03] Oh, God.
[00:47:04] Here we go.
[00:47:05] I hate context.
[00:47:06] I'm just going to tell you.
[00:47:07] Some handlers may wish to include information from the context.context.
[00:47:14] Horrible stuttering name, which I made a key.
[00:47:17] I made a request that they not stutter there and do context.c or something like they did.
[00:47:22] testing dot t and dot b and all that they decided not to because reasons uh one example of such
[00:47:29] information is the identifier for the current span when tracing is enabled uh the logger dot log and
[00:47:37] logger dot log attributes methods take a context as the first argument i will never ever use this
[00:47:45] uh as do their corresponding time this is one of those cases where they they relented and they said
[00:47:52] okay i tell you what we'll all you context lovers out there we'll give you something we'll throw you
[00:47:56] a bone i'm not using that ever uh as do their corresponding top level functions although the
[00:48:03] convenience methods on logger info and so on and the corresponding top level functions do not take
[00:48:07] a context the alternatives ending in context do oh god are you kidding me why would you add a
[00:48:15] context to a log tool there's no unraveling here there's no disabling there's no turning off you
[00:48:22] know go routines like taking up memory and all that crap there's no need for a context at all
[00:48:28] why are they using context here a context is not a map on steroids and if you're using it for that
[00:48:36] you are a bad person tracing tracing one such example information is the
[00:48:48] identifier for the current span when tracing is enabled
[00:48:51] information i don't understand that
[00:49:02] Session IDs, hmm, you might got me on that one, but let me think about that one for a second.
[00:49:08] I cannot for the life of me think of a real-world scenario that would need that.
[00:49:17] I'm sure there's one that exists.
[00:49:19] I'm sure there's one that exists.
[00:49:22] I just don't, I can't think of one that could not be gotten around in a much more simple way.
[00:49:29] You want to log your trace and span IDs with every log message.
[00:49:33] Why can't you already do that?
[00:49:38] You can do that without it.
[00:49:41] You don't need a context for that.
[00:49:42] You don't, why does it, why, tell me why a context lets you do tracing outside
[00:49:56] of what would already be doable
[00:49:59] by overriding the handler in the logger.
[00:50:01] Where would you get them from?
[00:50:06] You would just set them as handler parameters and keys
[00:50:08] and all the other methods.
[00:50:09] Some handlers, some log handlers, okay,
[00:50:13] some may wish to include information
[00:50:16] from that is available at the call site.
[00:50:18] Oh, wait, wait, wait.
[00:50:21] I think I just got one.
[00:50:22] I think I got one.
[00:50:23] I got an idea.
[00:50:25] I think I got one.
[00:50:26] So, okay, I can think, okay, I understand now.
[00:50:32] I think I understand.
[00:50:32] So what they're saying is that the log package itself
[00:50:38] doesn't need a context in order to short circuit
[00:50:42] or do any of those things that they do, right?
[00:50:44] What they're saying is that there's something
[00:50:47] in the context that you want to log.
[00:50:51] And that is a very real scenario.
[00:50:53] Okay, I think I got it.
[00:50:55] I think I think I got it what they're saying because they're not saying we're giving you the
[00:51:01] ability to to disable logging or whatever using context we're saying that the stuff that you want
[00:51:08] to log that does that middleware for example all the middleware that uses context you know
[00:51:13] that stuff that's going to pass data through context context and use it for for you know
[00:51:19] all the reasons that you actually use context for that stuff is going to contain data that
[00:51:25] might need to be logged and so we're going to allow you to pass the context to this rather
[00:51:34] than having to massage the context somehow into a you know another key value pair combination which
[00:51:43] would slow everything way, way, way, way, way down. I mean, if they, I see now, I completely
[00:51:50] support this. Okay. It took me some time to get to come to this moment, but it is a CoreLang
[00:51:58] API. But in this case, it's not necessary for logging. It's necessary for passing data efficiently
[00:52:06] from software that uses context context, because it's so standardized now and being able to
[00:52:12] efficiently pass that same data, which is already in memory and allow the logger to get to have
[00:52:19] visibility into that. So that's where tracing comes in. So the tracing, it's not that you're
[00:52:24] tracing new log entries. It's that you're tracing data that has already been set in memory in a
[00:52:31] context and you want to capture that. Okay. I got it. I got it. That makes sense.
[00:52:40] You can have logging without it and that's why it's an extra. Yeah. So if your middleware
[00:52:44] uses context context, and almost all of it does these days, then you could, if you wanted to log
[00:52:52] the data from that context, a lot of times you might not want to, right? But if you wanted to
[00:52:57] log the data from the context, and if somebody's passing valuable data in their context as a key
[00:53:01] value pair, instead of using context for what they're for, by the way, let me remind everybody
[00:53:05] that the context dot context site itself says that it is an anti-pattern to pass data in a context
[00:53:13] okay people do it all the time they do it all the time they use context as as as a lame map
[00:53:23] when they should have set up some other way to transfer data and they they keep filling context
[00:53:28] up with data and they use it as like a pseudo mini database inside it's like one of the worst
[00:53:34] things that's ever happened to the language it's been so abused and and i hate it i absolutely hate
[00:53:42] it people oh hey look i got a map that goes through all of my applications awesome i'm just
[00:53:46] gonna keep it's like my little miniature redis inside of my app and so they they keep they keep
[00:53:52] putting they keep putting more and more data into the context oh yeah let's just let's just keep
[00:53:59] making this context bigger and bigger by the way every time they have to do that they have to
[00:54:02] to redefine it because it's ephemeral or whatever immutable so they have to make a new one and
[00:54:08] it's global state exactly it's global state all over again oh yeah when it's not use globals let's
[00:54:13] just stuff everything in context it happens all the time and if you're doing that you're a bad
[00:54:18] person stop it dude i'm telling you coders will get away with what they can and they will i you
[00:54:29] what i'm going to start making a wall of shame where of all the times people use the context
[00:54:34] as a mini redis instead of actually figuring out a way to pass the data in any of another
[00:54:39] dozen other ways that would have been more efficient and because of this because people
[00:54:45] do that then the log team had to say you know what we got to let people look at their context
[00:54:50] are not going to be able to access their Redis database
[00:54:52] to get their traceability.
[00:54:53] So, you know, let's use actual memory
[00:55:02] to pass our useless data
[00:55:04] that most of the stuff does not need to know about.
[00:55:06] It is recommended to pass a context to an output method
[00:55:09] if one is available.
[00:55:10] Okay, attributes and values.
[00:55:12] Okay, I'm moving on now.
[00:55:13] An attribute is a key value pair.
[00:55:16] Oh, I was afraid of this.
[00:55:20] So, this means they're doing type switching, which kind of scares me, actually.
[00:55:25] Why are they doing type?
[00:55:28] Please don't do type switching.
[00:55:29] They are.
[00:55:30] They're doing type switching, aren't they?
[00:55:32] Yeah.
[00:55:35] Oh, my God.
[00:55:36] Please, why did you do this?
[00:55:37] They added functional parameters as well as this.
[00:55:42] That means that there's some kind of type switch they put in there.
[00:55:48] For every single call to S-Log, we have to go through a type switch.
[00:55:51] That was a bad idea.
[00:55:53] That is a bad idea.
[00:55:55] This is going to impact performance on every single thing that uses it
[00:56:00] just for a stupid-ass type switch.
[00:56:02] It's completely unnecessary.
[00:56:03] Oh, my God.
[00:56:05] Do they use a generic?
[00:56:08] Do they use generics?
[00:56:09] Maybe they use generics.
[00:56:11] Maybe I'm jumping the gun here.
[00:56:12] If they use generics, we're good.
[00:56:15] I don't think they did.
[00:56:16] I think they did a type switch.
[00:56:18] I think they did a type switch.
[00:56:21] Yep.
[00:56:24] Yeah.
[00:56:29] That's, if they didn't use a generic here,
[00:56:34] the only reason to use a functional argument is come some stupid engineer
[00:56:38] told you that you should do that because it's the right way,
[00:56:40] because somebody is going to forget to put an extra, an extra parameter here.
[00:56:44] Totally stupid.
[00:56:48] i will never use this this is totally stupid and that blog that recommends we do it don't read it
[00:56:52] dude if you use functional parameters and you're on my team i will quit and go work someplace else
[00:56:57] they are so horrible i hate them they're not persistent they're unnecessary they don't belong
[00:57:06] in go at all they belong in haskell and erlang and lisp
[00:57:11] okay fine i know it's a and kennedy keeps pushing these on everybody every time he goes to do
[00:57:20] enterprise training he keeps saying hey that's the way you're supposed to do them they're the
[00:57:23] best way and i'm like no they're not they suck okay um they use a config map like kubernetes
[00:57:31] thank god um this thank god kubernetes chose to do that there's a lot of mistakes they made
[00:57:37] kubernetes but that is not one of them can you imagine trying to take all those kubernetes objects
[00:57:44] and turn any portion of those into functional parameters
[00:57:50] i don't even want to think about it not to mention it's unnecessary indirection because
[00:57:58] now we have to call a function just to get the value totally stupid i mean it's really stupid
[00:58:05] to do that it's really stupid why do we have to call a function to get data that's already stored
[00:58:15] in memory i don't want an extra indirection to call a function just because you're too
[00:58:21] lame to pass a config map it's totally stupid completely stupid
[00:58:28] it's just whatever all right so um apparently they support it
[00:58:34] there are convenience constructors for such as int string and bool blah blah blah blah blah
[00:58:40] i mean maybe because they want you to be able to set up your own and then you can do type then you
[00:58:53] And you can ensure that the type is what you want in the function.
[00:58:58] But if you do that, oh my god, you slow everything down so much.
[00:59:01] The value part of an attribute is called a value.
[00:59:03] Like in any, a value can hold a go.
[00:59:08] It's not an any.
[00:59:08] Don't be mistaken.
[00:59:09] A value can hold any go value.
[00:59:12] For the most efficient log output, use log or log attributes.
[00:59:22] It is similar to logger.log, but accepts only attributes,
[00:59:25] not alternative key values, not alternating key value pairs.
[00:59:28] I see what they're saying there.
[00:59:37] God, I hate remitting this.
[00:59:39] I am duty bound to admit that they're right on that.
[00:59:43] The functional indirection is still going to be less than it's going to be
[00:59:48] to allocate this key value pair to some other thing and then save that.
[00:59:52] yeah you know why because they can return the value they can return the value and do
[00:59:58] the parsing on its own already yep i don't like it but that's more efficient
[01:00:04] yeah i don't know about the grouping but yeah
[01:00:10] yeah i i don't like that this is true it is similar to logger but but it allows like the
[01:00:18] the reason for this is because the simpler thing to read the key value combos like that
[01:00:22] those are not going to be as efficient because they they do have to be allocated they have to be
[01:00:27] they get passed in they get there they're they're not already in the form of the type that's going
[01:00:33] to be saved out someplace else right as an any i'm guessing and so they have to there's internally
[01:00:39] we gotta look at the code here but i bet you the code here has to create an any or whatever and do
[01:00:45] that allocation and over here these functions return that thing already they already return
[01:00:51] that type that's why people argue for doing this people argue for doing this too because it also
[01:00:54] does type checking right why would you have an a b c d nobody would ever do that that's
[01:01:04] That's a ridiculous example.
[01:01:05] Yeah.
[01:01:06] Yeah.
[01:01:11] Yeah, it's not passing the function index sheet later.
[01:01:17] It already is the function, right?
[01:01:19] Yeah.
[01:01:20] Yep, you're right.
[01:01:22] Yeah, that's why it's more efficient.
[01:01:26] Yeah, I don't like admitting it.
[01:01:28] I'm going to have to admit something about functional arguments.
[01:01:31] They're faster.
[01:01:32] Because this is going to be.
[01:01:35] I mean, it depends on what here is here.
[01:01:40] It's still going to be runtime evaluation.
[01:01:41] It's just going to be earlier runtime evaluation.
[01:01:45] It's not going to, it's not going to, the function is not going to be,
[01:01:48] it's going to be evaluated before the function call.
[01:01:49] And the returning value is going to have a type.
[01:01:54] That's the important part is the returning value is going to have a type.
[01:01:57] But how is that different than that?
[01:01:59] We need to look at the code there.
[01:02:02] yeah we need to look at the code there i do like that they supported this simpler one
[01:02:06] but because this is a logging engine i'm just going to tell you i'm going to you know you can
[01:02:12] yell at me for flip-flopping all you want but because this is a logging engine the biggest
[01:02:20] fear i have with logging i have been around the block long enough to see log libraries slow
[01:02:26] everything down and my biggest fear with s log is that people are going to put a lot of extra
[01:02:35] logging code in their source code they probably will and and that is going to at least you know
[01:02:43] 20 i wonder how much i'm 10 to 20 hit performance just to enable logging because all you're going
[01:02:50] to be doing i mean anybody who's done any operations at all once you turn you know i
[01:02:55] know nobody even turns linux auditing unix auditing on anymore because it slows the whole system down
[01:02:59] you just turn sar on which is an an old technology but turn sar on and it slows your old system down
[01:03:04] you have to decide whether the performance data that you're looking at is being impacted by the
[01:03:08] performance tool so one of the dangers of s log and this is one of the reasons that i'm i'm
[01:03:14] evaluating my position on on on functional uh arguments because when you start adding you're
[01:03:22] you're already going to be adding anywhere from two to 10% impact on your
[01:03:27] performance. Most of it's going to be IO bound.
[01:03:29] And there's a million other things that it's not going to be really high CPU.
[01:03:32] But I mean, the services that we're talking about right here, they're,
[01:03:36] they're already dealing with, with that in, you know,
[01:03:39] but with concurrency and stuff.
[01:03:40] So they're probably not going to be impacted performance wise.
[01:03:43] But my point is that when you're looking at something that's going to already
[01:03:48] add a tremendous amount of overhead to your entire code base,
[01:03:51] because of all the functional if statements,
[01:03:54] you know, like, hey, what's your logging level?
[01:03:56] Is it info?
[01:03:56] If it is info, then log this.
[01:03:59] If it's not info, then don't log it.
[01:04:00] I mean, you know, the great thing about it,
[01:04:03] it's a standard print that you can just comment out
[01:04:05] if you don't need it,
[01:04:06] is that it's not, it doesn't delay your code at all.
[01:04:10] So if using these key value easy to read pairs here
[01:04:14] is simpler for beginners,
[01:04:15] I mean, that's fine.
[01:04:19] But if you're dealing with a super large production code base that has literally thousands of lines of S log in there, then I have to admit, I would be pushing for functional arguments just for the performance gain.
[01:04:33] Noisy logs, I know.
[01:04:37] Well, this should address the noisy logs problem because you can turn the logs up or down.
[01:04:42] Wet slug.
[01:04:43] Yeah.
[01:04:45] So I think that that's going to be the thing.
[01:04:50] Unfortunately, that means, I mean, let's say you have a 10,000 line code base
[01:04:54] and, you know, you add logging every, you know, 100th line or so.
[01:05:00] So, you know, you're going to have a lot of lines.
[01:05:02] You know, you're going to have a lot of log lines.
[01:05:05] And every one of those log line calls is going to at least do an if statement
[01:05:12] to see whether you're at the right log level.
[01:05:15] I wonder if log levels are hard-coded
[01:05:20] at the beginning.
[01:05:20] They can't be.
[01:05:22] There's no way they can't be.
[01:05:23] No.
[01:05:25] They've got to make it
[01:05:26] so it's a runtime dynamic thing.
[01:05:28] I'm wondering if there's some way
[01:05:32] they could have combined it
[01:05:32] with generics in some way
[01:05:33] so that you could have had
[01:05:34] the log level hard-coded
[01:05:35] into your...
[01:05:37] That wouldn't make any sense, though.
[01:05:39] That would make sense for developers,
[01:05:41] but it wouldn't make any sense
[01:05:42] for end users.
[01:05:45] And users want to change, they want to take a single binary and they want to change the
[01:05:48] configuration file and have the logging go up. And that means it's all runtime, which means
[01:05:52] they're going to take, you're going to take that runtime performance hit just to do all the if
[01:05:56] statements. And there's going to be a lot, there's going to be a lot effective if statements that
[01:06:03] are going to be like, what's my log level? Should I be logging or not? That, that cannot be done
[01:06:07] efficiently. If you're adding that level of logging to your application, you need to be really
[01:06:12] careful that your application is already bound by IO or some other thing that's keeping your
[01:06:18] your application slow you know slower than the logging would make it there's absolutely no way
[01:06:26] you would add this kind of logging to anything that has a performance demand but this is not who
[01:06:31] this package is for this package is for microservices that are already waiting on IO all day
[01:06:38] everyday and persistence and even protobuf you know they're waiting around these applications
[01:06:43] are waiting around for other things so adding a little bit of logging overhead is not going to
[01:06:48] affect them and by the way if if they were to be affected by that they could just spin off another
[01:06:53] child and then you know another go routine or another whatever however whatever your whatever
[01:06:59] your middleware is uh here here's three binaries with three log levels hard set yeah
[01:07:08] yeah do you like do you like the three binaries i like that idea what slugs i can't believe you
[01:07:15] actually like that when i when i suggest things like that people think i lost my mind
[01:07:19] i've never found logging to be a bottleneck because you're dealing with kubernetes that's
[01:07:29] what i'm trying to tell you i'm neutral is more trolling yeah i look it's this i'm going to
[01:07:37] openly admit this is from me being an old timer back in the old days that kind of performance it
[01:07:43] was not acceptable but we're talking about 2023 we're talking about statically linking for the
[01:07:49] hell of it we're talking about uh dropping uh null terminated strings by the way in 2023 if you're
[01:07:56] using no terminated strings it's probably because your code base uses that nobody uses that anymore
[01:08:02] they use they use structs that tell how long the string is so and and that's a huge huge waste uh
[01:08:12] to somebody you know from old school so so i'm still fighting against some of that you're right
[01:08:16] there's no way that would ever slow anything down the the value add of of dynamically set uh log
[01:08:23] leveling uh is is is worth it and and to that end uh no not not in go see yeah i just saw a guy
[01:08:36] talking about that the other day and i was like oh my god a little level c programmer regular he's
[01:08:41] like an educator he's like he's worked with a bunch of c code bases yeah nobody nobody uses
[01:08:46] no terminated strings in modern c anymore i mean they do but not usually it's like that's an that's
[01:08:51] an old school thing people people make complaints about it that that really kind of took me off guard
[01:08:56] i was like the whole null term into the string and c is finally dead oh my god the only reason they
[01:09:01] did it was memory so anyway uh because storing an extra number an entire number just for the length
[01:09:09] of the string is really considered wasteful in old school terms that's a lot of wasted bits right
[01:09:15] but not not in modern go i mean a modern c um babe's the same as s log info so based on that
[01:09:23] i'm going to revise my position on functional over easy to read because if we truly don't
[01:09:32] care about performance then we care about code simplicity and you know i guess i'm kind of
[01:09:42] i'm kind of on the fence with this if you want to do this fine um
[01:09:48] i can't think my whole argument for persistable configuration arguments
[01:09:55] kind of falls on its face here because there's no way you would ever be
[01:09:59] reading the information getting written to a log from a single configuration file so
[01:10:04] persistence is not relevant so in this particular case i'm going to backpedal on this a little bit
[01:10:10] I'm going to say functional arguments are fine.
[01:10:12] I still think they're a pain in the ass and they're hard to read.
[01:10:14] But I could be convinced to use that because they are slightly more performant.
[01:10:19] They're not that much harder to read.
[01:10:22] They do allow you to define your own types.
[01:10:25] They give you type checking at compile time, which this does not.
[01:10:29] That will only do it at runtime.
[01:10:32] This will do it at compile time.
[01:10:34] And stuff.
[01:10:40] so this lets you be lazy i think this one does let you be lazy but i don't know i think this
[01:10:49] mean i think i think what you mean is simple and clear uh this is no it depends on your type too
[01:10:58] anyway there's convenience constructor uh but but but the argument for persistible
[01:11:04] configuration maps is completely irrelevant in this case because you would never have i would
[01:11:10] never be persistable of any kind.
[01:11:12] You'd never have that.
[01:11:13] Other things may be so.
[01:11:15] A value part of
[01:11:17] let's see. A value part
[01:11:22] of an attribute is a type called value, blah, blah, blah.
[01:11:24] Most sufficient
[01:11:26] log output to use log attributes.
[01:11:27] All right.
[01:11:30] It's similar to logger, but accepts only attributes.
[01:11:34] Oh.
[01:11:36] Oh, so they did do that.
[01:11:38] Look at that. They did. They got rid
[01:11:40] they got rid of the type check yeah okay this allows to this allows it to avoid allocation huh
[01:11:49] this is going to be very interesting because huge code bases are going to have to implement
[01:11:57] one or the other they're not going to be able to do both i don't think they can combine loggers in
[01:12:03] the same application this is this is going to be interesting because this means that projects are
[01:12:10] going to have to pick which logger to use up front the whole benefit the whole value add of s log is
[01:12:18] that there's one logger to rule them all and now they're telling us that there's actually two loggers
[01:12:23] in the one logger to rule them all and that projects are going to implement one or the other
[01:12:28] and they're going to pick sides yeah
[01:12:36] i mean is it is it true am i wrong saying that a project is likely going to want to pick one logger
[01:12:47] for the whole project and that project is probably going to have
[01:12:53] dependencies on other projects that use a different logger
[01:12:58] same interface oh god i hope so
[01:13:03] that's a good question
[01:13:10] what what is the interface that's a good question
[01:13:17] oh my god log attributes does take a context
[01:13:22] They decided that's going to win.
[01:13:24] I hate to say it.
[01:13:25] Wait, log takes context, too?
[01:13:27] Args any.
[01:13:40] Yeah, okay.
[01:13:40] They have the same interface.
[01:13:41] Yeah.
[01:13:41] They do.
[01:13:44] Log attributes.
[01:13:52] Yeah, yeah, okay, I see.
[01:14:04] That's the implementation of the interface.
[01:14:05] But it really isn't
[01:14:10] because it's got a different function name.
[01:14:11] It has the same signature,
[01:14:14] but it's a different function name.
[01:14:15] I'm confused.
[01:14:22] I don't feel...
[01:14:27] We can't...
[01:14:28] No.
[01:14:28] The delegation to the logger is...
[01:14:37] I wonder if it's a function type.
[01:14:48] I wonder if they have a function type in there, you know?
[01:14:52] there are convenient
[01:15:00] constructors for actually
[01:15:01] blah blah blah
[01:15:02] function any
[01:15:13] oh wow they got a lot of them
[01:15:18] they got floats and everything
[01:15:19] okay yeah it has the same function signature but it's not the same interface so what i'm thinking
[01:15:27] is internally i'm guessing but i i don't know i'm just looking here i'm thinking that i hate i hate
[01:15:38] functional arguments i just do i i still hate them it doesn't matter they are more efficient though
[01:15:44] okay
[01:15:45] it's like default.fo
[01:15:54] wrapping output methods
[01:16:01] what the hell
[01:16:02] the logger function
[01:16:05] uses reflection
[01:16:06] to find the file name
[01:16:08] the line number
[01:16:09] of the logger
[01:16:09] with the application
[01:16:10] are you fucking kidding me
[01:16:11] they're adding reflection
[01:16:14] to oh damn that's that's that's how kubernetes gets the you know in the kubernetes log output
[01:16:23] you get the something.go line and you can go look at the source code i always tell people
[01:16:27] if you want to get into kubernetes develop uh kubernetes operations and and cloud native you
[01:16:32] need to learn go just so you can read the source code of the errors and you can go right to the
[01:16:37] source code of the application and see what that error that was reported because it will tell you
[01:16:41] what file and on what line number
[01:16:43] and as long as you have that right version
[01:16:45] you can go actually read exactly what's going on in the code
[01:16:47] if you want to know what your application is doing
[01:16:49] because it's not documented
[01:16:49] and there's a lot of stuff in cloud native
[01:16:53] that is not documented
[01:16:54] so learn go
[01:16:57] the logger function is using reflection
[01:16:59] the fact that the logger is using reflection
[01:17:01] I mean
[01:17:05] this is when the old guy in me is like
[01:17:07] why
[01:17:08] does the value of having the exact line
[01:17:11] the problem occurred on in the log
[01:17:13] outweigh
[01:17:14] this can't produce
[01:17:17] incorrect source information for functions that wrap
[01:17:19] slog. No kidding.
[01:17:20] For instance, if you define this function in
[01:17:23] my log, yeah.
[01:17:24] Yep.
[01:17:26] Yep, yep, yep. Why would you do that? That's totally stupid.
[01:17:29] Then slog will report the source
[01:17:31] code in my log, not mingo.
[01:17:32] A correct
[01:17:36] implication will be to obtain
[01:17:37] the source code and pass it a new record.
[01:17:40] The info function for the package level
[01:17:41] is called wrapping, demonstrates how it is.
[01:17:43] Trash will be high.
[01:17:45] I think that's only if you add source.
[01:17:50] Oh, it's a handler option.
[01:17:54] You can leave it off.
[01:17:54] Oh, thank God, LBG.
[01:17:56] They're going to immediately do the wrap thing.
[01:18:01] Wet slugs.
[01:18:06] Sometimes the handler will need to modify
[01:18:09] a record before passing it to another handler.
[01:18:11] A record contains a mixture of some
[01:18:13] public fields.
[01:18:14] Okay, so two things came out of that.
[01:18:17] One, you don't have to have...
[01:18:20] You have to do add source.
[01:18:21] Thank you for that. Constant source of
[01:18:23] good data on my stream.
[01:18:24] This means that modifying a simple
[01:18:27] copy of a record
[01:18:30] to add attributes
[01:18:32] may have unexpected effects on the original.
[01:18:33] Before modifying
[01:18:35] a record used clone.
[01:18:39] Clone's a 1.21 thing.
[01:18:41] Yeah.
[01:18:42] Map.clone.
[01:18:44] Do they have...
[01:18:45] Yeah.
[01:18:48] See here?
[01:18:49] This here?
[01:18:50] They're using the new
[01:18:53] supported
[01:18:55] documentation
[01:18:58] for GoLink,
[01:18:59] and the Go documentation site
[01:19:01] doesn't support it yet.
[01:19:02] This is a link.
[01:19:04] This is a link to the clone.
[01:19:05] Mm-hmm.
[01:19:09] and it's not seeing it
[01:19:11] because they don't support the most reads.
[01:19:12] It looks like they don't support.
[01:19:13] Case components.
[01:19:17] Oh, hell yeah.
[01:19:19] Having the exact line in the logs,
[01:19:20] that's what I was making the case for that, right?
[01:19:22] I do think that it's useful.
[01:19:25] The question is whether the reflection cost
[01:19:29] to performance is worth it.
[01:19:30] And again, when we're talking about cloud native
[01:19:33] and everything's IO bound
[01:19:34] and a microservices architecture
[01:19:35] and you got lots of pods,
[01:19:37] I think that it's worth it.
[01:19:39] I think everyone cites the number one negative
[01:19:43] of cloud native is not knowing what's going on.
[01:19:45] And I think knowing the exact line number
[01:19:47] in the source code where it's going on
[01:19:49] is worth whatever milliseconds
[01:19:50] of reflection abstraction would be there,
[01:19:52] which is a lot, right?
[01:19:54] I mean, if you, depending on what log level you're at.
[01:19:56] Now, the flip side of this,
[01:20:00] with having the different,
[01:20:02] now that we have log levels, right?
[01:20:07] we have a couple of scenarios that we can now support we couldn't before.
[01:20:13] For example, let's say that your application is misbehaving
[01:20:19] and you have to go to the logs, but you're not getting the logs you want.
[01:20:23] So you could, you know, go in and do kubectl edit or whatever
[01:20:32] on a config map for that application.
[01:20:35] You could change the robocity of the log level.
[01:20:37] You could turn up log leveling
[01:20:40] and make sure that propagates to your deployment.
[01:20:43] And then you could then see a higher amount of logs temporarily
[01:20:48] because the application, even though it would restart the pods,
[01:20:50] actually, no, it wouldn't have to restart the pods there.
[01:20:52] It could just check your phone home for a config map,
[01:20:54] whenever, however it does that.
[01:20:55] And then it could actually increase the amount of logging.
[01:20:58] And you could, and then all of that reflection hit
[01:21:01] to get the line of code that that comes on
[01:21:05] hypothetically i don't know but hypothetically that would only be that that runtime cost would
[01:21:11] only be incurred when you turn the log leveling up if you turn the log level if you left the log
[01:21:15] leveling really low then all that reflection overhead would not hit i'm guessing i'm guessing
[01:21:23] a lot of that a lot of that reflection overhead would not hit you i don't know this is where i
[01:21:27] want to look at the source code because if the source code does not call a reflection api to
[01:21:32] find out i mean i think a reflection api has to be done like someplace after variable
[01:21:38] initialization at runtime right we might not be able to escape the reflection stuff the reflection
[01:21:45] stuff is probably happening it's probably happening at startup time and not runtime i don't know
[01:21:52] either way if the reflection stuff is happening at startup time that means you get the cost once
[01:21:57] when the app starts so that knows what line level that particular log line is on or um which is fine
[01:22:03] right because that's that's like a one-time hit that's nothing or but if it but if it has to do
[01:22:07] reflection for every log query which come to think it would probably be stupid um because you don't
[01:22:15] need to re-reflect every time dynamic log of in your node.js microservice if you set it run time
[01:22:22] Yeah, now that I talk through it,
[01:22:28] it would be really stupid to have runtime reflection.
[01:22:32] I mean log time.
[01:22:36] Let's call it log time.
[01:22:37] Log time reflection.
[01:22:38] Log time reflection.
[01:22:39] So the call to the function to do the logging
[01:22:41] does a reflection.
[01:22:42] That's totally stupid.
[01:22:43] Nobody would do that.
[01:22:44] So I didn't think through.
[01:22:46] I didn't think it through.
[01:22:47] When they say reflection,
[01:22:49] they're probably there's like a one-time hit for startup to do the reflection to see where
[01:22:54] everything is they probably are populating some sort of table that shows where all that data is
[01:23:00] compile time or startup in it reflection is not a compile time thing i i'm pretty sure i could be
[01:23:09] wrong i don't know i i from the json stuff from the json stuff i've been i know that that hit does
[01:23:17] come uh at runtime but it's only it's only one time at runtime i i don't understand reflection
[01:23:23] enough to know if you don't know what reflection is reflection is inspecting the your code base
[01:23:29] in order so that your application has its own symbols of where the things are um and because
[01:23:36] that code is not going to change at runtime i would yeah now that i think through it reflection
[01:23:40] has got to be a one-time hit it started the application and that's nothing that's that's
[01:23:45] like so minimal you would definitely want that in fact now that i've thought through it i the first
[01:23:50] thing i would do in my s log is activate is activate add source to all my logger because i
[01:23:56] would i would want the line number hell yeah i would want the line number it would if it's a
[01:24:02] one-time hit for reflection to start up with the application then hell that's totally worth it to
[01:24:06] me totally worth it at this point i was kind of skeptical about that before but talking through
[01:24:11] i'm pretty sure i would want that no matter what um yeah so i mean that really depends on
[01:24:20] me getting a better handle on how reflection works but just just by understanding how the
[01:24:26] application works in general it would make no sense for reflection to hit uh anytime outside of
[01:24:33] you know when you run a program with reflection when you're including the reflection library
[01:24:38] the reflection library it's got to
[01:24:40] cache all of the
[01:24:42] symbols and stuff from the
[01:24:44] currently running application at the beginning of the run
[01:24:46] because that stuff is not going to
[01:24:48] change
[01:24:48] I mean there's anonymous
[01:24:52] functions and stuff like that but
[01:24:53] dynamically allocated functions
[01:24:56] but
[01:24:56] I mean I've used
[01:25:00] the reflection API before
[01:25:02] actually used it in Bonsai
[01:25:04] for the documentation output
[01:25:05] when you have an error and you want to say that is not the right type
[01:25:11] and you can use reflect for that.
[01:25:12] And that's runtime, though.
[01:25:16] That's runtime because that's a signature parameter coming in.
[01:25:20] It's an any and then it uses reflection on it to see which one it is.
[01:25:23] So that's a runtime thing.
[01:25:24] I mean, that's like a function call time thing, whatever you want to call that.
[01:25:29] So, huh.
[01:25:33] Anyway, either way, it's more useful than it is slow.
[01:25:38] Couldn't they compile on further reflection?
[01:25:41] Yeah.
[01:25:41] Well, that's the thing.
[01:25:43] Okay, so what I know of reflection when I was using it,
[01:25:46] I was using reflection as a way to persist my pagan rat pack rat parser.
[01:25:55] It's go as a pack rat parser syntax.
[01:26:01] And it obviously would take an any in, and I would do type switching reflection in order to sort of a regex kind of way to identify what rules were going to be applied.
[01:26:15] And only for the generation of the code originally, but then anyway, so that was when I ran into reflect would print out the anonymous function signature.
[01:26:29] and i was using it because i wanted to get the type the name of the type i was using the name
[01:26:34] of this type and in the case of a function the name of the function type i was using that as
[01:26:40] an identifier i was using that as a token in my in my my pack right parser which is another topic
[01:26:47] altogether um and that reflection was runtime like not at the beginning of startup time it was
[01:26:56] like runtime and then it would uh but I remember uh types that were functions I had to do some
[01:27:04] magic to get the name of the function and if it was an anonymous function that reflect would give
[01:27:08] funk, you know, paren, paren instead for the name.
[01:27:11] So, yeah.
[01:27:15] Anyway.
[01:27:16] Info.
[01:27:22] Damn, that's like a call.
[01:27:26] That's a struck, what?
[01:27:27] Wait, what?
[01:27:31] Okay, we're reading on.
[01:27:33] The arguments to the call are always evaluated.
[01:27:38] the arguments to log a call are always evaluated
[01:27:43] even if the log event is discarded
[01:27:44] defer computation
[01:27:47] if possible defer computation
[01:27:48] so that it happens only if the value is actually
[01:27:51] logged
[01:27:51] oh shit this is cool
[01:27:55] wow
[01:28:00] that would compute a string
[01:28:04] unnecessarily yes
[01:28:05] the URL string method can be called
[01:28:09] if it gets discarded
[01:28:10] oh right
[01:28:11] so it's calling string on the thing
[01:28:16] and it's interesting
[01:28:16] and it's usually in the marshalling
[01:28:19] string is from the
[01:28:20] string is from the text fmt
[01:28:23] fmt.marshaler
[01:28:26] interface in case you don't know
[01:28:27] it's one of the coolest things about Go actually
[01:28:29] I will frequently
[01:28:31] this is going to actually change the way
[01:28:36] I do things a lot of times
[01:28:37] by default a lot of times I will
[01:28:40] implement the text
[01:28:41] FMT
[01:28:43] marshaller
[01:28:45] as JSON
[01:28:47] because I don't like
[01:28:50] Go's syntax for
[01:28:52] objects when I'm printing them out to debug or whatever
[01:28:54] and
[01:28:55] that could potentially
[01:29:00] become a problem here
[01:29:01] because it would be JSON within a JSON.
[01:29:04] I wonder what it would do on that.
[01:29:07] That's worth looking into.
[01:29:09] I'm glad I read that.
[01:29:10] The URL string method will be called
[01:29:12] even if the logger discards the log event
[01:29:13] instead pass the URL directly.
[01:29:14] So if you just pass the object,
[01:29:16] it'll infer and it'll call string on it
[01:29:18] if this log level actually gets called.
[01:29:21] That would imply to me that reflect is called
[01:29:24] at runtime and not startup time.
[01:29:31] And for the line number, some reflection is runtime.
[01:29:33] Yeah.
[01:29:34] The built-in text handle will call its string method,
[01:29:39] but only if the login event is enabled.
[01:29:41] This means that you have to implement a string method
[01:29:47] for your stuff.
[01:29:49] Almost everything does.
[01:29:50] Avoiding the call to string also preserves
[01:29:53] the structure of the underlying value.
[01:29:55] True.
[01:29:55] For example, JSON handler emits components
[01:29:58] of the parsed URL as a JSON object.
[01:30:01] If you want to avoid eagerly paying the cost of the string call
[01:30:05] without causing the handler to potentially inspect the structure of the value,
[01:30:08] wrap the value in an FNP stringer implementation that hides its Marshall method.
[01:30:11] What?
[01:30:11] That's exactly what I was talking about.
[01:30:16] If you want to avoid eagerly paying the cost of the string call
[01:30:19] without causing the handler to potentially inspect the structure of the value,
[01:30:23] wrap the value in an FNP stringer implementation that hides its Marshall methods.
[01:30:31] and i don't want to get into the order that json marshalling happens
[01:30:39] uh there's like three or four different interface implementations it looks for in order
[01:30:44] um there's text marshler there's there's the string uh function and uh there's another one
[01:30:55] then there's a binary one too you get us use a log value or interface to avoid
[01:31:02] necessary work and displaying log calls say you need to log some expense this is
[01:31:10] really smart compute expensive value arg yeah it's gonna call the function we
[01:31:21] don't want that even this is not as disabled we want to offload we want to
[01:31:25] lazy offload it. Compute expensive value to be called to avoid it. Define a value
[01:31:29] implementing a log valuer. Oh, they just have something that defines
[01:31:33] the interface. Huh. S log any value
[01:31:37] e.arg
[01:31:40] So this computation only
[01:31:45] happens when log valuer hits. Notice they didn't use a
[01:31:48] pointer here because you don't need to. People don't necessarily use
[01:31:53] pointers all the time uh type expensive struct it's also if you don't have a pointer here it
[01:31:59] makes it easier to use interface and that's not because it's lowercase but still type expensive
[01:32:05] struct in arg so basically same way you would make errors except for instead of an error
[01:32:12] method you would do a log value method damn that's cool uh then use the value of the type
[01:32:18] the logs so debug expensive arc yeah i love it this is this is my pegx this is my rat this is
[01:32:26] they're using this i'm i'm very happy they use the same design consideration
[01:32:32] that i did for my pack rat parser they offloaded they offloaded unnecessary expensive computation
[01:32:43] to after evaluation by putting that computation behind a struct
[01:32:48] that's exactly how i do my packrat parser in pegan i love it okay cool um
[01:33:00] because then then you can have all your syntax and evaluation of the types up front
[01:33:05] which is expensive but not nearly as expensive as it would be if everything was getting evaluated at
[01:33:12] the same time now computing it's not exactly the same thing it's similar it's not exactly the same
[01:33:17] now compute expense you know what else i noticed they're using they're using uh compound notation
[01:33:22] vimgo used to flag you as as being a bad person for using for using compound notation
[01:33:28] how many how many of you have had your editor yell at you because you didn't use key value
[01:33:35] pair here and then you got a big ugly warning that says compound uh notation for instantiating
[01:33:42] structs is a bad thing because you don't know what the order is and they might change the order and
[01:33:46] it's an error waiting to happen no no no whoever wrote that warning no because sometimes i just
[01:33:55] want one arg like this and i get this nice happy notation here did an error check it out of here
[01:34:01] yeah some of you have had that happen yeah well i'm here to tell you that the official s log
[01:34:07] uses that very thing and that error would be thrown if you actually followed what they told
[01:34:12] you to do here so my i you know i'm going to end my argument here my argument is that
[01:34:20] that is totally acceptable and in some cases preferable as is here because it makes a simpler
[01:34:26] notation. And I think you should be able to
[01:34:30] freely do that as much as you want. I do it all the time.
[01:34:32] Anyway, now, a compute expressive value will only be called when the
[01:34:38] line is enabled. The built-in handlers acquire a lock before
[01:34:42] calling I audit writer, right? Oh, that's nice.
[01:34:46] Wow.
[01:34:49] They're doing, what kind of lock are they doing? Oh, damn.
[01:34:54] User-defined handlers are responsible for their own locking.
[01:34:56] Of course.
[01:34:57] Huh.
[01:35:01] That wraps this like blogger.
[01:35:07] I don't like a handler handle.
[01:35:14] What can I expect?
[01:35:23] Make the function group S log attribute.
[01:35:25] Source key.
[01:35:32] Yeah, this is cool.
[01:35:37] Logger equals S dot log.
[01:35:40] Sorry, I can't really read this.
[01:35:41] If you're just listening, I'm looking at an example of wrapping in the playground.
[01:35:50] And it's pretty amazing.
[01:35:53] The fact that they offloaded all of the runtime performance hit
[01:36:01] to whether or not that log level is being used
[01:36:06] is pretty worth reading about.
[01:36:08] Because if you get that wrong,
[01:36:10] your loggers are going to be unnecessarily incurring
[01:36:13] a bunch of extra heavy load.
[01:36:15] This is very cool.
[01:36:15] This is a great example.
[01:36:17] Periods after incomplete sentences in the short comments.
[01:36:23] yeah
[01:36:28] I don't know
[01:36:34] I don't know about that but yeah
[01:36:35] so
[01:36:36] value any source equals value
[01:36:40] dot any
[01:36:40] dot
[01:36:43] and I guess they're casting it
[01:36:46] that's weird
[01:36:47] that's unnecessarily complicated
[01:36:50] code but I understand why they're doing it
[01:36:51] I guess it's necessary
[01:36:53] complicated. Remove the directory from the resources
[01:36:57] well then. Yeah, the use of
[01:37:01] periods, remove time, period, yeah. That's always been a controversial
[01:37:05] thing. The style book that I have,
[01:37:08] what is it, Brown? It says
[01:37:13] that even in bulleted points, you should put periods after there when they
[01:37:17] don't make grammatical sense. And I'm like, what?
[01:37:20] so yeah that there i can actually read you
[01:37:22] from this is my writing style guide the greg reference manual
[01:37:28] um there's lots of style guides for writing english uh but yeah i'm pretty sure that's where
[01:37:38] that comes from a lot of people it's it's do you so another one is do you do you capitalize a bullet
[01:37:44] the point, right? What was it? If you're a non-English speaker and you want to do English
[01:37:53] professionally, I think this is the best reference manual for you. It's called the Greg's Reference
[01:37:58] Manual. And this covers, let me read it to you. I know you weren't, you didn't want this, but a lot
[01:38:05] of you are probably not English speakers. A lot of my community are not native English speakers.
[01:38:10] so i'm going to go ahead and read it it says mastering the art of good business writing
[01:38:14] so um so this is not you know there how many how many are there there's like so many different
[01:38:23] style manuals out there for use the english language and greg's is as it says here an
[01:38:29] indispensable guide to style grammar usage and formatting for over 50 years the greg reference
[01:38:33] manual has been recognized as the leader in style manual for anyone seeking to master the on-the-job
[01:38:38] standards of current business writing and i personally i personally find coding comments
[01:38:46] to qualify as business writing whether you're an experienced professional by the way straight ace
[01:38:53] all of my business writing courses in college whether you are an experienced professional or
[01:38:57] someone preparing to enter the business world the greg reference manual is your indispensable guide
[01:39:01] do business writing you weren't sure what book to look for yeah this is this is for business writing
[01:39:09] right now the reason i keep saying that is because they make decisions based on the clarity and ease
[01:39:16] of reading and parsing with your eyes as you're scanning things that would get you denied if you
[01:39:22] were writing a novel and you were going to submit it right and i know that because my ex-wife wrote
[01:39:26] a novel and submitted it, and I had to do a lot of proofing
[01:39:28] on that.
[01:39:28] So, yeah.
[01:39:31] Here's what some people are saying.
[01:39:34] The Greg Reference Manual is the very best style, grammar,
[01:39:36] usage, formatting, reference, available for business.
[01:39:38] Professional is updated frequently
[01:39:39] to incorporate current technology.
[01:39:42] This single source reference is
[01:39:44] an invaluable resource for today's
[01:39:46] continually changing, fast-paced business.
[01:39:47] This includes citations and URLs
[01:39:50] and all of that. I actually bought it
[01:39:52] because I was working on the Knowledge Exchange Grid,
[01:39:54] which, as you guys know, some of you,
[01:39:57] it has proofreader marks in it, too.
[01:40:00] I don't use proofreader marks.
[01:40:01] I probably should learn those.
[01:40:02] I am a closet English major.
[01:40:04] I was a Russian major,
[01:40:05] but I actually really, really love English.
[01:40:06] If I could do nothing but tech writing my whole life,
[01:40:10] I probably would do it.
[01:40:11] It doesn't pay very much, though.
[01:40:12] It tells you when to use first person,
[01:40:16] second person, what kind of tents to use.
[01:40:18] And when it comes to bulleted things,
[01:40:24] Uh, I, that's, somebody mentioned that the annoyance of the periods at the end of the
[01:40:28] comments here.
[01:40:28] Um, I believe that's where those are coming from.
[01:40:32] Uh, there, if I remember right, bulleted lists and Greg style, if it's, it's significant
[01:40:39] length and that removed time is not significant length, but if it's of a significant length,
[01:40:43] you should put a period at the end and it doesn't make any sense grammatically.
[01:40:47] And if you go back and look some of my other stuff, my earlier stuff, you'll see me trying
[01:40:51] another style where you continue the sentence then you put a comma and continue the sentence
[01:40:55] another comma another comma and then the last sentence you have a dot and you put and you put
[01:40:59] semicolons in there and stuff it's very hard to read that very very hard to read it but grammatically
[01:41:04] that particular style says that bullets are not a thing they're just in there and you should use
[01:41:12] your same grammatical rules for everything else and that is not the case for it's very very hard
[01:41:17] to read that and so the greg reference manual has taken some liberties with that um okay so
[01:41:24] here we go some more i mean that's it that's it that's uh that is the main library there
[01:41:29] um let's go back uh lightweight configurable extensible goo kit what
[01:41:37] what is this
[01:41:40] what is
[01:41:43] goo kit
[01:41:43] oh
[01:41:46] look at it
[01:41:47] it makes them
[01:41:48] all colored
[01:41:48] they added
[01:41:52] colors
[01:41:53] apparently
[01:41:55] there's a thing
[01:41:56] called goo kit
[01:41:56] they added
[01:41:59] fancy colors
[01:41:59] including
[01:42:03] library written
[01:42:03] in golang
[01:42:04] simple
[01:42:04] directly available
[01:42:05] without configuration
[01:42:06] support comment
[01:42:07] log levels
[01:42:07] I think
[01:42:11] I don't think this is compatible I think this is one of the
[01:42:13] log libraries that's been around forever
[01:42:15] you know what I mean
[01:42:17] support for custom
[01:42:21] built-in log message handlers
[01:42:22] oh yeah no no no
[01:42:24] this is one of the many log libraries
[01:42:27] that probably informed
[01:42:28] the creation
[01:42:30] oh look at the guy they gotta read me in Chinese
[01:42:33] nice
[01:42:33] yeah look at that sloginfo app
[01:42:37] no no no no no no don't use this don't i mean it's really cool but don't use it
[01:42:44] no don't use it because it's not s log it looks like it wanted to be s log
[01:42:49] oh damn they have templating even yeah no no way man don't use template parsing for logging oh my
[01:42:58] god that just gave me the shivers no they probably have templating i'm okay so the next
[01:43:06] thing we need to do is read the source code so i'm not going to do because i got to go i only have a
[01:43:10] couple hours left to get my work day done and uh so i'm going to go ahead and end the stream here
[01:43:14] this was a pretty fun introduction to the s log um if you didn't take anything else away then maybe
[01:43:19] you took away uh that you want to go look at it and make your own decisions um i several things
[01:43:29] have happened to me today and i'm going to just summarize one of them is um i've been convinced
[01:43:34] of using functional options if there's no need for persistence and there is a high need for
[01:43:41] performance. So I have changed my tune on that a little bit because I believe this is one of those
[01:43:48] actual valid cases for that. Secondly, we saw a really good example of a package that has
[01:43:55] undergone several years of patient development and feedback from the community, which I think
[01:44:01] is really amazing i i got nothing but praise for the s-log team for what they have done i i've
[01:44:09] i've wanted to propose several things to the go community and i've never done it because i'm just
[01:44:13] too impatient i'm too impatient i want things my way if people don't agree with me they can go
[01:44:17] you know jump off a lake and you know and and i i gotta say that that is uh that's a big thing so
[01:44:23] um so so that's that uh what else have i got there i i really love the deferred
[01:44:32] use the use of structs in order to defer execution of the log entry uh that was remarkably cool and
[01:44:41] even though you're going to be taking a hit to check whether that log level is enabled every
[01:44:46] time that s log dot info line hits right uh no way around that but even though you have that
[01:44:53] you're still not you're not going to incur the hit you would have to be to have to actually
[01:44:56] calculate the log value uh which is really really really cool because that means if you wanted to
[01:45:03] have a very high level of debugging logging you could put a complicated calculation if you want
[01:45:07] and offload that into its own uh log value method uh implement interface implementation so that is
[01:45:16] fantastic um uh the the ability to log different levels i think is it's going to be pretty core
[01:45:22] and key. I am actually committed to putting Slog into my regular coding. I will be using Slog for
[01:45:31] everything from now on, and I'll be tripping over myself quite a bit. Most of my logging is going to
[01:45:37] be of this type because it's just easier to write. And to be fair, at first I was somewhat
[01:45:44] disappointed that the team kept functional arguments and also the offset arguments
[01:45:52] like here that are simpler to read and now i actually think that that's good because here
[01:45:56] here's here let me give you a use case for this so so i'm writing code and right now i'm doing
[01:46:00] testing and i i want to do my print log app like i always do i actually have a macro for it
[01:46:06] and i just want to because printing according to stack exchange and a number of other
[01:46:10] surveys using a print statement is still the number one way to do debugging period and and
[01:46:18] And, you know, a log line in testing is just, you know, it's just a glorified print statement.
[01:46:23] So I regularly will be putting these things in my code just to see, you know, to debug a problem that I'm getting,
[01:46:29] see if it made it to the line or whatever.
[01:46:31] And the thing I like about this is here's how the workflow would go.
[01:46:35] I need some visibility into a thing.
[01:46:37] It needs to be right here.
[01:46:38] I kind of zoom in on that.
[01:46:40] I put in sloginfo, and I have it be my variable, you know, right here.
[01:46:44] And then I run my test.
[01:46:46] I figure it out.
[01:46:47] And then I have a decision to make.
[01:46:48] And in the old days, I used to just go comment it out.
[01:46:50] And then I would strip out all the commented lines, right?
[01:46:52] But these days, I might be able to go in there and go,
[01:46:55] hmm, is this a place I want to keep this thing?
[01:46:59] Maybe I want to keep my log in here.
[01:47:01] And then just turn the input level off, right?
[01:47:04] So one of the ways that SLOG is going to impact the way I write code
[01:47:09] is it's going to cause me,
[01:47:11] when I'm doing my normal debugging with print statements,
[01:47:15] to use that moment and to capitalize on that moment and to put a log statement there
[01:47:22] that is at a log level that's so high that I would never actually use in any code,
[01:47:26] but that could potentially help somebody else along the road down after me,
[01:47:30] including me when I forget my code, right?
[01:47:32] So I can see Slog potentially, you know, until I run into a problem with this,
[01:47:40] I'm always weary of unnecessary logging.
[01:47:43] It's something that I've been, it can overly complicate the code.
[01:47:47] But another thing that logging can do, as the argument is not a function,
[01:47:52] returns an attribute and passes the attribute as the argument.
[01:47:56] Yes.
[01:47:56] No, when I say functional arguments, what I mean is, I mean, that's not a cast.
[01:48:03] I don't think it's a cast.
[01:48:05] It's actually, it actually is a function call.
[01:48:07] So that's not a functional argument.
[01:48:11] I mean, I've heard people call those functional arguments
[01:48:14] because they are functions.
[01:48:15] slog.int is a function, right?
[01:48:18] Did I get that wrong?
[01:48:19] Before we leave this, let's make sure I got that right.
[01:48:21] I would hate to get that wrong.
[01:48:22] When I say functional arguments,
[01:48:27] they are arguments that are function calls.
[01:48:30] This here.
[01:48:30] slog.int count three returns,
[01:48:34] is a function that returns a value.
[01:48:37] And the value is what gets passed into the function.
[01:48:41] I think I see what you're saying.
[01:48:43] So I think like in Haskell, you would actually pass the function.
[01:48:46] The function would be called from within the body of the caller, right?
[01:48:51] Did I get that right?
[01:48:53] Did I get that right?
[01:48:54] Is everybody happy with that definition?
[01:48:55] Yes, this is a function.
[01:48:57] And maybe I'm calling it.
[01:49:00] Maybe I'm saying it wrong.
[01:49:01] But it's definitely a function.
[01:49:02] Whether that's a functional argument or not, I don't know.
[01:49:05] It's not a first-class function that gets called later on after the execution.
[01:49:08] anyway so i'm super happy with this i'm gonna my takeaway is going to be that i uh are am going to
[01:49:17] be putting a lot more logging into my code for better or worse and most of my code to be fair
[01:49:24] it's not highly dependent on the performance would not be impacted by putting logs in it's going to
[01:49:30] take a certain amount of effort for me to to to leave that in there i actually think that by
[01:49:35] putting the logs in there uh if you include a useful message in there i mean obviously you can
[01:49:40] overdo this but if but if you you might be able to get away with some of those inline comments
[01:49:45] that you could add instead of having an inline comment obviously you're going to have to have
[01:49:48] inline comments to come to explain complicated algorithms things like that but but but you might
[01:49:53] be able to get away with a log statement instead of an inline comment right and then you get
[01:49:58] observability and traceability as well as that later on when it when you want to turn that on so
[01:50:04] so i um and i'm building everything with 1.21 these days um and i have the freedom to do that
[01:50:11] a lot of people don't a lot of people some people are still stuck on 1.13 because the dependencies
[01:50:15] in libraries that haven't updated i think it's really important that we note that you cannot
[01:50:21] use this in any code base where any dependency within the code is on 1.13 right so if you
[01:50:28] are requiring did i get that right please please check me on that if you have a dependency on a
[01:50:35] library that no i i think i might have that wrong i think i have that wrong i do have that wrong
[01:50:43] because when you're when it's 1.13 if something has a dependency on 1.13
[01:50:48] that doesn't prevent you from using a 1.21 thing so your package can still be 1.21 or greater it
[01:50:55] It just means that if somebody were compiling something
[01:50:59] that were under 1.21, they wouldn't be able to do it
[01:51:01] unless they upped their compiler 1.21.
[01:51:04] So that should not, okay, I take it all back.
[01:51:06] I talked myself through that one too.
[01:51:08] So you should be able to use this
[01:51:10] any place you're compiling your code with 1.21.
[01:51:12] So if you've chosen to compile 1.21,
[01:51:15] the backward compatibility promise
[01:51:18] keeps anything, including really old code, working.
[01:51:22] Of course, now that I think about it,
[01:51:24] it seems rather obvious.
[01:51:25] um so um so you should be able to compile and have no problem so have fun with s log and let
[01:51:32] me know if you run into any preferences here please feel free to leave comments in the in
[01:51:36] the thing down here and i'll try to get to them if you think i'm off my rocker and if you
[01:51:40] i really hope you made it to the end of the video if you heard me like yelling about functional
[01:51:46] parameters and calling people idiots because they use them well by the end of the video
[01:51:51] i've seen the light so maybe there is some future for uh whatever those things are called i've been
[01:51:57] calling functional arguments bye everybody all right so that's the end of that youtube thing
[01:52:05] wait why isn't it stopping
