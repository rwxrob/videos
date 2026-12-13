# ⚡ How to Parse or Split a String in Go Without Regular Expressions (Test-First)

Walks through parsing a Kubernetes-style user@cluster string in Go, starting with strings.Split and later switching to strings.SplitN to handle extra at signs, with a switch on the number of parts to handle missing values. The function is built test-first with Go example-based tests that are rerun automatically using entr, with detours into vim-go setup, doc comments and code navigation in Vim.

A messy video with a common need from a lot of code.

Chapters:
0:00 The parsing problem and example-based tests
3:56 Rerunning tests on file changes with entr
6:27 Stubbing the function with named return values
10:27 Writing the first failing test
11:30 Finding strings.Split
13:43 Installing vim-go plugins and tools
17:10 Reading Go docs from inside Vim
18:30 Missing at sign and index panic
22:38 Handling empty and cluster-only input
29:01 Cleaning up with a switch statement
30:32 Handling extra at signs with SplitN
34:14 Why there are no asserts
35:24 Documenting the function and its assumptions
38:58 Edge case tests as documentation
43:57 Jumping to definitions and back in Vim

`#golang #go #programming #testing #vim #tdd #codingforbeginners #tips #coding #cli`

## Category

Science & Technology

## Transcription

[00:00:00] All right. So we're going to do a long form video today. This is a very simple thing in Go that we're going to try to accomplish. We're going to be parsing a cluster name and a user ID for that cluster. And the concept of a user in Kubernetes is complicated and I don't want to get into it.
[00:00:17] So as far as we're concerned, all we're looking at doing is taking what looks like basically an email address, say rwxrob at dev, rwxrob at inf, at prod, whatever.
[00:00:30] And we want the option to be able to also do just dev inf for prod and have it infer or prompt for the username.
[00:00:40] So we're going to be writing just one of those functions.
[00:00:43] in today, the first function is going to be is how do we parse, you know, how do we get these,
[00:00:47] these data fields from this thing? It's a relatively simple thing to do. Anybody that's
[00:00:51] done any show, um, or said anything to be like, why are you doing a whole video on this? Because
[00:00:56] some of you who don't know go very well, and this would be a time to talk about how to do that. So,
[00:01:01] um, let's start by talking about how to set up a, um, a test and a module. We're not going to
[00:01:08] cover that right now. Just know this is in my lab. You can go back and look at this. Um, I've
[00:01:12] already got a go module set up. Um, here was a go mod init. And so this is a module in its own
[00:01:18] subdirectory of a, of a get repo, which is unusual, but it's because we're doing it in the lab. I
[00:01:22] talk more about that in the lab video. Um, but so here we have util underscore test. So the first
[00:01:28] thing is underscore test. Go is the idiom used by go to put test code in. So we have these inline
[00:01:35] inline tests that we can write. And, um, and we're going to use example-based tests, which in a
[00:01:42] nutshell are very simple. Example-based tests begin with example. They always have an output
[00:01:48] colon. God, I've forgotten the colon so many times I can't tell you. You can also do unordered
[00:01:54] space output, in which case each line will just be checked that it exists in any sort of order.
[00:02:01] So if you have something that's doing randomization or something, a lot of people don't know that.
[00:02:04] People know about testing and they know about example-based testing and they don't know that
[00:02:08] There's another option here called unordered underscore output.
[00:02:10] We're not going to use any of those, but just to know that you have a function, you have
[00:02:16] an underscore test.go file, you have an example, whatever, and you have this.
[00:02:20] A lot of people that are getting into GoTesting will see testing here.
[00:02:23] A lot of people that write Go don't even know ExampleTest exists.
[00:02:26] I'm not going to make a huge case for it now.
[00:02:30] Just know that if you're, in my opinion, if your example-based tests also double as documentation
[00:02:35] and can be run by the end user.
[00:02:37] And they're very easy to read and understand by everybody.
[00:02:39] So a lot of people look down on them
[00:02:41] because they're not, you know, fancy-ass testing.
[00:02:43] And just consider that.
[00:02:45] Please consider it.
[00:02:46] It's so much easier.
[00:02:47] So this is a leftover test from another lab
[00:02:50] that I was doing before.
[00:02:51] And we're going to go ahead and do test-driven development
[00:02:54] by writing our tests first.
[00:02:56] So example, what are we going to call it?
[00:02:59] This second part is the name of the function.
[00:03:02] I'm going to call mine parse target.
[00:03:05] And we just have a standard function, and I'm going to add output here, and just put something.
[00:03:13] And that is a test right there.
[00:03:16] So as far as tests go, that qualifies.
[00:03:19] In fact, I can now run the test by doing go tests, and it will add it to the list.
[00:03:24] This is running, of course, all of the tests in the suite here, which includes anything that begins with the example or the other ones.
[00:03:32] so it's downloading the dependency the yaml stuff or the other tests if i just want to run the test
[00:03:37] for that i can do dash run and i can use any valid regular expression to test it usually
[00:03:43] you can just write the keyword in this case parse target which is scoped to this particular repo
[00:03:50] and it will only run that test i can do a couple other really cool things
[00:03:56] with this, uh, when doing, uh, test-based stuff. So one of the things that my favorite thing to do,
[00:04:01] um, is to start up a new window and type test here for Tmux. Uh, so this is my test window.
[00:04:07] And then to start up, um, ENT, oh, is it EN, uh, ENTR. And so what does ENTR do? Right. I'm going
[00:04:16] to, I'm going to show you this. So VIC, I think it's, uh, GOTT. Yeah. Oh no, that's on change.
[00:04:24] i have a different one okay i actually did a whole video about this um so i'm going to try
[00:04:28] to remember it offhand but so entr runs whatever the program is that it's detected so we're going
[00:04:34] to do uh go test dash run um but it it only runs one thing um so one of the the ways to cheat is to
[00:04:44] put it in bash uh dash c um since it's only going to run the one program so we're going to bash dash
[00:04:51] I think that's right. I don't remember. We're going to try. So go run and then, was it parse
[00:04:57] target? Target. Now we run that. It's like, oh, it needs a list of file names, right? So we need to
[00:05:03] send it some file names. So the easiest way to do this, if you just want to write the name of the
[00:05:08] file, you can just do three of these and you can just type the file name if you want. And that will
[00:05:14] only check for the change to that one. But that's not really what we want. We want any change to any
[00:05:19] file in this directory or below. So we're going to actually do the other case of this. There's
[00:05:24] lots of ways to do this, but probably the easiest is this. So find dot, and then anything with star
[00:05:31] dot go, any of the go files change, then we want to rerun our test. So wait, did I do that right?
[00:05:39] I think I did it wrong. I think it's like this. Yeah. Okay. So, so what is this doing? Actually,
[00:05:45] it would be really nice if it cleared the screen every time, right? So let's do that. Clear colon.
[00:05:50] And that's why we put bash-c. And now this test is running anytime anything changes. So we can go
[00:05:57] into the util test and go make a change. And we can say fmt.parentaln. It has to be standard out.
[00:06:08] and we can type something, and my test, oops, I'm a huge fan of backticks, just because they're
[00:06:15] easier to read, they're the same, they're just, and also you can use library, so there's our go
[00:06:20] test is passing, and we can go back, and we're good to go, so now it's time to start writing
[00:06:27] some tests, right, so we, let's go ahead and stub a function, the parse target function, right now,
[00:06:34] there is no parse target um and we're not calling it so it doesn't matter so but let's go ahead and
[00:06:40] stub it let's do um i mean it could be in its own um file but we'll just put it in util.go anyway
[00:06:48] it doesn't matter uh so funk uh parse uh target um and it's going to take uh what's it going to
[00:06:59] return parse target, um, uh, okay. So we want to return, um, we want to return the username and
[00:07:14] the cluster name. So we'll put you name, CL name, and both of those are strings. This is go, if you
[00:07:22] don't know, um, and we're going to pass in, we're going to pass in a very simple string, uh,
[00:07:29] and a lot of times you'll see people will put in a string here. Um, I, I like in a bit better
[00:07:36] than that's, that's just my style. Um, and so by the way, please don't chat about anything once
[00:07:45] we're recording, unless it's about the topic at hand just for now, that'd be appreciated. Thank
[00:07:49] you. Uh, we're going to write some code here, but let's first of all, get this to work. This does
[00:07:53] not work as it stands. So we're going to return. Now you could, these are, these are, since these
[00:08:00] are named, I don't have to actually name them. I can just do a return. So that is actually valid
[00:08:08] code. And we just do this. You name, these are also instantiated by the way. So I could do you
[00:08:16] name equals user because, because the names are included in the return list. They get,
[00:08:23] those get in those get defined automatically by go uh so it's a cluster and so now what we get
[00:08:32] um in our parse target and actually i mean if we wanted to not have to close it and open all the
[00:08:37] time we can put uh here we can put util.go and we can open up a new one and we can make this one
[00:08:44] oops is it already 210 damn uh util underscore test dot go okay so then we can do open this up
[00:08:55] ah all right um all right so so what's up with our test is our test still working okay let's
[00:09:03] make this actually do it. Um, so let's say, um, uh, you, let's see, you name comma CL name,
[00:09:15] uh, equals. And because we did util underscore test is our package. We have to qualify the
[00:09:22] package. So util dot parse target. And I, I could use the, all the L completions is the
[00:09:29] omni complete if I wanted I'm not I don't always use that but I could I don't even remember a lot
[00:09:34] of times um parse target um and and then what uh we'll just say blah for now and we'll go check
[00:09:46] our test okay so uh-oh it's undeclared okay so we got to fix it uh we haven't printed it right
[00:09:52] so FMT, and we can actually print both of them next to each other. It does need to be println
[00:10:00] instead of print, because it needs that line return at the end to parse it. The reflection
[00:10:03] that uses the test suite needs it, so we got user and cluster, all right, so if we wanted to make
[00:10:09] this pass, we can put user and cluster here, user, cluster, and we got our pass, okay, so,
[00:10:19] but that's obviously not what we want. Um, uh, you know, if, um, so this is the part where you
[00:10:27] could actually write several, you know, combinations. Let's do that. So let's start
[00:10:32] with a simple one. Let's say we want, um, our next Rob at, uh, my cluster, how about prod?
[00:10:43] All right, so that's one of the options.
[00:10:46] I mean, we could do it more generically.
[00:10:50] A user, user one, how about that?
[00:10:54] User one at prod.
[00:10:55] Now my test is going to fail.
[00:10:58] It should fail.
[00:11:00] It doesn't fail.
[00:11:01] Oh, no.
[00:11:02] Okay, so this should be user one at prod, right?
[00:11:09] So let's force it to fail.
[00:11:10] All right, now it's failing.
[00:11:12] okay so so now you know we've got stuff to implement here let's implement this first use
[00:11:16] case pretty quickly um so we'll go to one and we have these default values but we really don't want
[00:11:24] those again that value has already been predefined so we really don't need it um and now it's time
[00:11:29] to split
[00:11:30] and i'm gonna look it up um but i wanted to remind myself a little bit
[00:11:37] and we're going to use a switch statement here too okay so um we need to split this string up
[00:11:47] right so in so we need to split up in right so we could do an internet search i'm going to do
[00:11:54] the kind of things you would do how do i split a string in golang this is this is uh an internet
[00:12:03] search. This is not ChatGPT. I don't have that activated right now. ChatGPT would probably show
[00:12:09] you the same thing. There you go. So a couple of pages and we've got it. Golang splitting a string
[00:12:15] using, so which split do we want? Do we want to use this one? So strings.split that resplits it
[00:12:20] on a comma. Do we want to split end functions? So like if there's more stuff in there. So do we
[00:12:28] want both of those? Let's try them, right? Let's try the easy one first. I'm deliberately
[00:12:33] doing it this way so let's do uname comma cl name well let's first of all let's see how many
[00:12:40] how many is this going to return and what does it return right strings dot split well
[00:12:44] let's try that let's try it let's see if we can do this right i know this is not going to work
[00:12:48] but let's try it strings dot split and we want an uh the string so in comma and then it's a we
[00:12:57] want to split on at sign. Um, and I'm using again, backticks. I'm a fan of backticks instead of
[00:13:05] double quotes. I just don't like reading double quotes. Um, that's a personal thing. So how's our
[00:13:10] test? Well, okay. No new variables on the left side of blah. Now you can actually put this test
[00:13:16] output on the same pane. Uh, I tend to have a separate window for it because it usually can
[00:13:20] fill the whole screen. So especially when I'm doing this, uh, so I'm just, by the way, I'm just
[00:13:24] control AAing back and forth. Um, and what do we have here? We have, we have, it's, it's not
[00:13:30] splitting, right? It says, nope, there's no new variables on the left side of blah, assignment
[00:13:34] variable, two variables, but string returns one variable. What does it return? Well, let's go look
[00:13:38] and see what it returns. So I hover over it and I'm going to do shift capital. God, I can't even
[00:13:43] remember K. I do, did I do it right? Uh, that was, that was bad. Oh boy. All right. We're going to
[00:13:51] have to pause the video i don't have any of the go tools installed because i just installed the
[00:13:56] stuff so uh we're gonna have to do plug install yeah i need to solve my you guys get a bonus
[00:14:02] content you get to see me install my vim plugins um so i did colon uh plugin install
[00:14:08] and unfortunately revive not found installing so we're going to be sitting here for a little
[00:14:14] bit while installs all the go stuff um and let me let me talk about what that means while that's
[00:14:19] happening um so this is really separate video content but i'm going to review it again uh if
[00:14:27] you skip past this if you've already seen this in another video because i will make another video on
[00:14:31] this so my vim rc has uh the go stuff in it so uh vim go do go install binaries um it's supposed
[00:14:39] to do all the installation by default um when it when it installs the plugin but and that's what
[00:14:46] it's doing right now the problem is is that this all these plug lines don't get run until you do
[00:14:51] install plug for the first time and and i did not do that because i just barely installed my my dot
[00:14:56] files so it's now in the middle of doing that and these these do take um quite a long time to install
[00:15:04] uh so we're getting those it's no longer than it would take you to set up like um you know go land
[00:15:12] or VS Code running Go.
[00:15:14] So that's what it's doing right now.
[00:15:17] We'll talk about a lot about how to set up MIM
[00:15:20] for Go development when we do the 12-week series
[00:15:24] on getting started with Go for Enterprise
[00:15:26] beginning in January of next year.
[00:15:30] So it's still a long ways away,
[00:15:31] but I'll be doing a lot of programming
[00:15:32] off and on during co-working days like I'm doing today.
[00:15:36] But if you want to know why I generally
[00:15:38] don't do a lot of coding, I made a video about that.
[00:15:40] You can go watch that.
[00:15:42] so we're waiting for this stuff to install go link ci linter comes in um there the other thing
[00:15:50] that you might want to to include since we're doing this is ale uh ale is going to get us the
[00:15:56] the line uh the course sort of gutter um you know notation that shows us something's wrong with a
[00:16:03] line in real time um and then you don't necessarily have to run your test um but we're still kind of
[00:16:11] waiting for all this to finish um some of it might be actually already enough we might be able to go
[00:16:17] for it um you can always come back by the way if you accidentally error out of here um and it's
[00:16:24] not completely done doing all this install uh you you can do that um it's still doing more though
[00:16:30] you can see some of the other ones are coming in um it's putting a bunch of binaries and i'll show
[00:16:35] the binaries um that it's putting in is putting in uh dot local slash bin it's loading up see all
[00:16:41] these these are all the binaries that are used by vimgo uh either directly or direct indirectly
[00:16:46] including the language server people ask all the time does go have a language server the answer is
[00:16:50] yes it had one way before it was built into neo vim uh it had its own language server and like in
[00:16:57] 2013 it had its own language server so because they people wanted it um looks like it's done
[00:17:05] okay finishing done okay that didn't take too long but i mean it's not you know it did take a
[00:17:10] while so all right so now let's let's actually restart here um the reason i did that is because
[00:17:16] i i caught see now it has a little oh no you have a problem here right see the little the little guy
[00:17:22] the little it's going crossbones also k you see how down below it tells me what's wrong
[00:17:27] it wasn't doing that before um it was now it's telling me the exact error i don't even have to
[00:17:32] look it up right but if i want to look up the syntax of split i get on get my cursor on top of
[00:17:37] it and i do shift k and i get you know something better right so now it actually the shift k is
[00:17:44] aware of the syntax that uses go doc and it shows you the doc pretty damn cool right and so now we
[00:17:50] have the split screen we can see that s is the string and the split is how many and it's going
[00:17:54] to return a slice of strings. Or you can do equivalent count minus one if you want. So we
[00:18:02] just push enter, go back out of there. So that's what we're going to get. So we actually have to
[00:18:08] need to use an array here. So we can say, I don't know, we could say, I don't know, what should we
[00:18:16] say? Out? We should say, how about F? It's not uncommon to use really small variable names based
[00:18:23] on the scope um so f it says oh you're not using f uh then you can say you name equals now this
[00:18:30] this this is the part that gets kind of crazy and i'm just going to write it wrong first so
[00:18:35] you name is already defined up in the return value so during f zero i mean those of you code already
[00:18:41] know this is going to have a problem right because what happens if there isn't one it's going to get
[00:18:45] you an index error right so but let's actually write the test case for that um so so so so where's
[00:18:52] our test here we go our path our task our passes our thing is passing um okay so this is this is
[00:19:01] working for our one use case right well we have lots of use cases so let's check our other use
[00:19:07] cases so let's go back to four go check those out um now you could make and there's many ways to do
[00:19:15] this one of the ways could be adding so you could just change just yank this whole thing so by the
[00:19:20] way, once we're now aware of Go, I can do this. I can do Y-A-F, and that'll yank the whole entire
[00:19:27] function. And then I P, and I can paste that whole function down here. And then I can go to parse
[00:19:33] target, and now I can qualify it. I can say no user. And you want that to be lowercase, at least
[00:19:40] the first word, because that's part of the idiom. So now if we do this, we get rid of this, we'll see
[00:19:46] that um it is not what we want and it'll give us the error that we are trying to get
[00:19:53] it should get it anyway oh well actually we told it that we wanted only parse target
[00:19:59] and uh it's passing because it's not running our new one example parse target no user
[00:20:06] uh is is not working because it's not calling maybe it maybe oh because it's got an ad sign in
[00:20:14] hmm there we go that's what we want we want that big ass panic there um all right so that's like
[00:20:22] i can't do it i'm trying to access things that don't exist okay we wanted that error all right
[00:20:26] so we forced that error now this there's a there's like a design consideration here do we want to
[00:20:31] have a bunch of independent tiny little you know um you know things or do we want to pass a whole
[00:20:38] bunch of different possibilities, right? Uh, that's really up to you. I, I tend to like having,
[00:20:44] even though it's redundant, uh, I like having redundant, um, examples so that they pop, they
[00:20:49] show up independently in the documentation, but you could put a loop here and then just loop
[00:20:53] through all the values, right? That's also a possibility. Um, and I mean, if I was going to do
[00:21:00] more than this, which we kind of need to do, right? Um, so let's actually go ahead and add it right
[00:21:07] now so yaf we're downloading that whole function i mean we're copying the whole function and we're
[00:21:13] going to come over here and we're going to do example parts target no user let's do no cluster
[00:21:17] which is a this is not supposed to happen right this is supposed to crash so we're going to say
[00:21:24] um uh user uh user one right now that should yeah that is a no cluster sort of situation
[00:21:36] um so the this actually the proper behavior there is for it to return a user one uh because it
[00:21:44] thinks that the cluster is there unless it has an at sign right and then we have yet another case
[00:21:49] uh where we need to get um uh we have actually no cluster let's put these both in the same test
[00:21:59] let's put a no cluster here um that this is also a no cluster right um and i mean this is kind of
[00:22:08] two tests in one i don't like it i don't like it you know why because it's yeah why af one thing
[00:22:16] let's do separation concerns i i would much rather see this kind of stuff than you know no cluster
[00:22:23] but has at that, but, um, with at sign. I don't know. It doesn't matter. All right. So
[00:22:38] I'll go to R2. Okay. We still got that other error. Um, let's see if we can fix that error
[00:22:45] first. Okay. So you can actually individually, all of these are being run because they all have
[00:22:48] parse target in the name, um, which is good. So we want to get rid of this panic. Uh, the reason
[00:22:54] the panic is happening, if you know, go at all, you immediately know what's going on here. Um,
[00:22:59] we are, uh, telling it that we are expecting it to have two fields, but we know for a fact that
[00:23:07] it does not have two fields. Right. Um, and this gets kind of interesting because if we could use
[00:23:15] split n here, right? And until we want two fields, let's see what happens there. Does that fix it?
[00:23:23] Probably not. No, it does not fix it. Error index out of range. So if it has less than two,
[00:23:31] it's still going to be a problem, right? Split n isolates it down. I'm kind of getting ahead of
[00:23:35] myself, but that's going to get rid of a problem we haven't hit yet. So we actually need to do a
[00:23:41] test here, right? So we have to say if, and this is where the switch kind of comes in. So if the
[00:23:49] length of F is greater than zero, actually, if it's zero, what do we want to do? Do we want to
[00:24:00] have an error? Or do we want to just return empty values? Probably want to return empty values,
[00:24:05] right? So we could do this. If the length of value of F is zero, go ahead and bail.
[00:24:11] and return, uh, just return, right? So, so let's make a test case for that.
[00:24:21] Uh, what is the test case for that? And you can say no user, uh, you can say, okay, Y-A-F.
[00:24:30] we could say empty parse target um uh nothing parse target you know nothing at all then what
[00:24:43] right what would that be actually how do we how can we fix our test so it just tests this one
[00:24:48] let me go to our three eight we do it looks like it's doing a bunch of tests all at once
[00:24:52] um all right let's change our test case let's say we only want parse target nothing
[00:24:59] really to change this back i always forget parse target underscore nothing all right so
[00:25:06] still not working so let's figure that out uh parse target nothing parse target blah blah so
[00:25:15] That's blowing up, right?
[00:25:16] One, sorry, if the length of 0 is return.
[00:25:20] Oh, sorry, the length of in.
[00:25:26] Yeah.
[00:25:29] Actually, you know what we can do?
[00:25:33] We can put this first, right?
[00:25:37] We can put that first because that's like, you know,
[00:25:40] we want to error out really quickly on that one.
[00:25:42] So I go to 2 here.
[00:25:45] got nothing user one okay so it should have got it says it wanted users one that's because our
[00:25:53] test is still wrong so in this case we want it to be empty and that will be a successful test
[00:26:00] strangely enough so there we go we're passing um let's actually break something else so
[00:26:06] do we have a specific one we want to break let's see what's next so we have no thing what what if
[00:26:14] we have, what if we just have, I mean, so everything else is, it has at least one, one character,
[00:26:20] right? Um, if we have anything at all, we're going to assume it's a, we're going to assume
[00:26:26] it's a cluster, right? Um, I mean, that's what we're kind of doing. We're assuming it's a cluster.
[00:26:33] We, it's either, either it has added the front or it's just, or it's just the cluster name. If
[00:26:39] it's by itself it's a cluster name right because we're going to infer the user uh we're going to
[00:26:45] infer infer the user we're going to make user i mean it we could if it's by itself we want it to be
[00:26:51] a user no if it's by itself we want it to be a cluster right okay let me let's just run them all
[00:26:59] again all right so so where are we um actually we got too many things crashing so this is actually
[00:27:07] something I always do. Um, I'm going to comment out the test code rather than isolate the tests
[00:27:12] and, and, and we'll come, come back to it. We had those, these ones are all working. So let's,
[00:27:17] let's, let's isolate the test. There we go. So everything's working. Now it's like expose our
[00:27:21] test cases one at a time. So, um, if we just have one thing, then, uh, we want just cluster, right?
[00:27:30] So we should say, no user, we should say just cluster.
[00:27:33] And that should be prod.
[00:27:36] And we know this is going to fail, right?
[00:27:39] So let's do that.
[00:27:40] So what does this code look like now?
[00:27:42] It's getting a little bit ugly.
[00:27:44] I'll add the right spaces out.
[00:27:46] So we have the split.
[00:27:48] So now what?
[00:27:50] So now we can say if the length of F is greater than 0, is greater than 0, then what?
[00:28:01] The length is greater than 0, then we have this going on.
[00:28:06] I got a message I got to go answer.
[00:28:07] So you name equals F0, and this one equals F1, right?
[00:28:12] That should cover us, except for this one here, right?
[00:28:19] so we actually have kind of a sub case um if the length of f which we could actually do this we
[00:28:26] could say uh fl or lf length of f if you want it's not that expensive to look it up because it gets
[00:28:34] in line by the compiler but if i mean if you want it to you can do that so you can do lf so if lf is
[00:28:41] greater than zero there's actually a better way to do this which i'll show you in a bit um lf um
[00:28:48] is greater than one, then that means we've got enough stuff to do. And that's pretty intuitive
[00:28:56] just by looking at it. And let's just, let's check our tests. Okay. Our tests pass, right?
[00:29:01] Okay. So this is pretty ugly though. So let's introduce you to the switch statement where you
[00:29:08] don't have to write length of F one time. And this is what we're going to do now. So switch
[00:29:13] length of f. And we're going to put a block here. And we don't need this anymore. And now we can say
[00:29:23] case is 0. Case the length is 0, do this. Case the length is 1, do this. Case 2, do this.
[00:29:33] And default, do this. Then is, yeah, there's a couple of weird cases there.
[00:29:43] This is my particular favorite way to do this.
[00:29:45] So if it's zero, so for some reason we tried to split
[00:29:51] and we didn't get anything,
[00:29:53] the cool thing about this is it actually takes care
[00:29:56] of this other case.
[00:29:57] So we could actually just do return here.
[00:30:00] I just think it makes the code a lot easier to read.
[00:30:03] And then case one, if there's only one thing,
[00:30:09] then we have clName equals F0.
[00:30:14] If there's two, then we have the uname equals F0,
[00:30:21] and the clName equals F1.
[00:30:27] And if it has more than that, that's actually an error.
[00:30:30] So we have to decide what to do with that.
[00:30:32] And the way to fix that is to get rid of the default, actually.
[00:30:39] and to say you should never have more than two things and the way to do that is to use split
[00:30:46] n instead split n is guaranteed and this actually is going to fix a bug um that we might have and
[00:30:54] this is not this is one of those edge cases um that did you you you would not realize so
[00:31:02] let me let's actually create a test case for the for the mistake um because i know about it
[00:31:07] so so here we go so we have just the cluster and our test is working um we could have a yaf grab
[00:31:15] this function again make another copy let's say um i mean we have the username already uh that one
[00:31:23] worked um we need a adjust user but let's say um uh cluster uh with this is a very educated right
[00:31:34] with at sign now i don't know why but what happens if you have a cluster that's got an
[00:31:38] outside in it prod at location right what do you get now this is a mess this is a weird one right
[00:31:49] in fact i kind of think that the use of assuming that that this assuming that you have that the
[00:31:56] the ad sign is the thing it assumes that you can't have at signs in your in your name um so
[00:32:03] but strictly speaking um this is a case where you would do it so you user one at this is a very edgy
[00:32:11] case but what would this be right you would get the wrong name so let's say somebody actually um
[00:32:20] does this kind of thing um you'd see it wanted prod and it got the wrong thing right uh what it
[00:32:27] really should be the output here should really be uh prod at location and that's not going to work
[00:32:33] right why because it's not parsing it right it's like first of all we're only parsing two things
[00:32:40] well there's another case here right uh there's a default here and we can just do println actually
[00:32:48] let's do log uh if i do log all the time log log dot print ln uh uh made it um and and and and and
[00:33:01] we can print uh print all of f here and that'll actually log uh let's go to two now if you get
[00:33:08] there see it says made it so we have user one prod and location that's how you can do some debugging
[00:33:13] by the way, turn the logger on. Um, and you can see that it, it's overly parsing. It's overly
[00:33:19] zealous, right? So, so this is the kind of thing that would be mixed, but this is going to be fixed
[00:33:24] by SprintEd. So it's just, I don't know how, you know, sticklery you want to be about it, but
[00:33:29] that actually fixes the problem more or less, right? Because it's, uh, you know, it's parsing
[00:33:38] the right thing it's actually not getting to mated anymore because it's still two it's just
[00:33:43] parsed two things and it put all of the rest into the single into the one um and and that's it we're
[00:33:51] done so we can go to four we can come over here we can say uh user one uh and then product location
[00:33:58] and we should probably that should all of our tests should pass okay so that is a pretty basic
[00:34:05] thing in go to do um that is all the code you need to do to do a basic parsing um any language
[00:34:12] will have you you know being able to split a thing is a pretty basic thing um but i figured
[00:34:18] i'd go ahead and cover it um why not assert why do you use fmp print we covered that already
[00:34:24] uh assert is not a thing in go we're using example-based testing and uh we're not using
[00:34:36] any of the third-party libraries which are completely unnecessary um for this kind of thing
[00:34:41] so that's why uh there's there is no assert in go there is there are stuff you can do with the test
[00:34:48] with it with the there's two ways to do testing you can use the testing um package uh or you
[00:34:54] use the uh example you know you can use the example based testing that's built in and uses reflection
[00:35:00] the advantage of this is that you get automatic documentation for your stuff so let me give you a
[00:35:05] sense of that go uh doc uh well this one you don't get to see you can see runnable examples if you
[00:35:13] use example based testing so um that gives you something to go search for if you want to search
[00:35:18] search for that. So that's what you would be looking for. The difference between you name
[00:35:24] equals X, you name equals, and you name equals CL name equals X. But you can't tell the difference
[00:35:31] between you name equals X. Right. This, this particular case has a kind of a flaw with the
[00:35:40] assumption which is that you if there is only one thing you don't know whether it's a a um if
[00:35:48] there's only one thing then it's automatically assumed to be uh a cluster name and the username
[00:35:57] is blank so there this so actually let's let's do that let's let's document it right so uh parse
[00:36:04] target, um, parse target, uh, parses, uh, an input string containing, containing, uh, the cluster
[00:36:16] name and optional, uh, user for that cluster, uh, separated by an at sign. And, um, there we go.
[00:36:33] uh if uh let's see if uh that's it so yeah i mean if you put an add sign in your in your cluster
[00:36:46] there is a case uh note uh that clusters are generally assumed to not have at signs in their
[00:36:58] names, but if they do, the username is required to parse them correctly. So that's it. Not the best
[00:37:18] of all, but how you doing, Micro? Um, so yeah, so that's it. Uh, this is a case where the use case
[00:37:28] for this is K log in space, uh, prod K log in space user at prod. And that is it. So there is
[00:37:38] no additional requirement to have that. Now we could, we, if we said user at then, and we wanted
[00:37:47] to use the default cluster. So the default is the cluster must always be provided, right?
[00:37:51] The cluster name
[00:37:57] is always required.
[00:38:02] And just in case you're wondering, by the way, did you see
[00:38:07] what I just did there? So GoPLS has built-in
[00:38:11] support for comment formatting. So if you're on here,
[00:38:15] you can do gw and then up bracket or whatever left bracket to do that thing so you can get you
[00:38:23] can get your stuff to look really good and pretty and stuff and you see godoc now it'll show you the
[00:38:27] godoc for uh for this particular thing uh parse target so you can do godoc-l all will give you
[00:38:37] the the documentation gets built in automatically um that's all on that one i i gotta go do some
[00:38:43] other stuff. But if you have any other questions about that, let me know. If you want to put any
[00:38:48] comments in the stuff below, please let the comments in YouTube. There's always debate
[00:38:54] about how to do it better. But I just wanted to give people a very easy idea. Before we leave,
[00:39:01] though, let's actually uncomment these other edge use cases. So this is really important that people
[00:39:06] see, um, uh, let's see, um, no, no cluster. Uh, so, uh, let's see. Uh, let's see. No cluster
[00:39:20] interprets, uh, takes, uh, assumes, uh, user is cluster. And the cool thing about this is that
[00:39:33] would go straight in the documentation example so they would see it and they would know and they
[00:39:37] would say that's not right that's weird but we want that right we want them to see that that's
[00:39:42] part of our business logic our business logic is deliberately kind of you know i deliberately made
[00:39:49] an example where i put um uh the username and it's like it's going to try to find a cluster name
[00:39:55] my name user right um and actually you know we could say you could even you know do a print app
[00:40:03] here. Actually, don't even need that, really. We still do println and then do user and then
[00:40:12] cluster. Whoops. You can do cluster here. Uh-huh. So, and there we go. User, cluster, cluster.
[00:40:26] Yeah, that's kind of a problem, huh? I mean, or we could do printf here. Let's do printf. That's
[00:40:32] better yeah you know why because we can actually do quote so yeah let's do q here uh cluster
[00:40:41] q q is an automatic quoting uh that's built in we do probably if you got to put an end though
[00:40:47] which means you got to use double quotes instead of single um now we can do you know the standard
[00:40:53] stuff seal name and there you go now you can see that this that's actually very specific i'm going
[00:41:02] to go cut and paste this out of there and put this in my test so now my test will pass
[00:41:09] and we're good so now our last test um what if the user puts an add sign this is an absolute
[00:41:18] fail this should not work um but i don't i don't know how we should fail this situation let's
[00:41:28] actually see how it's failing right now it's passing right now it's it's saying that user one
[00:41:33] and that there is no cluster name the cluster name is actually empty so this this is actually
[00:41:38] a valid use case um so we're gonna be very explicit here and print this out and the answer
[00:41:49] should be and by the way you see how much easier just to write the test if i was doing all of this
[00:41:55] by asserting values and everything,
[00:41:56] it would be so much harder than to just test the output.
[00:41:59] So again, user-based testing is so much better in my opinion.
[00:42:04] You see here it's user one.
[00:42:06] So we can go in here and can say user one with no cluster name.
[00:42:10] So this is a very, again, it's super easy to read the test.
[00:42:14] I'm going to say this again.
[00:42:15] Use example-based testing first.
[00:42:19] Default to user-based testing
[00:42:21] because you get simplified testing that's easy to read that just uses standard out just like
[00:42:27] you're writing print statements because you are writing print statements you get stuff that
[00:42:31] automatically gets documented in all your documentation so you tend to write tests that
[00:42:36] are human readable and understandable instead of these really complicated obfuscated tests that are
[00:42:42] going to take 20 minutes to figure out what it's even testing so and and three you get you know
[00:42:48] you get this built-in ability for other people to expand on your tests without having to fully
[00:42:56] understand your really complicated single test case. They can just go in there and they can
[00:43:01] modify the one you have, change the expected criteria in the output, and boom, they're good
[00:43:06] to go. So it's actually easier to expand and add new use cases by other testers. Lots of strong
[00:43:12] reasons to use that um so here we go so now we pass again and we've got multiple test cases and
[00:43:20] they're all covered here and they're all included in the documentation uh which you can go look up
[00:43:25] on go.dev or whatever um the the examples do not show up in the command line because documentation
[00:43:30] obviously but they do i don't think they do i don't know go doc dash oh yeah they don't is it
[00:43:38] Does Godoc have something?
[00:43:40] I don't know.
[00:43:40] Let's go check.
[00:43:41] I don't think there's a way to print out the tests.
[00:43:44] Yeah, we've been doing coding.
[00:43:46] So command short one line representation source.
[00:43:50] I'm exploring symbols now.
[00:43:52] Show all documentation, symbol matching, changes.
[00:43:54] Yeah, it doesn't show that.
[00:43:57] So, oh, one other thing I wanted to show you.
[00:44:00] So while we're doing,
[00:44:01] you remember when we wrote our documentation on the utility?
[00:44:03] You see how this document is here?
[00:44:08] documentation is here when we are in our test code over here whoops right there we go um when
[00:44:15] we're in here uh we can actually test our documentation in here with yeah you guessed it
[00:44:20] capital k and it will pull in our documentation in real time and it will show all of that um
[00:44:28] so so there you go you see you got parses input and stuff and it tells you the exact
[00:44:34] documentation so that came so you get all that for free right um you can also look up the actual
[00:44:41] source code that was used uh with um god which one is it i can't remember i can't my my my commands
[00:44:49] are i can't remember edit which which is the one that looks it's been a while i'm kind of embarrassed
[00:44:55] um i can't remember it right now is it control is it control o which one is it control l or
[00:45:04] control gosh dang it i can't remember what's someone that looks up the source code
[00:45:09] i it's been a long time since i go to go i've been coding good the gpi stuff a lot and i haven't
[00:45:16] been doing this i need to figure out yet i'm i'm like totally spacing on it but you have to know
[00:45:20] this is like really important so control capital i can't believe my fingers don't remember it
[00:45:25] i guess because i'm doing a video of course um what's someone that looks up the source code
[00:45:30] and jumps around. Go to Definition
[00:45:33] and BIM. Yeah, what is it?
[00:45:33] What is it?
[00:45:35] I can't remember.
[00:45:38] Is it, is it, uh,
[00:45:40] I think it's, is it
[00:45:42] is it, it's not,
[00:45:45] I don't think it's GH.
[00:45:46] No, I don't, I don't think that's it.
[00:45:49] Is that it?
[00:45:51] No.
[00:45:54] No, it's, um, it's something else.
[00:45:57] It's something else. Um, I,
[00:45:59] it's,
[00:45:59] and you can, you can, you can, you can, it's, it's O or something.
[00:46:04] I don't think it's all pester, you know. Oh, that's it. Oh no, that's not it.
[00:46:10] I can't believe I can't remember it. I'm so embarrassed. Yeah. Well,
[00:46:16] just goes to show you I've been using, I don't use this very much,
[00:46:20] but this is how you bounce around between, uh, and it's, it's,
[00:46:24] it's n and p and o and i oh is it zero yeah is it control left bracket no it's not oh that's it
[00:46:35] yeah that's it i was i was doing i was doing the left bracket instead of the right
[00:46:39] yeah and j that's the one yeah thank you yeah um yeah that's definitely it it's actually no
[00:46:49] what's the one that goes back now it's like is it oh yeah it's oh okay all right all right you know
[00:46:57] so i i can never remember that one so my i i was pretty damn close it's control it's a vim thing
[00:47:04] uh i don't use alt for that ever no um yeah uh gd is the other option yeah uh i don't think gd
[00:47:13] does it oh gd does it i don't use gd i like gd but how do i go back so i have mine i have mindset to
[00:47:23] to to p no to o o goes to back ctrl o for me goes back ctrl o is the one that will back it'll go back
[00:47:33] in your list like while you're doing it'll continue to go back to your last thing um gd that's easier
[00:47:40] to type. I like GDA. I haven't used that a lot. So thank you for telling me about that.
[00:47:43] So yeah, again, I'm, yeah. All right. So here we are.
[00:47:51] He's going to quit the whole thing. Anyway, so if you're on here and you want to jump to where
[00:47:59] that code is, was written, I have control right bracket that goes there. And I totally
[00:48:10] forgot about that and now i'm probably going to use gd and if you want to go back though that's
[00:48:13] the part i always remember forget it's control is it control o or is it p it's o control o
[00:48:18] so control p goes there and control o goes back i i don't know if i even like those options now
[00:48:25] that i know about gd those of you who are mem pros even more than me are going to be like oh my god
[00:48:31] um uh control o basically remembers the last buffer you had open no matter what buffer it was
[00:48:39] and it goes back to it so these are these are bim isms that i have not really been using my
[00:48:45] whole life that's why they're so hard for me to remember anyway now you know how to do it so you
[00:48:49] can do shift k to look up what's what's going on there um and you can do a control right bracket
[00:48:55] to go to its source uh you can do control o uh to go back or you can do now they just learned gd
[00:49:03] to go to it, and then Control-O to go back, and stuff. So that's all stuff you can do. That's
[00:49:13] the end of that video. Leave a comment there.
