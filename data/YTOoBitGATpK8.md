# Go Has a GIL Equivalent, Rob Pike on Why That Makes Sense, and Threading in Rust and C

Discusses Python's global interpreter lock (GIL) and argues that Go needs something equivalent to support goroutines, citing a Rob Pike presentation as defending this kind of low-level blocking. Touches on threading control in Rust and C, then reflects on past professional Python experience and how teaching the language to beginners led to an about-face.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Go blocking, Rob Pike, and the GIL
0:49 Goroutines and threading in Rust and C
1:39 Python experience and a change of opinion

`#golang #python #gil #concurrency #rustlang #programming`

## Category

Science & Technology

## Transcription

[00:00:00] um so it's going to be go is in that space uh so it's it it's it's yeah it's blocking pipes
[00:00:07] that's lazy sync that's true it is true it does it it if you get all the way down to the to the
[00:00:13] actually rob pike wrote a whole thing about that acerbic um rob park rob pike did a whole
[00:00:17] presentation about why having um uh basically the thing that people bag on python all the time for
[00:00:24] What is it called? The GIL? The global lock? Yeah, the global lock. So Go has the equivalent
[00:00:33] of a GIL in it, and Pyke makes a huge video series on, or at least one video, on why that
[00:00:41] makes sense for a large, for Go and for languages like Python, stuff like that. Rust, of course,
[00:00:49] doesn't have anything like that. Can't do threads. Python GIL can't do threads. But you know what?
[00:00:53] Go does have something equivalent to the GIL
[00:00:57] because you cannot have pipe concurrency and Go routines.
[00:01:00] You cannot do Go routines without a GIL of some kind.
[00:01:03] And I don't understand the low-level technicalities of it,
[00:01:06] but he basically is saying,
[00:01:08] he's not saying Python's great for having a GIL.
[00:01:11] He's like saying people who are slamming on,
[00:01:13] you know, a complete blocking low-level semaphore
[00:01:19] don't know what they're talking about.
[00:01:20] And I agree because I don't know what I'm talking about
[00:01:23] when it comes to that stuff.
[00:01:23] That's like really low-level stuff.
[00:01:25] But I will say that if you're going to do threads,
[00:01:27] see the thing with Rust and C and all that,
[00:01:29] if you do C, you control your own threading.
[00:01:32] That means you have to make one of your own, right?
[00:01:34] So yeah, as everyone said about Java, right?
[00:01:39] But Amnesty, the final language is better design than Python.
[00:01:43] I disagree to no end with that statement.
[00:01:45] I don't know where that would come from,
[00:01:48] but I know a lot of people have that opinion.
[00:01:50] understand i coded in python for more than 10 years including including two years writing
[00:01:55] automations for for ibm across multiple systems and python with its decorators and its fabric
[00:02:01] interface was fantastic for that i assume i think it's all capistrama now uh but after having taught
[00:02:07] it to beginners and stuff um and watching the bigotry that comes out of that because they
[00:02:11] won't learn any other language except python is as completely and totally made me do an about face on
