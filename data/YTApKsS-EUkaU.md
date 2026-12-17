# 🚀 Learning to Hack from Zero: find, grep, base64, xxd, tar and the Unix Pipeline

Rob runs a hacking-fundamentals stream that opens with the Shenzhen IO assembly puzzle game, Mahjong-style solitaire and a schedule change for future streams. The main part works through OverTheWire Bandit levels 5 to 14 the long way, covering find with -exec and -size, grep, file descriptors and /proc, Unix pipelines, Vim filters, Perl one-liners and bash parameter expansion. Side topics include ASCII, number bases, base64, sshpass, sort and uniq, tr for ROT13, xxd and nested gzip/bzip2/tar decompression.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Intro: hacking basics before breaking in
1:27 Shenzhen IO and learning assembly
7:00 Mahjong solitaire rules
11:30 Why this matters and C book plans
11:55 Stream schedule and length changes
14:15 Finishing the solitaire game
15:40 Bandit level 5: reconnecting and find
19:40 find -exec and file types
25:00 stdout, /dev/stdout and /proc file descriptors
30:30 Stderr, pipes and messing with terminals
38:45 /tmp, tmpfs and mounts
40:40 Filtering file output with grep -v
1:04:20 Vim filtering and ASCII table
1:12:30 Number bases: decimal, octal, hex
1:22:30 Hex colors and why 255
1:28:00 Perl one-liners and bash read loops
1:38:40 Realizing the level was off by one
1:40:30 Level 6: find by size in bytes
1:46:40 Kibibytes, buffer overflows and ls output
1:56:40 sshpass and an AI-written installer
2:18:20 Level 7 and redirecting errors to /dev/null
2:33:20 Tool tour: sort, uniq, strings, base64, tar, xxd
2:56:40 Level 8 and bash parameter expansion
3:11:40 Levels 9 to 12: uniq, strings, base64, ROT13
3:36:40 Level 13: nested compression and hexdump
3:52:30 Level 14 preview and wrap-up

`#overthewire #bandit #linux #hacking #cybersecurity #commandline #bash #unix #vim #learntohack #shenzhenio`

## Category

Science & Technology

## Transcription

