# Git GUI vs Command Line: Should You Master git Terminal Commands?

Answers whether a Git GUI is enough or whether the terminal commands should be mastered, concluding that everyone should eventually learn the Git command line. Covers using VS Code and a simplified save command to ease beginners into Git, then recommends the official Git tutorial and the GitHub CLI (gh).

Absolutely, eventually everyone must learn the  git  command line. There are just things you really cannot even do from even the best GUI equivalents. Plus learning the command line  git  properly (from  man gittutorial ) is the bible and will remain true forever on anything. GUIs tend to come and go and change.

By the way, you really should master  gh  as well (the GitHub Command line utility).

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 GUI or Git terminal commands?
0:51 Easing beginners in with shortcuts
1:43 Why VS Code helped new learners
4:17 Returning to Vim, tmux, and terminal
5:06 Learning from the official Git tutorial
6:14 Why you should use the GitHub CLI
7:12 Final answer: learn the command line

`#git #commandline #github #githubcli #vscode #terminal #coding`

## Category

Education

## Transcription

[00:00:00] so a quick video this video is going to be very short i think everybody knows the answer to this
[00:00:04] uh so somebody in the chat just asked does it matter if i use a gui or should i master
[00:00:09] get terminal commands um i think the answer is pretty clearly yes on that and and the reason
[00:00:15] um is because there's a lot of stuff that you can't do from the gui uh from any gui
[00:00:21] uh i have never seen i don't look at many guis so maybe i'm wrong maybe there's a guy out there
[00:00:25] i don't know about there is put it in the comments let me know but as far as i know from the guis
[00:00:29] that i've looked at and i believe me i've looked at a lot of them over the last 10 15 years because
[00:00:33] i've been trying really hard to simplify uh introduction to git for a beginner and i'm
[00:00:39] talking about you know 8 to 18 year olds through when i taught a skill stack uh learning git is
[00:00:46] one of the biggest hurdles to getting going with programming and uh in fact i kind of have a
[00:00:51] layered approach to it so um say for example i have like a 12 year old and i don't want to teach
[00:00:57] them all the ins and outs of git because my god there are so many right and so what do we do we
[00:01:02] would go and we would i would just make them you know like a cheap command i probably still have
[00:01:07] one somewhere i used to make a command called save and i would put that on our multi-user
[00:01:11] server where all our people logged in and worked and everything and and they would do save they
[00:01:16] would just type save anytime they wanted to save it was just to get commit with a with a commit
[00:01:20] message that said save now they didn't know that you know they were these were all private repos
[00:01:24] so i'm always going to judge them but that's like really really bad pattern uh of practice to do that
[00:01:30] um and to get into the habit of that but the reason for that was for the same reason people
[00:01:35] are asking about the gui thing it was so much easier and um i actually also installed vs code
[00:01:43] for them and for a long time we used vs code instead of vim um for one reason alone really
[00:01:49] actually two one of them three the one very main reason was to get around vim that's what
[00:01:56] actually started it because i had people i didn't want to teach them at all so we would set up their
[00:02:01] keys and they would just click on a button and you know vs code would do the right thing and
[00:02:05] they could see whether they had updated or not and they knew how many changes they had and they could
[00:02:10] synchronize it and it kept them you know protected from all that crazy hassle of using the command
[00:02:14] line forget while they learned the command line because i mean the idea always was that eventually
[00:02:18] they would learn the command line and and be you know power masters and you can do partials and
[00:02:22] hunks and all this stuff i mean i just made a video about using partials using git add p which
[00:02:29] absolutely is i know i've never seen a tool that does that there maybe there are but i mean it would
[00:02:35] have to be such a complex graphical tool to be able to do the same thing you can do very easily
[00:02:39] from the terminal so so that was the first reason i used vs code and the second one was the colors
[00:02:44] because everybody likes color, and it was just really easy to get themable colors for people
[00:02:49] that are just starting out. And that always pays in dividends of dopamine, which keeps them coming
[00:02:54] back for more, and then they want to learn it. So I don't put down people who use graphic editors
[00:02:58] for that reason. I think if you're going to use it, that's fine. And I did. I used it for a year
[00:03:03] because it was so much fun to have the pretty colors and all the crazy things you can get from
[00:03:07] it until they learned how to customize their terminal and get similar things.
[00:03:12] So that was the second reason.
[00:03:13] And the third reason was the whole collaborative coding thing.
[00:03:15] I could actually be across the room and I could share a screen with them.
[00:03:20] In fact, I used to meet with the senior VS Code team weekly.
[00:03:25] One of my protégés, one of the people that I mentored.
[00:03:29] And I had regular meetings probably for about two months with the Microsoft team who was
[00:03:36] in charge of VS Code, specifically about how to use VS Code for collaboration and education.
[00:03:43] And it was a thing. I mean, I could sit there, I could tell them exactly what to do. It was kind
[00:03:48] of like you could have Discord, this interactive Discord session. And while I'm not a fan of
[00:03:52] pair programming, and while I can do all of that same thing using Tmux, which is also what we used
[00:03:57] to do, I still found it was kind of nice. It's funny because it actually uses SSH and VS Code
[00:04:05] actually uses all the same technology that Tmux does under the hood, pretty much, to be able to
[00:04:09] share and collaborate on this session. So for that reason, you know, I really went with VS Code for a
[00:04:17] long time. And then I changed back. And I actually had, I did it for about three years. I mean, I
[00:04:24] started out using Vim and the command line and everything. And all those people that learned that
[00:04:27] that way went on to do crazy, amazing things. And honestly, you know, I don't have really objective
[00:04:32] evidence of this but the people who learned vscode in the middle uh of that time they did okay
[00:04:37] uh but they did not do nearly as okay as the people who learned a terminal and then then i
[00:04:44] went back to it uh and gave and some people here might laugh at me but i actually went back to to
[00:04:50] them and tmux and collaboration and ssh and and keys and all that stuff and that meant you know
[00:04:56] we had to add git commands to the command line and i got around the problem of it being an uphill
[00:05:01] battle you can understand i didn't even true i still don't know git i still don't think that i
[00:05:06] truly know git but i i 2021 um i think last year probably uh i spent quite a bit of time and i went
[00:05:14] through the git tutorial and i just want to mention this to you the best way hands down this was
[00:05:19] recommended to me by somebody in the twitch chat and i cannot thank them enough i wish i could
[00:05:23] remember who it was but there is no better way to learn git than the git tutorial itself it is
[00:05:31] so stinking good it's very well written it's it's something you can have open in a tmux window and
[00:05:38] switch back and forth while you're working through it it contains content that other veterans don't
[00:05:43] even know in fact the switch command is really fully covered here and there's still a lot of
[00:05:47] veterans who use git who don't know about switch and don't use it properly and in fact while i was
[00:05:52] doing it on the stream they noticed that they're like oh my god switch is cool i want to use it
[00:05:56] so this is like literally the manual this is literally the bible when it comes to learning
[00:06:02] git and you will sometimes not have a graphic interface to do your git management right you
[00:06:09] might not be a release manager or you might not be one of these kind of people but you definitely
[00:06:14] need to learn it so not only do you need to learn git but in my opinion you definitely need to learn
[00:06:18] that use the gh tool the github command line tool i can do things that with a graphic editor would
[00:06:24] have taken me 10 times as long and if you watch me i'm not going to show off right now but if you
[00:06:29] watch me or anybody who uses gh all the time to set up releases to to edit comments to to view uh
[00:06:35] existing prs to to to list all of this in fact there's things you can do with the gh tool that
[00:06:40] you cannot even do uh from the interactive browser sessions with github such as list all of your let
[00:06:47] let me show you one, GH repos, skill stack. So this is going to list all of the repos of skill
[00:06:54] stack. I cannot do this from the web interface, period. It's impossible. It's impossible because
[00:07:01] skill stack as an organization doesn't exist, but all of its repos do exist. And that's a separate
[00:07:05] video. But, but the point is, the answer is yes, you absolutely should learn it. Maybe, you know,
[00:07:12] if it's, if it's stopping from coding and you're, you're annoyed by it, maybe you should, you know,
[00:07:16] use your graphic thing for a while, eventually everyone should learn,
[00:07:23] must, I'm going to say must, must learn the Git command line.
[00:07:28] I mean, you just, there's just, there are just things you really cannot even do
[00:07:36] from even the best GUIs, GUI tool equivalents.
[00:07:44] And there's also, hey out here, Bob, there's also the idea that, you know, it's always plus learning the command line git properly from man git tutorial is literally, not literally,
[00:08:11] is, you know, the Bible and, and will remain true forever on anything.
[00:08:24] GUI, GUIs tend to come and go and change.
[00:08:30] So I think you should learn it.
[00:08:33] And I don't think that because, because I'm an old guy with a beard.
[00:08:35] I, I do think you should learn the terminal.
[00:08:38] I think it will definitely help you, you know, make progress and, you know, all those other things.
[00:08:46] Oh, I'm going to put here, by the way, you really should master GH as well, the GitHub command line utility, which is just amazing.
[00:09:01] It's absolutely amazing.
[00:09:02] So that's the quick, that's the short answer for that.
[00:09:05] If you have any questions, please let me know or leave them in the comments and all that jazz.
[00:09:09] I don't read comments on YouTube very much, but maybe somebody else will.
[00:09:12] It could help them out.
[00:09:13] Thank you.
