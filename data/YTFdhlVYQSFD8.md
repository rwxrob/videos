# Contributor Agreements and Legal Crap

Explains why open source projects benefit from a contributor agreement, using the Minecraft modding dispute and the Google v. Oracle Java lawsuit as cautionary examples of legal pedigree and ownership problems. Covers how GitLab and the Linux project use the Developer Certificate of Origin (DCO), and a CONTRIBUTING file that states that any contribution counts as acceptance of its terms, as an alternative to requiring separately signed agreements.

According to the Linux and GitLab projects having a good Developer Contribution Agreement (DCO) constitutes a sufficient legal protection from contributors who contribute without having legal permission to do so, for any reason.  

Why have an agreement at all? Because you won't get sued by your contributors later because you thought their contributions had become the intellectual property of you or your project, when, in fact, they never explicitly agreed to that.  

You can still consider most people good people. It is the few out there who are absolute shit-bags who had not revealed themselves who will ultimately make this worth it, but even more important than that is the legal pedigree you ensure by having a strong contributor agreement in place from the very start of your project. The companies paid to ensure such things will smile on you when others come to them to decide to use your software or not.

Chapters:
0:00 Contributor agreements and the Minecraft dispute
1:41 Legal pedigree and employer permissions
4:04 Google v. Oracle Java lawsuit
6:07 Set up legal protections early
7:00 Developer Certificate of Origin at GitLab
10:05 CONTRIBUTING file wording and signed agreements

`#opensource #dco #softwarelicensing #contributoragreement #git #gitlab #linux #softwaredevelopment`

## Category

Science & Technology

## Transcription

