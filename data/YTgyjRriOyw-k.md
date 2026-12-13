# What's the Difference Between DevOps, Cloud, and Cloud Native?

Explains how the terms cloud, cloud native and DevOps differ, with cloud native as the broadest, covering cloud services, containers, Kubernetes, edge computing and more, and DevOps as one piece focused on building and releasing software. Also suggests tools and languages to learn, such as Docker, the Bash command line, Kubernetes, Helm, Python and Go.

It is hard to know what all this means. Was for me, for sure. Here is my best explanation with hand-gestures instead of pretty diagrams (for the most part). Hopefully it will help you understand what the heck people are talking about.

Chapters:
0:00 The question and the CNCF landscape
2:07 What cloud and cloud native mean
4:58 Where DevOps fits in the picture
7:11 Edge computing as part of cloud native
9:31 Nodes, Google Borg, and Kubernetes
10:30 Key technologies: Docker, Kubernetes, Helm, registries
12:47 Getting started and which languages matter
14:13 DevOps, CI/CD, GitHub, and GitLab
17:00 Languages, Beginner Boost, and container security

`#cloudnative #devops #kubernetes #cloudcomputing #docker #containers #edgecomputing #cicd`

## Category

Science & Technology

## Transcription

[00:00:00] All right, I'm going to do a video here that somebody just asked the question,
[00:00:06] what is the difference between demops and cloud native, which is another term. I'm on the beach
[00:00:15] today. I'm not even caring about what it looks like, so forgive me. But I want to answer this
[00:00:20] question really quickly, because I was really confused about this too. And I could probably
[00:00:25] have some big fancy graphic right here. Instead, I have just a sunset for you to look at.
[00:00:29] And we'll talk about this really quickly.
[00:00:31] So, the short answer is that Cloud Native encapsulates, let me send you to a site that's really great.
[00:00:42] If you open up a site, this will help you understand it.
[00:00:46] So, if you go ACS, I think, what's it called?
[00:00:50] Is it Roadmap?
[00:00:52] I see the Roadmap for Landscape.
[00:00:53] Is it Landscape?
[00:00:57] I think it might be Landscape.
[00:00:59] landscape dot cn cloud native uh cf dot org i don't even remember this is how you know i'm
[00:01:11] doing like authentic videos because i have no idea where i'm going it's a cloud native
[00:01:18] where is it uh cn cloud native foundation there it is there it is yay all right roadmap.sh is
[00:01:28] another one uh no that's a different one i think so i'm sorry apologize for the white here that
[00:01:33] that's them so so this is cloud native and if you really want a definition of cloud native you can
[00:01:41] go to the cloud native foundation uh the which is under the linux foundation by the way which i
[00:01:48] found out which is i love that that means linux is bigger than cloud believe it or not
[00:01:52] this is crazy somebody that grew up in the night or you know lived through the 90s of linux when
[00:01:56] first came up to know that Linux is now so big that all of cloud is included under Linux. It just
[00:02:01] blows my mind to this day. So that's how big cloud is. So, and it's not cloud. So I should probably
[00:02:07] put that in the video. What's the difference between cloud and cloud native and DevOps? What
[00:02:11] are all these terms about? And God knows I'm obsessed with terminology. That's just the way I
[00:02:15] am. Well, let's try this. Okay. So cloud to me means primarily cloud services like Amazon. So
[00:02:26] Amazon was really the first AWS, you know, was really the, really the first cloud provider to
[00:02:32] get credit for the term cloud. It was, you know, really, and then of course, Azure and, uh, Google,
[00:02:39] compute platform or Google Cloud, which are sort of different. By the way, pay attention to Google
[00:02:47] Cloud Platform and to Google Compute Engine. There's some really interesting things coming
[00:02:51] out this year. It's 2020. There's some really interesting things coming up that I can't talk
[00:02:55] about, but that are coming out and that are going to give Amazon a reference. So that's cloud. So
[00:03:01] cloud has come to mean the outside cloud, you know, like the external cloud, the we're getting
[00:03:07] our server buying our services you know something as a service because the service is in the cloud
[00:03:11] right anytime you have as a service it almost always means there's a cloud involved there's
[00:03:16] some something out there that's just giving us what we need and so that's usually usually synonymous
[00:03:22] with amazon azure or google uh but there's lots of other cloud or ibm open shift and all that too
[00:03:28] we've got to mention them but so that's cloud and then so cloud native uh to me has come to mean
[00:03:36] all of that technology itself the technology used to do those things as well as other technologies
[00:03:45] that are independent of those services so it's even bigger so cloud native is bigger than just
[00:03:51] any one service provider and that's why they have to have a thing like landscape like this right
[00:03:56] so you have databases that are that are here and if there's one thing if there's one word
[00:04:02] that is synonymous with cloud native today thank god in 2021 on april 10th 2021 that you can say
[00:04:10] kubernetes is the clear winner over orchestration of containers and so kubernetes has become 100
[00:04:19] in my mind synonymous with cloud native there's there's another thing that's become synonymous
[00:04:25] with cloud native and that's almost always docker or container d for the really pedantic people out
[00:04:31] there so just everybody knows docker became the standard adopted for all of cloud and got a new
[00:04:38] name called container d and even though docker people people panic all the time say oh docker's
[00:04:44] going no it's not docker was always there it's just got a different name and now it's you know
[00:04:48] the docker company itself is using container d it's all the open container initiative stuff oci
[00:04:53] stuff so don't get too caught up in that all you really want to know is what's the difference and
[00:04:58] then DevOps comes in, right? So, well, where is DevOps? So DevOps very specifically means
[00:05:05] the integration cycle, and you can watch Nana on YouTube talk about this. DevOps is very,
[00:05:15] very specific. There are a number of things that use the cloud, but this is just one tiny piece of
[00:05:24] cloud and cloud native. It uses the cloud, primarily Git, GitOps, they call it, but it
[00:05:30] doesn't necessarily depend on the cloud. It's not cloud native by any means. So if you were to draw
[00:05:35] a picture of DevOps and the cloud and cloud native, you'd have cloud native would be this big old
[00:05:41] picture, right? And then you'd have cloud be a big piece of the cloud native. And then you would
[00:05:49] have DevOps be a smaller piece down in the corner. And that's like, well, what else is in this big
[00:05:57] old thing here, right? There's tons of other stuff in there. And one of the things is the thing I do
[00:06:01] every day now to maintain my new full-time job. I am now employed to be a cloud native engineer
[00:06:09] slash infrastructure engineer for a high-performance computing machine learning
[00:06:14] Kubernetes cluster. Okay. And that, that is Kubernetes. And that is a massive platform as
[00:06:21] over, you know, there's lots of nodes. I won't say how many, but it has lots and lots of nodes
[00:06:25] and it has nothing to do with DevOps. The scale of this operation to do the machine learning
[00:06:32] from a team of like 200 plus machine learning people that are crunching, crunching numbers on,
[00:06:38] on, on their dev jobs that are running on 857 cores at a time that run over five days.
[00:06:43] none of that has anything to do with DevOps. So saying cloud native is the same as DevOps
[00:06:50] is totally wrong. DevOps is one piece of what can be done. The process of DevOps can be the
[00:06:59] methodology of DevOps can be done in the cloud. It must be done in the cloud, but it is one tiny
[00:07:05] piece compared to this piece or other pieces. There's lots of others. So edge computing,
[00:07:11] Edge computing, just in a nutshell, what edge is, is, so say you have a target or something,
[00:07:15] and there's many examples of this, and I'm looking at edge for education myself,
[00:07:19] which I think is really interesting.
[00:07:20] But so edge, edge just means putting containers on the endpoints of, like, so instead of typing
[00:07:29] into a, you know, your point of sale when you type in stuff, having, instead of having it phone
[00:07:34] home all the way up to the mothership and over a modem or something and have the modem line go
[00:07:39] down and nobody can buy anything instead of that having you know a cloud on site and that's called
[00:07:45] the edge on the edge and then that cloud answers all the questions and takes care of it's like
[00:07:48] a little inner it's like basically taking what used to be just considered amazon cloud or something
[00:07:53] like that reproducing that whole thing and putting it on prem which you then put on prem means okay
[00:07:59] that cloud that usually kubernetes cloud is running on a computer at that particular target store and
[00:08:06] And then it deals with all of the internal infrastructure, and there's no problem because it's all about the local Wi-Fi stuff.
[00:08:13] And so that stuff talks and talks and talks, and it gets all done.
[00:08:17] And then when it needs to phone home to the mothership, there's a process for that, but nothing gets taken out.
[00:08:25] That's edge computing.
[00:08:26] The reason I described edge computing really quickly to you is because edge computing is a massive piece of cloud native that has nothing to do with DevOps.
[00:08:36] So imagine DevOps being one piece of this much, much, much larger cloud grouping.
[00:08:43] So the greatest size of scale of the grouping is cloud native.
[00:08:47] There's cloud, which has come to mean Amazon, Azure, and Google mostly.
[00:08:54] I mean, traditional cloud services.
[00:08:56] It inspired all of this, basically.
[00:08:58] And then you have DevOps down here in a corner.
[00:09:00] You have things like high-performance computing over Kubernetes, which is another corner.
[00:09:04] you have edge computing, which is a piece, and you have all of the other pieces that make up
[00:09:09] cloud natives. You have people deploying Kubernetes clusters that run robots with
[00:09:15] all the little sensors are all their own little containers. So all of that is cloud native
[00:09:20] computing. It's all cloud native. The cloud native encapsulates all of the technologies
[00:09:26] that are involved with containerization of work
[00:09:31] and jobs and nodes,
[00:09:33] the deployment of computing resources as nodes.
[00:09:37] So a computer isn't a computer anymore.
[00:09:39] A computer is a node.
[00:09:40] That means, as far as,
[00:09:41] and this is why it was called Borg, by the way, at Google.
[00:09:45] So before Kubernetes became a thing publicly,
[00:09:47] internally at Google, it's called Borg.
[00:09:49] Because all the computers just became drones.
[00:09:51] We don't care about them.
[00:09:53] We care about, we're going to reuse them for their CPU,
[00:09:56] They're sometimes their storage, but usually not, and use them for their CPU and their memory mostly.
[00:10:01] And we're going to put all of those resources into the collective called, you know, the collective is all of these nodes combined.
[00:10:11] And Kubernetes is the Borg, you know, that orchestrates everything and says, okay, I need five computers.
[00:10:19] This computer has 16 resource CPUs I can use.
[00:10:22] I'm going to run the job over there.
[00:10:23] And it does this thing in almost an artificial intelligence sort of way, not particularly, but that's how it runs everything.
[00:10:30] So when you talk about cloud native, it's really important that you understand that it's really big.
[00:10:35] And almost always when someone says cloud native, the next thing that they're going to say is that they work with Kubernetes and they work with Docker files and containers all the time.
[00:10:47] and and and all the core technologies that go with that which include i've come to find out the most
[00:10:51] important technologies so far i've been doing this relatively recently so far the most important
[00:10:57] technologies to understand are obviously docker not docker composed it's not as important but
[00:11:03] docker files is mandatory learning docker is mandatory learning period and then learning
[00:11:09] kubernetes if you want to get into the infrastructure to the cloud native kind of
[00:11:12] of engineering kubernetes is the most important thing to learn and helm is the most important of
[00:11:17] the ways of getting stuff around in kubernetes there's a number of other technologies related
[00:11:21] to this like monitoring uh and and i'm just going to let you look through them uh there's your edge
[00:11:27] stuff i'm trying to think if there's anything else harbor is the big one we're looking at now there's
[00:11:31] there's registries so you have to have instead of using everybody using docker hub to put their
[00:11:36] containers there's like registry offerings and harbor is the leader right now harbor and quay
[00:11:41] we've been evaluating those two actually looks like looks like i want to go with harbor personally
[00:11:46] kraken and potus protus is dead pretty much anyway so so so kubernetes has won the game
[00:11:54] pretty much kubernetes i'm going to personally say that kubernetes and helm and docker have won
[00:12:00] the game there's no reason to learn any of the other stuff in that in that space these other
[00:12:04] spaces though are still up for grabs so like you know the container runtime so they have docker
[00:12:10] agree on it. This space for container registries is still up for grabs. There's a lot of this is
[00:12:15] up for grabs. But at least now you'll know what the terms mean when you go into this. It's really,
[00:12:20] really daunting. And even for a hardened veteran like myself to do it. What is Kubernetes? In a
[00:12:28] nutshell, Kubernetes is slash proc for the cloud. And if you know Linux, that will help you
[00:12:34] understand what it is. It's a bunch of objects that communicate over REST that do lots of
[00:12:39] different things. And that's it. So hopefully that'll help you get some sense of it. I'll talk
[00:12:47] about other things later. But if you want to get into this, as I said, the first thing you need to
[00:12:51] do is install Docker. I did videos on this. You need to install Docker. You need to Docker pull
[00:12:57] Ubuntu. You need to learn the bash command line. You need to learn how to operate from the command
[00:13:02] line and terminal. You need to learn how to do POSIX shell scripts. POSIX shell scripts. Very
[00:13:05] important. POSIX, shell scripts. At some point, if you want to take it beyond that, Python is the
[00:13:13] language for all of this right now, even though I hate it. And if you want to get into the
[00:13:20] infrastructure applications development space, that's all go. Now, there's a lot of room for
[00:13:25] lots of different languages in the containerized world of cloud native because each container can
[00:13:29] run whatever language you want to put in there, and it doesn't really matter. Microservices gave
[00:13:33] us that because that meant we don't really care as long as it's in a container and it's talking
[00:13:37] over a port we don't we don't care what what's running it on the back end and so languages are
[00:13:41] less important but in the container world size matters again thank god and so the smallest size
[00:13:49] containers that you can create the the more your infrastructure is fast and uh because one of these
[00:13:55] containers might be spun off it might have a hundred different ones spun off you don't want
[00:13:58] to have 100 different Python versions right now. That's not completely true because it does reuse
[00:14:04] and share resources sometimes. But the bottom line is what language should you learn? And that's a
[00:14:09] different video. I'll talk about that a lot. But before I end this video, I'll say if you want to
[00:14:14] get into the DevOps thing. So once again, DevOps, let me talk about DevOps just a bit. I didn't talk
[00:14:18] about it very much. So DevOps is how you write software. So DevOps is very, very closely associated
[00:14:25] with applications development continuous integration and continuous deployment that
[00:14:29] means devops is there to get your software out i mean to get it to release it and that devops cycle
[00:14:36] could be to release your software to the public through an aws cloud it could be to release your
[00:14:40] software internally and there are a lot of devops operations the platforms get lab made a big name
[00:14:46] for themselves by making all of these steps combined into a single platform kind of monolithic
[00:14:52] style and the industry is still trying to decide whether that's a good thing or not uh i i kind of
[00:14:59] haven't decided myself but i i feel like more of the industry is going with github because they can
[00:15:03] plug in their own modular pieces instead of saying hey i have to use git lab for all this
[00:15:08] you know the one-stop shopping idea seems like a good thing at the first but but but businesses are
[00:15:14] like well i want to plug in jenkins here which sucks but i want to plug in this here this here
[00:15:19] this here and so that that's what that's what get them github action yeah github actions really
[00:15:24] really caught github up with git lab so what is the purpose of devops the purpose of devops is for
[00:15:31] you to write software and get it published fast and high quality so that it's being it's being
[00:15:37] tested continuously it's getting continuous feedback it's getting committed through git
[00:15:42] git is a foundational element of devops is githubs you know it's it's the triggering of issues
[00:15:48] it's learning how to do proper branching, it's pull requests, it's having actions that plug in
[00:15:55] and that are triggered when a piece of code gets committed, it gets checked over to make sure it's
[00:16:00] all good, and then it says, fine, you go here, and you go here is the part where it ties into
[00:16:06] Kubernetes or something like that, because that process of pushing that software out is largely
[00:16:12] tied to something like kubernetes to do the deployment usually and so so devops is as the
[00:16:19] one big there's a piece of this that is that is tied to the cloud but it's just one piece of it
[00:16:27] you know all the infrastructure for devops is in you know cloud native but at but in terms of like
[00:16:33] using the kubernetes cluster the devops cycle is like pushing stuff into the cloud and and using
[00:16:40] the cloud resources to do all of the checking and everything. So that's, so that's hopefully
[00:16:45] that gives you a lay of the land. I know that's a pretty big, uh, bit of information to bite up,
[00:16:50] but I got to tell you up until this month, I didn't, I couldn't have told you the difference
[00:16:54] either. It's very confusing. It's very confusing. It's like, okay, well, what piece goes where,
[00:17:00] you know, everything. So thank you for that. Somebody asked the question about the languages.
[00:17:05] And I think I already mentioned, the languages for all of this are, if you want to do applications
[00:17:10] development, it's Go.
[00:17:11] If you want to do any of the orchestration and stuff that's largely in Python still today,
[00:17:16] I think that's going to change over time.
[00:17:18] But Python is still the language people use to orchestrate a lot of it.
[00:17:24] And so those are languages to learn.
[00:17:28] I already told you that.
[00:17:31] And if you want to play around with this stuff, I'm just going to plug Beginner Boost beginning on May the 4th.
[00:17:37] We're kind of getting ready for that.
[00:17:38] May the 4th be with you, rwx.gg slash boost.
[00:17:44] That might actually move to skillstack.io slash boost, but I don't know.
[00:17:49] Please don't forget about security.
[00:17:51] Otherwise, DevOps playing together could be a major pain.
[00:17:53] It really can.
[00:17:54] So one of the problems with all this containerization thing is that people are containers by default run as root.
[00:18:00] And so people are not taking a moment to do basic things like don't run things as root
[00:18:05] and stuff.
[00:18:06] And so different topic, but I'm going to close up this video for now.
[00:18:10] Hopefully that gives you some sense of what's going on and we'll.
