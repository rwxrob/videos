# 👱‍♂️ LOCK THE VAULT! GitHub Branch Protection to Stop Direct Commits to Main

Walks through GitHub branch protection settings for the main branch, including requiring pull requests, approvals and re-approval after new commits, conversation resolution, status checks, signed commits, and blocking administrator bypass. Also explains how issues and draft pull requests can organize ongoing work, such as unfinished documentation, without publishing it to the main site.

Essential GitHub branch protections.

Chapters:
0:00 Why block direct commits to main
0:58 Adding a branch protection rule
1:39 Requiring pull requests before merging
2:35 Required approvals and a second reviewer
4:04 Starting work with issues and draft PRs
4:43 Organizing unfinished docs with multiple PRs
7:37 Re-approval after new pushes
8:29 Conversation resolution and status checks
10:15 Signed commits, linear history, and locking
11:02 Preventing admins from bypassing rules
12:12 DevOps context and closing thoughts

`#github #git #branchprotection #pullrequests #devops #gitops #codereview #tips`

## Category

Science & Technology

## Transcription

[00:00:00] some of the settings that I have from my GitHub branches to protect my main branch and
[00:00:07] everybody's going to have a different idea about how to do this and what you should do
[00:00:12] but the end result is you want it so that at least for me even for myself I want it so that
[00:00:18] I get a message like this I want a message that rejects my attempt to commit to main which is
[00:00:25] always a bad idea. Uh, it, it just, it does not take that much extra time to create a separate
[00:00:32] branch in a PR and to merge that PR and to create a bunch of stuff. And so, um, you know, I, I have
[00:00:39] been pushing to main a lot on skill stack. It's just a documentation site. Uh, but even in a
[00:00:45] documentation side, I, I really don't like it because the PRs and the branches give you quite a
[00:00:49] nice, uh, history, uh, or, you know, or time to show what has happened. Um, something that I
[00:00:58] noticed right off the bat and I, well, let's get into it. Let's show you. So, so you, you open up,
[00:01:03] you open up your branches, the skill stack website, the branches, and I went to the settings
[00:01:08] on it right here and I clicked on branches and there was no branch protection rule. So I clicked
[00:01:13] on add rule. Um, and I went ahead and added it here. Uh, it took me a little while to figure out
[00:01:19] branch name pattern is main. There's so many of you who are probably like real DevOps pros at this
[00:01:24] stuff. I don't do it all the time. So I had to kind of remind myself that's what I'm making the video.
[00:01:27] And there are a bunch of considerations to go over. So again, I'm relatively new to this. So
[00:01:35] I'm just documenting what I have so far. If somebody sees something, a mistake I've made,
[00:01:39] please put it in the comments and we'll talk about it. Require a pull request before merging. So this
[00:01:43] is the main thing that i want i want it to force a pull request so that the pull request can then
[00:01:50] be merged into it um i noticed that when doing open source development and you're using uh more
[00:01:57] of a fork the repo and then create a pr of the fork repo and have it apply to the main repo it's
[00:02:03] a totally different workflow from having a bunch of collaborators or individual people on the same
[00:02:08] repo who have access to the repo uh you know being kind of forced to do the right thing so
[00:02:16] and what does that mean right the right the right thing in this case is to make a pr uh why do you
[00:02:23] want that you want the pr because that's the place where all the commits are going to be placed and
[00:02:27] then uh ultimately there's going to be reviews there can be comments about that it can be
[00:02:31] threaded discussions about specific line numbers uh these are all things that are incredibly
[00:02:35] difficult to do without github um so let's go back to it uh require approvals i turn mine off
[00:02:43] because this particular repo is one that i tend to manage myself it's not really managed by anybody
[00:02:48] besides me uh but generally speaking i would always have require approvals on and the default
[00:02:54] is is one um we have that set at work uh and even on our documentation repos that often include notes
[00:03:03] from uh the last the most recent meeting minutes from the meeting uh we do keep that on and and
[00:03:11] that way we've always got somebody checking it making sure the markdown is relevant uh you know
[00:03:16] maybe questioning the spelling or something you get at least one other set of eyes on it even if
[00:03:20] it's a small uh change um and that that is an overhead cost uh to to deployment of of your
[00:03:29] your documentation or your project that I think is always going to be worth it. I used to not
[00:03:33] believe that. I used to think, oh, hey, I just want to put something out there. But I cannot tell you
[00:03:37] how many times somebody's caught a stupid little thing just because they had one other set of eyes
[00:03:42] on it. So generally speaking, require approvals is on, but I'm turning it off in this case because
[00:03:46] it's literally just me. Dismiss still, pull request approvals with new commits are pushed.
[00:03:52] We don't have approvals on, but this would mean that if I were to push, this is something that
[00:03:59] you can do with a PR, right? You can request for approvals and then you can push. I wish I could
[00:04:04] show you that right now. You can continue to make working commits, particularly to a draft PR.
[00:04:09] So I highly recommend that when you first make a PR, you start every project with an issue and a PR
[00:04:15] based on that issue. And I'm not necessarily going to show how to create that from the
[00:04:21] up command line it's pretty easy uh but you know there'll be other video on that but then once you
[00:04:26] get that set up then you can immediately start pushing to your development uh to your you know
[00:04:31] to your development pr and you have no fear of breaking anything so people can monitor your
[00:04:37] development as you're doing it and they see that the pr is a draft pr so this is actually a really
[00:04:43] useful tool. In fact, for documentation, I am setting up multiple PRs for the different main
[00:04:52] organizations of Skillstack. So if you go to Skillstack.io and you click on the beginner boost
[00:05:03] here. So my new goal with this is to not put any content on Skillstack.io that is not ready
[00:05:12] uh for final consumption right even if i don't have things here yet i'm not going to be putting
[00:05:19] and this is something this is something of a change in how i have been doing stuff because
[00:05:23] once it once it hits the web people think it's real they think it's you know final and and they
[00:05:27] will judge you based on that i even if it's a zettelkasten and you put a line in all bold that
[00:05:33] says this is a zettelkasten this is my live thoughts i change them all the time they will
[00:05:37] still hold you accountable for that. So how do PRs affect this and how does the branch protection
[00:05:43] affect it? Well, by thinking in terms of PRs, you can group all of the work that you want to do
[00:05:50] under an issue and under a PR. And in this particular case, I can have a PR for creating
[00:05:58] the job and creating the web content and creating the Linux content. And I can have an ongoing PR
[00:06:05] uh that is just that content and i can actually make modifications as long as there's not an
[00:06:10] overlap in where the files are being changed um i can actually create all the content on that pr
[00:06:17] a really cool thing with make docs is you can actually preview uh the pr is using getup pages
[00:06:23] uh which is really really cool because then you know whatever the latest pr was you can go out
[00:06:31] there and see what it would look like uh and if you have actions that are rendering uh your make
[00:06:36] docs in this particular case you can go you can go preview all that i don't know if i'm necessarily
[00:06:40] going to do that i use tend to use live uh previewing that would only be useful if you had
[00:06:44] multiple users uh that you wanted to let preview and then say yes okay that looks good and then
[00:06:51] and then go in and commit it but the point is that i could have a pr and you know accompanying
[00:06:56] branch for linux web job bash uh hey sam c go and containers and then when i make a video about that
[00:07:07] topic i can go kind of in a rough messy way throw it in there and commit it so i don't forget it
[00:07:13] but it's not been committed to the main site so it's not going to confuse anybody by them going
[00:07:18] out there but yet the thought and the code will be captured so that i can work on multiple things
[00:07:24] at the same time even if it's just me you know this is obviously very valuable if you're working
[00:07:29] on a team um but it's a great way to organize uh multiple you know work buckets i suppose uh
[00:07:37] for yourself for what you're going to be doing and um so back to the settings for locking it down
[00:07:42] so so even if it's my own thing i have dismissed all approvals um require approval for the most
[00:07:48] recent reviewable push this is this just means that if i've done any commits since the last
[00:07:52] approval request, it'll negate the review that somebody may have done, and it'll say
[00:07:59] new review required if you make any change, which is something you obviously want.
[00:08:05] Okay, so let's see. Whether the most recent reviewable push must be approved by someone
[00:08:11] other than the person you approved. Required from the most recent reviewable push, yeah.
[00:08:14] So you always want the person who did the review to come back and re-review it so they can see the
[00:08:20] changes and a lot of times that's that's the development process they'll be out there they'll
[00:08:24] you'll they'll see your pr they'll add a line uh comment on a particular line number during the
[00:08:29] review and they say what's up with this and and that gets us to the next point resolving conversations
[00:08:34] which is like if you start a conversation you can have to click on resolve all the conversations so
[00:08:40] that everybody's in agreement before you are even able to merge a pr uh require status checks to
[00:08:45] pass before merging now um i had to turn this on uh i'm not familiar exactly with what a status
[00:08:52] check is but i'm pretty sure uh that means you know that is it you know did the reviews pass yes
[00:09:00] or no um i'm pretty sure this also requires any actions to complete successfully uh based on the
[00:09:08] push so any push actions need to complete successfully i know that because i have actually
[00:09:12] done that and had the action fail and it does not allow me to merge so i think that's there but i'm
[00:09:19] but i'll come back to that one later um the the big okay conversations are not i mean i i guess
[00:09:26] we'll turn that on even though there's not really any other people i i from my own stuff here if
[00:09:31] some random person starts up a conversation on my thing that might end up blocking my develop my own
[00:09:36] development um because you know some random person because this is public they could come in and
[00:09:41] create a conversation on something. And then because it's not resolved, that would block me
[00:09:45] from merging something, even if I didn't agree with the random person who made a comment.
[00:09:48] I don't know that public repos may allow random comments on merges. I do know that they do allow
[00:09:59] random people to review. No, that's not true. We had to add everyone as a collaborator. So
[00:10:04] this is probably okay to turn on. We'll turn it on anyway, because I don't even think people can
[00:10:09] participate in the review process unless they're added as a collaborator um so so that would be
[00:10:15] keep me from being griefed by you know public people required sign commits um i do sign commits
[00:10:23] for everything already so that should be okay linear history prevent merge commits from being
[00:10:29] pushed to matching branches not necessary in this particular case required diplomacy before merging
[00:10:35] the reason i don't this one might not be a thing i don't know if this is going to disable my ability
[00:10:41] to do multiple prs at the same time and have them committed out of linear you know history cycle
[00:10:46] um required deployments to succeed before merging choose which environments i don't know i don't have
[00:10:52] any deployments this this might be related to issues i don't know lock branch i actually turned
[00:10:56] this one on an accident once and that prevented uh anybody from making changes um users cannot
[00:11:02] pushed to the bench i'm not quite ready um uh do not allow bypassing the above setting so uh i had
[00:11:09] to turn this on because let me show you what happened when i didn't have that on i was very
[00:11:13] surprised that i set up everything else and i went ahead and i changed the readme.md file and i was
[00:11:19] able to make changes and it said your changes are must be made through a pull request and then it
[00:11:24] said here bypassed rule violations and that happened automatically i'm like how did it do
[00:11:30] that and the only thing that i could figure about that is because i am an administrator who probably
[00:11:38] by default has bypass branch permissions turned on um and i didn't want to have to go change that
[00:11:45] setting for myself for every repo i've ever created so my attempt to fix this was to click
[00:11:51] this on and that seems to have blocked it and after i did that i then got this which says nope
[00:11:58] sorry, declined. And that's exactly what we want. Uh, we, I don't want to ever be allowed
[00:12:03] to push domain period. Um, and, and that is gonna change that. So, um, you know, I, I don't claim
[00:12:12] to be an expert on any of this stuff. I, I'm just sharing what I, what I've been doing and where I
[00:12:17] am. If you are an expert, welcome your comments, uh, and suggestions. Um, again, I think being an
[00:12:25] expert in this particular topic would qualify me as a DevOps engineer. And use of Git in this way
[00:12:32] and GitOps and all this kind of thing, those are skills that fall very solidly in DevOps, whereas
[00:12:38] I'm primarily an infrastructure engineer who does coding and uses Git and uses GitOps and all that.
[00:12:44] So it's not my primary job responsibility. It's kind of ancillary, but it's still very important.
[00:12:48] And so I thought I'd go ahead and document the stuff that I have here for myself so I can go
[00:12:53] back and look at it and for anybody else you might be by be looking at if you want justification as
[00:12:58] to why you should lock down uh your development process and not allow anything to go into main
[00:13:04] that is not from a merge um that's a separate conversation and we could have that debate
[00:13:10] another day so that's the end of that video
