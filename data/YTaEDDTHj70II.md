# 2,000% Increase in Go Malware Reported: Why Malware Authors Like Golang

From 2021. I may have changed my mind on some of this.

Rob discusses reports of a sharp rise in Go-based malware, including a cited figure of roughly 2,000% more samples, and the ChaChi trojan used against U.S. schools. Explains why static linking, cross-compilation, C compatibility, concurrency, built-in encryption and file embedding appeal to malware authors, and how repackaging older malware in Go can hinder identification. Also covers difficulties Go poses for forensic analysis, why Go is worth learning for security and cloud native work, and its potential in machine learning.

Made a video on YouTube about the recently reported increase in malware. I've been predicting since about 2015 that Go's unique compiled artifact footprint, relatively changing compilation techniques, combined with being statically linked, cross-platform compilable, C compatible, and drop-dead "simpler C syntax" would have malware coders to pleased they would eventually make it their favorite for all malware, well it seems that is what has happened. It's hit mainstream press now because major malware and ransomware is popping up all over now in Go. So if you want to attack or understand attackers, Go is your darling (and always probably should have been). I will laugh out loud when the Metasploit database has to figure out how to take in all the new Go code that's popping up. The CVE people only add a new category for the language in 2019 (or something). The hackers are fucking loving this.

• https://www.zdnet.com/article/chachi-golang-a-new-go-trojan-focuses-on-attacking-us-schools/
• https://changelog.com/gotime/183
• https://www.zdnet.com/article/this-new-malware-highlights-widespread-adoption-of-golang-language-by-cyberattackers/

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Predicting Go's appeal to hackers
1:24 ChaChi trojan and repackaged malware
3:06 Why Go suits malware authors
5:39 More ransomware reports involving Go
7:59 Learning Go for security and forensics
10:15 Go, Python and machine learning

`#golang #malware #cybersecurity #ransomware #infosec #forensics #programming`

## Category

Science & Technology

## Transcription

