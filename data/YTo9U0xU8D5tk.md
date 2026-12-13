# Pomodoro in TMUX Written in Go

Introduces a small Pomodoro timer written in Go, starting with the technique itself and why short breaks can help while coding. Walks through installing it with go get, enabling tab completion, starting and stopping the timer, adjusting duration, emoji and JSON config, reviewing open issues, and showing it in the tmux status bar. Ends with an invitation to use the project to practice pull requests.

Just a fun project to get a Pomodoro time management tool to appear within TMUX using the status bar update. Come on over and give it try, then fork it, improve it, and send me a PR request, a great way to get familiar with the Git workflow.

Chapters:
0:00 What the Pomodoro method is
1:42 Installing and starting the Pomo timer
3:09 Tab completion and built-in help
4:14 Changing duration, emoji and JSON config
5:57 README, open issues and planned features
7:48 Adding Pomo to the tmux status bar
9:06 Practicing pull requests on small projects

`#tmux #golang #pomodoro #terminal #git #opensource #productivity`

## Category

Science & Technology

## Transcription

[00:00:01] It's about time for me to make a quick video on the Pomodoro really quick little utility
[00:00:06] that we made one afternoon and put in Tmux.
[00:00:09] People keep asking me about it, like, what are you talking about?
[00:00:12] So the Pomodoro thing is just, first of all, what is Pomodoro?
[00:00:18] I mean, you guys have probably seen it.
[00:00:19] If you're around Twitch, you've seen it a lot.
[00:00:21] There's a number of people that do co-working streams, and they use the Pomodoro method,
[00:00:26] which is basically it's named after a tomato timer which is like a you know like they the way
[00:00:33] it works is you set it to 25 minutes then you take a five minute break you do four of those and at
[00:00:38] the end of that you take a 15 minute break and you just keep repeating and it's supposed I don't
[00:00:43] I mean that's the lightweight version of it I'm sure there's other stuff to talk about there's no
[00:00:46] science behind it it's just a common practice to break up your time when I first saw it I thought
[00:00:51] it was a bad idea to break up my coding time into 25 minute segments I thought it was going to be
[00:00:55] a distraction and I certainly have gone over that um sometimes but but it's not it's actually really
[00:01:01] good because it forces you five minutes is just long enough to stand up and you you don't lose
[00:01:07] your your train of thought you can like still keep thinking about what you're doing and just
[00:01:12] stretch and walk around and you end up unlocking other things that you weren't thinking about
[00:01:17] because you stepped away from the problem for a bit or you were able to like really intensely
[00:01:21] think about the problem without having the keyboard right in front of you um you can't obviously you
[00:01:26] can't do it the 25 every 25 minutes if you're in a meeting or something like that um but when you're
[00:01:31] like getting work done people use a lot of people students use it for studying uh and i mean it's
[00:01:36] just really popular and trendy right now and i saw a few people using it let's try it so i went ahead
[00:01:42] and i made a a tool that i just put pomo start and of course it's broken now because i don't have it
[00:01:48] installed um so i'm going to show you how to install it first of all so go get right uh
[00:01:57] github.com rwx rob slash cmd box or tab pomo and slash pomo and that should do it i hope it works
[00:02:14] okay so now i have pomo and i can do pomo start and and i get a little pomodoro timer that set
[00:02:21] as duration of 25 minutes uh i can turn it off if it goes crazy uh stop it goes away if you just do
[00:02:29] pomo by yourself it doesn't do anything because when pomo is called without any arguments it just
[00:02:33] prints out whatever its current value is so to do that i have to start it again so i can start it
[00:02:37] with like one minute uh you can use uh durations using go durations they're pretty intuitive um you
[00:02:44] you know, minutes to seconds, all that. I can even do Pomo, uh, Pomo start, you know, three seconds.
[00:02:52] I think maybe not. Let's try one minute. Oh, it's already started. That's why Pomo. Actually,
[00:03:03] this is Pomo duration. Uh, is it duration? If you can tab and it'll do it. Actually,
[00:03:09] If you want tab completion, you have to do complete-c pomo, pomo, and that will give you tab completion like a boss.
[00:03:18] And you can do all your tag.
[00:03:21] You can just hit tab and you see what you want to use there.
[00:03:22] You can put that line in your bash RC and you'll have completion.
[00:03:27] You don't have to mess with all the other completions because command box, which I'm going to do a video on later.
[00:03:33] Command box, which is sort of, I'm going to do a video about it later.
[00:03:39] But it gives you all that.
[00:03:40] It used to be called Command Tab.
[00:03:41] Now we're calling it Command Box
[00:03:43] because it's got a lot of things from BusyBox,
[00:03:46] if you know what that is.
[00:03:46] So Pomo, but it includes documentation.
[00:03:50] You can do Pomo Help.
[00:03:51] Some of the documentation isn't working right now
[00:03:54] because I'm switching over from Command Box.
[00:03:57] But it does tell you what things you can type
[00:04:00] and everything and stuff.
[00:04:03] In fact, I don't think there's any documentation
[00:04:06] for duration or anything.
[00:04:09] it just gives you usage and stuff so eventually there'll be more there you can take a look at that
[00:04:14] but it's pretty straightforward duration just allows you to change duration uh you can change
[00:04:20] it to let's do two seconds and there he goes now it's going to go it gives you the warnings
[00:04:26] uh you can set up the warning that it goes with it and next to it um if you want if you do pomo
[00:04:34] config. I think it's config. Is it config? I can't remember if it's config. I don't think it is.
[00:04:42] There is a way to go edit. If you want to edit the file, it creates a file
[00:04:50] and .config.json, which is a standard place to put stuff. And you can go in here and you can
[00:05:02] actually change these things if it's easier for you to just go in and change the json uh you can
[00:05:07] mess with them that way uh this this is what keeps track of everything uh and internally it's just
[00:05:13] messing with it uh break it big tasks and sort of divide and conquer i i think it does so it will
[00:05:20] yell at you uh if it gets past the time you can change those icons out so if you want to um uh
[00:05:28] you can change the emoji to something else um i i can see that one of the commands is not being
[00:05:34] it's not in the help right now we need to put that in there there's an emoji duration too that'll
[00:05:39] uh give you if you do pomo emoji you can you can do like whatever you can put a letter b there
[00:05:47] and a letter is a letter b right uh and then again if you want to edit this i don't have a
[00:05:53] shortcut for this you just have to go in here and change it so the pomo emoji the pomo emoji
[00:05:57] link and and we're actually some people are going to help document this further on the readme page
[00:06:03] but until then if you want to go read about it here here's the um command box dash pomo page
[00:06:11] and and you can go follow it there if you want to see there's a bunch of open tickets for it
[00:06:17] uh for people who want to add stuff i need to add binary releases so you don't have to just
[00:06:22] go get go get doesn't work for you because i haven't go installed and we want to do binary
[00:06:26] release a little bit. It's just a stupid little tool. We want to add cumulative time, fix up
[00:06:31] inversion, add file. We don't want it to get too out of control. There's a couple other tools out
[00:06:36] there that are really out of control. They're not just a timer anymore. They're like total time
[00:06:40] management. No, just no. So the duration with orgs has some problems. We want it to blink when
[00:06:50] it's close to stop. Actually, we closed that one. That one's closed, man. We forgot to close that
[00:06:55] one so let's do that issue close um wait no let's do close six six could be closed add granular
[00:07:08] emojis we don't have that we're gonna have it so like it gets rotten more the little closer it or
[00:07:12] the more it goes over there's a bunch of stuff like that that we can do we need a pause we really
[00:07:16] need a pause in there um and we do have we mostly have custom emojis in there right now so i would
[00:07:22] say I would say three is close to and we want to add some more in there we can get that so that's
[00:07:29] pomo it's not much pomo stop yeah pomo start it'll go back to that one second thing pomo duration
[00:07:38] uh duration 25 which is the default uh and and there you go so it's just a fun little thing oh
[00:07:48] i forgot to tell you how to put it in tmux so um it's just a lot of people look at this and i think
[00:07:54] it's a tmux plug-in it's actually not a tmux plug-in it's and this is covered in the readme
[00:08:00] um so if you want to add it you just you add these lines to your um to your tmux rc file
[00:08:08] and you know tmux if you if you know if you don't know how to configure tmux you need to look at
[00:08:15] that before you can understand that. And this is just, to get this exact line that I have right
[00:08:19] now, this sets up all the stuff that goes on the status left. And then this is how you call out to
[00:08:26] a script. And so that calls the Pomo command. And this interval sets it to one second. Most
[00:08:33] computers are fine with that one second interval. But if you call Pomo by itself, it gives you your
[00:08:37] seconds left. So, I mean, if you didn't want that in your T-Monks, you don't need to have that. You
[00:08:41] You can just put POMO on whenever you want to
[00:08:43] to see how many minutes you have left.
[00:08:44] Otherwise, it just prints nothing.
[00:08:46] So that's how it's able to do that.
[00:08:48] So I think that's a pretty clean explanation.
[00:08:52] Does anybody have any questions?
[00:08:54] Anybody else out there have any questions to go over?
[00:09:00] Because otherwise, we'll just call it a day
[00:09:04] and go move on to the next thing.
[00:09:06] A program like this is actually really fun to make
[00:09:10] if you're looking for a project, by the way.
[00:09:12] So if you don't have an idea of what to do,
[00:09:19] little tiny projects like this are a great way
[00:09:22] to kind of get confidence and get your feet under you.
[00:09:25] And I actually have a number of open issues there.
[00:09:28] We had a couple of people do their first PRs
[00:09:32] and commits ever to the Pomo Timer.
[00:09:35] And I have a number of projects, by the way,
[00:09:37] that are not really significant projects,
[00:09:39] but they're significant enough that it will show you get practice doing PR requests and getting
[00:09:44] used to the Git process, GitOps and that kind of thing. So if you want to do that, let me know.
[00:09:51] Join our community. We have tons of projects that are fun and useful, and we need the help. I mean,
[00:09:59] I got tons of things I could tell you that we need help for you to do, but you just got to step up
[00:10:03] and learn how to do that and learn how to take a PR and just know that no one's going to scream at
[00:10:08] you because we're a community here.
[00:10:10] This is a place to really come get your feet wet
[00:10:12] and try things out.
[00:10:14] And if you have any problems at all,
[00:10:16] we're all here to help you and we'll just laugh
[00:10:18] if you mess it up.
[00:10:19] Besides, with Git, you can't mess it up really, right?
[00:10:22] We can mess it up if I allowed it to be committed,
[00:10:24] but we can't mess up the PR request process,
[00:10:26] and that's something you should practice anyway.
[00:10:29] So come on in and give that a try, try Pomo.
[00:10:32] But in the meantime, I'm going
