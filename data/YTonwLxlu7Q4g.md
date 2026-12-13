# Changing a Running Process Name: Perl Can, Bash BASH_ARGV0 Falls Short

Shows how assigning to $0 in Perl changes a running process's name in ps output, which lets forked daemon processes report their current status without a separate dashboard. Compares this with Bash's BASH_ARGV0, which changes $0 but not /proc/pid/cmdline, and looks at the difficulty of doing it in Go, with Python left untested.

I used to love changing the name of a running Perl daemon (service) to show what it was processing — especially if more than one forked process was working on it. Each child could update what appears in ps -ef output to show the current state and file it was working on. That is hugely valuable in operations and systems programming. Here’s what the code looks like in Perl.

[code snipped]

However, such is not possible in Bash, despite the description of $BASH_ARGV0 which suggests this is possible. Perhaps $0 is changed, but not the value of /proc/pid/cmdline, which is what appears in the ps -ef output.

We found some Go code to do similar things, but it requires CGO to be on.

References:

-   https://github.com/erikdubbelboer/gspt

    #unix #linux #sre #devops #tips #coding #perl #golang #c

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

[ZETID:20210814223842]
https://github.com/rwxrob/zet/tree/main/20210814223842

Chapters:
0:00 Why rename a running Perl process
1:44 Bash BASH_ARGV0 and /proc cmdline
3:00 Perl demo with a live counter
5:38 Comparing Bash and Perl in /proc
6:50 Go's stance and security implications
8:49 Go syscall workaround and final thoughts

`#perl #linux #bash #golang #unix #coding #sre #devops`

## Category

Science & Technology

## Transcription

