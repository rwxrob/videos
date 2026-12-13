# Don’t Let Floor Division Ruin Your Day

Compares how dividing two integers behaves in Python 2, Python 3, and Go, with notes on C, POSIX shell, and bash, where the result drops the fraction by default. Shows how adding a decimal point gives a floating-point result and how to deliberately floor a result in Python and Go.

Floor division is the default for C, Python 2, POSIX Shell (NOT Zsh), bash, and Go. But there’s a good chance what happens with you divide three by two isn’t what you expect, at first. Would expect 3/2 = 1? Probably not, but that is exactly what floor division is. To get around this, always add a decimal point to your number when you care about such things (3.0/2=1.5). There’s not much more do say about this except to make sure the language you are using does what you expect.

Another safety measure is to never do direct equality when checking conditions involving numbers. Use greater than or less than since they will always work, even if you make a mistake like the one involving floor division, to a point.

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

[ZETID:20210811224641]
https://github.com/rwxrob/zet/tree/main/20210811224641

Chapters:
0:00 Division in Python 2 vs Python 3
1:45 Languages that default to floor division
2:55 Python 3 type conversion and double slash
5:42 Integer and float division in Go
7:46 Flooring in Go and recap

`#programming #python #golang #bash #floordivision #codingforbeginners`

## Category

Science & Technology

## Transcription

