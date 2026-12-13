# ⚡ Why Are You Not Using GitHub CLI? Issue to Pull Request Git Workflow

Walks through an issue-driven Git workflow using the GitHub CLI, with the main branch protected through the repository settings on GitHub. Covers creating an issue, branching from it with gh issue develop, opening a draft pull request, and squash merging. Also covers undoing an accidental commit to main, reviewing pull requests, Netlify deploy previews, and using long-running draft pull requests for unfinished content.

A quick run through of my git/github development process and why my team and I find it the best for collaboration on everything from documentation to advanced machine learning APIs in Go.

Chapters:
0:00 Why the GitHub CLI is worth using
2:20 Locking down main with branch protection
6:50 Rejected push and undoing a commit
8:39 Creating and viewing issues with gh
12:49 Branching from issues with gh issue develop
15:50 Draft pull requests and Netlify previews
18:51 Team discussion, reviews, and marking ready
23:01 Squash merging and automatic site deployment
26:28 Multiple draft PRs for unfinished work
31:32 Benefits of PR-driven development

`#github #githubcli #git #pullrequests #devworkflow #commandline #netlify #tips #cli`

## Category

Science & Technology

## Transcription

[00:00:00] Here's a video. What are we going to do? I'm going to show you my GitHub workflow using the GitHub command line tool, which is awesome. I mean, it's just awesome. It's awesome. In fact, I hate saying this because I used to really like GitLab too, but there's the GitHub command line tool. You can hate on Microsoft and get it all you want. The GitHub command line tool. I mean, let's be real. This thing is amazing. Everybody knows that I rant when I don't like something.
[00:00:28] So this is a good chance for me to share something that I really love, really, really deeply love this.
[00:00:34] So as usual, I'm going to show it to you from the perspective of something that I need.
[00:00:42] All right. So we'll put the fishies to sleep. Goodbye, fishies.
[00:00:47] And here I am working on Skillstack.
[00:00:51] And so I'll take an opportunity to plug it right now.
[00:00:54] If you go to Skillstack.io, you can see the website out here.
[00:00:58] And I have this thing called Nice Comments.
[00:01:02] You can click on Nice Comments, all these really nice things
[00:01:04] that happy people have told me, which keeps me going.
[00:01:07] And recently, somebody told me something nice in Discord,
[00:01:13] and I want to go at it.
[00:01:15] So I went ahead and I made the change.
[00:01:18] This is me in my github.com slash dot com slash rvx rob skill stack.
[00:01:24] And we are here under skill stack docs.
[00:01:29] This is using markdown, uh, make docs, which I'll talk about in other videos.
[00:01:33] And here you see this nice.md file, which I have already added a new nice comment.
[00:01:40] Hey, Rob, I want to thank you personally for putting out a number of years that actually
[00:01:43] helped me get a Linux job as a peppermint year in London.
[00:01:47] yay team i love it um so i added this and then you go i mean this is not about git this is just
[00:01:53] about you know how github command line tool can help you with this so this is my own personal
[00:02:00] uh docs repo this is something that is just me there's not a lot of people here
[00:02:05] but i actually think following the same uh development git workflow if you will uh is
[00:02:14] is a valuable thing and we're going to talk about what what that is and how to do it so the first
[00:02:20] rule the first law of development at least in the circles that i hang out in is thou shalt not
[00:02:30] commit to maine why we're not going to talk about why you can go ask and get the debate about that
[00:02:37] and ask other people why but at the end of the day committing to maine is a bad idea so you should
[00:02:44] lock that down. So let's first of all, start by how do you lock a repo down? And I haven't figured
[00:02:49] out a way to make this by default. I promise we're going to get to the command line, but there's
[00:02:52] some other things we kind of got to do in the process. I probably can make a separate video,
[00:02:55] but I'm going to go ahead and try to do that really quickly right now. So if you go to
[00:03:00] this, this skill stack repo, rvickshop slash skill stack, and I click on settings here,
[00:03:07] under branches under branches is main and you probably don't have any protection rules set up
[00:03:16] so you might want to add a rule and i am not and i'm gonna say it again you know disclosure i am
[00:03:22] not an expert on branch protection rules um you need to be you know talk to a better devops person
[00:03:30] than i am this is just me sharing you my settings and how you know in fact i got them wrong i made
[00:03:36] video and i got the settings wrong i had to redo the video that's how bad i am but let me show you
[00:03:41] what i have so i first of all i had to set main here right applies to one branch main and then
[00:03:48] the first thing is require a pull request before merging this is the most basic thing um if you
[00:03:54] don't know what a pull request is and you know what merging is then this video is not for you
[00:03:58] you need to go back and learn that from git first um require approvals normally um i'll have that on
[00:04:06] normally i'll have request review uh uh that's that require approval of the most recent review
[00:04:13] i've taken approvals and reviews off um this is actually really good to have on on every team
[00:04:20] that i've been in that's usually the git process uh we have this on even if it's documentation
[00:04:26] because that means at least one other set of eyes have looked at it and you might think that it's
[00:04:31] annoying but i'm telling you right now it is not annoying it is not annoying even if you think it's
[00:04:37] just a typo change um a couple of things by doing the review by enabling reviews for your whole team
[00:04:44] um will give you and but but the main thing that it gives you is the safety of numbers and also
[00:04:55] causes it gives you cause you to pause and say do i really need is this is there enough
[00:05:00] in this pr to justify bothering my buddy over here to get them to review it and if not maybe i should
[00:05:08] put more things into it you know you don't want to get too big of a pr right you want to keep the
[00:05:13] pr relatively small and reviewable so that it doesn't take you know two days for somebody to
[00:05:18] review your pr but at the same time it does cause you to think about it like okay well what else can
[00:05:25] i put in here even if it's just one or one line that's great right just tell them hey go look at
[00:05:29] i get this one line approved boom you're good to go somebody's backed you up and you've made sure
[00:05:33] to follow your process so so i think having at least one approver is a good thing the only reason
[00:05:38] i'm turning this off right now is because it's just me it's just me in here if i were to have
[00:05:43] other people in here uh other collaborators in here i would turn that on uh require status
[00:05:48] checks to pass before merge um this is super important because a status check uh includes
[00:05:56] in action where it's if it doesn't build uh or any of those things so i turn that on uh the rest of
[00:06:02] the stuff i have off uh there's probably a reason to turn some of that on i don't have it on right
[00:06:05] now uh this one is important do not allow bypassing the above settings not even for me i actually had
[00:06:12] this off uh when i first did this and it said the above settings will apply to administrators with
[00:06:16] custom roles with bypass branch protections which i believe is the default for the owner of the repo
[00:06:21] which is why i was like hey i'm supposed to be blocked and i went to go come in and said
[00:06:25] bypassing rule blah blah blah and i was like i didn't want to bypass it i didn't force it and
[00:06:31] i thought a lot of force pushes was gonna was gonna make it so that i could get by it but i
[00:06:35] would have to do a dash f to force it turns out no because i'm apparently an administrator or
[00:06:39] customer role with bypass brass bypass branch protections on bottom line turn this on and then
[00:06:45] even if you're the owner it'll keep you honest and and you can go ahead and save changes on that
[00:06:50] um and let me show you what happens when you try to commit with that on so normally i would do get
[00:06:56] add actually because nice is already committed i don't have to do that i can just do commit nice
[00:07:02] dash m uh add nice thing um and then you know get status uh get status get push
[00:07:14] and boom, denied. I am totally denied. Genied. I am pronouncing things so interestingly today.
[00:07:21] All day I've been. There you go. So can't do it. It's like, well, what the hell? Oh, that's right.
[00:07:27] I'm supposed to follow my own PR process. I forgot. Silly me. Now you might, this is actually
[00:07:34] kind of annoying because I have done this so many times and I'm like, but I want my change back.
[00:07:40] how do i get it back right i can't it can't undo it because i already committed it how do i do it
[00:07:45] anybody else out there in video land know it's actually not that hard uh it's get reset
[00:07:53] head tilde and you can tell the one if you wanted to that says head minus one
[00:07:59] and that will take you back one night one and if you've already done just the one and now it's back
[00:08:06] to as if I hadn't committed it. And that's important because you, you know, that can be,
[00:08:11] otherwise if I might, I would have a hard time getting it back. Um, so I I'm showing you that
[00:08:17] because it's a very common thing to do. You go into Maine and you forgot to, you know, do the
[00:08:21] thing I'm about to show you and you can, you can go back. Yep. Um, you could also amend the last
[00:08:29] commit. I suppose I haven't tried that. I just liked the rolling it back and that's what that
[00:08:32] does. Um, uh, so, so yeah. And, but so this is the real guts of this video, what I'm about to do.
[00:08:39] So when I have a change, my personal preference is to always have an issue for everything. Um,
[00:08:48] and the reason for that is because the issue can be the thread. It can be the thread. It can be
[00:08:53] used as a thread of conversation about the thing that was changed. Um, and the issue can be closed
[00:08:58] before it even turns into something else.
[00:09:01] But by having an issue, you've got something to refer to
[00:09:04] before you even start the conversation
[00:09:06] about whether the work is gonna be done.
[00:09:08] And then you can use the issue as the anchor
[00:09:10] for the branch and the PR and everything to come after that.
[00:09:14] And again, this is only for repos
[00:09:20] where everybody's a collaborator on the repo already.
[00:09:22] This isn't for forking somebody else's repo
[00:09:25] and merging that in.
[00:09:26] It's sort of a different process for that.
[00:09:28] and so so what is the thing here so in this case it seems like overkill but it's actually not too
[00:09:35] hard to make an issue and again issues include enhancements right so hey this is something new
[00:09:41] that i'm adding it's not a break fix or whatever so i tend to do this now this is some place where
[00:09:46] i diverge from some of my peers they don't they would rather just create a branch and then a pr
[00:09:51] and then go they don't they don't create an issue uh that kind of roots all of that and i that's
[00:09:57] totally fine, but I, I like to have an issue. So, uh, issue create is the way to do this.
[00:10:04] Um, but I actually have a command, uh, that I use for issues, uh, as exit, uh, get a GH issue
[00:10:12] edit. So it edits the issue if it already exists. And if not, it makes a new one. Um, so I'm going
[00:10:17] to do issue enter. And, uh, I'm going to say, uh, add a nice, uh, comment, um, uh, about person who
[00:10:32] got a job. And I mean, if I wanted to, I could put a full long markdown, you know, body in there
[00:10:39] if I really wanted to, I'm going to go ahead and submit that. Um, oh no, I didn't make it an
[00:10:44] enhancement let's do that issue 28 uh opens it up let's go label it and let's label it as an
[00:10:52] enhancement i mean you don't have to do this if you don't want but uh that's what i'm going to do
[00:10:58] so and you know issue uh so that that's going to do it um gh uh issue view i mean there's so many
[00:11:05] cool things you can see here um uh whoops 28 and that'll show you that's all charm bracelet by the
[00:11:13] way that stuff all that really great markdown rendering is coming from charm bracelet bash
[00:11:19] bunny who is a twitch streamer works for charm and actually helped with an issue that i submitted
[00:11:25] about tar bombs that they were creating so i really love charm by the way that's one of my
[00:11:30] i'm just going to put a note out here if you if you want to look at a project several projects
[00:11:34] you can look at i recently did a video about how can i learn go what projects should i do and you
[00:11:40] know, I also added what projects you could study to understand Go. And one of the projects that I
[00:11:44] feel very strongly that you should study is the GitHub command line tool. It has, it's really well
[00:11:49] done. Um, I believe it's one of the better command line tools and it uses really standard tooling.
[00:11:54] I may have, I may take exception with what Cobra has done. Um, but you know, the use of Cobra and
[00:12:00] the use of charm and all of those kinds of things, I really feel like the GitHub command line tool
[00:12:04] has been well done, uh, from internally, uh, as well as the overall design of the product.
[00:12:09] So have a look at that. Uh, so there's my issue. So how do we, okay, Rob, we got an issue now,
[00:12:16] what, right? I also have an issues command that shows me all my issues on this particular command.
[00:12:21] Uh, so you can look at this V I B I C issue, V I C issue, uh, exec issue lists. Uh, what is V I C
[00:12:30] vic is uh is a vi that that opens it with which check to see where the command is and then it
[00:12:37] exists vi and opens it up at that location so i don't have to know where it is i can just if it's
[00:12:42] if it's a command in my path i can open it uh so that's what's going on there um and then we have
[00:12:49] so there's the issues the enhancement is there and it's ready to go now here comes the cool thing and
[00:12:54] this is this only works with a relatively new version of the github canline tool um in fact
[00:13:01] i think it was added last year uh and it's kind of in the you know often this sort of this you
[00:13:09] know by waters and sort of this the dark corners of github that's why i'm making a video so once
[00:13:15] you have an issue you can do this and believe me this just takes a take care of a lot of steps all
[00:13:19] ones gh issue create no develop dash c um and you can read all about that but uh let's do
[00:13:29] dash h for you to see what it is so what does develop do uh develop will go out and build a
[00:13:37] branch for you uh get you into the branch properly check the branch out and get you ready to start
[00:13:44] editing all in one shot and these are things you should probably know how to do from the command
[00:13:49] using git as individually but this tool is so great for that that i just i honestly don't do
[00:13:55] that i just use the github tool uh so github issue uh this is a whip issues i need to see what one
[00:14:03] is the 26 8 okay uh gh issue develop dash c 28 and when you do that it creates this branch for you
[00:14:16] it pushes the branch up uh and everything so it's all ready to go you can actually go uh check your
[00:14:23] branch up here it's not a pr yet it's just a branch but we're gonna get there so right now
[00:14:29] it's a branch it should be a branch did i push a branch yet oh i haven't pushed a branch yet
[00:14:34] silly me of course i have to push the branch i thought i pushed the branch for you i guess not
[00:14:40] i guess it didn't push a branch for you probably shouldn't that's probably a good thing i've got
[00:14:43] it checked. Huh. All right. Anyway, so now we can do our change. Let's actually go ahead and
[00:14:49] make our change. Oh, it already had the change from the other one, right? So now I can do my
[00:14:53] commit, uh, get commit. I already have a commit, so I'm going to find it in my history. Uh, by the
[00:14:59] way, I'm using set dash OVI. I don't believe in all the stupid stuff that people use with Z shell,
[00:15:04] but we don't want, we don't want to talk about that right now. Get commit. You see how fast I
[00:15:07] found the firmware thing. I didn't have to have it, you know, AI assistance. Add nice thing, same
[00:15:12] commit, uh, get, uh, push, right? We could get pushed that. Let's do that. All right. So now
[00:15:23] we should have, did I click on the wrong thing? Where's skill stack branches? Well, I think it
[00:15:30] was already there. I think it was already there. I think it was already there. And then I just
[00:15:34] pushed it to it, but it doesn't matter because now it's really there. Um, so here is the branch,
[00:15:41] um you know you can tell the compare and pull request if you want to do it that way but i don't
[00:15:47] so so i want to pull request so maybe there's several things that i in this particular issue
[00:15:53] i don't okay so on this particular issue there's not a lot of things that i'm going to be adding to
[00:15:56] it um but what i wanted what i do want to show you is a way for you to use the pr process
[00:16:03] as a draft so you can make multiple commits uh under a single pr and monitor them as a team and
[00:16:10] this is really valuable. I should probably do a video just on this part, but I still want to show
[00:16:14] you. So how do I make a PR? GHPR create dash D for draft. Why would I create a draft? Because
[00:16:22] I want to be able to do real time. You can actually, it pulls a title in for you,
[00:16:27] which is totally fine for me. I do a lot of times edit this stuff for the draft here.
[00:16:35] Like, for example, something like this, I will generally do like this.
[00:16:39] This is, you know, using one of those things, you know.
[00:16:44] And so if you had a bigger PR, you know, I could say add another nice thing, you know.
[00:16:53] And assume that that is a draft.
[00:16:57] And we can go open up this pull request.
[00:17:00] And you can see here, it's got these little things.
[00:17:03] Here's something cool.
[00:17:04] when you click on this, it actually commits it. Isn't that neat? That actually makes a change by
[00:17:10] clicking on those things. It actually changes it. Add another nice thing. What I'm trying to say is
[00:17:15] you can use the PR as kind of an umbrella for all of the work. And that's obviously regularly used
[00:17:25] by people. And something else that's kind of cool, this is something I noticed yesterday when I did
[00:17:31] it is because this is an, I deploy this using Netlify, um, Netlify and make docs is already,
[00:17:37] already has a bot that's built in. So I can actually preview my deployment through Netlify.
[00:17:43] How cool is that? Right. Uh, and I can watch the deployment to Netlify. Now this is kind of bonus
[00:17:50] content for this particular video. Um, but as you can see, because I, because I followed the PR
[00:17:55] process, Netlify is happy. And the thing that's really great about that is that if you follow the
[00:18:04] PR process, like I've been demonstrating, then everybody, everybody else is expecting that kind
[00:18:11] of thing. So it's pretty normal. And I can click on the preview thing. And so here's an actually,
[00:18:15] this is previewing my website using this. And I can go to the nice comments section. I can scroll
[00:18:21] down and I can see a preview of Mehmet's comment here. So, I mean, it goes without saying that
[00:18:30] following the APR process is going to help you because that's what people are used to doing.
[00:18:33] It's so much so that even Netlify's automated process of previewing has it built in and that
[00:18:40] will get covered again when we do, when we do how to use MakeDocs and why you would want to use
[00:18:43] MakeDocs. But here's the official site where it hasn't been, it hasn't been done there. So back to
[00:18:51] the pull request. Now we have a pull request here, and it shows that it is a draft. It should say that
[00:18:57] it's a draft. There it goes. That means it's not ready yet, but you can click on it, and then you
[00:19:01] can actually have dialogue. You can add reviewers. People can look at the files. They can click on
[00:19:07] the files, and they can say, oh, that is a really nice comment, right? So you can have your whole
[00:19:16] team, you know, making threaded conversations about it. And this is really phenomenal because
[00:19:24] as people are making actual code changes, other people can comment on it without cutting and
[00:19:29] pasting into Slack or something, you know, where the conversation is going on. They can actually,
[00:19:34] you know, come in here and they can like write down right where the comment is and you can have
[00:19:38] a threaded conversation that's relevant to that particular section of code. It's super cool.
[00:19:43] And if you do it as a draft, one of the things that's really great, especially if you're a remote employee or you're working with a remote team, everybody can watch your development on your PR in pseudo real time as long as you regularly commit.
[00:19:58] so if i wanted to make another change here i could make another commit i could say another
[00:20:04] nice thing right and i don't know uh name uh rando uh text uh um i don't know
[00:20:18] ah i can't i can't i can't do it i'm trying to think but nothing happens
[00:20:23] uh something else something else right and then i can do get commit uh nice uh add add another nice
[00:20:36] thing uh but i promise you that whole creating an issue thing the issue is actually going to
[00:20:42] automatically close as well as the pr we're going to get there so stay tuned so get push
[00:20:47] and again it's still a draft pr it's still a draft pr now if i had started a review it would
[00:20:52] have been negated automatically based on our settings. Um, and you click on files change and
[00:20:57] then we see, Oh, Hey, that's a nice comment. And then after the comment, something else changed
[00:21:02] like, Oh, uh, Oh, wow. Another one or something. Right. Um, and you can start a review if you want
[00:21:10] to, uh, repending owner, author reply and, and, um, finish your review. So if you're doing reviews,
[00:21:19] you can do that it's like um uh amazing or something you know and you can preview
[00:21:27] and click on approve you can request changes which i have done at work many times
[00:21:33] um what am i missing basically drop comment approve pull requests uh oh wait because i
[00:21:42] don't need i don't i don't need approval so this is like an unsolicited review i think that's why
[00:21:48] doing that normally that i would have to click on the approve but since i don't have approvers on
[00:21:53] i think that that that i think that's i think that's what happened i don't know i think that's
[00:21:57] probably related to the fact that i don't have um oh we have we have checks that have not completed
[00:22:02] yet oh all the checks have passed oh my god okay so now it's ready for review oh okay oh no no no
[00:22:09] no that click that i just did oh i'm too bad i did that okay so you can click on that that thing
[00:22:15] that i just clicked on and that'll make your change it from a draft into ready but another
[00:22:18] way to do that from the command line is to do ghpr ready and that just changes it is ready to be
[00:22:25] reviewed and and you know then people can go okay yeah all these things are done and i should
[00:22:32] actually be able to review i think the reason it blocked the review before because the checks
[00:22:35] weren't done um is resolve this conversation you got to resolve the conversations in mine
[00:22:41] uh mine requires you to resolve the conversations before you can submit a review uh it does say
[00:22:48] squash emerge there's no thing there um i'm gonna go ahead i don't think uh request i can request
[00:22:57] reviews from other people if they want to see it if they're collaborators i think you can request
[00:23:01] other people that are not collaborators as well but um anyway so so now what right well generally
[00:23:09] speaking at this point i would usually hit squash and merge and we could get into a huge debate
[00:23:15] about whether you should squash and merge or not uh that is my general preference to do that you
[00:23:20] can do this from the command line but i generally don't do it so you can do ghpr uh merge a pull
[00:23:28] request um honestly i i almost always click on because i'm usually looking at all the input from
[00:23:36] everybody, which is actually easier to do. There are so many cool things you can do with the GA.
[00:23:40] So for example, if you are reviewing a PR, you can actually do GHPR clone or checkout,
[00:23:45] and that will check out the PR. You can go through and look at the code as code. But the reason I
[00:23:50] don't do that generally is because it's not as easy to read and isolate the changes and to have
[00:23:55] a conversation thread from the command line. That's one of the cases where a GUI actually
[00:24:00] really helps. And usually when I'm going through this, just clicking on squash and merge is so
[00:24:05] easy that I tend to do that instead of doing it from the command line, but I'm pretty sure you
[00:24:09] can do it from the command line as well. Uh, create a merge, commit rebase or squash emerge.
[00:24:14] Um, so again, I'm attempting to do this instead of just clicking right here. Um, and we're going
[00:24:19] to click squash emerge, delete the branch locally on GitHub. This is cool. Um, this, if you do it
[00:24:24] on the, in the web UI, it will actually ask you, um, thank you for that. Um, if you do it on the
[00:24:31] web UI, it will also show that you are, you know, that it'll ask you, do you want to delete the
[00:24:38] branch? And so either place it will ask you. So we're going to say yes. Um, and we'll say edit,
[00:24:45] submit, uh, submit comment, subject message. Nope. Just go ahead and submit it and squash
[00:24:51] emerge and pull that all down. And it also updated my main all in one shot. I mean, that's pretty
[00:24:58] damn cool did you see all that stuff it did it's pretty cool okie dokie it's got it all the way
[00:25:03] set up you know and i don't have to do a get pull uh i'm back to main again and my changes have been
[00:25:10] have been made um and if you go here see it says it shows that uh that they got merged and committed
[00:25:18] and then the branch got restored you can actually restore the branch to github i never do
[00:25:21] but you can and now it's the new site is up and it will just be a few minutes before the actual
[00:25:29] changes are in the official site in fact because I am using let's see how long it takes actually if
[00:25:38] we click on deployment we should be able to see the site overview this is more of a there it goes
[00:25:43] published so this triggered the webhook for Netlify to automatically publish my site and now
[00:25:49] when I, when I hit enter, uh, uh, rando is still there. So I'm definitely going to have
[00:25:55] to remove the rando from my production site, but you get the point. Hopefully that's been
[00:26:02] fun for you. If you have questions or comments, the best way to take care of that is coming
[00:26:06] on the discord. Uh, you know, talk, you start a thread on the skill stack, GitHub, uh, wiki
[00:26:14] or whatever it is or you know come on into twitch and ask us um and hopefully you'll have fun using
[00:26:20] the github command line tool i i love it and i i think it's the way to go i think everybody should
[00:26:25] do it i think following the pr process will help keep you uh safe and by the way one last thing
[00:26:31] before we leave um you can actually start multiple prs for different things so let me give you an
[00:26:37] example of where that's going to be useful for me um in the skill stack beginner boost i have
[00:26:42] created subdivided uh the content based on so the subdivision of job web linux bash code c go and
[00:26:51] containers and each one of these is going to be content that i'm sort of developing on the fly as
[00:26:57] i go um that i don't necessarily want to commit to the main tree but i would really like to be able
[00:27:05] to preview just like i showed you right on netlify so one of the great advantages of using this pr
[00:27:10] driven development like this using draft mode is I can actually create a PR for each one of these
[00:27:18] and I can have development on each of those branches and I can switch back and forth through
[00:27:24] those branches when I want to work on one thing and not the other one. And because I know for a
[00:27:29] fact that there's not going to be overlap in the documentation or the code, I know that they'll
[00:27:33] eventually merge cleanly. So why is that valuable? In this particular case, that means that I can
[00:27:39] actually develop for you know things that i am not going to be finishing for a very long time
[00:27:45] but i can work on that in that pr on that draft and i can see my history of development on that
[00:27:51] and other people can watch my development if they want to see well what has he been working on for
[00:27:55] the c-step they want to preview it they can kind of look ahead and see in the pr um but it doesn't
[00:28:00] bother the people that are seeing the main site and this is something i have struggled with in the
[00:28:05] past uh those of you who know me know that i tend to like push stuff out that's unfinished uh rather
[00:28:11] than wait around for everything to be perfectly clean and pretty i mean just look at i got just
[00:28:16] my laundry like right there i mean i am i would rather produce something than nothing and wait
[00:28:22] around for it to be perfect um and sometimes that works against me but most of the time it's an
[00:28:26] advantage because people can see the processes is happening and i believe in it so the pr process
[00:28:31] The PR branch, uh, get process that I just showed you actually plays really nicely with
[00:28:37] that because it's kind of this middle ground between, uh, finished content that's been,
[00:28:43] you know, published, you know, behold my content or, or the, you know, Hey, this is what's
[00:28:48] coming kind of stuff.
[00:28:49] Right.
[00:28:50] So it doesn't show up in Maine unless it's, you know, it's been really vetted.
[00:28:55] And if I had another teammate, I would have them review it and make sure it's, that's
[00:28:59] what we really want to do.
[00:29:00] So basically, it's a different level of editing and finishedness, if you will, for that content.
[00:29:08] So that means probably the first one that you're going to see here is going to be job.
[00:29:12] So job will be the first one that will show up.
[00:29:14] And I'm not going to commit job until all of the development on everything that I want in that particular module is done.
[00:29:23] Until all of those videos are done, until all of the initial content is done.
[00:29:29] So people can go read ahead and do that module as they wish and prepare in sort of a flipped classroom environment, which I'll do another video on, so that when we have a conversation about what they should have been watching and reading and doing before we do it, they're all going to be ready to do that.
[00:29:46] So, and then web and Linux, but, but, but when I have those tangential thoughts about
[00:29:51] Linux and Bash and coding, um, I can capture that right away, even make a video about it.
[00:29:56] And, and I can actually put it into the PR for that thing without it affecting the main
[00:30:01] site and without, without people following the site, this is something that's particularly
[00:30:05] important.
[00:30:06] So if people are over here following Skillstack, which I suggest you do maybe take a moment
[00:30:11] right now um when they're following skill stack they're gonna they'll see in my in there you know
[00:30:18] if they want to see oh is there anything new on skill stack or anything new going on
[00:30:21] then they're not going to be overwhelmed with a bunch of tiny little inconsequential edits to
[00:30:27] stuff that's not immediately relevant so when they see you know in this particular case when
[00:30:32] they see web drop uh or sorry job drop that whole thing they'll be like oh okay it's ready to go and
[00:30:39] the thing that's so cool about that is that people can follow my GitHub and they can be notified when
[00:30:45] there's new content for them to read. And I don't have to build a system for that. I don't have to
[00:30:50] plug in a bot to discord to tell everybody, Hey, I can just say, you know, plug in the regular get
[00:30:55] kind of commit bots that already exist in Meepo and other places for people to know that there's
[00:31:01] been a change because the PR, the PR thread, isn't going to ever hit the radar of the main site.
[00:31:09] And so in the past, I've been making random changes all through the stuff, all into the main branch.
[00:31:15] And that could confuse somebody trying to follow, but going, why is he committing stuff for the Go Enterprise?
[00:31:21] We don't even start that until January.
[00:31:23] And they might get sucked down a rabbit hole, and it would be better for them to pay attention to the stuff that's going to be discussed in the coming weeks, in this case, the job.
[00:31:32] So there are a lot of advantages to following, um, the branched PR development, uh, process,
[00:31:39] whether it's for documentation or it's for, um, you know, just regular, uh, you know, code. I mean,
[00:31:46] there's a million reasons, but the main reasons are it organizes your work. It creates a linear
[00:31:53] history that is shareable and publishable with everybody. It creates an opportunity for people
[00:31:57] to have threaded conversations that are tied to two specific line numbers. It gives opportunities
[00:32:03] for people to submit issues and feedback and for you to request feedback from particular people.
[00:32:08] And it allows many, many other people to come in and collaboratively develop on whatever it is,
[00:32:12] whether it's a static website or it's a document, a PDF, a potential e-book, or a more complicated,
[00:32:25] you know, complete, uh, example, maybe a Twitch bot or whatever the hell you want to work on with
[00:32:30] somebody else. So, so hopefully that's been a good introduction to the GitHub command line tool,
[00:32:34] uh, and the issue driven PR process, uh, as a, as a method of development, it's my favorite. And,
[00:32:41] and, uh, I imagine it will remain my favorite for some time. Uh, I'll be putting tweaks out there
[00:32:47] to it. And when I do, I'll make another video for that, but this video will become a part of the
[00:32:52] boost uh to to go through uh sort of the deep dive about how to do development using the github
[00:32:57] command line tool um because we're only going to really touch on using the tool and getting it set
[00:33:03] up um and then this is kind of the the extra uh meat for those who want to learn how to use that
[00:33:09] right away so thank you for watching talk to you soon
