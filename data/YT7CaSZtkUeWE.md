# 😲 Python vs Go: Why a Breaking Go 2 Wouldn't Hurt Like Python 3 Did

From 2024. I may have changed my mind on some of this.

Compares the disruption caused by Python's move from version 2 to 3 with what a hypothetical Go 2 breaking change would mean, noting that Go has not hinted at planning one. Argues that compiled languages can make breaking changes more easily because developers only need to move to the new version, update their code and build a new binary, though package dependencies could still be an obstacle.

Don't worry.

Chapters:
0:00 Python 2 vs 3 and packaging pains
0:58 Go's compatibility guarantee and Go 2
2:05 Why compiled languages can break compatibility
3:04 Package dependencies as the remaining obstacle

`#golang #python #programming #go #compiledlanguages #softwaredevelopment #coding`

## Category

Science & Technology

## Transcription

[00:00:00] Okay, so we're just making a fun video, and I just wanted to call out something I recognized about the difference between Python and Go.
[00:00:08] And it's just a small thing, but I just wanted to put this out there.
[00:00:12] So those of you who have been in the Python world, you know the horrible schism between Python 2 and 3.
[00:00:21] I was making a case earlier today during a coffee while we were drinking coffee that that might have been, that almost killed Python.
[00:00:26] i mean that and the lack of a standardization for package distribution pip 3 eventually won
[00:00:32] and also the um uh you know the python virtual environments so that you could get the right
[00:00:39] thing out there and you can make a strong case that the reason the go and rust and llvm types
[00:00:44] of languages all the things that are compiled um that they won because everybody finally realized
[00:00:49] that installing an interpreter is a pain in the butt especially if you're doing distributed code
[00:00:53] and you want to have your packages updated a lot.
[00:00:55] This is why security people love Go, among many other people.
[00:00:58] Anyway, so, but the comparison between the Python schism
[00:01:04] of between two and three and a potential release of Go 2,
[00:01:09] and I want to be clear, Go has not even hinted
[00:01:12] at wanting to do a breaking change and doing Go 2.
[00:01:16] In fact, on the screen here, we have,
[00:01:18] we're reviewing Go and creator Rob Pike in February.
[00:01:22] this is an article about what makes go good and what he regrets and and it's actually a really
[00:01:29] interesting thing but i'm specifically talking about the uh potential of go to have a breaking
[00:01:37] change so he lists um as his bottom bullet point here that go early on issue to compatibility
[00:01:43] guarantee producing dynamic documented effective languages uptake bike says so much so that i find
[00:01:49] at puzzling that many other projects have resisted doing this. So this compatibility guarantee is the
[00:01:54] thing that people are really using with Go, but now people are at least hinting that maybe there
[00:01:59] will be a Go 2, right? But then I was thinking to myself, oh no, if they do a Go 2, it'll kill Go
[00:02:05] just like it killed Python. No. You know why? Because it's compiled. I don't know why I didn't
[00:02:11] think of this before, and that's the point. So because it's a compiled language, they could make
[00:02:15] a totally breaking change. And that is not going to break anything because all they have to do is
[00:02:22] update the build to the different version and update the software code basis so that they
[00:02:27] build a new binary. If you tried to do that in the interpreted world without having a method of
[00:02:33] delivering the different interpreter, that would be phenomenally bad. And that's probably part of
[00:02:39] the reason that people have left interpreted languages largely in the dust. They're still
[00:02:44] alive because containers right containers light a lockdown what version you have and everything
[00:02:48] and so you see people but you know people are realizing they can get most of their work done
[00:02:52] in bash um for that kind of thing um so it's a really simple point i'm trying to make because
[00:03:00] go and or frankly any language because go and rust and all those languages are compiled
[00:03:04] they could release a breaking change and the only thing that would stop the breaking change
[00:03:13] would be compatibility with other packages.
[00:03:17] So package dependencies and stuff like that.
[00:03:19] And so, but the building part of it,
[00:03:21] the binary building part of it,
[00:03:22] that would never hinder the move to a two.
[00:03:27] So the answer is, yeah,
[00:03:28] Go could actually make a breaking change
[00:03:30] much more easily than Python ever could.
[00:03:32] Yeah.
