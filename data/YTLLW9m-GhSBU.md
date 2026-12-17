# 🚀 Upskilling Friday: OpenCode, GitHub PR Rules, Skill Stacks, PIC Microcontrollers and C

Rob runs a long upskilling session that uses OpenCode with Claude to set up global agent rules, GitHub CLI aliases, and branch protections with pull requests and squash merges. It builds a public personal learning plan with a skill stack, a 1 to 10 scoring scale, and a target role in HPC and machine learning systems development. It also covers job searching through networking and the case for learning assembly before C, including new repositories and a shopping list for getting started with PIC microcontrollers and the Gooligum tutorials.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Intro, stream plans, and Friday schedule
1:41 Why companies give time for upskilling
7:24 Falling behind and owning your career
13:50 Revisiting the learning repo with OpenCode
21:10 Pull requests, squash merges, and AI guardrails
25:22 Global AGENTS.md rules for OpenCode
29:04 GitHub CLI aliases and repo protections
39:40 Applying rulesets, signed commits, linear history
45:27 Claude Code Pro limits versus GitHub Copilot
56:27 What a personal learning plan is
58:39 Skill stacks and finding target jobs
1:05:01 Defining a 1 to 10 skill scale
1:12:34 Choosing relevant skills amid tech overload
1:22:55 Target role: HPC machine learning SysDE
1:30:09 What kind of company to work for
1:38:51 Interest in computer and electrical engineering
1:50:22 A mentoring story about computer engineering
1:57:58 The best question to ask in interviews
2:00:54 Scoring Slurm, Kubernetes, C, and assembly
2:08:54 Pairing a fun skill with an unfun one
2:20:01 Remote jobs, networking, and getting around HR
2:34:37 Reviewing and merging the skill stack
2:42:15 Gooligum PIC tutorials and a new repo
2:54:11 Why learn assembly before C
2:59:42 C under Python, PyTorch, and GPUs
3:11:22 A general C repo and learning tracks
3:20:14 AI-generated PIC hardware shopping list
3:31:23 Ordering parts and custom circuit boards
3:39:17 Wrap-up and where to follow along

`#upskilling #opencode #claudecode #github #cprogramming #microcontrollers #assembly #devops #hpc #techcareers #computerengineering`

## Category

Science & Technology

## Transcription

