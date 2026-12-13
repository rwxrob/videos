# (Golang, PEGN) Debugging Imprecise Parse Error Positions (Not Just Off-By-One)

Debugs parse error positions in a PEGN parser written in Go. The apparent off-by-one turns out to be mainly imprecise error reporting, and the work leads to the conclusion that the expect and check functions need to return errors to pinpoint the failing character. Includes side discussions about Rust, Go and object-oriented programming, and explains why grammars and abstract syntax trees are useful.

Powered by Restream https://restream.io/

Nothing interesting here, just debugging, unless perhaps you have never seen example-based tests in Go.

Chapters:
0:00 PEGN AST output and parse error tests
2:50 Filing a critical bug issue on GitLab
8:05 Reproducing the wrong error position
12:46 Why repeated matches produce vague errors
17:13 Tracking errors inside the parsing loop
20:44 Rust, Go, and object-oriented programming
24:49 Getting more specific parse error messages
26:41 Debating Go's design and compiler versus Rust
32:06 Drilling down to more precise errors
34:38 Go build questions, compilers, and LLVM
39:00 Why expect needs to return errors
45:42 Why PEGN: grammars and abstract syntax trees

`#golang #pegn #parsing #debugging #errorhandling #grammar #ast #rustlang`

## Category

Science & Technology

## Transcription