[00:00:00] we just got done going through a rabbit hole here. And I wanted to capture it for a couple
[00:00:04] of reasons. First of all, I want to see if anybody out there can actually crack this nut. This is
[00:00:10] something I've been studying for a long time. So in Perl, I got used to being able to change
[00:00:17] the running process name to something else. And it's really great because if you're forking off
[00:00:23] a bunch of different things, I did that actually. One of the names that I wrote for a company that
[00:00:28] shall not be named, did that. And each individual process had a different name,
[00:00:34] the core name, and then have a colon method. And then it would say what file it was in the
[00:00:39] middle of processing. So I could actually just do a PS or a top, and I could see instantly the
[00:00:44] dashboard of everything that was processing. And I didn't have to write any extra dashboard code.
[00:00:49] I could just, or some separate daemon to just answer requests about the status or some shit.
[00:00:54] It just worked, and it worked by doing one thing, and I'm going to show you how to do that right now.
[00:01:00] You just, in Perl, this is all you have to do.
[00:01:02] So in Perl, you do $0 equals whatever, right?
[00:01:09] And then the running process after that will then be, will run as that name.
[00:01:15] That's probably better for you to do command whatever, right?
[00:01:19] So like foo or whatever.
[00:01:20] And I'm going to show you this.
[00:01:22] I'm going to try to get this done really quick.
[00:01:23] I have a couple sessions up there showing you just some thing.
[00:01:26] We've tried this in several different languages today,
[00:01:28] including Go.
[00:01:29] We did Go, Perl.
[00:01:30] I know-- I believe Python actually and Perl do.
[00:01:33] I didn't test Python.
[00:01:35] I would suspect that Python's fine with it,
[00:01:37] because it did try to emulate Perl at that time.
[00:01:42] And that is not it.
[00:01:43] So let me see if I can find it.
[00:01:44] And we went through-- altered the bash man page.
[00:01:46] We actually thought we hit the--
[00:01:48] because I was trying to find how to--
[00:01:49] this all stems about because I'm trying to decide how much of Perl
[00:01:52] can do in bash. And when I read this, this is a bash 5 thing right here. The bash argv 0,
[00:02:00] it says you can set it and it will change the value for $0. And you can't assign $0, obviously.
[00:02:07] And I thought, oh great, that was it. And we did it. And sure enough, it changes the value of $0
[00:02:12] from then on inside of the program, which is all well and good, but it doesn't change
[00:02:17] the most important part the most important part being in proc so inside of proc any one of these
[00:02:24] processes so i actually have one running i think right now and um so yeah i have f-o-o-o-o is like
[00:02:30] my go version so if i this here's the process i do right so the ps command draws all of its
[00:02:36] information off of the proc command the proc directory actually gets it from here and if you
[00:02:42] want to see what is being you can see the you know where it was run and everything we're going to just
[00:02:47] cat the CMD line, and this will show you the line, okay? Remember this. See how this matches the name,
[00:02:55] right? Well, it didn't change it. I wanted to change it. And let me just show you what happens
[00:03:00] when it actually works and it changes it. So if you go to, let me run the Perl code here, actually.
[00:03:08] Where are we? I'm just going to do a new one. All right. So the Perl code is tempfu.pl,
[00:03:15] and when we run that, it's running, it's got a sleep on it. Actually, let me go show you what's
[00:03:21] in there first. So vi temp pl, foo.pl. So it's just, I am working while true sleep. That's it,
[00:03:33] right? Pretty straightforward. And I mean, you can do anything in there, right? I could have it
[00:03:39] count or do, or have it, you know, change the count number. In fact, that might be cooler to
[00:03:43] show you. So we could actually do that. We could say sleep1, I don't know, count, count, count,
[00:03:54] plus plus, say count, it's going to give me crap because I don't have strict on stuff,
[00:04:03] but whatever. Three equals one. And we could say $0 equals, what am I, foo, colon count.
[00:04:12] Uh-huh. And there's something like, I haven't tried this yet, so let's just see if it works.
[00:04:18] And so now watch, ps-ef. And when I grep for foo, you'll see there's the old foo,
[00:04:28] other food is running and then there's this food and if I if I turn watch on so if I do watch
[00:04:35] and I don't know if I can do that no I can't have to do anything so
[00:04:43] let me see if I can do it oh uh ps-e uh let's do just this one how about that
[00:04:51] oh boy that's not going to work that must be the parent
[00:04:56] yep it is the okay so so we just want this as child i'm pretty sure ps ef
[00:05:03] uh nope got that wrong again too uh we'll just do the grab food but you can see the numbers
[00:05:12] going up obviously i mean i could do this dude i mean do uh sleep one done right and now just
[00:05:24] it shows it shows the numbers going up right and the other one's not changing and and you saw how
[00:05:30] easy that was right so so this is you can understand my lament when i was unable to
[00:05:38] find the same thing and and we thought for sure i'd made a a like an error with uh i mean i mean
[00:05:46] that's all it was right here's the bash version so the bash version we tried bash command we tried
[00:05:53] bash argv0, argv0, and let's try that one again.
[00:06:05] I'll just prove it to you.
[00:06:07] So as you can see, it just does userbin bash.
[00:06:10] It doesn't change it.
[00:06:12] And what's really crazy about this is-- watch this.
[00:06:15] Let me run through the Perl one again.
[00:06:17] So when you run the Perl one, and then you go down here,
[00:06:20] and you actually--
[00:06:22] Oops, fuck, I broke it.
[00:06:24] Sorry, I swore.
[00:06:24] All right, so then we're going to go down to the command line.
[00:06:34] Let's go into this proc, cdproc.
[00:06:38] All right, and cat cmdline.
[00:06:45] And there you go.
[00:06:46] There it is.
[00:06:47] The command name is literally this.
[00:06:50] Now, there's some debate.
[00:06:52] I mean, apparently you can do this in C,
[00:06:54] and that's what got us down the Go rabbit hole.
[00:06:56] This is the Go rabbit hole, in case you're wondering.
[00:06:59] There is an actually open ticket on this on Go,
[00:07:04] and Go pretty much said,
[00:07:05] now we're going to do this in the extended.
[00:07:08] We're going to allow people to do it in user land.
[00:07:10] We're not going to do it in the language
[00:07:12] because it has to stomp on argv0 in order to do it,
[00:07:17] and people don't like that.
[00:07:18] It's kind of messy and dirty.
[00:07:20] which is probably why it hasn't been done in other languages.
[00:07:22] It looks like they tried to do it in Bash,
[00:07:23] but they only kind of half did it.
[00:07:25] And again, I haven't tested Python.
[00:07:28] Python may or may not allow it.
[00:07:29] Why would you ever want to do that?
[00:07:30] So you might want to do this because you want to change.
[00:07:34] You have a daemon that's running,
[00:07:35] and you want to have it set to status,
[00:07:37] and having the PS code, you don't want to write a dashboard,
[00:07:38] like I mentioned.
[00:07:39] Another reason would be you want to obfuscate
[00:07:41] the stuff that's running on your system
[00:07:42] if you've hacked into a system.
[00:07:44] So if you've hacked into a system,
[00:07:45] you don't want people to see it.
[00:07:46] You don't want to see what's running.
[00:07:48] can actually change the way the thing was invoked so it's not immediately obvious what's running at
[00:07:52] the time. And you can't easily do that unless you have C code or something else like that. So
[00:07:59] for example, if you wanted to run some process and change it to look like it was sshd,
[00:08:05] you could actually change argv 0 or $0 in Perl and the running process looks like it's a standard
[00:08:11] process sshd. So if somebody's looking at your process, your proc table, they will just see sshd,
[00:08:16] they won't see anything else but so far and and this is why we have to test python if uh pearl
[00:08:22] and python are the ones that does this if go doesn't do this if go doesn't figure out how to
[00:08:25] do this on that particular front this will make go not so fun to encapsulate other code which is
[00:08:31] what is what the hackers are using it for right now they're they're using go to encapsulate shell
[00:08:36] scripts and stuff so that they don't they can bypass virus filters and that's cool and all but
[00:08:42] but it's also not going to work as well because go apparently cannot change the name so here's this
[00:08:49] uh this this code uh called set process name i'll let you google it uh but it uses unsafe pointers
[00:08:56] and sends a syscall directly on unix systems to do it it's not it's never going to get accepted
[00:09:02] because go likes to be cross-platform and that's not only is that sego but it's like syscall level
[00:09:07] Segoe. So it's very specific to us, very specific, I suppose, chipset or OS or whatever.
[00:09:13] So that's been fun. It was kind of a fun deep dive. And once again, my beloved Perl, I'm sticking
[00:09:21] with Bash for everything because of the cognitive overhead. It took me probably five minutes to
[00:09:25] remember how to make a loop today in Perl because I had just been so disconnected and missed like
[00:09:30] semicolons on everything because my brain is coding Bash every day, all day. And I
[00:09:37] I regret the fact that Bash doesn't have that, nor does Go apparently, which is just my two,
[00:09:44] those are my two main languages. And honestly, that kind of pisses me off. It kind of pisses
[00:09:48] me off because that was a really useful thing, not just for hacking, but for lots of other reasons.
[00:09:52] So that's all.
