# Use GitHub CLI and Projects to Track Your TODOs

Shows how to track to-dos with GitHub Issues and Projects instead of a markdown file, including creating an automated Kanban board and creating issues from the command line with the gh tool. Also covers assigning issues to projects, adding labels, using a personal project board to follow work across several projects, and why this approach helps with collaboration.

Consider getting rid of your TODO list text tile or Emacs org mode and tracking your planned work like a pro with GitHub Projects from the command line using the gh tool and Projects metadata. This way your work gets visibility and collaboration using the popular Kanban approach to work.

Chapters:
0:00 Why replace a markdown TODO list
1:38 Creating an automated Kanban project board
4:04 Configuring project column automation
6:06 Listing and creating issues with gh
9:33 Adding issues to a project board
10:57 Recap of the TODO tracking workflow
14:26 Collaboration benefits of issues and project boards
15:46 Personal board for work across projects
19:27 Filing a CLI listing research issue
23:01 Business workflows and issue discussion threads

`#github #githubcli #kanban #commandline #githubprojects #productivity #projectmanagement #opensource`

## Category

Science & Technology

## Transcription

[00:00:00] All right, I had to make a video about this. This is so cool. So there have been so many things about
[00:00:09] the GH tool that I've been realizing lately. And one of the most recent ones was how to track
[00:00:17] to-dos. Everybody knows I've been doing to-dos like this, and it's just a simple thing.
[00:00:25] Lately, though, you know, just a markdown file.
[00:00:28] And, you know, people always suggest org mode, but those are all great things.
[00:00:32] But the problem with them is they're not collaborative.
[00:00:34] They can be, but they don't play into the major systems that you might use out there, like Rally, like we use at work, or any of these other Kanban board, you know, meets Agile kind of approaches.
[00:00:45] So people have often said, why don't you just use issues?
[00:00:49] And up till today, I always thought it was super annoying to track with issues because you had to leave the command line.
[00:00:58] You couldn't do it quickly. You couldn't write in VI.
[00:01:00] I mean, there's a million reasons to be annoyed by it.
[00:01:03] But watch this.
[00:01:04] So here I am on the Skillstack project.
[00:01:07] Let me just open that up really quick for you to see.
[00:01:09] So this is my new project called Skillstack that I created primarily to encapsulate two things.
[00:01:18] content which is the rwxgg site is now here that's a sub module i need to fix that uh and projects
[00:01:25] so i've been experimenting with projects recently and discovered at first i was like i don't know
[00:01:31] if i like these are kind of graphic-y and lame but watch this so just recently i just discovered
[00:01:38] this so i had to make a video right away so i created several project boards um that you can
[00:01:43] make by yourself i'll make you a project board real quick so you can see so you can just like
[00:01:47] my project, you know, and you can put some description in there and you can go ahead and
[00:01:52] use the template. This is really do this. Okay. So do an automated Kanban with additional triggers
[00:01:59] for pull request reviews. You can do that if you want, but I would probably say do the automated
[00:02:06] Kanban. So, and you just create a project. This is so cool. I am so excited about it. You can go
[00:02:13] through and do all this if you want. I actually don't name these. I usually name mine. In a rally,
[00:02:19] we do this. Planned sounds more professional, so I use that. We usually have another column called
[00:02:26] Blocked, which tells you if it's blocked or not, and another one for Done. And I'm going to add a
[00:02:33] preset here though. So if we're done, we're going to have anything that's been, was moved. Yes.
[00:02:40] And we're going to, I don't know why, I thought it, let's see.
[00:02:45] Okay. So anyway, I probably should have done it by hand instead of doing this. What? There's
[00:02:54] already a done. Why isn't it showing it to me? What? Anyway, refresh. If you want to do that by
[00:03:02] of hand oh wait there it is okay so put put blocked over here come on baby I know you can do
[00:03:09] it because I just did it there's a full screen too or is it right here come on there you go now
[00:03:15] you you need to go over here why are you not moving why are you not moving there we go okay
[00:03:21] so planned and you know this is again a project this is a card so you can old school right you
[00:03:29] can go through all these dumb things, but that's not really the reason I wanted to show you. In
[00:03:33] fact, I'm going to delete all that stuff. I just wanted to show you how to make a project. It's
[00:03:36] pretty easy to do this, and you probably won't even do any more of that. Over here, you got all
[00:03:41] this stuff that pops up that you can drag over and everything, but that's not really the cool
[00:03:44] thing. The cool thing is the stuff you could do from the command line with the GH command line
[00:03:50] tool. In fact, let me just get rid of that project for now. Edit this project. Come on,
[00:03:58] you can die. Delete project. Okay. The whole project is gone. All right. So I've got these
[00:04:04] other projects. And the one I'm in right now, I'm in the overall. So this is the cool thing.
[00:04:09] Okay. Because I opened multiple projects under the skill stack umbrella, the skill stack repo,
[00:04:15] I get additional labels in my issues. So watch. So I'm going to go to open this board up so you
[00:04:26] can see what's going to happen eventually and and actually i i got rid of all my automation so i'm
[00:04:32] going to go add it back now because now i know what it does so these are the standard ones for
[00:04:37] new stuff newly added so see how it says issues will be automatically moved here when added to
[00:04:42] the project yeah well when i first did this i was like i just opened an issue and it didn't get
[00:04:46] added because i forgot something i'm going to show you how to do that um and the progress so
[00:04:52] i'm going to go ahead and manage the automation i'm turning automation back on uh when no reopen
[00:04:58] should be no reopen is over here nearly open okay so i'm turning automation back onto my columns
[00:05:05] manage automation of request when uh pending approval request i honestly i don't really care
[00:05:14] about stuff in this kind of space, plant column, it's already used by this rule,
[00:05:22] newly added pull requests, right, newly added pull requests, and closed
[00:05:28] pull requests, this project, it will automatically move here, if it closed
[00:05:31] pull requests, okay, so this is in progress, so pull requests, probably go there,
[00:05:36] there's probably not going to be a lot of pull requests for this in general, but
[00:05:40] whatever. Approved by reviewer for request. This project will automatically move here when they
[00:05:46] meet the minimum number required approved reviewers. Fine. Pending, whatever. So minutiae,
[00:05:56] probably stuff I'm not going to use. This one is not going to have a thing. And this one is already
[00:06:00] set to do the right thing, so it just closes out, which is cool. All right, so this site,
[00:06:05] this thing is all ready to go. So now we'll go back here to the command line and I need, I actually
[00:06:12] need to do some work here. So I need to say, so I have issues. So I do have issues. So that's
[00:06:19] actually just a GH issues, right? That's GH issues list or whatever view. I can't even remember
[00:06:26] because i have to use i don't oh it's issue i think it's issue list right yeah so j issue list
[00:06:37] which is annoying so i actually have a thing called just issues it's it's just it's just uh
[00:06:42] issues is just a sub command i don't use aliases because they can't work from within
[00:06:47] uh vi so let's say i wanted to list all my issues inside of vi couldn't do it as an alias so i make
[00:06:53] subcommand. I call them shortcut subcommands. Anyway, so here we go. Now what? So I have,
[00:07:02] what do I need to do in Skillstack? We need to, I already have the thing where I change the
[00:07:07] schedule, I think, right? So change to right after coworking in the schedule. I actually can go,
[00:07:14] I've got my aliases set up so I can go change them. I'm going to edit this. I'm going to say
[00:07:20] uh change the change right after cooking all right so let's say we want to do this we want to say
[00:07:26] um move to after work and then i can uh do that uh-huh and i can actually
[00:07:40] let me do another one thing i'm going to change the i want to change the body this time
[00:07:44] say, uh, really need to, uh, keep, uh, the momentum, momentum of the day going with the
[00:07:58] amazing daytime community, uh, of serious professionals, uh, who just want to relax
[00:08:11] and wrap up their workday.
[00:08:14] So that's just some markdown that it goes in there.
[00:08:20] I can submit that.
[00:08:20] So that's an issue, but I don't know.
[00:08:23] Let's add any other issue.
[00:08:24] So let's say, what's another issue I need to add?
[00:08:26] A business issue.
[00:08:28] Okay, so, oh, no.
[00:08:30] We have an important issue that we have to do, actually.
[00:08:34] so i'm going to say issue i need to have um port uh uh skill stack dot io content into
[00:08:45] import uh about that import skill stack so here's the cool thing uh content and um
[00:08:59] that IO content is currently under its own repo, but needs to be moved in here for
[00:09:11] centralization. And something I did learn is you cannot do any of this unless the repo is under
[00:09:20] you. So don't make an organization. The moral of the story, don't make an organization. I'm
[00:09:28] considering getting rid of some of my organizations because of it because you can't you can't deal
[00:09:32] with them unless you they're under you so so then what so we submit but here's here's where we here's
[00:09:37] where it goes so we're going to go down here to add metadata and we're going to add a project
[00:09:45] and we're going to say that's the skill stack ios site right so i'm going to like do that on that one
[00:09:53] and I'm going to submit. Now we have the issues is set. It tells when it was organized. You can do,
[00:10:05] you can actually do, was it issue view for, no, so it's gh issue view for, there you go,
[00:10:19] you want to read the whole thing. Open, import contact, skillset contact. It gives you what you
[00:10:25] can do here. It tells you how many comments. It tells you if there's been comments come in.
[00:10:29] But the important thing is when you go back to your project, see this? Look. So now it got
[00:10:37] automatically placed on the combo. And as soon as I do that work, I can say close this issue,
[00:10:44] whatever, and that issue will get moved over to in progress or blocked and whatever. I mean,
[00:10:52] I can move it over to blocked and I can manage that way. In other words, I can manage all of my
[00:10:56] to-dos by project. So step one, so here's how you do this. If you want to manage your to-dos
[00:11:04] and your project in a way that's consistent with the way that you're going to do it in the
[00:11:10] enterprise instead of using some quirky plugin that you like or editing a markdown file here's
[00:11:16] how step one make a project on github and the project might already exist uh it doesn't have
[00:11:25] to be a project that's doing software it can be a project that in my case skill stack which which
[00:11:31] if you if you look at the the you know the the project for skill stack it even says here at least
[00:11:36] it did um you know that we're actually we're in the we were in the middle of making uh a description
[00:11:44] alias uh to update this because you can't do it from the command line right now you will in 10
[00:11:49] minutes uh so a live mentor learning community so the skill stack is a project that captures
[00:11:56] is a repo that captures the work for and the content for all the skill stack stuff and that's
[00:12:03] the stuff that happens on my on my um my calendar uh after work which is right here which we just
[00:12:12] decided to move back to to have it be right after work because we're getting the post-work crowd and
[00:12:17] they're really great people to have in the community um so so so that's what's up and so
[00:12:23] step one create a project step two i mean a repo step two create a project you can create the repo
[00:12:29] by the way from the command line. I can do all of that from the command line
[00:12:32] and then
[00:12:35] come back in here, add a project. I don't know of a way of being able to add a
[00:12:41] project to your repo currently. I'm unfamiliar
[00:12:45] with the ability to do that. That would be something to look into. So actually
[00:12:49] I'm going to put that as a to-do right now because I don't want to lose it.
[00:12:53] I'm going to say
[00:12:54] issue research adding projects from CLI need to determine if a new project can be added
[00:13:19] or an existing project updated from the CLI, it's probably going to be a GH
[00:13:35] alias. So there I have an issue. I can add metadata to this so we can see what
[00:13:42] kindnesses this is I suppose that's research I should probably make a new
[00:13:54] thing that says research and good first issue help on it invalid let's just
[00:13:59] documentation and submit so so so there so there it is and so make a github
[00:14:10] repo, put a project in there, and set up the project so it has automation, and then just use
[00:14:18] issues to track your to-dos, and you're done. The thing that's really great about that is that
[00:14:26] everybody else can participate. They can open a thread on the issue. Some people will move that
[00:14:32] into forums if it gets really crazy right um but yeah so that's pretty much it um i mean it's
[00:14:41] you might not like it i really like it it's a it's a much better way to track work because um
[00:14:49] uh i'm doing this right now so i can put it over here um it the reason it's i think it's a much
[00:14:57] better way to track work is because this is something that can be used collaboratively with
[00:15:02] a bunch of people. You can put other collaborators on the project, they can do it, or they can even
[00:15:07] just, you know, submit PRs even. And so whether it's related to code, or it's just, you know,
[00:15:13] businessy kind of things, it can all be in the same thing. And so you get a collaborative system
[00:15:18] that's akin to Rally, which you can't get because it's this big, expensive business tool,
[00:15:23] or some of these other Kanban tools, and you can start practicing in enterprise project management
[00:15:29] with yourself, for yourself, and with your small group of other people. And you can actually make
[00:15:37] it so that everybody can keep track of stuff instead of you just having that one to-do list
[00:15:41] that you have for yourself. By the way, if you want to do the to-do list, this is a good thing
[00:15:46] to end on. So all of this stuff, these are all projects under a skill stack. But if you want to
[00:15:52] actually manage your personal workload. Obviously, most of those things are going to fall on me,
[00:15:57] but if they didn't, say I wanted to isolate my own workload, I can click on my username and I
[00:16:05] click on projects over here and you can choose to make this public or not, but I have current work
[00:16:09] across all projects. This personal project board is just to keep track of stuff I personally am
[00:16:13] working on that gets added from all the boards I have. So the difference between this project
[00:16:17] and the other projects, as far as I can tell, is that it gets, because of all the link sites,
[00:16:24] it gets to see all of the work that comes in. So you can see all the work in one stream. All the
[00:16:32] work from every project that's linked comes in here, and you can decide what things that you
[00:16:37] personally want to take on. So you could be following a member of four or five projects.
[00:16:44] i don't know if you can do that across there's some question about whether you can do that
[00:16:49] across boundaries you have to be a collaborator in the project uh we don't know we still have
[00:16:54] to figure that out but the for the most part it says here so so move to after work right
[00:16:59] so if i move this to uh in progress that means i've taken it on now what i can do is i can put
[00:17:08] stuff these these things have nothing to do with the other board so as far as we can tell they are
[00:17:14] not included the other board. So you can say, you can do this. You can say, okay, I want to do this,
[00:17:22] right? So you can take your personal project board, private or public, and you can put the
[00:17:29] stuff in there. And it's kind of like an old unix.plan file. So anybody coming into GitHub
[00:17:34] can tell what you're working on. You say, what are you working on? You say, go check my project.
[00:17:40] No kidding. And it'll tell you exactly what you're planning on working on. People can like
[00:17:44] see ahead of time what it is that you're working on. And in fact, I find this so useful. I can't
[00:17:51] wait to start getting gone with this. Just a test issue. Oh, we need to close that. I need to make
[00:17:58] sure to close that. Add a pause. Not going to do that one. Bug. Better GitHub username. Add
[00:18:06] bracket. So the thing that's really great about this is this is my to-do list. So every time I
[00:18:12] add a GitHub issue, I just do get an issue add on any one of those projects, it goes into this
[00:18:18] running list of to-dos that I can grab at any time. And it just gets updated with my search
[00:18:23] results every time I open my projects page. So I know it's visual, but occasionally it's nice to
[00:18:30] know what it is you're working on. I'm quite certain there's a way to list the current projects
[00:18:35] that you have planned for yourself but I don't mind this being a graphic tool as well because
[00:18:40] people can click on my name and they can say well what projects is he working on and they can see
[00:18:46] that I have linked repositories dot file skill stack whatever these are the main repositories
[00:18:52] that I'm working on right now and and go to town on that I am unaware of the ability to link a
[00:18:57] repository that you don't own. Um, but so, so that's, that's that. So hopefully this gives you
[00:19:06] some inspiration to try to manage your, your, um, to try to, to try to manage your stuff in a more
[00:19:12] organized way. Uh, I'm, uh, and you can use the command line. You can use the command line to do
[00:19:18] the whole thing. Um, the other thing too, so let's say, let's actually say I do migrate this stuff in.
[00:19:24] How would I close it?
[00:19:25] Actually, let's do that.
[00:19:26] Let's close one right now.
[00:19:27] So this is current work across.
[00:19:32] I need to be able to pull this down from the command line.
[00:19:34] This is important.
[00:19:35] I need to do that.
[00:19:35] I need to make another ticket on this.
[00:19:39] I need to make a ticket on this issue.
[00:19:42] research
[00:19:45] personal project
[00:19:49] CLI listing
[00:19:54] so I need to
[00:19:58] be able to quickly
[00:20:01] list all my in progress
[00:20:06] personal project
[00:20:09] tasks
[00:20:12] issues
[00:20:14] whatever issues slash cards
[00:20:17] from my
[00:20:19] personal
[00:20:21] div.com rvx
[00:20:25] rob slash
[00:20:26] wait
[00:20:29] users rvx
[00:20:33] rob slash
[00:20:34] projects
[00:20:35] page
[00:20:38] so that I don't have to open the GUI even though others can see that work for themselves from the GUI.
[00:20:57] So I'm going to submit that.
[00:21:01] I don't know if there's metadata, but I always go to it just in case.
[00:21:07] labels, what label do we have on this? What label do I have on this? I want to make, I want to make
[00:21:16] one that's called research. Is there one that's called, oh, it's a question. Ooh, question. I
[00:21:25] forgot about question. Let's do question. Let's do submit. No, we need to do more metadata.
[00:21:37] Yep. I need to do that again. Issue 6. I want to get some metadata, some other projects in there.
[00:21:44] So this goes on. Is that business related or SkillSec.io related? I'll put it under business.
[00:21:52] And there we go. So reload. And this doesn't load it automatically because I need the menu.
[00:22:06] And let's see here, reload.
[00:22:08] See, this stuff I want to be able to list.
[00:22:10] This should show, it's not though.
[00:22:13] Why is it not searching?
[00:22:16] Menu, current work across all projects.
[00:22:19] Skillstack.
[00:22:22] Well, I don't know about that.
[00:22:25] That one looks a little iffy.
[00:22:27] I know when I click on Project Serial, it'll be under Business.
[00:22:31] That'll be there.
[00:22:31] Yep.
[00:22:33] Research Personal, Project CLA listings.
[00:22:35] It's a question.
[00:22:36] Ooh, questions are magenta-like.
[00:22:39] That's cool.
[00:22:40] Yep.
[00:22:42] So that's planned and in progress.
[00:22:47] All right.
[00:22:47] I think this is enough to cover this topic.
[00:22:49] It's really fun.
[00:22:51] And the only thing missing is for me to be able to list what I'm working on
[00:22:55] without going to the graphic thing.
[00:22:58] But I'm sure that's there, and I'll figure it out.
[00:22:59] Stay tuned.
[00:23:01] But in the meantime, you might want to look at this way of managing your work
[00:23:06] because this is the way other businesses do it.
[00:23:08] It's the way my business does it every day.
[00:23:10] And we have a meeting once a week,
[00:23:12] two meetings every week, actually,
[00:23:14] that both involve rally boards
[00:23:16] that are called Kanban boards.
[00:23:17] They just look like this.
[00:23:18] And so this is a really great way
[00:23:21] to track all of your to-dos
[00:23:23] that can be moved around.
[00:23:25] The thing that's better than this
[00:23:28] and my dumb little VI thing
[00:23:30] is I get one little line about what's needed,
[00:23:32] but I can't provide any additional information.
[00:23:34] certainly can't have a discussion thread on it. And any of these things, I can click on them,
[00:23:39] and here is the description of the issue. I can give it assignees. It tells what project it's tied
[00:23:47] to. It's got pull requests. I can go to the issue for full details. But I can even go to the issue
[00:23:52] and I can actually write a whole bunch of like, and this can all be done from the command line,
[00:23:57] I can have a whole thread about the work on this issue. And this is how open source gets done today.
[00:24:02] So being able to do this will be a very natural workflow for people that have been associated with this already.
[00:24:08] And if not, it plays very nicely into a business environment as well.
[00:24:13] So that's it.
