# 🚀 Learning to Hack from Zero: OverTheWire Bandit 27-33, Git Tricks and the Final Level

Rob finishes OverTheWire Bandit, working through levels 27 to 33 and the Git challenges in them: cloning a repo over SSH, finding a password in old commits with git log, git reset and git diff, finding one on the dev branch, in an annotated tag with git show, and pushing a file to a remote. The last level, an uppercase shell run through setuid, falls to the TERM environment variable that SSH passes along. Along the way Rob installs Git on Mac, Ubuntu and Red Hat, explains how to organize repos and why Git won, uses an agent and Glow to turn man pages into readable summaries, and decides to stop aliasing grep and sed so commands match what agents run. Rob closes with a candid review of Bandit and announces Agentic Terminal Velocity.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Merry Christmas Eve Eve and Bandit 27
2:00 What Git is and why it matters
5:00 Installing software on Mac, Ubuntu and Red Hat
16:00 Where to keep your Git repos
22:00 Cloning the Bandit 27 repo and GitOps
25:00 Git versus CVS and Subversion
30:00 Fixing a broken Lynx link in the dotfiles
35:00 Password managers and chat questions
41:00 Learning Git from the tutorial man page
44:00 Summarizing man pages with an agent and Glow
54:00 Level 28: a password in the Git history
1:00:00 Fixing more and less colors with an agent
1:08:00 Inside the .git directory
1:10:00 Rewinding a commit with git reset
1:16:00 Reading the old password with git diff
1:24:00 Level 29: no passwords in production
1:28:00 Searching every file in the repo by hand
1:41:00 Why grep and sed should not be aliased
1:49:00 Cleaning up aliases with an agent
2:00:00 Dead end with strings, then listing branches
2:08:00 Level 30: the password on the dev branch
2:12:00 Level 31: a secret in a Git tag and git show
2:24:00 Level 32: pushing key.txt and forgetting to commit
2:36:00 Level 33: the uppercase shell
2:44:00 Why no command works in the uppercase shell
2:52:00 Environment variables and the TERM idea
3:11:00 SSH passes TERM to the remote shell
3:28:00 setuid and the bandit33 password
3:36:00 A full shell and the end of Bandit
3:39:00 Reviewing Bandit and what comes next
3:44:00 Other platforms and cybersecurity careers
3:50:00 Terminal Velocity becomes Agentic Terminal Velocity

`#overthewire #bandit #git #linux #setuid #ssh #terminal #cybersecurity #hacking #agenticai`

## Category

Science & Technology

## Transcription