[00:00:00] Hello, everybody. We are on day two-ish of hacking. I promise you we're going to do hack
[00:00:08] the box later. Not hack the box. I misspoke. We're going to do over the wire. You can watch
[00:00:15] people doing hack the box on other channels, and there's many, many great streamers who are doing
[00:00:19] actual hacking. This is just a reminder at the beginning of the video. I use hacking to draw you
[00:00:24] in like i did for eight years at my company it's mostly about teaching you the core skills that are
[00:00:31] required of a hacker and i'm not the only one who thinks you got to learn these things first
[00:00:35] hack the box sends you through a linux fundamentals challenge uh over the wire teaches you uh you
[00:00:43] know oh you know fundamental hacking through linux very first by understanding the permission
[00:00:49] system and all that stuff so it is hacking but people when they hear hacking like when are we
[00:00:53] gonna break into something i'm like well you gotta you know walk before you run so to speak
[00:00:58] and i focus on teaching you how to crawl in the terminal but if you but if you want to have some
[00:01:07] fun learning something about that's going to really empower you later on as a hacker
[00:01:11] you might want to try this 15 game that's been around forever that i believe was created by the
[00:01:20] Chinese government to promote Shenzhen, which I watched a whole influencer stream about it last
[00:01:25] night. If you haven't, if you haven't watched any influencer streams who are streaming from Shenzhen,
[00:01:30] I cannot recommend it more. And I haven't, I am not getting paid off by the Chinese government.
[00:01:35] Would I live there? Would I move there? Hell yes. I think it's one of the most miraculous cities
[00:01:41] that's ever existed. Um, just, just trust me on this, but there's this game that was created by
[00:01:47] Zachtronics some time ago called Shenzhen. If you don't know about Zachtronics, Zachtronics is one
[00:01:52] of these, I don't even know if they're based in China or something, but they're one of these
[00:01:56] great, great companies that makes puzzle games that are super hard. But the really great thing
[00:02:03] about the Shenzhen IO game is that even though it's hard, it's hard for a reason. It's hard to
[00:02:10] teach you something in fact to the point where it gets kind of boring so so um i was just playing
[00:02:17] solitaire here but what is shenzano all about and why am i talking about it in my hacker stream so
[00:02:21] if if you are tired of learning the terminal and struggling learn editors and you're struggling to
[00:02:27] learn uh anything you know you're like oh this is not fun i'm you know whatever and you want to just
[00:02:34] play a game for a while that's going to really humble you but also teach you some important
[00:02:40] skills go try shenzhen io now i have started making a stream uh of me suffering and i mean
[00:02:48] suffering wonderfully through the levels of shenzhen io um as i go through and slog through
[00:02:55] the manuals and read about it and stuff um so yeah a lot of people have commented on this in fact we
[00:03:02] do have one person in the chat who says who's got bread in their name which i assume is a breadboard
[00:03:07] related i stopped playing chensen after i realized it was way way too familiar and similar to my
[00:03:13] embedded development day job which is why you might be interested in it okay so we have an
[00:03:20] actual engineer in the chat who uses who does embedded engineering and you're like well why
[00:03:24] would i care about embedded engineering well hacking the term hacking literally means making
[00:03:28] something do something it wasn't intended to do including hardware and so if you want to understand
[00:03:34] hardware which i do i've always wanted to do this um you know linux was mated that linus torvald's
[00:03:41] greatest fascination was writing software that was low to the hardware so that he can make the
[00:03:45] hardware do stuff he liked that and just a really quick background if you don't know the unix
[00:03:52] operating system which was the inspiration behind bsd unix and linux was written in assembly very
[00:03:59] first. And Scott Ritchie and gang invented the C programming language in order to program
[00:04:07] Unix. That's right. C was created for Unix to make Unix. So, you know, the entire Unix operating
[00:04:19] system and all of the Linux operating system are all written in C. Anytime anything goes wrong with
[00:04:24] a compiled application, whether it's C or not, you get a core dump. And that core dump
[00:04:29] very frequently when an analyze is is analyzed in c the core dump if you're going to go read it
[00:04:36] is going to show you a bunch of things called sys traces and system commands and stuff like that and
[00:04:41] they are worded in c on occasion you'll get a core dump or you can do some analysis of the actual
[00:04:50] binary in which case a lot of times you're going to be looking at assembly language enter shenzhen
[00:04:57] IO. So what Shenzhen IO teaches you is, uh, besides reading email and solitaire is how to code
[00:05:06] in assembly. Now it's not your version of assembly that you would use for your thing,
[00:05:14] but you know, you have these, these devices and I won't get into it because I want you guys to go
[00:05:23] look at it. But you have to make them and then you can step through it. Now, some of you may know
[00:05:30] that I'm really excited about the Ghoulagum board, which has been retired. This kind of learning,
[00:05:35] like coding very, very simple things in assembly, was the way that I wanted to learn it on super
[00:05:42] simple chips, microcontroller processors or MCUs, that's what these are. So we have MCU 4000 over
[00:05:50] here, which has this accumulator, which is a memory registry in which you put things and then
[00:05:55] do mathematical operations on them, which I just learned last week. And, you know, it's just very
[00:06:03] encouraging that we have actual engineers in the chat saying, yeah, this is like way, way too close
[00:06:07] to what actual embedded programming is about. So, which is boring to them, but you know, I don't
[00:06:13] build computers anymore because it's boring to me now. I can have somebody else do it, but I've
[00:06:17] never done this so this is still not boring to me um you know and then you can run your simulation
[00:06:23] and and it will take you through it'll do three tests
[00:06:29] and it will get you what you need so and then you can you can rank yourself against your buddies
[00:06:37] and other people i have i'm like how did they pull down the power other people did it better
[00:06:42] than me i'm like how did they do that it must use one of the the different chips or devices that i
[00:06:46] didn't have access to when I did it. I don't know. So then you go back to your email and then they
[00:06:50] have these really contrived emails. So yeah, you're reading, you're literally reading email
[00:06:55] in your game. You're reading email in the game and you have these people. And so apparently the
[00:07:03] motivation of the game is primarily to learn how to read the manual, which is the PDF, which if you
[00:07:10] watch, I'm not going to click on it because these data sheets are designed to be printed out and
[00:07:15] you probably do want to do that you want to print them out put them in a binder i actually had the
[00:07:19] classic version of this game and i had the binder i had the binder at one point and it comes with
[00:07:26] all these little you know cards and everything and the as you do the different things you slowly
[00:07:32] uncover this um really amazing plot which i haven't gotten to yet and then the plot kind of
[00:07:39] takes you to the next day um these the this this shenzhen weather temperature thing is real i'm
[00:07:47] pretty sure this is actually real uh and it's reporting of the thing and then one of the things
[00:07:51] you unlock here is this mojang solitaire which i had no idea how much i was going to be addicted to
[00:07:57] this so i'm going to tell you the rules of mojang solitaire really quick but if you just want a great
[00:08:03] fun thing to keep your brain really engaged this is way better than any other solitaire i've ever
[00:08:09] played. I'm going to tell you the rules really quickly. I also go over the rules in the other
[00:08:13] playlist where I go through Shenzhen and play it. But this is, this is for, for, uh, for that kind
[00:08:19] of things. Um, yeah. So, um, so you have, you have these dragons. I don't even know what they're
[00:08:28] called. You have these three dragons and all the instructions are right here. So these top slots,
[00:08:33] you can put anything you want up there. You would never put a knight up there, by the way.
[00:08:36] very rarely. In the top left slots, you can put one card there and then you can bring it back down
[00:08:42] if it has a place to go. And then, oh, I'm sorry. No, no. What am I talking about? To win, the three
[00:08:47] suits have to go. Okay. This is confusing. I'm so sorry. I told you wrong. This is on the right
[00:08:53] side. So I'm just going to go back and show you. Okay. So over here, you have to have all the cards
[00:08:58] stacked all the way up. That's their goal, right? And over here, you have the temporary slots that
[00:09:04] can put one card okay but these temporary slots also are where you put the dragon cards the dragon
[00:09:10] cards are these two cards and when when those dragon cards are all showing and there's a free
[00:09:15] slot up here you can push one of the buttons it'll highlight and then you can put the dragon cards up
[00:09:19] there and that'll unblock whatever so one of the secondary goals of the game right away is to get
[00:09:25] the dragon cards out of the way you can see that this one's that one's blocking this one's blocking
[00:09:29] this one's blocking and as long as they're blocking you can't really do anything else so
[00:09:32] So you put this stuff over here, and another goal of the game would be once a dragon comes
[00:09:39] up here, you can bring it down, yes.
[00:09:41] Once all four go up there, obviously you can't bring those down.
[00:09:44] So any card that goes up here can come back down if it has a place to be played.
[00:09:48] The problem with the dragon card is the only place to play a dragon card once it's been
[00:09:53] put up here is in an empty column.
[00:09:56] So that means you'd have to empty the entire column to gain one little spot.
[00:10:00] In general, the strategy is better to focus on emptying columns because they give you
[00:10:06] all kinds of space to do stuff.
[00:10:09] You can move things around and organize them.
[00:10:13] So that's the goal.
[00:10:15] In general, you want to try to unbury the low cards like this one, this is a no brainer,
[00:10:21] and then it'll automatically put them up there for you.
[00:10:26] In general, if you have to choose between putting a dragon card or a number card up here,
[00:10:31] you're already going to burn a spot up here with a dragon card, but this would be really
[00:10:35] foolish because I burned up two of your organizing spots.
[00:10:43] As long as the suit is different, you can stack the suit like this, like I just did.
[00:10:48] In general, a good strategy is to get the highest number possible on these columns because
[00:10:54] It tends to enable everything.
[00:10:56] So I can move all of these because they're 7, 6, 5.
[00:10:58] And I can unlock that one if I had some place to put this 7.
[00:11:01] And I don't think I'm going to be able to play this much longer on this video.
[00:11:07] But I'm going to go ahead and pause it and finish this game.
[00:11:11] But I just wanted to tell you about Shenzhen IO.
[00:11:13] You can go back and work some more if you want to.
[00:11:17] And then you can come back to Solitaire and play it if you want.
[00:11:21] So why does this matter?
[00:11:23] because this game, not the Solitaire,
[00:11:26] but this game teaches you assembly.
[00:11:27] It doesn't have any C in as far as I know,
[00:11:30] but it does teach you assembly.
[00:11:31] So you'll understand what's going on
[00:11:34] with the computer underneath
[00:11:35] when you learn assembly in some other way.
[00:11:37] And then you can also learn to program.
[00:11:39] So I did buy Addison Wesley's beginner programming in C.
[00:11:44] I'm going to be doing a series on that as well
[00:11:46] to teach myself C.
[00:11:47] And I do not know when I'm gonna do all of this.
[00:11:53] In fact, I want to talk about this a little bit briefly.
[00:11:55] So let's talk about the schedule going forward, because this week I started craving doing more technical stuff.
[00:12:02] I played a lot of games this week and I had a lot of fun.
[00:12:05] It's December, but I was craving doing some more hacking and making some more videos.
[00:12:11] And I also had two or three people come in from the YouTube channel.
[00:12:14] Thank you. Welcome.
[00:12:15] Who came into Twitch and wanted to hang out and they're like, when's the next hacker stream?
[00:12:20] And I had actually wanted to do one, but I had sort of promised it was going to be on Saturdays at 10 a.m.,
[00:12:27] which I was late for today because I was up until 1 o'clock playing Dota 2.
[00:12:31] So the point of it is, in general, I would like to limit the length of streams for the hacking and this kind of thing,
[00:12:41] mostly because of my voice.
[00:12:43] It's hard for me to talk for three hours straight.
[00:12:46] Last time, I was just completely exhausted.
[00:12:49] I could have taken breaks, but even then, I really need like a solid hour of not speaking.
[00:12:53] So what I'm proposing is that we start the stream at 11, which I've done in the past,
[00:12:59] and we try to keep it down to 90 minutes or so.
[00:13:02] And then sometime during the week, I don't know when, I don't know what day is going to feel like
[00:13:08] the best day, but I will put another video out.
[00:13:11] I'll make another video for hacking and then people can go watch that.
[00:13:14] So the takeaway from this is that if you are wanting to follow all of this live, that your best bet is to just come in and see what's going on.
[00:13:25] I will try my hardest to keep the schedule updated, which is on twitch.tv slash rwxrob in the about section.
[00:13:31] There is a calendar there.
[00:13:32] I try hard to keep it up to date, but it changes all the time because I refuse to be a slave to the schedule anymore, especially with my own free time.
[00:13:41] So that's what's going to happen.
[00:13:44] And I'm going to try to keep it coming on.
[00:13:46] But I do want to make the opportunity for you to participate during the week if you want.
[00:13:52] So I think this is going to be a better thing for most people
[00:13:56] because it's going to mean more videos are getting produced during the week
[00:13:58] instead of like the two at the end of the week.
[00:14:00] And for those who want to get more immersive in it,
[00:14:02] plus it'll give me something to do during the week.
[00:14:04] So that is the description of the change in schedule.
[00:14:07] And I'm going to go ahead and pause and finish playing this solitaire game.
[00:14:12] When we come back from this, we will start the war game.
[00:14:14] But if you're watching on YouTube, you're not going to see anything different.
[00:14:17] So I actually haven't paused the video because it's really satisfying to watch this thing
[00:14:22] when it kind of unravels when you're about to win.
[00:14:24] So we've got the nines here.
[00:14:28] We've got the stacks up here.
[00:14:29] We've only got this dragon suit left to do, which is going to automatically undo itself.
[00:14:33] We have some two free columns that are really easy.
[00:14:36] This column is going to stack up.
[00:14:38] That's going to stack up.
[00:14:38] so this entire thing is like pulling on a thread when you win it's really fun watch so um so here's
[00:14:46] this i just don't know which one to do we could do so many different ones let's do this let's do
[00:14:51] um seven here put the six here uh okay so yeah we have we have so much space now
[00:14:59] uh that we we definitely are going to win this one so we can put the nine over here
[00:15:03] and we have a two we still have to unbury this one as soon as i think i actually think as soon
[00:15:10] as we unbury the one i think it might unravel so let's try it we don't even need to burn space here
[00:15:16] because the five can go here down we were like totally winning this here we go
[00:15:20] oh it almost did the whole thing it didn't do all of them though i put this one here
[00:15:29] i've never had dragons be the last thing to be played so that's the first for that
[00:15:33] yeah autocomplete there you go yay you win so that's that's solitaire mojang shenzhen style
[00:15:42] all right so here we are on level five of over the wire and i just as a reminder i have
[00:15:52] opened it in my web browser my links text-based web browser um which we talk we'll talk about
[00:16:00] after we finish this we'll get into how to use links and how to set it up and everything if you
[00:16:06] want to jump ahead and teach yourself any of that stuff you can do that uh pretty easily by going to
[00:16:12] um the my dot files rwx rob slash dot if you go over there make sure you do the whole you know
[00:16:21] follow maybe maybe follow the the thing give me a star on there uh if you're really feeling
[00:16:27] generous go ahead and you know donate whatever you want to and github which is gives you a hundred
[00:16:34] percent they don't steal any money like twitch or youtube so the password for the next level is
[00:16:39] stored in the humor readable file in the in here directory tip if your terminal is messed up try
[00:16:44] to the reset command hmm okay so i think we did this one already but we're going to go ahead and
[00:16:50] do it again i apologize for that if you need to skip over this challenge go ahead so here i've
[00:16:56] already logged in, but to just show you what we did, just a reminder, we're doing SSH. I went ahead
[00:17:01] and put the port here instead of as a colon on the end, dash B220. This is following the instructions
[00:17:07] in level zero about how to connect. We're going into Bandit 5, which indicates which level we're
[00:17:13] on based on the Unix user, and then bandit.labs.org. So we're going to log in here, but it's going to
[00:17:22] prompt is for a password and I have the this was just it's not going to type anything but it's
[00:17:28] waiting for the password so I have the passwords all here that I've been keeping meticulous notes
[00:17:33] on I am going to use tmux cut and paste to get that and I'm going to go over here and I'm going
[00:17:39] to do paste and get the password in there so there we go we're now back where we were when we left
[00:17:47] off we might be redoing five again that's fine um so i assume not though because if we had finished
[00:17:55] five we would have had six in the uh the password for six would have been in my in my private github
[00:18:01] repo all that stuff was covered in the first and the first day so i'm not going to repeat it um
[00:18:07] what are we doing here then so we know about the ls command to list all the files we see that their
[00:18:12] ls-l shows you there's a file here that's a directory owned by bandit and root we have read
[00:18:18] only access to all this stuff so we can only have write access to slash tmp so if we need that we
[00:18:25] can go there there's a directory so we can cd into the directory what's the command for cd pause the
[00:18:30] video do you remember cd change into the directory in here you notice i push tab there there are a
[00:18:38] lot of directories here. Let's do ls-l here. And we see tons and tons of directories. And how would
[00:18:47] you list the contents of all of those directories at the same time? Well, it kind of gives you a
[00:18:53] hint, and you can go read about the command. Right here, it says, here are the commands you might
[00:18:59] want to use lscdcatfiledu and find. I made a big deal about the find command last week. We're going
[00:19:06] to use that. If your terminal's messed up, hit reset. That's because there's going to be strange
[00:19:10] files here. These are all directories, though. So first of all, let's list everything recursively
[00:19:15] with just find. Find space dot. And that is going to give us all of the different files that are
[00:19:21] there. And since it's kind of off the screen, we can do that command again by pushing either the
[00:19:28] up arrow, or if you like VI mode, you can set dash OVI. I do find. But this time, rather than
[00:19:34] using my TMUX scrolling ability.
[00:19:36] It's pretty
[00:19:38] interesting. Level 20
[00:19:40] is pretty interesting. Somebody in the chat is asking how hard
[00:19:42] level 20 is. Actually, there's a
[00:19:44] clip of me winning level 20 in
[00:19:46] an unconventional way.
[00:19:47] So find
[00:19:52] dots and then a bar
[00:19:54] to
[00:19:55] a pager. You don't know about these yet,
[00:19:58] but we talked about them last week. We're going to do
[00:20:00] more or less.
[00:20:02] And that just gives us, now we can tap on space
[00:20:05] or we can put slash to search through things.
[00:20:07] And we see that there's a lot of stuff here.
[00:20:11] If we want to see, wouldn't it be better though
[00:20:14] if we could see what type of file each thing is, right?
[00:20:17] You remember like we did earlier,
[00:20:19] like we wanted to see what type of file each file was,
[00:20:21] like whether it's binary and stuff.
[00:20:23] They had us do that on one file.
[00:20:25] Well, what if we want to do it on every single file?
[00:20:26] How do we do that?
[00:20:27] Enter the find command, the most powerful command,
[00:20:31] least understood command out there. I swear it's so powerful. So find lets you search for directors
[00:20:36] in a hierarchy and do different things to them. We're going to search through here for something
[00:20:40] called exec, which you can, you know, uh, you can read this yourself. You should read this.
[00:20:46] Um, but let's read about this. So show diagnostic information related to exec exec dur. Okay.
[00:20:55] So what do those commands do?
[00:20:57] Let's search for slash exec.
[00:20:59] What do they do?
[00:21:01] Delete exec dir, executable, exec command.
[00:21:06] So let's read about this.
[00:21:07] This is in the man page.
[00:21:08] So execute the command true if zero status is returned.
[00:21:11] All following arguments to find are taken to be arguments to the command
[00:21:15] until an argument consists of a semicolon.
[00:21:17] So everything after command, so anything, I'm sorry, after exec.
[00:21:23] So this stuff here, that's anything that you would type on the command line.
[00:21:27] And it will do that.
[00:21:29] And then it will replace the two curly braces or brackets, whatever you want to call them.
[00:21:39] Some people that's for debate.
[00:21:41] It'll replace those with the full path to that file that you would normally see if you were just doing find dot.
[00:21:49] And then it will keep running it until it hits a semicolon.
[00:21:53] Now, this semicolon has to be escaped, which means we're going to put backslash semicolon,
[00:21:59] because it needs to be passed as an argument to the command string.
[00:22:02] And there's two ways to do that.
[00:22:04] You can put the entire command in quotes, or you can just type out whatever you would
[00:22:08] type on the command line, but just make sure that you escape the semicolon.
[00:22:11] Let me show you what I mean.
[00:22:12] So if you do, or, okay, this is, I want to actually talk about this other version, which
[00:22:20] i have been meaning to i don't use this very much but i swear this is a better way to do it
[00:22:25] this variant of the exec action runs a specific command on the selected files but the command line
[00:22:30] is built by appending each selected file name at the end the total number of invocations of the
[00:22:38] command will be much less than the number okay so if you want instead of you having it run the
[00:22:44] command on each different file which is what this one does if you this one will
[00:22:48] actually take every single argument every single one and stick them in a
[00:22:54] list and put that list there in double and you know replacing the curly brackets
[00:22:58] instead so it just runs one command so if you wanted to run a command on
[00:23:03] everything and the command actually accepted multiple arguments then you
[00:23:09] could do that and it's actually extremely fast to do that but in this
[00:23:12] case we don't want that we want to do each one individually so uh so what are we going to do
[00:23:17] we're going to do find dot and so ls is kind of the same thing it's going to list them all out
[00:23:21] but we want more than that right so here we can see what type of file it is but we really want
[00:23:27] to run the the the command you already know which is called file so we want to run exec
[00:23:32] file on that command oops i did a slash so there that will pass that so now it'll show us all that
[00:23:41] stuff. Now, another way to do this, you could do this instead. Okay, so if you do that,
[00:23:48] wait, what? Missing argument to exec.
[00:23:52] Maybe that's why I don't ever do it that way.
[00:23:58] Huh. Yeah, I never do it that way. I keep trying to do things differently, but that's a bad idea.
[00:24:11] okay so so this tells you everything that it is if you if you just want to run this you don't know
[00:24:22] this yet so i shouldn't tell you this if you want to put that if you don't want to stop running it
[00:24:26] every time you can actually write it to a file it could be slash temp slash rvx rob slash foo
[00:24:34] And that's going to write that stuff.
[00:24:38] It's going to redirect it to a file.
[00:24:43] maker-p temp rxrob slash.
[00:24:50] All right, so now we can do it.
[00:24:53] So make directory-p says make this directory.
[00:24:58] It didn't exist before and include any parent directories,
[00:25:01] which was a waste because there was only one.
[00:25:03] so and then the greater than sign redirects the output it's called standard output to the file
[00:25:10] instead of to the terminal screen which is also a file which we talked about last week everything
[00:25:15] is a file in fact you want to see something funny i'm going to show you something cool
[00:25:20] so you see how that didn't print to the screen watch this
[00:25:24] okay that prints to the screen right watch this we're going to redirect the output but we're
[00:25:33] going to redirect it to a file. Can you guess what file it is? If you're a veteran, if you're
[00:25:39] a veteran, type in the chat, this is a quiz for the veterans. What file should I redirect it to
[00:25:46] in order to print to the screen? Do you guys know? Yep, you got it. So remember I said,
[00:26:03] everything's a file? Doesn't it look the same? Because that is exactly what is
[00:26:12] implicitly happening. The default output file descriptor, which you can change, you
[00:26:20] can change the default output file descriptor. Oh, that's much better, Brad.
[00:26:24] Yeah, you could also, instead of doing dev standard out, which is, what kind of
[00:26:28] file is dev standard out this is bonus content file devs that out why is this important because
[00:26:35] as a hacker you can really mess with people you see what kind of file it is and bread caught this
[00:26:45] remember i said everything is a file and we talked about how everything under proc and dev is a file
[00:26:50] we also talked about proc is a virtual file system which means it's not real it's just
[00:26:56] representing the running processes out there okay so what is my process right well my process is
[00:27:05] is currently fd stands for file descriptor why am i not able to here we go so fd is file descriptor
[00:27:12] proc self proc self is a very special process but if you have root access on this does anybody want
[00:27:18] to try this does anybody want to try this bread do you want to try this let me give my veterans
[00:27:23] something fun to do. Let me give my veterans something fun to do right now. Right now, you
[00:27:27] could hack me. Right now, I could be hacked. And I have had people hack me right now.
[00:27:32] Pause the video. If you're a veteran, I'm trying to make this fun for the veterans.
[00:27:37] Right now, you can make, please be tame in what you make up here. Don't throw my video away.
[00:27:43] But right now, you can cause stuff to be printed to my screen while I'm logged in.
[00:27:51] And this is one of the things that they totally did not lock down
[00:27:54] when they made this series of videos.
[00:27:56] I mean, when they made this series of challenges.
[00:27:59] So we said everything is a file, right?
[00:28:03] So we're hacking the game at this point.
[00:28:06] Okay, so devstunout is a symbolic link.
[00:28:11] That means it's not real.
[00:28:12] It's just easy to remember, right?
[00:28:13] But devstunout always points to the virtual file descriptor
[00:28:19] that is for the current running process.
[00:28:23] That's what self is.
[00:28:24] And number one,
[00:28:26] number one is the file descriptor for standard out.
[00:28:29] Number one is the standard out one.
[00:28:32] It was two, I think, two is standard error.
[00:28:36] And I think zero is stud in.
[00:28:39] Did I get that right?
[00:28:41] I can't remember which one it is.
[00:28:43] I probably got that right, yeah.
[00:28:47] So the number is important.
[00:28:50] And you'll need to know this.
[00:28:51] Like if you're ever doing low-level assembly work or C work or something like that, you don't get to say stood out, right?
[00:28:58] So the programs that operate on the hardware or on the file system, they're operating on slash proc or some form of slash proc.
[00:29:06] So as I said before in the last week, everything in Unix is a file, everything.
[00:29:11] Thank you for the follow.
[00:29:13] So there we go.
[00:29:16] Deathwish has got something.
[00:29:17] Okay, so zero is standard input,
[00:29:19] one is standard output,
[00:29:21] and two is standard error.
[00:29:23] So this is not covered later, I don't think,
[00:29:27] but this is a really good time to talk about it, okay?
[00:29:29] So there are three primary file descriptors
[00:29:33] in Unix and Linux,
[00:29:33] and they are standard input,
[00:29:37] stuff coming into the program,
[00:29:39] standard output,
[00:29:40] stuff going out of the program,
[00:29:43] generally speaking to the default,
[00:29:45] which is to the screen, the terminal, the T2Y that's running.
[00:29:49] And then there's a standard error, which is two.
[00:29:53] And sometimes people will want to send stuff to standard error
[00:29:56] so that it doesn't mess up standard output
[00:29:59] because you might want to redirect the standard output like we just did
[00:30:02] to be able to go back and read it or something like that.
[00:30:04] There are inferior programmers who will send error messages to standard out
[00:30:12] that you cannot disambiguate or filter out
[00:30:14] of the actual content that comes out there.
[00:30:16] Don't be that person, by the way.
[00:30:18] Don't be that person.
[00:30:20] If you're a veteran and you have run into somebody
[00:30:22] who has made inferior software
[00:30:24] that sends debug error messages to standard out
[00:30:29] instead of standard error, one in the chat.
[00:30:31] You know people have done it.
[00:30:35] So now you know the difference.
[00:30:37] But here's how you hacked me, right?
[00:30:38] So watch.
[00:30:42] So this is not part of the level, but this is fun.
[00:30:44] So slash proc, right?
[00:30:46] So here's everything that's in this slash proc on this machine.
[00:30:51] As you can see, we have, it's listing everything in slash proc.
[00:30:58] So you can see that there's process one, process one, one, three, six, process two, process three.
[00:31:03] And I, in order to know, you guys don't know this, but in order to know our process level,
[00:31:10] going to echo there. So we are process number three. That means process number one is always
[00:31:19] reserved. That is the root level process. Is there a PS tree over here? Oh, there's not. Okay. So
[00:31:28] anyway, you can list the processes with PS. So yeah, so there we are. I am process three.
[00:31:35] So when I ran the program, the program created a sub-process really quickly, and that was
[00:31:40] process 1147.
[00:31:41] There's a program called PS3, which will show you how they all relate to one another.
[00:31:46] It does appear that we have one other person on the thing with us.
[00:31:50] Who knows who that person is?
[00:31:51] But if you have root access, which we do not, we are going to get root access, though, okay?
[00:31:58] At some point during this challenge, we're going to be getting elevated access, including
[00:32:02] root access, right?
[00:32:04] If you have root access, I want to have you figure out what happens when you send content to, hello from Rob, when you redirect the content to that, dev set out, you already know what that does, right?
[00:32:26] But what happens if we do it to proc3, file descriptor 1?
[00:32:37] Am I proc3?
[00:32:41] I'm proc3.
[00:32:42] So those are the same.
[00:32:44] What if I do it to proc2, though?
[00:32:45] I'm not proc2.
[00:32:46] Uh-oh, permission denied.
[00:32:50] But if I had root access, what could I do?
[00:32:52] Yeah.
[00:32:55] You ever see those movies where a hacker
[00:32:58] suddenly starts getting messages on their command line
[00:33:00] from somebody else mysteriously?
[00:33:02] You can totally do that.
[00:33:04] It's not even hard.
[00:33:05] If you have root access,
[00:33:08] if you have root access,
[00:33:10] you can take over their entire TTY.
[00:33:12] That means you could make their terminal
[00:33:15] do whatever you want to do.
[00:33:17] And in this case,
[00:33:19] you would just be sending a message
[00:33:20] to everybody on the system.
[00:33:21] If you have root, got root,
[00:33:24] You can message anybody on the system.
[00:33:25] So, and there are methods of breaking into this server as root later, I'm pretty sure.
[00:33:31] But, you know, actually, that user doesn't have permission because they're not logged
[00:33:39] in as Bandit 5.
[00:33:40] If somebody else, here, let's try it.
[00:33:44] Let's test this.
[00:33:44] Somebody else log in as Bandit 5.
[00:33:46] Somebody else log in as Bandit 5.
[00:33:48] I'll give you the password.
[00:33:51] Anyway, anybody who's following along with me,
[00:33:54] maybe somebody, are you logged in as Bandit 5?
[00:33:56] Well, why is it blocking me then?
[00:33:58] I should have the same permissions.
[00:34:04] Let's see who owns Proc 2.
[00:34:06] This is way more fun than the game.
[00:34:08] Let's see.
[00:34:12] You're PID197.
[00:34:14] Why is it not showing you then?
[00:34:16] I wonder if it is a different box.
[00:34:20] Are you on Bandit 5?
[00:34:21] It must be a different box.
[00:34:30] They must have done something to it.
[00:34:31] Oh, look at that.
[00:34:37] That's new.
[00:34:41] They didn't used to do that before.
[00:34:42] I wonder if it round robins used different boxes.
[00:34:45] If you go out and you do it again,
[00:34:48] is it going to get you back in here?
[00:34:49] Let's try this.
[00:34:50] i wonder if it round rob is a nope back end gibson zero
[00:34:55] zero every time the same box you know what i think they probably fixed it yeah i i have a
[00:35:06] feeling they probably they fixed it somehow hackers defeated so so last time that i did
[00:35:11] bandit like this i was tormented by people who are on my machine changing the colors of my terminal
[00:35:18] so they were they kept sending signals to my tty they were like they were changing the colors and
[00:35:25] they were making it like black on black color so i couldn't read it or anything because there's
[00:35:30] another you know everything's a file right there was another file called a tty or a pty and they
[00:35:37] were sending control signals to my terminal controller to change how it displayed while i
[00:35:46] was on it and it was on it i was like it was just absolutely crazy they would not leave me alone and
[00:35:52] i i kind of encouraged the behavior so it appears that they've squashed that behavior because
[00:35:57] we are not on the same computer that's the takeaway so i have a friend in the chat helping
[00:36:03] me with this and they are on gibson one and it's on gibson zero so apparently you can't do that you
[00:36:08] can't you can't torment other people on there if we had a third person who could see if it was going
[00:36:13] going on on uh you know if it's if it round robs it i wonder if they have a limited number of of
[00:36:19] of things i i suspect that they're probably running vms at this point finally and that they are just
[00:36:25] spinning up new new vms and but they they weren't doing that the first time so uh but anyway that
[00:36:32] was a fun that was a fun little rabbit hole let's get back on there finish the actual level
[00:36:36] um so where's my passwords where's my passwords yo
[00:36:43] okay so
[00:36:50] yeah there we go so we're back on uh we're gonna cd and i am here i wonder if it has my history
[00:37:03] I think it resets history for everybody.
[00:37:05] Yep, it does.
[00:37:06] You can turn that on.
[00:37:08] Most people do.
[00:37:09] But it's been turned off.
[00:37:10] So history gets reset every time you log out.
[00:37:12] Which is, you never want that.
[00:37:13] Not on your own .files.
[00:37:16] Because I understand why they do it here.
[00:37:18] So we have to come up with a command again.
[00:37:21] So find.
[00:37:22] Shows me all the files.
[00:37:23] Find.
[00:37:24] Do I have temp rwxrob still?
[00:37:26] Now that you could mess with me on.
[00:37:29] Because that is, all the stuff in temp is writable by anyone.
[00:37:33] so please don't mess with me party please yeah bandit 5 anybody with bandit 5 access
[00:37:41] i i well i wonder if it's locally mounted i wonder if it's locally mounted
[00:37:47] crap slash temp
[00:37:53] yep it is it's it's this they actually have wow it's actually tempo fest this must be an old
[00:38:00] did they go back to making temp fs bread so tempo okay so we talked about all of this file system
[00:38:10] being a file and there's different types of file systems uh and they all have a mount point which
[00:38:19] is a slash something right that's what i just showed by showing mount and in the past the
[00:38:27] original unix slash temp was a tempfs which means that as soon as you disconnect from it it it clears
[00:38:34] itself out it's like if you reboot the machine it clears everything out um but for a long time
[00:38:41] on ubuntu or whatever um i'm back i'm on ubuntu right now
[00:38:57] all right so on ubuntu um slash temp is still a temp fs okay interesting
[00:39:06] you got gibson one so you and bread can mess with each other
[00:39:13] you can probably mess with each other if you're on the same if you're on the same machine
[00:39:18] yeah because you you can mess with his with his tty and his standard out and in so
[00:39:27] Anyway, back to what we were doing.
[00:39:30] Okay, so we don't care about any of this.
[00:39:33] We need to list all this stuff.
[00:39:35] So we're going to do find dot, we did that already.
[00:39:39] So we want to do find dot, but this time we want to say, oh, something else.
[00:39:46] So with find, you see how it lists all this stuff here, right?
[00:39:50] But let's say we don't care about the directories, right?
[00:39:53] You can read about this in the man page for find, if you can pause the video and go research
[00:39:56] it yourself, or otherwise you can listen to me tell you. We don't care about the directories. We
[00:40:02] want to filter them out, right? So let's pre-filter those in our find output. We still want an ls,
[00:40:07] but we don't want to see directories. So we're going to do type equals, or not without an equals,
[00:40:12] we're going to do type file only. And actually, I think it's f. Yeah, okay. So I think it's d for
[00:40:22] directory. You can go read the map page. So you can see now that there's just rdbx's. There's no
[00:40:27] d's there because there's no directories. And so we can see all this stuff. It's just the files now,
[00:40:37] right? So now we want to, instead of doing ls on the file, we want to exec the find, I'm sorry,
[00:40:45] the file command, which tells us what type of file it is. And then we have to escape the semicolon
[00:40:50] because that has meaning to the shell.
[00:40:52] It means new line.
[00:40:53] It's the same as if you had a script with multiple lines.
[00:40:57] That's what semicolon normally means.
[00:40:58] But in this case, we need to escape it by putting a backslash.
[00:41:02] So we've got all of this ASCII with very long lines.
[00:41:06] So we can see right now that we only want the password to the next level
[00:41:13] stored in the only human readable file in here.
[00:41:19] so ascii text with very long lines clarion developer memo data
[00:41:25] it says ascii text but i'm wondering if it's actually ascii text
[00:41:30] we don't want the data though so let's actually get rid of the data i'm going to show you some
[00:41:48] extra fun stuff here okay so let's get rid of the data so let's filter this is not taught in bandit
[00:41:56] but this is so important that you learn this early we're going to use a unix filter or a pipeline or
[00:42:04] whatever you want to call it but i call them unix filters what a unix filter is is it takes all that
[00:42:09] standard out we just talked about it pipes it with the pipe character the bar and then it sends it
[00:42:15] all to the standard input of another program that's why we care about all of that in fact that is the
[00:42:21] unix way i mean it is so fundamentally a part of unix and it by the way is essential to any kind
[00:42:28] of ai that you're doing because every single command that uses ai uh use is creating these
[00:42:35] complex pipelines that you need to be able to read so this is fundamentally relevant to hacking
[00:42:40] in 2027 and beyond. So, okay, so we have find, we have the exec here. So, but we want to send all
[00:42:49] that content, we want to filter it out. Now, we can do two things here, as is true with Unix all
[00:42:55] the time, you can do like multiple ways of doing the same thing. We could build up a command for
[00:43:02] exec, or we can take that entire command and pipe it to something else, okay? In this case, we just
[00:43:07] want to read it, so we'll pipe it to more. You know about that already, or less, more or less.
[00:43:11] And this gives you all the lines, and you can search through them and everything. But it was
[00:43:15] like, okay, I don't want to see any of the files that have data in them. In fact, let's just try
[00:43:21] this, right? Let's cat one of these files that has data in it, okay? You can do this with cutting
[00:43:28] and pasting. I'm going to use Tmux to do the cutting and pasting. So let's actually just look
[00:43:35] what's in that file so this is not going to end well this is probably going to screw up my terminal
[00:43:40] but we're going to try it anyway um yep there we go west term there's a fob problem i can't do it
[00:43:49] all right so did it mess me up nope it didn't mess me up but as you can see
[00:43:54] my terminal has no way how to draw this stuff why because it's absolutely right random binary data
[00:44:02] And every single character is an eight-bit byte
[00:44:07] that represents a character.
[00:44:10] That's what ASCII is called.
[00:44:11] That's where emojis come from.
[00:44:13] It uses seven of those bits to decide what to be.
[00:44:17] And then it has, well, if it's an ASCII character,
[00:44:20] it uses all eight.
[00:44:21] But if it's a number, those same eight bits
[00:44:23] can be used to represent numbers.
[00:44:25] And then in which case,
[00:44:26] seven of those bits represent the number.
[00:44:29] And then the other one is,
[00:44:31] and that's if the number is limited to the 8-bits,
[00:44:35] which has got a max limit of it based on base 2 math,
[00:44:39] which we're not going to go there.
[00:44:40] When we get into coding and we start doing typed programming,
[00:44:44] which we're not going to do for a long time,
[00:44:46] we'll talk about how data is represented in Unix
[00:44:52] or anything really.
[00:44:53] And it's all down to ones and zeros.
[00:44:56] So that's what ASCII text is.
[00:44:58] In fact, if you want to go look up ASCII, here's something fun.
[00:45:03] Man, a lot of people don't know this.
[00:45:05] They don't know that the ASCII table is available as a man page.
[00:45:09] I bet you there's at least one veteran.
[00:45:10] Is there a veteran in the chat who didn't know this?
[00:45:12] If there is, put one in there.
[00:45:14] Please shamelessly admit that you did not know this.
[00:45:17] You can look up the ASCII table with a man page instead of going to the Internet.
[00:45:21] So there you go.
[00:45:24] ASCII is the American Standard for Information Exchange.
[00:45:28] It's a seven-bit code and many eight-bit codes, ISO, bubble, contain ASCII.
[00:45:34] ISO, what are all these names, right?
[00:45:36] So ISO is the International Standards Organization, which is an absolutely evil organization that
[00:45:42] causes people to pay multiple thousands of dollars for things, but that's my own opinion.
[00:45:46] And then it contains ASCII as the lower half.
[00:45:50] So this gives you, you know, the international counterpart of ASCII is known as ISO.
[00:45:57] So these are standards you can look up, 8859, you can look these up, but these define the
[00:46:04] standards, and ASCII is the very first text standard that existed, and, you know, it's
[00:46:13] since grown.
[00:46:13] There's Unicode now, which maybe someday we'll talk about Unicode and how Unicode miraculously
[00:46:19] enabled emojis and a bunch of international characters and the entire Klingon language
[00:46:25] and all kinds of stuff, which was also co-created
[00:46:29] by the author of the Go programming language,
[00:46:32] Rob Pike, and Ken Thompson, who invented Unix.
[00:46:36] And they did it on a napkin in New York.
[00:46:40] It's an absolutely amazing story, if you haven't heard about it.
[00:46:43] So, the invention of Unicode.
[00:46:44] Because they had to figure out a way to extend character representations
[00:46:50] beyond 8 bits, because we ran out, right?
[00:46:53] we needed way more than 128 characters.
[00:46:56] So what do you do, right?
[00:46:58] And they did, and that's what Unicode is.
[00:47:00] But ASCII is still very much
[00:47:02] the terminal standard for everything.
[00:47:05] So, and you remember earlier in the video,
[00:47:09] I told you how come you might want to be interested
[00:47:12] in playing Shenzhen because it teaches you binary
[00:47:14] and it teaches you assembly.
[00:47:17] Well, at the raw level of hacking,
[00:47:19] You have to understand binary, octal, decimal, and hexadecimal.
[00:47:24] If you don't know these things, forget about being an actual hacker.
[00:47:29] You'll never understand something as simple as Unix file permissions.
[00:47:33] So take off your frustration, set it aside, and make sure you learn this stuff.
[00:47:40] And you might not have to dive deep right now, but if you...
[00:47:45] One of the programs we're going to write is we're going to write a looping program
[00:47:49] that will show the entire decimal binary hexadecimal octal map.
[00:47:55] And you can map each one to each other
[00:47:57] so you can kind of internalize these things in your brain.
[00:47:59] I kind of want to write it right now,
[00:48:01] but you haven't written any code yet,
[00:48:03] so we're not quite ready for that.
[00:48:04] We'll get there.
[00:48:04] So you've got, so decimal 0, 1, 2, 3.
[00:48:08] By the way, what does decimal mean?
[00:48:09] What does decimal mean?
[00:48:12] I'm going to go in.
[00:48:13] I have to dive in right now.
[00:48:15] So what does decimal mean?
[00:48:18] What does the DEC in decimal stand for?
[00:48:21] Do you know?
[00:48:23] Pause the video.
[00:48:24] What does the hex in hexadecimal stand for?
[00:48:27] And what does the oct in octal stand for?
[00:48:32] You can probably figure it out.
[00:48:34] And now that you know that everything is related to bitwise mathematics and bits and binary
[00:48:39] and all of that, you can understand that these are all indicators of a different base.
[00:48:44] Okay?
[00:48:45] All your bases belong to us.
[00:48:48] I've made videos on this in the past, so I'm going to indulge myself here, and I'm going
[00:48:53] to do a fun thing.
[00:48:55] I used to bring kids up, and we would do this.
[00:48:57] All right, you get to be the alien, and you have two fingers, and you get to be the human.
[00:49:06] Okay, and then we need another alien.
[00:49:08] We need an alien with eight fingers.
[00:49:10] All right, now we're going to count to 10.
[00:49:18] okay, so this is a fun activity if you're teaching kids, so we're going to count to 10, ready, set,
[00:49:24] go, and everybody's like, okay, we're going to zero, and like, okay, well, zero is nothing, right,
[00:49:30] okay, everybody's got zero, that's, we're all good, we're all on zero, okay, then the human,
[00:49:35] the human's going to count to, sorry, ready, everybody, we're going to count to one,
[00:49:38] and so, boom, they all stick one finger up, everybody's counting to one together,
[00:49:43] right? And then the next, okay, the next, hey, everybody's the same. Good for you. Good for you.
[00:49:49] Good for you. Okay, now we're going to count to two. Are you guys ready? Is everybody ready?
[00:49:55] We're going to count to two. And the person with two fingers is like,
[00:49:59] wait, I'm sorry. They only have one finger. Did I say two? I meant one. They only have one finger.
[00:50:06] It's base two, but they only have one finger. So, because they can't do this, right?
[00:50:13] because they have to go to two,
[00:50:15] and they're like, oh, you can't do it.
[00:50:17] And then eight, you know, it keeps going.
[00:50:21] And so people get to eight, and you run out of fingers.
[00:50:23] It's like, okay, well, I have to start over then.
[00:50:25] Okay, well, what do you normally do when you start over?
[00:50:28] What do you normally do when you start over?
[00:50:30] When you're counting, you say, look, look, guys, here we go.
[00:50:34] When you run out of fingers, what do you do?
[00:50:37] You put a, you start, you pretend like you get a friend over here,
[00:50:40] and you add a digit.
[00:50:42] and digit literally means finger it's latin you know so um so you have you have your you know you
[00:50:49] have somebody else add a one to say oh okay we already went through the sequence once
[00:50:53] so we need to increment the digit to the farthest left that's what all of these things are doing
[00:51:00] they're just in a different base which means they all have a different number of digits
[00:51:03] a different allowed number of digits to be used. Base 10 has 10 individual digits, and then
[00:51:13] it runs out. And by the way, so fun fact, who invented the decimal digit system?
[00:51:20] A lot of people don't know this. Who invented it? Who invented the decimal numbering system?
[00:51:29] i'm not talking about dewey this well who who invented the numbering system from zero to nine
[00:51:34] and we're just asking the kids questions yeah you totally can there's an old web page teaching
[00:51:44] the socratic method nice positional notation hindus or arabs yes no so the arabs the arab
[00:51:51] the arabic numeral system which is still called the arabic numeral system is the digits zero
[00:51:57] through nine and so that's that's where we got our digits from they're from the arabs and during
[00:52:06] the absolutely amazing period of enlightenment that happened when they invented the telescope
[00:52:10] and a bunch of other really amazing things so um and then they got decimated by the christians who
[00:52:16] came down and said they were godless heathens which is a story for another day um who had just
[00:52:22] been eating jews that they killed and cannibalized that's all history i don't like it it's true it
[00:52:28] just is um so this is the decimal system back to the to the decimal system okay so so as you can
[00:52:37] see it it trips over right okay but look at the octal system you can see it right here all right
[00:52:44] so hexadecimal it's all good up to eight right it gets to nine and then it gets oh oh what happened
[00:52:52] Wait, what? What's going on here? It's still counting. What's this letters in here?
[00:52:56] Okay, so because the Arabic numeral system, digit number system, does not go beyond 9,
[00:53:03] in order to count as if you had 16 fingers, we had to make something up.
[00:53:11] So we added A, B, C, D, E, and F.
[00:53:17] Okay, so these are extra digits in a place of no digits, you know, and if the Arabs had used a base 16 counting system, which they, the reason they use 10 is because 10 fingers, I mean, obviously, right?
[00:53:33] if we had had 16 fingers, they might have come up with 16, but they didn't. So, you know, it does
[00:53:40] kind of interest me because there's, you know, there's frequently like sci-fis where the aliens
[00:53:45] have like four fingers on each hand. It makes you wonder if their base system would be based on how
[00:53:50] many fingers they had, right? It does kind of make you wonder about it. So, learn how to count
[00:53:56] in different bases because who knows, you'll need to be able to count with an alien someday.
[00:54:00] So, yeah, so if you're going to count to 16 and then trip over,
[00:54:04] it's like, what the hell, 10?
[00:54:05] 10 is like way down here.
[00:54:07] 10 in our system, the one we know, is here.
[00:54:09] And where is 10?
[00:54:11] Where is 10 in the base 8 system?
[00:54:13] Well, it happens two numbers before here.
[00:54:20] In fact, it kind of freaks people out.
[00:54:23] 1, 2, 3, 4, 5, 6, 7, 10.
[00:54:29] Because 18, 19, 18, 18, B-teen.
[00:54:33] Yeah, so it's like, wait, what?
[00:54:37] The people who made octal don't know how to count.
[00:54:39] They went from 7 to 10 with LMs and hex.
[00:54:44] You can conversate with LMs and hex.
[00:54:46] I did not know this.
[00:54:47] That's a little scary.
[00:54:49] All right, so there's a couple of places
[00:54:53] you may already know hexadecimal.
[00:54:54] Let me show you one.
[00:54:57] So if you go into the color scheme, so I'm going to inspect element on this.
[00:55:03] And I'm looking at the source code here.
[00:55:07] By the way, if you want to do any of this webby kind of stuff, we do this on Sundays
[00:55:11] at probably 11 now.
[00:55:13] Now, you see here it says background color RGB.
[00:55:16] That's the red, green, and blue value for that color, right?
[00:55:23] And you can see it's 39, 63, and 67.
[00:55:27] Anybody want to know what values those are and how you would change them?
[00:55:32] So you can actually change it.
[00:55:35] Let's change this 39 to 0.
[00:55:37] And we'll click off so that it updates.
[00:55:41] Did it update?
[00:55:42] I don't know which one we're coloring.
[00:55:43] We're probably coloring the wrong one.
[00:55:45] But anyway, you can find one where you can change the color more directly.
[00:55:48] Now, this is in a number system.
[00:55:51] And I'm not going to tell you what the number system is.
[00:55:53] You can probably guess.
[00:55:54] but you could actually change this to use hexadecimal if you wanted so and people do
[00:56:01] you could say um like six six five five three three and you can do a i mean when we get into
[00:56:13] coding you're going to see what i'm basically getting at is you're going to see that colors
[00:56:17] uh css colors there are a lot of things that use these different techniques so here they are uh
[00:56:28] they have names for them but here's the number ff634 f47 so this might be the first day that you
[00:56:36] just realize that you've seen these things before right you there's some place you probably use
[00:56:41] something on the internet or on your applications where it's asked you to set the color and there's
[00:56:45] been the option to put this hashtag value in there well this is rgb rgb and it and those numbers
[00:56:53] are in which one octal decimal or hexadecimal they're in hexadecimal base 16 values 0 through
[00:57:02] 9 a through f representing red green and blue and then they have the transparency at the end
[00:57:06] so how transparent is the number so it's like whether you know so that's what's going on um rgb
[00:57:13] is 0 to 255.
[00:57:15] This is decimal.
[00:57:16] And 255 is a special number, which we've already seen.
[00:57:21] Where did we see that number 255 before?
[00:57:23] Where did we see that number?
[00:57:28] We were just reading about the ASCII table.
[00:57:29] So it says ASCII's American Standard is 7-bit code.
[00:57:33] Many 8-bit codes contain ASCII, blah, blah, blah.
[00:57:35] The following table contains the 128 ASCII characters.
[00:57:40] What happens?
[00:57:40] What's 2 times 128?
[00:57:43] 256, right?
[00:57:46] So you see here where it says it's a 7-bit code?
[00:57:50] So the original ASCII only had 7 bits.
[00:57:55] If they had 8 bits, how many numbers in decimal would we have?
[00:57:58] We'd have one more extra digit to the left
[00:58:04] that we could continue to increase, right?
[00:58:06] So we would get significantly more than 128.
[00:58:13] But we can only switch that one bit on the end, it can only be a zero or a one, it can't
[00:58:21] be anything else because we only get one.
[00:58:23] So that means we can double the number.
[00:58:26] That's where 255 comes from.
[00:58:27] So 255 is the amount of individual values in decimal that you can make with eight bits.
[00:58:38] It's 256 values including zero.
[00:58:42] So that's why the number is 55.
[00:58:44] And these numbers are going to come up all the time while you're hacking and while you're
[00:58:47] doing other things.
[00:58:48] So, not understanding hexadecimal or binary and octal.
[00:58:53] In fact, my username, rwx, read, write, execute, is the human readable form of an octal permission
[00:59:01] set that we're going to talk about a little bit later.
[00:59:04] Let's get back to the challenge.
[00:59:06] So here's the ASCII characters that will display to the screen really easily and everywhere.
[00:59:13] Depending on how well supported your terminal is, it will write everything.
[00:59:18] Yeah, oh yeah, somebody read, that's very, yeah, they got it.
[00:59:23] So that's the ASCII person in the Unix programmer's manual, older terminals, here you go, here's
[00:59:28] all the ISO standards.
[00:59:29] Okay, so back to what we were working on.
[00:59:31] I know that was a side thing, but that explains why we have gibberish on the screen.
[00:59:36] my very capable terminal, Westerm, is trying to show all of this stuff. By the way, one of the
[00:59:42] primary factors in deciding what terminals to use is to see how much full support for Unicode they
[00:59:49] have. And I have found out over the years, I'm not going to throw any under the bus, that several of
[00:59:53] these really fancy terminals have decided not to support big swaths of Unicode that I regularly use
[01:00:00] all the time for something as simple as drawing fishies on the screen. Or is it sunset?
[01:00:08] Oh, is it sunrise? I can't remember my own command. Nope, it's not here. Damn it.
[01:00:20] Anyway, so those are all things that you need to learn if you want to know asking and stuff. So
[01:00:28] let's go back to where we were. Oh, I killed it. I need a new one. Okay, here we go.
[01:00:32] Do I have SSH in here still? Okay, there we go. We're on Ben at level 5.
[01:00:36] How you doing, Dika? So I need to put the password in.
[01:00:40] I need to go get my passwords I saved. Where are they?
[01:00:44] Over here. Uh-huh. And we're going to
[01:00:48] paste that. I'm on Gibson 0. Okay, so
[01:00:51] we already did the thing. I'm repeating the steps I just did because
[01:00:56] I kind of got off track. So we're going to do find dot, and we're going to do, we have to do all
[01:01:02] those commands all over again. So we're going to do find name, or type, we only want the directories,
[01:01:08] I mean the files, type f, and then we want to see what type they are. So we're going to exec
[01:01:14] file on them. We already did all this, so I'm just repeating it. There they all are.
[01:01:20] We can actually filter out the data files, because now we know that there are crazy characters in
[01:01:25] those data files, it's very unlikely that it's going to have it. In fact, we've been told in
[01:01:29] our instructions that it says it's only a human readable file, and that was not human readable.
[01:01:33] So we need to filter out all the ones that have data in the name. So if I wanted to just see the
[01:01:40] ones that have data in the name, and this is a bonus command you haven't learned yet, grep.
[01:01:43] Anybody know what grep stands for? This is to keep it interesting for the veterans.
[01:01:48] There's an entire video from Kernighan on this. There's a whole video about where grep came from,
[01:01:54] the actual, the name for grep. I'm going to give the veterans something fun to look up.
[01:01:58] Okay. It's like a fun fact. I'm not going to tell you right now. I'm going to put the veterans out
[01:02:02] there on, on task. See if you can figure out what grep actually stands for without watching the
[01:02:09] video. You can probably guess it. So, okay. So we're going to grep. Grep is basically a filter.
[01:02:17] It says only show the things that match. And for now, we're just going to stick with a very basic
[01:02:23] match like anything that has the word in it uh data so we just want to grep out the data
[01:02:29] no it's not that's not it nope so so here are all the files that have data but in our case
[01:02:39] we actually don't want the data file so if you did manga rep you can see uh i can read all about it
[01:02:45] say oh okay i need a pattern uh you know you're reading the man page here i mean i know this but
[01:02:50] I'm helping you see it. You can use basic regular expressions. We're not going to talk about regular
[01:02:54] expressions yet. You definitely need to learn them to be a hacker, but we're not ready for that.
[01:03:00] So ignore case. Okay, that's good. We need dash I. Maybe that, ooh, what is this? Invert match.
[01:03:06] Invert the sense of matching to select non-matching lines. So that means the opposite.
[01:03:11] So I want to say, I want to say anything that's not got data in the name. Put a dash V, which is
[01:03:18] Very weird, right? Because dash V and other commands means verbose, which means put out more
[01:03:23] data. So very much read the man page on that. So now we just see this beautiful list of stuff
[01:03:31] that is, you know, ASCII text. Let's put those files. Okay. So here's a question. Do we,
[01:03:40] what else do we want to do with these files um let's see ascii text file very long lines
[01:03:49] uh ascii text oh look at there's a public key open pgp public key
[01:03:57] day log apl version 5 let's actually put this let's write all of this into a file that we can
[01:04:05] go look at so we don't have to run it every time because it took a long time right we'll put it
[01:04:09] into foo because why not you can do foo.txt if you want i don't care um so now all that data is
[01:04:16] in my i can open it up now i can cat it i can more it i can go edit it i'm actually going to
[01:04:22] open it with my terminal letter which you don't know how to do yet but you will in fact we can do
[01:04:26] i don't know i'm not using nano i'm not i'm not using nano i refuse a lot of people do including
[01:04:32] a really good pro
[01:04:33] that I just
[01:04:35] said goodbye to
[01:04:37] who went to work
[01:04:37] for someplace better.
[01:04:38] He uses Nano.
[01:04:40] He worked for Ubuntu
[01:04:41] and he never learned
[01:04:42] anything besides Nano.
[01:04:42] So I'm going to shut
[01:04:45] my mouth on that.
[01:04:45] I would never
[01:04:46] criticize him.
[01:04:47] He's like brilliant.
[01:04:49] The in-here directory
[01:04:52] information going about
[01:04:53] this in the long way.
[01:04:54] This is the way
[01:04:55] most people would go
[01:04:56] about it.
[01:04:56] What are you talking
[01:05:00] about the in-here
[01:05:01] directory information?
[01:05:02] LS dash LD in here.
[01:05:04] They're talking about reading.
[01:05:10] Do you have another option for going about this,
[01:05:12] looking in the file?
[01:05:13] I know this is what they want us to do.
[01:05:15] If you have another alternative to that,
[01:05:16] I would love to hear it.
[01:05:18] So, I mean, we could access the directory inode
[01:05:23] and look up all the same stuff,
[01:05:24] but that's what these commands are doing.
[01:05:26] We talked about inodes last time.
[01:05:30] So, dash file, ASCII text, ASCII text with long lines, ASCII text with long lines.
[01:05:37] Okay, so do you guys think that the password itself is going to be buried in something that's got long lines?
[01:05:44] I'm guessing no, right?
[01:05:47] So how would we filter this out so that it gets rid of all the stuff that says long lines?
[01:05:53] Let's do that.
[01:05:54] Right, so we got that file now, right?
[01:05:56] So you remember grep?
[01:05:57] We can do that to a file if we want.
[01:05:59] So we're going to grab dash v.
[01:06:02] We don't want anything that has the term long in it.
[01:06:06] Yeah, we're just going to just long.
[01:06:10] OK, so now we've got this much shorter thing.
[01:06:12] Oh, but now we need to revise that.
[01:06:14] We need to put that in a separate file.
[01:06:16] So let's do that.
[01:06:17] Let's put that in a file called temp rwx rob.
[01:06:21] I'm going to show you an even cooler way to do this.
[01:06:23] Yeah.
[01:06:24] We're going to do that.
[01:06:27] And then you can just open bar, right?
[01:06:29] But check it, y'all.
[01:06:31] Check it, check it, check, check, check.
[01:06:33] Check the Unix filtered file system with Vim.
[01:06:36] This is by far like the Chad way to do this.
[01:06:42] Okay, so I'm going to filter this entire file
[01:06:46] while I'm in my editor.
[01:06:47] I'm going to use the exclamation point,
[01:06:49] and then I'm going to type to the end of the file, capital G,
[01:06:53] and down here I get a little thing in Vim.
[01:06:56] We're going to learn all about this later.
[01:06:58] But this says, from the current line, comma, to the end of the entire file, the star, execute the following command.
[01:07:07] I mean, the exclamation point says, send all of that, that range of lines, to the following command.
[01:07:15] So, remember that stuff with the pipeline that we were doing?
[01:07:18] Same exact thing, just doing it inside of the editor.
[01:07:22] This is where the great power of VI comes in.
[01:07:26] Because now I can say, well, I can execute my command, grep-v long.
[01:07:34] And you'll notice I don't have to put a file name on here because, again, the magic of
[01:07:39] standard in and output, the Unix way, we can say, I want to filter this entire file while
[01:07:45] I'm editing it, and I want to get rid of anything that's got the word long in it.
[01:07:49] And I push enter on that, and it changes the entire file to eliminate those while the file
[01:07:55] is still open. So I still have to save it. So I can save it, colon W, to save it. Now my file has
[01:08:01] been edited while I was editing it. I don't know that I can make a better case for using Vim in
[01:08:08] the world. That is, in my opinion, the magic way to use it. And you can actually write commands
[01:08:13] that will operate on current lines using this. So this is another thing. We're going to get here,
[01:08:20] I promise. We're going to get here. But let's say I wanted to dump a calendar into my program.
[01:08:24] I can do bang bang and type cal, and I can, assuming there's a cal, there's no cal program,
[01:08:29] are you kidding me? All right, well, I can run anything I wanted to. So let's say, how about bc?
[01:08:35] Let's say, okay, times two, divided by blah, blah, blah. All right, we've got some math we
[01:08:42] want to do. Run that through bc. And it's one, because it has no, yeah, it's filled, we don't
[01:08:50] I have the decimal integers on there.
[01:08:52] Yeah.
[01:08:52] Anyway, the point is you can run it through whatever you want.
[01:08:55] Yeah.
[01:08:58] I mean, anything you want to code, you can actually run it through there.
[01:09:01] So let's look at these files.
[01:09:03] We have ASCII text, OpenPGP secret key, probably not that one.
[01:09:08] So we're going to delete it, DD.
[01:09:10] I wish I could, if you're watching my editor, you can see my keystrokes, but you can't see them.
[01:09:15] Command-DOS, executable, don't want that.
[01:09:19] OpenPGP, public key, don't want that.
[01:09:21] ASCII text, OpenPGP, don't want that.
[01:09:23] Dynalog, APL, Vision 1, don't want that.
[01:09:25] OpenP.
[01:09:26] OK, so we've got it down to these files.
[01:09:29] 1, 2, 3, 4, 5.
[01:09:32] OK, they're all ASCII text.
[01:09:35] So let's actually edit this file at the same time.
[01:09:38] We want to get rid of the ASCII text.
[01:09:39] We just want to use the file name.
[01:09:41] So I'm going to be using Vim.
[01:09:42] I'm demonstrating stuff we're going to learn later.
[01:09:44] But I want to get you excited to want to learn this stuff.
[01:09:46] So I want to clean up this text.
[01:09:49] am I going to get rid of it? So I want to delete anything after the colon. So let's do that. Let's
[01:09:57] say we're going to send the whole entire thing to, we can't quite use awk here, so let's use,
[01:10:07] we could use said, we could use split actually, but the first one's got a problem.
[01:10:13] There's a lot of different ways to do this. I'm just kind of trying to craft this in a fun way
[01:10:18] that the veterans might appreciate the the clearly um we can't do the first file we can do the the
[01:10:27] the first three yeah oh i know we can do
[01:10:30] yeah we can drop the uh actually i don't even need to do that here i can just do this with an edit
[01:10:38] yeah i can do it through through this uh-huh we can say for each line i i should probably
[01:10:47] we do a macro here i haven't done macros in a while this is probably a vim macro would probably
[01:10:52] be better veterans out there what's your vote what's your vote which one should we use um
[01:10:58] okay i can do the execution i i do it let's do let's do let's do a macro guys remind me how to
[01:11:05] do a macro is it is it is one is it one or is it a i think it's not g it's i can't remember how to
[01:11:15] macros of them my buddy uses them for everything and i don't i use i use filters for everything
[01:11:20] um i think it's e no i i need to i need to relearn my macros i need to relearn my macros
[01:11:30] because what we can do is we can do a macro on this first line and then repeat it on every other
[01:11:34] line but my thing would be actually i'm going to do it with pearl because i know pearl pearl is the
[01:11:41] most powerful text processing engine in the world.
[01:11:46] There's just no debating that.
[01:11:48] I don't want to talk to people who don't understand it.
[01:11:50] It's way better than awk.
[01:11:52] It was designed by Larry Wall to do that.
[01:11:54] So we can do Perl and then dash, is it A-N-E?
[01:11:58] Yeah, and then let's do print.
[01:12:04] God, it's been so long since I've done command line Perl.
[01:12:09] This will be fun.
[01:12:11] actually, I don't think I need that because it's the implicit one. Okay, that's, yeah, that did it.
[01:12:19] All right, so we want to print, um, actually, I think if I leave it out, it won't print it. Yep,
[01:12:28] okay. Undo, up arrow. All right, so we want to print, uh, actually, we, we want to strip the end
[01:12:40] off so we want to replace the colon oops the colon to the end of the file this is a regular
[01:12:52] per regular expression uh to the end of the line and um we want to just have it chop it off
[01:13:01] and then we want to print it there i did it dude i love pearl pearl is so much more powerful
[01:13:10] than everything else. There's actually an easier way to do that. So we're going to do without the
[01:13:16] print. If we do pi, we don't need to do pi. n just doesn't print it. If we do without the n,
[01:13:23] it will print it and the print's implicit. And it will do the operation before it prints it.
[01:13:27] Nope. I was wrong. Undo. I got it wrong. I got it wrong, y'all.
[01:13:39] Yeah, I got it wrong.
[01:13:40] So this is the one I know, A and E.
[01:13:43] I actually have an alias on my system called A and E
[01:13:47] that you can just execute from the command line.
[01:13:49] And it will do it because Perl is just so much better than awk for all this stuff.
[01:13:54] But what is it saying, by the way, one more time?
[01:13:56] This says, take the current line, the current value coming in,
[01:13:59] and S stands for substitute.
[01:14:01] And it will take whatever the first character is.
[01:14:03] You can actually do this if you're substituting.
[01:14:05] This will also work.
[01:14:07] It takes the first character, and it uses it for replacements.
[01:14:12] But slashes are generally used.
[01:14:13] But slashes make no sense, because sometimes there are slashes in the thing to replace.
[01:14:18] And, yeah, yes.
[01:14:23] Okay, so here we go.
[01:14:26] We're going to replace this all.
[01:14:27] And we have dot star that says dot means any character.
[01:14:33] colon means colon, and star means zero or more up to the end of the string, and then replace that
[01:14:42] with nothing. I could put something here, and it would actually put that in there.
[01:14:46] Yeah. Yeah, see, that's not what we want. See? I'm going to undo that. I'm having way too much
[01:14:56] one i know i know i know yeah come on you want to learn that right now we could have we could
[01:15:06] anybody know why we couldn't have just done a split we couldn't done a split because of this
[01:15:10] space right here yeah this is you couldn't have done the split because that that is restricted
[01:15:16] uh that would have that would have not given us a file name right um and you can see the different
[01:15:23] directories they're in. Each one is a different directory. It may be 18. So we can't drop that.
[01:15:26] We need that, right? So now our file has just the files that we need to look in. So let's actually
[01:15:32] go ahead and cat every one of those files. How can we do that? Remember, here's our file. We need
[01:15:40] to cat every one of these things. Well, what the program cat does is concatenate. That means it'll
[01:15:49] do every one. But we want to see what the label is on the file. So let's use our trusty file
[01:15:54] command again. And actually, let's do a for. We did one last week. Let's do another one. Let's do
[01:16:00] for i in temp foo. And do echo i done. So that just, we need to get all this stuff in the lines,
[01:16:15] right actually let's do this one differently let's do let's do a while read so I'm trying to
[01:16:22] teach you programming while we do this this is all stuff that you don't need to pass this but
[01:16:25] it's more fun this way so let's do this while while true so while true in case you guys don't
[01:16:33] know while true echo uh hello sleep for one second done so there's a good one-liner uh whoops
[01:16:40] Oh, I forgot do.
[01:16:45] While true, do, done.
[01:16:47] There's another word, hello, hello, hello, OK.
[01:16:50] So it's just going to keep doing the thing, right?
[01:16:52] That's an infinite loop because it's true.
[01:16:54] But now we're going to put here-- we need to do something here.
[01:16:57] So we need to read from that file.
[01:17:00] These are all commands you don't know,
[01:17:01] so I'm throwing in some fun ones.
[01:17:02] So we're going to go ahead and read from temp rwxrob/foo.
[01:17:09] Not a valid identifier.
[01:17:12] All right, so the read reads in a value from standard input.
[01:17:18] So it reads one line.
[01:17:19] And we need to have it put it into a variable.
[01:17:22] So we're going to call the variable line.
[01:17:26] And we're going to read one line.
[01:17:27] And it didn't do anything with it, because it just
[01:17:29] put it inside of this variable, which is a box, kind of.
[01:17:33] And now we're going to echo line.
[01:17:35] OK, so now that read the line, right?
[01:17:37] Well, what happens if we put that in a loop, right?
[01:17:40] We want to read all the lines.
[01:17:41] So we want to say, while read line is true, do echo line done.
[01:17:52] And we'll send the foo file to that entire thing.
[01:17:57] And now we get all the lines, right?
[01:17:59] Now, we could do print instead.
[01:18:01] We wouldn't get that extra one at the end.
[01:18:04] I think there must be a line ending in here.
[01:18:07] Oops.
[01:18:09] What am I doing?
[01:18:11] Did you guys kill me already?
[01:18:15] I'm wondering if somebody did.
[01:18:19] Nope.
[01:18:19] I have a blank line.
[01:18:20] I'm going to get rid of it.
[01:18:21] All right.
[01:18:22] So let's try it.
[01:18:22] So there we go.
[01:18:24] So all that did is show us the files, right?
[01:18:27] Well, what if we want to do something besides echo it?
[01:18:30] Let's do that.
[01:18:31] Let's say echo line, and then let's add another line here.
[01:18:38] Let's say, I want to cat that file.
[01:18:41] How about we just want-- do we want to cat the whole file,
[01:18:44] though?
[01:18:44] We probably don't, right?
[01:18:46] If it has the password in it, it's
[01:18:47] going to be on the first line, right?
[01:18:50] So let's do a different command.
[01:18:52] We're not going to do cat.
[01:18:53] That would be the whole thing.
[01:18:53] We want to do head.
[01:18:55] So what is head?
[01:18:55] Man head.
[01:18:57] Head and tail.
[01:18:58] So head will print out as many of the lines,
[01:19:00] the first lines of the file as possible.
[01:19:03] And tail does the same thing with the end.
[01:19:06] And you can also change them to reverse count.
[01:19:10] So I can put a minus number in it.
[01:19:11] And if you do hit it, it'll do--
[01:19:13] you can mess with it so that it does that.
[01:19:15] So print the number of lines end by default, I think, is 3.
[01:19:20] I stream something every day, yes.
[01:19:22] But it's not necessarily hacking.
[01:19:23] But I'm going to start doing that more.
[01:19:25] Sometimes I'm gaming and biking or whatever.
[01:19:27] All right, so here we go.
[01:19:28] Done.
[01:19:29] So we've got this, now we need to, let's say, I just want the first line.
[01:19:36] So instead of echoing that line from that file, we're going to say, I want the first
[01:19:41] line of that file.
[01:19:42] Actually, no, let's change our variable to be file, because that's the name.
[01:19:47] It can be whatever we want.
[01:19:49] We can call it whatever we want.
[01:19:50] TR would also help, yes.
[01:19:56] And so we're going to echo file, and now what?
[01:19:59] We're going to go ahead and we want to use that file as the thing that we want to look at.
[01:20:08] So we're going to do head-1.
[01:20:09] We only want the first line, and then we want the file name.
[01:20:14] So that's going to go on our list, file.
[01:20:17] And we need a semicolon.
[01:20:19] The reason the semicolons are here is because this is as if you've written it all out in separate lines.
[01:20:24] You could put it in a file, a script, and you could run it, but we're just going to use command line.
[01:20:28] Okay, there we go.
[01:20:28] So we've got a lot of really cool things here.
[01:20:31] Okay, so you see the spaces one got screwed up, right?
[01:20:38] Why?
[01:20:38] Because it has spaces.
[01:20:40] So we have to fix that.
[01:20:42] So if we ran shell check, it would actually give us this problem.
[01:20:46] We're going to put this here so that it gives us the whole thing.
[01:20:51] Okay, so that gave us the whole thing.
[01:20:54] So there you go.
[01:20:54] See, that says spaces file one.
[01:20:56] We have lots and lots of stuff here.
[01:20:59] Which one is the password, though, right?
[01:21:03] Hard to say.
[01:21:07] Yeah, so let's see.
[01:21:14] We could count how many.
[01:21:16] We know from our passwords.
[01:21:18] We know, I think it's 18, yeah.
[01:21:21] But let's do this in a more fun way.
[01:21:24] Let's count them, okay?
[01:21:26] So we know that our passwords,
[01:21:28] we know generally from the other stuff
[01:21:30] that our passwords follow a certain pattern, right?
[01:21:32] So let's see if we can programmatically
[01:21:35] do this entire thing.
[01:21:36] Let's go count this password file.
[01:21:39] You remember that thing I told you
[01:21:40] about being able to run things through here?
[01:21:43] Watch this.
[01:21:45] Okay, so I'm gonna go ahead and paste this here.
[01:21:52] I'm going to, I want to count how many characters are in this. So there's a command called WC. I hope
[01:21:58] you're putting all these notes down. We're going to run this through the WC command.
[01:22:02] What will the WC command do? Let's go find out. Man WC. Print new line word or byte counts for
[01:22:08] each file. We know what a byte is. What's a byte, everybody? You should know that. We talked about
[01:22:13] that with ASCII. And a total line if more than one file is specified. So C shows us the number
[01:22:21] of bytes. M shows us the number of characters. L tells us the number of lines. Well, we know the
[01:22:26] line is one. The bytes, we don't really care about. We want to count the characters.
[01:22:30] So let's just add an M there to make it easier. So let's do this. So I'm going to do bang bang,
[01:22:38] which is going to run it. It says, take the current line. That's what it says down here,
[01:22:41] the current line, and run it through the following filter command. And then we're going to say,
[01:22:45] I want to do WC but I only want the characters. 33. Now I could have counted those but that's
[01:22:53] really lame. I don't want to do that. Right. What have I hadn't put the M by the way? Let's go check.
[01:22:59] Okay. So we had one line. One byte apparently for some reason and 33 characters.
[01:23:08] All right. So is that is that true? Do I want to count them? I guess I could.
[01:23:13] But what we could also do is this.
[01:23:15] So we have our program here, right?
[01:23:19] Let's do something extra on our program.
[01:23:22] Let's say I want to see if the characters, if this, if we did head-1 file.
[01:23:31] So that gave us the file.
[01:23:32] I want to count how many characters are in there, okay?
[01:23:35] I want to count how many are characters.
[01:23:37] But in order to do that, I need to take that string and put it in something that I can count.
[01:23:43] it probably does include the new line yes yes it does and but we know that that's what wc is going
[01:23:52] to report on that that specific line so let's actually see if we can do that so instead of
[01:23:57] doing how can i do the wc command on the first line of the file well the first thing i have to
[01:24:04] do is i have to capture that that thing into a variable that then i can pass as an argument to
[01:24:09] wc so this is really important um yeah so so we're gonna put this entire thing in what's called oops
[01:24:21] um i mean there's lots of terms for this you could use backticks for this but backticks are
[01:24:28] problematic and generally you just don't want to use them so i made the same thing for a variable
[01:24:32] a dollar and i said everything between those parentheses then is good and by the way a lot
[01:24:39] of the veterans might not know this, but if you wanted to put another one inside of this, this is
[01:24:43] perfectly acceptable. You do not have to escape it. I didn't know that for 45 years. So the VASH
[01:24:49] automatically sees them and respects the expansion of everything inside of there. So if you want to
[01:24:54] have recursive expansion going on, you never have to worry about it. So that's now a value, right?
[01:25:01] So, and I can repeat the same behavior by just echoing that. That's the same exact behavior.
[01:25:07] But if I don't want to do that, and I want to, yeah, yeah, doing this capture lets you do that.
[01:25:14] You cannot do that with backticks.
[01:25:16] You can't put backticks inside of other backticks.
[01:25:19] If you're doing something quick, so what the veterans are asking is this.
[01:25:22] So backtick is fine.
[01:25:25] Backtick is exactly the same thing.
[01:25:28] It's easier to type, right?
[01:25:29] You know, the problem is, is that you can't do another backtick.
[01:25:37] You can't put a backtick in here.
[01:25:38] It will choke on you.
[01:25:40] So I don't think it works.
[01:25:46] I've been told that that, plus it's much harder to read.
[01:25:48] So anyway, I like this because it's also easier to read.
[01:25:55] But the backticks will work.
[01:25:56] But then, yeah.
[01:25:58] So then we don't want to echo it, though.
[01:26:02] We want to run what command?
[01:26:03] WC on it, right?
[01:26:04] Well, let's do WC-M to get the character count on that line.
[01:26:07] Did it work?
[01:26:09] It didn't work.
[01:26:11] Why didn't it work?
[01:26:11] Oh, I need to put it into a variable.
[01:26:17] What did I do wrong?
[01:26:22] Oh, WC.
[01:26:23] Oh, WC only operates on a file.
[01:26:26] That's right.
[01:26:27] So, oh, this is going to be even more fun.
[01:26:33] Yeah, because now I get to do this.
[01:26:35] There you go.
[01:26:38] Did I do that right?
[01:26:42] 77.
[01:26:43] None of them are even close.
[01:26:45] I'm probably doing it wrong.
[01:26:48] But what this says is, it says,
[01:26:51] take the output of that and make it into standard input of this thing.
[01:26:54] Yeah.
[01:27:01] Yeah, something's not right here, though.
[01:27:05] OK, so actually, I don't want to do a line return here.
[01:27:20] I want to do echo-n.
[01:27:21] Wait, why is it doing file descriptor stuff?
[01:27:28] Oh, I'm doing here wrong.
[01:27:31] doing here wrong. Yeah. I mean, there's so many different ways to do this, so let's
[01:27:44] try it this way. Let's pipe this to wc. Okay, that's better, but it's still
[01:27:55] wrong, dash M. Anyway, we got 77. I have a feeling that, wait, this one's 51. Why is
[01:28:07] there so much extra stuff in there? I don't know. I'm going to try it though. Cat dot
[01:28:14] slash maybe here 15. And I just pushed tab and that means it kept me from having to escape
[01:28:23] everything. What else is file directory? Did I type it wrong? Oh, it's file 2. Yeah, I feel like that's
[01:28:39] not it, though. Anyway, back to my original. Let's see. I mean, I was trying to show you some new
[01:28:47] stuff, but I think I'm overdoing it. Let's just go ahead and show you what's in the file and guess.
[01:28:53] So, let's do head one on the file.
[01:28:58] We might have actually filtered out the file that it is.
[01:29:03] These files, these letters are way too big.
[01:29:09] Yeah, I think we ruled out another file that contains it.
[01:29:16] I'm starting to think that there must be a sentence in the file.
[01:29:23] I feel like, what does our thing say?
[01:29:27] The only human readable file in the in here directory.
[01:29:31] It doesn't say it's in a subdirectory, though.
[01:29:36] I think we might be, oh, you know what?
[01:29:38] These are all encoded.
[01:29:39] These are all been encoded.
[01:29:40] We're doing something ahead of time.
[01:29:42] You guys, I totally screwed this up here.
[01:29:46] Because there's probably already
[01:29:51] there's probably already a file here oh my god
[01:29:55] i went way overboard i have a feeling that there's another file in here
[01:30:02] that's human readable am i looking at the wrong one
[01:30:10] let's see the password next level is starting the only human readable file
[01:30:16] in the in here directory.
[01:30:17] But what level am I on?
[01:30:21] Oh, I'm bandit 5.
[01:30:32] So this is to get into bandit 5.
[01:30:34] Am I doing this totally wrong?
[01:30:36] I think I am.
[01:30:38] Yeah, I'm already on bandit 5.
[01:30:42] So that would have been in the bandit 4 directory.
[01:30:46] yeah I mean it was fun everything was really fun but
[01:30:50] from the length of the text files that are in there it's really clear that
[01:30:54] one of those is going to have to be unbin hexed
[01:30:56] it's not in here I'm in the wrong level
[01:31:00] I told you I have performed an off by one error
[01:31:04] I am in bandit 5
[01:31:07] trying to get into bandit 5
[01:31:10] you just did 12 to 13 without making files that's amazing but that's not the point of this
[01:31:19] the point of this for me is to do it the long slow complicated way so people can see
[01:31:24] all the different commands that are available that's why i'm doing it this way this isn't a
[01:31:28] speed run if i was going to speed run this i could do it in what two hours but i don't want
[01:31:34] to speed run it i want to use it as an opportunity and so i don't consider anything that we just
[01:31:39] talked about a loss. But what we did definitely do is the wrong thing. So we're reading the
[01:31:43] instructions for how to get into Bandit 5, which means that we should be on Bandit 4 to do this.
[01:31:49] I'm going to prove it. So like if we go out of Bandit 5 and we go to Bandit 4, because we already
[01:31:57] passed Bandit 5, obviously. So we're going to go to Bandit 4 and we're going to type the password
[01:32:02] it in, which I need to get. Give me a second. Here we go. So, this is the password for five.
[01:32:10] Wait, whoops. How come it didn't work?
[01:32:16] Yeah. Yeah, we already did this.
[01:32:30] Did I miss something in my cut and face?
[01:32:32] I must have.
[01:32:33] Okay.
[01:32:46] Permission denied.
[01:32:47] What?
[01:32:48] That spanned its 5th password?
[01:32:53] Oh, right, right, right.
[01:33:00] I am off by one again.
[01:33:02] Yeah, sorry guys.
[01:33:05] Yeah, I see that in here.
[01:33:16] Yeah.
[01:33:21] Yeah, we did this last time.
[01:33:28] We did this already last time.
[01:33:30] But all the stuff that we did on Bandit 6 applies, but now we know what we have to do.
[01:33:37] We're probably going to have to de-hex one or grep the content of one of them.
[01:33:41] So this one is, yeah.
[01:33:43] So name, we're going to do exec file.
[01:33:48] It's the only human readable file.
[01:33:51] Cat slash.
[01:34:00] And we covered ASCII which we didn't cover last time.
[01:34:21] Or I could have done this.
[01:34:23] C, character, block special, regular file.
[01:34:42] Oh, they don't have text.
[01:34:43] That's a Perl thing.
[01:34:45] Perl has text.
[01:34:46] It just says regular file.
[01:34:50] OK, so we could do t.
[01:34:55] That would give us-- oops-- file.
[01:34:58] They're all files, but they don't have human readable text.
[01:35:00] So that doesn't help us much.
[01:35:03] We still have to do this.
[01:35:04] All right, we're going to have to lock it down.
[01:35:10] I wonder if it says--
[01:35:15] I wonder if it's egrep.
[01:35:20] Does it have boundaries?
[01:35:22] I think that's not going to happen anyway.
[01:35:26] What if we do this?
[01:35:27] Does it have a space?
[01:35:28] Okay.
[01:35:30] How about we just do grub?
[01:35:32] Yeah, it has a space.
[01:35:34] So we have that file.
[01:35:35] And then we need to pipe that to...
[01:35:39] Wait, wait, wait, wait.
[01:35:41] But I'm doing a bunch of fun stuff.
[01:35:50] Should I do some really crazy bash-isms?
[01:36:03] Wait, what?
[01:36:20] I'm actually kind of having fun with this because I can do my other thing.
[01:36:50] we're doing metaphor again yeah we're coming back i'm trying to do it a fun way i'm having
[01:37:04] more fun doing this than i am like helping you look the goal is not to finish bandit
[01:37:08] the goal is to learn how to hack and learn cool command line stuff so what i'm trying to do is
[01:37:15] So I'm trying to strip off that stuff in a fancy way.
[01:37:19] So we already know it's ASCII text.
[01:37:23] And we know how to solve it right now.
[01:37:25] We can just do this.
[01:37:27] We already know this, right?
[01:37:29] So 07.
[01:37:32] In fact, if we tab it out, file 0 0 7.
[01:37:41] All right, so that's the password we got for 5.
[01:37:44] Okay, so let's do five, and let's get on to six.
[01:37:46] I'm sorry for that.
[01:37:46] He did it with one grep.
[01:37:50] What?
[01:37:53] Oh, the other one?
[01:37:55] The six or seven?
[01:37:57] You can pipe it to cut, but I wasn't going to pipe it to cut.
[01:38:01] I was going to...
[01:38:02] Look, there's a lot of ways to do this.
[01:38:05] I mean, you can pipe it to cut.
[01:38:08] You can TR it.
[01:38:09] I was going to do the bash, the built-in bash elimination, the substitution stuff.
[01:38:17] It's really cool.
[01:38:17] But it's kind of convoluted to pull this all into that right now.
[01:38:22] I mean, again, this is super easy with Perl if I was going to do it.
[01:38:26] I would do the A and E, and I would chop.
[01:38:31] This is the same as Auc.
[01:38:33] And I would chop everything from the colon on...
[01:38:38] I would chop everything from the colon on...
[01:38:42] Grip, Grip ASCII...
[01:38:47] Oh, whoops.
[01:38:49] So there's the file.
[01:38:52] And then you can put that entire thing if you really wanted to.
[01:38:56] Watch, watch, watch, watch.
[01:38:59] head dash one we're doing it we're doing bandit the hardest way possible so many ways i know right
[01:39:08] there you go there's the answer yeah and if you want to put that into a variable
[01:39:14] you could say uh password equals and put this all in the line and then you can say echo pw
[01:39:27] whoops echo pw and now you got the password so again i want people to see how to make really fun
[01:39:35] powerful command line terminal stuff and and pipelines and stuff and hopefully some of this
[01:39:39] will will sink in it's not the easiest way to do it by far maybe we should call this
[01:39:45] the world's hardest way to do bandit
[01:39:47] but it's definitely more fun this way all right so we're on four already so let's get on five now
[01:39:57] because i screwed up i'm gonna go copy the thing abandoning around
[01:40:03] i've told everybody openly that the purpose here is learning it's not to do it the quickest
[01:40:10] after you do all of this stuff you might end up with some ways to do it even faster than
[01:40:14] this so um but yeah so all right this is a different level so we're gonna go get the level
[01:40:22] and read about it uh so okay so i guess we want six
[01:40:29] we're like independent five but we want to get the password to go to six
[01:40:34] is that right yeah so we need to change this to six that html
[01:40:39] uh the password the next level is stored somewhere in the in here directory and
[01:40:43] has the following properties human readable 133 bite size and non-executable
[01:40:47] This is definitely, definitely a find command.
[01:40:52] Okay, so, yeah.
[01:40:55] The bite size by itself is all you need.
[01:41:06] It's all you need, but you wouldn't know that.
[01:41:11] I don't, look, all of the stuff that we did the hard way
[01:41:13] by limiting it and showing the file and everything,
[01:41:16] That was all really fun.
[01:41:17] That's not wasted learning.
[01:41:18] So please don't feel like that was a waste.
[01:41:19] But this entire thing can be done right here with the find command.
[01:41:24] Pause the video.
[01:41:26] See if you can figure it out yourself.
[01:41:27] Don't.
[01:41:28] Just watch the answer.
[01:41:29] See if you can figure it out.
[01:41:30] You know how to tell if it's a human readable file.
[01:41:33] We did that already.
[01:41:33] You know how to tell if it's executable.
[01:41:35] It's not executable.
[01:41:37] Right?
[01:41:39] We already have that.
[01:41:39] But this is really the key.
[01:41:41] there's only going to be one file in there that has exactly a 133 bite size. We don't even need
[01:41:47] the other stuff. It's kind of eccentric. It's kind of dross. Didn't work for me.
[01:41:54] We should be able to do that. I mean, even if we don't use find, we could use other ways to
[01:42:01] show file sizes, right? So let's read the find command. And let's actually read it in something
[01:42:11] where we can read it better.
[01:42:13] And we're going to search for size.
[01:42:21] Let's see, OK, there we go, dash size.
[01:42:27] And the size is probably not in bytes.
[01:42:31] That's probably where you had a problem.
[01:42:34] You didn't know there were instructions.
[01:42:40] Well, part of it is to make sure you read the manual.
[01:42:42] So, hard mode.
[01:42:44] Well, you should be doing hard mode.
[01:42:49] You should be doing deathmatch mode, Brad.
[01:42:51] Based on your skills, you should be doing it in deathmatch mode.
[01:42:55] Yeah, so size.
[01:42:57] Okay, you see the size things here?
[01:43:00] Here we go.
[01:43:01] So, 512 blocks.
[01:43:03] So, by default, it's the number of blocks, which is not what we want.
[01:43:08] So we want bytes, which means we have to tell that we want C for bytes.
[01:43:12] Two-byte words, kick-a-bytes.
[01:43:15] We talk megabytes and gigabytes.
[01:43:18] These are all things that you can look at.
[01:43:23] So we already talked about 8 bits to a byte, right?
[01:43:26] But let's talk about the rest of the stuff that's worth going over.
[01:43:30] So 8 bits to a byte, for numbers, there's only 7 in that type of number.
[01:43:39] One of those bits is used for a sign, unless it's an unsigned, which gives it more space, more bits for numbers.
[01:43:46] These are all types that are going to come up in programming over and over again later, so you need to know that.
[01:43:51] And then we have all of these other references.
[01:43:54] So a lot of people will say kilobytes, and they're wrong.
[01:43:57] It's actually kiki bytes.
[01:43:59] It's just 1024 bytes, K-I bytes.
[01:44:02] That's the actual way to say it.
[01:44:04] Nobody says it that way.
[01:44:05] We've all said kilobytes for a long time.
[01:44:09] And the reason for that is because kilobytes,
[01:44:11] strictly speaking, is 1,000 bytes, not 1024 bytes.
[01:44:17] Yeah, and I just want to be sheer.
[01:44:21] If you want to sound like a pedantic jerk,
[01:44:24] actually, it's KikiBytes.
[01:44:27] You can be that guy.
[01:44:29] Otherwise, you could just say K and you'd be fine both ways.
[01:44:33] But if you say kilobytes, you're factually wrong.
[01:44:35] If you want to be the actually that's megabytes, actually that's gigabytes, you need to correct
[01:44:42] your I there and make it into an O into an I.
[01:44:45] You've got it wrong.
[01:44:46] And how many times have people put KB and they're wrong?
[01:44:49] MB is wrong.
[01:44:50] Those are all big.
[01:44:50] Why does this matter?
[01:44:52] Because there are some things that measure in thousands of bits.
[01:44:59] right? So kilobits is a thousand bits. And so when you, when you, it does, it totally matters
[01:45:07] to be precise. And if, if you're talking about networking protocols, if you're in security,
[01:45:13] you need to know exactly how many bits and bytes you have, because if you've, if you haven't,
[01:45:17] if you've allocated the wrong number of bytes, you can produce a memory buffer overflow,
[01:45:22] which is a zero day exploit. And there are 1000 of those in Linux I just found recently.
[01:45:28] So it actually matters because any memory that you have unallocated that you then try
[01:45:38] to stuff into the thing, that gives a hacker an opportunity to use the difference of 24
[01:45:43] bytes to write some code that actually runs in that space when all you're trying to do
[01:45:46] is print a variable.
[01:45:47] So it's a big deal.
[01:45:50] You got to know that stuff.
[01:45:51] I'm glad Brad's here to remind us.
[01:45:53] You know, especially in security, you need to know the number of bits and bytes.
[01:45:58] So now you know, and make sure you put that down someplace.
[01:46:03] But you see down here, so the size we want to get the bytes is we want C. We want C for
[01:46:08] bytes because this thing specifically said 1033 bytes.
[01:46:18] So I have a feeling that the default is blocks, which for some reason, I don't know why, but
[01:46:24] In so many Unix commands, the default size measurement is blocks.
[01:46:27] And that includes listing the ls command and a bunch of things.
[01:46:32] I wonder if they've ever really changed that in Linux.
[01:46:34] I don't know.
[01:46:35] So if you say, okay, so let's do this.
[01:46:39] Let's do find dot, and then we'll just do ls.
[01:46:42] That'll show us the size, okay?
[01:46:44] So you're like, well, what is this number right here?
[01:46:46] Let's just look at the one that's 1033, right?
[01:46:49] Well, no, because why?
[01:46:52] Why is that wrong?
[01:46:55] Right?
[01:46:56] So we know we're going to pipe this some more.
[01:47:00] We just look for the one that's 1033, right?
[01:47:02] What's this?
[01:47:04] 496, 496, 77.
[01:47:06] How are these things this size?
[01:47:08] And by the way, this is a directory.
[01:47:09] Why is it 4096?
[01:47:11] What is that about?
[01:47:12] What is the 77, 268 here?
[01:47:16] What is this date number?
[01:47:18] If you read about the ls command, you can understand all of that.
[01:47:21] Man ls, and it'll show you.
[01:47:23] The find version of ls is largely the same.
[01:47:26] It's not exactly the same.
[01:47:27] But if you tape, I'm going to spend some time just straight up in the ls.
[01:47:30] I've already done it before, but I'm going to do it again.
[01:47:32] So if we go into the in here directory, and we do ls-l, we have here.
[01:47:38] Okay, so let's go into maybe here, 0, 0.
[01:47:41] And ls-l, and you'll see all of this stuff in here.
[01:47:47] what does it mean? Okay, so I'm going to tell you this. We already talked about this. I'm going to
[01:47:53] talk about it again. So these are the permissions for the user, the owner, the group, G, and the
[01:48:01] other O, which is anyone else on the system. And you can do some interesting things combining them.
[01:48:06] Yes, this is the origin of rdbx and my name. And normally over here is a special thing. So if it's
[01:48:11] a directory, it's a D. If it's a character special file, it's something else. So you can say,
[01:48:15] like if you do ls-l and slash proc, you'll see all kinds of interesting things. And let's do,
[01:48:24] see it says a link. This is a symbolic link. It points to something else. Directories, if you go
[01:48:32] into the devices file, device directory, you'll see some super interesting things. You see character
[01:48:38] block devices. Again, these all have different meaning and the numbers over here are different
[01:48:44] depending on what's being listed okay so that is the whirlwind tour of that this is wsl this is
[01:48:52] ssh and demanded yeah running from wsl to yeah ubuntu so uh anyway so then we got all our files
[01:49:01] here um but this is a little bit misleading so this number here is i believe it's blocks
[01:49:11] so in order to get it to be human readable you need to put an h and now you get the number of k
[01:49:19] it is so i think that might have actually been bytes instead of blocks but there are things that
[01:49:25] list as blocks i can't remember what they are right now but as you can see it tells you the
[01:49:29] number of um it tells you the number of bytes and if you want it in k which is what does it say
[01:49:37] KiliBytes, if to be correct, right?
[01:49:42] It's K, but it's not 1,000, it's 1024.
[01:49:45] You know, you can see that.
[01:49:49] Now, you should be able to...
[01:49:53] This actually makes me wonder what the find command does,
[01:49:55] how it's different.
[01:49:56] Okay, so the find command...
[01:50:04] Let's see, file 1 is 1039, file 1 is 1039.
[01:50:08] Okay, so it's the same, whatever that is.
[01:50:10] It could be bytes, it could be bits, I don't know.
[01:50:12] So let's go to find ls, can we do dash h?
[01:50:17] I wonder if that's a thing.
[01:50:18] Maybe I have to do dash h up here.
[01:50:24] I don't know how, I've never done human readable with find.
[01:50:28] I don't know if it's even possible.
[01:50:29] I don't know, I want to find out.
[01:50:34] I don't think it has it.
[01:50:36] Treatment of symbolic symbols.
[01:50:39] Names of files and directions of the first argument.
[01:50:41] Find is a very unique special command.
[01:50:46] It's very powerful, but it doesn't have the ls.
[01:50:48] Another way to do what I'm trying to do is this.
[01:50:52] I could do exec ls-lh on that thing.
[01:51:01] Because anything you can execute, you can do.
[01:51:04] Capital H, it doesn't seem to be the same thing, though.
[01:51:06] That's the same.
[01:51:08] I don't know.
[01:51:09] Let's try.
[01:51:10] No, it changes the predicate.
[01:51:13] That's why I just read that.
[01:51:15] But you can do that.
[01:51:16] You can just execute any command on the file, which we just did.
[01:51:18] So let's go back to spaces in the file name.
[01:51:24] OK, so that doesn't help us much, though, right?
[01:51:27] Because what we need to do is we need to get the actual file size in bytes.
[01:51:32] So let's go back to reading.
[01:51:34] We know it's 1033 bytes in size, and we know it's bytes,
[01:51:38] and we know that the find command will do a size with C as the number.
[01:51:43] Wait, is the C the number of characters or bytes?
[01:51:45] I don't remember.
[01:51:46] Is the C?
[01:51:58] I don't remember which one it was, guys.
[01:52:01] OK, here we go.
[01:52:03] So size n, the file size is less than-- OK,
[01:52:06] so we want 512-byte blocks, C for actual bytes, 2-byte words.
[01:52:11] OK, so we want C for bytes.
[01:52:14] So let's do that.
[01:52:15] Let's go back here.
[01:52:16] Let's do this.
[01:52:20] Let's say-- so we want find dot.
[01:52:22] This gives us everything.
[01:52:23] Oh, we want to come up a level because we
[01:52:25] want to search through everything.
[01:52:27] Find dot, and we get it all, right?
[01:52:30] So we don't need to filter anything else.
[01:52:32] We can just do size 1033c.
[01:52:38] One file right there.
[01:52:39] There you go.
[01:52:41] That's all we needed.
[01:52:43] And if you want to dump out the first line of the file,
[01:52:46] you already know how to do that.
[01:52:47] Head 1.
[01:52:48] Wait, why did I do it?
[01:52:53] Oh, because it's a variable.
[01:52:57] I'd have to do xargs.
[01:53:00] I wonder if that'll work.
[01:53:01] Yeah, that'll work too.
[01:53:02] Okay, so I introduced a new command here,
[01:53:05] which is kind of a sloppy, lazy command.
[01:53:09] But what it does is it takes the standard output
[01:53:15] and turns it into an argument.
[01:53:18] And it's because there was only one line of standard output,
[01:53:21] it was okay to make it into an argument.
[01:53:22] That's what XArgs does.
[01:53:24] And a lot of people use it.
[01:53:26] I don't use it a lot.
[01:53:28] The reason it works so well is because it works in pipelines
[01:53:33] way better than the alternative, which I already showed you.
[01:53:36] So if I wanted to do this not using xargs,
[01:53:39] I would have to do this.
[01:53:42] I would have to say line equals...
[01:53:50] Oh, goddammit.
[01:53:55] This is one of the ways to do it.
[01:53:58] I'd have to capture it in a capture thing.
[01:54:00] And then I'd have to say head dash one.
[01:54:04] You just grep for the 32.
[01:54:10] You just grep to see which one had 32 in it.
[01:54:12] Oh, look at you.
[01:54:13] That's a great solution.
[01:54:15] So one of our veterans just did it
[01:54:17] by grepping the content of the file,
[01:54:19] which is extremely inefficient,
[01:54:21] like crazy ass inefficient
[01:54:23] because every single file had to be traversed entirely
[01:54:26] to produce that result.
[01:54:28] I do not recommend that solution at all.
[01:54:30] You could have just queried.
[01:54:33] I mean, imagine one of the files is a terabyte file,
[01:54:38] and you're gripping through the whole entire thing
[01:54:40] just to look for that one string that's got 32 characters.
[01:54:43] Not my recommendation.
[01:54:45] I think this is probably a better answer.
[01:54:47] Anyway, so now I can do this.
[01:54:50] Wait, no, I can't, because I'm piping it.
[01:54:54] There.
[01:54:57] But that's like a ton of extra work.
[01:54:59] What's easier to do is it's like, oh, right, I actually don't want the standard input.
[01:55:04] Before I was getting it, I want it.
[01:55:06] Okay, we got that.
[01:55:07] But I want the actual input.
[01:55:08] I want to send it.
[01:55:09] So I do xargs.
[01:55:10] And that takes that first line and passes it as an argument to that.
[01:55:15] Now, what if it had had a space in it, right?
[01:55:18] Let's go look for xargs.
[01:55:22] Build a command execution from standard input.
[01:55:24] This manual page, blah, blah, blah.
[01:55:26] So there is-- it takes every single line of standard input
[01:55:30] and turns it into an argument.
[01:55:32] And let's see, up until it reaches the defined limit.
[01:55:36] And so you can have it be only so many lines,
[01:55:40] and one, and two, or whatever.
[01:55:41] The specified command won't be invoked
[01:55:42] as many times as necessary.
[01:55:43] I don't think you have to escape it,
[01:55:46] is what I'm trying to say.
[01:55:47] Like, if it is item is delivered by a special character,
[01:55:56] input, nil terminated, nope.
[01:55:58] Sympathisee, end of file, end of string,
[01:56:02] replace or substance, replace.
[01:56:04] You can do all kinds of fancy things to it
[01:56:06] at the arguments before they get used as arguments.
[01:56:08] To be fair, I don't use this a lot.
[01:56:11] I still do it the hard way,
[01:56:12] but when you're building up a pipeline,
[01:56:15] it's really easy to just add it in there.
[01:56:17] You can also say, I only want the first end lines.
[01:56:21] What I'm trying to look for is if it has a name in it,
[01:56:24] Like if it had a space in it.
[01:56:27] And so let's do that.
[01:56:29] Let's say, let's get rid of our sizing, for example, okay?
[01:56:33] And I actually think this will fail.
[01:56:35] Oh, I guess not.
[01:56:37] Nope, it's doing the whole thing.
[01:56:40] Those are, by the way, those are the first lines.
[01:56:44] That's insane.
[01:56:45] Yeah, some of them were definitely binary.
[01:56:49] Yeah, there's a million different ways to do this,
[01:56:52] but we know the answer now.
[01:56:53] So let's just do our XRs and call it a day.
[01:56:57] That gives us the file.
[01:56:58] And if I had pbcopy on here, or xcopy, I could do this.
[01:57:04] I could pipe that into xcopy, and I would have it.
[01:57:09] You want to see a way I can do this entire thing in one line
[01:57:14] from inside of my notes file?
[01:57:16] Check this out.
[01:57:23] All right, so I want to see if I can do this.
[01:57:30] I'm pushing myself here, guys, so give me a second.
[01:57:35] This will be fun.
[01:57:36] All right, so we know where it's at.
[01:57:39] I want to do the entire thing in one command as a filter command.
[01:57:43] So, okay, so there's the command.
[01:57:53] and then we don't want ssh this time, we want scp.
[01:57:56] No, we do want ssh, but we want dash c.
[01:57:58] We want dash c, and we can do find.dashsize1033c,
[01:58:17] and then pipe that to xargs head-1.
[01:58:30] All right, I'm going to send that whole command to the command line.
[01:58:34] It's going to prompt me for the password.
[01:58:36] Oh, can you provide passwords with SSH on the command line?
[01:58:42] I think you can.
[01:58:42] I don't remember.
[01:58:45] This is really bad practice, don't ever do this.
[01:58:48] But I think you can.
[01:58:49] I think you can pass the password.
[01:58:52] You would never, ever, ever, ever execute the password
[01:58:54] on the command line, because it goes into the history,
[01:58:57] and other people can see it.
[01:59:01] But it's in a file, so it's not much better.
[01:59:03] Yeah, it doesn't have it.
[01:59:11] It just says ssh@-- ssh pass will do it.
[01:59:19] Another thing that will do it is this.
[01:59:22] Watch, yeah, ssh copy ID.
[01:59:41] yeah, ssh copy ID, bandit 5, and then we paste the password.
[02:00:11] permission denied oh that's right we don't have read access to the home directors
[02:00:15] i could put them in the identity file that's a good that's a good idea yeah
[02:00:22] yeah i kind of want to do that um yeah
[02:00:30] yeah i think that's a good idea i think it's a great idea actually
[02:00:36] um i don't normally do that but
[02:00:41] yeah yeah i haven't done that before i want to do that that's that's like way cool
[02:00:49] way of doing it um do i not get hungry i'm like starving we're gonna take a break in a bit
[02:00:57] i i'm just like really motivated um creating because i'm learning a lot here creating
[02:01:06] SSH identity file.
[02:01:07] I don't think there's any place
[02:01:18] in a stitch config that you can put it.
[02:01:19] I don't think you can put the fast word
[02:01:22] with the identities.
[02:01:23] Is it literally,
[02:01:25] is it the .config file?
[02:01:26] That doesn't let you put a password in it,
[02:01:29] has it?
[02:01:29] Today I learned you can put passwords in there.
[02:01:31] Normally I would never do that.
[02:01:33] I did not know that you could do that.
[02:01:36] uh i mean that's where we like put hosts and stuff
[02:01:43] yeah that's a way better way of doing it yeah yeah and then when you do ssh you just point
[02:01:51] at the config file you can actually explicitly find the config file so it logs in every time
[02:01:55] yeah i love this i love this this is like way extra credit y'all but i am totally doing this
[02:02:04] All right, so when you set up SSH,
[02:02:07] SSH is a tool to connect in.
[02:02:09] So configure SSH use custom identity file.
[02:02:12] This is what we're doing.
[02:02:13] SSH won't find it automatically.
[02:02:15] You can either pass it manually or blah.
[02:02:17] So SSH dash I, that's where you give it the key,
[02:02:21] or you can configure above it
[02:02:23] so SSH uses this identity file automatically.
[02:02:25] So identity file, SSH custom key.
[02:02:34] Does the identity file have to be a key value pair?
[02:02:36] Or can it be plain text?
[02:02:38] I have a feeling it can't be.
[02:02:40] Deploy the public key, yeah.
[02:02:44] Because the reason this isn't going to work
[02:02:46] is because we don't have write access to the target.
[02:02:49] The target home directory, which you normally would have.
[02:02:52] That's like not a thing.
[02:02:53] Consider to catch your passwords, yes.
[02:02:57] SSH agent will just remember your passwords every time.
[02:03:00] That's probably the right way to do it
[02:03:01] because then on the first one,
[02:03:02] I remember it from every time after that.
[02:03:04] That's probably the right way to do this
[02:03:07] so that you don't have to keep doing it every time.
[02:03:09] But that's a key value pair as well.
[02:03:13] But it remembers your passphrase
[02:03:16] without it being corrupted or logged into a file someplace.
[02:03:20] I don't think there's a way.
[02:03:22] So there is no way to save a password in an SSI identity file.
[02:03:31] intentionally does not allow you to save passwords so yeah that this this is my experience
[02:03:35] hell no i'm not using one password did you hear about them getting hacked
[02:03:39] like again um open ssh blocks reading passwords from configuration files to prevent plain tech
[02:03:47] credentials that's okay so this is where i was at mentally when when i went into this idea of being
[02:03:54] able to save my password somewhere and have it be used in the login ssh does not want you to do that
[02:04:00] they really don't like you saving your passphrases on disk and um so you could use an ssh passwordless
[02:04:10] key which i've done but in terms of typing in the past the passphrase that goes with the key
[02:04:16] that's been pre-configured it doesn't look like it lets you do that you could do it with ssh agent
[02:04:20] um uh control master auto plus control persist will remember them for as long as a control
[02:04:28] the controller socket exists interesting you can use it ssh agent normally you would but the
[02:04:37] i don't think ssh agent or occur because of the right act you know i should right
[02:04:41] it doesn't need right access to the target i just need to remember the passphrase
[02:04:46] yeah a stitch pass is the tool i can allow yeah i've used ssh pass in the past um
[02:04:54] I think it's probably worth mentioning it doesn't come on the system usually yeah
[02:05:02] use it with the yubi key yeah that I have a yubi key too for the really secure stuff
[02:05:09] the stuff that I have that's like really ultra secure I have a yubi key for logging into this
[02:05:13] but all we're really trying to do here is get get by the necessity to type passphrases after the
[02:05:18] first time and I probably could use an ssh agent for this actually that might be worth doing that's
[02:05:23] the right way to do it. Yeah, let's try it. God, it's been a while since I've done SSH
[02:05:32] agent. So let's go back to our SSH and SSH agent. We're just doing it over the wire,
[02:05:46] bandit and kind of the longest way possible to learn
[02:05:50] stuff. So
[02:05:52] there's an SSH pass. That's a third-party tool, which is awesome.
[02:05:58] I thought SSH
[02:06:02] there it is. Okay.
[02:06:06] SSH is a program to provide private keys used for public
[02:06:10] authentication through use of environment variables and agents can be located automatically.
[02:06:14] So I'm not sure if they're using pubkey, private.
[02:06:20] Let's find out.
[02:06:21] I don't think the bandit's using pubkey authentication.
[02:06:24] I think it's using password-based authentication.
[02:06:26] So I don't think SSH agent's going to help us
[02:06:29] because that doesn't store anything but keys with a passphrase.
[02:06:32] Let me prove that.
[02:06:34] So the way to know that, and this is a very hacker-y thing to do,
[02:06:37] it's very advanced, but you can actually do that connection string
[02:06:40] and add some verbosity to it to see exactly what ssh is doing so we can do
[02:06:47] our same ssh command here but we're gonna add all three v's and we're gonna
[02:06:51] dump every single thing that it does while it does it and this is actually a
[02:06:56] really important tool if you're for anyone whether you're a hacker or not to
[02:07:01] be able to debug why ssh isn't connecting so we see that it says the
[02:07:07] packet, it shows you every single debug step and it's using all the encryption
[02:07:12] algorithms, authentications, it can continue public key password. And by the
[02:07:15] way, eventually you need a post-quantum passphrase or you want to start using
[02:07:25] post-quantum things so that you're not getting owned. It's been in the news all
[02:07:30] over right now. That's what this is right here, SK, EDSA, SHA, NSP2. We won't get into that right now,
[02:07:39] but some of these have been hacked, or allegedly they've been hacked by either quantum, well,
[02:07:46] definitely quantum, but also possibly AI. Authentication to continue pubkey,
[02:07:52] prefer GSAP with MIC, authentication lookup for meaning, prefer keyboard
[02:07:59] interactive password. Okay, so there's all these different ways you can log in.
[02:08:04] Pub/private key encryption means you get a key that's got two parts to it, a
[02:08:10] public one you can share with everybody and a private one that's only you see, and
[02:08:13] you give out the public one to everybody and then they hand it back to you and
[02:08:17] you give them the private and they both encrypt a thing that gives you a
[02:08:20] handshake and that's how you're able to proceed. That's basically pub key cryptography in a nutshell
[02:08:26] and that's everywhere all over but it's definitely an SSH. So actually being prompted to type in a
[02:08:33] password is a very very dangerous old school method of authentication that nobody uses
[02:08:37] but you know something like bandit is more efficient even though they made these really
[02:08:42] long ass passwords. So the authentication says I'm can I do pub key it says it tries pub key and
[02:08:50] fails it says the remaining preferred method is keyboard interactive typing
[02:08:54] the password off key off mode is enabled public key interesting next
[02:09:00] authentication method pub key so it's actually going to try pub key as attempts
[02:09:06] my keys and they're all going to fail pub key prepare done trying my private
[02:09:14] key RDSA no such key so it's doing the right thing as this age is doing the
[02:09:18] thing it's it's prioritizing um you know the key key value exchange um these are shots none of this
[02:09:27] is secret so don't anybody worry and then it's trying to private key again nothing offering a
[02:09:34] public key it's like no don't want any of it that's why it takes so long to ssh by the way
[02:09:38] it's doing all that negotiation using standard ssh stuff and it's like nope
[02:09:41] so it goes all the way to the to the least secure way and there's a private key attempt again
[02:09:50] i say okay the last method we're going to look up uh yeah the last method we're going to look up
[02:09:58] is the password and uh remaining preferred password password authentication method is
[02:10:06] password. So this tells us for sure that SSH tried to do the secure thing first
[02:10:13] and all of a sudden it bailed on everything and it typed in a password. So
[02:10:17] there is no physical way for you to save that password. You have to type that
[02:10:21] password in unless you use a third-party tool like SSH pass, which you I guess you
[02:10:27] could do. I don't have SSH pass. Let me let me let me install SSH pass really
[02:10:34] quick. I'm going to use my agent really quick. Create installer for SSH pass. I want to see
[02:10:50] what my OSC does. You get to see a little bit how I use AI. I have AI only clean up and manage
[02:10:55] my .files, including write my own installers, because I like having control over how I install
[02:11:00] things. And a lot of times when you install something, you don't want to use the installed
[02:11:06] package. It's not the most recent. It's not the least buggy. So I make my own installers.
[02:11:12] And my agent knows how to make installers because it knows me. It's been monitoring my work here
[02:11:18] for a while. It's one of the few times that you have to use a mouse in the terminal, but I just
[02:11:24] accept that uh ssh pass now install so if those of you don't know i'm using open code uh in cloud
[02:11:31] agent mode and paying 20 a month for cloud agent pro so and i'm in my dot files rvx rob slash dot
[02:11:38] go give it a like and a star if you want um ssh now installs on both platforms check okay
[02:11:43] ubuntu i added ssh pass to the app package installer this is ubuntu debian installer stuff
[02:11:48] mac os added it to homebrew this is the advantages of an ai agent it knows me it knows how i like to
[02:11:55] install stuff it updated my docs with a readme uh your ssh your sshh alias reads from the password
[02:12:01] file wait i already had an alias for this and i didn't know it that file should be schmod 600
[02:12:08] with this remember octal this is this is read write and then nothing nothing that's what those
[02:12:14] perms are. And ssh keys are a safer choice. The script header stays the same. If you'd rather
[02:12:18] have a standalone Ubuntu install syspass2, I can add it. I don't need it. I would just run a
[02:12:23] sudo app get installer syspassword. Okay. Looks great. OpenPR. I'm going to copy out this password
[02:12:39] phrase. Yeah, well, I can type that. I don't need to cut and paste that, I guess.
[02:12:44] Well, while my agent is working on that,
[02:12:48] I'm going to go down here
[02:12:51] and I'm going to paste that in
[02:12:54] and type my super ultra secret password.
[02:12:58] Okay, so my video is going to get flagged by my AI
[02:13:07] because I said that.
[02:13:07] It happens all the time.
[02:13:08] That is, when my AI,
[02:13:10] when you're listening to my transcript,
[02:13:11] just know that the password was not insecure.
[02:13:14] There. Now my transcriber AI agent will be fine, hopefully.
[02:13:18] So you open the PR. I can go click on the PR.
[02:13:23] PR is, remember we did GitHub last week?
[02:13:25] GitHub is, it gives me, so my agent created, and it gave everything in here.
[02:13:34] My agent wrote this for me completely, so I can go in and review it.
[02:13:38] This is how work gets done in the modern world.
[02:13:42] install mac install ssh pass so it wrote an installer to use brew gives me a summary of what
[02:13:48] it installed it can use the command dash v brew that's to decide whether it's there or not this
[02:13:52] is how you know if a program exists that is the only way to test that reliably if you want to know
[02:13:58] whether not a program exists but an alias exists then yeah type is the way to do that we'll get
[02:14:04] into that later um echo install ssh pass homebrew is required okay a brew is an install so this just
[02:14:11] checks if brews on. If not, it goes in and installs sshpass on my Mac. Good. How does it install it
[02:14:16] onto Ubuntu or Debian? Anything with apt, which is the package manager for Linux and Unix. I mean
[02:14:23] for Linux, not Unix. Debian. Debian specifically and Debian derivatives, including Kali and Ubuntu.
[02:14:29] Not Red Hat. So sudo apt-get-y says answer yes anytime you're answered. People are asking,
[02:14:35] why is it app-get instead of apt? Read the man page. Oopsie.
[02:14:40] People get this wrong all the time.
[02:14:48] apt, it is intended for end-user interface and enables options better suited for interactive
[02:14:56] usage by default compared to the more specialized apt-get, apt-cache. Basically, you are not
[02:15:03] supposed to do, you're always supposed to do
[02:15:08] apt-get. apt-get does
[02:15:12] not have the interactive element of it. That is why.
[02:15:16] So anyway, we're looking at it here. It added
[02:15:20] to the list of other things that I installed. That's all good. It just added a line.
[02:15:24] That's fine. And then it added my installer to my Mac, and it
[02:15:28] should have added an installer line to, no, it didn't need to.
[02:15:33] It didn't need to add an installer line because it was just part of the other stuff.
[02:15:36] And then in the readme here, it's adding a list to it to my readme file.
[02:15:43] So that looks really good.
[02:15:44] I want to commit that.
[02:15:44] I'm going to click on files changed.
[02:15:46] I would normally submit a review here if I was doing this with other people.
[02:15:51] But I'm just going to have a conversation.
[02:15:53] I can either click Quash and Merge, which is a built-in agent rule,
[02:15:58] or I can actually do it from the command line, and I can just say Merge it.
[02:16:03] merge and that'll go ahead and add it
[02:16:09] and so while that's working i can do the install ssh pass so since that's been added now i could
[02:16:19] actually go here and just install it ssh ssh pass okay so um i don't know how to use ssh pass it's
[02:16:29] ssh pass this manual page documents ssh pass command is the ability to design for running
[02:16:35] ssh using the mode referred to as keyboard interactive password authentication but in
[02:16:40] non-actor mode ssh uses direct tty access to make sure the password is indeed issued by the
[02:16:44] interactive keyboard user ssh pass runs ssh in a dedicated tty fooling it into thinking it is
[02:16:51] getting the password from an interactive user oh boy the ssh people have got to be really angry
[02:16:56] about that. The command to run is specified after sshpass has own options. Typically, it will be
[02:17:03] ssh with arguments, but it can just as well be any other command. The password prompt used by ssh
[02:17:09] is, however, currently hard-coded into sshpass. If no option is given, the sshpass reads the password
[02:17:14] from standard input. The user may give, at most, one alternative source of the password.
[02:17:21] All right, so there's probably an example here.
[02:17:26] Here we go.
[02:17:27] So I'll run SSH pass, SSH.
[02:17:32] I don't know why it puts a different port there.
[02:17:39] That's pretty interesting.
[02:17:40] I think we could just put SSH pass in the front.
[02:17:49] Did I do the .files?
[02:17:50] No.
[02:17:57] No, I watch every single thing that it does.
[02:18:01] I don't let Cloud Run Free in there.
[02:18:02] That's why I looked at every single one of my PR reviews.
[02:18:06] You should, look, if you want to use my .files,
[02:18:09] I have made my .files be more generic than they were before.
[02:18:11] But if you're going to do it, then definitely clone it.
[02:18:14] Clone it and have Cloud look at it and say,
[02:18:16] hey, what can I put into my own .files from?
[02:18:19] here that i might benefit from that's way going to be way better don't fork it um yeah and your
[02:18:27] decision should always be gated behind behind some sort of you know um you know i sometimes run more
[02:18:33] dangerously than other times but this is a thing so anyway that was a lot of work just to just to
[02:18:38] be able to do something cool but i don't regret it let's actually do it let's do the work uh
[02:18:46] why are you still here okay so uh where am i where am i what's my name okay we're doing over
[02:18:56] the wire five yeah it really depends on this absolutely um all right so we already accomplished
[02:19:04] this but i was trying to show you something cool in my files i think i i think i'm i think i killed
[02:19:13] my other window.
[02:19:14] It definitely did.
[02:19:16] Yeah.
[02:19:22] I definitely have my terminal. I'm going to have to
[02:19:25] open a new one. Alright, so I need to open
[02:19:27] a new terminal in...
[02:19:29] Was it notes?
[02:19:30] What was it?
[02:19:33] It's not LearnGameDev.
[02:19:41] It was Bandit Notes.
[02:19:43] all right there we go yeah sorry sorry for that okay so we can do ssh pass now
[02:19:52] and then
[02:19:56] uh oh god is that going to work with xargs because that's like messing with standard input
[02:20:04] oh i'm quickly losing my desire to run this all from a single command
[02:20:10] Actually, OK, we can do that.
[02:20:17] We just can't do it as a filter.
[02:20:20] We can do this entire thing.
[02:20:21] We just can't do it as a filter.
[02:20:24] So yeah, we're going to have to paste the filter.
[02:20:29] It's going to-- whoopsie-daisy.
[02:20:33] I have to put this in quotes, of course.
[02:20:39] Or do I?
[02:20:40] SSH doesn't require -c.
[02:20:42] That's something else.
[02:20:43] OK.
[02:20:47] Oh, no such.
[02:20:56] Let's see.
[02:20:57] Is it not in here file 2 for reading?
[02:21:03] Cannot open for reading no such file.
[02:21:08] What is wrong with my command?
[02:21:09] Refine size to 33.
[02:21:17] X args.
[02:21:18] Oh, I know why.
[02:21:19] Actually, you know what we can do?
[02:21:27] We can do this.
[02:21:30] I don't know how much of this gets passed.
[02:21:32] This is one of those things where what thing is getting passed over.
[02:21:35] It's going to be interesting.
[02:21:37] We don't need XARCs now, because we already have it.
[02:21:42] So we just want the first line.
[02:21:44] But see, that escape sequence is probably
[02:21:46] going to be escaped before it goes across the wire.
[02:21:49] See, I can't see the argument.
[02:21:57] This is fun.
[02:22:07] think I have to use this now I know y'all are thinking I'm crazy here but it's
[02:22:21] fun there we go escape the escape yes GG yo okay now watch now watch this is why
[02:22:35] I did this. I can put this entire thing and I can cat it into pbcopy.
[02:22:44] Watch. Okay, and it didn't print anything, right? But the reason is because I can go here now and I
[02:23:05] can go to six. I can watch this. Bang, bang, PB paste. I don't even need that. I don't
[02:23:16] even need that. I can just paste it. Oops, wrong one. I have two of them. Or I can type
[02:23:22] PB paste. Watch this. Watch this. Watch this. This is so cool. PB paste. Bang, bang. Enter.
[02:23:32] Did I do it too?
[02:23:33] Oh.
[02:23:34] Paste.
[02:23:37] No.
[02:23:37] I'm doing it wrong.
[02:23:39] Okay.
[02:23:40] I can replace this line with the current output.
[02:23:42] Pbpaste.
[02:23:46] There we go.
[02:23:47] So, six dot.
[02:23:49] We got it.
[02:23:51] Okay.
[02:23:51] So, probably time for a break.
[02:23:55] I should save my notes here.
[02:23:59] So ghadd dot, oopsie, that's a git, not gith.
[02:24:08] Ghadd dot, gh, we could do this in one thing.
[02:24:11] Git add dot and git commit dash m latest and git push.
[02:24:23] Or you could just type save.
[02:24:29] What is save? Save is my really lame version of the same thing.
[02:24:35] Gidsave has a little bit of code for you there.
[02:24:42] Bash code.
[02:24:44] All right, so this has been really fun.
[02:24:46] I am going to go ahead and pause the video because I am tired.
[02:24:49] I'm having a blast, though, so I'm going to keep going.
[02:24:51] But I'm going to eat some lunch, and I'm going to come back,
[02:24:55] and we'll be here to finish up some other stuff.
[02:24:59] I can try the trick of echoing the password into SSH command.
[02:25:01] Yeah.
[02:25:04] Yeah, maybe.
[02:25:07] We tried that.
[02:25:07] Wait, does SSH have an interactive?
[02:25:10] No, it's just the identity file.
[02:25:15] I don't think it has an interactive one.
[02:25:17] That was what SSH pass does, as far as I know.
[02:25:20] But yeah, that would be another trick to try.
[02:25:22] Anyway, I'm going to pause the video.
[02:25:24] So we're going to be having fun on Twitch.
[02:25:26] If you're not on Twitch, you're missing out.
[02:25:29] come over to twitch and if you want you can subscribe to me with prime for free you don't
[02:25:35] have to watch the ads or anything i really appreciate it it would help me pay for my time
[02:25:39] and and build up a kingdom of domination in the content
[02:25:46] talk to you in a bit all right so back to today's uh episode i think it's gone pretty long i think
[02:25:55] the video has gone pretty long the recording has gone pretty long but i at least want to do one or
[02:25:58] two more levels before we leave today. Thank you for waiting around while I had lunch.
[02:26:03] Here is the level we just finished. So I'm going to use my U command to edit and go to bandit 7.
[02:26:15] Oops, that's not a thing. It's .html. Okay, so here we go. The password for the next level
[02:26:25] store somewhere on the server has all the following properties owned by bandit user 7
[02:26:29] somewhere on the server is the key here owned by group bandit 6 33 bytes in size this is
[02:26:36] totally wanting us to use find it's basically the same way we just won but in with much more to go
[02:26:45] on than just the 1033 character byte size so um i love that uh the people that made over the wire
[02:26:52] are so into teaching about find
[02:26:55] because it's very, very powerful.
[02:26:57] So we got to get us a shell.
[02:27:02] I think I already closed.
[02:27:05] Did I close my own?
[02:27:06] Where the hell?
[02:27:12] I got to go back to...
[02:27:20] Bandit Notes, there we go.
[02:27:25] All right, so there's my passwords.
[02:27:29] You should not be stealing them, you should get your own.
[02:27:34] And then we're going to go find the ssh command for this, I think it's already in my history.
[02:27:42] So we want to go to Bandit 6 and paste in the password.
[02:27:50] And now we're in six and we can see we've got everything.
[02:27:55] Привет!
[02:27:58] Пароль. Хороший пароль. Спасибо большое.
[02:28:04] My password for signing certs is for...
[02:28:08] All right, so what are we going to do here?
[02:28:10] Well, we've got some options.
[02:28:14] We already know the options here. This is find all the way.
[02:28:17] I don't need to tell you what to do here.
[02:28:19] Just use find and look up the ways to identify the owner, the group, and the size.
[02:28:23] It says somewhere on the server.
[02:28:27] So, somewhere that you can read on the server.
[02:28:32] Is it on this directory?
[02:28:35] Apparently not.
[02:28:36] It is not in that directory.
[02:28:38] So, we have to start from the root directory, which is kind of lame because you don't want
[02:28:46] to be searching the file system, first of all, we want to make sure it's a file. So I think that's
[02:28:52] probably why they had to do those two other criteria in the last one. If you don't remember
[02:28:56] that, let's go back to six really quick. So six had us say, what is it? Human readable, 1033 bytes
[02:29:02] of size and not executable. Okay. So we didn't need any of those. We only needed, well, we needed
[02:29:08] one of them. We needed the 1033 byte size. That was enough. But learning how to do the other two
[02:29:12] are useful to cause find to not take forever traversing the proc file system, which we talked
[02:29:19] about a lot, and the device file system and all that stuff, right? You don't need to traverse all
[02:29:23] those file systems that are virtual, they can't be managed or changed by a user at all. So we need
[02:29:29] to provide those same criteria here. So the first thing is, we're going to start with slash instead
[02:29:37] of dot. Dot is the current directory, slash is the root. And if you ls slash, you can see what's in
[02:29:43] there. You can see what's in there. And we've got symlinks, we've got all kinds of stuff in here,
[02:29:49] and we want to traverse this entire thing. But we don't want to sit around forever. And find
[02:29:54] will do that. It won't go into all of it. So we don't, we might, we can even change the depth of
[02:30:01] of the search.
[02:30:05] But I don't think that's going to be called for just yet.
[02:30:09] So we wanted to find slash type F.
[02:30:11] It's got to be a regular file.
[02:30:15] That means it can't be anything else.
[02:30:17] Type F means it's not executable automatically.
[02:30:21] It needs to be of a certain--
[02:30:24] we don't know the size.
[02:30:27] We already have all this covered.
[02:30:28] So let's go back to seven.
[02:30:29] That's the one we're working on.
[02:30:30] It needs to be owned by user bandit.
[02:30:32] That's easy.
[02:30:33] So user bandit seven.
[02:30:39] It needs to be owned by user bandit seven.
[02:30:42] It needs to be group unit six.
[02:30:43] So what they're trying to teach you here
[02:30:45] is that even though a file is owned by somebody,
[02:30:49] if the permissions on the file have group ownership
[02:30:53] and both of you are in the group, then you both
[02:30:55] can see the file.
[02:30:57] I mean, it goes without saying, but I said it.
[02:30:59] So bandit 6, and 33 bytes in size.
[02:31:07] So again, we could have done this entire thing
[02:31:11] by just searching for byte size.
[02:31:12] I mean, I almost wonder if that was faster.
[02:31:20] You guys want to try it that way?
[02:31:23] We've got the one typed out.
[02:31:24] Let's type it out anyway.
[02:31:26] So, dash size, that type band is six, Bradet.
[02:31:31] It's a stupid keyboard.
[02:31:34] I hate this keyboard, but all the kids love
[02:31:38] the clickety-clack RGB keyboards.
[02:31:40] Size 33C.
[02:31:46] And, I mean, you know what to do after this.
[02:31:56] All right. So this is one of the most annoying things about FIND. I'm glad you guys got to see
[02:32:01] this. FIND automatically prints all this error stuff if it doesn't have permissions. And it's
[02:32:07] pain in the butt. And we already talked about redirecting. We already talked about file
[02:32:10] descriptors 0, 1, and 2. 0 is standard input. 1 is standard output. 3 is standard error.
[02:32:16] And they all have symbolic links pointing to that. We talked about that extensively
[02:32:21] earlier in the stream.
[02:32:22] And we're now going to,
[02:32:24] this is a really common thing.
[02:32:26] You can almost make an alias for it
[02:32:28] if it wasn't so involved.
[02:32:29] But we're going to redirect
[02:32:30] standard error,
[02:32:33] which is two.
[02:32:35] And we're going to redirect that
[02:32:37] to the trash,
[02:32:38] which is called dev null.
[02:32:39] Insert sudo on dev null.
[02:32:42] Insert joke from sudo about dev null.
[02:32:51] If you don't know about sudo, I'm going to inform you.
[02:32:53] Wait.
[02:32:57] XK.
[02:33:04] Dependency.
[02:33:09] Oh, no, this is a different one.
[02:33:18] If you don't know about XKCD and you want to be a hacker or a tech person of any kind
[02:33:23] and you don't know what XKCD is, people will laugh at you.
[02:33:26] So go laugh your ass off at it.
[02:33:30] It's worth noting that Tim Berners-Lee believes that XKCD is one of the,
[02:33:35] he didn't say by name, but it's one of the best mechanisms.
[02:33:39] This is how the internet was intended to be used.
[02:33:41] It wasn't intended for URLs to have big, long strings in them.
[02:33:44] And he talks about that in his commentary about how bad the web has become.
[02:33:50] So because hyperlinks break immediately because people change the title
[02:33:54] and they put the title on the URL, which is completely ass-backwards dumb.
[02:33:58] And it was never intended to be, but it was allowed.
[02:34:01] Therefore, it happened like Blink and everything else that destroyed the web.
[02:34:05] Anyway, you can go look at this.
[02:34:10] I'm trying to find the one.
[02:34:12] There's something about your opinions go to Devnall.
[02:34:15] I think it might be a t-shirt.
[02:34:18] It might be a Devnall.
[02:34:25] This is like an insider joke.
[02:34:27] Unsolicited opinion goes to Devnall.
[02:34:31] Catcom has script-eye contrary opinions set to Devnall.
[02:34:41] Yeah, there's so many jokes about this.
[02:34:43] So it's called the Bitbucket.
[02:34:46] It's the trash.
[02:34:48] It's a device that doesn't mean anything.
[02:34:51] It automatically discards everything that gets sent to it.
[02:34:53] And the black hole of Linux.
[02:34:58] Anyway, enough of that.
[02:35:01] So that's what we're doing.
[02:35:04] We're sending all of those error messages to the Bitbucket.
[02:35:07] And you see how it says two here, not one.
[02:35:10] if it said one what would it be you can probably guess right and never zero all right so once we
[02:35:19] get rid of all the errors we get to see that there's actually only one line there and it found
[02:35:23] it pretty damn fast let's see if it would have found it found it with just the size parameter
[02:35:28] i'm really curious nope way too many files of the same size we probably could have guessed it but
[02:35:38] that really isolated it down. All right. So now we want to see the first line.
[02:35:46] XR, you know, the drill. Oh my God, Robert. It's a stupid humor. Empty your bit bucket.
[02:36:03] Okay, so now what?
[02:36:08] I'm going to copy and paste that and save some time here
[02:36:13] because I know you guys are getting...
[02:36:15] Your patience is being tested by my continuous commentary.
[02:36:23] I think I've exceeded your patience.
[02:36:25] The whole goal of this is to get you to learn something
[02:36:28] and not necessarily to win the hacking thing
[02:36:33] as fast as possible.
[02:36:33] So I hope you've been somewhat permissive
[02:36:36] in your, you know, while you wait for me.
[02:36:41] But let's knock a couple of these out really quick.
[02:36:43] All right, so now we need to go to seven, obviously.
[02:36:47] I've already got the password in my buffer,
[02:36:50] so I'm going to paste it.
[02:36:51] And now we are in seven.
[02:36:54] Let's go read about seven.
[02:36:57] Here we go.
[02:36:58] We'll change the URL to be 8.
[02:37:00] And the password for the next level is stored in the file called data.txt next to the word millionth.
[02:37:07] The next level is stored in the file data.txt next to the word millionth.
[02:37:13] Okay, so they obviously want us to use grep.
[02:37:15] In fact, they are searching to a whole bunch of other things we're going to be doing.
[02:37:20] We're dealing with actual files and file types.
[02:37:23] We've already talked about grep, and we didn't have any veteran.
[02:37:27] tell me the origin of the word grep yet in the chat. Uh, if a veteran is bored and wants to help
[02:37:32] out, see if you can put in the chat the origin or in the comments, the origin of the word grep.
[02:37:39] It actually has a meaning, um, that Hernigan explains. So it's kind of fun. Uh, at this time,
[02:37:47] you'll also probably want to man page all of this stuff. Um, I mean, if I, if I was doing this and I
[02:37:52] was brand new to it, I would have to man page the whole thing. We already know, man, we know what
[02:37:56] that is. Let's mount grep and see what that is. Grep, grep, print lines that match a pattern.
[02:38:01] So it's looking for a pattern. What type of pattern? That's a big, big conversation. There's
[02:38:08] no less than six different types of pattern matching you can do in Unix and Linux, and we
[02:38:14] will get there, right? That's why there's so many different types of grep, e-grep, f-grep, r-grep.
[02:38:19] It's also the reason the Perl programming language was created in part, which we'll also talk about
[02:38:24] as we get into it. So the next command is sort. Sort does exactly what it does. It takes every
[02:38:33] single line, resorts them, and puts them in a different order, which is actually really cool
[02:38:40] when you're dealing with files. So we got a file here. Let's put some random stuff in a file.
[02:38:53] Let's say we wanted to have all of that sorted, right?
[02:38:56] Well, using VI, you can do the bang G.
[02:39:01] That's a magic wand, I call it.
[02:39:03] But what that says is send everything from the line I'm on dot comma to the end of the file
[02:39:12] and send it to the following command.
[02:39:14] Well, I want to send it to sort.
[02:39:16] And then anytime you do this, it replaces those lines with the output of the program.
[02:39:21] allows you to transform stuff in the file while you're working with it.
[02:39:26] So you send it to sort, and boom, it sorts the file, right?
[02:39:29] Again, you could send it to, you could send,
[02:39:34] you can use this with anything.
[02:39:39] You get up here, bang, G.
[02:39:42] Actually, you can do bang, left bracket, left curly brace.
[02:39:46] That does the current, everything up to the next blank line.
[02:39:49] I can send that to BC and add, whoops, is it DC or BC?
[02:39:54] I always forget.
[02:39:55] I am not doing well.
[02:40:00] What's my problem?
[02:40:02] What's my problem?
[02:40:04] Oh, there's, I made the total command.
[02:40:11] There you go.
[02:40:11] So there's your total.
[02:40:12] It just adds them all up and gives you total.
[02:40:15] I do need an app, Mark.
[02:40:19] The peanut gallery, I gave him an inch.
[02:40:24] OK, so that's what sort does.
[02:40:25] What does unique do?
[02:40:27] Unique does unique things.
[02:40:28] Unique makes everything unique.
[02:40:34] And there's all kinds of extra stuff you can do.
[02:40:36] Nobody ever does that.
[02:40:37] OK, don't.
[02:40:41] So temp foo again.
[02:40:44] So let's say, let's put an extra blank.
[02:40:50] All right, now we're going to run it through the same filter.
[02:40:53] And we're going to do unique.
[02:40:55] And you see it gives us all the unique lines, right?
[02:40:59] If you add a dash C, unique dash C, it will count the lines.
[02:41:06] And say I have four of these.
[02:41:08] Now, what you can do with that is you can organize it.
[02:41:10] So you can actually count the lines
[02:41:13] and then sort by the number.
[02:41:16] Really common to do this, especially when
[02:41:17] looking for disk utilization and stuff.
[02:41:20] So you'll say, OK, I want all the unique, dash C,
[02:41:25] and then I want to sort those.
[02:41:28] You know, it puts the 4 on the back.
[02:41:30] Oh, I want it to go in the other direction.
[02:41:31] OK, let's do that.
[02:41:33] I'm going to say unique, dash C, sort, dash R, I think.
[02:41:39] There you go.
[02:41:40] So you have your big offender.
[02:41:42] This looks like it doesn't have much usage,
[02:41:45] but I guarantee you it does, especially when you're
[02:41:47] using disk utilization.
[02:41:48] So if you want to see all the big files in there,
[02:41:52] you want to find the biggest file,
[02:41:53] you can probably make the own command just knowing that.
[02:41:56] So you can count the file that has the biggest size
[02:41:58] and then do the sort, et cetera.
[02:42:02] So that's what that's used to about.
[02:42:03] Strings, what does strings do?
[02:42:05] Strings will give you all the strings in a binary file.
[02:42:08] So, man, strings.
[02:42:08] Strings is one of the fastest and easiest ways
[02:42:14] to hack a stupid programmer's program.
[02:42:17] There are programmers out there,
[02:42:19] I know this because I've seen it in the wild.
[02:42:22] I've seen code like this in the wild,
[02:42:24] who think that their compiled C code
[02:42:27] is obfuscated enough that nobody will see
[02:42:30] their password that they have hard-coded
[02:42:31] into the binary.
[02:42:32] And they'll obfuscate it,
[02:42:34] they'll bin hex it and stuff,
[02:42:36] which we're going to talk about,
[02:42:37] and they'll think that nobody's going to find it.
[02:42:38] They will find it.
[02:42:40] I guarantee you they will find it.
[02:42:41] Especially now in the age of AI, it's like trivial, five-second hack.
[02:42:46] So don't do that stupid stuff.
[02:42:49] And don't win a Darwin Award.
[02:42:54] So anyway, I'm trying to find one that we can do this on that's binary.
[02:42:59] Let's take the ls command.
[02:43:01] Okay, so ls, where does ls live?
[02:43:03] What type of file is ls?
[02:43:06] file, which ls, okay, so it's a symlink, okay, well, then we need to have it, we need to
[02:43:14] do a symbolic link to libcargo coreutils ls, how about we use a different file, how about
[02:43:22] bash, which bash, that's also probably a symbolic link, type, which bash is userbin bash, how
[02:43:32] about type is userbinbash.
[02:43:38] Userbinbash is userbinbash.
[02:43:41] OK, that's good.
[02:43:42] That means it's an actual file.
[02:43:43] OK, now watch.
[02:43:44] Let's try to open userbinbash with VI or something.
[02:43:47] You can binbash.
[02:43:52] Ah, I cannot type on this keyboard, I swear.
[02:43:56] OK, so this is one of the reasons to use VI.
[02:43:59] There's other editors that will open binary files.
[02:44:02] You can already see through here that there are strings in here.
[02:44:06] So this is the computer terminal's best try to show the file.
[02:44:09] And by the way, if this is a readable file,
[02:44:12] you can screw your binaries up by typing anything in here.
[02:44:15] So be careful.
[02:44:16] If you don't want a chance--
[02:44:17] OK, it does say read-only here, RO.
[02:44:20] You can open VI in read-only mode using Vue instead of VI.
[02:44:25] So you can see it's an Elf binary.
[02:44:27] So there's a byte at the very beginning, and then there's the word ELF.
[02:44:34] And that means that it tells the interpreter or the operating system
[02:44:37] that everything else in there is binary, and it knows what to do with it.
[02:44:39] It's an ELF binary.
[02:44:40] But you can see already that there are strings in here, right?
[02:44:42] So if you wanted to get all those strings out, how would you do it?
[02:44:45] Strings.
[02:44:46] There's every single string that has been used in the program,
[02:44:51] including the one we just saw.
[02:44:52] So there's two ways for you to get the strings in there,
[02:44:56] And I guarantee you, you will find a password at some point in there.
[02:45:00] All the variable names will be there.
[02:45:01] You can compile a code that's obfuscated so that strings doesn't work as easily.
[02:45:07] Go and Rust are really good at doing that.
[02:45:09] So just putting that out there.
[02:45:12] And so, yeah.
[02:45:15] So strings, let's just see the strings inside a binary file.
[02:45:18] Base64, we talked about bases already.
[02:45:21] Base2 is what?
[02:45:22] Binary.
[02:45:22] Base10 is decimal.
[02:45:24] base 8 is octal, base 16 is hexadecimal, and base 64.
[02:45:30] That means imagine a world where you have 64 digits
[02:45:36] to represent anything.
[02:45:39] And so what this does is this allows binary data
[02:45:43] to be displayed in base 64.
[02:45:48] So the base 64-- yeah, you can actually
[02:45:51] Search for this man, base 64.
[02:45:53] So that means that we have 64 individual digits that represent 8 bits of different combinations.
[02:46:10] Okay?
[02:46:11] So why does that matter?
[02:46:14] Because as long as those digits are from the ASCII character set, which we covered already,
[02:46:20] they can represent binary data arbitrarily.
[02:46:24] So anytime you send an email that's got a binary in it,
[02:46:27] email is text only.
[02:46:29] You might not know it, but under the hood,
[02:46:32] every single thing that gets transferred over an email,
[02:46:35] or a webpage for that matter, is text.
[02:46:37] In fact, text is king everywhere.
[02:46:40] And so anytime you're sending binary data anywhere,
[02:46:43] that data gets converted,
[02:46:44] almost always gets converted into text.
[02:46:48] And that text, the format to store that text, is almost always base 64.
[02:46:52] So you might be asking, well, how do you come up with 64 digits?
[02:46:58] It was hard enough to come up with 16 digits.
[02:47:00] It's the same way.
[02:47:01] How did they do it?
[02:47:02] So when they did 16 digits, they got to 9.
[02:47:05] They ran out of digits.
[02:47:06] So they said A, B, C, D, E, F.
[02:47:07] Right?
[02:47:08] So base 64 follows the same idea, but it uses the entire alphabet and then some.
[02:47:16] In fact, if you go look at it, you can see it.
[02:47:18] and so let's say I want to see something base 64 digits so here's base 64 let's see if it has an
[02:47:35] info on this I'm trying to find the actual table okay here we go so you know here we go here we go
[02:47:47] So we have the full uppercase alphabet, we have the full lowercase alphabet, we have
[02:48:00] numbers, which is weird because the numbers don't represent the numbers themselves.
[02:48:06] So if you see a 1 in binhex, it does not mean a one digit, a one number.
[02:48:12] Oh, did you find some?
[02:48:14] Oh, look at that.
[02:48:17] And, yeah, so a lot of times when you see any type of random number generation and stuff
[02:48:26] like that, it's almost always in bin hex.
[02:48:29] And sometimes they'll put dashes in it, that's called a UUID, which is just bin hex binary
[02:48:32] data that's been randomly generated and then put together in a format.
[02:48:35] So anytime you see like a key, it's really just a way of representing binary data, a
[02:48:42] lot of it.
[02:48:43] um and so the slash 63 is kind of special um yeah plus is kind of special and the slash is kind of
[02:48:50] special i won't get into that right now but um password generators use this a lot yep you'll
[02:48:57] notice though that they don't have punctuation in there other than a plus and a slash so it's
[02:49:04] you know the 26 letters of the english alphabet times two plus a couple more and that gives us
[02:49:11] this gives us base64. Base64 URL encoding replaces plus with a dash and slash with underscore to make
[02:49:22] the encoding string HTTP safe. I didn't know that. So there's apparently another standard called
[02:49:26] base64 URL that this is a dash and this is an underscore. Very cool. So anyway, that's base64.
[02:49:34] And why does it matter? Because lots of stuff is written in base64. And as I already said,
[02:49:39] And you can make-- you can actually-- we'll play with the Base64.
[02:49:43] You can use -d to decode it, or you can encode it.
[02:49:47] And you can use the same sorts of things.
[02:49:48] So echo hello world to Base64, and you get that.
[02:49:56] So that is the representation of the binary data
[02:49:59] of the world hello world.
[02:50:00] And if you wanted to decode that, you could.
[02:50:06] I mean, send it to base64.decode-d, and that'll un-code it.
[02:50:13] OK, and we already know we're going to run into these,
[02:50:15] because we went into one of the directories kind of earlier.
[02:50:19] OK, so that's base64.
[02:50:21] What does tr do?
[02:50:22] tr is-- I don't use tr.
[02:50:24] Some people use it.
[02:50:26] tr translates one character for another one in exactly one spot.
[02:50:31] And that's almost always the only way you would ever use it.
[02:50:36] you can use squeeze and other things that will like it's a transformation thing it transforms
[02:50:42] um it says translate or delete characters so like if you wanted to delete all the spaces
[02:50:46] in something you can do it that way um i don't use tr almost at all i use regular expressions
[02:50:52] with pearl almost entirely it's way way more powerful uh tar you probably know about if you
[02:50:58] have been on the internet at all and you've done anything with with downloading stuff you know that
[02:51:04] tar gzip bzip2 are are ways to compress files tar stands for tape archive because the original format
[02:51:11] for tar was to write two tapes and it was to write out to the tapes just in an organized way so you
[02:51:18] can take an entire file system with its permissions and ownerships and everything and remember all of
[02:51:23] that and write that to tape so that when you restore it from tape you get all of it back
[02:51:27] the group ownership that you know which is a number and uh um you know the permissions and
[02:51:34] everything um tar it does not compress a file tar is designed to organize a bunch of files
[02:51:42] in a relation in a file system like representation into something that could go universally onto tape
[02:51:49] and then come back out but you can also just write to a file called dot tar and that is the
[02:51:54] same exact file that would have been written to a tar but tape archive in the 70s and then you take
[02:51:59] that that that thing and then you zip it up you zip it up and that compresses it by taking all
[02:52:05] the extraneous data that doesn't need to be there and at bzip is a more efficient gzip and you'll
[02:52:11] see files that end in dot tgz dot tbz or whatever and and it's so common to do compression and tar
[02:52:19] these days that both the suffixes will be combined, usually, instead of .tar.gz.
[02:52:23] And you'll also see most tar commands have automatically built-in decompression,
[02:52:32] so especially in Linux. So if you go man tar, you'll see there are different tar styles.
[02:52:43] bzip i think bzip is j yeah so filter the archive through bzip 2 through xz which is really great
[02:52:51] um xz will undo anything by the way it's a really cool tool that's been included everywhere now
[02:52:57] and then you have the old ones you have gzip and have the old old school compressed which
[02:53:05] nobody uses anymore so that's all related to compression um and then xxd now this one is
[02:53:13] very, very special and near and dear to the hearts of hackers far and wide. Because why?
[02:53:20] This will show you a hexadecimal dump of a file. So it takes any file and converts it into a
[02:53:33] hexadecimal dump in binary. We're talking about binary. And it will go to and from binary.
[02:53:42] and the reason people like this is because it oh i just got ding-donged i'm gonna pause for a second
[02:53:49] guys just say amazon guy i think he knows me though i hope i hope that's okay anyway he smiled
[02:53:57] really big but that's just me because he's a really nice amazon guy um okay so if there's no
[02:54:01] so what does xxd do xxd is you remember that thing with strings where you can see the strings in a
[02:54:08] file yeah and so that's pretty funny um so uh it is a really good way of seeing the actual binary
[02:54:25] code and this is important because if you're gonna sometimes you can find the entrance to
[02:54:32] a function or you can find a place inside of the file to do nefarious things, which I hope to get
[02:54:40] to eventually. I have spent a long time since I've done an overflow. I mean, like really long. So it
[02:54:47] would be fun to get back into that. And so anyway, that's what we're going to do. So UUNcode and UUD
[02:54:55] code allows the transmission of binary data in MailSafe ASCII representation. UU, actually I
[02:55:00] I forgot, base64 is not the same as UU encoding.
[02:55:04] It's similar.
[02:55:05] I think it uses the same.
[02:55:06] Am I mixing those two up?
[02:55:08] I think I am.
[02:55:10] Is UU encode the same as base64?
[02:55:15] Oh, that's right.
[02:55:29] It has the whole begin stuff.
[02:55:31] Yeah.
[02:55:33] Support-sham, which is basically supports that body inside of begin-basics work.
[02:55:39] Yeah.
[02:55:39] So UU encoding is for the old school UU news groups.
[02:55:43] So it is kind of like mail.
[02:55:45] But it does, if it's a binary file, it will still do base64,
[02:55:49] but it'll have headers and stuff around it.
[02:55:51] So, yeah.
[02:55:54] So that makes a lot of sense.
[02:55:56] Okay.
[02:55:59] All right.
[02:56:01] So those are the tools.
[02:56:03] We've gone through the tools now.
[02:56:04] So we can actually try to do it.
[02:56:07] And we are on here, on this one.
[02:56:10] We've got our notes.
[02:56:11] Wait, did I disconnect?
[02:56:13] Oops, I disconnected somehow.
[02:56:14] I got kicked out.
[02:56:16] I didn't do anything fast enough.
[02:56:18] I didn't operate fast enough, apparently.
[02:56:22] All right, so we have a data.txt file.
[02:56:23] So let's see, file data.txt.
[02:56:29] And we see it's Unicode text, so it should be readable.
[02:56:34] Yep, here we have a bunch.
[02:56:36] This is a simulated password file.
[02:56:38] You can see it's all encoded, and it's all base64.
[02:56:42] So they want us to undo a line of that.
[02:56:48] Actually, let's do this.
[02:56:49] set-ovi mode.
[02:56:51] We're going to head -1 data.txt.
[02:56:54] I just want to show you this.
[02:56:56] And then let's split it in half.
[02:56:59] Let's send that to--
[02:57:01] we just want the second half, right?
[02:57:04] So there's a whole bunch of ways to do this.
[02:57:08] The standard way most people will do is awk.
[02:57:10] This is like one of the one things--
[02:57:12] there are people who don't know anything about awk
[02:57:13] except for this command.
[02:57:15] So they'll do print $2 and raise your hand if that's the only AUK you know for splitting lines.
[02:57:26] I swear, I've run into people that's the only AUK that they know.
[02:57:32] But it's actually really, really, AUK is extremely powerful.
[02:57:36] It actually stands for something that I don't know.
[02:57:39] It doesn't say to use AUK, but AUK is, it sends every line and it makes a transformation.
[02:57:44] you can do the same thing in Perl uh hey thanks talisman so you can do Perl here this says print
[02:57:52] dollar two that's the second uh field so the first field is one second field is two you can do the
[02:57:57] same thing in in many other ways um I think tr would be another way to split I think you could
[02:58:03] actually do uh I mean that's that's the way you're going to encounter everywhere but in Perl you can
[02:58:10] do it too actually the thing is crazy is the Perl binary is actually smaller than the oc binary and
[02:58:14] And it does at least 100 times more than AUK better.
[02:58:18] So guys, learn Perl, especially if you're going to be a hacker.
[02:58:21] If you're going to be a hacker, it's so much more powerful.
[02:58:24] And so what we can do here is we can do the A and E,
[02:58:28] and that will split everything.
[02:58:31] And then we can say print F. It's a little bit different.
[02:58:36] We need to do F1, I think.
[02:58:38] Yeah, there we go.
[02:58:42] We get the same thing.
[02:58:43] So you notice it doesn't put the end line on there.
[02:58:45] And that's good, because we don't want the new line.
[02:58:48] We don't want the new line.
[02:58:49] We want that.
[02:58:50] And we want to put that whole thing into a variable, right?
[02:58:55] So how do we put that into a variable?
[02:58:59] Well, well, there's lots of ways.
[02:59:02] But OK, here's something else we can do.
[02:59:05] If we just want to get those lines from the file,
[02:59:08] we can drop the standard input stuff to Perl.
[02:59:11] and we can just say, I want data.txt, learn m4, oh my gosh, yeah, oh, okay, you see what
[02:59:21] it did there, though, oh my god, I think I broke it, it's a big file, y'all, I did, I
[02:59:32] broke it, I was not expecting the file to be that long, how big is this file, 4 megabytes,
[02:59:41] Well, that's not too bad.
[02:59:43] All right, so actually, I forgot to do the backslash in.
[02:59:46] So let's do that.
[02:59:46] Actually, can I use say here?
[02:59:55] Say is a relatively new addition.
[03:00:00] We probably can't.
[03:00:01] No, we can't.
[03:00:04] Perl does not print new lines unless you tell it to.
[03:00:08] Yeah.
[03:00:09] So this has got to be this right here.
[03:00:14] There we go.
[03:00:15] So there's a lot of them.
[03:00:18] Yeah, you can use Python here.
[03:00:20] A lot of people use Python.
[03:00:20] Python is way worse than Perl for this stuff.
[03:00:24] Try the same thing with Python on the single command line.
[03:00:29] In fact, let's ask my AI what it would do.
[03:00:33] Python is a great language to learn for hacking, for sure.
[03:00:35] There's a lot of stuff written in Python,
[03:00:37] Mostly because the people who write are script kitties,
[03:00:40] and they don't understand Perl.
[03:00:43] You couldn't write this in Bash.
[03:00:44] I mean, you could.
[03:00:49] OK, you want to write this in Bash?
[03:00:50] Let's do it in Bash.
[03:00:51] OK, I'll show you.
[03:00:53] I'll show you how to write this in Bash.
[03:00:56] So to do the same thing in Bash, we could loop through it.
[03:01:03] Well, first of all, you're not supposed
[03:01:05] to have to do any of this, right?
[03:01:07] next to the word millionth.
[03:01:10] You see this right here?
[03:01:10] It's next to the word millionth.
[03:01:13] So already we're taking way too long.
[03:01:17] Let's do, okay, so let's do this.
[03:01:19] Grep millionth.
[03:01:22] This is a no-brainer, right?
[03:01:24] Did I spell it right?
[03:01:28] No, I did not.
[03:01:30] All right, so that was pretty damn fast, right?
[03:01:35] I thought we were going to have to do a context and get like two or three lines around it.
[03:01:38] We're not.
[03:01:39] We just grabbed our first one.
[03:01:40] So we didn't need to do all that stuff.
[03:01:42] So we're going to get millionth out of there.
[03:01:43] We got that.
[03:01:44] Now we just need the second one, right?
[03:01:46] Well, check this.
[03:01:48] So we know it's the first one.
[03:01:49] So now we can actually use some really powerful bash stuff.
[03:01:51] And they're not going to teach you this anywhere.
[03:01:54] I haven't seen this stuff taught anywhere but the bash man page.
[03:01:57] So we're going to use, I'm going to teach you the right name here.
[03:02:05] I think it's parameter expansion.
[03:02:08] Again, people, read the man page.
[03:02:14] I'm telling you.
[03:02:16] We're going to do parameter expansion.
[03:02:22] No, parameter expansion is different.
[03:02:23] No, it's not.
[03:02:24] This is.
[03:02:24] All right, parameter expansion.
[03:02:27] So this is like a variable, right?
[03:02:30] But you can do stuff to it.
[03:02:31] You can actually take the baseline parameter after it's been that.
[03:02:34] You can't have a parameter until it's been defined, in this case, a variable.
[03:02:37] So you need like line or something.
[03:02:39] And then you can do stuff to it without said and without awk, which all invoke a separate
[03:02:44] subshell, which is completely unnecessary and inefficient if you know how to do parameter
[03:02:49] expansion.
[03:02:50] But parameter expansion is a little bit harder to get your head around because it's yet another
[03:02:55] language and a way to manipulate things.
[03:02:57] So here we go.
[03:02:58] Here's all the different ways to do parameter expansion.
[03:03:01] Give something a default value.
[03:03:02] It's really important that you understand this.
[03:03:04] Because if you have your agentic AI write a script for you,
[03:03:07] I guarantee it will use parameter expansion to set defaults.
[03:03:11] I've seen it happen so many times.
[03:03:12] So you need to understand this stuff
[03:03:14] in order to understand what your agentic AI is doing.
[03:03:18] If you want to assign it a default value,
[03:03:20] you can say use this default value.
[03:03:21] If the parameter is unset or null,
[03:03:23] the expansion of the word is substituted.
[03:03:26] So if it's unset or null, do this.
[03:03:28] Otherwise, the parameter is substituted.
[03:03:29] If the parameter is unset or null,
[03:03:31] the expansion of the word is assigned to parameter, and the expansion is final version of that
[03:03:36] parameter. So this gives you the name of another parameter. And this one is like display error.
[03:03:44] Nobody does this, but if somebody goes to use this variable and it hasn't been set,
[03:03:49] it will generate an error instead. But I haven't seen that in a while.
[03:03:52] If the parameter is null or unset, nothing is substituted. Otherwise,
[03:03:56] the expansion of the word is substituted. The value of parameter is not.
[03:04:01] Okay, so there's a bunch of these, but this is the one I want to talk to you about.
[03:04:05] See how it says substring expansion?
[03:04:06] Expands up to the length of characters.
[03:04:09] So if you know exactly how much of that data you want to get rid of, in our case, millions,
[03:04:16] we could see how long that is and delete all that stuff.
[03:04:19] Then you could use that exact one.
[03:04:21] If you want to do, they're missing a whole bunch of them.
[03:04:27] OK, so this is variable name matching.
[03:04:31] So that's basically referring to the variable that's
[03:04:36] got that particular prefix.
[03:04:38] This is a really big thing.
[03:04:40] OK, so here's the stuff I was looking for.
[03:04:42] If you want the length of a parameter, there you go.
[03:04:44] That'll actually count up how long it is.
[03:04:45] Watch this.
[03:04:46] Watch this.
[03:04:47] You want to count how long a thing is.
[03:04:48] Remember we did WC before and then sub-execute it as a command.
[03:04:51] You don't need to do that.
[03:04:53] You can do this.
[03:04:53] You can put all of this into a line.
[03:04:57] And then you can actually echo a dollar line--
[03:05:05] I mean, a hashtag line.
[03:05:08] And it tells you how long-- well, what am I doing wrong?
[03:05:13] Did I know how to export it?
[03:05:13] Oh, I guess I need to have--
[03:05:22] didn't think I did. There we go. So that's 42 characters long. Dale, how you doing? Thanks for
[03:05:30] the sub. So that, there you go, that's 42 characters, right? But we can use our other
[03:05:36] parameter expansion here. So what we can do here is we can say, let's say I only want the first
[03:05:43] 20 characters or 10 characters. It gives you, that gives you the last 10 characters, apparently.
[03:05:52] Wait, what? Is it actually 10? Did I have to, did I nail it? I did. Oh my God. I didn't realize that
[03:05:57] was 10 characters. Let's try it with three. Okay. So three is not enough, right? But that's not
[03:06:03] reliable. So I don't want you to use that method most of the time. Usually you want to do something
[03:06:08] like this. Remove matching prefix pattern. Okay. Remove the matching prefix. See the hashtags are
[03:06:16] prefix. Before we leave this, the percent signs do suffix. And if there's only one, it's not as
[03:06:27] greedy. If there's two, it's ultra greedy. So what you can do is this. You can say,
[03:06:35] I want to have, whoops. I want to have, I'm going to get rid of the prefix. Let's get rid of the
[03:06:46] non-prefix up to the first space. So you have to put star for everything that matches up to that.
[03:06:53] This is not regex is related. It's a different pattern up to the star. So this says chop the
[03:07:00] prefix of any character up to the first space.
[03:07:04] Notice I said first.
[03:07:06] And you see how-- wait, what?
[03:07:10] I did something wrong.
[03:07:17] That just shrunk our--
[03:07:19] Something's not right about that.
[03:07:27] have to look these up every time. Oh, it's only one space anyway. Oh, you know why? Because we
[03:07:33] echoed it instead of printed. Yeah. Yeah. Watch this. Oh, I forgot about print off automatically
[03:07:47] splitting. Oh, that's even better. That's even better. Print off will automatically split
[03:07:53] because it doesn't have parentheses around it.
[03:07:57] That's exactly why Echo did its thing.
[03:08:01] This is really fun to show you guys,
[03:08:03] but for the beginners, they're like really confused.
[03:08:05] You see all those extra spaces in there?
[03:08:10] It's probably a tab, first of all.
[03:08:12] Yeah.
[03:08:16] Actually, I kind of want to know.
[03:08:18] Let's dump this to a file.
[03:08:20] I know I'm taking forever, but just trust me.
[03:08:23] So, I want to dump that line to a file, because I want to see what the actual line is.
[03:08:30] But I only want to work with that one line.
[03:08:35] I'm going to grub that thing out of there, put it in tempfoo, blow away the other tempfoo.
[03:08:44] And I'm going to open it with vi, which will show me what's in there.
[03:08:48] Setlist.
[03:08:49] Aha!
[03:08:50] It is a tab.
[03:08:53] All right, so you see how I did set list?
[03:08:55] That'll show you what the actual binary files are.
[03:08:58] So when you do set list, by default, you can customize this.
[03:09:02] But by default, a set list will show you this represents a tab.
[03:09:08] And this represents the end of a string, a carriage return, line return combo in some cases or whatever.
[03:09:16] So here you go.
[03:09:18] You got millionth, you got this tab.
[03:09:19] That's why it's showing differently every time we look at it.
[03:09:22] It only counts as a single character because it's a tab.
[03:09:25] So when you're doing the counting in the subset stuff, it might not work necessarily, right?
[03:09:30] And it's also the reason that my space match didn't work, which is kind of good.
[03:09:37] I'm glad you got to see this because when I tried to do a match against space, it failed
[03:09:41] because there is no space.
[03:09:43] There's only tab.
[03:09:46] So, and this is a really common problem when dealing, especially with files that are delimited
[03:09:53] like this, that are designed from database output and stuff, where they only want one
[03:09:56] character there.
[03:09:57] So they have something called tab-delimited files, which are files that have a single
[03:10:02] character in between instead of spaces, which is completely wasteful because you can have
[03:10:05] lots of them and they don't line up and stuff.
[03:10:06] But it's important that you know the difference because tabs versus spaces.
[03:10:11] It's also worth mentioning here officially that Bash is a tab-idented language, not spaces.
[03:10:17] If you are indenting your shell scripts with spaces, you're doing it wrong.
[03:10:24] You're doing it against the standard.
[03:10:25] There's billions of people who do, but just go look at SHFMT and go look at Shellcheck
[03:10:32] and see what they say.
[03:10:33] If you want automatic linting and automatic fixing using a fixer, you cannot do that using
[03:10:38] spaces.
[03:10:39] It has to be tabs.
[03:10:40] And there are actually syntactical things
[03:10:42] about the show language that will not work
[03:10:44] unless you start with tabs, namely end of file.
[03:10:47] We'll get into that later.
[03:10:48] But just note that you're going to find,
[03:10:50] so we got screwed up there,
[03:10:52] and that's why I was wondering what the hell was going on.
[03:10:54] So we have line equals grep millionth data print line,
[03:10:57] and it printed it.
[03:10:59] Now, there is a way to print stuff
[03:11:01] so that it replaces everything,
[03:11:02] but we really don't care.
[03:11:03] We want to delimit that whole thing.
[03:11:10] It's also worth mentioning that Perl would have been a no-brainer here because Perl has
[03:11:15] a backslash s regular expression representation which covers any white space.
[03:11:21] So same with awk.
[03:11:23] Did you notice how awk did well too?
[03:11:25] Because when you do print one or print two with awk, it automatically splits all the
[03:11:30] text into visible text and it separates it with one or more spaces or tabs.
[03:11:36] It does not matter.
[03:11:37] It just does the right thing and prints the right field.
[03:11:39] So your agent would almost always pick oc to split this.
[03:11:43] But we're doing it the hard way with bash parameter expansion
[03:11:46] just to be difficult.
[03:11:48] So if we're going to do this, let's do it with--
[03:11:51] I mean, it could be echo.
[03:11:52] But let's just keep it with--
[03:11:53] the reason that echo worked, by the way,
[03:11:56] is because when we didn't put the--
[03:12:00] check this out.
[03:12:01] So when I do echo like this, this
[03:12:05] is the difference between echo and print.
[03:12:08] When you echo the line, it prints it out right and it shows the tab there, right?
[03:12:12] And in fact, if I write this to a file, it will deal with the tab.
[03:12:16] And let me tell you why.
[03:12:17] Because if you go to temp foo, set list, there's a space there now.
[03:12:23] Why?
[03:12:24] Why?
[03:12:26] This is a question for my veterans as well as my beginners.
[03:12:30] If you're a veteran and you think your shell scripting skills are good,
[03:12:34] you explained to me why that echo worked
[03:12:38] and got rid of the tab.
[03:12:39] Pause the video, think about it for a second,
[03:12:42] and I'm going to explain to you why.
[03:12:44] And it's very, very important
[03:12:46] that you understand the difference here.
[03:12:48] And it's also the same exact reason
[03:12:56] that printf only printed the first field.
[03:12:59] There's two big hints.
[03:13:03] Anybody want to take a stab into the chat about why this is happening?
[03:13:06] It's actually kind of fun.
[03:13:09] I'm glad this happened because this is very educational.
[03:13:11] Because watch what happens.
[03:13:14] So if I do echo line, it works.
[03:13:16] Arg handling, exactly.
[03:13:20] This is all about the difference between the echo command,
[03:13:24] which is a built-in bash command.
[03:13:26] It's not even, so is printf, but they used to be separate commands.
[03:13:29] And printf, printf both handle things differently.
[03:13:33] They both handle arguments differently, okay?
[03:13:36] And let me show you the difference here.
[03:13:37] If I do echo something, it echoes something.
[03:13:42] If I do echo some dash tab thing, what's it going to do?
[03:13:51] It echoes the thing.
[03:13:52] If I escape it, I'm going to use escapes.
[03:13:55] Now it'll put them on both lines.
[03:13:57] If I do this, if I do echo some space thing, right, it does that.
[03:14:08] If I put a tab in there, which I don't even know how I would do it.
[03:14:14] I would have to do backslash T.
[03:14:16] Let's do that.
[03:14:16] Let's see.
[03:14:18] OK, I'm going to create a simulated thing.
[03:14:20] So I'm going to add to E, which as escapes printf does that automatically.
[03:14:24] So we're going to do dash T.
[03:14:27] Now we get something, right?
[03:14:28] Now let's put that in a file.
[03:14:29] Now we look at the file.
[03:14:31] The file has got set-list.
[03:14:34] We have the tab in there.
[03:14:36] The actual tab binary.
[03:14:37] Not the escape version of it, the backslash G.
[03:14:40] The actual tab binary.
[03:14:42] So now what?
[03:14:43] Now what?
[03:14:44] How do I echo that?
[03:14:45] If I read the first line, right?
[03:14:47] If I do echo and feed it slash temp, slash, wait, no, no, no, no.
[03:14:53] Let's do this.
[03:14:53] Let's take the first line, the first line of temp foo.
[03:14:57] okay and it puts the tab in there let's put that into a variable
[03:15:01] and put that into a variable okay and then we got to echo it same problem
[03:15:10] what's it doing what it's doing is what we told it to you'll see here we can't actually simulate
[03:15:21] the tab here by putting this in here but this is pretty much the closest thing but because we're
[03:15:27] you know the backslash t is being interpreted it's it's kind of the same thing so but normally
[03:15:34] you would not see this in the wild if you're just running echo on the command line this is only
[03:15:37] because we're parsing a file that's got a tab in it and we had to go through some convoluted steps
[03:15:42] to create a file with a tab in it but that's what happens so the difference is this if we do print
[03:15:47] something with unprotected args they're not wrapped in quotes we get prints oh oops
[03:15:55] we get some. Because one of the really, really, really great properties of the printf command
[03:16:04] is that it will print the first thing. In fact, you can use this to actually replicate a whole
[03:16:13] bunch of a thing so that it prints a bunch of them. But it's a trick we'll show later when we
[03:16:18] do some bash coding. So it's only printing the first one. But if I put quotes around it,
[03:16:22] it does that, right?
[03:16:24] If I read the first line, let's do this,
[03:16:28] and let's actually use printf.
[03:16:31] Instead, we get the same...
[03:16:36] Wait, what?
[03:16:37] Did we lose the tab?
[03:16:45] Why is it doing that?
[03:16:48] That should not happen.
[03:16:49] Oh, wait.
[03:16:52] oh whoopsie I have my terminals messed up for some reason I don't know if their
[03:17:00] TTY is compatible with mine yeah yeah yeah yeah that yeah okay that's what I
[03:17:12] expected no it's not that was that was a mistake that was a mistake the the
[03:17:21] terminal wasn't showing me what was actually there you can see it here it's
[03:17:23] like echo line whatever I was editing on the wrong in the wrong space because
[03:17:29] because my terminal got screwed up anyway so that was doing the same thing
[03:17:33] point is is that the tabs are a thing so back to solving this thing all right so
[03:17:37] if we're gonna do the expansion thing we can do it this way right there's but
[03:17:44] and it can use printf or echo doesn't matter but we're gonna use parameter
[03:17:48] expansion to do this as opposed to some of the other methods. Probably the easiest way here
[03:17:54] would be to do any one of the things that we accidentally found. But if you want to actually
[03:18:00] get rid of it, then you need to glob up everything up to the first tab. And I don't know if you can
[03:18:08] even put a tab here. Oh, you can't apparently. Okay. Well, we've got to make this in a string
[03:18:17] in quotes. Shellcheck would yell at you for not putting that in quotes. It's doing this
[03:18:22] stupid thing again. The reason it's doing that is because it keeps printing those single lines out
[03:18:26] and they mess up my editing on the command line. Something. Okay, so it did not interpret the
[03:18:36] at backslash T.
[03:18:37] So the auk splitting is way better here.
[03:18:42] Yep.
[03:18:44] Yep, the auk splitting is way better.
[03:18:47] Or you could just do Perl A and E.
[03:18:52] Yep.
[03:19:06] Um, you guys don't know regexes yet?
[03:19:12] I don't know what I'm doing here.
[03:19:13] I don't know if I want to teach you regexes.
[03:19:15] Prints.
[03:19:36] Or we can go from the tab to, actually, no.
[03:19:47] We can just do non-whitespace to the end of the line
[03:19:51] and put that into a capture.
[03:19:53] Oopsie-daisy.
[03:20:06] Oh, whoops, it needs some input.
[03:20:10] Oh, it got the G.
[03:20:15] That's because we need to have it be more than one.
[03:20:19] There we go, something.
[03:20:22] All right, let's do it again, state a...
[03:20:25] What was it, grep, grep?
[03:20:28] What was it, grep?
[03:20:29] What was it, grep?
[03:20:35] Line equals head one temp foo now.
[03:20:39] Where was the grep?
[03:20:41] Millionth.
[03:20:44] Grep millionth from data g.
[03:20:51] Grep millionth from data.txc and pipe that to Perl.
[03:20:57] There we go.
[03:20:58] All right, so now, I mean, you can do that entire thing
[03:21:01] with Perl, actually.
[03:21:05] or Python. If you want to try to do it in Python, go for it. If somebody knows how to do any of this
[03:21:11] in Python, please put it in the comments. I don't care. You can do that if you want. I still think
[03:21:15] Perl's very valid. I think it's much more powerful for this kind of stuff. I think there's a lot of
[03:21:20] really hardcore hackers who would agree with me, including young Gen Z hackers who have discovered
[03:21:25] Perl. Doing that single command line that I just did using Python is horrible. It's just not even,
[03:21:35] but you have to be able to read Python to see what your agent is saying, because most agents
[03:21:39] don't know Perl very well. You can tell them to start writing Perl, but it'll write Perl that's
[03:21:43] very hard to read. Anyway, so that is obviously bin hexed, right? Or it's obviously hexadecimal
[03:21:51] encoded. So we're going to undo that. So base64-d. And we get some binary data,
[03:22:00] which sucks. So now we have to unbinhex that. Yeah. I mean, we need to unbinhex that.
[03:22:17] uh i don't i don't know what type of file that is oh i remember this entire list of files going on
[03:22:22] now yeah i remember this whole thing so now it wants us to put the file we have to tell what
[03:22:27] kind of file it is i totally forgot about this i i did when i did these we're gonna have to be
[03:22:32] making a lot of temporary files because we don't know what type of file it is right so like if if
[03:22:37] If I put this into sum.bin, wait, what?
[03:22:46] All right, now watch, data temp rvx rob slash sum.bin.
[03:23:01] Wait, what am I saying?
[03:23:04] File.
[03:23:06] Okay, so it says it's just binary data.
[03:23:08] We don't know what type of binary data it is.
[03:23:10] Wait, is that actually the password?
[03:23:23] Is this the password?
[03:23:28] Am I just overcomplicating this?
[03:23:30] I think I am.
[03:23:35] I'm over-complicating.
[03:23:36] I'm sorry, guys.
[03:23:37] Yeah.
[03:23:41] Derp.
[03:23:42] I feel dumb.
[03:23:43] I feel really dumb.
[03:23:47] Let's go to eight now.
[03:23:51] Type, paste the password.
[03:23:57] We're in.
[03:23:58] So, I mean, it was fun.
[03:24:01] I got in down a lot of black holes there.
[03:24:04] A lot of rabbit holes that were very deep.
[03:24:08] And we're now in 8, so let's go read about 8.
[03:24:13] I know you didn't want this much explanation.
[03:24:15] Oh, well.
[03:24:17] So OK, what we learned about all those things.
[03:24:20] So 9-- we're going to be learning about all of those things.
[03:24:22] It's just going to take us longer now.
[03:24:23] Let's just knock these out really fast.
[03:24:25] The password for the next level stored in the file data on txtn
[03:24:27] is the only line of text that occurs only once.
[03:24:30] This is a really no-brainer based on everything
[03:24:32] we talked about already.
[03:24:34] So where are we?
[03:24:37] OK, so it occurs in the line only one.
[03:24:40] So we're going to grab-- well, we need to sort them, right?
[03:24:44] OK, we can't just do unique on this.
[03:24:52] Why?
[03:24:52] Because unique only groups of things that are next to each other.
[03:25:00] Sort and unique almost always go together.
[03:25:03] Almost always.
[03:25:05] So we need to sort it first.
[03:25:06] So we need to sort data and then send that to unique.
[03:25:16] And then we have all the unique files.
[03:25:17] And then we can count them with counts.
[03:25:20] And we can see all the tens here.
[03:25:22] And then we can organize that.
[03:25:24] We can actually sort that, reverse, and get all the numbers.
[03:25:28] And then just look at the top of the file, the top five entries.
[03:25:32] Okay, so the first file at the very top is one.
[03:25:35] And then we can actually do that.
[03:25:38] Once we do the sort, we can just do head minus one,
[03:25:45] and then pipe that through.
[03:25:47] If you just want to split them off.
[03:25:49] Well, we got the password, we can just copy and paste it.
[03:25:53] But if you wanted to, you could awk or print that.
[03:25:57] If you just want that one, you can just print two.
[03:26:01] It was just, again, people use auk to split fields for bash.
[03:26:05] It's pretty standard to do that.
[03:26:06] So there's the password.
[03:26:08] So that one went pretty fast because we spent all the time talking about everything.
[03:26:12] I'm not going to explain that more than I did already.
[03:26:14] So, yeah.
[03:26:17] So 9.
[03:26:18] I'll put that one there.
[03:26:22] It's still in my buffer.
[03:26:23] So exit, and then we'll go log in to the next one.
[03:26:26] 9.
[03:26:30] And paste the password.
[03:26:34] OK, and we'll read about it.
[03:26:36] We'll go to 10.
[03:26:43] HTML, a password for the next level
[03:26:45] stored in the dat file, in one of the few human readable
[03:26:49] strings preceded by several equals characters.
[03:26:53] This is super easy.
[03:26:54] You already know it.
[03:26:55] Which of the commands on this list
[03:26:56] is going to give us the strings in a file?
[03:26:59] If it's not immediately obvious,
[03:27:00] I'm very disappointed in you.
[03:27:02] All right, so there's a lot of stuff in there.
[03:27:10] Let's look at L.
[03:27:14] We can go all the way through it like this,
[03:27:17] or we can grep it, grep for some of these guys.
[03:27:21] Okay, there's the one, and there's the password.
[03:27:26] The password is huzzah.
[03:27:29] All right, so obviously they wanted us to do that.
[03:27:33] Let's grab this password.
[03:27:35] I mean, these levels are really easy now
[03:27:37] that we went through all the explanation, I hope.
[03:27:39] Where are my passwords?
[03:27:43] Where are my passwords?
[03:27:56] okay 10 all right let's go back to here exit we'll go back to 10 now mm-hmm
[03:28:10] let's paste the password and now what do we got go back up to this change the
[03:28:21] When we're on, it's 11.
[03:28:24] The password to the next level is stored in the file.
[03:28:26] Data.cswitch contains 64 encoded data.
[03:28:28] Super easy.
[03:28:30] You already know this based on what we said.
[03:28:33] So base64, we already tried this once.
[03:28:37] -ddata.txt.
[03:28:39] I almost don't even need to look at it.
[03:28:41] There you go.
[03:28:42] Super easy.
[03:28:43] And we'll put that one in here.
[03:28:51] 11, we're going fast because I've spent so much time
[03:28:55] explaining everything.
[03:28:58] Exit, let's do the next one.
[03:29:01] Whoops, do 11.
[03:29:05] And paste the password.
[03:29:09] And read about it.
[03:29:10] Password for the next level, storing data with lowercase
[03:29:18] "AZ uppercase have been rotated to rot13."
[03:29:20] Ooh!
[03:29:21] Okay.
[03:29:26] Did they give us the rot13 command in here?
[03:29:30] They want us to write the rot13 algorithm in TR,
[03:29:33] which you can.
[03:29:35] It's, it's, it's whatever.
[03:29:39] It's, rot13 is a kind of a script kiddie way
[03:29:42] to have fun making things encoded.
[03:29:46] that they want you to do is they want you to use the TR command.
[03:29:50] So they want you to rotate anything.
[03:29:57] RON13 just takes the first 13 letters--
[03:30:01] it takes the entire alphabet and rotates it by 13.
[03:30:04] So that just means that A through whatever--
[03:30:08] I can't even remember the sequence--
[03:30:12] but then you're just going to shift it.
[03:30:13] You're going to change any of those letters to its equivalent.
[03:30:16] So you have to do two TR truncations.
[03:30:19] And if you actually look at the ROT13 on Wikipedia,
[03:30:22] it will give you the exact stuff to do.
[03:30:26] Nobody uses this for encoding.
[03:30:28] It's easily picked up by any AI right away.
[03:30:31] So it's just a fun thing to play with the kids with, I guess.
[03:30:38] Yeah, so A becomes N, B becomes 0, and so on,
[03:30:43] up to M, OK?
[03:30:45] So we know this from the tr command changes things, right?
[03:30:50] So let's do this.
[03:30:52] Let's say tr A to M becomes--
[03:31:00] A becomes N, B becomes O, so up to M.
[03:31:07] A to M becomes Z, and so on, up to M.
[03:31:19] Then you add 13, and B becomes O.
[03:31:24] So it's O to Z, I think, up to M, which becomes Z.
[03:31:35] So yeah.
[03:31:35] Yep.
[03:31:45] All right.
[03:31:45] Then we're going to load this up.
[03:31:46] And did it translate anything that we can read?
[03:31:51] It doesn't look like it.
[03:31:52] I might have it backwards.
[03:31:53] If you search your example, a lot of times you can--
[03:32:00] oh, I did it wrong.
[03:32:01] So the path to the file comes first.
[03:32:06] Find character, replace character.
[03:32:08] Yeah.
[03:32:09] Sure path non-fragile characters to the file.
[03:32:16] Wait, is it-- we're going to have to lower it?
[03:32:18] Is it all uppercase, guys?
[03:32:19] I think it-- no, it's not, because it's ROT13.
[03:32:25] I mean, it's still base64 encoded, so.
[03:32:31] Yeah.
[03:32:32] The input becomes output.
[03:32:35] So the input A through capital letter Z.
[03:32:38] Oh, that's why.
[03:32:39] Yeah, we need to do A through M, A through M.
[03:32:47] The M becomes O to Z and O to Z.
[03:32:53] I may have that wrong.
[03:33:01] uh-huh a to m and n to z
[03:33:05] maybe l m n
[03:33:13] the reverse
[03:33:21] reverse collide sequence.
[03:33:25] I want to do this on my own.
[03:33:33] So I don't use the R.
[03:33:35] I hate it.
[03:33:36] But this is the only time you'd want to do it
[03:33:38] because it changes the character.
[03:33:43] "Compress a sequence of identical characters into a single, okay? Input characters, file..."
[03:33:57] I don't even know if you can use a range, I think you can.
[03:34:10] Sets, how do you do a set?
[03:34:40] oh I know what I forgot I forgot that I know what I forgot this because this is
[03:34:51] This is set right here, our invoice, invoice, password, password.
[03:35:21] i don't think that's right
[03:35:26] the only reason that works
[03:35:32] i'm getting this sequence wrong sorry guys i know this route 13 i should be able to do it
[03:35:50] in my sleep. Nobody uses Route 13 for anything. It's completely useless. So A through Z
[03:35:58] is N through M. Oh, I got you. It's A through Z is N through M. Wait, no. Is N through
[03:36:20] You can't even do this.
[03:36:26] It's N through Z and then A through M.
[03:36:28] N through Z and then A through M.
[03:36:34] That got password.
[03:36:38] Okay, and then we need to do the uppercase ones.
[03:36:46] So A through Z, N through Z--
[03:36:54] oh, damn-- I don't think we can do that like that.
[03:37:00] I think we have to do two separate sequences.
[03:37:04] There's probably a way to do this as a single sequence,
[03:37:06] but I don't know it.
[03:37:09] And we can pipe that through TR again and then
[03:37:13] do A through Z. This will do it. This is really sloppy. Oh, wait. There we go. All right. So that
[03:37:40] was more painful than it should have been. But I did two different transformations. It's probably
[03:37:46] possible to stick that into one, but I don't care. I hate TR. You will almost never use it.
[03:37:52] But if somebody convinced me otherwise in the chat comments below or whatever that TR has
[03:37:58] actual practical application in the wild, please let me know. I have never once put it in any code
[03:38:03] i've ever written there's never been a need um so other than this like stupid rot 13 thing which
[03:38:13] nobody would ever use in a while so um yeah anyway that's we're out of 11 we're gonna get to 12 and
[03:38:24] we might get to 14 and call it a day because i'm i'm running out of steam here i don't know how
[03:38:29] long the stream has even been. So I'm about at 12. Let's go read about it. This is a mathematics
[03:38:40] thing. Let's go back to where we were. Update this one to be 13. Password to the next levels
[03:38:47] in data text. It's a five-hour stream. Well, not the whole thing was recorded, though, which is a
[03:38:55] hex up of a file that has been repeatedly compressed. For this level, I may have used
[03:38:58] So they create a directory under slash temp in which you can work.
[03:39:00] We've already done that.
[03:39:01] Okay, this is the one where I thought we were getting into before.
[03:39:03] So we have copy, mv, file.
[03:39:06] That's how you rename, remove a file.
[03:39:07] Everything else we've covered already.
[03:39:09] And I mean, we talked about every single other command.
[03:39:14] So I'm going to start with one of these in case you guys want to start working on these.
[03:39:19] I think there's probably seven of these in a row that are like repeated recursive transformations of the file.
[03:39:27] so data.txt is a hex dump of a file so the the the the thing over here it goes like this so
[03:39:34] um the way this whole entire thing does is okay so we look at what kind of file data we get a
[03:39:42] hint for what the file type is ascii text right we know it's a hexadestal dump because from the
[03:39:47] thing. This is a bin hex dump. This is an XXD dump. And yeah, it's read-only data. It said it's
[03:40:09] a hex dump. So that's an actual hexadexal dump of something. So we need to change this back into
[03:40:16] it's binary form. So I think it's xdd add data txt. Okay, that gives us a hex dump. We need to undo
[03:40:29] that. And it's going to kill my input out file. Revert. Yeah, we want r. We want r here. We want
[03:40:44] to go back to the binary data, and it's going to print a bunch of crap that it can't. My West
[03:40:50] term is dying. All right, that's fine. We didn't lose our terminal, thank God. So now we need to
[03:40:55] do that again, but now we need to write it someplace. So let's write that to temp rxrob
[03:41:01] slash data.bin. We know it's binary data. Wait, what? Does somebody keep deleting my directory?
[03:41:12] i have a feeling they are yeah to mess with me that's fine
[03:41:17] somebody stole my directory
[03:41:24] oh it's owned by bandit7
[03:41:29] yeah i forgot about that bandit7 owns it because i edited it with bandit7
[03:41:36] this is why you should probably do a make temp that's why they keep remembering let's do this
[03:41:41] I didn't realize that was going to be that big of a deal.
[03:41:45] You would never have this problem on most systems.
[03:41:53] So I'm not going to dwell on that.
[03:41:56] All right, let's just write to our temp directory.
[03:42:01] You can do this and then just have it be a make-temp-destroy,
[03:42:05] and you'll never even see the name of the directory,
[03:42:07] but then you can't use your command again.
[03:42:09] So, okay fine, so now we have the data.
[03:42:15] Now we can see what type of data it is.
[03:42:18] So file temp tmp.cv blah blah blah.
[03:42:26] How can you not find that?
[03:42:27] It's right there.
[03:42:28] You're going to make me type the whole fuck-- sorry, I didn't want to swear there.
[03:42:35] Compressed data was data 2.bin last modified blob.
[03:42:41] So this is gCompressData, which you know what to do now, right?
[03:42:45] So gGunzip, and we'll put that into the same place.
[03:42:51] I wish I could complete this.
[03:42:53] I can't file completed, which is lame.
[03:42:58] You know what let's do?
[03:42:59] Let's put that in a variable, because I'm going to forget.
[03:43:02] Let's say myDir equals, okay, so we're going to export it because I want to use it in scripts
[03:43:14] too maybe.
[03:43:15] So that means it'll be there forever, during this shell anyway.
[03:43:19] So, we want to gunzip miter/data.bin, I don't know if I'll say fix, oh, do I have to rename
[03:43:34] it?
[03:43:35] Uh-huh, so maybe we're going to miter/data.g, it says it's gzip data, right, gz.
[03:43:47] now we can unzip that. Gotta remember this. This is kind of a slog. I'm not gonna lie.
[03:43:53] So there's the data file. What kind of data file is that?
[03:44:01] FileMiterData. It's a bzip compressed file. So now we're gonna decompress that. Unzip data.
[03:44:11] Let's see if it works. Nope.
[03:44:17] Bunzip 3 apparently is the thing. I didn't know that. Okay, there we go. App install vzip 3.
[03:44:24] It says it's a bzip file. Do we have a bzip? Oh, we only have two.
[03:44:33] Can't guess the original name. So it wrote it to data out. That's fine with me. I don't care.
[03:44:41] So, so, so, so, let's do the file thing again.
[03:44:47] Okay, so that file is a gzip file.
[03:44:52] It's a gzip compressed data and it was data4.bin last modified blah.
[03:44:58] So it's gzip again, but gzip does not know, so guess what we have to do, y'all?
[03:45:05] We have to move that to ... I'm going to show you a really kick-ass trick.
[03:45:14] This is something you'll never learn at this level.
[03:45:17] You see how I'm at-- I don't want
[03:45:19] to have to type that thing every time, the miter out.
[03:45:22] So I'm putting brackets on there.
[03:45:24] It's called a parameter expansion, again, argument
[03:45:27] expansion.
[03:45:28] And so I want to change the name from what it is to gzip.
[03:45:34] And when I type those two in there like that with a comma,
[03:45:37] that will expand.
[03:45:40] Let me show you.
[03:45:41] If I change this to an echo, you'll
[03:45:43] see exactly what it's doing. It expands the two, it adds two different ones, and it will do it for
[03:45:52] as many as you put in there. In fact, if you put a range in here, watch this. This is spectacularly
[03:45:59] awesome. It'll create 10 different arguments with ending in 1 to 10. I guarantee you there's a
[03:46:08] veteran watching this right now that did not know that. I guarantee you, I didn't know that for like
[03:46:15] 27 years. So you can also use this expansion technique in loops if you're a veteran. So you
[03:46:25] can do for i in one dot dot ten. This is a bashism, by the way. Do echo i done. Whoops.
[03:46:33] All right. So it didn't find the command. It's trying to do the command, which is not good.
[03:46:42] So yeah. Okay. And you can use that inside of a program. You can use it inside of a program. You
[03:46:51] can say, for i in 1.10, do echo item number, item i.done.
[03:47:08] All right, and I can do bang, bang, bash, and I get a list.
[03:47:15] All right, Q, we're going to not do that.
[03:47:17] OK, so yeah, using that for--
[03:47:21] I think it's argument expansion.
[03:47:22] It could be parameter expansion.
[03:47:24] I think that's probably where it's described
[03:47:25] under the Bashman page.
[03:47:27] But by doing this, I'm actually going
[03:47:29] to move from the first one to the second one.
[03:47:33] So now when we ls miter/data, we see the data.gz.
[03:47:46] So now we can do the expansion.
[03:47:49] We know what to do here.
[03:47:51] This takes forever.
[03:47:53] File, data.out, gunzip, data.gz.
[03:47:59] And we can list what's in there.
[03:48:03] And now we just have the data file.
[03:48:05] So we can do file, miter, data.
[03:48:08] It's probably hex.
[03:48:10] It's now it's a POSIX TAR archive.
[03:48:12] Oh, goody.
[03:48:13] You guys want to see what one of those is?
[03:48:15] Here we go.
[03:48:16] Data.bin, this is what it looks like.
[03:48:18] That's a tar archive.
[03:48:19] So we need to untar that, right?
[03:48:21] Well, untar does not-- you can do tar dash.
[03:48:24] Nobody untars.
[03:48:25] Do tar dash x.
[03:48:27] XVF, extract the file in verbose mode.
[03:48:32] Permission denied.
[03:48:33] Why?
[03:48:45] oh he's trying to write it here we don't want to write it here we want to go inside because
[03:48:58] it doesn't have permission to the current directory yeah it's that that's horrible
[03:49:03] that's a tarball tar bomb you never want a tar bomb ever never want a tar bomb
[03:49:11] a tar bomb is is a tarball that's been created without a relative directory at the top and it'll
[03:49:19] just dump all that crap whatever wherever you are when you extract it which is if anybody's ever had
[03:49:24] that happen it's it's it's extremely good way to destroy everything make you cry so okay so that
[03:49:33] actually did it it extracted the file in a place it could write to this time but what kind of file
[03:49:38] is it? Let's go look. It is a POSIX tar archive. So we untarred another tar archive.
[03:49:45] I mean, this is getting kind of ridiculous.
[03:49:51] Is it not in here?
[03:50:06] Data 5 dot bin.
[03:50:08] Now we have data 6 dot bin.
[03:50:11] Compress, okay.
[03:50:16] We don't need a special thing for that.
[03:50:18] We can just uncompress that.
[03:50:19] BunZip does not care.
[03:50:20] What is it?
[03:50:24] BunZip 3?
[03:50:24] Why isn't it BZipping?
[03:50:30] You know what I could do instead?
[03:50:35] Watch this.
[03:50:36] Go back to this guy, and we'll make it have a J on there.
[03:50:42] It is 2!
[03:50:46] Something's lying to me.
[03:51:01] Voxys90, bzip2 compressed.
[03:51:04] Did I try to unzip it with bzip?
[03:51:06] I did.
[03:51:07] I think data, okay.
[03:51:11] I already knew that.
[03:51:13] Why did I not do that?
[03:51:14] File, data6, is POSIX tired.
[03:51:20] God damn it, I am really tired of this.
[03:51:29] Why are you not?
[03:51:30] All right, data8.
[03:51:33] They probably have this all written into the script.
[03:51:38] OK, that's gzipped.
[03:51:39] Yep, data8 has got to be renamed to gzipped.
[03:51:47] And then gunzip data8.
[03:51:58] Do we have a data 9?
[03:51:59] No, we just have data.
[03:52:00] Wait, what?
[03:52:04] No, we have data 8.
[03:52:05] Data 8 is ASCII text.
[03:52:09] Thank God.
[03:52:10] There we go.
[03:52:13] We made it.
[03:52:15] We made it.
[03:52:18] I mean, at least now you know how to compress stuff.
[03:52:21] If you don't, God help you.
[03:52:23] Or uncompress.
[03:52:26] We didn't really do anything with the actual compression.
[03:52:28] It's C, by the way.
[03:52:28] If you want, it's CVF, and then you give it the directory,
[03:52:32] and then it'll tar it all up, and if you push,
[03:52:34] you can do the other stuff in there if you want.
[03:52:36] Yeah, I could have done dash D on that other one, but oh well.
[03:52:39] Let's see how long 14 is, and we'll call it a day after this.
[03:52:45] Passer for the next level is in Etsy bandwidth pass
[03:52:49] and can only be read by a user bandwidth 14.
[03:52:51] A level you don't get the next password, but you get a private SSH key.
[03:52:53] Okay, this is a good place to stop.
[03:52:56] As you can see, it's changed the number of commands that we're going to be using.
[03:52:59] We're going to be doing a lot of the stuff with the association we did today,
[03:53:02] but we'll get more in detail with that.
[03:53:05] We're going to use Netcat, which is awesome.
[03:53:07] You can use that for a reverse shell server.
[03:53:10] And a bunch of stuff about copying files, understanding Emask, and other things.
[03:53:16] This is a really excellent place to stop.
[03:53:17] So that's going to be all for this video.
[03:53:21] Tune in later.