[00:00:00] let me go try my pagan tool or is it if i have an error
[00:00:09] i'm trying to get an example here pagan
[00:00:13] testing system test data here no metadata in here all right so that's how pagan renders
[00:00:23] the AST in long form
[00:00:26] I can actually do short form as well
[00:00:31] and short form is
[00:00:33] nice and terse so that it can be parsed really effectively
[00:00:38] the most effectively possible through JSON but the problem is
[00:00:41] if there's anything wrong with that
[00:00:43] the error messages are a little bit off and I might have to go through and tweak
[00:00:49] some of them to get them to be positioned. The reason that that's an issue, so if I go over here
[00:00:56] and I break something, right? So if I say, well, it can't be with underscore, right? Well, that's
[00:01:01] relatively easy. It's going to give me the error. Say, sorry, expected the definition commit comma
[00:01:08] inline while parsing grammar at the underscore position 111. So that's correct. But if we move
[00:01:15] it, and I put it right here, if I say simple, and I put like some illegal character in here,
[00:01:24] right, it'll give me a different error. Oops, I shouldn't have parsed actually.
[00:01:29] That's interesting. I shouldn't have parsed.
[00:01:34] Oh, I have another bug. I think that that is allowing that because it's
[00:01:45] it's thinking that it's a negative look ahead.
[00:01:47] Well, so much for that.
[00:01:51] Let's do, I don't know, let's do this.
[00:01:54] Let's put like some random thing.
[00:01:55] That's definitely an error.
[00:01:56] So that should be, why are you not?
[00:02:01] Oh, no, it's not an error.
[00:02:03] Nevermind.
[00:02:04] Well, the fact that it's not reporting it as an error
[00:02:09] is an error.
[00:02:13] And I just, yeah, I definitely have another error in here.
[00:02:16] But the one I'm trying to get is to get it to report to the right thing.
[00:02:20] This is not, this is still alpha software.
[00:02:22] This is the first command tool to use the ASD.
[00:02:26] It could be in the grammar.
[00:02:27] In fact, I'm sure it's in the grammar.
[00:02:29] So that actually worked.
[00:02:33] It just, let's not do this version.
[00:02:35] Let's do the easy version.
[00:02:37] So yeah, this just read all the way up to the star.
[00:02:39] It's like, yeah, you're fine.
[00:02:41] And then anything after that is an error.
[00:02:43] So I just forgot it.
[00:02:45] And that doesn't, that doesn't, that's not chopping.
[00:02:49] That's a different error.
[00:02:50] I'm going to go add that right now.
[00:02:51] So new issue.
[00:02:53] So we have, so error.
[00:03:02] Well, you know, I actually, I think I relatively recently added this because I, I didn't want
[00:03:09] have to check for the any character after the end. Um, this is the whole not, uh, related
[00:03:18] to removing, um, not, uh, not any, uh, false, uh, false. I don't know if it's a false positive.
[00:03:34] sort of is a false positive um the following should not pass
[00:03:43] i really really really want to start this is it's like it's all like a chicken and the egg
[00:03:54] situation because i want to write my comma mark is done they have this this huge readme file that
[00:04:00] It has code blocks that it uses to put examples
[00:04:03] and then what the AST should be afterwards.
[00:04:05] And I definitely want to add that,
[00:04:10] but it's kind of as I can't do that
[00:04:15] until I can start parsing the thing
[00:04:16] to get those example tests out of there
[00:04:18] and then generate them.
[00:04:19] So I need some test generation.
[00:04:22] So it's almost like I need the tool
[00:04:24] in order to generate some of the other tools
[00:04:25] that are going to be really awesome
[00:04:27] in terms of auto-generating test code.
[00:04:30] And I keep doing these tiny little things, I mean, the main grammar works fine, so these are the final bits of polish that have to happen before we go with a 1.0 release, and that's why I have it pulled back, and it's just a 1.0, it's just an alpha, I do 1.0 alpha on this.
[00:04:48] So I'm going to actually include this specific example I just ran into in this issue.
[00:04:58] Currently it is passing, it is parsing without an error as, but only returning up to, but
[00:05:23] only returning, um, part of the AST. All right. So let's do this. This is JSON.
[00:05:31] Do, do, do, do, do. I mean, this is actually marked down if you're not aware or not familiar
[00:05:38] with that. It's one of the reasons I like being able to have the AST as JSON because
[00:05:42] then I can have it, you know, pretty. Um, all right. So I can just cat that actually.
[00:05:53] Oopsie
[00:05:59] God damn it
[00:06:03] Please tell me I did not just delete that whole thing
[00:06:07] I think I did
[00:06:08] I am so
[00:06:11] Bad today
[00:06:13] You know what it is
[00:06:14] Is it's like
[00:06:15] I sometimes forget I'm using a graphic interface
[00:06:19] Not sometimes
[00:06:21] Often
[00:06:22] i'm just going to pretend like there's a pagan type which there isn't it would be cool if there
[00:06:29] were um this is all screwed up so i have to get that again plan check check i'm in zero
[00:06:40] i just i'm going to copy the whole thing over
[00:06:44] Uh, here we go
[00:06:47] I'll paste that in there
[00:06:52] Preview
[00:06:56] Hey, pretty
[00:06:57] Pretty
[00:06:58] Uh, to do
[00:07:02] What kind of issue is this
[00:07:04] Milestones
[00:07:06] Labels
[00:07:08] Definitely bug
[00:07:10] That's a critical bug
[00:07:12] Critical bug
[00:07:15] It's been fun actually
[00:07:20] Using Git properly
[00:07:22] I know everybody out there is like
[00:07:23] Oh I use Git all the time
[00:07:24] I have not had a lot of
[00:07:28] Collaborative experience
[00:07:29] Using Git on a large team
[00:07:31] I've done a lot of little contributions here and there
[00:07:33] It's kind of fun to actually run a project
[00:07:35] I'll tell you what, a lot of it is different
[00:07:37] On GitLab from when I was doing
[00:07:40] On GitHub and it's not necessarily better
[00:07:41] that particular part of it
[00:07:43] the software management
[00:07:44] is not very
[00:07:45] other than permissions
[00:07:45] permissions are really great
[00:07:46] because you can like
[00:07:47] set them for an entire group
[00:07:48] and then all the projects
[00:07:49] under that group
[00:07:50] kind of
[00:07:52] you know
[00:07:53] descend down
[00:07:55] so but that's actually
[00:07:57] not the bug I was working on
[00:07:59] so I'm going to return
[00:07:59] to the bug I was working on
[00:08:01] and
[00:08:02] try to recreate that
[00:08:04] so
[00:08:05] the bug I have
[00:08:07] is that
[00:08:08] if there's something out of line
[00:08:13] the position is incorrect
[00:08:17] so if I put it like this you can't end with an underscore
[00:08:19] hopefully this will be one, let's try
[00:08:22] and the reason for this is because
[00:08:29] it's trying to parse this piece out
[00:08:34] and what it's saying is
[00:08:39] okay so the entire rule for parsing this thing
[00:08:42] is a definition
[00:08:46] and then so let's see expected definition
[00:08:49] and come end of line so end of line plus so it was it got through
[00:08:53] all of this okay and then
[00:08:56] it hit this thing right here which wasn't there actually
[00:09:01] let me cat that get a fresh one and it got to the underscore which it got the position right so let's
[00:09:07] look at here so no it didn't no it didn't even increment the position i think what's happening is
[00:09:13] it's um what's it called it's doing the reverts because it's the entire thing that was being
[00:09:21] parsed and see that that gives you a hint of that that so this is so it was it was parsing grammar
[00:09:27] which was you know the top level thing and that um could not work so it couldn't it couldn't even
[00:09:38] parse this this is the definition so the definition failed so in this case the definition failed
[00:09:44] but it's not being broken down into detail and that's something I kind of want to look at because
[00:09:52] I would rather have it show the exact the exact character that's causing the problem and I we only
[00:09:59] added errors recently so I added at least minimally something that was an error instead of just null
[00:10:03] and I always knew that we were going to have to add that but but I have a feeling we're going to
[00:10:08] have to zoom down and get really really precise and probably not roll back the position of the
[00:10:15] parser when we get those errors which is what we're doing right now so this also makes me want
[00:10:22] to be able to trace the parser per character when it hits an error. I want to do that graphically at
[00:10:25] some point. So we need to do this. We need to look at the grammar and kind of trace what it's doing.
[00:10:31] So let's also look at the spec. So the spec itself is, hang on, the spec, the grammar spec is
[00:10:45] at the very top, so we get a grammar
[00:10:50] and it's got metacopyright and license, it skips all that
[00:10:53] and it comes to comment and it skips all that
[00:10:58] and then it gets, so this is the line, so it gets the definition and comment line
[00:11:01] and definition is the first thing it's trying to parse, but it's not telling us that precisely
[00:11:06] it's telling us though that it was being, the error is happening while it's trying to parse
[00:11:10] grammar, which means it's in the grammar parser, so we can go look
[00:11:14] at the grammar parser here
[00:11:18] and maybe have to do some low-level
[00:11:24] stuff. It's going to take me a while, I have a feeling.
[00:11:28] I'm going to be in this department at least, I would think, probably a year or more.
[00:11:31] Still looking for contract work, though. That includes Canada.
[00:11:36] Yeah, I did reach out to a few people
[00:11:40] today contractors um let's see what see what happens there on the ongoing saga where artibix
[00:11:48] rob and artibix wife are going to live over the next year or so um so here we go we have this
[00:11:56] grammar thing is being parsed and it's actually trig big tricky tripping on this so but it's not
[00:12:07] throwing an error. And that is a sort of lazy way to do it. I'm also kind of pausing because
[00:12:20] I want to feel, I want to see if there's some way to get more precise with the errors in
[00:12:26] a way that can be co-generated. And we haven't got into that yet. That's going to really
[00:12:31] be a can of worms it's not I mean it's doable but it's going to be going to be
[00:12:36] fun I think it's the front again huge problems with the latest about the
[00:12:40] Firefox today oh wow I have no idea I just restreamed everything so so this is
[00:12:50] one of those cases because the entire thing is optional I can't write a
[00:12:56] to parse it off by one error. So because we have this plus error, we have to count up
[00:13:04] them all. And all the errors that happen are insignificant until, you know, actually all
[00:13:12] the good parsing that we do is sort of insignificant until we come out of the loop. And when we
[00:13:20] come out of the loop, then we have to say, oh, right? And we have to say, okay, yeah, so if I didn't get
[00:13:26] anything there, then that's a problem. And the problem with that is that I can't specify the exact
[00:13:32] line where there was a problem. So, so that is, you know, that is, I mean, that's a, that's a problem.
[00:13:44] So, so when it tries to give us, throw the error down here, the error, actually, the error, it might
[00:13:49] actually not be enough by one we're going to go see but the error gives you is is sort of you know
[00:13:56] not useful it's not sort of it's just completely useless because it gives you says hey the error
[00:14:02] is in the definition command line uh the end you know and that's not that's not a a fine enough
[00:14:08] grain there's no way i could i could highlight that i'd have to highlight the whole definition
[00:14:13] So what this means is that my error handling down here is not good enough,
[00:14:19] which means I have to come up with a different way to do that,
[00:14:21] which will ultimately become a template for a code generator
[00:14:24] so that we can generate more precise errors.
[00:14:28] It also means that I'm probably going to be doing some error tweaking on the whole thing
[00:14:35] instead of just fixing the parser.
[00:14:37] At this point, I'm not even convinced that it's up by one error.
[00:14:40] having seen this i thought it was this might actually just be that the partial is not giving
[00:14:46] us enough information and we need to capture that information closer to when the error happens
[00:14:51] as opposed to just you know punting um therefore that means i need to set some things up here so
[00:14:59] one of them is going to be um so like error i need like an error pause or something i don't know
[00:15:06] I'm just going to riff it for right now.
[00:15:08] And let's see.
[00:15:12] It says...
[00:15:13] I mean, let me think about the logic.
[00:15:21] The logic might not even be solid here.
[00:15:23] So if we grab...
[00:15:25] You know, if we get the definition...
[00:15:29] If we...
[00:15:31] So I think there's something wrong with the logic too.
[00:15:38] So let me go see here.
[00:15:39] Because I have to think about these things harder than other people
[00:15:46] because I'm not smart.
[00:15:48] But here we go.
[00:15:49] So if I do something, what I'm trying to decide is
[00:15:52] where does the air get thrown?
[00:15:54] Right now the air should be thrown if I get that character
[00:15:57] and it's not in the thing.
[00:15:59] But we have a problem there because, you know, you might just be, you know, if you have at least one of them, then you might be trying to parse another thing that looks like one that isn't.
[00:16:16] But that's not critical.
[00:16:17] That's a mouthful.
[00:16:19] But so let's say, you know, you go through a whole one full definition, comment, line combination.
[00:16:28] You know, if you go through that, you should be able after that to be fine.
[00:16:36] But we, since we need to gobble them all up with the plus, we try to gobble another one.
[00:16:41] But what if we gobble the next one up and only half of it fulfills it?
[00:16:45] I'm like, oh, well, if I was expecting an entire thing, then I should throw an error.
[00:16:51] But it's actually not an error because what you're gobbling up might look like it's a part of another definition comment line.
[00:16:58] But the fact is it's not, and it's totally valid.
[00:17:01] And so we have to roll it all the way back, throw it out, and not count it.
[00:17:04] That's why we have to count all of the matches.
[00:17:07] So if, but when we do have an error, we need to figure out where that error is.
[00:17:23] And I think I might have just answered my own question because, you know, that, yeah, I did.
[00:17:32] I answered my own question.
[00:17:33] So we need to keep track of stuff during this loop iteration.
[00:17:37] it'll be being updated every time every time we're gonna get we're gonna get a
[00:17:41] different error and a different node location and that's fine that's fine
[00:17:49] that's going to give us the granularity we want and then down here if count is
[00:17:53] zero we're gonna have more precise information about the error because this
[00:17:57] error is only related to this rule and that's the granularity we want all right
[00:18:03] so I think I answered my own question so we just have to keep track besides
[00:18:06] count. How's it going? Rookzerker and lords me? How's it going? So we're going to go ahead and
[00:18:14] keep track of this error. Let's see. We already have that error, which is a different error.
[00:18:23] So actually, no, look at that. We have the error already because we're capturing it here. So if we
[00:18:35] have another that breaks out and it has the error and the the the error I don't think the error has
[00:18:42] a position though I don't remember so actually let's try this let's say expected uh actually
[00:18:49] expected is not it's not what we want um I don't know if we even want an expected error we probably
[00:18:58] want something that says what the error is, so
[00:19:02] we're going to return. I'm just going to do this.
[00:19:06] I think
[00:19:11] no, this is an error that's got the node
[00:19:15] and the parser location in it. No, it's going to be
[00:19:19] it's going to be the right error.
[00:19:22] Oh man, this is going to be fine then.
[00:19:27] So yeah, let me think here.
[00:19:33] So maybe this is an error.
[00:19:36] Yep, all right, so let's do this.
[00:19:39] So this is, we have a nil, and then we have, yeah, we have an error.
[00:19:50] I don't know why I didn't notice that before.
[00:19:53] That's it.
[00:19:57] might be the only that might be the fix if that's the fix I'm going to be sort
[00:20:02] of pissed so yeah I mean it's yeah all right here we go blah I'm gonna have to
[00:20:13] recompile this because I'm the way I'm testing right now I do actually need to
[00:20:17] write a test case for this but let me just since I started testing using this
[00:20:20] tool I'm gonna do that anyway go install so all right so let's try our
[00:20:24] other pagan tests so there look at that expected schema def cash to have class
[00:20:32] to have token def while parsing definition at s 0 1 1 so guess what we
[00:20:40] have the same problem there those use rust no nope I might someday today I
[00:20:49] I might do Rust, but why?
[00:20:50] Tell me why I should code in Rust.
[00:20:51] It's fast.
[00:20:56] It'll keep you safe.
[00:20:57] It'll make you a good programmer.
[00:20:58] It's got no garbage collection.
[00:21:00] So?
[00:21:01] I'm not against Rust,
[00:21:09] but I don't pick Rust for 99.9%.
[00:21:13] It is not fun.
[00:21:15] It's not fun.
[00:21:16] Rust is not fun.
[00:21:19] Rust is fun for people who want to pretend they're smart
[00:21:22] and feel like they're smarter than everybody else.
[00:21:24] I grew up in the...
[00:21:27] There was an entire sort of generation that was...
[00:21:32] Basically, the Linux and Perl people in the 90s
[00:21:38] were a lot like the Rust people, and I was one of them.
[00:21:41] That's why I know. I recognize them.
[00:21:43] I recognize them.
[00:21:44] He eventually became a friend of the borrow checker.
[00:21:49] okay yeah that's a cute one bye-bye run along I think learning I look I have
[00:21:57] said over and over again everybody should learn rust to become a better
[00:22:00] programmer should everybody code everything in rust hell no maybe if
[00:22:07] you're writing an application in C++ it should be rewritten in rust there are
[00:22:11] lots more important criteria for picking a language than the stuff that rust sets
[00:22:14] out to address lots more important things um so seriously 90 of applications that are created
[00:22:23] do not need what rust provides and it misses the boat people pay for it takes them longer to make
[00:22:30] stuff talk about maintenance headaches oh my god all right as i said before i'm not against rust
[00:22:37] i'm against rust for the wrong application so and yeah yep github is littered with dead projects
[00:22:46] of people experimenting with rust and then dropping it because it was way too hard to maintain because
[00:22:50] it doesn't match that's what i just said c++ i hate c++ more than rust c++ is a big lie
[00:23:00] and column calls it self-object-oriented programming it's not it's class-based
[00:23:06] programming Jim complain yeah go to conference 19 whatever no 2009 go look
[00:23:13] it up I hate Java but I coded in Java was headhunted into IBM to code Java for
[00:23:20] years I gave conference talks on Java to 1500 people 500 people sorry and yeah
[00:23:29] yeah well it's you know it's not you guys don't know what object-oriented
[00:23:34] programming is. I'm not going to talk about it. You don't know what it is. Go watch the video
[00:23:38] from Jim Copland about what object-oriented programming actually is, where he says that
[00:23:43] Java is the only language you cannot code object-oriented programming in. C++ is another
[00:23:48] one. He doesn't mention it. Nobody knows what OOP is. Even the guys who made Smalltalk didn't know
[00:23:54] what object-oriented programming is. And it's hilarious the level of misinformation that has
[00:23:59] permeated mainstream computer science and programming.
[00:24:02] I was just laughing and blogging about that yesterday.
[00:24:06] Because everyone was like,
[00:24:09] you must have deep knowledge of object-oriented programming.
[00:24:11] You don't even fucking know what object-oriented programming is.
[00:24:14] Who cares, exactly?
[00:24:16] As long as you're having fun, that's all that matters, right?
[00:24:19] Yeah.
[00:24:21] There's concepts from OOP that are really great.
[00:24:27] Like, you know, encapsulation, not polymorphism.
[00:24:33] That's GoTo on steroids.
[00:24:34] Although GoTo gets maligned inappropriately a lot of times.
[00:24:39] GoTo is a really appropriate pick.
[00:24:41] The fact that Go has it, it just shows how brilliant the guys are that made it.
[00:24:44] Back to what I was doing.
[00:24:49] As I was talking about, let's do some meals.
[00:24:53] So let's do, I'm going to do the same thing with definition this time.
[00:24:59] And I'm going to try to zero in on this guy.
[00:25:03] I think it has the same sort of problem.
[00:25:04] Ultimately, what's going on here is that I want to get more specific error messages.
[00:25:09] I think that last one, we're not going to really know if I have an off by one error
[00:25:12] until I can get the error message to be really zoned in on the specific character.
[00:25:15] And right now, they're not.
[00:25:18] Right now, they're just a general thing.
[00:25:20] Like, you know, you saw that error I just got.
[00:25:22] It's like, hey, you know, you expected one of these things while parsing definition, blah, and I got an S.
[00:25:28] And so S is just the beginning, which means it rolled back before it gave us the error.
[00:25:33] And really what we wanted to see is the underscore here.
[00:25:35] So this is sort of an error checking sort of thing.
[00:25:40] I think more than it is an off by one, which is good news.
[00:25:43] That means my parser is fine.
[00:25:45] Crock on wood.
[00:25:46] And my error handling is off.
[00:25:49] And that's totally fine by me because that would have been a factor of code generation and not the parser itself, which is a more significant bug.
[00:25:59] All right, so let's take a peek here because, I mean, you know, it's not wrong.
[00:26:06] It's not lying here.
[00:26:07] It actually is one of these things that's not there.
[00:26:10] So I'm going to go back here and do this.
[00:26:15] We have the class tokens, schema dev, check dev, append out error.
[00:26:19] So if we have the error here, yeah, you know what, I feel rather foolish, I'm just going
[00:26:30] to say, I feel rather foolish, expected should only be at the low level, so here I can just
[00:26:36] put error here, right, yep, that's what I should be able to do, lazily made, no idea
[00:26:45] what you're talking about.
[00:26:46] That's one of the most beautiful things
[00:26:50] ever conceived.
[00:26:51] Command let's send and put it in the file once.
[00:26:55] It just feels very half-assed.
[00:26:56] I were done talking.
[00:27:00] You have no idea what you're talking about.
[00:27:02] Do you even know who made it?
[00:27:03] Can you name the person?
[00:27:05] Do you know why those decisions were made?
[00:27:07] Do you know anything about compiler optimization at all?
[00:27:11] Obviously not.
[00:27:14] Look, dude, you've just shown your colors.
[00:27:16] I appreciate you coming on the stream and we can have some fun fight me stuff.
[00:27:19] If you want to stay tuned and watch, maybe I'll accidentally talk about one of those things while we're here.
[00:27:24] But you have like a lot to read about before you can make those kind of statements.
[00:27:32] Yeah, you really don't know what the fuck you're talking about.
[00:27:37] You're the epitome of clueless right now.
[00:27:40] And you're a good person.
[00:27:41] You're a great person.
[00:27:43] You're probably a very active, enthusiastic programmer who wants to learn more and compare things.
[00:27:49] Otherwise, you wouldn't be here.
[00:27:50] So I'm not attacking you.
[00:27:52] I'm just saying you've got a lot to learn before you can make those statements.
[00:27:55] The dude who invented Go invented Unicode, wrote his own operating systems,
[00:28:01] partially invented the Unix operating system, and the C language.
[00:28:05] So to call his creation half-assed without actually understanding his decisions
[00:28:11] is, at best, dubious.
[00:28:15] So, there you go.
[00:28:20] Yeah.
[00:28:21] Meanwhile, Rust falls out of somebody's ass like Node
[00:28:27] while they're playing around on some Saturday drinking beer.
[00:28:30] That is not a...
[00:28:35] Seriously, Node and Rust are accidents.
[00:28:41] of course you prefer rust because you don't know what you're doing
[00:28:45] i'm sorry you don't you don't know about languages you haven't studied more than
[00:28:51] one language apparently if you had you would understand how the
[00:28:54] how the how the you know the actual compilation works and why those
[00:28:59] decisions were made and why garbage collection was let in
[00:29:01] instead of parroting some rust cult shit about garbage
[00:29:05] collection and borrow checker which is completely typical of the rust community by the way
[00:29:12] completely typical so it's actually one of the greatest liabilities against the whole
[00:29:19] whole community is that there's so many of these people in this and i've seen this before
[00:29:24] notice the same way you know who else was bad about this coffee script people holy shit the
[00:29:29] coffee script people were the same thing they would come in like guns blazing and had no idea
[00:29:35] what they were talking about no idea you know python js java kotlin and rust well there you go
[00:29:42] you know one compiled language you have no cs background so you know knowing them and actually
[00:29:53] having a significant project with more than a thousand lines in it which is why i also temper
[00:29:58] my own statements about Rust because I haven't done a large project with Rust, but I've done
[00:30:02] enough projects of the mega size that I can say what I can say about Rust just looking at it on
[00:30:08] the outset. And it's in complete agreement with the conference talk people who are giving
[00:30:13] presentations on Rust and stating its liabilities and downsides. But, you know, the Rust fanboys
[00:30:20] continued to do their work
[00:30:23] citing things like
[00:30:27] the most beloved language on planet Earth
[00:30:29] by a bunch of ex-node developers
[00:30:31] who answered statements on
[00:30:32] Stack Exchange. And Dusty,
[00:30:35] you know what I'm talking about. Now, Dusty
[00:30:37] is somebody that I respect in this
[00:30:39] room because despite
[00:30:40] all of our arguments and everything, we
[00:30:43] can still say, here's the right tool for the
[00:30:45] job, here's the right tool for the job, and
[00:30:46] I can be motivated to actually port
[00:30:49] this thing I'm writing in Go right now
[00:30:51] after it's finished in Go because it's going to take me
[00:30:53] one half the time, if not
[00:30:55] more, in Rust. And I plan on
[00:30:57] porting it to Rust just as an academic exercise.
[00:30:59] And then we'll see, right?
[00:31:01] So there we go.
[00:31:02] But saying that it feels
[00:31:05] half-assed is
[00:31:07] so
[00:31:09] out of bounds. I just cannot even say.
[00:31:11] How does Go solve this? Do you actually have to specify
[00:31:17] put all those on the command line every time you build
[00:31:19] order tools.
[00:31:20] Are we talking about all the GC stuff?
[00:31:23] You're probably talking about generator stuff.
[00:31:25] I don't know what you're asking.
[00:31:27] I'd have to go look.
[00:31:29] Maybe I missed one of your messages. Sorry.
[00:31:31] So
[00:31:33] output in main file?
[00:31:35] I don't know what you're talking about.
[00:31:40] It's just got built-in compilation.
[00:31:41] You just need to go install. It didn't do anything.
[00:31:43] Are we talking about standard output?
[00:31:47] don't even get me started on the
[00:31:50] last line doesn't get a
[00:31:52] semicolon shit. The syntax of Rust
[00:31:54] is abysmal.
[00:31:54] Abysmal. That's why their compiler will
[00:31:57] never, ever be fast.
[00:31:59] Vim is evil.
[00:32:01] Hi, Zephida.
[00:32:02] Or Zephida, how do you say her name? Zephida?
[00:32:05] Zephida?
[00:32:06] Alright, so I'm zoning in on this.
[00:32:09] Fixing this up. I don't think it's an up by one
[00:32:12] at this point, even though my status still says that.
[00:32:14] Zephida?
[00:32:17] That's a nice name.
[00:32:18] And so what I'm going to do is provide a little bit more information here
[00:32:24] and try to get this to work.
[00:32:26] If I have a statement, return nil.
[00:32:30] Why is not errors defined up here?
[00:32:35] That should be plenty good.
[00:32:37] For a kernel, but it's always taken.
[00:32:42] Nice.
[00:32:43] I'll put it in my file.
[00:32:47] god no you don't know go at all that's like first day of go go training
[00:32:54] up to the same place and give them the compiler for you no uh yeah
[00:33:01] look lord you're welcome to be here okay you're welcome to be here we're happy to help you okay
[00:33:09] okay i'm gonna i gotta pull myself back here you obviously are inexperienced and will help you okay
[00:33:15] um you don't have to provide that every time of course not so
[00:33:20] boop boop boop boo doo doo doo doo diff
[00:33:28] oh let's see here so we return oh this is a parenthesis for god's sakes why didn't i
[00:33:35] catch that all right so what do we got so that actually will compile
[00:33:44] And then I'm going to do this one.
[00:33:46] Oh, hey, we're getting closer.
[00:33:49] We're getting closer.
[00:33:50] This has been a good exercise.
[00:33:53] I'm glad I'm doing this.
[00:33:54] Yeah, it's just part of the error checking.
[00:33:59] I have a really strong feeling that this is going to be working just fine.
[00:34:03] We have to just zone in on the error.
[00:34:06] Zoom in on the error.
[00:34:07] Token death.
[00:34:14] alright so
[00:34:16] he's
[00:34:20] I'm going to Dusty we're going to do it we're definitely
[00:34:22] going to add it so
[00:34:23] I need to fix these errors and then
[00:34:26] then the one I'm going to zero this out
[00:34:28] so it'll be
[00:34:30] it'll be a 1.0 and then he gets a nice clean
[00:34:32] commit history on that
[00:34:33] there's no
[00:34:38] I don't what options
[00:34:40] you're talking about compiler options
[00:34:42] you put them in the generator lines in the file the end it's like yeah well
[00:34:51] it's okay so that's what I know we're done here you need to read more about go
[00:35:04] the end go practice being an autodidact and research this stuff do a search on
[00:35:12] the internet yep you know google google that shit you'll get it the stuff that you're asking
[00:35:20] questions about is not something i can answer in one or two sentences so you know you're asking
[00:35:27] question monolithic questions about how go works yeah so i and i understand why you're asking those
[00:35:37] questions because i made it i made a mistake publicly on that video that go did not that
[00:35:41] rust did not have embedded documentation or did it have embedded test cases and i found after the
[00:35:46] fact that it had both of those things because i hadn't done the research and and you know people
[00:35:52] beat me up over it but i'm like you know that that's accurate but my experience with it was
[00:35:57] enough to tell me right away that it wasn't going to be a language that anybody was going to be fast
[00:36:02] at writing they'll be careful and they'd be good and they'd be better programmers but they're not
[00:36:06] going to be able to write it quickly i don't care i mean even gamazo doesn't write quickly and
[00:36:10] complaints about how fast and how long the complayer
[00:36:12] I have a clip of that. I have a clip of
[00:36:14] Gamoso complaining about how slow
[00:36:16] Rust is for compilation.
[00:36:17] So, you know,
[00:36:20] it's just knowing your tools.
[00:36:21] Let me
[00:36:24] to make
[00:36:25] or similar tools.
[00:36:28] What do you have?
[00:36:29] No. You can use make, but you don't
[00:36:32] need to know. I still
[00:36:34] don't understand why you can't just do go install.
[00:36:36] Are you saying you're trying to
[00:36:38] tweak your viral checker or do something special?
[00:36:40] I mean you're trying to tweak your garbage collection
[00:36:44] or something like that
[00:36:45] or trying to compile for a different language
[00:36:47] a different target platform or any of those things
[00:36:49] an official compiler
[00:36:53] oh Rust
[00:37:02] yeah it uses CLang
[00:37:05] because it's not a real language
[00:37:06] let's be real
[00:37:06] i i know i'm i have my my basis for making that statement is that any any lvm i'm sorry it uses
[00:37:16] lvm any lvm language fundamentally it might be a grammar and it might be a language but it it
[00:37:23] can't hold a candle to a language that's written its own compiler and its own linker and it's and
[00:37:29] all of that like go has done and so when people say that it's like this half-assed thing and i'm
[00:37:35] oh really because it has the most optimized compiler on planet earth and it was written
[00:37:41] completely from scratch and it doesn't punt and use the LVM like it's crystal and Julia and all
[00:37:47] the other popular cross-platform languages to do today well if it's a language that's a probably a
[00:37:56] good question to ask right why does everything have to be done from scratch specifying compiler
[00:38:01] options can we move on from this guy's just really just ring for everyone else
[00:38:05] sorry Greg I'm trying to you know I thank you for the reminder I need a good
[00:38:10] conscience all right so let's do this let's go do we have the error I have the
[00:38:19] error messages which are which are we drill down for those error messages and
[00:38:22] now we're drilling down into the token defs all right so we have the token
[00:38:30] devs here, and I need to do the same
[00:38:32] thing again. We have all these errors
[00:38:34] and then we don't use them, and I'm going ahead
[00:38:36] and doing this expected thing, which I have a feeling I'm going to
[00:38:38] have to toss. I don't think
[00:38:40] we're going to be able to use the expected, which is probably good
[00:38:42] actually. This is going to be
[00:38:44] much easier to
[00:38:45] generate
[00:38:47] when we get into auto generation.
[00:38:49] So yeah.
[00:38:53] And again, it's kind of a recursive
[00:38:56] thing that's happening here.
[00:39:00] let's see, this one a little bit is a little bit different
[00:39:04] because it's just doing an expect, so we have to generate it.
[00:39:07] So now this is the kind of place where we start wanting to see an expected error.
[00:39:10] And so this is where that helper function comes in handy
[00:39:17] because this gives the exact position for all this stuff.
[00:39:19] If I wanted to, I could actually put inside of the expected thing an error.
[00:39:28] I know, I'm like tempted to return an error from expect as well.
[00:39:32] And I probably need to do that.
[00:39:35] So, God, I am really tempted.
[00:39:43] We're not going to be able to get the low level.
[00:39:45] We're not going to be able to get the low level.
[00:39:51] This symbol has a problem unless I start returning an error from the expected.
[00:39:55] And you know what?
[00:40:00] We dabbled with this last time, and I'm kind of glad we're hitting it.
[00:40:04] I know Quint's not here.
[00:40:06] If he were, he would be shooting me now.
[00:40:08] But I think we added two value returns to all the parse functions
[00:40:15] without doing so for the expect function.
[00:40:19] And I feel like now we have very solid justification for doing that.
[00:40:26] Because what this really should be is this, it should be, this really should be, you know, underscore error equals.
[00:40:49] And then it should be, okay, so, yeah, I'm trying to think this should be here, and then
[00:41:02] what we should do here is we'd say, if error, this is going to be, actually, this might
[00:41:07] be good news for Quint, if error is not equal nil, then return nil on the error, we could
[00:41:17] get off of this whole expected shit
[00:41:18] you know
[00:41:20] and that's probably
[00:41:23] going to be better
[00:41:23] I'm going to play around with making this happen
[00:41:27] this actually is a change
[00:41:28] but it's really needed because
[00:41:31] when these things fire off
[00:41:33] and they fail they're never going
[00:41:35] to get to the level of the single token that
[00:41:37] triggered it the single you know letter
[00:41:39] or word that
[00:41:39] no error
[00:41:43] what are you talking about
[00:41:43] if error does not equal nil return nil oh thanks sir thank you um
[00:41:57] all right so this is a different thing thank you greg i'm going to go ahead and um
[00:42:02] i'm going to go ahead and make this happen this is something i probably should branch
[00:42:07] i didn't say lvm is bad i said it's not the same as a language like go that doesn't depend
[00:42:13] on it you know like well if why is it a lesser language if you use lvm well number one you have
[00:42:20] a secondary dependency on something that unnecessarily that's what happens if lvm
[00:42:25] changes their direction your whole your whole language is tinked so they're not going to do
[00:42:30] that obviously but i think lvm is great but i stopped categorizing languages against lvm that
[00:42:36] our actual languages um so i'm gonna go ahead and mess with the expect statement it's gonna
[00:42:47] if i decide to go with what i'm about to change here it will break uh it will it will it will
[00:42:55] break everything and i'll have to i'll have to change that's gonna take me a while to change
[00:42:59] that but that's fine because it's a I think this is a healthy break how's it going um so let's do
[00:43:07] uh let's do that I'm gonna I'm gonna I'm gonna pull this this testing up a little up a bit um
[00:43:15] so yeah
[00:43:17] yeah looks like it yeah it returns one value to mismatch we just broke that on purpose um
[00:43:27] all right so i'm kind of shifting gears here so i i want to um i'm going to take a break and this
[00:43:36] is a good place for me to take a break and come back so i'm going to be dropping the stream i
[00:43:40] apologize for those of you who were going to get served an ad or something while i do this
[00:43:44] um this is my way of changing this subject so that the youtube videos uh end up being
[00:43:49] um matching the topic and since i i've now identified that it's not a one-off error
[00:43:54] it is it is something I can do better in the parser so the conclusion of this
[00:43:59] stream I'll be right back guys I'm just gonna go grab some coffee I'll be back
[00:44:04] in like 10 or 15 minutes so don't worry you'll get a notification but it'll have
[00:44:07] a different title in it so what I am about to do is is what I've concluded is
[00:44:14] that the expect is not giving us a level of granularity that we need even though
[00:44:19] it's this really wicked awesome pseudo syntax for you know rendering peg
[00:44:22] grammars that it unless I have expect returning an hour error I will never
[00:44:30] have the ability to identify the exact character that a that a parsing error is
[00:44:36] happening I can give the general area and stuff but that's not enough to me I
[00:44:41] want to be able to have the exact character so I can highlight it in you
[00:44:46] know, whatever I'm writing. Go have a peek at pagan.dev. So those of you who are just
[00:44:54] coming here, go ahead and so yeah, pagan.dev will give you all that information. So that's
[00:45:04] what's going on. Greg, I'll be right back and we'll jump into the expect stuff. And
[00:45:12] And all we're really going to do is cause it to return a useful error so that we don't
[00:45:19] have useful errors for parsing functions but yet not have useful errors for expect and
[00:45:26] check calls.
[00:45:27] I think actually that I'm going to try to make the, well, I'm going to put expect and
[00:45:35] check are both going to change their function signatures, which is, that's like a breaking
[00:45:38] change.
[00:45:39] And so we're still working on the alpha 1.0 in case you're wondering.
[00:45:42] So, yeah, what am I doing?
[00:45:46] What is this for?
[00:45:47] I'd rather not go into depth on that right now, but I tell you what, I will promise you
[00:45:54] a video on that at some point where I can go through the overall approach of Peggin
[00:45:57] and why we're doing it so that there's just one video that I can tag out there and you
[00:46:01] guys can go look at it, okay?
[00:46:02] But the bottom line is this.
[00:46:05] we are creating a system where all things can be broken down into their abstract syntax trees
[00:46:11] and then once you have anything as an abstract syntax tree you can combine and alter and program
[00:46:19] you can program those things you can think of sort of regular expression substitution on steroids
[00:46:25] and and when you combine those things you can do whatever you want it makes everything very
[00:46:29] powerful so every pretty much every form of communication on planet earth is some form of
[00:46:34] of grammar and we found out yesterday that one of those grammars is actually
[00:46:38] musical notation so the idea of embedding musical notation within a
[00:46:42] markdown file that could be played you know that I mean they're really crazy
[00:46:48] amazing thing about this is if when you break everything down into a CST you
[00:46:52] could create an application that has some sort of vocal processor that can
[00:46:56] read you the entire markdown file and then sing you the song and nothing can
[00:47:03] be processed until you break it down into a grammar, and this is why people like Chomsky
[00:47:10] have equally given attention to natural language grammars and computer language grammars, because
[00:47:15] they're all the same.
[00:47:15] So if you really want to get into computing and making things work and happen and integrate
[00:47:22] them, you have to break things down fundamentally into their smallest parts, and that is what
[00:47:29] this is all about.
[00:47:30] We're creating, hopefully, a universal, just for me anyway, syntax to represent grammars
[00:47:38] in general, and then those grammars can be combined.
[00:47:40] So one practical example of that is, say, you have a JSON file and a YAML file, and
[00:47:45] you want to combine them in a way that maintains the comments and whitespacing and everything,
[00:47:48] and then you want to generate a new file of either type.
[00:47:51] That operation cannot be, that procedure cannot be fulfilled without turning both into an
[00:47:59] abstract syntax tree and then combining those things and then rendering the
[00:48:02] resulting abstract syntax tree through programming that that you know walks
[00:48:06] through the tree of nodes in a you know in a rooted node list which is the
[00:48:10] classic you know data structure from data structures and algorithms then then
[00:48:15] you can go ahead and render that this is how the web worldwide web works it's how
[00:48:17] word processors works it's how conversational assistants work is how it
[00:48:21] all works all right inferior hell of
[00:48:25] him talent I know you're dusty I'm just
[00:48:29] having fun you know you know that to me
[00:48:32] languages are about being practical but
[00:48:35] I do think that that's a fun a funny a
[00:48:37] funny little side note and it only comes
[00:48:39] up when people attack go as a as a you
[00:48:42] know a quote-unquote half-assed language
[00:48:45] okay I'm going to take
