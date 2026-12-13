# How Do You Maintain a Large Code Base? Git, Backups, Versioning, and Small Go Modules

Covers approaches to maintaining a large code base, starting with source management, illustrated by a story about an operations team that kept its scripts in tarballs, plus backups. Explains how asking whether code needs its own version can guide splitting it up, and discusses when IDEs or Emacs help. Also covers a preference for small, independently managed Go modules, and using replace directives and var assignments to handle renamed symbols.

• Make sure you have some soft of source management.
• Make sure have you backups.
• Ask yourself, "Does this need its own version for tracking?"
• Consider more powerful IDEs and emacs?

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Operations team with code in tarballs
1:58 Adopting CVS, Subversion, and then Git
3:09 Syncing Git repos and keeping backups
3:46 Does this code need its own version
5:32 IDEs and Emacs for large code bases
7:00 Small Go modules and handling renamed symbols

`#programming #git #golang #sourcecontrol #softwaredevelopment #versioning #emacs`

## Category

Science & Technology

## Transcription

[00:00:00] I mean, another one off the cuff here.
[00:00:01] How do you maintain a large code base?
[00:00:03] I mean, this is a really broad question,
[00:00:05] but obviously you have to have
[00:00:08] some kind of source management.
[00:00:09] I'll tell you a story.
[00:00:10] So I came onto an operations team.
[00:00:12] It was kind of a dream team that I got invited to.
[00:00:16] It was really nice being invited.
[00:00:17] And I was actually referred from a friend
[00:00:22] and they said, you should go for this position.
[00:00:24] I said, okay.
[00:00:24] So I did.
[00:00:25] And when I was in the design meeting,
[00:00:29] And one of the things that they asked was, you know, how are we going to organize this content and everything? And these were all operations people, they were admins and stuff. And that's what we call them back then. And I, so I mean, I asked simple, silly questions, like, how are we going to uniquely identify all of our, you know, machines in here and everything?
[00:00:53] and one of the things that i i brought to the table in addition to that i remember that meeting
[00:00:56] was well how are we going to you know where's your source code and it was all in a bunch of tarballs
[00:01:01] and if you don't know what a tarball is i'm not even kidding their entire code base
[00:01:07] was a ton of scripts that were all in tar and and gzip and they were just mixed over and their
[00:01:15] backup process was like having it in two different shared drives and i mean they had no point they
[00:01:19] they hadn't done any software development on this is a huge project I mean they they they it was a
[00:01:24] bunch of system administrators who really really really knew their system administrative stuff
[00:01:29] and they knew what they wanted they knew what they wanted to make but they had no software
[00:01:32] background at all almost none and it made me look really good because I as I've said to other people
[00:01:36] you know if you're in an operations role and you are like the only person who codes you're a star
[00:01:41] because you know but whereas if you're in a you know in a room with a bunch of other lead coders
[00:01:46] and you're just an operations programmer you're you're like bottom of the totem pole and so i kind
[00:01:52] of you know have learned to code and stuff going going up that that that ladder there but i would
[00:01:58] just say that you have to have source management and the story goes they had none and so i said
[00:02:05] hey let's try this and so i set up cbs if you remember that does anybody remember that i don't
[00:02:12] think anybody remembers it it was in source management system uh and then i set up subversion
[00:02:18] after that that was like two or three layers after that and then right right before i left that team
[00:02:23] uh i set everything up on git and we started putting everything into git git was crazy hard
[00:02:28] converges to cbn by the way or subversion i hated it i hated it when i first started using i still
[00:02:33] think it's overly complicated i don't think it needs to be as complicated as it is um it's just
[00:02:38] over-engineered because they came from Torvalds. And that's fine. But anyway, so you've got to have
[00:02:45] source management in there. How do you organize your code? Maybe that's another question you're
[00:02:50] asking. So make sure you have some sort of source management. I don't know if that's the question,
[00:03:01] though i mean i feel like i feel like it is uh you know there's a couple other things here
[00:03:09] um yeah make sure you synchronize your git repos which is kind of get
[00:03:19] does you know make sure you have backups
[00:03:22] i mean that's obvious right you get that with git kind of um what else uh
[00:03:31] Let me see where we are here.
[00:03:34] But, yeah, git is pretty verbose, yeah.
[00:03:38] I see some other questions coming in here.
[00:03:43] Let me go back.
[00:03:43] Let's see if anybody's trying to talk about this particular question.
[00:03:46] So, I don't really manage huge code bases.
[00:03:51] The big question is, ask yourself this.
[00:03:58] ask yourself, uh, does this need its own version? Uh, does this need its own version for tracking?
[00:04:10] And this is a huge question because that, that is really going to help you decide whether to
[00:04:18] break your code base up or not. Uh, I've gone back and forth on this over the years. Sometimes
[00:04:22] I break it out too much. Sometimes I'm not enough. Uh, depending on who you talk to,
[00:04:28] For example, the entire Node NPM community is very, very small.
[00:04:31] The Perl CPAN community, moderately sized, kind of all over the place.
[00:04:35] Go community tends to be larger packages or to have multiple packages in a single module that can be imported independently.
[00:04:45] So it's kind of the best of both of those things.
[00:04:47] Rush has got cargo, but I don't know what idiomatic packages look like.
[00:04:53] I don't know if they tend to make them big or small or whatever.
[00:04:56] But the one thing that really helps drive home the decision is if I change something in this code and my version gets bumped up, what will happen?
[00:05:07] So am I going to screw up everybody who is using it?
[00:05:14] If I go in here and I change the documentation on one of my functions, is it going to force a somatic version upgrade on my entire massive monolith package?
[00:05:26] So, so I think that that's, that that's one of the, the ways to go about that.
[00:05:32] Um, I, another thing too, is I would use, uh, uh, consider, I would consider more powerful,
[00:05:41] uh, IDEs for large codebases, uh, and Emacs.
[00:05:47] So I am not an Emacs user.
[00:05:50] uh so for example if i had if i was using a symbol and it was used you know 10 000 times
[00:05:56] and my entire huge code base uh i i don't i think it's a bad practice anyway first of all
[00:06:04] i don't i don't think you should do that but you know if if you do those kind of things i
[00:06:09] i think you might be if you have a monolithic thing you might want to consider a more powerful
[00:06:14] idea remix the only real justification people hear me you know say that i like them and you
[00:06:19] you can do everything with it and there are the entire the most of the Linux kernel developers do
[00:06:24] not use Emacs most of them use vim there's a lot of them use Emacs including Torvalds uses a slim
[00:06:29] down tiny version of Emacs so but when you're dealing with a large code base things like that
[00:06:35] things that have intelligent knowledge about all the code like you know you know you whatever you
[00:06:40] know um what's the one that's the big old one there's another big one Eclipse you know things
[00:06:46] like that that makes sense right so i i don't like it but if you're going to use a bigger that's
[00:06:50] probably i think ask a software developer though they'll tell you uh because they need to make like
[00:06:54] really massive changes across the whole code bases like that personally i don't ever like my code
[00:07:00] bases to get that unwieldy uh i would rather have a bunch of go modules in their own git repos that
[00:07:09] are independently managed uh and and end up with like 50 60 70 dependencies then then to have a big
[00:07:17] ass single project that has symbols that go across the whole board um in go there's actually the
[00:07:25] replace directive in go.mod so that if uh some sort of symbol name does change uh you can deal
[00:07:33] with it that way in fact and you can also do a symbol reassignment with var which is really nice
[00:07:37] I've used that a lot, so if somebody actually changes the name of a symbol, you can set
[00:07:42] a variable in your package that equals the old name to the new name, and as long as the
[00:07:48] signatures and stuff on the function haven't changed, or whatever it's referring to hasn't
[00:07:52] changed, it's 100% okay to do that.
[00:07:54] And I've seen them use that a lot when they've been migrating through Unicode and stuff in
[00:07:58] the Go code base.
[00:07:59] So, those are some methods for doing it.
[00:08:01] That's just kind of off the cuff, so I don't know if that answered the question, but...
