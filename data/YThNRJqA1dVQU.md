# Q: What’s your opinion on TDD?

Argues that testing is worthwhile but that test-driven development is poorly named, widely misunderstood and often overdone, especially when automation and coverage targets remove humans from testing. Recommends usage-driven design instead: write the usage doc first, prototype roughly in shell scripts, involve stakeholders and have real people try the software.

1.  What are you even talking about?
2.  Stop removing the human from testing.
3.  I prefer usage drive design.
4.  Do it on paper (as paper prototyping).
5.  Avoid bike-shedding that sneaks.
6.  Promote yak-shaving.
7.  Scratch own itch.
8.  Yes unit testing is fine, but stop obsessing.
9.  Should write the code such that it is testable.
10. Write out the behavior as if on paper.
11. Write the usage doc.
12. Rapid prototyping in shell scripts.
13. Don’t make your prototype too good.
14. Fundamental tenets of the UNIX philosophy.
Thanks sponsors, subs, and followers:

* GitHub: https://github.com/sponsors/rwxrob
* Twitch: https://www.twitch.tv/subs/rwxrob 
* Twitter: https://twitter.com/rwxrob
* Discord: https://discord.com/invite/9wydZXY

[ZETID:20210806000705]
https://github.com/rwxrob/zet/tree/main/20210806000705

Chapters:
0:00 Short answer on test-driven development
0:46 Keeping humans involved in testing
1:40 Usage-driven design and paper prototyping
2:34 Bike shedding, yak shaving, and scratching itches
3:45 Unit testing, mocking, and testable code
4:37 Why the TDD name causes confusion
5:45 Putting users and stakeholders back in
6:31 Usage docs first and rapid prototyping
7:59 Unix philosophy and designing around usage
8:44 Coverage obsession versus real human testers

`#tdd #testing #softwaredevelopment #unittesting #unixphilosophy #golang #programming`

## Category

Science & Technology

## Transcription

