# Survive Vi (Vim): How to Edit, Save, and Exit for Beginners

Walks through the minimum needed to get into, edit, save, and exit Vi (Vim): insert mode, the Escape key, arrow keys, and the write and quit commands. Also explains why to create new files with touch first, and argues that beginners should avoid remapping standard keys so they can work on any Unix or Linux system.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Why learn basic Vi instead of Nano
1:25 The essential Vi survival commands
3:33 Create new files with touch first
6:07 Opening Vi and its editor history
8:06 Insert mode and moving with arrow keys
13:05 Escape, save, and quit
15:19 Why not to remap standard keys
18:20 Recap of the survival commands

`#vim #vi #linux #terminal #commandline #beginners`

## Category

Education

## Transcription

[00:00:00] all right i'll even add some music here hey welcome to the video this is like the third
[00:00:05] take on this video i keep trying to redo it and be fast and slow i do everything it takes me an
[00:00:12] hour to do anything even explain a nice simple easy vi uh the studio audience here has been
[00:00:17] very patient with me there's so much they're so fun uh uh yeah and they're giving me a hard time
[00:00:23] about my vim rc if you're new to vi don't worry about any of that just just know that there's
[00:00:29] a whole wide wonderful world of vi and vim and end vim and neo vim and all this stuff awaiting you
[00:00:38] today all you really care about is how you're going to survive uh getting into vi and getting
[00:00:43] out of it which is a long-standing joke about vi there's been a thousand jokes about in fact there
[00:00:48] are memes uh you can go look that have the most complicated way to get out of vi to exit a vi
[00:00:56] session and they're pretty funny actually. So unfortunately I think VI is very unfairly maligned
[00:01:06] by the people out there and I believe that nano replacing VI as the default editor on most Linux
[00:01:14] systems was a mistake. I maintain that it was a mistake. I don't think you have any business
[00:01:19] editing files unless you know basic VI and I'm going to defend that statement because it's
[00:01:25] actually not that hard you want to know how hard it is go to rwx.gg slash vi survive and i'm going
[00:01:36] to show you what that looks like right now uh i've got my screen key on so you guys can see
[00:01:40] uh tools this is this is where it's hidden editors vi how to survive and this is a markdown readme
[00:01:50] file. This is it, people. This is all you need, and I'm going to show you how to do all this,
[00:01:55] but I just want to go over it. You just need I to get into insert mode. That's what throws most
[00:02:00] beginners. You need escape to get in and out of insert mode and command mode, which is the default.
[00:02:07] You need to move around, and you can use H, J, K, and L, and be fancy like you eventually will
[00:02:12] really want to do, but for right now, it's just starting out. Use arrow keys. I used to be against
[00:02:16] that I'm not anymore. It's actually so easy to use the arrow keys when you're just starting out,
[00:02:21] when you're just starting out. But you know, you're going to cure yourself of that habit later. But
[00:02:25] let's face it, if you were using Nano, you'd be using the arrow keys, you'd be spamming those arrow
[00:02:29] keys like crazy. So why not do it with VI and at least start out with the right editor, okay? Just
[00:02:35] say no to Nano. Then what else we have? We have how to get out of VI. And so, that's right,
[00:02:44] good point. H, J, K, and L will not navigate in insert mode. The powerful thing about the arrow
[00:02:49] keys for a beginner is that they work in both command mode and insert mode. And I'll show you
[00:02:55] what that means. So colon WQ, that's how you save and quit. Sometimes you want to quit because you
[00:03:01] did something stupid and you don't want to save it. Colon Q exclamation point. That would be me a
[00:03:05] lot actually. So colon Q exclamation point. That means bail. Get me the heck out of this file. I
[00:03:11] don't want anything saved at all. And then there's also, you know, if you don't want to exit the file
[00:03:17] all the time just to save it. So I threw in colon W. So what is that? One, two, three, four, five,
[00:03:22] six, seven, eight, nine things to remember. Less than 10 things to remember. I'm going to give you
[00:03:27] one more thing to remember to make it for a nice even 10. So let's switch over to a different pane.
[00:03:33] I'll make a new pane. This is all tmux, which I talk about in another video. All right. So anytime
[00:03:39] you're making a new file, so this is the item number 10 I want you to remember, anytime you're
[00:03:44] making a new file, use the command touch. And I'm going to justify why to do that, but let's go ahead
[00:03:49] and do that. So touch creates a new file. We're going to use the long standard temp foo, which
[00:03:56] you'll find in reference materials all the way back to the 80s, 70s. It's just a common name that
[00:04:02] everybody picks. And what the touch command does is it either creates a new file or it touches the
[00:04:11] file's updated time and makes the updated time new. And what does that mean? So if I do ls-l
[00:04:18] temp foo, you'll see that it's got, you know, June 18th is today. It was created. Okay. Why use touch?
[00:04:26] why not just do vi temp foo right away why not do that because you won't find this out until later
[00:04:35] and you'll be very sad but if you when you're doing a capture the fly game like over the wire
[00:04:40] you will think you can edit files in your own home directory and who would not think that right
[00:04:46] but you can't and so if you try to write a file in there by just opening it up with vi to do the
[00:04:54] editing, you don't find out that you cannot write that file until you've already written it. You've
[00:04:59] already composed it all, spent an hour writing this cool code, and you go to save it and it says,
[00:05:04] sorry, can't save it, read only file system. All right? So don't depend on it. The way to avoid
[00:05:12] that, there's no way to get around it, by the way. The way to get around it is to do a colon W space
[00:05:16] temp whatever and save it wherever you need to temporarily and then move it around later to save
[00:05:21] all that awesome work you did. That's how to survive that situation. But if you just do a
[00:05:27] touch, if you touch the file, it will say, I'm sorry, you don't have permission to edit, to update
[00:05:32] that file. Or it'll say, I'm sorry, you don't have permission to make that file. I'm like, oh,
[00:05:36] I'm glad I didn't start editing this file right here. So, I mean, a lot of people that I've run
[00:05:41] into, they question my, not just my accounts, a lot of people have been around for a while,
[00:05:46] suggest starting out creating files with the touch command for that simple reason. It just
[00:05:51] helps you avoid uh the error of like inadvertently being in a place that you have no business making
[00:05:56] files thinking you're doing the right thing so this is an extra check okay so that's that's you
[00:06:01] know not really a part of vi but you can count that as item 10 from the list so now we can go
[00:06:07] ahead uh uh better check with ls-l yes so um only warns if the file does not exist it better check
[00:06:14] ls-l afterwards if it if it okay so let's do vi temp foo and and we'll start editing on this file
[00:06:22] and this is what you get you get this empty screen and this is a completely unconfigured
[00:06:29] vi slash vim by the way vim is vi improved vi was one of the original editors ever made x is
[00:06:36] actually the editor that you're using which is a line based editor and vi is visual mode of that
[00:06:41] editor. And both of those editors kind of are the grandchildren of the first editor ever made by
[00:06:46] humans called Ed, which you should still learn, particularly if you're going to become a pen
[00:06:50] tester. So don't put that out. Sometimes you can't use VI because the terminal's not powerful
[00:06:56] enough or you just broke into a system and don't have a terminal at all, in which case you might
[00:07:00] want to learn Ed. I actually had that happen on one of my Hackabox levels. So go ahead and just
[00:07:07] know that vi is is visual mode for x uh and this has zero configuration and it's going to be here
[00:07:13] by default thankfully uh vim has done some default settings that are a little bit easier for us to
[00:07:18] understand for example in the old school vi this little locate you know telling you what file you're
[00:07:23] editing and where you are doesn't show at all uh so you have to actually configure it to do that
[00:07:28] configuration is a different video so over here it tells you the position uh this first number over
[00:07:34] here is, you know, your character position. And this one is the width. So some characters are
[00:07:41] one byte, some characters are three bytes. That's a long story. Just know that that's telling you
[00:07:46] your position. Even if the file is read-only, I, maybe, maybe, colon w, but there are file systems
[00:07:56] that you won't have access to. You won't even be able to do that. So yeah, you'd have to have
[00:08:01] studio access to that but that's that's good to know okay so what are these little squiggly things
[00:08:06] over here uh the squiggly things are blank lines and so that can be confusing uh anyway when you
[00:08:12] come into it the hands down the thing that most beginners get thrown off by is the fact that they
[00:08:17] can't edit anything when they start hello can't do it right hell hell i can't edit anything um
[00:08:24] and that's different than any other editor you probably use and that's because you're in command
[00:08:28] mode. That means you're just, you know, doing commands. So you got to understand that VI was
[00:08:33] made in a time when mice did not exist. And so everything had to be done from the keyboard,
[00:08:38] which meant that there was one mode for moving around and doing fancy, cool stuff.
[00:08:42] That's command mode. And then there was another mode for inserting and editing text. And so we
[00:08:48] start out in command mode, but we need to get to insert mode right away. And the way to do that,
[00:08:53] as we showed on this paint over here, is the letter I. So the letter I, there's lots of ways
[00:08:58] get into to insert mode but i is the only way you need to memorize right now so down here in the
[00:09:03] bottom left we'll see uh insert that tells us we're in insert mode and that's good to know
[00:09:07] so now you can actually type anything anything here uh and you can put some lines in here
[00:09:13] uh just type the blank line uh you know and such and uh oops i did something i'm not supposed to
[00:09:22] show you yet because i'm so used to it uh so let me go back into intro mode no you didn't see i did
[00:09:27] that. Pretend like I was in insert mode the whole time. So I'm so used to going back and forth between
[00:09:31] command mode and insert mode. And you probably should know that a good VI user spends most of
[00:09:36] their time in command mode. They spend very little time in insert mode, depending on what you're
[00:09:40] doing, of course, like if you're writing and stuff. So how do I go up? And I'm going to have
[00:09:46] to hold my hands back and think about this and pretend like I'm a beginner because I'm used to
[00:09:51] doing it all these other ways. So I'm just going to use the arrow keys, which I have trained myself
[00:09:55] not to use uh but if i use the arrow keys i can push up and i can go down uh use vim rather than
[00:10:02] vi uh well that's if you use vi you will use vim if you type the letters vi you will use vim and i
[00:10:09] strongly suggest against using the word vim to edit a file uh and using the word vi instead because
[00:10:18] they're the same if vim has been installed nine times out of ten and and on those systems that
[00:10:23] don't have vim vi will be the thing that you type so train your fingers to type vi not vim good point
[00:10:29] okay so we've got the arrows we're going up and down and you can see we're still in insert mode
[00:10:35] so this line doesn't have anything on it so i can't go over but if i do if i if i push some
[00:10:40] spaces now i can go over right and i can go down i can go up and over and i can use the arrow keys
[00:10:47] uh i can go on to this one right here and push uh let me let me let it clear okay then i can do
[00:10:52] delete and I can do delete. So everything in insert mode is the same as if you had used nano or most
[00:10:57] text editors, right? Uh, you, and it's kind of intuitive. You're just pushing the arrow keys and
[00:11:02] just to review, we're doing the arrow keys, uh, arrow keys here, arrows, arrow, arrow, arrow, and
[00:11:07] an I to get into it. Uh, as you can see, you can also use HJKNL, uh, but you can only use those in
[00:11:13] navigation mode. Uh, in fact, you know what? I'm gonna, I'm gonna take those out. Actually, I put
[00:11:20] it over here you can use oh this is wrong so hey you saw me edit something on stream i'm going to
[00:11:29] change my survival mode to just use the arrows that you have no idea how how much of a change
[00:11:36] this is for me i actually disable uh the arrow keys on my vim rc to teach me to use uh navigation
[00:11:43] properly so just know that that's coming but again you're a beginner you don't care you just
[00:11:48] want to survive right so i'm going to take the arrow keys over uh it's funny because you know
[00:11:54] like the rob of like three years ago would scream at this rob for even telling you to do this
[00:11:59] but you know what the arrow keys work everywhere and beginners tend to use them and you can you
[00:12:06] can spend time you know weaning yourself off of the arrow keys when you want to later okay uh so
[00:12:13] so yeah and let's leave those on that I just got easier even right and now this is actually accurate
[00:12:19] because the arrow keys are for both things so you saw me do a live look at that I did a save w
[00:12:23] there we go save all right so here we go we're back to the arrow keys this is really hard for me
[00:12:28] I'm gonna tell you it's very hard so we're gonna move around I'll say I want to put another line
[00:12:33] here I'm still in insert mode people can I do this entire thing without once going back into
[00:12:39] command mode it's very hard because i'm not used to it uh you know when you get used to vi you'll
[00:12:46] be going back and forth between command and edit mode constantly but i'm going to edit this whole
[00:12:50] entire file uh uh with just insert mode all right i still dirty when i do too but don't make don't
[00:13:01] let's not shame the beginners okay we're not shaming the beginners but you should know that
[00:13:05] you should get off of those arrow keys as soon as possible, okay? And the way to get out of insert
[00:13:10] mode, I'm going to show you now because you have to, after you got done doing all your inserting,
[00:13:14] right, you have to save the file and you can't save the file in insert mode. You can't. So what
[00:13:21] are the keys for that? There are colon WQ and colon Q whatever, right? So you can't actually do that
[00:13:27] from insert mode. It would actually type a colon Q and that's why there is a command mode. So in
[00:13:31] order to get back to command mode the magical escape key which the apple corporation decided
[00:13:38] to remove from their 2018 macbook pros because of their extreme engineering idiocy so they removed
[00:13:48] the escape key do not buy a computer that doesn't have an escape key i mean that's just stupid okay
[00:13:53] so uh and people i said oh that when i just had it was just in the pad part i'm like no no no you're
[00:13:59] going to hit that escape key so many times in the course of your life. You know, now I'm going to
[00:14:04] teach you a secret about this, but I'm going to save my secret for later. You don't have to type
[00:14:08] escape. You can type control left bracket. So I'm going to go back into insert mode. You could also
[00:14:15] just type control left bracket for escape instead. I don't have that in my survival guide, but I'm
[00:14:20] just telling you here now. If you would rather, you know, train up those pinkies and type control
[00:14:24] left bracket and you have an american keyboard uh you can do that instead of escape but escape is
[00:14:30] the official way to do this um not to use insert mode all right so we're gonna push uh i'm gonna
[00:14:37] push escape i'm already escaped so i don't need to deal with that and then how do i save let's go
[00:14:41] back saving is just wq colon wq there's like 10 ways to say just remember colon wq colon wq enter
[00:14:52] and that saves the file and exits all right i open the file back up and then i'm gonna go into
[00:15:00] insert mode and change something else uh i change into something okay and then what now i'm gonna
[00:15:08] let's say i want to just save it but i don't want to leave it because i'm scared i want to make sure
[00:15:12] i get it saved push escape and it went back to see the insert went away down here and now i do
[00:15:19] colon w enter all right and then that saves the file rebind your caps lock to escape that is a
[00:15:28] horrible idea that is one of the dumbest ideas people recommend do not do that don't you dare
[00:15:37] remap caps lock don't you dare remap anything on your screen on your vi swear to god don't do that
[00:15:45] i'll rant about why not in another video i will just tell you right now the reason you picked vi
[00:15:50] is because you want your fingers to memorize the ability how to edit files on any unix or linux
[00:15:57] computer ever made okay if you remap the escape key or any other keys that are standard to the vi
[00:16:06] editor because you can't you're too bothered to press the escape key or the control left bracket
[00:16:12] key which are both valid supported options across all computers you will regret it because you will
[00:16:19] get on a system and you suddenly are a dud because you can't do anything so end of rant you want to
[00:16:26] see a full run on that later people who do i've even seen people remap jk to escape in command
[00:16:31] mode stupid stupid that's so stupid i can't believe people do that anyway people who remap
[00:16:38] f keys totally totally stupid as long as you're not remapping things that you need to do on other
[00:16:45] systems okay uh so anyway uh i love you people i love the people who recommend these things i hate
[00:16:53] those recommendations hate i hate those recommendations because i have seen what they
[00:16:57] do to people who try to get on a system that doesn't have their their precious you know rc
[00:17:01] bindings and like well that's that's like really old school okay boomer no all right uh it's not
[00:17:08] true you need to be able to be functional everywhere that's the reason you picked vi in
[00:17:14] the first place otherwise just pick emacs or vs code or any number of things right so if you're
[00:17:20] going to trick out your editor that's fine on your one computer after you've learned how to be
[00:17:24] productive on all the number the percentage of bad advice on the internet is overwhelming compared
[00:17:31] to the advice you can get from people who actually do this for a job and i'm talking about administering
[00:17:37] several systems at a time systems administration site reliability engineering i'm talking about pen
[00:17:42] testers and on all of these people i'm not talking about people who sit in front of the same computer
[00:17:47] all day every day and edit so i don't want to devolve into a war if you're going to do that
[00:17:51] kind of thing yeah then trick out your vim all you want trick out your your vi all you want remap
[00:17:55] whatever you want but just don't expect to be productive on other systems because but there are
[00:18:00] careers that and the careers that i am preparing beginners uh to take on are those careers the
[00:18:04] the careers where you're expected to operate on a BSD system.
[00:18:08] You don't know when you're gonna be logging into a toaster
[00:18:10] versus a server on Amazon, or an AIX machine,
[00:18:15] or a Solaris box.
[00:18:16] So there we go.
[00:18:18] All right, okay, done.
[00:18:20] Yeah, so here we go.
[00:18:21] This is all you really need to do.
[00:18:23] You just need to do I to insert,
[00:18:25] escape, learn the escape key,
[00:18:27] or the control left bracket if you really want.
[00:18:29] But I just put escape here so you don't have to be,
[00:18:32] no.
[00:18:34] save and quit and and in that so if you want to go to
[00:18:42] rwax.gg survive vi i think i might finally have this whoops vi survive sorry backwards
[00:18:54] vi survive it'll take you here i need to update it but just remember you only need to remember
[00:19:00] nine things all right you need to remember i escape the arrow keys colon wq colon w exclamation
[00:19:07] point and colon w thanks for coming uh i'm gonna take a break and when i come back we'll actually
[00:19:11] uh do more with vi
