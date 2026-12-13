# What do you think of KillerCoda? Online Labs vs. Your Own Home Lab

Gives an opinion on KillerCoda and similar browser-based learning platforms: they help, but practicing with real technologies in a self-built home lab or cloud instance builds habits that carry over to the job. Uses a past mistake of running a shared Linux server for students, which left some dependent on it, to explain the risk of relying on educational platforms. Also touches on why cloud-only Kubernetes experience and gamified tools like coding on iPads or Vim Adventures can fall short.

It's okay, but learning with *real* technologies is more sustainable and valuable in the long run.

Chapters:
0:00 What is KillerCoda
1:37 Ephemeral labs and similar learning platforms
2:41 Earlier Replit write-up on education platforms
4:26 Why your own home lab matters more
5:53 Lesson from a shared student Linux server
8:04 Security risks and requiring personal laptops
10:35 Building independent skills for real Kubernetes work
12:27 Gamified learning versus using real tools

`#killercoda #linux #homelab #kubernetes #devops #learntocode #vim #education #learning`

## Category

Education

## Transcription

[00:00:00] guys another video all right i got the question what do you think of killer coda and the answer
[00:00:07] is actually pretty simple it's the same answer i have for most of these webified things
[00:00:14] it's okay okay so what is killer coda this is killer coda uh those of you know het tanis
[00:00:23] h-e-t underscore t-a-n-i-s one of my favorite favorite all-time streamers very very capable
[00:00:29] engineer and technologist uh very selfless constantly helping others learn and het tennis
[00:00:37] has produced tons of stuff on killer coda um these little containerized um challenges like you know
[00:00:46] go set up a kubernetes cluster go do this thing go prepare for the certification het has got
[00:00:50] dozens of certifications i have zero um and that's also for something of the same reason
[00:00:57] i don't believe in for education uh things as much as i believe in real things so what do i
[00:01:09] mean by that if you have a chance to practice learning how to set up a kubernetes cluster
[00:01:16] even though i gave mine i donated all my my clusters i donated about 20 grand worth of
[00:01:21] computers and kubernetes clusters to a community college um i don't have them here anymore i just
[00:01:25] have a tower but in my opinion having a true system is always better than an emulated system
[00:01:37] so and especially when when the when this when education is concerned so when you look at
[00:01:43] something like killer coda here we have you know a bunch of really great things that we can go
[00:01:49] through that have throwaway stuff. Um, and the idea is, is that, you know, it's ephemeral and
[00:01:58] then you do it and then you set it up and then it goes away. Right. And there, there are other
[00:02:05] systems that are like this. So another one that comes to mind, if you guys know about, um, track
[00:02:10] me or hack the box, we actually just got raided from somebody who was doing track me a lot. Um,
[00:02:14] I have like a premium membership on the hack the box and I haven't used it in a long time because
[00:02:19] they haven't been doing hacking in a while um i really love it but it's the same idea um
[00:02:25] you know when it comes to security things uh when it comes to security things and cloud things
[00:02:31] it does make sense to have these kind of turnkey see if you can set it up the way that it's going
[00:02:37] to pass kind of situation and containers have really really helped with this o'reilly has the
[00:02:41] same thing. Um, there's a really long thread with REPLIT, R-E-P-L dot I-T. Uh, Amjad and I had
[00:02:49] quite, uh, the exchange when it first came out like six years ago, three years ago, uh, before
[00:02:55] it got any of its Series A financing or anything. And this is another site, um, if you don't know
[00:02:59] about REPLIT, um, but it's the same idea, right? Um, REPL, uh, it, and the reason I'm bringing up
[00:03:07] the REPLIT thing, because if you search for, I'm just going to show you, if you search
[00:03:11] for Rob Ma and REPLIT, you will see my thoughts on this, and hopefully, I don't know, it's
[00:03:21] on Medium, maybe I changed it to Medium, back when I wrote it, I don't maintain my Medium
[00:03:27] blog at all, I have it in several years, but this is really, really old stuff, I mean,
[00:03:33] really, really, really old stuff.
[00:03:35] I'm trying to find it here.
[00:03:40] I'm sorry if it's taking me so long.
[00:03:45] This is going into the video.
[00:03:47] Problem with Repa.
[00:03:49] Okay, so this was six years ago I wrote this.
[00:03:51] I'll put a link in the description,
[00:03:53] but if you search for RWXRob, okay, Repa.
[00:03:55] If you really care to know my opinion on Killer Coda,
[00:04:02] The opinion is encapsulated really well in this write-up.
[00:04:07] And you can read the back and forth that I go through here
[00:04:13] as I try to come up with, you know,
[00:04:18] my thoughts and feelings about four education platforms of any kind.
[00:04:23] And that's it. That's it.
[00:04:25] You guys can make your own decision.
[00:04:26] Do I think it helps you?
[00:04:28] Yes, I do think it helps you.
[00:04:29] But I think it would help you more to spend the time doing the things that are outlined
[00:04:35] in these challenges using your own system in your own lab that you've set up.
[00:04:42] And the fundamental takeaway from that, and we'll wrap the video up here, is that when
[00:04:48] you do things as if you were doing them on the job in your own personal lab, you end
[00:04:53] up creating habits and practices that will sustain you through work without a dependency
[00:05:00] on the educational platform in this case the question is killer coda or replet or you know
[00:05:06] code spaces or any of these things that people have out there right if you actually create a
[00:05:13] dependency on your own lab and you take the time to set up your own kubernetes cluster and to spin
[00:05:20] up you know a sandbox environment for yourself to do the testing of the thing that you want to learn
[00:05:25] and frankly you can just read the stuff from killer coda or in a book or anything and say
[00:05:31] here's the thing you need how to do this is what you need how to practice to do this is the task
[00:05:34] required for this job and then you can go through the things and learn practice doing those things
[00:05:39] in your own home lab environment or in your own cloud instance right but you're using exactly the
[00:05:47] same technologies and the same skills that you would use on the job you're not creating an
[00:05:53] intermediate dependency on an educational platform and i'll end with a very big failure on my part
[00:06:01] when i started uh skill stack in 2013 uh for the sake of of you know easiness i had
[00:06:10] you know 150 people or so all logging into a centralized multi-user server because that's
[00:06:18] how i was raised you know multi-user linux servers was the way to do things and these people
[00:06:24] from ages 9 to 19 were able to just log in from anywhere any computer anywhere and they could log
[00:06:30] into the server my server skill stack and they could do their work and stuff and there's lots
[00:06:36] of fun stories about that we actually had a kid sent to the principal's office for using ssh and
[00:06:40] logging into a server while he was in another class and he was bored at school. Somebody saw
[00:06:44] him, reported him to the teacher and sent him to the principal's office because he was hacking,
[00:06:47] which I love that story. But the point is, is that this entire, my entire group of students
[00:06:54] and people that I mentored were all, they were all hacking into the server, the same centralized
[00:07:00] server, which is really fun because they could use end talk with each other and they could try
[00:07:04] to hack each other on there because it was a multi-user system. But at the end of the day,
[00:07:09] I realized that my skill stack server was one of these for education things and how did that turn
[00:07:17] out to be bad because many of those people persisted with me for several years after that
[00:07:22] but a couple of them had to leave and as soon as they left because they moved or whatever and they
[00:07:27] changed areas and when they left I had they had to kind of keep my they said can I keep my skill
[00:07:33] stack account because I have no other way to use Linux do you see do you see the problem here
[00:07:37] so i'm admitting to you a failure that i had because of the ease of use and this idea of
[00:07:47] putting an educational or doing something because it's easy and it's going to help the person
[00:07:51] learning and it's going to overcome some of the steps and problems that they would have to do in
[00:07:55] this case installing linux on their own machines and learning how to administer and install linux
[00:08:00] and and use it whether it be in a virtual machine or setting up their own cloud servers or you know
[00:08:04] and and all the all the security that it takes to do that which is the reason i didn't do it the
[00:08:08] reason i didn't encourage them to do it at the time was there's just too much to do if i have
[00:08:14] them set up a minecraft server at home they're going to be opening up their entire home network
[00:08:17] to the to being hacked if i show them how to punch a hole through their firewall to the minecraft
[00:08:21] server and they you know these you know children of bank ctos and stuff like that their houses get
[00:08:26] hacked because i taught them how to run a minecraft server in a home that's a big deal
[00:08:29] if i teach them how to make a cloud server um you know they got to be able to lock that down
[00:08:34] yeah pretty scary right so the point the point of it is is that rather than
[00:08:41] going the extra mile with these with these kids and i you know the fast forward to what actually
[00:08:47] turned out to be the solution so after that i required everybody to have a laptop or a computer
[00:08:52] of some kind to even come to skill stack at all it's like if you want to if you want to come here
[00:08:58] the requirement is that you have a machine that you're comfortable reinstalling an operating
[00:09:04] system that if it died nobody would would feel any worse right and frankly anybody that's learning
[00:09:10] linux this is what they should do they should find and you can pay 150 bucks at walmart and get
[00:09:16] you know the tiniest laptop possible and you can run linux just fine on there and if you break it
[00:09:20] who cares that's the best way to do that but that's a lot harder as an educator it's a much
[00:09:26] harder to do thing to do you've got to teach them how to install linux but i found that you can do
[00:09:31] it i had a nine-year-old remotely install linux on his own laptop not even kidding and he was able
[00:09:37] to figure it all out and you know he wanted to run his own minecraft server on there all kinds
[00:09:41] of stuff and i showed him how to do without making it available to the network the point is
[00:09:44] that having all these you know 150 people log into the same server actually ended up crippling
[00:09:52] them later when they left because i built uh i built uh for them i built a dependency on my
[00:10:02] easy to manage educational server system even though it was a real server and even though that's
[00:10:08] exactly what you would do in a college environment right you would you know they went off to college
[00:10:12] and then they say hey we got a multi-user you know environment you got 30 000 users on the
[00:10:16] calgary um what is it uh carnegie mail and servers right for example it's normal it's normal to have
[00:10:23] a multi-user system and they were prepared for that but what they weren't prepared for is not
[00:10:26] being able to use linux at all without skill stack because i hadn't taught them how to do it
[00:10:30] right they hadn't learned how to do it they had it they they learned to become dependent on an
[00:10:35] educational tool so so while i'm not against killer coda and while i'm not against even having
[00:10:42] your own server. Well, I'm not against Replit or any of these things. What I am against is what I'm
[00:10:48] not really against, but what I'm for is helping people be independently successful at whatever it
[00:10:55] is they're doing. And that means help going the extra mile so that forcing people to do the hard
[00:11:01] things that are going to create a habit and they're going to add a piece of technology to
[00:11:05] their environment and to their world that is going to sustain them going forward. Because if they
[00:11:11] don't have that what happens after they get their certificate on killer coding you stick them in
[00:11:15] front of a stick them in front of a of a machine you tell them well okay we hired you to build a
[00:11:19] kubernetes assistant for us on-prem ready go they don't know what a cni is they don't know what an
[00:11:25] ingress is they don't know there's a million other things this is another reason cloud is not enough
[00:11:30] for you to know if you want to learn kubernetes because there are a million components of the
[00:11:33] technology that you will never encounter you'll never even have to make a decision what's your
[00:11:41] by google and so by you know setting up even a virtualized you know tower cluster and putting a
[00:11:47] whole bunch of vms on there and then installing kubernetes from scratch not you know really from
[00:11:51] scratch in the kelsey hightower way but but like you know actually installing it's gonna give you
[00:11:56] much more advantage not to mention the fact that you're gonna be you're gonna develop your own
[00:12:00] ansible recipes and things like that like well can i use terraform a home you're gonna ask all
[00:12:04] the same questions you would ask but you're gonna be doing it in a way that is directly translatable
[00:12:09] to skills that you would do on the job that is not true for killer coda that is not true for any
[00:12:15] containerized learning environment so so that's it that's a really long-winded way to answer that
[00:12:20] question but i think it's really important because um these these concepts uh for some reason
[00:12:27] everybody's always trying oh my god it was so cool it's so easy so much easier to learn this
[00:12:32] thing one time where's paul end of this story worst example of this i've ever seen is teaching
[00:12:39] kids to code with ipads right and while i think it's true that you can learn how to think you know
[00:12:47] like a programmer uh encode.org or you know using these these games and stuff why you can also learn
[00:12:55] vim using there's like vim adventures and all these games why not just actually use vim to write code
[00:13:01] or to write documentation of some kind why do you have to gamify the thing right i mean there's
[00:13:08] nothing wrong with gamifying the thing except for this is something i noticed like with vim adventures
[00:13:13] people learned vim adventures they were really good at vim adventures they could go to edit a
[00:13:17] file in vim or write code in vim no couldn't do it because they weren't familiar with it they had
[00:13:22] not associated you know the vim terminal with their learning so there was no association there
[00:13:29] was no memory there's no mnemonics or anything so they were like they knew the keystrokes and
[00:13:33] that but they'd have to make yet another translation in their head to be able to do it
[00:13:36] the point is and these kids that are learning how to program on ipads what are they going to do with
[00:13:40] that there's nothing they can actually do that they want to they want to go write pythagorean
[00:13:44] theorem like i had a kid want to do the first day who's here it's very strange i know um can't do it
[00:13:49] python they can do it right they get on the command line they can write it so that's all
[00:13:54] that's all i have to say about that i guess i should shut up now but yeah do use real
[00:13:59] technologies and let the for education things kind of slide by that use real technologies
