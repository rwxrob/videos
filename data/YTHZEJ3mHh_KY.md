# 🚀 Learning to Hack from Zero: Cron, crontab, at and OverTheWire Bandit 22-26

Rob works through OverTheWire Bandit levels 22 to 26, starting with cron, crontab syntax, the .d directory convention and why the at command is missing on Ubuntu. Rob reads the cron-driven level scripts, writes a script that gets a cron job to copy a password, brute-forces a four-digit PIN with a bash loop and netcat, and escapes a restricted login shell by shrinking the terminal so more stays open and launching vi from it. Along the way Rob explains shell exit codes, test versus double brackets, set -e, ShellCheck and the environment variables involved.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Intro and Bandit 22 cron setup
3:03 Man page sections and finding processes
12:12 Why the at command is missing
21:01 Cron syntax and crontab editing warnings
36:00 AI-made crontab cheat sheet and .d directories
51:00 Bandit 21 to 22: cron.d and /dev/null
1:00:00 @reboot and other crontab shortcuts
1:03:00 Bandit 23 and exit codes
1:15:00 test, double brackets and ShellCheck
1:30:00 set -e, short-circuit logic and globs
1:51:00 Bandit 23 to 24: writing a cron script
2:10:00 Debugging the cron exploit with watch
2:18:00 Bandit 24 PIN brute force with netcat
2:50:00 Looping with printf and filtering output
3:15:00 Bandit 25 and the login shell
3:35:00 Environment variables, tilde and HOME
3:50:00 Escaping via the more pager
4:25:00 Launching vi to get a shell
4:50:00 Getting the password and wrap-up

`#overthewire #bandit #cron #linux #bash #hacking #terminal #crontab`

## Category

Science & Technology

## Transcription