[00:00:00] ready check all right so uh as i've been i've been walking around a lot outside more with summer
[00:00:10] and everything and i've been listening to a lot more podcasts and and such uh i've been listening
[00:00:15] to go time a lot i like go time i'm good guy good people over there and um i don't i haven't had a
[00:00:21] lot of time to listen to podcasts before but now that i'm kind of trying to stay healthy and get
[00:00:25] my 10 000 steps that i've been walking around but you're not here for that what is up with go and i
[00:00:30] guess this is going to go into my new playlist called i told you so because i i mean i've been
[00:00:37] predicting that go was going to be a number one pick by hackers since at least 2015 uh i started
[00:00:46] playing around with go in 2014 when tj holloway check moved away said farewell to node and uh been
[00:00:52] coding in it ever since. I code in it pretty regularly every day, every weekend. And I love
[00:00:56] it. It's my beloved language. I love it because it gets stuff done. But more importantly, it's
[00:01:00] really efficient. It's got a great compiler. It's got a very unusual binary footprint.
[00:01:05] And for all of those reasons, I opened up my alerts for keyword searching and stuff today.
[00:01:14] And I was listening to them all. And I was like, this is insane. I mean, it's so insane,
[00:01:19] i have to make a video about it um so i'm going to do that i'm going to show you all of it
[00:01:23] so here's the first one so this is ednet these are all you know tech rags
[00:01:28] so cha-ching go uh goling trojan used in attacks against u.s schools uh it's funny because this
[00:01:33] just came in but the i i mean i've been hearing a lot about the earliest that i had seen it actually
[00:01:39] popping up uh in like real use there's like black hat go which is uh kind of funny actually uh there's
[00:01:47] There's a book out there that I have from NoStarchPress that was a thing.
[00:01:51] I follow a guy on Twitter, too.
[00:01:53] I can't remember him offhand, but he's a hacker.
[00:01:56] He only codes in Go.
[00:01:58] It's his only thing.
[00:01:59] And these people still use Python for other things.
[00:02:01] But the reason they really like Go is it's not that much harder than Python.
[00:02:05] And it gets cross-compilation, so they can write malware for a Windows machine on a Mac.
[00:02:11] They can bundle up C and C++ inside of it.
[00:02:16] In fact, I'm kind of all over the place, but this Go, where is it?
[00:02:22] Using Go in Unusual Ways, this was a podcast, and one of the speakers was a presenter.
[00:02:27] I'm sorry if I get the names wrong.
[00:02:29] So, Joaquin Kennedy is tracking Go and malware, and he talks, he doesn't talk a lot very much
[00:02:37] in this podcast, but when he does talk, he talks specifically about what they're doing
[00:02:41] is they're encapsulating, they're using Go because it's statically linked and everything,
[00:02:46] And they're rebundling old hacks, ransomware and other things, and they're giving it a new digital footprint.
[00:02:54] And then they're able to kind of like modulate the shields, you know, like randomize the shields like attacking board or something.
[00:02:59] And so people can't identify it.
[00:03:01] So they're encapsulating it in this new way.
[00:03:04] And it's kind of reading all sorts of having.
[00:03:06] In fact, in this particular blog, it said that there has been a, right here, according to Interzir, there is roughly a 2,000% increase in Go-based malware sample over the past few years.
[00:03:18] So we already started to see this before.
[00:03:21] It's super easy to make malware code because it is statically linked, because it is easy to write.
[00:03:28] I mean, wicked easy to write and fast to write and to wrap up C with because it's 100% C compatible for this kind of thing.
[00:03:37] And then, you know, you can cross, you can, whatever.
[00:03:40] It has concurrency.
[00:03:42] And the other thing that they cited here was all of the, like, native standard library encryption stuff that's in there, like industry-grade encryption.
[00:03:49] So, you get, it's all the stuff that I really liked when I came to the language.
[00:03:52] I was like, I want to go do a GBG thing, and it was already there.
[00:03:55] It was in the standard library.
[00:03:56] I mean, if you've done any kind of GPD coding, you know that for years it was like you use libgpg or use the GPG binary and you wrapped it up in Python or Perl or whatever, like we all did.
[00:04:07] But it's all built in to go like at the end, the standard library.
[00:04:10] And not just that, like every other encryption level, not to mention the high concurrency, the really great built in web server.
[00:04:18] So, I mean, it is a hacker's dream because they get everything in that one little binary.
[00:04:24] and with go 1.16 what else did they do with go 1.16 now you can embed payloads automatically
[00:04:30] they made it even easier so now you can put like actual files to put inside of there that that are
[00:04:37] you know using using the embed so i just want to report on this uh i've been saying it forever
[00:04:42] uh right now if you're a hacker you're picking go as your language to write malware and i'm not
[00:04:50] suggesting you write malware what i'm suggesting is that you understand that that's what hackers
[00:04:55] are doing and their techniques are changing they're there and for many of the malware packages
[00:05:00] you know they're not writing they're they're still using cnc plus plus but they're encapsulating it
[00:05:05] and and they're not picking the other languages they're picking go right now and it's showing up
[00:05:09] all over the place so this was a big one that was used as trojan uh he talks about another one
[00:05:14] there was uh chi chi was this one then there was a guy there was there's another few that are
[00:05:20] talked about in here i'll let you go read about them i uh oh yeah there's the go obfuscate for
[00:05:25] obfuscation um you know wow look at that the fbi previously warned about the increase in
[00:05:32] in pysa attacks against both uk and u.s schools uh yeah and and so here's some of the other ones
[00:05:39] This, these all came in independently in my keyword search this week, this week.
[00:05:46] So, uh, and it's funny because I just had somebody on Twitter, uh, Greg, easy and profitable
[00:05:54] malware.
[00:05:54] Uh, I, I heard, um, that somebody, somebody in my Twitter feed say, Hey, I'm giving, he
[00:06:01] was a Russ person is like, I'm giving go another look and he's in security.
[00:06:04] And so I think a lot of security people were kind of turning their, this guy who gave this
[00:06:08] GoLang Europe talk, which was
[00:06:11] relatively recently. What was that?
[00:06:12] He has a lot to say
[00:06:15] about it.
[00:06:15] And new ransomware
[00:06:19] highlights. This is the one we were showing before.
[00:06:21] Actually, I think this is a different
[00:06:23] one. This is
[00:06:24] Crestrike secured a sample, the new ransomware
[00:06:27] variant known as yet unnamed.
[00:06:28] I think this is the one that they ended up naming
[00:06:30] ChaChi later. I don't know.
[00:06:33] These ransomware strains have been active since
[00:06:35] 2019, attacking
[00:06:37] Cyberpunk 2077.
[00:06:38] as well as enterprise organizations.
[00:06:40] So it seems like they've been using functions like Hello Kitty in five hands
[00:06:44] with components written in C++, as well as the other way.
[00:06:47] The malware encrypts files and accepts command line arguments.
[00:06:50] Good stuff to read there.
[00:06:52] I found it super fascinating, so I thought I'd just do a little quick thing on it.
[00:06:56] Here's another one on CyberWire.
[00:06:58] I think these are complimentary articles.
[00:07:01] So updates on Bizarre Call, Golang, two diversal stores.
[00:07:07] This actually talks about, I think it's the same, it's just a different person reporting on the same thing.
[00:07:11] Microsoft is tracking an active Baza Call campaign CDNet reports.
[00:07:15] So, yeah, it's the same people that are reporting about this one, about the vulnerabilities.
[00:07:20] I think that's a different one.
[00:07:22] No, that's a different one.
[00:07:23] That's a different one.
[00:07:24] I'm mixing them up.
[00:07:26] I didn't read this one as closely.
[00:07:27] But these all came in.
[00:07:29] The main reason I'm doing this is because this just came in this week.
[00:07:34] Like, all of these different ones are coming in.
[00:07:37] They're attacking, yeah, this is the same one.
[00:07:38] This is the same attack hitting, you know, this is the same one that ZDNet referred to.
[00:07:46] I wonder if that's the original article.
[00:07:47] I'm just trying to find different resources, different sources for all of this.
[00:07:50] I'll put these links in the show notes on YouTube so you can go look them up if you want and read about it.
[00:07:56] But if you're insecure, you probably already know this.
[00:07:59] So this is, the reason I'm doing this video is not just to say I told you so.
[00:08:04] It's to tell people that if you want to get into security, Go is definitely one of the languages you should put at the top of your list.
[00:08:12] Because, I mean, particularly forensics and stuff like that, because the PhD was talking about the forensics analysis.
[00:08:19] He was talking about how confused they all are, basically, because they can't figure out the internals.
[00:08:29] Go's got, it's like throwing, it's not just throwing software for a loop, it's throwing some
[00:08:33] of the forensics people for a loop. And in order to not be thrown for a loop, you need to know not
[00:08:37] only how to code and go, but at the end of the day, you're probably going to need to have how
[00:08:41] the compiler works and go. And one of the greatest things about Go has always been its compiler.
[00:08:45] They put an extra amount of effort into making sure it's the fastest compiler on earth. And it
[00:08:50] is. It's just, it stands down the fastest, I mean, for, you know, a substantial language.
[00:08:54] And for that reason, there's a lot of optimizations that take place in there that make it
[00:08:58] very very difficult sounds like to to break apart in forensics um this has got me super interested
[00:09:06] in and go for cyber security all over again uh i just i just threw this one in here this is another
[00:09:10] one that came in normally when you see these like really cheap i mean you should never you should
[00:09:14] take this as a grain of salt like the top languages everybody should learn right uh and i just i thought
[00:09:19] that was silly i thought for sure go wasn't even going to be there it was going to be like on the
[00:09:22] bottom someplace right because they never they never do but once a language hits this level of
[00:09:27] like kind of dumb mainstream then you at least know people know about it so javascript of course
[00:09:35] is one python is two and go is number three so so there you go uh java is four i thought that
[00:09:42] was interesting uh probably because of android still i mean it's still the biggest language for
[00:09:46] that uh kotlin of course for android and uh php 50 of the web still runs on it so yeah it's still
[00:09:53] there c sharp this is the windows world and gaming uh c plus plus and then that's it it didn't put
[00:09:59] anything else i just thought that was funny that's all i really wanted to say i'm gonna i'm gonna wrap
[00:10:04] up this video now but if you're gonna get into forensics or you're gonna get into cyber security
[00:10:09] you're gonna get into cloud native go is the language for cloud native uh i i mark my words
[00:10:15] they're gonna it's gonna take them a long time to come around but another prediction i made a long
[00:10:20] my time back is that eventually, eventually, the machine learning people are going to come around
[00:10:26] and they're going to let go eventually. It's going to take a very long time because they do not like
[00:10:32] to let go of their Python, just like most Python people. Python people really have a hard time
[00:10:36] leaving the language. I don't know what it is. I don't. I've just observed that over the last eight
[00:10:40] years. But I've already seen some really high-end machine learning kind of people migrate away from
[00:10:48] Python for performance reasons, and particularly now that they want to start putting their
[00:10:54] machine learning code into the cloud in some way, and so there's, you know, Python's kind
[00:11:00] of a pain in the butt to put in the cloud.
[00:11:01] It's easier nowadays than it would have been to just distribute it, so other reasons to
[00:11:06] use Go out there besides just forensics, but that's another one, yeah.
[00:11:09] Yeah, there's just so many libraries in Python.
[00:11:11] Yeah, Greg, good point.
[00:11:12] The libraries in Python are phenomenal, and the NumPy stuff, it's all C++ under the hood
[00:11:18] in there but they don't care and they're married to python and a lot of them are are scientific or
[00:11:23] they're spreadsheet people you know they got one language on their belt they probably will not be
[00:11:28] migrating as fast it's it's probably i mean you know it's probably a pretty fair thing to say that
[00:11:34] the hackers would migrate faster because when they see something that works it's going to get
[00:11:40] money they're like on it you know it's not it's not about having a retool or anything for them
[00:11:46] I happen to think Pyline could be
[00:11:49] I mean Go could be a pretty serious
[00:11:51] machine learning language but it's going to take
[00:11:52] a long time for people to come around to that
[00:11:54] at least the mainstream people
[00:11:56] that's all I had to say about that
[00:11:59] have a great night
[00:12:00] bye
