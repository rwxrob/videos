# Block Yourself from Git Committing to Master/Main

Shows how to use a Git pre-commit hook to block direct commits to main or master, and why committing there is bad practice when working with a team. Covers the hook script, which checks the current branch name, and how to add it to new repos with a Git template directory, while existing repos may need it copied in by hand.

Some say you should be fired for committing to master/main. Perhaps not, but getting out of the habit is probably a good idea. Having a branch is always a nice safety net to have. And sometimes the safest way to prevent yourself from committing is to block it with a pre-commit hook. Here's how.

Chapters:
0:00 A pre-commit hook to protect main
0:45 Demo: blocked commit on main
1:29 Why not commit to main or master
2:03 Hook script in the Git template directory
4:09 Setting the template directory in Git config
5:03 Existing repos and saving to dotfiles

`#git #githooks #precommit #github #dotfiles #coding`

## Category

Science & Technology

## Transcription

[00:00:00] asked me how i was blocking myself from committing to master i have a i have a fun little reminder
[00:00:08] not to commit thanks for the follow uh not to commit to master uh that actually somebody on
[00:00:14] the stream i wish i could give him credit i don't remember the name of the person who told me
[00:00:17] but they showed me how to add uh hello youtube they showed me yeah studio audience is here so
[00:00:23] say hi be nice um they they um they showed me how to add this this this this default hook
[00:00:31] into git it's a git hook it's a pre-commit hook that stops you from preventing i mean it stops you
[00:00:39] from preventing that's that's a double negative no it what does it do it it um stops you from
[00:00:45] committing to main so so let me try it here i'm on this really ancient ancient thing so i mean let
[00:00:52] me let me try something here so i got i don't even know what to do here uh this happened to
[00:00:57] be that i'm cleaning up old repos this is like i made this repo seven years ago so please don't
[00:01:01] judge me i have a bower file in here literally um even since the version i probably should put
[00:01:07] like three how about that so okay so then i have like um um you know like git status it shows you
[00:01:14] stuff like git add all right and so this is what's gonna happen my part of my f word there's an f
[00:01:20] forwarded in my message so we're going to add it and i do get commit right and it's like nope can't
[00:01:27] do it you're on main right now why would you do that first of all well it's a bad form to commit
[00:01:32] to main and master and god knows i have done this a lot in the past because you know the last eight
[00:01:37] years i haven't had to answer for my sins because i've been dealing with my own repos and distros
[00:01:43] and branches and stuff so i have a master of all i survey and but when you start working with another
[00:01:47] team it's really really bad form to commit to master and you can get fired for it people joke
[00:01:51] about that all the time on the stream um and and so this was just kind of consistent with my
[00:01:56] retraining myself to do get the right way as god intended being one of store balls apparently so
[00:02:03] you know that's that's why i did this how do i how did i do it though um does someone know if you
[00:02:09] have a branch policy option on github uh i did not know about that so i'm still you know when it
[00:02:15] comes to like multiple branches and commits and you know get advanced mastery like level five get
[00:02:20] no i'm still kind of a level three working on level four um so i don't know what that is but
[00:02:25] somebody gave me this idea and and so the way it works is in your um uh in your git uh what is it
[00:02:35] git dash templates directory uh apparently git templates is a thing that you can make that will
[00:02:44] cause the initial.git repo to be created. I'm still relatively new to this stuff.
[00:02:49] But you can go in here and it's like, it's a duplicate of everything you would have in your
[00:02:54] base git repo. And so I have git and inside of here, I put hooks and then pre-commit.
[00:02:59] And you can see, here's my little thing. So, you know, branch, git branch, show current. This is,
[00:03:07] by the way, relatively new. I really love it though. Because you don't have, there's another
[00:03:12] convoluted way to do this is like using rev whatever history and this is just as easy and
[00:03:17] effective it's actually a lot simpler if you search on on the internet you'll find a bunch
[00:03:21] of old stuff out there and this is the newest way the new hotness plus this way you can also combine
[00:03:26] and see if your branch matches master or main and then you can do your little offensive reminder
[00:03:33] and exit one so it doesn't let you do it and because it's a pre-commit hook you can never
[00:03:39] operate by main. This forces you to branch
[00:03:42] and then do your work on the branch
[00:03:44] and then merge the thing into the branch.
[00:03:45] It doesn't force you to do a PR for it, but
[00:03:47] it does keep you from committing directly
[00:03:50] to main. Ultimately, you end up pushing
[00:03:52] to main. So it doesn't stop you from pushing
[00:03:54] to main, which you have to do in order to do
[00:03:55] your merge and get it all
[00:03:57] pushed and everything. So you don't want to block that.
[00:03:59] So that's how it's done.
[00:04:02] And then anytime you do get in it
[00:04:03] or you do get some sort
[00:04:06] of new thing or get push
[00:04:07] or update or whatever, it'll grab
[00:04:09] those new hooks. I believe, I actually don't remember at the moment, but let's go see. So I
[00:04:15] believe the git config is where you have my signing key, nothing being docked here, so no one
[00:04:23] need to worry. I guess my abbreviations. I don't use this one very much. I should probably delete
[00:04:28] that. Anyway, all my lame aliases, the hook for posterity. Yeah, I'll do that. And so there it is.
[00:04:36] So this default branch, by the way, is not supported.
[00:04:39] I think it's 2.29 that's going to start supporting a default branch.
[00:04:41] If you want to do that, it's a different video.
[00:04:43] You can go look at the other video on that.
[00:04:45] But this is the one, template dir.
[00:04:46] And this will say, you can name it whatever you want.
[00:04:49] And I probably should just say template instead of templates, but whatever.
[00:04:54] And then, so when you make a new branch or something, it'll put that in there.
[00:04:58] And you'll get your hook in there.
[00:05:00] That goes for all the branches, too.
[00:05:03] so like like if you make if you don't make a new branch in my particular case just now this is a
[00:05:09] really old repo but i did uh i ran a program called def main which changes my default to main
[00:05:16] and when i did that that pulled down my that you know pulled in the template and that's what blocked
[00:05:21] me from doing it otherwise it wouldn't have so any this doesn't work for any existing repos that
[00:05:26] you already have uh you'd have to like add that hook by hand which is not that hard for to copy
[00:05:31] that over but um and let's go ahead and eek this too you want the script itself so there's this is
[00:05:39] just one pre-commit you know you have to have other stuff in your pre-commit of course um that
[00:05:44] should give that to you um um i i don't believe i'm currently got this saved i can't remember let
[00:05:51] me check i don't i think i need to put this in my like private repos or something so in my dot
[00:05:57] files so that I have it all the time. I think, you know, I did. Okay. So I did. It's in my dot
[00:06:02] files under Git. If you want to go find that. Um, and you know, you can follow my dot files
[00:06:08] on GitHub. If you want to see how I did that, if I make any changes to it, uh, highly good or
[00:06:12] so that's really it. That's, that's it for Git.