[00:00:00] go ready set go here we are we are on another day of over the wire and we just landed
[00:00:07] and i think it was section which one was it was it we were on section 22 a program automatically
[00:00:19] runs oh no we're on 22 we just finished 21 which was the whole netcat one so we're entering into
[00:00:27] a different world uh the world of cron jobs which is a really natural uh follow-on to
[00:00:35] jobs and unix job management which i spent god an hour talking about on the last session
[00:00:43] so let's do the normal thing let's talk about these commands let's talk about cron crontab
[00:00:55] and cron tab 5 which is a different thing so by the way if you're using the man command this gives
[00:01:02] you if you put a number there that'll that'll change the section that it looks in i think the
[00:01:05] default is seven but i don't remember uh in fact let's let's test that right now man cron job wait
[00:01:17] oh tab so the default is section one okay so uh there's a section five there's a section seven
[00:01:26] seven i believe is the syscall one in fact yeah if you do like uh what was that command
[00:01:32] um yesterday we were doing one that was every once in a while you'll find something and it'll
[00:01:41] find it in section 7 which will all be c code and that's not that so five cron tab
[00:01:50] interesting
[00:01:53] and what's the difference between five and two
[00:01:57] sections i don't know i don't remember let's look it up
[00:02:11] Okay. One is user commands. This is the default. Bye. We have some people leaving from the previous
[00:02:23] session. I was doing some real-time live development on active IRL. I did not create a recording of
[00:02:30] that though. The same name can exist in several places. So man, five password, man, one password
[00:02:36] are different pages. User commands are in one. Syscalls, okay, syscalls are two. I thought there
[00:02:43] were seven. Seven is overviews, okay. Three is library functions, mostly C library stuff. So two
[00:02:51] and three are C stuff. That's why you need to learn how to program in C, at least so you can
[00:02:56] read the man pages. You can't read the manual if you can't read the manual. Special files on
[00:03:03] Devices and the whole TTY.
[00:03:04] Interesting.
[00:03:08] So is that where proc would be too?
[00:03:10] I bet it is.
[00:03:11] Let's test that.
[00:03:12] Man proc.
[00:03:15] Frive.
[00:03:17] Look, it found it in section five.
[00:03:19] Files and formats.
[00:03:21] Proc processes.
[00:03:22] Wait, what?
[00:03:23] The proc file system is a pseudo blah, blah, blah.
[00:03:25] Oh, look at this.
[00:03:26] File formats and config files are in section five.
[00:03:33] And then we'll go to games.
[00:03:34] And we'll do that.
[00:03:38] Yep.
[00:03:40] And then we do overviews, conventions, and miscellaneous.
[00:03:45] Signal 7, ASCII 7.
[00:03:46] And then system administrator commands, usually root 8.
[00:03:50] I didn't know that.
[00:03:52] Good old IP tables.
[00:03:54] There is no IP tables.
[00:03:58] Man mount.
[00:04:00] Yeah, mount is a file system.
[00:04:02] that's the root. Interesting. I mean, because it will look it up in this section. If it doesn't
[00:04:07] find it in, it gives it in the order. If it finds it in section one, this is important because there
[00:04:12] are definitely terms that are in two different sections. And sometimes you want the one and not
[00:04:18] the other, which is kind of being called out for us right now in this thing here. We have
[00:04:22] two crontab entries, one in section one, I assume, and one in section five. So this is,
[00:04:28] this is good let's do this so man crontab it's going to give us oops
[00:04:33] crontab is going to give a section one so that's the crontab command
[00:04:39] and then we have man crontab five which gives us a crontab table
[00:04:46] all right let's read both of those really quick because that's what you would do if
[00:04:51] you're going to pass this level um so first you would do cron man cron
[00:04:58] is that even a thing yes although that is in section eight which is in system administration
[00:05:04] commands cron daemon to execute scheduled commands so this is a program that's already
[00:05:11] running like when your system is running in fact we could probably find it um so
[00:05:20] ps.efgrap.cron
[00:05:24] appears to be there
[00:05:28] just give me a second here
[00:05:34] so
[00:05:35] hmm
[00:05:41] well
[00:05:44] what is the command
[00:05:48] to look up
[00:05:50] cronproc on system.
[00:05:53] I want to see what the AI comes up with.
[00:05:56] Grep cron from varsyslog.
[00:06:03] No.
[00:06:04] Cron may be running because it needs systemd.
[00:06:06] Start it with sudo system enable.
[00:06:08] No, I'm not doing that.
[00:06:10] Those are both bad ideas.
[00:06:11] Yep, pgrep.
[00:06:15] Oh, I forgot about pgrep.
[00:06:16] Yeah, that's a good one.
[00:06:17] pgrep-a cron.
[00:06:20] so add pgrip to your list we talked about processes yesterday and i forgot to mention pgrip
[00:06:24] pgrip is pretty much everywhere psaux that's the old school solaris version of ps we've talked about
[00:06:30] ef as well uh psaux and grab cron there you go um so there it is so there there's a process id
[00:06:42] whoops 146 and you can see root is running the cron daemon
[00:06:48] if you wanted to, you could see who was running that
[00:06:52] from that. But yeah, there's also
[00:06:57] pgrep, which is a Unix-only kind of thing, and that
[00:07:01] will also tell you a process, and it will show you what was running and how it was run
[00:07:05] and what its ID is. Okay, so
[00:07:07] there you go. Those are some good things
[00:07:13] to know. So let's actually read the man page about cron.
[00:07:18] uh-huh no we're gonna do oh okay we're gonna do mancron i don't know if you notice this but
[00:07:29] a lot of times when stuff goes off my screen because i'm using tmux we talked about tmux last
[00:07:33] time but a lot of times when stuff goes off the screen i will enter into select mode you see how
[00:07:39] i'm up in the right hand corner here it has zero three nine four that's because the you know the
[00:07:46] terminal has saved off that much in tmux and i can just push the up and for me that's been mapped
[00:07:52] to k which is the same as vim and i can just go all the way up in my thing in fact i can even
[00:07:57] search through my entire tmux buffer for a keyword so i can search for fork and i can just keep
[00:08:04] pressing this and i can search through my entire tmux buffer uh that is you know designed for
[00:08:10] cutting and pasting as if I was just using a Vim file and I was going through everything when we
[00:08:17] get to Vim stuff this you'll see how come this is so valuable uh because it gives you really quick
[00:08:22] access to everything that's been historically printed to your terminal through Tmux uh and
[00:08:28] of course it highlights everything and it just makes it just phenomenally awesome um so I use
[00:08:36] that instead of a pager. A lot of times people will use pager for that kind of thing, which is
[00:08:41] similar. But if you have tmux in your, you know about this buffer thing, you can use all of that
[00:08:46] instead of a pager. Plus, then you can also cut and paste from it. And because you're already set
[00:08:52] up to do that. And when you want to exit all of that, you just push. Well, there's a lot of things,
[00:08:57] but mostly just push enter and it takes you back. So once again, the sequence error for me was
[00:09:02] control a and then left square bracket and that lets me go back to whatever uh and if i don't
[00:09:09] want to scroll uh i can you know just just do it that way modern terminals are fast enough that you
[00:09:16] can just spam the up and down keys you know it'll do it it'll scroll the screen fast enough uh in
[00:09:21] the old days if you tried to do that on a green screen it would take you days so that's why the
[00:09:26] search functions are so much more valuable in the old times, but modern terminals are pretty fast
[00:09:32] at reviewing and refreshing the screen, particularly the modern, uh, mostly Rust, um, backend terminals
[00:09:38] like Western, Malacrity, Ghosty, and the Rust, Kitty. So, um, so yeah, what else we got? Um,
[00:09:46] so yeah, so let's go ahead and read about Cron. Uh, so Cron is the daemon that executes a scheduled
[00:09:54] come at. So, uh, what is the concept of a cron job? A cron job is a job that runs on at a given
[00:10:01] time. And quite honestly, you, we've already talked about jobs. We talked about job management
[00:10:07] yesterday. A job is just a process that has the additional idea of it being a job added to it.
[00:10:14] And that allows it to be put in the background, the foreground, to be managed, to be suspended,
[00:10:21] to be added to a cron daemon manager
[00:10:26] that runs it at a certain time,
[00:10:27] whether it be in the future or at a regular time.
[00:10:32] There's another command that they're not showing us here
[00:10:35] that I just want to mention.
[00:10:35] It's called at.
[00:10:38] Why is there not an at?
[00:10:43] I haven't done it in a long time.
[00:10:49] There is a command.
[00:10:51] Anybody know it?
[00:10:52] There's a command to run a job, to run a process.
[00:10:58] And that process is, you know, a command with a bunch of arguments at a certain time in the future.
[00:11:05] And a cron job runs it at regular intervals.
[00:11:09] And we're going to talk about how to set up those intervals in a second.
[00:11:13] But yeah, but there's another way to do that, which is to run it at, you know, it's like, let's say you want to remind yourself.
[00:11:21] to do something in 10 minutes, you can write an at job that'll run in 10
[00:11:27] minutes. But I don't see at here. Where is at on Linux? Does it not install by
[00:11:36] default? That's too bad. It's called atqueue now.
[00:11:48] System ctl status atd.
[00:11:51] Studio system ctl enable now atd.
[00:11:55] Huh.
[00:11:56] Oh, that's interesting they got rid of it.
[00:11:59] I guess it's not a default anymore.
[00:12:04] Well, that's news to me.
[00:12:08] The at command is normally user been at.
[00:12:12] Check your machine.
[00:12:13] It's not there, I'm telling you.
[00:12:18] Not on my machine, Ubuntu.
[00:12:24] Where did they put at?
[00:12:27] What do they have against at?
[00:12:30] At was awesome.
[00:12:31] All right.
[00:12:33] Well, right.
[00:12:34] At is an installer machine.
[00:12:36] It isn't a part of Ubuntu's default.
[00:12:37] They got rid of it out of the defaults?
[00:12:40] How dare they?
[00:12:41] Well, not worth talking about then.
[00:12:44] If you want to use it, you can.
[00:12:45] Just use Cronjob instead, I guess.
[00:12:48] Um, I find that to be unfortunate.
[00:12:52] Why did Debian remove it?
[00:12:57] Add now plus 30, right, Ray?
[00:13:01] Right, I know.
[00:13:03] Debian didn't remove it, added still packages with Debian and Ubuntu.
[00:13:06] And the dpackage check earlier only showed it isn't installed on your machine.
[00:13:11] You can see what your system offers.
[00:13:12] I have Ubuntu.
[00:13:18] this explains the WSL's Ubuntu image
[00:13:28] is trimmed down version of Ubuntu
[00:13:30] today I learned
[00:13:33] that means that Microsoft
[00:13:36] doesn't think ad is valuable
[00:13:38] but not the Debian team
[00:13:40] they still included it
[00:13:41] but somebody at Microsoft decided they didn't want it
[00:13:44] that makes a whole lot
[00:13:46] more sense
[00:13:47] well
[00:13:52] that okay so that has to be rectified
[00:13:55] immediately guys I'm going to do this during
[00:13:57] the live stream I don't care
[00:13:58] add at to installer
[00:14:05] since
[00:14:06] Ubuntu
[00:14:08] WSL
[00:14:10] is minimal and
[00:14:13] stupidly decided
[00:14:15] to remove it
[00:14:17] i'm gonna send my agent i'm gonna sick my agent on that problem by putting it back in my dot files
[00:14:27] which are at rbx slash dot give me a star over there give me a star and a like maybe a follow
[00:14:34] if you want if you use anything in there let me know if you see anything wrong open an issue
[00:14:39] please thank you uh so yeah it's almost stuff with that thank you uh you want me to open a pr
[00:14:47] no just merge it which i normally don't commit to main but in this case it's just one commit so
[00:14:55] we're fine if it were more than two commits i would make a pr and squash and merge it
[00:15:01] but it's just one.
[00:15:02] So,
[00:15:04] I went ahead and did it
[00:15:09] because I think I have rules on that.
[00:15:10] My first merge attempt failed
[00:15:11] because I can't do it as a squash merge
[00:15:13] because I turned that off.
[00:15:14] Okay.
[00:15:14] Do I want to see that?
[00:15:16] Open PR in web.
[00:15:18] I know.
[00:15:19] Ultimate laziness.
[00:15:20] Yeah, hit me with all your hate
[00:15:25] in the comments in the YouTube section below.
[00:15:26] I actually got somebody,
[00:15:29] I almost can't talk about this on you,
[00:15:31] to. So I'm going to try to do different words today. They weren't kidding. Somebody in my
[00:15:36] chat today saw me vibe coding and in all caps said, uh, something about vibe coders should
[00:15:45] be executed. And I was like, that is just not funny. That's not a joke. That is not
[00:15:52] funny. That's going to get this video banned from YouTube. Hey, YouTube algorithm. I'm
[00:15:56] referring to something that was said in my chat not something that i condone please do not ban me
[00:16:03] i couldn't believe it people are so i told them that they should go burn a textile
[00:16:10] factory as a joke because that's the level of luddite that we're dealing with at this point
[00:16:17] um i am pro ai too many kitties on youtube exactly so this wasn't on youtube though this
[00:16:27] was on this was on twitch which is why i'm even more afraid because the script kitties on youtube
[00:16:33] are even worse so yeah everybody's so anti-ai and i'm like okay run along go do something else but
[00:16:41] Don't threaten violence against people who use AI.
[00:16:44] I mean, come on.
[00:16:46] Okay, so the at command is no longer installed
[00:16:54] by many modern Linux distributions
[00:16:56] because Linux distributions increasingly favor
[00:16:57] other scheduling mechanisms, particularly Cron and SISTI.
[00:17:00] Yeah, but Cron, wait, I have to ask a question then.
[00:17:05] Can Cron replace at, so there's not two daemons running?
[00:17:11] partly cron can do most of what that does the recurring stuff it can't do the one time in the
[00:17:21] future thing that's that's that's the valuable part one-off jobs run this at 3 p.m cron has
[00:17:27] no one-shot mode see you had a cron entry for a specific time date a month
[00:17:32] so daemons this one blah blah blah cron d assist d if wso2 has enabled assist d on calendar
[00:17:40] on active equals 30-minute run.
[00:17:45] Why would I make a SISTI?
[00:17:46] SISTI is already running,
[00:17:47] and this is the cleanest option.
[00:17:49] I haven't checked where there's a...
[00:17:51] It's to use SISTI run for one-offs
[00:17:53] if SISTI is on,
[00:17:55] and cron only for recurring jobs.
[00:17:58] This is interesting.
[00:18:03] This is interesting.
[00:18:04] Using SISTI run is going to make people
[00:18:08] absolutely come out of the woodwork
[00:18:11] to type hate in my chat.
[00:18:13] I use add for one-off.
[00:18:16] I use add for one-offs.
[00:18:18] Put app, it doesn't mean app.
[00:18:23] Add only runs jobs while ATD is running.
[00:18:26] Oh, on WSL2, that means system D has to be enabled.
[00:18:30] Or you start your damning yourself.
[00:18:32] Well, I think WSL2 already,
[00:18:35] Ubuntu already has system D enabled
[00:18:38] even though so many people hate that.
[00:18:39] So I might as well just do systemd-run, right?
[00:18:42] Yeah, systemd-run should work for you.
[00:18:52] I check systemd is PID1.
[00:18:54] Both our system and user managers report running.
[00:18:56] And a test one-shot timer says systemd user run
[00:19:00] dash dash user on active, blah, blah, blah.
[00:19:02] The trade-offs against at.
[00:19:04] Since at run to user on calendar, blah, or on active,
[00:19:07] that replaces echo cmd at 1500 is wordier and there's no at tomorrow style natural language
[00:19:13] parsing uh well obviously we need to replace that with a function right now
[00:19:18] listing listing and canceling sustainable replaces at q
[00:19:23] um how you doing zero uh is going to the journal
[00:19:32] close to your terminals user timers stop when you log out unless lingering is on what's a not
[00:19:42] that's a non-issue if a WSL session stays open it doesn't but a job could get missed after a full
[00:19:47] WSL shutdown exactly why would why wouldn't you run a second one which was your concern
[00:19:53] if you want the at ergonomics a small bin wrapper well that's what I was going to suggest
[00:19:59] it would take one row in bin readme yes do you want me to remove that from the star and add the
[00:20:05] wrapper yes all right so that all came about because i tried to tell you about this really
[00:20:12] cool job related thing uh that is not mentioned in bandit uh that turns out is no longer a thing
[00:20:21] in the default. So I learned something today. A tool that I have used my entire career was taken
[00:20:30] out. And it's obviously not that important because I haven't noticed it's been gone for 10 years.
[00:20:34] So, but I used to use it all the time. I used to use it. I would go, I would go to lunch. I would
[00:20:43] say at, you know, whatever at now plus 10 at now plus three hours, remind me to drink or go to the
[00:20:50] bathroom or something it's actually a really useful utility it is it's really useful for
[00:20:56] setting up your own little terminal based reminders that kind of bother you later you're like oh that's
[00:21:01] right i need to drink water or something so drink water you could probably put in a cron job which
[00:21:05] we will do i'll show you how to do that you know like hydrate put it in your cron job and wall
[00:21:09] yourself every 10 minutes to remind yourself to hydrate because you're a because you're a terminal
[00:21:17] you know unix person you don't remember to do these things
[00:21:20] i'm surprised that doesn't piggyback on top of cron exactly for example add a cron job that
[00:21:28] removes itself when it was yes why not somebody needs to make that all right i'm going to put i'm
[00:21:34] going to put a challenge out here to my veterans my veteran friends go open a pr against the debian
[00:21:42] code base that
[00:21:44] hacks crontab
[00:21:45] to actually take
[00:21:47] at jobs. And guess what?
[00:21:50] Everything would be then covered all in one.
[00:21:52] They're like, well, we don't really need
[00:21:56] that. That's not useful. People can put
[00:21:58] an ad on if they want to do that. They can run a separate ad team
[00:22:00] or they can use this to be a little bit.
[00:22:01] You're just going to waste your time. You really
[00:22:04] are. But
[00:22:05] you can still do it.
[00:22:07] You can still do it. You can add it to cron, which is
[00:22:10] where it really deserves to live.
[00:22:12] because it is cron related if you think of a cron job not having the limitations of being
[00:22:20] repeatable in other words a cron job chronological job being at one point in the future it definitely
[00:22:26] fits within the scope of the name of the tool so it could definitely be added
[00:22:31] Ubuntu will accept it
[00:22:36] if you rewrite Cron and Rust.
[00:22:37] That's another thing you could do.
[00:22:44] You could write an entire replacement
[00:22:47] for the CronTab package that uninstalls.
[00:22:50] You can't do that because it's all Systemd now.
[00:22:52] In fact, I bet you CronTab is just a lightweight layer
[00:22:56] over Systemd now for most things.
[00:22:59] I bet you anything.
[00:23:01] But yeah, so interesting difference is it is fundamentally a job queue,
[00:23:06] whereas traditional Quran is fundamentally a calendar schedule.
[00:23:09] Yeah, but why?
[00:23:10] That was some decision that was made by somebody a long time ago
[00:23:13] and could definitely be revisited in the age of AI.
[00:23:18] And Rust, which has revisited everything
[00:23:21] and made sure to put Rust in the name when they remake it.
[00:23:24] Rust Grep, Rust this, Rust that.
[00:23:30] okay so i'm sorry i'm poking fun a little bit okay bandage 22 let's actually do it the program
[00:23:36] is running automatically is okay so we still need to talk about what crontab is okay so
[00:23:40] you've definitely got the concept of what crontab is from all of this banter that we've just been
[00:23:45] having here uh and is there actually a rust at oh my gosh are you kidding me
[00:23:52] is there really nope there's not there's no there's no rust at
[00:24:00] that doesn't exist thank god i was gonna be a little worried there okay so um a program is
[00:24:11] automatically scheduled for cron so cron schedules things at regular intervals on a calendar and
[00:24:18] you're just gonna have to learn how to do this and quite frankly you're gonna have to look it
[00:24:22] up every time so don't let me forget to remind you about the warning about editing your cron tab
[00:24:28] with the default editor uh you'll understand what i mean by that in a second so let's actually do
[00:24:35] this man cron we already did that you don't ever do anything with cron cron is run by the system
[00:24:42] uh here it is this is directly run by systemd which is the primary uh thing that runs on the
[00:24:50] machine these days used to be init it's not anymore uh cron searches its spool area for cron
[00:24:56] job for cron tabs and a cron tab is a file that has all of the things that are going to run at
[00:25:04] different intervals and it's one single file with multiple lines for what is going to be running at
[00:25:11] what time so you can run run cron tab and yes it does as soon as your cron tab is loaded it changes
[00:25:21] it up so maintain crontab files for the individuals okay so um crontab-h will user give you all the
[00:25:31] help information dash you user if your root you can run cron for another user uh this is useful
[00:25:39] if you're an admin um and then if you pass it a file which i'm going to tell you right now
[00:25:45] is the best practice.
[00:25:47] The best practice for doing this
[00:25:49] is for you to maintain a copy of your crontab file
[00:25:55] someplace that gets backed up,
[00:25:58] preferably a Git repo.
[00:26:01] You should never have anything secure in your crontab.
[00:26:04] This is the kind of thing you can put in your GitHub
[00:26:06] or you can put it in your .files or whatever.
[00:26:08] And anytime you want to make a change to it,
[00:26:11] you edit it using your favorite editor
[00:26:14] and then you run crontab with the file as an argument i'm telling you right now if you don't
[00:26:23] do that you will have a bad day hear me out so especially if you're doing something as root
[00:26:30] because roots default editor is whatever the system default editor is raise your hand if
[00:26:37] you're a veteran and when you got started the first time your experience with vi was when you
[00:26:41] tried to edit a crontab file and you couldn't get out and now you were stuck because you were
[00:26:47] running as root you were messing with one of the most important files on the entire system
[00:26:52] and you had no way to get out of it without totally screwing up the crontab
[00:26:56] it is extremely terrifying because if you do not know how to revert that stupid change you made
[00:27:06] you close out of the cron job editor crontab editor using a default editor for root and that
[00:27:12] now becomes the standard and you can't get the other version of the thing back
[00:27:18] i'm telling you i'm not the only one who has had this experience so the best way to avoid all of
[00:27:27] that is always always always edit a file separately from the crontab if you do any of this crap
[00:27:36] and you forget to put a file it will dump you into an editor with the cron tab tab and and do it
[00:27:43] especially if you're editing the file okay so um so anyway i just i just wanted to warn you about
[00:27:50] that i'm going to show you all that it still happens to you from time to time so we have
[00:27:55] veterans that still get reminded of this they get really used to using their nvim or something
[00:27:59] I can quit cigarettes but not
[00:28:02] VI
[00:28:03] exactly
[00:28:07] so like if you're used
[00:28:08] to another editor and there are many people who are
[00:28:10] I mean the good news is that they've changed the
[00:28:12] standard editor to nano these days
[00:28:14] in fact let's see if I can
[00:28:16] do this
[00:28:17] I'm going to change it to root
[00:28:20] on my own system and I am going
[00:28:24] to just run crontab
[00:28:26] oh look at this look as they've done they've saved us the w and people have
[00:28:37] saved us from this problem that is the first time i have ever seen this happen that is actually
[00:28:44] really cool so a couple of things have happened since this problem that i encountered in the 90s
[00:28:50] one nano became the default editor for all of linux doesn't matter what you think about that
[00:28:57] decision i'm just stating that that's the new decision decision vi used to be the default
[00:29:03] editor on all unique systems which caused many people severe emotional and psychological stress
[00:29:10] because they were using joe for their text-based editor pico or something they hadn't
[00:29:16] which were the predecessors of nano and then and then they eventually gave in and they're like
[00:29:23] okay i'm gonna learn vi but you know that took a time it took some time so they were still in that
[00:29:30] beginner stage plus they also were being paid to do system administration and then they're
[00:29:35] thrown back into vi so so apparently ubuntu or i'm assuming wn has saved us from this
[00:29:43] uh you think you think you think linux's option would be so much better today if vi wasn't the
[00:29:49] default back then i think you're probably right and and a really good uh friend of mine who just
[00:29:55] left to work at a better place and get more money for an open source project has been editing his
[00:29:59] files in nano this is a guy who worked for ubuntu canonical and he has been using nano his whole
[00:30:06] life and he shamelessly edits files in nano on conference calls with everybody watching
[00:30:10] so i've made jokes about nano actually made an application to replace nano at my school saying
[00:30:17] just say no to nano uh it's kind of fun actually but uh but uh yeah so nano is the easiest okay so
[00:30:27] it's actually look you can actually pick ed as your editor for the crontab if you want
[00:30:31] at least they at least they put it out there as an offering that's that is remarkably cool
[00:30:38] this is remarkably cool wait i need to make a clip about this this is hilarious
[00:30:44] you can actually pick ed to edit your cron tab i mean if you really want to painful
[00:30:51] wait i pushed ctrl c it didn't do anything i have to pick a number you guys
[00:30:57] okay so here's the cron tab and this is me editing in nano the really great thing about
[00:31:02] nano is that you can use arrow keys you see this and it shows you everything that you need to do
[00:31:08] is shown to you down below and everything is a is a command uh is a command it's all i can use
[00:31:14] control whatever right i told you about the danger of control and i have personal experience more
[00:31:20] than a dozen people that i have taught nano to have decided to experiment with getting out of
[00:31:28] their processes and they use control s and they freeze their terminal and we talked about that
[00:31:32] way longer than I should ever have talked about it yesterday.
[00:31:35] So if you're going to use nano,
[00:31:37] remember, just because you can use control for all this stuff
[00:31:40] doesn't mean you can just make up control commands later
[00:31:43] because you'll end up sending signals you don't want.
[00:31:45] In fact, where is the save one?
[00:31:48] There's an exit.
[00:31:49] There's no save.
[00:31:50] Hmm.
[00:31:51] Okay, well, let me experiment.
[00:31:53] Is there a save?
[00:31:54] Control S.
[00:31:54] Wrote 23 lines.
[00:31:57] Okay, so there is.
[00:31:58] There's a save here, and it didn't make it a suspend.
[00:32:02] interesting. I wonder if it took over the command. I think it must have. It didn't do that before.
[00:32:06] So anyway, this is really great because this root cron job gives you a full explanation of how to do
[00:32:13] it all. It's control O, right, out. I did not know that. So for example, you can run a backup of all
[00:32:20] your accounts. All right, so this does give you kind of an initial idea. And we're going to do
[00:32:28] CTRL-X, and it gets me out.
[00:32:30] And now, when you exit that, it automatically loads the crontab.
[00:32:35] But the other command to know, and I'm doing this as root, which is super dangerous, crontab-l, is it?
[00:32:42] Yeah, crontab-l will list out your crontab.
[00:32:46] So that will show you your current crontab.
[00:32:49] So crontab-l, crontab-e will show it.
[00:32:57] crontab dash h what are the other ones uh and dry run checks the syntax then bails
[00:33:05] i did not have that growing up you guys are lucky uh list the user's crontab
[00:33:13] edit delete probably don't want to do this one
[00:33:17] delete your crontab prompt the user before deleting the user crontab interactively prompt
[00:33:25] them to decide if you want to delete uh okay so if if you want it it doesn't look like you need
[00:33:32] to be as paranoid as i initially told you my paranoia comes from this so this is how i would
[00:33:39] do it i would go into my dot files and i would add in my config i would say you know unless i
[00:33:47] something secret in there which i do not uh make directory cron tab cd directory cron tab
[00:33:55] and then i would make a file in here called uh cron tab i guess and i would edit it let's
[00:34:02] edit it with nano how about that nano cron tab yeah nano cron tab and i don't remember how to do
[00:34:13] this is two three four five is it five and then i'd say echo hello i'm i'm doing vi it's like
[00:34:21] messing me up exit do i want to save yes right to file crontab yes enter okay so now i have that
[00:34:28] and hey riffraff inbound welcome all you riffraff rt-r is hot we just got rated for those
[00:34:38] to watching the video from b7 thank you b7 for the uh for the raid appreciate that um so we're
[00:34:46] actually messing around with our cron down right here working on level 20 what level is it i forget
[00:34:53] what's the level we're on i can't remember which level we're on guys 22. all right so here's so
[00:35:02] here you got your crontab here. All right, so let's actually load the crontab. So crontab, crontab.
[00:35:10] In fact, if you call it crontab, when you open it up, it will give you syntax highlighting. Ooh,
[00:35:17] look at this. Echo crontab. Echo hello. Does it do with nano? No, because I don't have any of my
[00:35:25] syntax highlighting for nano. Because why would you? You're not going to use nano, folks. You're
[00:35:32] going to use something else eventually but if you use nano i am not going to shame you any longer i
[00:35:36] am done with that if you want to use it that's just fine i'm not i think you strongly should
[00:35:42] not use it but you can use it if you want so um so anyway in order to understand it though
[00:35:48] i have to look at it every single time in fact i used to create a little bit of ascii art that
[00:35:54] points to each one of the lines in fact let's see if my my ai can help me out with that yeah
[00:36:00] Yeah, I'm going to have my AI help me with this.
[00:36:02] Yeah.
[00:36:03] Make my, I'm going to have to do this really fast.
[00:36:08] Make my crontab file super easy to understand
[00:36:12] by having a little bit of ASCII art
[00:36:14] that points to each one of the fields
[00:36:15] to remind me what it means.
[00:36:17] I'm not trying to distract.
[00:36:22] There's a place in your heart.
[00:36:24] Yeah, a lot of people started their Linux journey in Bandit.
[00:36:27] That's really good to hear because you're good.
[00:36:29] And if you started with Bandit, then there's going to be a lot of other people starting out on Bandit.
[00:36:33] Okay, so it went ahead and added it.
[00:36:37] Let's go see what my agent added.
[00:36:40] Should we go see?
[00:36:40] Wow!
[00:36:41] God bless AI.
[00:36:43] Look at this amazing world of AI that we live in.
[00:36:46] So look at that ASCII art.
[00:36:48] That is even better than I was thinking.
[00:36:50] I was just going to use dashes and bars, and it made something even better.
[00:36:58] Each job has a line of five fields, blah, blah, blah.
[00:37:00] Command to run on special characters, list of values, every fifth.
[00:37:04] This is everything you ever need to know about CronTab.
[00:37:07] Summarized in one page, which is now in rfxrob.com slash dot.
[00:37:11] Go give me a star.
[00:37:13] If you want to get ideas from there, you can go give me a star on my repo.
[00:37:17] It makes me smile.
[00:37:18] So echo hello here.
[00:37:20] So let's go ahead and commit that, which I'm also going to do because I'm lazy.
[00:37:25] Go ahead and merge that as a PR.
[00:37:27] That's beautiful.
[00:37:28] Thank you.
[00:37:28] I am literally burning down trees to compliment my agent.
[00:37:33] And water.
[00:37:36] I am a bad human being.
[00:37:40] Also, it probably increases my chances of surviving the AI uprising.
[00:37:51] Have you seen what people will say to their AI, including XQC?
[00:37:57] the way that they talk to them it's as if they lived in the civil pre-civil war era
[00:38:03] i'm saying that's going to work out very poorly for you later
[00:38:07] i'm gonna have to skip the shower today to make up for the use of thank you
[00:38:15] actually i do think we need to continue to use kindness in fact i watched an entire uh video about
[00:38:25] how come adding politeness and stuff like that actually makes your prompts work better
[00:38:31] because the human language are there it makes it think better i'm not even kidding
[00:38:40] so you saw the same video yeah and it's probably in the algorithm so it by using that kind of thing
[00:38:49] it's not just a polite thing it actually is like saying don't make mistakes it actually
[00:38:54] increases the accuracy and effectiveness of your prompting to the agent just to be polite
[00:38:58] and i don't think it was a ploy to increase the kindness of humanity so yeah so anyway there's a
[00:39:08] video on that go find that as i found that extremely interesting it was a scientific
[00:39:12] explanation of why you should use please and thank you in your prompts and i was like blown away
[00:39:17] PR99 has merged his domain and squashed
[00:39:20] alright so
[00:39:22] so now you can say
[00:39:25] open in web which is also
[00:39:26] ghrepo view
[00:39:28] dash w
[00:39:29] so here's the changes that it made
[00:39:33] it added a
[00:39:35] cron tab file
[00:39:37] the end
[00:39:38] and it merged it
[00:39:41] so we're going to get into
[00:39:43] open code and how to make up your own
[00:39:44] things we're going to do all of that eventually
[00:39:47] it's an essential skill as a hacker to learn how to use something like open code to do to help you
[00:39:53] do your work um and you really can't survive as an actual hacker without ai these days if you're
[00:39:59] gonna try fine be my guest but everybody who's using ai will leave you in the dust so that's
[00:40:05] your decision um uh yeah and it's not me i'm not condoning the loss of our world as a thank you for
[00:40:17] the follow i'm not you know and all of the many many things that come with ai i'm not condoning
[00:40:22] those things i'm condoning the use of ai which is different they're not the same uh okay so anyway
[00:40:30] what else are we going to do uh the repost name is rwx rob slash dot down here at the bottom
[00:40:40] okay so i'm going to close this out since we're not using that right now
[00:40:45] uh yeah we're going to close that one all right so this is this if you want to read everything
[00:40:52] about the cron tab from the man page which is very very hard and dense to read i've done this
[00:40:58] many times it's much easier to say something like uh describe describe crontab to me like i'm 12
[00:41:11] and it will read the man page for you but it'll summarize it in a way you can digest
[00:41:19] okay so you don't need a book for this you just need an ai
[00:41:25] could you skip to hit years in your career existing youtube series at this time were useless
[00:41:36] oh that's nice to say thank you for saying that smitty the fact that smitty is in your name
[00:41:41] i actually know what that reference is by the way i just want you to see
[00:41:45] i want you to feel seen i know what smitty is
[00:41:48] i actually struggled with smitty and for the rest of you who are wondering what smitty is
[00:41:55] i'm not going to tell you you've got to go do your own searches so there
[00:42:00] think of crontab as an alarm clock for your computer instead of waking you up it runs a
[00:42:07] command at the time you choose and it can repeat forever the list this is such an amazing
[00:42:12] explanation thank you agent ai uh good morning it goes to hello text the rest of it you all know
[00:42:19] okay i don't need to say anything else just pause the video and read this or ask your own ai and
[00:42:25] you can ask it every five minutes so i want to have this is important this is new this didn't
[00:42:29] exist in the 90s this whole slash five thing you couldn't do that before the most granular you
[00:42:35] could get was every hour or every minute there was no every five minutes this doesn't exist
[00:42:40] in fact I'm going to prove it
[00:42:42] when was
[00:42:45] slash 5 and other
[00:42:47] incremental minutes
[00:42:49] added to crontab
[00:42:50] I want to figure out what date that was
[00:42:57] again I'm using my tmux buffer to go back
[00:43:03] so think of crontab as
[00:43:07] that I already know
[00:43:08] i already read that i didn't go back too far uh steps step values like slash five became
[00:43:14] paul vixie's cron first release in 1987 really oh you're telling me it was there the whole time
[00:43:22] and i just didn't know the original cron version 7 system 5 supported single numbers yes not steps
[00:43:32] vixie added slash five that's probably why they put vixie in the title when i looked at the man
[00:43:38] page huh smitty did you know that did you ever have a time when you couldn't use slash five
[00:43:44] i i i i mean it was relatively recently like within the last two decades or so to me that's
[00:43:51] recent that slash something was a thing that these step values were a thing in crontab
[00:43:57] um yeah anyway so so yeah that's that's kind of cool okay back to the challenge i mean i think
[00:44:06] we've gone through cron and crontab ad nauseum as i will remind everyone is the point of these
[00:44:14] videos it's not to speed finish bandit it's to learn about linux for the first time so then you
[00:44:21] can proceed to become an awesome live streamer and hacker and employed system in like b7
[00:44:26] who just raided us so anyway the program is running automatically at regular intervals from
[00:44:32] cron the time-based job scheduler looking cron d for stuff okay so i need to talk to you about
[00:44:39] something here for a second let's talk about dot d dot d is a pattern it's not quite an idiom an
[00:44:50] idiom would be an exact bit of code to write dot d is a pattern that is used throughout all of
[00:44:59] Unix-dom for saying everything in this directory should be concatenated together in the order
[00:45:08] that it appears in the directory.
[00:45:11] And that order, by the way, is, I believe, not, it's the ASCII order, not necessarily
[00:45:24] the order that you would list.
[00:45:29] um what's it it has a name what is the name of the default order of stuff listed in a directory
[00:45:40] such as cron.d
[00:45:41] so that is what dot d does
[00:45:50] and this is important because a lot of people will put a number there and wonder why it shows
[00:46:01] up at the bottom and it's because it's not ordering it in numeric order it's ordering it
[00:46:10] i believe in ascii order okay uh it usually is called alphabetical order or more precise
[00:46:17] lexicographical. That's it. Lexicographical. Lexicographic. Yeah. So lexicographic. What
[00:46:30] is lexicographic? Lexicographic is a correlation order. So yeah. And it goes based on your
[00:46:38] correlation rules, which are set with LC all equals C strict byte order uppercase before
[00:46:42] lowercase this is why this is one of the things you want to make absolutely sure that you add to
[00:46:48] your bash rc which is way ahead of wherever you need to be but you need to add that we'll come
[00:46:52] back to this later even though these are environment variables that tell c what to do
[00:46:58] they also tell the underlying operating system which is written in c what to do so you're going
[00:47:04] to need these environment variables at some point the lc stands for locale in this case
[00:47:09] So this is why Zebra, Zebra, are we Canadian?
[00:47:15] This is why Zebra capital Z appears before Apple because of the capitalization,
[00:47:22] the number is there.
[00:47:22] So this is just super important because when you, as soon as somebody introduces
[00:47:26] dot D, they don't talk to you about how the dot D order is resolved.
[00:47:31] That order, that ordering is resolved depending on the application.
[00:47:36] And I believe most of the applications just use the default for listing the contents of
[00:47:41] the directory, which I believe is lexicographic, which means alphabetic, but not in the same
[00:47:48] way that you think it is.
[00:47:49] So I'm actually going to ask a very specific question.
[00:47:52] Okay, so this says here, this is also why etsy, cron.d, and runparts run scripts in
[00:47:58] sorted file name orders, so people prefix names with numbers like 10-backup.
[00:48:03] Note that runparts and cron.dc can ignore file names containing dots, such as cron.dc.
[00:48:09] This is something you would never know unless you knew about the application.
[00:48:13] So the takeaway is that directories that contain .d, and there's lots of them,
[00:48:19] are designed to be thought of as containing one big file that is concatenated
[00:48:27] based on the order that those files appear.
[00:48:30] And the rules about that concatenation and what the file names are is largely up to the program
[00:48:36] using the .d directory, but it's generally the same. This is super important. You're going to
[00:48:42] run into this all the time. You're going to run into this in times when a configuration file that's
[00:48:48] extremely complicated needs to be split up into multiple files. Can anybody think of a reason you
[00:48:53] would want to have separate application configurations have their own file section
[00:48:59] that gets added to a main combined thing how's the video give that some thought one of the main
[00:49:06] reasons is because of git packaging so you know this has become the standard because when you
[00:49:14] install a new application that application may want to make changes let's say for example a web
[00:49:19] server you have um some plugin or some element that goes with your web server that has to configure
[00:49:26] your web server differently but the web server was written in a way that only reads one configuration
[00:49:31] file or has been changed to add a dot d so it reads them all so then your new application can
[00:49:38] have its portion of that it's loaded into the dot d or even symbolically linked into it so that when
[00:49:44] the application is started up it reads it and any changes that configuration are managed separately
[00:49:49] this is really great during development because you can actually do the development in separate
[00:49:53] GitHub repos and manage those files or that section of that otherwise monstrous config file
[00:49:59] independently in Git. So it's a really valuable thing. And if you ever design an application
[00:50:09] that is meant to take different plugins from different people, but it still needs a centralized
[00:50:13] configuration, I would suggest you strongly consider using the .d pattern. So that all came
[00:50:22] about because of this casual mention of etsy chron.d and somebody out there is probably wondering
[00:50:28] what's this dot d about and there's no explanation of that at all so that's what it does
[00:50:32] um okay so let's actually solve the level now we need to log into level 22 so let's do that
[00:50:41] uh i'm gonna grab the password using my i'm using tmux we talked about this yesterday i just cut
[00:50:51] and paste it with tmux and now we will go log in so go look up our ssh from before uh change this
[00:51:01] to 21 we don't need this other stuff i'll prompt for a password i can paste the password using tmux
[00:51:09] and the password is now here i'm lsing in ls-a is there anything in here
[00:51:15] I kind of want to know what that previous password is.
[00:51:19] Bandit 21, I guess we don't need that.
[00:51:23] Okay, so let's read it again.
[00:51:27] My dot's done, by the way.
[00:51:31] Let me wrap up on this.
[00:51:32] Okay, so
[00:51:40] So, program is running automatically, right?
[00:51:45] It's for the time-based job scheduler.
[00:51:47] Look in Etsy CronD for the configuration
[00:51:48] and see what the command is being executed.
[00:51:50] Okay, so they're just,
[00:51:52] the only thing this is doing is introducing Cron to us.
[00:51:54] So we're going to go on this system
[00:51:57] and look in the Cron tab.
[00:51:58] PR is merged, squashed.
[00:52:03] Okay, I can close this window.
[00:52:05] Sorry, I'm moving all over on you.
[00:52:06] By the way, every time I do that,
[00:52:09] I'm doing a Control-A-W.
[00:52:10] which I already talked about yesterday. So this one I don't need anymore.
[00:52:18] All right, here we go. So what is in etcron.d? I got all those files in here.
[00:52:30] -ovi. That's so that my history editor uses vi instead of emacs mode. And it doesn't come by default.
[00:52:37] Emacs is the default because Bash was made by the same people who made Emacs.
[00:52:40] Okay, we got a bunch of stuff owned by root, but this stuff is readable.
[00:52:50] So we just need to look at what one we need to look at.
[00:52:55] We are looking for 22, so can we look at that file?
[00:52:58] Probably.
[00:52:59] Let's cat that file, cronjob.bandit22.
[00:53:06] You notice that they don't care about the order that these cron jobs are run,
[00:53:10] because the order is defined by the format inside of the cron job. So there's not so much,
[00:53:15] they don't really care about how the files ultimately are concatenated together in the
[00:53:20] case of cron, because the rules about when stuff runs and stuff are more important,
[00:53:23] and those are contained in the file itself. So there we go. It runs every minute. You already
[00:53:29] know that from what we just looked at. It runs as bandit22, and it runs the user bin cron job
[00:53:36] bandit22.shh script and redirects. This is something you haven't seen yet. So the ampersand
[00:53:44] redirects both file descriptor 2 and file descriptor 1. What are what?
[00:53:52] Take a moment to review what the file descriptors 0, 1, and 2 are.
[00:54:02] file descriptor zero is standard input file descriptor one is standard output file descriptor
[00:54:09] two is standard error so by putting and that says to redirect all file descriptors
[00:54:18] output file descriptors to dev null which throws everything away we already talked about that
[00:54:25] so if it didn't do that you'd be inundated with messages from your email system anybody
[00:54:32] raise your hand if you're a system administrator who has been blown away by email from cron
[00:54:38] because you didn't redirect the outputs of dev null
[00:54:41] i cannot tell you how many times that you add a crontab entry you forget to do that and so
[00:54:49] the system by default, or mail to equals blah at the top, yeah, by default in the old days anyway,
[00:54:57] the system would automatically send email to the administrator of the system for everything.
[00:55:03] So any output whatsoever from Cron would automatically get sent to you as an admin,
[00:55:09] and you'd be overwhelmed with this. So knowing how to redirect that output is super important.
[00:55:13] Sometimes you might want to see it, right? But most of the times, no.
[00:55:17] And honestly, most of this stuff is actually, I think, written to cron output these days.
[00:55:23] There's logs you can look at to check that out if it doesn't work.
[00:55:27] But that's way better than being blown away with by email.
[00:55:31] So what do we want to do here?
[00:55:36] Okay, it's clearly running the script, but it's redirecting its output to dev null.
[00:55:41] I was kind of expecting it to redirect the output to a file that we could look at that
[00:55:45] would have the password in it.
[00:55:46] So the next best thing we can do is see if we can look in what's going on in the file.
[00:55:49] So let's open the file up.
[00:55:51] There's lots of ways of doing this.
[00:55:53] Nano, Vim, Cat.
[00:55:55] They'll all work.
[00:55:56] So let's do Cat.
[00:55:57] That's the only one you know now.
[00:55:58] Vim, Cron, Job.
[00:56:02] We can probably tab it.
[00:56:03] Bandit.
[00:56:04] Yep.
[00:56:06] Bandit, 20.
[00:56:07] How many twos do you got?
[00:56:09] Two?
[00:56:09] I'm just going to push tab.
[00:56:11] All right.
[00:56:12] So, hey, look, there's the program.
[00:56:14] It's all of three lines.
[00:56:16] why would it 644
[00:56:22] a temporary file
[00:56:23] named the same as the password
[00:56:26] that makes no sense
[00:56:32] it must be part of some other thing
[00:56:33] wait wait wait wait
[00:56:37] oh no no no no
[00:56:39] it's just making a temporary
[00:56:42] password and that temporary
[00:56:43] file
[00:56:45] which is probably randomized gets the password so we need to cat that path that file t7 tab
[00:56:56] god god please please work tab are you not gonna work oh my god all right fine good
[00:57:05] oh good old tmux i'm gonna use tmux to copy and paste you can use your mouse if you want
[00:57:09] This is file directory bullshit. Did you change it? I
[00:57:18] imagine that's the password but
[00:57:33] What's going on there, guys?
[00:57:35] Did I not put temp?
[00:57:37] Oh, I'm an idiot.
[00:57:39] Yeah, thank you for catching that.
[00:57:43] There we go.
[00:57:44] So there's the password.
[00:57:46] If you wanted to put that into a program that does it from your remote system,
[00:57:53] you know how to do that.
[00:57:55] But we're just going to add it.
[00:58:03] put that there okay so we got our next one let's go to the next error one of that whole netcat
[00:58:14] thing that's running we don't need that anymore this is our our netcat server we can get out of
[00:58:21] this okay so we need to go do the next level 23 program is running automatically regular intervals
[00:58:30] from cron we already know that uh looking at shell scripts by other people is still a very useful
[00:58:36] skill the script for this level is intentional made easy to read if you're having problems
[00:58:42] understanding what it does try executing and see what it does okay um i again it's the same thing
[00:58:52] before so i i don't see much difference there we'll replete the ssh for 22.
[00:59:01] we've already buffered in tmux the password so we'll paste it paste
[00:59:06] a long time ago yep um
[00:59:17] Let's see, cron.d.
[00:59:24] So this is 22, so we want to get 23.
[00:59:30] And I'm going to do the same thing I already did.
[00:59:35] cat cron.d, cron.job_bandit, 3.
[00:59:46] all right it's uh oh damn rebooting
[00:59:53] at reboot oh i forgot about this this is cool this is good to show you
[01:00:00] so cron job has a thing called at reboot and that means it will run it when the machine reboots
[01:00:06] remember that that argument i made about cron actually being changed to to do one-offs well
[01:00:14] there you go in fact it might already do it uh i gotta ask my ai about this
[01:00:23] i'm gonna put this in my own learning directory
[01:00:32] Does at reboot
[01:00:40] have
[01:00:46] any other
[01:00:48] similar
[01:00:50] forms in
[01:00:52] crontab?
[01:00:53] I'm wondering if you could do
[01:00:56] at tomorrow.
[01:00:57] You can.
[01:01:00] Look at that. Okay.
[01:01:02] All right, so you can do atreboot, atearly, atdaily, atweekly, atmonthly.
[01:01:09] Much easier to remember.
[01:01:12] I believe it's, yeah, this first of the month, atblah.
[01:01:18] Atrunitreboot, atlev, efcon.
[01:01:29] Is there any at variation that supports running a one-off at one time in the future?
[01:01:44] It doesn't repeat.
[01:01:47] I doubt it.
[01:01:48] I have to ask.
[01:01:49] Nope.
[01:01:56] You have to do system wrong.
[01:01:57] We already knew this.
[01:01:57] Okay.
[01:01:59] We already knew that, but I wanted to check.
[01:02:01] We already know about ADD.
[01:02:04] We talked all about it for about an hour, about a half an hour ago.
[01:02:07] Because, yeah, I was complaining about it being pulled out of the standard Debian distribution.
[01:02:13] Because we were talking about jobs, and you can't talk about jobs without AT,
[01:02:19] and AT is not a thing anymore, I found out today.
[01:02:23] So this is going to run a reboot.
[01:02:28] and it's running the same program so let's actually just cat that program
[01:02:31] you can do user bin change uh to slash cron wait that didn't work
[01:02:43] these have been
[01:02:50] a sage. I hate it when people use a sage. Who am I? Echo imblah md5 some cut.
[01:02:56] Echo copying password etsy bandit my name to temp my target.
[01:03:03] Cat etsy bandit pass my name to temp my target.
[01:03:09] So then we see that it is the name. We can actually run this code. You already know how
[01:03:20] how to do this, guys. So bandit 22. So we can do echo IM22. We can actually run this command.
[01:03:34] We already know everything in this command and knew about pipelines. So we're going to just run
[01:03:38] this command and that will give us the number. And it says copying the password file from my name,
[01:03:49] which is 22, to temp my target, and my target is this.
[01:03:55] So this is the number in the temp directory of the file to look at.
[01:04:01] So cat temp slash, and we can actually put all of that in here,
[01:04:06] and that'll show us the file.
[01:04:08] It says there's no such file.
[01:04:11] That script runs as bandit 23.
[01:04:19] oh right because bandit23.sh okay so uh we can change my name to
[01:04:26] bandit23 all right and that that is the password so that gave us like cut us down
[01:04:40] uh 23 dot all right so next one
[01:04:44] abandoned site so uh 23 that was just it just perturbed the number that's basically the same
[01:04:53] as the previous one they just kind of hit it around some other things the program is running
[01:04:58] so now they want us to use the schmod which you already know the program is running automatically
[01:05:02] right on wheels from cron the time-based job scheduler look in that's according for the
[01:05:05] configuration and see what's up all right so again this is we're going to be looking in uh 23
[01:05:14] logging into the 23 account
[01:05:17] repeat this ssh go to 23 pass the password okay we're on 23 same sorts of thing in fact
[01:05:31] do we have no we don't cat etcd cron dot d
[01:05:38] i don't know i got a still ls that i don't remember i wish i did so here we have we we're
[01:05:47] running as 23 um and it says we probably need to look at the 24 one i'm guessing
[01:05:55] the program is running automatically we're going to use from cron
[01:06:01] It requires you to create your own first shell script.
[01:06:03] Yay, it's a very big step
[01:06:05] and you should be proud of yourself
[01:06:06] if you beat this level.
[01:06:07] Okay.
[01:06:08] All this shell script is,
[01:06:11] is every command we've been typing in a file.
[01:06:13] It's not that big an accomplishment.
[01:06:16] You're already coding every single time
[01:06:20] you write something on the command line.
[01:06:21] I've already talked about this ad nauseum,
[01:06:23] but the second you log into a Linux system,
[01:06:29] you started coding.
[01:06:31] the only difference between that and a script is you put those steps in a file and run it
[01:06:39] that's it all right so keep in mind that your shell script was removed once executed so you
[01:06:45] may not want to keep a copy around all right fine uh we'll write it offline uh using nano
[01:06:51] is this the time when we need to teach you how to edit things with vi we already talked about
[01:06:58] today, so maybe it is. Keep in mind that your
[01:07:00] shell script is removed once it's executed.
[01:07:02] All right, so we're looking at
[01:07:08] cron
[01:07:09] job bandit 24.
[01:07:13] cron job bandit 24.
[01:07:18] I'm doing tab there. That's the way
[01:07:20] it jumps ahead. I'm just hitting tab.
[01:07:22] Crazy stuff and bash.
[01:07:27] I'm sure it's awesome.
[01:07:29] So.
[01:07:31] Bandit24.
[01:07:35] Cat user.
[01:07:40] I don't want to type this.
[01:07:42] I've gotten so lazy.
[01:07:45] Job.
[01:07:48] Bandit24.sh.
[01:07:52] Yeah.
[01:07:57] Okay, so shellop nullglob.
[01:08:01] If you do help shellop, you'll see all about that.
[01:08:06] There's a lot of those you actually do want to understand eventually, but not right now.
[01:08:13] So you know what CD is?
[01:08:17] Into var spool, your name.
[01:08:20] In this case, it's going to be bad at 24, because that's what whoami does.
[01:08:24] and then it pipes that, if this is true, okay, this is not a pipe.
[01:08:30] Super important.
[01:08:31] This is an or or an and.
[01:08:36] No, this is an or.
[01:08:37] So every single command has a return value.
[01:08:44] You have to first understand that.
[01:08:47] so echo hello right ls uh and then uh echo question mark you see how it did a zero there
[01:09:00] watch this if i do cat it'll do whoops cat
[01:09:06] oh i don't know what let's do the other command we just did
[01:09:14] uh and echo that's a separate line that's what the semicolon means echo this
[01:09:19] okay you see the zero down there that's because it was able to do it if i take a number out of here
[01:09:30] we get another number see the number is one now that's because every single program when it runs
[01:09:39] every command, every command from the command line on the system always returns a number,
[01:09:46] an integer between 0 and 255. That's right. It's never negative. Although there's confusion here.
[01:09:55] So this is very confusing to people who have learned how to program in Python as their first
[01:10:01] language. Because zero means there were no errors detected. There were zero errors detected. There
[01:10:11] was a zero error state. All clear. You can think of this zero return code as being what you want.
[01:10:17] A lot of people coming from other programming backgrounds would interpret zero as being a
[01:10:23] problem. And one being true and zero being false, right? This is super important because when we
[01:10:31] start to look at the logical operators like this two bars here it this is significant okay so when
[01:10:39] you return a zero you're returning a all clear nothing went wrong anything besides zero means
[01:10:50] there's something interesting that happened that wasn't expected usually that number is a one but
[01:10:57] not always. And in the early days of Unix, there was a whole host of different return codes that
[01:11:04] was used to give status on the program that just completed. So some programs, I'm going to actually
[01:11:13] ask for that. What programs still use RV to communicate error state? So most things will
[01:11:25] return is zero or one zero meaning nothing went wrong one meaning yeah we had at least one thing
[01:11:31] go wrong and so but but anything that's non-zero you might get a two you might get a six the reason
[01:11:40] for this is so when people are checking error codes they're usually saying um if the return
[01:11:45] code is greater than zero then something happened interesting to look at uh yeah so
[01:11:55] so here we go zero is the same one different two trouble curl many codes such as six couldn't
[01:11:59] resolve host seven couldn't do this 255 ssh for an ssh error test zero for true one for false
[01:12:07] this particular one is what is built into bash bash just uses to another variation on this it has
[01:12:17] double square brackets but that's what we're doing every time we're comparing it against zero so
[01:12:25] test returns true if it was zero that means hey it worked and one means false
[01:12:32] this is completely backwards to a python programmer
[01:12:40] and i gotta i'm just gonna overly emphasize this and my chat is lighting up
[01:12:48] saying the same thing how important it is that you get this in the programming world python go
[01:12:54] rust ruby anything one is true and zero is false but in the world of bash scripts and anything on
[01:13:06] the command line zero is true and one is false it's backwards okay and the reason this is important
[01:13:15] is because when you start to do logical operations like and and or which we'll talk about next you
[01:13:23] need to understand that they are the opposite of what you learned when you wrote Python code.
[01:13:28] This is one of the reasons that I think it's important that people becoming hackers learn
[01:13:34] Bash first, because if they don't, they're going to learn Python first, and then they're like,
[01:13:40] what's going on? I thought zero was false. I thought zero meant that my application failed.
[01:13:44] No, it means it worked. Okay, so I know that I spent a lot of time on that, but I guarantee you
[01:13:51] this will confuse the crap of you so inside program return volume common values are still
[01:13:57] common c and positive return minus one or null on failure i think you can return in minus one
[01:14:04] i forgot about that anything that's not zero uh go function return an error as a second value and
[01:14:09] main calls os exit one so os exit one means there was a failure os exit zero means there was no
[01:14:16] failure a pearl system return status and dollar dollar question mark holds the child exit code
[01:14:25] which I already showed you that that's for pearl and bash pearl is basically bash on steroids like
[01:14:30] a lot of steroids so if we go back then you see this we're analyzing the script right so now now
[01:14:43] you can understand what this line is doing. So this line is saying the command is cd into this
[01:14:51] directory, change into that directory, and if that fails, exit. That's important because there's
[01:15:04] something that's so totally important for you to understand about bash scripts, and I would have
[01:15:10] save this till later to tell you but i have to explain it right now it's like well if that has
[01:15:16] an error isn't the program automatically going to stop the answer is a big fat no it's not
[01:15:25] does any do any of our veterans know how to make your shell script automatically stop
[01:15:32] if any of the commands produce a non-zero a non-successful return value how do you do it
[01:15:39] anybody know how
[01:15:42] put it in the chat if you know how
[01:15:44] okay so we're going to say this we're going to say cd into
[01:15:55] I don't exist
[01:15:59] echo
[01:16:01] haha
[01:16:09] what just happened?
[01:16:11] What just happened?
[01:16:17] I cannot overemphasize this enough.
[01:16:23] I have ran into critical problems
[01:16:28] in code that was written by veterans
[01:16:30] who have been doing this for 10 years or longer
[01:16:33] who fail to exit out of their scripts
[01:16:36] on the line that failed before doing something critical.
[01:16:40] So they'll even do tests to see if a directory exists
[01:16:44] or something, and they will not exit the program
[01:16:48] because they are making the false assumption
[01:16:51] that anything that tests for a thing is going to do that.
[01:16:55] Let me give you an example of this, okay?
[01:16:57] This is so important that you get this, okay?
[01:16:59] I can't overemphasize how important this is.
[01:17:02] So let's actually put a test here.
[01:17:05] test to see if dash, uh, D exists. All right. So to read about this, read man tests,
[01:17:14] you should be reading man tests all of the time. Okay. Man test is kind of part of your bash
[01:17:22] programming skills because bash does have all of this in it, but it's you really, it's really
[01:17:29] compatible with the test program, which was originally there. And that, by the way,
[01:17:34] That's the reason that the left bang is actually a thing.
[01:17:39] It's still a thing, even though that command has been incorporated into bash as a built-in.
[01:17:44] I think we did this the other day.
[01:17:45] So that's a built-in, but it's also still a part of code,
[01:17:50] which means if you're doing a positive shell script, it's not running the built-in.
[01:17:53] It's actually running left bracket command, which is the same as the command name test.
[01:18:04] In fact, if you don't believe me, check this out.
[01:18:09] ls-l user bin test.
[01:18:16] ls-l user bin that.
[01:18:20] Okay, so they're both still pointing to the same thing.
[01:18:25] Actually, let's do this.
[01:18:26] ls-l...
[01:18:29] I don't want to do that.
[01:18:32] That's too long.
[01:18:33] I want to grab it.
[01:18:34] I just I want to show you that these files are the same. I think I did this
[01:18:37] already earlier in the in the series, but I'm doing it again.
[01:18:41] What's this file directory? BullCrap. Oh. UserIn.
[01:18:48] What did I do wrong there? UserLib? Oh, it's dash dash. Okay, there we go. So there it is.
[01:18:58] And we can do the same thing with this. You can see that the files have
[01:19:03] exactly the same size they are the same file it's just two copies of the same
[01:19:08] file - yep you found it good job so - X is what you should be - you should be
[01:19:16] putting in everything so they oh yeah how can we do that should we do a hash
[01:19:24] md5 sum yep and test you see that they're the same exact file okay those files are the same
[01:19:37] they are never used unless you use posic shell if you use bnsh and even then you're not guaranteed
[01:19:42] to be using them for compatibility but these are there for legacy reasons in the original unix
[01:19:47] everything is a file including the syntax of the language the left bracket and what the
[01:19:54] left bracket or the test command does is it takes every one of its arguments and it actually
[01:19:58] includes the right bracket as an optional argument that can be ignored it's a fun fact a lot of people
[01:20:05] don't know um you can actually say so this is this is kind of weird but you can do this but you can
[01:20:13] say um test dash f some uh man test let's see what man test does so i want to see if um
[01:20:23] uh i mean let's do this let's do let's test the existence of a file let's see the file
[01:20:31] existence is a regular file dash f okay so test uh dash f all right and then echo the return value
[01:20:41] It says there's nothing there.
[01:20:43] Let's do sum.
[01:20:45] It says, nope, there's nothing there.
[01:20:48] But what I'm trying to tell you is you can do test sum bracket binary operator expected.
[01:20:54] You know why that's happening?
[01:20:55] Because the shell is processing it.
[01:21:00] So I don't know.
[01:21:02] This is kind of a fun challenge, actually.
[01:21:04] I want to see if I can get it to process it.
[01:21:06] Probably not.
[01:21:07] Yeah.
[01:21:09] But anyway, you can do that if you can put it on there.
[01:21:12] Because it's the same.
[01:21:13] Look, this is the same as this.
[01:21:19] They are the same.
[01:21:25] That's kind of where I was going.
[01:21:29] They're the same.
[01:21:30] They're exactly the same.
[01:21:32] And the only difference is that Bash supports two brackets,
[01:21:35] which is much, much safer, we'll learn later,
[01:21:38] because it doesn't expand the stuff inside of the brackets.
[01:21:42] It's very, very safe.
[01:21:43] Parameter expansion and bracket expansion
[01:21:47] is one of the best ways to inject bad code
[01:21:50] into a shell script.
[01:21:51] And bash is super duper safe if you use double brackets,
[01:21:55] so much so that if you are not using double brackets
[01:21:59] in a bash code, I would suggest you're doing it wrongly.
[01:22:02] And shellcheck will actually look for that for you.
[01:22:05] And you should actually ask your shellcheck
[01:22:07] to be strict and make sure you're only using double brackets
[01:22:10] in your bash code.
[01:22:12] If you don't fully understand the reasons for that,
[01:22:13] I suggest you look into the difference of them.
[01:22:16] So I'd say, describe-- how about this?
[01:22:18] Describe why is much worse than like I'm 12.
[01:22:28] I am 12.
[01:22:36] This is going to take my eye a little bit.
[01:22:37] So, the short version, left bracket is an ordinary command,
[01:22:48] so the shell messes with what gives it to you before it sees it.
[01:22:50] Bracket bracket is a part of bash itself.
[01:22:53] So that's not true.
[01:22:55] This is wrong.
[01:22:56] This is completely wrong.
[01:22:58] I would be, I'm going to prove it to you.
[01:23:05] That's a good case of my AI being dead wrong.
[01:23:08] It's saying it's a separate command.
[01:23:10] You are wrong is a shell built in.
[01:23:15] I think it doesn't know in the context of your command shell.
[01:23:20] So you're right, and I put that badly.
[01:23:25] Good job.
[01:23:27] I checked.
[01:23:27] In Bash, left bracket is a shell built in, and double bracket is a shell keyword.
[01:23:34] An external program with the same name.
[01:23:36] This also exists mainly for shells
[01:23:40] that don't have a built-in for use
[01:23:43] with the NVE or find, et cetera.
[01:23:45] In fact, that's true.
[01:23:47] I just realized that find,
[01:23:49] if you were to put conditional logic
[01:23:51] inside of your find exec command,
[01:23:53] it wouldn't know that you're running bash
[01:23:55] and so it wouldn't do it right
[01:23:56] because it passes it to its own shell.
[01:23:59] Interesting.
[01:24:00] I learned something today.
[01:24:01] Okay, so type dash a this this you should see shell built-in first then blah while shows a shell keyword
[01:24:09] That doesn't change the problem the built-in is still parsed as an ordinary command
[01:24:13] So its arguments go through the usual word splitting globbing and redirection. This is why single bracket is dangerous
[01:24:19] Before this sees it the shell has no special rules for it
[01:24:23] still fails
[01:24:25] too many arguments
[01:24:27] right? The reason this fails is because this gets expanded to the word Mary Ann. So it becomes
[01:24:34] Mary space Ann equals Mary Ann, and that is not valid syntax. So the double bracket is different
[01:24:41] because the shell recognizes that as a part of its grammar. By the way, if you know, if you've
[01:24:45] written any shell scripts, you might have been beaten over the head by writing a shell script
[01:24:49] like this without double quotes around it by your senior administrators. And they may see your bash
[01:24:56] code. I, you know, administrators who grew up in the age of POSIX shell might see something like
[01:25:02] this and beat you up over it and say, oh my God, where are your double quotes around name?
[01:25:07] In which case you just run shell check on it and you show them that it passes and you tell them
[01:25:12] they're wrong because this is completely safe because the dollar name is never expanded in Bash.
[01:25:22] And it's also the same reason that redirection works as well.
[01:25:25] So redirect here, there, et cetera.
[01:25:27] The accurate way to say it is that the less than, the greater than, I'm sorry,
[01:25:32] left bracket behaves like a command, even though it's built into a shell.
[01:25:36] And double left bracket is special syntax, which means it's a program.
[01:25:42] Don't do the wrong thing.
[01:25:45] Okay, so, oh man, it killed my connection.
[01:25:49] Well, let's just keep reading this.
[01:25:50] so that's what i kind of jumped ahead but that's what's going on down here right
[01:25:55] so first of all we recognize that the person who wrote this shell script doesn't know what they're
[01:26:00] doing they've done a lot of really bad things this is really bad shell code it really is and
[01:26:08] i'm going to tell you why it's bad shell code i am going to before you do any shell scripting my
[01:26:13] friends before you do any shell scripting and i mean any promise me you will do this sudo apt
[01:26:22] install shell check okay and the next thing you should do is install sh fmt shell format
[01:26:35] you should run every single shell script you ever create that's going to exist more than five
[01:26:43] minutes through these two things and if you do you will be able to feel safe and happy and you'll
[01:26:51] learn something along the way let me let me approve this so let's write this completely horrible shell
[01:26:56] script that this person has made on over the wire which just proves they they honestly they
[01:27:06] they're their script they're they're hackers a lot of hackers are not good coders
[01:27:10] there's so many other things they could have done with this okay so actually this this is
[01:27:16] passing shell check right now but this is what you should do instead okay test expression was
[01:27:24] open with devil but close everything so these these error messages that i'm getting these are
[01:27:27] all coming dynamically from shell check evaluation built into nvim which i will show you how to set
[01:27:33] up anytime that i am streaming anytime that i'm live that i'm that i'm videoing that i'm like
[01:27:40] you're sharing my screen while I do this stuff live. Everybody stops to ask me how on their,
[01:27:45] the back channels are like, how are you doing that live, that live error checking? Oh my God,
[01:27:50] what is going on there? They all want to know. So they're like, what is going on with that? And
[01:27:58] that's just running through shell check. Here's something else that's happening.
[01:28:01] Watch what happens when I save it. It automatically puts a tab there.
[01:28:07] Why? Oh my god, this code is so ugly. Save. Because shfmt is being applied as a fixer in Vim
[01:28:19] every time I save my file. And by the way, shfmt uses proper syntax, which means all of my tabs
[01:28:26] are tabs. Set, let's see, list. You can see these are all tabs. If you are writing show code and
[01:28:35] Your indentation doesn't use tabs.
[01:28:37] You are not writing syntactically correct shellcode.
[01:28:40] Fight me.
[01:28:43] Fight me in the comments.
[01:28:45] Fight me in the comments.
[01:28:46] I don't care.
[01:28:47] If you cannot run shell FMT against your shellcode
[01:28:52] and have it still work,
[01:28:53] your code is wrong.
[01:28:55] I'm picking a fight on purpose.
[01:28:59] You know why I know that?
[01:29:00] Because I wrote spaces for all of this stuff forever
[01:29:04] instead of tabs.
[01:29:05] And I was fighting, fighting, fighting, fighting against it.
[01:29:07] And I was wrong.
[01:29:08] And there are many cases where you cannot use anything but tab for indentation.
[01:29:12] Can anybody think of an example of that?
[01:29:14] Here are variables.
[01:29:16] I'll give you that one for free.
[01:29:17] So anyway, so this, I'm going to set no list.
[01:29:21] So, okay, so this line right here could have been replaced with something else.
[01:29:26] Set dash x, I mean dash e.
[01:29:30] What does dash e do?
[01:29:35] and we're gonna do this is gonna be very hard bash coding let's use - I'm just
[01:29:42] doing random search for - here it is no that's not it that's not it how about
[01:29:49] this help set okay there's all the stuff you can use with set there's a
[01:29:57] bunch of them no clobber e exit immediately if a command exists with a
[01:30:02] non-zero status. This is what most people assume their script is doing. The way that you should
[01:30:09] always start your script is with the -e. If you do that, you can get rid of this.
[01:30:14] Okay, another thing you can do, another really quick one I want to show you is a -x.
[01:30:22] So I'm going to comment all this out. Actually, let's do that in a much more efficient way. I'm
[01:30:28] I'm going to do a visual mode, capital V.
[01:30:31] We're going to comment this out.
[01:30:33] Oops, I screwed up.
[01:30:37] I forgot how to do comments with visual mode.
[01:30:40] I don't do it very often.
[01:30:41] Isn't it?
[01:30:43] I thought it was.
[01:30:44] How do I do comment?
[01:30:47] What's the automated comment thing, guys?
[01:30:50] I mean, that's this indentation.
[01:30:53] I don't want to do that.
[01:30:53] I forgot commenting.
[01:30:55] I don't normally use visual mode.
[01:30:58] trying to learn it. I thought it was you just type the comment character. I guess
[01:31:10] not. Comment lines in visual mode in Vim. I don't remember. What time is it? Oh,
[01:31:27] Oh, you have to have a space.
[01:31:28] Are you kidding me?
[01:31:29] Are you kidding me?
[01:31:31] That was the only thing I did wrong?
[01:31:33] Okay.
[01:31:38] Nope, it didn't work.
[01:31:40] It did not work.
[01:31:44] That was a lie.
[01:31:45] Press J to select the lines.
[01:31:49] Control V.
[01:31:50] Block visual.
[01:31:51] Oh, I did shift.
[01:31:55] No, I did control.
[01:31:57] I thought I did control.
[01:31:58] I thought I did control, y'all.
[01:32:03] Control V.
[01:32:05] Something's wrong.
[01:32:13] Press Control V, Control V, and then blot in each line.
[01:32:20] Use J and L to include the following space.
[01:32:27] I mean, this is the one I also, this is the one I usually do, but I thought there was an automatic, I thought any of them had an automatic GC.
[01:32:33] I guess, I guess not. I don't know what I'm doing.
[01:32:40] Okay, it is GC. Okay. GC will comment in the language, so yeah, there we go. So that goes without being used, so let's cover that up.
[01:32:54] So, all right, as you see, I learned something.
[01:32:55] I mean, I think I knew that, but I thought there was a quick key for that.
[01:32:59] I guess not.
[01:32:59] So, anyway, this is this.
[01:33:02] So, if I CD into some and I echo hello, what's going to happen?
[01:33:10] It doesn't get there.
[01:33:12] It gives you the error, but it doesn't get there.
[01:33:14] If I get rid of this line, it does go there, all right?
[01:33:18] If I add this or exit, that means or, so zero, right?
[01:33:26] So what comes out of this?
[01:33:28] A one.
[01:33:28] So if this is a one, then it gets interpreted as false.
[01:33:35] And therefore, it returns the next thing, which is exit.
[01:33:41] This is called short-circuit logic, where everything is an if, then, or each thing in
[01:33:47] the list is evaluated until one of those things is false. So this thing is false. So as soon as
[01:33:55] it's false, it runs the next thing. I'm sorry, I confused the and pipe. You put a bunch of ands
[01:34:01] together and it does that. Or it's like one of those two has to evaluate. So what it's doing is
[01:34:08] it's using conditional evaluation to kind of short circuit if then else. This is exactly the same as
[01:34:14] this. If cd test, if cd do nothing, which is colon, then else, else exit.
[01:34:37] no that'll work I promise if CD oh wait test wait what I know what's going on
[01:34:54] here it's not liking my syntax or something that's completely accurate
[01:35:03] code. This gives you the return value.
[01:35:07] This should totally work.
[01:35:15] If not,
[01:35:18] well, we can't do not without tests.
[01:35:31] There's not a not. There's only an exclamation point. I think, I think this is a hard one to do it with.
[01:35:38] I kind of want to figure this out.
[01:35:42] This colon by the way is just means don't do anything. It's just blank. You have to have that otherwise the syntax will break.
[01:35:47] If you use then not do, oh yeah, yeah. I don't even think you can write this.
[01:36:00] Oh, it's test knot.
[01:36:01] I don't think there is a knot.
[01:36:06] I don't know how to do that.
[01:36:09] I'm going to say how to do CD sum or exit using ifn.
[01:36:30] Uh, hey, hi.
[01:36:31] Bash, if not cdsum, then exit one.
[01:36:37] I tried that.
[01:36:40] I tried that.
[01:36:45] I think it's a shell check problem.
[01:36:49] Uh-huh.
[01:36:52] Oh, I forgot then.
[01:36:54] Oh, bad Rob.
[01:36:59] that's all it was i just forgot then all right well there you go so
[01:37:05] if you can cd into here then do this echo made it
[01:37:14] all right so or do that right so that that's basically it but if you got rid of that you
[01:37:24] just put this here then you get that that that is a functionally equivalent to cd sum or exit
[01:37:31] so this is called short shortcut logic uh i mean they're you know you see one-liners like this most
[01:37:40] of the time though uh you'll have a bunch of assertions which means true true true true and
[01:37:49] And if any of those are false, then it'll do a bad thing.
[01:37:53] Or if this is true, then do the next thing.
[01:37:55] And so you'll have this kind of chain of things.
[01:37:58] Again, it's very confusing, though,
[01:38:01] because it evaluates to true or false,
[01:38:05] where the return code of 0 is true,
[01:38:08] and the return code of 1 is false, which
[01:38:11] is completely backwards.
[01:38:13] This confused me for so long.
[01:38:16] And I just want you to know that.
[01:38:18] The other thing you could do, though, is to just tell it that you just want to die instead.
[01:38:23] And then you get rid of this.
[01:38:25] You don't even need that.
[01:38:26] Okay?
[01:38:26] You don't even need that.
[01:38:28] Anything that's false automatically exits the program.
[01:38:32] This is a much better pattern.
[01:38:36] Because then if you have something that you want to be sure is true, that's going to pass.
[01:38:43] Anything that returns an error code has to be explicitly allowed.
[01:38:48] And the way you would explicitly allow it is what you just did for the opposite of that.
[01:38:52] You would say, do something or true.
[01:38:56] That means you don't care about this line returning a false value.
[01:39:00] If it fails, go ahead and return true anyway.
[01:39:04] So this is a really valuable thing to know.
[01:39:09] Echo executing and deleting all scripts for i in.
[01:39:13] So this is the glob star.
[01:39:17] That grabs every single file in here.
[01:39:20] And every single file.
[01:39:23] Oh, it's got Nullglove on.
[01:39:25] This must mean a file that is named star.
[01:39:31] I wonder what shop Nullglove does.
[01:39:37] I don't remember.
[01:39:39] I don't remember what nullglob does.
[01:39:42] Changes the setting of each shell.
[01:39:47] Opt name without any option or arguments.
[01:39:50] I don't remember nullglob.
[01:39:55] What is shop nullglob?
[01:40:01] I think I have to look them up every time.
[01:40:04] There are different settings that will do different things to your shell.
[01:40:09] So they will, like, two stars will do something special versus one.
[01:40:13] Yeah, glob star.
[01:40:14] There we go.
[01:40:15] Dot glob makes star include hidden files, fail glob, no case, glob star.
[01:40:20] The reason that explicitly setting these things in your shell script is important is if you
[01:40:25] don't do that, it uses what is the default.
[01:40:29] And so turn on.
[01:40:32] So this says turn on null glob.
[01:40:34] Yeah, we want null glob.
[01:40:37] So, shnulglob files equals star.txt.
[01:40:42] This means that the star will expand to include every single file that's in there.
[01:40:48] I think that's there by default.
[01:40:51] And I think you can see all your shops.
[01:40:53] What is it, dash L?
[01:40:55] Yeah, there we go.
[01:41:00] Shop will just show you all your different shell options.
[01:41:02] We're not going to go into these.
[01:41:04] They're extremely complicated.
[01:41:07] um and everyone has a difference this i think this just wants to make sure that your shell
[01:41:12] has it turned on if it hasn't been by default and in doing so that means that um that uh where is it
[01:41:22] where are we
[01:41:30] where are we
[01:41:37] Okay, so it means that this will expand to be every file at the current location.
[01:41:45] So it changes directory into foo, and then this star expands into every file in the directory,
[01:41:52] and for some reason, they also expand every file in the directory that begins with dot,
[01:41:57] and that means every hidden file.
[01:41:59] Now they could have changed the shell option to include that, we just saw it.
[01:42:05] There's another shop that will include hidden files in there, but they decided to do it
[01:42:10] explicitly here.
[01:42:11] That's what's going on.
[01:42:15] So that's what's going on over there.
[01:42:18] Archer on the timeout line.
[01:42:19] Are we going to need that?
[01:42:20] Okay, we'll do that.
[01:42:21] So if you do set-e, it's going to die.
[01:42:26] And then we change these to doubles for bash.
[01:42:30] This says, if this does not equal dot.
[01:42:32] Now you see how this is double-quoted?
[01:42:34] to avoid the expansion but you don't need it anymore since you're using double brackets.
[01:42:38] So this says if the letter i does not equal dot which is the current directory or dot dot which
[01:42:46] is the parent directory then you know then echo handling dot i which is a variable and then it
[01:43:00] looks up the stats of the thing, and this prints out the file system inode entry for that thing.
[01:43:08] And we talked about what inodes are a long time ago. And then it prints it out so you can see it.
[01:43:13] And then over here, I don't know why they're doing this. You definitely don't need to do that
[01:43:20] if you use proper bash here um so you also i also never do this i do this instead
[01:43:29] it's it's it's much easier to read this is a personal preference
[01:43:34] i would much rather much rather whenever i'm using dash f for anything and whenever i'm using a dash
[01:43:41] test thing i don't use dash f i use the word test it's exactly the same thing exactly the same
[01:43:50] so it's just easier to read for me that's just my personal preference um i've had i've had pr
[01:43:57] reviews where people have said why are you using test series should be it should be double bracket
[01:44:01] i'm like okay fine whatever you want i don't care but i just can read it easier uh especially if
[01:44:07] it's the only thing on the line and then timeout and blah blah blah so uh i don't let's see what
[01:44:16] timeout does i don't know what timeout is timeout start command and kill it if it's running after
[01:44:23] duration i have never used this in my entire life i didn't know that was a thing i have sent sig
[01:44:32] alarms to myself but i have never used the timeout command so i learned something today um kill after
[01:44:46] How does it know what process to run?
[01:44:48] Start a command and kill it
[01:44:50] if it's still running after duration.
[01:44:52] Oh, I see.
[01:44:56] Well, what?
[01:44:56] What command is it running?
[01:45:00] Okay, signal nine.
[01:45:03] That means it's killing it with this in signal nine.
[01:45:05] I am so glad we covered signals yesterday.
[01:45:07] You remember all that stuff I went through
[01:45:10] with processes and signals
[01:45:12] and I thought it might about be relevant?
[01:45:13] Here's a perfect example of why it's relevant.
[01:45:16] And go back and watch the other video about that.
[01:45:18] So this says, so timeout says after 60 seconds duration,
[01:45:22] send a SIG9S to whatever this program is,
[01:45:29] which it's going to start.
[01:45:31] This means that this program is assuming
[01:45:36] that something in var spool my name foo
[01:45:44] is an executable program that can be run.
[01:45:48] And it continues to do that.
[01:45:53] This is horribly written code.
[01:45:56] I cannot tell you how bad this is.
[01:45:58] It also does a generic rm-rf.slash,
[01:46:03] which doesn't ask where it is
[01:46:06] and completely trusts the fact that this CD worked.
[01:46:08] Can I just tell you how monumentally bad this script is?
[01:46:13] Okay, let me just give you an example of what would have happened without the OR exit.
[01:46:19] I can't believe how unsafe this code is.
[01:46:28] And to be written by a cybersecurity company?
[01:46:31] This rm-rf does no explicit check for where it's deleting an entire recursive directory.
[01:46:43] Now, it does have the $i, but if the $i has nothing in it for any reason, if it has a space
[01:46:50] in it, it will remove the current directory and everything under it, which means that
[01:46:55] if this CD failed and this wasn't here, that potentially it could get all the way to this
[01:47:03] spot and execute rm-rf on .slash, which would recursively, forcibly remove everything in
[01:47:12] current directory and below no matter who and if this is running as root or as a user it would it
[01:47:17] would destroy your entire home directory this is so bad i cannot believe how bad this script is
[01:47:24] this is really really unsafe so uh first things first always default to failure always default
[01:47:35] to failure force your stuff that would fail to pass it's much safer don't assume everything's
[01:47:44] going to work fine what's going on so use cd or exit or cd i did dash x okay you see how my shell
[01:47:55] check is catching this problem what did i just say at the beginning install shell check so that
[01:48:00] You don't write shitty shell code.
[01:48:02] ShellCheck catches this danger and says, do not do that.
[01:48:08] But you can get around that by doing set dash E.
[01:48:10] And this is one of the great things about ShellCheck.
[01:48:12] It knows the syntax and the context of your entire shell script from every line.
[01:48:17] It's extremely intelligent.
[01:48:19] And if you don't know why that is, it will actually give you the example.
[01:48:24] If you run this, you see this here?
[01:48:27] Look down here.
[01:48:28] See this here?
[01:48:30] 6164 right so if you want to learn how to code good shellcode install shellcheck write shellcode
[01:48:38] that you think works or look at other people's find out when you get these errors and then look
[01:48:42] up why that's bad so you can go to your what is this you can go you can go to your uh anywhere
[01:48:51] and you can go anywhere and you can do a search for that shellcheck
[01:48:57] i'm going to look it up on the internet i'm not going to use ai so here we go shell check use cd
[01:49:03] rationale cd can fail for a variety of reasons misspelled pass blah blah blah shell check wiki
[01:49:09] sc2164 put that in your bookmarks use shell check and if you want to get good at shell scripting
[01:49:17] memorize the shell check wiki or just look it up every time you get an error so that you understand
[01:49:22] why that's bad practice because it will catch it almost everything it's actually a little bit too
[01:49:28] strict so but as soon as we put a dash e in here that error goes away it's like it knows that it's
[01:49:33] going to die yeah and it's super duper easy to write bad shell code believe me i've written tons
[01:49:41] i've encountered tons and this is some this is horrible right here now it's not flagging this
[01:49:48] right now because it knows that this is happening in this context right now but if i did this up
[01:49:55] here it would probably bark at me let's see let's see if i can get it to bark
[01:49:59] no it won't i mean if you if you run this code right here out of loop or something like that
[01:50:07] or you comment out this other code and you don't comment that out and ends up getting run
[01:50:10] this will try to remove your current directory happily and the only safety it has is against
[01:50:15] slash so this is really really bad um okay so the timeout i don't even know why that's needed
[01:50:24] you don't need that
[01:50:27] okay first of all we're not writing this shellcode anyway and we're just evaluating what it does so
[01:50:35] i'm just telling you what i would and i found out about timeout which is cool i didn't know
[01:50:38] about timeout before um the reason the thing is bad about timeout though is the timeout's not
[01:50:44] timing out the running program it's timing out the program that it's calling it appears it says
[01:50:51] start command here we go right start command and kill it if still running after duration so
[01:50:57] this timeout starts a sub process which is that command which i don't it's it's look at looking
[01:51:02] at everything in your var spool so let's actually go back to the to the bandit it's already logged
[01:51:07] me out because i'm talking too much so we're going to go back to bandit i don't think i have
[01:51:11] my password in there anymore do i probably not yeah it's it's timing me out so let me go get the
[01:51:19] password again and we'll get back in here okay so uh we had a cat in here but it's all gone already
[01:51:31] ah sorry guys
[01:51:34] cat
[01:51:36] etsy
[01:51:38] cron
[01:51:40] no
[01:51:40] user bin
[01:51:43] what was it called
[01:51:45] yes
[01:51:47] uh
[01:51:49] bandit
[01:51:53] god I don't remember
[01:51:55] etsy
[01:52:00] Cron.d, cron.d, cron.d, bandit 24.
[01:52:14] All right, so that's what I wanted.
[01:52:17] User bin, cat, change to CR, change to CR.
[01:52:28] No, these are been, I fail.
[01:52:33] I'm failing miserably here.
[01:52:35] All right, .sh for some stupid reason.
[01:52:38] Okay, so they also named their shell scripts .sh,
[01:52:42] which is totally stupid.
[01:52:45] So it's, okay, first of all, who is my name, right?
[01:52:56] And when it's 24, it's running as 24, and I'm going to prove that.
[01:53:00] So this cron job is going to run in the cron tab of Bandit24.
[01:53:07] Therefore, it doesn't have any set UID.
[01:53:09] It doesn't have it.
[01:53:10] It's going to run as a user permissions of Bandit24, and we can now look at it.
[01:53:15] So based on that, we can assume this program is going to run with Bandit24 as my name.
[01:53:26] so we won't be able to look in there i doubt i doubt it the var spool is already usually locked
[01:53:31] down by user uh var spool uh which is where your cron tabs and stuff go uh bandit 24.
[01:53:41] this is where your cron job lives your cron tab lives so you can put your 23 here and you can see
[01:53:47] wait what oh you know i'm failing today
[01:53:52] that's very odd
[01:54:01] that's very odd
[01:54:16] i don't know why i would have written it to cron
[01:54:20] all right so foo is a directory that d that's readable and writeable by root
[01:54:29] and executable that means everybody can see it in root anybody in the bandit24 group can see it
[01:54:35] and we can't read it now we can do stuff in there but we can't read it
[01:54:43] Now there's actually a way to hack that. I wonder if I can pull this off.
[01:54:47] This is not what they are expecting, but I'm going to try it anyway.
[01:54:51] I'm going to show you a way to get around directory read permissions, hopefully.
[01:55:06] So it happens before it gets deleted, yeah.
[01:55:08] Oh, here's the key.
[01:55:17] Here's the key right here.
[01:55:18] Bandit23 has access to the directory.
[01:55:24] That's what allows Bandit23 to have it
[01:55:33] to run a script that looks in there.
[01:55:36] How's it going, Mars?
[01:56:04] There's a number of ways to do this without that.
[01:56:07] Okay, they said that they're deleting it over time.
[01:56:19] So what they're suggesting is that we can add a cron tab entry.
[01:56:24] But it doesn't have to be a cron tab.
[01:56:26] It could be an ad job.
[01:56:29] See, if they had ad jobs, we could do it with ad jobs.
[01:56:32] I know what they want us to do.
[01:56:34] They want us to write a cron tab, a cron tab script,
[01:56:36] remove the rm.rf, which is a bad idea to do anyway,
[01:56:40] and then do it.
[01:56:41] So we already know how to do all of that.
[01:56:45] If you wanna save this script in your own, you can.
[01:56:48] Let me show you how to do that.
[01:56:49] Like we just wrote our own version of the script
[01:56:51] pretty much in Foo.
[01:56:53] So where's my Foo?
[01:56:56] Right, so we wrote this.
[01:57:01] we wrote our own version of the script that will work
[01:57:05] and we're gonna remove the rm-rf or comment it out.
[01:57:09] And then we're gonna copy this back over to Bandit.
[01:57:13] Do we have an SSH for this?
[01:57:16] Yep.
[01:57:17] So we can do scp on port 2200 to Bandit 23.
[01:57:22] We're gonna copy our file over to it.
[01:57:27] So we're gonna copy temp foo
[01:57:30] And we don't even have to do it in the cron tab.
[01:57:35] I don't think we have to do it in the cron tab.
[01:57:39] I'm not sure.
[01:57:48] By the way, if you do an SCP and forget the colon,
[01:57:50] your day will be ruined.
[01:57:51] It'll just copy it to a file named bandit.loatlabs.overthewire.org
[01:57:56] and it won't be any good.
[01:58:00] I hate that it's dashed capital P in SCP.
[01:58:03] It's so dumb.
[01:58:05] I should never have done that.
[01:58:06] It's going to prompt for the password, probably.
[01:58:11] Why is it struggling?
[01:58:19] Oh, it doesn't have read permission.
[01:58:26] That's why.
[01:58:26] That's never happening.
[01:58:30] I don't think it's going to like it.
[01:58:32] Because it doesn't have read permission to the temp to the directory.
[01:58:36] It only has it to temp, and I have to make a temp directory for that.
[01:58:39] All right, fine.
[01:58:40] So, I mean, they want us to make a temp directory.
[01:58:46] Yeah.
[01:58:47] All right.
[01:58:48] Okay, so this is what you probably should do,
[01:58:52] unless you want to copy the file, right?
[01:58:54] So you can do this.
[01:58:55] You can copy the file.
[01:58:56] Where is the file located?
[01:59:00] copy the file and temp foo no we need to copy the script where's the script
[01:59:12] where's the script again user bin okay so we need to add a crontab entry that
[01:59:24] runs our script so we need to make this script first of all so we need to
[01:59:30] copy that file into a temp directory.
[01:59:39] Actually, we can just copy it into a temp file.
[01:59:45] Actually, let's do this.
[01:59:48] Now we'll do, how do we want to do this?
[01:59:52] We need to be able to refer to that file.
[01:59:55] So, um, file equals make, make temp, copy into the file.
[02:00:08] All right, so now cat file.
[02:00:13] There's the file.
[02:00:15] And now we can edit the file.
[02:00:17] We can use nano for this, and we'll get rid of the rm.
[02:00:24] And we don't care about the rest.
[02:00:25] And now we're going to run it.
[02:00:27] So now we need to add a crontab entry.
[02:00:29] So I'm going to directly edit.
[02:00:31] I already told you it's a bad idea to do this.
[02:00:32] The normal thing would be crontab-l.
[02:00:37] That's very odd.
[02:00:46] They've screwed something up somehow.
[02:00:54] Permission denied.
[02:00:55] Oh, I'm missing.
[02:01:06] I'm missing something similar, something simple.
[02:01:08] You should be able to edit your own cron tab.
[02:01:11] That's like really stupid.
[02:01:20] Unless they want us to put the cron tab in.
[02:01:23] Oh, I know where they want us to do.
[02:01:26] They want us to copy our copy of the cron tab over the other one.
[02:01:35] Isn't that going to screw everybody up?
[02:01:37] That can't be.
[02:01:45] That is so bad.
[02:01:50] copy our file over the top of bandit 24
[02:02:01] it can't possibly let me do that
[02:02:05] that would destroy the whole level
[02:02:20] if the owner's been at 53 timeout
[02:02:26] oh i see what it's doing if okay so
[02:02:37] whenever this cron tab runs it okay okay okay okay okay i've got it i've got it i've got it
[02:02:47] don't tell me I'm not going to look what it says is it says that any of the files that are in the
[02:02:54] foo directory will be executed and if the owner is bad at 23 that means that we can write it's
[02:03:02] implying that we can write a file there it will write the file and time it out and then it will
[02:03:08] eventually it gives a 60 seconds to read what's in the file and then it removes it so we need to
[02:03:17] put a script in there that's going to run that's going to write our our password out to a temporary
[02:03:26] file so and that that again that suggests that we can put our temp foo instead of putting it into
[02:03:33] file we can put our our file into there so um and what what would the command need to be right in
[02:03:44] order to see the password well we know where the passwords are stored for each level we already
[02:03:50] know that from previous levels from etsy uh etsy um yes i i remember where the passwords are stored
[02:03:59] if we go back to the other levels um yeah it wants us to put a script into the food directory
[02:04:05] that will that will give us the password for 24 so we need to find the password where the
[02:04:11] password lives and to be truthful i don't remember that path um we can actually find that though
[02:04:20] pretty easily is it i'm not okay let me see if i can find it so actually name we know it has
[02:04:27] pass in the name uh and it's someplace under slash i'm gonna find the files i don't remember
[02:04:37] where they are so i'm gonna go look for them again pretending like i don't know and i'm gonna
[02:04:42] redirect uh error uh to dev null because i don't want to be blown away with all this stuff i can't
[02:04:48] read okay so does anything in here look like what we want home bandit 17 passwords anything bandit
[02:04:56] Actually, let's do this.
[02:04:58] Let's scrap bandit24 out of here.
[02:05:02] Oops.
[02:05:04] So that should give us only the bandit24 password.
[02:05:09] There it is.
[02:05:10] Yeah, so.
[02:05:15] LS-A.
[02:05:23] And so, yeah, there's another one.
[02:05:31] There's a lot of really great options here.
[02:05:32] Bandit pass slash bandit 24s-l.
[02:05:47] It looks like the password's in a few places.
[02:05:53] Um, so here's the obvious place they want us to look, but I found it in another place.
[02:05:59] I found it in some place.
[02:06:02] This is probably the next level.
[02:06:03] I'm guessing this is the next level, but this is the one they want us to use, obviously.
[02:06:07] So why does this matter?
[02:06:09] Um, because in this case, I have to know this.
[02:06:23] okay so this is readable by 25 24 is not so um so in this case the only thing that can read it
[02:06:36] is bandit 24 so we need to get the bandit 24 cron to run our code which is explicitly written as a
[02:06:46] as an exploit in that script that they want us to figure out which says anything in the food
[02:06:51] directory can be executed as, uh, by anybody. So, so that's, that's, I mean, even though you can't
[02:07:02] see what's in there, they, that's what I was trying to show you is that even though it has
[02:07:06] readable, it's not the food directory doesn't have read access. You can still put things into the
[02:07:11] file. And this was something that was used back in the day for FTP spool submissions. So back in
[02:07:17] the day, people would give you FTP access to a system and they wouldn't let you list what was
[02:07:21] in that directory but then they would let anybody write to the directory as well and then they
[02:07:26] wouldn't allow things to be overwritten so people could anonymously submit stuff into that directory
[02:07:31] without seeing everybody else's stuff and that's what they want us to do that's what they want us
[02:07:35] to do so they want us to do um etsy is it varspool varspool uh one let's see bandit 24 barn did
[02:07:48] it's a little bandit 24 foo and you'll see we can't we can't see anything in there
[02:07:58] but we can copy stuff in there in fact watch we should be able to touch something in there even
[02:08:05] uh touch uh uh random thing in var spool actually let's do this
[02:08:16] uh random thing you see how it has non-readable but you can write stuff to it and execute
[02:08:28] uh-huh so now watch so watch this echo let's see echo something
[02:08:34] like echo something to var spool foo something and then i cat var spool
[02:08:54] and then we can just cap that and you'll see it's there. Wait, what?
[02:08:58] Oh, it already got removed.
[02:09:02] You watch. Oh, watch, this is cool.
[02:09:11] It is just going to, it's repeating every two seconds. That was the watch command.
[02:09:23] it'll eventually disappear that means it's not there anymore because the program can't be run
[02:09:28] so you look at the look at the date stamp in the top right 35 37 when it hits zero zero
[02:09:35] it'll still go away because that script is going to see that the file that is there is going to get
[02:09:45] you have to delete it, 52, 54, 57.
[02:09:54] It should delete it after this.
[02:09:56] Maybe not.
[02:09:57] Oh, it didn't delete it.
[02:09:59] OK, there it goes.
[02:09:59] So it deleted it.
[02:10:01] So it deletes it every minute.
[02:10:03] And we know that by looking at the cron tab,
[02:10:04] we can assume that the cron tab--
[02:10:07] I don't think we can read the cron tab,
[02:10:09] but I think we can assume that the cron tab is set to clear
[02:10:12] that thing that runs that script every minute.
[02:10:14] So that means we can put a program there that runs, that does what we want.
[02:10:20] So instead of sleep, all we need to do is echo a very small program because it's going to run as the same shell.
[02:10:30] we can just say cat Etsy what was it bandit pass slash bandit 24 that's it we just have to put that
[02:10:54] one line in the program, and, uh, but we need, oh, we can't just cat it. We have to copy it
[02:11:01] someplace else, right? Actually, let's just do a copy. Yeah, because we should be able to read
[02:11:08] the file. So we can copy it into our, our file location, which will resolve because we already
[02:11:16] have set that variable. So this X, this, this dollar file is going to actually, uh, is going
[02:11:23] to evaluate and be written into the code let me show you so like if we do this it's going to run
[02:11:32] our something file so let's actually cat our our something file so you see what it's going to do
[02:11:39] it's going to copy the bandit thing into our temp file and but it's going to do this and then it's
[02:11:49] going to remove it so then at that point we just need to look at what's in there so actually let's
[02:11:56] actually do two things here let's let's uh let's cat that but let's also cat a file
[02:12:03] so wait what oh no that's actually we wanted to echo the file name sorry
[02:12:15] oh wait no it should overwrite the file we want that that's our old file
[02:12:21] that file is going away cat versus something that's just from our directory what
[02:12:28] what did we do wrong
[02:12:32] this is foul did it already do it already delete it
[02:12:45] echo copy bandit to
[02:12:48] file
[02:12:51] cat
[02:12:59] oh I know why
[02:13:03] alright we can't do that
[02:13:06] we have to write something
[02:13:07] I wanted to just be able to write to a file
[02:13:15] Is it not letting us do something anymore?
[02:13:24] It should definitely let us do this.
[02:13:33] yeah
[02:13:44] runs the file as .slash
[02:13:54] it needs to be executable
[02:13:55] oh it has to have a shebang line
[02:13:57] oh that's right
[02:13:59] timeout runs it as .slash instead of just doing it as a shell
[02:14:02] well that's lame
[02:14:05] I don't like that
[02:14:08] I mean I don't like that
[02:14:14] alright fine
[02:14:17] if that's the case
[02:14:18] can we actually VI it
[02:14:23] I think we can
[02:14:24] fine I was trying to be fancy
[02:14:28] that's the lame way
[02:14:31] copy pass
[02:14:40] do it
[02:14:45] shebang
[02:14:49] message
[02:14:52] copy
[02:14:56] wait what's star
[02:14:58] echo file
[02:15:03] no, what's my file name?
[02:15:08] I forgot
[02:15:08] god damn it
[02:15:19] that's gonna delete it
[02:15:24] it's abandoned
[02:15:27] it. I'm going to, you know, I need to write it here because it's going to delete it. I
[02:15:34] don't like how I have to do this really quickly. Copy. It's a bandit pass. Did 24 to that.
[02:15:54] pod plus x.
[02:15:56] Damn it! It deleted my file already!
[02:16:01] It deleted it already.
[02:16:05] All right, again, here we go.
[02:16:07] Copy.
[02:16:11] I'm gonna get it wrong.
[02:16:24] okay it's still there now yeah so watch - n to ls - wait cat var by the time I
[02:16:42] write this it'll be gone do it and cat now our file darn it all right there we
[02:17:06] go do it no such file my file is dead but it's not it's not copying my file
[02:17:13] because there's already a file there probably because it didn't have
[02:17:19] permission because it did it as itself and that's that file is already owned by
[02:17:28] me all right fine they want me to copy it to a new file and set world readable permissions on it
[02:17:40] so i can see it temporarily that's what they want me to do i know what they want me to do i don't
[02:17:45] want to do it so okay so they they want that's what they want they want me to write a script
[02:17:52] which, all right, all right, all right, all right, all right, all right.
[02:17:57] So dir equals make temp-d whoopsie-daisy dir.
[02:18:09] Okay, so cd and dir.
[02:18:11] So for this session, this is where we'll put everything.
[02:18:15] Now, the first thing we can do is this.
[02:18:17] This is not what they're calling for, but I'm going to do this way.
[02:18:21] So you see how my group permissions are bandit 23,
[02:18:26] and nobody can see here or write to it?
[02:18:29] I'm going to make this directory wide open.
[02:18:32] Now, I could have done this and then looked at its directory,
[02:18:35] but I'm going to have it write to my directory.
[02:18:37] Assuming it lasts longer than this, and somebody doesn't hack me.
[02:18:42] This is a moment where you could actually hack me,
[02:18:45] and I would encourage you not to.
[02:18:47] Thank you.
[02:18:48] So watch.
[02:18:49] I'm going to wide open this directory.
[02:18:51] I'm going to make this directory the same as the other directory.
[02:18:57] I'm going to shmod other equals writable and executable on the current directory.
[02:19:11] So now Bandit24 can write into my directory just like I can write into their directory.
[02:19:21] it's only fair, right? So, but now I can write my script in here and not have a fear for it to go
[02:19:29] away. I could use nano or VI. Uh, in fact, there's probably nano here, right? Yeah. Let's do nano.
[02:19:35] I am not using nano. If you guys want to do it with nano, go for it. I refuse.
[02:19:40] Uh, you probably should do it now because you don't know any better. Okay. No. Uh, but you know,
[02:19:47] so use nano for yours i i just don't want to waste time so i'm going to say uh
[02:19:53] uh what do i want to call it foo
[02:19:59] i'm going to run foo i'm going to run bar how about that we'll do bar say vi bar so
[02:20:06] bar is a bin sh file that is POSIX shell and we just need a copy Etsy bandit
[02:20:13] password, Etsy bandit pass echo Dura. Now I didn't export this variable so I
[02:20:25] don't think this is gonna work. I don't think so. Let me show you what I'm trying
[02:20:30] to do though export your uh over the wire bandit now watch if i export this i'm going to do something
[02:20:41] fancy okay so now when i do my edit i can actually write commands in the code that do things that i
[02:20:47] want to do like macros so i want to remember that dirt or that dirt variable that's got that crazy
[02:20:52] temp value watch bang bang bash yeah yeah think about what it just happened i did exclamation
[02:21:00] x completion point which runs the current line and replaces it with its output and the command
[02:21:04] the line before that was echo dir say i want to run this but i want to replace it with its output
[02:21:09] you can write a little tiny script right there and replace that line with the output could be
[02:21:12] anything date okay bang bang bash there and i get a date i can do so it's kind of fun because you
[02:21:21] can like do a little thing i wanted to get the dir directory but there's a million other ways
[02:21:25] you could have done it but that's just the easiest for me bang bang bash and then get that
[02:21:29] So then I can say I want to copy.
[02:21:33] So let's say dir equals blah.
[02:21:35] We want to copy dir, copy, let's say bandit pass, bandit 24.
[02:21:44] I could put my pass if I want.
[02:21:45] I don't care.
[02:21:46] I know it's bandit 24.
[02:21:48] And then I want to copy it into dir, which is right here.
[02:21:51] Now to do this safely, I should do that.
[02:21:55] It's going to copy the 24Bandit password entry into this current directory,
[02:22:01] which then I can just wait around for.
[02:22:03] All right.
[02:22:06] So to make this a shell script, we need to schmox it.
[02:22:11] It doesn't have schmox.
[02:22:12] schmod plus x will make everything executable on bar.
[02:22:16] And you'll see now it's executable.
[02:22:22] And anybody in the bandit in bandit23 can run it.
[02:22:26] Now, when I put that file into that foo directory,
[02:22:32] it's still going to be owned by me.
[02:22:34] But you saw from the script that it's allowing anybody to put a file in there.
[02:22:39] And it detects if I think the file is owned by the user.
[02:22:49] Actually, let's look at what was the file again?
[02:22:52] we have it we have it here still we copied it off so it says who am i so it runs as my24
[02:22:58] and then it does a stat on the file to see who owns the file okay so let's look at this for a
[02:23:07] second so the stat is going to tell you who owns the file so stat bar uh was it um
[02:23:22] --format you, so stat --format sent you, I think it needs to be in quotes, but okay,
[02:23:32] so it shows you that the owner of the file, so I could probably change the ownership of the file,
[02:23:38] but it's going to look at the file and see who owns it, and then it's going to use that as var spool,
[02:23:42] so, and then it's going to say, hey, if this file is owned by banna23, then test if the file,
[02:23:52] exists, this tests to see if it's an actual regular file, and if so, go ahead and run
[02:24:00] this command, run the command, whatever it is, and this is for safety, because if I make
[02:24:12] an infinite loop, it would clog up the machine, so after 60 seconds, if it doesn't finish
[02:24:16] within 60 seconds, I'll go ahead and throw that out, otherwise it's going to run it.
[02:24:21] There's a lot of ways you could probably break out of that,
[02:24:23] but we're going to keep that for now.
[02:24:24] And then it removes the file.
[02:24:26] Now, when it does the timeout here,
[02:24:30] I think the timeout command is going to hang for 60 seconds,
[02:24:35] and it's going to keep it from going to here
[02:24:36] because this is where it's going to actually delete the thing.
[02:24:38] So if the program finishes immediately,
[02:24:42] it goes right on to the next remove to remove the program.
[02:24:45] If it doesn't and it's looping for a long time,
[02:24:48] it'll kill it and then continue.
[02:24:49] So that's what that's going on.
[02:24:51] Okay, so all I have to do is copy that file into the foo directory now.
[02:24:56] So I'm finding the foo directory that's here.
[02:24:59] And we can copy, let's do a copy bar into foo.
[02:25:12] And this will copy it into the directory.
[02:25:17] And it should, we should just be able to sit here and wait.
[02:25:24] Watch dash N1 LS dash L.
[02:25:29] And it's just, we should just be able to sit in here and wait until the password shows up.
[02:25:34] It'll probably show up in 10, in 20 seconds.
[02:25:42] So 50, 51, 52, or 55.
[02:25:51] Hey, look at that.
[02:25:57] We have a fresh password we can look at.
[02:26:00] There is a problem, however.
[02:26:02] Can you see the problem?
[02:26:05] Who can see the problem right away?
[02:26:08] It copied the file, but not in a way that we can see.
[02:26:12] it copied the file but it's still owned by bandit 24 so you don't have read information to it so
[02:26:21] that's not good enough all right so we're gonna have to i'm glad we still have the copy of the
[02:26:25] program because they got to edit the program all right so we're gonna copy this so what do we need
[02:26:32] besides that we need to do something fancy to it right so as bandit 24 we need to if we were to root
[02:26:41] we could change the ownership but in our case all we need to do is we just need to schmod it
[02:26:47] uh to plus r and that will make everything readable on it and uh we can actually just be lazy
[02:26:55] and um do it on everything in here which is not who cares so we're going to make everything in
[02:27:07] this directory readable, that begins with the word bandit.
[02:27:09] And we're going to use the glob star on it.
[02:27:15] All right, so I can do my copy.
[02:27:17] Let's do the copy, and let's watch again.
[02:27:19] We'll watch and see.
[02:27:22] It should, because it has bandit 24, the other one has bandit 24.
[02:27:26] In fact, all we really need to do, we don't even need to do that.
[02:27:28] We could just make the script do the schmod online in my directory,
[02:27:31] because it has access, and it could just schmod it and not have to copy it again.
[02:27:36] But whatever, it's fine.
[02:27:37] We have 15 seconds to wait.
[02:27:40] Do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do-do.
[02:27:55] Here we go.
[02:27:55] What happened?
[02:28:00] It didn't work.
[02:28:06] oh you know why you know why because we did globstar and globstar doesn't work when
[02:28:11] readable permission on the directory is off oh snap i'm glad that happened that was very educational
[02:28:19] remember okay so first of all not having readable permission to a directory is
[02:28:25] almost never seen in the wild
[02:28:27] so i was lazy but you learned something from my laziness because i put the star there it
[02:28:36] can't list all the directories in there, so it can't see that there's a file there. So I have to
[02:28:39] be explicit. I have to say, no, I want you to change the bandit24 file explicitly. Yeah. I'm glad that
[02:28:49] happened. That was a really educational mistake on my part. 59, 50. There we go. We made it just
[02:28:59] in time. We made it in one minute. We got that fixed in. And now you see the permissions are
[02:29:04] read read read so you know what to do now bandit 24 there's our password and we can go
[02:29:15] what was a long roundabout way to do that but i like that because it's very educational
[02:29:22] we got bandit 24 um let's see how hard 20 the next levels are that that was that was a fun level
[02:29:31] i mean there's none of it's real but it taught a lot of important things
[02:29:35] so let's change to 25 and see what's up with that
[02:29:39] okay so 25 there's a damon listing on 3002 we already saw that when we net mapped the other day
[02:29:46] uh it will give you the password for 25 given the password for mana 24
[02:29:50] uh and a secret numeric four digit pin code there is no way to retrieve the pin code except
[02:29:57] by going through all of the 10,000 combinations
[02:30:00] called for brute force.
[02:30:01] We already did brute force.
[02:30:02] We did everything in this already two weeks ago.
[02:30:06] So, you know, you already know how to do this,
[02:30:11] but I guess I get to do it again.
[02:30:12] We need to brute force every single port
[02:30:17] and look for the four-digit PIN code.
[02:30:19] Yep.
[02:30:21] You do not need to create a connection each time.
[02:30:25] Bullcrap.
[02:30:27] the daemon is listening in port 3002 and will give you a password for band of 25 if given the
[02:30:36] password for band of 24 and a secret numeric four-digit pin code there is no way to retrieve
[02:30:41] the pin code except by going through all of the 10,000 combinations
[02:30:46] where are those combinations coming from well the first thing to do is to attach to port 3002
[02:30:54] and see what's there.
[02:30:55] You already know all of this.
[02:30:57] So this is another NetCats level.
[02:31:03] This always does make me wonder
[02:31:14] if we could do this without being on.
[02:31:15] I think the ports are blocked
[02:31:17] unless you're actually logging into a system.
[02:31:23] Well, first things first.
[02:31:25] Let's log in to 24.
[02:31:27] All right.
[02:31:31] So, yeah.
[02:31:39] We're going to paste that in there.
[02:31:47] LS, LS-SAL.
[02:31:51] Anything here?
[02:31:53] Nope, nothing fancy.
[02:31:54] Okay, netstat-tulippin.
[02:31:58] All right, so there's lots of things listing.
[02:32:02] I'd say 3,200, though.
[02:32:06] Hmm.
[02:32:10] It's using yes, but...
[02:32:21] Why is it only doing TFCP6?
[02:32:27] Huh.
[02:32:37] 3002.
[02:32:40] And we'll give you the password for BANET25
[02:32:44] if given the password for BANET25
[02:32:46] and a secret numeric PIN code.
[02:32:49] I don't know how to get the PIN code.
[02:32:51] Okay, Netcat localhost 3002, and let's pass it the password.
[02:33:09] Wrong.
[02:33:12] Please enter the correct term, password, and pin code.
[02:33:13] Okay, it's got the password, but no pin code.
[02:33:21] I don't, hmm, okay, so it's not telling us, it's suggesting that there is, I don't, I
[02:33:47] I think it wants us to get to all the ports
[02:33:49] and see what's there.
[02:33:50] It's getting a pin code from one of the open ports.
[02:33:52] Nmap Locals.
[02:33:59] Okay, so 3,000 is the only open port.
[02:34:04] Where is the number 10,000 coming from?
[02:34:10] There's no way to retrieve the pin code
[02:34:14] except by going through all of the 10,000 combinations.
[02:34:17] oh it's a four digit pin code that has 10 000 combinations okay okay it's four digits that
[02:34:31] means it's four numbers and we have to come up we have to write code that checks every single one
[02:34:37] of them for every single uh one and then we have to write okay so it wants us to write a script
[02:34:44] obviously it wants us to write a script that will iterate through every one of
[02:34:50] those and try yeah with one two three four so so all right I I see what it's
[02:34:58] saying all right so first things first there equals let's make attempt a
[02:35:02] record for our work here - D and let's export it all right so then let's see
[02:35:12] editor and let's make a brute thing actually let's do this touch brute schmox mod plus sex brute
[02:35:25] bi brute bin bin sh and then we're going to do for i in you guys already i already told you this
[02:35:40] i already told you this um there's a million ways to do this but this is the way i'm going to do it
[02:35:48] one two three four
[02:35:53] um it said there's 10 000 combinations and four it's a bit too it's like that'd be
[02:36:06] 10 digits per one, so
[02:36:08] 10 times 4. No, it's not. There's way more
[02:36:13] combinations than that. There's way more combinations than that.
[02:36:17] I don't know what that's saying. It says there's a 4-digit
[02:36:21] PIN code, all 10,000
[02:36:26] combinations. So, there's
[02:36:29] way more than 10,000 combinations for a 4-digit PIN code.
[02:36:36] because that's, it's two, let's see.
[02:36:41] It's 10 to the fourth.
[02:36:44] Oh, nevermind.
[02:36:45] It is 10 to the fourth.
[02:36:45] Okay, nevermind.
[02:36:46] It is 10 to the fourth.
[02:36:47] All right, so yeah, that makes sense.
[02:36:49] So, I mean, the easiest way to do this
[02:36:53] is just build up every single different combination.
[02:36:57] So we can do that with an iterative loop
[02:37:01] that just goes through every single one.
[02:37:04] I mean, that's probably the easiest to grok.
[02:37:08] So we don't need to go through 10,000.
[02:37:11] We need to go through, we just need to go through nine, zero through nine.
[02:37:17] And we can actually, there's a lot of cool things here.
[02:37:21] You could actually do, yeah, you could do, you could do, what do I want to say here?
[02:37:30] You could do this as a functional recursion if you really wanted to get fancy, but we're not.
[02:37:41] We're going to do a whole bunch of loops.
[02:37:43] We're going to do a whole bunch of loops.
[02:37:47] In fact, we're going to put this loop inside of this loop, and we're going to put it inside of that loop, and we're going to put it inside of that loop.
[02:37:55] And if we had shell check, it would fix it all for ourselves.
[02:38:00] Now, I'm going to show you this way, and then I want you to see the other ways you can do this.
[02:38:06] There are lots of other ways, and somebody's already suggested one that I haven't talked to you yet.
[02:38:12] I really hate writing shell scripts in the default.
[02:38:18] Okay, so this is how a beginner would maybe think of doing it, who just learned about loops, right?
[02:38:28] So we went to the first one.
[02:38:31] So let's say A, B, C, D.
[02:38:33] How about that?
[02:38:34] A, B, there's another way to do this.
[02:38:39] That's way better.
[02:38:40] All right.
[02:38:42] So now we do this.
[02:38:43] Echo.
[02:38:47] A, you don't know printf yet, but printf is way better for this.
[02:38:55] Put that in a quote for the hell of it.
[02:38:58] okay now what let's run it and see what
[02:39:02] happens there's all our numbers okay it's
[02:39:06] going to count all the way up pretty
[02:39:10] cool huh and now all we have to do is
[02:39:14] paste our password here we've already
[02:39:17] pasted that in and there's no reason to
[02:39:20] put quotes around that so put the
[02:39:22] password there, and we can run that. That's every single number we need to try.
[02:39:30] That is perfectly fine, okay? And we're gonna have to netcat every one of those,
[02:39:36] which is gonna take a long time. But there's another easier way to write this.
[02:39:49] yep yep that's another way there's a whole bunch of fun ways to write this
[02:40:07] now we only have to do a pass plus a and is it the same same thing yeah oh I
[02:40:20] really I really love that one bread that was a great option that's way better
[02:40:25] okay so even better than this this is hands down the best coolest most
[02:40:33] stylistic solution to this and I'm really glad you reminded me of this
[02:40:37] because this gives you a really, really, really great introduction
[02:40:41] to one of the best reasons to use printf,
[02:40:44] which has nothing to do with printing stuff out.
[02:40:45] It has to do with recursion.
[02:40:47] So printf has built-in recursion.
[02:40:53] Let me show you what I mean by that.
[02:40:55] Okay, so if I want to put the password,
[02:41:02] I can put 0001, 002, 003, and watch what happens.
[02:41:10] It only did, oh, I forgot that I did not print it.
[02:41:15] No, we're missing something.
[02:41:20] I'm missing something obvious.
[02:41:21] I know this will work.
[02:41:23] I'm just doing it wrong.
[02:41:23] I think it might be because the zeros are getting truncated.
[02:41:26] Oh, because I don't have the S in there.
[02:41:29] Derp.
[02:41:30] Derp.
[02:41:32] We need to put the number in here.
[02:41:38] So it's percent.
[02:41:41] And this is a number.
[02:41:42] So we're going to end.
[02:41:43] Actually, you can do s here if you wanted.
[02:41:46] OK, let's try this.
[02:41:48] So you're going to have to read about print after you get this.
[02:41:50] Oops, it didn't put a line return.
[02:41:51] So let's put a line return.
[02:41:55] So this says, print the password.
[02:41:57] And then percent s gets replaced with each of the arguments.
[02:42:00] OK. I'm messing something up. What am I missing? Oh, I forgot the end. I'm so sorry.
[02:42:08] No Dota for today. We're doing no Dota right now. I got you Dota people on my stream.
[02:42:17] We're recording a video of hacking right now. So there you go. You got zero, one, two, and three.
[02:42:22] Right. But I mean, that's a lot of stuff. Right. What if we do this? We're going to do this.
[02:42:29] And I'm going to make all the mistakes
[02:42:31] that you would make to lean up to this.
[02:42:32] So let's say this.
[02:42:34] Let's say-- we already know this.
[02:42:35] We just learned it, right?
[02:42:36] So we can do 0 dot dot.
[02:42:42] It said 10,000 combinations, right?
[02:42:47] So it's really 0-- it's not that.
[02:42:49] The last one is 9999.
[02:42:55] OK, let's run that.
[02:42:57] This is not going to work, but I want to show you.
[02:42:59] All right. It looks like it's working, but it's not. Why isn't it working?
[02:43:05] Oh, look. These other numbers don't have the stuff in front of them. How can we make them
[02:43:12] into four digits? Well, this is where printf, that's what the f means, format. Instead of
[02:43:19] making it a string, you can actually fix this two ways. And I think, I don't know if Brad
[02:43:24] knows this. But if you put numbers here, it will actually use those numbers. It's another way to do
[02:43:31] it. There's so many ways. Let's just do a head. I don't, we don't want them all. So let's just do
[02:43:36] a head. Just get a few of them. There you go. So that is one way to do it. There's, so you can
[02:43:48] definitely just, if you, if you put numbers, it will automatically pad with the zeros if you put
[02:43:53] that in there. And this is using strings. But that's really not the way to do it because this
[02:43:59] is a number we're talking about. So the way to properly do this, it takes a lot more energy,
[02:44:05] but it's to use a D replacement and to make this into a number. And that will work with the
[02:44:11] leather zero. But if we're going to do this, we have to say, I want four spaces. I want fours,
[02:44:18] and I'm probably going to need to put a zero there in order to do padding. And I am not going
[02:44:23] to decipher printf for you but you see how it padded was padded with spaces there but we don't
[02:44:28] want spaces padded we want it to be padded with a zero so we're going to put a zero f that entire
[02:44:35] little sequence of percent whatever the hell up to the letter is an entire language and you must
[02:44:45] know it if you're going to get into shell scripting or any kind of coding of any kind
[02:44:49] so even though you don't need it necessarily for this particular because you could have done the
[02:44:54] increment for loops or you could have done the zero zero zero padded or but the proper way to do
[02:45:00] this print up is to do that and you if you want to get into the coding angle on this you can read
[02:45:06] all about print up and and how it and how it does that so uh i think a few things to take away from
[02:45:13] this are that printf automatically runs the command for each argument and that is not what
[02:45:23] echo does echo does not do that so um you know that's a big a big thing uh this is definitely
[02:45:30] the proper way to do this okay so this is just going to print them all out but we really want
[02:45:35] the port right so we want the we want the uh the pass password pin combo so we're gonna put that
[02:45:45] all into a thing and then we're gonna netcat uh 3000 and um just we're just gonna hit we're gonna
[02:45:56] brute force it we're gonna if we wanted to oh my god should we background all of them at the same
[02:46:02] time. Should we background them all at the same time? Do you remember that thing about job
[02:46:08] processing? Watch. Actually, no, this isn't going to work because this is going to expand into every
[02:46:20] single value so we don't want that we want for a pin combo in and then we want
[02:46:32] to do this do done echo pin let's make sure that works first pretty sure it
[02:46:43] does, but, oopsie, I'm sorry, God, it takes so long on this remote system. All right, so, oh, bad me.
[02:46:55] Um, well, okay, so I'm going to go with this, I'm going to go with this option instead.
[02:47:08] echo dot dot nine nine nine nine uh do echo echo uh pass pin
[02:47:16] and now we get them all okay but now we can do this uh look at how long it's taking oh my god
[02:47:24] it takes so much longer all right so we can say echo trying uh done and then okay so then we can
[02:47:38] do the netcat right we could we could i think we could just fork bomb the crap out of it
[02:47:43] so you guys remember this so the the command we want to do is this localhost 3002 right
[02:47:52] that's the command we want to do and we want to pass it the variable
[02:47:59] pass pin, and then it'll just print it out.
[02:48:04] And if you don't remember the triple left-hand angle bracket,
[02:48:09] that means take that value and use it as standard input.
[02:48:14] So that's passing that to that command.
[02:48:18] Here's the problem, though.
[02:48:19] We have to wait for each one of those 9,999 things to go through.
[02:48:29] And we're going to sit here and wait forever.
[02:48:32] Watch.
[02:48:33] So, it's going to take a long time.
[02:48:37] And I imagine a lot of people presented the past.
[02:48:41] Oh.
[02:48:41] Try again.
[02:48:47] I am the pin checker trying.
[02:48:49] It doesn't seem to be going to the next one.
[02:48:57] Since it's local ITD, it'd be fast.
[02:48:59] So what I'm suggesting we do is we do this instead.
[02:49:02] We put an and after it.
[02:49:05] If we put an and after it,
[02:49:09] then what it'll do is it'll do every single one of them simultaneously.
[02:49:13] It will fork off 9,999 subprocesses
[02:49:20] that all hit the server at the same time.
[02:49:23] This is not being subtle about trying to break in.
[02:49:27] Talk about a zone alarm going off.
[02:49:30] There's zone alarms that go off like crazy.
[02:49:33] Also, it's the wrong one.
[02:49:37] I see a pass spin.
[02:49:41] Yeah, thank you.
[02:49:42] Yeah, I see you guys just caught it.
[02:49:44] So this first one didn't work.
[02:49:46] Let's see what happens here.
[02:49:47] I also don't think that it's giving a...
[02:49:53] I don't think it's doing a line return.
[02:49:55] So I think it's hanging on the first one.
[02:49:57] So let's make sure it's not hanging.
[02:49:58] Wrong.
[02:50:01] But it doesn't wait around.
[02:50:03] Separated by a space, it says.
[02:50:10] I missed that part.
[02:50:11] Okay, so.
[02:50:14] I think we need to do this.
[02:50:24] I think we need to have it be.
[02:50:27] I think we need a carriage return, line return.
[02:50:30] It's not coming back off the first one.
[02:50:37] I don't know why.
[02:50:37] It's still hanging on to it.
[02:50:41] What does that mean?
[02:50:48] Shut down the network socket after EOF on the input.
[02:50:57] really okay I did not know about that thank you for telling me about that
[02:51:01] that's that's perfect - N - okay that's definitely doing it all right that got
[02:51:17] to 70 that got to 70 and you know what we should do we should capture that and
[02:51:36] if it begins with wrong we should throw it away yeah so let's do that let's say
[02:51:45] out, out equals, and then, let's say, if the output begins with wrong,
[02:52:01] first of all, let's do this.
[02:52:10] Let's do awk, awk, uh,
[02:52:15] actually, I mean, there's a lot of ways to do this.
[02:52:27] Let's, let's, I wanna,
[02:52:29] I just wanna show you a little bit of awk here.
[02:52:31] So, print dollar one.
[02:52:40] No, I printed the whole thing.
[02:52:44] Who is it printing it out to?
[02:52:47] Is it because we're not reading?
[02:52:54] Is it printing it to stud out?
[02:52:55] Why is it printing it out there?
[02:52:57] It must be stud error.
[02:53:10] I think NC is printing that just it out.
[02:53:22] And let's try it.
[02:53:24] Let's try it here instead.
[02:53:25] Oops.
[02:53:26] NC-N localhost, 2002, blah.
[02:53:40] Okay let's redirect, let's redirect stud out, stud error.
[02:53:46] It's gotta be there, right?
[02:53:51] Huh, why isn't it capturing it then?
[02:54:10] Hmm, okay, so there's something wrong with my script.
[02:54:30] Oh, the, it's bin sh.
[02:54:39] doesn't have this that's why it's not doing any of it we need to do bash for
[02:54:44] this sorry guys I forgot that that's a bash bash ism that's a very honest
[02:54:51] mistake all right so here it's trying them all the thing I still don't
[02:55:05] Understand is why it's still printing it out
[02:55:07] Guys, what is it echo?
[02:55:33] Crep can find words, too.
[02:55:34] I'm trying to just make this kind of fun.
[02:55:36] So echo out to awk, print the first field.
[02:55:42] Oh, that's why.
[02:55:45] I didn't do single brackets.
[02:55:48] Doubles are, the dollar is resolving.
[02:55:51] That's why.
[02:55:52] Oh, that's a really stupid error, Rob.
[02:55:56] I want to get better with awk instead.
[02:55:58] I use Perl for all this stuff, and so I'm getting better with awk instead.
[02:56:01] This should work.
[02:56:03] yeah that's that's what i was wanting to do all right so um
[02:56:09] it's only printing uh the first letter apparently um
[02:56:16] what i'm what i'm really trying to be fancy about is i want to detect if the first word is wrong
[02:56:24] um so i want to do this i want to say i'm doing this is the tabs you're killing me right now
[02:56:31] because I'm not on a good machine.
[02:56:33] All right, so if we're doing bash,
[02:56:37] so if we're doing regular expressions here,
[02:56:41] this is all stuff that you guys don't know yet,
[02:56:43] but it's probably good that you see it.
[02:56:47] So if the out begins with,
[02:56:51] that's what this caret means, wrong,
[02:57:00] just don't do anything.
[02:57:03] Well, we can do the opposite of that.
[02:57:04] We can say if the output begins with wrong.
[02:57:10] Now, let's keep an if statement.
[02:57:14] If it's wrong, then echo.
[02:57:20] Let's do a dash n here.
[02:57:28] -n on echo says don't put a line return.
[02:57:31] And over here, we can say echo nope.
[02:57:38] And that'll put a line return.
[02:57:40] Else echo out.
[02:57:49] And it'll give us the whole thing.
[02:57:51] It might be the password.
[02:57:55] And then we put a phi to end the else if.
[02:57:58] You could use the awk on the field, too.
[02:58:01] Yep.
[02:58:04] That's what I was just trying to do.
[02:58:05] I was trying to do awk.
[02:58:07] You could pass the entire thing to awk.
[02:58:08] OK, so now, if we put all of that into a function,
[02:58:16] then we can background it, which is even faster.
[02:58:19] But I'm going to go ahead and try this incrementally first.
[02:58:25] got errors here. Oh, I forgot my then. Oh, darn it. I mean, I don't. It's like way too
[02:58:46] fast. I still want to do it all at once. I want to brute force this even better. I don't
[02:58:54] get while it's printing them
[02:58:56] it's this is
[02:59:00] not this is this is not
[02:59:02] true
[02:59:03] I want to filter it all out
[02:59:10] now
[02:59:12] okay so we could do the whole thing
[02:59:15] and gobble it all up into
[02:59:16] an in-memory variable and then do that
[02:59:18] that is way
[02:59:22] way way way way better
[02:59:24] that would have no file io at all that would just dump it all into memory hell that backgrounding
[02:59:32] these process wouldn't even be needed if we did that if we just put the entire thing into a big
[02:59:37] big big huge uh internal memory variable it'll be done like that you know all that incremental
[02:59:44] stuff would go away i mean it wouldn't be too long but all of that printing like what line it's on
[02:59:50] that's like taking a lot of time so let's do this let's do this echo try let's get rid of all the
[02:59:55] echoes let's say we want to we want to get each one and we're going to filter them all out
[03:00:04] another thing too we could do is we could actually trap the interrupt that would be kind of cool
[03:00:10] so that it prints out all the stuff it has so far which you guys don't know how to do yet but
[03:00:16] we could totally do that. So, um, this is just gonna gather it up. So we want to append to the
[03:00:25] end of a variable. Uh, you don't think wrong is at the, is at the start. Let's go do the,
[03:00:40] the thing again.
[03:00:41] Hard test.
[03:00:44] Yeah, the regex match pattern is not
[03:00:46] working, so let's figure that out.
[03:00:48] Oh, I am the
[03:00:58] pin code checker on Bandit.
[03:01:00] Who's entered the
[03:01:02] password for Bandit24 and the secret
[03:01:04] pin code on a single line
[03:01:06] separated by space.
[03:01:09] How many...
[03:01:10] Oh, watch this.
[03:01:10] Watch this.
[03:01:11] I just learned about this from my AI.
[03:01:15] What is it?
[03:01:20] 2P?
[03:01:23] No, what is it?
[03:01:26] Is it dash N?
[03:01:30] Oh, I can't remember it.
[03:01:36] It's the sed to print the second line of the output.
[03:01:39] I learned it from my AI.
[03:01:48] I was watching it do stuff, and I was like,
[03:01:49] oh, that's how you grab a certain number of lines from the file.
[03:01:52] Actually, we could just say if wrong is in the file,
[03:02:01] we call it a day, but then it's going to be looking for the whole thing.
[03:02:05] Or we could grab the second line and then say,
[03:02:07] I want to see what the second line is.
[03:02:08] It's either set or oc.
[03:02:21] It's dash P.
[03:02:23] Set dash N.
[03:02:26] There you go.
[03:02:27] It's dash N.
[03:02:29] Because it stops reading after the line two.
[03:02:30] From a pipe.
[03:02:32] Set dash N to P.
[03:02:34] Yes.
[03:02:35] that's what I'm doing. I did that. Is that all a single line then?
[03:02:40] It must be all a single line.
[03:02:48] Oh, thank you. Good catch. Thank you. I feel dumb. I feel really dumb.
[03:02:58] That's why I'm live streaming. Okay. So that did, I grabbed the second line. Okay.
[03:03:04] so dash n2p i got that right that makes me feel better but the other part i got totally wrong
[03:03:09] so if that begins with wrong all right so we're going to put that in our brew force
[03:03:15] and we're going to say if um out equals um god we could put all of this here if we wanted to
[03:03:28] we really could um yeah or we can just do this pipe said dash n uh 2p
[03:03:40] um
[03:03:45] no because then then it won't be
[03:03:50] you know we want the second line the second line is either going to be the password or wrong
[03:03:58] yeah
[03:04:01] we don't need this though
[03:04:04] we can just skip this
[03:04:06] that means skip y'all
[03:04:09] you want me to indent it to make you feel better
[03:04:12] god boy it's taking so long
[03:04:18] cause it's remote
[03:04:20] it reminds me of the 90's
[03:04:22] it's taking so long
[03:04:25] to do anything
[03:04:26] i know you guys are doing way better than me everybody's like throwing out options here
[03:04:31] um yeah i could have just grabbed it for wrong i could have done that
[03:04:38] all of those things are doable that they're all those all work
[03:04:44] they're way better than me i'm i get stuck on this said dash n stuff because i've been watching
[03:04:51] I've been learning set and awk really good
[03:04:54] and getting rid of Perl for everything.
[03:04:57] So that's probably just going to dump the answer.
[03:05:06] We're going to have to wait for it
[03:05:08] to iterate through everything, though.
[03:05:09] Unless I put that entire thing in a function
[03:05:15] and I execute it with an ampersand.
[03:05:16] It's just going to sit around here and do everything.
[03:05:21] it'll eventually print it, but it has to go through every single one.
[03:05:26] I'm going to do this, and then I'm going to do it with a background and see how long it takes.
[03:05:32] Should we time it? Let's time it. Let's time it. Here we go.
[03:05:39] Yeah. Remember that thing about s-tracing stuff, that s-tracing is rude to see what it's doing,
[03:05:48] Because it just looks like it's stuck.
[03:05:49] Well, this would be one of those times.
[03:05:52] If you wanted to see every single time
[03:05:55] it opens a new network connection,
[03:05:56] you could be s-tracing this process's root
[03:05:58] and see all that happening.
[03:05:59] Otherwise, we're just sitting around
[03:06:01] waiting for it to go through all 999 combinations.
[03:06:04] One at a time.
[03:06:07] That is the definition of brute force.
[03:06:11] And if we got our regular expression wrong,
[03:06:14] it's not going to print the second line no matter what.
[03:06:18] and it's just going to take forever.
[03:06:23] I don't even know if it's going to work.
[03:06:29] Okay, it finished without capturing our problem.
[03:06:34] All right, well, I already am tired of this.
[03:06:39] It looks like it was wrong every time.
[03:06:48] Did it say no space?
[03:06:54] I thought it said space.
[03:06:55] I thought it said it had to have a space.
[03:06:59] I actually changed it because I read it wrong then.
[03:07:01] I thought I read it and it said it had to have a space.
[03:07:04] You do not need to create a new connection each time.
[03:07:18] Oh, that's interesting.
[03:07:19] That's interesting.
[03:07:22] I missed that entirely.
[03:07:27] Well, this is way easier.
[03:07:29] It will give you a password badge.
[03:07:31] If you give the password and a secret for pitching, there is no way to be.
[03:07:34] Okay, the no space thing.
[03:07:42] Okay, so this is way dumb.
[03:07:46] we need to pass every single combination to the netcat open pipe god there's so many cool things
[03:07:54] we could talk about here um we could actually open a fifo that listens on the netcat connection
[03:08:00] and then just pass it all to that which would be super cool um or we could just build the entire
[03:08:06] file and dump the entire file to netcat which is what we will do um and and then this entire code
[03:08:15] becomes like super freaking easy because then all we have to do is this. We use, we use the
[03:08:22] breads, uh, original option here to say, uh, uh, input will say input equals God. This is the most
[03:08:32] elegant of all. So if we do print F, right, we do print F and then we do a dot, dot nine,
[03:08:45] nine nine nine and then we do uh the password did it say it
[03:08:53] i gotta i gotta practice this again
[03:08:58] separated by a space guys guys pin code on a single line separated by a space
[03:09:07] so i feel like because i was trying it without the space first
[03:09:14] all right so and i'm just going to do s here and then we need a line return right so now that's
[03:09:22] all of the input and all this stuff goes away this all goes away all we have to do is netcat
[03:09:31] is dump all of that to netcat i don't know if i can pass all that on a single command line but
[03:09:36] i'm going to try it i i've always wondered about this this syntax to see if it's going to break
[03:09:40] by exceeding the number of allowable arguments.
[03:09:44] But I actually did a whole bunch of research on that
[03:09:47] once for a project at work,
[03:09:49] and it turns out that Bash manages that
[03:09:52] as a file descriptor and writes it to
[03:09:53] essentially a temporary file in memory.
[03:09:55] So it doesn't break your command line.
[03:09:59] It's not the same thing as if all that string
[03:10:01] had been expanded,
[03:10:02] which is what it looks like.
[03:10:07] So we can do input, and we can get rid of all of this.
[03:10:17] I mean, we might still need our filter.
[03:10:25] We might still need our filter for each one, but we can filter it in the output.
[03:10:36] Let's just go ahead and see what that does.
[03:10:38] Hey, there's the password.
[03:10:46] It didn't take too long.
[03:10:47] So it did print out all the wrong levels,
[03:10:51] but then it came ahead and printed the other one.
[03:10:53] So there you go.
[03:10:55] Now, we didn't need to do separate individual connections.
[03:11:00] None of that worked.
[03:11:01] It's always better to use the here variable.
[03:11:06] Because if you do the other one, you shadow all the variables that come after that.
[03:11:11] You always want to do that instead of a pipe, unless you're on the command line.
[03:11:16] Always, always, always.
[03:11:19] The whole cat pipe to for loop or to while loop, a shell check will actually catch it and tell you it's a bad idea.
[03:11:28] And it'll explain why.
[03:11:30] You should always feed stuff from the back if you can, instead of the front.
[03:11:36] But if you're doing interactive command lines, xargs, and well, and sending everything to
[03:11:40] well, but catting to a pipe is a serious anti-pattern.
[03:11:45] And if you don't understand why, make sure you understand about shadowing and everything,
[03:11:49] and that's all explained in shell check.
[03:11:50] All right, so that gave us the password for that.
[03:11:54] And that was really fun.
[03:11:56] We did way more than we needed to on that, because we could have just sent up the whole
[03:12:02] thing to it.
[03:12:03] But I'm glad we did it.
[03:12:06] uh i kind of wanted to do the fork bomb i thought the fork bomb would have been really fun
[03:12:11] but didn't need it mostly because i didn't read the instructions
[03:12:18] when in doubt read these instructions
[03:12:22] okay so banded site so we got this one we got that one uh let's do 26
[03:12:31] logging into benda 26 if this is not really obvious oh look at this is teaching us vi
[03:12:38] my friends powershell is known to cause issues with the intended solution to this level
[03:12:44] you should use the command prompt instead well sounds like a good time to stop for today
[03:12:51] because it sounds like next week we're going to learn about vim i've been using it all day
[03:12:58] and we're going to dive
[03:13:01] into it. We already learned Tmux
[03:13:03] the other day without
[03:13:04] really wanting to so we kind of got that one
[03:13:07] early. Logging into Bandit 26
[03:13:09] from Bandit 25 should be fairly easy. The shell for the user
[03:13:11] Bandit 26 has not been Bash
[03:13:13] but something else. Find out
[03:13:15] what it is.
[03:13:16] We already know this one. Should we just do it?
[03:13:22] We already know this.
[03:13:24] Okay, we're going to log in.
[03:13:28] All right, sshsh25.
[03:13:32] Come on.
[03:13:42] Uh-oh.
[03:13:49] It's bin bash.
[03:13:55] What the hell?
[03:13:58] Something is not right.
[03:14:02] Wait, what?
[03:14:08] What level are we on?
[03:14:24] 25? Going to 26?
[03:14:28] oh here we go bin bash bin show text oh we logged into the same with the wrong one
[03:14:35] you can see it right there though we've already talked about the etsy password file so you can
[03:14:41] see the bin bash everything has been but this is set as the shell a program called show text
[03:14:45] so i think i must not have incremented the level so level 26
[03:14:54] And, I mean, does it even let us log in?
[03:15:10] No.
[03:15:13] Okay, so level 25 lets us log in, and then that lets us look at the shell.
[03:15:22] I bet that you can't look at the shell unless you're logged in as level 25.
[03:15:26] Okay, that makes sense.
[03:15:29] All right, so, yeah.
[03:15:33] You can't log in to 26.
[03:15:36] You need to change the shell, which is super easy.
[03:15:38] So we'll go into 25 with our new password that we got.
[03:15:43] And we already set that show.
[03:15:48] God damn it.
[03:15:50] So we already need to we need to look at what the shell is
[03:15:53] grep bandit
[03:15:57] For mitzi password where the shell is shown for every user no matter what and
[03:16:02] we see that
[03:16:05] 26 the shell is user bin show text
[03:16:08] user ls -l user bin show text and
[03:16:13] Then we see that is owned by root and only root
[03:16:19] Can read can change it, but everybody can see it. So let's look what's in that file
[03:16:25] Export term equals Linux
[03:16:30] This is really fun. I
[03:16:34] Remember passing this level some time ago
[03:16:37] execute more
[03:16:41] so this shell
[03:16:44] executes tilde text.txt, so tilde is resolved as the home directory, and then it runs text.txt
[03:16:54] and exits with a zero. I know what they're trying to do here, and I'm trying to figure out a way
[03:17:06] to help you understand um what it's doing so uh okay so we need to look at the directory
[03:17:17] permissions for the home directory here um which
[03:17:23] so okay so the home directory is home bandit 26
[03:17:36] 26 there's something going on with the home directory for home bandit 26 that we need to look
[03:17:41] look at because this is still the home directory and the tilde is used as home so we're going to
[03:17:50] look in bandit 26 i haven't well i i kind of know what this one is already so i have to be careful
[03:17:59] okay so um did you see what this is this is we've already had a level that did this
[03:18:12] we've already had a level that did not want you to ssh into the program the the system
[03:18:19] It wanted you to execute a command remotely over SSH rather than login.
[03:18:27] Now, why is that a thing?
[03:18:30] Because if you don't login, then your home directory, I mean, your shell is never invoked.
[03:18:40] Okay, so what it does is it wants us to do something as the user,
[03:18:48] but it passes the command that we give it to the shell.
[03:18:57] And I actually had to write a safe shell
[03:19:00] to get around this problem.
[03:19:01] So what I'm trying to say is that when you SSH into this thing,
[03:19:05] watch, it's going to run.
[03:19:08] So, you know, the text is there.
[03:19:12] See, we're bandit 25.
[03:19:16] And it looks like it's going to do the next level, too, the Bennett 27 do.
[03:19:20] What are we trying to do?
[03:19:22] We're trying to get the login for 26, right?
[03:19:24] So the password is here.
[03:19:26] It's in this.
[03:19:27] And we can't see it, right?
[03:19:30] But the home shell, if we go back and look at this again.
[03:19:35] So when we run this program, the program executes the more program against this.
[03:19:46] when we log in as 26.
[03:19:50] But it only does that after it's authenticated.
[03:20:16] I'm pretty sure this is an environment variable
[03:20:30] that we want to pass
[03:20:31] because the tilde resolves to home.
[03:20:33] So
[03:20:46] yeah
[03:20:54] it's only going to give us
[03:21:10] it's only going to give us the shell
[03:21:11] if we give it the
[03:21:12] the password we can't give it the password yet though
[03:21:16] it wouldn't make any sense for us to do 27 you guys see this this is right i'm i'm trying to
[03:21:36] I'm wondering if it's making us jump ahead to 27 already.
[03:21:41] Because if we log in as 27, this runs as setuid.
[03:21:48] No, that runs as 27, but can run as bandit 26.
[03:21:52] So that's clearly the next level.
[03:21:54] Okay.
[03:21:54] Yeah.
[03:21:57] Let me read the things again.
[03:22:05] This is not easy.
[03:22:06] Find out what it is, how it works, and how to break out of it.
[03:22:13] Oh, they want us to do shell expansion.
[03:22:17] Uh-huh.
[03:22:18] You see how it says exec?
[03:22:22] Oh, I know what they're doing now.
[03:22:26] Okay, so...
[03:22:30] I don't know.
[03:22:36] I don't know how much to say here.
[03:22:39] They want us to do shell injection on this.
[03:22:45] Yeah.
[03:22:48] So.
[03:22:51] Okay, so this is a hint right here.
[03:23:00] right this means if you wanted to change your terminal from something besides linux you could
[03:23:06] pass it uh to the command so let's actually first things first let's go let's instead of logging in
[03:23:16] interactively to it.
[03:23:17] I mean, what I want to know is how
[03:23:24] the password prompt is blocking us
[03:23:31] before it gets to the level.
[03:23:34] Am I getting my numbers wrong?
[03:23:39] So, okay, so the level 25 password
[03:23:45] gets us into level 25,
[03:23:48] but it doesn't get us into level 26.
[03:23:49] So SSH, cat, more,
[03:23:53] VI, LS, ID, and PWD.
[03:23:55] Logging into
[03:24:00] Bandage 26 from
[03:24:01] 25 should be fairly easy.
[03:24:15] can we do an su there i know that we have to get onto the system
[03:24:24] and i know it has to do with environment variable expansion i know that that part i know what i
[03:24:35] don't remember is how oh there it is what the hell the ssh key's been in the directory the
[03:24:41] fucking time oh my god i'm so sorry guys i'm really sorry i didn't realize it was that easy
[03:24:48] okay i am super duper sorry i didn't notice that before um all right so let's just do this uh
[03:25:00] cat bandit 26, I could do SSH copies but I didn't want to, SSH bandit 26 copy to, uh, to,
[03:25:13] I didn't, that's the part I was missing.
[03:25:28] okay so now we whoops i did the wrong directory uh move bandit 26 to
[03:25:35] um until the github
[03:25:46] SSH keyed attempt.
[03:25:48] Event notes.
[03:25:57] All right.
[03:26:10] I'm so sorry.
[03:26:11] I didn't see that there was a key.
[03:26:16] they had to do that because i was i was getting hung up on the password part all right so we can
[03:26:22] log into we just need to do the identity file we've done this a million times already we know
[03:26:27] how to do this okay so we we're gonna go into 26 or you see the 26 identity file
[03:26:39] n526 here. And that'll get us in. Why did it use the password?
[03:26:44] It should not have used the password.
[03:26:50] Oh, because it's not restricted.
[03:27:00] Yeah.
[03:27:08] Then at 26, it failed to do identity because it's like I don't trust it.
[03:27:14] Come on, it's right here.
[03:27:21] Benet26.SSH key.
[03:27:37] it's just past yeah i know we were talking about it before okay so that ran the shell and then it
[03:27:42] exited right um but there's a lot of things we can change about that so um
[03:27:51] so the what they're trying to tell you here very much different than hack the box it's very it's
[03:27:59] It's much more beginner-friendly.
[03:28:00] It's also free.
[03:28:02] So when we looked at the script when we were here before,
[03:28:09] do we still have a connection open?
[03:28:12] When we looked at the script when we were here before,
[03:28:15] we saw that there was a tilde in there,
[03:28:20] and we saw that it did an exec.
[03:28:22] And it was doing tilde.
[03:28:27] and it was doing more and then that thing so we can do all kinds of fancy things with that
[03:28:37] uh with shell injection and this is cool because this is the beginning of how to break out of bash
[03:28:44] and the reason that you should be really really careful when you write your own
[03:28:49] shell logins um especially as scripts um so the first thing is what goes into your terminal
[03:29:04] uh yeah i don't know if you saw but it had i mean we're gonna have to log back in as
[03:29:12] as 25 to see all this stuff.
[03:29:14] So let's do 25 again.
[03:29:17] Because 25 has access to look into the shelf.
[03:29:21] So we're going to the bandit notes.
[03:29:26] Let's go grab the password for this.
[03:29:31] And where are we?
[03:29:42] here we go all right so now we're in 25 and we can set the show vi grab etsy whoops
[03:29:53] show text from etsy password which we already know we already looked at this
[03:30:00] but i want to have it up to to review it so Bennett 25 26 is running this really insecure
[03:30:08] shell script as
[03:30:10] a
[03:30:11] as a
[03:30:14] as a login shell
[03:30:16] and
[03:30:22] you know that's fine
[03:30:24] but
[03:30:27] I think okay so we already
[03:30:31] know that passwords for each level
[03:30:33] are stored in Etsy bandit pass
[03:30:35] we know this from previous
[03:30:37] levels so bandit pass bandit 26 right and we're not going to be able to read
[03:30:47] that as 25 but that's the file that we need to see okay and so we need to make
[03:30:56] it so that when we log in as 26, well we need to see 27 actually, same situation, and we
[03:31:10] need to dump that file.
[03:31:13] How do we get to this file?
[03:31:15] How do we escalate permissions?
[03:31:17] We know how to get into bandit 26 because we have the SSH key so we can log into bandit
[03:31:22] We just can't do anything there as 26 because our shell is restricted.
[03:31:27] Our shell is just a stupid shell that prints out the text and closes out.
[03:31:34] And so what we want to do is we want to make this shell run something nefarious that will
[03:31:43] dump the password that we know is at that location.
[03:31:48] means somehow in this shell there is a vulnerability that we can use to replace with the command
[03:31:55] cat etc bandit pass bandit 27 but where and this is this becomes now becomes required that we
[03:32:07] actually understand the extremely insecure exec and i i can't i can solve this but i want to talk
[03:32:16] through this because it's really you won't understand it if you don't talk about it so man
[03:32:21] exec so the exec automatically gives you a c syscall thing and to understand exec you need to
[03:32:32] understand all the syscalls and this is super important if you're ever going to become a
[03:32:37] developer because this is how anything on unix or linux runs there is a c program that calls exec
[03:32:47] and every single programming language has a variation of this that does the same thing and
[03:32:54] what it passes is um you know usually the first executable program like ls for example and then
[03:33:04] all of its arguments are all grouped up together in an array a list and then it runs that thing
[03:33:12] so and then there's all different ways to call the thing uh and then you have the biggest one
[03:33:17] of all which says here is the full path to the file to be executed here are all the arguments
[03:33:24] that were passed from the command line and that includes anything with dash dash or not
[03:33:28] all those things get passed and then the last thing is all of the environment variables which
[03:33:34] which you've already talked about.
[03:33:36] And one of those things is here,
[03:33:39] we see that it's exporting term equals Linux.
[03:33:41] This is an environment variable that's being exported
[03:33:44] so that anything after that fact can see that, right?
[03:33:49] So, you know, the text.txt file,
[03:33:56] we probably cannot see that, I'm guessing.
[03:34:00] And we do bandit27, no, 6, bandit26/text.txt.
[03:34:11] I'm pretty sure we can't see it.
[03:34:12] So that's readable and writable by only bandit26.
[03:34:23] OK, so back to where we were.
[03:34:26] So anyway, it's extremely important
[03:34:28] you understand how exec works and that generally speaking you're passing the
[03:34:33] path to a file if you pass just a single file there are all kinds of
[03:34:38] versions that will resolve the location of that file based on your path and some
[03:34:45] of you don't know about this yet but it's a good time to talk about it help
[03:34:48] path so man path okay describe path like i am i am 12. so path is a special environment variable
[03:35:06] that says where to look for programs to be run on unix and linux and it parses it apart
[03:35:18] So, path is a list of places where the computer looks for your program.
[03:35:22] When ls runs, it goes and it looks where it lives.
[03:35:25] We've done, I think we did this already, and you can type which, and it will always tell
[03:35:29] you if that is a command and where that command actually is.
[03:35:34] There's another command here related to this, it's called type, and that will tell you whether
[03:35:38] the thing is an actual command or it's a type.
[03:35:43] You should usually start with type.
[03:35:45] So for me, ls is not a command.
[03:35:48] ls has been overtaken by an alias to an actual command.
[03:35:53] Now, I can do this, type slash ls, and I don't think that works either.
[03:36:00] If I type, okay, so if I type ls, I get this.
[03:36:03] If I type slash ls, I get the non-aliased command.
[03:36:07] A lot of people don't know that.
[03:36:08] That actually says, no, I want to use the command.
[03:36:12] I don't want to use the alias or anything.
[03:36:13] And if I do command-v ls, it will tell you what exactly it is, right?
[03:36:21] And so it's just important that you know the difference of that.
[03:36:25] But if I type which ls, which always, always, always shows you how ls resolves in the path.
[03:36:32] But that's misleading.
[03:36:34] People use which all the time, and they forget that they have aliases for the same thing.
[03:36:37] And that's why I wanted to show you this.
[03:36:40] That is something that can be exploited by an interactive, you know, sort of a social engineering attack if you ever get access to the person's bash or see or something.
[03:36:49] You could actually take over commands and do things as them without them knowing and to get escalated permissions.
[03:36:57] But you'd have to have temporary access to their system to do that.
[03:37:00] So like if they were stepped away from their computer or something.
[03:37:03] And they would probably not catch that.
[03:37:08] They'd have to do a git diff if they're not doing .files in git, then that's the only time they would ever notice it.
[03:37:13] So given that knowledge, we need to now think about this line right here.
[03:37:21] What is insecure about that line?
[03:37:24] Well, we know a few things.
[03:37:27] It's going to run the program called more, and that really depends on the path for that user.
[03:37:36] unless unless uh somebody has explicitly changed their path then the path for the entire system is
[03:37:44] the same so we can actually look at what the default path is here so user local s bin user
[03:37:50] local band user bin blah blah blah and we can also look up which is which more you can see this here
[03:37:56] uh i doubt i mean these are all per user so looking up for 25 doesn't guarantee they're
[03:38:02] They're going to be the same for 26, but in this case, it kind of does.
[03:38:05] So more has user been more.
[03:38:07] So now, what has that shown us?
[03:38:12] I'm going to tell you the secret to this is right here and right here.
[03:38:17] So what is this tilde doing?
[03:38:21] What is the tilde doing?
[03:38:26] Right?
[03:38:32] So, if I do this, if I say echo tilde, what do I get?
[03:38:37] HomeBandit.
[03:38:39] If I say echo home, what do I get?
[03:38:42] HomeBandit.
[03:38:44] If I change home to be something else, home equals other.
[03:38:58] Okay. First things first, you see how this tilde changed and now it's starting to print
[03:39:06] everything out in the prompt. Why? Watch this. Echo tilde. All right. It's very important
[03:39:15] you understand what just happened there. This is really, really, really important that you
[03:39:20] understand this. And from a security perspective, as well as just understanding how Unix works.
[03:39:26] To tilde is an effective dynamic alias for the environment variable, home.
[03:39:33] And home is something that you can change as a user.
[03:39:43] You can change it, and that will change where your home directory is.
[03:39:45] And if I cd into tilde, it'll say I can't because there's no such thing as that anymore.
[03:39:52] And this also has now overridden what was my home directory
[03:39:58] in etsy password.
[03:40:00] So if I grab bandit 25 from etsy password,
[03:40:10] you can see that the default home directory is bandit 25.
[03:40:16] Now, this is very important that you see this.
[03:40:21] The reason my prompt changed is because my prompt is set
[03:40:27] to put my current active directory into this output
[03:40:34] every time I make a command.
[03:40:36] I'm like, why did it all of a sudden change from tilde?
[03:40:38] Because there's probably some logic in my profile--
[03:40:40] and I want to show you that logic.
[03:40:42] I think I can probably find it for you--
[03:40:44] that's saying if the home directory is the same
[03:40:49] as the current directory, then put a tilde in the prompt.
[03:40:54] Let's see if we can find that logic.
[03:40:56] So if we look in the profile-- this is the profile.
[03:40:58] Let's see.
[03:41:01] Home bash rc, bash rc, home bin path.
[03:41:04] Nope.
[03:41:05] It looks like that logic is something that's
[03:41:08] implicit to the bash pwd.
[03:41:11] Now, we can actually do this.
[03:41:13] I think we could do-- not pwd.
[03:41:15] P-- is it one?
[03:41:17] Is it ps1?
[03:41:19] Okay, so this is the PS1 variable.
[03:41:21] This is a special environment variable
[03:41:23] that displays every single time you execute a command.
[03:41:27] And to understand this,
[03:41:29] I think you probably have to look at more
[03:41:31] about how Bash works.
[03:41:33] But there's a bunch of magical logic here,
[03:41:41] but this logic at the end of the day,
[03:41:44] these are all special colors, by the way.
[03:41:48] and you know if you want to look at my dot files i actually have a pretty creative way to mess with
[03:41:52] your ps prompt and make a new one uh people install on my z shell just to get this stuff
[03:41:57] when you can actually just learn how to do your own with ps1 and just changing it
[03:42:00] but but once you learn about the ps1 variable um which i think is probably man bash and then
[03:42:07] uh slash ps1 it's a special environment variable bash sets ps1 and dash okay the the value of the
[03:42:15] parameters expanded see prompting below okay prompting we're going to go there see prompting
[03:42:22] okay so here's here's all the things that get expanded in there right so one of them is the
[03:42:30] home directory uh the username the bash verse the bash release the base name of pwd okay here we go
[03:42:40] this little logic right here so if we look in our if we look in our valuable we'll see that
[03:42:46] the pwd is the current working directory and the home is abbreviated with tilde okay so that means
[03:42:54] there's logic inside of bash itself that when the pwd matches the home variable it makes it into a
[03:43:01] tilde so the reason that it stopped being uh there's gonna be a capital w here somewhere i
[03:43:09] I know where it is.
[03:43:09] Where is it?
[03:43:10] Where are you?
[03:43:13] It might be this one right here.
[03:43:14] I don't know, but there's one there somewhere.
[03:43:18] But yeah, I would kind of get it up.
[03:43:22] Let me go up here.
[03:43:23] So the reason that when we change the variable home,
[03:43:29] it no longer matched the current working directory,
[03:43:32] and therefore it didn't resolve it to tilde.
[03:43:34] But how is that important to hacking the system?
[03:43:39] because this is the main thing they want you to learn.
[03:43:44] Environment variables come from the connecting SSH shell.
[03:43:52] It's one of the least secure parts of Secure Shell in history.
[03:43:59] So you see how it says export term equals Linux?
[03:44:09] So, by changing the home directory like we just did, we changed how tilde is resolved.
[03:44:19] You're starting to get an idea of what we can do here?
[03:44:32] What if we made, what if we pass a home variable?
[03:44:38] First of all, let's just mess with the home environment variable.
[03:44:42] What if we change a home environment variable so that when we connect with SSH, there's
[03:44:47] a different environment variable?
[03:44:51] And so we're going to do this.
[03:44:56] We need to get our SSH back.
[03:45:02] Okay, so here's our attempt to connect, right?
[03:45:05] It immediately killed us.
[03:45:07] But what if we do this?
[03:45:10] What if we say, home equals ls colon, and we put that inside of quote so that it gets
[03:45:21] passed along into our shell?
[03:45:23] Okay, it's not just ending.
[03:45:31] Hmm, okay, what did it do?
[03:45:35] connected to over the wire connection was closed so it definitely ran and it did something
[03:45:48] that was not like what we expected
[03:45:52] yeah all right so let's let's try something else this is what it's supposed to do
[03:46:05] it's supposed to dump bandit 26, which it did.
[03:46:09] So we've still got to figure out a way
[03:46:14] to get in there somehow.
[03:46:17] And I think we need to pass the environment variable
[03:46:27] that's going to expand home.
[03:46:28] I know it has something to do with home.
[03:46:33] So yeah, what if we changed home to be, well, it would be, I'm starting to wonder if there's
[03:46:44] something that they have that's more obvious here.
[03:46:46] So just changing the home environment variable should be enough to get it to print out something
[03:46:53] elsewhere. So like if we do, where are we going? I want to make sure I don't overdo this.
[03:47:15] Okay, so here's the program.
[03:47:16] The term Linux is interesting here, right?
[03:47:24] Let's change the terminal.
[03:47:44] I'm wondering, there's two ways to do this.
[03:47:45] If we do the interactive one,
[03:47:47] if we actually run a command over there,
[03:47:48] if we try to run a command over there,
[03:47:50] it won't work because it's passing it to this program.
[03:47:52] So this program would have to take an option.
[03:47:55] And I'm not sure that...
[03:48:01] We have to remember that this program gets executed
[03:48:09] without passing any arguments,
[03:48:10] but it does take on the environment.
[03:48:14] And I know that the program more allows things to be done.
[03:48:19] Let's actually look at the program more and see how we can get a subshell.
[03:48:25] Let's see.
[03:48:37] Let's look at man more.
[03:48:40] so more the program more actually allows you to execute a subshell oh here we go so the program
[03:48:47] more if you can send it the exclamation point it will run the command
[03:48:54] so how can we get more to stick around since that's the program that gets run
[03:49:10] uh, enough to run a shell. Ooh, look at this. Um,
[03:49:21] the more command respects more. Okay. So more, the more program looks at environment variables,
[03:49:30] the terminal type used by more to get the terminal characteristics of the screen.
[03:49:40] Shell, the current shell in use, normally set by the shell at login time.
[03:49:44] The editor, the user prefers editor.
[03:49:48] So this variable may be set in favor.
[03:49:53] Okay, so we already know that term is being set to Linux.
[03:50:06] And I don't think we can change that.
[03:50:10] Let's do vt100 and see what happens.
[03:50:13] Actually, let's do this.
[03:50:20] Let's say, how do I pass environment variables to SSH?
[03:50:23] How to pass in vars to SSH.
[03:50:28] So SSH, even though it says it's secure,
[03:50:33] it will pass the environment variables from the sender
[03:50:36] to the program running on the remote system,
[03:50:39] which is super, super insecure.
[03:50:41] That's why I had to write SafeShell for us at work.
[03:50:45] This is it doesn't pass your environment by default,
[03:50:58] so you have a few options.
[03:50:59] Yes, it does.
[03:51:00] I guarantee it does.
[03:51:03] SSH foo equals bar my command local variable but it breaks if the value has spaces.
[03:51:12] SSH kind of config line a send env bar host server bash SSH dash o send env my bar to
[03:51:24] the host needs the server to agree I'm pretty sure the server agrees with this because the
[03:51:33] the default. Then run
[03:51:36] sudo system reload ssh.
[03:51:37] Set
[03:51:39] env.
[03:51:40] Set env foo equals bar. Sets the value from the client
[03:51:44] side and the server still has to allow the
[03:51:46] name accept env, which it
[03:51:48] does, which is bad.
[03:51:49] Pipe it over studen.
[03:51:50] I mean, you can't do any
[03:52:00] of this because the shell
[03:52:02] that it's going to use is
[03:52:03] is going to be
[03:52:05] whatever the login shell is.
[03:52:08] So that won't work because it says shell script
[03:52:11] that's very non-permissive.
[03:52:12] On this server, which needs to be
[03:52:16] permit user environment, notes, secrets.
[03:52:17] Okay, so
[03:52:21] it says the environment over from the client side.
[03:52:25] So I think this is it.
[03:52:26] Send
[03:52:28] env myvar host.
[03:52:33] yeah
[03:52:37] so
[03:52:44] I don't know if the terminal is going to be done
[03:52:53] yeah
[03:52:57] let's do that
[03:53:03] um, dash o, v, um, um, uh, term, what was, vt100.
[03:53:33] I don't remember how to pass environment variables.
[03:53:51] I know you can though.
[03:54:03] I thought it did it by default.
[03:54:22] Yeah.
[03:54:33] and it definitely has something to do with more because more has a subshell more allows you to
[03:54:42] get a subshell so we need to get it to run more and stick around because if we can get it to
[03:54:49] connect with more um and to stay connected and show us that stuff we can break out and
[03:54:59] and do stuff.
[03:55:01] Because more allows a subshell.
[03:55:12] And I'm pretty sure it's the home environment variable
[03:55:17] that we want to use to do the owning.
[03:55:18] So if we do home equals,
[03:55:23] instead if we have it be that,
[03:55:27] if we have it be
[03:55:28] I think it's actually shell
[03:55:34] nope not quite
[03:55:44] I don't think it gets to it fast enough
[03:55:57] We need to figure out how to change the environment variables of that.
[03:56:22] I'm pretty sure it's because of this expansion, but I don't remember.
[03:56:26] This is expanding to whatever home is, so we can export what home is, we can change it
[03:56:34] before it gets there, and then that could run more against something else.
[03:56:51] I wonder if we could do, if we could change the home to be dev null and
[03:56:55] have more hang up, like trying to display dev null.
[03:56:58] And then if more, if we get more to stay on, we can sub shell out.
[03:57:02] I don't think it's picking up my environment variable.
[03:57:21] all right we definitely need to put something in the term variable
[03:57:33] i just don't know what
[03:57:51] hmm
[03:58:07] oh i didn't export it
[03:58:21] No, I don't need it for that.
[03:58:24] Missing or unsuitable terminal bin bash.
[03:58:48] So it's definitely changing it.
[03:58:51] We could change the path, possibly.
[03:59:18] I still feel like it's taking over the home environment variable
[03:59:23] because the home environment variable is getting executed.
[03:59:26] It's definitely changing it though.
[03:59:39] That's what I wanted to see if it was that simple.
[03:59:41] Home bin bash.
[03:59:48] missing or unsuitable terminal
[03:59:58] wait
[03:59:59] oh so that error is coming from me
[04:00:18] So that's not coming.
[04:00:24] That's coming for me.
[04:00:25] Yeah.
[04:00:30] This is a tough one.
[04:00:37] You guys might have to fast forward on this one on me.
[04:00:40] It has something to do with the shell expansion.
[04:00:42] I just have to figure out how to get the shell in there.
[04:00:48] I thought that error message was coming from here.
[04:00:55] It's not.
[04:00:55] So.
[04:00:57] It's something with more.
[04:01:18] i can't possibly be this easy
[04:01:26] i can't wait
[04:01:45] We need to pass the home environment variable to SSH.
[04:01:50] How do I pass home env to SSH?
[04:01:57] Local home equals printf my command.
[04:02:14] sshhost home equals my command
[04:02:16] won't work well it needs to accept env
[04:02:23] i can't double close expanding your local variable before it sends oh
[04:02:32] this is a host else no
[04:02:44] Yeah, these are not it.
[04:03:14] No, it's like, I need to figure out how to pass it to SSAs.
[04:03:44] I wonder if we could set
[04:03:51] argv
[04:03:52] this is weird
[04:03:58] why is it taking so long
[04:03:59] wait is it
[04:04:04] hung up in more
[04:04:05] oh that's not
[04:04:13] that's interesting
[04:04:14] that can't be
[04:04:28] that can't be right
[04:04:29] that can't be that easy
[04:04:43] It's definitely hung up.
[04:04:45] I don't think that's from a delay of any kind.
[04:04:48] It's the Tilted Expansion.
[04:05:13] I mean
[04:05:23] I shouldn't
[04:05:43] I thought that
[04:05:57] executing command
[04:06:03] I don't think
[04:06:07] I don't think you can
[04:06:12] bypass the login shell
[04:06:16] with the command you want to run.
[04:06:22] I thought it always used the shell.
[04:06:42] I thought the command always got passed to the show, yeah.
[04:07:12] It doesn't make any sense that it wouldn't do it
[04:07:18] and then just die instantly.
[04:07:19] Oh, my God.
[04:07:36] I just figured it out.
[04:07:37] Oh, my God.
[04:07:40] Oh, my God.
[04:07:42] I just figured it out.
[04:07:43] I just figured it out.
[04:07:45] Oh, my God.
[04:07:46] Oh, my God.
[04:07:46] Oh, my God.
[04:07:47] Oh, my God.
[04:07:47] Oh, my God.
[04:07:47] I can't believe it's this.
[04:07:49] I can't believe it's this.
[04:07:51] Okay.
[04:07:53] So, guys, watch this.
[04:07:56] This is very hard to figure out.
[04:07:59] So, if I do more on readme.md, you see how it ends?
[04:08:05] It's a pager, right?
[04:08:10] i cannot believe i did not figure this out all right so you see how it it stops running the more
[04:08:19] program stops running because it executes it finishes up all the lines well let me let me
[04:08:25] like make it fewer lines let's do the same exact program again
[04:08:29] you see how it kept the program running and didn't go out of the program it didn't finish
[04:08:39] What was different?
[04:08:40] That's why they told us about the term.
[04:08:45] That's why it says term equals Linux.
[04:08:47] Because that's a hint.
[04:08:50] So the more program continues to run
[04:08:55] if the terminal is too small.
[04:09:01] That means I can't, if this works,
[04:09:09] I'm gonna it's gonna be crazy I'm pretty sure this is it though this means the
[04:09:13] only thing we have to do is log in with a terminal that's got a width a height
[04:09:21] that's less than the number of characters from the regular bandit so we
[04:09:27] don't have to do anything with the shell I did it entirely wrong all right so
[04:09:31] look at that look at all the stuff that it that it spit out okay so this how
[04:09:37] many lines is that one two three four five six seven so that means if we have
[04:09:43] to make the terminals smaller than that so that more has to keep running oh my
[04:09:48] god that's got to be it so we're gonna make a really really teeny tiny terminal
[04:09:54] and I'm gonna show you we're gonna look at the what is the stats list of pace
[04:10:02] buffers. Where's
[04:10:04] the one that shows you the width and height?
[04:10:06] What's the one that shows you
[04:10:23] identity?
[04:10:28] Pain numbers. There it is.
[04:10:32] Q. All right. So, yeah. So, if we do this, if we do this, Q. Wait.
[04:10:39] That doesn't show me anything. I can't see it. It's too small. All right. So, we need a pane.
[04:10:47] We need a terminal or a pane that's less than eight. So, we should be able to just do the same
[04:10:52] command. I can't believe. Yep. That's it. That is definitely it. So again, let me just
[04:11:09] show you why this works. I forgot how hard this one was. But if you look at, let's go
[04:11:20] back to 25. God, I have to do the cat again. God damn it. Cat user bin show text. All right.
[04:11:44] this is the problem the more program is executing and it's finishing and this entire exit zero
[04:11:53] is dependent on the more program x finishing after it shows that amount of text the problem is that
[04:12:02] the more program doesn't stop executing if it can't display all the lines of the file because
[04:12:10] because it's a pager. And the more program also has the ability to start a subshell,
[04:12:20] which you would know by reading about it. So you would say subshell. It's a, okay,
[04:12:28] execute man in a subshell exclamation point, right? Now, why would you need a subshell and
[04:12:34] the more pager? I don't know. In fact, I want to check and make sure less doesn't have this.
[04:12:40] i have almost positive it doesn't thank god okay you never ever ever want to use the actual program
[04:12:51] more oh you can do it invokes invokes the shell to run the shell command i guess it does still
[04:12:58] why aren't people putting this stuff in our pager programs this stuff is so insecure
[04:13:05] this shows it right here because we're going to connect
[04:13:10] all right so it's going to try to show the thing and it's going to hang up on more it's going to
[04:13:18] show more okay and it says 66 okay but now 66 i'm going to say uh exclamation point and then i'm
[04:13:29] going to say bin bash dash i for interactive. Actually, I don't need to do that. I can just
[04:13:40] do cat. Cat Etsy bandit pass bandit 26. Why is it still doing it? Something's not right.
[04:14:10] there's something
[04:14:12] that's definitely it though
[04:14:14] I'm telling you guys
[04:14:15] there's something going on there
[04:14:17] yeah
[04:14:23] I wonder if it's columns
[04:14:40] It's definitely a make the show smaller thing.
[04:15:10] i know that i i know that that's the answer i just we there's still we're still missing some
[04:15:14] stuff here um yeah i don't know that my pain is doing it very well enough
[04:15:40] Okay, so it still did it.
[04:15:42] Not enough.
[04:15:47] God damn it, Rob.
[04:15:56] Still not enough.
[04:16:10] all right so
[04:16:19] yeah
[04:16:22] hey how you guys doing thank you for the raid we are just about to finish this one
[04:16:33] this hack hope you guys had fun on your streams too
[04:16:36] um we know that it is
[04:16:44] it's an interactive shell
[04:16:47] so we need a subshell here thank you thank you thank you for joining
[04:16:55] um we are recording a video for youtube doing the over the wire series we're on level 26
[04:17:03] where we have to deal with the more program in a very insecure shell that was called show text that
[04:17:11] was written so yeah let's let's see the man more sub shell okay so start the current line editor
[04:17:29] okay so we do have this it says okay so there's the execute there's the exclamation point command
[04:17:37] or colon exclamation point command execute the command in a subshell
[04:17:42] um now that will execute the command but i don't think it puts it where it needs to be
[04:17:51] and I don't think it shows you the output
[04:17:54] so
[04:17:56] I think we need to compose a command there
[04:18:01] that's going to copy that file
[04:18:03] to some place that we can use it
[04:18:07] I think we could probably break out
[04:18:14] an interactive shell
[04:18:16] possibly as well
[04:18:21] um that's why i did bin bash uh dash l which should create an interactive shell
[04:18:27] so how to create interactive shell from more
[04:18:37] Oh, it's not going to tell us.
[04:18:48] Sonnet doesn't want to show me,
[04:18:51] so I'm going to have to search the internet.
[04:18:53] Simple Shells, a Flurry TTY.
[04:18:56] How do you run an activity by the Shell?
[04:19:02] Simple Shell scripts to fully interactive.
[04:19:07] Card rails, yeah.
[04:19:08] Break out of more with interactive shell.
[04:19:19] I mean, you could probably search the answer for this
[04:19:22] on the internet in two seconds,
[04:19:23] but I kind of want to go through it the hard way.
[04:19:35] Security of more pager.
[04:20:04] No pause, logical, clean, print lines.
[04:20:07] You know what we could do?
[04:20:16] We could have it run our program.
[04:20:17] That's kind of a hard way to do this,
[04:20:20] but we could write a program
[04:20:25] and have it run it.
[04:20:34] It can only be one program, though.
[04:20:39] So we have to have it be able to run one program.
[04:20:45] I don't think you can get an interactive shell.
[04:20:48] I think I tried that already.
[04:20:49] So, exclamation point.
[04:20:54] Now, we could write our...
[04:21:00] I wonder if we could do a for loop.
[04:21:04] we could write our own repl and write a wall through loop.
[04:21:09] We could write a program that does that and then run that program.
[04:21:11] That's the reverse shell attack.
[04:21:12] So,
[04:21:13] um,
[04:21:15] I just don't,
[04:21:17] I don't know if we need to do that much work because it will just run one
[04:21:22] program.
[04:21:22] I think we can just have it do that.
[04:21:26] The problem is,
[04:21:26] is that that program is,
[04:21:29] has got to produce an artifact
[04:21:34] that I can read.
[04:21:35] And anything that could do that
[04:21:43] has to change the permissions of the thing.
[04:21:44] It's going to need more than one line.
[04:21:45] The best thing here would be to break out
[04:21:48] and to get a subshell.
[04:21:49] Were there any hints on it?
[04:21:59] Note, if your wizard typically use PowerShell to association about a PowerShell as a known
[04:22:05] to cause issues with intended solution, you should use command prompt instead.
[04:22:09] And that's because of the thing.
[04:22:20] Let's actually see.
[04:22:22] I don't think it says cat is one of the things.
[04:22:29] I don't think you can have bin bash be the thing.
[04:22:38] So as soon as we're done with the whole thing, we're done.
[04:22:52] It's not going to show us anything else.
[04:22:59] uh no i don't want to hit id it's not letting me see the output of those commands
[04:23:11] um
[04:23:14] now i know that i can just have it run a program that writes
[04:23:23] to do that but i that feels like a lot more than i need to do
[04:23:29] i can have it run any program right so so what i'm getting at is i can do this i can go here
[04:23:37] and i can make a program so i don't want to do this but i'm going to have to do it
[04:23:44] this is probably this is a long way but i'm going to do it anyway make directory uh dash d to make
[04:23:51] term temp trump cd integer and then uh touch show shmod plus x show
[04:24:07] l-ld.xmod plus wx dot.
[04:24:24] Okay, then we can do.
[04:24:33] XIO, finishage, cat, let's see, copy, Etsy bandit, pass to bandit 26,
[04:24:58] X2 echo editor bash-- did I not export it?
[04:25:28] So, let's see.
[04:25:58] Okay.
[04:26:00] All right.
[04:26:07] Let's hope we still have our terminal up.
[04:26:09] Darn it.
[04:26:13] I think we got killed already.
[04:26:15] Okay.
[04:26:20] Okay, now.
[04:26:27] Yeah, let's go here.
[04:26:28] So, let's go look in here.
[04:26:34] It doesn't seem like it ran it.
[04:26:39] That is 26, reading permission.
[04:26:57] bandit 26
[04:27:01] let's see bandit pass
[04:27:19] bandit 26 to temp
[04:27:22] blah blah blah bandit 26
[04:27:24] it might be on a different system
[04:27:26] that's kind of a problem
[04:27:56] It runs it and then it goes away.
[04:28:26] Why cannot I see a bit of sub shell commands and more?
[04:28:37] I think it's probably because the terminal sucks.
[04:28:54] The more repaints the screen, the command output can flash by and get overridden.
[04:28:59] Some versions will wait for a keyfresh before we're drawing.
[04:29:04] So, the Linux terminal is probably the problem.
[04:29:10] Save the output to the command.
[04:29:22] Output goes to stud error elsewhere.
[04:29:25] Command that writes to a different stream.
[04:29:27] May not appear to expect.
[04:29:30] I think it broke my TTY.
[04:29:35] So I think if I dump it to the TTY directly,
[04:29:40] I think that might be the answer.
[04:29:43] Let me tell you what I'm talking about.
[04:29:45] So if I echo something,
[04:29:48] this is not beginner stuff, though.
[04:29:52] Um, and I, and I, uh, write that to dev, stud out.
[04:30:09] So let's do this.
[04:30:15] Let's do cat echo block to dev stud out.
[04:30:30] Damn it.
[04:30:39] I don't think the terminal is correct here,
[04:30:50] but I don't think the terminal gets inherited from the SSH.
[04:30:57] Is Linux a valid terminal?
[04:31:01] I think we have to fix the terminal.
[04:31:03] I'm wondering if the terminal environment variable persists
[04:31:06] across the SSH and that's the only environment variable that
[04:31:08] does. I think it is. I think the term environment variable is the only one that
[04:31:14] persists. So yes, Linux is valid term for term. It's a term info entry for the Linux
[04:31:28] terminal console
[04:31:29] how to see
[04:31:44] no it's
[04:31:47] I don't know
[04:31:51] that's definitely the problem
[04:31:53] the problem is the terminal environment variable
[04:31:58] What I don't understand is this.
[04:32:05] So if I do, let's find a big one.
[04:32:12] And so, 4i in 0 to 2200, echo, hello, i done, and write all that to who, well.
[04:32:42] all right so then we do more temp long all right so you see this here type more
[04:32:52] yeah we don't want that we want the actual more so we're going to pipe slash instead
[04:33:00] why is my terminal all screwed up okay here we go so we're going to do
[04:33:05] actionable more slash more.
[04:33:07] All right, so here's more.
[04:33:09] Okay, so now we can mess with it.
[04:33:11] So, next thing I'm going to point, ls.
[04:33:14] See, that's working.
[04:33:16] That means there's something wrong with my terminal.
[04:33:21] Oh.
[04:33:35] there's something wrong going on here
[04:33:47] i i must have
[04:33:58] um, too few, um, that's going to end here. Watch.
[04:34:28] The other important thing is that it is shelling out to the program that is the shell for more.
[04:34:46] and in this case oh my god okay so is it can is still trying to run the shell
[04:34:58] program so I have to change the shell of our variable uh-huh so okay that's the
[04:35:06] problem, equals bin, bin bash, um, that's gotta be something to change with the shell environment
[04:35:28] variable uh-huh colon n go to the nth file oh go to the kth previous file oh shit we can just
[04:35:42] open up a different file we don't even have to run a separate subshell okay i thought it might
[04:35:49] be something like this.
[04:35:50] Display the next lines of text.
[04:36:00] Exit from more?
[04:36:03] What the fuck?
[04:36:04] It can't be that easy.
[04:36:09] It cannot be that easy.
[04:36:19] Okay, so...
[04:36:49] this way the current line execute command shell sorry all right so honestly i just have to have
[04:37:03] it open a new file display the current file and line number repeat previous command
[04:37:10] space display the next thing
[04:37:22] most convinced option
[04:37:26] preceded by integer arguments
[04:37:27] k defaults to the brackets
[04:37:29] exit for more
[04:37:40] yes it's taking me way too long execute command in a subshell my subshell commands are working
[04:37:52] in i i don't understand this for some reason my terminal is not showing me
[04:37:58] the output but when i do more here it does
[04:38:03] so i don't there's something going on with my terminal i have a feeling because if i do
[04:38:13] if i do exclamation point ls it prints out the ls oops it prints it it does it
[04:38:22] but when I do it up here it doesn't
[04:38:26] it reruns it
[04:38:32] and I think that's
[04:38:34] oh I know why it is
[04:38:38] because
[04:38:41] it's running it in a subshell
[04:38:46] based on what the shell is
[04:38:47] and the shell is that shell
[04:38:51] the show text shell
[04:38:52] so we need to have it take over the shell
[04:38:56] that's what I was trying to do with the shell stuff
[04:38:58] but I don't feel like that's working
[04:39:01] oh
[04:39:22] You
[04:39:24] The shell always executes something new though
[04:39:46] What if I did
[04:39:52] Thank you.
[04:40:22] I think there's something wrong with my terminal.
[04:40:44] I know.
[04:40:48] Let's break this one.
[04:40:49] Let's break it.
[04:40:50] Let's break it.
[04:40:52] Did it close my connection?
[04:41:06] I hope not.
[04:41:07] I think it did already, though.
[04:41:22] I think this was on the right path, but it's not going to execute it because there's no
[04:41:34] shell executing it.
[04:41:36] I think you still have to do a home directory injection.
[04:41:48] So let's simulate this.
[04:41:51] If we go over here and we do, and then we shut the shell for this thing to that.
[04:42:18] Wait, what?
[04:42:26] No, it shouldn't be running it.
[04:42:48] Thank you.
[04:43:18] Thank you.
[04:43:48] Thank you.
[04:44:18] Thank you.
[04:44:48] Start up an editor on the current line.
[04:45:12] Oh, shit.
[04:45:13] Are you kidding me?
[04:45:18] The editor is taken from the environment variable visual if defined, or editor if visual is not defined.
[04:45:22] Oh my god, I can't believe that. I missed that.
[04:45:25] That's definitely it.
[04:45:27] Okay, so...
[04:45:29] Yeah.
[04:45:33] User bin VI.
[04:45:47] here we go we have an interactive shell now this is relatively easy after this yeah god damn it okay
[04:45:54] uh cat um i can't believe it took me that long
[04:46:02] uh
[04:46:06] and then did 27
[04:46:17] Oh, wait, I have to do something, it has been at 27.
[04:46:24] and ls text.txt.
[04:46:37] OK, so we need to do bin bash
[04:46:46] pattern not found
[04:46:55] I think I need to set my shell here
[04:47:02] I mean I could probably break out a full blown interactive shell
[04:47:07] with bin bash but I don't I gotta figure out what to do now
[04:47:10] I mean I can run anything you know
[04:47:16] I just have to figure out
[04:47:18] how to get the environment variables
[04:47:19] the way I want them.
[04:47:21] Not an editor recommend.
[04:47:30] Oh, what am I doing?
[04:47:31] Derp!
[04:47:33] Exclamation point, of course.
[04:47:36] Bin-dash-l.
[04:47:46] Press enter the type of command.
[04:47:47] Okay, that did it.
[04:47:53] I think I can do...
[04:47:57] All right, let's do this.
[04:48:02] Is there any read-only file?
[04:48:06] That's fine, I don't care.
[04:48:08] Wait, what?
[04:48:12] Edit.
[04:48:16] Yeah.
[04:48:16] Let's pass it to the current shell.
[04:48:46] "Cannot read file temp.voa1."
[04:48:53] Interesting.
[04:49:16] It's not able to read the temporary file.
[04:49:21] So, yeah, we're definitely into a running editor.
[04:49:36] We need to break out of the editor, and we need to give it a proper shell.
[04:49:40] We need to give it the command.
[04:49:46] And I don't think I can even see my other command.
[04:49:49] The editor is taking it from the environment variable visual.
[04:50:01] So the problem is, is the visual or editor stuff,
[04:50:05] those environment variables can't be passed when you log in.
[04:50:11] I don't think you can change environment variables.
[04:50:13] If they could, it would open up the file in one of those things.
[04:50:21] But you could also just break out of VI.
[04:50:40] Okay, so.
[04:50:41] Wait, what?
[04:50:46] No way.
[04:50:49] Oh my god, you can change the ice shell.
[04:50:57] Okay, now we're clicking with gas.
[04:51:10] no thing written bandit
[04:51:18] bandit 27 do
[04:51:21] okay so
[04:51:22] that's the password we need to get
[04:51:26] so
[04:51:29] now we just need to run it
[04:51:31] so
[04:51:35] well you can do it right here actually I can do my
[04:51:37] I can do my bang bang which I love to do
[04:51:39] uh bandit 27 dash do
[04:51:48] uh cat etsy password no etsy bandit pass bandit 26 no seven
[04:52:09] and we're just going to run that run that with bash with the shell
[04:52:13] there it is we got it guys there's the password all right so that took way longer
[04:52:26] than it should have but it was fun that was really really challenging and fun
[04:52:32] i feel like that was like a monumentally huge jump in difficulty uh i just feel like that was
[04:52:43] such a huge huge ass jump in difficulty if we went from like going through basic things to like
[04:52:49] an actual exploit you know this is the other stuff is just like learning how to
[04:52:57] take basic advantage of things.
[04:52:59] Alright, so
[04:53:00] yeah.
[04:53:03] 2726
[04:53:08] uses the key.
[04:53:09] Oh, that's
[04:53:15] the 27 password.
[04:53:16] Oh, shit.
[04:53:19] That means I skipped the other one already.
[04:53:21] Crap, I hope I didn't disconnect.
[04:53:27] Um, um, ls-l, bang bang bash, bandit text dot do.
[04:53:47] Hey, SM, how you doing?
[04:53:50] Uh, we're, we're struggling here with some stuff.
[04:53:56] So, wait, that's, oh, well, I know what to do.
[04:54:04] I don't know why I didn't do it already.
[04:54:05] We'll just do this.
[04:54:11] Bang, bang, bash, boom.
[04:54:16] Permission denied, oh, 27.
[04:54:20] Change it to 26.
[04:54:22] Read only is set as an option.
[04:54:26] That's fine.
[04:54:26] Bang, bang, bash.
[04:54:28] Okay, I got two passwords on that.
[04:54:32] I got the 26 and the 27.
[04:54:38] I think I probably did the next level on accident.
[04:54:43] So, uh-huh.
[04:54:56] we don't need this anymore yep sorry buddy like 17 you just needed the key for
[04:55:10] 326.
[04:55:10] Oh, right, right, right.
[04:55:14] Yeah.
[04:55:20] Anyway, so
[04:55:27] I want to see how hard
[04:55:30] 7 is.
[04:55:31] Oh, who knows?
[04:55:36] Maybe we'll finish this whole thing today.
[04:55:40] that's how many is there 30 been at 25 logging demand is 26 for 25 should be
[04:55:46] easy uh we got that so 27 uh good job getting a shell now hurry and grab the
[04:55:58] password for bandit 27 we did that okay so yay we got that one too I had a
[04:56:07] feeling 27 28 no wait 20 come on rob uh there's a git repository at blah
[04:56:17] email is protected the password is user bandit is the same
[04:56:25] for user bandit 27 dash git is the same for bandit 27 but they want us to use git for this now
[04:56:33] hey christy how you doing they want us to uh to use git for everything
[04:56:38] mm-hmm um i need to take a break what time is it i've been how long have i gone
[04:56:47] we've been going for a long time that that that last one was tough that one was pretty damn tough um
[04:56:58] but i hope everybody understands that the main takeaway from the last one bandit 27
[04:57:06] is how to get a shell from a program that's not designed to be used to give you a shell
[04:57:14] whether it is a pager so the way we beat that is we change the expected behavior of the pager
[04:57:27] which is to just exit and then go away to keep running by shortening the terminal so that the
[04:57:34] program kept running and that's an unintended use that's the definition of hacking is using something
[04:57:40] the way the creators didn't intend it to be used even though that's more about the creator of that
[04:57:46] show text not knowing that like basic things like a pager that's short will automatically keep running
[04:57:54] and by doing that then you know then figuring out that the pager has a way to open up an editor on
[04:58:02] the same file or to run a subshell now the subshell would have done it the subshell tripped me up
[04:58:10] because because the subshell itself was also the show text shell which wasn't properly printing
[04:58:17] things out and i was trying to figure out how to inject that in by changing the shell environment
[04:58:21] variable and so that when a shell would actually do that and that all failed the pager didn't have
[04:58:26] the ability to do that but the pager didn't have the ability to open up a very powerful editor and
[04:58:31] i think the hint there that gives that away is the use of vi in the list of stuff to do under 27
[04:58:38] when you say that it tells you about using vi you're like this is a more pager why would i need
[04:58:44] to know vi here so if you look up vi and say oh that's an editor and that editor goes with
[04:58:50] this and if you do the v it opens it up in the editor and the default editor is vi
[04:58:54] and then you do the research on the vi editor and the vi editor has a full-blown interactive shell
[04:58:59] that you can change and you can change the shell of the editor itself to be whatever you want
[04:59:06] and by default it was show text but we were able to change it so that when vi ran any of the the
[04:59:12] shell commands which are exclamation point which are colon exclamation point that invokes
[04:59:18] a sub shell using the shell set in the vim now you have the ability to run any command in vim
[04:59:28] as and send it to the shell in this case bin bash and so i sent the command that i was writing out
[04:59:36] to the shell command bash which would then evaluate it and replace that line with its output
[04:59:42] using a filter, which is my favorite thing to do in Vim.
[04:59:45] There are any number of ways to do that
[04:59:49] once you get into VI differently.
[04:59:51] You could have made each one of those commands
[04:59:53] just be cat or whatever,
[04:59:55] and it would have just done the same thing.
[04:59:56] And you would have been able to read it
[04:59:58] and copy and paste it.
[04:59:59] I did it in my favorite way,
[05:00:01] which is to write code inside of the text file
[05:00:06] and then run that code in place
[05:00:08] and replace that code with its output.
[05:00:11] That's a very, very amazing thing you can do with Vim that I've been doing my whole career.
[05:00:17] I really, really love it.
[05:00:18] So you can literally write code inside your code to make more code.
[05:00:22] And I call it a magic wand or the filter, but you definitely want to learn how to do that.
[05:00:31] We're going to dig that all apart when we do a full-blown Vim tutorial after we get through with Bandit.
[05:00:40] Uh, I thought that this last, um, session was going to force us to learn about Vim.
[05:00:46] Um, but it appears it did not, uh, other than how to get a subshell in Vim.
[05:00:54] I imagine a lot of beginners, I really don't like the wall of learning necessary for that
[05:01:01] last level because you're going along doing some nice, uh, pretty easy stuff.
[05:01:06] And all of a sudden, you have to learn about paging behavior.
[05:01:11] You have to learn about what a subshell even is.
[05:01:15] A subshell is a process that's running as a child under the current process.
[05:01:20] And we covered processes in the videos before.
[05:01:22] Thank God they were never really called on to understand them.
[05:01:25] We just explained them while explaining how jobs work because jobs are a form of a process.
[05:01:30] And so, you know, what's a subshell and what's a shell?
[05:01:33] We talked about all of that.
[05:01:34] Thank God, there's no way you would have ever gotten that if we hadn't talked about it.
[05:01:36] And then the fact that a pager has the ability to run a subshell
[05:01:41] and to open up an editor on the file that it's trying to show you,
[05:01:45] and then that the editor itself, VI in this case,
[05:01:49] also has all of these really cool subshell things so you can break out and get a shell.
[05:01:53] I am very sure that 99% of the beginners that are doing Bandit
[05:02:03] did not get through that level without asking, how do I solve this?
[05:02:09] And if that is you, do not feel bad.
[05:02:15] There are at least three different, really, really esoteric jumps
[05:02:23] that require advanced knowledge.
[05:02:26] I consider understanding invoking subshells from existing applications
[05:02:32] to be pretty advanced not to mention just using vi at all is not beginner it's intermediate
[05:02:40] and i this actually reminds me of one of my big complaints about over the wire the first time i
[05:02:48] did it which i had totally forgotten about i i had forgotten that it was this kind of curve it was
[05:02:53] this nice happy curve and then right i had forgotten about that and i and after going through
[05:03:00] this i i completely remember my initial critique of over the wire and i made videos about it long
[05:03:05] time ago about how steep the learning curve suddenly gets all of a sudden with no incremental
[05:03:12] learning there i mean you know we they had us learning uh tmux and and screen the time before
[05:03:18] that and that was a huge just learning tmux and screen and how to use them that's that's like a
[05:03:23] weekend or more to learn that all by itself and then they had you doing a shell script which is
[05:03:28] another week or more learning. You wrote your first shell script. Okay, awesome. And then they
[05:03:32] got to using advanced Vim editor commands and everything. So this is the kind of stuff over
[05:03:36] the last two or three sessions that we've done that normally I would spend three months going
[05:03:43] over with you for 90 minutes a week. So if you feel like this has been really, really dense,
[05:03:49] that's normal. And I'm going to go ahead and wrap up for today because I was almost completely
[05:03:57] stumped on this one and and i imagine some of these easier these you know using and learning
[05:04:02] how to use git um it's important that you understand the basics of this but don't feel
[05:04:07] bad if you had to look it up again the purpose of this is to introduce you to these concepts and to
[05:04:12] introduce these technologies so that you know to deep dive into them later uh so that you don't get
[05:04:18] you know broken down by it yeah so i just i just want everybody to know that uh that that's the
[05:04:31] case um this is this also reminds me of why i did the beginner boost the way i did without having
[05:04:39] this gaming kind of idea of hacking you know and just teaching you the boring stuff as writing
[05:04:45] scripts and stuff because even though it's not as fun um as you know breaking in it uh it's much
[05:04:53] easier to do it's a lot much less of an of a learning curve and also for the record try hack
[05:04:59] me and hack the box both introduce linux in a much simpler way than this they don't they would
[05:05:06] never throw this at you this way they teach you in fact it's kind of bad because try hack me's got
[05:05:11] some really at least when i looked at it it's got some pretty glaring errors in it when it talks
[05:05:16] about the use of linux and its origins and some of the commands i i was kind of embarrassed for
[05:05:21] them at how rudimentary it was it was really bad and i went through it i went through the whole
[05:05:27] thing i was like this is completely wrong and i i stopped like noting all the things that were
[05:05:31] wrong in it i was like um and yes you know this does motivate me to make my own uh you know
[05:05:40] introductory banded sort of interactive break into the next thing sort of puzzle room you know
[05:05:48] uh things i i do think this is the funnest way to do stuff but it is challenging there's no doubt
[05:05:56] this is really challenging so i'm i'm a little bit spent i'm gonna go i know this has been really
[05:06:00] long for this video if you made it to the end i imagine you fast forwarded for a lot of it
[05:06:05] If you did and you stuck around to the very end, thank you for watching and we'll proceed
[05:06:11] with these and we'll go ahead and finish up Bandit and then I promise we'll take a break
[05:06:16] and we'll go back and we'll review everything that we did in Bandit without the individual
[05:06:22] challenges.
[05:06:23] We're going to go back and we're going to examine all of the concepts that were introduced
[05:06:28] abandoned shell scripting get usage secure shell permissions interactive linux bash scripting
[05:06:38] and even some python some go and some c code so stay tuned and uh we'll talk to you later
