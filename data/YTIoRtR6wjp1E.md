# Which Software License Should I Use?

Compares permissive and copyleft software licenses, including GPL, AGPL, BSD, MIT, Mozilla Public License and Apache 2.0, with some history of BSD, Apple and the GNU project. Covers employer agreements, Go's static linking, patent grants and legal backing, and explains the case for choosing Apache 2.0 as an opinion rather than legal advice.

Software licenses matter, even on things that seem inconsequential (like Minecraft seemed to Notch). The become an immediate part of your legal pedigree that is examined by everyone and anyone who will decide to use your software. Make sure you give this some real thought.  

There are generally two types of open source software licenses: 1) permissive (Apache, MIT, BSD) 2) non-permissive (GPLv2, GPLv3). If you want to use your own software for your company that is concerned about legal problems you might want to pick a permissive license. If you never want to contribute to Apple&#39;s trillion dollar success without even mentioning the BSD software that was effectively stolen by Steve Jobs to build NeXT and then Apple back from the garbage company it became, then pick a non-permissive license.  

GPLv2 likely has a short lifespan since Linux remains bound to it but it will eventually need and update and Linus has stated he &#34;will have nothing to do with the FSF ever again&#34; (which maintains the GPL licenses.  

GPLv3 is more of a hardware license than software. I agree with Linus that it is down-right unethical and overreaching and strongly recommend against it.  

MIT is too short to be meaningful in 2021 where software patent rights matter more than ever.  

BSD is too convoluted and has too many confusing versions to be practical.  

MPLv2 tries to be both permissive and non-permissive and instead leaves too much wiggle room and too little assurances to be valuable either way.  

Apache2 provides a very cozy license that lawyers love because of its length and specificity. It provides for explicit patent rights, which none of the others do. This is why Apache2 the clear leader for most major software projects. In addition, the Apache Foundation has proven to be an effective legal ally to those who use the license (and abuse others) having pressured Facebook into releasing React and GraphQL as real open source licenses after their attempts to sucker people into using their version of a non-open license that they claimed was.  

As for me, I&#39;ve  decided to make everything Apache2 since I selfishly want to be able to use it at any and all companies for which I work now or in the future. Will the companies take advantage of the free software? Absolutely. But it will at least be available for other people outside of the company to use as well.   -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Permissive vs copyleft licenses
1:48 BSD history and how Apple used it
7:00 Choosing a license and Go static linking
10:33 Employer agreements and open source at work
16:06 Using tools, modifying code and enforcement
18:21 Picking a permissive license: Apache 2.0
23:13 BSD, React, MIT and patent rights
26:40 Apache Foundation backing and building proprietary software
30:14 AGPL and the future of GPL
32:10 MIT, Mozilla license and final advice

`#opensource #softwarelicense #apachelicense #gpl #mitlicense #bsd #copyleft #golang #linux`

## Category

Science & Technology

## Transcription