[00:00:00] What contributor agreements are and why they matter. So what is a contributor agreement?
[00:00:04] Contributor agreement saves you from your contributors saying, I own this. And if you
[00:00:11] want to look at some history, we're not going to get too much into this because I don't have much
[00:00:15] time, but one of the most entertaining legal stories is about the people who contributed to
[00:00:23] minecraft the minecraft community um give me a sec and um
[00:00:29] uh notch the creator of minecraft very famously allowed people to make modifications even though
[00:00:38] technically it wasn't legal to do so they had reversed engine your minecraft and so this whole
[00:00:42] community was making modifications to minecraft and contributions to it and um and then microsoft
[00:00:49] BopBopMinecraft. And all these people who had been contributing to the Minecraft source code,
[00:00:54] their modules and everything, came unglued. In fact, one of the major projects that was allowing
[00:01:00] this to happen, I don't remember the name of it, was on GitHub. And one of the Minecraft modders,
[00:01:06] who regularly was violating the law, arguably, sent a DCMA takedown to GitHub to remove
[00:01:14] the essential software for doing for applying minecraft modifications because he said he didn't
[00:01:20] agree to have his contributions go to microsoft and that and that the microsoft project had
[00:01:27] violated its agreement with him which is really hypocritical and frankly stupid because because
[00:01:33] he was regularly using reverse engineered software to make his contribution i mean that's the level
[00:01:38] of arrogance involved but i tell you that story because it's funny but it's also cautionary
[00:01:43] if you get an open source project started and and and you might not think you're going to have a
[00:01:48] bunch of contributors but i've noticed more and more i'm obviously i don't have anything really
[00:01:52] big that i've had a lot of people contribute to but the more i have contributors adding to things
[00:01:57] the more i need a contributors agreement not just to protect myself but to protect them but more
[00:02:01] importantly to protect the people using the software and i've learned over the last two
[00:02:06] months in particular that there is entire companies dedicated to doing legal pedigrees
[00:02:12] of open source software. So they actually track every single commit. And the reason I'm going
[00:02:19] through this at this time to tell you about this is because before we get into get branching and
[00:02:23] stuff, all of the branching, all of the commits, who made the commit, whether the commit was
[00:02:28] verified with GPG, all of these things contribute to a solid legal pedigree. So when you have a big
[00:02:35] company and the company is looking at your open source project, and of course, believe me, I don't
[00:02:38] have any big projects right now. But I've been studying this as I get into it because I want to
[00:02:43] know how to do it right. And what they do is they do this analysis. And part of the analysis is first,
[00:02:47] what kind of license is it? Secondly, what agreement does the contributors have? And
[00:02:53] who are the contributors? And do they have permission to contribute in the first place?
[00:02:56] Because so many people don't even know, we've just talked about it, they don't even know what
[00:03:01] the permissions they have are with their employer of whether they contribute. If they contribute to
[00:03:06] the project. So let's say you don't have a contributor's agreement and you have somebody
[00:03:09] from IBM contribute to the project. They think, you know, I'm going to contribute this in my spare
[00:03:13] time. They don't know that they can't do that legally. They end up contributing to a project
[00:03:17] that's pretty substantial, becomes important. And for some reason, whatever, IBM decides,
[00:03:21] oh my God, we have people contributing to this project and they haven't done this. I'm not saying
[00:03:26] they would, but if they could, they could go through and they could see so-and-so worked for
[00:03:31] IBM during that time and made a contribution to this project. Therefore, this project is partly
[00:03:37] our property or we have legal claim to it and in some way because of the legal because of the
[00:03:41] contributor agreement. So, I mean, you guys might think that this is like really over the top and
[00:03:45] it's being paranoid and I'm overthinking it. But in the software world, the legal software like,
[00:03:51] you know, pedigree is a really important thing, particularly because if you even put one bit of
[00:03:58] bad software into proprietary software, you can force all of that software to be released for free,
[00:04:04] and that's a really serious deal to a company. In fact, it's such a big deal, and in one specific
[00:04:10] case, Google lost. You can go study the cases, I'm paraphrasing, but there was a massive, I think it's
[00:04:17] still ongoing, it's been over a decade I think now, but there's been a massive ongoing lawsuit
[00:04:21] between Google and Oracle over Java. And Oracle said, you can't, there's no way you made Java
[00:04:27] that fast. And they said, because there's the story, Google says, hey, can we license the
[00:04:32] Java virtual machine so we can make one? And Google says, no. And they say, but the language
[00:04:36] is free. I thought we would just make our own. So they said, okay, they made their own. IBM did
[00:04:41] the same thing. So Google, in like two months, busted out something like that. They busted out
[00:04:45] their own jvm and and oracle's like no you did not do that you cheated somehow and they took him to
[00:04:52] court and they said we don't believe you we don't believe you could have turned it around that fast
[00:04:55] and sure enough they had an engineer admit that he was on the java team before and he they discovered
[00:05:02] they did vetting of all the code they found two or three lines that this java engineer formerly
[00:05:07] from on the java team had used and contributed directly through cut and paste to the new code
[00:05:12] base within Google's thing, and Google lost the court case. Now, I'm seriously paraphrasing that
[00:05:18] whole story, but if you think that worrying about these little legal entanglements because you're
[00:05:24] just a lowly software engineer is not a big deal, you're going to be really surprised if you work
[00:05:29] for an enterprise like this. That guy was. You think he's going to have a good time getting a
[00:05:33] job someplace else? I mean, I'm sure people will hire him. He just sounds like a very capable
[00:05:37] engineer, I'm sure, but the problem is that this is an engineer who just thumbed his nose at the
[00:05:41] legal requirements that related to these companies. And he caused Google to lose a million dollar
[00:05:46] court case. And it's still ongoing and it had been appealing. And there was a ruling at one point
[00:05:51] that claimed that Google actually was also suing them for the rights to use the keywords of the
[00:05:58] API in Java, the syntax of the Java language, which they had always said was open. And then
[00:06:02] they actually won that court case. And then that went back on appeal. I can't remember the whole
[00:06:07] thing but it's an ongoing thing because software legal issues at the high level are a big deal
[00:06:13] and you're just writing open source software but the thing of it is if you know Notch never thought
[00:06:17] Minecraft would hit a big so he never put anything legally in place to protect himself or any of his
[00:06:22] contributors that's just a little side project who cares it's and not it was Notch right didn't care
[00:06:26] and then what happened it blew up pretty soon it's being bought for seven billion dollars
[00:06:31] by I think it was 4.6 billion I think I think GitHub was 7 billion and I think it was I think
[00:06:38] it was the four or five billion so pretty soon Minecraft is no longer just this little hobby
[00:06:42] anymore it's being bought for four billion dollars and every one of those contributors comes out of
[00:06:46] the woodwork and guess what there's no legal foundation for anybody to stand on nobody knows
[00:06:51] what to do because there's no legal thing set in place so don't be those people think about these
[00:06:56] things up front and you don't have to get a lawyer or something you can if you want but
[00:07:00] so so I did a lot of research on this and I was like how can we get around having this
[00:07:05] legal digitally sign a contributors agreement which some people still have you do and I went
[00:07:11] to GitLab and GitLab has um GitLab has a thing that they use something called the DCO
[00:07:18] and they this is something that was created by the Linux Foundation so that people can contribute to
[00:07:24] the to the Linux project uh and it's it's if you contribute to the project it's assumed that you
[00:07:30] are doing the following and i actually this contributing file is one that i've written up
[00:07:35] myself but this is my way of saying and it's a little bit over over a little bit heavy-handed
[00:07:40] but i don't mean it to be contributing to this project in any way legally acknowledges acceptance
[00:07:44] of the contributor degree of the by the contributor of the terms outlined and developer certificate
[00:07:49] of origin of dco file so first of all let me state that gitlab doesn't have this so gitlab does the
[00:07:54] same thing this is where i learned about this and they have a very successful open source project
[00:07:58] with multiple thousands of contributions and every one of them they don't make any contributors sign
[00:08:03] an agreement they just include this dco file in all of them and it says right here it says if you
[00:08:09] commit it says right here by making a contribution to this project you certify so just by committing
[00:08:15] to the project even making an issue on the project you you certify that you are you have created
[00:08:21] either in whole or part the issue you have basically you have permission to do this from your company
[00:08:26] and that you have the rights to do it, that you're not contributing somebody else's code
[00:08:30] to the project. And this indemnifies the project from any crap that the person might have done,
[00:08:37] the contributor has done, it protects them. So that means you can't, that means legally
[00:08:41] that they can try, but with a DCO like that, it seems to me, based on what I've read, that it's
[00:08:47] harder for people to come after you for the actions of your contributors. So if your contributor makes
[00:08:55] a crappy contribution that maybe they contribute something from proprietary source code at work
[00:09:01] and you didn't know it and their work didn't know it and then the work finds out about it,
[00:09:06] that protects you because they legally authorize the release of it. And then the argument is between
[00:09:13] the person and the company that owns the software, not between you and the company. Now, they may
[00:09:19] force you to take that piece out. That's a different law of fight. But the main fight
[00:09:22] would be between the contributor who didn't pay attention and didn't know under what terms you
[00:09:28] could contribute. And by the way, there's a lot of people like that, right? People working on
[00:09:32] open source, trying to break in, not thinking about any of this, don't even know what the
[00:09:35] rights are. And so they may end up accidentally contributing code or even directly copying and
[00:09:40] pasting from work code into your code. And now you would be screwed without this. So now you,
[00:09:46] and it's between them and the company, not between you and the company, as best as you can be, I
[00:09:52] guess uh that's that's at least sufficient for for for github i find it i've said the linux team
[00:09:59] the linux foundation does this as well um so i personally consider that to be um you know the
[00:10:05] best possible thing that i could probably do um the contributing line that i have added it says
[00:10:12] any i just i explicitly say in my contributing file any merge request issue post commits or other
[00:10:17] content development of this project legally constitutes signed acceptance of the terms of
[00:10:20] dco meaning that any contribution to this project in any way releases legal claim to those
[00:10:25] contributions including copyright patents trademarks and other intellectual property rights
[00:10:28] it is the responsibility of all would-be contributors to legally ensure that they
[00:10:31] indeed have those rights themselves to release them in the first place this just makes me sleep
[00:10:36] better at night whether it's a whether it's absolutely just helping me sleep and has no
[00:10:40] legal teeth or not i don't care it is enough to at least placate the lawyers at git lab and uh at
[00:10:48] you know on the linux team so and for that reason i'm okay following that instead of forcing my
[00:10:54] contributors to go through the hoops of signing every single there's a there's a site you can go
[00:11:01] to that you have to like have everybody digitally sign a contributors agreement um and some people
[00:11:06] still have that there's some still large there's some companies at particular risk or projects that
[00:11:11] are that are particularly more worried and they still make people go do this digital signing in
[00:11:17] order to even contribute a single line of comment to the project. But I believe that this is useful
[00:11:23] for my colors library. I don't think I'm going to need more than that level of protection,
[00:11:27] if any at all, really. I don't think people would come after me over my little tiny little project.
[00:11:32] But you just never know. I mean, the command tab project that I'm doing right now
[00:11:36] might get popular. I mean, it's starting to take off a little bit. And so, you know, I at least
[00:11:42] want to set these things up first. We are done with our time. And I know this has been the
[00:11:47] boring legal session for ethan but but ethan has got a number of projects that he's now made public
[00:11:53] and i feel like he needs to hear it so what do you think yeah probably yeah um i i mean that's
[00:12:01] that's an hour over you could probably do two hours or three hours of video just on that topic
[00:12:05] but nobody wants to hear that much legal crap at least hopefully that's the minimum legal crap that
[00:12:11] you need to hear about before you go do your release but if it keeps you safe you know
