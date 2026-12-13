# Make Sure to go test -race if You Have Concurrency AT ALL

Explains why Go applications with concurrency should be tested with go test -race before deployment, despite the slower test runs, and why many people learning Go may never hear about it. Compares this opt-in check with Rust's built-in safety guarantees and argues against presenting Rust to beginners as easy or fast to write.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Why test Go with the race flag
0:40 Compile speed trade-offs in Go and Rust
1:48 Timing go test with Hyperfine
2:13 Rust safety versus optional Go checks
3:17 Go learners often miss race detection
4:30 Questioning how Rust safety is promoted
5:26 Being honest with beginners about difficulty

`#golang #racecondition #concurrency #gotesting #rust #programming`

## Category

Science & Technology

## Transcription

[00:00:00] If you're going to test for race conditions you could do dash race and you know what I think
[00:00:04] I think it's probably not a good idea to start doing this right away. You saw how much longer
[00:00:11] that test took to run right? When you add dash race it really really makes your tests go longer
[00:00:18] but it also gives you a much safer view of what's happening. If you deploy a go application of any
[00:00:27] kind without running go test dash race that's a fail because there will be race conditions you
[00:00:34] might not even thought you had uh and actually this is my single biggest complaint about go
[00:00:40] and i understand why it did it because they did not want to slow down compilation their precious
[00:00:46] compilation speed it's the thing that the go community go team holds in highest reverence
[00:00:51] is you know developer speed but even higher than that compilation speed and you know the the the
[00:00:57] The Rust team can brag about being able to check for race conditions faster than Go
[00:01:05] because everything they write can't be a race condition, pretty much.
[00:01:10] But compilation time in Rust is abysmal.
[00:01:13] It takes a really long time because they have a really complicated, grotesque syntax.
[00:01:19] And so there's a trade-off.
[00:01:22] So what that means, though, is that means that beginners coming to Go are more likely to encounter a race condition
[00:01:29] because they've never checked for it and they've never learned how to profile their code
[00:01:33] because those are extra steps that are designed to be things that you do maybe once in a blue moon
[00:01:39] as you're getting ready to deploy, not just compiling the thing to see if it compiles.
[00:01:43] You saw how fast it compiles and runs without race, right?
[00:01:47] It's a matter of seconds.
[00:01:48] Now, if I put, in fact, let's do this.
[00:01:51] Let's hyperfine that.
[00:01:53] Should we?
[00:01:54] Hyperfine.
[00:01:57] Let's do that.
[00:01:58] Let's hyperfine GoTest and see how much longer it is.
[00:02:02] So that averages 160 seconds.
[00:02:05] Now let's do it with race.
[00:02:06] And the reason is because it has to fork off a bunch of concurrent threads and everything.
[00:02:09] Yeah.
[00:02:11] So, I mean, it's not that much slower.
[00:02:13] But hold on now.
[00:02:17] no compilers check for race conditions by default well yeah but okay so but rust prevents you from
[00:02:25] making race deficient this by default and so one of the big arguments it's it's being presented is
[00:02:31] that rust is safer because you can't write race conditions and you can't write memory buffer
[00:02:37] overflows and that's fair for them to say that but it's but it's not fair to say that other
[00:02:44] languages don't have ways of dealing with that and go is one of those the difference is is that you
[00:02:48] have to use the checks and and proactively write it and then then people that are fighting against
[00:02:54] that can can invoke the c argument and say well you can write safe c also as long as you run all
[00:03:01] those profilers and checkers on it and everything and then and so then they they throw go in the
[00:03:05] same camp with c yeah i think it's i think of having it be optional as as much i would rather
[00:03:12] or not wait around for race condition checks every single time that I write a test. I would
[00:03:17] rather have that be something I can turn on. The reason I'm making a video right now is so that
[00:03:22] people understand that that exists. So many people who learn Go don't even know there's race
[00:03:29] conditions. I learned Go. I probably was coding for Go for about a year and it's just the style
[00:03:33] that I learned by doing projects and looking at things. And there is nothing, there's nothing in
[00:03:39] any of the materials of the books that I read that says to run it with Dash Race. It wasn't in
[00:03:44] Torago. It wasn't in, you know, all of the Go books that I read that exist. Not a single one
[00:03:51] says to use Dash Race. And none of them get into the profile, which we're not going to talk about
[00:03:55] today, which just helps show how much memory it's using and all that other stuff. And yet that was,
[00:04:01] there was a, recently a friend of mine was hired to work for a company that does Go development.
[00:04:07] And the first thing he asked me, the guy who was hiring, was, do your people know how to run the profiler and Go?
[00:04:15] And I was like, I don't even think I know how to run the profiler that good.
[00:04:19] So it is a common issue for most languages.
[00:04:23] So in that sense, I think all the languages are to be looked at in that way.
[00:04:30] One of the reasons it is coming up right now is that Go is throwing that in everybody.
[00:04:34] Rust is throwing that in everybody's face and saying,
[00:04:36] hey, all you other languages that need to learn how to use all this extra stuff
[00:04:40] and make sure you have a profiler and a compiler and that you do, you know, all of that.
[00:04:44] And you know how to use your symbolic debugger to write property or whatever.
[00:04:48] Hey, all y'all, nobody needs to worry about any of that with Rust
[00:04:52] because Rust doesn't have all that.
[00:04:55] You don't ever need to worry about learning any of that
[00:04:57] because you can't write unsafe code in Rust.
[00:05:00] And I'm going to contend that that's not true.
[00:05:03] And frankly, I think it's a bad sense to project that to everyone else.
[00:05:09] To tell a beginner, you don't have to understand your compiler.
[00:05:12] You don't have to understand anything.
[00:05:16] You can't write bad code.
[00:05:18] Look, it's been anti-Rust energy because I just got burned by it the last couple days.
[00:05:24] I got really burned by it, and I'm running through the energy of this.
[00:05:26] Look, and if you want to write, I love Rust for what it's being written for,
[00:05:31] But stop saying that you should use it because it's safe and easy and you can write it fast.
[00:05:35] Because it's not, okay?
[00:05:37] Same reason you shouldn't tell a beginner to use Arch, okay?
[00:05:41] Same reason, right?
[00:05:43] And JavaScript is awesome for that kind of thing.
[00:05:45] So, look, I am not anti-Rust.
[00:05:47] I'm not anti-Rust.
[00:05:48] What I am anti is I'm anti over-exaggeration of something's strengths and deceiving people
[00:05:55] in order to gain people to your community.
[00:05:56] Let's be open with everybody from the outset.
[00:05:59] It's going to take you a lot longer to learn how to code in Rust.
[00:06:02] You'll be a fantastic programmer after you learn how to code in Rust.
[00:06:05] Just like it's going to take you a lot longer to learn how to make an Arch system and run it.
[00:06:10] But you're going to learn a lot about Linux in the process.
[00:06:12] It's not a bad thing.
[00:06:14] But just be real and don't tell people it's going to be easy.
[00:06:16] It's just like Python.
[00:06:17] Because it hell ain't.
[00:06:19] And the others go.
[00:06:20] And I like to put those two together.
[00:06:21] I don't know how much of that will actually stay in the final video.
[00:06:24] Yeah, beginners can use Gentoo, right?
[00:06:29] But my point is that it's easy to overcomplicate things, which I also...