[00:00:00] So, the long story short of this is, there's two types of licenses out there in the world.
[00:00:05] There are permissive licenses, and there are non-permissive licenses.
[00:00:08] And the non-permissive licenses are sometimes called copy left.
[00:00:14] And among those licenses, the two prominent ones are GPL version 2 and GPL version 3.
[00:00:19] And GPL version 2 is the one that Linux is released under.
[00:00:23] At one point, Linux and everything else that went with Linux, you know, the GNU slash Linux part, right?
[00:00:29] the GNU stuff was all released. And the GNU licenses, the GPL licenses, all came from the
[00:00:34] Free Software Foundation, which Richard Stallman founded, which created, you know, gave us all of
[00:00:39] the tools and stuff that we use with Linux, including, you know, PS, LS, Emacs, even VI.
[00:00:44] All of that stuff was all written by the GNU team originally under that license. And the idea was
[00:00:49] that if you made something, you had to share, if you extended something, you had to share the code
[00:00:56] uh that you used um with everybody uh no matter what and so copy left licenses have have long been
[00:01:03] a thorn in the side of corporations on purpose because they they couldn't use the software
[00:01:08] without they couldn't make any money they could still sell the software but they didn't because
[00:01:12] it meant they had to give the code for the software away for free so people would get the
[00:01:17] software and make their own and they didn't need to pay anybody for anything why would they do that
[00:01:20] so so you know stallman's vision of the the open i still think he's the most significant
[00:01:25] and technologists of our time, despite his controversy, because business models have been
[00:01:30] created after the sky, open core business models, creative commons, everything that's, you know,
[00:01:35] the idea of releasing software for free and letting people community, you know, drive that as well as,
[00:01:39] you know, other things like, you know, free media and stuff has all come from Stallman.
[00:01:43] And so it's important, the GPL stuff, the copy left stuff is very, very important.
[00:01:48] But the problem with it is that you also have the issues that go with that, which means you can't use it unless you also release the software, which is why Apple, very famously, Steve Jobs, chose an operating system and all the little tools that go with it that were not a GPL.
[00:02:11] Because he's like, no, I want to make money on this.
[00:02:13] I want to sell it.
[00:02:14] I want to modify it.
[00:02:15] I don't want to be burdened by releasing the source code.
[00:02:16] So he reached for the other type of license called a permissive license.
[00:02:22] Permissive licenses are sometimes called open source.
[00:02:25] And that word is like, you know, the devil to stall me.
[00:02:28] He hates it because it means that the focus is on quality and not so much on being free, according to him.
[00:02:35] And that means that by giving the software and the source code to everyone, that everybody can contribute to it and make it better and get the bugs out of it and help it advance faster.
[00:02:44] yada, yada, yada, but not so much on ensuring that everybody has access to the code every time.
[00:02:50] Prominent licenses of this type include Berkeley BSD, which is what Go is released under. It's
[00:02:57] what FreeBSD is released under. It's important that you know that BSD is a Unix operating system
[00:03:03] that was developed almost at the exact same time that Linux was developed across the world on
[00:03:08] another area before the internet was a thing. Torvalds has said openly if he'd known that BSD
[00:03:14] was being developed he may not have created linux which was an extension of minix which he learned
[00:03:19] about from his his professor who kind of you know helped him and that was meant to be an improvement
[00:03:23] on that so knowing the history of those two operating systems really helps understand berkeley
[00:03:28] was under contract with the government to release everything you know to the community to the world
[00:03:33] so they have this very very very permissive license same thing with mit mit's licenses like
[00:03:39] give everything to the world, and there's no strings attached at all. There's also no granting
[00:03:44] of patent rights and all kinds of things like that. So again, we have these two types of license,
[00:03:49] permissive, non-permissive. Which one should we use? The reason you pick a license is based on
[00:03:56] what you fear most. If you fear that your software will not be used, that no one will benefit,
[00:04:02] if that's your maximum fear, then you should pick a permissive license because everybody and their
[00:04:07] dog's going to use a permissive license because they don't have to do anything. And this is why
[00:04:12] Apple used BSD. And to this day, people do not know that the Apple operating system is BSD.
[00:04:17] They don't know that. There's like a trillion dollar company and it's entirely run off open
[00:04:22] source software and nobody knows because, I mean, nobody equates the word open source and Apple in
[00:04:28] the same sentence. But Apple's core operating system is entirely BSD. It was entirely derived
[00:04:35] from BSD. It continues to be BSD. And they've modified it and called it Darwin as if it was
[00:04:41] evolving from BSD to something else. Meanwhile, they have not changed anything. They haven't
[00:04:46] given any contributions back, as far as I know, to the core of BSD project. And they minimally
[00:04:51] meet the requirement, apparently, by putting their saying... BSD does say you have to tell
[00:04:55] people that it's BSD, but they've hidden it so far that nobody on planet Earth... I challenge
[00:05:01] anybody on the street to go ask your friends or family or anyone, what is the operating system
[00:05:06] Apple's running on? Well, they're running on their own. Did you know Apple is true or false? Apple is
[00:05:10] running on open source software. They're like, no, God, no, it's Apple. Nobody knows. And so that's
[00:05:16] what happens with a permissive license when put in the hands of a really, truly evil corporation
[00:05:21] who doesn't care. Jobs saw a bunch of really fantastic operating companies that were doing
[00:05:29] well at that time they were called you know quantum they were like silicon graphics and sun
[00:05:34] and and and what was the other one there's like all these really high power workstation
[00:05:38] it was all about the workstation not the personal computer anymore when he you know back when he was
[00:05:42] thinking about making pixar the 3d you know the 3d um uh giant that it became and so it was all
[00:05:48] about you know powerful unix operating unix computers and so he he created next but he didn't
[00:05:54] have the horsepower to get people to do next and he didn't have access to Wozniak anymore so he
[00:05:59] said what can I do so he stole BSD I mean stole is a strong word but he took BSD put it in next
[00:06:07] box made a cube did his old polish and marketing and tricked the entire world into buying a BSD
[00:06:14] system I mean they could get the whole thing for free and put it in some other box and they would
[00:06:18] have been 100% free and way less money but Jobs convinced everybody to buy it and it was such a
[00:06:24] big deal. Everybody wanted one. And then what? And then Apple goes down in the toilet because they
[00:06:29] didn't know what to do without Steve Jobs. They said, Steve Jobs, please, please, please come back.
[00:06:33] He says, okay, I'll come back. I'm going to bring my license with me and my software. And I said,
[00:06:36] fine. And since that day, Mac has enjoyed the power and benefit of a Unix underlying operating
[00:06:43] system under the hood. And some would say that that was what caused Mac to jump way ahead of
[00:06:48] Windows in terms of developer satisfaction because it now had a full-blown Unix system under the
[00:06:54] because Jobs had stolen BSD and marketed it for himself under a permissive license.
[00:07:00] Now, you have to understand that history in order to make a decision
[00:07:03] about what you want for your software.
[00:07:07] Do you want your software to be the subject of,
[00:07:10] if you make something particularly interesting and fun,
[00:07:12] do you want it to be attacked and stolen?
[00:07:16] And Windows is dev-friendly.
[00:07:20] Developers, developers, developers.
[00:07:21] But their command line has never been friendly.
[00:07:24] is now these days with WSL2, but WSL2 is largely a reaction to this demand for Mac, which was
[00:07:31] getting everybody's popularity because of the command line, mostly because of the command line
[00:07:35] and the underlying Unix system. And so, I mean, that just solidifies the superiority of Unix,
[00:07:41] period, whether it's Linux or Unix, because it's dominating all across the board right now,
[00:07:46] so you better learn it. So having said that, now we have to pick a license, and I know we're just
[00:07:51] trying to get on with our our project here but as we pick a license we have to answer the question
[00:07:55] what license do i pick so do you pick a license that caters into the needs and interests and wants
[00:08:02] of these big huge corporations which may also be in line with your interests and i'll get to that
[00:08:07] in a second or do you pick a license that says uh thou shalt not use my software under any
[00:08:15] circumstances unless you release everything associated with it you cannot even compile it
[00:08:19] particularly for Go, Go is statically linked. That means if you make a library that's GPL,
[00:08:24] they cannot release software using your package at all because it's statically linked. That means
[00:08:31] that any code that's statically linked together with it also has to be released. So if you do a
[00:08:37] GPL v3, if you do a FARO, if you do any of the copyleft licenses, you are forcing, particularly
[00:08:44] with Go, because Go is linked, the code is linked to the other thing. There's no way around this.
[00:08:48] LGPL kind of is a gray area where you can get around this because it's dynamically linked,
[00:08:52] but you can't do that with Go because it's statically linked, which means, and there
[00:08:56] is one other license in the mix, it's called Mozilla Public License, which I looked at
[00:09:00] seriously today for quite a bit, which requires you to put, you know, you don't have to do
[00:09:06] this, but it usually requires you to put the license header in each file, and then each
[00:09:10] file is subject to sort of a middle-of-the-ground kind of thing, and it seems like it would
[00:09:14] be the right thing to do, but after researching it today, I realized it's neither one nor
[00:09:18] the other. And that's not good either, right? Because if you're picking a license because
[00:09:23] you're saying, thou shalt not use my software, you don't want to hedge your bet and say,
[00:09:27] except for here, you can use it, right? You want to say, you know, you're never using my software
[00:09:31] under any purposes. That means Apple and IBM and all you, you can run away. You're never going to
[00:09:36] use this. That software will not be used and adopted. So if you're writing a package like
[00:09:40] the colors module, like we're doing right now, and you want everybody to be able to benefit from it,
[00:09:44] and you're writing it because you mostly want people to be able to use it, including you,
[00:09:48] and you want other companies to be able to use it and just kind of as a contribution to the world
[00:09:52] and you don't mind them turning around and selling software that uses it, then you want a
[00:09:58] permissive license. But if you want to say, like, you can use my colors module, but anything that
[00:10:01] uses my colors module can never be sold without giving or distributed in any way without you
[00:10:07] giving all of the source code that uses it to everybody else. And I don't have to tell you that
[00:10:13] the popular license today is the more permissive licenses. In fact, it's got so bad,
[00:10:19] everybody thinks that you should default to MIT, which is a bad, bad idea. And we'll get to that
[00:10:24] in a second, or to BSD, as you saw with the BSD licenses. So you really have to pick between the
[00:10:33] two. And I'm going to tell you right now that I personally, I go back and forth between these
[00:10:39] things about once a year, depending on how abused I feel. But let me tell you a very real situation
[00:10:48] that you care about. If you're a developer and you have to pick a license and you work for a
[00:10:58] company and you want to use that software that you licensed on the open source world for that
[00:11:03] company. So first of all, you need to make sure you're working for a company where you can even
[00:11:05] do that most people who work at a big large corporation and who are not recruiters you know
[00:11:11] contractors or something like that have signed an agreement that says they own you they own every
[00:11:16] thought you have on or off the clock they have non-disclosure agreements they have non-competes
[00:11:20] and a bunch of stuff that prevent you from doing anything on open source and if you go out and
[00:11:24] participate in open source project you could be fired for it make sure if you're a developer that
[00:11:29] you understand your legal obligations to your current employer because i have seen people get
[00:11:34] screwed over by this over and over again. So before you even participate in the open source world,
[00:11:40] make sure you can. After you have that checked off, you can say to yourself, "Okay,
[00:11:45] I'm an open source developer. I want to make a project and my company is okay with me making
[00:11:50] projects." It's another thing. You can have a sort of a not so draconian approach like IBM had,
[00:11:56] which says you cannot create software that competes immediately with your current contract.
[00:12:02] You just don't know. But let's assume all of that is taken care of, and not only can you contribute
[00:12:07] to existing open source, which is similarly covered by these policies, but you can also make
[00:12:12] new stuff, which means you get to decide what license to pick. Now you can make a new project,
[00:12:17] has nothing, it's not competing or whatever, you're free and clear, but now you have to pick
[00:12:20] a license. Well, there's a good chance that you're going to want to make a project that has something
[00:12:25] to do with the work you're doing. So colors. I want to be able to make terminal colors,
[00:12:30] but I also want to do it for my employer. Now, if I do a GPL, what happens?
[00:12:36] Yeah, absolutely. People say it doesn't hold up in court, but it absolutely
[00:12:44] is in many agreements. I know for a fact it's an IBM's agreement.
[00:12:47] And that's the way enterprise works, dude. Just be careful and be aware of it. A lot of people
[00:13:00] would say they can't hold it doesn't hold up in court but whatever um and so the question is
[00:13:06] do you want to be able to use this software that you're working on uh the way u.s enterprise
[00:13:12] probably yeah i don't know man i i do not know if it's a u.s thing or not welcome to america yeah
[00:13:18] um but so so the question is the question is this do you want to use your open source project at
[00:13:26] work. Your work may not allow any open source projects to be used at all in anything. And if
[00:13:33] that's the case, you might not care. But if they do, if your work, something similar happened with
[00:13:41] Tetris, I don't remember. So let's say, for example, you're making some open source software
[00:13:48] that you want to use at work, and you have authorization to use open source software at
[00:13:53] Those are two huge things. Make sure you have those checked. If those are both true, then the
[00:13:59] best license is a permissive license. Why? Because if you make a GPL license, release of colors,
[00:14:05] the colors module, for example, then I can't use it at work. And we had this problem with Pagan.
[00:14:11] So Quint, I don't know if Quint's here right now, but Quint is actually working for a business who
[00:14:16] wanted to use the Pagan code that he's writing, that he has been contributing with me, you know,
[00:14:21] making the pegging project and he was writing code and he's been really watching the license
[00:14:25] very carefully in fact so was uh lunmar and macgyver and a couple of others they were like
[00:14:30] i'm never so a couple times when i was talking about the license they got kind of snippy with
[00:14:34] me they're like dude if you put it in anything but this i'm never touching it again bye bye and
[00:14:38] i'm like gosh calm down you know but the reason they were saying that is because they they were
[00:14:43] so afraid they didn't want to use it because it was going to affect you know in the one case the
[00:14:48] person was actually making hardware, which is why GPLv3 is the devil with different conversation.
[00:14:53] So, so you actually want a permissive license. If you, so you might actually, this is, this is
[00:15:00] the moral dilemma I'm facing. So you may hate the fact that the company you work for is going to
[00:15:07] make lots of money off of the open source contribution you're making to the world. But
[00:15:11] the benefit, the, the, the, the sort of cathartic thing about this is that you at least can share it
[00:15:17] with others, and you can use it on your next job. So if you are lucky enough to be able to work on
[00:15:24] open source and use the same open source code that you've written for your job, or even be paid to
[00:15:30] work on it on the clock, which Microsoft does, Microsoft and a number of other companies I can't
[00:15:35] think of right now, will allow you to work on open source projects. Canonical, of course,
[00:15:40] will, at Red Hat, they will pay you to work on open source projects on company time. So if you
[00:15:47] want to, there are those kind of companies out there, you might want to look for that. But if you
[00:15:50] don't and you happen to have one that will let you do it, picking a permissive license is the thing
[00:15:54] to do because then you can say, I want to use my open source on this company project. If you do GPL
[00:16:00] v2 or v3, there's no way you could use that product on any company project automatically.
[00:16:06] And so you're telling me that everything I use at work, I need to review with the licenses,
[00:16:11] JQ, JVM, MavenCrow, I had a vision that if it is open source, I can use it at work. Okay,
[00:16:16] you're using tools at work. Using a tool is different than using the software, the code,
[00:16:22] and that's not the same. That's a good question. Not in a project, but for your own use in the same
[00:16:26] case as above. If you're not manipulating or changing the software in any way, it has nothing
[00:16:34] to do with whether you sell it or not. It has to do with whether you're manipulating the software
[00:16:38] in any way. So if you were to take JQ and extend it, and by the way, Tesla did this,
[00:16:45] yeah and he lost the court case he got fined musk musk lost this court case musk elon musk
[00:16:52] took this is reported in our chat elon elon musk took the linux kernel modified the linux
[00:16:57] kernel did not distribute his changes made a kajillion dollars off of off of tesla and then
[00:17:03] got caught and he said oh fine we're gonna pay the fines he paid a bunch of fines and he was good to
[00:17:09] go. It's a true story. He actually did that. So, you know, he's fine, whatever. So that does raise
[00:17:16] another issue is how much legal teeth does the license have? You know, if there's not an
[00:17:24] organization behind the license, that's going to cause people, you know, right to, there's the
[00:17:30] opposite problem of this too, which happens to the Linux kernel. There was a network engineer
[00:17:33] on the Linux project who went ballistic and he started suing everybody all of these big companies
[00:17:39] because he was just as a money marketing money market scheme and they actually that's one of
[00:17:43] the reasons they changed gplv3 the piece that's not about tboization and gpl3 is actually about
[00:17:48] like like remediation time length so you can come and do it to prevent the companies from
[00:17:54] assholes like this guy who went around and sued all the companies he could who weren't in
[00:18:00] compliance. And because the license didn't allow
[00:18:02] a period of remediation, he was getting
[00:18:03] settlements out of code and became a millionaire.
[00:18:05] It's absolute shit.
[00:18:07] I mean, the thing he did, he got kicked off the
[00:18:10] Linux team and everything. So
[00:18:11] it's a big trauma. That was like something
[00:18:13] that happened a while back. But the point
[00:18:15] is, with all these licenses and stuff,
[00:18:17] so now you have
[00:18:18] now you have, you know,
[00:18:21] what's going down with
[00:18:23] this permissive licenses
[00:18:25] and what to do. So
[00:18:27] you pick a permissive license and hopefully
[00:18:29] at that point, you're trying to pick a permissive license that, yeah, you guys money in your friends.
[00:18:35] At that point, you're picking a permissive license that's appealing the most to those you want to
[00:18:41] work for, for whom you could use this software. And then, so the next criteria is which permissive
[00:18:49] license should I pick, right? And I know this is a mouthful, but this is important. Which permissive
[00:18:55] license should you pick and everybody almost immediately particularly from the node world
[00:19:00] will say oh mit all the way and you know so i say nah just use whatever the fuck license and that's
[00:19:05] actually a license it's wtfl license you can do that one which my my dot files are released under
[00:19:11] that by the way there's a public domain license you can do that just gives it away for free with
[00:19:15] nothing so there's lots of different flavors of licensing like which one should i use and i'm not
[00:19:19] a lawyer obviously but but the i believe the best permissive license as of this moment today
[00:19:25] as is evidenced by all of the projects that pick it
[00:19:28] and by its history and its performance,
[00:19:31] particularly in calling Facebook on the carpet
[00:19:33] and forcing Facebook essentially through pressure
[00:19:36] to change the React and the GraphQL licenses
[00:19:41] and actually release them under open source.
[00:19:43] They released them under proprietary licenses
[00:19:45] that were disguised as BSD.
[00:19:47] And that's a very, very long segue
[00:19:49] that we'll talk about another day.
[00:19:51] But the Apache Foundation,
[00:19:53] A lot of us combined together to get Apache the shame it deserved to do the right thing.
[00:19:59] And Apache Foundation finally came out and said, no, your people contributing on this,
[00:20:03] anything cannot participate in the Apache Foundation, period.
[00:20:05] And so they complied and they re-released under MIT.
[00:20:09] But the Apache Foundation license has long been a popular one.
[00:20:13] I've written a blog about this.
[00:20:14] It's long been a popular one with organizations because since the beginning, it's granted patent rights.
[00:20:20] So the Apache Foundation is a license that the Apache V2 license is a license that was created
[00:20:26] with the largest of enterprises in mind with massive legal teams. So it's a freaking long
[00:20:33] license. It's not one that you would necessarily want to read. But you know what? Lawyers love that.
[00:20:38] Developers might hate it, but the lawyers love it. They love it because it's precise. It's got a lot
[00:20:43] of explicit rights um yeah that's the one and i was called now i use a lot of dot files do the
[00:20:52] fuck you want to public license that's that's literally the name of the license and that's not
[00:20:56] even an original um and so and so you have this option to release the license it's backed by the
[00:21:02] apache foundation which has already proven it has teeth and the lawyers like that the lawyers like
[00:21:07] that that the foundation has proven itself legally you know it has the power it has influence and you
[00:21:14] might think the apache foundation is really old but in this particular case that's very good because
[00:21:19] that means stability that means you know an organization that has a lot of clout and and
[00:21:24] legally that makes apache 2 very nice um the apache 2 okay so any permissive license does
[00:21:31] pretty much one of three things or all of them it says first of all it says anybody can use
[00:21:38] anything and they can sell the software in any way they want that's that's what a permissive
[00:21:44] license means it means do whatever you want with this license not only can you do whatever you want
[00:21:49] you promise that you will never come after us if it breaks your system indemnification i think it
[00:21:56] is. And, and then it says, and then, and then, but beyond that, um, it also says that you are
[00:22:04] granted a permanent, like in, in perpetuity, like patent license for everything. Now read the license
[00:22:11] yourself. This is not, you cannot decide, you can go through choose the license yourself. You can
[00:22:15] make this decision. Yes, choose the license is accurate. And again, I'm not a lawyer, but I have
[00:22:20] studied this shit so much because I have had to, because I've worked at IBM and for so many years
[00:22:25] and so i've had to try to find the best one i'm constantly looking for a better one
[00:22:29] uh i'm playing a project live maybe some videos for the brazilian public about a good part
[00:22:34] what you pass on to me i want to encourage the people i know to use vimt mux unix to say
[00:22:38] that there is uh that there is those options you know yeah that'd be really great
[00:22:42] so so apache the apache 2 license is is the i believe is the most well worded and you know
[00:22:52] well-established and well-respected by big corporations and lawyers. And those are the
[00:23:00] people that you may hate. And of course, Stallman hates the Apache 2 license because it's a great
[00:23:07] license if you're a corporation and you want to be 100% protected. It's even safer than the BSD
[00:23:13] licenses that Go was released under. And one of the reasons you wouldn't use the BSD license,
[00:23:17] by the way, is there's so many different versions of it. There's like this plus this plus this plus
[00:23:22] this. You can never tell which one it is. In fact, go look at the Google license for Golang and you
[00:23:27] can see that they have to had to make modifications and amendments and it has this, you know, writer
[00:23:32] on it and this extra thing. And that's of course what Facebook tried to do and added their own,
[00:23:37] which turned out to be Facebook. In a nutshell, Facebook tried to make a license that says,
[00:23:41] yeah, you can use this for free unless you want to sue us. If you want to sue Facebook for any
[00:23:46] reason at all, for any reason, for having a Facebook card hit us in the street, doesn't
[00:23:52] matter. For, for any reason at all, if you sue Facebook, your license is immediately revoked
[00:23:57] without question. That is not open source. And it was, and it was, it was so embarrassing that
[00:24:04] people were using React without license. It was that they, in fact, it was so bad. VMware said,
[00:24:08] we won't use it. And I have, I have the email, the internal email from that, that I put on my blog
[00:24:12] um that talks about that the legal team at VMware is like hell no you can't use React here
[00:24:18] not with that license and and so they were shamed into do that because why because they took BSD and
[00:24:23] they said oh we like BSD because we can like add stuff onto it well they added crappy stuff onto it
[00:24:29] and and they ended up blowing the whole point fine we'll use one of the standard licenses and
[00:24:33] so they pick MIT why not MIT people tell me this all the time why not the MIT license the MIT license
[00:24:40] is not precise enough. You might love it. It might be really easy to put in. It's kind of cool
[00:24:45] sounding, but it is not as precise. If you release something under, look, the modern legal
[00:24:53] landscape, I'm not a lawyer, but I'm telling you the modern software legal landscape is all about
[00:24:59] patent rights. And if you don't have patent rights in your license, you're by today's standards
[00:25:06] behind the times. Because those big companies, which one are they going to pick? No, no, it is
[00:25:14] absolutely not the same as MIT. They're both permissive licenses. The MIT license says you
[00:25:19] can do whatever you want and you can't sue us, including selling it, by the way. That's literally
[00:25:25] what it is. It's like you can do whatever you want and you can go read about them, but there's
[00:25:30] more subtleties to that. MIT license says you can do whatever you want, says you can't use our name
[00:25:35] officially. That's the go license. Apache says, you can do what you want. You can't sue us. And
[00:25:40] we also give you the in perpetuity patent rights to everything here. So if any of this were to end
[00:25:46] up being signed down as a software patent of some kind, you also get those rights. So somebody can't
[00:25:52] hit you with patent litigation later, which people have done with the MIT license. So the more
[00:25:58] permissive licenses that are out there do not cover patent rights. And if you don't have patent
[00:26:03] rights covered. Software patents are a horrible issue. Hopefully, you'll never have to try to
[00:26:08] uncover or untangle the patent right issue. Suffice it to say that if you're using software that does
[00:26:15] not grant software patent rights and you're a company, you're at risk. And I mean, the level
[00:26:21] of risk is up to you and your lawyers to figure out, but that is the current landscape. So the
[00:26:27] ultimate lack of risk license that's accepted by most people right now is the Apache 2 one.
[00:26:33] Now, there might be modifications to the MIT license that have happened since the time I last
[00:26:37] reviewed it. I haven't reviewed it in a long time, but I think it's pretty much the same one.
[00:26:40] The other thing that's really bad about the Apache, the MIT license, in my opinion, this is my
[00:26:44] opinion. This is not a legal opinion. The MIT license has no teeth. It has no teeth at all.
[00:26:50] So let's say somebody comes after you with the MIT. What are they going to do? What's MIT going
[00:26:55] to do? Go sue people? No. And by the way, this is one of the reasons I backed away from the Mozilla
[00:27:00] license too. Mozilla has a license that tries to walk the middle path between the two and it has a
[00:27:05] Mozilla foundation behind it, you know, that's like can back it up. The Apache foundation has a solid
[00:27:11] legal history of being badass. It might not, it might not sound very sexy. It's a really old
[00:27:20] software name, but the Apache Foundation has proven over and over again that it can bludgeon
[00:27:28] the big Silicon Valley companies into doing the right thing if they don't, because it has done so
[00:27:34] with Facebook twice. So, you know, if you're going to pick a license, the whole point of the license
[00:27:40] is to hopefully have it be observed by somebody, right? So let's say somebody violates the Apache
[00:27:45] 2 license and you released your software under Apache. What are you going to do? You're going
[00:27:49] to hire a lawyer? Well, you probably don't have the money and resources if you're an open source
[00:27:54] programmer to do that. But I tell you what, you put the right bug in the right ear in the Apache
[00:27:58] Foundation, they'll fucking back you up. They'll go after them because they've done it. They've
[00:28:05] done it over and over. So, you know, and they have the money because they have a lot of corporations
[00:28:08] who've contributed into the Apache Foundation for years. I mean, again, this is just me talking
[00:28:13] here. I am not a lawyer, but my feeling about this is that the Apache license is by far the
[00:28:20] coziest license for you to pick as an open source developer. If one, you want to be able to use your
[00:28:26] own software on your own projects in enterprises that are scared of open source, which describes a
[00:28:32] lot of us. And two, you want the strength of a large foundation behind you in the case that
[00:28:39] something might go down with regard to the license. Now, because you did it as Apache 2,
[00:28:44] you've pretty much given away all rights to that software. There's no way you're ever getting money
[00:28:48] for that. I mean, you can sell your package libraries and stuff, but, but nothing, I mean,
[00:28:55] anyone, any, any innovation that you make in Apache 2 is immediately going to be available to
[00:29:00] everyone else, you know, so because you've released it that way, right? Now you can still
[00:29:07] use that software and build proprietary stuff on top of it and link to it. And you can't do that
[00:29:12] with GPO. You cannot do that with GPO. And this is how people make money on this kind of stuff.
[00:29:17] They add on a bunch of proprietary stuff on top of the free stuff. And then they sell the product
[00:29:23] that has the proprietary stuff and they make the other stuff free. And then they get the community
[00:29:27] to back up the free stuff. And then they continue to write on the top of it. What are the restrictions
[00:29:33] on Apache 2. I don't know. I'll let you go read them. I don't think there's any restrictions at
[00:29:37] all. There's no restrictions. You don't have to make any source code available. In that sense,
[00:29:45] it's like MIT, right? That's why companies love it. Companies love it because they can take Apache
[00:29:49] software, bundle it, and link it, statically compile it with their own stuff. Apache 2,
[00:29:58] Plus, add your own.
[00:30:00] MIT, good luck.
[00:30:01] GPL, can't close source or add your own.
[00:30:04] Exactly.
[00:30:04] That's it, Tihigo.
[00:30:05] Thanks for the summary.
[00:30:06] I think we're done with this particular topic.
[00:30:08] I think we've already talked about the decision to go with Apache and why this is where I am today.
[00:30:14] I am very well known for, I just found an Afero license.
[00:30:20] An afferal license is a GPL version two or three afferal license is the most left license
[00:30:28] there is.
[00:30:28] It not only says, not only can you not bundle our software with other software without releasing
[00:30:34] all that software to the world, but you also cannot use this software on any service that
[00:30:40] served up from the network that, so if somebody, if you make software that uses a website,
[00:30:45] any other software that uses that website is also forced to release its source code.
[00:30:50] So it's like, it's the most copyleft license you will ever see.
[00:30:55] And it's just, you know, really over the top.
[00:30:58] I guess it's worth noting that GPL2 says you have to give your changes back.
[00:31:05] And that's what Linux is on right now.
[00:31:07] I personally think that GPL2, I said this before, but I have no indications of this whatsoever.
[00:31:12] But I personally believe that GPL2 is going to be dead.
[00:31:17] And I don't say that lightly.
[00:31:19] I think that over time, Linus Torvalds and the Linux Foundation will be forced to come up with their own license because the GPLv2 technically is managed by the FSF.
[00:31:33] And Linus Torvalds has already very publicly stated his separation from the FSF in a Debian conference video you can go watch for yourself.
[00:31:41] And based on that, I have considered releasing software under GPL2, but based on this unknown
[00:31:49] future for GPL2 and 3, 3 is just straight out.
[00:31:53] 3 is just a ridiculously stupid license that nobody should use that forces hardware manufacturers
[00:31:58] to never close their hardware as well as their software.
[00:32:03] It has nothing to do with software.
[00:32:05] It's a total disaster.
[00:32:07] Uh-oh, what are we doing here?
[00:32:10] minus six, minus seven. Yeah. I always use MIT. Everybody, there's a lot of people that say they
[00:32:16] always use MIT. It's a really popular thing for people who really don't know what they're talking
[00:32:19] about to use. And that's fine. You can continue to use MIT, but I guarantee you, the people that
[00:32:26] I've worked with would take Apache over MIT every day. And why are you picking the license again?
[00:32:32] You're picking the license because you're trying to create trust with the people you want to use
[00:32:37] the license, and MIT does not grant patents, she does, which one would you pick? The people who
[00:32:44] pick MIT, because they read about it on Reddit in some corner of the internet, are making the
[00:32:49] decision on less than all the information, that's all I'm saying, and they do it a lot, they do it
[00:32:53] a lot, because they think it's the cool license to have, they have no idea what the fuck they're
[00:32:57] talking about, they haven't researched it even minimally, if they had, they would already know
[00:33:01] that that license has problems, but it still doesn't stop them from doing it.
[00:33:07] license into each file. Um, because I read the fact on, on, on Mozilla public license.
[00:33:13] Yeah. Again, this, this is just my opinion. This is not legal. I'm not a lawyer. I am an
[00:33:18] experienced software engineer who's worked with big companies and I'm just telling you my, my,
[00:33:23] my opinion, but if you don't like it, you know, do your own thing. So I'm going to take a quick
[00:33:27] break and then we're going to come back and add a license and keep going from here. Uh, but I feel
[00:33:31] like it was important that we cover that, uh, thoroughly so that you can help to make your own
[00:33:35] decisions there. Again, read as much as you can about the licenses. Most importantly, I think,
[00:33:40] yeah, I think the most important thing you should do is do your own research. But most importantly,
[00:33:46] among your own research, read from, look up the companies that you trust and the projects that
[00:33:51] you trust and figure out why they picked the license they did. The reason I consider Mozilla
[00:33:56] public license is because HashiCorp uses it for all their stuff. And that was new. The first time
[00:34:00] I saw HashiCorp configuration language, I was like, what is this license? Why are they doing
[00:34:04] Mozilla. Mozilla before was a big mess, and Mozilla 2 is a lot better. But as I got reading
[00:34:09] into it today, actually, I realized that it's a little more convoluted of a license, and I realized
[00:34:16] that if my goal is to have companies feel good and cozy about using my software, picking a license
[00:34:22] that's midway between CopyLeft and Apache is unwise because, frankly, you want to make the
[00:34:28] company as cozy as possible if that's your intent. I was hoping it would be a way to walk the middle
[00:34:36] line. And frankly, I believe now that that's a bad idea. Yeah, I really hate Apple too. I cannot
[00:34:44] even begin to tell you how much I hate them as a corporation and their decisions. They have great
[00:34:48] engineers. They have great products. Some of their projects are really good, even though they solder
[00:34:53] batteries on and force you to throw them in the trash. And plant obsolescence, there's so many
[00:34:58] horrible corporate practices from Apple, but, but, but one of the ones that bothers me the most is
[00:35:02] the fact that they, they have built a trillion dollar company off free software and haven't told
[00:35:07] a soul publicly that they did it. Um, so, uh, fifth gen iPod touch. Yeah. Yeah. And then, yeah,
[00:35:15] funny one MIT project I follow uses Apache too. Uh, MIT project is Apache too. I'm looking for
[00:35:22] flash news. You know, again, I'm going to, I'm going to end the stream here on this particular
[00:35:26] topic if you have any further questions go ahead and let me know but i'm going to make a video out
[00:35:30] this so i'm going to publish this video to youtube so um so there we go uh i'll be back in like five
[00:35:38] minutes but feel free to ask your questions and stuff but again do your own research
