# Vim or Graphic Editor (IDE, VSCODE) with Vim Key Bindings? Vi is Firefighter's Choice

From 2020. I may have changed my mind on some of this.

Answers a viewer question about whether to build an IDE out of Vim or use an IDE such as VS Code with Vim key bindings. Argues that an IDE makes sense for long-term work on a large codebase on one machine, while system administration and security roles call for fast editing with plain vi or Vim on any remote system, especially during emergencies.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Viewer question: Vim or an IDE
0:44 When an IDE makes sense
1:45 Is Vim missing modern features
2:46 Why command line skills matter
4:05 Editing remote systems under emergency pressure
5:06 Remote editing with VS Code
5:36 Right tool and IDE strengths

`#vim #vscode #linux #vi #ide #sysadmin #commandline #sre`

## Category

Science & Technology

## Transcription

[00:00:00] So we have a question from HLena, which is a great, great question.
[00:00:05] I really love this question.
[00:00:06] I love VI and its key bindings, but I really miss modern IDE interfaces.
[00:00:09] Should I try to make IDE from Vim or should I use IDE with Vim bindings?
[00:00:13] And I've already made another video that shows how I used VS Code for a full two years
[00:00:18] and frankly abandoned VI and Vim for any kind of thing except for server work for a very long time
[00:00:24] for many of the same reasons that people like to use VS Code.
[00:00:28] Some of the smartest people that I have in my mentor community won't touch VI unless they have to.
[00:00:33] But to be fair, they are also the kind of people who are really into machine learning.
[00:00:39] They're really into projects that are on that computer and they never leave that computer.
[00:00:44] And that's really the answer.
[00:00:46] My answer is that if you are, the more inclined you are to be on a single system, the more, and by the way, the more lines of code that you're editing and working with, the more I think an IDE matters, you know, a big one.
[00:01:04] And whatever that if it's a graphic ID, if it's a terminal at that point, I don't really think it matters because the whole point is you want to be efficient in your way on that computer.
[00:01:14] And you don't need to be effective on another computer.
[00:01:18] I still believe everybody who starts out should be effective on multiple computers.
[00:01:23] Yeah. And so all of the IDs and I'm not going to I'm not going to go through and rate them all.
[00:01:29] But the answer is yes. I do think that having an IDE is fine. And I think you should use an IDE. People reminded me that Linus Torvalds uses micro Emacs. And Stalman uses Emacs. Emacs is just another IDE.
[00:01:45] and frankly most and so a lot of people use big ide's uh has become vim is vim is lacking many
[00:01:51] modern features uh i i disagree with that uh you'd have to name a modern feature specifically uh for
[00:01:58] me to be able to respond to that i think vim unfortunately can be tricked out so much right
[00:02:03] now and that's what neo vim is trying to be uh that it's basically got emacs envy and that's fine
[00:02:09] that's all fine it's not something i would ever do i think it's silly to write a node plugin for
[00:02:13] your vim but my point is that uh yeah integrated development environment so if you want to use you
[00:02:21] know vs code or any of the ones that are out there uh lightweight heavyweight terminal based uh if
[00:02:27] you are going to sit in front of the same screen on the same computer writing working on the same
[00:02:33] coding projects for months at a time then it makes so much more sense to do one of these things and
[00:02:39] and I'm okay with that. I'm totally okay with that. However, this is where I want to really
[00:02:46] punch home. I've talked many times on the stream about my focus for beginners is on becoming
[00:02:55] site reliability engineers, systems administrators, pen testers, security analysts, security
[00:03:01] engineers. And that is what I did. That is my core interest. That's what I did for many,
[00:03:06] many years. And so my priority, and it's not just my priority, it's the priority of any of these
[00:03:12] teams in any big company or small, is to be productive on any command line. And I mean any
[00:03:18] command line. Windows, usually Unix or Linux, but even Windows. And so as soon as you start talking
[00:03:23] about being productive on any command line and being able to edit files on any command line,
[00:03:29] The choice to do VI or Vim without any Vimisms becomes much, much more important because it's
[00:03:38] about speed in this career. When you are doing system administration, you're making up good
[00:03:43] things, but then all of a sudden, you're called on to save the day, and that requires being able
[00:03:48] to be very effective very quickly over a remote system, which means having wicked good terminal
[00:03:54] skills, knowing how to use the terminal emulator, knowing how to use, you know, a multiplexer lag
[00:04:00] screen, and above all, knowing how to edit files quickly and effectively with nothing but a terminal
[00:04:05] and the editor that was on that computer. I have been in many situations where we were staying up,
[00:04:13] we had global calls, we were trying to save computers from catastrophic crashes, and I'm not
[00:04:19] exaggerating. And we, one of them, we had a guy fall asleep on the bridge call. It was really
[00:04:24] funny. But in those instances, people, you know, vice presidents are on the phone with you
[00:04:32] and they're listening to everything you do. You got it done yet? Got it done yet? And when you
[00:04:35] have that level of pressure and you're logged into a remote system and anything you can do
[00:04:40] could make it worse or cause them to lose data, you start to care about these things. You start
[00:04:46] to care about having muscle memory across the board on multiple systems you can start to care
[00:04:51] about being effective immediately on any unix or linux system and that's where my priorities lie
[00:04:57] so you're not going to find me regularly particularly now that i'm going for an oscp
[00:05:02] and stuff like that you're not going to you're not going to find me regularly yeah low bandwidth
[00:05:06] as well using high-end systems so you know everybody who uses vs code always tells me well
[00:05:11] you know, you can remotely edit files with VS code now.
[00:05:14] I'm like, okay, imagine me in this scenario
[00:05:16] where we're on an emergency bridge call
[00:05:18] because we have to save a computer
[00:05:19] that's on its way down
[00:05:20] and we want to take it down gracefully.
[00:05:21] And I have to get onto the system
[00:05:24] and edit files and stuff.
[00:05:25] And I can't do so
[00:05:26] because I have to fire up VS code.
[00:05:28] Oh, if I had to tell an engineer or a vice president,
[00:05:30] give me a second, I have to fire up VS code
[00:05:32] so I can remotely edit this file.
[00:05:34] Do you see how silly that sounds?
[00:05:36] So as always, it's the right tool for the job.
[00:05:41] you know I have obvious biases towards VI because that is my history that is my focus that is where
[00:05:48] I want to go I want to stay in satellite ability engineering and development and so I I choose to
[00:05:54] keep my memory my finger memory fresh and knowledge and you know and able to do anything
[00:06:00] with VI even if it means that that I might not be able to do some of the things that that that
[00:06:04] are nice for example uh symbol uh renaming like is this thing an ID can do really well
[00:06:10] you want to rename a function in a thousand files. Well, it can be done with the shell,
[00:06:14] but it can be done much more reliably and quickly with an IDE that's designed to do that. So there
[00:06:20] are obvious great, great. Yeah. Vim's the firefighter's choice. And, and, and, you know,
[00:06:24] that's, that's, I like that you put it that way. So survive. Yeah. All right. So any other questions?
