# 👿 Avoid Shell Injection in Docker GitHub Actions: Use env, Not with/args

Looks at how custom GitHub Docker container actions pass input to the entry point, comparing the with and args approach, which supplies both INPUT_ environment variables and positional parameters, with the env directive. Recommends using environment variables to keep entry point scripts simpler, reusable outside of Actions, and less exposed to shell injection.

Chapters:
0:00 Passing input to Docker container actions
1:33 Confusing args and positional parameters
3:19 Why the args line is insecure
4:47 Simpler entry points using env
6:50 Avoiding shell injection with environment variables

`#githubactions #docker #security #shellscripting #devops #github #cybersecurity`

## Category

Science & Technology

## Transcription

[00:00:00] creating your own GitHub Docker container action, right? Everybody's doing this right now. And
[00:00:12] there are lots of different ways to do this and get the input. And there are a lot of unsafe ways
[00:00:18] to do this, uh, ways that you can really shoot yourself in the foot. Um, not to mention making
[00:00:23] your life a lot more problematic um and i i'm still new to this so as i begin thank you for that um
[00:00:34] everybody's saying hi here are some things that i've discovered initially about github actions
[00:00:42] and how they're deployed and how they're implemented that i want people to consider
[00:00:46] and right off the bat i'm going to show you a deployment that ran where i ultimately decided to
[00:00:55] pass environment variables into the entry point of the container this is specifically predict
[00:01:00] there's many ways you can do dock up containers uh i mean you have good containers but docker
[00:01:06] containers are by far the best you can use your own runner and everything but what i want to bring
[00:01:11] attention to here is you see here i'm using the with keyword to pass input which we'll get into
[00:01:17] how to define that in a second and you can see that it follows the convention here by passing
[00:01:22] you know mounting i guess these environment variables using docker run and it called it
[00:01:26] puts input underscore and it uppercases all of it and everything but that's not all it does it also
[00:01:33] passes according to the specification it also um must require that you put an argument line down
[00:01:41] here but if you keep going farther on you start to see that it when the implementation
[00:01:46] you see that it passes it as an argument to the beginning and this is extremely confusing
[00:01:54] if you're just coming at this if if when you see the term args as a unix person
[00:02:01] you immediately assume it's going to be, you know, an argument and another argument and another
[00:02:06] argument passed to the command line. And I mean, by looking at this example, again, you can imagine
[00:02:10] that I would have in my case, if I had passed it with width, I would have had like five or six or
[00:02:16] seven of them. Right. And then immediately the follow-up question to this is, well, how do we
[00:02:20] even get to the data? Right. And, and so let's go back to the other thing. This is, this is how,
[00:02:28] you know you would so this is which one are you going to use so if you're a unix person
[00:02:33] at this point you're at least a little bit confused right because you're like okay how
[00:02:38] shall i use this data how shall i process this in my entry point uh file by the way don't call
[00:02:44] it entry point ish that just shows how little the people understood unix who created actions
[00:02:49] um you should never put a suffix on a on a script like that ever um and there's another
[00:02:54] rant about that, but anyway, so this input, so you're like, which one is it, right? Am I going
[00:03:00] to use this environment variable in my script, or am I going to use the first positional parameter
[00:03:07] in my script? Which one is it? The answer is both. It uses both of them, and why the hell would you
[00:03:14] ever want to do that? I don't understand this at all, and you don't need to understand it, because
[00:03:19] let me show you further. If you read on further down into the documentation here, you'll see that
[00:03:24] they actually warn you against doing it they warn you against doing it and they say if you use the
[00:03:33] args line it's down here below someplace i'm going to find it again if you use the args you can put
[00:03:39] with here right that's how it gets used um but if you use the args line it actually uses the cmd
[00:03:45] format of the entry point executable, which is completely insecure. In fact, they encourage you
[00:03:55] to use shell-c, which I don't have in front of me right now, but you don't really need to know
[00:04:00] about any of that. Just don't do it. I'm serious. Don't do it. Do environment variables. The takeaway
[00:04:07] from this is very obvious and simple. Use environment variables, right? If you do this
[00:04:15] instead of using in fact i've personally unless somebody can strongly convince me otherwise i am
[00:04:21] never using the with keyword in any custom action that i ever make and the reason is i believe it
[00:04:28] encourages people to do things that are really grossly insecure uh because of the way entry
[00:04:34] points are are set up in docker containers uh github actions which is a really deep dive
[00:04:40] um that maybe we'll go to in another video um uh but yeah so if they're meant to be sourced i agree
[00:04:47] so so the the safer thing to do here is and and the more obvious thing to do and the simpler thing
[00:04:54] is to just use the env uh tag when you're creating your custom actions because this way you know
[00:05:02] exactly what they are you name them what you want them to be named and you end up with scripts that
[00:05:07] get mounted look see it mounts them it mounts them using your your environment variables and
[00:05:12] your entry points become much simpler because at that point you don't have to be as crazy
[00:05:19] and you can make an entry point that this is a sample the entry point but instead of
[00:05:24] i i use the other one right but instead of using hello dollar one you use dollar user
[00:05:29] and you end up with a shell script that's very reusable in fact there's no reason that i could
[00:05:36] not use this shill script and run it you know and test it without it being used in the context of
[00:05:41] github actions which is kind of one of those things you want to consider do i even really
[00:05:46] need this to be a a github action right so if you're going to use a docker container which is
[00:05:53] probably a good idea then you can write your entry point and your you know your docker file can can be
[00:06:00] super simple as mine is your docker file can just be super simple and it can call an entry point
[00:06:06] and if you decide you need to put other things in there for example in my case i'll probably be
[00:06:10] adding uh ssh um and i don't know but maybe tar if it's not already there in the alpine one i don't
[00:06:16] know but if you needed to add stuff in there you could the point is is this nice happy entry point
[00:06:21] file um is now can be used anywhere right and it you it's very easier it's much easier to read
[00:06:29] because you've got you've got you know actual environment variables in here that are just being
[00:06:35] called now if you want to create your own prefix for that fine but as we saw these these environment
[00:06:42] variables are automatically passed using their exact names if you use the env directive in your
[00:06:50] custom actions so the takeaway is very simple use environment variables period if you use environment
[00:06:58] variables, which is already a thing. And I'm not going to go down the rabbit hole of whether
[00:07:03] using environment variables is secure in the containerized world. It's been adopted as the
[00:07:07] standard for over 10 years at this point. Passing data through environment variables is the standard
[00:07:12] way to do it, including secrets. And if you just use environment variables, then you are not exposed
[00:07:20] to the security problems that are inherent when you use their with syntax and all of the crap that
[00:07:28] they do by passing positional parameters to the entry point script you don't even have to read
[00:07:32] the section that talks about using shell dash c in order to get variable expansion because it's no
[00:07:38] longer relevant you can just say goodbye insecure stupid practice and use environment variables as
[00:07:47] god intended when used with containers if you're not doing this make sure you know what you're
[00:07:51] doing because i guarantee you that there are are a lot of vulnerabilities out there right now that
[00:07:57] are doing entry points incorrectly and are subject to shell injection attacks.
[00:08:02] And I may look forward to finding some of those.
[00:08:06] Avoid being hacked, just use environment variables.
