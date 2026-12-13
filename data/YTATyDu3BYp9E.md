# Running Tests When Files Change • Golang, Linux, Vim, Tmux, LiveCoding

Shows how the 'gott' script reruns Go tests from a Tmux pane whenever files in the current directory or its subdirectories change. Walks through the chain of shell scripts behind it, including the polling loop and the use of find with a timestamp file to detect newer files.

Powered by Restream https://restream.io/

People have asked about my 'gott' command that I run to monitor for Go file changes and run the tests. Here's how. Code is all linked from https://rwxrob.live (as usual).

Chapters:
0:00 Rerunning tests on change and finding dotfiles
0:54 Inside the gott and go test scripts
2:02 The onChange script and its polling loop
3:00 Detecting changed files with find
4:37 Where to find the scripts online

`#golang #bash #linux #tmux #vim #testing #shellscripting #livecoding`

## Category

Science & Technology

## Transcription

[00:00:00] right now. So I was doing this earlier. I just noticed a comment on that, and I can actually
[00:00:05] cause this test to fail, and just by updating this file, it'll rerun the test case only once.
[00:00:09] It doesn't loop, and people have been asking how I'm doing that using vi-vim. It's actually a pretty
[00:00:15] simple combination of scripts, which I'll just quickly go through. So these are all in my .files.
[00:00:19] My .files are accessible from rdbxrob.live, which links you to gitlab.rdbxrob, and here's
[00:00:26] my .files. I recently just rebased the whole thing. And you can click on that and you can go
[00:00:32] specifically into scripts directory and you can see where they all are here. I mean, some of them
[00:00:40] are better than others, but this is just kind of organic. But yeah, gott is right here. And I'm
[00:00:47] going to show you in the terminal here so you can read it better. It's not very much to it, actually.
[00:00:51] So I'm actually just going to call it up.
[00:00:54] VIC is a way for me to be open VI.
[00:00:57] I'll just show you.
[00:00:59] So VIC, what is it?
[00:01:01] It's a command that...
[00:01:02] What is VIC?
[00:01:04] VIC is a command that opens up a fun command.
[00:01:06] It's like super easy to do it that way.
[00:01:08] I don't have to go look there.
[00:01:09] So VIC, GOTT.
[00:01:11] And this actually is designed to be run from a Tmux pane.
[00:01:15] It runs a GOT tool, which is just go test.
[00:01:18] And I'll show you that in a second.
[00:01:19] and then it runs another program called onChange, and onChange will just run whatever this command
[00:01:25] is with these commands, if anything in the current directory or any subdirectory changes. Let me show
[00:01:30] you those. The got is actually super easy. It's just run and go test. That's it, and it's just
[00:01:37] fast to write. I didn't do it as an alias or as an exported function from bash because I wanted to
[00:01:42] be able to share scripts with people at some point, and it's minimal overhead. Once upon a
[00:01:47] time i was really anal about about making everything exported functions it was one of
[00:01:51] the reasons i don't like z shell um over bash which you can't do you can't export functions
[00:01:55] in z shell the end also can't do bash completion tab completion in z shell another reason not to use
[00:02:00] it but um so let's do this let's do what the other one was on change see on this is where the magic
[00:02:08] you can probably guess what this is. This is using a find, which I love. I really love me
[00:02:22] some find. So here's, it's like, you know, one script does another one, right? So the Unix way,
[00:02:28] right? So here it is. OnChange calls has changed, which is where the magic is. And when that on
[00:02:35] it detects that something's changed, if any of the files has changed, then it goes in and calls
[00:02:40] whatever its arguments are. And in this case, it's just all true to on change, blah, and it just
[00:02:46] sleeps for five seconds, and then it calls on change. So this doesn't invoke any overhead at
[00:02:50] all. This is just mostly sleeping in this loop before it does a scan to see if something's
[00:02:55] changed every half a second. And how does that code work? This is where the find is. It's in
[00:03:00] has changed, if I remember right. Yep, here we go. So you had a gun. It's like a shell. It's like
[00:03:08] Matryoshka doll in Russia, right? So it has changed. It has changed calls. I usually do
[00:03:13] function calls because I never know. I'm going to have to cut and paste them into other bits of
[00:03:16] code. So this is my common way of doing this. And then we have a local .j file, and it runs
[00:03:21] changed. Well, what does changed do? Changed is, here's the finally we have the find. And what does
[00:03:29] this do? So this takes in the, looks up, makes it, creates a temporary directory with all the current
[00:03:37] changed files. It's doing some parameter expansion there to replace all the slashes with dashes so
[00:03:43] that I can keep track of the names without putting slashes in them. And then it makes a temp file
[00:03:50] and it writes, you know, those things to the file if it doesn't exist. Otherwise, it checks to see
[00:03:58] that file if all the files are newer than the last file so every time it runs it it writes a file
[00:04:03] that is just just uses as a time stamp and then it uses the newer comparison and find to see whether
[00:04:09] any of the files in the current directory of type f are that means zero type files not directories
[00:04:14] are newer than this file and if they are you know let's let's get a list of them all and return
[00:04:20] those um and so that way i can now if you pass a parameter to it it'll it'll it'll do you know uh
[00:04:27] it'll it'll pick a directory wherever you you point it at but but right now it's just it's just
[00:04:31] picking the current working directory so so that's what's going on with that um again that's all if
[00:04:37] you want to go find those you go to rbx uh you can go to rbx rob dot live which also has got all my
[00:04:45] my streaming information on here it's funny it doesn't show periscope on there
[00:04:48] oh i'm gonna have to redo that i i added the twitter thing and and that's a that's bork
[00:04:55] it's restreamed scrolled anyway if you go over here um and you can click on any of the other
[00:05:00] links i should probably add it actually i do have a twitter one right yep there it is but
[00:05:03] the git lab link will take you to here and then you can click on the dot files and go find it
[00:05:08] all right have fun with that uh i tell you what it sure sure has been nice to have um i uh
[00:05:15] I, at one point, was just looping, and it was annoying because it was blinking on the screen all the time.
[00:05:19] So, have fun.
[00:05:20] If that works, let me know.
[00:05:22] You know, come chat or leave me a comment.
[00:05:24] All right, bye.
