# 🚀 Linux Command Line Field Guide (Cheat Sheet): Make Your Own with an AI Agent

Rob starts the Linux Command Line Field Guide series, also called a Linux command line cheat sheet, by building a field guide live on GitHub, in the browser first and then with an OpenCode agent that edits the notes through pull requests. Rob explains why to write your own field guide instead of buying a book, how to write it in Markdown, and how to turn the repo into a website with GitHub Pages. The commands covered are type, man, help, info, more, less, cat, tac, echo, printf, xargs, pwd, cd and ls, along with arguments, quoting, redirection, file descriptors, clobbering and here documents. Rob also asks whether man pages still matter in the age of AI agents, and why to check an agent's answers against the manual.

The field guide: https://github.com/rwxrob/linux-command-line-field-guide
Read it online: https://rwxrob.github.io/linux-command-line-field-guide/

This series was called the Linux Command Cheat Sheet when this stream was recorded, so Rob says "cheat sheet" in the video. It is now the Linux Command Line Field Guide.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Welcome to the Linux Command Line Field Guide series
3:00 Create a GitHub account and a repo
8:00 Make your own book instead of buying one
10:00 Writing a README in Markdown
13:00 Issues and labels
18:00 Reading your field guide on your phone with Obsidian
23:00 The man command
29:00 Turning the repo into a website with GitHub Pages
48:00 Telling your agent to prefer your field guide
50:00 Do man pages still matter with AI agents?
55:00 The help and info commands
1:06:00 Letting an OpenCode agent update the field guide
1:19:00 more and less
1:38:00 cat, subshells and file descriptors
1:50:00 Redirection and clobbering
1:57:00 tac and bat
1:58:00 Rethinking the order of commands
2:07:00 Why type should come first
2:20:00 printf and quoting
2:31:00 xargs
2:34:00 Arguments, command substitution and here documents
2:43:00 pwd and cd
2:49:00 ls and hidden files
2:54:00 Review of the commands covered
3:04:00 Renaming the repo and wrap-up

`#linux #commandline #fieldguide #cheatsheet #linuxcheatsheet #github #bash #terminal #opencode #beginners`

## Category

Science & Technology

## Tags

linux command line cheat sheet, linux cheat sheet, linux commands cheat sheet, linux command line field guide, linux field guide, linux commands for beginners, learn linux command line, bash cheat sheet, terminal commands, make your own cheat sheet

## Transcription

