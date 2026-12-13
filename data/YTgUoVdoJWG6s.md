# 🎬 STOP Piping cat Into while Loops in Shell! You'll Lose Your Variables

Explains why piping cat into a while loop in shell scripts is wrong: the loop runs in a subshell, so changes to variables such as counters are lost when it ends. Shows how to feed the loop with input redirection instead, mentions here strings and feeding in command output, and demonstrates how ShellCheck catches the mistake.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Why bad cat loop advice is dangerous
0:56 Feeding a loop with input redirection
1:57 Where the cat habit comes from
3:37 How piping cat breaks the counter
4:16 Subshells and why variables are lost
7:43 Fixing it by removing the pipe
9:04 Catching the mistake with ShellCheck
11:11 Final recap

`#bash #shellscripting #linux #shellcheck #terminal #commandline`

## Category

Education

## Transcription

[00:00:00] I'm going to make another video about this. I am so tired of this. I used an exclamation point
[00:00:05] and a capitals on my title because I am so tired of seeing lame ass stack exchange answers that are
[00:00:14] totally wrong. They're not only wrong, they're dangerous in ways that are so subtle. Most people
[00:00:21] don't even know what's going on and I'm going to demystify that for you right now. So I'm not even,
[00:00:27] I'm just going to jump right to it. I'm not even going to write it. Okay. So let's say you have a
[00:00:29] file and the file has so we have a file called tempo and inside of the file is the three lines
[00:00:35] something here right this is what you want to happen this is what you want to happen but this
[00:00:42] could be bash or shell or z shell or fish or whatever every single shell does the same thing
[00:00:47] now i put a declare here which is a bashism but you don't even need that i put that there somebody
[00:00:51] said hey if i put a declare that that'll fix it nope so here's the wrong way we're going to get
[00:00:56] to that in a second i want to talk about how to do this right the right way to send a file to a loop
[00:01:04] or to anything is using the here operator with the less than sign that is the right way to do it and
[00:01:10] by the way if you're in bash uh you can do all kinds of modifications on this you could make this
[00:01:15] into uh if you're in bash you can make it into a string uh something here you know um and you can
[00:01:24] you know, do that kind of thing. Uh, you know, we can do this one here. I don't even know if that'll
[00:01:30] work. I don't know. Nope. Guess not. But, uh, or you can do a command if you want to end up a
[00:01:36] command. So I'm giving you all the options here. You can put a command here. You could do a LS or
[00:01:41] something, right? And that'll send LS, uh, into it. And then you get, you get the total count of
[00:01:46] nine. Uh, those are, there's really, the last two that I did, those are kind of, I think they're
[00:01:50] bash-isms, they may be a k-shell as well. They might not work in POSIX necessarily, but they're
[00:01:54] definitely cool. But the one standard thing that's always been a thing is just piping a file into a
[00:02:00] loop, into anything, right? And I think we figured the original out because the most common way to
[00:02:06] edit, to show a file without actually opening it is cat. So I believe the history of this error,
[00:02:12] this totally wrong thing that people are doing has been coming about uh because of other reasons
[00:02:20] so um what i do here i do temp foo i think i meant what a temp was a temp bar
[00:02:25] is a temp bar but yeah okay it's bar um so so we have been doing this since the dawn of time
[00:02:32] somebody asked me well how do you see this concept of a file well counting a file like that even
[00:02:36] it's not concatenating two files together that's pretty standard way to do it and i think the
[00:02:39] reason for this error is because people do stuff like this you know they want to see uh you know
[00:02:44] they I don't know they they they want to filter it or they want to you know I don't know awk
[00:02:51] something I mean there's a million things that people like to do and as I've said before I awk
[00:02:55] and set and tr and cut on the command line they kind of make sense because they're being added in
[00:03:00] a pipeline chain and it's just convenient to do that uh and they're subshells and you don't really
[00:03:05] care about performance. But when you start to put that into a shell script, then you've crossed the
[00:03:10] line. Now you're doing it wrong because you didn't need that subshell, first of all. And then you're
[00:03:14] also shadowing variables. So we're going to get to that, I promise. So if you do the awk like this,
[00:03:18] you do awk print. This is a very popular thing to do. We have one thing in there, so it's not
[00:03:24] really useful. But you could do print something and then that. So I mean, this is pretty common
[00:03:32] you know transformation that's happening and i believe that's why this happened so people started
[00:03:37] doing that so then they'll copy and paste that kind of syntax into their file and they'll do this
[00:03:43] all right i'm going to uncomment this so you can see how bad it is uh whoops that's another filter
[00:03:51] command so uh so we're going to uncomment that and now we have we've got cat temp bar same exact
[00:03:58] thing. I'm going to save this and watch down here and watch what happens. The count should be three
[00:04:04] and now the count is one as one. Why? Why? Why? Think about that long and hard and make sure you
[00:04:16] understand why. Because when you're coding in shell, you are not coding in Python. You're not
[00:04:21] coding and in you know whatever else you're coding shell scripts uh and the way is the data
[00:04:31] not going in the right direction the data the the reason this is happening the short answer
[00:04:37] is because everything after the bar is a sub process sometimes called a sub shell
[00:04:45] and in order to understand this you have to look at your process tree
[00:04:51] and kind of get a sense of how processes work right so a process that starts another process
[00:05:00] gives over its variables and memory and and and and file uh open file descriptors all of it all
[00:05:09] of its resources it hands them off it hands a copy somebody somebody said this is akin to
[00:05:14] to functional programming. It passes by value, to get into the C kind of lingo,
[00:05:19] all of its state to the child. And then the child has that state and can do the same things
[00:05:28] with the state. That's why it doesn't fail. The reason this doesn't fail is because there is a
[00:05:33] count in the while line. You can consider all of these lines right here to be a separate program.
[00:05:39] They're a separate program, okay?
[00:05:41] These lines from right here, down here,
[00:05:44] that is a separate program inside a program, right?
[00:05:48] It's another reason not to do it.
[00:05:50] It's inefficient because it runs a separate process.
[00:05:52] So that child process gets the environment.
[00:05:56] Now, you know, there's a lot of people try,
[00:05:58] people keep, I've had people try this, myself included.
[00:06:00] They've tried to say, well, how can I change this,
[00:06:04] the parent variable?
[00:06:05] And the answer is you can't.
[00:06:07] And the reason you can't is, think about it for a second.
[00:06:09] think about a second think about if you wrote a program let's say oh i don't know maybe the maybe
[00:06:14] the system d even let's not argue about system d right now but let's say let's say that the parent
[00:06:19] program system d allowed child processes to change its running state
[00:06:26] the world would collapse because of how insecure that is you would be changing all the variables
[00:06:35] of the parent state you'd be changing the very and by the way if that ever does become a thing
[00:06:41] that's allowed on accident or something run screaming and write a cbe because that is a
[00:06:46] massive massive security flaw so what you might think is a bug in the shell and everything's
[00:06:51] actually protecting you and what this is doing is so you can think of it as passed by value you can
[00:06:55] think of it as as as functional programming in other words everything gets a new copy
[00:07:00] we're never changing the thing that came in where we just get a copy and we can work with it but
[00:07:04] that's the way to think of it when you're doing it this way. And so the reason this is so, so wrong
[00:07:10] is because by making this while loop into a separate little program, you can't even tell
[00:07:16] it's a program because it doesn't look like it. You're used to coding Python and JavaScript and
[00:07:21] all this other stuff. You're used to it all being run by the same interpreter.
[00:07:25] But that's not the case with shell. Every single command, it's really hard to distinguish between
[00:07:31] when something becomes another program
[00:07:33] that's running underneath the current program
[00:07:35] or it's a keyword, you know,
[00:07:38] and that can be confusing in shell, I admit.
[00:07:41] Shell's been around for a while.
[00:07:43] So the fix for this is to not make it a separate program.
[00:07:47] By putting cat as the priority,
[00:07:49] cat is the program that's running.
[00:07:51] Cat is a sub-shell, by the way.
[00:07:52] When you run cat, this bash program gets to this line,
[00:07:56] and if I were to run this, if I were to actually do it,
[00:07:58] you would see cat running as a sub-process, right?
[00:08:01] And then have a sub-process of that would be this little while loop here.
[00:08:05] And this while loop would be yet another sub-process because it's after the bar.
[00:08:10] So it would run in its own sub-shell as well.
[00:08:13] So that's like three sub-shells of depth.
[00:08:16] And so by the time it gets here, this count works because it inherited the original one.
[00:08:20] But by the time those programs all run and get done, you know, the parent program's like,
[00:08:25] I don't know what you're talking about because my count is still the same.
[00:08:30] And that's where you get the one.
[00:08:31] That's why it comes back to one.
[00:08:34] Because it has no sense of it.
[00:08:37] It doesn't know what's up.
[00:08:37] So again, the fix here is to remove that
[00:08:42] and to make it all the same program.
[00:08:45] And this is why I can emphatically and objectively
[00:08:49] and truthfully say putting cat in front of a while loop
[00:08:53] instead of feeding it this way is wrong.
[00:08:57] it's wrong on so many levels and it's dangerous because people are going to write code. It's going
[00:09:03] to look like it's correct. And it's not. In fact, if you want to be safe, I'm going to, I'm going to,
[00:09:08] I'm going to show you one last way to save yourself. So you don't have to be afraid to
[00:09:11] write shell scripts. This, when I show people stuff like this, they get really afraid of shell.
[00:09:15] They're like, I don't want to use shell. I love shell. She bash is my favorite language.
[00:09:18] But if you, if you do it right, so if you're really scared about that,
[00:09:24] uh, shell shock, shell check. And shell check will tell you. There you go. In fact,
[00:09:31] let's zoom in on it. There he says there shell check is your best friend. All right. Let me
[00:09:36] clear and do that again. So shell check catches this problem for you right away. And you can read
[00:09:42] all about it. You don't have to listen to me rent. You can go read the experts who wrote shell check,
[00:09:46] which I think, I think of all the tools made in the last decade, if not two decades, shell check
[00:09:52] is the most powerful utility for auditing
[00:09:59] that I've ever seen.
[00:10:00] And I personally believe that you should run
[00:10:03] every single thing, no matter how simple it is,
[00:10:06] through ShellCheck, and it will catch this.
[00:10:07] If you run ShellCheck, so if you're afraid,
[00:10:10] if you're afraid, you're like, oh my God,
[00:10:11] which I've seen is WC-L, no harm, but it was just wrong.
[00:10:15] Yeah, people do that.
[00:10:17] They do all kinds of stuff like that.
[00:10:17] Yeah, so here we go.
[00:10:19] It says, it'll even tell you.
[00:10:21] And by the way, if you click on these wiki links, these are really amazing.
[00:10:25] You can go out here and you can get all of this explanation about how this thing isn't working or should work.
[00:10:30] So here's the web one.
[00:10:33] And it's got an entire, see companion, blah.
[00:10:36] It's got an entire educated explanation of all the problems with it and why it works.
[00:10:42] The people who made this are brilliant.
[00:10:44] This is one of the projects that I actually pay money to.
[00:10:46] I support because I think it's so amazing.
[00:10:48] It's so amazing.
[00:10:49] It's revolutionizing shell programming and it's opening the doors for people who have
[00:10:54] been terrified of shell programming because it can be dangerous, particularly POSIX shell.
[00:10:59] POSIX shell is dangerous.
[00:11:01] It's completely unsafe, way more unsafe than bash.
[00:11:04] People ask me why I do bash instead of zshell and POSIX.
[00:11:06] I'm like, because it's safer.
[00:11:08] That's the number one reason and more powerful.
[00:11:11] So if you want to go read, you know, all about it, you can go read it there, but just stop
[00:11:15] doing it, please.
[00:11:16] Stop it.
[00:11:18] And definitely don't argue on Stack Exchange that everybody should just do it because it's
[00:11:22] not.
[00:11:23] It's totally wrong.
[00:11:23] It's wrong.
[00:11:24] Have I said that enough times?
[00:11:29] I think I probably have.
[00:11:31] All right.
[00:11:32] So that's all I have to say about that.
[00:11:34] One last look at it as we go.
[00:11:38] And then I'm going to think.
[00:11:40] So this is the wrong version.
[00:11:41] What are we doing?
[00:11:44] Where's my while loop?
[00:11:45] Did I kill it?
[00:11:45] Oh, there it was.
[00:11:47] Okay, here we go.
[00:11:48] Oops, wrong one.
[00:11:49] Oh, that's my other program.
[00:11:52] I've killed myself.
[00:11:54] Oh, well.
[00:11:55] So anyway, that's it.
[00:11:57] That's it.
[00:11:58] Don't do that.
[00:11:59] Do this.
[00:12:00] I'm not leaving that way.
[00:12:02] I refuse.
[00:12:03] I'm going to put this in the show notes or something.
[00:12:06] Actually, I can't because it's code.
[00:12:08] So I'll put a link to a Zettelkasten link about this.
[00:12:11] So you can recreate this.
[00:12:14] But again, just run shell check.
[00:12:15] Just run shell check.
[00:12:17] you'll be happy. Bye.
