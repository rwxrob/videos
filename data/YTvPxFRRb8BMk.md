# 🛑 STOP WASTING TIME! Use This Bash Function to git clone Into Organized Directories LIKE A BAWS!

Walks through a bash clone function that clones GitHub repositories into a directory tree organized by domain and user, then changes into the new directory, or just enters it if the repository is already cloned. Explains why this is a function instead of a standalone command, why to export it, and why to use double brackets in bash, and ends with a short demo.

Seriously, why are wasting all that time every time you clone from GitHub?

Chapters:
0:00 Why clone is a bash function
0:50 When to use functions versus commands
2:08 Exporting the function to subshells
2:55 Local variables and cleaning up URLs
4:39 Double brackets and choosing the user
6:21 Organizing repos by domain and user
8:30 Building the path and entering existing clones
9:02 Creating directories and cloning with submodules
10:06 Demo of the clone function

`#bash #git #github #linux #dotfiles #shellscripting #terminal #protips`

## Category

Science & Technology

## Transcription

[00:00:00] video i'm gonna make a video pay attention you definitely want this function here's the function
[00:00:05] you want right here why is this a function number one why is this a function
[00:00:10] it's a function because it's going to change your current working directory
[00:00:16] which is a property of your currently running shell
[00:00:20] and this is bash if zshell has functions that you know bash you can just put them in your
[00:00:27] bash rc you're good to go um write this down if you want to i put a link to my dot files you can
[00:00:33] go look at my dot files and you can find this it's in my bash rc you're gonna have to find it though
[00:00:38] i'm not gonna cut and paste the entire code obviously um let's let's break down what the
[00:00:43] thing is doing though so you can see so first of all it's a function and um uh let's actually look
[00:00:50] the bash rc my bash rc here um i don't have a lot of functions in fact in general i'll make a video
[00:00:59] about this but in general i don't believe in making functions um unless they're modifying the existing
[00:01:06] environment uh i'll use an occasional alias but rather than use a function or an alias almost
[00:01:11] always I will make a command instead and somebody's having fun with me um and commands are
[00:01:21] commands are infinitely superior for reasons that I'll talk about in another video but ultimately
[00:01:26] the reason is a standalone executable command even if it's only one line can be used anywhere
[00:01:33] anywhere you would do a system exec or an exec of any kind not just as a filter command from within
[00:01:41] bi but as a pipe to other programs and lots of other reasons so i will default to commands even
[00:01:50] if they're just one line the only time i'll ever do a function this is part of the beginner boost
[00:01:54] but the only time i'll do a function is if it's changing the state of the current shell which is
[00:01:59] what clone is doing uh or if it's an alias and it's just i'm just lazy like schmocks i don't
[00:02:04] want to type schmod plus you know dash whatever so those are the only times but let's actually
[00:02:08] break down uh this clone function starting with this very important part down at the bottom if you
[00:02:14] do not export the function it will not be available to any sub shells and you know if you're doing
[00:02:22] exec bash dash l or anything like that and you are regularly switching back and forth between
[00:02:27] you know functions and sub functions you write a script and you want to call clone from your script
[00:02:31] can't do it unless you export the function because it will be available to sub sub processes
[00:02:37] So make sure you have that and and export down there that just says if the beginning was true,
[00:02:43] in other words, if it was able to run, clone, and define that function in runtime, which is
[00:02:49] when the BashRC runs, then go ahead and export the function. All right. Up here, we have the
[00:02:55] regular processing of variables. Because this is Bash, we have local up here, which defines these
[00:03:01] uh, these things, these, these operations to be, these assignments to be local to the function
[00:03:07] block. Um, and if you've used other shells, you know that this is not a shell thing. This is a
[00:03:13] bash thing. Um, um, so that's what that's doing. Um, you would not use declare there. You can use
[00:03:20] declare there for other things. Local and declare are largely the same, but go read about it in the
[00:03:25] page if you want. So this says make the repo and put the first argument to the cloned function
[00:03:32] into it. And it also says to define a variable called user. That's just declaring a variable
[00:03:41] called user for use within the function. You can actually just separate those with spaces. That's
[00:03:46] all that's doing. Here we have local repo equals blah. This actually replaces repo with a copy of
[00:03:54] itself um and the copy of itself this is a find and replace kind of thing this uh puts this uh
[00:04:03] url at to the beginning it adds that to the beginning of the repo um and then uh we have
[00:04:10] this one um what is this one doing oh this one is stripping off uh so this this allows you to
[00:04:17] call clone so let's say you accidentally cut and paste uh of course this only works with github
[00:04:22] but if you accidentally custom paste the url that has https it'll get rid of it it'll get rid of
[00:04:28] the gate at github.com and that's because we're going to assume it's github and we're going to
[00:04:32] build up uh the way to clone it uh down below um using just the these these commands down here so
[00:04:39] let's get down there so then we do if equals by the way if you're using bash always always always
[00:04:44] always always always always i'm going to say it again always always always always always always
[00:04:50] always always always use double brackets in bash they are safer they they turn they deactivate
[00:04:59] expansion if you are using single brackets in your bash code you're doing it wrong fight me
[00:05:06] um all right so here here you go double brackets and this says uh if repo contains blight like why
[00:05:14] are there quotes around it because it's double brackets and you can't even use it that uh around
[00:05:18] it, right? And then it says, okay, so it says, hey, I have a slash at the beginning. Then just get rid
[00:05:24] of the slash. That's what this is. This is get rid of the slash. That's all it is. And never use
[00:05:32] double brackets. Don't test me. All right. Else user equals get user. If you happen to have an
[00:05:40] environment variable set for get user, it'll use that instead. Otherwise, if the user doesn't have
[00:05:46] anything at that point let's go ahead and and see let's give it the user environment variable so
[00:05:50] this is assuming you have the same identity as your github and if by the way if you're like
[00:05:59] working on a system of em or whatever and you your your active user is not the same as your github
[00:06:04] user um you know sucks to be you uh i would i mean you can definitely modify this to your to what
[00:06:10] you like but i i always make sure that the account i'm using is the same as my github account
[00:06:16] Um, you don't have to do that, obviously, but if you did, great, uh, down here, we actually
[00:06:21] grabbed the name of the repo.
[00:06:22] Uh, we're grabbing the user, uh, people are having fun with me on the stickers today.
[00:06:28] Uh, user D, we can have that, uh, this is building up the user directory.
[00:06:34] So this is assuming that you're following the same syntax that I am or the same system
[00:06:40] that I am.
[00:06:41] So for example, um, like it or hate it.
[00:06:43] I always put my repos in an uppercase repos because I don't know because people that's what
[00:06:48] they do um you can use lowercase whatever you want I always put all my github stuff uh I could
[00:06:54] have github.com getlab.com source.hut whatever and I always follow an organization that follows
[00:07:00] the domain organization so that when two repos uh collide uh that have the same username um and
[00:07:09] you know you can put those in here uh i i have this is a lesson i learned very much the hard way
[00:07:15] by just putting everything in this like universal repos directory and then obviously having naming
[00:07:20] collisions so avoid that avoid that by using fully qualified uh directory structures that match
[00:07:26] the domain you know internet system and you'll never have a problem with conflict so if you have
[00:07:32] rfx rob slash dot files and you have like joe schmo slash dot files you know you're not going
[00:07:38] of smash into each other. In fact, I still have stuff from GitLab that I have not ported over to
[00:07:43] GitHub. And those repos are identically named, even though they have different content. And I
[00:07:49] have a GitLab.com and a GitHub.com. And all that stuff is available in the environment variable
[00:07:55] repos, which is defined earlier. And that's what that's about. So that says, hey, I'm going to go
[00:08:01] get GitHub. So this clone, obviously you could get fancier with it, but this particular clone
[00:08:06] function assumes that i want to clone something from github and then we have right here by the
[00:08:11] way it doesn't have to be me but if i don't provide a name uh it will assume that i want
[00:08:18] to clone my own thing which is super cool um when you're getting on a new system and you just want
[00:08:23] to clone your stuff and you don't want to do all the stuff it would take to do gh repo clone blah
[00:08:26] blah blah build up your own structure directory structure and everything so that's what this is
[00:08:30] is about so we have path here we got the user d uh and the name that builds the full tire path to
[00:08:36] the fling now this is why it's a function right here so this says if the directory exists that's
[00:08:42] what this is about then uh go into it cd into it uh and we're done right so this is really cool
[00:08:52] because this says if i already cloned it just cd into it right so if i don't know if i cloned it
[00:08:58] or not i can use the same clone command and it'll just go into a dummy you already cloned it right
[00:09:02] and it returns from the function otherwise it continues and it says okay i'm going to go ahead
[00:09:07] and make this directory uh using a recursive parental as it says the dash p is a unix
[00:09:14] i'm sorry as a linux only thing this is not positive compliant you can't do make directory
[00:09:19] dash p on uh i think you can on z shell because they added it i think k shell added it but it is
[00:09:24] not positive strictly speaking make directory dash p is not positive so you'd have to do something
[00:09:28] else there but because i'm always using a shell that supports make their dash p uh i'm okay and
[00:09:34] that says go ahead and make the whole thing including any sub parent directories which are
[00:09:38] not created and then cd into that uh and then go ahead and echo the github command
[00:09:45] to the shell so i can see what it's doing and then do it so that that'll actually print out
[00:09:53] the command to the shell and then we're going to get we're going to get repo clone uh that one and
[00:09:58] we're going to recurse sub modules so that there's any sub modules inside of the get repo those will
[00:10:01] also be subcloned and then it cds into the new thing that just got cloned which is just one
[00:10:06] directory down and we're good to go so all of that gives me this kind of functionality so we can go
[00:10:14] out to a random uh let's go out to a random github repo of anybody's um and my zett's already
[00:10:23] there let's see if we can find i don't know we want to let's do kubernetes which one that i've
[00:10:28] been using lately that i was looking at um i mean there's some oh i know let's do ascii doc
[00:10:35] yeah because that's actually one we were just doing let's try ascii doc okay so then i do clone
[00:10:41] ascii doc so i'm not in i'm like completely in a different place get a rdx rob right so clone
[00:10:47] ascii doctor doctor right so i hit enter and i already had it cloned it looks like i already
[00:10:55] had it cloned so let's delete it let's delete it yeah we can delete it let's try again uh clone
[00:11:04] ascii doctor all right so it's going to go in there recurse sub module boom there it is and
[00:11:09] it cd'd me right into it right how cool is that um i don't think i have my cv clones so i'm going
[00:11:14] to clone my own cv directory there it is and now i'm in my cv directory really cool right and if i
[00:11:20] go into here i clone it i go back into there just cds into the link because i already have it
[00:11:23] there you go that's it you're welcome it's in my dot files go check it out see you later
[00:11:29] beginner boost may the 4th