[00:00:00] hey welcome to day one of linux command cheat sheet uh series so this is a hopefully a video
[00:00:08] series that has focus on what the main commands from linux are very quick summary of what they
[00:00:19] are and why you need them with the intention of you putting them down in your own notebook
[00:00:28] I call it a codebook. It's where you have runnable code inside of some form of notebook that's
[00:00:37] written in Markdown. So we're going to talk about that, about how to make one right off the bat
[00:00:41] before we keep going. We've talked about that in other videos, but we're going to talk about it
[00:00:45] here as well. So that's going to be the first thing we're going to do today. And then we're
[00:00:48] going to cover these 14 commands. And I won't read them all out now, but these commands are
[00:00:54] the ones that are primarily involved with knowing where you are
[00:00:59] and getting your orientation. So being able to read and get help
[00:01:03] and being able to understand where you are
[00:01:06] and to work initially with the files
[00:01:11] on the system. And we are going
[00:01:15] to deep dive into what does it mean to be a file on Linux and Unix
[00:01:19] and all of that. We are not going to
[00:01:23] really get deep into the origins of Linux and Unix and all of that. I'm going to try really
[00:01:28] hard to keep you from that. If you want that, you're going to need to come to one of the other
[00:01:33] videos that I'm going to be producing that are related to that, including an entire video series
[00:01:41] about how to combine Linux and specifically the OpenCode agent and to get a terminal and to get
[00:01:49] Linux on your machine. That is not included in this Linux cheat sheet series. It assumes you've
[00:01:55] already done that. If you want that, go watch the other video series, which maybe I'll even put a
[00:02:03] link here, but there will be another playlist that's designed to help you get set up so you
[00:02:08] can do all the fancy things you're going to see me doing when I'm not teaching one of these
[00:02:13] commands or demonstrating one of these commands. Okay, so let's jump in as they say. Don't forget
[00:02:18] to like and subscribe. I think I'm the worst YouTuber ever. Okay, so let's get into it. The
[00:02:27] first thing you need to do, it's sort of a prerequisite, is you need to go onto GitHub
[00:02:31] and get an account. And I don't even need to show you that, all right? But once you get a GitHub
[00:02:39] account, okay, you're going to go get GitHub.com. I'm already logged in, so you're going to see
[00:02:46] mine is already here right but once you get a github account then you should probably make
[00:02:53] a repo that you can use for this work and i'm going to go ahead and do that now
[00:02:58] you don't know the command line yet so you don't know the github command line tool which we will
[00:03:05] eventually cover um but i'm going to use the the graphic tools for this because i'm assuming that's
[00:03:14] all you know all you have right now all i'm assuming about you is that you have a linux
[00:03:19] command line in front of you on a terminal and that's it i'm not assuming anything else about
[00:03:26] you at all you're like oh my gosh i have this like blinking prompt thing and i have no idea what i'm
[00:03:31] doing okay that is my target audience in case you're wondering if you're a veteran out there
[00:03:38] and you want to help everybody out please come on in join me on twitch by the way on twitch.com
[00:03:42] dot tv slash rwx rob if you want to come please please please come in and have fun helping us all
[00:03:48] out okay so i'm on github i create an account however you do that you guys know how to create
[00:03:54] accounts if you don't know how to create an account because you're too young if you're under 13 by the
[00:03:58] way get your mom and dad to help you because technically you can't have a github account
[00:04:02] but that's up to you to come up with um create yourself a github account and we're not going to
[00:04:09] argue about why github not doing it not here okay just do that um and then you know you're going to
[00:04:18] need to do the next step so the next steps are make a new repo technically that's not in the scope of
[00:04:23] this of this series but i'm going to show you so you click here there are so many ways to create
[00:04:29] a new repo but this is the graphical way to create a new repo uh you tap on create new create a new
[00:04:34] repository, and you call it, um, Linux, uh, what should we call it? You can call it cheat. You can
[00:04:44] call it Linux command cheat sheet. You can call it Linux commands. You can call it, uh, CLI cheat
[00:04:52] sheet. I'm going to call mine Linux command cheat sheet. I know that's really long, but that way
[00:05:00] you'll be able to find it okay and then i'm going to put demo at the end of mine you don't need to
[00:05:05] do that i'm going to do that because i'm going to be interactively working on this i don't want it
[00:05:10] to conflict with other stuff plus i'm going to make it public and generally speaking you do not
[00:05:15] want this repo to be public okay until you've polished it up a little bit let me tell you why
[00:05:21] you are judged based on your github repo
[00:05:25] that's all i'm going to say about that uh when people evaluate you for uh friendship or employment
[00:05:34] they go to your github and they check you out because that's what github is github is like
[00:05:41] the social you know what is it called the social media platform for developers or something like
[00:05:48] that but the truth is they actually do check you out and i know on good authority i actually had
[00:05:53] somebody tell me who does this. They were a senior person, um, uh, who also offered me a
[00:06:01] quarter million dollar job, by the way, um, who told me point blank, they use a service that they
[00:06:09] don't broadcast and advertise out there that they pay for to evaluate new hires based on their
[00:06:15] GitHub repos. So don't put beginner stuff in your GitHub repo, unless you want to be seen as a
[00:06:23] beginner you do need to manage your perception a little bit here and you want to present yourself
[00:06:30] as somebody who's senior uh eventually so while you're starting out um you know just just just
[00:06:40] don't put the beginner stuff publicly available uh well they shouldn't judge me because i'm just
[00:06:46] starting out i want people to know that i'm just starting out i'm authentic i don't you know what
[00:06:49] I agree with all of that, but don't do it right now.
[00:06:51] There's just no need, okay?
[00:06:52] Wait until you have an actual project that you want to showcase and put that out there.
[00:06:56] And by the way, if you go look at my repos, you'll see that I don't do that because I'm
[00:07:01] a live streamer and I'm constantly putting public demos out there.
[00:07:03] And anybody that goes and looks at me is going to know that that's what I'm doing.
[00:07:07] So I don't mind that they see that that's what I'm doing.
[00:07:09] In fact, I want them to know that I do those things because that's a big part of my identity.
[00:07:13] Just don't put anything out there that you don't want to, you know, like, for example,
[00:07:18] Don't live stream in your pajamas.
[00:07:19] Somebody might get the wrong idea about you.
[00:07:27] They might think that you're not serious or something.
[00:07:30] Okay.
[00:07:32] Oh, enough of that.
[00:07:35] Enough of that.
[00:07:36] For those of you who don't know, it's the day after Christmas,
[00:07:38] so I'm a little happy.
[00:07:40] Also, I've been drinking coffee.
[00:07:41] So make your reboot.
[00:07:42] Scroll down.
[00:07:43] We're going to go choose visibility.
[00:07:44] This is where you would change it, right?
[00:07:45] You would change it to be private.
[00:07:48] here. Okay. I'm going to keep mine public for obvious reasons, because I want you guys to be
[00:07:52] able to go in there and get a sense of this. Don't copy mine, by the way, make your own,
[00:07:57] make your own. Why? Because it'll stick in your head better. If you go do this and you write it
[00:08:04] yourself, it'll stay in your head better. What book should I get, Mr. Rob? None. Don't get any
[00:08:09] books. Make your own book. Make your own book. Make your own book. That's the third time I've
[00:08:14] set it, create repository. And what do I mean by book? It's not a book. It's a GitHub repo. It's
[00:08:19] got code in it. Yes, it does. But it's also going to have something else in it. Yeah. It's going to
[00:08:26] have your repo. Okay. Now, this is a part of the video where I'm going to get very confused and you
[00:08:37] might get confused too we need to put things in the to this repo without having it on our machine
[00:08:46] on our terminal now everybody who knows me knows that the first thing i normally teach you here is
[00:08:51] how to get that repo from github down onto your computer but this is one of those chicken and the
[00:08:58] egg loop things you kind of got to know how to use the terminal before you can bring something
[00:09:03] down onto your terminal so you know permit me to just encourage you today to not do any of that
[00:09:12] okay so today what we're going to do is we're just going to use the graphical user interface
[00:09:17] vomit vomit vomit uh but we're going to use this only because that's all we have we're going to
[00:09:25] imagine that you're an absolute beginner who is terrified of the terminal and you're you're happy
[00:09:30] with mousing around and playing video games and hopefully i'll cure you of that i still play video
[00:09:38] games don't be mistaken okay so here we go how do i change what's in my repo mr rob i don't know
[00:09:44] okay so you can click i've already covered this in other videos i'm going to do it again
[00:09:46] you can click on create a code space if you want to do the really crazy way of doing it
[00:09:52] or you can just go down here and do this simple way and say yes i would please like a readme can
[00:09:58] you please, you can either create a new file, like it says here, or you can click on README
[00:10:04] and get a new README file.
[00:10:05] Let's go ahead and make a README file.
[00:10:06] Let's talk about what a README is.
[00:10:08] So a README.MD file, all caps README, has become a convention of documenting a directory
[00:10:15] in a repo.
[00:10:16] And the README at the top level of a repo, this one being Linux Command Cheat Sheet Demo,
[00:10:21] is normally the place where you document everything that you want to know about this, right?
[00:10:27] and as you can already see I'll zoom in for you a little bit hopefully here we
[00:10:32] go so as you can already see you've got you've got this this thing here now you
[00:10:37] can click on preview here and it'll allow you to preview it and this is this is
[00:10:42] something you see this actually a link here that's an anchor link that means you
[00:10:46] can put that URL someplace else and be able to link to it if you wanted to give
[00:10:52] a link to somebody else. Okay, so what is all of this? So before we can start creating the best
[00:11:00] Linux cheat sheet ever made that you're going to make yourself, you have to know how to write a
[00:11:06] cheat sheet. So we have to start by helping you understand how to write stuff in Linux.
[00:11:16] And I'm not talking about editors.
[00:11:18] I'm talking about how do we format it.
[00:11:21] And the first answer is just write text.
[00:11:25] If you wanted to, just do Linux command cheat sheet.
[00:11:30] And then say, here's my cheat sheet.
[00:11:35] Right?
[00:11:38] And then you just click on preview over here.
[00:11:40] You can see what it's going to look like.
[00:11:41] I'm like, wow, wouldn't it be cool if I could make that into some sort of like header?
[00:11:45] Well, okay, so now it's time to talk about Markdown.
[00:11:47] Markdown, as opposed to Markup, HTML, ML stands for Markup language.
[00:11:54] Markdown was made by a guy named John Gruber and Aaron Schwartz,
[00:12:01] and it was designed so that they didn't have to write HTML,
[00:12:05] they could write this instead.
[00:12:07] And then they write Markdown, and Markdown has since become
[00:12:11] the language of the internet and the language of agents and AI.
[00:12:15] so it is i suspect the most important language you can ever learn i actually had a friend of mine
[00:12:21] independently text me out of nowhere one day and said you were totally right that markdown is the
[00:12:27] most important language to learn and it was it's not really a language it is a language right it's
[00:12:32] not a programming language though it's a mark up language which means you put marks and stuff in it
[00:12:37] so that it changes how it displays now you got this really fancy header right so your first task
[00:12:44] is and put this on your to-do list in your cheat sheet okay actually oh i'm going to show you
[00:12:50] something really cool about git okay let's say you want to manage your own to-do list right
[00:12:55] well what if you could manage your to-do list and use github at the same time and practice things
[00:13:00] that you would use like in a team on a whether it's on a red team or you know on some boring
[00:13:07] you know corporate job click on issues here okay so let's go ahead wait first of all let's save
[00:13:13] this, right? Here's my cheat sheet. So we're going to put it down on commit changes. We're going to
[00:13:18] click on commit changes, revise, readme, and add description. So it added a commit message for you.
[00:13:23] This is the equivalent of saving in Microsoft Word. Click on commit changes, and it's going to go
[00:13:29] ahead and save it for you, okay? It gives you, you know, here's your about, and now you can see that
[00:13:37] the readme.md file, because it's special, when you come to this page, it's the first thing that shows.
[00:13:43] And if you want to get really crazy, let me show you a couple other really crazy things you can do.
[00:13:49] So the first thing is you can add an issue any time if you think about something you wanted to do later,
[00:13:58] but you don't want to work on it right away.
[00:14:00] So you can go to issues and you can say, oh, we don't have any issues.
[00:14:04] Okay, we're going to make a new issue and we're going to say learn markdown.
[00:14:11] Okay. And we're not going to do it right now. You're going to need, this is the Linux Cheat
[00:14:16] Sheet Command, you know, video series. It's not the Learn Markdown series. This is something
[00:14:20] you're going to need to go do, but it's super easy to do. And you know how to learn things,
[00:14:25] right? So go do it. Actually, no, uh, I'm going to actually amend this. I'm going to say GitHub
[00:14:30] flavored, uh, Markdown. So we're going to add an issue here and I'm going to put create down here.
[00:14:38] uh let's put it here i'm going to say learn specifically github flavored markdown so that
[00:14:45] i can create my own cheat sheet here with examples and code and everything so it looks pretty
[00:14:52] also so that i can make a website just using github and nothing else
[00:14:59] all right so i'm using a thing called super whisperer you have to learn about that in
[00:15:04] in another video if you want to. I cover that in the other series. It's called agentic terminal
[00:15:10] velocity. So this is how you make it. You click on create, and that'll make you a nice, happy new
[00:15:19] repo, I mean, issue on your repo. A more focused timeline got it. And there's no labels on it. If
[00:15:27] you want to put a label on it, you can actually go to labels and say, I want this to be,
[00:15:33] uh well you can even make new labels uh you could say to do how about that make a label
[00:15:41] make a new label call it let's make this label called to do uh new label and say label uh label
[00:15:49] name to do a description um a label that's just something i need to do later because i would
[00:15:55] rather manage my to-do list as labels and issues
[00:16:01] my description is too long all right fine i don't need no stinking description
[00:16:04] create we want it to be green um and what color goes that let's go back one page wait i need what
[00:16:15] happened here okay issues i got one issue learning get a flavor markdown and now i'm going to give it
[00:16:20] a label i'm going to give it the to-do label there there now it's saved automatically it's
[00:16:25] on a to-do label now you can click on to do and you can see all your to-dos
[00:16:30] uh, except for this one. I don't know why. So let's click on issues. Uh, so yeah, it has a big
[00:16:38] to-do by there and learn, get flavor markdown. So there are lots of other things you can play
[00:16:42] around with on GitHub to manage your project. Most companies use GitHub to manage most of their
[00:16:47] projects. They'll add it with, uh, something like Jira or some other system, but GitHub issues and
[00:16:54] is something called a part of GitOps, which is a really great way to manage all of your projects.
[00:16:59] And that includes projects that don't have anything to do with source code that are about documentation.
[00:17:05] I write my books and my video content editor issues are out here if you want to search that.
[00:17:10] All of that stuff is on my GitHub.
[00:17:12] By the way, I'm just going to put a little request in.
[00:17:15] Please go to rwxrob on GitHub and give me a star, give me a follow.
[00:17:21] You can go to this repo if you want.
[00:17:25] you can go find this repo now uh learn get uh linux command cheat sheet demo and you can sign
[00:17:31] it or you can follow it and that's what that's the social element of github okay so i think
[00:17:37] we've covered github pretty well now um and i'm going to assume from this point on in the video
[00:17:42] that you now know markdown enough to create your own codebook your own cheat sheet and you don't
[00:17:53] need me for that so i'm going to click on code for this repo over here uh there was one last thing
[00:17:59] that i wanted to show you about uh when we write code here and that is how to to make it accessible
[00:18:05] for others without letting them necessarily see your github repo and expose the fact that you're
[00:18:11] a beginner you can actually make this and this is what i'm about to show you is really great because
[00:18:16] you can pull this up on your phone this means that your cheat sheet that you've been meticulously
[00:18:20] managing you can pull it up on your phone you can see it anywhere and you can manage it as git
[00:18:24] uh at this point in time someone in the comments is probably going to mention
[00:18:28] another tool for taking notes called obsidian which i use all the time the really great thing
[00:18:35] about obsidian is that it is 100 compatible with everything you're doing here so we are not going
[00:18:42] to cover that in this series but by doing your cheat sheet this way you are fundamentally making
[00:18:49] it compatible with obsidian later so let's add another issue i'm going to do another issue that's
[00:18:56] not going to be covered in this video series let's add another one let's say um new issue new uh
[00:19:04] issue okay we're going to say uh get obsidian obsidian and uh config to use this repo
[00:19:18] i don't know if you need to make a title case i i go back and forth between what kind
[00:19:23] of case i want to use all the time there's really no preference here um
[00:19:29] Mr. Rob says that I can use Obsidian with my repo here so that I can use it from my phone and edit
[00:19:35] it while I'm out on the go. So I can create a new repo here. I think you can make to do a default
[00:19:46] tab if you want. So now we have two issues. We can click on issues and there's your issues
[00:19:53] to do, right? So you can go, go follow those up. So again, I'm assuming you've already
[00:19:58] figured out your obsidian thing. Um, using, uh, using a, uh, a knowledge management tool like
[00:20:06] obsidian is kind of the modern equivalent of having a little notebook. Uh, in the day it used
[00:20:11] to be when I grew up, it was common to have, um, a little black book. Uh, in fact, there's a lot of
[00:20:17] actual books you can get that are, that are like this. There's, there's some that literally look
[00:20:22] like the best hacker black book. Let me see if I can find it. What is the hacker book that looks
[00:20:35] like a black book? It's got a name. The stuff in it's really out of date. That's not it. That is
[00:20:46] not it hacker's black book 2001 this is the one i remember so um yeah these are these are old
[00:20:54] um the black hat python that's old there's a lot of old ones back to black so anyway the the you
[00:21:03] know paper books are very boomer you do not want a paper book in 2027 you just don't they just get
[00:21:13] out a date so fast it's not even worth like bothering with it really isn't just trust me on
[00:21:18] this i have spent at this point thousands and thousands of dollars on books for myself and for
[00:21:24] others and i don't have any of them anymore i got rid of all of them and not just because i
[00:21:29] willingly lived in my car as a nomad for a while because it is a bad idea to burn a tree for stuff
[00:21:36] that's going to change within a week. So, yeah. So, there are a lot of books out there for this
[00:21:45] kind of thing, but you're going to make your own book. Have I said that enough? Okay, let's move on.
[00:21:49] Let's actually now start talking about the commands because we don't have a lot of time,
[00:21:52] but this is a point at which you can like fast forward in the video if you already know these
[00:21:57] commands. Many of you watching this video already know that I did the playthrough of Over the Wire
[00:22:04] Bandit. And by the end of it, I was reminded that there's a lot of assumptions about learning all
[00:22:12] the things along the way. And there's big, huge gaps. And there's massive, massive jumps in
[00:22:16] knowledge that you're required to do along the way. And as much as I like how fun Bandit is to do,
[00:22:24] I think that that fun factor can be fulfilled by setting up some live CTF challenges and by just
[00:22:33] messing around with the with linux from the command line on your own i think that you're
[00:22:38] going to be have a lot of fun doing those things uh for yourself so this video series is designed
[00:22:44] and your cheat sheet is designed to be the place you go when you're trying to have fun doing those
[00:22:48] other things and you're getting stuck and you need to go back and go what command can i use for this
[00:22:52] and then you know we'll present the problems in a fun way separately from sort of the the
[00:22:59] documentation about the the ways that the tools that you can use to put it together that's what
[00:23:03] this is as a conversation about the tools okay enough of that all right what is man what is man
[00:23:09] pages and if you're in the chat and you know what man does what is it stands for manual it doesn't
[00:23:14] stand for man versus woman um so read the man page right so put this in your notes and put this in
[00:23:24] your notes okay go back to your notes and i'm actually going to do everything with you and but
[00:23:31] i want you to do it on your in your own way um oh wait wait oh i did it wrong here we go here's my
[00:23:38] cheat sheet oh i forgot to show you let's let's do it after the first one so let's do um man pages
[00:23:45] so we'll make another uh uh we'll just say the man command uh and you see how i put those little
[00:23:51] backticks on that, that makes it look differently. Look, if you look in the preview, it makes it look
[00:23:56] like a command. So we can say, man, in this case, we don't really need that. We can just put man so
[00:24:02] it'll match better. So I'm actually going to do voice text here because I want to go fast and I
[00:24:10] want to also say this stuff so that you guys can read it. So this is my live command cheat sheet
[00:24:18] that I'll use for doing Capture the Flags and other competitions when I can't remember
[00:24:22] a command, and I want to use it in the way that I like to use the best.
[00:24:25] I'm not going to put all the detailed description of the whole options like you would find in
[00:24:34] the man page, because half that stuff I don't use.
[00:24:36] I just want to use the main things.
[00:24:39] All right, so there we have that, and the man page.
[00:24:47] okay so what's a man page um well the first thing you can do is do man man so i'm going to put a
[00:24:55] little example of the command here uh and we'll call it bash actually let's do sh and we're going
[00:25:03] to say man man man man okay we'll do a little synopsis of the command possibilities man ls
[00:25:12] uh man pwd uh man info let's try all those commands now okay let's preview that and see
[00:25:21] what it looks like oh look at that it's like writing it all cool those are actually commands
[00:25:25] that's why those other ones are showing up and that's because it's really it's really not uh
[00:25:31] a prompt let's actually it's really not it's really not shell content we'll talk about that
[00:25:36] in a second. So let's preview that. Okay, so that's just text. And I'm going to put, oh,
[00:25:46] I actually want to do one other thing. I want to do an annotation. I'm going to say
[00:25:52] this is a demo prepared during a live stream on RvxRob's YouTube channel.
[00:26:06] It didn't do very well on that.
[00:26:07] rwxrob.
[00:26:10] All right, let's make this into a link.
[00:26:14] So you're learning, Mike, now.
[00:26:15] You should probably know it already, but you're kind of learning a little bit here.
[00:26:18] So over here, we're going to say HTTPS at YouTube.com slash rwxrob.
[00:26:23] All right.
[00:26:25] Didn't think you were going to do any coding, did you?
[00:26:27] You are.
[00:26:28] This is a demo.
[00:26:29] Okay.
[00:26:30] So what does that look like?
[00:26:31] All right, that looks nice.
[00:26:33] But wouldn't it be great if it was like an annotation?
[00:26:35] Let's do that.
[00:26:36] so the youtube very thankfully added this uh you can now do uh i think it's x equation point uh
[00:26:44] uh tip i think i can't remember if it's tip or not
[00:26:48] yep it is uh okay so we can make it's tip there's like tip note and another one i can't remember
[00:26:57] so that actually makes this really pretty little call out and the last thing i want to show you
[00:27:03] here before we get talking about the man command itself is how we're going to commit these changes
[00:27:08] right actually let's not commit them yet let's say uh what this is uh the man page is the
[00:27:17] main help command for the linux command line and for unix oh wait
[00:27:25] okay i need to make another note
[00:27:33] I need to make another one, no, here we go. Even though this says Linux, the truth is that these
[00:27:42] commands are almost identical on Unix, with very few exceptions. All right, we'll save that,
[00:27:51] and then down here we'll say the man command.
[00:27:56] We'll say, okay, so the man command provides the primary help system that dates back to the origins
[00:28:06] of Unix and used to actually be printed out and put it on the bookshelf.
[00:28:11] Okay, so we can do this. We can say man. We can put little back ticks on here.
[00:28:19] They're the upper left, by the way. All right, let's preview that.
[00:28:26] and we got all of our stuff here, the man command, blah, blah, blah, blah.
[00:28:31] So that's it.
[00:28:35] That's it.
[00:28:36] And there's lots of things you can do with it.
[00:28:38] So let's go ahead and commit those changes,
[00:28:41] and then I'll show you what that is on the command line.
[00:28:43] So it's going to enhance readme with detailed cheat sheet description.
[00:28:47] This is really great because GitHub has changed these automated commit messages
[00:28:52] to be informed through Agentec AI,
[00:28:55] uh, which is pretty amazing that you get that for free now. Um, you know, there's no, you don't have
[00:29:01] to pay for an agent to do that for you. And I'm going to go ahead and commit that change. And
[00:29:06] this is the last thing I want to show you just in general with GitHub. And, and that is how to turn
[00:29:12] this into a website automatically. So you go to the settings here. I might are not showing because
[00:29:21] I'm kind of zoomed in. So settings, and you've got this name here. It's not a template repository.
[00:29:27] That would mean you want to make a copy of it all the time. You don't. We're going to keep the
[00:29:32] default branch main. You can read all this stuff. I don't want to overly burden you with it all.
[00:29:38] But what we're looking for is this GitHub pages thing. Pages as in web pages. GitHub pages is
[00:29:46] designed to host your personal organization or project pages on a GitHub repo. So this is all
[00:29:49] free deploy from a branch or GitHub Actions. So we're just going to go ahead and use the defaults
[00:29:55] deploy from a branch. There's no special branch. We could say we want to deploy it from main,
[00:30:01] and we wanted to use the root branch instead of the docs branch. Fun fact, I actually got them to
[00:30:08] add slash docs in 2013. When they first had this, I was working with beginners at a learning
[00:30:14] community I started called Skillstack. And I thought, well, this would, originally, you had
[00:30:20] to have a separate branch, which was very confusing for beginners. And they added this method of
[00:30:25] actually making it the main thing. So root would only be if you wanted a website on a specific
[00:30:34] branch, and you could change main to a different branch. But they now accept the fact that there
[00:30:39] are repos that are only documentation and that's what this is um you know it does so anyway we can
[00:30:47] go ahead and go to root and leave that be the one and we can click save and this will actually give
[00:30:52] you the url the the website address uh it still uses jekyll which is this ancient wonderful ruby
[00:30:59] application for generating websites out of static html uh and static content which means there's no
[00:31:06] javascript or something on the back end so you can actually put a custom domain if you want but
[00:31:11] you would never need that here but as soon as you add this then when you go back to the website
[00:31:16] uh it takes a little bit for it to catch up but when you go back to your main site
[00:31:21] and you click on a summary of that site which i am having trouble finding right now
[00:31:28] let's see if you click on this site let's go back to it so uh this is your main landing page by the
[00:31:34] uh yeah we're gonna go to i'm trying to decide where we're gonna go uh i have too many
[00:31:44] repositories you guys so it's not showing it here we want to see the summary of the site
[00:31:53] when you look at the site itself it will have a summary oh it doesn't have a description
[00:32:10] let's go ahead and add that um oh here we go i i didn't have it on i had to go turn it on okay
[00:32:17] here we go. This is my private cheat sheet for Linux commands. And it's worth adding this because
[00:32:26] you can go back later on in your repos. There's going to be lots of them like I have, and you're
[00:32:29] going to get confused. Yes, you can use this for your own CV. There's so many things you can do
[00:32:36] this. If you just want a really easy web page, you can do this. You can make a default landing
[00:32:41] page as well for your entire uh account rwxrob.github.io which we will do later um but that's
[00:32:49] not a part of the cheat sheet that's all part of of other stuff so uh you can just say use my github
[00:32:56] page oh look at her it gives it to you rwxrob.github.io not.com slash and then the name of the
[00:33:04] repo. And this follows. This works everywhere. So yourusername.github.io. And spoiler alert,
[00:33:12] if you create a repo that's name is rwxrob.github.io, that will become your landing page.
[00:33:21] And so we're going to go ahead and just put save changes here. And now, yeah, that's what I was
[00:33:29] looking for. I was missing before. You can click on this and it might, oh God. Okay. So you might
[00:33:34] want to pick a different theme. Can we please pick the theme right now? I want a theme. This
[00:33:40] is going to burn my eyes out. I am not burning people's eyes out. I refuse. All right. We're
[00:33:44] going to take some time to do this, but this is the first day. So, you know, bear with me. So pages,
[00:33:51] the site is deployed, unpublished the site. No, we want it to be up there. Deploy from branch is
[00:33:58] all good. You can change the theme. Here we go. Add a Jekyll theme to your site.
[00:34:04] So adding a Jekyll theme to your Pages site.
[00:34:06] You can personalize your Jekyll site by adding.
[00:34:07] This is a very, very simple site.
[00:34:09] This is not something I would recommend permanently.
[00:34:11] It's just really fast.
[00:34:14] Look at these little note call-outs.
[00:34:15] You already know how to do those.
[00:34:17] You just learned.
[00:34:17] So there's a bunch of themes.
[00:34:21] I think Minimal is the one that I used to use.
[00:34:24] Pages, themes, minimal.
[00:34:27] So yeah, Minimal is a theme.
[00:34:30] I think it's a dark mode.
[00:34:33] Okay, watch your eyes, guys.
[00:34:34] watch your thank you for the follow so watch watch your eyes oh gosh dang it i want one that doesn't
[00:34:40] have this dark mode do they have a theme that's dark mode someone help me find it
[00:34:46] do they have anything that's dark uh okay i'm gonna ask the internet which github pages theme
[00:34:59] is dark mode you can actually add your own themes and all kinds of fun stuff if you want to get into
[00:35:05] it that much midnight midnight where is it i should have known that there it is midnight midnight it
[00:35:15] is midnight okay wait wait wait wait wait oh this is the one i used to use this is definitely the
[00:35:23] one i used to use i just can't couldn't remember it okay midnight it is so i'm gonna change the
[00:35:28] themed at midnight, um, so that your cheat sheet is midnight themed. That is the, that is the
[00:35:36] desired goal. Um, all right. So we're going to go back, uh, custom domain at a Jekyll site,
[00:35:44] your site is deployed, blah. Uh, okay. So it says, uh, supported themes out of the box of
[00:35:53] following themes are supported midnight the Jekyll remote theme Jekyll plugin is
[00:36:00] also available lets you use more adding a theme go to github navigate to your
[00:36:04] site's repository navigate to the publish source of your site configure a
[00:36:10] publishing source for the site navigate to config underscore yaml all right did
[00:36:18] not know that was a thing. In the upper right corner of the file, click "_". Okay,
[00:36:27] I haven't done this in a while, so this is good to do this. No, that's a
[00:36:34] different problem. That's something I'm working on. Okay, so let's go back to our
[00:36:38] site. Yeah, let me see if I can remember this. GitHub.dev code editor, use the blah, blah, blah.
[00:36:48] It did the same with the bot. You had your bot do the whole thing. Yeah, I'm not going to do,
[00:36:55] you could use your OpenCode to do this right now, but we're not doing it. We haven't even
[00:36:59] pulled the thing down locally. So we're assuming that you're stuck at the terminal and you just
[00:37:03] no web stuff. All right. We want to go find the underscore config.yaml line, and we want to put
[00:37:11] themejekl minimal. This is YAML, by the way. I need to learn it. Update readme.
[00:37:19] I'm trying to figure out where the config underscore yaml, the underscore config.yaml lives.
[00:37:29] So, in the upper right corner of the file, navigate to underscore config.yaml.
[00:37:33] I wonder if it actually added it.
[00:37:35] Let's go find out.
[00:37:37] Yeah, let's go find out.
[00:37:40] Is it in main?
[00:37:41] Okay.
[00:37:42] So, let's go back to the code.
[00:37:44] And we're going to browse all the code on the site.
[00:37:48] Here we have the readme file.
[00:37:50] And we have the main file.
[00:37:53] But I don't see any other files in here.
[00:37:58] So apparently you need to edit one.
[00:38:01] Yeah, I haven't done this in a while.
[00:38:06] This is good.
[00:38:06] Yeah, it's not here.
[00:38:13] I don't know if I have to teach people how to make one.
[00:38:21] I know that the underscore in the beginning tells it to be ignored by the tool.
[00:38:28] So it might not even be showing it.
[00:38:30] Gotofile_config.yaml.
[00:38:34] I don't think there is a config.yaml.
[00:38:36] I think we need to make a new one.
[00:38:38] I think that's what we need to do.
[00:38:40] I think we need to make a new one.
[00:38:41] So let's do that.
[00:38:42] We're going to click on New File.
[00:38:44] See how it says config.yaml?
[00:38:45] We're going to click New, create a new file.
[00:38:48] And we're going to create a config--
[00:38:50] let's see-- new file on the main branch.
[00:38:57] Make a new file.
[00:38:58] gonna click plus close that I want a new file or is that just searching for files
[00:39:07] okay oh here you go here you go I remember if you go to the main thing and
[00:39:12] you okay if you go to the main thing and you want to do go to file and there's no
[00:39:16] new file if you click you can actually type it in create a new file there we go
[00:39:25] And it asks you for the name here.
[00:39:26] So we're going to do underscore config.
[00:39:28] This is worth learning because you'll like having a website.
[00:39:33] And then over here, we're going to put theme colon midnight.
[00:39:40] And did I do that right?
[00:39:42] And we're going to say commit changes, set theme to midnight configuration.
[00:39:46] Yep.
[00:39:47] All right.
[00:39:50] So I think that's it, but I don't know how long it takes.
[00:39:56] I think it takes up to 30 seconds for the site to update.
[00:40:00] So let's go back to the code.
[00:40:02] Here's our link.
[00:40:03] And it obviously has not updated yet.
[00:40:06] Now, we may have put the name wrong.
[00:40:10] So let me go back to the documentation and read that.
[00:40:15] God, I just blinded myself on my own stream monitor.
[00:40:20] So, let's go to Pages, add a Jekyll theme.
[00:40:26] All right, Supported Themes, Midnight.
[00:40:32] It's a go-to, on the GitHub, navigate to your site's repo.
[00:40:37] We did that.
[00:40:38] Navigate to the publishing source of your site.
[00:40:42] Configure a publishing source for your GitHub Pages site.
[00:40:46] Configure a publishing source for your GitHub Pages site.
[00:40:49] You can configure.
[00:40:50] This is new stuff.
[00:40:51] I didn't have to do this before.
[00:40:52] You can publish your site when changes are pushed to a specific branch.
[00:40:56] Okay, none.
[00:41:02] Oh, they're trying to tell you that you need to do it under main.
[00:41:05] So that's what we did.
[00:41:06] Okay, we did it under main.
[00:41:08] We did it in the right place.
[00:41:09] So that's correct.
[00:41:11] And we navigate to config.yaml, which there was none there.
[00:41:19] So we made one, and let's see, instead of editing, you can use code.dev editor if you
[00:41:29] want.
[00:41:30] I'm not doing that.
[00:41:31] "Add a new line to the theme called theme: theme name.
[00:41:36] Configuring out theme, Jekyll, theme, minimal."
[00:41:39] Oh, support of themes, did we type the theme right?
[00:41:44] I think I typed it wrong.
[00:41:46] I think it's Jekyll-Theme-something.
[00:41:54] I think it has to be Jekyll-Theme.
[00:41:58] Here we go.
[00:41:59] Remote theme.
[00:42:01] Plugins.
[00:42:03] Jekyll remote theme.
[00:42:04] Add this line to the plugins list.
[00:42:06] This is different than what they told us to do.
[00:42:13] I'm going to copy this, though.
[00:42:16] So we're going to, this is good.
[00:42:17] You need to know about this.
[00:42:18] I'm going to click copy here.
[00:42:19] And I'm going to put that in my YAML file.
[00:42:23] Okay, let's do that.
[00:42:25] First of all, let's check to see if our page is here yet.
[00:42:28] It might be that the one I added is fine.
[00:42:32] I doubt it, though, because we missed some stuff.
[00:42:34] One more time.
[00:42:37] We're going to go back here.
[00:42:37] I know you want to learn these commands.
[00:42:38] I promise we're going to get through them.
[00:42:40] If you need to fast forward through all this stuff, that's fine.
[00:42:44] So, let's see here.
[00:42:47] I'm going to go to config.yaml.
[00:42:51] Go to the code.
[00:42:54] Look at the site first.
[00:42:55] I doubt it's not white.
[00:42:57] I think it's still white.
[00:42:59] Oh, this is bad.
[00:43:01] You're telling me the theme thing doesn't understand
[00:43:06] get a flavor markdown annotations?
[00:43:07] Oh, that's very interesting.
[00:43:10] That is exceptionally interesting.
[00:43:14] that they would not have updated Jekyll
[00:43:16] to understand that.
[00:43:17] Ah.
[00:43:18] This makes me not even want to do this.
[00:43:22] Because, you know, why?
[00:43:26] So we're going to go to the code.
[00:43:28] We're going to go down here to config,
[00:43:30] set up the midnight payment configuration.
[00:43:33] And for some reason, it's not letting me edit that file.
[00:43:39] I don't know why that is.
[00:43:44] I don't know what I'm doing wrong here, guys.
[00:43:46] Maybe we just need to abandon this.
[00:43:52] Abandon all hope of publishing your themes.
[00:43:55] Go to file.
[00:44:02] Config.l.
[00:44:07] It does not seem to be working, yo.
[00:44:14] thanks for the follow anyway uh somebody just followed um okay so if you guys want to play
[00:44:22] with that more go for it i i'm not gonna mess with that anymore the truth is is that there are
[00:44:29] lots of other ways to do static site generation that are better than jekyll um but i thought it
[00:44:34] would be kind of fun to show you up front so um you know it's not even letting me display the file
[00:44:43] right now, which, okay, oh, maybe it was zoomed in too much. This is very unfortunate. I had to
[00:44:51] zoom out. That is a bug. That is 100% a bug on GitHub. So edit this file, and I'm going to paste
[00:44:59] what the theme told me to paste. Remote theme, page themes, midnight, blog plugins, Jekyll,
[00:45:05] remote theme. Add this line to the plugins list if you don't already have it. I don't think we
[00:45:10] to do any of that but i'm going to go ahead and do the commit changes um commit that and who knows
[00:45:18] maybe that's going to actually work it's remote underscore theme maybe that's because i typed the
[00:45:24] theme name wrong because i didn't read the instructions i'm not ruling that out okay so
[00:45:30] let's try now nope okay so something i do know is it takes a while for this thing to get picked up
[00:45:38] so we will check back later. I'm so sorry I'm blinding you right now. I'm going to actually
[00:45:44] pause the video for a second and blind the people watching while I go get coffee, but I'll be right
[00:45:48] back. Okay, I'm back. I got my coffee, and we finally have a dark theme, which has been extremely
[00:45:56] nostalgic for me. This is the exact theme with the little green and everything that I first did
[00:46:00] in 2013 when I started Skillstack Coding Arts, and it's really fun for me. Look, there's still
[00:46:07] problems with this like they don't support the note thing but you get a sense of it and it's also
[00:46:13] got you know all this branding on the page about where the theme came from and everything but who
[00:46:17] cares you know maybe pull that up on a web browser that's on your phone so you can look at it that
[00:46:24] way and you can go ahead and see it and share your cheat sheet with other people because you've
[00:46:31] already gone through the markdown it might be worth noting that you can put other files in here
[00:46:36] and link to them.
[00:46:37] So if you didn't want to put every single command in here,
[00:46:41] you could make that a separate page for each command.
[00:46:45] It really depends on how much organization you want to do,
[00:46:50] how you want to organize all your stuff.
[00:46:51] Somebody already has mentioned in the chat
[00:46:54] that they created their CV, their resume using this method.
[00:46:59] There's really nothing wrong with that.
[00:47:00] And at one point,
[00:47:03] I did have sort of a separate learning module series
[00:47:05] where we would go through this
[00:47:07] and we would do it together
[00:47:08] to show how to make a website.
[00:47:09] You can even make video games here.
[00:47:11] In fact, it's a fun fact.
[00:47:13] I actually still have one.
[00:47:14] I always slash floppy.
[00:47:21] You can go play Flappy Birds
[00:47:23] from the original game.
[00:47:25] This is all hosted just like that
[00:47:31] in exactly the same way.
[00:47:32] So, you know, have fun with that.
[00:47:35] I know we're talking about making a cheat sheet, so I don't feel like all this time that we have spent on publishing the cheat sheet in a way that you can go to or share with your friends is a waste of time.
[00:47:48] Because you need to be able to pull this stuff up quickly so that you can digest it or use it while you're stuck.
[00:47:55] You don't want to be sitting around, clearly in the age of agents and AI, you can just go ask your AI and it'll tell you right away what's going to happen and what to do.
[00:48:04] And that's what I would encourage you to do.
[00:48:06] But the cool thing about having this is that you can tell your agent to prefer your field guide.
[00:48:14] And now that your cheat sheet is public, you can have the agent go read your cheat sheet and see it.
[00:48:20] And it will go ahead and use your preferred cheat sheet when it does its results,
[00:48:27] as opposed to, you know, everything on the Internet that has, you know, provided the model.
[00:48:34] to that point so it's still valuable for you to produce your own content because that way you can
[00:48:40] tell your agent to prefer your own content if it exists so that's the reason that you still want to
[00:48:45] do this in the age of ai and now let's go ahead and start putting this list together and you might
[00:48:53] want to make a section for each one for now and if that cheat sheet gets too long you could then go
[00:48:59] and put them in separate files.
[00:49:01] I would argue that you should probably keep it in a single file
[00:49:05] only because it's easier to search that way.
[00:49:07] So even if you're doing it from the web,
[00:49:09] very, very primitively, you can come over here
[00:49:12] and do a find and search for man, and you can find your man.
[00:49:15] Now, in the age of AI, nobody does that anymore,
[00:49:18] but if you needed to, you could, it would all be on one page.
[00:49:21] You can just scroll down through the thing,
[00:49:23] or if you're on your phone, you just scroll.
[00:49:25] You don't have to tap anything.
[00:49:26] You're just scrolling until you find the thing you want.
[00:49:29] Um, and so that's the way to go about doing that.
[00:49:32] Okay.
[00:49:36] So let's, we're talking about man.
[00:49:38] Let's, let's get into it.
[00:49:39] So what is man?
[00:49:39] So man is the command to learn up and to learn about any other command.
[00:49:44] So man, man, um, one little thing to add here is I'm going to go, but we're going to do
[00:49:51] this together.
[00:49:52] Go to the Linux command cheat sheet.
[00:49:54] Uh, we're going to go edit the readme again, hit on edit.
[00:49:58] So for man, I want to say something else about this.
[00:50:01] I want to say, why is it doing that?
[00:50:06] It's being really dumb.
[00:50:09] Okay, so, all right, the man command is probably about,
[00:50:17] so we can say this.
[00:50:18] So I'm going to put another little note here.
[00:50:20] Note.
[00:50:27] So RTFM, read the fancy manual or alternative, is a common term used in the Linux and Unix
[00:50:38] world when someone has not done the work to understand how something works.
[00:50:45] Sort of like saying, let me Google that for you.
[00:50:48] So that is what RTM means.
[00:50:52] I'm going to go ahead and add that little comment.
[00:50:56] Commit changes.
[00:50:58] Somebody asked in the chat,
[00:51:03] what's the point of man now that we have AI?
[00:51:04] When you don't have AI, you have man.
[00:51:08] And that's all I have to say.
[00:51:11] I don't use man.
[00:51:15] But sometimes a man page is the only place
[00:51:19] the thing is documented and AI doesn't know that.
[00:51:21] Let me give you an example.
[00:51:24] The Bash page documents the use for completion, self-completion with that dash capital C.
[00:51:34] That is not documented in AI as well.
[00:51:39] So, you know, I don't know.
[00:51:43] I mean, let's actually check that.
[00:51:45] Let's test the hypothesis.
[00:51:49] How can I provide completion in bash for my commands
[00:51:54] by doing it with the command itself?
[00:51:56] It's probably true that you don't need man anymore.
[00:52:00] There it is, completely summarized perfectly with an example.
[00:52:04] No need for man.
[00:52:05] No, there's no need for man.
[00:52:08] There's not, there's not.
[00:52:09] But if you're on a system, you don't have man
[00:52:11] or you don't have your agent, then you got man.
[00:52:12] In fact, most of the time you won't even have man pages.
[00:52:14] That's also worth putting into our little note here.
[00:52:19] Um, uh, yeah, let's go ahead and put that in here.
[00:52:24] So, yep.
[00:52:28] Um, uh, let me go here.
[00:52:33] Um, most of the time you won't need to use this command because you can just use your
[00:52:41] AI agent, but sometimes you might not have it.
[00:52:43] Unfortunately, the man command is frequently omitted from modern Linux distributions because
[00:52:48] it takes up too much space for all those man pages unnecessarily. Ubuntu Minimal, for example,
[00:52:52] does not include it, which many Capture the Flag and other
[00:52:59] virtual machine systems will not have on it because it just takes too much space and it's
[00:53:06] unnecessary. But it's still good to know just in case you don't have access to your agent,
[00:53:11] even though it's probably largely deprecated.
[00:53:14] So I agree with you on that.
[00:53:20] It also makes RTFM meaningless.
[00:53:23] Yeah.
[00:53:24] Wow, you just blew my mind.
[00:53:28] You just blew my mind.
[00:53:33] RTFM does not have any modern meaning.
[00:53:35] Okay, boomer.
[00:53:37] Only boomers say RTFM.
[00:53:39] So let me, let me, you know what?
[00:53:41] You know what that means?
[00:53:42] In the age of agents, if you're assuming everybody's using an agent now, it's like,
[00:53:50] you really don't have an AI yet?
[00:53:51] That is pretty, that just blew my mind.
[00:53:55] That just blew my old nearly boomer mind.
[00:53:57] It really does.
[00:54:01] Okay, so it's worth putting in there, I suppose.
[00:54:05] Here's another one that I never use, Info, all right?
[00:54:08] This is another one I never use.
[00:54:11] yeah so um
[00:54:16] i actually info
[00:54:24] info file der use the info main menu command nobody uses info anymore
[00:54:32] maybe we need to just say don't use manner info user agent instead
[00:54:41] Yeah, I have another thing to ask my agent.
[00:54:45] Yeah, I'm starting to think that man and info and help are not needed anymore.
[00:54:53] Yep, yep, yep, let's do that.
[00:54:57] Man, the long run is going to be bad habits, yeah.
[00:55:11] An air gap machine, then what?
[00:55:12] That's the truth.
[00:55:14] And if you're a hacker, you will be on an air gap machine.
[00:55:18] Yep.
[00:55:22] Interesting.
[00:55:26] Okay, so, yeah, it does make me wonder about that.
[00:55:30] So, let's add another one.
[00:55:31] And so, let's add info.
[00:55:35] Info and help.
[00:55:39] Okay, so help.
[00:55:40] Let's do help first.
[00:55:41] Help.
[00:55:44] So I almost never use this.
[00:55:49] Let's give some examples.
[00:55:51] Help man.
[00:55:54] No, let's do help.
[00:55:56] Let's see.
[00:55:58] CD, maybe.
[00:56:02] Help alias.
[00:56:07] How about that?
[00:56:08] That actually wouldn't work.
[00:56:09] let's try that one. So help alias. Okay. So what does it do? Help parses the bash man page and shows
[00:56:22] you the section that has that in it because the bash man page is so big. Bash is the shell that
[00:56:29] you're running when you're on the terminal in Linux. If you're running Z shell or something
[00:56:33] else it's largely the same um but bash is the official default shell of linux the end um so
[00:56:42] yeah you can search in here for alias and you would find you keep searching searching searching
[00:56:48] searching searching searching searching searching searching searching uh or you could find alias
[00:56:54] eventually you would find it in fact if you do a a search like this you might find it faster
[00:57:03] nope alias no man - alias I'm still gonna I'm gonna try to find it here because I
[00:57:15] want to see how long it takes obviously your agent would have had it for you
[00:57:18] already it would have been color-coded and pretty and beautiful and what the
[00:57:21] hell are you doing this for but it is still a thing
[00:57:29] Okay, "shell alias" is defined with "alias".
[00:57:35] Alias expanded line, alias, alias, alias, alias.
[00:57:38] I mean, key value searching is almost not done anymore.
[00:57:41] But there you go, there's the alias.
[00:57:44] "With no argument, with no -p, alias print solicited alias".
[00:57:47] Okay, let's see how similar to that the actual alias command is.
[00:57:54] So let's do help, oopsie, help alias.
[00:57:59] All right, so we're gonna go up in this one and see.
[00:58:05] Without their argument, with no argument, it prints a list of alias.
[00:58:08] Otherwise, the alias is defined for his name, his value is blah, blah, blah.
[00:58:15] Today I learned that the alias command is not parsing the bash man page.
[00:58:22] text is different. Interesting. I just learned that today. I don't use this command very much
[00:58:31] at all. But what it is, it's help about everything in the current shell that you're using. And if
[00:58:39] you're in bash, that would be bash. And that would be somewhat equivalent to looking at the bash
[00:58:44] map page, which until today I thought it was. I thought it was literally just parsing that same
[00:58:48] section out of the bad page and putting it in there. It's clearly not doing that.
[00:58:52] It's also in the category of why are you doing this in the age of AI?
[00:58:57] Something else too I want to try. So help, help, left bracket. So left bracket. Okay. So
[00:59:11] So, evaluate a conditional expression.
[00:59:14] This is interesting because this does show you
[00:59:17] that it says send an infer test.
[00:59:19] And that allows you to understand the syntax of bash.
[00:59:25] I wonder how far that goes.
[00:59:26] I wonder if you can actually do help if.
[00:59:28] Oh my gosh, you can.
[00:59:31] This is remarkable.
[00:59:38] This documents the syntax of the Bash scripting language,
[00:59:42] which I have never used it for, but I am really liking this.
[00:59:48] So in my agentic terminal velocity series,
[00:59:57] I'm going to go over how to become AI literate literate,
[01:00:02] speak and understand Unix pipelines through the use of agents and OpenCode
[01:00:07] and have Claude Pro tell you what it's doing.
[01:00:11] And you look at those pipelines
[01:00:13] and you can see all of this stuff is there
[01:00:16] whenever there's a command.
[01:00:18] So you go click on a command here
[01:00:20] and you see all this stuff.
[01:00:21] Well, here's all these commands.
[01:00:22] This is why you want to learn this stuff, right?
[01:00:24] And in the agentic terminal velocity,
[01:00:27] we talk about, we actually go through
[01:00:30] how to decrypt what's in a pipeline
[01:00:33] and understand what your agent is doing.
[01:00:36] you care to which you probably should and sometimes though when you're writing a shell script like a
[01:00:43] bash script you might not you might open up a shell script and go wow that's pretty complicated
[01:00:48] what is that actually doing and this would be one of those ways to to decipher that i actually
[01:00:55] really like that so let me give you an example of that so if i am i'm looking at a program that just
[01:01:01] got written. Oh, gosh, what was it? Cheat sheet. This is the thing I just made. These are all
[01:01:15] commands you don't know yet. This is a command I made up. Okay, so we've got command table. Okay,
[01:01:28] So CMD table, this is something my AI helped me write, which shows our command table for the thing.
[01:01:34] But I wanted to see what it wrote.
[01:01:36] And I know how to write shell scripts.
[01:01:39] This is not a matter of needing that.
[01:01:42] So I had it help me out with this.
[01:01:43] But if you didn't know what it was doing, you could go in here and you could use the help command to tell you what these things are.
[01:01:54] So you could say help set.
[01:01:57] and it tells you what it is. It's going off the screen here. I'm going to pipe it some more.
[01:02:05] You don't know about more and less, which we should probably teach you right away, but
[01:02:09] maybe we should amend our list to include those. Those are pager commands that allow
[01:02:15] you to see stuff that goes off the screen. Let's go ahead and add that.
[01:02:21] yeah let's go ahead and add that um so because i want to i want to cover that before we lay before
[01:02:28] we leave so i'm just some of the stuff i'm just going to do live um i'm wondering which videos
[01:02:39] that we're doing this in cd twitch okay um add more and less to the list for this week
[01:02:56] because the help command goes off the screen
[01:03:04] so i am using an agent i'm using uh Claude Pro subscription 20 a month using uh the sonnet model
[01:03:12] i'm behind on my models i haven't updated it's 5.6 right now and that'll date this video for sure
[01:03:17] someday and uh i've just updated my twitch title to include everything that we did more is in the
[01:03:28] the title on the table, right, left, left, which is there.
[01:03:32] This just updated my Twitch channel live.
[01:03:34] It updated my TSV.
[01:03:36] And so my command will now include it in the list.
[01:03:39] About 10 minutes and each that comes up to roughly two hours.
[01:03:42] So this is going to be a long video.
[01:03:45] Since it's older pager, then less replaced.
[01:03:47] So it can share a slot with less.
[01:03:50] Less should be here.
[01:03:53] More and less are both here, OK.
[01:03:58] Move more and less after man and info
[01:04:05] and add the help command as well.
[01:04:06] I got no shame that I'm vibe coding all this.
[01:04:19] It's saving me hours and hours and hours.
[01:04:21] And you should learn this stuff as well.
[01:04:24] Again, all this stuff,
[01:04:27] All this agentic AI terminal interaction is all in agentic terminal velocity.
[01:04:31] It's a separate series.
[01:04:32] Okay, so today we're going to do man, info, more.
[01:04:35] Help needs to be after man.
[01:04:39] Put help after man, please.
[01:04:42] I know you're watching a video, watching me vibe code this content.
[01:04:57] Because why not? Here we go. Man, help info more or less BWD. Okay, that's perfect. All right,
[01:05:01] let's do that. Let's get back into it. All right. So, I mean, you know, at this point,
[01:05:10] I just to save time in the video, I am not going to update the cheat sheet. Okay. It's up to you
[01:05:17] to update the cheat sheet. If you know how to use agents, you can have an agent update the cheat
[01:05:24] for you, which is a really good idea. And I'm actually going to demonstrate that. I mean,
[01:05:30] all of this committing and stuff takes way too long. But as soon as you learn a couple of the
[01:05:36] commands, you'll be able to do all of this with your agent and you won't have to do this. Now,
[01:05:40] the act of typing stuff in is still a mnemonic device. It helps you remember it if you're doing
[01:05:49] it for the first time. I know all this stuff, so I'm doing it fast this way. Except for the help
[01:05:55] command, obviously. I just learned something by going through it. Probably would have found that
[01:05:58] out with my agent. So anyway, this like clicking on buttons and all this stuff, it's like very
[01:06:04] boomer. Nobody does that anymore. But if you don't have access to those things, it's good to know
[01:06:09] that that's how you do it in the first place. All right. So but let me let me show you what I mean
[01:06:14] now. Uh, I'm actually gonna, I'm gonna give you a little window into what you will eventually be
[01:06:20] able to do if you follow a genetic terminal velocity. So I'm going to CD into that whole
[01:06:26] thing. Uh, I'm just going to do Linux. It's going to automatically find the right place to go.
[01:06:31] Whoops. Or is it, uh, Linux cheat sheet. We'll do Linux cheat, uh, directory name, Linux cheat.
[01:06:40] All right, I need to go back to repos.
[01:06:44] Here we go.
[01:06:44] It's going to find stuff underneath the current directory.
[01:06:48] No directory name, Linux cheat below.
[01:06:51] Do I have to type the whole thing?
[01:06:52] I thought I didn't have to.
[01:06:54] Repos, GitHub.
[01:06:58] This is how I organize my repos, which we'll talk about later.
[01:07:02] Oh, I didn't clone it.
[01:07:06] That's why I feel dumb now.
[01:07:10] "Linux CheatSheetDemo"
[01:07:16] Yeah, what did I call it?
[01:07:22] "Linux Command CheatSheetDemo"
[01:07:28] Alright, so now we're there.
[01:07:30] And now I can open an OpenCode agent and I can say
[01:07:34] Um, update the help command.
[01:07:38] And I can read what it's doing.
[01:07:45] Again, this is all stuff that we cover in, uh, uh, agentic terminal velocity.
[01:07:51] Yeah, you want something else?
[01:07:57] Let me add it and change it.
[01:07:58] Okay.
[01:07:58] So, uh, let's close this window here.
[01:08:04] I can see what it's doing.
[01:08:07] OK, so RTFM, read the fancy manual.
[01:08:10] There's the whole file.
[01:08:10] It's doing the editing for me.
[01:08:13] It noticed a problem already.
[01:08:14] It noticed that I only used one instead of two,
[01:08:16] which is a second level heading.
[01:08:18] It added some other examples to it.
[01:08:20] This help command is a bash built-in.
[01:08:21] It shows all the built-ins.
[01:08:24] Note, running help alone lists every built-in.
[01:08:28] Use help.j for blah, blah, blah.
[01:08:30] Updated the help section to read me.
[01:08:31] I didn't commit anything.
[01:08:34] Push.
[01:08:36] So it's going to go ahead and push those updates.
[01:08:41] And you can actually open it here and see it.
[01:08:44] Update, open a pull request.
[01:08:49] So it's actually opening a pull request for it.
[01:08:51] I'm going to say open a pull request and merge it
[01:08:53] so I can get past this.
[01:08:54] Open and merge pull requests.
[01:08:58] And in general, for this directory only,
[01:09:03] merge stuff on demand.
[01:09:04] So another reason to use GitHub and Git
[01:09:11] is because it provides a guardrail sort of sandbox
[01:09:14] for your development so that stuff is protected
[01:09:17] and you can go back to it in case it does something wrong.
[01:09:20] Again, covered in the agentic terminal velocity,
[01:09:22] but I just kind of wanted to do this really quickly
[01:09:24] so that we can move on to the next commands.
[01:09:27] I opened PR3, squashed into main, the branch is deleted, and the local main is up to date.
[01:09:31] Okay, so I can go back.
[01:09:32] All that stuff, all that clicking that we did has now just been done for us with a much better entry.
[01:09:38] And I can go back on man.
[01:09:40] Man provides this.
[01:09:41] RTFM help.
[01:09:43] Let's see, help is a bash built in.
[01:09:46] And it gives you all of that.
[01:09:48] Oh, thank you for the sub.
[01:09:50] So let's go ahead and look at this again.
[01:09:56] In fact, I'm going to show you a little bit more of agentic things.
[01:09:59] I'm going to say, consider that RTFM is now sort of an outdated reference
[01:10:08] because reading the manual is rather slow and backward when you have access to an agent.
[01:10:14] And make some commentary about what you think in the age of agentic AI,
[01:10:20] whether the man, help, and info commands are of any relevance anymore.
[01:10:26] this is how you should come to learn to interact with your AI agent for the sake of education.
[01:10:32] This is recommended by me and many, many other people, including people promoting cybersecurity
[01:10:37] CTFs that allow the use of agents and some of the even more conservative ones that don't
[01:10:43] and require you to do it yourself for the learning, but encourage the use of AI agents
[01:10:47] to facilitate and accelerate your learning. So again, it's not just about learning these commands.
[01:10:54] the best way to learn these commands is to use an agent.
[01:10:56] So we are going to use the agent to help us summarize these commands as we go.
[01:11:00] I personally do not recommend that you use the agent to update your notes for you like
[01:11:08] I am doing, even though I'm going to do that, because I more or less understand these commands
[01:11:13] and I just want to do this quickly.
[01:11:14] But you can, if you choose to do that, you can do this in a way that will help you manage
[01:11:19] your learning and then you can progressively go through it and you can interact with your
[01:11:23] agent and you're about a command in a way that will help you flesh out your knowledge of that
[01:11:29] specific command in an organized fashion going through that. And then you could even have the
[01:11:34] AI suggest the order of the commands that should be learned. And sometimes it's going to get that
[01:11:39] wrong, as it did in this case, and I had to rearrange it a little bit. So again, don't be
[01:11:44] afraid of using agents to help you learn. Okay, so my agent has reported that it added a new section.
[01:11:49] i'm going to check the command it used uh it checked out update i checked out a new branch
[01:11:54] made a new branch for me uh added a commentary to it uh added a note this is an opinion rtfm
[01:12:01] read the fine manual is mostly outdated advice it made sense when the manual was the fastest way to
[01:12:05] learn a command today reading a long man patient find one flag is slow and backward and an agent
[01:12:09] can read it for you explain it and show an example that fits your task well said
[01:12:13] uh so yeah i still think these commands matter but for the different reasons uh they are the
[01:12:24] source of truth an agent can be wrong out of date make up a flag and man it does that all the time
[01:12:28] agents constantly invent flags that they wish existed they're so funny they're so funny
[01:12:36] they're like this is a command you should use and it very authoritatively will tell you this
[01:12:42] command. You're like, oh, damn, I didn't know about that option because there's like a thousand
[01:12:47] options for most commands out there on Linux and Unix. And you're like, oh my God, it's just like
[01:12:52] the agent knows more than I did. It just taught me about this new flag. And then you go to use
[01:12:55] the flag and it doesn't exist. And then you tell your agent, you're like, I'm sorry, there's no
[01:13:01] dash I in this command. He goes, oh, I'm sorry, my bad. I'm so sorry. And you got all excited
[01:13:07] because you thought this command had this really awesome option
[01:13:09] which it didn't have.
[01:13:10] So just be careful.
[01:13:14] Be careful if you're using your agents for learning
[01:13:16] because it might get it wrong.
[01:13:18] And there's lots of things you can tell your agent
[01:13:20] to help you get it right.
[01:13:21] But that's a valid concern
[01:13:25] that was actually raised by the agent about itself.
[01:13:28] So agents read them to good agents
[01:13:32] from man and then dash dash help.
[01:13:36] Actually try to implement the cool option, yes, with your agent.
[01:13:40] Say, hey, let's go make it.
[01:13:41] Let's commit a push and try to get the GNU people to accept this addition to this long-standing POSIX command.
[01:13:49] Awesome.
[01:13:51] Yeah, let's see how well that goes.
[01:13:52] These days, you don't have to care.
[01:13:56] You just make your own.
[01:13:57] I enter into evidence rip grip.
[01:14:00] Okay, what does change is how you use them.
[01:14:03] Don't read a man page cover to cover.
[01:14:05] Ask the agent first, then spot check the answer with man, help and info on all three.
[01:14:08] All right.
[01:14:10] So all of this stuff has now been pushed to my new notes, which you can now read publicly.
[01:14:16] So I'm going to scroll down and show you what it just added.
[01:14:19] Or did it?
[01:14:21] It didn't merge it.
[01:14:22] See, I left your existing arts FM note in the man section as it was.
[01:14:26] So it still says blah, blah, blah, blah.
[01:14:29] I pushed it to your branch.
[01:14:31] Okay, where's the PR?
[01:14:32] All right.
[01:14:34] So you should know this already.
[01:14:37] As a general rule, whenever you push a new branch,
[01:14:40] make a PR for it as well and prompt me to merge it.
[01:14:44] Now, when I add a general rule using OpenCode like this,
[01:14:51] it'll add it to my agents on MD.
[01:14:53] That is the default in my .files that will be added to any agent interaction.
[01:14:58] And this is content, again, that's covered on agentic terminal velocity.
[01:15:02] but since I'm doing it, I might as well talk about it.
[01:15:05] So here is the PR that it opened.
[01:15:07] The process for opening a PR is out of scope for this,
[01:15:10] so I'm not going to talk about that,
[01:15:12] but added a section for that RTMF is mostly outdated.
[01:15:16] You can go look at the file that changed.
[01:15:19] Here's all the stuff that it added to my file,
[01:15:22] all the pluses.
[01:15:22] This is called a diff, which we will cover,
[01:15:24] and it added that all,
[01:15:26] and you can actually preview it by clicking on Preview.
[01:15:30] It'll show you the new changes.
[01:15:32] do man help and info still matter. So it chose to make it a header, a note, which is fine. And
[01:15:39] we can actually click on merge status and merge it here. Or we can just tell my AI and just say
[01:15:44] merge it. Yeah, I can just say yes. Yes, do I have merge and branch it. So it's going to put that in
[01:15:54] there. All right, let's cover the rest of the commands in a way that can be processed and made
[01:16:01] into a chapter on this YouTube video.
[01:16:03] So let's go back to our cheat sheet.
[01:16:08] So I'm going to have to go ahead and make a, well, let's do my command, my CMD command
[01:16:18] table for the stuff that we've done.
[01:16:20] So we did man.
[01:16:21] We covered man.
[01:16:22] We covered help.
[01:16:23] Info.
[01:16:25] We haven't covered info.
[01:16:26] Let's talk about what info is.
[01:16:28] man info man info read info documents okay uh the first option if present is the menu entry to start
[01:16:37] from well this is like really hard to read so let's go with the ai option i'm going to start
[01:16:44] modeling what i want you guys to do to practice your learning uh it's an ages with a new rule
[01:16:49] yeah i noticed it i noticed i didn't do it i don't care i'll come back and do it later when
[01:16:53] and we're not making a video.
[01:16:55] So let's do that.
[01:16:59] So if you have an agent--
[01:17:00] I'm going to use an agent for this,
[01:17:03] because I eventually want you to do this.
[01:17:04] Add an entry for the info command.
[01:17:10] Insert the entry.
[01:17:18] Come on, let's see what it's editing.
[01:17:19] Here's the command.
[01:17:20] It's checking out a new branch on Git.
[01:17:23] It's grepping in the readme for the last heading,
[01:17:29] and so it can understand it.
[01:17:32] And then it's making another command
[01:17:34] to add some new information about info.
[01:17:36] Info ls, info core utils.
[01:17:38] Info is a summary of how to use info.
[01:17:40] The info command reads the GNU info manuals,
[01:17:43] which are longer and more structured than man pages.
[01:17:45] They split into linked nodes to navigate.
[01:17:47] This used to be very important stuff.
[01:17:49] It is mostly useful for GNU tools, such as Core Utils, Bash, and Set, which is true,
[01:17:54] but I never really thought of it that way.
[01:17:56] You know, Bash and Set, or Set in particular, we'll learn later.
[01:18:01] That's an in-place editor, a filter editor, a pipe editor, and it's a mandatory thing
[01:18:08] to learn if you're going to be understanding how your AI works, because it does it all
[01:18:12] the time.
[01:18:13] So this is what it's planning on adding.
[01:18:14] And this is the command it's going to do to add it.
[01:18:20] Add in the info section to read me between help and comment.
[01:18:24] Let's go look.
[01:18:25] So we're going to read this and get a sense of it.
[01:18:32] It created a commit, a single commit change on a PR.
[01:18:35] The PR is a pull request.
[01:18:37] That's normally somebody else wanting to change your code.
[01:18:40] So here it is.
[01:18:42] can preview it. Wait, what did I do wrong? Oh, I clicked. Sorry. So here's the change. Info.
[01:18:53] That's what the green is. It means it's a change. The info command reads the new info manuals. So
[01:18:59] again, the info, man, and help commands are definitely dated, but it's up to you to decide
[01:19:09] if they still matter.
[01:19:11] I'm going to put merge.
[01:19:13] I'm going to squash and merge that change.
[01:19:15] And now you can go read about those commands.
[01:19:18] Let's get on to the ones that matter.
[01:19:20] And I'm just going to tell you
[01:19:22] for the rest of this video series,
[01:19:24] I'm going to be depending heavily on AI
[01:19:26] to summarize the things as we go.
[01:19:28] And I encourage you to do that sort of thing.
[01:19:30] And I'm going to be calling out my own knowledge
[01:19:34] with, in addition to that,
[01:19:36] like here's what you might want to do,
[01:19:37] but here's a waste of time.
[01:19:39] And so that you can understand those commands when you come to them.
[01:19:43] But, you know, you should be incrementally building your own book this way.
[01:19:49] And if you wanted to, I mean, if you really wanted to, although I would never trust it,
[01:19:53] you could have AI build you an entire manual of all of the most popular Linux commands in one shot.
[01:20:00] But then you wouldn't know if it was correct or not.
[01:20:03] So if you want to slug through this video series, I'll at least tell you when it's full of crap or not.
[01:20:09] for the most part, which you should be doing anyway.
[01:20:13] So let's do the next command.
[01:20:16] OK, so let's say, which one is next?
[01:20:19] And it's going to go-- it already knows,
[01:20:24] because it shows where you are.
[01:20:28] I'm guessing-- no.
[01:20:30] Use CMD, what was it?
[01:20:34] Use command table for the order.
[01:20:40] So I created command table with the help of the AI
[01:20:45] to present those first commands that we have.
[01:20:48] And it's thinking about those now.
[01:20:51] And it's looking at my command table command.
[01:20:54] And it's gonna print out the output.
[01:21:00] And it's going to list them in order.
[01:21:02] OK, so the rest of the order is less PWD, LS, et cetera.
[01:21:06] All right, so I already showed you about more and less.
[01:21:09] It actually skipped more.
[01:21:10] The next one is more.
[01:21:12] OK.
[01:21:13] OK, oh, it does have more.
[01:21:15] OK.
[01:21:16] What is more?
[01:21:17] All right, so more is quite simply, it captures the output of a text file.
[01:21:24] So the reason you care about it is you can do more text file that text,
[01:21:30] but you don't really know that yet.
[01:21:31] Really what it's about is when you have something that goes off the screen,
[01:21:35] like we have had, help is like, look at all that help.
[01:21:40] I don't know if you saw this, but the help is already a cheat sheet.
[01:21:45] It's already a cheat sheet that gives you like,
[01:21:49] oh yeah, what's the name of that command, right?
[01:21:51] But if you do help more, then it takes you to the end of it.
[01:21:59] And you can go look at all that.
[01:22:00] Thank you for the follow.
[01:22:01] So this gives you everything.
[01:22:04] Most of the time, though, when you're starting out,
[01:22:08] you need this to remind yourself of the command name,
[01:22:11] like I just did with my own command that I just made.
[01:22:13] That is you times 1,000 because you don't know any of the commands.
[01:22:18] You haven't memorized them yet.
[01:22:19] The really great thing about making your own codebook cheat sheet of notes like this
[01:22:26] is you can go back with your agent later
[01:22:29] and you can have it quiz you on those things.
[01:22:33] So if you want to sit down and have a session
[01:22:36] where you're just memorizing things,
[01:22:38] which is still got value, it still does.
[01:22:41] I'm a language guy.
[01:22:42] And so, you know, flashcards and memorizing are a thing.
[01:22:46] Some of the stuff you want to be able to commit it to memory
[01:22:49] so you can at least understand it when you see it.
[01:22:51] And sometimes you're going to actually have to type it in.
[01:22:55] So you might need to remember that, or at least remember where to look about how to do
[01:22:59] that without having an agent.
[01:23:00] So if you do have an agent, of course, then you can use an agent to help quiz you and
[01:23:05] show you all that.
[01:23:06] Another follow.
[01:23:07] Thank you for that.
[01:23:08] So let's do that.
[01:23:11] Let's do, so command table is this command that the AI helped me make that prints out
[01:23:15] all the commands that we're going to learn in order.
[01:23:17] The next command is more, it's called a pager.
[01:23:21] And what a pager is, is a thing that just pages out the content.
[01:23:25] Some of you from the Over the Wire Bandit series might remember more having a very important vulnerability.
[01:23:32] I'm sorry, it's not itself a vulnerability.
[01:23:36] It's a thing that it does that can be used to exploit something.
[01:23:44] Let me demonstrate what I mean by that.
[01:23:46] So let's split this screen in half.
[01:23:49] put neo down here so you know that that's the other screen and now let's take a file okay so let's say
[01:23:56] output random text
[01:24:03] into the text.txt file so just give me a second here and i want to build a random file
[01:24:18] Okay, so there's some random text.
[01:24:20] Oh, it didn't do it.
[01:24:25] Oh, well.
[01:24:25] Actually, I could just cat div random.
[01:24:28] Why don't we do that?
[01:24:28] There's, like, so many things that you can do here.
[01:24:33] What I'm trying to say is, well, let's do this.
[01:24:35] I'm going to do it in a fun way.
[01:24:37] You don't know these commands yet.
[01:24:38] I'm just showing off.
[01:24:39] How about this?
[01:24:42] while true no or I in zero to a thousand do echo another line here done now I'm
[01:25:03] gonna send it to the filter and send it to bash and replace it okay so now how
[01:25:08] many lines are in this file we're going to learn all this WC has 100002 lines in
[01:25:13] it but that's yeah we need to make them have numbers on them or replace all this
[01:25:21] with we're gonna add and we're gonna install line numbers and we're gonna
[01:25:27] to pass all of this through.
[01:25:29] Was it ln?
[01:25:34] Is it ln?
[01:25:39] No, that's symlink.
[01:25:39] What am I talking about?
[01:25:40] I can't remember.
[01:25:43] Command for line numbers.
[01:25:47] This command you're going to learn as well.
[01:25:54] NL, of course.
[01:25:57] there we go so i just passed every line in the file here we go bang bang and i'll and it's going
[01:26:09] to pass i just added line numbers to the entire file with one command in vi you're going to learn
[01:26:14] all of that okay you're going to learn all of that so uh i could have done with an agent but
[01:26:20] No. So here we go. We have all these lines, right? So now if we use more, more text.txt,
[01:26:29] you see that it stops. And see down here, it's showing you that it stopped. It's got a prompt
[01:26:36] and everything. That's because it stopped showing you stuff. And in order to keep showing you more
[01:26:40] stuff, you push space or enter or whatever, and it'll just keep going on. Okay. But you see,
[01:26:46] it's still running. The program's still running. So that means that you can do all kinds of other
[01:26:50] stuff like you can type h and it'll show you all the other commands you can use um the pager
[01:26:56] commands that you can use you can use different you can display the help i just did help you can
[01:26:59] do colon q uh there's like all of these commands for moving around in the pager we're not going to
[01:27:05] go through all of that but eventually your fingers might want to learn this because handing text
[01:27:10] output to a pager is pretty common um and there's actually some some pretty dangerous things you can
[01:27:18] do here so slash for searching forward slash for searching forward for a pattern is definitely a
[01:27:24] thing and question mark for searching backwards is also a thing those techniques of searching
[01:27:30] through text exists throughout all of unix and linux command you know universe they're everywhere
[01:27:38] so get used to it because you're going to be doing it a lot um and find do the next
[01:27:43] n is always like do the last thing n previous search is capital n um and go to the first line
[01:27:52] go to the last line g capital g these are also similar to vim which we're eventually going to
[01:27:57] learn but so again a lot of these keystroke commands are going to become second nature
[01:28:02] and muscle memory to you and you you do need to learn them the reason i came in here though
[01:28:08] is because I wanted to show you about this execute a command with the current shell.
[01:28:16] So imagine you made more into, you know, some form of more.
[01:28:23] You use it in your shell.
[01:28:24] This is a level embedded.
[01:28:26] The exclamation point means that you can break out of more and get a subshell.
[01:28:32] So you can do this.
[01:28:34] you can do um this and then say echo hello if you wanted to it says it's done you can also do this
[01:28:44] uh bin bash dash l to get a login shell and you see that i actually have a login shell i'm still
[01:28:54] in more i'm still in more and if i exit watch it'll put me right back into more because it's
[01:29:01] all done. So be careful with pagers and programs like them because they actually offer shell access
[01:29:07] if they're small enough. If they're not small enough, I mean, I'm sorry, if the text output
[01:29:14] is small enough. But another thing about a pager is it won't bother you with that if it's only a
[01:29:18] lines so like uh i don't know echo uh i don't know four i in zero to ten how many lines we got here
[01:29:31] how about six six do echo uh another line i uh to uh done and we'll echo that entire thing to the
[01:29:45] temp foo file all right so now if we do more on temp foo we see it just prints
[01:29:53] out all the lines because there's there's not enough for it to page so it
[01:29:57] just it's the same exact command as cat which we forgot to add yeah let's add
[01:30:04] cat let's add cat to the list very quick add cat to the list right after more and
[01:30:17] less add cat to the list after more and less so what does cat do again this was
[01:30:30] covered in the bandit stuff but i wanted it to be its own series so um uh update the twitch channel
[01:30:40] title to match
[01:30:43] oh no that's not that's not true yeah
[01:30:48] all right let me check it say something here
[01:30:56] okay yeah update the twitch title to match the current list of commands in the command table
[01:31:03] output so i'm i'm dynamically updating the twitch uh title automatically with my agent
[01:31:10] um so just give me a second you can look at the commands here um linux command title
[01:31:18] Here you can see it. It's actually running that. It's just running. It's doing sed.
[01:31:23] Yep. It's interesting that it's using the paste command. That's not normally used.
[01:31:32] That's interesting to know. So here we go. The new command is this.
[01:31:37] The new command is linux command cheat sheet man help info more less cat pwd ls blah blah blah.
[01:31:45] all right so we've got that done let's talk about cat because i just talked about it
[01:31:51] but before we talk about cat let's first talk about less so you can probably guess that more
[01:31:59] and less are the same thing um they more is just a more modern version of it i mean less is just a
[01:32:07] a more modern version of more. And let's find that. Let's see, where are we? I'm out of my
[01:32:20] repo already? CD, Linux, no. No, why is that in my list? Command, here we go. Okay, so,
[01:32:40] So, you're in the Linux command, chuchy demo.
[01:32:47] So, we did, we closed those with the windows, that's why.
[01:32:52] We need to do less.
[01:32:55] So, less is just the same.
[01:32:57] Wait, you already, what?
[01:33:04] Okay.
[01:33:10] Yeah, all right, so summarize how less is different than more.
[01:33:20] More and less, both show one file screen at a time.
[01:33:30] Less is newer, mostly more and less.
[01:33:33] Scrolling back, mostly forward only, forward and back.
[01:33:36] We already know that's not true.
[01:33:39] Actually, the entire time that I was showing you about more,
[01:33:47] I was actually showing you less.
[01:33:49] I apologize.
[01:33:52] Because you should do this.
[01:33:55] So you really don't need to learn more.
[01:34:01] More is ancient.
[01:34:02] You should use less instead.
[01:34:05] And I just documented everything that I documented to you
[01:34:08] about the more command is actually the less command.
[01:34:10] So in your cheat sheet,
[01:34:14] just put more as a less capable version of less.
[01:34:18] And if you want to summarize the difference, you can.
[01:34:21] All that searching backward and forward,
[01:34:24] I was, when I saw it, I was like,
[01:34:27] more doesn't do this.
[01:34:28] And I thought, oh, maybe they updated more.
[01:34:30] The truth is, is that more has been replaced
[01:34:33] by less pretty much everywhere.
[01:34:34] So it's important that you document
[01:34:36] both of those the same.
[01:34:38] in your cheat sheet. And I'm going to actually go ahead and have this be added.
[01:34:43] Document the difference between more and less in the cheat sheet and make sure to list both of them
[01:34:49] because sometimes a person might have more only on the system.
[01:34:54] So it's going to go ahead and update this. If you want to use your agent to do this update, you can.
[01:35:02] Otherwise, you can go in and type it in if you want. As you can tell, I do very little typing these days.
[01:35:08] Uh, somebody out there is going to judge me. Put all your hate in the comments below, please.
[01:35:14] Wait, you're vibe coding your documentation, not even typing in your, your own code notes. No,
[01:35:22] I'm not. And if you are good on you, but I'm not wasting time doing that. Uh, I added more
[01:35:30] on the section to the readme. Let's open the PR and look at it. Uh, more has examples,
[01:35:34] less as examples um do you want me to squash not yet let's go look at it so this is what it's doing
[01:35:41] is making my notes for me to put it in a branch i'm going to go on files changed uh you can see
[01:35:46] it added more more file ls dash l etsy pipe to more okay the more command shows a file on the
[01:35:52] screen original pager uh including stripped down ones where less is missing learn it because
[01:35:57] sometimes it's the only page that you have agreed um the note keys space enter slash pattern q
[01:36:03] beautiful good job agent uh less less file less blah blah less plus f though this is cool you can
[01:36:11] go forward to a certain line unless i forgot about that i don't do that very much but um
[01:36:16] uh the search backward the pattern matching we already covered that so uh so yeah learn all of
[01:36:24] that uh and that's that's good that's a great thing yeah merge that that's a great summation
[01:36:30] AI makes it easier to create documentation
[01:36:34] and it makes it easier to summarize said documentation.
[01:36:37] Absolutely.
[01:36:37] It really does.
[01:36:39] And if you choose to not use that as a tool,
[01:36:42] as a learning tool, that's up to you.
[01:36:43] I respect your decision.
[01:36:45] I think it's foolish, but I respect it.
[01:36:47] So anyway, it would be foolish of me
[01:36:53] to try to put this together without AI.
[01:36:54] And doing it live, I was kind of tentative
[01:36:57] about putting this stuff together live like this.
[01:37:00] But I want you to see that the formation of the knowledge is still there.
[01:37:04] And I still have core knowledge about how this stuff is used in the workplace
[01:37:08] that I can give to you, but I can just give it to you faster
[01:37:12] if we use AI to help us generate the content and summarize it,
[01:37:18] which, by the way, creates all of the chapters on this video,
[01:37:21] all the tags, all the titles, and a summation, an entire transcript,
[01:37:26] which is searchable by keyword, thanks to AI.
[01:37:29] Just go check out my videos repo, rwxrob slash videos,
[01:37:33] if you want to know how to do that for yourself.
[01:37:35] So anyway, let's go to the next thing.
[01:37:38] You see now it's merged, by the way, that PR, that little purple on the top,
[01:37:42] that means that that change has been merged.
[01:37:44] Everything that I'm doing with my AI and checking out the PRs and everything
[01:37:48] is the same thing you would do on a professional development team
[01:37:51] or a professional IT team of any type that's in the modern era.
[01:37:56] you would go through, you would check the PR out,
[01:37:58] and you would go through it.
[01:38:00] All right, next commands.
[01:38:01] What's next?
[01:38:03] I know, I can type that.
[01:38:06] What's next?
[01:38:08] I can type it badly.
[01:38:09] Cat is next, okay, all right.
[01:38:13] So we did kind of skip over cat.
[01:38:15] All cat is, is concatenate.
[01:38:20] That just takes a text file and dumps it to the screen.
[01:38:25] so we're going to demo that cat text.txt you'll notice it does all a thousand lines so normally
[01:38:31] you wouldn't do that you would do more catting to any kind of loop or something is an anti-pattern
[01:38:37] because when you do this it hides everything and this is something that is not going to
[01:38:45] come out from your agent so i'm going to talk about it um let me let me show you what i mean
[01:38:50] you haven't learned any of the other commands yet but i am going to show you how to use
[01:38:55] how to do a loop.
[01:38:57] So we're going to cat to while read line do echo line done.
[01:39:08] So what this is doing is it's reading each line.
[01:39:11] It's also giving you an error, and I can't error it out.
[01:39:14] It's going to do all 1,000 lines.
[01:39:17] Oh, it's actually trying to run the line.
[01:39:21] so so now you see here it actually it actually read each line uh while it was doing it and
[01:39:31] but there is a problem with this and i'm going to let the agent tell you what the problem is
[01:39:37] uh better than me so i'm gonna i'm gonna do this um
[01:39:44] please explain why the following is generally an anti-pattern because it shadows variables
[01:39:51] okay i can tell we're going to have to talk about standard input standard output and standard error
[01:40:02] which we talked about in the bandit series but this is now a good time to talk about that
[01:40:06] because cat is a fundamental uh you know way for that uh oh wait whoops did i not paste my stuff
[01:40:17] um oh whoops
[01:40:21] sorry guys i'm doing old school stuff
[01:40:26] there we go
[01:40:29] didn't have a because i ran every line in the text file yeah i know i was being very very fast that
[01:40:41] was that was yeah that would have been really bad literally run every line like execute every line
[01:40:46] in here by the way echoing a line like that is a good practice if you want to not run it you're
[01:40:54] not sure if it's ready to be run yet um so uh shadowing isn't quite what's wrong with this line
[01:40:59] though your though your instinct is close fine the newest real problem is a sub shell sub shell
[01:41:05] in the pipeline each each side runs its own sub shell and bash by default the while loop is the
[01:41:09] right hand side so it runs in a copy of your shell okay potato potato uh anything it says
[01:41:16] is thrown away on the as the loop ends so cat while read line do count count plus one done echo
[01:41:23] count so this is a subshell that means that this variable that was set and not exported and not
[01:41:29] exported doesn't exist in the subshell so the count prints is zero that's a really good example
[01:41:35] the bottom line is make sure to put a caveat when using cat catting anything into something else
[01:41:44] is an anti-pattern.
[01:41:46] Summarize why
[01:41:50] using redirection of standard
[01:41:53] How do I want to put this?
[01:42:02] Summarize why
[01:42:04] this can be done better
[01:42:08] using the less than sign and the file descriptor.
[01:42:15] All right, so redirecting file into a loop with the text
[01:42:24] that are an explicit file descriptor
[01:42:25] is better than piping from cat for these reasons.
[01:42:27] No extra process, so it's still the same process.
[01:42:30] No subshell, better errors,
[01:42:33] and it suddenly stays free from the loop body.
[01:42:36] That means the counting and everything will still work.
[01:42:39] So here's the example that it used.
[01:42:41] So while reading a line, do printf, read it, blah.
[01:42:45] Redo your example of count using this method
[01:42:52] to show that the variable.
[01:42:53] That's not true because it's not going to get exported.
[01:42:59] That's not a good idea.
[01:43:00] For a simple loop, done equals blah is enough.
[01:43:02] All right.
[01:43:05] Summarize the three main file descriptors.
[01:43:07] All right, so the three main file descriptors
[01:43:15] on Unix and Linux, and frankly, any computer,
[01:43:19] are stdin, stdout, and stderr, 0, 1, and 2.
[01:43:24] You can have other file descriptors.
[01:43:27] What is a file descriptor?
[01:43:29] What is a file descriptor?
[01:43:35] a file descriptor is a small non-negative integer that processes users to refer to an open file on
[01:43:41] the system um so everything in unix and linux is a file and this is a good time talking about cat
[01:43:53] is a good time to talk about file descriptors because you can look at almost anything
[01:44:01] and i mean anything like device configurations that don't even have associated files everything
[01:44:07] is a file it's actually more strictly speaking everything is an inode and
[01:44:12] describe why everything's an inode really quickly
[01:44:16] okay the usual the usual phrase everything is a file is an inode that works to make the inodes
[01:44:26] a file system's record. So an inode is, and it doesn't necessarily have to be a file, okay? It can
[01:44:34] be, it can describe a device, but it shows up as if it were a file. So on the system here, if we were
[01:44:45] to go to slash proc, we would say lsn. This is what's called a virtual file system, and you can
[01:44:52] see all the file systems that are mounted using the mount command, which you don't know yet. I
[01:44:56] need to give you it we need to do that separately um but but and we will we will talk about these
[01:45:03] you know system specific related commands later this is more about you getting good on the terminal
[01:45:08] annoying specific we're not going to get into the linux system administration commands anytime soon
[01:45:14] but this is just to show you that everything is a file uh and all of the the the processes here we
[01:45:21] will get into that when we talk about processes with the ps command. So again, this is kind of a,
[01:45:28] this is what the commands do sort of situation. But when we're talking about cat, it's important
[01:45:34] that you understand those main file descriptors 0, 1, and 2. stdin, stdout, and stderr.
[01:45:48] So they are redirected. We'll talk about redirection with cat as well. It definitely
[01:45:57] is the best command to understand when it comes to command redirection, even though that sort of
[01:46:02] deserves its own conversation. When you do a less than sign, it redirects anything that's being
[01:46:12] sent to standard input to that thing that it's pointing to. The first time we saw this was when
[01:46:23] we did the pipe uh the bar and we sent that output to the next thing in the chain in the pipeline
[01:46:34] and that thing was you know more a pager so we took the output of the program that was going
[01:46:43] clear off the screen and we said okay instead of just going clear off the screen send it to this
[01:46:48] other program and and then go to that right um instead summarize how the pipe operator does all
[01:47:00] this so the pipe operator the bar and by the way this is in everything that's so important that you
[01:47:13] understand the bar. We are overlapping with agentic terminal velocity again. I apologize for that.
[01:47:19] There's going to definitely be overlap. So this talks about a file descriptor. Cat file to less
[01:47:26] is the same as cat file redirect to out.txt. This one takes the standard output of this command
[01:47:35] and sends it to the standard input of this command. Therefore, we have a pipeline.
[01:47:43] attaching the output to the input, output to input. And you can redirect the output straight
[01:47:49] to a file, in which case it gets written to a file. And there's stuff under the hood that we
[01:47:54] could talk about. But for that, it's just writing all of that stuff into storage on disk in a file.
[01:48:00] And you can also redirect it the other way. And that's kind of why I wanted to talk about this,
[01:48:06] because we were showing how the proper way to not use cat is to read from a file this way.
[01:48:16] This is actually explicitly using a custom file descriptor, which you can do.
[01:48:22] You can make your own file descriptors if you want to do that.
[01:48:24] And then that way they're not messing with any of the other things,
[01:48:27] which is a pretty advanced technique, but you can definitely do that.
[01:48:32] You can also redirect from one file descriptor to another one.
[01:48:36] I'm going to take stdout and I want to send it to stderr.
[01:48:40] And it's important to understand that sending output to stderr is expected to be discarded
[01:48:48] or eventually to put into a debug log or something.
[01:48:51] Sending output to stdout is considered, okay, this is important.
[01:48:55] This is going to get written to a file.
[01:48:57] This is going to get piped to other actual programs.
[01:49:00] And so it's important to use those things that way.
[01:49:04] And here's a good example of a file. You have a file, you have a terminal, a pipe, a socket,
[01:49:09] a device, dev null, which we'll talk about at some point. Anytime you want to redirect any of
[01:49:14] this output and have it not do anything, uh, you can write it to a special file called dev null,
[01:49:21] which is the bit bucket, which does nothing. All right. It just throws it away. And, uh,
[01:49:28] There are a couple of other interesting files.
[01:49:31] DevUrandom is a bunch of absolutely random binary data
[01:49:35] that you can read from
[01:49:37] if you want random binary data and stuff.
[01:49:42] I feel like I'm getting...
[01:49:44] We're just supposed to be covering the cat command
[01:49:46] and I'm telling you all about the Linux file system.
[01:49:49] But we're going to get into the Linux file system later anyway
[01:49:54] when we talk about the ls command and some stuff like that.
[01:49:57] So it's time for us to summarize that.
[01:50:02] So cat is literally just dump the command to the screen.
[01:50:07] It dumps the output of whatever the thing is.
[01:50:10] Put that on the screen, on the terminal.
[01:50:12] And that's it.
[01:50:13] And you can do one file and then another file and another file.
[01:50:16] And you can have all those files appear.
[01:50:19] Okay, so go ahead and summarize cat in the cheat sheet.
[01:50:26] and include a brief conversation
[01:50:29] about the most common file descriptors,
[01:50:32] as well as redirection and reading from text-based files.
[01:50:41] So I'm going to go ahead and update my notes
[01:50:43] with the cat command, and we're going to put that in there.
[01:50:46] And now, while we're doing this, let's go ahead
[01:50:52] and watch what it's doing.
[01:50:54] So it's adding the readme.
[01:50:55] Well, there's already a readme there.
[01:50:59] So what did it do?
[01:51:00] It is checked out a branch
[01:51:03] and it's adding the title of that branch.
[01:51:06] And you see all the pipelines.
[01:51:09] Head, we haven't learned that yet.
[01:51:10] We will learn that very soon.
[01:51:12] So less than a dozen pipe.
[01:51:17] I don't know about that.
[01:51:17] Added cat section of the readme.
[01:51:20] Cat itself, it has examples in a note.
[01:51:24] All right, so redirection, it covers all of the redirection.
[01:51:27] There is one other one we talked about, and that is append, which means add to the end
[01:51:31] of a file.
[01:51:32] So we're going to click on that and look at all of those file changes.
[01:51:41] So here's all the examples of cat, cat2 files, cat something.
[01:51:46] This is interesting.
[01:51:47] Why would you do that?
[01:51:49] No, drop this.
[01:51:52] don't want that that's bad um what else uh cat cat this file this is basically just copy
[01:52:00] uh no this is effective let me adjust a copy
[01:52:07] and let's see what else um
[01:52:13] yeah file oh it already says copy never mind
[01:52:22] Never mind.
[01:52:25] It says to a copy, the name of the file is a copy.
[01:52:27] I missed that.
[01:52:30] So I'm actually doing what I would do in a PR review.
[01:52:34] So cat the file, two files.
[01:52:37] What does this do, right?
[01:52:37] This outputs both of those files.
[01:52:43] Use cat for short files.
[01:52:44] For long ones, use less so the text doesn't scroll past.
[01:52:47] Perfect.
[01:52:48] File descriptors, here we go.
[01:52:51] I can't reach from this dead end.
[01:52:53] Redirection, blah, blah, blah, blah, blah.
[01:52:56] All perfect.
[01:52:57] The reader has a piping.
[01:52:59] I mean, this is perfect.
[01:53:00] This is absolutely beautiful.
[01:53:03] No, replace the file without asking.
[01:53:05] This is super important.
[01:53:06] It's called clobber, which I forgot to mention.
[01:53:09] So this is one of the most insidious ways
[01:53:12] to delete a file on accident.
[01:53:15] You're redirecting to a file that you think is named something.
[01:53:18] You repeat the command again that was in your history,
[01:53:20] you don't change the file name, and you clobber that file.
[01:53:23] You can turn this off with clobber and no clobber in your shell,
[01:53:26] but it's good to just assume that that's always
[01:53:29] going to be what it does.
[01:53:30] I'm going to ask a question.
[01:53:37] Do we want to add something about clobber and no clobber
[01:53:43] and the pipe greater than syntax for redirection?
[01:53:50] It's clobber, no clobber.
[01:53:52] All right, so, yes, I think we should,
[01:53:58] and it fits in the direction section
[01:53:59] because it fits blah warning.
[01:54:00] Yeah, clobber means overriding an existing file
[01:54:04] by default greater than clobbers the file silently,
[01:54:07] which is why cat empties the file.
[01:54:09] Set-o, no clobber, or set-capital C
[01:54:12] makes it refuse to overwrite.
[01:54:13] It prints an error and cannot overwrite.
[01:54:16] It's worth adding this for this reason.
[01:54:20] It's only a one-line protection.
[01:54:21] Whether to turn it on by default is your call.
[01:54:26] Yeah, put all that stuff in a subsection under the cat command.
[01:54:31] And note that it's off by default.
[01:54:36] And we are not yet ready to add this information to BashRC
[01:54:40] because they don't know about that yet.
[01:54:45] However, because they might come on this element of the cheat sheet out of order,
[01:54:55] let's go ahead and mention bash RC.
[01:54:58] All right, so clobber, we talked about clobber a bit,
[01:55:05] and I'm glad that there is a way that you can,
[01:55:08] it's very, very annoying, and I immediately turn it off.
[01:55:11] But if you want to set-onoclubber, then you have to do this special syntax if you want to overwrite a file.
[01:55:18] And that includes in your scripts.
[01:55:20] And if you don't do that in your scripts, by default, it won't do that.
[01:55:23] So, you know, you just want to watch that.
[01:55:28] It does not stop rm, mv, or cp, which we'll talk about later.
[01:55:33] Let me just wash some mirrors of the branch.
[01:55:36] I'm going to go review this.
[01:55:38] I'm going to refresh to see what they say something, whatever it changed.
[01:55:42] Okay, I see that AI removed the references to the pipeline from the cat section
[01:55:57] and made a section just for this.
[01:55:58] Yeah.
[01:56:03] Redirection, here we go.
[01:56:06] and made it a subsection for it.
[01:56:08] Command goes to out, out, in, error, all, to, and pipe.
[01:56:13] Okay, clobbering and no clobbering to clobber files,
[01:56:18] overwrite it by blah.
[01:56:19] Okay, here we go.
[01:56:21] Set no clobber overrides the no clobber command,
[01:56:25] append still works, and no clobber turn it back off.
[01:56:27] No clobber is off by default.
[01:56:28] This is perfect.
[01:56:31] Looks good.
[01:56:32] Merge.
[01:56:34] That looks really good.
[01:56:35] good job uh i don't know if it's worth mentioning i don't know why you would want it but
[01:56:41] do you think it's worth mentioning bat
[01:56:43] attack
[01:56:52] okay so if you want to put bat on your system uh
[01:57:02] it's prettier
[01:57:05] add a mention of tac
[01:57:10] as well
[01:57:11] but keep it related to cat
[01:57:13] and under the cat command
[01:57:15] so there's another command called tac
[01:57:19] and a lot of people don't know about this
[01:57:21] I didn't learn about this until my 40s
[01:57:22] it does cat but reverses it
[01:57:25] it makes every line
[01:57:27] the last line first
[01:57:28] um yeah i don't have to check this one i know it's good yeah
[01:57:35] so that's all that's all you need to know about tac it it's worth talking about when you talk
[01:57:43] about cat because i don't know why you would need to do that but you can your ages they're
[01:57:47] certainly not going to do it so all right let's do pwd next so let's talk about pwd this is
[01:57:54] actually a nervous tick I have. You'll see me do this all the time. I don't know why I do it,
[01:58:04] but I do it all the time. And I do it live all the time. I use the PWD and the LS commands because
[01:58:09] they give me a sense of presence. One of the things that drives people crazy is this big
[01:58:13] black terminal. It's like, it's like you're staring into the abyss. I was like, what am I
[01:58:18] actually doing? And some people will put all this stuff in their prompt, but not me. I'm always like,
[01:58:24] PWD, PWD, LS, PWD, LS.
[01:58:28] It just reminds me of where I am.
[01:58:30] Yeah, and I'm also this guy, too.
[01:58:32] I'm always like doing JK when I'm like in an editor.
[01:58:35] So I have a bunch of nerve sticks,
[01:58:37] but let me explain to you why they are there.
[01:58:41] All right, summarize PWD and get ready to put it in the notes.
[01:58:45] And, okay, so here's a draft of it.
[01:58:53] I'm going to check it out and see if this is real.
[01:58:55] Yeah, here's the draft summary of BWD I haven't added.
[01:59:00] Print your working directory.
[01:59:02] This is the directory you're currently in.
[01:59:04] What's a directory?
[01:59:04] A directory is a thing that is sometimes called a folder on other systems that holds stuff in it.
[01:59:13] And that stuff is generally other files and directories.
[01:59:18] Not always, but generally that's what it is.
[01:59:22] And I'm glad that the agent is calling out some important variables.
[01:59:29] So a variable can be thought of as like a box, and it holds a single value at a given time.
[01:59:36] And depending on the type of variable, but for the most part, it's holding one thing at a time.
[01:59:41] So a variable begins in bash with a dollar sign.
[01:59:48] And that means, hey, I'm a variable, I'm a box, I'm holding a value, right?
[01:59:52] And you can look at those values with the echo command,
[01:59:57] which I guess we have to add, don't we?
[02:00:00] Yeah, we do.
[02:00:02] We have to add the echo command.
[02:00:03] No.
[02:00:05] Are we doing echo and PWD and all that stuff?
[02:00:07] We might have to change our list, y'all.
[02:00:09] I think our command table is kind of...
[02:00:13] I think we might need to change our list in that,
[02:00:17] because PWD and LS...
[02:00:19] I think we probably need echo and printf here first,
[02:00:21] and then variables.
[02:00:22] because these are all related to text
[02:00:24] and these other ones are in navigation.
[02:00:26] Yeah, I'm going to update the order.
[02:00:29] I'm going to invoke privilege and change that.
[02:00:35] Okay, I think that we're kind of on the text file display
[02:00:43] and redirection of standard input train by adding cat
[02:00:47] and I think we should just keep down that path
[02:00:49] and reconsider the list of commands
[02:00:52] that we're going to cover today.
[02:00:53] And let's go ahead and do the rest of them
[02:00:57] related to that, including echo, printf.
[02:01:01] And we'll talk about variables
[02:01:06] since we already had to talk about it with PWD.
[02:01:08] I talked too much there.
[02:01:12] We need to add echo and printf.
[02:01:19] to today's list
[02:01:25] and
[02:01:26] maybe in there
[02:01:29] I was wrong but whatever
[02:01:34] yeah
[02:01:40] I don't know if we want to add it or not
[02:01:44] I'm trying to decide
[02:01:47] if we really want to edit
[02:01:48] edit that
[02:01:49] that's a lot of output stuff
[02:01:54] yeah this is a good list though
[02:02:00] it's supposed to be a quick summary
[02:02:06] but I can tell you right now
[02:02:09] grep and find are not going to be covered today
[02:02:11] so let's go ahead and cut off our list
[02:02:13] let's say
[02:02:14] pwd, ls, cd
[02:02:18] and all of these
[02:02:20] direct file manipulations we're going to skip
[02:02:22] we're going to skip
[02:02:24] the search ones in this mod
[02:02:26] so in fact we're going to end there
[02:02:28] we're going to do cat, echo, and printf
[02:02:30] and
[02:02:32] actually no, let's do pwd, ls, and cd
[02:02:35] and then we'll end
[02:02:37] okay, so
[02:02:39] move 12, 3, 18, 2, negative day
[02:02:42] today. Let's end today at 11. Let's do the 11 commands. Yep. Update the title based on
[02:03:05] new command list, based on latest command list.
[02:03:12] Hey, Dirk, how you doing?
[02:03:21] What?
[02:03:22] Whoa.
[02:03:25] Wow, that's cool.
[02:03:35] Uh, okay, so, yeah.
[02:03:41] Did you mean at 11 o'clock something else?
[02:03:46] All right, so.
[02:03:54] Okay, here we go.
[02:04:02] So, let's talk about, where are we?
[02:04:10] All right.
[02:04:19] Today's list 11 commands in the Twitch API Pro and Tract.
[02:04:21] Man, help, and info.
[02:04:23] We did those.
[02:04:24] We did more and less.
[02:04:24] We did cat.
[02:04:25] We did tac.
[02:04:26] And I mentioned bat.
[02:04:28] It's a Rust version of it that's pretty.
[02:04:31] that's the only thing i'm going to tell you about that uh you have to install it it's not
[02:04:35] on the system by default and we had a commentary section whether men help us does still matter
[02:04:40] um and so what else we got we've got uh we need to write echo printf pwd lsncd okay so
[02:04:51] uh talk about the echo command really quick as and include a description of variables in bash
[02:04:59] and some examples so that when we come to cover pwd we actually can talk about the pwd variable as
[02:05:07] well all right so here's i'm going to show you the commands that it's running because i want you to
[02:05:14] see this so it's checking commands out while it's thinking it's actually using environment it's
[02:05:21] using variables um and it's writing a little bit of content for us okay so let's go down here
[02:05:28] Added the echo section to the readme with a perimeter on bash variables and open PR19.
[02:05:33] So echo, what does echo do? Echo shows you what's going on.
[02:05:37] And I'm going to show you this in the pull request here, which it wrote.
[02:05:42] So we're going to go on files changed. We're going to show you the
[02:05:46] readable version of the changes. We're going down to the end of my notes.
[02:05:50] There's less, more versus less, cat. And so we have cat here.
[02:05:58] and we have the cat we did that attack and bat file descriptors we talked about that
[02:06:04] redirection clobbering and no clobber we talked about that reading a text file line by line
[02:06:09] talked about that this is very thorough echo echo hello echo hello world echo no new line echo home
[02:06:15] so this is a variable and pwd so and you'll notice these have double quotes around them
[02:06:20] uh the reason for this is because it's it's super important to have um thing you know an estimation
[02:06:28] you have to have quotes in order to contain everything otherwise you might be able to escape
[02:06:33] out of the list of arguments those are the things that come after the command name um
[02:06:40] Um, so yeah, so echo is a bash built in C help echo and you can see it so that it's
[02:06:53] not, echo is not its own command, it's a part of the bash and that the way to find that
[02:06:58] out, uh, is using the type command, which unfortunately we're going to add here to add
[02:07:06] the type command
[02:07:07] after echo
[02:07:11] since we need to disambiguate
[02:07:13] between
[02:07:14] a command
[02:07:16] and something that's
[02:07:19] helpful
[02:07:20] actually no
[02:07:23] man help info more
[02:07:27] or less
[02:07:28] add the type
[02:07:35] command
[02:07:37] after
[02:07:41] info
[02:07:43] I actually think we need to learn that first.
[02:07:52] Add
[02:07:59] type command as the
[02:08:02] very first
[02:08:03] so that
[02:08:05] And we can have a discussion about the difference between actual commands and commands that come with the shell.
[02:08:16] I feel like we should have done this in the video first.
[02:08:26] But I didn't realize that until we got this far into it.
[02:08:30] Next time, the videos will be better.
[02:08:35] yeah okay so
[02:08:43] is this a real orderback rob same guy
[02:08:47] um did it make a
[02:08:52] i don't like the cheats either
[02:08:56] yeah so
[02:09:05] yeah let's finish the conversation on echo so echo is a built-in and can be used to demonstrate
[02:09:19] what's in a thing and then we here we have an idea about what a variable is i already talked
[02:09:27] to you about it being a box and you put a a dollar in front of it you can you can insert it inside of
[02:09:34] of other things.
[02:09:36] These are called strings.
[02:09:37] Introduce the idea of a string
[02:09:48] with the discussion about variables
[02:09:51] and the primitive types,
[02:09:53] string and number that Bash supports
[02:09:58] without getting too deep.
[02:10:04] between variables and bash
[02:10:23] PRNOW now includes it.
[02:10:28] Okay, so let's go look at it, refresh.
[02:10:34] So, yep.
[02:10:39] It's just running side-by-side greetings.
[02:10:44] Hello.
[02:10:44] Yeah.
[02:10:50] Yep.
[02:11:04] Okay, so I think that looks good.
[02:11:09] Let's go ahead and merge that.
[02:11:10] I'm stressed because we didn't do type first.
[02:11:13] We should have done type right off the bat.
[02:11:17] That would have been the best way to do this,
[02:11:19] but now I've kind of got to go backtrack and go cover that.
[02:11:21] So, yeah.
[02:11:26] Let's do type next,
[02:11:32] even though I wish we had started with it
[02:11:34] because that would have showed us the difference
[02:11:36] between what's displayed in the help command
[02:11:40] and what's displayed in the man commands.
[02:11:42] Yeah.
[02:11:56] I like the chronology of the commands
[02:12:00] that's emerging from this, though.
[02:12:03] And more and more I'm wanting to change this from being a demo to being the actual, you know, cheat sheet.
[02:12:11] I found that the table already had a type over the top.
[02:12:19] You must have added, I did.
[02:12:20] I added the type section to the readme.
[02:12:22] All right, this section sits right after info.
[02:12:25] What it covers, the five commands of the type.
[02:12:29] So let's do it.
[02:12:30] Let's read about it.
[02:12:33] And it's already implied what it means.
[02:12:42] I've already kind of hit on what it means.
[02:12:44] So I'm going to go down to it.
[02:12:48] Actually, it needs to be the first thing in the list.
[02:12:52] Change the order of the notes in the cheat sheet
[02:13:01] to match the order in the command table.
[02:13:06] So we want that to appear first, so that when people encounter that cheat sheet,
[02:13:13] they understand what a type is right away, what the type command is and why it relates.
[02:13:19] I move the type section to the top of the cheat sheet in poll 10.
[02:13:28] Let me just squash and merge and delete branch, yes.
[02:13:30] So let's go take a peek.
[02:13:40] By the way, all of this is being updated on our website.
[02:13:45] So the website that we're ongoingly building.
[02:13:49] So you can go to code.
[02:13:51] Hey, thanks for the follow.
[02:13:53] Lots of follows today.
[02:13:54] So Linux command cheat sheet demo.
[02:13:58] uh it should eventually update with our change um it does not look like it has yet
[02:14:07] this is kind of the bad thing about using a free hosting service
[02:14:12] there are other hosting services that you can push to that are better than this uh that have
[02:14:19] better static site generators on them but this is totally fine for now it's just i just don't see
[02:14:25] get updated. Yeah, I don't know why it hasn't come up yet. Here, ctype has already been
[02:14:33] added. The type command tells you what kind of thing a command is, which decides where
[02:14:39] to look for its help. It's a bash built-in, so help type documents it. The name can be
[02:14:46] one of five types, type-t, prints the kind, alias, keyword, function, built-in file. And
[02:14:54] And so, yeah, this gives you what you want.
[02:14:56] Now, if you just type it by itself on the command line,
[02:15:01] it doesn't do really much of anything.
[02:15:03] It needs a command after that, right?
[02:15:06] But it's kind of important that you understand it first.
[02:15:09] So we can go ahead and do that.
[02:15:15] And we can do this and keep moving.
[02:15:21] So, cd, type cd, cd is the red, is the shell built in, type ls, and what else?
[02:15:33] We're making videos right now, so those are interesting topics, but not right now.
[02:15:37] Why this explains versus man.
[02:15:40] Okay, so, help versus man.
[02:15:44] So, this is really good information.
[02:15:46] So, we want to use type to disambiguate between those things.
[02:15:51] And that way, we need to add something.
[02:15:58] Okay, I'm going to actually add this.
[02:16:00] Add some sort of flag or tag to every entry in the cheat sheet that visually demonstrates that it's a built-in or a command or whatever the type category would be.
[02:16:21] yeah so my my agent is fixing me he's fixing some stuff for us here
[02:16:32] so it's going for c and type man help info more or less blah blah do bash type blah paste
[02:16:38] so it's looking for the types on everything to get them and then it's building emojis for each one
[02:16:45] It's suggesting an emoji based on that.
[02:16:51] Yeah, I don't know if I like those emojis,
[02:16:56] but it says, so a built-in is a brick and a program is a package.
[02:17:06] I don't really like those emojis.
[02:17:09] Can we come up with some better ones?
[02:17:15] okay so I like that since the command lives inside the shell this is my pick
[02:17:28] built-in how about we just put this shell at the end of things that are
[02:17:38] built-in and everything else we just assume it's a command
[02:17:45] okay yeah it's fixing the PR it made in built-ins a shell now follows the thing
[02:18:01] programs man for less have no tag taglines I remove this separate taglines
[02:18:07] under the headings legend analysis show after the hair okay so let's look at the
[02:18:13] demo, and see. You can look at the files changed. We can actually look at the file
[02:18:22] at this level, the entire file, if you want. So the next command cheat sheet,
[02:18:27] there's our type, alias, keywords, and functions, and other kinds. You may meet
[02:18:32] see the type entry. All right, so type is the shell built-in, and yeah, it changed
[02:18:42] that for us so we have we have cd echo pwd are built-ins um we have functions when we don't have
[02:18:53] this yet and we have keywords okay so keywords are interesting i i've never actually used any
[02:19:00] of these commands to describe a keyword but i think it's really amazing that you can use the
[02:19:04] info and help command on a keyword to learn about the bash language and when we talk about bash
[02:19:08] scripting we will definitely come back to that so and i don't know when that moment will come
[02:19:15] it'll probably be us talking about the command called bash in which case we'll unlock all of this
[02:19:22] um which is really what we're talking about sort of in a chicken and the egg situation
[02:19:28] uh but that's fantastic um so go ahead and merge that
[02:19:33] that's great
[02:19:35] so have it merge that
[02:19:37] and yeah
[02:19:40] so we've got a pretty good
[02:19:42] thing going here
[02:19:43] what's next
[02:19:45] so
[02:19:47] we did
[02:19:49] we were going to do pwd
[02:19:51] after printf is the next
[02:19:55] merge 11
[02:19:56] yep
[02:19:58] so
[02:20:01] we did echo
[02:20:03] we did echo
[02:20:05] to show
[02:20:07] what's out there
[02:20:09] echo is basically print and we covered that
[02:20:12] now let's talk about printf
[02:20:14] we're going to write about printf
[02:20:20] printf is a more
[02:20:22] involved echo
[02:20:23] and I talked about this in the over the wire bandit stuff
[02:20:26] but I'm going to revisit it again
[02:20:27] printf is
[02:20:29] extremely utilitarian because it doesn't only
[02:20:33] print out stuff to the screen, it allows you to format
[02:20:37] where that stuff appears. And
[02:20:41] on top of that, it also lets you
[02:20:44] build in a loop. Every single
[02:20:49] argument that comes after printf becomes
[02:20:52] a new thing. It becomes a new
[02:20:56] thing. And that causes it to print another value. So if I do this, I'm going to actually
[02:21:06] demo this one for you. So if I do printf, and you have to have some way to, actually
[02:21:12] you really don't, you could say anything. And then I have one, two, three, four. It
[02:21:20] only prints anything once. But if I do this, oopsie. What's going on, Robert? I think I put
[02:21:34] my capitals on. Yeah, I did. Something. See, it prints every one of those things out.
[02:21:50] Actually, no, I think it's reading it.
[02:21:52] Yeah, I think it's reading it as a single variable.
[02:21:55] I don't know, though.
[02:21:58] Oh, wait, maybe we need a line return.
[02:22:00] Yeah, let's do it.
[02:22:04] So, okay, so there, I print something else here.
[02:22:09] So what it does is it does the printf once for each argument.
[02:22:18] And it's probably time to introduce how quotes work.
[02:22:24] Because, I mean, this is a good time to talk about that
[02:22:31] because echo and printf are the most likely places
[02:22:34] you're going to encounter problems with double quotes.
[02:22:36] Prepare a summary of quoting on the shell command line
[02:22:46] for use with the echo command
[02:22:48] since it is the most likely place
[02:22:50] that people would encounter problems with quoting
[02:22:54] and be called out by shell check.
[02:22:56] So let's talk about quoting in general
[02:23:04] and what it means and what a string is
[02:23:09] and a number and all of that.
[02:23:11] We've already talked about that with variables,
[02:23:14] so this is a good time to talk about this.
[02:23:16] Um, you're sort of indirectly getting educated in about shell in general, about programming
[02:23:21] in general by going through it this way, but this is, this is going to be fine.
[02:23:25] Uh, I know this isn't really exciting content, but it's hopefully going to be thorough so
[02:23:31] that you can go back to it and refer to it when you want to do something that's more
[02:23:36] fun.
[02:23:38] Um, so I had a quoting subsection to echo, it's just after variables and bash before strings
[02:23:48] and numbers. Good. So readers meet variables first. I branch from main. And so it doesn't
[02:23:52] overlap with 12 why it matters. A shell rewrites the command line before echo sees it. So quoting
[02:23:58] decides what echo actually sees. And we just saw that with printf. So this is what I want to
[02:24:04] demonstrate to you. So if I make two of these arguments together, then they come here.
[02:24:12] Introduce a concept of arguments as well.
[02:24:16] Okay, so an argument is a value that goes into a parameter.
[02:24:34] Make sure to mention that an argument is an actual value that goes into a parameter, and the parameter is identifying that something is to be received where the argument is the actual value.
[02:24:48] So that's really important that you draw that distinction.
[02:24:52] That goes for any programming, by the way.
[02:24:55] So this is the first encounter you'll have with it.
[02:24:58] As soon as you start talking about variables and, you know, commands that take arguments like echo, you start to see this.
[02:25:07] And we have had a couple of commands that take variables and arguments before this.
[02:25:12] We did more and type.
[02:25:14] They both took one or more arguments.
[02:25:15] But, you know, we are really getting into it now because the number, the amount, the number of arguments with print have is significant.
[02:25:28] So we're going to go ahead and look at this.
[02:25:35] So by having printf here, when I put this quote around there,
[02:25:40] it made both of them, right?
[02:25:42] The only difference between double and single quotes,
[02:25:45] which is going to be written in the cheat sheet,
[02:25:47] is the use of variables.
[02:25:49] So if I wanted to use a variable,
[02:25:52] I can replace a variable in a double quote.
[02:25:56] If I do it with a single quote, it cannot be, it will not be replaced.
[02:26:01] The single quote in Bash says I want to use that actual string.
[02:26:05] There is one exception to that, and that is the quote character itself,
[02:26:10] which if you were to put a comment in, a single one in here, you get problems.
[02:26:14] But you can actually put a backslash in, oops, no, I think, is it two of them together?
[02:26:24] I don't think you can, is it, I can't, well, just, you can't, I don't think you can quote
[02:26:32] out a single quote, oh, you can, it's the double single quote, actually, this is not
[02:26:37] what you think it is, this is two separate things, right, it's actually not a separate
[02:26:46] argument but it's one argument that has two double quoted single quoted strings in it
[02:26:55] which is a little bit hard to read uh yeah i mean you'll see people do crazy things like you'll see
[02:27:07] people combine stuff like this uh they'll say um okay if i if i wanted that to be replaced but i
[02:27:19] also wanted to put a single quote in and i could do that and it would get replaced but then how do
[02:27:23] i keep the pwd from getting from getting escaped well let's try this whoops okay that's not quite
[02:27:32] is it this is fun this is a fun one um so that actually did do what we wanted so another way to
[02:27:43] do that is you can put a backslash in front of the of that and it will make it into the actual
[02:27:48] literal uh the other thing that they keep in mind with variables which is called out is um
[02:27:54] if you want to put, uh, is the path, uh, or let's say this, let's say user, user is my
[02:28:06] rwxrob user, right? I can use some, uh, dash user. Now that works, right? Cause it doesn't
[02:28:14] conflict. But if I wanted it to be something like that, it's like, it can't do it because
[02:28:19] there's no variable called user user so to do that you would use this and some people including
[02:28:27] google the google scale guideline calls for the use of curly brackets around every variable no
[02:28:33] matter what i think that's excessive but if you're combining variables with something right next to
[02:28:39] it you can use these uh curly bracket uh things now those are also used for parameter expansion
[02:28:46] which we'll talk about later when we get into coding bash but that's kind of where we are now
[02:28:51] the only other special thing you need to know about is backslash n which just adds a line return
[02:28:57] and we are not going to talk about the origins of unix and linux from the teletype machine
[02:29:03] in this video i don't know where i put that that'll probably have to go in terminal velocity at some
[02:29:09] point i did put that in the bandit series uh extensive deep dive into where unit came from
[02:29:16] and probably one of the reasons it was a 24-hour series because i talked about where backslash end
[02:29:23] comes from um but you know for now you just need to know you want that if you want a line return
[02:29:29] and echo by the way echo one of the most significant differences is um you know is echo
[02:29:36] does not do that right now you might ask well why would i even use this percent s kind of thing
[02:29:43] uh as opposed to just using a variable right both of these are the same
[02:29:48] and you know you can see right away that echo automatically puts a line return after it
[02:29:55] unless you tell it not to you can do dash n and say i don't want a line return and that point is
[02:30:00] pretty much the same as pwd however there's a lot other things going on between those two commands
[02:30:07] um just make sure the first one being that you know it will do that thing printf will do that
[02:30:14] thing for every individual argument so if you put 10 arguments it'll do it for each one
[02:30:18] and um which is kind of interesting because you can do some pretty pretty interesting things with
[02:30:26] this that are loop-like. So if you wanted to make just a quick list, you can make a quick list like
[02:30:33] this. And you could say, you don't know this yet, but you could say, I want the line to be from 1
[02:30:42] to 10. And then you get 10 line items. And I mean, that's not horrible, right? That's a much easier
[02:30:53] lists to write than the alternative, which you also don't know, for in 1.10, do printf, blah,
[02:31:04] blah, blah, $i, done. Same thing, just a lot more verbose. So, you know, worth knowing about.
[02:31:18] That is definitely worth knowing about.
[02:31:20] And there you go.
[02:31:26] So I am now being prompted to use xargs.
[02:31:32] I think we need to add it.
[02:31:36] I think we need to add xargs after printf
[02:31:42] since we've already introduced arguments in echo and printf.
[02:31:48] In fact, why don't we keep the argument discussion under printf instead of echo
[02:31:57] because printf has specific behavior based on the number of arguments and echo does not.
[02:32:02] Yeah.
[02:32:10] This is actually really good.
[02:32:13] I'm glad we're able to do this sort of dynamically.
[02:32:14] It might not make for a very good clean video.
[02:32:18] But it will give us a good cheat sheet that we can use to make a set of good, clean videos later if this isn't sufficient for you today.
[02:32:27] And who knows, maybe next year we'll do the same exact series, but we'll already have a predefined set of commands to cover based on how they make sense chronologically.
[02:32:38] Okay, now the argument, the argument subsection goes under printf.
[02:32:44] Why I prefer printf to echo.
[02:32:47] here's the same edit the second one edit was a mistake it had the wrong path here's the forwarded
[02:32:52] one um okay let's see no argument subsection including parameters versus this part
[02:33:02] new xargs section after printf it explains what xargs turns input into arguments uh
[02:33:12] um provide a local link under the xargs command to the section about
[02:33:20] redirecting input standard input and output since it's somewhat related
[02:33:25] xr exam
[02:33:34] all right so add in a note with local links to the xr section and push it to the move
[02:33:42] okay uh file descriptors redirection yes i think i can get up okay let's go read it
[02:33:49] we're going to read this file whoops looks like it killed it
[02:33:53] um oh did they already one of these questions was pr14 oh it's a new one
[02:34:05] PR14 is not found.
[02:34:09] Yeah, AIs make mistakes.
[02:34:20] Who knew?
[02:34:22] Okay, so let's go to the readme.
[02:34:29] Here's the readme.
[02:34:31] Let's read the whole display the rich text diff.
[02:34:34] If we want to, we can actually just click on the README file and have it not necessarily be a rich text diff.
[02:34:40] We could do that, though.
[02:34:41] So here's the whole thing.
[02:34:44] Types, I mean, go down and find that section.
[02:34:50] And we have batcat, tackless.
[02:34:56] Okay, that's good.
[02:34:57] No clobber.
[02:35:04] Okay, so here we go.
[02:35:05] Here's the arguments section.
[02:35:07] Ooh, command substitution.
[02:35:10] I don't know if we want to throw that in yet.
[02:35:12] Show variable expansion.
[02:35:16] Replaces itself with a command output.
[02:35:19] Command is that.
[02:35:20] I kind of wish I hadn't done that yet, but oh well.
[02:35:26] It says empty, yeah.
[02:35:34] I mean, do you guys think that's enough
[02:35:37] to say that, hey, a command can be used as a variable?
[02:35:40] This is a really important thing.
[02:35:43] Yeah.
[02:35:48] Okay, so there he was.
[02:35:55] Yep.
[02:35:55] Quoting, good.
[02:35:59] Tabs, NCC.
[02:36:04] yeah
[02:36:19] oh here we go
[02:36:23] strings and numbers
[02:36:24] yeah
[02:36:33] Um, I feel like command variable expansion needs its own section.
[02:36:41] Yeah, so I did the wrong thing.
[02:36:55] It's a dollar.
[02:36:56] That's a totally different thing.
[02:36:58] That's the hash.
[02:37:03] um we want to talk about with variables hey thanks for the fall
[02:37:11] uh okay so to me yeah dog man i added the command substitution section after x args i
[02:37:21] pushed it to the new move args yes it does go with arguments
[02:37:24] i do kind of look like moby as people have said
[02:37:32] yeah
[02:37:37] what it is, command runs the command and replaces
[02:37:39] stuff with the output shell behavior
[02:37:41] yeah
[02:37:43] this is why I want to have its own section
[02:37:45] because it looks the same
[02:37:46] this is also the redirect stuff
[02:37:51] is also really important
[02:37:53] and this just turns it
[02:37:55] into a file descriptor
[02:37:56] it doesn't
[02:37:57] make sure that
[02:38:01] SIMD has a warning about only being a file descriptor and still needing or other redirection.
[02:38:17] So when you use that syntax, it uses a command, but it turns it into a file descriptor as far as
[02:38:25] the system is concerned. So all the redirection and everything still has to happen.
[02:38:31] I'll test out the case separately.
[02:38:36] Okay, so the warning says, "isn't a redirection, it becomes a file name pointing to the command's
[02:38:43] output, such as 'dev fd63' and 'echo true'."
[02:38:52] It works with commands that take a file name.
[02:38:54] So cat echo high.
[02:38:56] Yeah.
[02:39:00] We also need to cover as a...
[02:39:07] All right.
[02:39:10] So when you do three less thans,
[02:39:15] That is counted as if whatever's there is passed as standard input.
[02:39:24] These all go together.
[02:39:29] These are all part of shell scripting.
[02:39:31] And they need to be discussed when we're talking about echo and cat and printf and all of that.
[02:39:37] And pipelines.
[02:39:38] If we don't have that, you won't understand anything else.
[02:39:40] I ran these here.
[02:39:43] Cat, blah, blah, blah.
[02:39:45] read a subgel um pr4 now bundles the arguments move xr command substitution and process
[02:39:52] substitution warning uh warning and hear strings so these are here strings um
[02:39:58] um a note covers the here document so a here document and a here string is really
[02:40:05] different um a here document says to go from any everything from there down and that that content
[02:40:17] will then show up it's as if you want to so you can write a file in your script sort of
[02:40:22] and it's super important because you can use the tab don't forget to include the
[02:40:27] tab omission in
[02:40:30] here document syntax and to draw
[02:40:32] a strong distinction
[02:40:34] between
[02:40:36] here documents and here
[02:40:42] strings
[02:40:42] um
[02:40:49] after so long
[02:40:52] good to see you
[02:40:53] Elementor good to see you
[02:40:56] uh i think we're going to make it through this this is always there's always longer videos than
[02:41:05] i would like but that's okay um this is the same edit
[02:41:12] under cat.
[02:41:22] I pushed it to the move arguments
[02:41:25] add args. So PR14
[02:41:27] includes all of it.
[02:41:28] Freena
[02:41:33] includes it. Okay, merge.
[02:41:34] I'm going to merge that and we're going to go
[02:41:39] read the differences there.
[02:41:42] All of this like redirection and indirection.
[02:41:45] Add an annotation callout warning to use tabs in here documents instead of spaces because they are standard and shell check and shell FMT will use them.
[02:42:12] that should refer to bash scripting,
[02:42:15] which is not necessarily a part of this.
[02:42:17] I'm struggling because we're like
[02:42:20] full-blown bash scripting at this point.
[02:42:22] This is supposed to be a beginner thing
[02:42:24] about how to do cat.
[02:42:25] I get sucked into the deep end so quickly and easily.
[02:42:31] I just can't.
[02:42:33] You know what?
[02:42:33] But I want you to be sucked into the deep end.
[02:42:35] I think you'll have more fun over there.
[02:42:37] You'll get more room to swim.
[02:42:41] So, yeah, I changed the one thing.
[02:42:48] Yeah, merge that.
[02:42:50] I'm going to go read that.
[02:42:50] Okay, so let's go read the document again, and we'll do a review.
[02:42:53] And I think that's going to cut.
[02:42:57] Okay, next up, PWD, LS, and CD.
[02:42:59] Yes.
[02:43:04] So, after all of that review,
[02:43:09] echo and printf, just know that they print output,
[02:43:13] and xargs actually takes whatever comes to it
[02:43:21] and uses everything that comes to its standard input as an argument.
[02:43:26] So, that's the next thing to cover there.
[02:43:33] I added a PWD section to the readme.
[02:43:35] All right, let's read about it.
[02:43:37] So what is PWD?
[02:43:39] We started talking about it earlier.
[02:43:40] We're talking about it again.
[02:43:41] So PWD is the current working directory.
[02:43:47] And this variable changes all the time.
[02:43:52] So, you know, we can go down and talk about that later.
[02:43:58] But let me show you.
[02:44:01] So if you do echo pwd, it tells you where you are.
[02:44:05] pwd tells you the same thing.
[02:44:06] Echo old pwd tells you where we were.
[02:44:10] Well, we weren't anywhere else, right?
[02:44:12] And it doesn't matter how far away you are.
[02:44:14] So if I want to go into the Downloads directory--
[02:44:17] OK, pwd says I'm in Downloads.
[02:44:19] And I do echo old pwd, and you'll
[02:44:22] see that I was in the previous one.
[02:44:24] And if you cd dash--
[02:44:26] we don't have a cd yet, but that's the next one coming.
[02:44:30] and the cd command interacts with these old pw and pwd things.
[02:44:36] So you'll see $pwd used in shell scripts all the time,
[02:44:40] because that refers to your current directory
[02:44:42] no matter where it is.
[02:44:43] OK?
[02:44:46] And that's really it.
[02:44:47] You would never do this, though.
[02:44:49] You'd never know dir equals pwd.
[02:44:53] This is the same thing.
[02:44:56] We haven't talked about assigning variables yet.
[02:45:00] um add something on the variables section about how to assign a variable
[02:45:06] but don't get into environment variables just yet
[02:45:12] we'll do that when we cover the export command and we'll refer back to the section on variables
[02:45:25] all right so so what we can do here is we get echo dir right and we have what was captured in pwd
[02:45:32] that is the same exact thing as this right so the point is that you don't really need to assign the
[02:45:41] current working directories you can um and it does change every time you change directories even if
[02:45:47] it's in a script so it's good to know that pwd is always going to be something different um depending
[02:45:55] at where you are and you might want to capture that and stick it into a variable and say oh i
[02:45:59] was here like five cds ago or something right um um i'm just realizing we're going to need to cover
[02:46:11] popd as well yeah i don't know if we should cover that yet so okay if i'm available deferred
[02:46:24] I made the old bullet that explained export in ENV and reworded the case instead of bullet.
[02:46:29] Yep. Perfect. Yeah.
[02:46:38] Okay. So that's pretty much pwd. We covered that. And then the next command is cd. So
[02:46:51] cd is also built in and that changes the working directory uh so you can cd into uh another
[02:46:59] directory so uh so here we are i'm going to cd into downloads and that takes me into downloads
[02:47:06] ls or pwd you can see all that stuff uh if i want to go back to the parent directory the one above
[02:47:13] this is dot dot um if i want to go back to the last directory i was in even if it wasn't the
[02:47:19] the parent, I can do dash, and that changes you into the old PWD, which we just talked about.
[02:47:25] So that's it. The only other thing to talk about here is dot. So dot dot refers to the parent
[02:47:35] directory and dot refers to the current directory. And so we're getting ahead of ourselves, but if I
[02:47:41] want to list the current directory, I can list ls dot. One last thing about cd is that if you cd
[02:47:46] with nothing there it will change into whatever your home environment variable is so you can be
[02:47:54] you know in slash temp and if you do cd enter it'll take you into your home directory which
[02:47:59] is represented by a tilde there so okay um put cd before ls and describe cd in terms
[02:48:15] of pwd and old pwd and include a subsection that explains dot and dot dot as well as dash
[02:48:24] and tilde for home when cd is used with no arguments to take you back home
[02:48:30] so that should cover it for those two and then we're going to do ls
[02:48:37] and all of this is going to be captured in the cheat sheet which you can go through and read if
[02:48:42] you want. Or you should be creating your own cheat sheet at this point and using that and
[02:48:48] creating your own documentation. We talked about that at the very beginning. I just want to remind
[02:48:52] you of that so that you can process this stuff yourself and go back and read it and refer to it
[02:49:00] with your agent and stuff like that. When you go to do Capture the Flag or you're going to write
[02:49:05] some code or something. You can do this. And I'm kind of getting ahead of myself here, but
[02:49:14] the nature of all of this comes down to understanding the commands and tools,
[02:49:25] using the commands and tools, and writing your own commands and tools.
[02:49:31] So that's all a part of this where right now we're in sort of the understanding the tools
[02:49:38] and the beginning of using the tools so that you can process the learning that you need to have
[02:49:47] here. Okay. So, so that's that. We're going to do the next. We're going to put that command in
[02:49:57] there and shortly we're going to go through a full review of all the commands that we covered
[02:50:03] so that if somebody wants to jump ahead to the end of the video they can see the full review of each
[02:50:10] one really quickly summarized so that they can maybe jump to that section anytime and that seems
[02:50:20] like we've got the order organized now so if necessary we can make a separate highlight that
[02:50:26] It just has that part in it.
[02:50:30] Now, let's do us.
[02:50:32] Yes, we're going to write ls.
[02:50:33] So what does ls do?
[02:50:36] ls lists the directory here.
[02:50:39] All right, now my ls command has been alias.
[02:50:42] We haven't learned the alias command yet.
[02:50:44] But my ls command has been alias to a command that's
[02:50:49] got lots of different arguments on it.
[02:50:51] And those arguments are to make sure
[02:50:54] that it has color and it looks pretty when it outputs.
[02:50:58] And so you can see everything that's in this directory.
[02:51:02] The only real thing you need to learn right now
[02:51:06] is ls-l, which shows you a long listing,
[02:51:09] which we will talk about later,
[02:51:12] especially when we do the permissions-based commands.
[02:51:15] Let's talk about this.
[02:51:17] It shows you the owner, the group, the permissions.
[02:51:23] shows you when the file was last changed it and over here these numbers have very
[02:51:32] special meaning if the number is a actual file this number is the number of
[02:51:39] hard links to it otherwise it's the number of I think it's a number of things
[02:51:44] inside of the directory this is a special type of following call a symbolic
[02:51:49] link which points to the location someplace else and all of these things
[02:51:56] we'll cover as we cover different commands that do this particularly the
[02:52:01] ln command for creating symbolic links and the make dir command for making
[02:52:07] new directories and you know all the commands for file manipulation this is
[02:52:12] just how to see where you are and sort of move around the system and that's what
[02:52:18] those navigation commands are for in our command table.
[02:52:22] So let's go forward here, because we already
[02:52:28] know that we have ls, we have ls-l, we have ls-al,
[02:52:35] and ls-a, ls-a.
[02:52:40] Sometimes people make these commands--
[02:52:42] you'll find ll or la on the system.
[02:52:44] And usually, they're aliases for those commands
[02:52:47] because they're so common.
[02:52:49] So dash A shows you all the files, including hidden files.
[02:52:52] Did you include a description of dot
[02:53:02] beginning a file that's hidden?
[02:53:04] So a file that's hidden begins with dot doesn't show normally
[02:53:12] unless you put it with dash A, dash L, and ls dash AL.
[02:53:17] Those are the three main uses of the ls command,
[02:53:20] and you don't really need to use any of those besides that.
[02:53:23] So yeah.
[02:53:29] So the use of .hidden files is pretty common.
[02:53:32] Those are files that are not meant to be saved or listed.
[02:53:36] And that's pretty much it.
[02:53:39] That's all the things for ls.
[02:53:40] So let's actually do a quick review.
[02:53:44] Why am I using Cloud versus ChatGPT?
[02:53:46] Well, that's a conversation for another day.
[02:53:49] Not quite.
[02:53:50] We're finishing up a video right now,
[02:53:51] but I'm happy to answer that in a different time.
[02:53:56] So let's do our summary.
[02:54:00] And let's go ahead and merge that.
[02:54:04] Yes.
[02:54:05] Yeah.
[02:54:09] So the Linux command cheat sheet, the 13 commands
[02:54:14] we did today, as well as lots of other stuff. The first command that we should have covered,
[02:54:22] but didn't cover until later in the video, was type. Type is a built-in shell command
[02:54:29] that will tell you what type of command it is. And without going into too much detail,
[02:54:39] there's two primary types of commands that you know about now one of them is a shell built-in
[02:54:45] that means it comes with your shell bash being the shell that's the program that's running
[02:54:49] every time you execute a command and hit enter it's the program behind it all that hears your
[02:54:56] command and does what it does what the command is supposed to do whether it has to delegate it or it
[02:55:03] actually does it itself if it's a built-in it's a built-in it's really fast it's built-in it does
[02:55:08] it automatically the shell already knows about it if it's not a built-in then it has to go out
[02:55:14] and find that command and run it which we won't get into today but that's takes slightly longer
[02:55:21] obviously um but it's it's important that you know the distinction primarily if you're trying
[02:55:26] to get help and you don't have an agent um if you are trying to get help about anything any
[02:55:32] command on the system since the beginning of unix man pages have been created manual pages
[02:55:38] and these are usually published with the command on the system and they're very exhaustive and
[02:55:43] they're very dense and they're very hard to read and you almost always want to use an agent to
[02:55:47] interpret that for you uh to help you understand what it's doing um but they are authoritative
[02:55:54] any agent would have been trained based on what's in the man page so you know and i also said that
[02:56:01] man pages are not always on a system these days because they're so old and they take a lot of
[02:56:06] space. So in the age of tiny virtual machines, a lot of times man pages are not even installed.
[02:56:12] So it is important that you know that if for legacy purposes, help is a system that effectively
[02:56:21] shows you the segment of the bash man page that covers the built-in. So help is for built-ins.
[02:56:29] man is for commands like standalone commands and help is for built-ins info is a longer
[02:56:38] form of help and man that the GNU project which is a long story
[02:56:46] uh added to be more exhaustive I never use the info command but sometimes it does give you extra
[02:56:57] info particularly about commands that are uh that come from the new project such as said
[02:57:05] nine times out of ten you're going to get the help you need for man almost never need to use
[02:57:11] the info command but i i needed to list it because these three commands tend to go together
[02:57:15] um and somebody brought up that none of that's needed in the age of agents anymore
[02:57:20] and I don't disagree. But in the event that you get caught out without your agent, then you would
[02:57:28] know where to go to read about how to do something if you couldn't remember. Say you're in the middle
[02:57:33] of a CTF that doesn't allow you to use agents, which there are a few of those, but not many.
[02:57:37] So there you go. More is the old school OG pager that takes the output of a program and allows you
[02:57:49] read it on a single screen rather than scrolling clear off the screen without your ability to scroll
[02:57:54] back modern terminals all normally have a buffer that lets you scroll back using the mouse or
[02:57:59] something but knowing how to use a pager matters when you don't necessarily have that um less is a
[02:58:08] modern version of more and in case in fact on my system less is mapped more is mapped to less as
[02:58:16] an alias because my fingers are used to typing more from being old. So you can just use less
[02:58:23] if you want directly and it'll be fine. There's another pages, of course, that you can use
[02:58:31] them to search through it and all kinds of things. Both more and less allow you to drop out into a
[02:58:37] subshell, which is a huge security flaw that is pointed out in the Over the Wire Bandit exercise.
[02:58:42] one of those exercises has you get a shell by breaking out of more. And I demonstrated that
[02:58:49] in the video today. Cat is simply concatenate files together. And it doesn't care what's in
[02:58:56] the file. It doesn't. Generally, it's used for text files, but it does not care what's in the
[02:59:01] file. You want to paste two files together. You run cat with both of those files and then redirect
[02:59:07] that to another file and you get a new file with both of those files combined. Concatenate. That's
[02:59:11] what it means um there are modern variations on cat there's one called bat which is written in
[02:59:18] rust and it has really pretty syntax highlighting and stuff uh it's and you know it's not really cat
[02:59:27] and then there's also tac which was cat in reverse that nobody uses but exists so those
[02:59:33] are all covered there echo is the first um built-in that we've talked about that actually
[02:59:41] prints something out that you type on the command line after that as arguments and we talked about
[02:59:48] we talked about that was where we started introducing the idea of quotes and strings
[02:59:54] and numbers and variables that hold data and you can use that to echo to put something on the screen
[03:00:02] and and then we drew the contrast with print f which is essentially the same thing with just a
[03:00:10] lot more power and the sort of esoteric quirk of repeating itself for every argument which can be
[03:00:19] used for simplified looping in other words repeating something and can provide some pretty
[03:00:29] interesting usage because using it you can repeat things that you may not normally repeat
[03:00:37] because of echo and printf's complete dependence and use of arguments those things that come after
[03:00:46] the command we talked about xargs which is this very amazing tool for transmitting something from
[03:00:59] being printed out and turning that line that was printed out into an argument on the end of the
[03:01:07] command. Xargs has extreme value when you're building up a pipeline that's rather involved
[03:01:15] and you don't want to take that whole thing and rearrange it somehow so that it becomes
[03:01:22] a variable. You just want to take whatever comes out of this thing and then use that
[03:01:28] as the argument. And so you add a pipe bar and you put Xargs there and then you type
[03:01:35] the name of the command you wish to pass those arguments to, and that becomes an argument on the
[03:01:40] end of that. It's very, very, very useful for pipelines, but it's generally not seen in practice
[03:01:48] a lot, but it's really great for making pipelines. And it's also great for understanding the Unix
[03:01:53] pipelines that your agent will write when you're trying to understand your agent. And I can
[03:02:00] probably demonstrate that but so we then talked about the absolute basic ways to
[03:02:06] get around the command line so you're stuck at the little prompt there and you
[03:02:10] don't know what to do PWD will show you where you are it shows you what
[03:02:13] directory you're in most normally usually it'll be in your home directory
[03:02:17] when you start CD will change into a directory wherever it is and that helps
[03:02:24] you move around and LS will show you what's in the directory the files
[03:02:29] directories, and all of the different types of files that are in there.
[03:02:34] ls-l will also show you other things about the files, their permissions, their
[03:02:40] ownership, and the type of file it is. These are all things that we're going to
[03:02:46] talk about when we talk about other commands, but that is a way to go about
[03:02:52] understanding the basics of your terminal. We haven't talked at all about
[03:02:58] about installing a terminal or using OpenCode,
[03:02:59] even though we use OpenCode and Claude all day today.
[03:03:02] For more specific instruction about how to set that up
[03:03:06] and use it yourself,
[03:03:08] make sure to tune in to the other series that I'm doing,
[03:03:12] Agentic Terminal Velocity, which gets into that.
[03:03:16] So this series of Linux Command Cheat Sheet stuff
[03:03:21] is more about breaking down all of those things
[03:03:24] into little segments that can be called up
[03:03:27] and helping you to do the same thing,
[03:03:29] and literally documenting every single command
[03:03:31] that you would want to use on Linux
[03:03:33] so that you can know where to go,
[03:03:37] and you can understand your agent when it's doing something.
[03:03:40] So that's going to be the end of this particular series
[03:03:43] of commands.
[03:03:45] This list of commands will definitely
[03:03:46] be in the description of this video and all videos.
[03:03:52] And if you prefer, you can go to the Linux command cheat sheet
[03:03:56] directory and use that which is currently linux command cheat sheet dash demo i'm planning on
[03:04:03] renaming this i'm going to just name it linux command cheat sheet and get rid of dash demo at
[03:04:08] the end i'll put a link in the description below and you can go to that anytime you want and if you
[03:04:13] would rather not write your own but i want to strongly recommend to you that you do write your
[03:04:18] own because in the process of writing it or interacting with your ai to write it it will
[03:04:24] stick better in your head so that when you're reading it from your agent or you need to call
[03:04:29] it up and actually type it in, God forbid, you know, you might actually remember some of these
[03:04:34] commands. That's going to be it for me today on this video. See you later.
