# What is a 'Learning Lab'?

Explains what a learning lab is: a GitHub repo of versioned notes and code for a specific goal or scenario, too large for a single Zettelkasten entry. Covers why it helps with memory and complexity, how to name such repos with a consistent prefix, the use of a chronological log.md, and how labs fit into the RWX method.

-   GitHub repo that contains exploration and notes
-   Too much stuff to fit into a zettel
-   Has value on its own (people might want to fork)
-   Versioned notes and code combined
-   Enables tracking history of learning and changes
-   Helps to alleviate problems of bad memory
-   Gives a sense of control over highly complicated things
-   Use consistent prefix lab-k8s-*
-   Has specific goal or scenario in mind
-   Include a chronological log.md
-   Sort of old school idea of documenting research
-   Part of RWX method



[ZETID:20210914161958]
https://github.com/rwxrob/zet/tree/main/20210914161958

Chapters:
0:00 What a learning lab is
0:38 Why use versioned notes and code
1:40 Example repo and naming with prefixes
2:44 Labs compared with Zettelkasten tips
3:48 Setting a specific goal or scenario
5:18 Chronological logs and the RWX method

`#learninglab #github #git #notetaking #kubernetes #zettelkasten #rwx #jupyterhub`

## Category

Education

## Transcription

[00:00:00] lab is my word for a GitHub repo. It's a GitHub repo that contains, you know, exploration
[00:00:13] and notes. Okay. So in my case, these are all things it's like too, it has too much stuff
[00:00:20] to fit into a Zettelkasten, right? Into a Zettel. You'll have to read about that if you don't know
[00:00:27] what that is. It, you know, has value on its own, you know, so that means, you know, people might
[00:00:38] want to fork. It has, it's a versioned, it's versioned, right? So versioned notes and code
[00:00:54] combined so that I can come back and see what happened and what changed, enables tracking
[00:01:01] history of learning and changes. So that's why I do it that way. And it helps to alleviate
[00:01:15] problems of bad memory, because I have a bad memory. And when you're talking about
[00:01:21] uh so it gives a sense of we're talking about something as complex as this
[00:01:26] of uh control over uh highly complicated things
[00:01:31] so that's another main reason so that's what a learning lab is so how does what does a learning
[00:01:40] lab look like so uh here's a learning lab that i have uh started for this you can go check it out
[00:01:47] just as an example so rwx rob slash lab dash kubernetes dash zero to jupyter hab i i choose
[00:01:56] to prefix my repos this way because i have a lot of them and some of them are more built than others
[00:02:03] uh so uh use i use use a consistent prefix uh so my prefix is lab and then uh for example i do lab
[00:02:16] dash kubernetes because that's an entire category because you can't really cluster and you can't
[00:02:20] group things together like you can with git lab one of the things i really miss from git lab after
[00:02:23] having gone back to go is that you can't actually group together everything so you can put a
[00:02:29] consistent prefix on there and i have a bunch of them so you can just search for everything that
[00:02:33] begins with the word lab and or you can even just tab complete that if you're doing it from your
[00:02:37] command line um and you can go you know go find those those kinds of things um so that's that's
[00:02:44] just the convention i've been following for this it really is just notes it's just interactive
[00:02:49] coded notes i used to do like a code book uh and that kind of work has all gone into either my
[00:02:56] zettelkasten which is a bunch of snippets and explanations and tips and stuff like that in fact
[00:02:59] i just did i just did one of those about you know if i have like uh so i just barely did one to
[00:03:07] remove a git submodule right so sometimes like i'll put code that has to be um uh so let's see
[00:03:15] edit sub module so sometimes i'll i'll i'll do this kind of thing which is largely just lifted
[00:03:23] from in that case stack exchange which is rare one of the reasons that i still do a replica of
[00:03:28] a stack exchange entry is because usually it's like the fourth one down that's the true one so
[00:03:32] i'll do the work to establish which one's true and then i'll put the code in there
[00:03:36] So this is the kind of tips and tricks and stuff that'll land in my subtle casting that is not really going to go into a lab.
[00:03:44] And the lab is all very specific to a particular task and scenario.
[00:03:48] So I'm going to put that down here too.
[00:03:52] I didn't make any changes to it, so that's fine.
[00:03:56] So we're going to say has specific requirements, goal I should say.
[00:04:06] uh, goal, uh, or scenario. So it's kind of like an escape room in that sense.
[00:04:13] Like we talked about, you know, multi-user distributed learning or mud,
[00:04:17] mud learning months for learning. It's kind of the same thing, but it's, you know,
[00:04:20] it's doesn't have any of that sort of rhetorical incentive to do it. It's more,
[00:04:25] Hey, this is a project that you're being asked to do as specific goal or scenario
[00:04:29] in mind. In my case, it's going to, the one I'm working on here is going to be
[00:04:33] getting jupyterhub deployed into our kubernetes clusters with the ability to customize it
[00:04:38] so that would be a lab and then i can write down all that work and capture it as i'm doing it
[00:04:43] um yeah this piece of software container yeah i don't particularly like jupyterhub myself i've
[00:04:49] never used jupyter and i'm being charged with putting out there so that's what a learning lab
[00:04:55] is a learning lab at the end of the day is just a github repo where i keep track of all the work
[00:05:01] related to a specific large project task you know and like installing super hub and kubernetes and
[00:05:07] there's lots of little moving pieces and parts and tips and tricks and fails and problems and
[00:05:13] gotchas and all that stuff and i want to put it all in one place so that i have a version history
[00:05:18] of the changes um and i can go back and read my logs so i actually include a log.md file if you
[00:05:26] know me that would normally go in a separate directory but so i include a log a chronological
[00:05:30] log.mdfl so i can kind of follow along on my rock work uh this is the kind of the same sort of say
[00:05:38] sort of uh sort of uh you know old school idea of of of documenting uh research you know like
[00:05:47] you would see you know somebody would you know i don't know two thousand leagues under the sea
[00:05:52] captain emos like reading from his captain's log about all the things he did right or researchers
[00:05:57] are writing their discoveries you know mr you know frankenstein is writing about everything
[00:06:01] he's trying every day it's a part of rwx method so the rwx method of course uh you know read and
[00:06:08] research write about it and then you know explore experiment and share all of that so
[00:06:13] part of the rwx method so that's that's what a learning lab is i think i spent under 10 minutes
[00:06:19] on that so I don't feel any guilt at all sharing that with you and then that'll go into a video.
