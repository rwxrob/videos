# 🤬 Stop Dual Booting: WSL2 Gives Ubuntu and Kali Full GPU Access on Windows

Rob makes the case that dual booting no longer makes sense now that Linux under WSL2 can use the GPU. Covers fast local transcription, running graphical Linux apps such as Burp Suite alongside Windows apps, using Unix find on the Windows file system, and keeping Windows for games.

Watch live: https://www.twitch.tv/rwxrob

`#wsl2 #linux #dualboot #windows #ubuntu #kalilinux #gpu #devtools`

## Category

Science & Technology

## Transcription

[00:00:00] I have to make this video. After last week, it's become really clear to me that dual booting, which was already a bad idea before, has become irresponsible in 2026 and 2027.
[00:00:16] and this is why. The main reason is that that powerful GPU that's on my machine right now
[00:00:23] can be fully accessed with Ubuntu or Kali Linux or any number of other Linux images that run under
[00:00:30] WSL2, which is now WSL3, without any performance penalty. I'm doing transcriptions of 2.8 gigabyte
[00:00:38] video files for 2.3 hours, 50 times faster under Ubuntu Linux using pass-through GPU access and
[00:00:46] transcription with my agent. There is no reason to dual boot. There's zero reason. You can run an
[00:00:54] entire graphical environment on Ubuntu if you want to run Waylander X under WSL2 Ubuntu with no
[00:01:02] penalty. In fact, this was such a big revelation to me, I actually bought a two terabyte NVMe
[00:01:09] because I wanted to do machine learning, language modeling, and stuff like that. And so I bought it
[00:01:14] and mounted it in here, assuming I was going to have to dual boot into Ubuntu to use all that
[00:01:18] stuff, and it turns out I didn't need any of it. And I'm going to give full credit to the people
[00:01:23] on my streamers like, what are you doing? That's like crazy. You don't need any of that. But here's
[00:01:27] the real kicker, right? The other advantage of WSL2 is that it can fully integrate with Windows,
[00:01:35] and I mean fully integrate. I have used it to use Unix Find on the Windows file system to do things
[00:01:42] that I could ever do on Windows without installing Git Bash or something. I have used it to pop up
[00:01:48] graphic applications, including Burp Suite while hacking, that are running under X and are
[00:01:54] indistinguishable from the Windows stuff that's there. You can hate on the Windows user interface
[00:01:58] all you want, but the fact that you get all of the power of Ubuntu Linux and you get all of the
[00:02:05] power of Windows, which includes things like, I don't know, playing your favorite games like Zwift,
[00:02:09] which everybody told me to do, and it took 24 hours. And after that, I had to fail over and not
[00:02:14] do it because you can't do it on Linux desktop. I'm telling you, I know I'm going to get a lot
[00:02:19] of hate in the comments. And if I do, if you hate what I'm saying, hit me with it. Hit me with it
[00:02:24] in the comments. Tell me I'm full of crap. Tell me that I don't need to do this, that I can't
[00:02:29] believe you're pushing Microsoft. I want to hear all about it. But while you're doing that, I'll be
[00:02:33] getting shit done by having both of those things on my computer, and I'll be having more fun doing
[00:02:39] it because I can play Dota 2 anytime I want without rebooting. Goodbye.
