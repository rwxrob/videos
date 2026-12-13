# Go Concurrency Danger for Noobs: Maps and Race Conditions

Looks at a concurrency risk for Go beginners: using ordinary maps from concurrent code can introduce race conditions without them realizing it. Touches on the standard library's mutex and concurrency-safe map, and begins comparing this with the experience of writing threaded code with a thread library, as in Rust.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

`#golang #rust #concurrency #racecondition #threading #programming #codingforbeginners`

## Category

Science & Technology

## Transcription

[00:00:00] I know I know what am I thinking you know people that uh never ever trust oh I know a lot of people
[00:00:08] love to put that one out there um that's not fair though because yeah that's that's like a that's
[00:00:14] like knowing you're gonna break it um I mean I'm a big go fan but the one thing that worries me
[00:00:22] about go for beginners is if a go be if a go begin newbie starts to do concurrency and they
[00:00:29] start to use um maps they they will get a race condition automatically and they won't know it
[00:00:37] and it's actually one of my biggest concerns about go is in general uh now they've rectified that by
[00:00:42] making uh a new version it's called context map uh which doesn't which doesn't have that problem
[00:00:49] uh but then you have to use context context are horrible context are which are also used in c
[00:00:55] and c++ and stuff like that they're still ugly i hate them um they're just so hard to use they're
[00:01:00] just about as bad as threading at that point you might as well just do threading uh don't start me
[00:01:05] on go you know i i love go but but it does have problems you know what i mean i do i really love
[00:01:12] it it's much better than python um has a mutex in its standard lib yet but not just the mutex
[00:01:17] it has it has a map that's concurrency safe that that was added in 1.13 i think
[00:01:22] but people don't know about it so what ends up happening is this i've kind of seen this already
[00:01:28] so uh particularly beginners to go and concurrency um who haven't had to go through the pain of doing
[00:01:35] like threaded threaded coding thread libraries uh and that's fine you can dislike it it's still the
[00:01:40] best tool for lots of jobs and particularly a lot of security jobs um but but but those who haven't
[00:01:46] gone through the pain of like writing properly threaded code you know concurrent code using a
[00:01:50] thread library, which is what Rust does, because it's closer to C++ than anything else.