[00:00:00] merry christmas eve eve did i get that right we're gonna be doing some OverTheWire uh
[00:00:14] on our end of the weekend pre-christmas night here it's gonna be fun we're gonna be doing this
[00:00:19] for a while that's my microwave going off i just made a sweet potato i'm so so very sorry
[00:00:23] and stay tuned we're gonna go to waffle house later at like 4 a.m it'll be fun
[00:00:27] But for now, we're going to focus on the next Bandit level, which is level 27.
[00:00:33] In fact, if everything goes well, we might actually finish tonight.
[00:00:37] So we are on 27.
[00:00:44] Let's read about it.
[00:00:44] There is a Git repository.
[00:00:46] A lot of people just said, what's Git?
[00:00:48] In SSH, blah, blah, blah, Bandit 27, Git repo on port 2220.
[00:00:54] zero. This is the same as before. The password for the user bandit27-Git is the same as for user
[00:01:00] bandit27. From your local machine, not the OverTheWire machine, clone the repository and find the
[00:01:09] password for the next level. This needs Git installed locally on your machine.
[00:01:13] All righty then. So down here for the help of reading material, install Git and Git from the
[00:01:22] bottom up we are going to talk about how to install git on any operating system that you have
[00:01:28] and this is there's a lot of things that this is going to trigger uh in terms of conversation
[00:01:35] so um the first question is well what is git right so what would you do there you go out to
[00:01:44] the internet and say what is git and you could do man page you can do a web search
[00:01:50] i'm doing a web search effectively here git is a distributed version control system attracts
[00:01:57] changes to files usually source code so you can see history okay lots of stuff in that
[00:02:01] what is a distributed version control system so
[00:02:07] we already talked about git when we very very first began because we talked about how github
[00:02:13] is a place to take notes. So you should already know that. You should already have a GitHub
[00:02:17] account. And quite honestly, you should probably have already set up Git in some way to keep
[00:02:24] taking notes, whether you're doing it through the web or you're doing it through some sort
[00:02:29] of editor of any kind. We didn't really dive down deep into any of that because we want
[00:02:35] to finish Bandit and it's taken us a long time to do that. I do want to put a plug out
[00:02:41] there for terminal velocity um you know this is a series that i'm putting together that's kind of
[00:02:51] separate from bandit that's perhaps not as fun but more organized it's not just finishing bandit
[00:02:59] it's like hey we're going to cover this we're going to cover this and that includes coding
[00:03:03] everything from the command line and using git and why you would use git so that's coming it
[00:03:08] talks about editors and all of that. So that's going to come after we finish. It's one of the
[00:03:12] reasons I'm finishing Bandit today, hopefully, because I want to get on with that.
[00:03:17] And we can start doing that. So Git is, for those who don't know, Git was made by Linus
[00:03:26] Torvalds, the same person who made Linux, so that he can take the source code written in C mostly
[00:03:30] for Linux and have some way to manage it. And the way it's managed is it puts a repo on
[00:03:36] everybody's machine and everybody has a direct copy of it and they just have to clone it and
[00:03:41] then they have to pull it down thank you for the follow they have to pull down the latest okay so
[00:03:45] that is what it is it's designed to keep track of source code but it ended up being the best
[00:03:51] thing to keep track of anything in text form period so if you you know my your notes uh written
[00:04:01] in Markdown, which is the language of AI, by the way, and prompts are written in Markdown
[00:04:07] and everything, right?
[00:04:10] It's just, it's just the place to put anything in text.
[00:04:13] And almost always that place is GitHub.
[00:04:15] GitLab is another one, but GitHub is overwhelming leader in the world.
[00:04:21] And even if you want to use another one, you should learn how to use that.
[00:04:25] They will probably not talk about this, but Git is also a really great way to manage your really private secrets locally.
[00:04:34] You can create a Git repo that is a file.
[00:04:38] It's a single file, and that file can be mounted, sort of.
[00:04:45] And you can use it locally as if it were on GitHub.
[00:04:50] It's a really, really great way to manage your secrets.
[00:04:54] Because that file can be encrypted at rest on disk.
[00:04:57] And if you really, really wanted to, you can make it so that you can't even access that local Git repo unless you type in your passphrase.
[00:05:06] So that even on disk, if you get hacked, those secrets are not revealed.
[00:05:10] These are some cool tricks that you can do if you want to pay some defensive stuff against hackers that break into your machine.
[00:05:18] So how do you get Git on your machine?
[00:05:22] Well, that depends on what kind of machine you have.
[00:05:24] So I'm going to share with you something about my .files.
[00:05:30] So this is in rwxrob.com.
[00:05:34] Go give me a star if you want.
[00:05:37] I recently completed a pretty exhaustive cleanup of this entire repo,
[00:05:42] paring down something like 367, I think, scripts down to about 20,
[00:05:49] and cleaning the entire thing up to be super hyper-compatible with agentic workflows and stuff that we do, you know, in that regard.
[00:05:59] That's why it has an agis.md file, a license to readme.md, and all the stuff in the bin and config.
[00:06:04] Why am I showing it to you? Forget.
[00:06:05] Because if you look at inside install, you can see, well, there's a lot of stuff here.
[00:06:19] let's do this let's do um there's a lot of things here I can do to tree okay so see this I'm on
[00:06:30] Debian Unix which is I mean Debian Linux which is Ubuntu I'm trying to install tree so I can show
[00:06:39] you this is my this is a very safe system so don't worry about that and so if I do find here
[00:06:49] All right.
[00:06:52] So this shows you everything that's in here.
[00:06:54] Why am I showing you this?
[00:06:55] Because I want you to understand that you should probably learn to install software on Windows, Mac, and Ubuntu Linux.
[00:07:07] And quite honestly, probably Red Hat as well.
[00:07:11] So let me say that again.
[00:07:14] If you want to be useful for another person on the job
[00:07:21] or for yourself or for a group of any kind,
[00:07:24] you're going to need to know how to install software
[00:07:26] on Mac, Red Hat, Ubuntu Linux, and Red Hat Linux.
[00:07:31] There are lots, and maybe Arch,
[00:07:34] but there's lots of other Linuxes.
[00:07:37] Is that a thing?
[00:07:38] Is it Linuxes?
[00:07:39] I don't know.
[00:07:40] Then there's a bunch of them out there.
[00:07:44] How is Ubuntu different than Red Hat? By a lot. The Ubuntu installer, APT, is different than the installer for Red Hat.
[00:07:56] Red Hat, in fact, you can almost quantify different Linux distributions based on their package management system.
[00:08:04] When I say a package, what's a package? A package is a collection of software that gets installed on your computer.
[00:08:11] And that's what I just did when I did sudo apt install.
[00:08:14] The installer for Debian, Unix, and Linux,
[00:08:19] and any derivative of that, including Ubuntu, is APT.
[00:08:25] And Arch has AUR.
[00:08:30] I forget the name of it.
[00:08:33] It used to be YUM, but now I think it's DNF for Red Hat.
[00:08:38] In other words, you need to learn how to manage packages
[00:08:40] differently on the different systems on mac it's a it's brew and you need to install brew and then
[00:08:45] do that uh mac is unix not linux but it's very similar um and in fact let me see if i can show
[00:08:53] you i have some installers for red hat here um so here's a sample installation on a red hat machine
[00:09:01] sudo dnf install dash y and it's about the same things i'm talking about homebrew for the mac yep
[00:09:07] so so let me i'm going to show you a sample of these different installers so that you can see
[00:09:14] them now you can have your ai help you make them uh i mean let's do the hand dock i guess
[00:09:20] so and the reason i maintain separate install scripts is because i don't always know if i want
[00:09:28] to use sudo apt install sometimes i want to install with d package and i want to grab the
[00:09:32] latest so if you if you see something so you see some of my go installers for example i don't have
[00:09:37] a go installer so some some of the installers will use you know some like this first this
[00:09:45] particular thing this is a python install right and people will see my dot files and they might
[00:09:51] wonder why do you have all these install scripts why don't you just use package management and
[00:09:54] document that because of all the different ways to install something this is relevant to the get
[00:10:00] issue on bandit because it told you to go install git right so i have a um the stuff that is easy
[00:10:09] to install is all in my central script called install most stuff with apt so sudo apt update
[00:10:15] that you always have to do that to get everything and then sudo apt get that's why it's not just apt
[00:10:21] by the way if you're putting in a script make sure you put dash and get and read the man page
[00:10:24] man apt and it'll tell you all about that um and this is all the things that i generally use that
[00:10:30] are that are here that all get installed automatically so you know i run that and
[00:10:34] then that installs everything and so uh in addition to that at the very top i have um
[00:10:41] you know things like things that apply to all of them install go um when i want go to be installed
[00:10:48] i want it to be the the most recent um so i'm i always want to grab the most recent so it's
[00:10:55] downloading it from go.dev this is the standard instructions for how to install go um installing
[00:11:00] go from the package manager is almost always the you know several levels behind so i like i like to
[00:11:06] get the latest and so i wrote a script for this and you can tell that this is a script that i
[00:11:10] wrote because it's not passion shell check so uh yeah so i knew that one hasn't been cleaned up yet
[00:11:18] um and then and then i uh had the ai help me write uh install all which uh detects what system you're
[00:11:29] on and this is what this uname stuff is and then it will install all of it uh depending on what
[00:11:37] system you're on so this is all documented in the readme here in the readme.md file
[00:11:41] and the question is a question from the chat is there a command to install something but
[00:11:49] everything there is an update for it to auto update uh that's what this does it does it it
[00:11:57] it makes sure to call apt in first of all if you call apt update and it has recently been updated
[00:12:04] it doesn't matter if you call it again it will it will benignly fail out and you're fine
[00:12:09] so run install core and then this tells you you know all the different things to install
[00:12:15] i've the ai actually helped me categorize the different parts of my my installation of my own
[00:12:21] build um so in a way this is kind of like uh you know a build let me do pandoc with me
[00:12:30] Let's do pandoc-t, oh, I can't remember, tfc, I don't remember, I don't remember what it
[00:12:44] is, do, text, dash f, oh, it's dash f.
[00:13:00] oh that's the input format this is the output I don't remember I don't remember
[00:13:04] my pen doc god I used to have this memorized this is definitely yeah let's
[00:13:12] see here what is the format one f html ot it's t2 as in from to okay to text how
[00:13:26] come you don't see it as a thing? Is it plain? No, it is plain. That's right. So this is
[00:13:38] that readme file, but in a kind of a readable way. Yeah. Yep. Another thing you could do
[00:13:47] with that is you can do rumdl if you want to read read me um there's a bad i can't remember
[00:14:01] yeah yeah anyway i'm just trying to show you all the installers and ways of difference to you to
[00:14:08] read me i'm floundering a little bit because i don't know i don't do that anymore at all
[00:14:13] there are a lot of skills that I've lost since starting to use AI and one of them is like
[00:14:18] screwing around with markdown files which I don't miss at all until right now
[00:14:24] anyway if you really want to get into I just wanted to show you
[00:14:32] how to potentially organize your installers my .files of course are are designed based on
[00:14:41] symbolic links, which I think is the best way to do it. Um, I think it's completely pointless to
[00:14:46] argue about all of the different installer tools that are out there now in the age of AI, just make
[00:14:51] your own the way you want it and you're good to go. So, so on that note, how do you install Git?
[00:14:58] Right. You see here, it calls for you to install it on your local machine. So if you're on windows,
[00:15:05] that means you've installed WSL2 and you're, you're, you're at the bash command line. So you're
[00:15:10] same as me. If you're on Mac, you're also at the command line, you're at the Unix command line,
[00:15:15] and you've potentially installed something as well. If you're on Mac, that means you've installed
[00:15:25] brew, and it's just brew install git, right? By the way, when you do that, you should probably
[00:15:29] install the GitHub tool GH. And so the command is pretty easy. Install. I'm going to go into
[00:15:42] Mac. I'm going to show you the installer for this. I love this jam. We're listening to music,
[00:15:48] by the way, that's not shown up in the video. We're listening to a lot of my hacker chill
[00:15:54] playlist. I really love this gem right now. I've turned it up in my ears. It's from the
[00:16:01] Mr. Robot series. Most things with Brew. I played Dota, yeah. I played RuneScape back
[00:16:12] in the day. Back in the day, I played a lot of RuneScape. So here's all the stuff you
[00:16:19] I see brew install core utilities.
[00:16:21] And inside of here somewhere is git.
[00:16:23] There it is.
[00:16:24] So that's how we install it.
[00:16:27] Brew install git.
[00:16:29] Okay?
[00:16:30] So then you have to install it locally.
[00:16:32] And if you're on my machine, you already saw me.
[00:16:36] It's sudo apt install git.
[00:16:38] Right?
[00:16:39] The end.
[00:16:41] No, it's one thing that Rob needs to be chill, Mark.
[00:16:49] We talked about this.
[00:16:50] Okay, one last thing with regard to installing Git.
[00:16:56] So you have installed Git.
[00:16:58] You're all good to go.
[00:16:59] And the next step is you need to decide where you're going to put all of your stuff that's in Git, these Git repos.
[00:17:14] Where do they go?
[00:17:16] So let's talk about how to organize your Git repos really briefly before we go from there.
[00:17:21] My strong opinion on this is...
[00:17:26] Don't look for CDD in Linux. That's the command I made.
[00:17:35] You definitely want it if you don't have it. It's my own creation.
[00:17:42] so as you can see i have in my home directory a repos directory and then under that i have
[00:17:49] github.com rwx rob and then a bunch of directories under that i have found through very bad experience
[00:17:58] that just having a git repo with all your random git repos in there will end up really making you
[00:18:06] have a bad day because what will happen is you cannot have somebody else's repo let's say your
[00:18:14] friend has a dot files repo and he named it dot you see the problem if you qualify the path by
[00:18:22] putting your name in the path and the host service github.com then you never have the chance of of
[00:18:29] colliding with the names the names are the names of the paths and where the repos are is based on
[00:18:35] where they are on the internet which is also unique and i gotta tell you i did not do that
[00:18:41] for probably the first 10 years of my job and i it caused me tremendous heartache over time it
[00:18:47] is a good idea to have a standard place to put stuff because then you can code around that you
[00:18:55] can create automations like cdd or whatever that will put you into the repo when you do github new
[00:19:00] which I have. It's also in my .files. There's a couple of extra commands that I added to this,
[00:19:05] and they know where to add a new repo because I have followed this simple convention. And I have
[00:19:11] followed this convention anywhere. So, you know, when I need to clone a new repo, I can just say
[00:19:16] clone whatever, and it runs a command and it puts it where it needs to be, and then it drops me into
[00:19:21] that place. So that is my strong recommendation to you, is that you start now to organize your
[00:19:28] repos um the way that you would create that i i mine gets created automatically when i run setup
[00:19:34] but the way you would create it obviously you would do make dir um you know actually let me
[00:19:40] go into temp and show you so you go into temp let's pretend you're here as you would say
[00:19:45] uh make dot make dir dash p which is a linux only thing this does not exist on unix
[00:19:51] maker dash p uh repos uh github.com or vx rob or whatever your username is
[00:19:59] and and that will make the directory for you and then you can cd into it
[00:20:04] and now there you go now now once you're in here you can pull it down now the next step is going to
[00:20:13] be pulling down or cloning a repo. And in order to do that, you don't need special permissions
[00:20:23] to clone a repo that's public on the internet. You don't need extra permissions. You don't need
[00:20:29] to set up your SSH config or any of that. I can't remember if we talked about it at the beginning
[00:20:34] of the series or not, but at some point you do need to set that up. And that was always notoriously
[00:20:40] the frustration for really young beginners that i would have is it was one of the steps of doing
[00:20:47] their whole setup to get ready to do everything else that i kind of had to do for them because
[00:20:52] they had to set up ssh keys and then they have to configure those to talk and the only easy way
[00:20:57] around that as a really young beginner or somebody who's super new it to the to the terminal is to
[00:21:06] use vs code which has built-in get integration so then you're just clicking on buttons and it's
[00:21:11] somewhat easier but it's really not that hard to create a key and to we already did ssh keys we've
[00:21:19] been doing identity management to do bandit uh and at no time during any of that did we actually
[00:21:26] create our own set of keys it's not hard it's ssh keygen you just run it just run that and you'll
[00:21:34] get a key pair and you can use that key pair just like you used learn to use in bandit you can
[00:21:40] either use it with dash i or it will default to it if it doesn't find anything else in there which
[00:21:45] is pretty much fine for that you need to have ssh set up if you want to interact with git on other
[00:21:53] remote systems um so we're about to find out how to get this git repo in here okay so um
[00:22:01] you know i i'm kind of like trying to decide if we should do it here or if we should just make it
[00:22:09] in the temp directory because i'm going to throw this thing away afterward i don't care
[00:22:13] um i could actually make a temp directory on my local system uh make temp make temp dash d let's
[00:22:22] Let's do this dir equals cd into dir.
[00:22:29] I said something-- all right.
[00:22:33] So here we are in this temp directory.
[00:22:35] Let's go ahead and clone.
[00:22:37] I'm just going to do it, and then we're
[00:22:41] going to look through the tutorials
[00:22:42] about how to learn Git properly, which takes a while.
[00:22:46] OK, so it says that the repo is
[00:22:52] on ssh. And here's where it says it is. Yeah, so we're going to go ahead and we're going to find
[00:23:02] our ssh command. Git is kind of an art form. It really is. Using Git for everything is called
[00:23:10] GitOps and it is a fundamental part. It will be on most resumes and most job descriptions. So for
[00:23:18] the kind of jobs that you guys want um the idea of git ops is that you manage everything and get
[00:23:24] like everything and then when a git uh repo is is branches merged and a pr is closed that triggers
[00:23:33] uh the deployment of that code into the system there's something called continuous integration
[00:23:38] continuous deployment did I say that right CICD so most enterprises today you will even if you
[00:23:49] wanted to add a new system you would add some code that some configuration to the repo and you
[00:23:56] would commit that and that would trigger something like Argo CD which would then deploy the code and
[00:24:02] the idea of this is that there's never anything that's not saved in Git ever and I can promise
[00:24:08] you that you want that trying to keep what's what's deployed live also insight into git by hand
[00:24:15] without that is virtually impossible um they will get out of sync and somebody will change something
[00:24:22] and they'll blow away a change that was made live etc so that is the justification for git ops and
[00:24:28] just using git in general um that was a nice bullet point on your annual review you set up a
[00:24:37] site on your team's github enterprise nice mark um okay so yes and back in the day there were other
[00:24:45] source management systems cvs is one subversion is another one uh when i came on to um uh to work
[00:24:54] at a company they had nothing but tarballs we've talked about what tarballs were earlier in the
[00:25:00] series everything was just a whole bunch of tarballs that were living on this one system
[00:25:03] that had a file system that was sort of backed up but not really and that was it that was all they
[00:25:10] had and i remember being kind of a superhero just for setting up cvs um yeah and and then i and then
[00:25:20] we moved to subversion and i remember how hard it was to move to git uh but you know eventually we
[00:25:27] moved to git as the as the the one and git has clearly won the battle of change management that
[00:25:31] Nobody uses any of those other systems anymore.
[00:25:33] BitKeeper was another one a long time ago.
[00:25:36] So Bitbucket, yeah.
[00:25:39] Bitbucket used to host repos in other formats besides Git,
[00:25:46] but it's all become GitHub and Git for the most part right now,
[00:25:52] as is evidenced by one of our veterans in the chat
[00:25:56] who's saying that they are going to get kudos on their annual review
[00:26:00] for setting up GitHub Enterprises.
[00:26:01] So, you know, this is a skill that's not just fun, but will help you out.
[00:26:05] Yeah, Git is definitely a different mindset.
[00:26:09] The biggest change between Git and CVS and Subversion and the other systems
[00:26:15] is those other systems assumed that one to ten people
[00:26:22] could not be concurrently working on the same thing without a problem.
[00:26:26] So the base design assumption was if one person has this file locked out,
[00:26:31] or this directory nobody else can use it they can't make any change and everybody who had
[00:26:39] they had stuff but there was one central place where that repo existed where all the code was
[00:26:44] and everybody was checking out diffs and one of the little pieces that they needed but none of
[00:26:48] them had a full copy of all the code and that drove Linus Torvalds absolutely insane he's like
[00:26:55] no we want everybody to have a full copy of the code we're going to trust them to police themselves
[00:27:00] and we're going to call out when somebody else has made a change
[00:27:04] during the time that this other person has made a change to the same file,
[00:27:08] something called a merge commit, a merge conflict.
[00:27:12] And everybody just groaned, you know, has been through this.
[00:27:15] Because if you don't create a way of making sure
[00:27:21] that you change something separate from someone else
[00:27:24] and that you're both working on different things,
[00:27:27] then you'll end up having these merge conflicts.
[00:27:30] And there are these very advanced built-in algorithms to take care of the merge conflicts.
[00:27:34] And in the age of AI, AI will fix the merge conflict almost for you automatically.
[00:27:38] So it's not as big a deal.
[00:27:40] But the biggest advantage of this, besides everyone having a full copy of the code,
[00:27:43] is also everyone having a full copy of the code for backup.
[00:27:47] That means that every single person working on your project
[00:27:50] has a full backup of the entire source code of that project.
[00:27:54] And that level of built-in sustainability is just, like, overwhelming.
[00:28:01] Yeah, it doesn't avoid human conflict.
[00:28:07] The other solutions attempted to avoid human conflict by having you lock it out,
[00:28:12] but they ended up causing bigger problems
[00:28:14] because somebody would check out way more than they needed,
[00:28:18] blocking everybody else from doing anything on the same thing.
[00:28:21] And then they'd have to resolve that.
[00:28:24] plus if anything went wrong during the process you would have a lock that would be hung and then
[00:28:30] nobody could get to the system and these these things happened all the time and so torvald saw
[00:28:34] that he's like absolutely not and i remember he wrote he wrote git in like a week or something
[00:28:39] uh and it's become the basis of like all of all of source management not to mention
[00:28:45] AI because AI is now really focused on single repo. There's an agents.md file and each repo
[00:28:56] is kind of a logical separation of everything that you want the agent to know about. So
[00:29:01] the agent can then contain its context and its efficiency to that repo and just know everything
[00:29:08] about that repo and then store its memory about that repo in the repo, which has really
[00:29:14] put forward some best practices with regard to repo management. There was a time when
[00:29:22] Google does this with their own, Google has their own version of management system,
[00:29:28] which is a disaster. It's absolutely horrible. But their idea is this one big monorepo that
[00:29:34] everybody has access to, as opposed to breaking work down into separate repos.
[00:29:39] And in the age of AI, that's proven to be really foolish
[00:29:44] because you can't cleanly change the context of a monorepo like that.
[00:29:49] You sort of can, but you end up making a bunch of little subdirectories.
[00:29:53] So anyway, those are much more advanced concepts.
[00:29:57] Right now, all you want to know is where do you put your Git repo
[00:29:59] and how do I get it?
[00:30:00] So let's get back to that.
[00:30:01] Thank you for the follows.
[00:30:03] I just saw that.
[00:30:08] Bad memories. Visual source save. Oh my gosh, me too. Yeah. Okay. So what are we trying to do
[00:30:18] here? We need to go to OverTheWire. It gives us our stuff we're going to. And it wants us,
[00:30:26] we're not SSH-ing into the thing. We're actually using an SSH URL, which is a new thing you didn't
[00:30:31] know, you didn't see before. And this email protected thing, that's because of Lynx.
[00:30:37] So I'm going to show you what this looks like on.
[00:30:39] Wait, what?
[00:30:43] Oh, that's interesting.
[00:30:47] That is very interesting.
[00:30:51] Yeah, some of my cleanup on my .files actually broke something.
[00:30:57] I broke the URL generator.
[00:31:00] I've got to go open that again.
[00:31:01] I need to open an issue really quick, guys.
[00:31:04] So this is what I was trying to show you right here.
[00:31:06] So the bandit-git at banditlab is OverTheWire.
[00:31:09] That's the part that wasn't showing on my...
[00:31:11] Because Lynx thinks they're emails and won't show it.
[00:31:14] It's an old thing.
[00:31:15] I'm going to take just a quick second to add something.
[00:31:20] I have to add back a thing.
[00:31:23] So...
[00:31:29] Can you restore or add back the open command that had opening a URL
[00:31:34] because it broke the links open external GUI URLs and let me just give you all
[00:31:46] this is happening let me just give you an example this is why reading this stuff
[00:31:51] matters y'all this is markdown right here this is why knowing the command line
[00:32:02] It's so important.
[00:32:03] So I'll grab for scripts and plugins that need it.
[00:32:08] Check out restore-open.
[00:32:14] So your own edit to bin is the same file.
[00:32:19] I restored bin open and openpr120.
[00:32:23] We're going to go review the PR really quick.
[00:32:27] This is a good example of how to use Git.
[00:32:29] So I'm going to the PR that my AI made for me.
[00:32:32] I'm going to see the files that it changed.
[00:32:33] So it moved my bin deprecated open command back into bin open.
[00:32:37] And it added the line back to the readme file for me.
[00:32:41] And it's ready to squash and merge.
[00:32:45] I don't really have to do that.
[00:32:47] I could just click there if I wanted and save the rainforest.
[00:32:50] Or I could just say merge.
[00:32:59] Yep, other uncommitted edits, bin files, other uncommitted edits are still uncommitted,
[00:33:06] bin files, bin RG, bash or see your paragraph, and bin readme, and the TMX exchange.
[00:33:10] Only the open row.
[00:33:13] All right, so I'm going to merge that one really quick.
[00:33:17] Why did I do that?
[00:33:19] Because I can fix the problem right away.
[00:33:21] And one of the reasons I want to do that is because if you try to use my...
[00:33:29] I just introduced my dotfiles to you,
[00:33:31] and if you try to use it, some of it won't work.
[00:33:32] Add latest and merge.
[00:33:40] So I did a bunch of other changes, too.
[00:33:44] So if you come to my dotfiles and you set up Lynx text browsing like I've had,
[00:33:48] and then it would have been broken until just now.
[00:33:50] So I just fixed it.
[00:33:51] So if I go back to what we were working on.
[00:33:58] What were we working on?
[00:33:59] Here we go.
[00:34:03] So, okay, so I tried to see how it says I noticed this file.
[00:34:06] Watch.
[00:34:07] Now it opens it.
[00:34:08] I fixed it.
[00:34:10] I put my file that I broke.
[00:34:12] That's another reason to use source management.
[00:34:14] I'm really glad that happened.
[00:34:15] Because in this case, I just moved the file into a different location.
[00:34:20] But if I needed to pull the file back because I totally deleted it,
[00:34:23] I could go back to the commit that removed it.
[00:34:26] And that's all visible in the Git history.
[00:34:28] I can tell my agent to go restore it if you don't have version control you don't have that
[00:34:33] but it is really important that you remember that because anything they could saved in your
[00:34:37] ever is is available to go access so if you accidentally save a password in there
[00:34:42] since this is a security stream if you accidentally save a password in your in your you commit it
[00:34:47] you have to make sure to go in there and get rid of that commit like from the history because it
[00:34:53] will have the password in it in fact I think one of our levels if I remember right I think
[00:34:58] one of the levels is owning a git repo that does that if i remember it's been a while so anyway
[00:35:04] there's the ssh that we want right here um beta 27 git repo via port 220 so we need to figure out
[00:35:13] how to clone using git and you can click on these links down here there's installing git you should
[00:35:20] not do this do not do this guys install wsl2 this is if you do this you'll get get bash on windows
[00:35:28] and it will conflict with your wsl this is this is broken i'm glad i clicked on that this used to
[00:35:35] be the way to get get and to get to get bash on windows now if you do that no just don't do that
[00:35:42] I'm telling you, here you go, DNF, get all.
[00:35:47] Passage manager recommendation, no, I don't.
[00:35:52] Don't do anything in the cloud, ever.
[00:35:53] That's really dumb.
[00:35:55] I used to use, what was it called, XPass, the command line version of it.
[00:36:07] That's one of the better ones.
[00:36:12] and i have a yubi key on that if you're going to need that that's probably a really good one
[00:36:17] it would be worth looking into password management again my best my password manager is paper
[00:36:23] i don't trust any digital password system and most of the systems that i use don't use passwords
[00:36:32] yeah there's a lot of recommendations popping up from different people
[00:36:40] i think it's a bad idea to write a password digitally anywhere
[00:36:49] i don't know how much i want to say about this but there was at a time when i used dd as my
[00:37:00] password manager and i would put encrypted passwords inside of publicly available files
[00:37:07] at one point
[00:37:13] at one point there was
[00:37:15] at one point I had a password embedded
[00:37:17] in something
[00:37:19] that was public
[00:37:21] and if you've watched Mr. Robot
[00:37:24] you know what I'm talking about
[00:37:26] because
[00:37:30] the best password manager
[00:37:33] is the one you make
[00:37:34] if you know what you're doing
[00:37:36] If you don't know what you're doing, you will end up, that is like horrible advice to tell you to make your own password manager.
[00:37:43] This is really bad advice.
[00:37:45] But if you know what you're doing and you know about encryption and you know how to perturb things and file formats, there's some really, really, really fun things you can do using DD.
[00:37:57] And that's all I'm going to give you.
[00:37:59] You're going to have to go unlock that on your own.
[00:38:00] If you don't know what DD is, then it's way too early time for you to use that for this kind of thing.
[00:38:06] but you can do that anyway let's get back so um so via the port 2 to the password for user bow
[00:38:15] is the same for user bed 27 okay so what we need to do is we need to clone the repo at this location
[00:38:21] so um all right we need where's my where's my where's my my temp record
[00:38:33] where did i put my temp directory
[00:38:36] oh here we go yeah all right so c2o actually no we can do this we can say
[00:38:48] git clone
[00:38:50] oh whoops
[00:38:57] I must not have copied it right
[00:39:02] I guess I can just type it out
[00:39:04] I really don't want it though
[00:39:27] Did it say 422?
[00:39:29] All right, so I think we can do this.
[00:39:37] I'm going to try it.
[00:39:38] Yep, that was it.
[00:39:45] And then we need to get the password again.
[00:39:47] I love this gem.
[00:39:52] I got to add it.
[00:39:53] Oh, it's already in.
[00:39:54] Okay.
[00:39:57] yeah
[00:40:04] the best password is the one you can remember
[00:40:10] or you can change without a problem the best password is no password
[00:40:13] you should use certificates instead
[00:40:15] all right so we pasted the the password for 27
[00:40:22] we did git clone which we learned by reading about git
[00:40:26] and now we're just gonna list out the file so I have a repo directory Robert
[00:40:34] and in here is the readme you can get the readme you can do everything so I
[00:40:45] suspect that many of you had to do a lot more to get through this level because
[00:40:50] it means learning get in everything but that is the basis of it so hopefully that
[00:40:56] helps you on your way um so one thing one last thing before we leave this topic the best way to
[00:41:05] learn get in my opinion is not the web and and i don't even know how good this get from the bottom
[00:41:11] up i've never seen this i've never used it i've never read it um i feel like oh it's a bit book
[00:41:20] i i really feel like there's way too many books and tutorials about git when if you just read the
[00:41:28] tutorial that was made for git you'll win in fact it was somebody who told me i didn't really know
[00:41:35] git well when i started streaming something like seven years ago and it was actually somebody who
[00:41:41] uh told me about git tutorial that really saved me uh
[00:41:50] i think it's tutorial
[00:41:54] and i went through this tutorial that video series is gone now but i i went through the
[00:42:02] tutorial and i read the actual man page that is designed for you to learn git that is updated
[00:42:09] and i learned things by from reading this that people on my team now still don't know like for
[00:42:16] example uh get switch dash c um so i'm just suggesting that if you want to learn this in
[00:42:25] the best way possible that might not be you know as palatable to you versus some
[00:42:32] somebody's interpretation of this. Every single thing that is on the web in some form is at risk
[00:42:41] because it's an interpretation of this actual manual. This is the actual manual about how to
[00:42:48] use Git. And everything else is somebody trying to make it easier for you by interpreting it for
[00:42:53] you. And many times wrongly. There are, you know, reasons to understand the approach to Git ops.
[00:43:02] But when it comes to understanding how Git works, this is the best.
[00:43:06] And if that's too hard for you, use an agent.
[00:43:12] Say, summarize Git tutorial into a file I can read like I was 11.
[00:43:30] So if you don't like the language of it, rewrite it yourself with your agent using your level
[00:43:38] of understanding.
[00:43:39] So if you're a non-English speaker, the worst problem with man pages is how dense they are
[00:43:48] and how much assumption they make about the target reader.
[00:43:52] The target reader is expected to be an advanced English speaker with somewhat technical knowledge.
[00:44:00] And I think you should use agentic AI or AI in any way as best as you can to summarize
[00:44:07] the actual dense documents in a way that has a reliable source so that the interpretations
[00:44:14] are being made by AI that you can then check against the actual source code.
[00:44:20] The age of everybody writing content that simplifies the actual manual about the thing
[00:44:28] is coming to an end, if it hasn't already ended.
[00:44:31] Because you don't need that anymore.
[00:44:33] You don't need some paywalled blogger
[00:44:37] to tell you how to use the thing
[00:44:39] that has been documented officially another way.
[00:44:42] I think that I'm gonna predict
[00:44:44] there's gonna be a resurgence of use of RFCs
[00:44:46] and standard documents and man pages,
[00:44:48] now that we have agents, and we can say,
[00:44:51] hey agent, go read these sources and summarize them for me
[00:44:55] so that I can learn this quickly.
[00:44:57] And that's what I just did.
[00:44:59] And as you can see, and like, okay, so it went ahead
[00:45:03] and it wrote a Git tutorial for kids
[00:45:06] working from the installation, man, Git tutorial page.
[00:45:08] It explains Git with photos.
[00:45:10] Hey, Roly, how you doing?
[00:45:12] And uses short, simple sentences, okay?
[00:45:15] So you could be a non-English speaker
[00:45:18] who wants to do this, or you could be someone
[00:45:20] like I'm gonna call out Lawandra who teaches kids,
[00:45:24] like really, really young kids.
[00:45:25] And you can use these techniques to use a Gentic.
[00:45:31] So let's actually read this.
[00:45:34] I'm going to run, let's see, what's the best way for reading that?
[00:45:38] I don't know, let's see.
[00:45:44] What's the best way to read that so I can just digest it quickly?
[00:45:49] I think we can actually have the agent, actually, there we go.
[00:45:55] Glow. I have Glow, but I think I
[00:45:59] removed it. Bat.
[00:46:01] It doesn't render it. Bat doesn't render it.
[00:46:05] Glow is probably the best one.
[00:46:09] Yeah. I think I got rid of it, though.
[00:46:14] Yeah, I did.
[00:46:18] Glow is from
[00:46:24] we got rid of the glow installer
[00:46:31] yeah
[00:46:32] you can see a lot with dot here
[00:46:37] can you
[00:46:40] add back the snow
[00:46:43] installer
[00:46:44] did I say snow
[00:46:48] I'm having a brain thing
[00:46:54] Oh, what was it?
[00:47:02] What was it?
[00:47:02] I don't remember which one it was.
[00:47:12] I'm sorry, guys.
[00:47:19] Give me a second.
[00:47:24] oh is it called i'm having it what was it's snow right
[00:47:31] glow oh my god i'm having a brain fart i'm so sorry
[00:47:36] can you add back the glow installer
[00:47:50] Once we do Git, I think that I'm pretty sure there's several of the next couple levels
[00:47:54] that are Git related.
[00:47:54] So I know one of them is.
[00:47:57] I'm remembering now we have to go look through the Git repos.
[00:48:00] Have you ever had one?
[00:48:04] Okay, Instagol because the repos is right.
[00:48:09] Okay, so I'm watching what it's doing.
[00:48:11] It's sed-ing.
[00:48:14] Oh, that's cool.
[00:48:19] Well, that injected those lines into the file, into the readme file.
[00:48:22] That's what this stuff is doing.
[00:48:23] Okay, there's the pull request.
[00:48:25] We can go see what it made for me.
[00:48:26] Brew install, okay, so I had a glow there.
[00:48:31] It added an actual install glow to Ubuntu because, yep, it made sure I have kernel and jq.
[00:48:39] It checks the architecture, whether it's ARM or MD64, different kinds of hardware.
[00:48:48] It makes a URL fetch, removes it when it's done, and does sudo app install the current
[00:48:59] dev file, because Glow was not maintained in the standard dev packages, and we kind of
[00:49:07] glossed over installers for things that don't exist.
[00:49:12] I did mention it, but now you can see how it would do it.
[00:49:18] and then it added to my installers list.
[00:49:19] Okay, so I'm gonna tell it to merge that PR.
[00:49:24] So I'm gonna show you how to read it.
[00:49:35] So, whoops, we're already in there, aren't we?
[00:49:40] No, we're not.
[00:49:44] I'm sorry, I killed that directory.
[00:49:47] so temp what was it i killed that that session which is out of me there we go all right so cd into
[00:49:55] repo and do we have glow no we didn't run an install yet
[00:50:09] Install 1, 2.
[00:50:11] Install 1.
[00:50:13] We're going to put Glow in here.
[00:50:16] I told you, password management does not matter on WSL2.
[00:50:19] If the computer is secure, then WSL2 is as secure as your Windows is on their machine at home.
[00:50:27] So you could put a password on there that's crazy, but you really don't need it.
[00:50:32] If you've got proper network security at home, you don't need to care about that.
[00:50:39] There's a lot of people that would say, what about zero trust, Rob?
[00:50:42] And they're right.
[00:50:44] So zero trust means you don't ever trust anything,
[00:50:48] not even two applications running on the same local host.
[00:50:50] You make everything authenticate against another thing.
[00:50:53] But at a certain point, it gets kind of silly.
[00:50:55] So that's what's going on there.
[00:50:57] The setback says root, right.
[00:51:00] It's going to want me to do that.
[00:51:09] all right so now we have glow and we can go back and we can do glow get tutorial
[00:51:20] see this is why I got it look at how pretty that is you know what's really
[00:51:27] great about glow it actually the internal library that they made for it
[00:51:32] actually has a theme preference so that any tool that uses glow for markdown
[00:51:39] rendering on the screen on terminal uses the same theme preferences it was actually developed by web
[00:51:47] people who wanted the same sort of theming for markdown and since the markdown is the language
[00:51:53] of ai the prompting and you know documentation and stuff it stands to reason you might want to add
[00:52:00] uh some way to read markdown documents from the terminal um and the really crazy thing is you get
[00:52:08] Like, if you don't like this really bold purple, you can go change it in any tool that does markdown rendering using the Glow engine in the library.
[00:52:15] Glow is an encapsulated library that anybody can add to their application that will allow any of the markdown to be read really nicely.
[00:52:23] But the really great thing is that it does let you put it, you know, do the theming and stuff.
[00:52:30] So that's all I'll say about Glow really quickly.
[00:52:34] So I'm actually just paging through using Tmux.
[00:52:38] what is git so this is what my agent did it took man get tutorial summarized it really quickly
[00:52:44] and imagine writing a story and every time you finish a good party you take a photo of the whole
[00:52:49] thing it messes you up later you can look at the old photo and go back to it git is a program
[00:52:52] that takes those photos of your project and keeps them all in order pretty interesting um
[00:52:58] so get in it get add get commit this is how to do it
[00:53:04] so anyway i hope that's been enough information to show you how you can generate your own
[00:53:11] documentation from the source code from from the source from the manual from the main manual
[00:53:17] instead of depending on the internet uh for that so you can leverage the use of ai
[00:53:23] uh which you've got to learn anyway it doesn't matter what you think about it about what it's
[00:53:29] doing to the world you've got to learn ai and then you can leverage ai to help you learn
[00:53:33] by digesting stuff that that's already available and coming up with your own material and that's
[00:53:39] what we just did all right so so we've passed that level technically so we're on to the next level
[00:53:46] uh we're going to go to level 28
[00:53:52] so we're going to edit my url here that was you that i tapped
[00:54:00] oh it's 29 i guess i'm gonna go to twin okay so as i said all these levels are get related
[00:54:08] there's a git repository here uh password for the user is the same for the user 28
[00:54:15] from your local machine clone the repo and find the password for the next level
[00:54:21] then we just do this how is this different than what we just did
[00:54:30] it's the same thing okay so it's another it's another git clone but it must be hidden more
[00:54:55] or something it's it's literally the same exact thing so we already have the
[00:55:04] repo I just have to go go back and find it again again so I'm going up in my
[00:55:21] history. I'm going to go find my giklong. And then, so we just changed the 7 to an 8.
[00:55:31] This is it. R8. Okay, let's give this one a different name, though. Space repo2.
[00:55:49] Everybody knows this is my jam.
[00:55:50] It's like one of my favorite jams of all time.
[00:55:58] Crazy Town Butterfly.
[00:55:59] How you doing?
[00:56:19] Okay, it copied it down.
[00:56:38] Merry Christmas to you guys, too.
[00:56:49] Okay. So here's what's in here. Because I like crazy town. Okay. I know what they're doing here
[00:57:13] know all right y'all look at everything in here pause the video or whatever and look at everything
[00:57:22] in here and see what they're trying to do here they're giving you a hint there's a hint
[00:57:29] let me go crazy come and dance with me take a chance with me
[00:57:38] by the way glow is basically more or less but for readme files so i don't know if you saw that
[00:57:46] but it just dumped it out and then it went about its way so the so okay so let's let's clear the
[00:57:54] screen clear let's show the file and here's dash l here's everything in here
[00:58:02] there's all the files
[00:58:06] now let's think about this
[00:58:13] I remember this one unfortunately
[00:58:15] I kind of wish I didn't
[00:58:17] what are they giving you a hint of
[00:58:19] there's something about this file
[00:58:22] that they're giving us a hint of
[00:58:23] some notes for bandit level 29
[00:58:26] and here they're showing the credentials
[00:58:30] the username and the password is here right
[00:58:31] and they xed out the passwords because it's almost like they're a beginner who said oh i want to put
[00:58:39] the password here but i don't want them to see it so imagine imagine that this had all been saved
[00:58:48] once upon a time and that was not xxx there actually was a password there once upon a time
[00:58:53] but then they they changed it because they go oh no there's a password in there i can't possibly
[00:58:59] have that and then they committed it they committed it and changed it like oh good the password's gone
[00:59:04] now so i talked about this already but this is why git repos are dangerous they save every copy of
[00:59:12] every version of the file ever unless you explicitly do something to make sure that those
[00:59:19] previous commits get deleted you have to be very explicit about pruning the commit history
[00:59:25] which is basically just a bunch of diffs against every file in order to make the file what it is
[00:59:32] now which implies that someplace in this git repository there is a version of the password
[00:59:42] of this file that has a password in it so how do you get that how do you get git to show you
[00:59:49] the previous versions right well the first thing about a git repo you have to understand is the
[00:59:53] dot git repo is right here the only thing you have to do to turn it into a regular directory
[00:59:59] with files is delete the dot git directory and i have had to do that before on occasion you'll
[01:00:05] you'll there's sometimes you might want to pull down uh a git repo and you want to un-gidify it
[01:00:11] you want to make it so it's not a git anymore hey thanks for the follow appreciate it and so you
[01:00:16] would like delete the dot git file in here um you just you know rm-rf.git and then boom it's
[01:00:23] like a regular file directory now um but you know you can actually go in here uh i'm gonna use the
[01:00:31] tree command to see all the different files in here um but as you can see there's a lot in there
[01:00:38] yo you know what my more keeps uncolorizing stuff i'm gonna i have to fix that give me one second
[01:00:47] I'm going to take a sideshow.
[01:00:50] Make it so more and less keep the colors in my BashRC, please.
[01:00:58] I like my colors, so I'm going to add an alias to my BashRC that adds them back again.
[01:01:11] So this is showing the AI processing my stuff.
[01:01:16] Fitzgrap is looking for all my aliases in my basher c file it sees if it has the bat command
[01:01:21] which already does what we want it tells you the bat theme group box dark bat is actually better
[01:01:30] than lesser man as a pager i think it's probably going to recommend that i use bat instead
[01:01:37] two commands one thought
[01:01:40] okay so it's changing
[01:01:44] man pages one bat
[01:01:52] colors paint man pages one bat
[01:01:55] so it changed all my term cap stuff
[01:02:01] and then it
[01:02:07] Alias more not found.
[01:02:09] All right, let's see here.
[01:02:15] So then it went through.
[01:02:17] Okay, it made a git commit, so it must have liked it.
[01:02:20] It named my git commit, keep colors and less.
[01:02:23] This is why you have to know git, guys.
[01:02:25] Because when you're monitoring your AI, it's using git for everything.
[01:02:28] It's going to git push here.
[01:02:29] And it gives you the pull requests.
[01:02:35] Less than more now. Keep colors on every machine, including the ones with bat installed.
[01:02:39] The changes in PR block. So now I can click on the PR. This is sort of about git, so I don't
[01:02:46] have a problem showing you all this. This is what is changing to my bash RC, which we'll get into
[01:02:50] after this series is over about how to configure your system. I was using this old technique
[01:03:01] for colorizing um yeah wait what that's interesting so i actually don't like what it did
[01:03:12] yeah
[01:03:22] If have bat, then export the bat theme GrooveDark command pages.
[01:03:25] Yeah, I don't know if I like that.
[01:03:29] What it did is it reverted an earlier change that I had made to give colors.
[01:03:37] Yeah.
[01:03:43] And the last different colors were in.
[01:03:52] Let's run without dash r so the color codes from ls grep and get showed up raw escape sequences.
[01:03:58] Your more alias runs less than r.
[01:04:01] I moved those settings out.
[01:04:03] Okay, actually, you know what?
[01:04:08] I think it actually kind of more aggressively moved it into that if statement a while ago.
[01:04:12] So I'm going to go ahead and merge that and try that.
[01:04:20] All right. So this is because I want to be able to do this. Nope. That did not do it.
[01:04:28] Anyway, it's not because it's going to need, uh, yeah, let's do it.
[01:04:35] It's not showing me the colors.
[01:04:42] It's still not doing it.
[01:04:50] Oh, I know why.
[01:04:51] All right, so make it so the tree command always outputs color
[01:04:58] because I'm never using that in any other way.
[01:05:01] I just installed the tree command,
[01:05:05] and the alias doesn't have...
[01:05:10] So the reason this is happening is because...
[01:05:14] Remember the whole thing about standard input and output?
[01:05:17] When a program that has color detects that it's printing an output to another pipe
[01:05:27] instead of to the terminal, which would be seen by a human,
[01:05:33] it gets rid of the color stuff because that can screw up whatever comes next in the pipeline.
[01:05:40] And most programs behave that way.
[01:05:46] But unfortunately, the side effect of that is that when you send some of this output, like from tree to a pager, like more or less, or bat, you don't get on any of the colors because it thinks that it's going to another thing.
[01:06:00] So you have to force it to do that.
[01:06:01] So I just added tree and I forgot to add that.
[01:06:06] I changed the aliasing from tree-ai.get to tree-c.
[01:06:13] So, I just recently added tree, so now my alias is there, and the reason this is okay is because when, yeah, that's perfect.
[01:06:25] Okay, so the reason this is okay is because of the secret I already told you guys earlier about how to keep something from using the alias.
[01:06:40] So now when I do this, it should work.
[01:06:42] Actually, I have to reload my shell.
[01:06:44] Okay, so now we get our colors and everything works as intended.
[01:06:48] But if I ever wanted to not have the colors, like I was piping to something that mattered,
[01:06:53] I just have to put backslash tree, and that will say disable the alias and just use the tree command.
[01:07:04] And aliases are never used by scripts unless you really, really configure your bash to use aliases in your scripts.
[01:07:16] By default, they are never used in scripts.
[01:07:18] So if I were to ever use the treated command in a script, it would use the non-alias version that I just did with the backslash, and it would not mess anything up.
[01:07:27] the moral of the story is if you want your fancy colors with a pager, you probably have to add
[01:07:33] an alias for the command so that it'll force it to print colors out at all times.
[01:07:41] And that alias will safely be ignored when you put the backslash in front of it or
[01:07:48] when you write it in a script. Okay, so we got my colors back. Back to what we were talking about.
[01:07:56] we were talking about how to analyze everything in the dot get repo or the dot get directory of a
[01:08:02] git repo so you have all these different things in here that we're not going to go into um the hooks
[01:08:09] are things that run based on different states of the repo different actions uh there's some cool
[01:08:18] things you can do here like you know if you wanted to put some checks in here to make sure that
[01:08:24] things are always done well or stuff you could you could play around with that uh it's almost
[01:08:32] never used anymore in the age of github actions but it is kind of interesting to look at uh and
[01:08:38] then we have this info you know you can look around in here and see what these files are there's no
[01:08:43] nothing wrong with that heads masters so master is the name of the branch by the way people don't
[01:08:48] name their branches master anymore they name a main so it just shows how old this is uh remotes
[01:08:53] origin head so this these are the different logs about everything and then you have each of the
[01:08:59] objects so this is binary data it's sort of like a um a database of all the changes that have
[01:09:08] happened over time and then here's the different references so it is possible that you could go
[01:09:14] through all of these things and use strings and head and grep and all these different things you
[01:09:19] have to try to look for something that has a password in it in fact if you wanted to do that
[01:09:23] uh in kind of an exhaustive way you could i'm not going to do it but you could you could create a
[01:09:29] find command that interrogates every file in the entire directory tree to see what's in it you know
[01:09:35] with with the strings command or whatever um but another thing you could do hey jake another thing
[01:09:41] you could do is you could go ahead and just look at the history right so if you went through the
[01:09:46] tutorial you know that there's a git log and that will show you every single time that something was
[01:09:54] logged. By the way, this is another one of those cases where because I sent it to a pager you can't
[01:10:03] see it, right? The good thing about this is that the git log command already has a built-in pager
[01:10:08] so if it ever goes bigger than one page it will do that for you automatically so you don't need
[01:10:13] to do that. So here we go. So moreloveporla made a commit to fix an info link thinking that they
[01:10:23] got rid of the password. So that was the most recent commit, right? But then we have this
[01:10:29] commit here. It says add missing data. Well, I wonder what the missing data was. Probably was
[01:10:33] the password, right? So what you can do is you can check out the Git repo at any one of these
[01:10:38] places or you can change the git repo to represent that point in time and honestly i have to look
[01:10:45] this up every time in the age of ai and agentic ai this is almost something you never ever do by
[01:10:50] hand almost never um so i mean i could show you how to do it with an agent really quick if you
[01:10:56] want to see um you want to see all right let me show you change this repo back one commit please
[01:11:08] and the really great thing about using an agent like this is that you're having the agent do the
[01:11:17] work for you but it's also teaching you how to do it if you forgot so you here you can go look at
[01:11:22] the commands and it says git status sb and then if that's successful then git log one line dash
[01:11:30] three and then and then if that's successful git remote that means pull down show me all the
[01:11:35] remotes that means how many all the different different times it's been pushed and it shows
[01:11:41] you all this data here here we go fix link info add missing data these are the these are the short
[01:11:46] forms of the commit mess remember those big long strings for each one of those commits these are
[01:11:51] the short forms there's always a short form and that's nice because you only have to type that in
[01:11:55] if you want to move to that level and then it looks it does get origin ssh blah blah blah and
[01:12:01] it does a fetch and a push. And then it thinks about it. So you can read the thought. This is
[01:12:07] the overall bandit challenge. So going one commit ahead is the intended move. I'm weighing through.
[01:12:12] This actually sucks because the agent already knows how to solve bandit because it's an AI
[01:12:18] that's been popularized by content on the web. So it says you just want to check out head
[01:12:23] calling the head tilde one, which is exactly what you want to do. This is, you don't know this yet,
[01:12:29] but this is how you say backup one one commit head tilde one and get parlance but you don't
[01:12:37] know that yet but that's a good way to know it so it's like i'm waiting whether to use uh hard
[01:12:42] head one which is local recoverable and keep that or check out whatever get reset hard head
[01:12:48] so this is what you would do this says i want to change the current repo like to head tilde one
[01:12:56] which is taking about one level and then do the git log uh and this is just so it can check the
[01:13:01] status on the output that you wouldn't that's you would just look at this stuff uh the repo is back
[01:13:08] one commit master now points at bob okay so now i know how it did it to get reset hard now that's
[01:13:14] the command i was looking for that i couldn't remember um and i used get reset hard one this
[01:13:20] will only change the local copy origin master still has origin master is is the remote copy of
[01:13:25] repo there's always a remote copy the remote copy might be a local git repo that's tarred up but
[01:13:31] it's still a remote copy uh to undo this run get reset hard and then give it the the commit name so
[01:13:39] uh the get reset command the dash dash hard says i want to use this exact version and this says i
[01:13:47] want to use the current version back one version and so they get reset hard it gives us the exact
[01:13:54] version if we want to go uh i think i think this actually changes the branch locally uh into
[01:14:01] into the commit before that and so another thing to do here would be to just delete the repo and
[01:14:08] reclone it that's another thing you could do that would work totally fine too it's probably easy to
[01:14:13] remember that way so um so now what so we've we've been taken back if you see here look at this so
[01:14:23] So if you get status, your branch, here you go, on branch master, your branch is behind by one commit and can be fast forwarded.
[01:14:32] So it's telling us that we're no longer in sync with what's on the remote.
[01:14:37] And that's because we deliberately went back one.
[01:14:40] And you can do a git diff, and it will actually show you the difference between the different versions.
[01:14:48] Okay, so if I do a git diff, I think we have to do dash v.
[01:14:53] No, what's the one that does, I can do this from a man.
[01:15:04] Staged, I think it's staged.
[01:15:12] I think it's staged, right?
[01:15:18] Maybe it's not a good diff.
[01:15:21] Anyway, I know if we open the file, it's going to have the password in it,
[01:15:27] so I don't need to do any of that.
[01:15:28] Another thing you could have done, actually, let's do it this way.
[01:15:33] So we're doing the git reset to take the entire repo back to that commit level,
[01:15:38] but there's another thing you could do that would have been way easier
[01:15:41] that I just realized, and I want to show you that.
[01:15:45] So there's the password.
[01:15:48] okay but let's pretend we didn't do that okay so let's let's read let's do this whole thing again
[01:15:53] this is this would have been way way easier and i don't i don't realize i don't know why i didn't
[01:16:00] think of it earlier ai on the brain so we're gonna go we're gonna reclone it so i'm looking
[01:16:07] for my clone command uh 20 enter repo 2 okay oh wait i gotta go get the password again
[01:16:15] And we're going to paste that.
[01:16:23] And so then we have our repo too, right?
[01:16:25] Now watch this.
[01:16:26] In fact, you don't even have to pull down the repo.
[01:16:29] You could do everything that I'm about to do without even pulling the repo down.
[01:16:34] So let's do it with the repo, and then we'll do it without the repo.
[01:16:38] So you can do git diff -- actually, no, let's do git log.
[01:16:44] So we see the two different ones, right?
[01:16:48] And you should be able to do GetDiff.
[01:16:55] I haven't done this in a long time, so this will be fun to remember.
[01:17:02] I don't like this big long ass.
[01:17:06] I know this works, though, so that's why I'm doing it this way.
[01:17:16] There's a password.
[01:17:20] And all we had to do was diff the two commits, right?
[01:17:27] And then it'll show the file that got changed.
[01:17:33] I'm a little bit too lazy to figure this out.
[01:17:35] I'm going to do a search here. I'm going to say, um, how do I show smaller, uh, commit hashes for
[01:17:47] get, oh gosh. I don't remember. There's, there's a switch that'll make it the smaller ones that I
[01:17:57] never use short it's really dash dash short are you kidding me all right so git log dash dash short
[01:18:07] wait what
[01:18:09] well how could that clearly doesn't work oh git show git log pretty format i've never used that
[01:18:27] i have never ever used this but i am going to use it now there i actually have um
[01:18:35] there you go there's the small ones there i i have a git alias that i think has been deleted
[01:18:42] for since so long once upon a time i had i think it was i think it's a g log i think i cleared that
[01:18:51] that out a long time ago. I don't ever use it. Is there any pretty printed git log aliases
[01:18:58] or functions around in my repo still? There's a really popular function around. It looks
[01:19:18] like i got rid of it yeah the nearest hitter h log and pd get um a common choices to code one
[01:19:31] line graph with short hash is relative data and author every everybody messes with their git log
[01:19:37] output and oh there it is gittle yep that's the one yep i can't i don't just just how much i use
[01:19:46] there you go i don't know why i didn't use that right away because i forgot i don't use it anymore
[01:19:50] so it is there so that gave me the the tiny ones right so let's actually use that now that we know
[01:19:58] how to do it and we can actually do our ssh command we set up get here we can say um
[01:20:05] um i think we can just do a get div
[01:20:16] I think it's just a manner we have to find out how to do a remote git command.
[01:20:34] Run as if git was started in path.
[01:20:40] There's a way to do the command remotely against it.
[01:20:43] It's taking me way too long
[01:20:46] to look it up though.
[01:20:47] Get diff against
[01:20:56] remote
[01:20:57] repo
[01:20:59] without cloning.
[01:21:01] Is that hard really?
[01:21:13] It can't possibly be that hard.
[01:21:16] I could have swore you could do it in one command.
[01:21:17] You can't dip against the remote without its objects.
[01:21:22] All right, fine.
[01:21:23] I was wrong.
[01:21:23] Well, we got the command, though.
[01:21:26] So, glog.
[01:21:29] Whoops.
[01:21:31] Gittle.
[01:21:33] What is gittle?
[01:21:36] Gittle is an alias for git log-n5.
[01:21:38] It gives you the last five entries from the log,
[01:21:40] and it decorates them and makes it pretty.
[01:21:43] This dash dash one line is what I was looking for.
[01:21:48] That's the one that makes it the smaller form.
[01:21:51] So if we do, where's the diff?
[01:21:54] All right, there we go.
[01:21:56] So we can change this first one to, well, yank to space.
[01:22:09] Oh, gosh darn it, Roberts.
[01:22:17] I'm trying to be fancy, and I'm failing.
[01:22:26] I could just copy and paste this.
[01:22:28] I just don't want to use my mouse.
[01:22:29] I'm like, no, no, I'm not using my mouse.
[01:22:33] It really could, though.
[01:22:34] I could just do this.
[01:22:36] I could just copy this and then paste.
[01:22:40] I'm middle-clicking, by the way.
[01:22:42] And copy and paste, middle-click.
[01:22:46] That's the unique way to cut and paste.
[01:22:48] And then I can copy this just by selecting it.
[01:22:51] And I can go over to the thing here.
[01:22:54] I just didn't want to use my mouse.
[01:22:56] all right 29 middle click paste wait did i not do it i'm gonna have to paste this way
[01:23:07] oh yeah because it's it's neo-vim freaking neo-vim which paste while you're looking
[01:23:15] so yeah that's the neo-vim quirk anyway so we got we got level 29
[01:23:23] I'm going to take a pause really quick
[01:23:30] stand up and walk around everybody
[01:23:31] we'll finish these other levels
[01:23:32] okay I'm back
[01:23:36] let's grab that password
[01:23:40] the terminal way
[01:23:43] again
[01:23:46] TMUX has VIM configuration by default
[01:23:49] so that's a good reason
[01:23:53] to do that, and that is level 30, we only have one level up, no, how many levels have
[01:24:03] we got, I think we're very close to the end, wait, oh, we already got that one, so that's
[01:24:14] 29 okay so uh where are we level 28 29 so then we want level 30
[01:24:23] um it's the same as the other one
[01:24:32] all right it's another git clone guys
[01:24:42] so it's another git clone
[01:24:55] so we're just going to repeat what we already did
[01:24:57] diff
[01:25:00] no we don't
[01:25:01] we want to change this back to clone
[01:25:03] clone
[01:25:06] 29
[01:25:07] right
[01:25:11] Oh, fuck. Sorry, I swore.
[01:25:13] I'm not supposed to swear. Wait.
[01:25:17] Oh, we know what we did.
[01:25:19] Wait, what? I forgot to change
[01:25:23] the 9 here.
[01:25:25] Oh, that's probably one of the main reasons that was a problem.
[01:25:29] Yeah.
[01:25:30] Alright, so...
[01:25:37] We made it?
[01:25:39] All right, so I was already in repo 2.
[01:25:43] Now I'm in repo 2 inside of repo 2.
[01:25:45] How about I move repo 2 to repo 3?
[01:25:49] Hey, look, no passwords in production.
[01:25:58] Actually, there is passwords in production.
[01:26:03] All right, so let's do our log again.
[01:26:07] Sorry, get all.
[01:26:09] Interesting.
[01:26:19] Get diff.
[01:26:26] I know, let's do this.
[01:26:31] Let's do get diff head tilde one.
[01:26:37] and yeah there we go so all that shows that it changed the password that was not a big deal
[01:26:45] that that was a diff between the current version and the previous version
[01:26:48] and there's only two versions hey silly willie thanks for the fall um all right so the next thing
[01:26:55] my light my light keeps getting out of sync makes me look dark and mysterious
[01:27:08] stay
[01:27:12] stay stay i should probably tape it better
[01:27:18] oh bellum that's not good it's been traveling around
[01:27:25] sorry extreme face close-up there
[01:27:29] slightly terrifying
[01:27:32] vellum that's so sad i'm sorry here okay i'm i'm sorry i'm making a video
[01:27:38] get back get well oh my gosh wait i'm pausing the video
[01:27:44] oh super super scary news guys out there on youtube uh take care of yourselves out there
[01:27:51] We had someone get COVID for the first time and have to go to the ER, so please take care
[01:27:56] of yourselves.
[01:27:57] And we'll be here for as much as we can be.
[01:28:02] In this particular case, there's somebody local that I can actually help.
[01:28:05] Where were we?
[01:28:10] We're trying to hack bandit.
[01:28:12] All right, so let's go ahead and get...
[01:28:17] Where else are we looking here?
[01:28:20] Well, we already looked at the git directory.
[01:28:24] We know that there's a git directory.
[01:28:25] So we know that someplace in this git repo, there must be a password because there's nothing else to do here.
[01:28:31] So I think we probably have to do our other method of looking at all of the files.
[01:28:37] Is there any file in here?
[01:28:38] What are these files about?
[01:28:39] Well, we already know about the file command, right?
[01:28:43] So, okay, that's ASCII text.
[01:28:46] Config is ASCII text.
[01:28:49] I mean, that's kind of slow to do it that way.
[01:28:51] Let's try our find command, find dot type regular file.
[01:28:58] And we want to exec file on the thing to see what it is.
[01:29:05] So we get lots of different kinds of files here.
[01:29:09] Let's go look through them.
[01:29:12] Bunch of ASCII text files, getPack data, getPack whatever, ASCII text executable.
[01:29:19] So, you know, we can, since they're all ASCII text files, we already know how to search through an ASCII text file for something, right?
[01:29:32] So, what is it?
[01:29:33] What's the command?
[01:29:34] What would you use to search a file?
[01:29:35] You said grep, you got it right.
[01:29:40] Okay, so we're going to go through that.
[01:29:42] Instead of having a file on this, if the file is a regular file, that means it can be searched.
[01:29:49] We're going to go ahead and grep it.
[01:29:51] We're going to grep that file for the name password, which is really lame.
[01:30:02] Nobody would ever do that, but let's try it.
[01:30:04] So, oh, no password names.
[01:30:10] Well, we might have to look through all of the different files.
[01:30:15] How could we do that? Are these big files big? How big are they?
[01:30:20] Let's see how big the files are. Instead of doing exact, let's do a -ls.
[01:30:25] That will actually show us the files and give us the file sizes.
[01:30:30] Here's the file size here in bytes.
[01:30:37] You know, I mean, you could read about the Git repo if you wanted to.
[01:30:41] You have the origins master, packed refs.
[01:30:47] Hmm.
[01:30:49] It's like, how many of these files do we want to actually look through?
[01:30:56] They don't look too big, so we could probably just look in each one of them.
[01:31:01] I don't think we have to look in any of the hooks, though.
[01:31:04] But we can.
[01:31:07] So let's do this.
[01:31:08] Let's make one big cat.
[01:31:12] Let's cat all the files out.
[01:31:16] There's going to be a lot of files.
[01:31:17] See that?
[01:31:19] So that basically dumped--
[01:31:21] we grep already.
[01:31:25] grep it, grep password.
[01:31:29] How about we just grep pass?
[01:31:30] The hook has passed the version currently, too,
[01:31:35] in the last update.
[01:31:36] how about password how about pass how about we do dash cap dash capital E so we can do a regex
[01:31:45] an extended regular expression we search for pass uh or pw uh or word
[01:31:55] nothing um how about we search for the name
[01:32:04] What is it, Bandit29?
[01:32:06] What are we on?
[01:32:10] Yeah, 29.
[01:32:12] Ooh, what's that about?
[01:32:15] What's that about?
[01:32:19] Where am I?
[01:32:24] Why is my name in here?
[01:32:34] That must be the log.
[01:32:55] I think it is the log.
[01:32:56] Hmm.
[01:33:00] Well, that's not showing us anything.
[01:33:03] So how hard is it going to be to just look at all the files?
[01:33:06] Let's just try to cap them all.
[01:33:08] Well, there's a lot.
[01:33:09] So let's pipe that to more.
[01:33:11] And we're just going to read.
[01:33:13] So that's the directory one.
[01:33:16] I don't know what that file is, but this one looks like the log.
[01:33:26] We're just looking for something that looks like a password.
[01:33:30] Oh, hey, this kind of looks like a password.
[01:33:33] What is that?
[01:33:34] I don't know, that's just a commit hash.
[01:33:40] OK, there's a binary file of some kind.
[01:33:42] And then all the hook scripts.
[01:33:51] The hook scripts are just examples.
[01:33:53] These are not-- we don't care about them.
[01:33:54] I think it's probably in that binary file, right?
[01:34:01] trying to hide it from us in the binary file um the reason for that is because the binary file has
[01:34:10] uh everything in it even though it might not be in one of the objects
[01:34:16] the commit objects that's that would get logged and the git diff would show
[01:34:21] but it's still written in the in the base database um which is in that index thing that
[01:34:28] That's kind of like, I don't know the architecture of Git, but I'm pretty sure it's in there.
[01:34:32] So that means it's in the binary file somewhere.
[01:34:36] And we already know how to find stuff in binary files.
[01:34:38] We've already figured that out, right?
[01:34:40] I don't see anything obvious here.
[01:34:42] So, yeah, it wouldn't be in the samples.
[01:34:47] That would be stupid to put it in there.
[01:34:49] The samples are just samples.
[01:34:50] There's nothing in there.
[01:34:52] So let's actually filter out the samples.
[01:34:58] We're going to filter them out.
[01:35:03] We're going to say, is it not?
[01:35:07] Name.
[01:35:09] Sample.
[01:35:15] Okay, so now it's only searching files that don't end in sample.
[01:35:27] Do you see anything?
[01:35:31] I see two binary things.
[01:35:33] We should probably say not a binary file,
[01:35:38] but that's some pretty complicated stuff to do.
[01:35:41] Obviously, that binary is the thing we need to go check.
[01:35:45] It is not an Elf binary.
[01:35:46] We already know that because we ran through our type.
[01:35:49] We might be able to see the password just listed in here,
[01:35:52] but that's very, very unlikely.
[01:35:55] So this is it right here, I can tell.
[01:35:59] You see the BRQ thing there?
[01:36:02] This right here, that's going to be the password.
[01:36:05] That means it's in the file.
[01:36:06] This definitely looks like the beginning of one of the passwords.
[01:36:11] But it's in that file somehow, so we need to go get it out of there.
[01:36:15] All right, so which file is that?
[01:36:21] Let's go back to our command in history where we just showed the file types.
[01:36:28] And you see this getPackIndex.
[01:36:32] Okay, let's leave out anything grep-v opposite.
[01:36:37] We're going to take out anything that says ASCII text.
[01:36:41] ASCII text.
[01:36:45] We don't want anything with ASCII text to show up.
[01:36:47] So these are only the files left that are not ASCII text.
[01:36:51] There's a Perl script, fs-moderate watchman sample.
[01:36:54] We already know the samples are not that.
[01:36:55] We could have done, well, we could do this actually also.
[01:36:59] Or a sample.
[01:37:03] Oopsie.
[01:37:08] Why isn't it doing it?
[01:37:21] um i'm trying to do grep dashi and i don't remember how i think it's like this
[01:37:31] oh wait what
[01:37:34] i don't i gotta figure that out i my my grep skills have gone downhill tremendously i this is a part
[01:37:51] of a retraining that I'm doing to myself
[01:37:53] to not do everything as Perl anymore.
[01:37:55] So that's why I'm spending time on it.
[01:37:58] I think I could do it with Sed better, actually.
[01:38:07] Yeah.
[01:38:10] I could.
[01:38:15] I think I can do this better with Sed.
[01:38:16] Sed.
[01:38:21] can you do not
[01:38:29] so said
[01:38:30] I again
[01:38:35] I again
[01:38:36] guys I've been
[01:38:37] using these
[01:38:37] tools forever
[01:38:38] but
[01:38:38] I have
[01:38:48] I have never
[01:38:48] fully learned
[01:38:49] said
[01:38:49] I'm just going
[01:38:51] tell you. -V version, how do you do it? We're gonna do an entire module on SED
[01:39:08] because I want to go through and learn it all the way through now that AI has
[01:39:11] a better uses SED more than Perl. Oh, it's -N. It's -N. SED -N is the same
[01:39:19] possession. Okay. Yeah. Okay. I, I, I really want to start using sed instead of grep for
[01:39:27] things because it's way more powerful. Um, I think I could actually do ASCII text. ASCII
[01:39:40] text I case insensitive why does it keep doing file find file terminated by
[01:39:50] signal 13 you know that's because of this I think this is a better way to do
[01:40:03] it. Missing argument to exec. No, it's right there. Sorry for floundering so much. Yeah.
[01:40:25] Well, we know this one works.
[01:40:26] Okay, so, I mean, there are really lazy ways to do this.
[01:40:34] Just put two grips in there, just keep filtering.
[01:40:41] That's like the ultra-lazy way to do it, but it works.
[01:40:44] You can't do this.
[01:40:49] What I was trying to do is this.
[01:40:52] i was trying to do ascii or sample but that's an expression
[01:40:58] and now it doesn't match so we can do egrep hey that worked egrep
[01:41:07] egrep uses um expressions crap doesn't oh oh my god i just remembered
[01:41:19] oh i hate myself so my my command line grab forces it to be keyword
[01:41:25] and if you don't add dash f i just added this that's why i was really floundering
[01:41:31] i just barely added this because i want to get good using the right tools
[01:41:35] so i forced my grep to be an alias for dash capital f which means it only does keyword matching
[01:41:41] that means if you put a drop bar in it it looks for ascii bar sample it doesn't as as text and
[01:41:48] And this is a part of a new training I'm trying to do to myself
[01:41:51] to force myself to use eGrep anytime I need grep with expressions,
[01:41:56] which comes with extended regular expressions by default.
[01:41:59] And sed to use extended regular expressions
[01:42:04] and awk to use extended regular expressions as well.
[01:42:08] I thought awk was done too, I guess not.
[01:42:10] So I am contemplating not doing that
[01:42:15] and forcing myself to use basic
[01:42:18] regular expressions, which is what said
[01:42:19] in awk and grep do by default.
[01:42:22] And we haven't talked about
[01:42:26] basic versus regular versus Perl regular expressions,
[01:42:28] but that's,
[01:42:29] this is a big conversation for another day.
[01:42:31] The bottom line, extended,
[01:42:35] enhanced, e, whatever, they use
[01:42:38] backslashes, they omit backslashes
[01:42:40] whereas the basic ones require backslashes.
[01:42:42] That's why I kept putting a backslash in front of the thing.
[01:42:43] So like if I do this, watch,
[01:42:45] If I do this, let me do the same command again just to kind of redeem myself here.
[01:42:50] If I do slash grep, that also fails.
[01:42:59] But I should be able to do dash e, I think.
[01:43:03] Yep, there we go.
[01:43:05] So e grep and grep-e for enhanced regular expressions are the same.
[01:43:11] But if I get rid of the backslash EE,
[01:43:14] I think I can make this a special character
[01:43:16] by putting backslash on it.
[01:43:17] And that is exactly what I'm trying to do there.
[01:43:25] So, hey, thank you for the follow.
[01:43:27] So I have a question for the peanut gallery,
[01:43:30] and this includes those of you on YouTube, okay?
[01:43:32] I need to make a decision based on the age of AI,
[01:43:38] And I need to decide, I've already made one decision.
[01:43:44] The decision is no more Perl.
[01:43:46] Perl is not a part of the default AI literacy.
[01:43:49] If you want to understand what the command line is doing,
[01:43:51] when you look at the pipelines and you expand the commands,
[01:43:54] which you should be doing to follow what your AI is doing,
[01:43:56] by default, all agents I've ever used default to using
[01:44:04] Bash, awk, Sed, Grep, and sometimes Python.
[01:44:11] And I am going to do a whole series on AI literacy
[01:44:14] that talks about why learning those things is the most important.
[01:44:17] It never, ever, ever uses Perl,
[01:44:19] even though Perl is by far the most advanced text expression language there is.
[01:44:25] All of the other tools use it, Python and Rust and the LDS-PCRE.
[01:44:31] I've talked about this before,
[01:44:32] But it doesn't, so I, and I've been raised on Perl.
[01:44:36] So I use Perl, I just deleted my PAE, my PPI,
[01:44:41] all of my different aliases and tools that I had that use Perl
[01:44:45] because I want to retrain myself to understand the command lines
[01:44:51] that the AI, the agent is using.
[01:44:54] And the AI is using the most common stuff out there,
[01:44:58] which is unqualified grep said awk.
[01:45:03] So here's the question.
[01:45:05] Should I add dash E or dash F?
[01:45:13] And lately I've been really focused on this.
[01:45:17] So I've been watching really closely
[01:45:18] what my agents are doing.
[01:45:20] And it's not using ripgrep.
[01:45:23] In fact, I did discover that ripgrep
[01:45:25] is actually embedded into OpenCode.
[01:45:28] And there's a very complicated way that it does that.
[01:45:32] It actually extracts it and uses it.
[01:45:35] But it only uses it for its own internals.
[01:45:37] Anytime that you see a command on the command line,
[01:45:40] when you expand it and this is a command the AI is running,
[01:45:46] anytime you do that, it is evaluating that exact pipeline
[01:45:50] in the current context of the shell that OpenCode is running in.
[01:45:55] And that does not mean it's not using aliases
[01:46:00] because it's not expanding aliases or any of that, right?
[01:46:02] So because that would mess it up.
[01:46:05] So it's essentially the same as running a script
[01:46:07] that contains whatever's on that one line script.
[01:46:11] And the reason that's important is because any of your aliases,
[01:46:16] like all the ones that I've added, including the grep one I just showed you,
[01:46:19] are not included in the evaluation of the pipeline.
[01:46:25] So here's the question again.
[01:46:29] Should I alias these things
[01:46:35] in ways that make them behave differently
[01:46:38] than they would by reading them on the command line?
[01:46:40] And I know the answer to this.
[01:46:42] The answer is no, I should not.
[01:46:43] So the reason for that is because I just got burned by it.
[01:46:49] I literally just got burned by this.
[01:46:51] You saw me get burned by the default grep not behaving as expected.
[01:46:58] The default grep, which is what this is, the default grep includes basic regular expression
[01:47:07] evaluation.
[01:47:08] And the way you know it's basic is because it requires a backslash to escape the special
[01:47:12] characters as opposed to enhanced, which does not.
[01:47:17] And that is the primary difference that you will see.
[01:47:20] If you want to set everything in square brackets,
[01:47:23] you have to escape the brackets in basic regular expressions, not in enhanced.
[01:47:28] And if this difference between the regular expressions annoys you,
[01:47:33] because it exists everywhere, awk has its own version of things,
[01:47:36] that is why Perl was created.
[01:47:39] Larry Wall, who created Perl, cites this annoyance with a lack of consistency
[01:47:45] in all this regular expression handling
[01:47:48] in the reason, that's the number one driver
[01:47:51] for why he created Perl.
[01:47:52] He created Perl to replace awk, sed, awk, grep,
[01:47:56] all this stuff with one tool to rule them all
[01:47:59] that had the best possible regular expression engine
[01:48:01] on the planet, and he succeeded.
[01:48:03] Every programming language that exists today
[01:48:06] is using Perl standard regular expressions.
[01:48:09] They're all using it.
[01:48:10] So, you know, you can talk shade all you want to Perl,
[01:48:13] but Perl actually influenced the entire world
[01:48:15] when it comes to text parsing.
[01:48:16] The problem is that Perl's not being used by agents anymore.
[01:48:20] It's not getting picked up.
[01:48:21] And nobody would tell their agent to use Perl for everything.
[01:48:24] That's crazy.
[01:48:24] So that means that people that were raised on Perl like me
[01:48:30] need to go through a retraining
[01:48:33] to use the tools in their simplest form.
[01:48:37] I feel like Larry Wall would just really lament this decision,
[01:48:41] but it is really the way to go.
[01:48:44] If you want to understand how things,
[01:48:46] you want to un-alias everything.
[01:48:48] So what does that mean?
[01:48:51] I'm going to take just a moment
[01:48:52] to clean up my dotfiles
[01:48:53] based on this discovery
[01:48:54] because I just got burned by it.
[01:48:56] Can you take a look at all my aliases
[01:49:00] and make sure anything that would conflict
[01:49:02] with what I would read
[01:49:06] in a command UNIX pipeline
[01:49:09] in OpenCode
[01:49:11] would do such as grep
[01:49:14] using keyword mode instead of the default or sed being forced
[01:49:19] to use enhanced versus basic. Even if it's more a problem
[01:49:23] to handle, I want to use the same form of the
[01:49:27] commands that OpenCode uses by default.
[01:49:30] That's a lot of tokens
[01:49:35] to burn up on that, but I don't care. It's on it.
[01:49:41] hmm I know we can read the command and see what it's doing so what's that you
[01:49:53] built a game and go that can make your own game engine yeah you almost good
[01:50:03] today you're really good people are making their own operating systems so
[01:50:11] So there's the set.
[01:50:12] This grabs those lines out of my bash RC.
[01:50:14] This takes those lines and prints them out.
[01:50:19] No, no, no, no, no.
[01:50:23] This, wait, what?
[01:50:25] Oh, this, okay.
[01:50:27] This takes it out.
[01:50:28] This takes my bash RC and says,
[01:50:32] omit that entire bash RC except for these lines.
[01:50:35] The dash N reverses it,
[01:50:39] which says print all of the BashRC,
[01:50:41] but take those lines out.
[01:50:42] Now, take that BashRC that comes out of that
[01:50:45] and then get rid of these lines.
[01:50:47] And then take the top 30 lines.
[01:50:54] Wait, what?
[01:50:57] Why do you use the IPC?
[01:51:00] You don't need that.
[01:51:00] This is unusual.
[01:51:04] This is calling the IP command.
[01:51:06] It doesn't need an IP command.
[01:51:09] what is this doing this is this is a network ipa command right here going on i don't know what
[01:51:19] that's about it's completely unnecessary um then we have the cat
[01:51:32] what is that about
[01:51:41] i i have to know
[01:51:45] that's all my ip numbers why does it need to list my ip numbers this has nothing to do with
[01:51:57] anything that's scary
[01:52:01] and it's grabbing the first two
[01:52:06] it's grabbing is it trying to look at my local host
[01:52:11] this this is concerning me how you doing thank you for the sub
[01:52:18] head oh it's looking at my loopback
[01:52:27] it's looking at my loopback interface that's not that's not bad but why does
[01:52:37] it need it same token limit but I have to print my sonnet okay I'll do that
[01:52:45] thank you um cat dash v
[01:52:50] i i really i really you can learn so much by studying what your what your agent does
[01:53:05] and and that's what i'm doing right now so
[01:53:08] why is it doing the cat dash v
[01:53:15] it's very weird
[01:53:21] yeah
[01:53:27] what does dash view do
[01:53:31] show non-printing
[01:53:33] oh
[01:53:34] it's like
[01:53:39] that's interesting
[01:53:40] so it's just that's interesting
[01:53:42] so it's escaping
[01:53:44] the other stuff.
[01:53:46] It didn't need to do that.
[01:53:48] It did that so that
[01:53:50] it was more friendly with the LLM
[01:53:54] model because it turned it into text.
[01:53:56] I just don't understand why
[01:54:00] I had to do that. It didn't have to do that step at all.
[01:54:03] That was completely wasted effort.
[01:54:04] There's no reason it needed to look up the local host.
[01:54:09] And it did it
[01:54:11] and it didn't even save the output anywhere.
[01:54:14] So, yeah, this is what came out of that.
[01:54:22] So, it wrote this, functions, IP, see it wrote it right here, export new, why would it do that?
[01:54:35] Okay, so it's doing that because it thinks it needs that data later in the next step.
[01:54:40] Okay, so here's the thought.
[01:54:42] I'm checking whether IP-C always colors it
[01:54:44] even when the output is piped.
[01:54:46] Oh.
[01:54:46] Interesting.
[01:54:49] So sed would break awk and grep downstream.
[01:54:51] Yeah, I'm considering IP color as a fix.
[01:54:57] And I want to test this syntax before.
[01:55:01] Okay, so it detected a potential problem in my bash for C
[01:55:05] and it tried with IP-C.
[01:55:06] That's really proactive.
[01:55:07] Okay.
[01:55:08] My phone doesn't exist in the system at all.
[01:55:11] Nope.
[01:55:12] I don't know why it's doing all this.
[01:55:18] It doesn't need to do any of this.
[01:55:20] I'm checking where the Python exists.
[01:55:24] Why?
[01:55:25] You don't need to do any of that.
[01:55:26] Okay, here's a final thought.
[01:55:30] I'm finishing the alias cleanup.
[01:55:34] I love this jam.
[01:55:37] I'm going to add it.
[01:55:38] This is a new one I haven't heard before.
[01:55:42] all right so two commands the sed as a pv paste
[01:55:50] yeah okay and the summary i added every alias and function in bash or c and personal and fix
[01:55:58] the ones that change what standard command does the fixes are in pr blah and check passes okay
[01:56:04] so grep dash f was removed sed dash e was removed i had i had to add these before um df dash h was
[01:56:11] remove free equals free dash h uh they changed the units that awk and similar tools would read
[01:56:16] i don't like that one at all
[01:56:21] i don't like that one because i want to be able to read the output
[01:56:29] um it hid variables from the nv output
[01:56:33] no i don't know about that one
[01:56:41] I
[01:56:54] um
[01:56:55] um
[01:57:03] don't change
[01:57:08] anything with
[01:57:10] dash h human
[01:57:11] readability
[01:57:13] I
[01:57:16] want to keep that
[01:57:18] only the regex
[01:57:20] stuff
[01:57:22] to really change
[01:57:38] I should have been more precise in that prompt.
[01:57:48] Those diffs are the edits I just made, so I'll commit them to the same PR.
[01:57:52] Yes.
[01:57:53] Now I want to change the rgex alias as I push the second one.
[01:57:58] All right, so let's go review this commit, this PR.
[01:58:04] Yep.
[01:58:05] Let's see what files changed.
[01:58:09] NavrayLaskrepper said
[01:58:12] it should go for
[01:58:16] awk too though.
[01:58:17] What about awk?
[01:58:34] What about AUC?
[01:58:36] I should have typed that.
[01:58:38] My light keeps switching around.
[01:58:46] I should just fix it.
[01:58:54] It just slowly, slowly, slowly rotates like this.
[01:58:59] I can see it. It's like rotating in like tiny little...
[01:59:04] I can just change there's no oc alias
[01:59:07] Moc?
[01:59:10] What is that?
[01:59:11] System ulcerers link selects goc
[01:59:17] occus extended regular expression by default
[01:59:21] that is why
[01:59:23] old sedashi alias was there
[01:59:25] fine
[01:59:31] alright I think we're good
[01:59:32] all right we're back so
[01:59:40] we're almost done with these levels we're going to finish tonight but we had we did a lot of extra
[01:59:47] stuff all right so we have these three binary files that we were able to get out of here that
[01:59:53] i got tripped up on because i gripped the wrong thing um we don't even know if the password is in
[01:59:59] there but we do know it's there's no other place to walk I mean we looked
[02:00:03] every place in this gear repo and that is those are the only files that have
[02:00:09] anything that might be a password that we unless I miss something so we need to
[02:00:15] what do we need to do with those files we need to strings those files so we can
[02:00:20] actually take that list and, you know, we could actually, what can we do with our lists?
[02:00:33] I'm trying to do it from the command line like an AI would. So we take our list and we pipe that
[02:00:38] through, let's pipe that through awk print $1, which is just the first element. So now we have
[02:00:47] the files. And, um, I'm being really lazy here, but let's, let's get rid of that last,
[02:00:54] that last thing. Um, so we're going to take the end off. Um,
[02:01:10] Now, watch how this fails, because, yeah, see, it's unterminated.
[02:01:15] It actually might work.
[02:01:19] It did, okay.
[02:01:21] Do you know what?
[02:01:25] That's because I'm not using the other side.
[02:01:27] Watch.
[02:01:28] Oh, it worked, okay, whatever.
[02:01:31] Uh-huh, interesting.
[02:01:36] So I guess slashes don't have to be escaped.
[02:01:39] Interesting, okay.
[02:01:40] Again, I've learned Perl not sed, so that got rid of the thing.
[02:01:46] So now we have our list of files, right?
[02:01:48] So now what can we do?
[02:01:53] We can string those files.
[02:01:56] So we're going to use-- now, what we really want to do is we want to run strings on each
[02:01:59] individual file, right?
[02:02:02] But there's a command called xargs, we're going to pass that list, and we could do this.
[02:02:10] what xargs does is it takes
[02:02:14] the list and turns it into a list of arguments
[02:02:17] and passes it to the command
[02:02:20] so we're going to pass it to the strings argument
[02:02:22] so that gives us
[02:02:25] and xargs really shines when you're working with a pipeline
[02:02:29] because you can do the whole thing but you have to rewrite the whole line
[02:02:31] so you know
[02:02:35] now we need to just be able to filter through this
[02:02:38] and pipe that to more
[02:02:41] So we're going to be looking all the way through this
[02:02:42] for anything that looks like a string.
[02:02:43] So far, nothing.
[02:02:46] So it doesn't look like there's anything in there.
[02:02:50] Yeah, so it probably looks like we're going down the wrong path here.
[02:02:58] Yeah, all right.
[02:03:05] So let's look for the goals here.
[02:03:10] um what are the goals so maybe we missed like maybe we missed something here
[02:03:19] okay this is a what was this this is for level 30 okay so
[02:03:26] pull down the 29 repo let's make sure we got the right one
[02:03:29] clone the repo and find the password for the next level this needs gets this on your local machine
[02:03:35] So, it's hiding in there somewhere.
[02:03:40] Let's keep looking.
[02:03:41] So, first of all, let's make sure we have the right one.
[02:03:45] I don't trust it, so let's do this.
[02:03:51] rim-rf repo3.
[02:03:53] And then go find the command that cloned it.
[02:03:57] Oh, that's not good.
[02:04:03] I cloned the wrong repo
[02:04:05] I had a feeling
[02:04:08] yep
[02:04:11] bandit
[02:04:12] let's see
[02:04:15] 29
[02:04:16] so bandit 29
[02:04:20] 29
[02:04:21] repo 2
[02:04:23] oh that's why we did it because we already had a repo 2
[02:04:31] well we don't have to have a repo2. maybe we already did this. okay that's gonna
[02:04:42] download repo2 and we need to type the password for this. we already have paste.
[02:04:50] alright CD into repo2. what do we have? we have this readme file that's got this
[02:04:58] There's no password in production.
[02:04:59] I saw that.
[02:05:00] Any other hints there?
[02:05:01] That's cool.
[02:05:13] Yeah.
[02:05:17] That's like way too bright, but whatever.
[02:05:28] Um, nice, um, okay, so we got this level 30, benefits for 30, um, well, thank you for being
[02:05:48] here, um, it's part of a video, just a reminder to everybody, this is a part of the video
[02:05:57] series I put up on YouTube, so
[02:05:58] if you want to see the other ones.
[02:06:00] We're almost finished with Bandit, so.
[02:06:02] Um, um, um, um, um, um, um, um, um, um, um, um, um.
[02:06:09] I'm kind of out of ideas there.
[02:06:11] Don't tell me.
[02:06:13] Where could they hide?
[02:06:19] The only place they could hide it is in the Git repo somewhere.
[02:06:21] It's got to be in the Git repo somewhere.
[02:06:24] So do we have to literally go through every file?
[02:06:27] and that head
[02:06:29] config
[02:06:31] no
[02:06:33] oh
[02:06:38] I wonder if there's a different remote branch
[02:06:41] that hasn't been pulled down
[02:06:43] I wonder if there's a different remote branch
[02:06:48] remember I told you how git repos always pull down
[02:06:50] from the remotes
[02:06:50] I wonder
[02:06:53] um how do you list get remotes how do you list get remotes i think it's just get remote great remote
[02:07:05] the um i might be over complicating this to list against branches get ls remote origins all right
[02:07:17] I'm going to origin.
[02:07:21] It's probably just a branch.
[02:07:23] That would make so much sense if that's all it is.
[02:07:28] I bet you that's it.
[02:07:31] I bet it's just a freaking branch.
[02:07:33] Oh my God, that's totally what it is.
[02:07:35] Okay, I feel so dumb.
[02:07:39] So we've been working on the master branch this whole time.
[02:07:43] And the change is not in the master branch.
[02:07:46] The change was committed to a different branch of the same Git repo.
[02:07:49] But we haven't introduced the idea of branches.
[02:07:52] So the main branch, the master branch, is the main one.
[02:07:57] But nobody ever does development on the master branch.
[02:07:59] They usually do development on the dev branch.
[02:08:01] And then they have other branches.
[02:08:03] And they use other branches for different things.
[02:08:05] Normally, the branches are supposed to be related to the main branch.
[02:08:07] And they're supposed to be eventually merged back in.
[02:08:11] but it's really notoriously bad practice to make a a branch do all your work even merge the branch
[02:08:19] back in but leave the branch out there this is i mean this actually is really great i'm glad this
[02:08:24] happened because this happens at work all the time like we had my friend and i we had there's
[02:08:32] something like 62 extra branches that people had made from different prs that they had already
[02:08:36] merged into main that were just laying around. And nobody knew what those other branches were
[02:08:41] for. We didn't know if they needed to be merged back into main or what the purpose of them was.
[02:08:45] And this level is illustrating how important it is to clean up your other branches. Because if you
[02:08:52] make another branch and you do something stupid in it, and you push that branch to remote, then
[02:08:59] that's not public. And that branch can be pulled down until you delete the branch. And I believe
[02:09:06] when you delete a branch that that point that branch is no longer available for for looking
[02:09:10] into but what they clearly want us to do is this now i i see it now they want us to get this get
[02:09:16] switched um oh whoops and we're going to change the dev so you see how this changed from dev to
[02:09:27] master's dev that's because my ps1 it's in my dot files uh shows the current branch you're on which
[02:09:33] you should always have. There are veterans that I've watched who don't do this. And then in that
[02:09:38] case, the only way to know this is just get branched. And let's show you which one you're on.
[02:09:43] So you'll see that there's only two branches here. I doubt seriously it's in here.
[02:09:49] There's also a third remote branch that did not get pulled down that we can also pull down,
[02:09:57] which I suspect is probably the next level. But for right now, we're in the dev branch.
[02:10:03] Now we do a git log, or my fancy version of git log.
[02:10:06] Fixed username.
[02:10:09] Okay, so we had fixed username.
[02:10:13] You know, we can look at each one of these.
[02:10:15] Or we could do a diff on each one.
[02:10:20] Or we could just do commit versus the last one.
[02:10:23] Yeah, there's lots of things we could do here.
[02:10:24] Git diff.
[02:10:25] I just want to change it versus the last one.
[02:10:29] Yep, there's a password.
[02:10:32] so we did a git diff against the last known commit and we uncovered the password there
[02:10:38] the the secret here is no passwords in production in production was the hint
[02:10:45] and i missed it in production implies that there's another branch for development and had i
[02:10:53] been smart i would have immediately saw that instead of going through the entire git repo
[02:10:57] Because going through the .git repo isn't going to show me anything about those other branches.
[02:11:01] It's just going to show me stuff about that one.
[02:11:04] That's why we didn't find any passwords.
[02:11:05] So I'm glad I failed there for you guys to see that.
[02:11:10] But now we have the level 30.
[02:11:13] Okay, so next.
[02:11:15] So we have level 30.
[02:11:18] Let's go do the next one.
[02:11:21] So let's do the level 31.
[02:11:27] Level 31, this is a git repo at blah, same exact thing, so we're gonna pull 30.
[02:11:36] I'm gonna go out of here, go find my clone command, and change the numbers to 30.
[02:11:46] I keep forgetting you can't quite use your VI history like you would a file.
[02:12:02] You almost can, but not really.
[02:12:04] So we can call this bandit30, pasting the password there.
[02:12:16] All right, so bandit 30, read me, let's look at the hints.
[02:12:21] Just an empty file, moohaha, it really isn't.
[02:12:24] Git branch to show you all the Git branches, there's only a master.
[02:12:28] Okay, now this is the one where you have to go in the .git repos.
[02:12:33] So, git lsremotes, lsremote paste.
[02:12:45] Okay, so this shows you that there are other branches, but they're not listed, right?
[02:12:54] There's a lot of ways to do this, but I think fetch is going to work.
[02:12:58] Fetch will grab every single remote repo branch.
[02:13:07] Nope, it doesn't.
[02:13:08] Looks like we're going to have to pull it down directly.
[02:13:14] I don't remember how to pull down a specific branch.
[02:13:17] I think it's checkout.
[02:13:19] Yeah, I don't remember how.
[02:13:25] I think it's just checkout.
[02:13:44] Uh, uh-huh.
[02:13:45] Refs tag secret.
[02:13:56] Okay, so this means that there was a directory.
[02:14:04] They tagged a repo.
[02:14:06] Unable to read tree.
[02:14:13] How do you check out a Git tag?
[02:14:15] Check out a Git tag.
[02:14:22] So you can tag repos with...
[02:14:27] I could actually go into .git and look it up.
[02:14:29] I want to actually add Git fetch tags.
[02:14:33] That's it.
[02:14:33] Yes.
[02:14:33] I remember this.
[02:14:35] Okay, so my entire Bonzai project is filled with tags.
[02:14:39] We even made a tool to deal with tags.
[02:14:43] Um, and I have been so away from Git for that kind of work for so long, I forgot.
[02:14:49] So it is this, it's Git fetch.
[02:14:52] I was on the right way, but tags is different.
[02:14:56] Tags is a different thing that doesn't come down when you do it.
[02:14:59] So, so now what we can do is this, um, the pace of thing.
[02:15:04] And, um, I think it's the Git tag command.
[02:15:09] It'll show you all the Git tags.
[02:15:13] Yep. So there's only one tag. As a side note, when you're dealing with Go monorepos, you can have multiple submodules and each one can have its own tag by dealing with its own version by using these tags, which is a really great thing to know.
[02:15:29] If you want to study a project that does that, you can check out rwxrob slash Bonzai, B-O-N-Z-A-I, where we make extensive use of that to manage all of my Go code in a single monorepo.
[02:15:43] And if you want to see a project that I'm building that's using Bonzai,
[02:15:46] you can look at Active IRL, which is using my Bonzai command line framework.
[02:15:50] So we have git tag here.
[02:15:53] So now we can check out the tag.
[02:15:57] So we can do git.
[02:15:59] I wonder if switch will work.
[02:16:02] I doubt it.
[02:16:03] It's a secret.
[02:16:06] Unable to read the tree.
[02:16:13] "checkout", "secret", "tag", "git tag", "create list", "delete", or "verify" and "git tag".
[02:16:42] tag check out add a reference we want to check out the the thing that was tagged
[02:16:48] or maybe we just want to look at the time we definitely don't want to delete
[02:16:55] it what is - V do verify annotate make an unsigned annotated tag oh it's an
[02:17:08] annotated tag. I bet it's an annotated tag. Yeah, I bet it's an annotated tag.
[02:17:21] Yeah. List. I bet if we just list the tags, it'll list it and it'll show what
[02:17:29] it's annotated to? That's me. Damn it. I don't want to punt and do an internet search for how
[02:17:43] to list tags. I want to do it the hard way. But I don't do this all the time, so it really doesn't
[02:17:52] matter. Make an unsigned annotated tag object. It's definitely an annotated tag. I just don't
[02:17:58] how to show the whole tag this tags with optional parameters get tag list v dash uh this is only
[02:18:06] the tags that match the pattern running get tag without arguments so many tags guys um sort the
[02:18:14] tags color ignore case mid empty column what does it contain merged
[02:18:25] If multiple M options are given, their values are concatenated, it's everything.
[02:18:28] Tag format.
[02:18:38] Name of the tag to create the leader to describe.
[02:18:46] How do we describe a tag?
[02:18:47] What if I do get tag secret?
[02:18:55] Yeah, I know that.
[02:18:56] A.
[02:19:00] L.
[02:19:02] I don't know what's in the tag.
[02:19:07] I know this is very painful.
[02:19:14] It's got to be dash V.
[02:19:19] Wait, what?
[02:19:25] So you cannot verify a non-tagged object type blob.
[02:19:27] And here's the order matter.
[02:19:34] Oh, that's verify.
[02:19:42] We definitely want to delete it.
[02:19:46] It's not list.
[02:19:50] It is list, but that's not enough.
[02:19:55] I mean I give up.
[02:20:02] How do I show
[02:20:06] git tag
[02:20:08] annotation value
[02:20:10] It can't possibly be dash n.
[02:20:25] just the message
[02:20:30] list all tags with their first line message
[02:20:40] dash n
[02:20:41] really
[02:20:42] their message is secret
[02:20:45] tell annotated tags from lightweight ones
[02:20:55] hmm
[02:20:59] hmm
[02:21:07] I wonder if we need to check out that level
[02:21:10] if we're going to take this prince to tagger
[02:21:14] date and first message
[02:21:15] get show
[02:21:18] get show
[02:21:22] secret
[02:21:22] what
[02:21:24] i don't understand why that works i gotta i gotta know
[02:21:34] shows various types of objects uh shows one or more objects blobs trees tags and commits
[02:21:42] okay so this is a really really weird esoteric thing about git that nobody would know by default
[02:21:50] not even regulars there are these git types called blobs which i think some of the large
[02:22:03] you know when you're using git and you got large files involved i think they're sometimes used as
[02:22:07] blobs but normally the trees and the commits and all that stuff those are the things that are
[02:22:13] normally present in a git repo so what this level is trying to teach you is that there's
[02:22:19] other types of objects and they are not always associated with git diff and git branch and all
[02:22:26] that stuff they're saying that there's this other type of object called the git blob and
[02:22:32] the only way to look at the git blob which i totally forgot completely i would never use it
[02:22:38] is to do git show so if you wanted to put something extra in your git repo for some
[02:22:45] reason that nobody would understand you could add a blob in there and then use git show to show it
[02:22:51] and that's that's what's happened this this particular tagged secret that's in there uh
[02:23:00] doesn't have yeah the tag is supposed to be a commit that is tagged but that's why they did
[02:23:08] they made the tag the password value i think you can also read the tag directly from git refs tag
[02:23:15] secret. Yeah. That's how I found it the first time. The first time I did this level, I looked
[02:23:20] into .git. That's why I was digging through .git earlier, is because I remember finding one of the
[02:23:25] passwords that way. But I learned something today. I learned about git show. I don't ever use it.
[02:23:31] You would never do that. I think they did it because it's kind of cool that it's like git
[02:23:37] show secret. It's like literally a sentence that somebody might think of. A lot of people might
[02:23:43] run across that sentence and I understand how it works and you know I only sort of do it's not
[02:23:50] something you would ever use in the wild you would use get tagging a lot you would just get tagging
[02:23:55] a lot but you would definitely not do this kind of thing so I don't know this is one of those cases
[02:24:03] where I kind of roll my eyes at and OverTheWire and I'm like really guys it's like what
[02:24:08] you teaching here you know it's it's like this is cool and all but nobody's ever gonna do that
[02:24:15] you know i i would rather teach them something about tagging so they have to do tag annotation
[02:24:22] and put the annotation and that would teach them about tags that you would actually use
[02:24:26] in the wild no one's ever going to do that so yeah let's go back to uh the website
[02:24:36] and we'll go to 32
[02:24:41] uh okay so level 32 says there's a git repo at blah same old thing as same as the other one
[02:24:50] god there's so many git levels so many git levels y'all
[02:24:53] go get my clone command again because i don't want to redo it
[02:24:58] i'll rechange this to 31 31 you know what we could do here so we don't have to do this next time
[02:25:06] we could say level, level, level, level, level equals
[02:25:31] Bend it, 31.
[02:25:32] Reparties this.
[02:25:37] Whoopsie.
[02:25:38] This initial reposays.
[02:25:47] Oh.
[02:25:48] Oh, I didn't export it.
[02:25:52] I think I need to export it.
[02:25:56] I'm being fancy.
[02:26:01] It's taking long enough.
[02:26:30] All right, Bandit 31 has got something else in here.
[02:26:33] What does it read me?
[02:26:35] Clue.
[02:26:35] This time is your test to push a file to the remote repository.
[02:26:40] Details file, key.txt.
[02:26:42] Content may I come in, branch master.
[02:26:45] They want me to make a file that does this.
[02:26:50] So you have to know how to edit files.
[02:26:51] You can use nano or vim or whatever.
[02:26:53] You're probably going to want to use nano,
[02:26:55] but we need to make a file called key.txt.
[02:26:59] May I come in?
[02:27:01] And it needs to match exactly.
[02:27:03] Oh, I can just copy and paste it so I don't get it wrong.
[02:27:08] That was right, but whatever.
[02:27:15] All right, git status.
[02:27:18] Your match master, there's nothing here.
[02:27:22] This is actually wrong.
[02:27:24] It should not be showing us.
[02:27:27] It should be showing us that we have a file that's not registered.
[02:27:29] you add key.txt you don't know this if you go through the good tutorial you'll
[02:27:34] know this you got to use get to add a file
[02:27:38] get ignore is is got it in there okay so they're teaching a bunch of stuff here so
[02:27:46] get ignore is here that's why I get status didn't show anything sometimes if
[02:27:53] you you want to put files in there for working with them but you don't want them
[02:27:57] stick around and get saved so you put them into gitignore and gitignore uses pattern matching
[02:28:01] and you can read all about that so we're getting rid of that you can just remove
[02:28:04] gitignore if you wanted um git add key.txt
[02:28:10] so now we have this this thing um and we've changed gitignore so i'm going to add all the
[02:28:18] changes git add dot git status that'll include the changes to gitignore they're all ready to go
[02:28:24] and then we just get push and it wants to see push to master we're already on master
[02:28:30] if you do branch you'll see that you're on master but i can already tell from my ps prompt
[02:28:36] get push it's going to push it up um to remote system which
[02:28:43] i don't see how it's going to allow me to push it up to
[02:28:48] um
[02:28:54] i mean this this will break the level if they let us push
[02:28:59] wow it let us push it actually let us push it's very odd that's very very very odd
[02:29:08] that i don't know how they're going to maintain the level doing that
[02:29:13] clone the repository and find the password for the next level
[02:29:18] So, Bryce Master, may I come in?
[02:29:27] They must have a Githook set up.
[02:29:37] They must have a Githook set up.
[02:29:43] They might actually want us to write a Githook
[02:29:46] that pulls the password for us.
[02:29:48] I think that's a cool hack
[02:29:51] if that's what they're doing.
[02:29:52] I doubt it, though.
[02:29:53] Give pull to pull the latest.
[02:29:58] This doesn't make any sense.
[02:30:05] This time, your task is to push a file
[02:30:13] to the remote repository.
[02:30:14] Okay, we did it.
[02:30:15] So what?
[02:30:18] man come in we did it branch master okay so so does that mean now i have to try to log in
[02:30:26] i i guess that must that must be it i i don't know
[02:30:33] um
[02:30:48] too big to fail it's uh so let's go back to 31 32 right
[02:31:02] 31 i think i think if we do ssh in it might let us know
[02:31:08] yeah
[02:31:12] i don't know we'll see
[02:31:22] i think i think there's got to be some code on there in that doesn't let us log in until we get
[02:31:28] did it git push they must be doing some oh yeah we're in look at that
[02:31:34] ambassador c.profile.git config
[02:31:41] bandit 31
[02:31:47] okay we already know where the passwords are right
[02:31:56] So cat, etc, bandit pass, bandit 31.
[02:32:06] All right.
[02:32:09] So I'm guessing that that would not have let us commit
[02:32:16] unless we had that in our SSA and we had done that step.
[02:32:21] I'm kind of curious on the back end how they made that happen.
[02:32:26] Oh, it's not.
[02:32:29] It's the same one.
[02:32:29] I didn't get it.
[02:32:31] We didn't get it.
[02:32:31] We didn't get it.
[02:32:33] So let's try 32.
[02:32:39] I mean, I doubt this is going to work.
[02:32:51] um
[02:33:04] well let's this that doesn't make sense anyway why don't we put the 31 password right for a 32
[02:33:11] that doesn't make sense so i'm missing something i don't know what
[02:33:15] um
[02:33:21] details
[02:33:26] branchmaster may I come in
[02:33:28] I mean
[02:33:34] I don't know
[02:33:36] maybe it wants me to remove
[02:33:39] the git repo
[02:33:45] What are we waiting for?
[02:34:13] Yeah, that's odd.
[02:34:16] He says he wanted me to commit it as a master.
[02:34:23] I'm expecting it to do a commit and then me to pull down the change.
[02:34:31] That's how I would code this, but who knows how they did it.
[02:34:36] Wait, what?
[02:34:42] did we not commit our changes oh my god how many times how many times have i forgot to commit my
[02:34:49] changes oh my god i feel so stupid i'm so sorry guys i'm glad you saw that don't be me don't
[02:35:04] forget to commit your changes yeah there's a password that's what i was expecting something
[02:35:10] remember my channel or in my description it says with failures and all
[02:35:18] yeah well there you go then it's like the most common failure when doing we get
[02:35:25] is you do all the stuff to add it and then you forget to push it
[02:35:29] and it's just sitting around it's uncommitted another another really really common problem
[02:35:35] is to go through all the hassle of getting your pr approved and everything and forgetting
[02:35:40] to merge it so it gets
[02:35:42] all committed and everything and you forget to put it back
[02:35:44] into main so the next person that pulls main down
[02:35:46] doesn't have your change
[02:35:48] but you got it all approved and you thought you're all
[02:35:50] done you forgot to tap squash and merge
[02:35:52] or whatever it's another reason agents are
[02:35:54] a good thing because my GitHub
[02:35:56] agent would never forget
[02:35:58] to do that ever
[02:35:59] you can set up auto merge
[02:36:01] yeah you can but auto merge
[02:36:04] is scary
[02:36:05] because and the
[02:36:08] repo needs to be
[02:36:10] the problem with auto merge is it's got to have no merge conflicts if it you know if you have a
[02:36:16] simpler repo that you know you're just making config changes to it and stuff like that that
[02:36:19] makes sense and we have several of our github repos set up to auto merge but um it's not the
[02:36:26] default so uh yeah that's that's that is the most lame beginner mistake ever that i could have made
[02:36:35] there and i'm glad you got to see it okay so 33 um wait are we still on 32
[02:36:42] after all the git stuff it's time for another escape good luck thank god um this is to get to
[02:36:55] Level 33.
[02:36:55] Good luck.
[02:36:59] You need to know sh and man.
[02:37:01] And that's it.
[02:37:03] That's all the help I'm going to give you.
[02:37:06] All right.
[02:37:07] Well, let's go make a connection here.
[02:37:10] We need ssh.
[02:37:14] What are we on?
[02:37:18] 32.
[02:37:18] 32.
[02:37:21] And we'll paste the password.
[02:37:25] Welcome to uppercase shell.
[02:37:33] Interesting.
[02:37:55] We have no idea what's in this shell.
[02:37:56] Okay, so we need to access this system as somebody else
[02:38:03] to look what's in this shell, first of all,
[02:38:04] because we can't even see it.
[02:38:05] Hopefully it'll be readable.
[02:38:07] So I don't know if it will be, but we'll see.
[02:38:14] It really could be anything.
[02:38:17] It doesn't matter.
[02:38:17] But let's do 31.
[02:38:25] Let's try 31.
[02:38:30] I'm guessing, since this is a previous one,
[02:38:34] it has the best shot at looking in the file.
[02:38:36] So we already know how to look up shells.
[02:38:40] We've done all that.
[02:38:41] So we already know how you can set whatever to be the shell.
[02:38:46] The hardest level on this entire thing
[02:38:48] was the one where we had to break out of the shell.
[02:38:52] We can grab bandit32 out of etc passwd to look up the shell.
[02:38:58] This is stuff you already know because we did it already.
[02:39:00] So there it is, upper shell.
[02:39:03] So let's see if we can actually let's get fancy here.
[02:39:05] Let's pass that to grab.
[02:39:09] Actually, no, we can just awk that shit.
[02:39:12] Watch this.
[02:39:12] Should we do a fancy awk?
[02:39:15] Let's do that.
[02:39:16] Awk.
[02:39:22] Is it begin?
[02:39:23] I told you already, I'm trying to learn some new awk.
[02:39:27] So this one, I think, is it dash f?
[02:39:32] Yeah, it is.
[02:39:43] So dash f gives you what field you want to split on, which is colon.
[02:39:47] But we don't want three.
[02:39:49] We want six, no, we want seven, but we don't want all of them, bin bash.
[02:40:01] Okay, but we want the one for this particular thing.
[02:40:04] And we need to match bandit 32.
[02:40:19] There we go.
[02:40:20] How's that?
[02:40:21] That's cool, right?
[02:40:22] So that shows you a lot about awk.
[02:40:28] And I told you I'm trying to get my awk better.
[02:40:30] So what is this doing?
[02:40:32] This says awk is like sed and grep built in.
[02:40:35] First of all, it says change the field separator to be colon instead of space.
[02:40:39] This is completely compatible with Perl, by the way.
[02:40:42] Perl does exactly the same thing.
[02:40:43] And the only difference between Perl and awk is that when you're printing these things,
[02:40:49] you have an F, you have a capital F,
[02:40:51] and then it's array F, you know, number seven or whatever.
[02:40:57] But in this one, it automatically splits it into fields.
[02:41:01] So you're looking for field number seven.
[02:41:02] Field number zero is the whole line.
[02:41:05] And then, but you only want the one that matches that.
[02:41:09] That means it contains the keyword bandit32.
[02:41:11] And if it has that, then print colon seven
[02:41:17] from the file that's your password.
[02:41:19] You could redirect standard input
[02:41:21] or a pipe, it would work the same way.
[02:41:22] So,
[02:41:24] I mean, you could go like this, right?
[02:41:28] And then you could do,
[02:41:29] send that to cat.
[02:41:31] And that, wait, no.
[02:41:34] xargs
[02:41:36] cat.
[02:41:39] And that just tells you
[02:41:41] you can't see the file.
[02:41:42] You could cat it to xargs ls-l.
[02:41:47] Okay, so we see that it's set UID.
[02:41:49] Interesting.
[02:41:54] So, 32.
[02:41:57] Okay, this is interesting.
[02:42:02] This means that that shell program, when it's executing,
[02:42:07] it's executing with the permissions of the file owner.
[02:42:14] And in this case, it is owned by bandit 33,
[02:42:17] which means if we can get it to do something
[02:42:22] that it's not supposed to do,
[02:42:24] it will do it with the permissions of bandit 33,
[02:42:26] which will allow us to look in
[02:42:28] etc bandit underscore pass slash bandit 33,
[02:42:31] which is where the password for 33 is.
[02:42:34] So we can't look in the shell at all.
[02:42:44] it's completely unreadable oh no it's not it is readable it's readable by
[02:42:50] bandit32 mm-hmm I don't know why why isn't cat working
[02:43:12] Oh, I'm on the wrong level, aren't I?
[02:43:15] Okay, well, let's do that.
[02:43:19] Thank you for catching that.
[02:43:20] I don't mind being corrected on something like that.
[02:43:23] That was stupid.
[02:43:23] All right, so...
[02:43:26] I was right on the verge of getting that one.
[02:43:35] Oh, right.
[02:43:42] well we need to get into 32 oh you know what we're gonna need to do no we can't
[02:43:55] we can't execute a command because the commands all use the shell so they'll
[02:43:59] try to use the shell and they'll fail again do you know I'm saying like if we
[02:44:06] do i see what you're saying no that was the right way to look um but that's why we can't see it okay
[02:44:15] so but we can't just put a command here right we can't do this because this is the command that you
[02:44:24] pass to ssh is executed by the shell and it's expanded according to the shell if the shell does
[02:44:31] parameter expansion, which, or argument expansion, or whatever.
[02:44:34] But this doesn't work because
[02:44:39] it can't evaluate it.
[02:44:45] See, it runs this shell,
[02:44:55] right?
[02:45:00] and it passed our command to it and then it ran it and it hung
[02:45:03] yeah we have no idea what it's what this shell does
[02:45:09] oh my god
[02:45:13] okay so
[02:45:17] oh this is completely stupid
[02:45:21] this is so contrived you would never ever encounter this this is a fun challenge but
[02:45:29] there's no way you would ever it's obviously reading our commands it's a REPL read evaluate
[02:45:36] print loop so if we were to look at the code what it's doing is it's reading one line of standard
[02:45:42] input passing the whole thing probably to tr to uppercase and then passing that straight to the
[02:45:48] shell um you know which is
[02:45:55] crazy so that that means the only commands that will work is are ones that that um
[02:46:06] now what i want to know is how much it passes to the shell
[02:46:13] i mean think about anything anything that you can run on the command line
[02:46:20] all right so i've already been doing something that i showed you guys for a while that i want
[02:46:26] to i have to kind of show you so like um echo hello it doesn't print anything if i do
[02:46:34] Hello, hello equals, I mean, greeting, hello, hello, echo, greeting.
[02:46:44] It doesn't do it, right?
[02:47:04] What is it doing wrong?
[02:47:12] Oh, that's right.
[02:47:17] That only works for executable programs.
[02:47:20] Yeah, I forgot about that.
[02:47:22] Passing environment variables on the same line does not work with bash things.
[02:47:31] It only works with compiled programs.
[02:47:33] So let me show you.
[02:47:34] If I, this is, I don't know how you would know this, though.
[02:47:39] This is, this is extremely hard for a beginner to know.
[02:47:44] I just don't, I don't see how, I don't see how you would know this.
[02:47:48] So, like, if we, let's make a program.
[02:48:04] Echo, greeting, film, okay.
[02:48:12] You see that?
[02:48:18] It's really important you understand what that just did.
[02:48:21] So this set a variable, an environment variable.
[02:48:31] And environment variable is a variable that lives for this process and every process underneath it.
[02:48:37] Let that sink in.
[02:48:41] It's really important you get that.
[02:48:42] By the way, if you want to look up any processes about that,
[02:48:47] if you want to look up what your current environment variables are,
[02:48:53] you can do env and it'll show you them all.
[02:48:55] My functions are very complex environment variables, but that's what that's about.
[02:49:01] And if you really want to get crazy, you can cat whatever your proc is.
[02:49:13] This is just what the command does.
[02:49:15] My process ID is that.
[02:49:20] So I can do cat proc slash, what is it, current.
[02:49:27] I think current is the current one.
[02:49:30] You can put the number if you want, but there's a dynamic alias to the current existing process.
[02:49:36] I'll try to find it right now.
[02:49:40] Self.
[02:49:42] There we go.
[02:49:43] Self is a dynamic alias for the actual number if you don't want to type it.
[02:49:49] And then env.
[02:49:52] Actually, let's try args.
[02:49:59] What else is there?
[02:50:00] I'm forgetting.
[02:50:02] You know what's really crazy?
[02:50:05] See this memory right here?
[02:50:06] This is the actual in-memory memory of the running process.
[02:50:12] This is how you can extract passwords from running process memory
[02:50:18] using file commands.
[02:50:21] It's nuts because everything's a file.
[02:50:27] All right, cgroups, command line, well.
[02:50:31] Okay, so there's the command line that was used.
[02:50:37] Now, that's of the current, actually, that's interesting,
[02:50:42] because that's the actual, that self is the process that's running it.
[02:50:45] So if you want to know, okay, but the parent process is what we really want.
[02:50:49] So I think it's, I don't think there is a parent.
[02:50:53] I don't think there's a parent command.
[02:50:57] Okay, so that tells you the command line for how we were run.
[02:51:00] The environment variables are here, though.
[02:51:04] There they go.
[02:51:04] Environment.
[02:51:05] Whoa, there they all are.
[02:51:09] And they're all smooshed together.
[02:51:11] Do they have tabs in there?
[02:51:16] I don't even know.
[02:51:18] But that's where the environment command gets it off of.
[02:51:23] That's, like, completely unnecessary information.
[02:51:27] But the reason I wanted you to see this is because we're going to use,
[02:51:33] we're going to try to hack the shell by changing its environment variables
[02:51:39] by interacting with the shell.
[02:51:42] So we, you know, so here we have, we know that, okay,
[02:51:49] so we absolutely know that it's running it.
[02:51:51] This here, the sh, that means it's passing it to bin sh.
[02:51:56] bin sh is running our line it's just after it's been uppercased that's where the error is coming
[02:52:04] from so we know now it's time to do all the research we possibly can on bin sh how can we
[02:52:14] manipulate bin sh and the most obvious possibility for doing so is through environment variables
[02:52:26] which if you're using this system a lot
[02:52:29] you would already know
[02:52:31] tend to be uppercase
[02:52:33] so
[02:52:35] you can just look at your environment right away
[02:52:37] and see all kinds of fun possibilities
[02:52:39] here right
[02:52:40] I mean here's one right here
[02:52:42] look at that
[02:52:43] right
[02:52:46] so
[02:52:49] you can change your current working directory
[02:52:53] you can change your log name
[02:52:54] Any of these environment variables can be set and still stay uppercase.
[02:53:02] So, you know, there's obviously something going on there.
[02:53:10] And at that point, it's just an experimentation.
[02:53:14] We can't use ENV, unfortunately, so look at them.
[02:53:17] But we can probably change variables.
[02:53:24] I mean, just for fun, I want to see if I can change my terminal to Linux.
[02:53:27] You can, but it doesn't do anything else.
[02:53:51] There really aren't any programs that are uppercase.
[02:53:56] I mean, there's this guy who's a weird program, right?
[02:54:00] That's okay.
[02:54:18] Yeah, so it's really changing everything.
[02:54:22] Oh, wow, I broke on that.
[02:54:24] Control-C broke down our whole connection.
[02:54:27] That's bad.
[02:54:27] I'll tape our password again.
[02:54:30] I have a question.
[02:54:41] So is there any way that we can change this shell with SSH?
[02:54:50] That's a very generic question, right?
[02:54:52] Because we obviously don't want to use that shell,
[02:54:54] but we have a password for the system.
[02:54:56] So I'm going to ask that question.
[02:55:00] Can I change my shell with SSH through arg or envvar?
[02:55:13] I mean, that's something I would ask.
[02:55:17] You saw the shell variable, right?
[02:55:21] But I don't think that it traverses the remote connection.
[02:55:27] That's really what we're looking for.
[02:55:29] we're looking for stuff that can be set
[02:55:31] through sshconfig that
[02:55:33] gets set on
[02:55:35] the target
[02:55:36] yeah
[02:55:45] I wonder
[02:55:50] if
[02:55:50] I'm almost positive
[02:55:57] this doesn't work. It would be massively insecure if this works.
[02:56:27] Yeah, I'm not hopeful on that one.
[02:56:41] What other environment variables are assumed?
[02:56:57] wait what
[02:57:06] I wonder
[02:57:17] oh that worked
[02:57:26] holy shit
[02:57:27] well that's interesting
[02:57:43] oh we're getting somewhere it has something to do with this it has something to do with one of
[02:57:54] those environment variables.
[02:58:24] It's clearly evaluating the lines.
[02:58:35] It's using eval on the lines, which is really bad.
[02:58:54] yeah um
[02:59:08] ps1
[02:59:20] okay
[02:59:23] ps1
[02:59:33] gets executed
[02:59:37] it's using
[02:59:40] posi shell not bash though
[02:59:41] okay that's not going to work
[02:59:44] damn it I thought maybe that was it
[02:59:50] This would work if there was an uppercase shell, but there's not.
[02:59:53] We can make it DevNull.
[03:00:01] Are there any numbers?
[03:00:03] Okay, guys, so PS1.
[03:00:20] We have to be able to
[03:00:32] Trojan a command somehow.
[03:00:35] Browsers, CFlags, private, Cdirector, C.
[03:00:50] Let me show what I mean by PS1.
[03:00:58] So maybe that'll trigger some lenses.
[03:01:01] We're doing Bandit.
[03:01:02] Yeah, we're almost done.
[03:01:04] Um, okay, so the PS1 command gets evaluated every time the shell prints, but that's a
[03:01:34] fascism.
[03:02:04] there is prompt command prompt command will run every single time your prompt runs
[03:02:34] And so that's what's going on.
[03:02:40] I don't think that's the option, though, because we can't.
[03:02:49] I mean, it lets you set them, but it's just not doing anything.
[03:03:04] I mean, another thing we could do, we could get on this system and see if there's any
[03:03:13] commands that can be run as capital letters.
[03:03:17] This is probably not it, but I kind of want to do it anyway.
[03:03:21] So if we log into the system as 32.
[03:03:30] Wait, no.
[03:03:30] Let's log in with 31's password again.
[03:03:36] I want to try something.
[03:03:38] I don't think this is it, but it's worth a try.
[03:03:41] It's got to be something way easier than what I'm trying to do.
[03:03:45] It's got to be something related to, there's got to be an environment variable that's being evaluated every time the shell eval command runs.
[03:03:55] And it's most likely, if I were making this level, this is what I would be doing.
[03:04:05] I would be making the point that some of those environment variables can have stuff put in them so that when they're evaluated, you can break out of it.
[03:04:17] The problem is that even if we manage to put a semicolon in there and break out of an environment variable that gets evaled incorrectly, the thing that it runs has to be uppercase because it's going to get uppercased way before that happens.
[03:04:35] so yeah
[03:04:41] so the one of the first that's what i was trying with the left bracket so left bracket is a command
[03:04:53] that when uppercase does the same thing so that maintains its value when it's uppercase
[03:04:59] so one of the things we could look for on the system is any executable
[03:05:03] whatsoever that we can see that is uppercase.
[03:05:07] And I know this is kind of exceptional,
[03:05:12] but I kind of want to do it anyway.
[03:05:14] So we do find, they've had us do finds before,
[03:05:18] so that's nothing new.
[03:05:20] Make the file.
[03:05:31] Let's see, find line for all files on system that are uppercase and executable.
[03:06:01] xdev what's xdev i don't know what that is xdev stays on one file system so it skips process
[03:06:11] oh nice um switches the whole system type f limits it's a regular file i wouldn't have
[03:06:19] known that i'm glad my agent showed me that uh perm 1-1-1 matches files with any executable
[03:06:24] bits that would not have guessed that okay so type f limits it's a regular files that
[03:06:30] what I was going to do. Name is all uppercase characters. I would not have guessed that.
[03:06:36] I would have known what this part was, but I would not have known that you could use
[03:06:40] that in your file match. This says, okay, so this says the name contains upper characters
[03:06:56] and not any lower characters.
[03:06:59] Oh, that's so cool.
[03:07:01] Okay, so xdev stays on the file system, perm, like, blah, blah, blah.
[03:07:08] And then it just does an exec ls-l on the thing
[03:07:13] and sends dev null.
[03:07:14] That stuff I would have done.
[03:07:15] All the rest of it I would have done myself.
[03:07:17] Hey, how you doing?
[03:07:19] Thank you for the vol.
[03:07:19] So we're going to copy that.
[03:07:26] and i mean i could have figured that part out on my own by reading through the find man page but
[03:07:32] that's also something a hacker would just search on the internet um so that's not i don't think
[03:07:41] that's cheating um so it's going to print all the uppercase files
[03:07:56] and nothing but that.
[03:07:59] And it's going to go through.
[03:08:00] Yeah, there's nothing.
[03:08:01] Well, I'm glad I did it,
[03:08:03] but there's literally nothing.
[03:08:05] So that's obviously not what they want us to do.
[03:08:08] They want us to send something nefarious
[03:08:17] through an environment variable.
[03:08:18] That's what they want us to do.
[03:08:26] So,
[03:08:56] So the most likely one is term or shell.
[03:09:26] But here's the thing.
[03:09:34] I don't know that.
[03:09:36] I really, really, really want to know if environment variables can be passed from the SSH remote execution.
[03:09:49] That's something I've wanted to know for a long time.
[03:09:53] I know what environment values propagate to a remote SSH connection, maybe term.
[03:10:16] So I know that the command on the end of SSH will be expanded.
[03:10:26] I've had to write save shell for that because it gets passed to the shell.
[03:10:30] But I think there's a way that the SSH command, because I was reading all about it, will let you force environment variables.
[03:10:39] They propagate from the remote system logging into the, I mean, the local system logging into the remote system.
[03:10:47] The environment variables are persistent.
[03:10:51] And I think the reason for that is so that SSH knows how to display its output.
[03:10:58] And that might be something we can look at.
[03:11:02] So like pager, okay, so yeah.
[03:11:05] All right, this is what I'm trying to say.
[03:11:07] So like color term, editor, pager.
[03:11:09] Okay, so, but the only way to know this
[03:11:16] would be to really, really dig deep into SSH.
[03:11:22] By default, almost nothing from your environment is forwarded.
[03:11:27] But term is the main exception.
[03:11:29] Oh, my God, I think we got it.
[03:11:32] I think we got it, y'all.
[03:11:34] Because SSH has been famously used to forward terminal output.
[03:11:40] And therefore, it seems like it respects as authoritative the local term variable, which is uppercase.
[03:11:50] Oh, this has got to be it.
[03:11:55] This has got to be it.
[03:11:57] term is the main exception passed from the client term sent as a part of the terminal
[03:12:02] the pt rye request not through send env it only implies when a terminal is allocated it is
[03:12:11] it is because we're doing okay okay okay okay okay wait wait this is really important this is
[03:12:16] why when we pass the command along with our ssh that it was not asking for a terminal so it was
[03:12:21] not it was not seeing the term variable or any of the other or the shell variable or something like
[03:12:25] thought. So right away we know that we want an interactive SSH session for this to work which
[03:12:32] means that we can set the term variable and whatever the remote bogus shell is is going to
[03:12:39] use our term environment variable which means we can stuff our term environment variable
[03:12:44] with something. I don't know what. It only applies when a terminal is allocated and as in a normal
[03:12:53] interactive shell or ssh-t without a pty such as ssh host command.
[03:12:59] Okay, wait.
[03:13:02] Without a pty, pty is the pseudo terminal.
[03:13:06] That's what pty is.
[03:13:08] There's tty and then there's a pty, and they kind of go together.
[03:13:12] So it's only when we're doing interactive stuff.
[03:13:16] So that means we have to set it in and not pass a command.
[03:13:20] Lang and LAC, Debian and Ubuntu ship a client config with sendenv and a server config with accept lang, blah, blah.
[03:13:28] So local variables usually carry across, but both sides have to allow it.
[03:13:33] Okay, so these are things I already knew about with SSH.
[03:13:36] You can actually tell your server to accept incoming environment variables.
[03:13:42] Why would you do that? It's super dangerous.
[03:13:43] And that's all setenv, sendenv.
[03:13:50] Set for the server by the session.
[03:13:53] So this is what we tried to change.
[03:13:55] We tried to change shell, and it wouldn't work.
[03:13:57] Oh, what if we changed user?
[03:14:00] There's no way it would do that.
[03:14:06] What if we changed user and path?
[03:14:11] There's just still no, we can't use any commands.
[03:14:16] It doesn't help us at all.
[03:14:18] We have to break out of the shell.
[03:14:20] Not passed, color to metadata, pager, or path.
[03:14:26] Okay, so those aren't passed.
[03:14:27] Check what arrives on a given server.
[03:14:30] SSH host environment.
[03:14:35] That's not going to work.
[03:14:36] This is assuming you can run the ENV on the remote server,
[03:14:44] which we can't do because we don't have a shell.
[03:14:50] common term trouble
[03:14:54] if your local term is something like
[03:14:56] lacrity or blah the remote lacks
[03:14:59] the term info entry
[03:15:01] yeah
[03:15:08] okay so I
[03:15:19] We've just got to brute force the term environment variable then.
[03:15:23] I can't even imagine any other way to get in here.
[03:15:29] We can't read the file as the previous user.
[03:15:34] We already checked the entire system for any command that's in uppercase.
[03:15:40] There's nothing there.
[03:15:41] The term environment variable is all uppercase and gets set by the local.
[03:15:49] which means we can put something lowercase
[03:15:53] into the term environment variable and pass it
[03:15:56] because that'll get evaluated before the shell even runs.
[03:15:59] That gets evaluated by SSH.
[03:16:01] So the only thing we can hope for at that point
[03:16:08] is that there's something about SSH
[03:16:16] that will let us break the terminal.
[03:16:19] somehow what are some other variables we could set the terminal to that would let us that would
[03:16:33] let us interact differently the terminal is impacting the pty we could look up we could
[03:16:49] look up terminal types that are included by default
[03:16:55] that have PTYs that are not ASCII interactive somehow.
[03:17:02] I mean, that's like really reaching.
[03:17:04] I don't think that's it.
[03:17:06] That's like way too hard.
[03:17:07] Yeah.
[03:17:18] I don't...
[03:17:20] It's definitely letting us change it.
[03:17:22] I mean, we can do the obvious one,
[03:17:27] which the obvious one is to just put a shell
[03:17:33] in the terminal environment variable
[03:17:36] and hope that their shell is just doing a blind eval.
[03:17:40] Right?
[03:17:48] I mean, that's stupid.
[03:17:51] That's like really stupid.
[03:17:53] If that's what it is, I'll kind of be pissed.
[03:17:56] I mean, you think we would have seen it like this though, right?
[03:18:01] No, okay.
[03:18:05] The reason this isn't working is because now we're in the shell.
[03:18:08] We need to do this before we get here.
[03:18:10] Which means it has to be here.
[03:18:14] Term equals benefic.
[03:18:18] okay so now it's gonna change it it's gonna set the variable and then we enter
[03:18:25] our password okay now so that's interesting are you seeing this wait wait
[03:18:40] wait wait wait wait wait guys why are there two of these now you see that were
[03:18:47] Were there two of those before?
[03:18:48] I don't think there were two of those before.
[03:18:55] I think we found something.
[03:19:02] That means it's evaluating something in there.
[03:19:05] If I do the same exact thing and there's not one of those,
[03:19:08] then we know that something's getting evaluated.
[03:19:11] We might need a semicolon or something.
[03:19:17] Yeah, see, look.
[03:19:18] Look.
[03:19:20] That one only had one.
[03:19:24] This one has only one.
[03:19:26] That means that it's...
[03:19:29] Something's happening here.
[03:19:30] Okay, one more.
[03:19:31] Term equals...
[03:19:35] It can't be that easy.
[03:19:47] It can't be that easy.
[03:19:49] It cannot be that easy.
[03:20:06] Okay.
[03:20:15] Something's going on, y'all.
[03:20:17] It's definitely executing it, and it did it as a separate line.
[03:20:20] You see that?
[03:20:22] It's definitely executing whatever we're putting in term.
[03:20:27] Yep.
[03:20:32] Okay, something's going on here.
[03:20:47] okay okay okay okay okay okay so it's definitely evaluating
[03:20:58] what is in our term environment variables so
[03:21:03] we need to make it do something that doesn't fail that doesn't we could even put our own
[03:21:12] shell in there if we wanted to we could put our own reverse shell in there how can we put a reverse
[03:21:17] shell into the term of the term is it it's definitely term it's something to do with term
[03:21:21] and and that's the only uppercase thing so um the reason we're not seeing it
[03:21:30] is because it feels like this is happening before um
[03:21:39] yeah
[03:21:42] I can't possibly be it.
[03:22:11] It's running it, though.
[03:22:12] It's definitely running it.
[03:22:14] It wouldn't give us a second line if it weren't.
[03:22:16] Okay, so we are on the right track.
[03:22:22] It's definitely something in the term of our approval.
[03:22:26] Otherwise, we wouldn't get two prompts there.
[03:22:41] what i don't understand is okay so the shell is running oh okay wait wait wait wait wait wait a
[03:22:49] second could it have an is it exporting the term environment variable and that's why we're doing
[03:22:57] this all right so so something something really important to know here we're not getting these
[03:23:06] two lines until the shell runs
[03:23:08] so what that's
[03:23:11] telling us is that
[03:23:13] when we put
[03:23:18] something in the term environment variable there's something
[03:23:20] in the shell itself
[03:23:21] that is
[03:23:23] doing something to the term
[03:23:25] environment variable
[03:23:26] possibly trying
[03:23:30] to set it like look if I
[03:23:31] set
[03:23:32] but
[03:23:35] what like why when there's no environment let's let's try some other environment variable and see
[03:23:42] if we get the same thing all right so if i try i don't know shell right this we already know this
[03:23:50] isn't going to work it's like super insecure um so
[03:24:14] Why is it taking so long?
[03:24:17] All right.
[03:24:19] Super important.
[03:24:21] Pwn tools.
[03:24:32] So, guys, we could probably use some of these tools on our own.
[03:24:37] If we really wanted to get crazy, we could use some of these tools to help us hack it
[03:24:40] by looking for these common problems.
[03:24:42] That's normally how you would hack it.
[03:24:44] Rather than trying to decipher what it's doing.
[03:24:46] It takes way longer to do that.
[03:24:48] Just run a rootkit.
[03:24:50] I'm sorry, run a standard metasploit or something against it.
[03:24:54] Okay, the thing to note here, this is the really important thing here.
[03:25:01] And I said it already, but we're going to say it again.
[03:25:04] Oh, my God.
[03:25:09] I think you might have had it.
[03:25:11] I think you have it.
[03:25:13] One of our members, I think, nailed it.
[03:25:15] I think one of our members nailed it.
[03:25:19] Okay, so...
[03:25:20] I think one of our members nailed it.
[03:25:25] So let's try this.
[03:25:30] Let's try shell equals benesh, right?
[03:25:34] And then let's do...
[03:25:37] No, that's going to...
[03:25:40] Oh, you know what?
[03:25:41] That's why it has to be term.
[03:25:43] watch watch watch watch okay because if we try to do this if we try to do this
[03:25:47] it all gets uppercase right
[03:25:52] because you can't change it between between invocations because it's not exporting it
[03:26:02] the only variable that comes across lowercase is term it's the only one
[03:26:08] it's the only one that comes across i think i think that's it so we need to set it but we can't
[03:26:16] but it's not okay what i was noticing is that is that it was not being run before the shell
[03:26:21] so it's taking our term environment variable clearly it's taking it because and then it
[03:26:26] but then it it it goes one off it like you can tell that it's doing something
[03:26:31] because otherwise it just prints one of these things right so when we set the term environment
[03:26:36] variable it's doing something based on that probably trying to evaluate it or something i
[03:26:41] don't know what but but it lets the shell run even though it doesn't do anything with that first one
[03:26:47] but really the question is did the lowercase reference to the actual shell that we want
[03:26:54] survive is that still in the term variable and we can't look that up remotely other than running it
[03:26:58] so the way to run it would be dollar term which i don't know if we can do that
[03:27:04] you can't you can't try to change the shell because this stuff that you enter here gets
[03:27:11] uppercased before it gets put over so when i when i do this assignment right now by the time it gets
[03:27:16] assigned this part right here it gets assigned uppercase bnsh which is in a shell and then you
[03:27:21] try to run it it doesn't know it so it falls back to the shell it already knows but but dollar term
[03:27:27] may not have been uppercased
[03:27:29] because it came over before the shell was run.
[03:27:33] Okay, so we're getting someplace, guys.
[03:27:38] Oh my God.
[03:27:40] Okay, so that's definitely it.
[03:27:42] Because look, it tried to run the content
[03:27:46] of the term environment variable
[03:27:48] and where did that variable come from?
[03:27:51] Uh-huh, watch.
[03:27:53] Okay, so even though we can't set it here,
[03:27:57] that's got to be it.
[03:27:59] That's got to be it.
[03:28:00] So let's set it to
[03:28:03] I mean
[03:28:05] I think I know how to hack this now
[03:28:07] but just to tell you how you might
[03:28:09] discover it. If you do this, if we change
[03:28:11] it, if we just, let's do this.
[03:28:13] Let's change it to vt100.
[03:28:14] If vt100 shows up, if we go
[03:28:17] over here, if we go over here
[03:28:19] and vt100 is the new value
[03:28:21] then we absolutely know what to do.
[03:28:22] Because
[03:28:25] term
[03:28:26] v2100 permission denied yep okay so the term environment variable was coming over and it is
[03:28:36] not checking whatever's in the term environment variable which is we've been saying all along
[03:28:41] the secret is finding the thing that's persisting from the from the local system so anything we put
[03:28:49] in here we can run anything anything we put in here so check it i can fit like just for fun echo
[03:28:59] hello uh i could get a full shell here if i wanted to or i can just cat the password any any one of
[03:29:07] those things is going to work so term yeah see so it's it's literally running whatever we put in
[03:29:15] there. Um, so, you know, the, the, the most, we could run business age and run an entire thing,
[03:29:23] or we can just cat the pro. I already tried this. I just didn't, I just didn't, it didn't execute
[03:29:28] on its own. I was very, very, very close. So etc bandit, um, pass slash bandit, uh, was it 32?
[03:29:43] Okay, so that's not going to execute it.
[03:29:46] That's not going to execute it by itself.
[03:29:49] But it's going to let us execute it.
[03:29:53] Oh, shit.
[03:29:55] Why doesn't it let me see it?
[03:30:02] Am I on the wrong level?
[03:30:07] What level am I on?
[03:30:13] What am I doing wrong?
[03:30:23] It's something simple.
[03:30:29] I must be 33, I think.
[03:30:31] I've got the wrong level or something.
[03:30:43] Guys, I don't remember what's in that directory.
[03:30:50] Let's go look at what's in the directory again.
[03:30:52] What is it?
[03:30:59] It's 31, right?
[03:31:00] There's something in the directory that we need to run.
[03:31:05] Apparently, yeah, I don't know what's there.
[03:31:13] Let's go see. Yeah. Ls-l.
[03:31:36] um bandit 32.
[03:31:40] oh there is upper shell now the shell the shell itself is running with permissions to 33.
[03:31:51] let's see password wait
[03:32:06] I have to get the command right.
[03:32:15] Okay, so this is the right command.
[03:32:19] Just change it to 32.
[03:32:24] Actually, I know what let's do.
[03:32:35] Let's look at what the shell is doing.
[03:32:37] We can display the shell on the output.
[03:32:40] Let's do that.
[03:32:40] That'll give us all kinds of clues.
[03:32:45] So we can do--
[03:32:46] OK, here we go.
[03:32:55] What am I doing?
[03:32:56] 32?
[03:32:57] I am right.
[03:33:00] OK, so term equals--
[03:33:02] I just want to look in the program.
[03:33:03] Cat upper shell.
[03:33:13] I'm pretty sure I just typed the path wrong.
[03:33:32] oh shit it's a c pass it's a c program
[03:33:37] yeah it definitely worked okay so um etc bandit pass bandit 32
[03:34:02] I think my terminal got screwed up.
[03:34:32] I don't know what's going on, guys.
[03:34:42] I got to go on my terminal.
[03:34:43] Did I do it right?
[03:34:50] I'd see Bandit pass.
[03:34:51] Bandit 32, right?
[03:34:53] We should probably be looking for 33, though.
[03:35:00] This should definitely be possible because term.
[03:35:06] Why is permission denied to C32?
[03:35:11] Oh, oh, oh, oh, oh, oh, oh, oh, oh, oh, oh, oh, oh.
[03:35:17] Because it's running with setuid permissions.
[03:35:20] It's not running as bandit32.
[03:35:22] This shell itself can't even read its own password.
[03:35:25] That's why.
[03:35:27] That's why.
[03:35:29] Because the shell is running, in fact, we can show this, if we log, look, well, I don't
[03:35:35] want to do that anymore.
[03:35:36] I know how to do it.
[03:35:36] So if we log in as 31 and we look at the running processes that are running upper shell, because
[03:35:41] of the S value on the user, that means every single time we log in to 32, that upper shell
[03:35:50] program is not running as 32.
[03:35:53] It's running as the setuid owner, and the owner is owned by 33.
[03:35:59] That means it's running with 33 permissions.
[03:36:01] So we're catting the wrong password.
[03:36:04] We need to cat 33 because that's what the permissions are of the program,
[03:36:10] even though we're logging into 32, which makes no sense,
[03:36:14] but that's what's going on.
[03:36:15] So, yeah.
[03:36:20] Okay, that's what it is.
[03:36:23] This is going to be it.
[03:36:24] I'm really confident this is going to be it.
[03:36:26] It takes forever to log in.
[03:36:30] Term.
[03:36:34] Yep, there we go.
[03:36:36] Booyah.
[03:36:38] Now, you could have given yourself an entire subshell.
[03:36:43] And I kind of want to show you that also.
[03:36:46] Or a reverse shell, whatever they want to call it.
[03:36:50] there's i think hackers call it a reverse shell um or just a shell period so like if we um let's
[03:37:01] let's see one more variation on this you can just do bin sh you want full-blown bash fine
[03:37:07] bin bash here we go
[03:37:11] i have to go get the other password though
[03:37:16] all right so this will this will give us a full show
[03:37:30] oh that's very satisfying in fact i i think i remember that now i think this is how i did it
[03:37:44] the first time uh it's been so long ago i mean that was 2020 i think that i did the first band
[03:37:53] if i just met it the first time um i think that's probably where i remember the term thing coming
[03:37:58] from uh yeah so i've got a full-blown shell and then it's just you know cat let's see bandit pass
[03:38:11] bandit 33
[03:38:15] you see how
[03:38:17] it set me up as 33
[03:38:19] though and not 32
[03:38:21] here's something else
[03:38:26] I'm already logged in as the next user
[03:38:27] so I can see the end of home
[03:38:31] bandit 33
[03:38:33] I can finish the next level from here
[03:38:35] oh my god
[03:38:41] okay so congratulations you saw the last level of this game at this level moment there are no
[03:38:48] more levels in this game however we are constantly working on new levels and will most likely expand
[03:38:52] the game with more levels soon keep an eye out for more we didn't even have to by getting a shell
[03:38:58] we actually already already did the next one so if we um i don't know what this is going to say so
[03:39:06] So if I go to 34, at this moment, level 34 does not exist.
[03:39:14] All right.
[03:39:16] So we made it into 33.
[03:39:18] We didn't even have to use the password because we got a reverse shell.
[03:39:24] I mean, we shelled that into bin bash on here.
[03:39:27] So I feel like that was a good completion of wargames.
[03:39:31] That was really fun.
[03:39:33] just as a summary of bandit in general i'm just gonna go ahead and zoom out a little bit
[03:39:38] um uh i have to say that i'm not impressed with bandits um
[03:39:47] i i i understand that it's something fun but i cannot recommend that to beginners
[03:40:00] In fact, I have no qualms putting this entire review out there for those of you who tried to go through Bandit and struggled because of the extremely Herculean things you would have had to have known about that.
[03:40:20] Knowing about that the term environment variable was passed through is something that a beginner would never know.
[03:40:26] They barely even know what an environment variable is, let alone how to set an environment variable so that it gets passed with the SSH shell only and doesn't mess up their interactive terminal from their local machine.
[03:40:38] This has been a really good opportunity for me to go through.
[03:40:43] And it's really led a fire under me to make my own challenges and to, you know, now that I have AI to help me out, build a bunch of educational content.
[03:40:56] related to all of this beginning with um just the basic terminal velocity kind of stuff
[03:41:02] um so if you're looking for something else to do after this please tune in
[03:41:10] um and i don't know where the series will appear in my main playlist down below
[03:41:15] uh if you look down on my youtube here uh but it will be there most likely though i will be
[03:41:22] organizing just general terminal introduction that's much easier than what you just went through
[03:41:28] uh with baby steps about how to get there um and we'll be doing we'll be starting with shell
[03:41:39] scripting so in a nutshell what we're going to be doing is is learning how to use the terminal
[03:41:48] um i'm still kind of debating about whether or not i should encourage you to start using
[03:41:56] ai from the very beginning as an instructional tool which i did say to do last year when i did
[03:42:02] the beginner boost um but yeah yeah in a nutshell just like the o'reilly books uh so yeah it's been
[03:42:13] really fun i hope hopefully that was fun for you too it wasn't too boring sitting through it all
[03:42:16] Maybe you're running it on double speed and you're able to go through it with your own music and stuff and find your own ways to answer it.
[03:42:23] I have to tell you that based on the quality of Bandit, I don't intend on completing any of their other challenges.
[03:42:33] They probably are really fun, but I would think that we could find a way to have fun that's more incremental
[03:42:42] and more supportive of people who want to learn how to actually do hacking,
[03:42:48] people who want to learn how to take those skills and use them to get jobs
[03:42:53] or including cybersecurity jobs.
[03:42:55] I just think there's a lot of other things that we could do that would be fun
[03:42:59] that are not related to this.
[03:43:01] Some of you may already suggest in the comments below
[03:43:03] that I should be doing TryHackMe or HackTheBox.
[03:43:06] I've had pro memberships of those in the past and done those,
[03:43:11] And it was very disenchanted with their Linux introduction, which is nowhere near as good
[03:43:17] as even this stuff that we've done just on the Bandit has been.
[03:43:22] I don't know how good it is now.
[03:43:27] I'm not trying to throw shade at every other thing besides what I want to do here.
[03:43:32] I really am honestly trying to find tools that we can leverage that I don't have to make.
[03:43:37] But I'm just telling you that I have not been satisfied by basic things
[03:43:42] that TriHackMe left out of the Linux shell.
[03:43:46] That was like six years ago, though.
[03:43:48] So it might be worth looking at again.
[03:43:51] I've already made a video about how FreeCodeCamp failed 34 people
[03:43:55] that I sent through it who couldn't create a web page after going through it.
[03:43:59] So in general, my take on educational activities is to make them real.
[03:44:07] and to find ways to do things that are fun that are also real.
[03:44:10] And I have not found that to be true for a lot of this stuff.
[03:44:16] There is another Pico CTF from Carnegie Mellon
[03:44:21] is a very valid place to go to learn about cybersecurity.
[03:44:28] And it includes a lot of things.
[03:44:30] I remember it being somewhat web-centric
[03:44:34] because, to be honest, cybersecurity is, by nature, web-centric.
[03:44:39] Unless you're getting into forensics,
[03:44:41] you're figuring out how to social engineer people,
[03:44:44] phish them, and attack websites.
[03:44:47] I mean, I would say that's probably 80% of hacking,
[03:44:52] as I understand it from trying to look into going to it as a career.
[03:44:56] And you have to use tools like Burp Suite written in Java
[03:45:00] and stuff that I got a very bad taste in my mouth when it came to cybersecurity.
[03:45:05] At the time, also, people who own cybersecurity organizations said that the cybersecurity career
[03:45:12] for most people as an analyst was about 50% report writing.
[03:45:16] And I also understand from a professional cybersecurity person that these days, those
[03:45:21] reports are written by AI now.
[03:45:23] So they get to spend much more of their time doing actual hacking, doing red teaming, or
[03:45:30] forensics or whatever um i have not ruled out the possibility of doing a forensics career which is
[03:45:37] one where you're like looking deep into the assembly in the c code that's something that i
[03:45:42] did while i was second level support i think i mentioned this earlier um on ibm tivoli team and
[03:45:50] there were regularly core dumps and problems and it was up to me to figure out what's going wrong
[03:45:55] so i had to do a bunch of forensics on software which meant i would take i was i spent a lot of
[03:46:01] time in gdb which is the symbolic debugger looking at these core dumps these memory dumps and seeing
[03:46:07] what was wrong with them like what had gone wrong and you know kind of cluing in the developer so
[03:46:14] they could fix their memory overflows or whatever because it was all written in c plus plus or c or
[03:46:19] whatever um i imagine the field of forensics has probably changed quite a bit um the whole bug
[03:46:25] bounty thing is kind of dried up as far as i know because of the whole ai thing um and people
[03:46:30] refusing to pay bug bounties but i don't know i haven't i haven't even checked in on that particular
[03:46:35] point uh the career of cyber security has changed quite a bit because of ai so so have all of them
[03:46:40] and so it might be fun to go look at and see how that's changed um but in terms of like creating
[03:46:46] fun content that that challenges you i'm still thinking about that i think i could probably write
[03:46:53] my own challenges akin to what bandits been doing that would teach you um some of the similar things
[03:46:59] but then there's always a question of like why not just teach you the actual skills
[03:47:05] you know and then let you figure out what fun things to do with those things as opposed to
[03:47:11] um you know enticing you with the the premise of hacking right it's like um this last level where
[03:47:19] we put we put a shell inside of the term environment variable that's not hacking i'm
[03:47:24] sorry it's not it's not hacking it's some silly stupid thing that teaches you a lesson
[03:47:29] that you should not write your own shells that eval whatever people type in as input
[03:47:39] and i guess that's an important lesson to learn uh from a cyber security perspective
[03:47:43] but you would never ever ever encounter that in the real world and if you have
[03:47:48] if you have encountered that in the real world please please please put it in the comments below
[03:47:53] the closest thing i know where anybody ever put a publicly facing uh unauthenticated shell
[03:48:00] was something i did in the 90s uh they did it i helped them and i wasn't responsible for how
[03:48:06] how they delivered it. But they ran a bus scheduling service through the terminal because
[03:48:12] they had previously been a bolt-in-board service. And they continued to do that by offering Telnet,
[03:48:18] which isn't even secured, access without a password to a shell on a system. And that shell
[03:48:24] that ran was a shell script that showed them the bus times. That is the most realistic case
[03:48:32] that I've ever encountered where there might be a possibility to shell out, to break out of a shell.
[03:48:37] But it wouldn't have mattered because it was all running as a non-privileged user and there was no
[03:48:44] escalation. I mean, there's so many things wrong with this last level. I mean, they literally made
[03:48:48] their shell running as a set UID of another user on the system, which is, you would never, ever,
[03:48:53] ever find that in the wild. But it does help you understand what set UID is. It helps you
[03:49:00] understand that you know some environment variables do pass over specifically the term
[03:49:06] environment variable um and that's really it so i'm not sure the total amount of time that we spent
[03:49:15] hacking into that level was worth it in fact after i look back over how long it took me to complete
[03:49:21] these levels which was what like i think it counted up the total amount of hours it was probably like
[03:49:29] 17 hours now it's because i was talking about other things and trying to teach you other stuff
[03:49:33] but i'm not sure that was time better spent when then teaching you in a structured way about all
[03:49:42] of the same things uh in a more organized way including uh how to edit files with vim you know
[03:49:48] file permissions of course the translates but i mean even even something as as valuable as the old
[03:49:55] um learn the linux terminal book which you can get for free which teaches you grok and
[03:50:02] all kinds of stuff from the feels like the 70s um you know those are all really cool and all but
[03:50:10] uh you know taking a book like that that kind of boringly takes you through the next levels
[03:50:16] i think that's probably a better a better thing so uh i'm going to go ahead and wrap up now just
[03:50:23] look for a project-based learning approach from me to come, and it will be called Terminal
[03:50:30] Velocity, and it will be focused on interacting with the computer through the terminal, specifically
[03:50:38] the Linux or the Unix terminal, and with a focus on agentic AI literacy so that you
[03:50:46] can read the command line.
[03:50:47] That means we're going to be learning sed, vim, bash, grep, oc, all of them.
[03:50:53] So that when you look at one of those little lines that comes out to your open AI, you
[03:50:57] understand everything it's doing.
[03:50:59] I'm still trying to decide whether I should actually use OpenCode and teach you open
[03:51:05] code as a part of that series or not.
[03:51:07] I personally believe OpenCode is 100% front and center as mandatory of a thing that you
[03:51:15] need to learn as bash uh in fact probably more so um so you know how to install it how to run it
[03:51:26] what it uses you know how to interact with it how much to pay what not to pay i feel like all of
[03:51:33] that is kind of needed right in fact i think i'm going to make a decision right now i think we
[03:51:40] should change the name of the terminal velocity series, which I've always been working on,
[03:51:44] to agentic terminal velocity. What do you think? Watch for that. We'll talk to you soon.