[00:00:00] Hey there, it's Rob. I am going to have a little upskilling session here. It'll probably be two to three hours long.
[00:00:08] I don't know how long the video is going to end up being.
[00:00:11] There's going to be a lot of pausing of the video where we talk about random things and go to the cooler, talk about biking, talk about, I don't know, coffee.
[00:00:20] Speaking of which, you like my coffee cup?
[00:00:24] Yeah.
[00:00:26] It's kind of dirty because it's instant coffee.
[00:00:29] Anyway, we're going to be doing some upskilling.
[00:00:32] So let's talk about like and subscribe.
[00:00:35] Yes, my chat is reminding me to say that.
[00:00:38] I took StreamAvatars off of the bottom right here.
[00:00:42] I used to have it running right here.
[00:00:44] If you want your little Pikachu down there, like doing battle, join me on Twitch.
[00:00:49] Plug for the Twitch channel, twitch.tv slash rwxrob if you haven't figured that out yet.
[00:00:55] and that's where I'm going to be. I am live all the time. A little bit of a schedule plug before
[00:01:01] we get into it too. So I'm actually going to put the schedule on the screen for two seconds here.
[00:01:06] There's like my work stuff, like it was meeting hell yesterday. Fridays, I'm going to be doing
[00:01:12] upscaling for three hours every Friday. This is something my work allows me to do. I blocked it
[00:01:17] out on the calendar at work and, you know, I still have a work computer on, so I'm available in the
[00:01:24] chat and I regularly check in for all of that. But that time has been allocated. This is not
[00:01:29] unusual. There are a lot of companies that do this. They allow you a certain amount of time,
[00:01:34] sometimes the entire day, to work on any of your pet projects. Google started this very famously
[00:01:40] and a lot of great things came out of it, including Gmail. If you consider that great,
[00:01:45] it came out. It's one of the many things. Google Maps also was a pet project that was invented
[00:01:51] during a Friday, you know, work on your own projects kind of day.
[00:01:55] So a lot of other companies in the industry and the tech industry at least
[00:02:00] have taken on this idea of upskilling or working on your favorite project.
[00:02:05] Upskilling is a fancy modern corporate term for, you know, learning new stuff.
[00:02:11] So figuring out what that thing is that you need to learn,
[00:02:15] that you have not been learning or you've fallen behind on
[00:02:18] and spending some time on it to catch you up. Now, it actually is pretty novel that companies have
[00:02:26] identified the need and given people time to do this. But at the same time, they've done it in
[00:02:32] exchange for giving you training dollars. So this is something that I've seen over 30 years, 35 years
[00:02:40] almost, that, you know, in the old days, they would send you to a $2,500 one week immersive
[00:02:47] training. You get a certificate no matter what. Everybody wins. And you came away with some
[00:02:53] really, really crammed education. And hopefully you can make it stick. That's a really bad way
[00:02:59] to learn, by the way. But that's how we used to do it. And then the money got short. So they pulled
[00:03:05] the money. And now, you know, it's absolutely unheard of to get a company to pay for you to
[00:03:09] go do training, even buy a book for you these days. They'll pay for you to go to a conference
[00:03:13] a lot of times, which is crazy stupid in my opinion, because conferences are a waste of time
[00:03:19] and money. You might be able to get a few ideas and meet a few people, but in terms of like dollar
[00:03:24] value for a corporation, conferences are a waste of time. And I generally don't do conferences at
[00:03:30] all unless I'm presenting. And it's on a topic that matters. You can find anything that you would
[00:03:36] ever find out in a one-off session in a conference in the tech world from a YouTube video or from a
[00:03:43] collaboration in a in a channel like rwx rob or any number of others there's a lot of other ones
[00:03:49] that'll help you understand what's going on in the industry so so this idea of having the time
[00:03:54] and for a while there they the companies were not paying for money they were not paying for you to
[00:04:01] go to uh any kind of training they weren't paying even for books for you to train and they also
[00:04:07] didn't give you any time to train. So you were stuck with this really hard situation where you
[00:04:15] had to make time on your personal time to keep up. And that became such a big deal. In fact,
[00:04:22] in the web development world, they coined a term called framework fatigue because the amount of
[00:04:30] progress in the web development world was so fast that people would finish a project in one
[00:04:35] framework and it was already defunct. There was already a new framework. This was all before AI.
[00:04:39] AI can totally keep up and modify things and just pretty much put every web developer almost out of
[00:04:45] a job these days, especially that area of technology. And then the corporations came
[00:04:52] around and they said, hey, it's time for us to give back some time to these employees so that
[00:04:59] they can keep up and stay here. We are, I don't mind divulging, we have somebody leaving our team
[00:05:09] because they don't like the technology and the stuff involved with the current job.
[00:05:15] And they are young, hungry, capable, and they can go wherever they want. And they did. They went to
[00:05:23] a very, very amazing place. It's not for the money. They went to a place that's super
[00:05:29] interesting where there's a lot of interesting research and focused on open source and Linux.
[00:05:33] And they made the career choice to move and go there, even though I don't know if they're
[00:05:38] taking any kind of cut and pay. I don't know that. But I just want to put it. So you don't
[00:05:42] have that possibility if you become stagnant, especially if you're my age. The reason it's
[00:05:50] so important for a guy like me to upskill is because if you don't upskill, you will get left
[00:05:56] in the dust. The young, hungry people who have better cognitive ability than you, they're faster
[00:06:02] at every level, they don't have the experience as you, but they have the drive, they have the
[00:06:08] physical prowess, they have the neurons, they have the ability to stay up all night, and they will
[00:06:13] pass you. And they will leave you in the dust, and then you have to make a decision whether you want
[00:06:18] to early retire at 50, which a guy did in this company, or you want to, you know, try to keep up.
[00:06:25] Or if you work for a big, slow-moving, horrible company, you can rest on your laurels and maybe
[00:06:31] move into management where you don't have to deal with the technology and the engineering anymore.
[00:06:35] You just create, you get yourself a pocket engineer who's young and hungry, who doesn't
[00:06:39] mind giving you all the credit. And then you sound like you know what you're talking about
[00:06:43] by talking to the pocket engineer. How do I know that's a thing? Because I was the pocket engineer
[00:06:48] as a young person, too many, many a senior engineer, a senior management person.
[00:06:54] and they would call me in as the SME for job interviews and project things. Like,
[00:06:58] what do you think of this? And I'm like, and they wouldn't say to anybody else that I was the one
[00:07:02] doing it, but they got all the credit. That's called meritocracy. That's what you want to be.
[00:07:06] And you don't become that guy or girl unless you are constantly keeping your skills up.
[00:07:13] And that means being vigilant in using your corporate given HR rights, in this case,
[00:07:23] to upskill yourself.
[00:07:24] I'm a little bit, if I sound a little bit
[00:07:28] charged up right now about this,
[00:07:29] it's because I have spent the last six months falling behind.
[00:07:32] And I was the first one on the team
[00:07:35] to use GitHub Copilot to actually upgrade
[00:07:40] a 30-year-old Perl code base
[00:07:43] and to integrate it with some new stuff.
[00:07:45] And I was the first on our team to do that.
[00:07:47] And everybody else was talking bad AI, bad AI.
[00:07:50] And then they secretly, I just found out today,
[00:07:53] or yesterday, they secretly founded a back channel chat called OpenCode Coalition where
[00:08:04] certain members were invited. This happens all the time in corporate worlds. They created a
[00:08:09] back channel chat where everybody collaborated on getting OpenCode working and caught up. And they
[00:08:15] did all of that and they passed me in their use of AI while I was busy dealing with all of this
[00:08:23] pearl crap. And I was busy putting out fires from stuff that should have been delivered six months
[00:08:28] ago. But they called me in because they call me kind of the closer or the finisher because I
[00:08:33] deliver stuff like when it needs to be wrapped up and I need to bulldoze through the problems.
[00:08:38] And that's a good reputation to have. I don't mind having that. But what happened to me is that I
[00:08:44] ended up being pigeonholed as the guy who can do all the old stuff and move it forward. And then
[00:08:51] I got stuck. I got stuck. I didn't even touch Kubernetes for six months. That's what I'm hired
[00:08:58] to do. And I didn't do any of it. I didn't code any Go. I was just coding Perl and Bash the whole
[00:09:03] time. And my GitHub copilot was kind of starting to show signs of age. It wasn't really keeping up.
[00:09:10] was being stupid even though I was using Cloud Opus. And so then I was like, okay. And so last
[00:09:15] week, this other emergency got taken care of. And so I'm like, I said, no, I am going to take back
[00:09:21] that time. And so I started cleaning up my dot files. And ever since that time, I've sworn to
[00:09:28] myself as of today that I am not ever letting my skills fall behind again. That means, you know,
[00:09:38] I will bring it up and I will talk about this openly that if I don't get four hours a week
[00:09:46] on the clock, on the clock to be able to work on this stuff, then no, I'm not doing it. And I could
[00:09:55] easily go someplace else. But you know what? You can't walk someplace else if you get pigeonholed,
[00:10:00] work on all the legacy crap. Everybody else passes you. Now they need to do a budget cut.
[00:10:05] and because you've been working all that stuff and you haven't been pushing back and keeping your
[00:10:08] skills up, you're now not employable anymore. So now you're most likely to be cut and you're
[00:10:13] also most likely to not be able to find a job again. This is what I'm telling you. Take
[00:10:17] responsibility for your own career because no one else is going to do it. Nobody else out there
[00:10:24] gives a shit about you except for you. There. They can say all they want. They can mean it
[00:10:33] from the heart, but when it comes time, when it comes to crunch time and someone else's performance
[00:10:38] review is going to be hit because they can't deliver and you can deliver, they got no problem
[00:10:44] sacrificing you. And why is this rant for? This rant is because I want other people to hear it
[00:10:53] so that they make time for upscaling on Friday. Zach, are we clear? Are we clear on that? All right.
[00:11:02] So I need to do that to help other people understand because occasionally somebody's
[00:11:08] going to watch this video and I need to, that's why, you know, are we cool?
[00:11:13] Ivan the Raging Python.
[00:11:16] Somebody with the name Ivan the Raging Python is asking me the question,
[00:11:21] and why are you ranting again?
[00:11:23] Can we get back to doing something, please?
[00:11:30] All right. So, so, so we need to make, we need to make, we need, we need to make a, I'm just,
[00:11:38] you know, I'm just rolling. So I, I'm sorry. I did get a little ranty there, but this is obviously
[00:11:44] it's a sore spot for me. Not just, not just recently, but over my entire career, over my
[00:11:49] entire career, I have learned that if you do not stick up for, for yourself and it's learning
[00:11:56] opportunities, you will not get them. You will be forced to do things and work on the weekends and
[00:12:01] sacrifice yourself. And the people that are in charge of you will feel horrible, but they still
[00:12:07] have to do it. So you just say no. And if you keep your skills up, you just walk away. You just walk
[00:12:12] away. You walk away and you go get a better job someplace else. I don't know if that's still true
[00:12:18] for me today, but I'll tell you what, what are the number one skills? Let's actually do this.
[00:12:23] what are the number one skills you need to learn in order to, or I'm going to write this. I don't
[00:12:30] know which, I don't know where to actually write this. What are the skills that I need to keep up
[00:12:34] that are the most important skills for me to get a job elsewhere and also do well on the current
[00:12:41] job? So that's the question we need to answer right now. What are the skills that I need to
[00:12:48] keep up and improve upon in order to stay learning how to learn. We've talked about that. That's a
[00:12:56] given. And the short answer to learning how to learn is just make stuff. Make stuff and do stuff
[00:13:04] and you will learn in the process, especially if you've got an AI to help you learn through it.
[00:13:09] Hamming Friday. Yeah. From day to day task to focus on the big picture. Yes, that's exactly
[00:13:16] that's exactly what Friday is for. And it sounds like you just joined us. So that's what I've just
[00:13:24] talked about for the last 20 minutes. This video is going on YouTube. So you can always go back
[00:13:28] and review the video on YouTube, which will be fully transcribed in rwxrob slash videos.
[00:13:32] Eventually, that'll be searchable. And it will have chapters in the video that'll be posted
[00:13:38] tomorrow, if not tonight. Okay, so that's coming. But we do need to, I do need to set up something
[00:13:45] that is called, and I have let mine go. In fact, we should probably make a repo just for this.
[00:13:50] I need to look at my repos. Let me just look at my repos for a second.
[00:13:59] Can I start over? So I'm looking for anything that is related that I have kept. There's my
[00:14:10] rbx learning from oh here it is i already have one okay i forgot i had one so let's talk about
[00:14:16] what that is so i'm gonna do that clone learning and that's gonna bring in my learning thing and
[00:14:23] it puts me in here is this public uh juice repo view it is uh learning professional learning
[00:14:35] plan, stuff to learn, open code, bwrapbeads. Okay, so yeah, I did open this the other day.
[00:14:40] We can do this and open it in the web really quick because I want to see if it's private.
[00:14:46] Oh, that's public. Okay. I don't mind people seeing what I'm planning on learning. So I guess
[00:14:52] if you want to follow along, you can go to rbxrobslashlearning. I'll keep this public.
[00:14:55] Go ahead and star it, you know, whatever you want to do there. So I actually need to add a
[00:15:05] couple things here really quick. Let's open code this. Can you add the normal sponsorship stuff
[00:15:12] and some sort of invitation for engagement to start it and to mention something on the
[00:15:21] read me about it being also captured in YouTube videos and available from the
[00:15:34] videos repo for searchability and link to the schedule making a note that is
[00:15:41] generally on Fridays all right so it's gonna take a little while for the agent
[00:15:50] worked on this. I am using OpenCode using Cloud Agent, which is Cloud Code Pro, which is $20 a
[00:15:58] month. I recently found out that you can actually use ChatGPT from the regular $20 subscription over
[00:16:07] the phone, and you can actually use it with OpenCode, which will encapsulate it and use it.
[00:16:13] However, I did talk to somebody who knows a lot about this stuff from our team who said that you
[00:16:20] have to be careful of that because that method of using it is not their preferred method and
[00:16:25] therefore you might end up getting blacklisted for using that. I don't know how much legitimacy
[00:16:31] is there is to that concern, but I want to make sure that's not true before I do that.
[00:16:36] One of the reasons that that's interesting to me is because ChatGPT is better at other things
[00:16:43] and having that model, the OpenAI models and stuff available might be better.
[00:16:51] But from my perspective, I've been using OpenCode.
[00:16:56] I've been using GitHub Copilot for last year to use the Cloud Opus models mostly.
[00:17:04] Opus is on it, sometimes Haiku.
[00:17:06] And those are the only models I've really been using and have been encapsulated through Copilot.
[00:17:12] So once I learned that OpenCode is able to use the installed Claude Code Pro agent,
[00:17:20] I was all on board with that because I'm a huge fan of OpenCode now.
[00:17:26] It's just absolutely amazing.
[00:17:28] It lets you write your own plugins.
[00:17:30] It lets you add in your own encapsulations.
[00:17:33] It's absolutely vendor-independent.
[00:17:36] If you're not using OpenCode, you really need to consider why you're not.
[00:17:40] It's also the official corporate direction, which I learned about a month ago watching a thing about that.
[00:17:47] We had kind of competing teams even within our company because we had the GitHub co-pilot people pushing.
[00:17:53] And then we had this big announcement and this big presentation from the OpenCode guys.
[00:17:57] And so that's where I'm coming from, from the choice to use OpenCode.
[00:18:03] There are lots of other things out there, and this is usually the point.
[00:18:06] If you have something that you think is better than open code and you would like to justify it, please put it in the comments below.
[00:18:11] If you disagree with what I'm saying, please let me have it down in the comments.
[00:18:16] I love it.
[00:18:17] It's also really good for the algorithm.
[00:18:18] So, you know, whatever you want to say, if you can put a comment on this video, that will pump the video up a little bit.
[00:18:24] I hate that I have to say that, but that's how it is.
[00:18:27] Yeah.
[00:18:29] Yeah.
[00:18:31] Yeah.
[00:18:32] So let's see here.
[00:18:36] Okay, so it went ahead and finished.
[00:18:40] Look at your current schedule link and how the repos work.
[00:18:43] Added the sponsorship piece of the invitation
[00:18:45] to engage in the notes on the video.
[00:18:46] Nothing is committed and pushed.
[00:18:48] Invitation at the top, it asks readers to open an issue.
[00:18:51] Okay, put all this in a PR, please,
[00:18:58] so I can review it publicly.
[00:19:05] Please don't see what it is.
[00:19:06] Like and subscribe if you want more of this content.
[00:19:10] Apparently you're supposed to say those words
[00:19:12] to pump up engagement.
[00:19:14] The algorithm actually promotes you if you say those things.
[00:19:17] I don't know if that's a myth or not.
[00:19:19] Change treats agent skills.
[00:19:22] Use a Socratic method as an AI agent.
[00:19:24] Prepare for spotting gaps in what you know
[00:19:27] of learning something new.
[00:19:29] Really?
[00:19:30] Very cool.
[00:19:31] I'm gonna put you, I'm gonna right swipe you
[00:19:34] on my Nomad IRL app and puts you into my saved folder.
[00:19:39] Do you realize there is not a single IRL app
[00:19:42] of any kind that allows you to do that?
[00:19:45] That allows you to save relevant important chats
[00:19:48] to a review later list?
[00:19:51] There is a Nomad IRL.
[00:19:53] Stay tuned for Nomad IRL.
[00:19:58] Coming to a store soon.
[00:20:02] I couldn't resist, I could not, I could not resist.
[00:20:07] Okay, I opened the report request, let's go.
[00:20:08] Report request one.
[00:20:10] How you doing keyboard?
[00:20:12] Beginner build the necessary skills
[00:20:14] and infrastructure for DevOps engineer.
[00:20:15] Nope, this is not the place.
[00:20:17] That's tomorrow, okay?
[00:20:19] This is not the place for beginners,
[00:20:21] this is stuff for veterans, okay?
[00:20:23] So upskilling is me focusing on getting good fast.
[00:20:26] I'm on the clock, I'm literally being paid to do this.
[00:20:29] So I might say one or two words to beginners,
[00:20:32] but most of those words are going to be come back later.
[00:20:35] Come back for Hacking Ops on Saturday and Sunday.
[00:20:40] So Saturday is Hacking, which is Ops System Administration,
[00:20:45] but we're calling it Hacking because it's fun.
[00:20:47] And then 2D Game Dev and web development,
[00:20:52] applications development, web development--
[00:20:54] I said that twice--
[00:20:55] is going to be on Sundays at 10:00.
[00:20:59] So right now, I have to really focus on this.
[00:21:02] So, mine reflects, thanks for the follow.
[00:21:05] Okay, so, here we go.
[00:21:10] It merges the sponsorship in videos branching domain.
[00:21:13] All right, so let's click on, I already clicked on it,
[00:21:15] let's go open it.
[00:21:16] All right, so this is when I had the agent make me a PR.
[00:21:19] A PR is what's called a pull request,
[00:21:21] which summarizes all of the changes for you.
[00:21:23] When you use AI, it writes these really nice things,
[00:21:26] and in my place of business,
[00:21:28] we actually have merge protections on,
[00:21:30] so you can't even merge anything into a repo
[00:21:32] unless it has at least one review, or sometimes two.
[00:21:36] That is a normal way to do this.
[00:21:38] If you're wondering how work actually happens safely,
[00:21:40] that's what happens.
[00:21:42] The main branch, which is the one I'm on now,
[00:21:44] has merge protections on.
[00:21:45] Nobody can commit to main directly, ever.
[00:21:48] I have that enabled for lots of my repos,
[00:21:51] because it's just faster.
[00:21:52] If the repos are your own, there's
[00:21:54] not going to be anything going on in private repos,
[00:21:56] repos that are learning-based, and all that stuff.
[00:21:59] But I did want to show you how the use of a PR,
[00:22:03] even in your own stuff, is good.
[00:22:05] Because what it does is it saves you from your AI.
[00:22:10] So if you're using your AI without a lot of guardrails,
[00:22:14] one of the guardrails, the best guardrail to have
[00:22:16] is to put everything into a PR.
[00:22:17] And you can actually put a rule in your agents and defile
[00:22:19] so that everything goes through a PR.
[00:22:22] It doesn't ever do an automatic commit.
[00:22:25] It will eventually learn that you
[00:22:26] like committing things automatically.
[00:22:28] and sometimes it'll start doing it automatically,
[00:22:30] and you really don't want that to be happening in a repo
[00:22:33] where there's something significant that it could break
[00:22:36] 'cause you'd have to roll back commits and stuff,
[00:22:37] which are a lot easier with AI, but still.
[00:22:40] So this actually added my funding links,
[00:22:45] primarily on GitHub, and added a summary to the README file,
[00:22:50] and actually it did not, but it didn't merge it,
[00:22:52] so it's all in the PR, which is listed here.
[00:22:56] It created the whole thing.
[00:22:59] I didn't have to write.
[00:22:59] Just creating that PR would have taken me 10 minutes at the least.
[00:23:04] Which word is I'm menting about X's?
[00:23:08] This morning.
[00:23:09] Pretty much any other time.
[00:23:13] Especially when I'm on my bike.
[00:23:15] How you doing, Knights?
[00:23:17] How you doing, Knights?
[00:23:18] Looks good.
[00:23:21] Looks good, Merge.
[00:23:24] So it's just an extra step.
[00:23:26] so you can actually see really quickly.
[00:23:28] And by the way, there are ways to do this in the terminal,
[00:23:31] but just reviewing a PR by looking at the files changed
[00:23:36] in the graphic browser is way, way, way, way faster than that.
[00:23:41] And if you go to see a merged PR, you can do that.
[00:23:44] Now, a lot of times when I'm reviewing a thing like here,
[00:23:48] there's a squashed and merged.
[00:23:51] And now, I've noticed that my PRs are not
[00:23:53] getting squashed and merged.
[00:23:56] Generally, you want to default to squash or merging because, in my opinion, we do it at work,
[00:24:02] it puts a lot of tiny incremental commits into a single squash that has a merge that has all of
[00:24:09] that. So you can roll all of those changes back at once and it allows you to commit much more
[00:24:13] frequently. Hey, Bell, how you doing? Are there people's PRs? Yeah. So another thing about PRs is
[00:24:20] make sure they're small. If you get too big a PR, you don't get any people to review it. And even
[00:24:25] And if they do review it, they're going to miss stuff because they're going to just blank,
[00:24:28] you know, carte blanche the thing.
[00:24:29] So you want to make PRs very specific, very, you know, one item thing.
[00:24:34] But the commits, you should be committing every single teeny tiny individual change
[00:24:41] to that draft PR as you're doing it because then people can watch your development while
[00:24:46] you're doing it.
[00:24:46] They can go watch your draft PR and they can see the changes you're making as you're making
[00:24:50] them if they want to review in advance to keep you on the track.
[00:24:54] And then once the PR is ready, you can mark it as review.
[00:24:56] You can put somebody else on it.
[00:24:57] You can invite them to the review, or people can find it and go do the review.
[00:25:00] And they can say, hey, I want this or that, or I don't.
[00:25:02] And they can change it.
[00:25:05] You can change it.
[00:25:05] It gets pushed to the branch of the PR.
[00:25:07] Those additional commits, the wording of those commits doesn't matter.
[00:25:11] You don't have to use fancy commit language because you're using AI, first of all.
[00:25:16] And two, it doesn't matter because all of that's going to go as comments in a single
[00:25:20] PR merge.
[00:25:22] So, you know, I need to figure out how to add a general rule to my OpenCode agents with regard to repos, and I do not know how to do that.
[00:25:32] In fact, I'm going to go ahead and ask, how could I make it so that every single interaction with OpenCode on this machine automatically draws from the same rules from a parent agents.md file,
[00:25:50] such as thou shalt always make a PR for any merge
[00:25:55] and every repo should have main branch protections enabled
[00:26:02] and squash and merge should be the default.
[00:26:21] Yeah, you know what mine reflects good to see you
[00:26:23] Thank you for coming
[00:26:29] I'm so bad. I like how you doing I do that thing right in that very American thing
[00:26:35] Put the rules in a global file config open code agents which open code loads alongside what today? I learned I did not know that was a thing
[00:26:50] You don't have one yet. Okay, okay, okay. This is a dot files thing. Where's my dots?
[00:26:53] All right
[00:26:56] There is a global you've you figured it out
[00:26:58] QB. Yeah, you found it
[00:27:01] Uh-huh
[00:27:03] Okay
[00:27:05] Okay
[00:27:18] This is
[00:27:20] Local guards add permissions doc permission to your open json doc
[00:27:24] action shell research dhpr merge
[00:27:27] What this is cool stuff. I'm learning a lot right here
[00:27:32] These match the command text so plain get push on main gets through. Oh
[00:27:37] My god get it before speech we pull out only squash emerging which effectively makes it a default get repo owner enable squash emerge
[00:27:48] "Then, protect the default branch with a real set."
[00:27:53] Yeah.
[00:27:54] "Before applying an ever automation, your video scripts such as white team or rich commit
[00:27:59] straight to the current branch with main protection."
[00:28:04] "Those commits can't be pushed from main, so you might exempt that repo."
[00:28:10] "On games for your personal plan, real sets aren't enforced on them."
[00:28:16] Really?
[00:28:18] I don't have GitHub 3 personal plan. I have Pro. It's not Copilot Pro. It's GitHub Pro.
[00:28:24] Agents using the admin.ghlogin could remove a real set.
[00:28:29] A token without admin prevents that. Learning that no real sets still allows
[00:28:36] emerging methods. I merged PR number one with the emergent.
[00:28:39] Yeah, I start with steps one and three using small scripts in .bin for step threes.
[00:28:49] I'm not in the right repo for this. I was going to do this all from the .files repo,
[00:28:58] but I'm going to keep doing this. I'm going to turn this on now. How much of this can be put in the
[00:29:04] the ghconfig, so I recently added a bunch of scripts that I had to use GitHub commands
[00:29:16] in a certain way, like GitHub repo create, as subcommands in the GitHub command by adding
[00:29:25] them to ghconfig, and that covers this base pretty well.
[00:29:33] "Most of the repo set up can be done from config, ghconfig.yaml as aliases."
[00:29:38] Yes.
[00:29:39] But none of it applies automatically.
[00:29:40] GH's own settings cover things like editor, pager, and protocol with nothing more for
[00:29:46] merge, blah, blah, blah.
[00:29:47] Squash only merging as an alias that sets it, or it supports repo settings in GitHub.
[00:29:55] Yeah, so I want to make an alias for GitHub, because I use ghrepo create all the time.
[00:30:04] And if I make an alias that includes dash, dash, no squash, blah, blah, blah, then those
[00:30:08] things will be set by default.
[00:30:11] Branch protection is an alias that sets it, yes.
[00:30:14] Repo rule seven GitHub, yes.
[00:30:16] Squash, when you merge from CLI, as an alias, gh squash, yes, yes, dash, dash, dash, dash,
[00:30:24] Squash when you merge from the CLI.
[00:30:27] It shouldn't be jhsquash, though.
[00:30:29] I mean, yeah, it could be, actually.
[00:30:35] jhsquash would be a squash emerge, and then that would go in.
[00:30:38] Because you can make it so that if any approved,
[00:30:41] once the PR is approved, it gets squash emerged automatically.
[00:30:44] But you don't always want that.
[00:30:47] So having a jhsquash command is still relevant.
[00:30:49] Only when you use the alias.
[00:30:50] Always make a PR, no.
[00:30:53] The rule set blocks other routes.
[00:30:55] Agent's identity tells the agent.
[00:30:56] Oh, okay.
[00:30:58] For now, this blocks other routes.
[00:31:02] We don't want to do that.
[00:31:02] Okay.
[00:31:03] These would go under your existing aliases.
[00:31:06] Squash would become PR merge, squash, delete branch.
[00:31:08] Yes.
[00:31:10] Hell yes.
[00:31:10] Protect becomes, damn, look at what it's doing.
[00:31:16] JS repo view, JSON with owner.
[00:31:18] JS repo edit the repo.
[00:31:20] Enable squash emerge.
[00:31:21] JS repo edit.
[00:31:23] Enable Squash Merge, Enable Merge Commits, Enable Rebase, Enable Rebase Merge, wait, what?
[00:31:29] Do we want to allow Rebase Merge and Squash Merge? Probably not.
[00:31:36] Delete branch on merge, GH API Repos Rulesets, silent, EOF name, Protect Fault, Target, Branch Enforcement, active.
[00:31:45] I could put this on any branch.
[00:31:49] A ref name, include the default branch, exclude blah, rules, rules, type deletion, non-fast-forwarding, pull request parameters, required approver, I don't need required approvers, because it's just me, if I wanted to add required approvers to a special directory like Bonsai, I could do that, dismiss still reviews, I haven't run any of these yet, new repos, ITPS protect separate from GH new, yes, yes, yes, yes, a million times yes, your GH new creates an
[00:32:19] empty repo and the PR requirement could block its first punch, so run jsprotect after that push.
[00:32:26] Running it twice, this only creates a rule set. The second one should fail the duplicate. Okay.
[00:32:32] Other machines, aliases, follow your dot repos, config jsetup. Yep. I can put these aliases,
[00:32:39] the global agents, and it's set up into your PR on the dot if you want. Show me, actually,
[00:32:47] yes add all this to dot but as a pr so i can review first
[00:32:58] all right so we got a couple prs going well this was me kind of deciding what i wanted to learn
[00:33:06] first and uh uncovering some stuff that i can can do that are going to help my branch protections
[00:33:13] one of the greatest things about this is these are things that i can never remember
[00:33:17] so like when we make new repos at work and stuff which we do pretty regularly a lot of these things
[00:33:25] get omitted and having it you know this dot files that I'm working on is the same dot files that I
[00:33:31] use at work I pull it down I make all my changes at home on my own system so there's never a
[00:33:36] question about you know IP ownership because if you technically if you change anything even in
[00:33:41] your local personal dot files on a company machine company then it becomes a property of the company
[00:33:47] and uh if you don't believe me watch silicon valley the last season of silicon valley
[00:33:53] where he does that one thing and loses all of his patents um so
[00:33:59] okay i opened the pr on dot for your review i haven't merged okay let's open that up
[00:34:06] and we'll go straight to let's see uh open ages rule for blah squash squash squash like the
[00:34:13] summary. That's nice. So there's a merge pull request, right? This is what I'm talking about.
[00:34:17] You see, squash and merge is what you normally want to do, but these other ones, because they're
[00:34:21] allowed. And there are reasons you would want to use them, but I don't want to get into it.
[00:34:24] But I don't want to do that on accident. The main reason I don't want to do it is because I don't
[00:34:32] want a really crazy commit history. Because I think it's more important that you commit frequently,
[00:34:37] small little things that will make you feel happy, and you can even push those commits
[00:34:41] because they're associated with the PR,
[00:34:43] and so they're saved.
[00:34:44] So if your computer loses power or dies or anything,
[00:34:46] you don't lose your work.
[00:34:47] You don't have those commits just locally,
[00:34:49] and then they're all upstream.
[00:34:50] And then you can go upstream, and you can look at it.
[00:34:53] Other people can monitor it because it's being in draft mode.
[00:34:55] And then when everything's fine and dandy,
[00:34:59] you can do one squash and merge for the PR,
[00:35:01] and that will ask you to, like,
[00:35:03] it'll actually delineate all the commits as line item bullets,
[00:35:06] and then you can clean that description up
[00:35:08] and have a single description for the entire PR.
[00:35:10] or you can have your ai help you do that then then when your commit history shows you may have had 50
[00:35:15] commits on a single pr which is still a pretty big pr depends on how big the commits are
[00:35:19] and then and then but but as far as the pr is concerned that shows up at the end of the day
[00:35:23] with the squash emerge has one commit to the branch and that branch is you know that that
[00:35:28] commit has got all of the the tiny little things in it so we already reviewed that we looked at that
[00:35:35] one. AI GHC, copilot with agents. They added a GHC, did you see that? Yeah. That's new.
[00:35:51] Global rules. Okay, config open code agents. These apply to every open code session on
[00:35:58] the machine. This file lives in the dot repo at blah, and it simply came to place by blah.
[00:36:03] edit here uh get getting get a never commit or push directly to main uh we're going to branch
[00:36:10] and open a pull request um this is going to affect my my video editing for sure but
[00:36:19] i can add exceptions i wonder how we can add exceptions i don't know how well it's better
[00:36:26] that we overly enforce this and then poke holes in the policy, then do not. Merge only
[00:36:33] through a pull request using Squash. Geri merge Squash and only when you ask to. When
[00:36:40] creating a repo run gis protect owner, after the first push, if you want to enable Squash
[00:36:45] and put merge only, if an existing repo will actually send you to say so, do not change
[00:36:50] without asking yeah that's perfect most important language of AI to learn is
[00:37:00] markdown config open code setup agents config cases is a setup script that I
[00:37:10] had from originally open code global rules what is this is this the actual
[00:37:17] one. Oh, it added more. Wait, what? Config open code agents.md. What is this one? Oh, this
[00:37:25] is the local agents file in .files. Rules for every open code session, live, and open
[00:37:29] code. Consimlink to blah, blah, blah. Keep them on reviews game. Open code generics. Github
[00:37:38] shortcuts, the github aliases, r, jh new, jhls, jhdel, jhai, jhmood, jhsquash, and jhprotect.
[00:37:45] got it it looks good to me so I could at this time at this juncture I could
[00:37:57] submit a review and say I approve oh no I'm the owner so I can't why am I not
[00:38:08] getting the, oh, here we go. I can actually merge it here. Yeah. We haven't actually got our new
[00:38:18] commands enabled yet, so. Did it change it locally? If it changed it locally, it's already been
[00:38:26] simlink, so it's probably available. I'm not going to risk it. I'm going to go ahead and do a squash
[00:38:29] emerge. And there's really nothing, there was only one commit, so it just uses the last commit as
[00:38:37] the main commit. If it's multiple commits, this is, I think, the last one, and you should probably
[00:38:43] fix it. Or you can do this. Looks good. Merge. And it will do all that for you. It will actually
[00:38:54] create a better title and everything. Watch. So this is what it would have done, right,
[00:39:01] if I had done it. But now, if I look at the commit that landed because of it,
[00:39:07] uh this is what it's verified everything this is actually what landed but look at how much
[00:39:14] better the description is so it actually cleaned it up but it's you know that's the one we just
[00:39:23] we just we just validated okay so we're good on that uh wait is that open oh no this was on
[00:39:33] learning okay that's a different one so yeah all right now I haven't run JS
[00:39:40] protect any repo learning would be a good low risk one for says yeah just
[00:39:47] protect our ranks learning it changes that repos merces as a real set
[00:39:52] well let's do this I'll go back to learning CDD CDD is learning CDD traverses
[00:40:02] tree and caches it once it finds it so it goes to the right place without using cdpath which is
[00:40:09] problematic for reasons i put in another video um all right so we're going to read me here
[00:40:15] um so i'm going to do is it ghrepo protect or is it just gh protect can we just do
[00:40:23] your text and have it assume the current run yep out of x repo and um
[00:40:32] gt repo view w
[00:40:36] i'm already there but i just wanted to show you so i'm going to open this up and look at it so now
[00:40:44] we're public uh merge request is in we well we won't know until we do our next commit and push
[00:40:53] So, I mean, I could go in the settings to show you.
[00:40:56] This is what it does.
[00:40:58] So it, rule sets, you'll see branch protection default,
[00:41:03] use pass key, no.
[00:41:05] Use branch protect default.
[00:41:07] So it added all this, by the way.
[00:41:08] This is a pain in the ass to add.
[00:41:10] So it went in and found the right setting.
[00:41:14] I'm just showing you so you know how to do it without AI.
[00:41:18] So it went in and made a rule set
[00:41:19] and then applied the rule set to the repo.
[00:41:22] and it created as active.
[00:41:23] It says it's sent to the default branch.
[00:41:27] You can add multiple branches here.
[00:41:29] Restrict deletions, require pull requests before merging.
[00:41:32] That's the one we turned on.
[00:41:35] Block force pulls is pushed on.
[00:41:36] There's code check statuses and all this stuff
[00:41:45] that you don't really need in the age of AI.
[00:41:47] If you want to put linters and stuff like that
[00:41:49] to block bad commits, you can.
[00:41:52] Require sign commits, that should be required.
[00:41:55] I'm gonna put that add on there.
[00:41:58] So we missed that, I'm glad I checked it.
[00:41:59] Add required sign commits to the global protections.
[00:42:06] All right, so while that's working on it,
[00:42:13] I'm gonna turn this one on.
[00:42:15] Require deployments to succeed, require linear history.
[00:42:18] This prevents commits from being pushed to matching refs.
[00:42:22] So you actually want a linear history.
[00:42:26] So people can't put things out of order.
[00:42:30] Yeah.
[00:42:37] We want a linear history.
[00:42:48] Also, add require linear history, please.
[00:42:49] It's noon.
[00:42:55] Yay.
[00:42:57] Yep, I started early.
[00:43:01] Restrict creation is the only allowed users
[00:43:03] with bypass permissions to do that.
[00:43:05] Restrict updates.
[00:43:06] Just update matching graphs.
[00:43:08] Where's the one that requires that you get
[00:43:17] Automatic Request Copilot Review.
[00:43:19] This is, some people like that.
[00:43:22] I don't use that at all because I use AI on the command line
[00:43:25] so I don't need it, it's a waste of time.
[00:43:27] Especially since Copilot sucks for doing it.
[00:43:29] Add Required Linear History to PR, blah,
[00:43:33] since it was still open.
[00:43:34] And now covers both signed commits and linear history
[00:43:38] and it's a merge.
[00:43:39] JS Protect now adds Required Linear History
[00:43:41] and the Global Agents mentions it.
[00:43:44] Merge commits can't be pushed to the default branch.
[00:43:46] This fits this question only setup.
[00:43:47] Yeah.
[00:43:56] Check passes.
[00:43:57] After you merge it, pull dot and blah.
[00:44:01] After you merge it, pull dot and run protect.
[00:44:03] I'm going to have both rule sets.
[00:44:05] Oh, shit.
[00:44:06] What else?
[00:44:12] I'm trying to decide where the-- where's
[00:44:14] the one that says it requires you to have reviewers. What is the
[00:44:24] ruleset to require at least one reviewer? Don't add that, but which one is it?
[00:44:30] This is not a server file. It's a setting on the pull request rule that already has
[00:44:40] require approving a review count because currently zero reviewers have
[00:44:45] been setting it to one would setting it to one include me as the owner or is that
[00:44:58] going to require me to get somebody else to do it
[00:45:06] Uh, you need somebody else. Yeah. Okay. Leave it zero then. Thank you.
[00:45:11] Alright, so...
[00:45:18] So, this is asking me if I want to merge it, and I'm like, merge.
[00:45:23] So, I'm not going to bother because it's just faster to do it this way.
[00:45:27] I have not topped out my tokens from CloudCo Pro.
[00:45:34] There's a five-hour, I've hit my five-hour window several times.
[00:45:37] I haven't hit my week limit, but I've hit the five-hour limit.
[00:45:41] And I like that.
[00:45:44] I think what CloudCo Pro does, I don't know this, but I think what it does is it takes
[00:45:50] that $20 and it basically says it divides up the token allocation per five-hour segments
[00:46:00] across the entire month and week.
[00:46:04] and the reason if that's true I would if anybody knows the answer to this please put the answer in
[00:46:12] the comments because this is very important because if that's true then the idea of getting
[00:46:18] your best bang for your $20 bucks per month is that you need to work using AI every five hours
[00:46:31] because once that five hour window passes, I'm not sure if it's, it's like, it's like that,
[00:46:41] that time off that you get, that gets reset at the end of the year and everybody crams it into
[00:46:45] the last part of the year. And I think I, I don't know this. I would like to know this. I think that
[00:46:53] to offset that, what they're trying to do is distribute those little, oh my God, I didn't
[00:46:59] use my time across the entire month. And if they have, that's absolutely brilliant. It's brilliant
[00:47:05] from a business perspective and it's brilliant from a distributed load perspective because that
[00:47:11] fundamentally encourages users of their product to find something to do with the product every five
[00:47:18] hours or every week or whatever the thing is. I don't know that that's true. I don't know that
[00:47:25] you can wait, well, I absolutely know that if you try to wait until the last day, right? If you try
[00:47:33] to wait till the last day with Clockwork Pro before it flips over and you get a new allocation
[00:47:38] for the month, if you try to use every one of your tokens in that day, you will fail because you will
[00:47:46] burn all of your token budget for that five-hour period in an hour. So let's say you very, and this
[00:47:54] is not the same as GitHub Copilot at all. And this is why I'm noting this because I've already
[00:48:01] hit this limitation with Cloud Co Pro a few times and it did not work this way with GitHub
[00:48:10] Copilot. I'm still learning about the business side of Cloud Co Pro because I bought it a year
[00:48:14] ago and didn't use it until recently because I thought I was going to use Copilot because I
[00:48:18] could use Cloud Opus through Copilot. And I was like, why did I buy Cloud Co Pro? I feel like an
[00:48:21] idiot. I made a video about it, which I've since pulled down because it was completely wrong.
[00:48:25] And now I'm a big fan of Cloud Code Pro and just pay for the subscription because you don't
[00:48:30] actually have to use Cloud Code. You don't even have to see the JavaScript or the crappy
[00:48:33] because Open Code kind of hides that from you. And so now I'm dealing with the limitations of
[00:48:41] token usage on Cloud Pro. And I'm trying to get my head around that. And I've already hit,
[00:48:49] Because I was doing my video editing, I was hitting a bunch of limiters, including the
[00:48:52] API limit from YouTube, but one of them was every five hours, I would hit my token limit
[00:49:00] for Clockwork Pro, and I was just doing basic stuff with Sonnet.
[00:49:08] And there was a time when I was using Github Copilot for the Nomad IRL project, I spent
[00:49:18] over $5,000 in tokens for over $50,000 for this software, 80,000 lines of code. It's pretty
[00:49:24] remarkable. I'm really amazed with it, what you can do with that stuff. But I learned a lesson
[00:49:29] that in that, I could burn as many agents and tokens as I wanted to before that flip over time.
[00:49:41] And I imagine that's why they ended up shutting GitHub down. They had no way to throttle anything.
[00:49:47] And during that time, I made a lot of videos about this.
[00:49:49] I made a lot of videos about this and I predicted it
[00:49:51] because they were opening the gates
[00:49:53] for people to use the biggest models
[00:49:55] and they had no way to throttle it.
[00:49:57] And so they've had to shut down all of it.
[00:50:00] They blocked all new accounts.
[00:50:02] They put cap dust.
[00:50:05] If we didn't, you know,
[00:50:06] even they added new arbitrary caps out of nowhere
[00:50:09] because they had no way of throttling the load
[00:50:14] of all these people discovering this new technology.
[00:50:15] and it tanked GitHub. GitHub last year demonstrated its absolute failure to manage the insane amount
[00:50:26] of demand around these products, not to mention the fact that it has to buy time on Clod to provide
[00:50:34] the Opus model, which is just getting passed through to Clod. So my takeaway over the last
[00:50:40] year with regard to coding service offerings with AI, namely Anthropic, GitHub, which does not have
[00:50:51] their own offering. I mean, it's just not even worth mentioning. And, you know, ChatGPT. My
[00:50:58] takeaway from that is that Anthropic is hands down the coding leader. The technical, and I'm not
[00:51:07] talking about just coding software engineering, I'm talking about operations. So hacking operations,
[00:51:13] they hands down are the dominant player in the field. And the recent revelations about what
[00:51:20] they're discovering and they've had to pull back on because RSA potentially being cracked,
[00:51:24] which is not true. We don't know that for sure. But the thousand zero days they found in Linux
[00:51:30] kernel, et cetera. That's all been coming out of Anthropic. And so clearly the models you want to
[00:51:38] use for this work are the cloud models right now. Deep Seek is another one. It's pretty good. I
[00:51:44] haven't played with it at all. At work, it's very, very popular. And of course, ChatGPT is much
[00:51:52] better at all the other stuff in the language learning and organizing your life and socializing
[00:51:58] and and calendar organization and and now with the work mode you can actually have it you know
[00:52:03] click on things and there's a really great video from a youtuber who uses cloud code work mode to
[00:52:09] to do everything to do everything to like go to his videos and edit them and all and everything
[00:52:15] but it does it by clicking on the screen it's just crazy it's really crazy it actually
[00:52:21] executes clicks on the screen and to do all the stuff that you can do through a graphic user
[00:52:26] interface. The idea of that just blows my mind, but that's also very terrifying. But then you don't
[00:52:34] have to go through the API. So if I had used ChatGPT to do all of my video management and
[00:52:39] transcription, I pared down 2,600 videos to like 200 and added transcription and chapters and
[00:52:47] tags and everything, as well as kind of had it help me edit them. And eventually I'll help chop
[00:52:52] them up and put thumbnails, but
[00:52:54] none of that can be done with Claude.
[00:52:55] I mean, the chopping up and thumbnails and stuff
[00:52:58] like that, that can be done with FFmpeg,
[00:53:00] but
[00:53:00] the interaction with the GUI,
[00:53:04] if I had done that with ChatGPT,
[00:53:05] I could have done the whole thing for free,
[00:53:07] and I wouldn't have had to wait around for my API
[00:53:10] quota to be reset
[00:53:12] through YouTube, because
[00:53:13] as far as
[00:53:16] YouTube is concerned, it's just a user
[00:53:18] clicking on stuff, and
[00:53:20] that's very, very intriguing, and I would like to
[00:53:22] look at that that's not at all related to my job but it is an intriguing prospect I didn't even
[00:53:28] know that was possible until I saw that and I've since you know long since dropped chat GPT Chloe
[00:53:34] is no more and because I really don't need it I need it I need Claude these days for for everything
[00:53:43] so so anyway I feel like that's been a good that was a good summary of where I am after a year of
[00:53:52] using all the SIGINTIC stuff.
[00:53:54] And I know I still have a lot to learn.
[00:53:55] That's why I'm doing it in this upscaling session.
[00:54:00] That includes sub-agents.
[00:54:01] It includes things like bubble wrap
[00:54:03] to put up those guardrails.
[00:54:05] And I'm in the process of putting all of that
[00:54:08] into my own personal learning plan right now.
[00:54:12] So let's get back to that.
[00:54:16] So this Merge, Squasher Merge, is going to
[00:54:21] jhprotect.nk as PR77.
[00:54:26] All right, so we can go back to here.
[00:54:29] And we can do jhprotect here.
[00:54:30] And this is going to actually put back
[00:54:37] those protections back on there.
[00:54:40] Comment from the peanut gallery.
[00:54:42] I made a study app, which allows me to upload
[00:54:44] my whole curriculum when an agent is in the background
[00:54:46] it creates different learning modes for you,
[00:54:47] quizzes, argues, spreadsheet mode.
[00:54:50] Since the whole app is driven by AI,
[00:54:51] the user can use a natural language
[00:54:53] to describe their needs, yep.
[00:54:55] That's what I'm talking about.
[00:54:56] That's where education is going.
[00:54:58] And I mean, it's not just education that's going there,
[00:55:00] everything is going there.
[00:55:02] If you try to interact with Dynatrace or Elastisearch now,
[00:55:07] there is an AI query thing.
[00:55:09] So rather than having to learn Elastisearch language
[00:55:12] or Dynatrace, you know, whatever their formatter is,
[00:55:16] You just have the AI make it for you right there in the web browser.
[00:55:19] Right there in the web browser, you just say, here's what I want.
[00:55:21] It makes it for you, puts it there, and then you just validate it.
[00:55:23] So the future is natural spoken language in Markdown.
[00:55:28] I've said it already once.
[00:55:31] I'm going to say it again.
[00:55:32] The most important language for you to learn in the age of AI is Markdown.
[00:55:36] So we're going to talk a lot more about that tomorrow when we do the Hacker 10 o'clock.
[00:55:44] 10 o'clock Saturdays, we're going to do the Hacker Boost.
[00:55:47] And then 10 o'clock on Sundays will be the App Development Game Dev Boost.
[00:55:54] And we'll talk about that stuff from a beginner perspective a lot more.
[00:55:57] But I think that the summary of what I learned over the last year about AI
[00:56:02] with regard to my job is very relevant to this upskill video,
[00:56:08] which will land on YouTube in case you hadn't heard that part.
[00:56:13] Yeah. Yep. Okay. So let's get back to what we were actually doing, which was just processing
[00:56:22] some learning stuff. So here's my personal learning plan. So if you don't know, let's
[00:56:27] talk about what a professional learning plan, a personal learning plan is. Well, you might want
[00:56:33] one. This is something that everybody should have. I should generally talk about it in its own video,
[00:56:39] But I'm just going to mention it here.
[00:56:41] I actually first learned about this term from a teacher when I was trying to become a teacher
[00:56:47] through a program called Lateral Entry in North Carolina, where you are a technologist
[00:56:53] or something with a skill, and then you want to fast-track yourself without getting a degree,
[00:56:57] and you can get a teaching certificate much quicker than having to go through and get
[00:57:01] a master's.
[00:57:01] And in that process, I became friends with a lot of teachers who are in the industry,
[00:57:08] And they told me all kinds of advice and everything.
[00:57:11] And they were kind of trying to help me get into it.
[00:57:13] And a large part of what I would still like to do, I still would very much like to teach.
[00:57:18] I have taught as an adjunct several times.
[00:57:21] I created my own school and everything, learning community, not really a school.
[00:57:25] And the term personal or professional learning plan keeps coming up, PLM.
[00:57:31] What's your PLM?
[00:57:31] And if you're a teacher and you don't have a PLM, they'll dock you.
[00:57:36] Because the teachers are, their performance is evaluated based on how well they keep up.
[00:57:42] And it's at least some of them, the ones that I talk to.
[00:57:46] I don't know if that's true everywhere.
[00:57:47] But, you know, so you have an issue you need to learn, and we're going to add an issue,
[00:57:55] and this is something you need to learn.
[00:57:56] So, and I've already put stuff to learn.
[00:57:59] I need to remember that.
[00:58:00] This is, for me, this was a place to take that, you know, to take the comments from the peanut
[00:58:05] gallery here and to say oh yeah i need to learn this thing so somebody would mention a thing from
[00:58:09] to me and i would put it in my stuff to learn list and then you know decide whether it's going to go
[00:58:15] in my skill stack yeah that's where that term comes from and then you know what what score i
[00:58:20] would give it how important is it how relevant is it and how much do i like it um and so you know
[00:58:27] I will, at some point, put a skill stack together in here, my own skill stack.
[00:58:33] In fact, that would probably be fun to have the AI help me put parameters around what that is.
[00:58:39] Let's give that a shot.
[00:58:40] Yeah, I think that might be fun.
[00:58:44] Let's add the concept of a skill stack.
[00:58:57] It is simply a three column list of things to learn, with one column being the name of
[00:59:26] the thing, the second column being a score between 1 and 10 about how well the thing is
[00:59:36] currently known or understood or learned or mastered, and the third column being the
[00:59:43] desired goal to reach based on professional and personal goals.
[00:59:56] it'll be interesting to see what it comes up with your mom yep yep yep yep the most amazing
[01:00:07] thing about ai is ability to customize your learning exactly as your needs yeah it's funny
[01:00:11] you say that because i actually was mentoring last year while this is working well it's already
[01:00:15] done well while this was while i was i actually had people paying me for mentoring last year
[01:00:21] and in the middle of it i said you need to stop paying me for this and just pay for your agent
[01:00:25] instead. Because as an experiment, I had the people that I was mentoring use AI to do all of
[01:00:34] the same stuff that I would have done with them, to ask them the questions, what is it that you
[01:00:38] like to do every day? What activities bring you joy? I'm talking specific activities, like do you
[01:00:43] like to type, do you like to be indoors, blah, blah, blah. And then, I mean, we cover this in
[01:00:47] the boost all the time, but I'm just repeating it. What jobs fit those skills? So what job titles
[01:00:57] by title in the industry match the types of activities that you like? What types of companies
[01:01:05] have those titles and those jobs? Which of those companies are the companies that you are most
[01:01:15] likely to want to work for, for whatever reason. And how do you contact those companies and bypass
[01:01:22] HR to get to an engineer and meet to somebody who's doing the job that you might actually want
[01:01:28] to do, who can tell you what the skills are to do that job, which can then go into a skill stack
[01:01:36] that I just created with three columns saying, what's the skill? What is my rank one to 10 here
[01:01:43] now, what is my goal? What do I need to have for later? And that list can be supplemented by
[01:01:49] someone who's in the job who can help assess what you need to learn. And if available, can help you
[01:01:56] give yourself that number and grade yourself on where you are and where you need to be.
[01:02:01] And then use the AI to say, based on this information, build a personal learning plan
[01:02:08] for me so that you know with schedules on with this day or that day and help me i want to learn
[01:02:16] the things that are necessary to learn to potentially get a job like the one at a specific
[01:02:22] company that i targeted that i would like to work for at some point and that that in a nutshell that
[01:02:30] is the entirety of how the whole skill stack approach that is the entire approach i didn't
[01:02:38] patented i didn't copyrighted that is why i formed the skill stack learning community and that is the
[01:02:45] that is what i did for those people that were seeking employment there were a lot of younger
[01:02:50] people that were not seeking employment that didn't even know they want to do any of this
[01:02:54] and for them we would encapsulate the same kind of learning in the form of hacking really system
[01:03:01] administration and, you know, game development, which is really a software engineering.
[01:03:07] But for the people that were seeking employment, that was the process. So hopefully that helps.
[01:03:15] So we see here that the AI added a skill stack to the readme and opened PR number two.
[01:03:23] It replaced the stuff to learn list with a skill stack. The skill now and the goal,
[01:03:31] open code, open standard framework for Gentic. I left the score as dashes, since only you can
[01:03:36] judge them. Send me a pair for each, such as open code, blah, blah, blah, and I will add them.
[01:03:42] Again, so to make the point of our chatter here, this is the way to create your personal learning
[01:03:51] plan using AI. Last year in the boost, before I gave it up because I had so much more to learn
[01:03:56] about AI, I concluded that the first thing everybody should do, and I mean everybody,
[01:04:05] is get access to AI, preferably Claude, if you are going into tech.
[01:04:14] And my recommendation tomorrow, as well as today, is thou shalt have a Claude Code account
[01:04:21] with open code and a terminal. If you want to work in tech in 2027 and beyond, that is the
[01:04:29] requirement. Last year I said the requirement was GitHub Copilot. I believe that requirement has
[01:04:34] changed and the requirement right now is Cloud Code Pro with, and because here's why, if you're
[01:04:42] going to try to get into tech, there is no better agent on the planet to talk to about what it means
[01:04:49] to work in tech than Claude. The Claude's models, especially Opus, have been trained specifically on
[01:04:55] the technology of the world and they are best able to tell you basically how to become them
[01:05:01] or how to be able to check them and they can help you build that plan. So let's see, I'm going to go
[01:05:08] ahead and give myself an open code. I would say, okay, so let's actually summarize the numbers. The
[01:05:14] numbers are based on a company that I shall not mention that I interviewed with who gave me these
[01:05:20] numbers and also told me that the numbers were proprietary, which is kind of weird. So
[01:05:27] with regard to the numbers, let's use the following scale. One means I know the term
[01:05:42] and I've heard it, but know nothing about it. Two means I can describe the term, but can't really
[01:05:51] perform with it. Three means I have a beginner knowledge of the term and can apply it to produce
[01:05:59] whatever. Four means I am proficient with it so that I could be paid for it.
[01:06:10] Five means I am not only proficient, but slightly
[01:06:16] above regular proficiency and can be called upon to help others, such as being an SME.
[01:06:29] five means that I am so good at it that I can present at a conference about it
[01:06:34] and potentially write a book six means I'm considered a regional or company
[01:06:40] experts I have potentially have a book or a blog or a video about it seven means
[01:06:46] that I am known nationally for this eight means I am somebody who's on the
[01:06:52] board who's directing the work of the thing nine means I'm one of the main
[01:06:57] maintainers of the thing, and 10 means I invented it.
[01:07:02] I just think I had to type all that. You should get Super Whisperer, I'm telling
[01:07:16] you. Lifetime SuperWhisperer is like 100 bucks. ID or scoring scale to read me a PR2. As a table
[01:07:29] above the skill set, the committee is signed and pushed and the PR is emerged. Here's the meaning.
[01:07:35] Okay, let's see how well it did. I've heard the term but know nothing about it. I can't describe
[01:07:40] it. I can describe it but can't really perform with it. I have beginner knowledge and can apply
[01:07:43] it. I'm proficient enough to be paid for it. Five, I'm above regular proficiency and estimating others
[01:07:49] call on for help and could present on it at a conference and potentially write a book. I'm
[01:07:52] considering a regional or company expert potentially with a book, blog, or video about it.
[01:07:56] I'm known nationally for it. I'm on its board directing the work. I'm one of its maintainers.
[01:08:03] I invented it. That's perfect. That's perfect. Check level five. If you gave two descriptions for five.
[01:08:13] I have advanced proficiency and am considered an expert by my team.
[01:08:43] Um, no, I meant that that was the description of number five.
[01:08:55] Can you change that?
[01:08:58] Um, which means it's alt-right software, stay away.
[01:09:06] It's alt-right software.
[01:09:10] Whisperer is built into OMRK.
[01:09:11] It's alt-right software. You mean it was built by
[01:09:16] alt-right people? Are you sure?
[01:09:18] I don't know. I don't care.
[01:09:21] I don't care about their politics. I'm just going to use it.
[01:09:24] Dude, if I made a judgment based on the politics of every technology
[01:09:28] that I had to use,
[01:09:28] I changed level 5 to...
[01:09:31] I have... yeah, okay.
[01:09:33] Congress is writing a book of God.
[01:09:40] Yes, please.
[01:09:57] I should have just typed yes.
[01:10:01] Yes.
[01:10:06] I don't know.
[01:10:09] People have been telling me to use a built-in Mac dictation, but I don't have that anymore.
[01:10:12] And I can use Super Whisper anywhere, including Linux.
[01:10:14] That's why I went for it.
[01:10:17] And it's really easy to install.
[01:10:22] There's like a key that you can put into anything, and you just put it in there,
[01:10:25] and you can actually QR scan the key, and you're good.
[01:10:27] It's really, really good.
[01:10:31] I really like it.
[01:10:32] The thing I like about it the most is it is consistent across all OSs.
[01:10:39] I can have the same exact account and use it on every single computer I have.
[01:10:44] Yeah.
[01:10:48] The other thing that's really great is that because it's cloud-connected, for better or worse,
[01:10:54] it knows what your last queries were, even if you're on a different machine.
[01:10:58] So, I mean, that's sort of dangerous and scary at the same time.
[01:11:03] It's probably why it's so cheap, especially if there's alt-right associations.
[01:11:07] It's like, oh, hey, we're going to find all the horrible people out there.
[01:11:10] I added Converse Talks to level six, which now reads, I'm considering a reasonable cap.
[01:11:15] Okay.
[01:11:21] The skills still need their current and current second-round goals.
[01:11:25] Let's fill them out.
[01:11:34] So, what am I on open code?
[01:11:38] On open code, I think I'm barely getting to be a level three.
[01:11:43] No, I think I'm proficient enough to be paid for it.
[01:11:50] I'm a four.
[01:11:53] I think I'm a four open code.
[01:11:54] I'm a four in open code, but I want to be a five.
[01:12:00] I don't want to be presenting on it, but I definitely want to be a five.
[01:12:04] Um, possibly a six.
[01:12:09] Uh, safe wrapper for agents, I don't know anything about it, I'm definitely a zero or a one.
[01:12:18] I'm a Bwrap one, I'm a Beads one, but I don't think I have a goal to be anything greater
[01:12:29] than that, not for now anyway.
[01:12:34] Because I don't know how useful those technologies, I'm missing the step where I need to capture
[01:12:43] that entire flow to find a career very quickly while it's still in my head because I'm missing
[01:12:50] a step here to build my skill stack.
[01:12:52] And that is consulting with somebody in the industry to see if BRAP is even relevant to
[01:13:02] what I want to do to my goals, whether they're personal or professional. I don't know that
[01:13:06] B-Rep is relevant. There are so many people who ask the question, what language should I learn?
[01:13:11] And they don't even know what they want to do yet. And there's a certain value in exploring
[01:13:15] different languages and technologies for sure, but it's not as valuable as knowing where you
[01:13:24] want to go and what tool you need to learn, in this case a language, to do that. So knowing
[01:13:32] yourself, knowing where you want to be, knowing what you want to do, those are all decisions that
[01:13:36] are much more valuable to be made early. One of the genius parts about the Boy Scouts of America
[01:13:42] program before they kind of fell apart is how well they gave the Boy Scouts so much experience
[01:13:53] across the board with different things so that they could hone in their interests to the things
[01:14:00] that really drew them in and that they liked to do. And all of it was, of course, self-learning
[01:14:06] driven. They had to do the work and then they got access to Boy Scout merit badge counselors to
[01:14:11] kind of guide their work as opposed to do the work for them and tell them how to take a test.
[01:14:16] So that brilliance is really, really, really amazing. And if you ask me, and that is something
[01:14:26] that we need to kind of make sure we capture for other people that want to proceed. And that
[01:14:30] includes professionals who just want to keep their skills going on. So I'm going to take a moment to
[01:14:38] document that again. I'm going to recap what I already said, because I want to put it into
[01:14:48] this as a separate document. Okay, so let's do this first. Let's say, well, let me finish that
[01:14:57] thought. We need to create a separate document outlining the work and steps required to
[01:15:18] identify a specific job for a specific type of company and an individual potentially who
[01:15:30] could mentor in that role and title so that the skills can be identified and ranked in
[01:15:44] importance for a skill stack to be generated targeting that role specifically for a company
[01:15:59] of that specific type.
[01:16:17] SBX, compare BRAP to SBX.
[01:16:22] See your mom, that's the name of the person by the way, don't take it wrong.
[01:16:28] is exactly what I'm talking about. You're mentioning something new that I've never
[01:16:32] heard of, SBX. I've never even met with BRAP. So I would put SBX so I don't feel
[01:16:39] like I'm missing out. I would put SBX and BRAP into my skill stack list as a
[01:16:44] zero or a one and then potentially I would set a goal to learn that thing. The
[01:16:51] part I'm missing is are either of these relevant to me? And that question is very hard to answer.
[01:17:03] If there's one problem that YouTube creates for everyone getting into technology, it's that they
[01:17:10] are flooded with terms and tech and go and this agent here and that and they have no idea how to
[01:17:20] navigate it they don't know they're getting flooded with new technologies and the pace of
[01:17:25] new innovation is so fast that they cannot keep up and they cannot they feel like they're drowning
[01:17:32] and that they're being thrown you know tossed to and fro by the wind and change and their ship is
[01:17:39] getting crushed and and they just they can't make any sense of it and the only way you can make sense
[01:17:45] of it, even for a veteran like me, is to back away from all the terminology, create a way to
[01:17:51] capture the terminology as it comes across your feed and your face, like you just said, and then
[01:17:57] put it there and set it aside for now, and then identify a process by which you can establish
[01:18:04] which things are relevant. And that process always involves contacting either an AI or somebody who
[01:18:13] has actual experience in the industry. And I actually did that. I called up an internet service
[01:18:18] provider when I was in Russia and I was learning, no, that's not what happened. I called up an
[01:18:24] internet service provider because I knew I wanted to be involved in the internet in 96. And I got
[01:18:29] through to an engineer and I said, what is the one thing that I should learn in order to make
[01:18:33] myself indispensable to a company like yours? And he said, learn Pearl. Without even missing a beat,
[01:18:39] he said, learn Pearl. I bought Pearl in 21 days, took it on the ship, finished my job as a cruise
[01:18:44] director on the Russian ship with my pregnant wife, went home, learned Pearl, coded Pearl
[01:18:49] with simple text on a Mac, on cardboard boxes that I made for a desk. And I learned it and I
[01:18:56] was walking past an internet service provider that opened up in the area called Fibernet, which
[01:19:00] I've had stories about. And I walked in there and I showed him that I could do HTML. I knew how to
[01:19:06] do it and I knew how to do Perl and they hired me. So because I followed this process without really
[01:19:13] even having it shared with me or documenting it, but I'm trying to capture that process now
[01:19:19] in a way that I can share with you because that way when people who very well-meaning people,
[01:19:25] oh, you should do NeoVib. Oh, you should learn Nix. Oh, you should learn, you know, whatever,
[01:19:30] right? You should learn this or that framework. Oh, why aren't you using this? You're a dummy.
[01:19:36] you know, or they're fighting about window managers and stuff like that. All of that becomes very
[01:19:41] irrelevant when you start to hone in on what it is you want. And if the thing you want is to have
[01:19:47] a fun hobby experience, that's a very different thing than I want a job. And I get bit by this
[01:19:54] all the time. I've actually assumed the person that I was mentoring before, my own daughter,
[01:20:00] wanted a job. It turned out that she didn't. She wanted to work in other areas. She would never
[01:20:07] work in that, but she was just interested in Linux, for example, and wanted to learn about
[01:20:12] it as a fun thing. And I, quite honestly, I'd forgotten about that fun aspect of everything.
[01:20:18] And this year's beginner boosts are returning to the fun factor. We are doing these things
[01:20:23] to learn technology, but the primary goal is to have fun. And so we're going to be doing a lot
[01:20:29] fun activities you know tomorrow and the next day saturday and sundays that are designed to
[01:20:33] be fun and not all about work the upskilling is all about what do i need to do to keep my job and
[01:20:38] make it better a commenter says that was one of the hardest things in my career how to navigate
[01:20:46] the ocean of technologies which ones were actually relevant languages and frameworks and platforms
[01:20:53] Yeah, exactly.
[01:20:54] So my AI has written a guide to separate document target role and added it to PR2.
[01:21:03] The steps it covers, set the direction, professional and personal goals,
[01:21:07] requirements, steel breakers, and a target.
[01:21:09] Choose a type of company, industry size, stage, culture, and real examples.
[01:21:13] Choose a role or title.
[01:21:14] Compare at least 10 job postings and check pay and demand.
[01:21:18] This is exactly the advice I have given for years.
[01:21:21] And that's why we spend so much time on BLS.gov, because it shows you the rate of increase of
[01:21:28] the jobs. It gives you a general summary of the skills, but it's not as good as contacting someone,
[01:21:33] which is step number four here. Find a potential mentor. Find people with that title at the kind
[01:21:39] of company. Ask for a short conversation. Use suggested questions. It cannot tell you how
[01:21:43] valuable this is. Identify the skills. Gather them from the postings and a mentor. Rank the
[01:21:48] importance. Three is essential. Two is expected. Generate a skill stack. Priority is important.
[01:21:53] This makes me wonder if this agent already knows me because it read all my videos. It transcribed
[01:21:59] all my videos because I just said this very thing and I didn't tell it this thing as far as I know.
[01:22:06] So generate the skill stack. Priority is important. Plot times goal minus now. Using your one to tell
[01:22:14] score. A blank table is included. Review, rescore, and refresh the postings every few months.
[01:22:19] Absolutely wonderful AI. My proposals, we'll call it Claude. Wonderful Claude. Sonnet.
[01:22:27] Should we give Sonnet the credit? Good job, Sonnet. My proposals, the 10 posting minimum,
[01:22:33] the three importance levels, and the priority formula are my suggestions, so change that.
[01:22:37] they don't fit how that's that no that's exactly what I just forgot to say it it's like it's like
[01:22:44] it's reading my mind literally uh mentor privacy because the repo is publicly guided says not to
[01:22:49] record a mentor's name of course uh no target yet I didn't pick a company type role or mentor
[01:22:53] if you tell me the role you have in mind we can work through the steps for it by the way
[01:22:58] my particular target role which I currently have and want to maintain is systems development
[01:23:08] engineer or sysde user says as a mac user I found lima vm is quite good for creating workspace for
[01:23:26] agents. Podman uses it also. Interesting. I'm going to right swipe your comment so I can go look at
[01:23:33] it later. I'm also going to right swipe the comment about SPX so I can go review it later.
[01:23:39] Once again, a plug for Nomad IRL, which lets you watch IRL streams and save off the chat that you
[01:23:47] want by right swiping and putting them in a to-do list so you can have them in your own personal
[01:23:51] little list. It's not available for public yet, but it will be. I recorded systems development
[01:23:59] engineers in current target role. I filled in the skill stack template. The next thing is the type
[01:24:06] of company. This is a tough one for me. See, this is this Socratic sort of self-analyzing
[01:24:18] thing you want your AI to push you to do. Somebody mentioned that there's a plugin for
[01:24:23] OpenCode, I guess, that will add the Socratic method to your learning. And I think that's a
[01:24:29] good idea. Is it $250? Whoa, there's a 40% student discount for Lifetime Super Whisperer? I did not
[01:24:35] know that. I'm right swiping that scuff, Jeff. Okay. When will I launch Nomad IRL? I have no
[01:24:44] idea one if you want to watch me work on it and develop it you can you can let me know i may launch
[01:24:51] a lighter version of nomad irl called learning irl or something else i may actually develop the the
[01:25:01] application i started in 2013 called skill stack which did this very thing it was designed to help
[01:25:08] you do all this but i think with ai now that's kind of irrelevant so i probably would just make
[01:25:12] a chat app that allows you to do the fun things that I like to do, which includes clipping.
[01:25:17] I may make a lightweight form of Nomad IRL that can be used by anybody, not just IRL
[01:25:23] streamers, that can be watching a chat, and then they can be monitoring the chat through
[01:25:29] the interface, and they can be left and right swiping to make clips without having to use
[01:25:36] the absolutely horrible twitch interface for that um and you know that would that would increase
[01:25:42] the number of clips people who want to participate so um i think a lightweight mvp version four so
[01:25:49] the normat irl that i'm making right now is and i use i use it all the time using it right now
[01:25:54] is for irl streamers specifically and that means it starts up the streams changes the names
[01:26:00] you know i can raid people i can shout them out all this great stuff but it has way way
[01:26:06] more in it than a viewer would want, but it has occurred to me that a lot of the functions
[01:26:11] that I use in it, a viewer would probably want.
[01:26:16] One of them being ... We might actually have to call it something like Nomad IRL Lite,
[01:26:27] so that somebody who's watching an IRL streamer can actually see all this stuff that you would
[01:26:34] If you have a phone, if you have a phone, you can watch an IRL streamer and you can see where they are and blah, blah, blah.
[01:26:39] That would be a fun thing to make.
[01:26:41] That is the kind of project that I will do during upskilling, even though it's not directly related to my job.
[01:26:47] The coding on it is.
[01:26:49] And so it's not hard to make that stretch to do development on that.
[01:26:57] You know, it is a little iffy because that's something that I own.
[01:27:04] So I don't know, by the way, SysDE is a really cool name for the type of job you are describing.
[01:27:10] That is the absolute title, if you haven't heard that title before.
[01:27:13] I love the System Development Engineer title because they finally got rid, they finally
[01:27:19] retired the SRE title, the Site Reliability Engineer, which I always thought was horrible,
[01:27:24] one of Google's worst sins that they've forced upon us.
[01:27:30] Really, these these roles are largely the same thing. They are systems engineers who are creating applications. The difference between that and
[01:27:40] and a SysDE is that they are
[01:27:42] they're actually spending almost all of their time developing applications that are enabling software
[01:27:49] engineers to do things and
[01:27:52] there are many different flavors of SysDE. I am a
[01:27:55] HPC machine learning SysDE
[01:27:59] So I should probably add that.
[01:28:01] Oops, see, I don't want you, go away.
[01:28:06] Add the HPC ML qualifier to SISTE since the software engineers I'm enabling are almost
[01:28:19] entirely using and creating applications to submit machine learning models and consume
[01:28:26] them. It's not quite a platform engineer. Platform engineer, and that's, you know, that's a good
[01:28:38] question though. So, okay, so I updated the target role as a system TE in both the description and
[01:28:45] skill stack. SysTE HBCML is a role I hold now and want to maintain. I enable software engineers who
[01:28:54] are almost entirely creating and using applications
[01:28:57] that submit and consume machine learning models.
[01:28:59] So it's basically a SysDE with the qualifier
[01:29:04] that the engineers I'm enabling are almost entirely
[01:29:08] making applications about ML, AI.
[01:29:12] And that includes our internal LLM models.
[01:29:15] They're hosted on our systems that we maintain.
[01:29:18] That includes the HPC API, which I wrote with a teammate
[01:29:23] to handle all the submissions of their large models
[01:29:28] to our batch processing system,
[01:29:31] which now runs on Slurm and PBS,
[01:29:33] thanks to a bunch of the Perl code that I ported.
[01:29:36] And so, yeah, MLSYSTE, yep, HPC MLSYSTE.
[01:29:43] ML kind of implies HPC these days,
[01:29:46] but the reason I put HPC in the title
[01:29:48] still is because that you've got to have HPC.
[01:29:52] If you don't have HPC in your resume
[01:29:54] and you want to work in supercomputing,
[01:29:57] you've got to have HPC in the title.
[01:29:59] That is the acronym to use.
[01:30:03] So the change is signed and pushed, which isn't merged.
[01:30:08] The type of company is still blank.
[01:30:09] So let's talk about this for a second.
[01:30:11] So on the video here, I haven't talked about my company.
[01:30:17] please don't dox where I work if you know a lot of people it's very easy to figure out but
[01:30:21] I'm asking you to not dox it on the live stream but I work for a very very large company that is
[01:30:27] very boring that has a lot of money it's one of those too big to fail companies and I enjoy that
[01:30:38] I enjoy working for a company that has despite all of its failures that should have killed it
[01:30:43] many, many, many times has no problem living on. And that longevity, despite its unsexiness,
[01:30:53] is the kind of thing that I want. When I first started, I was obviously working for a bunch of
[01:31:00] really fast-moving, can't-pay-you, here's some stock startups. And unfortunately, I was one of
[01:31:09] one who didn't win the lottery with the startup stuff i actually did participate in and own stock
[01:31:16] in two very successful startups but because of legal problems they never paid out my stock
[01:31:22] one of them did the other one didn't in fact i i won't name the company but i still own a
[01:31:27] substantial amount of stock from that company and i would have to go through this extensive legal
[01:31:32] battle to get my anything out of them and they are still in provo they're still there and i
[01:31:38] actually biked past them one day. I saw their big fancy building and I was kind of pissed off.
[01:31:44] Okay, we're moving on. So here I am. The type of company is still blank. So what type of company
[01:31:53] do I really want to work for? Let me ask the question. If I quit my job today, what type of
[01:31:59] company what I want to work for. What I want to, so one, I want to work for a company that's
[01:32:10] producing, I'm going to put this in. For starters, I want to work for a company that is producing an
[01:32:17] actual product or service that is promoting humanity. I do not want to work for a company
[01:32:28] that doesn't do that. I have a very good friend who used to come in my stream all the time. I
[01:32:34] haven't seen him in a long, long, long time. I really wish he would come back. He was very open
[01:32:41] about working in the porn industry, and he had no problem with it. I have a funny story about that
[01:32:49] I'll share really quickly. I was working for an internet service provider in Oregon, and
[01:32:55] And I was Mormon, and the company, the people who hired me, my good friends, I love them
[01:33:04] so much, they were having fun with me, the two women, and they sent me a new company
[01:33:13] possibility because I was, you know, a lot of times we would do consulting, we would
[01:33:17] actually help people launch their websites and stuff.
[01:33:19] And they sent me a, we said, we have somebody you need to talk to.
[01:33:23] and so they they sent me a stripper who wanted to make a porn site and they were they were in the
[01:33:37] room when she came in and she sat down with me and I they were just laughing I swear they were I
[01:33:42] thought they were gonna burst their heads were so red because they were trying to hold in their
[01:33:46] laughter because she was being very open and she was like here this is the kind of site I want and
[01:33:52] She was, like, taking me to all these sites, and here I was, this, you know, Mormon with two young kids at home, toddlers, and, you know, biking to work every day, wearing my khakis and my button-down shirts, and here I am sitting next to this potential porn star, and they just had so much fun with that.
[01:34:08] It's really fun to look back at that story, given what's happened in the last 30 years since then, or 20 years, that was, what, 1997, so 20 years or so.
[01:34:20] So anyway, it was a really fun job.
[01:34:26] So yeah, what kind of job do you want?
[01:34:27] Do you want to work in the porn industry?
[01:34:28] No.
[01:34:29] Do I want to work for Palantir?
[01:34:30] No.
[01:34:30] Do I have anything?
[01:34:32] Is there anything wrong with the porn industry?
[01:34:34] No.
[01:34:34] No, I just don't want to work there.
[01:34:36] I think it's fine.
[01:34:38] So anyway, I want to work for a company that's producing value.
[01:34:50] Let's see.
[01:34:55] Must the machine learning erectives serve the mission such as drug discovery or culture
[01:34:58] and climate modeling?
[01:35:02] Machine learning supports the product indirectly, as is the case in my current employer.
[01:35:09] Just consume, true, will not deny it.
[01:35:14] The change is signed and pushed.
[01:35:21] This opens up some work companies
[01:35:24] since the product itself doesn't need to be
[01:35:26] about machine learning.
[01:35:27] So a company that I have thought of working for is,
[01:35:31] I think it would be interesting to work for
[01:35:37] research firm or something in communications that is not tainted by an
[01:35:51] agenda or perhaps a governmental science agency of some kind like NOAA. I really
[01:36:06] like that HET-TANIS has worked for NOAA in the past. I think that's so cool. You know,
[01:36:14] I don't work for a company like this, obviously. I wish I did. And then there's the generic
[01:36:19] consulting companies. NOAA, yeah. A research for a communication organization. HPC Systems
[01:36:31] in your research computing and similar science agencies. They don't pay very much though.
[01:36:37] I'm just going to put this out. I confess that I want to work for a company that produces a
[01:36:44] product that is profitable so that the pay is better, including potentially banks and insurance
[01:36:54] agencies that have not sold out. I could work for a bank, and I have tons of banks right up the
[01:37:02] street. You know, so could I work for the oil industry? Probably not. There's so much money in
[01:37:16] oil. People come out with a bachelor's degree in geology and make 150k starting salary. It's insane.
[01:37:24] I had a profitability and better paid criteria
[01:37:29] Check the wording
[01:37:34] Something specific
[01:37:38] Notice to sell a product for profit
[01:37:45] That's the problem with government agencies
[01:37:47] They don't pay anything
[01:37:48] The healthcare industry
[01:37:50] Include the healthcare industry
[01:37:54] and bigger companies like Nvidia and AMD I'm kind of I'm kind of like isolating the companies I don't
[01:38:01] work for by saying all this stuff right I don't mind sharing that many many people from my team
[01:38:10] have left to work at Nvidia and they probably tripled their salaries when they went I would
[01:38:17] guess I would guess they tripled their salaries when they went and they had they had professional
[01:38:23] associations with people in NVIDIA before they left, because NVIDIA is one of our biggest
[01:38:30] vendors.
[01:38:30] NVIDIA gives us their stuff before they make it public.
[01:38:34] So, you know, I added the healthcare industry and bigger companies like NVIDIA.
[01:38:43] Information, medical technology is really big here.
[01:38:51] I actually would really like to move, if I were going to move into a career that was unrelated to what I'm doing now,
[01:38:56] I would really, really like to learn hardware.
[01:38:58] Like electronics engineering.
[01:39:01] If I could do it all over again, I would have went into computer engineering.
[01:39:07] Is there anything that has overlap with computer engineering skills?
[01:39:14] Because I really wish I had gone for that as a kid.
[01:39:21] Yeah, COBOL and SEA is, yeah, that's quite a lot, HBCML Systems, Systems Works is close
[01:39:33] to where software meets hardware, Comfinch is a combo of E and CS, yeah, I think I would
[01:39:39] really love it, C-Bear.
[01:39:44] I still can't solder, I still don't watch Sid solder last night while I was talking about
[01:39:48] his parents and his gun for shooting varmints, which is super interesting.
[01:39:54] Sid Heresy, guys, if I have him on, shout out Sid Heresy, he's absolutely fascinating
[01:39:59] to watch.
[01:40:01] Watching him work with electronics just blows my mind.
[01:40:05] He does things that are second nature that I find absolutely amazing.
[01:40:11] And yeah, it's kind of like a superhero to me.
[01:40:15] CPU and GPU design, memory hierarchy.
[01:40:19] I also lived in Beaverton, so when I went to church, there were lots of friends there
[01:40:23] that were writing firmware for Intel chips because they worked at Intel.
[01:40:28] And they used to complain all the time about having to write perfectly backward compatible
[01:40:31] chipset architecture.
[01:40:34] And it was so fascinating, and I was like, "Damn, I missed my calling."
[01:40:41] I think I would have really loved it.
[01:40:44] The whole physical aspect of computer hardware, especially the kind of hardware where you're
[01:40:50] sitting there and you're looking at it, and I kind of like as an activity, if I were creating
[01:40:54] my skill stack again, one of the things you do in that is you list the things, the actual
[01:41:00] specific activities that you like to do so you can find things that do that and one of those things
[01:41:05] is i really like working with my hands in a small environment like i used to paint miniatures and
[01:41:11] i'd sit there for hours and listen to my music and just paint on my miniature right um i think
[01:41:17] that if i were you know when i watch sid and others in there and and computer booters another
[01:41:23] one on twitch when i watch them just sitting there with their headphones on or whatever and
[01:41:28] and their microphone and their big goggles, and they're just working on electronics, and
[01:41:32] they're fixing all their stuff.
[01:41:33] I think that I would enjoy that activity.
[01:41:36] I think that that's something my brain would have really liked to do, and I don't do any
[01:41:40] of that.
[01:41:40] I don't do any of that now.
[01:41:42] In fact, I mean, you see me with my IRL rig.
[01:41:44] I'm like tweaking it, you know, like putting stuff in there, and, you know, I need to put
[01:41:48] an NVMe drive in there, and I build my own computers and all that.
[01:41:50] I think one of the things I like about IRL streaming is the hardware aspect of it, you
[01:41:57] making, you know, going like I still want to go for my, you know, shortwave radio license and all
[01:42:06] of that, ham radio and all of that. But I am nowhere near able to do that. And it certainly
[01:42:11] doesn't apply to any job that I can take before retirement. However, there's nothing stopping me
[01:42:18] from doing this and potentially putting this in my long-term plan. So, you know, I'm not going to
[01:42:23] die. I'm still relatively healthy. And maybe after this HBC ML stint kind of ends, maybe I could find
[01:42:34] a job doing that sort of stuff. It's certainly not a fast-growing career opportunity.
[01:42:39] But there's nothing stopping me from learning, especially if I'm on Social Security.
[01:42:48] Yeah, I can create simple projects and help me get, I know. So one of my top, top students when
[01:42:55] I was mentoring has, he kind of climbed to the top of the thing on his own. He taught himself
[01:43:02] assembly. He did the Google board stuff. He, you know, I actually bought all the gear. I have it
[01:43:09] all. I donated it all. I had like 20 solder guns. I had soldering practice boards. I had all of
[01:43:16] this stuff from the school. I had all the chip. I mean, everything necessary to do this because I
[01:43:20] wanted other kids to have the opportunity to learn it. And they did. And they went on to do
[01:43:24] amazing things. But I never really got time to do it because I was too busy coming up with the
[01:43:27] curriculum and paying people and paying for rent and all of that. And, you know, something would
[01:43:34] have to go if I started doing this. But it does make me wonder if maybe that's something I should
[01:43:42] put into my four hours on set on Fridays to to do that stuff because I find it fascinating and
[01:43:48] the rule is supposed to be that you can do anything and my company is so big that there is
[01:43:54] a group in my company that focuses on electronics and hardware there's a big group that does that
[01:44:00] in fact it's one of the core specialties of our product line is there's a very very very large
[01:44:09] electrical engineering component. And I could transfer divisions and not even be in the HBCML.
[01:44:14] People ask me, like, why would you transfer out of HBCML? It's such a great opportunity, right?
[01:44:18] But I work for a company that's so big that I could have an internal transfer and still work
[01:44:24] for the same company, potentially keep the same salary, and do electrical engineering stuff.
[01:44:30] You know, I could actually do that kind of computer EE stuff. So, you know, up until today,
[01:44:37] at this very moment, I hadn't even really considered that a possibility, but it's kind
[01:44:41] of speaking to me right now. I'm kind of enjoying the idea. So what do you want to be when you grow
[01:44:49] up, right? According to Baz Luhrmann in the Sunscreen Song, some of the most interesting
[01:44:57] 40-year-olds still don't know what they want to be. Well, what about the 60-somethings?
[01:45:03] Would I need to relocate to change my apartment department? Probably. If it's electrical
[01:45:07] engineering, I probably would. But could I? Absolutely. I'm basically nomadic, right? That
[01:45:14] would not even be that far of a move, by the way, if I were to do that. So I'm not going to rule
[01:45:20] that out. I'm not going to rule that out because do I have a ton of learning to get to that place?
[01:45:26] Absolutely.
[01:45:28] Maybe they want to do it before you die, maybe not.
[01:45:31] Right?
[01:45:32] So yeah.
[01:45:36] Let's keep, in the long five-year plan,
[01:45:45] potentially adding an electrical engineering degree
[01:45:49] so that we can include a little bit of--
[01:45:56] computer engineering upskilling on Fridays, including using the Gulligan board to learn
[01:46:05] assembly and see for small microcontrollers as a building block.
[01:46:17] Another reason I like this is because if I put this on a personal learning plan, a professional
[01:46:23] learning plan, and I researched these areas as a potential place for me to do something
[01:46:31] I've always wanted to do, and it actually is something that has a job, a very critical
[01:46:37] job within my company, in a totally different division.
[01:46:41] I mean, I would be basically across the world in a different division, but I could do it.
[01:46:50] I could do it.
[01:46:51] And the justification for this is, hey, you can play with gulagum boards and solder shit
[01:46:57] on Friday.
[01:46:57] You know, I was like, what does this have to do with your job?
[01:47:03] This doesn't have anything to do with your current job.
[01:47:04] It doesn't say anywhere in the HR policy that my exploration of upskilling has to do with
[01:47:10] my immediate role.
[01:47:11] It doesn't say that.
[01:47:12] It says that we get learning opportunities so that we can pursue things that keep us engaged
[01:47:17] and happy and motivated working for this company or potentially another one, that's the goal of the
[01:47:24] policy. And I'm doing that. So yeah, I'm really thinking about this. Potentially add electrical
[01:47:33] engineering degree, include a little computer engineering upskills on Fridays. The guy, by the
[01:47:38] way, the guy that taught himself assembly, he had to pay $2,000 to take the introductory C course.
[01:47:44] And then they made him a TA during the course.
[01:47:49] So he paid to be a TA for them.
[01:47:51] And then they paid him to be a TA after the thing was done.
[01:47:55] But they still made him pay to take the course because of America.
[01:48:00] There was no way for him to test out of it.
[01:48:02] It's just, ugh.
[01:48:05] Potentially, I had an electrical engineering degree.
[01:48:07] Included a little computer engineering upscaling on Fridays.
[01:48:09] Yes.
[01:48:10] Added some building block using Google board to learn CN assembly
[01:48:12] for small microcontrollers.
[01:48:14] Most companies have the policy, you just kind of have to remind your managers that that's
[01:48:23] the company policy because they're the ones with deadlines on the wire if you take four
[01:48:28] hours off or an entire Friday, which is what it used to be, and then they scaled it back.
[01:48:35] New skills not yet scored, computer engineering fundamentals, C for microcontrollers, assembly
[01:48:38] for small microcontrollers.
[01:48:40] I spelled the gula gum. That's it. Yep. Matching the learn hacking repo. I didn't
[01:48:44] I didn't link it to the maker's site because it didn't respond when I checked and
[01:48:49] Electrical engineering degree leans further towards circuits signals and power than computer engineering does
[01:48:55] When you get closer to deciding both curricula including
[01:49:01] I'm pretty sure it's computer engineering. My buddy my my buddy that I mentored he got a computer engineering degree
[01:49:08] and he's writing firmware for Garmin.
[01:49:10] And I'm sure he could be my mentor now.
[01:49:14] I need to look him up.
[01:49:17] He gets me stuff from Garmin for wholesale all the time.
[01:49:21] I have all this contact information.
[01:49:24] I need to contact him and say,
[01:49:25] hey, mentor me how to become a computer engineer.
[01:49:28] Now that he's like flying high.
[01:49:31] He worked for a solar energy company.
[01:49:36] He quit his job as a checkout guy on the first day to go write code in Python for a solar
[01:49:45] energy company.
[01:49:46] And then when he left, the manager of the company called me back and said, do you have
[01:49:52] anybody like this person?
[01:49:53] Because he was so passionate about his job.
[01:49:59] I mean, he would come from entering and he would sit there and talk about his job and
[01:50:01] help how he could do it better.
[01:50:02] Yeah.
[01:50:06] You know, it's funny you say that, C-Bear, because that's where he went.
[01:50:17] That's where you went, C-Bear, C-Bear.
[01:50:22] Okay, I have a really fun question about this, a fun statement about this.
[01:50:27] So, this kid that I helped mentor from the time he was a Minecraft kid, he was like 12 years old,
[01:50:32] just wanted to play Minecraft, have a server.
[01:50:33] Now he's going to make a firmware at Garmin.
[01:50:36] And he is, I'm doxing a little bit here, but his mom is an airline pilot.
[01:50:42] And they flew all over the country.
[01:50:46] He got fours on his AP, he kicked butt on SATs and his AP computer science and everything, right?
[01:50:55] So high, he was like so stinking high on his AP computer science stuff.
[01:50:59] And he could go to anywhere he wanted.
[01:51:02] He knocked his SATs out of the park.
[01:51:06] And so he had Carnegie Mellon, he had MIT courting him, he had Harvard, he had everybody.
[01:51:10] Everybody was courting him.
[01:51:12] They were sending him, please, please, please come to our school, because he taught himself.
[01:51:15] He was able to put in his college application that he had created his own circuit boards
[01:51:22] and had them sent from China through DHL and coded them in assembly.
[01:51:28] And he put that in his, here's why I want to work in your school, because you have this.
[01:51:35] You know what he did? After evaluating every single big school, Carney Mill and specifically
[01:51:41] Harvard, MIT, a lot of the Southern California colleges, Stanford for sure, he denied all of
[01:51:49] them and he ended up going to UNC Charlotte in Raleigh. No, he went to NC State. He went to NC
[01:51:57] State in Raleigh. You know why he went there? Because they had the best computer engineering
[01:52:01] program in the nation they have they had more resources he goes he said he's like i have never
[01:52:09] seen that lab i mean he walked into the lab and he said his eyes just exploded because it's like
[01:52:14] there was so much like ee gear just lying around that he could just put together and do it he's
[01:52:21] like that's why i went there i went there because they had the best possible lab for electrical
[01:52:25] engineering computer engineering and had the best computer engineering program and they were a good
[01:52:28] deal. And so he basically just snubbed the Carnegie Mellon and MIT and said, screw you guys.
[01:52:36] In fact, it was really funny because he was like throwing shade at MIT for having a horrible
[01:52:42] computer engineering lab. He's like, oh my God, their lab's horrible. He was like 3D printing
[01:52:49] two circuit boards at home at 18 or 17. What? No thanks, you're going to NC State. Yeah. Yep.
[01:52:59] Yeah, he did. So, you know, it's kind of funny because, I mean, that college is right here. I
[01:53:05] could totally go to it. I don't know that I would need a computer engineering degree to move over,
[01:53:12] but that's, you know, there's a, I made another video that's recently going to be republished
[01:53:22] about whether you need to certify or not, and it kind of follows, like, should you get a degree or
[01:53:27] not? There are some, some careers that benefit more from a degree, and I believe that computer
[01:53:33] engineering is one of them. Electrical engineering, computer engineering, I think that those,
[01:53:38] those specific degrees are worth a lot more than a computer science degree for
[01:53:46] sure. A computer science degree is a complete waste of time unless you want to
[01:53:50] work in the science of computers teaching it. Okay, so this has been really
[01:53:56] useful. Thank you for this, guys. I'm actually going to take a little bio break
[01:54:01] here and I'm going to pause the video. We'll be right back. All right, so we're
[01:54:06] We're wrapping up.
[01:54:06] We only have about an hour left for this stream.
[01:54:09] And I feel like this is a good first upscaling stream
[01:54:13] because I've been going through a lot of the processes
[01:54:17] that I wanted to go through for myself for a long time.
[01:54:22] And I've uncovered a bunch of valuable things
[01:54:25] about what I really want to do
[01:54:26] as opposed to what I have to do for my job.
[01:54:29] So with a five-year plan focused on computer engineering,
[01:54:36] And the immediate term, keeping up with HBC, SysDEML programming,
[01:54:43] I think that that adds some stuff to it.
[01:54:47] There's a few things that I need to add specifically
[01:54:50] that relate to my immediate job.
[01:54:53] And assuming that I keep this job going forward.
[01:54:57] And I need to put those in the list.
[01:54:59] So, add Slurm,
[01:55:02] Kubernetes,
[01:55:06] and creating my own assistance from transcribed videos and documentation sites and repos to
[01:55:27] the list. All right, so I added three items to your skill stack and pushed them to PR2.
[01:55:57] Slurm Kubernetes, building my own assistant from video transcripts, documents, and repos.
[01:56:01] I read assistant as assistant, yes.
[01:56:03] The commit is signed, PR is merged.
[01:56:06] For the assistant, your videos repo is the first ready source, yes.
[01:56:11] Transcribe videos, we've already been working on this.
[01:56:13] Hey, Ad, how you doing?
[01:56:16] We're making videos on upskilling.
[01:56:18] Is future plans also mentioned an MCP server built on that data, yes.
[01:56:23] a small first version could search through those transcripts and cite the version through type sap
[01:56:27] that would be a great project. Now this now has nine skills all unscored. You can send now and
[01:56:33] goal pairs for any of them whenever you're ready. Show me skills again.
[01:56:39] Okay so let's do the skill stack evaluation.
[01:56:51] open code okay so on open code i would say that i am a three again the evaluation is
[01:57:03] heard the term describe it beginner proficient enough to be paid i think i think open code i'm
[01:57:11] probably a four now i've been using it all day at work so i don't think i need a lot of extra work
[01:57:17] there. What do I need to be? I want to be a five. I mean, let's just be real. Okay, so
[01:57:31] B-Rap. B-Rap, I don't know if I need it at all. I think right now, actually, I'm going to ask,
[01:57:44] What should we do when we do not know what the goal is because we don't know if the skill
[01:57:55] is relevant to our future plans yet?
[01:57:58] Oh, are you going in for an interview?
[01:58:03] Josh, seriously, good luck.
[01:58:05] It's not fun.
[01:58:09] Nobody likes that.
[01:58:10] But you should remember who you are and all that.
[01:58:14] you got an interview in 30 minutes damn really you people please like be well and by the way
[01:58:24] know that you'll be okay if you don't get it but go in there can i just the one bit of advice i
[01:58:30] would give anybody interviewing demonstrate legitimate interest in the company when they
[01:58:35] ask you at the end do you have any questions for us ask them a question like okay so and
[01:58:44] use the word when. When I start working for you, what is the most important thing that I need to
[01:58:49] learn right now to hit the ground running? Most important question you can ask at the end of an
[01:59:01] interview. It puts them in a frame of mind and then they've already hired you. It demonstrates
[01:59:11] that you already are chomping at the bit to help them make money and that you have interest in the
[01:59:17] company. And you've got to say it legitimately. You've got to be authentic. You can't lie about it.
[01:59:24] Don't ask how much time off do I get.
[01:59:28] The question is, at the very end, I said, do you have any questions for us? And I said,
[01:59:41] um, when I start working for you, what is the one thing that I could focus on right now so that when
[01:59:49] I come on the first day, I can hit the ground running for you that you need the most? It does
[01:59:55] two things. It, one, it shows them that you want the job and that you're already thinking about it
[02:00:01] too. It helps them distill what work you are going to be doing in very specific terms of like,
[02:00:09] what's the specific tech or whatever I need to learn?
[02:00:11] And it's really great because then when you actually start,
[02:00:16] you've already answered the question of what you should work on.
[02:00:18] It's already covered.
[02:00:18] And it might actually launch another conversation.
[02:00:22] Like, well, we could have you do this.
[02:00:24] If they start waffling because they don't know what you're going to do,
[02:00:29] danger sign.
[02:00:34] If they say, well, okay, you need to learn KubeSpray and Kubernetes because we're in the middle of a Kubernetes upgrade.
[02:00:41] You're like, I'm on it.
[02:00:42] And you leave there as if you just took an action item from the team.
[02:00:46] I'm telling you, that's the best way to engage them at the end of an interview.
[02:00:52] So, all right.
[02:00:54] So, we're back to the stuff here with my skill stack.
[02:01:03] Okay, so I asked my AI the question, what should we do when we don't know if the goal,
[02:01:12] I just heard about a new thing that I want to put in my skill stack, but I don't know
[02:01:16] how much I need to learn it, if at all.
[02:01:19] Somebody mentioned it to me at some conference or on a live stream, and I don't know if I
[02:01:24] even need to learn it.
[02:01:25] So I asked my AI, and it says, mark the goal as a question mark and make your first aim
[02:01:31] to just learning enough to decide.
[02:01:33] That keeps it distinct. I like that. Let's do that.
[02:01:35] Score the goal with question mark. Got it.
[02:01:38] Drop it or remove it later.
[02:01:41] Then judge the relevance.
[02:01:43] Does it appear in the postings of your target roles?
[02:01:45] Does a mentor or something of your team think it matters?
[02:01:47] Does it support your current work or the move towards computer engineering?
[02:01:51] Thank you. Good help.
[02:01:55] All right, so back to the list.
[02:01:59] b rap so so open code oc oc i i am a four out of five i want to be a five
[02:02:08] b rap is a big old i have no idea
[02:02:16] b rap is a one out of question beads is a one out of question computer engineering fundamentals
[02:02:29] is a one, no, I'm kind of a two.
[02:02:34] No, I'm a one.
[02:02:36] I mean, let's be real.
[02:02:37] I really am.
[02:02:39] I'm a one, but I kind of want to be a five.
[02:02:42] I do, that's a long ways to go
[02:02:45] because it's a very big, all-encompassing thing.
[02:02:49] It's probably more important for me to break down
[02:02:53] computer engineering to smaller items
[02:02:56] in my skill stack at some point.
[02:02:59] um, yeah. So, let's do that. Uh, C, E, C, E, I'm a one out of a, one out of a five. C for micro,
[02:03:14] small microcontrollers. I don't think that's relevant. I am probably a two for that. I can
[02:03:22] code in C. I have coded in C. I've been paid to code in C, but not for microcontrollers.
[02:03:28] So I'm going to put kind of a 2 there.
[02:03:30] I don't know how good I need to be for that.
[02:03:34] I don't know how good I have to be for that.
[02:03:37] So we'll come back to that one.
[02:03:41] And let's see.
[02:03:48] So assembly for small microcontrollers.
[02:03:50] I don't know any assembly.
[02:03:53] I can read assembly kind of.
[02:03:55] Kind of.
[02:03:56] I mean, he said, you know, hesitantly.
[02:03:59] For assembly, I'm definitely a one.
[02:04:08] To tell you the truth, I really want to be a five, but I don't know if it's relevant.
[02:04:15] And I think it might be.
[02:04:17] Look, C and assembly are relevant for hacking and security and lots of other reasons.
[02:04:24] When it comes to microcontrollers, though, not relevant.
[02:04:28] So I need to figure that out.
[02:04:33] I might have to reword those skills to just say C, an assembly.
[02:04:36] But, you know, the AI has qualified it like this, and I like that because that forces me to be honest.
[02:04:45] Slurm.
[02:04:46] So Slurm, Slurm right now, I am a 2, not really a 3, because I can't install it.
[02:04:55] I can use Slurm, but I need Slurm administration, which is a totally different thing.
[02:05:00] So I need to put that on there, Slurm admin.
[02:05:04] Using Slurm and adminning Slurm is quite a bit different.
[02:05:08] I do want to be a 5 on that.
[02:05:10] We have a team member who is definitely the 5 on the team, extended team, I should say.
[02:05:16] Kubernetes, I need to maintain my level of professionalism here.
[02:05:25] I am not the team expert, but I am able to work in it proficiently to be paid because
[02:05:34] I am paid for it right now.
[02:05:36] In fact, I wrote the K-Login program that everybody in the company uses just to log in.
[02:05:45] Anybody who logs into Kubernetes runs through code I wrote.
[02:05:47] So Kubernetes, I would say, I'm not the subject matter expert for sure.
[02:05:55] There's definitely people better than me.
[02:05:57] And I really don't need to be.
[02:05:59] I really don't need to be.
[02:06:01] Hey, Krypton, how you doing?
[02:06:04] Thank you for the fall.
[02:06:05] Hope you're not a bot.
[02:06:14] building my own assistant for video transcripts and stuff like that.
[02:06:17] I want to do this, but this is not related.
[02:06:23] Actually, it is, because I just had a meeting yesterday,
[02:06:25] an hour-long meeting of going over the LLM that we need to create
[02:06:29] to go over our documentation, our user-facing documentation.
[02:06:33] You guys just want to jump catch game?
[02:06:37] Nice, noise.
[02:06:39] Is that still up?
[02:06:41] I turned the Stream Avatars off for a second, sorry, because we're making videos.
[02:06:49] For those of you on YouTube who don't know, they're playing Stream Avatars in the background,
[02:06:54] probably.
[02:06:56] This is what it looks like.
[02:06:58] But I feel like it's a distraction from the YouTube video.
[02:07:03] What do you think?
[02:07:04] Leave your comments below.
[02:07:06] Do you think it would be okay to watch the Stream Avatars doing their thing while we're
[02:07:10] doing or upscaling or would you rather not be uh you know forced to see all these avatars on the
[02:07:18] screen you can leave the comments my current position is that yeah you don't want to see that
[02:07:23] but that's what they're doing so uh let's get rid of stuff building my own assistant from yeah okay
[02:07:33] so that yeah building assistant that is for me I am like a 1 and I definitely
[02:07:46] want to be a 5 on that I want to be a 5 so let's have it add my ranks and then
[02:07:52] I'm gonna pick one and start working on it with the time we have left how much
[02:07:59] time do we have left we have oh we only have like 10 20 minutes before I have to
[02:08:03] go back and do other stuff. I don't think I'm going to stream coworking at this point right here.
[02:08:09] I'm going to go ahead and delete that one. It's just, it's pushing too close to other stuff. I
[02:08:15] need to make a meal and I need to take care of some personal stuff. So anyway. Okay, so what does
[02:08:26] it say here I had your scores computer engineering and fundamentals now five the
[02:08:36] gap okay so it well that's cool it organized them by it ranked them slurman
[02:08:42] administration open code is a five three is the four okay so exploring
[02:08:47] exploring exploring yeah the gap because it shows my gap now yeah I have a big
[02:08:54] goals, skills gap. And I used to say that when you're doing this planning that you should
[02:09:03] identify two skills and one that you feel like you have to do that's not fun and one that's
[02:09:14] super duper fun. And then you work on the non-fun one while you can. And then when you burn out of
[02:09:22] it, you fail over to the fun one so that you continue working towards your goals instead
[02:09:27] of failing over to playing your favorite video game.
[02:09:29] So you can do that if you want.
[02:09:34] I'm going to actually add a mention into this.
[02:09:37] Add something to the ReadMe recommending to identify two primary skills, one that is less
[02:09:48] fun to work on but needs to be done and another that is super fun to work on so that when burning
[02:09:56] out of working on the unfun one, you can fail over to the fun one and continue working towards
[02:10:04] your goals instead of failing over to playing your favorite video game.
[02:10:11] The reason we do that is because video games make us feel successful.
[02:10:15] They give us dopamine, they give us everything that we want.
[02:10:19] Some of the video games are very creative.
[02:10:21] So they feed that addiction to the feeling of being successful.
[02:10:31] A lot of people have a hard time translating that feeling into feeling successful while
[02:10:39] learning a skill.
[02:10:41] But it is the same thing.
[02:10:42] It just takes longer to develop.
[02:10:46] And this is why creativity, people who do painting or arts or modeling or any of these
[02:10:51] things, they find benefit in it because they get the creative chemical hit from the dopamine
[02:11:01] by seeing themselves succeed and feeling themselves making something new.
[02:11:07] That's why computer games are so addicting, because they have capitalized on that and
[02:11:12] given you sort of a junk food version of it.
[02:11:17] But if you eat your veggies, which are good, by the way, if you cook them right, if you
[02:11:23] roast them and you put the right stuff on them, they're really good, then you will tend
[02:11:29] to want to do things that produce dopamine, but in a much more slow way.
[02:11:32] So for example, for me, working on the Gulligan board is like, I am chomping at the bit to
[02:11:37] do that.
[02:11:38] Other people would be like, "What?"
[02:11:39] They would be completely bored by the prospect of doing that.
[02:11:43] In fact, I want to do it so much that the guy has discontinued the board and you have
[02:11:46] to order your own and I want to take on the whole project, pick it up again, and keep
[02:11:51] it moving forward because I believe in it so much.
[02:11:53] That's how motivated and fun that particular project is to me.
[02:11:58] Keeping my Kubernetes and Slurm skills up, not so fun, okay?
[02:12:02] so fun. Slurm is okay. It's a thing. It's necessary. It's a really important part of my job because I'm
[02:12:09] doing machine learning and, you know, big model crunching and everything. But I really don't like
[02:12:14] it. I mean, it's not that I don't like it. It's a good product. It's that it doesn't make me
[02:12:20] excited. Right. Building my own assistant. Also really, really excited to do that. So I need to
[02:12:29] identify, you know, I need to split the time. So every Friday or whenever I'm setting aside my
[02:12:34] upscaling time, I'm going to identify two things. And for part of that time, it's going to be,
[02:12:40] you know, slogging through the thing that I don't want to do. But the thing that's cool about that
[02:12:47] is that, you know, instead of playing my favorite game, Dota 2 right now, at the end of the day,
[02:12:53] I've been playing it since 2012. I'm addicted. And I play that at night. Instead of doing that,
[02:13:00] maybe I'll want to, you know, since I put off the fun learning project, maybe in my brain,
[02:13:04] maybe it'll be more of an attraction than the other one, right? So I'm going to go ahead and
[02:13:13] add this. I added your recommendation to the readme, the unfun one, less fun to work on,
[02:13:19] but it needs to be done, super fun to work on. When you start putting out the unfun one,
[02:13:23] fell over to the fun one I didn't choose your two since okay and see the
[02:13:29] going wait what the AI literally guessed mine the AI guessed mine oh my god this
[02:13:38] is a little scary y'all the AI the agent sonnet literally guessed my two and
[02:13:47] recommended them to me I didn't choose two for you since you only know since
[02:13:51] Only you know which are fun, but my guess would be that slurm administration is the one that you need to do
[02:13:58] because I added it at the end and
[02:14:00] C on the Google Gum board is the fun one. Hell, yeah. Hell, yeah. If you can tell me the parent, you know me too well.
[02:14:17] It's like working with C3PO. My recommendation, sir, would be slurms. You seem to not be as interested in slurms, I can tell by the inflections in your voice.
[02:14:26] But when you're talking about seeing the Gulligan board, you have a distinct
[02:14:30] high-pitched vibration in your voice, which indicates that you like it so much more.
[02:14:38] Indeed, C3PO. I took that as a yes and added a parrot and read me.
[02:14:44] Damn straight.
[02:14:47] Storm administration, two now, goal five, commit a sign in and push.
[02:14:51] Since C is now your primary school, you might replace the question mark with a goal.
[02:14:55] I'd suggest four, but I want to learn C for embedded hardware, microcontrollers.
[02:15:06] I don't want to learn for anything else.
[02:15:08] I suggest four, proficient enough to be prepared for it.
[02:15:11] That's your call.
[02:15:11] You know what?
[02:15:12] That just made my heart go pitter-pat when I put a four there.
[02:15:16] That means something, y'all.
[02:15:18] That means that I want to do that.
[02:15:20] So I've always wanted to do that.
[02:15:22] I'm always buying device drivers and Linux books
[02:15:26] and never reading them, stuff like that.
[02:15:28] So yes, for on C. OK.
[02:15:37] Well, we just figured out what my advent of code is going to be.
[02:15:42] I'm gonna advent, I'm gonna invent my own advent.
[02:15:47] See what I did there?
[02:15:50] I said, I'm gonna buy myself,
[02:15:56] I'm gonna buy myself a Google board from China.
[02:15:58] It's gonna get here on December 31st.
[02:15:59] You watch.
[02:16:00] It's gonna take forever.
[02:16:02] I said receiver must micro control is a goal of four,
[02:16:04] so it's now two with a goal of four.
[02:16:05] The change is signed and pushed.
[02:16:07] Adventist us.
[02:16:12] Oh, the primary repairer now has clean targets. Primary repair, slow administration, unfund.
[02:16:18] The C-PERS, they literally put unfund right there.
[02:16:23] This leaves B-REP, beads, and assembly still being unexplored. The PR is a merge. Say merge and you're and when you're happy, merge, yo.
[02:16:32] I think that's going to conclude my session. Other than
[02:16:42] You know what I can do while I wait for the Google board?
[02:16:44] Okay, let's actually take some actions here at the end.
[02:16:46] Let's, based on this plan, let's get something rolling.
[02:16:50] I want something to start, you know.
[02:16:55] I squash and merge the plan.
[02:16:56] You're on main and target role and target queue.
[02:17:00] Search postings for HBCL.
[02:17:01] Good next step.
[02:17:02] Search postings for HBCML systems.
[02:17:04] Roles that draft and draft a rank skills list.
[02:17:06] Explore B-Raptive assembly.
[02:17:08] Turn on your...
[02:17:09] So my agent's already recommending what I need to do.
[02:17:13] If I had a mentor, that's what the mentor would say.
[02:17:16] Turn on the global open code rules.
[02:17:19] They weren't linked yet.
[02:17:22] Yeah, I need to do that.
[02:17:28] I need to run setup and drop a code.
[02:17:31] OK, so yeah.
[02:17:38] Let's actually open this.
[02:17:40] Though, just for the YouTube video purposes,
[02:17:49] I will put a link to the video in the video description
[02:17:54] to the rwxrobs/learning, I could have put PLM or whatever,
[02:17:59] I'm sorry, PLP, Professional Learning Plan.
[02:18:04] I don't know what it's called.
[02:18:06] and yeah so and here we go and we have the goal we have the the fun ones and
[02:18:18] fun ones we have my little ranking alternative to do as my goal here pick
[02:18:29] two primary reason from the unfund one my current pair unfunds on
[02:18:33] administration funds c for microcontrollers uh to build a skill stack to invent a specific job
[02:18:39] c is targeting a role uh how do i pick a specific job the repo is public don't record a mentor's
[02:18:47] name contact details or comments here without permission yes current target systems development
[02:18:51] engineer hbcml is the role i hold now and want to maintain i enable software engineers who are
[02:18:56] entirely blah um posting a mentor yeah for starters i want to work for a company that
[02:19:03] that produces an actual product or service
[02:19:05] that promotes humanity.
[02:19:06] Machine learning can support that product indirectly
[02:19:08] as it does in my current role.
[02:19:09] I also confess that I want the product to be profitable
[02:19:13] so that the pay is better.
[02:19:15] Kinds of organizations that interest me,
[02:19:16] a research firm, communications organizations,
[02:19:19] government agencies like NOAA,
[02:19:21] potentially a bank or insurance that hasn't sold out,
[02:19:23] the healthcare industry,
[02:19:24] bigger companies such as NVIDIA.
[02:19:26] Set the direction, write down my professional goals
[02:19:28] and personal goals.
[02:19:29] I haven't done this yet, I need to do this.
[02:19:31] Check, choose my company, choose a role or title,
[02:19:36] find a potential mentor, questions to ask,
[02:19:38] identify the skills, list every skill,
[02:19:40] rank by importance, essential, the mentor says so.
[02:19:46] Well, when the postings and the mentor disagree,
[02:19:51] you know why.
[02:19:52] This stuff here is, what, oh damn.
[02:20:01] Your remote IT jobs, yeah, those are hard to get, man.
[02:20:05] I've never been hired for a remote IT job
[02:20:09] when I didn't already have a remote IT job.
[02:20:14] I think they're much, much harder to get.
[02:20:17] Because employment's about trust,
[02:20:24] and it's harder to trust you if you're hiring a remote around the gate.
[02:20:30] I just mean, I don't trust you.
[02:20:31] It just means it's harder for an employer to trust somebody.
[02:20:34] They don't have any idea about their job,
[02:20:37] you know, their work ethic or anything,
[02:20:39] because they, you know,
[02:20:41] unless it's a really progressive company
[02:20:43] that has solid ways of managing remote employees.
[02:20:45] It's being rejected by a remote role,
[02:20:50] I wouldn't take that as a hard hit on your skills.
[02:20:57] that's largely probably more about the role itself than you i mean it might be that you
[02:21:06] don't match their skills but that's you know no i seriously i i very rarely have heard of anybody
[02:21:13] getting hired out of the gate who was who had in-person experience for a company um
[02:21:21] And then suddenly, you know, I said, hey, I want a 100% remote job.
[02:21:24] It does happen.
[02:21:27] I mean, I got hired by IBM as 100% remote, but it was also 70% travel.
[02:21:32] And then that entire job went away in the first month I was working there because of
[02:21:35] the collapse of the mortgage market.
[02:21:36] And I had to scramble to get another job before they let me go.
[02:21:40] After having just quit my other job.
[02:21:42] It was scary.
[02:21:44] And I had two kids at home and a wife.
[02:21:45] And I was the only income.
[02:21:46] It was terrifying.
[02:21:49] anyway so we gotta wrap this up let's say generate the skill stack yeah okay it seems that i gotta
[02:21:59] make a comment here it seems that the skill stack from the main readme and the target role information
[02:22:06] is somewhat redundant and repetitive can you make the two synchronize somehow
[02:22:10] or remove it from one or the other so it's only in one place
[02:22:19] I'm trying to stay positive. Yeah. Well, I, how are you getting the interviews, by the way?
[02:22:28] Are you going through recruiters? If you don't mind my asking, I'm answering the questions of
[02:22:33] somebody in our chat who just had a rejection. So you're applying through Indeed. Yeah, that's why.
[02:22:42] That's the first problem. You'll never get a job through there. I please don't misunderstand. I'm
[02:22:48] not attacking you. I have never heard of people getting cold call application jobs through Indeed
[02:22:57] or LinkedIn or anything. A few people always tune in right now. And I'm going to please put the
[02:23:02] comments down below if you have done this. But I'm going to say it again. Employment is about trust
[02:23:10] and trust comes from personal relationships and personal relationships come from networking
[02:23:16] And networking comes from meeting people in person, at meetups, at conventions, through family members, through friends.
[02:23:26] Every single job I've ever had in my entire life has come from somebody I've known, including this current job, which pays very well,
[02:23:37] which I got from somebody on a Twitch live stream who followed my situation, knew that I was looking
[02:23:44] for jobs, said, let's interview. I interviewed and got the job. The point is, because employment
[02:23:50] is based on trust, it's easier to trust people and initiate the process. And by the way, every
[02:23:56] single time that I've gotten a job, there's always been an HR snafu that the people who hired me and
[02:24:04] interviewed me ran around because the HR gate is always a pain in the butt. It always is. So what
[02:24:15] they'll say is, well, we have to post this position for a day because we're required to do that,
[02:24:22] but you got the job. And so then they post the position. Probably 100 people apply for that
[02:24:29] position, but the position's already been filled. Maybe it's even posted on Indeed. And then they
[02:24:34] they immediately hire the person they've already interviewed who's coming in through the back door
[02:24:37] because they know somebody. Because they trust that person better rather than some clean call
[02:24:43] hire that they interviewed. You know, the person for whom you have an internal teammate vouch.
[02:24:50] The current team that I'm on, the manager hired two people that she worked with before.
[02:24:59] I don't know if I agree with that, but that's how it happens.
[02:25:03] Oh, I know these great people that are very trustworthy.
[02:25:06] I'm going to put their names in.
[02:25:08] They got the jobs.
[02:25:09] Those jobs were posted.
[02:25:10] They were posted.
[02:25:11] They've been posted for a long time, but the people who got hired were the people who knew
[02:25:15] the person on the team, in this case, the manager, which I think is probably not a positive
[02:25:20] thing.
[02:25:21] I don't think managers should be hiring people they used to work for.
[02:25:23] I think that that's a bad idea, frankly.
[02:25:27] Now, I didn't used to think that's a bad idea, but I do now, because for reasons I don't
[02:25:33] want to get into, but the dynamics of the team are much different when your manager
[02:25:39] has a vested interest in the success of the person they hired because they recommended
[02:25:45] directly that person.
[02:25:46] That is, it's one thing for a team member to recommend that person and have that same
[02:25:52] vested interest.
[02:25:53] It's another thing when the manager who's in charge of performance reviews and hiring
[02:25:57] Firing people is now the one whose name is on the line when they make a bad hire, if that hire came
[02:26:03] from their previous experience. It's not nepotism, but it's something like nepotism, and it's very
[02:26:10] dangerous, and I strongly suggest against that. Clearing HR is always the struggle. That's why
[02:26:17] when you go through Indeed, you're going through the gated front door with people who have lots
[02:26:24] and lots of things that are going to keep you from even going through that door. Do you know
[02:26:28] when I told my interviewer, I have never used Kubernetes and I was being hired for a Kubernetes
[02:26:34] role. Do you think I would have made it through the HR front door? They would have filtered my
[02:26:38] resume like in microseconds. But I actually had somebody in my interview say, that's fine,
[02:26:47] you'll learn it. It's clear from your resume that you'll have no problem picking this stuff up. We
[02:26:53] want you on our team. And I had no official Kubernetes experience on my resume and I was
[02:26:59] interviewing for a Kubernetes support job. And you've got to know that that first week or three
[02:27:04] that I was working on there, I was busting my ass to learn Kubernetes. And it hurt. It hurt me,
[02:27:11] but I did it because I had proven I could do it. And I could talk about how I had done these sorts
[02:27:16] of things in the interview because my resume hadn't been filtered. It had been hand delivered
[02:27:21] by somebody on Twitch to the manager saying, and I quote, you would be a fool not to hire this guy.
[02:27:27] And so the HR gateway wasn't in play. If you want a job, you have to figure out how to get
[02:27:39] around HR. Because HR will never, if people, if companies only hire people that come through the
[02:27:47] HR gateway, they would die. They would die. The HR departments in every single company I've ever
[02:27:53] worked for are disastrously bad at recruiting good talent. The good talent comes from either
[02:28:01] somebody who you know who's in the company or a recruiter who knows what he's doing or her.
[02:28:05] And it's very hard to find a trustworthy recruiter. They're not on LinkedIn, I guarantee you that.
[02:28:10] A good trustworthy recruiter usually comes through a recommendation from somebody else
[02:28:15] and in fact that's exactly how I got my IBM job there was a really great recruiter who helped
[02:28:22] another guy get his job when he left and he landed you know really good and I told the recruiter I
[02:28:28] said look I can't talk to you I'm sorry but he's like man this guy recommends you a lot and I'm
[02:28:32] like it's like I said man I can't I'm really really busy don't talk to me unless you can pay
[02:28:37] another 30k he's like can you be in Dallas next week and I went into Dallas interviewed and got
[02:28:42] the job. Because I thought I was putting him off by asking for so much extra money. And then he's
[02:28:48] like, no, that's actually the going rate. And I was like, what? Because it's a recruiter. The
[02:28:54] recruiter deals with what people cost. So find a recruiter. The bottom line is don't go through
[02:29:00] the gated front door that's being guarded by idiots. Go around that front door and find the
[02:29:07] people that you're actually going to be working with or for and talk to them. And if you can't
[02:29:12] find them, talk to a quality recruiter instead. I don't like LinkedIn profiles. I think LinkedIn
[02:29:21] profiles are a disastrously bad idea. Networking on LinkedIn is really, really bad.
[02:29:28] Every experience I've had on LinkedIn has been horrible. Mark has had good experiences.
[02:29:33] Other people have had good experiences. Mostly I get inundated with offers from horrible recruiters
[02:29:39] and i waste my time with them i would rather end run around linkedin and talk to mark directly
[02:29:49] or to somebody that i meet at a linux meetup i helped three different people
[02:29:53] get c and c coding and operations jobs at 18 because we went to a linux meetup
[02:29:59] that's not an exaggeration i can name them and i met the ceo of the company at the linux thing
[02:30:09] they were presenting. And my guys that I had trained and mentored were there. I met another
[02:30:16] guy who works for a very, very large company that you would know by name that was there because he's
[02:30:23] a Linux guy. And he met my guys. And I met him. And I said, oh, I got a guy who's like perfect
[02:30:28] for you. Can I introduce you? And I grabbed him. I said, hey, come over here. And so I had this
[02:30:34] other guy go over there and meet him. And he got to talk to him and he got to follow him. He ended
[02:30:40] up getting a starting salary job for $100,000 a year. First job, first job. And, and I have,
[02:30:47] I have a glowing, I still have the letter that was written in my nice things because this guy,
[02:30:52] this, this, this guy went up against a bunch of interns and people and stuff like that. And he
[02:30:58] was better than all of them. And they hired him full time after he won out the very competitive
[02:31:03] position for the industry. That all happened because I went to a Linux meetup. All of it.
[02:31:07] That happened because I went to a Linux meetup. I went to a Linux meetup, and I met all these
[02:31:12] awesome people, and we were shooting this shit, and I was like, okay, what? And quite honestly,
[02:31:17] a lot of the kids, and they were kids, that were with me from my Skillstack community,
[02:31:22] they had no idea how to socialize because they're nerds.
[02:31:29] So I had to, like, create opportunities for them to socialize.
[02:31:32] And I'm kind of trying to do the same thing with you nerds.
[02:31:35] I'm like, okay, you need somebody to, like, go in there.
[02:31:39] And that's when recruiters come in.
[02:31:41] Recruiters are sexy, intelligent, fun-loving, social, good communicators.
[02:31:47] They're paid to be cool.
[02:31:49] I once had a recruiter show up in an interview and fix my tie and everything.
[02:31:54] I made sure I looked good because they were so used to taking extremely intelligent, capable
[02:31:59] people and turning them into people that could be employed. That's why it's so important that
[02:32:04] you pay attention to your social skills and to your communication skills and your personal hygiene.
[02:32:10] And I'm sorry I have to say that, but there have been people that I've had to talk to their
[02:32:18] parents about it. I'm like, man, you've got to, this person cannot be, said the guy, you know,
[02:32:23] like, working on his laundry still. But when it comes to, like, getting a job, you can't
[02:32:30] have really bad breath when you meet the guy at the Linux meetup. You just can't, okay? You've
[02:32:36] got to brush your teeth. You've got to not stink because they're not going to hire you. It's going
[02:32:41] to just, you know, and quite honestly, I mean, anyway, I'm not going to overly dwell on this
[02:32:49] point. I'm just saying, yeah, group meetings are where it's at. And quite honestly, I want a lot of
[02:32:55] the IRL component of my live stream now, as well as my YouTube videos, to be going to these Linux
[02:33:02] meetups, identifying them. By the way, it doesn't have to be a Linux meetup, y'all. You can go to
[02:33:08] the node of social. You know how many people I've met that I could potentially get jobs with just
[02:33:12] from the social bike riding. Yesterday, I was hobnobbing with a guy that I had just met. I was
[02:33:20] drinking a beer, and we were about to go on this Noda social bike ride, and he was telling me about
[02:33:25] his job in tech, working remote. He can fly around all over. Another guy, you can see it in my video,
[02:33:32] another guy, we were exchanging information about remote job works, and he shared publicly
[02:33:38] you know that he works for Coca-Cola doing all this other thing I was sitting there and we're
[02:33:43] actually networking over something that we love we were all riding bikes hell it could be anime
[02:33:49] you could go to an anime conference and make friends with somebody who has a job over doing
[02:33:53] this and that thing the key here is even if you have to start on twitch live streams
[02:33:59] if you want a job or you want to do anything in life you want a relationship you've got to learn
[02:34:05] to do social networking, and I'm speaking to myself as much as anyone, which is why I force
[02:34:09] myself to do these social things, because sometimes I like this better, right? I have
[02:34:14] more control of it. It's not as wild. But yeah, so going out to these social events,
[02:34:20] whether they be biking or anime or movies, or the best ones of all, of course, are the
[02:34:26] employment conferences, the one where everybody there is chomping at the bit to hire great
[02:34:29] talent. And those do exist. They're just very hard to find. So I wasn't planning on talking about all
[02:34:37] that, but I feel like that's a good place to end today. So yeah, so the target role changed.
[02:34:42] Let's go back and do a little quick review here. And then I'm going to wrap up. Targeting a role,
[02:34:49] how to pick a specific role. By the way, so you can check this out. This is all free and public
[02:34:55] on Artemis Robb slash learning.
[02:34:58] If you want to reproduce any of this using an agent
[02:35:01] or just by copying the information,
[02:35:05] there's nothing proprietary here.
[02:35:07] There's the comment about bls.gov, about pay.
[02:35:11] We've talked about that before.
[02:35:13] Identifying the skills, meaning generating skill.
[02:35:16] It looks like they didn't do any change to it.
[02:35:19] Remove the blank skill table.
[02:35:22] No, you didn't.
[02:35:23] It's right there.
[02:35:25] It's right there. Is that? Oh, it's the old PR. Never mind.
[02:35:29] Yeah, let me see.
[02:35:32] Yeah, it was linked to the old PR.
[02:35:36] That's why that was happening. This is a new one.
[02:35:40] Yeah, okay, that's better.
[02:35:43] No, it's not. It's still there.
[02:35:46] It's still there.
[02:35:50] Did you push this?
[02:35:52] If you'd rather keep the visible, I can add an importance column to the README.
[02:36:01] And remember, ready by field.
[02:36:05] I made the README, I made the README the only home for the...
[02:36:09] And remove the duplicate target role MD, what?
[02:36:15] I just remember oversyncing, oh, it's poll 3, okay. It's in PR3, yeah, yeah, yeah, yeah.
[02:36:21] Let's just check the PR really quick.
[02:36:26] Let's see what files changed.
[02:36:29] OK, so update, that's what I changed.
[02:36:31] Got rid of that, got rid of that.
[02:36:33] Oh, perfect.
[02:36:34] I just hadn't merged it yet.
[02:36:37] Let's see.
[02:36:38] I can add an importance column to the README.
[02:36:39] The remove ready by field is still covered by step one,
[02:36:46] which I asked for to set a date.
[02:36:48] README table keeps three columns,
[02:36:49] Supposing counts and important scores are no longer recorded in the table."
[02:36:52] Yep.
[02:36:53] That was all stuff it was imagining that it didn't even know
[02:36:57] that I had a thing called a skill stack.
[02:36:58] So it kind of imagined the same thing with extra parameters, which is great.
[02:37:03] Push this.
[02:37:10] What I meant is merge.
[02:37:11] I wonder if it'll interpret that.
[02:37:15] It sounds blah, blah, blah, up here, merge.
[02:37:16] If you have purchased and merge, yeah, merge.
[02:37:20] Cloud, Cloud all the way.
[02:37:22] I'm a big fan of Cloud.
[02:37:23] I don't use Codex.
[02:37:24] I haven't tried it.
[02:37:25] It might be worth using.
[02:37:27] But I already paid for Cloud Pro for a year.
[02:37:29] So I'm kind of on that for now.
[02:37:34] SquashMoresPR3 and Domain.
[02:37:38] Isn't Codex a GitHub thing?
[02:37:40] I would probably not want to use that.
[02:37:45] The single skill stack branch is deleted.
[02:37:47] Oh, it's the OpenAI one.
[02:37:49] Did you know you can use the OpenAI one
[02:37:53] through ChatGPT with just using the ChatGP agent
[02:37:57] and still pay only 20 bucks a month with open code?
[02:38:00] I just found that out yesterday.
[02:38:02] Without using the API one.
[02:38:06] Differently, cloud is much more powerful.
[02:38:10] Is it really?
[02:38:10] Thank you for sharing that experience.
[02:38:13] I'm going to save it.
[02:38:15] Because that's very useful to know.
[02:38:17] My experience, if ChatGPT is the same as Codex, which I don't believe it is, but if it is,
[02:38:26] my experience using ChatGPT to create technical things, which I did.
[02:38:30] I created some overlays and some other fun stuff.
[02:38:33] It was a very convoluted method of doing it because I had to copy and paste and move stuff and everything.
[02:38:39] It was pain. It was a real pain.
[02:38:40] But I did it.
[02:38:42] Yeah, but it would forget things, and it wasn't just context overloading.
[02:38:47] It was a bunch of other problems.
[02:38:49] And I started using the Cloud Opus model, and I eventually ended up spending $5,000 in tokens on $50,000 worth of Nomad IRL software.
[02:38:58] And, I mean, I was absolutely blown away.
[02:39:01] And ever since then, I haven't been interested in anything but Cloud models, period.
[02:39:04] And I don't care how I get the Cloud model.
[02:39:07] That's the only models I care to use.
[02:39:09] If I'm not practicing my Russian and my French with ChatGPT like I used to do.
[02:39:13] The single skill branch is deleted.
[02:39:18] All right, so let's go back and review.
[02:39:21] That got merged.
[02:39:22] Go back into the learning branch.
[02:39:24] Generally request on Friday.
[02:39:27] See the schedule for times.
[02:39:28] Wait, what?
[02:39:29] Where did it find my schedule?
[02:39:39] "How did this agent know about my schedule?"
[02:39:42] "That's slightly disturbing."
[02:39:46] "I mean, that is slightly disturbing."
[02:40:00] "Which agent?"
[02:40:03] "Claude, Cloud Code."
[02:40:04] "No, no, no, no, no, I'm using Cloud, you know that."
[02:40:09] I don't know who you're talking to, Tony Faw.
[02:40:12] I generally work on this stuff live on Fridays.
[02:40:14] See the schedule.
[02:40:16] It found a link to my schedule.
[02:40:18] Sessions are also captured in YouTube videos.
[02:40:20] The videos repo is here.
[02:40:23] Skill stack.
[02:40:24] The skill stack is the list.
[02:40:25] I'm starting to spill skill stack correctly these days,
[02:40:29] so chats can sometimes access other chats.
[02:40:31] Yeah, I think that's what's going on.
[02:40:34] Yeah.
[02:40:36] Now is how well I currently know, understand,
[02:40:38] have mastered the goal. Here's my one to 10 skill based on an interview I had with a very,
[02:40:45] very big company that had me rank myself based on this chart. So that's why I'm sharing it with
[02:40:51] you, because if you assess yourself using this one to 10 score, you will be ready for interviews
[02:40:57] with one specific, very large company that I interviewed with. Did you predict that like
[02:41:06] maybe a year ago. Oh. Anyway, here's my goals. So this skill stack is going to grow over time,
[02:41:17] but this is what I had. This is going to be dictating my upskilling on Fridays going forward.
[02:41:24] We picked the fun and the unfun pair. Slurm administration is the unfun one. C for
[02:41:31] microcontrollers is the fun one and my targeted rule is here described systems
[02:41:41] developers of DE with a potential computer engineer role down the line for
[02:41:49] fun and honestly if I could get a computer engineering job that pays what
[02:41:52] I'm paying out when I'm making now I would probably take it I would probably
[02:41:57] I'll take it.
[02:42:00] Include a little computer engineering, upscaling on Fridays.
[02:42:03] Computer engineering is what I really want to do.
[02:42:05] Potentially add a degree in it.
[02:42:07] Building block, Google MC for microcontrollers.
[02:42:11] All right, so let's wrap up today
[02:42:15] with a couple things, a couple action items.
[02:42:17] So I need to just determine how much work
[02:42:19] it's going to be for me to get the Google on board.
[02:42:24] And we already covered this in a different video,
[02:42:30] but I'm going to wrap up with this.
[02:42:31] So for anybody watching this video on YouTube,
[02:42:35] there are a number of Gulligam resellers.
[02:42:39] The AI can give us this.
[02:42:41] Gulligam is a controller.
[02:42:42] Ascini-based is absolutely amazing.
[02:42:45] Here is the Git repo.
[02:42:51] So add for Ghoulagum, and create a document.
[02:43:02] Actually, how should we do this?
[02:43:15] And tell me how you think we should encapsulate that work.
[02:43:23] I think it probably needs its own repo.
[02:43:25] I don't...
[02:43:31] I need to reach out to the Gulagam engineer again.
[02:43:36] I actually had a really great email exchange with him once upon a time.
[02:43:41] Because I wanted to promote his thing on my live stream because I really liked it.
[02:43:45] but he had already moved on.
[02:43:47] He's another one of these hardworking engineers
[02:43:48] who just doesn't have time to maintain it.
[02:43:51] But the PIC tutorials I'd love to take over
[02:43:56] and learn with them.
[02:43:58] The guy that learned through the Google thing
[02:44:00] is making firmware for Garmin now.
[02:44:02] So, and I actually am gonna reach out to him
[02:44:05] 'cause I think he would partner with me
[02:44:07] on creating our own boards.
[02:44:10] He actually, given his computer engineering degree,
[02:44:12] he could probably improve upon the Google training board
[02:44:17] and help me order an improved version of the board
[02:44:21] that we could then either market or open source.
[02:44:25] I really, really want to do that.
[02:44:28] I need to reach out to him.
[02:44:31] I need to put that in my plan
[02:44:32] because that would be phenomenal.
[02:44:35] And he's also very focused on helping other people learn.
[02:44:38] Put it in his own repo, learn pick alongside learn hacking.
[02:44:42] uh learn game and keep learning from the plans and scores uh the main reason is licensing
[02:44:50] tutorials are cc by essay uh while learning is cco um could you adapt from from them needs
[02:45:00] attribution and the same license so it shouldn't sit under cco okay um
[02:45:06] Um, yeah, learn, pick, readme, set up baseline, readme, ASMC, solid toolchain, link to the
[02:45:17] tutorials instead of copying their zip files, a fork is worth having.
[02:45:20] Yeah, one folder for lesson.
[02:45:23] This is a great idea.
[02:45:24] One PR per lesson, ideally a Friday session.
[02:45:26] You know, we can actually innovate.
[02:45:30] I don't think that the engineer who created Google had anything, had any real solid knowledge
[02:45:34] of git when he started in fact none of it was in git i think it was probably totally new to him so
[02:45:39] following the git workflow for education would have been something new to him but that's something
[02:45:45] i know about so we could add that yeah link but don't copy for sure well his stuff is yeah
[02:45:50] and then we would actually create our own designs based on it uh and give attribution all along
[02:45:57] right um one of the things i have to be really careful for is that he doesn't have a you can't
[02:46:03] sell it thing, because I need to make sure that that's true. Licenses by SA. So what does the SA
[02:46:15] and by SA mean? I forgot. Share like. That means you have to give away all the code, but you can
[02:46:22] still sell it. If you make a thing, so let's say that I make a Google board and I actually
[02:46:30] manufacture the boards and I order them which is what he was doing and he gave it up because he
[02:46:35] didn't have time if I actually make a refined version of the board that's based on his work
[02:46:39] and I say this is a refined version of the original Gulen board and I share all the source code for it
[02:46:44] and how to make your own thing and you can order this from DHL if you want but I have them if you
[02:46:49] want them it's easier that is 100% within the licensing so I and I very much want to do that
[02:46:58] actually because I believe in it so much this is such a great method for
[02:47:03] learning link to the tutorials instead of the files okay all right I'm gonna
[02:47:10] make it so let's do this let's do gh new learn pick it's really see as well it's
[02:47:26] It's not just pick.
[02:47:27] Okay, so.
[02:47:33] Okay, created learn pick.
[02:47:40] Set it up and update its...
[02:47:56] Agents.md so so I can start an OC session from there
[02:48:04] I
[02:48:08] Think guitars too
[02:48:10] Nobody's gonna think of it as like C hard coatings up
[02:48:13] It's not really computer engineering. It's like
[02:48:16] It's really really basic stuff, but I think that's probably
[02:48:20] Probably the way to go
[02:48:26] yeah this has been really fun i'm having this is okay this is what this is what friday learning
[02:48:38] time is supposed to be it's supposed to get you excited about your career again about the thing
[02:48:44] that you're doing instead of getting into the drab humdrum i'm boarding more ancient pearl
[02:48:50] code days where you start to lose interest in your job because you're being forced to
[02:48:54] clean the toilets, basically.
[02:48:56] So, do you use your ML work tools
[02:49:00] like Agent Gateway or still fresh tools?
[02:49:02] No.
[02:49:05] It's Friday.
[02:49:07] Hi, Mark.
[02:49:07] I'm still working here, so.
[02:49:10] Yeah, we're still doing work stuff.
[02:49:13] We're going to bike later tonight,
[02:49:15] but I'm going to be off for a while
[02:49:18] before that happens.
[02:49:19] I set up LearnPick with the agents.md file,
[02:49:22] and you can start an open code session.
[02:49:23] now what's there on main initial commit agents read me the goals set up check
[02:49:31] forget blah blah baseline what lessons folders I had one rule for you to check
[02:49:36] agents should explain and guide and let you write the list of solutions unless
[02:49:40] you ask them to yes I don't want them to write the solutions that's for damn sure
[02:49:44] install x8 and set up okay this is another thing I need to order the stuff
[02:49:49] for this I know that I have to buy a pic controller and I need to or start
[02:49:54] ordering the Gullion boards which probably means I need to order all of
[02:49:56] the little microcontrollers themselves and I don't know where to get that so
[02:50:01] that's all going to go into I want to get that stuff all ordered before I get
[02:50:05] going on this I just learn stuff is all software so I can do that on my own so
[02:50:09] So let's start on OC here.
[02:50:21] Digest all of the content from the existing PIC tutorials and create a shopping list of
[02:50:29] stuff I need to buy to get started, including potentially how to order the board from wherever
[02:50:37] I can get it. Later, we will identify things that may need to be upgraded and potentially
[02:50:47] change the board design for advances since the time the board was originally created.
[02:51:05] programming talking to your computer that's gonna take a while so which has
[02:51:13] its real link so let's just fill up and save it to me what yeah yeah it's
[02:51:24] merging my tutorial links and I'm kind of excited about this
[02:51:35] To the point where I actually might work on this instead of playing Dota.
[02:51:38] Some of you might enjoy that.
[02:51:42] You might have fun with me doing it.
[02:51:44] What'll be fun is I'll be rating Sid all the time because Sid works in the hardware
[02:51:50] side of things, Sid Heresy.
[02:51:52] I don't know how much hardware coding he does, though.
[02:51:58] So I'm really looking forward to networking with people who know this stuff.
[02:52:06] Because I think it's like a superpower.
[02:52:09] I think if you combine proper design and programming with computer engineering and a 3D printer,
[02:52:15] you can literally make anything you can imagine.
[02:52:18] Because with a little bit of mechanical engineering,
[02:52:22] if you have mechanical engineering skills in addition to that,
[02:52:25] you could literally be Tony Stark.
[02:52:28] You can make anything.
[02:52:29] You probably need some chemistry.
[02:52:30] But if you have chemistry, computer engineering, some EE stuff, and some mechanical engineering,
[02:52:40] you can make literally anything.
[02:52:41] And, you know, I'm heavy on the software side of things.
[02:52:46] So, your university years, you live and pick style systems all day?
[02:52:53] Yeah, well, I did not.
[02:52:58] It's so frustrating. I find it frustrating, right? That's kind of that's kind of what I'm thinking. I take mercy of me both open PRs
[02:53:06] Yeah, Github shows both commits are verified both features are pushed
[02:53:12] Go for a prompt would be run setup install. Help me install
[02:53:16] X8 and ask me this is another reason to have a Windows machine
[02:53:21] Because I had this problem with Linux not playing nice with the pick controllers
[02:53:28] "Learnpick" is still private.
[02:53:30] "MakeLearnpickPublic."
[02:53:36] It's the wrong place to do this, but...
[02:53:39] "You're ready to make a compiler that had virtual open codes that would render into real ones,
[02:53:44] but they didn't document it?"
[02:53:45] Yeah.
[02:53:48] Another thing I could do along with this, rather than working on the pick controller stuff,
[02:53:52] is I could actually do the beginner C stuff,
[02:53:55] where we learn to program C and we go through that book.
[02:53:58] And I actually kind of want to do that.
[02:54:02] I'm going to add that to my learning plan.
[02:54:04] I also want to learn C just generally.
[02:54:11] So add that to the skill stack.
[02:54:16] The C rendered to the opcodes.
[02:54:28] don't know. What was the book that we found about sea that we were going to do? There was
[02:54:36] a book I wanted to buy and I didn't ever actually buy it. Head for Sea is really good. It's
[02:54:42] just ancient and it has a couple of bugs in it. It's really good though. We worked through
[02:54:46] it. We did a whole video series working through it. The Definitive Sea Book Guide. I mean,
[02:54:52] we're going to have this sea fight again. I don't want to have this fight with people.
[02:54:58] No, the NEC Center Innovation.
[02:55:03] There's a one from Addison Wesley that I want to find again.
[02:55:07] Added General C Programming.
[02:55:17] Find the book from
[02:55:21] on beginner.
[02:55:27] It's going to be called deep sea diving.
[02:55:35] Ah, ha, ha, ha, ha, ha, ha, ha.
[02:55:39] Learn ASM through C.
[02:55:43] That's what the Google Gun thing does.
[02:55:45] The Google Gun thing, you learn assembly first,
[02:55:48] and then you're like, thank God for C.
[02:55:50] Because you're learning about controllers and reference points and all that stuff before you've even opened C.
[02:55:55] And you don't have to go back and go, what the hell is a pointer again?
[02:55:57] It's a reference to memory.
[02:55:59] What the hell?
[02:55:59] What's memory?
[02:56:00] Blah, blah, blah.
[02:56:00] And if you've already been dealing with memory registers and assembly, you already get it.
[02:56:05] You already get all that stuff.
[02:56:06] And you're like, wait, there's a command for this now?
[02:56:08] When I watched this guy become this superhero for Garmin, start with assembly and then learn C after that,
[02:56:17] I was like totally sold on that approach.
[02:56:20] to learning that whole thing.
[02:56:23] And I'm a little bit leery about learning C
[02:56:26] but without learning assembly first.
[02:56:28] And I know that people are gonna cringe when I say that,
[02:56:31] but learning assembly first before C
[02:56:35] makes a bunch of solid logic to me.
[02:56:39] That is how Unix was created.
[02:56:41] The Unix operating system at, whatever, AT&T Bell Labs
[02:56:47] was created by the guys in assembly
[02:56:52] and they originally made the C language
[02:56:56] in order to create the Unix operating system.
[02:56:59] So learning it in that order,
[02:57:06] to me, seems to have a lot of relevance.
[02:57:07] Like, I think, I just, I don't know,
[02:57:10] but I have a theory.
[02:57:11] My theory is that if you learn assembly
[02:57:13] and you learn it on microcontrollers
[02:57:15] and small chips first, and then you learn it like,
[02:57:17] wow, now I'm working on this big massive Intel chip or something. And if you learn assembly at
[02:57:22] first and then you're like, well, if I was going to write this exact same program and I didn't want
[02:57:26] to go through the pain and hassle of assembly, what would I do? What language would I invent
[02:57:31] to make this easier? Because that's how C was invented. And if you were to actually go about
[02:57:37] that same problem in your head, you would get C better from the very beginning. Because then,
[02:57:45] even though you're only programming a microchip pick three, pick eight or something, right?
[02:57:49] You're programming a pick eight.
[02:57:51] You're programming a pick eight and you're doing an assembly like, oh my God, this is so hard.
[02:57:55] This is a pain in the ass.
[02:57:55] Can I just have a function that does this?
[02:57:58] And then you go to do this exactly in the same tutorial and to write it in C this time.
[02:58:02] That is what the GoogleGum tutorials do.
[02:58:04] And then you go to do the same thing and then you write it in C.
[02:58:07] You're like, oh my God, that's so much easier.
[02:58:09] Because the language was invented to make assembly easier.
[02:58:13] It's called C.
[02:58:15] But you don't understand any of that, you don't value any of that unless you're working
[02:58:25] at the hardware level.
[02:58:27] Not the way you should anyway.
[02:58:29] You're valuing it.
[02:58:30] If you're comparing C versus Python, you're in a completely wrong universe.
[02:58:35] That's just not even worth talking about.
[02:58:39] That means learning how to stack and heat flow.
[02:58:43] But see, learning how the stack and the heap flow are complicated things in a non-microchip
[02:58:48] pick environment, that's why the Gulligum stuff is so brilliant.
[02:58:52] Rather than dumbing down the projects and stuff like that, they dumb down the hardware
[02:58:57] that it's running on because you don't have that many options.
[02:59:00] So you could only, there's only like five registers or something.
[02:59:03] And so you use those registers and you're working on a really simple piece of hardware
[02:59:06] and you get the hardware to do what you want and you realize all the things that's missing
[02:59:10] And then it takes you up, there's like a dozen little chips, and it takes you up to each chip and a thing.
[02:59:15] And you go up to the chip, and the chips get more complex.
[02:59:17] And then you realize, okay, I have to write functions to do things.
[02:59:19] I have to write timers.
[02:59:20] I have to do this stuff.
[02:59:22] And you work up in the chip stack until you get to the point where you can even comprehend what a modern ARM chip is actually doing.
[02:59:31] And it's 10,000 registers or whatever.
[02:59:33] So, you know, I'm sorry, I'm getting very animated here.
[02:59:38] But this, to me, this is the right way to learn C.
[02:59:42] You start with assembly, then you learn C, then you learn other languages that layer on top of C, particularly Python.
[02:59:49] Python is the best language to stub C, to cover up C and hide it.
[02:59:54] PyTorch is a perfect example of this.
[02:59:56] The most important modern framework for machine learning, period.
[03:00:00] And it's really just C under the hood.
[03:00:03] PyTorch is C.
[03:00:08] PyTorch is C. It's not Python. It's C. It's C with a little dabbling happy syntax of Python
[03:00:15] put on the top of it so that people can call C stuff without having to deal with C.
[03:00:19] But it is C. Do not make a mistake. It is C under the hood.
[03:00:23] And the reason that Python is so popular with all of these academics is because of NumPy
[03:00:30] and because of things like PyTorch.
[03:00:33] because Python is the world's best language to write C code in without writing C.
[03:00:39] That's why Zig intrigued me so much because it aspires to be something similar that actually compiles to C
[03:00:46] without having a stub over the top of it, like Python does.
[03:00:49] Anyway, you first learn Mach on 7-bit registers.
[03:00:56] Two of them can be combined into 16-bit accumulator.
[03:00:58] Nice.
[03:01:01] Yeah, and if you learn a picture, you're closer to learning how GPU tensors and shaders work.
[03:01:04] Yes! Oh my god, yes!
[03:01:05] That's what I'm saying.
[03:01:07] I think if people really want to understand GPU hardware,
[03:01:11] and in the age of computer engineering in 2027,
[03:01:14] understanding GPU hardware includes understanding GPU tensors and shaders.
[03:01:18] I mean, come on.
[03:01:19] This is a valid skill.
[03:01:22] Am I going to a bike ride?
[03:01:24] Yes, check my calendar.
[03:01:25] It's in my About section.
[03:01:27] I'm going to go ride the bike at about 4 o'clock.
[03:01:30] So, yeah, Python, okay, Python as an interpreted language to do things in the PHP, Perl, Ruby, Go space is dying.
[03:01:43] Although Ansible is kind of keeping it alive in that space.
[03:01:47] Python will never die now because C is the dominant language for GPUs and machine learning.
[03:02:00] Make no mistake. The most important language for machine learning is C. Not C++, although I think the
[03:02:08] Google stuff is C++.
[03:02:11] The most important language for machine learning and for the whole GPU renovations and everything is C.
[03:02:16] That is the most important language. It just so happens that the best way to bring C to the public is through Python.
[03:02:23] By wrapping up C stuff in Python. And learning how to make a Python stub in C is actually a very
[03:02:30] valuable skill that I have never gotten into. Yeah. Yeah. So, you know, I'm, I'm a little bit
[03:02:41] leery of programming C fourth edition for Madison Wesley. Kuda is also C. Exactly. Mouse. Exactly.
[03:02:51] right? So, you know, I don't think, and quite honestly nobody's teaching C at all.
[03:03:02] They're certainly not streaming about C, not this kind of C. I mean if they're
[03:03:08] streaming about C, it's because they want to do some C++ thing or whatever.
[03:03:11] They're not getting into the source code of PyTorch under the flow on
[03:03:15] Irocuda even, right? And I've already talked about my interest in computer
[03:03:19] engineering. And wouldn't it be interesting if I actually learned how to code tensors
[03:03:24] because I learned assembly and see at the lower end, I got a job at NVIDIA made three times the
[03:03:28] money at 65. I have goals. I think I've established a new goal. Dude, the people who are coding the
[03:03:44] firmware for those GPUs, if you look at the price tag on those GPUs, how much do you think
[03:03:50] a software engineer coding firmware for the latest in video GPU is getting paid right now?
[03:03:54] Is a friend of yours? Of course he is. Everybody's a friend of yours, Tani-Fa.
[03:04:04] Why not do something in quantum? Why not? Do something big that I'll answer if you want.
[03:04:12] i am trying to do something big i'm trying to be able to write code that will run straight on the
[03:04:18] on the gpus so but mostly i want look to be real that is the real goal of mine but more importantly
[03:04:30] is i would like to build a learning track to that for others and it starts with you got an
[03:04:39] out of code and all that other stuff, right?
[03:04:43] But if we can actually chart the path
[03:04:46] to becoming a GPU firmware engineer, I mean,
[03:04:52] that's like--
[03:04:54] she's just small talk.
[03:04:57] Last time I saw people at SpaceX,
[03:05:00] they only hire people who know C. Yeah.
[03:05:02] C is still dominant.
[03:05:04] It's even more dominant now that AI is covering the basis
[03:05:07] that Russ was trying to cover.
[03:05:10] My goal is to promote C and to learn it properly
[03:05:16] and to understand it.
[03:05:20] And I believe the best way to do that is,
[03:05:23] this Addison Wesley, this is the standard textbook
[03:05:26] for everybody who wants to learn basic C.
[03:05:28] But I'm not so sure I wanna learn C this way.
[03:05:34] C++, no, hell no.
[03:05:37] No. No. C++ is too fat to run on a microcontroller.
[03:05:42] I'm going to show you this, okay? I'm going to prove this by trying to run a compiled C code
[03:05:54] and compiled C++ code on the same microchip PIC controller to demonstrate why it's not a thing.
[03:06:03] Because people are not, they do not understand.
[03:06:06] When you're dealing with low-level hardware,
[03:06:08] you do not have room for C++.
[03:06:11] C++ compiles to shit.
[03:06:14] It is really big and bloated and crappy.
[03:06:18] You cut your teeth on this book?
[03:06:21] You did, Ray?
[03:06:23] No way, really.
[03:06:23] It's good? Okay, cool.
[03:06:28] The paperback is, the Kindle's 34 bucks.
[03:06:33] Windows is in C++, thank you for making it.
[03:06:42] Arduin OS, our program in C++, and you've never heard of it and it's not used anywhere.
[03:06:51] Is Rust bloated like C++ 2?
[03:06:55] I don't think so, but I'm not qualified to say that.
[03:06:58] I've heard that Rust is really, really slim.
[03:07:02] I've heard that Rust compiled binaries are really tiny.
[03:07:05] They'll fit on all kinds of stuff.
[03:07:07] It's basically if there's a runtime involved, right?
[03:07:10] Anything that's compiled has a runtime.
[03:07:12] And it's like, does that runtime do stuff?
[03:07:15] So assembly, of course, bypasses the runtime entirely.
[03:07:18] This is why I want to do the Google account thing,
[03:07:23] because you're dealing with microchips that are so small
[03:07:27] that they can't do things.
[03:07:29] People, as soon as they have resources,
[03:07:30] like more registers or things like that or more RAM,
[03:07:34] they start taking liberties with what they do
[03:07:36] with their abstraction layers at the lowest layer,
[03:07:39] including things like LLVM,
[03:07:41] like the low-level virtual machine, right?
[03:07:43] The low-level virtual machine enabled languages
[03:07:46] like Rust initially, which initially was an LLVM language,
[03:07:49] it's not anymore, but initially it was.
[03:07:52] Go never was, by the way.
[03:07:54] Go was always written without a low-level
[03:07:56] virtual manager in the process.
[03:07:58] But the LLVM, that abstraction at the lowest layer--
[03:08:03] not firmware-- but at the lowest layer,
[03:08:04] that has enabled all kinds of amazing languages,
[03:08:08] including Crystal, which is basically Ruby at the low level,
[03:08:13] Clang-- Clang is not C.
[03:08:15] Clang is LLVM.
[03:08:17] It's C syntax, but it's running over an LLVM.
[03:08:21] And C++ on pick is a laughable proposition on pick 10.
[03:08:28] See, Nick, I hope you stick around because I want to be like you.
[03:08:33] I want to be able to say things like that and confidently laugh at them because I'm
[03:08:38] only thinking.
[03:08:40] I just remember my engineer who went through this stuff, who writes firmware for Garmin
[03:08:44] now, who I hope will help us on these streams.
[03:08:47] He's doing this stuff every day.
[03:08:50] I hope that I can convince him to help me learn this stuff.
[03:08:54] "Going makes competition of Java," said, "Yeah, Going is more of a competitor.
[03:08:59] Going is a Python and Java competitor.
[03:09:03] So is Rust to some degree, but Rust fits the space down there with C++ a lot more than
[03:09:09] Go does, I think.
[03:09:10] Go, in his own words, the creator of Go, he said that Go was a simpler version of C, and
[03:09:21] that was the target.
[03:09:24] he saw people writing horrible C code at Google. And he's like, we need to make something easier
[03:09:28] for them to write. And so he wrote, he created Go. He and, and he got, he got the kind of the
[03:09:34] stamp and from the other two guys, but it was mostly him. I don't have proof of that, but that's
[03:09:38] my impression. Arduino needs a bit, needs a bit, needs a big bootloader. Less space for your
[03:09:48] program. Yeah. This is where I really need, I really need, um, I need, uh, I need my good friend
[03:09:57] last miles to like create a new Twitch account and come in and haunt my stream and just like
[03:10:03] scream at me for doing things badly because he's Mr. C. I mean, he, you know, get it, Mr. C. I pity
[03:10:10] the fool. I pity the fool who tell me to use rust. Mr. C. Somebody needs to make that video.
[03:10:18] Go make that video right now. We don't know what's going on with last month, Mr. Dennis.
[03:10:24] I don't know. We don't know where he is. Is this book better than the Bible for sale? I am not
[03:10:29] doing the freaking, I hate C programming language from Kernighan. Kernighan writes horrible books.
[03:10:37] He wrote, he wrote, look, I'm sorry. I'm not going to attack another book. I'm just going to say
[03:10:43] that I don't want to use that book. That's all I'm going to say. I haven't done low-level coding
[03:10:47] that much over a decade ago. Yeah. I don't see the hard way in a book that I enjoy. It's the
[03:10:54] first book where I found mention of the testing. If you want a picture of the future, imagine a
[03:10:59] bootloader stamping on a pick. Actually stamped on the pick forever? Wow. That is super cool.
[03:11:08] I, the idea of that is just like amazing to me. That, okay.
[03:11:14] So here we have to, I only have so much time y'all. Okay. Like I only have Fridays to work
[03:11:22] on this and then my own free time. I'm so excited about this. I kind of want to do this instead of
[03:11:27] playing games at night and stuff. So there's really two tracks here going on, right? There's
[03:11:37] learning general C programming, which is kind of unrelated to the hardware that it's running on,
[03:11:43] which is unfortunate. I still think the primary way to do this is learn assembly and then learn C,
[03:11:47] and then learn general C. That's the path I would like to take for myself. I think learning assembly
[03:11:53] on small microchip pick 10, microchip pick 10s, and then up the chain, learning C, and then learning
[03:12:01] general see on larger controllers, on larger microchips, would be a better way to go.
[03:12:07] You build things and you play music. Wait, am I playing music right now?
[03:12:11] Is my music still playing? Thank God it's not. I thought it was for a second.
[03:12:16] Oh, for your fun? Yeah, yeah, yeah.
[03:12:20] Yeah. Wait, wait. The publisher's never... Let's see. I need to... Let's see. Should I
[03:12:30] Have we had another repo for learning general C or no?
[03:12:37] Object-oriented assembler.
[03:12:42] Yes, I'd make one such as learn C. Once you're ready to start writing exercises, it keeps
[03:12:47] learning as a plan, and it covers, and keeps learning PIC focused on micro drawers, yes.
[03:12:54] need to rob to go to better alerts yeah nick oh thank you for the follow thank you for the follow
[03:13:01] i really really hope to make content that you'll love to troll me on because i'm so bad
[03:13:07] uh marks one five jumps what have i told you i don't have a i don't even want to take a nap now
[03:13:14] i'm like so lit up i'm so excited about this i really want to do this y'all i do i want to do
[03:13:23] this so bad. So, okay, let's do this. Yes, let's make one. There are so many other people on this
[03:13:30] stream that will make fun of me. Ads. Sorry. We need to make an accountability bump. This chat
[03:13:38] later. Mark already trolls my chat, even when I'm not on. He'll put shit in my chat that he
[03:13:46] knows I'll see. He's like, is Rob playing Dota but not streaming it or something? He didn't say
[03:13:53] that yet, which I was yesterday. I'm still recording all of this, you guys. So I hope the
[03:14:00] excitement is conveying to YouTube. This video is all going on YouTube. The chat, they're not going
[03:14:05] to be able to see the chat, thank God. But to the YouTubers out there, I hope that this excitement
[03:14:11] conveys to you too. I hope you'll follow along with me as I... I mean, I know how to write C.
[03:14:18] I've been paid to write fork bombs in C. I've been paid to do all kinds of things.
[03:14:22] I've been paid to debug assembly core dumps.
[03:14:27] But that stuff's kind of fallen out of my frontal lobe memory.
[03:14:34] And I'm kind of excited by looking at it again.
[03:14:36] And I have kind of moved away from the hardware computer
[03:14:39] engineering that I really have always wanted to do,
[03:14:41] but never really done.
[03:14:42] So I'm kind of like a kid in Christmas morning,
[03:14:45] thinking about the possibilities there.
[03:14:47] Speaking of which, let's go back to that.
[03:14:50] Let's go back to the possibility
[03:14:51] getting the ghoul gum board. Here it is. So here is the ghoul gum board. I used to go to the
[03:14:59] streamer's chat while she was offline and said redeems. Wait, what? While she was in media,
[03:15:08] to change your lights? That is cool. So here's Mr. Gulligum himself, David Meckeljohn, from
[03:15:21] one of the most amazing, every once in a while you run into another person, you know, in the
[03:15:27] world, and you're like, I just would get along so well with this guy. This guy created the entire
[03:15:34] Google Gunpick tutorial set because he felt like it was needed and in the world. Not for any other
[03:15:42] reason. He thought, okay, maybe, you know, we need to help people train. He was like, not enough people
[03:15:45] are learning firmware the right way. They're not learning assembly and then C and all this stuff.
[03:15:49] So I'm going to make it. And I got to tell you that whole don't get mad, get busy kind of mantra,
[03:15:53] he followed it. And I think he is awesome. And I, I can't even remember how I found him.
[03:16:01] I can't remember if it was because of the engineer who found it, which often happened.
[03:16:08] There he is.
[03:16:08] There's David.
[03:16:10] Hey, David.
[03:16:10] David's definitely going to find this video someday.
[03:16:13] He's going to find this video.
[03:16:14] He's like, I can't believe people are so excited.
[03:16:16] I hope he does.
[03:16:17] I hope he comes and enjoys me on the stream.
[03:16:18] Why am I not following David?
[03:16:20] What the hell?
[03:16:20] Maybe because I didn't know he had a GitHub until last week.
[03:16:23] He's got 15 whole followers.
[03:16:29] I think this was part of the problem originally.
[03:16:31] I can't really remember this, but when I first discovered him, he has all these great YouTube
[03:16:38] videos and everything, but you had to go to this website and download the zip files.
[03:16:42] I don't remember there being an actual GitHub contribution, and he hasn't contributed anything
[03:16:46] to GitHub all year.
[03:16:47] So I think he's more of a hardware, firmware kind of guy, and he's one of these guys who's
[03:16:54] really laser focused. So he doesn't know Git, which is perfectly acceptable and understandable.
[03:17:00] I've been training people in back channels and Git all year because people don't know it still,
[03:17:05] who, you know, shouldn't know it. But anyway, he's got all these different projects. All of
[03:17:12] his projects are Git. I'm pretty sure this is because somebody said, you know what, you should
[03:17:15] put that stuff out there. In fact, I would suggest he, how long has he had his account?
[03:17:21] I wouldn't be surprised if he created his account to open source his stuff.
[03:17:26] And he went to open source his stuff and was like, how do I open source this stuff?
[03:17:30] And he discovered GitHub for the first time.
[03:17:32] I would not be surprised at all.
[03:17:35] But I'm telling you, this guy knows his shit.
[03:17:38] He really, really knows it.
[03:17:40] He's from Australia.
[03:17:42] Yeah.
[03:17:43] Give me an excuse to go down under.
[03:17:47] If you go to Australia without me, don't...
[03:17:50] Tony, tell me when you're going.
[03:17:51] I want to go.
[03:17:52] I'll save my money up.
[03:17:53] I'll budget my dollars better.
[03:17:57] Wink, wink.
[03:18:01] Everybody knows what that means.
[03:18:03] Who's not on YouTube.
[03:18:05] Okay, so...
[03:18:08] Pig tutorials.
[03:18:08] Ghouligan Pig tutorials.
[03:18:10] 52 people have...
[03:18:12] Wait, what?
[03:18:14] Where have they got...
[03:18:16] okay, here they are. Whew, that scared me. That scared me. He's going to be getting all
[03:18:22] these notifications. No more night in the NHGC. I'm still going to give myself $10 a day
[03:18:31] to eat out or something like that. I don't know yet. Because it's so much more fun to
[03:18:36] stop and get food when we go out on a bike ride. But I don't know. Anyway, let's keep
[03:18:41] going. All right, pit controllers. Okay, so there's all these zips. I have all of this.
[03:18:46] I've cloned all this stuff.
[03:18:47] What I want to do is make my own version.
[03:18:49] I actually offered this to him.
[03:18:51] I offered to make video tutorials and to clean up his tutorials for him
[03:18:55] because they had kind of fallen behind some time ago.
[03:18:58] I have that email somewhere.
[03:19:00] And I think he, I dropped, we didn't, we stopped communicating for a long time.
[03:19:06] I got busy doing other stuff.
[03:19:08] And then here I am again, coming back to it.
[03:19:11] I'm sure there are probably rival approaches out there.
[03:19:15] But to me, this one is just still really resonates.
[03:19:18] Okay.
[03:19:22] For tools, make it and put a reference to that book in it.
[03:19:35] So I'll have my agent make that real quick.
[03:19:45] Yeah, so we're looking at PixieToros, he has the videos and everything, note that in
[03:19:57] the times the series were written, there's been lots of other MPLAB and MPX, alright
[03:20:02] yo, C compilers and even assembler, and of course many new pics have become available,
[03:20:07] alright so we need to ask the AI, we need, wait, which one is this, okay, this is a
[03:20:14] committed. Shopping, yes. Wait, wait, wait, wait, here we go. Okay, my AI made me a shopping list.
[03:20:20] I made shopping.md, all caps. It includes how to order the board, quantities and replacements,
[03:20:27] discontinued parts, tools, and a way to start lesson one on the breadboard before the board
[03:20:33] arrives. Damn, I could just use a breadboard. Nice, I actually know what that is.
[03:20:43] What matters most, programmer, buy an MPLAB.
[03:20:46] Do they have breadboards at Micro Center?
[03:20:49] Maybe there's a reason I live three blocks from Micro Center now.
[03:20:52] Do we need to go to Micro Center tonight instead of someplace else?
[03:20:56] I should go to Micro Center and bike there, and then lock my bike up and walk around.
[03:21:02] They have hobby electronics.
[03:21:06] They definitely have breadboards.
[03:21:08] If they have hobby electronics, they'll have breadboards, I'm guessing.
[03:21:11] What do I do to compile C code?
[03:21:13] Well, that's the thing.
[03:21:15] It depends on what you're making, C-Bear.
[03:21:17] It totally depends on what you're making.
[03:21:20] If you're making embedded, you use embedded.
[03:21:22] I did accountability partnering with a guy who was a remote embedded C engineer.
[03:21:28] And he had a very specific tool that he used to do embedded C programming for chips.
[03:21:33] But his job was making really amazing electronics.
[03:21:37] And he had these big old $1,000 contracts.
[03:21:40] And he'd work on it by himself in the pub.
[03:21:42] You go to RadioShack, yeah, ha-ha.
[03:21:46] So, programmer, buy the NPM, pick it 5, 80 bucks.
[03:21:51] The tutorials, pick it 3, is outdated.
[03:21:53] The cheapest snack, pick it basic problem.
[03:21:55] Do you think Micro Center would have any of this?
[03:22:02] Go to Radio Center.
[03:22:10] There might be a Rainer Shack actually in Charlotte.
[03:22:15] It's one of the reasons it's great to be in a big area.
[03:22:18] There's actually a, there's lots of hackerspaces
[03:22:23] that have this kind of stuff.
[03:22:25] They would probably have it in Charlotte.
[03:22:28] So, "Micro Center can probably cover your tools
[03:22:33] and breadboard supplies, but I don't count on it
[03:22:35] for pick supplies."
[03:22:37] It blocked my redirect request.
[03:22:39] What?
[03:22:39] So I couldn't text prices out.
[03:22:41] Solder an hour, new listed, yes.
[03:22:44] Breadboard jumper, yes.
[03:22:48] Breadboard LEDs, yes.
[03:22:50] Multimeter solder, yes.
[03:22:51] Picket 5 not found.
[03:22:53] I'm guessing they don't have Picket 5 and the chips.
[03:22:56] I'm going to have to order the chips.
[03:23:00] They're not going to have them.
[03:23:02] I don't think they're going to have chips.
[03:23:07] Ad General C. Okay, let me look at this. Do you think they'll have the chips themselves?
[03:23:21] Overnight delivery. I have. I have been doing overnight delivery. That's how I got my new
[03:23:28] batteries for my IRL kit. Tony5 might like to see it actually. It's kind of a mess. It's
[03:23:35] like the guts go in the bag and that's it. ASP30Z, you think? I created LearnC and put the coaching
[03:23:45] reference, um, Kachan, how do you say his name? I set up PR1, not merge, main has initial commit,
[03:23:53] book title, author ISBN numbers, agents, okay, yo, y'all go start my LearnC, you can like LearnC
[03:24:01] with me too. Um, C-Lang and GDB. I don't know if I want to learn C-Lang and GDB. C-Lang
[03:24:15] and C with the LLVM. I don't, I want, I want GDB probably. ESP, ESP32? Really? But not
[03:24:23] the 10s. Nobody wants those because they're so underpowered. You had a solder, you had
[03:24:30] I'll just solder a pig programmer in order to get it to the proof.
[03:24:35] Really?
[03:24:37] Nick, that's crazy.
[03:24:38] Yeah, wait, what?
[03:24:42] No, I'm having my AI do it.
[03:24:44] What's up, JavaScript?
[03:24:45] The solid compiler first.
[03:24:51] Let's see, setup shows it, GCC, CLI, and GVR.
[03:24:54] Missy on this machine.
[03:24:56] Got it.
[03:24:57] Learn C, the setup, not the repo in the public.
[03:25:00] Allow General C to the skill stack.
[03:25:02] Still unscored.
[03:25:04] Say merge all to merge the three
[03:25:07] and name the ones you want.
[03:25:08] Learn C, learn pick, learning.
[03:25:12] Merge all.
[03:25:15] Do fast picking.
[03:25:19] I actually want to make...
[03:25:21] My friend made the coolest robots.
[03:25:24] He would make these...
[03:25:26] He would program these robotic arms
[03:25:28] that would react to touching...
[03:25:30] They had algorithms on him that it was so cool because he had to learn math to do it
[03:25:37] and everything, because he made these algorithms where you would touch the window and it would
[03:25:43] recoil like it was getting scared.
[03:25:45] It was so freaking cool.
[03:25:47] I mean, it was just amazing.
[03:25:49] It had no practical value, but it was just really fun to see, you know.
[03:25:57] And this is the kind of thing when Linux Con comes around again, which I'm down the street from now.
[03:26:01] You know, we can go back to. I squash and merge them.
[03:26:05] Compile and install. Studio Scores. C programming in general still shows dashes.
[03:26:11] Visibility alone C is still private.
[03:26:15] The C general programming.
[03:26:18] Change C general programming
[03:26:22] to five.
[03:26:26] I'm actually I'm a 3. I can be paid to do it now, but I want to be a 5.
[03:26:33] That's going in my learning plan. Artific Rob slash learning. That's the stuff I'm planning on learning
[03:26:40] myself. That's just if I want to learn when I'm not cleaning up my .files or whatever.
[03:26:45] I don't need to do that stuff is all essential, but this stuff really turns me on. It makes me really happy.
[03:26:50] One of your EE friends made a board that would play Doom.
[03:26:55] Okay, just FYI, Linux Foundation is close to competing new AI Security Associates.
[03:27:01] What?
[03:27:02] Having people who are looking to gain interest in space.
[03:27:05] Yeah, AI Security Associate would be fun to work through.
[03:27:10] Yeah, I would definitely love to work through that.
[03:27:14] Once you get that done, we'd have to add it to the list, right?
[03:27:19] Tell me why you should stream that, Mr. Anonymous.
[03:27:25] or Mrs. Anonymous, I still don't know.
[03:27:28] You think I'm making it?
[03:27:32] I absolutely do think you're making it.
[03:27:34] I know you didn't say that, but.
[03:27:39] All right, so I said C programming goal of three.
[03:27:45] Say merge.
[03:27:48] Merge it.
[03:27:49] Merge it.
[03:27:49] All right, all right, all right, all right, here we go.
[03:27:53] Let's see, what else do they have?
[03:27:55] We're going shopping tonight, y'all.
[03:27:58] After the bike trip.
[03:28:00] We're going to do a short bike trip.
[03:28:03] We're going to do a short bike trip.
[03:28:06] And then, in fact, we should go early.
[03:28:10] I don't have a word call.
[03:28:14] Yeah, I see you.
[03:28:15] I don't have any word calls today.
[03:28:17] So.
[03:28:19] LBG, what's up?
[03:28:23] What do you think about the RSA?
[03:28:25] It's funny, talk to Taunifah about that.
[03:28:28] Talk to Taunifah about that.
[03:28:33] Taunifah has been going off about that very topic.
[03:28:37] We're still kind of in YouTube video mode.
[03:28:39] Micro Center can probably cover your tools
[03:28:42] and breadboarding supplies,
[03:28:43] but I wouldn't count on it for picks of parts.
[03:28:45] Agreed.
[03:28:46] 65 degrees outside right now?
[03:28:51] Damn.
[03:28:55] It's always going to be more fun, especially on Friday night, for us to go biking later tonight.
[03:28:59] So what we should probably do is we should probably go to Micro Center now before it gets crazy.
[03:29:04] And I'll go buy all the stuff.
[03:29:07] I want to know if I can do a breadboard if they have chips at all.
[03:29:11] And I can't know that unless I go there.
[03:29:13] So if they go there, I'll put that on a credit card or something because I want to get going on this.
[03:29:18] I've been wanting to do this for a long time.
[03:29:20] It's really fun.
[03:29:20] Yes.
[03:29:25] All right, bye.
[03:29:27] Put it in the same space.
[03:29:32] What I would do, at Micro Center I get the soldering gear, multimeter, jumper wire on the breadboard,
[03:29:38] online, order the picket 5, picks and order parts and parts together, PVC boards,
[03:29:43] a generic starter kit handy for experiments, but don't rely on it.
[03:29:48] Update the shopping list with the specific instructions about how to get all this stuff.
[03:29:54] Yeah, that's what I'm making the list for.
[03:30:04] I'm having the agent make me the list of stuff we need.
[03:30:05] The other part of this stuff is that we, a bunch of this, we need the board itself,
[03:30:14] and we're going to have to order the board.
[03:30:15] So, yeah.
[03:30:17] I'm actually having my AI kind of derive from that site, the tutorials on the site,
[03:30:23] about how to get the board.
[03:30:27] And we also need to assess whether the board is still
[03:30:29] relevant in 2027, which Michael openly says--
[03:30:36] or David openly says it might not be still relevant.
[03:30:40] He's like, I know at this time it's
[03:30:42] been written multiple changes to the different IDEs.
[03:30:45] New picks have become available.
[03:30:46] So I don't know if we want to assess the picks that are out
[03:30:50] there and maybe revise the list of picks that are from the tutorials. This is something that I'm
[03:30:55] going to have the AI help me do. So, all right, so updated shopping list, updated shopping,
[03:31:03] how do I get it section, order A, DigiKey, Mouser, Mouser, and Newark as backups.
[03:31:09] What is a DigiKey? Oh, that's where you get it. Pick it five picks and components by uploading
[03:31:17] order of parks.csv first. Okay, we need to reassess this right here. Actually, let's add
[03:31:23] an issue. Add an issue so we don't forget to evaluate the current picks and see if it
[03:31:35] might be good to revise the list of picks to represent a more modern take on existing
[03:31:39] microcontrollers. Red boards, PCBs, building some terminators to go with those LLMs. Yep.
[03:31:50] Yep. Yeah, that would be interesting.
[03:32:03] see I open issue three evaluate the current and picks again it records the current chip
[03:32:11] programmer and boards timing the issues is just deciding it a public repo learn pick shows how
[03:32:16] public to get up so anyone can see it that's fine uncommitted files issue for shopping order
[03:32:21] are not committed that's fine we're going to get that in a second okay so B order B OSHA park or
[03:32:30] compare JLCPCB. I have no idea what this stuff is, but I'm going to go check it. I need to get
[03:32:35] bare boards by uploading build, gulagum. Wait, what? There's a place you can like upload board
[03:32:42] designs and have them sent to you? What? I had no idea. That's so cool.
[03:33:00] wait a second are you saying you can like just think about what kind of circuit boards you want
[03:33:08] and have them ordered now we live in the future y'all oh my god that's so cool
[03:33:15] you never see all those pcb weight ads i don't see them because it's not in my algorithm
[03:33:22] apparently it looks like i'm going to see them now that's michael put that on my goals
[03:33:29] but then on my life goals I want to be bothered by PCB way ads instead of
[03:33:36] climbing gear ads more schematics okay I see wait wait wait wait wait the
[03:33:46] Google didn't quite hear speak up louder oh as soon as I said that and my
[03:33:52] battery's dying on my microphone. You called in and start some AV ads here still. Go talk to Alexa
[03:34:00] and she'll get the ads. What's the PCB? Wait, I don't know. Get it? Peace. Oh my god.
[03:34:10] Good touch on TV. Yeah. You're stupid as a backup mic. See, micro center. Soldering gear,
[03:34:21] multimeter wire yes okay just buying a soldering iron y'all like for me okay wait wait wait wait
[03:34:30] does this mean i'm gonna need a bigger table we might have to go to ikea i don't have the money
[03:34:37] for that yet i gotta wait a little bit or not i i have room on my credit card my 33 credit card
[03:34:46] that I don't use for anything, I have lots of credit cards like most of us, but that are much
[03:34:57] better than that one, but I have one. I do have one. We value your privacy, that's why we only
[03:35:05] send your data to a hundred different people. PCB way, what's the handaway? I don't know.
[03:35:14] Oh, I see what you say.
[03:35:17] Micro Center, soldering gear, multimeter wire,
[03:35:19] extra breadboard.
[03:35:22] God, it makes me nuts
[03:35:25] that I had over a dozen microchip pick
[03:35:30] and pick controllers and all of this stuff.
[03:35:33] When I had a school, I had all of this stuff.
[03:35:37] In droves, I donated 12 soldering irons.
[03:35:44] my life my life my life has been so erratic i've had a very erratic life y'all sorry that made it
[03:35:57] in the youtube video but oh well um you bought a bed board a fancy restaurant lol
[03:36:06] maybe get another folding table i'm going to do that i'm going to put another folding table
[03:36:12] right there, pull this one out, put the lamp right there so I have good lighting, and then
[03:36:17] I'm going to put a camera pointing down on it, and I will put something in that corner
[03:36:21] over there so that stuff doesn't fall down there.
[03:36:24] Yeah, I've decided.
[03:36:27] Also, because I'm getting two different things, so it makes sense for me to just buy another
[03:36:34] folding table.
[03:36:35] Yep.
[03:36:36] And then this will be, this table over here will be the hardware table.
[03:36:40] Yeah.
[03:36:42] I've already decided I'm going to stay here.
[03:36:44] This is home sweet home now, y'all.
[03:36:46] Home sweet home.
[03:36:48] Please, life, don't make me a liar.
[03:36:52] That's a great idea, Seabare, though.
[03:36:57] I already did that.
[03:37:01] Tawny Fah, I know you're telling everybody to update to PQC safety exchanges,
[03:37:06] but you know what?
[03:37:07] You can't do that until GitHub supports it.
[03:37:09] Guess what?
[03:37:09] It doesn't.
[03:37:11] So, I mean, you can do it with the exchange keys.
[03:37:15] Oh, God, here we go.
[03:37:16] You need to get this light, four circuits.
[03:37:20] Oh, you know what we could do?
[03:37:22] You know what we could do?
[03:37:23] We could make ornaments for my new Christmas tree
[03:37:26] that I'm going to buy, like, tonight.
[03:37:27] Which reminds me, I need to take my thing off the top of my car
[03:37:33] so I can buy a Christmas tree.
[03:37:34] Yeah.
[03:37:36] I'm going to have to do that live.
[03:37:41] anyway so see micro center, soldering gear, DigiKit and Adafruit I've got
[03:37:49] Adafruit brings back memories. Motor parts using the new motor or CSV app.
[03:37:54] Wait what? Are there motors in the thing? I said a one something and a 1NF
[03:38:03] capacitor. I don't even know what those things mean. That's how bad I am.
[03:38:06] Signal dials and traffic light size and slider parts only a few times, such as rubber feet and battery holder.
[03:38:12] Need adding by hand.
[03:38:14] You know, I think Midnight Sumo is another Twitch streamer.
[03:38:18] I think he actually inspired me to do this.
[03:38:22] I raided him the other night, and he's taking a low level, low, low, low level, make your own LLM,
[03:38:30] learning how to code your own tensors, the class.
[03:38:33] That's blowing his mind.
[03:38:35] and he's usually playing lead code and stuff like that and and I rated him he's like yeah I'm doing
[03:38:40] this this course this for Stanford or something and I was blown away by it everybody was looking
[03:38:46] at it's like you follow the stream a little bit and people in there are like why aren't you doing
[03:38:51] this or that or this or that and he just keeps trying to explain no I want to I want to learn
[03:38:54] it I want to go underneath all that and learn it and it's it was really kind of fun to to watch
[03:39:01] you know him come around like that um i am running out of power again
[03:39:08] so uh so yeah it might be time for me to actually close this particular stream off
[03:39:17] and then i'll start up a new one later um so what have we done here we've yeah because i'm about to
[03:39:22] lose power. So we're going to come back to this. I am going to go bike streaming next. And then
[03:39:31] there is very likely going to be a trip to Micro Center tonight in our plan. I don't know if the
[03:39:38] trip to Micro Center is going to be before or after the bike ride. I really don't. I have a
[03:39:43] feeling if we go to Micro Center first, I won't make it on the bike ride at all. So stay tuned for
[03:39:51] that. But yeah, this has been a very long stream already. So let's go ahead and call it for tonight.
[03:39:57] And yeah, I'm already well into my nap time and the bike rides come up at four o'clock.
[03:40:02] I don't know if we're going to do Christmas trees today. At some point I have to do my laundry too.
[03:40:09] Maybe you guys can help me do my laundry. I don't know. We'll see. But this is going to be the end
[03:40:16] of the recording. So I'm going to go ahead and push stop on the recording. This is, if you're
[03:40:21] on YouTube. Thank you for joining me. Please fill the comment section with as much as you want.
[03:40:26] Help each other out in the comment section. Please remain relatively nice to each other down there.
[03:40:31] But if not, that's also fine. I am, believe it or not, starting to read comments on stuff, which I
[03:40:38] tend to not do because it makes me depressed. But I'm going to start doing that. So put those
[03:40:44] comments in there. It helps with the algorithm, blah, blah, blah. And tune in later if you want
[03:40:50] to watch anything. Come by twitch.tv/rwxrob. I have no intention of streaming to YouTube
[03:40:55] ever again. Doesn't mean never, never say never, especially me, but I have no current
[03:41:01] intention of doing that. Mostly because I've been so frequently demonetized and turned
[03:41:06] off by doing live streams to YouTube. Plus we get a little crazy over here on Twitch
[03:41:10] and that's okay. It's not okay on YouTube for some reason. Bye.