[00:00:00] another video really quick so we're talking about python division and numbers and stuff and
[00:00:06] it occurred to me how few people actually know about floor division and i did not know about
[00:00:11] this until very long ago so so this is python 2 and python 3 i'm picking on python because just
[00:00:19] reasons um and but this this is probably one of the most distinct uh problems between two major
[00:00:29] languages of a major versions of the same language. So in Python 2, if you divide three
[00:00:35] divided by two, you get one that's called floor division. And that's because Python is doing the
[00:00:42] right thing. We're going to actually explain that in a bit. And Python 3, you do three divided by
[00:00:45] two and you get what you would expect. So as a human, you're like, okay, yeah, it's going to be
[00:00:50] a thing here. This is where you get into the trouble of languages that are strictly typed,
[00:00:57] but don't have rules about what to do when the type has to change. So if, if you were to strictly
[00:01:04] speaking, if you were to look at this language here, you can actually, you can actually fix
[00:01:09] this. Let's try it. So a number, a number without a dash after it, I mean, I'm sorry,
[00:01:15] without a dot after a decimal is an integer and the two is an integer. So Python two says,
[00:01:21] when you divide by two integers, the results must be the same type because I matter. Pipe types
[00:01:30] matter. So it says, fine, I'm going to give you the closest thing I can give you, which isn't even
[00:01:35] an approximation. It doesn't do any approximating. It just says, I'm going to just do this. And it
[00:01:39] basically drops that. It just does that division. Now that you might, you're going to counter that
[00:01:44] a lot of other places. So let me, let me just tell you some of the places that, that use this.
[00:01:48] okay so um so integer division is uh sorry floor division is the default uh
[00:02:00] for for python 2 for python let's see python 2 uh
[00:02:14] positive shell not z shell this is one of the reasons i don't like z shell uh and um
[00:02:23] and bash which is supposed to be lowercase b according to the authors okay
[00:02:29] so and so you're going to run into to lots of different things like that it's also um it is also
[00:02:39] uh used in go when there is no decimal when there is no what do i say that's decimal point
[00:02:50] all right so so let's how do you fix this and how you watch out for this okay so
[00:02:55] down here in python 3 they changed their mind and said you know what nobody expects
[00:03:03] one when they see this so we're going to change python to let the result change types so you can't
[00:03:14] see it but this number that came out of this division what the type was changed it says okay
[00:03:19] i have an int i have an int i'm going to do division the result is the the accurate result
[00:03:25] is not an int therefore i will change the resulting type into a float and so you get a float
[00:03:34] and this one it didn't this one it did you can actually recreate the behavior uh of the other
[00:03:39] one with the double dash now still and that's that's the way it is for most languages most
[00:03:44] languages will do doubles including javascript uh if you want to do florida vision you can force it
[00:03:49] um and and it's you know because it's something that's been around since before you know flowing
[00:03:54] point were the standard. You used to buy a floating point processor on a computer.
[00:03:59] Bash versus Python. About one-half versus one-half in Bash versus Python.
[00:04:05] Yeah, don't tell me about that. I'm going to try it.
[00:04:09] Negative. That's a really fun one. That's a really great one. So let's do this. Let's do
[00:04:18] it converts to 2.0 yeah so actually if you do 4.2 is two if you do or down here
[00:04:25] actually let's see this if you if you want that i think you need to do this see that did it right
[00:04:31] right this is actually interesting because let's see this one 3.0 divided by two i think that'll
[00:04:38] get it right because because it has the dot it's able to say hey this is a floating point
[00:04:42] This is one of those cases where it did a good job. It's like, hey, I have a float and I have an
[00:04:48] int. Okay. So we'll convert everything to floats and then we'll do a division and then we'll get,
[00:04:51] we'll see what comes out of it. So, uh, a grant specialist to teach older tech.
[00:04:56] Yeah. Believe me. Um, so I mean, it's, it's pretty crazy over here. You can still do it. So
[00:05:04] like if we did this, you can do 3.0 slash slash two and now that'll force it to do floor division,
[00:05:09] but you get a floating point number out of it. That's pretty cool.
[00:05:12] uh, that's weird, but it's not the same as this, you know, uh, Python 2 is how C does it. Yeah.
[00:05:21] I didn't realize that that's, so that's a contributor here. So Python 2, I guess somebody
[00:05:28] knows it does it the way C does it. And that's the way you should expect it to do. Uh, complex
[00:05:33] numbers by default. I know, no, I think, um, I think it doesn't. In fact, something else about
[00:05:42] this is go does numbers the same way go does numbers the same way if i remember right so we'll
[00:05:47] talk about that let's see if i can pull up a go program really quick so if we do so echo let's do
[00:05:58] like eh
[00:06:00] yeah
[00:06:02] a equals
[00:06:04] 3.0 divided by 2
[00:06:07] and this will do
[00:06:12] the reason we're doing FMT instead of just the
[00:06:14] utility one is because of that
[00:06:16] hey look
[00:06:17] go run
[00:06:22] I forgot
[00:06:26] the walrus because I've been doing bash all day
[00:06:28] all right 1.5 so so yeah
[00:06:34] watch go run over five all right let's go let's go change this up shall we and see what we can get
[00:06:43] with go so and go now watch if i do this it's not a thing because that's a comment
[00:06:51] there's something to look out for because two slashes is a comment and go so there is no
[00:07:00] integer division that way i don't know what it is i i know it can be done oh i've seen it
[00:07:07] but if you do this watch this does it like c does it floor division
[00:07:12] so the danger of c python 2 and go to those who aren't expecting it is unless you indicate
[00:07:22] cast a tenant yeah unless you have to put a dot in on it and that that's what turns it into
[00:07:30] a float and that gives you the result you know this is a really easy typo to make though i mean
[00:07:34] come on i mean if you're doing something that is a really easy mistake to make so i imagine
[00:07:38] beginners would make that mistake a lot it it can be a very disastrous mistake because it's so off
[00:07:46] so let's do this let's do um 3.0 divided by that so that's that goes back to one
[00:07:55] um i don't i honestly i don't know how to do i think it's math.floor that's i think you just
[00:08:03] have to do math floor if you're going to do that math dot i think i don't know if that's even a
[00:08:11] thing yep it is don't you love those automatic imports people let's go go uh vim go for you
[00:08:18] so now we get now we get what we wanted you can floor it i guess i think there's probably
[00:08:24] floor division too but i'm not interested in going there now so there you go that is that's
[00:08:30] what it's about that's that's at least what this video is about so what four division is default
[00:08:35] uh is the default for c python 2 posic shell uh not z shell uh bash uh and go
[00:08:48] and so uh be uh sure to know uh what it is doing uh it's not approximating it
[00:09:04] still approximating it you can read this in a bit i'm gonna click i'm gonna stop the video now