[00:00:00] Dart. So the question is, what's my opinion of TDD or test-driven development? My short
[00:00:07] answer is, I think you should do it, but I absolutely despise the name and think that
[00:00:15] people do it too much. I'm going to say some things that are extremely unpopular right
[00:00:19] now. I hate Testify. It's a Golang thing that people throw into shit to do extra testing
[00:00:27] of their Go programs, it's completely unnecessary. The base testing stuff that comes with Go is fine.
[00:00:34] So we're not talking about Go right now. Let's go back to the test-driven development idea.
[00:00:38] First of all, everybody doesn't know what test-driven development is. Everybody thinks
[00:00:43] test-driven development means you write a whole bunch of unit tests and then you ship it over
[00:00:46] and see. I also hate CICD. I hate it. I hate all of it. I hate all the parts of it because it removes
[00:00:51] the human. So the main reason I don't like anything to do with test-driven development is
[00:00:55] stop removing the human from the testing. This is the biggest problem with this stuff
[00:01:04] is that it throws out the baby with the bathwater, whatever you want to call it,
[00:01:09] the humans that are responsible. So when I did a lot of our development at IBM,
[00:01:11] people would say it was more expensive, but there was a QA team. There were people who were paid
[00:01:16] to do testing. And that's old school now, and that's a waste of money, and nobody wants to do
[00:01:20] it. I think that's a fail. So we're going to, no, I haven't got anything on CICD. We're going to
[00:01:26] talk about that. But the problem is, is you keep taking, people keep trying to automate away the
[00:01:31] humans in the system. And I am all about automation. I automated myself out of jobs
[00:01:36] before. It was awesome. And then into better jobs, right? I'm all about that. I'm not about
[00:01:40] removing the user from it. So what I prefer instead to say, and there's other words for this,
[00:01:45] it's called uh i this is my term i think prefer uh usage uh driven uh design so so that means
[00:01:56] the first thing you write is how is this software going to be used how is this api going to be used
[00:02:02] what's the specific api what's not not you know and do it without code you know like like do it
[00:02:10] on paper, do it on paper or, you know, with drawings or paper prototyping, uh, as in paper,
[00:02:18] you know, they call it as in paper prototyping, uh, when you actually have pieces, right? Uh,
[00:02:24] so I think in this, some people call this behavior driven design. Some people like UML. I got really
[00:02:29] obsessed with UML for a while too much. So, and then I, but don't bike shed, right? Avoid the
[00:02:35] bike shedding that can sneak in uh that sneaks in uh and any like focus and promote so promote
[00:02:43] uh avoid bike shedding but promote yak shaving yak shaving is awesome yak shaving is you go into
[00:02:49] something thinking you don't need it it's just this fun little thing that you want and then it's
[00:02:53] up getting built into this thing and people add to it and add to it set clip how many things have
[00:02:57] we made the knowledge exchange rate itself was like a way to share information that started out
[00:03:01] I just want a more reliable way to do something and it just keeps growing that's yak shaving so you
[00:03:05] end up doing a thing and then you end up having all of this stuff that ends up being applicable
[00:03:09] and because you didn't overly criticize it early on it builds it builds itself into something that's
[00:03:14] substantial and it becomes real so so you know scratching itch kind of thing right so uh scratch
[00:03:21] own itch you know how how are you going to use test-driven development to scratch your own itch
[00:03:25] you know at a certain point you're going to you're going to define what your itch is and how to
[00:03:30] scratch it. And you should probably say, well, here's how to scratch the itch. Here's the stuff
[00:03:36] that's going to scratch. But just get the idea. Yes, unit testing is fine. Testing is fine. But
[00:03:47] stop obsessing. People spend so much time mocking mocks and mocking types and changing the format
[00:03:54] out of their code so it will work. There are some optimizations to do. You should write the code,
[00:04:00] should write the code such that it is testable when you can. But there are so many cases where
[00:04:07] you're creating code that's not testable. Some of the stuff I'm doing with like curl APIs and stuff,
[00:04:11] when I'm curling down APIs and things, there's no way to write a test case for that. You know
[00:04:15] what the test is? Me running the command. So write out the behaviors. Write out the behavior.
[00:04:22] So-and-so does this behavior as if on paper or even on paper, and then have them go through
[00:04:35] it and see if it fulfills the requirements.
[00:04:37] The reason I don't like test-driven development, as I understand it, and there's so many different
[00:04:43] definitions of TDD out there, I heard some people on a podcast say that TDD did not mean
[00:04:49] unit tests and write code free tests. That was not the meaning of it. But I guarantee you that's
[00:04:55] what most people think it is. So it's already really misunderstood. So first of all, what are
[00:05:01] you even talking about? And then after that. So I actually prefer, I really, really love words.
[00:05:09] And I get really annoyed when people use horrible terms like full stack developer or DevOps that
[00:05:14] have no, they're just this woozy abstract shit that nobody can understand. And test-driven
[00:05:19] development is one of those things. I would rather they call it behavior-driven development,
[00:05:23] which has its own thing, which has come to mean you have to use certain verbs and you have to use
[00:05:28] this certain library. That's not what it originally intended to mean. It's just come to mean that
[00:05:33] because it's people, oh, you mean this library doing this? No. So I'm starting to call things
[00:05:38] usage-driven development or user-centric development or whatever you want to call it.
[00:05:45] But let's just start putting the emphasis on the user.
[00:05:48] Let's bring the user back in.
[00:05:50] And that includes the software developers.
[00:05:52] If you're making an API, you should have a stakeholder.
[00:05:55] If you're following Agile or any of this shit, if you're following any of this, then you
[00:05:58] are supposed to have a stakeholder regularly present in your meetings.
[00:06:02] And that stakeholder is supposed to be there to help you understand what you're going to
[00:06:05] do, what comes next, how to do it.
[00:06:08] You know, that doesn't make any sense.
[00:06:10] They're going to be, you're going to keep your feet on the ground kind of person that's there
[00:06:16] because you're making, at the end of the day, you're making software for people.
[00:06:19] It may be way up the chain and it doesn't get used by people for a very, very long time,
[00:06:25] but the coders and the other systems that are going to use it, those things need to be mocked
[00:06:29] and you need to focus on how the thing's going to be used.
[00:06:31] So when I do my development, the first thing I do is write the usage doc.
[00:06:37] That's the very first thing I do.
[00:06:40] I don't get too overly verbose with it.
[00:06:42] I'm like, okay, what are the commands going to be here?
[00:06:44] I just write out the commands, and then I find, as I start coding it,
[00:06:48] and by the way, rapid prototyping means using shell scripts and stuff.
[00:06:53] Rato prototyping in shell scripts.
[00:06:56] I used to do this in Python and Perl.
[00:06:59] I actually don't do that now because Python is so powerful,
[00:07:02] and Perl is so powerful that you might end up writing the whole application,
[00:07:05] and so nobody's going to, they're going to take your Perl and Python
[00:07:09] and just don't, you know, don't make your prototype too good, right?
[00:07:13] Because don't make your prototype or your hack too good.
[00:07:15] This is a long time rule because your boss will take it and use it as production
[00:07:18] and they'll never get a chance to do it right.
[00:07:22] So, you know, too good, right?
[00:07:27] You have to have stakeholders.
[00:07:30] Don't make your prototype too good.
[00:07:33] And, you know, a stakeholder at the end of the day,
[00:07:36] they're kind of, who's your stakeholder if you're writing an API,
[00:07:38] my command box, right? My stakeholders are other developers. They're going to be putting together
[00:07:42] containers and go from scratch containers, and they're going to want to figure out how to import
[00:07:46] their own subcommands and things like that. So I want them involved. And that's why I think you
[00:07:51] should define your API. This is why I think it's so important to have sort of a loose idea of
[00:07:59] things when you're first doing it and then solidify it. By the way, everything that I've
[00:08:03] suggested right now, these are all fundamental
[00:08:05] tenets of the Unix philosophy.
[00:08:07] So
[00:08:08] this is all
[00:08:11] based on a much larger
[00:08:12] thing called the Unix philosophy. That means
[00:08:15] you start with filters and
[00:08:17] scripts and
[00:08:18] composition. Microservices
[00:08:21] themselves are an extension of the
[00:08:23] Unix philosophy.
[00:08:23] If you really truly understand all of this
[00:08:27] and you're doing Unix philosophy and you're thinking about how
[00:08:28] one piece should be used and who's using it
[00:08:30] and how are they going to use it, then you're just designing the usage around it.
[00:08:34] So write out how it's going to be used if it's a command.
[00:08:37] Like, what is the exact command they're going to use and what are they going to get?
[00:08:40] And then write, you know, the other stuff, right?
[00:08:44] And if you need to do unit testing and all that stuff in the interim
[00:08:47] to make sure your functions are doing what they're supposed to, that's fine.
[00:08:50] That's fine.
[00:08:50] But I don't even like considering that a part of the TDD
[00:08:54] because people get so wrapped up in getting 100% coverage, including me,
[00:08:59] getting 100% coverage on their things. Oh, I got 85% on my test. Oh no, my label on GitHub doesn't
[00:09:07] have a full percentage. And so they'll do a test that just calls the function, doesn't even test
[00:09:14] any of the behavior at all because they're so holy grail focused on getting this magical number
[00:09:21] so that they can get the icon that's coming from some automated thing that has no idea how the
[00:09:28] thing is going to be used by a human at all. Get over it and start using real humans to test your
[00:09:34] code. And that means you or a buddy or somebody else, get somebody who doesn't know how to use the
[00:09:38] code, who's going to go use it and use that as your test driven development. So bring the humans back.
[00:09:43] That's my take on that.
