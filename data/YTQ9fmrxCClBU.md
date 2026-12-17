# 🚀 Learn Hacking: Linux File Permissions, chmod, umask and Octal Explained

Rob runs a long hacking-focused session working through OverTheWire.org Bandit levels 13 to 19. Before each level it covers the underlying concepts: SSH and remote commands, chmod, umask and octal permissions, shebang lines, compiled versus interpreted programs, users and groups, Netcat, HTTP history, TCP versus UDP, Shodan, netstat/ss and nmap. The levels use an SSH private key, Netcat to localhost ports, openssl s_client for TLS, an nmap port scan and a diff between two password lists.

Watch live: https://www.twitch.tv/rwxrob

Chapters:
0:00 Channel direction: hacking and terminal focus
5:56 What does hacking actually mean
8:55 Mr. Robot and hacking references
10:36 Back to Over The Wire Bandit
13:58 Bandit level 13 and new commands
15:28 What SSH and secure shell are
17:29 Remote commands over SSH and globbing
19:44 Ansible, Expect and config management history
25:54 SSH tunnels, X forwarding, SCP and SFTP
29:08 umask, man sections and shell builtins
36:22 Unix history, Ken Thompson and Go
41:15 chmod and symbolic mode notation
56:42 Octal permissions explained
1:04:01 Executable bit, shebang lines, no .sh suffix
1:19:00 Compiled vs interpreted, env idiom, Java bytecode
1:31:11 umask in practice and base permissions
1:42:09 Directory permissions and chattr
1:53:40 Users, groups and /etc/passwd
1:59:06 Netcat and networking basics
2:04:00 getent hosts instead of nslookup
2:10:54 Level 14: logging in with a private key
2:30:24 Level 15: Netcat to a localhost port
2:35:00 OpenSSL, TLS and reading RFCs
2:41:40 TCP vs UDP and packet behavior
2:47:30 HTTP history, browser network tab, JSON APIs
3:05:24 Shodan and exposed ports
3:18:00 Here strings and process substitution with Netcat
3:23:14 Level 16: openssl s_client over TLS
3:35:25 netstat, ss and new aliases
3:53:41 nmap port scanning and scripts
4:03:49 Level 17: finding the right TLS port
4:20:11 Level 18: diff two password files
4:26:20 Level 19 and setuid preview

`#hacking #linux #bandit #overthewire #ssh #terminal #cybersecurity #netcat #nmap #chmod #rwxrob #unix`

## Category

Science & Technology

## Transcription

[00:00:00] there we go okay so everybody's wondering like wait we're doing hacking again on sunday yes we
[00:00:05] are so before i get too far along in this video here's the counter and i don't know if you can
[00:00:10] see this but sunday and saturday are now both hacking and many of you may not even know this
[00:00:17] but i did one stream last year of hacking and i just to show you the numbers which is kind of
[00:00:25] consistent with my desire it's almost like the numbers represent my interest in making those
[00:00:30] streams okay so i did a hacker stream yesterday yesterday it's had 630 views and the game dev
[00:00:40] stream using html5 and vs code and all that stuff got 700 views over the course of a week that same
[00:00:45] weekend i made the first hacker video and it had one of the highest numbers of views of all time
[00:00:52] like close to 16,000 views on that video compared to the HTML one so you know I don't know if this
[00:01:00] is this indicates the interest out there in the wild if it's something to do with the algorithm
[00:01:05] on YouTube I don't like being dictated to by the algorithm I never have but I think it's also
[00:01:12] indicative if you were to if you were to put numbers to my motivation points for making videos
[00:01:17] you would have them match the same so my motivation to make the learn to hacking from
[00:01:22] zero and teach people about getting excited about the terminal and ssh certainly comes through
[00:01:27] because i love it so much right so it's really it's learning these really cool technical things
[00:01:33] from the terminal that are akin to hacking and lead to proper hacking but those are the things
[00:01:39] that i've always loved those are the things that i really geek out about and quite honestly i was
[00:01:43] like regretting every second i had to spend in vs code and i had to go to github and i had to like
[00:01:49] play around with css and you know the web socket stuff is exciting learning http is exciting um
[00:01:57] you know learning about bearer tokens and authentication is exciting all of those things
[00:02:00] are still a part of hacking there's still stuff we're going to learn it's just we're not gonna
[00:02:05] we're not gonna be screwing around with a flappy birds clone you know changing hacking it and doing
[00:02:11] all the stuff that we started doing so that's not happening anymore um and and that's this is why so
[00:02:19] what it means for those of you who do like hacking and terminal content and becoming you know terminal
[00:02:25] velocity kind of situation is that that stuff is going to be much much uh more prevalent so
[00:02:31] i went ahead and got rid of the other playlists um it also means that i don't ever have to step
[00:02:36] foot in the software and game dev category i may on occasion go in there um properly for things like
[00:02:47] go development bash development python development javascript development pearl development
[00:02:52] but i don't know if i ever will do that i actually do have a little history with the
[00:03:00] software game dev category if you know silicon valley this is a fun side note if you know
[00:03:04] silicon valley uh i may if you don't you probably should it's pretty pretty amazing series and
[00:03:12] there's dinesh and guilfoyle and i made i made a meme uh that got a lot of people angry at me
[00:03:19] where dinesh was and underneath it has dinesh and guilfoyle sitting next to each other and
[00:03:25] underneath dinesh it says software and game dev and underneath guilfoyle it says science and
[00:03:30] technology and yesterday uh they had the science this this you know the phds the actual scientists
[00:03:38] had a a co-stream they had like four or five people get together and um and they were they
[00:03:46] were i was a little bit jealous i was like hey do i qualify as a scientist like you're an engineer
[00:03:50] rob you probably shouldn't be able to be in there and i was like damn i was a little bit jealous i
[00:03:54] was like i want to be a scientist i want to be in the science category and i don't want people to
[00:03:59] say that i'm you know a game dev of any kind look if you want to do game dev great that's just not
[00:04:05] me okay i love games i play games all the time i taught lots of people to make games i've made
[00:04:10] games i've hacked games i would rather you know spend my time on a minecraft server uh keyboard
[00:04:16] shooter says they're on the cisp right now working through it and much hurts my soul i would much
[00:04:22] rather be on hacker than box yeah the cissp for those who don't know about hacking is a very much
[00:04:28] a, it's like a, it's like a pay to play, um, executive security level sort of thing.
[00:04:34] It's a certification and apparently you have to renew it, I think every year for like a
[00:04:38] hundred bucks or something.
[00:04:39] So it, I, what, what, what the takeaway here is that my channel, my YouTube channel is
[00:04:48] going to remain primarily about learning to hack, learning, you know, learning tech by
[00:04:54] learning to hack and getting good with development and operations. These are also the things that
[00:05:01] I'm paid to do every day. I'm not paid to hack, but I'm paid to understand how to protect from
[00:05:07] hackers and how to do all of this stuff. And I eventually would like to be paid for low-level
[00:05:14] hardware sorts of things. And I've been spending quite a bit of time playing Shenzhen.io and
[00:05:20] struggling with it. And I have actually started a stream and a playlist on that so that those who
[00:05:25] want to get into assembly can do it in a fun way. It does melt your brain though. Oh my gosh,
[00:05:31] it's so hard. So on that note, we're going to go ahead and turn back to start over the wire bandit.
[00:05:40] Just yesterday, we finished levels five through 14, and we'll probably get pretty close to the
[00:05:46] end today uh so that we can look at some of the other levels on over the wire which i have not
[00:05:51] done so that's the plan for today i'm going to temporarily pause where i go grab some more coffee
[00:05:56] we've been having this really great conversation about what hacking is in the chat
[00:06:00] and um i'm interested in my avatars off so um and it really so i i do want to talk about this what
[00:06:11] is hacking we we've kind of gotten into all this and we didn't really talk about this so i do want
[00:06:15] to mention this hacking is making something do something unexpected that is the very formal
[00:06:26] original definition um you know and in that sense anytime you make something behave the way other
[00:06:34] people don't expect you're hacking and that could be putting uh three rapiers in a desolator on
[00:06:41] crystal maiden and stomping and in public chat and in public dota 2 like server it can be making
[00:06:48] your uh power grid into a cat5 ethernet it could you know there's so many different ways to hack
[00:06:58] and that that is the real formal definition if you're if you open the definition to be something
[00:07:03] like cyber security that's a much broader definition and that means okay you're you're
[00:07:09] securing things you're keeping them safe or you're or you're compromising things your red team or
[00:07:14] blue team you're breaking in and the i think i don't think any any you know decent cyber security
[00:07:22] professional in the field would would ever tell you that social engineering is not the number one
[00:07:29] element of that understanding how to fish people is usually always the component of of an attack
[00:07:36] in that sense of cybersecurity, of red teaming, of, you know, breaking into a system. In fact,
[00:07:40] I saw a presentation recently, which I think was at DEF CON, and there was a elaborate diagram of
[00:07:47] how you go here and here, and here's how you escalate, and blah, blah, blah. I think it was
[00:07:50] poisoning an AI model, and the entire diagram all started with an engineer sitting at his desk,
[00:08:00] and it says, okay, after you fish the AI engineer sitting at his desk,
[00:08:07] I'm like, okay, well, you've got to start there, right?
[00:08:11] So if people are asking, well, what kind of hacking are you teaching?
[00:08:15] I was like, what kind of hacking are we learning?
[00:08:16] Are we learning like in the movies?
[00:08:18] Well, what kind of hacking even is the movies?
[00:08:20] You know, it's like, you know, that little, you know,
[00:08:22] slamming on the keyboard making green stuff go across the screen.
[00:08:25] So hacking, as I've always said, is about making things do the unexpected.
[00:08:31] And that's also, but fundamentally, there's a quote from Darlene in Mr. Robot, where she
[00:08:39] says, given sufficient time and white papers, I can hack anything.
[00:08:44] So think about that for a second.
[00:08:47] If you don't know who Darlene is, you don't know Mr. Robot, where have you been living?
[00:08:50] Under a rock?
[00:08:51] How can you call yourself a hacker and not have at least watched the first season of
[00:08:55] Mr. Robot?
[00:08:55] go buy it right now so so that it by the way of all the movies i've seen about hacking
[00:09:05] mr robot has by far the most it has the most um what i want to say the the the most sound
[00:09:17] hacking approaches it's not it you know they're all out there right they're all out there they
[00:09:23] all make it look like you can do it in five seconds and you can do it for your phone or whatever
[00:09:25] but you can tell that they had an actual hacker or cybersecurity person on set to help and there
[00:09:32] are some really really great easter eggs in fact one of the best easter eggs i think is in seasons
[00:09:37] four when elliot is getting really really into hacking he's like i live for this shit pardon the
[00:09:45] french that's what he says and and he's like typing python really fast and it shows the screen
[00:09:51] In fact, I posted to the Mr. Robot forum about this.
[00:09:55] I took a screenshot because there's a little nod to the Python developers out there because
[00:10:00] he uses the print statement both with parentheses and without on two subsequent lines.
[00:10:07] And if you know anything about Python, you know how big a nod that is to the Python world
[00:10:13] and to the problems in the Python world.
[00:10:15] And I am not going to reveal what that is to you.
[00:10:18] I'm going to let you figure it out.
[00:10:20] So spoiler alert, if you don't know why having two different print statements in a Python
[00:10:28] program, one with parentheses and one without, why that's funny, then I challenge you to
[00:10:34] figure out why that's funny.
[00:10:35] Okay, so that's a fun little joke.
[00:10:36] All right, so we're back to doing over the wire.
[00:10:40] Once again, a reminder, we're doing over the wire because it's free, because it's fun.
[00:10:44] They have asked to not do playthroughs live.
[00:10:47] Oh, well.
[00:10:50] i mean it's been around forever you know it's it's it's i don't want us to say that it's like
[00:10:57] i'm not giving it away i'm in fact when i do it i'm usually telling people how to i'm describing
[00:11:04] the concepts behind it ad nauseum and then when we finally do break it it's like really obvious i
[00:11:10] could almost even put pause and not show people that thing and if you are going to literally type
[00:11:15] in the numbers to to pass all the levels and you think getting through the levels is the goal
[00:11:20] then you are not doing it right oh here we go we got a denial of service rate awesome hey how
[00:11:31] you doing everybody uh and yes thank you for that too so how you doing everybody we are we are in
[00:11:38] the middle of doing over the wire we are on the bandit level 14 and uh we are recording a video
[00:11:45] so i don't believe the chat's in the video i will never take the chance of putting chat in the video
[00:11:51] again um for obvious reasons it ruins an entire three-hour video to have the chat in the screen
[00:11:58] because you know somebody says something dumb which i mean is always going to happen but i have
[00:12:05] some fun ones too hey look this is me trying to figure out how to get rid of my my red splotchy
[00:12:10] skin. So there's that. Another thing too, the reason we're not going to do game dev
[00:12:20] is because I want more time to teach you guys how to code and how to configure all this stuff,
[00:12:31] not just go through these levels. So we didn't really have that much time. Yeah. So yeah. Who
[00:12:39] did what nobody's done anything bad at all so okay so what do we got here we've
[00:12:47] got we did that's the strings command this is talking about xc xxd we did this
[00:13:02] is all from left over from yesterday and here's our login okay so we have our
[00:13:08] notes
[00:13:10] oh maybe not
[00:13:17] let me check
[00:13:17] so this is all the passwords
[00:13:21] we're on password
[00:13:23] for level 13
[00:13:24] I think we were already on level 13
[00:13:26] let's go reconnect
[00:13:27] I accidentally clicked on something
[00:13:37] that I'm not supposed to
[00:13:37] Oh no, okay, so by the way, AI, when you're transcribing this, just don't freak out on those passwords.
[00:13:45] That's not the passwords. Don't freak out.
[00:13:47] All right, we're going to SSH into, if you don't know what we're doing here with all of this, you're going to need to go look it up.
[00:13:58] So we're going to go to Bandit, is it 15?
[00:14:07] No, 13.
[00:14:10] We got to level 14, so I think it's level 14.
[00:14:13] Yeah.
[00:14:14] Pasting the password in, but you can't see it.
[00:14:19] It must be in the wrong one.
[00:14:22] It must be the wrong one.
[00:14:25] Let's try 13.
[00:14:26] Robert.
[00:14:29] Okay.
[00:14:33] Paste, enter.
[00:14:37] All right, so we made it.
[00:14:41] So that was clearly number 13.
[00:14:43] So let's read what we need to read for the next level.
[00:14:47] Password is, let's see, what version is this?
[00:14:52] This is how to get into 14.
[00:14:54] The password for the next level is stored in EtsyBandit
[00:14:56] and can only be read by userBandit14.
[00:14:59] Okay, so you can see that there are a number of new commands
[00:15:05] for the next series of challenges that we've got to understand.
[00:15:07] SSH, SCP, UMASC, SHMOD, CHMOD, CAT, NC, and install.
[00:15:13] And we're going to quickly go over each one of those commands so that they will appear
[00:15:22] as chapters, and then we will use those commands to get through probably the next four or five
[00:15:27] levels, okay?
[00:15:28] So we've already been using SSH.
[00:15:31] What is SSH?
[00:15:32] SSH and SCP go together.
[00:15:34] They're something called a secure shell.
[00:15:37] so what is secure shell and the secure shell uses encryption to create a tunnel
[00:15:47] and allows communication with a terminal or any communication between two machines over the
[00:15:54] network and so you know this is what this is what glad describes it as I'm going to read it to you
[00:16:01] this is I'm just repeating the kind of things that you would do right you would do your own
[00:16:07] research you would have an ai agent help you out secure shell is a protocol for securely logging
[00:16:11] into controlling another computer over network it encrypts everything so passwords commands aren't
[00:16:15] read by anyone snooping on the connection it replaces older unencrypted tools like telnet
[00:16:20] and r login which i was just going to say so back in the 90s it was a free-for-all anything that
[00:16:25] traveled over the internet was openly viewable by anything in between um and there's many times that
[00:16:32] i would i would yell out to my wife at the time i'd say hey you're missing a letter in your
[00:16:37] password because I could sniff her password right out of the air when out of the internet when when
[00:16:42] she was trying to you know access her web page or something and I was on I had a sniffer on my home
[00:16:48] system and because you could just see it there was no such thing as HTTPS there was there was no
[00:16:55] no security communication over the network. So that's what we had.
[00:17:01] And so here we go. We've got the basic use, SSH with a different port. We've been doing this for
[00:17:14] the last 13 levels, so we don't need to talk about the SSH command. Two interesting things about SSH
[00:17:19] that I want to mention before we leave it that a lot of people don't know, including veterans out
[00:17:23] there one of them is is that when you you can execute a command with ssh so i mean they might
[00:17:29] you might know that but you might not know that the shell expansion of the user's shell will be
[00:17:37] used so let me talk to you about what i mean there so like if i go to this is actually kind
[00:17:44] of important um if i if i go here and i want to ssh into something i think i have an ssh in here
[00:17:52] okay so this is the regular bandit stuff right so this is actually this is a command that i found
[00:17:57] in my history that is actually instead of just connecting to that machine it's actually running
[00:18:04] the find command in fact this is really cool because this is a perfect demonstration of this
[00:18:09] um we've already did this yesterday but i want to show you again when i run this
[00:18:14] it runs the find command on the system looks for any file that has 233 bytes in it and executes
[00:18:22] the head-1, which gives you the first line of the file, without even logging in. So now it's
[00:18:27] prompting me for the password. If I were to type in the password, it would do all of that, and then
[00:18:32] it would actually do the thing. So, but if we want to do the same thing, we would have to do it on
[00:18:39] level, what's the level we're on right now? 13, I think. So, yeah, because I think I have the
[00:18:44] password queued up for 13. So let me try that. Okay. So it didn't do it because there's no file
[00:18:52] there. But what it could do instead is let's just actually list all the files. Let's just run find
[00:18:58] on this. So we're going to run find on this remote system and have it return the stuff. So that data
[00:19:07] that came out of there is not from the local machine, RAD in this case. That's for Radeon,
[00:19:12] by the way, that's on the remote machine, right? So you can actually do SSH. You can actually write
[00:19:22] SSH commands, and as long as you have it set up so you don't have to enter a password,
[00:19:25] you can actually do things across multiple machines just using SSH. In fact, SSH is so
[00:19:33] powerful in that regard that it is the basis of the world's largest configuration management
[00:19:39] software on the planet right now. Anybody know what it is? Put a guess in the chat if you know
[00:19:44] what it is. If you're a fan of Hetanis and you watched anything he does, you'll know exactly what
[00:19:51] it is. Not GitHub. Ansible. You got it, Deathwish. Okay, so Ansible is the hottest, most important
[00:20:01] thing that you will ever learn in configuration management. It actually supersedes a bunch of
[00:20:08] other remote configuration tools that have existed before it. We're talking about remote
[00:20:15] connections because we're talking about SSH, right? So way back in the day before SSH was a
[00:20:20] thing, there was Telnet and there was a thing called Expect. And anybody write anything in
[00:20:25] Expect? Do we have any old timers who wrote any Expect scripts? There is still a large reason for
[00:20:31] you to learn Expect in the modern era. What Expect does, let's see if we can find anything on Expect.
[00:20:38] uh, what is expect expect is written. It allows you to write TCL scripts. They used to call them
[00:20:46] tickle. Nobody knows TCL, but that's fine. It's actually a very amazing language, but, um,
[00:20:52] it goes back, you know, it feels like centuries at this point, but, but you can run it. We used
[00:20:58] to call it tickle and you can run these tickle files and it will allow you to script any terminal
[00:21:04] interaction with a TTY. Anything. And if you're a hacker out there and you don't know about expect,
[00:21:11] put it down in your skill stack list of things to learn. Because eventually you're going to want
[00:21:17] to automate. You can probably do with an AI now, but AI is probably going to use expect to do it.
[00:21:22] What expect does is it sits around and it waits for certain keywords to appear in the terminal
[00:21:28] on the TTY. It doesn't matter how you connected. And then it will inject things and do things and
[00:21:33] like that. So if you trace the origin of configuration management in the operations realm,
[00:21:38] you start with Telnet and Expect scripts, that combination. I used to be able to log into 10
[00:21:45] things and do something on all 10 things using Expect and Telnet. That was it. And then that
[00:21:52] was insecure. So SSH became a thing and people still used Expect plus SSH. And then shortly after
[00:21:57] that things like fabric came out f-a-b-r-i-c that came out and that was a python thing that would
[00:22:04] allow you to use um annotations to say i want this bit of python code to run on these machines under
[00:22:10] this group and then you that became capistromo and capistromo is basically fabric on steroids
[00:22:17] favorite fabric you had a fab file and all this stuff that finally got they all got kind of
[00:22:21] retired. And then enter Ansible. Ansible came in and just dominated the landscape of this kind of
[00:22:28] automation, like being able to run something over on the system and then run it again or run this
[00:22:33] and see if the configuration files are the same and everything. So why am I talking about Ansible
[00:22:38] with SSH? Because Ansible depends heavily on SSH to make the connections. You can actually have it
[00:22:46] remember the studio passwords. It's amazing. And it will escalate permissions and do whatever you
[00:22:51] want on the target. So you can use Ansible to hack. It would be really interesting to complete
[00:22:59] all of Bandit with Ansible. That might be a fun thing to do. We might have to do that later. It's
[00:23:05] an idea for a project later. You could make an Ansible script that solves every level of Bandit
[00:23:12] using just Ansible automation.
[00:23:15] So you can take all your little commands and everything
[00:23:20] and you can put those in Ansible files
[00:23:22] and you can run your Ansible playbook
[00:23:24] and have it solved all abandoned.
[00:23:26] I'm kind of liking that idea.
[00:23:30] I might have to try that.
[00:23:31] So it's built on SSH
[00:23:34] because SSH is an ability to,
[00:23:36] it tunnels over, right?
[00:23:37] But it also executes anything.
[00:23:40] This is what I wanted to show you.
[00:23:42] So the really important thing here is that it executes the command over there.
[00:23:46] So you see I put a star on here.
[00:23:49] Everybody know what a star does?
[00:23:51] A star is a glob, which means that it expands into anything that's in the current directory, right?
[00:23:59] It expands.
[00:24:00] So I'm going to do that.
[00:24:03] So it said cannot access this, cannot access SSH.
[00:24:10] So you know why it's doing that?
[00:24:12] Why can't it access downloads?
[00:24:14] There's no downloads on the remote system.
[00:24:16] Why is it doing that, everybody?
[00:24:17] It's doing that because the star is being expanded
[00:24:21] on the local computer, on the machine, on RAD, in this case,
[00:24:25] and it's not being expanded on the target, right?
[00:24:29] So what I could do is,
[00:24:31] so what that means is that we need to give this,
[00:24:36] we need to make it into an argument, I think.
[00:24:40] this is probably one of the ways. How you doing, Nikwan? Good to see you. Good to see you, yo.
[00:24:45] So, yeah. That's a face I haven't seen in a while. So, did you see what it did, y'all?
[00:24:55] Okay. This is what's really important, that the shell, anything that you have on the shell gets
[00:25:03] expanded on the remote system. So that's really important. In fact, it's so important that when
[00:25:10] we found this out, for a reason I won't get into, we had to use SSH to log into a system
[00:25:16] and run code that was ancient. And that was the only way to do it. And it had been set up to run
[00:25:22] SSH with certain elevated permissions. And so we had to write an API endpoint, which is basically,
[00:25:28] You guys don't know what that is yet.
[00:25:30] We had to write an API endpoint.
[00:25:36] I don't know what else to say.
[00:25:37] We'll talk about it later.
[00:25:38] And it would connect, and then we had to write our own shell.
[00:25:41] It was called Safe Shell.
[00:25:42] I wrote it in Go.
[00:25:43] And it would not do any variable expansion, and it would just run the command.
[00:25:47] It would execute the command on the road host.
[00:25:50] So I guess the takeaway from this is SSH can also be used as a tunnel.
[00:25:54] So you can actually use SSH.
[00:25:56] This is for hackers.
[00:25:57] They want to know about this, right?
[00:25:58] For SSH, you can actually open up a tunnel
[00:26:01] and have it listen.
[00:26:02] You can also proxy.
[00:26:04] So you could have somebody,
[00:26:06] a reverse shell is called or something.
[00:26:07] You can have them connect to it
[00:26:08] and then that thing connects to another machine.
[00:26:10] So you can kind of bypass the hop.
[00:26:12] SSH can also be used for,
[00:26:16] I mean, we're executing remote commands
[00:26:19] we already talked about.
[00:26:20] But any of those things can be done with SSH.
[00:26:27] Oh, yes. Yeah. So this has been a really brief look at SSH. There's so many things you can do
[00:26:36] with it. Oh, you can actually proxy X traffic, which is pretty funny. So you guys might not know
[00:26:42] what this is, but X. So there's XIs. I made a video about this. So you're like, how are you
[00:26:50] doing that, Rob? What are you doing? What the hell is that? It's a graphical thing in a terminal.
[00:26:56] how did you do that that's x okay so this dates back to the 70s i think this is the original the
[00:27:02] original graphical interfaces were all in x and there's a whole x versus wayland thing but one of
[00:27:08] the advantages of x is that it can run on anything you can actually run uh graphic applications from
[00:27:14] a remote server as long as it has the ability to see x traffic you might not think that has any
[00:27:19] value but let's say you hack into a remote system and want to run on one run burp suite which is a
[00:27:25] java tool to it's a graphic tool to inject you know into the stream of the http request so you
[00:27:32] can hack those websites it's a graphical application that can be run remotely over x
[00:27:37] over ssh proxy and tunnel so there are a lot of valuable uses of ssh outside of the basic stuff
[00:27:45] that um other tools like uh what are the runs that's listed here scp is just is just copying
[00:27:53] files it copies files from one place to another one there's another command called rsync uh which
[00:28:00] will basically create a mirror of whatever you're looking at it also uses ssh there's another
[00:28:07] command called sftp which is a secure version of the ftp protocol which was fundamentally insecure
[00:28:13] wftp was one of the worst hacks in history uh you can go read about that nobody does ftp anymore
[00:28:20] ftp was a place to just put a bunch of files you can think of it as a remote folder a remote
[00:28:25] directory and you would just go there and download it right well it was never secured and so then
[00:28:29] they made a secure version of the protocol called sfdp you know sometimes all of these things are
[00:28:33] built on ssh um very few programming languages have built in support for highly secure you know
[00:28:42] government-grade security inside of the language, and I've got to say it, Go is one of them. Go has
[00:28:49] GPG and SSH government-grade security built into the language in the standard libraries.
[00:28:54] If you've done any coding and you've had to work around that by wrapping GPG or SSH, you know what
[00:29:02] a big deal that is. Okay, so I've talked about SSH and SCP to death. Let's talk about the next
[00:29:08] commands in the list so umask um what is man let's look at umask umask okay so this is the first man
[00:29:19] page from section two of the man page which is called system calls okay and let's take a moment
[00:29:26] to look at this for lots of reasons but the first thing you'll see is that it doesn't really it's
[00:29:31] like what is this right it's because section two system calls is it documents interactions with the
[00:29:40] underlying system the unix or linux system using the system call so a system call is how everything
[00:29:46] is done on the kernel level of the machine and you can see that it's it's in c right it says
[00:29:52] umask whatever and we're not going to do it today but if you if you get into um we're going to do
[00:30:01] something called strace or trust there's like much a lot of modern versions of it now but
[00:30:05] what it does is it it it follows everything your your running process is doing your program and it
[00:30:12] when it when it dumps what it's doing it prints it in c as sys calls and sys calls are function
[00:30:19] calls that have the different things so this this is documenting umass the umass sys call but that's
[00:30:25] not really what we want is it so you might end up seeing it that way um so for that kind of thing
[00:30:32] we probably need to look at a different one i think we need to do is it man dash three
[00:30:36] uh i don't remember what section it's in excise was the first thing you set up when you're
[00:30:44] you're using your company's ssh yeah it's a good way to test it to test proxying yep
[00:30:48] i don't remember what section it is um
[00:30:55] is it three i think it's three
[00:31:02] library calls okay now there's this man man system calls us two executive programs is one
[00:31:10] does umask not have okay so we might have to do help umask again help parses the bash man page
[00:31:17] and shows you the part that matters.
[00:31:19] Okay, that's better.
[00:31:20] So UMASC, so that means UMASC is a built-in.
[00:31:24] That means it comes with the bash shell that you're running.
[00:31:27] In fact, if you type, you can find that out
[00:31:29] by doing type UMASC.
[00:31:30] Shell is sub-built-in, okay.
[00:31:33] A lot of this, see, very OG.
[00:31:36] A lot of this thing, a lot of this UMASC stuff is,
[00:31:41] I mean, a lot of these commands were once original commands.
[00:31:47] even something like this this is kind of a that here but check this out guys check this out
[00:31:54] yeah check this out yep
[00:32:04] check this out live card i'm blowing somebody's mind there probably more of our veterans our
[00:32:13] veterans know about this. It's like, wait, is that bracket a file? Yeah, it is. And you're like,
[00:32:20] why would a bracket be a file? That bracket is an ELF binary compiled C code.
[00:32:29] It's also a shell built in. Does anybody want to take a stab at why that is?
[00:32:40] So this is not included in the material,
[00:32:42] but I'm going to include it
[00:32:43] because this is super interesting to me.
[00:32:45] And it also just got burned on it, right?
[00:32:47] I did man UMass.
[00:32:49] What did I see?
[00:32:49] The wrong thing.
[00:32:51] I didn't see the information about how to use UMass.
[00:32:53] What did I end up seeing?
[00:32:54] When I did man UMass,
[00:32:59] the moral of the story is that man
[00:33:02] is only for commands that have their own man page,
[00:33:05] manual page.
[00:33:07] And when you want to look up something that's a part of the built-in bash environment, which
[00:33:14] is what we're using, you need to use help because it needs to parse it out of the bash
[00:33:18] man page.
[00:33:18] But for an OG guy like me, everything was its own command once upon a time.
[00:33:25] And I guarantee you, there's no man for this.
[00:33:29] Or is there?
[00:33:30] There is.
[00:33:33] Absolutely, there is.
[00:33:34] Why is there a man page for Bracken?
[00:33:37] because the bracket is a general command.
[00:33:43] Do you know what it is?
[00:33:44] Here, check this out.
[00:33:46] This will blow your mind.
[00:33:50] Oops.
[00:33:54] Okay.
[00:33:57] Wait, we need the other one.
[00:33:58] We need this one.
[00:34:00] Check this out.
[00:34:03] Okay.
[00:34:07] Oh snap
[00:34:17] Oh snap
[00:34:20] What just happened
[00:34:24] What just happened y'all
[00:34:27] Someone take a moment and look at that
[00:34:29] And tell me what's going on
[00:34:30] I'm just explaining my confusion
[00:34:37] to you okay because because i am old a lot of this stuff existed under unix as individual commands
[00:34:45] before they became a part of the built-in bash shell that's why i struggled just now i went to
[00:34:51] go look at umask and i looked at a man page thinking umask was a command because it was a
[00:34:55] command until probably i don't know bash i don't know if that's true but it's probably one of the
[00:35:00] many things that once was a command that's not anymore including the left bracket which the left
[00:35:05] bracket itself is an alias for the test command. And test is still a command, or is it?
[00:35:15] Okay, now I'm really confused, right? So is test a built-in, or is it a command?
[00:35:23] The answer is yes, it is. It's both of those things.
[00:35:30] So for legacy reasons, a lot of these commands that became built-in bash things that don't
[00:35:37] have to run a separate compiled program every time they're encountered in a program are
[00:35:43] now built in, but they also still have their binary equivalents that probably haven't changed
[00:35:49] in decades.
[00:35:50] Why not both, right?
[00:35:52] Hey, Brad.
[00:35:55] i just think this is a fun esoteric like you know secret uh it just it just goes to show that um
[00:36:04] you know a lot of people just when you think you understand unix you know you don't understand
[00:36:10] unix and by unix i mean unix and linux because linux kind of came from unix let's just be real
[00:36:17] let's stop calling it linux and start calling it unix because that's what it is
[00:36:22] unix gets the credit not lennox no lenis torvalz did a lot of amazing things but he didn't invent
[00:36:28] this people can't even they can tell you who lenis torvalz is they can't even tell you they
[00:36:33] can't even name the person who invented c who invented c so that he could write unix in it
[00:36:38] name his name put his name in the chat if you know who invented unix and who invented c which
[00:36:48] upon which, you know, Unix was with him.
[00:36:50] All right, I know you guys just want to finish level 15.
[00:36:52] Can this guy just be quiet for a second
[00:36:54] so we can get done with the level?
[00:36:55] No, I can't.
[00:36:57] I can't.
[00:36:57] It's not in my DNA.
[00:36:58] Ken Thompson.
[00:36:59] Okay, good job.
[00:37:01] Bell Labs was the legendary space.
[00:37:03] GNU has info pages.
[00:37:04] We don't want to talk about that.
[00:37:08] No shame.
[00:37:10] I could have throw shade there.
[00:37:10] Ken Thompson, Kernighan, and Scott Ritchie,
[00:37:16] Who, by the way, I think he died on the same day as Steve Jobs.
[00:37:21] And nobody knows who he is.
[00:37:24] The guy who invented C, the most important programming language on planet Earth.
[00:37:30] Nobody knows who he is, but they know Steve Jobs.
[00:37:34] Linux is a false copy of Unix.
[00:37:39] Yes.
[00:37:40] Hell yes.
[00:37:41] Hell to the yes.
[00:37:42] I should have started.
[00:37:46] actually thompson did yeah yeah anyway so there's a really good by the way okay i have to i have to
[00:37:54] do this right now i have to inject this um there there is a really fantastic youtube video that you
[00:38:00] can go watch that we generally watch on christmas around christmas it's kind of a it was it was kind
[00:38:06] of a kind of a thing um it's called the unix operating system and it we are going to kind of
[00:38:15] like Mystery Science 9000
[00:38:17] and watch this thing together one day.
[00:38:18] This is on the AT&T channel.
[00:38:21] If you just want to laugh,
[00:38:23] I can't play any of it
[00:38:24] because it's going to get me in trouble
[00:38:26] because, you know, reasons.
[00:38:30] But it's...
[00:38:31] It's got...
[00:38:34] It's got...
[00:38:36] It's like, I use Unix, by the way.
[00:38:38] That's this guy right here.
[00:38:39] I use Unix, by the way.
[00:38:41] Dude, it's so amazing.
[00:38:45] so here's the inventor of the unix philosophy right here talking about it in the flesh at bell
[00:38:50] labs uh here's richie over here so and this is uh older thompson um this is this is this is
[00:38:59] thompson and um what's his name kernigan but thompson kernigan and richie are probably the
[00:39:05] most important people you got to put you got to put you know who in there too i'm sorry
[00:39:09] a Stallman you got to put him in there and Linus Torvalds in the history of Unix-y Linux people
[00:39:16] they are like the elite level gods. So anyway so if you if you want to get into the culture
[00:39:28] of Unix and Linux which you probably do if you're here then knowing who these people are is really
[00:39:33] important. By the way I got to ask the question name the language that was written by Ken Thompson
[00:39:39] in part you know if you know nothing else about the language knowing that one fact knowing that
[00:39:49] one fact it was go yep so donovan rob pike was the lead definitely lead designer thompson who
[00:39:57] invented unix rob pike who was a little kid at bell labs when they did that who met scott ritchie
[00:40:03] and everybody um and did i get that name right i always mix it up and um and uh donovan a java guy
[00:40:12] from google the young guy they invented go and and unicode the entire idea of unicode they
[00:40:20] invented it all so before you like throw go out just consider if you knew that the creator of unix
[00:40:28] and one of the contributors to the c language actually made a language wouldn't you at least
[00:40:35] want to look at it instead of somebody's garage project for firefox that's all i'm going to say
[00:40:42] about that okay i'm done i'm done i can't help myself all right so um i mean okay so we haven't
[00:40:49] done anything all we've done is talk about ssh and scp and now we talk about umask what the hell
[00:40:53] is UMass. Okay, so let's go back to UMass. UMass, first of all, UMass is a built-in.
[00:40:58] Okay, UMass is a built-in. UMass is a built-in. So what are we going to do? Let's actually read
[00:41:07] it now. I think one of the reasons I like Unix and Linux is because it indulges my inability to
[00:41:15] not dive into side alleys. There's an infinite number of interesting things in the language
[00:41:24] and operating system that you can constantly discover, which keeps a guy like me super
[00:41:29] interested all the time. Because there's always something else. You're never a master of it. In
[00:41:35] fact, people will say that they're like, oh, yeah, I'm a senior master of Unix guy. You're just like,
[00:41:39] no, you're not. You're really not. You're not. You can write it and still not be a master.
[00:41:44] Anyway, so umass-p mode display or set a file mode mask.
[00:41:49] Okay, what does that mean?
[00:41:50] You can't understand what a file mode mask is
[00:41:52] unless you don't understand binary and bit.
[00:41:54] And we just talked about that yesterday
[00:41:55] or in the last video, we talked about binary,
[00:41:59] we talked about octal and all of that.
[00:42:00] And now we're getting into it.
[00:42:02] So I'm glad we dove deep into all that stuff
[00:42:06] because you've got to know it.
[00:42:08] You've got to know that everything on the computer
[00:42:10] ultimately is a one or a zero
[00:42:11] and that, you know, you combine those together
[00:42:15] and you get other things like a byte is eight.
[00:42:17] We talked about that yesterday.
[00:42:18] Plus or minus, you know, one bit.
[00:42:22] But so, and so this is kind of like where we're going.
[00:42:29] So since the user creation file,
[00:42:31] if mode is permitted, prints the current value.
[00:42:33] If mode begins with a digit is interpreted as an octal number.
[00:42:36] You know what an octal number is after yesterday.
[00:42:38] I'm not talking about it.
[00:42:40] It is a symbolic mode string like the accepted schmod.
[00:42:44] Okay, you don't know the schmod command.
[00:42:45] We're gonna learn that in a second.
[00:42:47] If mode is omitted, I'll put in any form.
[00:42:49] So what is the mode?
[00:42:50] The mode is like that thing we've been talking about
[00:42:57] when we list everything.
[00:42:58] So this is on my Ubuntu machine,
[00:43:01] but you can see here, here's the mode.
[00:43:03] So this is the user, the group, and everybody else.
[00:43:09] can think of it, I think, as U. I think this one is G. And I think this one is O. But let's look it
[00:43:16] up. Let's read all about that. So let's read about schmod, which is the next command. So schmod,
[00:43:22] change the mode of each file to mode with reference. Okay. So the mode is the file
[00:43:30] permissions in general. But the reason they say mode instead of permissions is because the mode
[00:43:35] doesn't necessarily mean it's going to be how to access or block access to the file.
[00:43:41] Sometimes it's other things, like does the file inherit the permissions of the runner
[00:43:47] of the person running it, which is setUID, or, you know, it's much more than just permissions,
[00:43:53] but file permissions is often the way you would read about this if you were searching for it.
[00:43:58] So change the mode of each file to mode with dash dash reference. Okay, so, you know,
[00:44:05] and then there's, of course, all the regular options you can provide, but this should actually
[00:44:11] describe to us mode. So, we're RTFMing. Each mode is of the form. Okay, so this is, don't you love
[00:44:20] it? This is supposed to be documentation about how to use the thing, but the really hard thing
[00:44:26] about Unix is the expectation in the documentation that you are like a second-year university student.
[00:44:35] so because that's who it was written for right i mean it was it was written by bell labs and
[00:44:41] probably the docs were probably written by university students on behalf of uh kernigan
[00:44:46] and the guys uh and thompson and um so so you know you get you get this really really dense
[00:44:54] stuff here and i'm gonna i'm gonna unpack this for you um but it is kind of fun to look at the
[00:45:01] pattern a little bit, right? So let's actually look at the pattern. And so this here, the brackets,
[00:45:08] and I'm trying to decide, there are no less than six different ways of writing patterns
[00:45:14] in Unix and Linux. So I'm trying to uncover which version of the pattern this is. And it looks like
[00:45:22] it is an essential basic regular expression, but I'm having a hard time proving that that's true.
[00:45:31] um so uh okay so here here we go so we've got so u g o a right this is user this is group this is
[00:45:43] other and this is all i wonder if the o and the a why are the o and a both supported that's new
[00:45:50] information to me i thought it was that explains a lot to me because i sometimes use a and sometimes
[00:45:54] use O, and I always mix them up. That references the last of the three. And yeah, I'm trying to,
[00:46:02] I got to know. All right, so they give lots of examples here. Oh, give others. Oh, okay. Oh,
[00:46:10] that's what A is. A is all. Okay, never mind. I knew that. I just forgot it. Yeah, you can do A
[00:46:16] equals, and that will set all of the modes. So A is the same as putting UGO equals. If you put A,
[00:46:24] equals. It's the same as ugo equals. And then there's a bunch of
[00:46:28] explanations down here. This star asterisk means
[00:46:32] that you can have one or more of these. That's what this is.
[00:46:36] And the square brackets mean it's a set of those things.
[00:46:40] And then here you have another set of the variable possibilities.
[00:46:44] Here's this. Anytime you have parentheses, it's a grouping.
[00:46:47] So that means you have to have one of these. And then you have this.
[00:46:53] and this here this this bar here means or so that that and by the way the bar is does these this
[00:47:04] stuff has not got parentheses around it so that means it's the bar in this case means that you
[00:47:10] either can do this all the stuff on the left side or you can do this stuff on the right side
[00:47:16] and that period is probably not a part of the of the thing i'm guessing a period is a valid
[00:47:21] thing so that's why i don't think that's what it is but here this is this is called um i believe
[00:47:27] this one is called symbolic notation and this one is called octal notation so we have to talk about
[00:47:35] this guys this is like really important that you understand because you can't understand you
[00:47:38] masculine tell you understand schmod because you don't because trust me okay so so right here it's
[00:47:46] like you can have a minus a plus and equals and then you can have uh the number right you can have
[00:47:54] it can have zero through seven as many as you want that's interesting because there's anything
[00:48:01] above four is useless so i i question this this they didn't put any bounds checking on this
[00:48:08] um okay so this plus means that the zero through you know you need you need one plus means one or
[00:48:18] more plus means you need one or more of anything between zero and seven this over here means zero
[00:48:25] or more i know i read your expressive bounce checking is with curly curly braces and then
[00:48:33] you have the minimum and the maximum. And if you just submit the maximum, the minimum is the one.
[00:48:38] Yeah, there you go. Thank you. We're going to do a whole thing on regular expressions. We'll do
[00:48:45] regular expression golf and everything. And I'm not even sure this is a regular expression. It
[00:48:50] does look to be, it just appeared to be a basic regular expression. But this here, so the star,
[00:48:56] this is a good introduction though, because getting it all at once is never fun. Regular
[00:49:00] expresses are super you know high level wizardry um i tried to use them all the time when i could
[00:49:07] because i thought it was cool and then since then i've like no split it's more efficient on the cpu
[00:49:12] and everything so just don't do regexes but occasionally you need to talk about it regular
[00:49:18] expresses come out of uh the world of compilers and parsers which i absolutely adore uh i wrote
[00:49:25] the pagan notation language and since kind of got defuncted by ai but i really love this stuff
[00:49:32] parsing so what does the star mean zero or one zero or more sorry zero or one is a different
[00:49:40] thing as a question mark but it's not there so this means um uh what do i mean by split versus
[00:49:49] regex so if you were to have if you were to have um you know if you have something you have a a
[00:49:57] string that's got spaces in it you can just split that based on the spaces and then you get uh you
[00:50:04] know a list with those things in it versus making a regular expression that matches every one of the
[00:50:10] spaces and every one of the different things and grabs a piece out of it so splitting a string and
[00:50:16] saying i want item number two from the string is almost always faster to write and process than
[00:50:22] figuring out the regular expression to match the same thing and you learn this lesson and accept
[00:50:27] it much later in life because when you're young you still think it's cool to use arch
[00:50:31] when you could just use a bunch to do everything you really cared and wanted
[00:50:35] and i'm picking on arch for a minute you guys know i love arch but um it's you know you just
[00:50:42] is the age you're like i want the thing that's going to give me what i want fastest and and most
[00:50:47] efficiently and i don't necessarily want to do the hard thing and then you find out regular expressions
[00:50:52] are like totally bad on cpu like if you have to do a bunch of them so anyway that's what this means
[00:51:00] um this means another set there's another group set here so that means zero or one of these
[00:51:05] and it does mean you need zero or one of these
[00:51:08] or you need U, G, or O.
[00:51:11] So anyway, what does this look like?
[00:51:15] We have to look at examples to understand regular expressions,
[00:51:17] which is the better way to document it.
[00:51:19] And yeah, they have so many pitfalls.
[00:51:24] The first pitfall with a regular expression
[00:51:26] is getting the regular expression wrong
[00:51:28] and spending time wasting trying to get it right.
[00:51:31] And then you end up, if you do a regular expression wrong
[00:51:34] you make it too hungry or something you can actually cause a denial of service attack
[00:51:38] because your regular expression will spend all its time trying to parse something right so yeah
[00:51:45] especially if you don't put any bounds checking on what it is that you're parsing so just just be
[00:51:51] really careful when it comes to pattern matching you do have to know how to read them though
[00:51:55] because you know you could either look at the examples and go oh or you could look at the
[00:51:59] pattern and go, oh, right. You could spend 25 minutes understanding the pattern like we just
[00:52:04] did, or you can go down and just look at a number of examples. You can have your AI explain it to
[00:52:08] you. Right. So, so, you know, you make a decision. So this is symbolic notation. A lot of people
[00:52:16] would argue, and I would agree with them that especially for beginners, symbolic notation is
[00:52:20] way safer to use because you'll get it you'll get it right every time um it also prevents you
[00:52:29] from making kind of newbie mistakes related to what the octal values are which we'll talk about
[00:52:36] in a bit so um so here's the path to the file this says add the executable bit x to the user
[00:52:44] permission that's the first three that we saw i mean besides the the very first one
[00:52:52] and this says okay give the user read write permission okay same thing this says give them
[00:52:57] this is take away executable permission for the group that's the middle permission
[00:53:01] and here we have give all the rights to them give give everybody gets read rights and executable
[00:53:08] rights to the file but they can't overwrite it you would do that to something that you wanted
[00:53:13] to add for everybody to run for example right anybody can run it but they can't overwrite it
[00:53:19] so like if you look at commands let me let me show you so like if you um ls
[00:53:26] so let's do it so there we go oh whoops okay so that's the sim link i need to do these commands
[00:53:35] that are, um, all right, there we go. So this is an executable program that's in my local
[00:53:43] directory. And you can see here that I can change it, but no one else can. So, but everybody else
[00:53:51] can, can do the thing, right? Now I could take away those permissions and stuff. And I mean,
[00:53:57] I don't want to talk about, there's so many different combinations. Okay. So, but using
[00:54:01] the symbolic notation is great because you can make it additive or the opposite of additive.
[00:54:07] Give others not in the file owner's group the same rights as the group, okay? If you want it to be
[00:54:14] exactly what you say, then you can do equals, and that will make, that will mean that it doesn't add
[00:54:21] the g permission or take it away. It says, no, there's only the g permission. That means the
[00:54:26] other permissions get over right oh sorry this is an o equals g so this says make the other the
[00:54:32] third one the same as the other one so if you want to take whatever the permissions are and use those
[00:54:37] same ones and copy them over you can use this uh if you want to remove everybody's rights and get
[00:54:42] them out you can say equals um and then you can do it recursively i have destroyed systems with
[00:54:48] this command before you know people love to show the rm-rf command to destroy a system i'm telling
[00:54:54] I'm here to tell you
[00:54:55] I have destroyed more systems
[00:54:58] using the schmod command
[00:54:59] than any other command that there is
[00:55:02] recursive schmodding
[00:55:07] is something
[00:55:08] all of a sudden
[00:55:10] you can't run your own commands
[00:55:12] because you just
[00:55:13] you think you're being safe
[00:55:15] and you made your system
[00:55:15] really really really safe
[00:55:17] you can't even execute anything
[00:55:19] not even the schmod command
[00:55:22] oh i'm so embarrassed to say that i've done that before but maybe one of you will avoid my fate
[00:55:28] so you just never ever ever want no i'm not going to show you so um yeah you can also combine
[00:55:40] permissions with a comma i didn't mention that we're spending a lot of time on schmod because
[00:55:45] of how dangerous and powerful it is um you're going to be using this all the time if you get
[00:55:51] this wrong though especially if you make it recursive you will regret it you will really
[00:55:57] regret it because you suddenly won't be able to even see anything in your directory and or you
[00:56:04] you can't even execute commands because you've said the other yeah anyway so that's a really
[00:56:09] scary one we're still on love this level but i feel like it's important because we're going to
[00:56:13] be busting through these levels because we're going to use all this stuff in practice so be
[00:56:18] very careful with SMOD. And now you know how to change permissions. Okay. So let's, and what a
[00:56:26] mode is. So the documentation puts UMASC before SMOD, which is really silly, actually. How are
[00:56:33] you doing on sign in? And the UMASC is the, we didn't talk about octal. I'm sorry. We got to go
[00:56:42] back and talk about that. So, oh boy. So you can also set the permissions by using the number,
[00:56:56] the octal number digit representation of the bitmap. Let that sink in for a second.
[00:57:04] Okay. So in order to understand this, I'm actually going to show you a little bit here
[00:57:09] because this is going to come in all over the place all right so my good old temp foo for
[00:57:17] everything let me ask you a question what are those permissions what's that what's this
[00:57:25] we're going to do them all
[00:57:28] uh see if you can do this in your head
[00:57:32] okay let's do
[00:57:38] you need to know this if you're going to be a hacker you got to know this
[00:57:47] so well we don't need that one uh zero zero zero one
[00:57:55] Is that it? I think that's it.
[00:57:58] Yeah, there should be eight, right?
[00:58:02] One, two, three, four.
[00:58:04] No, seven, right.
[00:58:06] Yeah, seven plus, am I missing one?
[00:58:10] Which one? Yeah, okay, here's a question.
[00:58:14] Which one's RWX?
[00:58:15] Which one's RWX, y'all?
[00:58:19] Did I miss one?
[00:58:25] one, one, zero. Oh, you're doing four. One, zero, zero, zero. Zero, one, one. Zero, one, zero.
[00:58:38] And zero, zero, one. Oh, actually zero, zero should be down here. No.
[00:58:49] Yep, okay. So this one is rwx. What's this one?
[00:58:55] rw0? Just rw dash, okay. How about this one?
[00:59:05] r dash dash.
[00:59:09] How about this one?
[00:59:14] You're going to see the pattern here, right?
[00:59:19] all right execute which is really weird that's very weird i've never like why would you ever
[00:59:27] have that i don't i don't think you would ever actually have that you also would never have this
[00:59:32] i don't think i've ever seen a file with that permission in a while if you see a file like
[00:59:38] that it's usually because you did something really wrong so this one you see all the time though
[00:59:44] all right so okay so now here's here's another question what is the octal number for this
[00:59:55] but when i say octal i'm talking about base eight
[01:00:02] okay so this is this is whoops so this one whoopsie
[01:00:09] so this one here is a seven this is a what
[01:00:17] it's a six right good job okay how about this one
[01:00:27] it's a bit harder it's a four right so i happen to know i don't i don't i'm looking at the binary
[01:00:35] and I can't tell you what the Oculus is based on the binary,
[01:00:38] but I know that Reed is four.
[01:00:39] So I'm not that good.
[01:00:44] Okay, so which one is this?
[01:00:49] This is a weird one.
[01:00:53] This is why I don't remember it
[01:00:54] because I don't have it memorized.
[01:00:55] This is actually three.
[01:00:56] These esoteric ones, I don't know them
[01:01:00] because I haven't got them memorized.
[01:01:04] This one, is this one too?
[01:01:05] Yeah, it is.
[01:01:06] Zero, yeah.
[01:01:07] And this is, because this is the same as binary.
[01:01:10] So, actually, this is the same as binary and decimal.
[01:01:15] If you count in binary.
[01:01:17] So, anyway.
[01:01:18] This one is, they're sort of descending.
[01:01:23] They kind of are.
[01:01:23] Yep.
[01:01:25] So, this is what?
[01:01:26] One.
[01:01:28] This is actually the one that, these two are the same.
[01:01:30] So, these two are the same.
[01:01:33] And because it's binary, we divert from that point on.
[01:01:35] And so 10 is 2.
[01:01:36] There is a saying in the world.
[01:01:38] Think about that for a second.
[01:01:52] Does that make sense now?
[01:02:00] It's a fun joke.
[01:02:01] It's a fun, you know, by the way, actually, actually, actually, there are one zero types
[01:02:10] of people in the world.
[01:02:11] What about what?
[01:02:14] What about them?
[01:02:17] You're right.
[01:02:22] We're missing one.
[01:02:23] I'm sorry.
[01:02:23] Thank you for catching that.
[01:02:24] Yes, we are.
[01:02:28] And that's actually a really important one.
[01:02:31] it's in the wrong place too thank you for that i i'm like spitballing this i missed that one
[01:02:38] that's a super important one all right so uh based on popularity which of these permissions
[01:02:48] do you think you get to see the most okay so um i have so this one i have never seen in the wild
[01:02:56] i have never seen that one why do i keep doing it this is my typing skills i'm so sorry guys
[01:03:01] So that one I've never seen. I have definitely seen this. I've seen this. Wait, what? R dash dash
[01:03:09] X. It's not R dash dash. Oh, whoopsie. Of course that's right. This is very, very common.
[01:03:16] This is common. This is common. This is almost always for you. You're the one who owns it. This
[01:03:26] is an executable script or an executable command that you own almost always you're going to see
[01:03:34] rwx he gives you all the power rwx rob that's why i did it um read write execute you can read it you
[01:03:42] can write it you can execute it uh there's lots of uses of the acronym that we've come up with
[01:03:47] since i developed the channel but whatever um rw dash so this one can't be executed but it can be
[01:03:54] read. Can it still be run if it's a Python script or a Perl script? This is a veteran's question.
[01:04:01] I have to keep it fun for the veterans too in here. So let me ask you a question. Can you run
[01:04:06] a file if it's got rw-permissions without x? That's your question. Can you run the file? Can
[01:04:16] you get it to execute the commands in the file? And if so, how would you do it?
[01:04:23] how would you do it let's say you have a python you have uh some code that's got python in it or
[01:04:27] you have uh a bit of bash in a in a file that's read as rw dash and you want to get those those
[01:04:34] those x those lines to execute can you do it if the file permission is rw dash
[01:04:38] trick question the answer is yes but not by itself it needs a helper it needs an interpreter
[01:04:48] And we're going to talk about interpreted language later, but if, right, if you use,
[01:04:53] then the program that has RWX on it is bash or Python. And I'm going to show you what I mean by
[01:04:59] that, because I already, I already opened that can of worms. Okay. So let's do this, right? So,
[01:05:05] um, let's actually make a file. Uh, we're, we're, we're getting off into the weeds, but who cares?
[01:05:11] We already have, this is foo. I can't do that. Let's do bar. All right. So bar, let's put a
[01:05:17] command and bar let's play play echo hello world all right so um somebody would name that bar sh
[01:05:25] whatever i don't put suffixes on my shell scripts because i want to be able to make them into other
[01:05:30] languages later and you can't do that if you commit to a dot sh suffix that's my my take on that um
[01:05:37] yeah someone already put it in the chat you want to see me rage bait rwx rob this is one of my
[01:05:43] biggest annoyance is people who insist on putting .sh on the end of their shell scripts that you
[01:05:49] cannot then make it into a Python or Perl script. Sometimes the reason, I'm going to speak about
[01:05:54] this annoyance of using a .sh suffix for a file just for a second because it's going to show up
[01:05:59] as a chapter in my video. The main reason that I argue that that doesn't work, especially when
[01:06:05] you're doing .files kind of stuff, is because you start out writing a POSIX shell script and it's
[01:06:11] really simple and short and quick and dirty. And then it becomes a bash script and it's a little
[01:06:16] bit bigger. And so you're like, oh, it's got .sh, but it's bash now, but it's still kind of shell.
[01:06:21] So it doesn't really need to .bash. So it's still fine. And then you're like, no, I really need to
[01:06:25] do some pretty heavy duty parsing here. So I want to use Perl. I want to change the program into
[01:06:31] Perl. Can't do it because now I have to change it to .pl. Otherwise I have to live with a Perl
[01:06:36] script inside of a .sh file. And then if I wanted to change it to Python later, because I like
[01:06:41] python my team reads python better i can't do it and then if i want to like make a compile go
[01:06:45] program because it takes too long to execute and it's got 30 000 or 5 000 lines and it's time for
[01:06:50] it to be an actual go program in my dot files or under dot local in my bin directory i can't do it
[01:06:55] anymore because now it's got a dot sh file and when it should have just not had a suffix at all
[01:07:00] from the very fucking beginning that's my argument you take it and leave it all you want and then
[01:07:10] the biggest complaint against that is always, well, how does the system know to make it as a
[01:07:17] shell script, to run it as a shell script? I was like, you must not understand how the shebang line
[01:07:23] works, which we will get into, I promise, we will get into it later. But if you are thinking that
[01:07:29] your operating system doesn't know how to execute the file, and guess what, this is kind of relevant,
[01:07:37] If the number one thing that makes the computer understand the Unix operating system understand
[01:07:43] that something needs to be executed, can you guess it?
[01:07:46] Drum roll is right here, X.
[01:07:48] As soon as you put X on the file, the operating system knows when you just run the file that
[01:07:55] it's like, oh, okay, you're going to try to run this thing.
[01:07:57] If it doesn't have an X, it will fail.
[01:07:59] It won't even do anything, right?
[01:08:01] Let's try it.
[01:08:02] If I do temp bar, it won't work.
[01:08:05] Permission denied.
[01:08:05] Why?
[01:08:06] because there's no x in there, right?
[01:08:08] So we're going to schmod it.
[01:08:09] We're going to plus x that thing,
[01:08:11] which is going to add x to the whole thing.
[01:08:13] All right, now it's xcubal.
[01:08:17] It's red.
[01:08:17] Oh, danger, danger.
[01:08:18] Okay, it can run it.
[01:08:19] Okay, so we're going to do temp bar.
[01:08:21] Hey, look, it ran it.
[01:08:23] And by the way, it didn't have a shebang line.
[01:08:26] Why did it work?
[01:08:28] Anybody want to know?
[01:08:29] This is, I normally talk about this
[01:08:34] when we get into shell scripting,
[01:08:34] but this is a good time to talk about it.
[01:08:36] so someone tell me why this thing is working right now this is a good explanation thank you
[01:08:43] why why does this work okay let's let's like break this okay well no it's hard to break
[01:08:49] let's do something it's really hard to do anything that you can't do in this shell there
[01:08:54] oh i know let's do this let's let's uh remember we've been doing some pearl right let's put some
[01:08:58] pearl commands in here so you guys know from some of the stuff we did earlier that i can do pearl
[01:09:03] hello hello world right and you're gonna pro you have to put the things you also have to have a
[01:09:11] semicolon okay so now let's try it no such file what the hell that doesn't make any sense
[01:09:18] you guys that doesn't make any sense did i put pro in there did i put print
[01:09:24] someone tell me what's going on tell me what's happening i am i am so confused
[01:09:33] so the second thing this is actually a relevant conversation for modes okay because one of the
[01:09:40] main most important modes as a hacker you need to understand is is the file executable that means
[01:09:45] can it execute on the system and if you're trying to get root and access and do things you've got
[01:09:50] to know the files that have executable permissions or that can be run so what's happening under the
[01:09:57] hood is the operating system the very first thing it does when you execute a file like this the very
[01:10:02] very first thing it does is it opens the first I think it's a byte of the file it opens it well
[01:10:09] the first thing it does is it looks to see if it's executable if it's not executable if there's not
[01:10:13] that bit there for the user or the group or other it will just throw it on the floor it's like nope
[01:10:20] sorry you don't have permission if it is there then it's like okay okay okay well let's look at
[01:10:26] the very first byte of the file and and let me tell you what that let's look at what that file
[01:10:31] looks like in a compiled program. So if you're in a compiled program, here's the first byte, right?
[01:10:38] So the first byte is whatever this character is, and I don't know what it is, but it is a special
[01:10:43] sequence that the operating system knows identifies it as a binary. And so they call them, and if
[01:10:51] you're a hacker, you need to know this, an elf binary. It's the magic byte. There's a magic byte
[01:10:57] at the very beginning that says, oh, hey, and so the operating system sounds executable, it looks
[01:11:01] it's a magic byte, and then it looks at this letters here, and it tells it what kind of binary
[01:11:06] file it is. And nine times out of ten, I've never seen, frankly, I've never seen, even on Unix,
[01:11:12] I've never seen anything that wasn't an Elf binary. And what is Elf binary? Probably beyond
[01:11:18] the scope of this conversation. So yeah, and file will demystify what the file types are. We were
[01:11:24] looking at that earlier already. So, you know, you can do that. So file, let's do a file which go,
[01:11:32] and you can see that it's an Elf binary, and it'll tell you what kind of file it is. I mean,
[01:11:36] we already copied that all out, but the point of this that I'm trying to tell you is so that
[01:11:41] this tells you how things get executed, and we're going to add something to this later.
[01:11:46] We're going to talk about setuid later when we get into it. I'm pretty sure that's in this
[01:11:49] hacker session to do this. But for right now, you just need to know that the computer or the
[01:11:56] operating system says, is there an executable bit? If so, look at the magic byte at the beginning
[01:12:02] and run it. And if there is a magic byte and it does say Elf Binary, it literally puts that
[01:12:10] program into memory as is. And this is going to be hugely important later. This is how you
[01:12:17] accomplish memory overflow attacks because when the system sees the file as an elf binary with
[01:12:26] the magic byte it says stick that stuff into memory running with the permissions of the person
[01:12:34] who's running it by default and you can do it as somebody else but that's a yd we'll talk about
[01:12:39] that later so what that means is it literally copies every single bit in that binary file
[01:12:47] into memory and it executes it and that what's in there is compiled essentially assembly code you
[01:12:53] can actually look at it and this is where we're going to start doing dumps and traces and everything
[01:12:57] and i it's been a long time i used to be paid for a good full year over at ibm i was paid to uh run
[01:13:04] symbolic debugger and gdb on uh core dumps which were programs that had process in memory that had
[01:13:11] failed and i had to go in there and look at what was going on and figure out what was going on it
[01:13:15] second level support stuff. And so this is really important stuff when it comes to understanding why
[01:13:23] a compiled program is failing, as well as how to own a compiled program, right? So when your AI or
[01:13:29] something tells you that there's an overflow attack available here, then you can, you know
[01:13:34] that the thing has to be executable, blah, blah, blah, blah, blah. Okay. So I know this is a really
[01:13:38] in-depth explanation of mode particularly the executable mode but the reason that we get this
[01:13:46] error then when I try to run temp bar it says no such file it's a very weird error right and the
[01:13:53] reason for that error is because it's trying it's very hard there's no magic byte so what does it
[01:14:00] fail back to somebody already said it it tries to run it with the current shell so every single this
[01:14:07] is maybe more than you want to know, but it's important that you know this now.
[01:14:11] Every single
[01:14:15] line on the command line is a line of a
[01:14:19] program. When you interact with the terminal
[01:14:23] command line, you are programming in real time.
[01:14:28] Even ls, ls, echo,
[01:14:32] hello, you know,
[01:14:35] for I in one to 10, do echo, echo I done.
[01:14:43] Every single line is a line in a program
[01:14:49] that's running interactively in something called a REPL,
[01:14:52] which somebody already mentioned.
[01:14:53] A read, read the command,
[01:14:56] evaluate what the command translates to
[01:14:59] in terms of system calls, and then print it.
[01:15:02] Print and then loop back and do it again, REPL.
[01:15:05] And there's a site called Replit, which long story back in 2013, I actually had a lot of
[01:15:11] interactions with Omjot.
[01:15:12] I made some posts about it and I almost ended up working for them.
[01:15:16] But it's an entire site dedicated to teaching, you know, the command line and terminal through
[01:15:22] read, evaluate, print loop.
[01:15:23] And we will actually write our own shells eventually.
[01:15:27] Yeah.
[01:15:28] All the shell is, it's an interactive program.
[01:15:31] That's it.
[01:15:32] That's all it is.
[01:15:33] And you can write one.
[01:15:34] It's very easy to write one.
[01:15:35] and so you know it just so happens that bash and and um you know and all the other shells are
[01:15:43] are pretty complex in what they do so you can put those exact same things into a file as i just did
[01:15:50] and you can make it into a thing it could be it could be been out so oh i forgot this is this is
[01:15:58] not a shell script so it's trying really hard to run it as a shell script if we put echo here
[01:16:04] Actually, if we put echo here,
[01:16:05] I think this is compatible with Perl and Shell.
[01:16:08] That might actually work.
[01:16:09] Oh, by the way,
[01:16:13] this is a fun fact, a little tidbit.
[01:16:16] If you don't want a command to appear in your history,
[01:16:19] put a space in front of it.
[01:16:20] If you put a space in front of it,
[01:16:24] it won't go in your history.
[01:16:25] So the temp bar is there
[01:16:30] because I had already done it.
[01:16:33] We haven't talked about history yet, but if you want to put it, if you don't want it,
[01:16:37] especially if you've got like a password on the command line, you might not want to do that.
[01:16:40] You should not do that anyway, but still.
[01:16:42] Anyway, so that echo does look like it works.
[01:16:45] Print is trying to think.
[01:16:47] So one last thing here.
[01:16:50] Let's talk about the shebang line since we talked about everything else.
[01:16:53] You remember that magic byte?
[01:16:55] Well, here's the first part of the magic byte.
[01:16:59] Hashtag.
[01:17:00] Okay.
[01:17:03] The hashtag, if, remember the program,
[01:17:06] you remember the operating system
[01:17:07] looks at the first line of the file,
[01:17:09] the first byte of the file for the magic byte?
[01:17:11] If the first byte is a hashtag,
[01:17:13] then that tells the operating system
[01:17:16] that this is a text file
[01:17:19] that contains executable, runnable code.
[01:17:24] And then the exclamation point after that,
[01:17:28] this is called the shabang,
[01:17:30] Hashtag bang, exclamation point, slang is bang.
[01:17:33] It says run that thing, right?
[01:17:36] And so from that point on, the thing says,
[01:17:39] okay, well, what do you want me to pass these lines to
[01:17:42] on standard input?
[01:17:43] And you know what that is from last time.
[01:17:45] So the underlying system is like,
[01:17:49] who do I send these lines to?
[01:17:50] What do I send these lines to?
[01:17:52] And so you can say, in this case, user bin Perl.
[01:17:56] I have to know where Perl is, by the way.
[01:18:00] That's usually user local binpearl.
[01:18:02] And we're going to do another shebang line in a second, but for right now.
[01:18:06] You'll notice too, as soon as I did that, that my editor knows exactly what type of file it is.
[01:18:10] So this all came about from the argument against using .sh.
[01:18:15] There is no need for a suffix in anything in Unix, ever.
[01:18:21] You may be able to justify using a suffix for a library that's used by another program,
[01:18:29] but you never can justify a suffix on an executable file, period. In fact, I would argue
[01:18:35] that it's fundamentally against the Unix philosophy to do so, because it restricts you from being able
[01:18:40] to change the type of code inside of the interpreted script. What is the difference between an
[01:18:45] interpreted and compiled script, an interpreted script and a compiled program? I know I'm going
[01:18:52] all over on this, and I'm just letting myself go. I'm sorry, but it's all been captured in this
[01:18:56] chapter headings. What's the
[01:18:58] difference between a compiled program
[01:19:00] and an interpreted script?
[01:19:02] And
[01:19:04] here's a follow-on question.
[01:19:06] Are scripts
[01:19:08] compiled?
[01:19:09] So pause the chat.
[01:19:12] Pause the video.
[01:19:14] See if you can answer that question.
[01:19:15] Does anything run on the
[01:19:18] computer that's not compiled?
[01:19:19] There's another one.
[01:19:21] Nobody's daring to answer.
[01:19:26] okay so the trick it's kind of a trick question nothing nothing nothing on the computer you
[01:19:36] definitely do know it nothing on the computer runs that has not been compiled but mr rob my
[01:19:44] shell script is not compiled that's right but it's not running technically speaking it's not
[01:19:50] it's not being put into memory what is being put into memory the program used to run it
[01:19:56] Do I need a shebang line, by the way?
[01:19:58] Okay, do you see how that ran?
[01:20:04] That's because I have all the things
[01:20:06] that I need to fulfill it.
[01:20:07] I have an executable mode bit set.
[01:20:10] I have a shebang line that tells me
[01:20:12] what interpreter to send the file to
[01:20:14] every line after the first line
[01:20:16] gets sent to the standard input of the program.
[01:20:19] Okay, I don't know if it does that
[01:20:22] or it hands off a file descriptor to the program.
[01:20:24] I don't know, it might be standard.
[01:20:26] So, and, you know, it's got code in it, but you can do the same thing.
[01:20:32] So this is kind of part of the original question.
[01:20:34] Can you run a script?
[01:20:37] If I take out the shebang line, it fails, but there's another way to do it.
[01:20:43] Now it works.
[01:20:45] Why?
[01:20:46] Why does it work?
[01:20:48] Same with bash.
[01:20:51] The difference is, is that when you do a program in Bash, the interpreter is assumed.
[01:20:57] So the operating system assumes that you want to run it in whatever your current shell is,
[01:21:08] your interactive shell.
[01:21:09] You're putting commands there all the time.
[01:21:10] So if it doesn't see a shebang line and it's executable, it's like, well, I'll just assume,
[01:21:15] I'll just assume that you want to run it in the current shell.
[01:21:17] And so it attempts to do that.
[01:21:19] The problem with that is if you change your shell, most people don't these days, but if you change your shell, let's say you use a simpler shell, you're stuck on an Alpine and you had only a basic POSIX shell and you have this bash script, right?
[01:21:30] And you try to run it on there, that would not work because bash isn't on there and the commands in there would be incompatible and you get errors.
[01:21:36] So you would have to install bash on Alpine, which I don't think anybody would ever actually do, but you could.
[01:21:45] Alpine is a really interesting operating system.
[01:21:47] It's one big binary, actually, the entire thing.
[01:21:50] And so then you're not able to run it, right?
[01:21:56] So the answer is you definitely want to put these things in.
[01:22:00] So of these file types, you can actually do this.
[01:22:03] So what type is file bar?
[01:22:05] Is it ASCII text?
[01:22:06] What type is file?
[01:22:07] We already did this, but Perl.
[01:22:10] So Perl is a compiled program.
[01:22:13] That's the program that gets put into memory.
[01:22:16] So when you run an interpreted script,
[01:22:19] whether it's Bash, Shell, Perl, Python, JavaScript, Node,
[01:22:22] any of the interpreted languages,
[01:22:25] they have an interpreter that gets put into memory.
[01:22:28] That's the thing that runs.
[01:22:30] And that gets put into memory, and it runs,
[01:22:33] and it takes, as its argument,
[01:22:35] the lines of code that need to run.
[01:22:38] And then it interprets everything in there
[01:22:40] in whatever way it wants to, right?
[01:22:43] Sometimes it'll do each line at a time.
[01:22:45] Sometimes it'll compile that code
[01:22:46] into something called bytecode.
[01:22:47] Both Python and Java do this.
[01:22:49] And sometimes it'll just run each line as it comes.
[01:22:54] How those lines in that file get interpreted
[01:22:57] is up to the interpreter.
[01:22:59] So the interpreted languages are, you know,
[01:23:01] Perl, Python, I mentioned them, right?
[01:23:03] So usually someone, when they're talking
[01:23:05] about an interpreted language,
[01:23:06] they're talking about a script.
[01:23:07] So they'll use the word script.
[01:23:08] It'll say Python, Perl, script,
[01:23:11] JavaScript, NodeScript. They might say program, which it is, but you would never call a compiled
[01:23:22] like LS, you'd call it a command, right? You'd never call something compiled with C,
[01:23:28] LS, any of those things. Those are programs at that point, right? So obviously this is really
[01:23:35] important because as a hacker, knowing that chain of execution gives you all kinds of
[01:23:41] opportunities to inject yourself into that chain of execution. One of the most common attacks that
[01:23:47] people have just discounted today, and it's kind of sad actually, so somewhere along the line
[01:23:55] people came up with this idiom. An idiom is a specific use of code that is popular or used
[01:24:07] out there okay and when you say idiom it's it's very specific it's like it's like this specific
[01:24:13] segment of code this snippet of code or whatever so they've come up with this idiom the idiom is
[01:24:18] user bin env pearl now why on earth would you do this this is not covered in the over the wire band
[01:24:26] at all but i want you to understand what it is because this is one of the one of the main ways
[01:24:31] that understanding the chain of execution for an interpreter allows you to own people who don't
[01:24:37] know better and there's we haven't talked about pathing yet we'll talk about that later so um
[01:24:44] that's actually in level 20 over the bar so this this is like well what's going on here right well
[01:24:50] first of all what does env do env lists all of your environment so this is all of your key value
[01:24:58] pairs all these variables we haven't talked about variables really yet but this all of these things
[01:25:03] that are set in your environment by default, right?
[01:25:05] But somebody, one of the Ruby programmers,
[01:25:08] the first time this ever appeared was in Ruby programs
[01:25:11] back in 90, what, eight?
[01:25:12] So, but what it does is by default,
[01:25:18] ENV, somebody built into the ENV standard program
[01:25:23] that it will, if it has an argument,
[01:25:25] it will find that thing and run it.
[01:25:28] So you can do this.
[01:25:33] I don't know why you would do that, but you could.
[01:25:40] So you can put env in front of anything, and it will find it.
[01:25:46] And to do this, we have to kind of unlock the path stuff, which is going to come later.
[01:25:50] But just to give you a preview of that, when you look for Perl, there's a Perl there, right?
[01:25:56] But Perl actually lives all over the place.
[01:26:00] And you'll see this user in Perl.
[01:26:02] There's also a, this is used to be, this is a local bin pearl.
[01:26:07] This used to be the standard location.
[01:26:09] Oh, it's not even on here.
[01:26:10] Damn.
[01:26:10] Interesting.
[01:26:11] And then there's Java.
[01:26:16] Yeah, Java is very special.
[01:26:17] Somebody mentioned Java in the chat.
[01:26:19] Java is both compiled and interpreted.
[01:26:21] So you remember I said that some interpreters will take the optimization step
[01:26:27] of taking the commands in your script
[01:26:30] and turning them into something
[01:26:32] that it can read more quickly.
[01:26:33] That's called bytecode.
[01:26:35] And what it does is there's all different types.
[01:26:38] Python does this, Java does this.
[01:26:40] And almost all interpreted languages that are fast
[01:26:44] will make bytecode on the first time it's run
[01:26:46] and they'll save that bytecode around.
[01:26:48] And then the next time you run that program,
[01:26:50] it knows, it's like, hey, do I got bytecode for this?
[01:26:52] Because I don't want to parse the whole thing again.
[01:26:53] So then it goes out and gets the bytecode
[01:26:56] and runs that much more quickly.
[01:26:57] Fun fact, Go is able to compile and execute programs
[01:27:02] faster than any interpreter on the planet.
[01:27:03] The compiler in Go is absolutely astounding.
[01:27:08] It's just amazing.
[01:27:09] So basically, compiling and running Go code
[01:27:13] is faster than running a Python script.
[01:27:15] Not even kidding.
[01:27:17] So it's really amazing.
[01:27:20] If you want another advantage of Go over Rust, for example,
[01:27:25] Ask anybody who uses Rust what their number one gripe about Rust is.
[01:27:30] Every single time, compilation speed, it takes forever to compile.
[01:27:34] Because the compiler is trash.
[01:27:36] Anyway, so if you're going to compile something,
[01:27:41] then you get rid of all those steps, right?
[01:27:43] So the interesting thing about Java, it's worth mentioning,
[01:27:46] is that Java has taken this optimization step of creating bytecode
[01:27:51] and codified it into the language.
[01:27:55] So, think about that. Let that process. So, when you run the Java interpreter,
[01:27:59] you are executing bytecode every single time. And that bytecode is compiled Java bytecode.
[01:28:11] So, there are definitely exceptions to this in the modern era, but for the most part,
[01:28:16] Java is interpreted. And the idea of Java back in the 90s that they sold us that everybody bought
[01:28:22] wrongly, we should never have bought into it, was that we would have all these machines and there'd
[01:28:27] be this one Java virtual machine everywhere and people could write code once and never write it
[01:28:33] again and it would run on everything and they wouldn't have to compile for different machines.
[01:28:37] Because when you compile, you're compiling stuff that only runs on that particular operating system
[01:28:41] at that specific chipset and that becomes a problem. Well, it's important to understand that
[01:28:47] the world woke up from that idiocy and you still need a java virtual environment that matches your
[01:28:54] environment so now you've got to bundle the java interpreter along with your java bycode
[01:29:00] application because it's not a properly compiled language that becomes a single binary that will
[01:29:05] run on any machine for which it's compatible now you have to bundle the whole thing and and then
[01:29:11] people started not just bundling that but they started bundling the entire entire eclipse ide
[01:29:16] inside of it and you get these bloated 10 gigabyte files for hello world just say no to java
[01:29:23] compile runs everywhere so the world woke up from that i also woke up from the object warrior
[01:29:31] programming idiocy which i don't want to get into right now and that was when all of the modern
[01:29:36] statically linked compiled languages came out including clang which uses lvm under the hood
[01:29:45] Ruby, I'm sorry, Rust and Go are the big competitors.
[01:29:49] Crystal, which uses LLVM under the hood.
[01:29:52] And, you know, all of these other amazing compiled languages
[01:29:56] because we all learned that it's better to compile a language for a target.
[01:30:03] One of the stumbling blocks in the past with Java was
[01:30:07] because it used to be that if you wanted a program to run on an ARM chip or something,
[01:30:11] you had to compile it on an ARM machine.
[01:30:14] was because of static linking, which we'll get into later, or dynamic linking. But in the modern era,
[01:30:19] you can cross-compile. That means you can make a program that will run on a Mac that won't even
[01:30:25] run on the computer it was compiled upon. That cross-compilation that came from these languages
[01:30:33] that use the LLVM and then Go and Rust became the standard. And that meant that we didn't care
[01:30:40] about the sizes of our files. They were now okay to be bigger. And we would put all those libraries
[01:30:45] in the file, which would make it very transportable and didn't have to depend on stuff that had been
[01:30:49] installed on the machine, which is what dynamic linking required in the early seventies when we
[01:30:54] didn't have room for memory. Boy, there's a rabbit hole for you. Can we just finish level 14, please?
[01:31:02] Can we just please level 14? I just want to finish level 14. No. Now we can. Okay. So if you don't
[01:31:10] What the hell is UMASC then?
[01:31:11] After all of this, what is UMASC?
[01:31:16] You miss Flash.
[01:31:17] Okay, so man, let's see.
[01:31:23] Let's read Help UMASC.
[01:31:24] So the UMASC is the default mode
[01:31:31] upon which the additional mode is added.
[01:31:36] I'm gonna let that sink in for a second.
[01:31:39] It's pretty complicated for a beginner to understand.
[01:31:42] The UMask tells you what the default mode is
[01:31:48] for the things you create.
[01:31:51] And so let me actually read it to you here.
[01:31:54] The UMask, display or set the file mode mask.
[01:32:01] Set the user file creation mask to mode.
[01:32:04] So that's how I use UMask
[01:32:05] because I actually use it to set the mode.
[01:32:07] I've never, I don't use it that much.
[01:32:08] If mode is omitted, it prints the current value of the mask.
[01:32:12] That is more likely to be a thing.
[01:32:14] If mode begins with a digit, it is interpreted as an octal number, which we already talked about.
[01:32:19] Oh, by the way, so 755, what permissions would that be?
[01:32:24] I mean, you can see it there.
[01:32:26] You can look it up.
[01:32:27] I'm not going to repeat that.
[01:32:28] That's pretty obvious.
[01:32:29] And as I already said, use symbolic versus octal because you're less likely to make a mistake
[01:32:36] because you don't know what the UMass is.
[01:32:38] And if you use symbolic, you don't have to know the UMask.
[01:32:41] Just trust me on this one.
[01:32:43] Use symbolic notation when you can,
[01:32:45] unless you're really lazy and you know 755
[01:32:47] and you know the UMask is safe.
[01:32:49] Okay, so return status in less mode, blah, blah.
[01:32:55] Okay, so actually I'm kind of curious about this.
[01:32:58] UMask which LS?
[01:33:00] Involk symbolic parameter.
[01:33:02] Oh, okay, fine.
[01:33:04] UMask temp bar.
[01:33:08] wait what
[01:33:11] invalid symbolic mode operator
[01:33:15] i i don't use umask very much obviously
[01:33:21] i i don't i've never used umask for anything 755 other than changing the default mask which is
[01:33:30] almost always guaranteed to screw you up
[01:33:32] what why do they have using umask here umask
[01:33:37] rvx's group and others are ready to execute only yep yep yep uh redo write it makes you
[01:33:45] honestly guys i don't use umask ever um but it's important you understand it because usually umask
[01:33:52] is the default upon which these other binary things are created and if you change your umask
[01:33:58] you're just asking for a world to hurt um and i i maybe i'm missing something they're trying to
[01:34:04] teacher here but i you know in 30 years i've used umask maybe 10 times maybe that says more about me
[01:34:11] than sets the calling processes file mode creation mask and mask to 077 so all right so here you go
[01:34:23] so like if you're recording and see now this i have used okay um sometimes when you're writing
[01:34:28] code you have to set the umask and then everything gets created with that this is by the way what is
[01:34:33] this? What permissions is that? 777. What is that going to be? It's going to be rwx, rwx, rwx,
[01:34:41] right? So file list dash m. Huh. Okay, let's try that. I've never done that. You guys find me
[01:34:54] contrived example of where this is useful - m temp bar warning using regular
[01:35:05] magic file warning offset print hello world invalid file could not find any
[01:35:09] valid magic files oh i i this is this is new for me yeah um
[01:35:19] oh damn this is cool
[01:35:25] i have no idea what this is though this is why i'm live streaming it because i got people here
[01:35:36] or no more than I do.
[01:35:37] Warning, using...
[01:35:44] If your grade file is UMSC-177,
[01:35:49] we'll print them from being group world readable.
[01:35:51] So you set that as your default UMSC?
[01:36:05] Uh-huh. Let's do this. Touch file. Touch something.
[01:36:09] Oh, shit. Okay, that's how I remember UMass being a thing.
[01:36:17] It's the default permissions that get added.
[01:36:22] So, yeah. I think the default UMass is 755, right?
[01:36:33] no it's it's 644 i think is the default almost every system i've ever been on i think the default
[01:36:39] umask is 644 um it also gets inherited by child processes right so oh damn did i do that wrong
[01:36:55] i did it totally wrong okay so the umask i forgot about this the umask is the
[01:37:01] opposite of the octal that you want on the file. I always screw that up. I always screw
[01:37:09] that up. Look what I end up doing. I made a file. It's for creating a new file. 7 of
[01:37:21] 7 is an XOR mouse. That means it adds the bits to it. So by making my UMass 655, I made
[01:37:30] it into 110 whatever right um the 55 and then that added it so when i went to to create the new file
[01:37:39] it created it with the opposite permissions that's so weird okay so if i do if i do a umask actually
[01:37:47] what's the opposite of this so i want it to be um so files are 755 and something is yeah
[01:38:00] how do i how do i clear the umask and make it the default
[01:38:04] oh hey look i didn't know i had symbolic mode is that a mac is that a bunch of one more thing
[01:38:14] no you have to um here let me let me get out of this shell
[01:38:22] because because okay so setting the umask only applies to that shell
[01:38:28] how do you actually show the umask just umask right okay so i'm 022 okay well there you go
[01:38:35] that's the default so what does that mean it's going to do that means it is automatically going
[01:38:41] to turn off writable for group and world i wonder if that was always there though
[01:38:49] what if what if i change the umask to let's see
[01:38:55] yeah it's okay so that's what I'm used to
[01:39:08] so the default
[01:39:10] the default turns off write permissions
[01:39:12] for everything
[01:39:13] so you know
[01:39:15] what I've never understood is where the default
[01:39:20] read write comes from
[01:39:21] that's not a part of the UMASC
[01:39:24] right so the umask is getting applied to something that's already a default
[01:39:28] and let me let me say what i what i mean by this um
[01:39:34] that's what i'm saying okay so unsigned is confirming this so the actual default permission
[01:39:43] the the final permission is the permission and a bitwise and
[01:39:48] with the opposite of the umask so the base permission is 666.
[01:39:54] oh okay well that's that's interesting so i actually want to put this up here
[01:40:00] in my notes so this is the base permission
[01:40:04] that everything gets
[01:40:08] um which is really interesting i've i've i have never fully understood that part of it i have
[01:40:18] seen people change umask and i've done it myself and screwed up their permissions like i just did
[01:40:23] thinking that they didn't they it's getting bitwise ord but the reason i didn't understand
[01:40:30] it is because when you add a umask there is a default assumption about what the default
[01:40:35] permissions are upon which to add the umask and i until today until today i did not know that 666
[01:40:46] was the base permission which just it just proves that unix is built by satan i mean come on people
[01:40:53] been saying that forever. There's kill, there's die. There's the infamous finger command. I mean,
[01:41:04] there's just so many, the BSD, they literally, BSD Unix literally has a demon.
[01:41:10] So, so today we learned that the base permissions without any UMass is 666.
[01:41:22] It's not a PLAT operating system.
[01:41:24] Oh, no, it is not.
[01:41:25] No, it is definitely not a PLAT operating system.
[01:41:29] 666 is the fault for a file.
[01:41:32] 777 is the base permission for files.
[01:41:36] Base permission for directories.
[01:41:43] Oh, my God.
[01:41:45] Today is the first day I knew this.
[01:41:47] By the way, all of these mode bits and stuff,
[01:41:51] That's why they call them loading up permissions, necessarily.
[01:41:53] So they are different for a directory.
[01:42:06] They have a completely different meaning.
[01:42:09] And raise your hand if you're a veteran who has accidentally used file permissions on the directory
[01:42:15] and all of a sudden we're like, what the hell?
[01:42:21] Oh, I can't tell you how many times I've done that.
[01:42:23] I cannot tell you how many times I've changed the permissions on a directory to be like a file.
[01:42:29] And then, let's actually do it.
[01:42:31] So, and you've cursed me now.
[01:42:35] So, let's get rid of other.
[01:42:39] So, let's say I've been working with a file called other, and then I make a directory called other.
[01:42:42] Okay, and then I'm like, oh, no, no, okay, I got other.
[01:42:48] I want to make that file.
[01:42:50] I want to make it.
[01:42:51] Well, actually, no.
[01:42:55] Yeah.
[01:42:57] I mean, if you make it executable, it's actually, it works out to be fine.
[01:43:01] You say, okay, I want to restrict the permissions or something.
[01:43:03] So I want to restrict the permissions.
[01:43:05] Because if you do a recursive, if you do a recursive, you're doing a find or anything,
[01:43:09] and you don't tell it to only operate on files instead of directories,
[01:43:12] you'll end up applying the permissions that only work for files to directories.
[01:43:16] And you'll do it recursively.
[01:43:20] which is just not fun.
[01:43:23] It's not a happy day.
[01:43:25] You will not enjoy that day.
[01:43:26] It will be working until 7.
[01:43:28] So don't do that.
[01:43:30] So yes, let's do, I kind of want to, okay,
[01:43:33] shmod, I don't know, 600, other, ls-l.
[01:43:41] Okay, so now other is a directory and is reiteratable,
[01:43:44] but it doesn't have the executable bit
[01:43:46] because we're trying to be safe.
[01:43:48] We don't want to have things be executable in here.
[01:43:50] But now watch.
[01:43:51] You can't even go into the file directory.
[01:43:55] You can't even go in there.
[01:43:58] Now you're like, what?
[01:43:58] But, but, oh, it's a directory.
[01:44:02] Okay.
[01:44:03] I'm telling you, you will do it eventually.
[01:44:06] You'll do it.
[01:44:08] And you're like, oh, then you realize that day,
[01:44:10] you realize that a directory has to have an executable bit
[01:44:14] in order to see what's in it.
[01:44:16] I'm sorry, in order to CD into it.
[01:44:18] The really crazy thing is I think you can still see stuff that's in there.
[01:44:22] Watch.
[01:44:22] Yeah.
[01:44:24] So you can make directories that can't be browsed, but you can still put stuff in there.
[01:44:28] And this is another hacker skill.
[01:44:30] So I'm going to touch other something.
[01:44:34] Oh, permission denied.
[01:44:36] Oh, well, I guess not.
[01:44:37] I think, is it readable?
[01:44:39] I think it's readable that doesn't let you browse what's in there.
[01:44:42] And links is crazy.
[01:44:45] I didn't realize that 777 was the same for links as well.
[01:44:48] I mean, that explains a lot, right?
[01:44:49] It's like we try to mix your SSH config with WSL
[01:44:54] and the underlying Windows app system,
[01:44:56] and it has the wrong permissions on it,
[01:44:57] and SSH won't do anything because it's too permissive.
[01:45:00] Somebody may have tried that.
[01:45:03] I've done that, too.
[01:45:04] Moral of the story, thou shalt not use Windows directories
[01:45:09] for anything Unix-related.
[01:45:10] Anyway, touch other something.
[01:45:14] So I can't do it.
[01:45:15] Can't even go in there.
[01:45:17] So I'm going to, I'm going to schmod, I need to add an executable bit.
[01:45:20] So I'm going to say, uh, you plus X on other, see the other.
[01:45:26] Uh, all right.
[01:45:29] Now I can see stuff and I can, I can put stuff in there.
[01:45:33] Wait, where's my touch command?
[01:45:35] I'm too lazy to type it again.
[01:45:36] Here we go.
[01:45:37] So now watch this, yo, schmod, schmox, that's, that's what I'm, I schmod, schmox is schmod
[01:45:46] plus x. That's an alias I have
[01:45:48] because I'm too lazy to type it all.
[01:45:50] Wait.
[01:45:52] The chaddr plus one
[01:45:54] file name.
[01:45:55] The bus flag is immutable.
[01:45:57] Oh, I didn't know about that.
[01:46:00] Change attribute.
[01:46:01] Is this something
[01:46:06] that we need to cover that has never been covered?
[01:46:08] Why have I not been using
[01:46:14] this my entire life?
[01:46:16] when the hell
[01:46:25] did that thing become a thing
[01:46:27] this is why I live stream y'all
[01:46:32] this is why I live stream
[01:46:35] it's not chatter
[01:46:39] um
[01:46:46] Learned that the hard way.
[01:46:47] Don't Chatter DevNull.
[01:46:49] If it's in the History Chatter, L-S-A-T-R from the blah.
[01:46:56] I'm giving the error from memory.
[01:47:00] Okay, so,
[01:47:00] Immutable Notchance.
[01:47:02] When did that,
[01:47:03] when was this introduced?
[01:47:04] Are you telling me
[01:47:08] that I have been working for three or five years
[01:47:10] in the industry I didn't know
[01:47:11] Chatter was a thing?
[01:47:11] I've never seen this command before.
[01:47:15] I feel so embarrassed.
[01:47:17] By the way, there's many, many other things
[01:47:20] that I've learned from the live stream
[01:47:21] that I've been embarrassed about
[01:47:22] that I will happily share with you.
[01:47:24] Yeah.
[01:47:28] One of them is to use the backslash
[01:47:31] on the command line,
[01:47:32] which I will show you in a second
[01:47:33] as the first item.
[01:47:35] So,
[01:47:39] chatter days back in 1993
[01:47:43] when ext2 file system was created for Linux.
[01:47:45] It came, is it a Linux-only thing?
[01:47:48] That's why I don't know it.
[01:47:49] Does it work on BSD Unix?
[01:47:55] On Unix.
[01:48:02] Chatter is a Linux tool from E2FS products.
[01:48:13] Okay, that's why I don't know it.
[01:48:15] My skills as become a parent are largely based on Solaris and SunOS because that's what I learned
[01:48:22] first. I learned SunOS first, then I used Solaris, then I used AIX, then I used Linux.
[01:48:28] So I have a lot of missing stuff in my learning tree from when I was young. I have a lot of BSD-isms,
[01:48:40] like I'm still a ps-df guy. The thing for listing processes has had like a ton of changes over the
[01:48:48] years depending on what operating system you're on. Yeah. Not all operating systems support all
[01:48:55] the flags. Yes. So this does, okay. So this is worth mentioning. All of this stuff about modes
[01:49:01] and permissions and thing, this is all determined by the file system. And without getting into too
[01:49:09] much detail we're using on I'm pretty sure we're using ext3 file system and so yeah and you can see
[01:49:25] what type of file system you're using tempfs versus whatever I'm not seeing it right now I
[01:49:32] don't mean I don't know the exact command for it oh but see here here we go here's here's mode again
[01:49:37] so mode 755 so you're going to see this the gid1000 thing so the point is is you're going to
[01:49:44] you're going to be using these commands a lot these permissions a lot so find mount dot
[01:49:48] i don't know that command either
[01:49:52] and an old job i had sunOS, Solaris, HPUX, AIX and a couple different Linux flavors POSIX is my
[01:49:59] friend yes me too and the reason um that you know writing POSIX compliant scripts that'll run on
[01:50:07] anything is so valuable to me still is because of that. Okay. We've gone way off topic. Let's go
[01:50:13] back. I don't regret it for a second though. I think this has been very valuable. I learned
[01:50:18] something here. Um, it does look like you can just change the attribute, you know, additively
[01:50:25] or, or some subtractively. Is that a thing? Is that a word? Anyway, so we've like killed modes
[01:50:32] to death. But I mean, these things are really, really central to working in this world. And so
[01:50:40] much so that I put them in my username. You got to understand it. If you're going to be a hacker,
[01:50:46] re-understanding permissions and modes is fundamental. So because ultimately, you're
[01:50:51] trying to gain access, and you won't even know you gained access if you don't know how to read
[01:50:55] modal permissions so so yeah um um yeah so so there we go that's mod uh we got this done hopefully
[01:51:06] you've got all that taken down we're gonna leave that for now so we're actually um uh gonna keep
[01:51:13] moving on with some of these other commands and then we're gonna i mean i know we've been going
[01:51:16] a long time but i promise we did this last yesterday too we went through all the commands
[01:51:20] and it took a long time but we were able to cover all the commands and then we busted through
[01:51:24] from 5 to 14 in like an hour
[01:51:27] because we knew all of this stuff
[01:51:29] because we had read about it.
[01:51:30] We'd RTF fancy manualed
[01:51:32] and gotten all of that.
[01:51:34] Yep, overthewired.org.
[01:51:38] Yep, you can go there.
[01:51:39] In the stream title, yes,
[01:51:42] you can go to overthewired.org.
[01:51:43] It's what I'm on right now.
[01:51:43] You can see the URL down here.
[01:51:45] And I suggest to you,
[01:51:47] if you want to work through this
[01:51:49] and you want to understand it,
[01:51:50] please go check out my playlist on YouTube.
[01:51:53] I'm not building a game.
[01:51:54] I have stopped building games.
[01:51:56] And I talked about that earlier.
[01:51:58] And if you want to, you can watch the beginning of this video.
[01:52:03] I'll talk about why.
[01:52:03] Okay, so we still have three more commands to understand.
[01:52:09] Cat, you already understand.
[01:52:10] Okay, cat will actually, cat out of file.
[01:52:15] Actually, it just occurred to me.
[01:52:19] So let's actually go into a file.
[01:52:23] So you can do cat, you know, you can cat anything.
[01:52:26] We talked about this, right?
[01:52:27] But there's actually another command you can install called bat.
[01:52:33] There's also tack.
[01:52:35] So tack will do the opposite of cat.
[01:52:40] And I'm going to tell you about it right now.
[01:52:42] It's kind of useless, but it's worth talking about.
[01:52:43] So tack will concatenate the file backwards.
[01:52:49] so cat goes the front way and then there's another program called bat which will do it
[01:52:55] and also make it readable and pretty if you want to install that um i don't have my installer
[01:53:03] right now and we will go through dot files eventually but not today all right so you know
[01:53:08] about cat um we're also going to talk about uh we talked about user group other you want to talk
[01:53:15] about user group others some more. Okay, so in a nutshell, the user permission, you are the user,
[01:53:21] whoever you're logged in as, right? So you can, you know, who am I is actually a command, by the way.
[01:53:28] So who am I is also a command. Yeah. Print information, but users are logged in.
[01:53:40] who am I? Man, who am I? So this is your current username. Probably the better one.
[01:53:49] Oh God, what is it? You name? No, no, no. What is the one that shows UID? No. Is it ID? Yeah,
[01:54:00] there we go. ID. So this, put this in your list, guys. Put this in your list, the ID command.
[01:54:07] The ID command shows you what groups you're a member of,
[01:54:12] and it gives you your user ID, which is almost always 1,000,
[01:54:15] if you're the only user on the system or you're the first user.
[01:54:17] Talking about users is important right now,
[01:54:21] so I'm going to give you a history lesson about Unix users.
[01:54:25] Once upon a time, an etc password, etcp-ass-w-d,
[01:54:30] the file names are shortened because back then
[01:54:32] you could only use eight characters for a file name.
[01:54:35] and uh you open up this file and you see these x's here right the x used to be where the password was
[01:54:43] so if you got access to this file you had access to the passwords and you were golden
[01:54:46] and god i don't know when it was but sometime in the earlier mid 80s they got rid of all of that
[01:54:52] and this file remains as a reference to other information about the user the reason we're in
[01:55:00] here is to look for the user name, which is here, the user ID, which is the more important thing. This
[01:55:06] is the number. We talked about tar last time. When tar tars up a directory with permissions,
[01:55:13] it uses the user ID number. It does not use the name. So this is really important because
[01:55:22] we talked yesterday about how tar tape archive files are supposed to be portable across systems.
[01:55:27] But if you go onto another system and your Art of X username is user 1001 and it was your 1000 on
[01:55:35] the other system, you're going to have a bad day because they're not going to be the same.
[01:55:39] Now you can still do it, right? And that's when shmod recursive starts to become a thing. There's
[01:55:44] also another command called shown that they didn't talk about, they probably should have,
[01:55:48] that changes the ownership of a file and the group if you want. And you can do it recursively,
[01:55:52] which is also a great way to destroy a system. Ask me how I know.
[01:55:56] So, recursively showing a system is so much more creative than rm-rf.
[01:56:04] Yeah, just, yeah, don't do that. Anyway, so you've got all of these things here,
[01:56:12] and then you have the x and you have the number. This over here I think is a default group number,
[01:56:19] if I remember right. Pretty sure. And it is true that on modern Linux systems, you almost always
[01:56:25] have a group that matches your name. So if you wanted to give someone permission to your stuff,
[01:56:30] you could give them permission. You could give them group membership. You could add them to your
[01:56:36] group. We're not going to get into any of that today. That's more of a system administration
[01:56:39] thing. But you could add another user to add that group permissions. While we're in the password
[01:56:45] file. Let's go ahead and look at some other stuff. So here is the long description of the user.
[01:56:50] You have the home directory that will open up when they log into the system. For the first time,
[01:56:56] this is where they live. If you go down to these, you can see home rvxrob. And then bin bash. This
[01:57:03] is the interactive running shell that we talked about. And you can see here that these other
[01:57:08] things don't have a login. Fun fact, you can put anything here for the shell, anything that will run.
[01:57:15] When I worked at Teleport in Oregon, we made a terminal login with passwordless login that
[01:57:23] would run a bus schedule interactive program.
[01:57:27] It's very dangerous to do that depending on what permissions you're running that user
[01:57:31] because if somebody broke out of that, they would have permissions on the system as that
[01:57:38] user.
[01:57:38] So the people put, they put bin no login here to indicate you're not, you know, nothing's
[01:57:43] going to happen, right?
[01:57:45] So, but again, this is where you would see,
[01:57:47] so bin false is a really, really safe one.
[01:57:49] Bin false is actually,
[01:57:51] remember I said that everything used to be a command?
[01:57:53] False and true are actually commands.
[01:57:55] They're also built-ins.
[01:57:56] So that's a thing.
[01:57:59] So you can put bin and bash.
[01:58:01] This is where if you had zshell,
[01:58:02] you would put bin zshell or whatever fish
[01:58:04] or whatever shell you want.
[01:58:05] I don't care.
[01:58:06] I'm not going to fight you on that.
[01:58:07] Bash is a default on Linux, period.
[01:58:09] And so here you can see the other groups, though.
[01:58:15] So this tells you all the groups permission, I have permission to my own group, I have
[01:58:19] permission to these other groups as well.
[01:58:21] If you are added to the sudo group, you have root, you know, sudo make me a sandwich, go
[01:58:26] look it up on xkcd.
[01:58:29] And we will talk about sudo later, we are not going to use sudo.
[01:58:35] So that's what's going on.
[01:58:37] And other, other is anyone else on the system, and you can get creative, you can actually
[01:58:41] say that anyone in the other group, that means that they're not me and they're not in the group,
[01:58:47] my group, that they don't have permission to do something. But you can also do something where
[01:58:53] the other people are the only people who can do something and you can't. So, you know, play around
[01:58:59] with that. I think we've left that one for a bit. We're going to talk about netcat and install and
[01:59:06] we're going to take a break and come back. So, so NCAT, netcat is probably one of the most
[01:59:13] entertaining commands you will ever encounter. You can make entire socket games. You can do
[01:59:21] reverse shells with it. People can, people, I've seen people rename, I've seen people inject
[01:59:28] nefarious code onto systems that have been compromised and rename their netcat to something
[01:59:35] else. So they'll inject a Netcat. They'll put it in their rootkit. What they'll do is they'll add,
[01:59:41] you can write your own Netcat. It's really cool. But they put Netcat, what is Netcat? Netcat is
[01:59:47] basically runs as a server that talks on the internet, basically, and the network. And so it
[01:59:53] just sits there and listens, but it also connects. You can run it as something that connects to
[01:59:57] something, whether it's a web server or an SSH server or anything. And it can either connect as
[02:00:05] a client or it can be a server and receive a connection. Now, we talked about clients and
[02:00:10] servers in the game dev thing. I don't think we talked about it in the hacker thing. The idea of
[02:00:14] a client and a server is very much like the restaurant. You have a server who brings you
[02:00:19] your food. You ask for food. You pay them and you give them, show them your driver's license
[02:00:24] and they bring you beer. So you authenticate and then they give you stuff. That's client server in
[02:00:30] a nutshell. And what NETCAT is, is both of those things at the lowest level. So what it does is
[02:00:39] just opens up something listening, if you run it that way, or it tries to connect to something
[02:00:45] that's listening, that's just up there waiting to listen, waiting to talk. And while we talk
[02:00:52] about NETCAT, we unfortunately need to very quickly talk about networking, which we have not talked
[02:00:57] about yet. So I think we may have talked about it on the first day a little bit. We're not going to
[02:01:02] get into a full-blown, you know, seven layers of networking discussion. If you want to get into
[02:01:08] networking and do that, great. Network engineers are getting hired in the droves right now. They're
[02:01:12] really popular jobs. But in terms of hacking, you have to understand how the network works.
[02:01:17] But fundamentally, I really don't remember if we talked about this or not. Fundamentally,
[02:01:23] The network on the internet and in your house is basically like a big post office where
[02:01:30] there's lots of little post offices and these little packets of mail are getting delivered
[02:01:34] all around and they're getting routed.
[02:01:35] And then they all, but some of those, so let's say you have a big package that you can't
[02:01:39] do in one sending, it gets broken down into small packages, they all get sent up and they
[02:01:43] get reconstructed on the other side.
[02:01:45] That is the nature of internet protocol, ethernet, which runs over ethernet, which is the name
[02:01:53] for the wires that connect the computers together or Ethernet over Wi-Fi, which is a different
[02:01:59] thing. But it's essentially the same thing. These are all IP, TCP packets that run around.
[02:02:05] They all have addresses on them. And one of the addresses is the final destination. The other
[02:02:10] address is who gets this next. So, you know, one of the addresses is who's the next post office.
[02:02:19] That's called the MAC address or what the next address is.
[02:02:22] And that address gets changed.
[02:02:24] So if you can imagine a package getting crossed out
[02:02:28] and getting stamped because it's got to go to somebody else.
[02:02:30] That happens at light speed, all of that.
[02:02:33] And sometimes the addresses, we talked about this,
[02:02:37] the addresses are in numbers.
[02:02:39] Some of them are small, some of them are big,
[02:02:42] but they're numbers.
[02:02:44] And those addresses are sometimes given a name.
[02:02:48] So, overthewire.org is the name for an IP address, which we haven't had to do yet, but
[02:02:53] let's do it.
[02:02:53] NS Lookup is really old school.
[02:02:56] Nobody does this anymore, but I know it works.
[02:02:59] So, or doesn't.
[02:03:01] They finally got rid of it, didn't they?
[02:03:04] God damn it.
[02:03:07] What is the new one?
[02:03:09] I can't even remember.
[02:03:12] There's like five of them.
[02:03:13] There's, yeah, being on my Mac has ruined me.
[02:03:18] god there's like two that have been defuncted already and i can't remember them i can't remember
[02:03:24] like this is driving me crazy i use it every day oh man i'm getting bad ai is killing my brain
[02:03:30] i don't do networking that much um dig doug dig there's no dig
[02:03:38] are you telling me they don't give me this stuff for free anymore
[02:03:44] oh i like it i like it oh i like that bread thank you for that i'm gonna use that next time that's
[02:03:56] like built in does that does that take the host combination the one this is advanced stuff but i
[02:04:05] gotta know does the etsy host file get combined with any of the other internal resolve hosts from
[02:04:10] the DNS server. It sounds like it does. Senior developer doesn't know how to do senior stuff.
[02:04:16] Yes. Jalopy's there to remind me of my insecurities. Thank you. So it uses a glibc
[02:04:24] resolver. Does it really? Why have I not been using this my whole life? Friends, use get ent
[02:04:32] hosts over the wire. Use that better than any of the other ones. NSLOOKUP, DIG, or whatever the
[02:04:36] flavor of the week is it's more like flavor of the century but decade the same thing goes for
[02:04:43] ip numbers right like ipa i mean this is you know you can't make this up this is it changes all the
[02:04:52] time and i'm old so i'm still using the old stuff and you think i'm bad you should see the people i
[02:04:57] work with i guarantee you none of them know about get it i guarantee you uh that's really cool i
[02:05:04] I really love that you showed me about get ENT.
[02:05:06] I feel like I learned something today.
[02:05:09] But do you see how there's two addresses and that they're IPv6?
[02:05:12] Let's do Google.
[02:05:14] Wait, wait, you can do get ENT for password too?
[02:05:17] I'm not doing that.
[02:05:18] I don't want to show you my password.
[02:05:19] Will that do Etsy password entries?
[02:05:22] I think I knew that one.
[02:05:24] Is that Etsy password?
[02:05:25] Is it in Clichado?
[02:05:26] It wouldn't matter because my password's not very secure over here.
[02:05:30] These are all IPv6.
[02:05:34] How do I do?
[02:05:35] I guess it must have faulted IPv6.
[02:05:43] Does this, does this, okay, it goes through glibc.
[02:05:49] That means it goes through NF, it goes through NIS.
[02:05:55] Back in the old day, they would go through NIS
[02:05:58] because it's resolving from glibc.
[02:06:00] Okay, so this would get it no matter where it came from.
[02:06:02] Damn, that's cool.
[02:06:04] why did i not know that i hate being this old and not knowing this cool stuff
[02:06:08] i could have been using all this time okay so um disable id and codes of lookups get out of show
[02:06:17] um let's see usage command completed successfully in this console
[02:06:26] How do I use ipv4 with getint?
[02:06:32] It looks like because getint is using glibc that it uses what it would resolve to.
[02:06:39] And if it finds an ipv6 address, it's not going to give you that.
[02:06:43] Oh, wait, wait, wait, wait.
[02:06:46] ahostsv4 is a thing, apparently.
[02:06:49] Thank you, AI.
[02:06:50] Thank you, AI.
[02:06:52] ahostsv4.
[02:06:54] Let's see if it works.
[02:06:56] Oh my gosh.
[02:06:57] Wait, what?
[02:07:00] I've got to use Gannett for much more.
[02:07:03] These are great VOD names for YouTube.
[02:07:08] Every one of these is a great VOD name.
[02:07:13] Everyone is going to go into a chapter, you guys.
[02:07:15] So that's why it's going to be fine.
[02:07:17] I'm just going to give up my password.
[02:07:23] Nope, it doesn't.
[02:07:26] Wait, let's do root.
[02:07:30] Uh-oh.
[02:07:32] Okay, so that just gives you the Etsy password entry.
[02:07:36] By the way, if you want to see the actual thing,
[02:07:40] you have to look at Etsy Shadow.
[02:07:43] And I'm trying to see what I can show you.
[02:07:50] You can look at Etsy Shadow.
[02:07:51] Etsy Shadow actually has the encrypted passwords in it.
[02:07:56] and they um they are not enough to hack it because they're they're one way encrypted so
[02:08:06] with this i think about the sconce right did i get that right so you can't even if you can
[02:08:12] see sc shadow it doesn't mean you just you'd have to brute force it still you just can't
[02:08:17] you just can't decrypt it and know what's in there uh when runners read it will show your hash
[02:08:24] Yeah. So that hash, though, that again, I just want to put this out there. If I were to show you the hash on the screen, which I don't want to do, but if I did, it wouldn't get you the password. It would get you something that you could rent a lot of expensive computer time on and run against a brute force attack. But it would not be, you know, it would not get you the actual password. They don't put that in there.
[02:08:48] So what it means is that you cannot recover your password.
[02:08:54] There's no way to recover a password on Unix because of it.
[02:09:00] So yeah, anyway.
[02:09:03] Okay, so I think that's enough about users groups and thing.
[02:09:06] We talked about Netcat a little bit.
[02:09:09] So just know that Netcat is going to be,
[02:09:11] we're going to be creating servers to connect to
[02:09:12] and something you can connect from.
[02:09:15] And then install.
[02:09:17] Install is just how you install something.
[02:09:19] That's all it is.
[02:09:21] It's a copy source to destination.
[02:09:24] I guess, I mean, other, I don't normally use install.
[02:09:29] Install is kind of an old school way to do it.
[02:09:31] These days, everybody does any actual installation using packages.
[02:09:35] But, or I use rsync for copying.
[02:09:38] But what they're suggesting is that using install will preserve the permissions of everything
[02:09:46] that's being installed um and so it'll copy the source to multiple destinations and while
[02:09:53] setting the permissions it'll keep the same permissions um i don't know that that's needed
[02:09:59] um but you know install the path to the source file um yeah you can also have you can set the
[02:10:11] permissions that it's going to be installed as to the destination i've never used install in the
[02:10:16] wild other than to have to install something based on somebody telling me how to install it so
[02:10:21] maybe there's some some value in this but i i've never had to use it for anything uh i'm not you
[02:10:28] know a killer hacker too so i don't know maybe i'm missing something there okay so we're going to go
[02:10:33] ahead and uh take a break now and then we're going to finish the bandit levels uh that have all of
[02:10:40] stuff involved with them it's probably going to be several levels so uh i will be back in a bit
[02:10:47] all right i'm back and i have my coffee so we can go ahead and keep going on with this i know that
[02:10:54] it's been a long video uh hopefully the chapters have helped you get through it but now it's time
[02:10:58] to begin actually doing our bandit levels and that starts with 14. so let's log into this using our
[02:11:10] password that we already have I probably am on there already you know let's go I
[02:11:14] was doing primary expansion here let's do that so where's our SSH here we go we
[02:11:21] want to go into want to go into 13 we don't need the command there so we're
[02:11:34] We're going to head into there, paste that, and we are on 13.
[02:11:40] OK, so what's there?
[02:11:41] We have an SSH private key.
[02:11:43] OK, the password for the next level
[02:11:47] is stored in etsy-bandit-bandit-p and can only
[02:11:49] be read by bandit-14.
[02:11:51] For this level, you don't need the next password,
[02:11:59] but you get a private SSH key that
[02:12:01] can be used to log into the next level, look at the commands that logged you into previous
[02:12:07] Bandit levels and find out how to use the key for this level.
[02:12:11] So it sounds like this level is to teach you how to use SSH private key encryption cryptography.
[02:12:16] We went through that two days ago, but we're going through that again.
[02:12:28] If you need help with this level, a hint can be found in the home directory.
[02:12:31] sure you read the error messages after as they're informative we already talked about how to do ssh
[02:12:35] dash vvv and we showed the other day that that showed us sshing in with just a password
[02:12:43] um we talked about ssh cryptography but as a reminder um most cryptography public cryptography
[02:12:55] has two keys a private and a public it's like having a decoder ring uh you have a super secret
[02:13:00] decoder ring, a private one that you write all your messages in. And then anybody with the public
[02:13:05] key can read the messages that you write. And they're encrypted and they're guaranteed to be
[02:13:13] between you two. So that's basically public key cryptography in a nutshell. And so here we have
[02:13:23] access to the private key. We're going to look at the hint though. So the hint says,
[02:13:30] if you have trouble with this level, note the following. As for all levels, this level has a
[02:13:33] website. So 14. So yeah. The level is not broken to verify C status over the wire. The current
[02:13:46] version of over the wire prevents logging in from one level to another via local host. See,
[02:13:51] That's what I was trying to do.
[02:13:52] It looks like they got a lot of people complain about that.
[02:13:55] Normally, you can run the login command and just log in as a different user.
[02:14:00] In fact, it's very uncommon to exit the system and log back in remotely using a different user.
[02:14:05] It's almost unheard of.
[02:14:07] So you can tell they had to deal with that a lot.
[02:14:09] The current version of Over the Wire prevents logging from another level.
[02:14:12] So that's unfortunate because that does suggest to a beginner that that's how you get a new user access.
[02:14:20] That's definitely not true.
[02:14:21] You would use sudo.
[02:14:22] You would use the login command.
[02:14:24] There's lots of commands that you would use here,
[02:14:25] and it doesn't appear that they're using those commands.
[02:14:28] In fact, let me talk about that for a second, of course.
[02:14:33] I have to talk about that.
[02:14:35] Because anybody reading that is going to be like,
[02:14:38] why are they saying that?
[02:14:39] I don't understand.
[02:14:40] Why would you ever even do that?
[02:14:42] Well, here's why.
[02:14:43] Let's create a new user on the system.
[02:14:45] User add.
[02:14:46] Actually, there's two commands.
[02:14:47] There's add user and user add.
[02:14:50] "Create a new user, update default new user on the system."
[02:14:54] All right.
[02:14:55] One of them is easy to use, and one of them is hard to use.
[02:14:58] "User add," and it's an Ubuntu thing, by the way.
[02:15:04] "Create a new user," and then there's "add user."
[02:15:08] Add user, blah, blah, blah, what the hell is this, right?
[02:15:11] So "add user" was created after the fact to make it easier.
[02:15:16] So as a regular non-system user, if called with one
[02:15:19] or more other options, dash system or group.
[02:15:22] So we're going to do add user.
[02:15:24] OK, sudo add user super secret.
[02:15:31] Super secret password.
[02:15:36] Only one or two names is allowed.
[02:15:37] Oh, boy.
[02:15:40] It's ad user Hank, new password, enter, enter, enter, enter, enter.
[02:15:52] So, so ad user is a, is a, I think it's a Perl script.
[02:15:56] Yeah.
[02:16:00] It's a Perl script with tank checking on, which is super cool.
[02:16:09] 1994, this was written originally in Debian.
[02:16:11] Basically, it was created by the Debian team
[02:16:14] to create new users quickly,
[02:16:15] and that's why it's school-related.
[02:16:17] But now we have multiple users.
[02:16:20] So if we actually tail the Etsy password file,
[02:16:23] you'll see it in there.
[02:16:24] And there's Hank.
[02:16:26] Okay, so it was 1001.
[02:16:28] So if I want to become that user,
[02:16:29] there's a lot of ways to do that.
[02:16:32] If you have root access,
[02:16:33] you can sudo su-hank,
[02:16:37] and that dash will give you a login shell.
[02:16:39] I don't think any of this is covered in the tutorial.
[02:16:42] So there, now I'm Hank.
[02:16:45] I'm logged in as a default shell.
[02:16:46] Another way to do it would be to see a super user as Hank.
[02:16:51] But now I have to know Hank's password.
[02:16:53] Same thing.
[02:16:55] Or you can log in as Hank.
[02:16:58] Oh, wait, sorry.
[02:17:01] Sorry.
[02:17:02] Oh, God, I screwed up.
[02:17:04] Okay, log in.
[02:17:05] We're going to log in to localhost,
[02:17:07] which is the name of this computer,
[02:17:09] which we talked about before.
[02:17:10] And it's going to do the regular login.
[02:17:14] This is going over the network, though.
[02:17:16] Oh, wait.
[02:17:17] Oh, boy.
[02:17:20] I forgot I had to put Hank as the user.
[02:17:23] Hank at localhost.
[02:17:25] Login just assumed I wanted to do it as me,
[02:17:29] which gave me a subshell of...
[02:17:32] It logged me in, but it did it as me.
[02:17:34] Wait, what?
[02:17:37] Oh, I forgot the dash F.
[02:17:43] Can't you use the at notation?
[02:17:48] I almost never use this anymore, but obviously.
[02:17:52] It used to be the way to do everything.
[02:17:55] But there's no reason to do it because SU gets you in
[02:17:59] without doing an entire network connection to the local host
[02:18:03] which is completely useless.
[02:18:07] yeah
[02:18:09] yeah
[02:18:12] alright one more time
[02:18:14] login
[02:18:16] dash
[02:18:17] you
[02:18:18] hank
[02:18:20] localhost
[02:18:21] about option
[02:18:23] dash h host
[02:18:28] dash f
[02:18:29] why f
[02:18:30] makes no sense
[02:18:32] dash
[02:18:35] h
[02:18:35] I could have swore
[02:18:39] you could do the at notation.
[02:18:41] I think that man page is wrong.
[02:18:42] It's just for super user only.
[02:18:53] I don't use this very much.
[02:18:59] You should be able to log in
[02:19:01] and enter its password.
[02:19:05] what is syntax of login
[02:19:10] login dash our host username
[02:19:21] login alice logs in as alice prompts for password yeah
[02:19:26] sudo login dash of alice root login as
[02:19:30] It's different between them.
[02:19:34] Yeah, use a studio dash Alice.
[02:19:37] That's what I've done.
[02:19:38] Remote logins use SSH.
[02:19:39] Yeah.
[02:19:40] There's really no reason to use login, but you can use it.
[02:19:43] In the old days, we used to.
[02:19:44] Yeah, login is supposed to prompt for a username.
[02:19:48] That's why I'm confused, because it's not doing anything.
[02:19:50] It seems kind of broken.
[02:19:54] I think it's probably broken under, well.
[02:20:00] It might be a WSL, same problem.
[02:20:07] Anyway, don't use login.
[02:20:08] But su- would be the way to do it, but you can't do it.
[02:20:12] So normally here, you would do su-bandit14, and you can't do it.
[02:20:20] You can't do it.
[02:20:22] Even if you have the password, you can't do it.
[02:20:24] You still have to execute and then do it again.
[02:20:29] So let's actually get the password, first of all.
[02:20:31] So anyway, let's see.
[02:20:38] It can only be read by Bandit14.
[02:20:40] So Bandit14 has to get it.
[02:20:42] For this level, you don't need the next password.
[02:20:44] You don't need a password.
[02:20:45] You need a private key.
[02:20:47] All right, so we need to cat this.
[02:20:50] This is a private key.
[02:20:51] You would never, ever normally cat a private key.
[02:20:53] This is a transcription message to my AI.
[02:20:56] Do not panic.
[02:20:57] this is testing. We don't have to worry about showing the SSH private key on the stream.
[02:21:02] This is a private key. You would never show this to anybody because they could scan it with an AI
[02:21:08] and put that out there. But that's what a private key looks like. This is, I believe it's UU encoded.
[02:21:15] No, it's, yeah, it's UU encoded. See, it's got pluses, pluses and slashes. We talked about UU
[02:21:21] encoding last time, but it's binary data that's been UU encoded that can be sent over email and
[02:21:27] http and stuff so that's a file so then the question is how do i get that file to my machine
[02:21:32] right well we already know this because we did it the other day but i'm going to close my connection
[02:21:37] um and i'm going to go into my bandit here okay and then we're going to copy the key over um
[02:21:46] is this private
[02:21:48] i can't remember if it's private or not
[02:21:57] Okay, because we're going to be putting the private key in there.
[02:22:06] So let's do that.
[02:22:07] Let's grab it.
[02:22:08] So we know the name of it.
[02:22:10] We actually have the scp command to do it.
[02:22:13] Actually, where is the ssh command?
[02:22:15] So we're going to do ssh.
[02:22:16] We're going to do port 220.
[02:22:18] We're going to change this to scp to copy the file.
[02:22:22] I think all the other stuff can be the same.
[02:22:24] need to change this to 13 though. And then we need to colon was it sshkey.private. We want to copy
[02:22:37] that here. I actually want to continue connecting. Yes. You're trying to log into ssh.around.pro22,
[02:22:46] which is not intended. If you're trying to log into overall our game, use the port mentioned.
[02:22:53] Hmm. Okay. So it didn't read my dash P two, two, two, two. So I think that has to go here.
[02:23:00] I don't know how the port goes on. Is it, is it 22? Is it dash capital P?
[02:23:08] Dash capital P. It is capital P. Robert. So it's lowercase for SSH and capital P.
[02:23:23] yeah, thank you. And then we type the bandit password and it copies the file. So now the
[02:23:34] file is here and we have the private key. We can see it's here. Now we can use the private
[02:23:43] key to do SSH. So there's a number of ways to do that. One is you can just have SSH point
[02:23:51] to the private key and use that as the identity file. Another would be to put the private key
[02:23:59] in our ssh config properly. And I'm trying to decide which one is better for you to learn.
[02:24:09] Yeah, I know, that's crazy, right? So ls-l.ssh. So there's this configuration file,
[02:24:21] your home directory. And here you see my 8285. Those are secure. I'm never showing those to
[02:24:26] anybody. If I did, I'd have to reset them everywhere. And then you have the configuration
[02:24:32] file, and that tells what ID to use with what target system. So configuring your SSH is a big,
[02:24:40] big topic, but it is one that you definitely need to understand. The SSH file is one,
[02:24:48] the config file is one that you can show without a problem. So this just tells you my internal IP.
[02:24:53] That's an internal IP address. It's not doxing anything. And then we can actually add another
[02:25:01] key here. If we wanted to go about this a long way and we wanted to reuse this private key all the
[02:25:06] time, we can put the private key inside of our keys association directory and we could generate
[02:25:13] a public key from it, and then we could use that to connect. But there is a less popular way to do
[02:25:25] this that I don't remember where by you tell SSH what private key to use by pointing to the file.
[02:25:32] And I'm going to try that now. So I'm going to man SSH. I could ask my AI about how to do this,
[02:25:41] but I'm going to do Manus SH. So the destination target, so, okay, so the dash IPKCS11, see this
[02:25:47] right here? Public key CS certificate S11. So the format of the file is a certificate, okay?
[02:25:58] So we have PKS11. Let's actually read about PKS11 for a second. What is PKS11? Oh, it's CS,
[02:26:08] right? Yeah, it's a certificate. I think it's the public key
[02:26:11] certificate standard 11. I think that's what it is.
[02:26:15] Hey, disgruntled, how you doing?
[02:26:17] So if you guess 11 is what you mean, the answer is the same
[02:26:24] from Elastin. It's a standard API called CryptoKey
[02:26:27] and let software use cryptographic hardware such as smart cards.
[02:26:35] So you'll see SSH-I, OpenSC, PKCS11.11, the module path varies.
[02:26:42] Oh, OpenSSL browsers, blah, blah, blah.
[02:26:46] PKCS11 tool module.
[02:26:49] That's interesting.
[02:26:50] I didn't know what that was.
[02:26:51] Why use it?
[02:26:52] If a computer is compromised, an attacker can still use the key while the token is plugged in.
[02:26:57] Apparently, that's only for YubiKeys and hardware keys.
[02:27:02] So I have one.
[02:27:03] I have a YubiKey, but I don't need to use it right now.
[02:27:05] Star stack. I love your name there. It's very similar to something I'm familiar with. Star
[02:27:18] stack one. How do you do that from your Linux terminal? It's an alias to ask, and ask is
[02:27:35] code here generated by AI. And it hands off my question to, it sanitizes my
[02:27:43] question and it hands it off to opencode-c which remembers the last context. So
[02:27:48] that's a little fun side note. Okay, so there's the SSH description. We need to
[02:27:57] tell SSH how to find the identity file. There it is, iIdentityFile. Okay, so I
[02:28:03] think we can get away with this I think we can get away where's our SSH command
[02:28:08] we can go to bandit 13 14 and we just need to tell it the identity file to use
[02:28:15] so I think we can do this SSH private key is it not there oopsie all right so
[02:28:26] here we go ssh yeah it's all in my dot files rwx rob slash dot and that's all
[02:28:34] public so you can go have add in there give me a star while you're there all
[02:28:39] right so bandit 15 no 14 come on rob go darn it it's this keyword I hate it
[02:28:47] wait we're not doing ssh we're doing ssh lowercase p bandit 14 and blah and
[02:28:53] And then we need the identity file, which I don't know if you can put it after here.
[02:28:59] We're going to try.
[02:28:59] SSH key, prime.
[02:29:03] So, okay, wait, wait, wait.
[02:29:09] This is great.
[02:29:09] I love this.
[02:29:10] So, you cannot use identity files that have bad permissions.
[02:29:13] SSH will lie at you.
[02:29:15] Ask me how I know because it does it all the time.
[02:29:17] and WSL messes you up by putting full permissions on every file, including
[02:29:22] everything in your .SSH under Windows. So we need to change it. So we need just
[02:29:28] mox. Let's see what the mode is on the file, SSH key private. Okay, we
[02:29:37] can see it's pretty restrictive, so it doesn't make me wonder. Okay, so it has
[02:29:41] group readable permission. Apparently it doesn't like that, so we need to get rid
[02:29:46] that permission.
[02:29:47] So there are lots of ways of doing this.
[02:29:49] Let's do shmod read-write.
[02:29:56] We'll do user equals read-write g equals o equals.
[02:30:09] This is private key.
[02:30:12] All right, we should be able to do it now.
[02:30:15] Uh-huh, there, we're in.
[02:30:16] Yay, we made it.
[02:30:18] Okay, so there's nothing here.
[02:30:22] Time for us, so we passed that level.
[02:30:24] Next level.
[02:30:26] All right, see how many of these we can knock out
[02:30:28] because I'm getting tired.
[02:30:29] 15.html, we talked about a lot today.
[02:30:33] I don't know how long our stream's been going,
[02:30:35] but we've been doing a lot.
[02:30:36] Okay, the password for the next level for 15
[02:30:39] can be retrieved by submitting a password
[02:30:40] to the current level to port 30,000 on localhost.
[02:30:45] Okay. So let's talk about networking a bit. We talked about IP addresses. They're kind of like
[02:30:49] the numbers on the houses that tell you how to get to the house. Uh, strictly speaking, they're
[02:30:54] not right. They, they, they, they tell you the final destination, but the actual underlying number,
[02:31:01] uh, is there's another, or two, every, everything has two numbers, uh, an internal,
[02:31:06] a Mac address. In other words, the machine address that the packet should go to, which is
[02:31:12] the exact specific machine that has to be on the same network segment.
[02:31:16] And then the final destination, which is the IP.
[02:31:19] And the next machine address gets changed.
[02:31:25] It gets relabeled as the packet travels.
[02:31:27] But the IP address stays because then when the next postmaster gets it,
[02:31:31] it can look at the final destination and go,
[02:31:33] oh, you want to go over here.
[02:31:34] It's kind of like a zip code.
[02:31:35] And then it goes to the next thing.
[02:31:37] And then when it finally gets to the door,
[02:31:40] can imagine like the the delivery guy being like okay well which door is this i got to the building
[02:31:45] now what so the door of the apartment you can consider is the port and port stands is the same
[02:31:51] word as door in french so there are uh 200 what is it two to the eighth did i get that right no
[02:31:59] i don't remember there's something like um i'm trying to get the number exactly it's in a base
[02:32:07] two number. There are a lot of ports, and any port number over 1024 is allowed for anybody to use.
[02:32:17] However, some of them have been already taken, and you can't use a port that's already been taken.
[02:32:21] Somebody's already living there. Is it 16-bit? Okay. So, yeah. So, two to the 16th, that's how
[02:32:30] many you get. 32,000 change, something like that. So any port under 1024 is privileged and reserved
[02:32:39] for other stuff. And you can't connect to that easily. There's a bunch of links on this webpage
[02:32:45] for all this stuff about networking. Is it 65 because it's unsigned? Oh, it's 65k. Oh, I didn't
[02:32:52] realize. Okay. So anyway, so we're going to go to port 3000 on localhost. So remember we talked
[02:33:01] about Netcat? It could be a client and connect to anything, kind of like a web browser, but for the
[02:33:05] terminal and just text. Well, we can do that, right? And localhost. We already talked about
[02:33:11] localhost. Localhost is an alias for 127.0.0.1. There are really cool doormats that say there's
[02:33:21] no place like 127.0.0.1, which was often called localhost in the past. So just to let you know.
[02:33:31] So yeah, that's the thing. Okay, so let's go ahead and ls this stuff. There's no place like
[02:33:41] tilde. Tilde is also home. Yeah. It's a better one because nobody's used the word home. They've
[02:33:47] use localhost instead. Home, it used to be, home was the alias in the Etsy host file probably in
[02:33:52] like 89, 92 or something. I don't, I don't, at some point localhost became the thing everybody
[02:34:00] knows, so the joke doesn't land. But tilde it does, right? So the tilde little squiggly thing,
[02:34:06] that thing is always home, like slash home, unless you root, in which case it's slash root.
[02:34:12] so anyway uh yeah culture um okay so apparently there's a bunch of other things we have to do now
[02:34:20] um we learned all that ssh stuff and now we're being told we need to learn about telnet which
[02:34:26] we already talked about so telnet is like netcat except for it's a protocol it's really fun to
[02:34:34] connect to a telnet server with netcat because telnet was written in a time when the interactive
[02:34:39] connection was kind of you know expected to be a little bit interactive so it will literally say
[02:34:44] hello to you and then you can say hello back and you can have a handshake and everything it's kind
[02:34:48] of fun um it's been a long time since i've done it but you can actually interact with telnet
[02:34:53] from netcat over a telnet server but telnet as as we said is an insecure protocol you almost never
[02:35:00] want to use it but but it is we talked ad nauseum about it like 25 minutes ago um open ssl however
[02:35:07] and S client are super important if you're going to hack. So OpenSSL is the standard by which you
[02:35:15] get HTTPS. And over the years, it's been different certificate standards. It's going to change again
[02:35:22] because of postscript quantum cryptography happening. But the current one is something
[02:35:29] called TLS. And so OpenSSL does that. It covers that for you. I think I might have that right.
[02:35:37] "Does OpenSSL have TLS?"
[02:35:41] I could be getting that wrong,
[02:35:43] and it could just be that it's an older reference.
[02:35:45] So the S in HTTPS stands for secure.
[02:35:47] That means that, you know.
[02:35:49] So OpenSSL's main job is implementing TLS.
[02:35:52] It's predecessor SSL.
[02:35:53] So that's where the S came from.
[02:35:55] So HTTP is secure.
[02:35:56] What is HTTP?
[02:35:57] A lot of you don't know.
[02:35:58] We're gonna talk about it.
[02:36:00] HTTP is the Hypertext Transfer Protocol.
[02:36:03] We talked about it in the other camp,
[02:36:05] but I'm gonna repeat it.
[02:36:06] So HTTP RFC, I'm gonna introduce you to the RFCs now,
[02:36:11] learn to read the manual.
[02:36:14] TLS1 became basically after SSL 3M.
[02:36:18] So HTTP is defined by the current RFCs.
[02:36:21] RFC stands for request for comment.
[02:36:24] These are documents that date back way back,
[02:36:27] like early, late 80s probably.
[02:36:29] And they are part of a huge consortium
[02:36:32] for documenting the use of everything,
[02:36:36] all the standards that are used to communicate over the web.
[02:36:39] If you want to understand these, this is how you do it.
[02:36:42] In fact, fun story here, back in 19, I want to say, 94, or was it 5?
[02:36:50] There was no documentation on any of these standards.
[02:36:55] The only place you could go to on the internet was go read the RFCs.
[02:36:59] And so to this day, I still will often go to the RFC to read about the protocol.
[02:37:06] to understand it. And you remember that quote from Darlene on Mr. Robot,
[02:37:10] given sufficient time and white papers, I can break into anything. She doesn't say that. She
[02:37:16] says something I can't repeat. So, because you need to be able to read it. Well, what are white
[02:37:22] papers? RFCs are white papers in a sense. A white paper is a paper that describes how a thing works.
[02:37:31] And, yeah, everybody who knows about the RFCs for HTTP
[02:37:37] always mentions that I'm a little teapot.
[02:37:40] In fact, which season of Mr. Robot has all the HTTP return codes?
[02:37:51] There is an entire season where every single episode is the HTTP return code.
[02:38:01] uh let's see season four the final season is the one with the http status code its episode titles
[02:38:07] are 4xx client error codes matching the 401 authorized payment required and going from there
[02:38:13] with 404 not found everybody knows 404 not found and and as one of them one of them i recall so it
[02:38:19] checks before okay the i'm a little teapot is 418 and that was put in as a joke but it's still there
[02:38:24] and there's actually a movie there's actually an episode titled i'm a little teapot yeah
[02:38:29] anyway if you if you're the kind of person who likes to dig out like like little easter eggs
[02:38:38] that were created by the the creators of these these protocols in the first you just want to
[02:38:42] understand the protocol at the fundamental level get into dem rfcs i'm going to do a search uh my
[02:38:48] graphic my terminal web browser for uh rfc http and see what we can come up with there we go rfc
[02:38:57] 2616, the hypertext transfer protocol, HTTP. You can go open this in your text-based web browser
[02:39:03] and it will work perfectly. Or will it? Did they finally give up and make sure
[02:39:10] JavaScript is on? Oh my God, they did. The people who created RFC who mandated that every RFC be
[02:39:19] submitted in 72 character columns of text has given in and decided that they require JavaScript
[02:39:26] now what has the world come to if something seems broken please like refrain from yelling at us
[02:39:36] uh what's an rfc blah blah you can read all about it here's the url rfc-editor.org info rfc 2616
[02:39:45] uh here's the rfcs that are obsoleted and see look there's i told you 72 characters right
[02:39:52] look even even in the text thing so here's here's all the people who put together the
[02:39:59] network working group for the rfc and you got xerox in there tim burgers lee creator of the
[02:40:03] internet not gore a lot of people that were originally involved june 1989 it came out
[02:40:11] i didn't realize it was that this has got to be a revision because it came out before that
[02:40:16] this document specifies the internet status protocol for the internet community and request
[02:40:20] discussion suggestions. So that's what RFC means. It's supposed to be, hey, we're going to put this
[02:40:24] out there. So an RFC gets put out and everybody talks about it in esoteric weird circles, usually
[02:40:30] on UCP news groups still. And, you know, not Reddit. They wouldn't be caught dead on Reddit.
[02:40:37] So yeah, we need a Gopher server for RFCs. Hell yeah. You can actually look up the Gopher
[02:40:44] protocol here. So again, the takeaway is, and I told you, did I not say that these are all
[02:40:49] 72. I've actually, I submitted an RFC, but it didn't make it. I can't remember which one. Oh,
[02:40:54] no, it was, it was for simple markdown, a version of markdown that was simplified. You can look up
[02:41:01] markdown in here. I can go read John's stuff. It tells you like what a message body is and
[02:41:08] everything. You can either read the RFC for the, this is for the protocol, by the way.
[02:41:13] This is for how the stuff communicates over the wire. It's called an application layer protocol.
[02:41:19] I can't tell you what layer that is.
[02:41:20] I would fail the test because I can't tell you what layer that is.
[02:41:23] Of the seven layers of network protocols, what layer is HTTP?
[02:41:27] I believe it's application layer, so it's like, I think that's seven.
[02:41:32] I'm probably wrong, though.
[02:41:35] I'm going to ask my AI.
[02:41:36] What network layer is HTTP?
[02:41:40] Because it's an application.
[02:41:42] HTTP runs on top of TCP IP.
[02:41:48] Yep, I got it. Yay, layer seven. Good for me. Okay, so what is the seven layer? Okay, so here we go.
[02:41:55] I mean, people argue all the time about whether there's actually seven layers or if it should be
[02:42:03] down to five. I'm not going to argue that with you, but this did, my AI did spell it out. So
[02:42:08] application layer protocols are at the very, very high level, and they're usually like,
[02:42:12] how do we format the text? Or how is this file formatted, right? That's getting transferred
[02:42:17] over the wire or whatever. And then you have the security layer, which is like the HTTP request goes
[02:42:25] through a tunnel that's created by TLS. So it creates this logical encrypted tunnel. It's easier
[02:42:35] to visualize it that way. So it's like it puts a tunnel up that's encrypted and HTTP goes
[02:42:39] unencrypted inside of it. And so that's TLS plus HTTP. And then you have TCP. TCP is the
[02:42:46] transfer control protocol, which is what I told you about with the packets or the packages,
[02:42:50] packets, right? TCP, remember that whole thing about the post office, right? Well, TCP is different
[02:42:56] than some of the other protocols because it says, make sure the packet gets there. So, you know,
[02:43:04] when it sends off a packet, you know, the other stuff will come on the other side and all the
[02:43:08] packages will come in at different times. And the other side will wait for all the packets to come
[02:43:12] together before they formulate, in this case, an HTTP request. They have to be all there before it
[02:43:19] gets actually used. So you're sitting around waiting for the packets to get there. But the
[02:43:22] other thing about TCP is that it's guaranteed, which means that there are a lot of states of
[02:43:28] TCP packets, but when the packet goes there, the sender waits around to get an ACK, which is a
[02:43:37] signal back. It's a little packet that comes back that says, hey, I got it. So you can think of it
[02:43:42] is like every, you know, as if the post office of everything was, was, you know, guaranteed mail,
[02:43:49] like you always got a confirmation that the thing made it, the SYNAC, yep, the SYNAC comes back.
[02:43:54] And this is really important because the primary, the primary distinction between TCP and another
[02:44:04] protocol, transfer protocol called UDP, is Universal's Datagram protocol just blasts packets
[02:44:12] as fast as it can and it doesn't care about any acknowledgement on the back end that means
[02:44:17] it's designed for applications that are operating so fast that if a packet doesn't make it that's
[02:44:24] fine we'll get the next one and and so it just keeps blasting packets as fast as you can can
[02:44:31] you imagine what uses udp versus tcp really those that there's only one other protocol icmp which
[02:44:37] we'll talk about. Yeah. Is it user datagram? Okay. I didn't know. I thought it was universal.
[02:44:43] Okay. So, but UDP packets are lossy. That means that there's no guarantee it's going to make it,
[02:44:51] but can you tell which one's faster? Yeah. Video is UDP voice. Okay. You can do video, voice,
[02:45:00] gaming. You can do all of this over either protocol. And there are applications that will
[02:45:05] use either protocol and you can set it i want a tcp i want ip if you use tcp you pay a lot in speed
[02:45:13] because every single packet that goes has to be acknowledged and believe me those packets get
[02:45:19] dropped and misrouted all the time so you'll be sitting around in fin weight state waiting for
[02:45:24] that act to come back from from from the transport and if you if you have quick as well yeah so if
[02:45:31] Quick is a version of HTTP, but that's oversimplifying it, but you know what I mean?
[02:45:37] So, you know, I cannot tell you how many times I've been sitting around watching my TCP IP stack
[02:45:47] hang up because, you know, get hung, applications get hung because we're sitting around waiting for
[02:45:53] a packet. And by the way, one of the best ways to know that is to s-trace the process,
[02:45:57] which you don't know that yet, but if you strace the process, it might be a trust nowadays. I don't
[02:46:02] know what the name of the command is, but you can watch the process. And if it's stuck waiting for
[02:46:06] a packet to come back, that's how you know. And a lot of times the thing that you're trying to
[02:46:12] debug is just stuck. It's just not doing anything. And if you look at that, one of two things is
[02:46:17] almost always happening. It's blocking on IO with the file system because it can't talk to something
[02:46:22] in the file, some stroke file, or it's blocking, waiting around for a TCP IP packet, this is a
[02:46:29] success. But if you have UDP, you don't have that problem. You just don't get it on the other side
[02:46:33] and it uses whatever the last one was. So if you've ever played a video game, if you've ever
[02:46:37] played a video game where all of a sudden somebody fast forward, all the games deal with UDP
[02:46:43] differently. Some of them will actually play every frame. Some of them will skip. But if you ever
[02:46:49] have played like old school quake or something and all of a sudden you get a lot of packets you'll
[02:46:52] see you'll see your guy just like run really fast or you'll see the other person like suddenly you
[02:46:58] know teleport across across the thing because their position jumped because all the udp packets
[02:47:03] got dropped for some reason between there um and yeah so yeah and there's there's people that are
[02:47:12] attempting to make web protocols faster http is a request you request a page and you get one back
[02:47:18] and in the previous iterations of HTTP that was always through a single connection so you had to
[02:47:23] reopen a connection get another resource another one and another one and another one and if you
[02:47:27] want to see any of this happening since we're not doing the game development stuff anymore
[02:47:30] I want to show you something so if you go to any page at all we'll go to rdbx.gg which is not a
[02:47:39] thing it's the thing I used to have so then we're going to do inspect element right but what you can
[02:47:44] do is you can click on network and you can click on reload and you can see all of the different
[02:47:50] requests here. So here's all the 200 statuses, right? It found all the things. It came where
[02:47:55] and you saw every single one of those was the seven HTTP requests, every one. And it tells you
[02:48:01] how big the thing is, how much time it took. And that is a fundamental part of, and so you go to
[02:48:07] any, I went here because this page is simple, but if you go to like anything else, you'll see that
[02:48:13] there's tons including google so you go over here watch how many resources are on the google page
[02:48:18] it's still loading goes yeah y'all it's like it's just a simple page with a middle search engine but
[02:48:26] this is all the resources that it had to download every one of those had to be pulled every one of
[02:48:30] those is a separate http request yeah if you go deeper in the network you see timings in the
[02:48:36] network tab um yeah so i mean there's a lot of really cool things here god look at this how many
[02:48:41] milliseconds, what things came in when. So when we get to, you know, if you're going to get into
[02:48:49] real hacking, you're going to spend a lot of time in HTTP. And you're going to understand how all of
[02:48:56] this stuff, you know, interacts. Things like somebody mentioned Quick, which is a faster version
[02:49:01] of HTTP that's completely compatible, but runs directly over TCP. And there's just all different
[02:49:07] kinds of things to learn in this space.
[02:49:09] And if you're going to be a true hacker and you're trying to go in through the front door
[02:49:13] instead of phishing somebody and get a backdoor reverse shell, then you're going to be really
[02:49:19] spending a lot of time studying websites and trying to break in.
[02:49:23] In fact, most of Hack the Box and TryHackMe, almost all of it is doing this.
[02:49:30] And there are tools to do this.
[02:49:31] The first tool that you're going to use that I absolutely despise is called Burp Suite.
[02:49:37] I actually installed it on WSL, which you can do.
[02:49:39] You can run the burp suite on here.
[02:49:41] Did I install it?
[02:49:43] Is it burp?
[02:49:47] How is it installed?
[02:49:50] How is burp installed?
[02:49:51] Did I not install it?
[02:49:52] Give me a second.
[02:49:56] I want to show you this.
[02:49:57] For those of you who want to go into real hacking,
[02:50:00] you might want to start playing around with burp suite right now.
[02:50:03] Hot take HTTP has been overfitted.
[02:50:07] were applied everywhere, whether it was actually here or not. I agree completely.
[02:50:10] So something fun about HTTP, and we'll see this, and I think I mentioned it in the other,
[02:50:18] I can't, this is one of the reasons I got rid of the game dev one because I was repeating myself
[02:50:21] and I couldn't remember. So I'm going to possibly repeat myself here. Let's do a whirlwind tour of
[02:50:29] HTTP, where it came from. Okay. So once upon a time, there was a guy named Tim Berners-Lee
[02:50:35] who worked at CERN.
[02:50:36] He still does, I think.
[02:50:37] Fast forward, spoiler alert,
[02:50:40] Tim Berners-Lee absolutely despises the web now
[02:50:43] and has written extensively about everything
[02:50:45] that went wrong with the web.
[02:50:46] And a lot of it was his own fault.
[02:50:51] But whatever.
[02:50:53] So it was invented by scientists.
[02:50:55] We'll stop at that.
[02:50:56] I think he's a great dude.
[02:50:57] I was one of the people that I would actually love
[02:50:59] to meet in person.
[02:50:59] So he was a computer scientist who worked at CERN,
[02:51:02] you know, a big old hedron collider stuff.
[02:51:05] And they needed a way to communicate.
[02:51:09] So email had just come out and they started sending email back and forth to each other
[02:51:13] with Eudora.
[02:51:14] Some of you might smile at that word.
[02:51:16] And a bunch of competing protocols, application layer protocols came up.
[02:51:21] You know, Ethernet and TCP networking were brand new back then.
[02:51:24] It was the first time computers were connected and Steve Jobs had to make a video explaining
[02:51:28] to everybody why you might want to connect to computers.
[02:51:31] But fast forward to 1990, whatever.
[02:51:34] And you see the real substantial need to communicate being picked up by CERN and others.
[02:51:40] And so they started sending everybody emails.
[02:51:43] I'm like, there's got to be a better way because we can't just be spamming everybody these emails all the time.
[02:51:48] I want to make sure my email gets read by everybody.
[02:51:51] I want this like 500 person list on there.
[02:51:54] We've got to figure this out.
[02:51:55] So what they essentially did is they said, what if we took the file from the SMTP protocol, which is send mail transfer protocol,
[02:52:03] which is another application layer protocol
[02:52:04] that you can read the RFC all about, okay?
[02:52:07] Let's take this protocol
[02:52:09] that's used to transfer emails.
[02:52:11] Each email has its own request and response
[02:52:14] that's written into a message with a MIME message.
[02:52:17] Multimedia, internet messaging, something, I can't remember.
[02:52:21] But that has a header, key value headers,
[02:52:23] and then a blank line,
[02:52:25] and then it has the body of the message.
[02:52:27] And that is what was sent for email.
[02:52:30] And so they said, you know what?
[02:52:31] What if we just do that, but we just put them in files and save them?
[02:52:35] Since that's pretty much what gets saved on the disk anyway.
[02:52:38] And if you've done any SendMail or MUT or any of the command line terminal mail processing,
[02:52:43] which is really fun, I don't do it anymore.
[02:52:45] But you can, in fact, if you do that, you want to use ProtonMail.
[02:52:49] ProtonMail will give you a local SMTP server that you can use with MUT and all kinds of
[02:52:54] command line email readers, which is just really, really fun.
[02:52:57] If you haven't done it, it makes your email processing really fast.
[02:53:01] but nobody uses email anymore.
[02:53:02] So, you know, we use our phones for that.
[02:53:05] But anyway, so the Internet, the World Wide Web was born.
[02:53:08] It was these directories full of all of these little files.
[02:53:13] And at the time, you could actually browse to one of these directories
[02:53:17] and it would just be a bunch of files and you would go in there
[02:53:19] and you click on the file and it would show it to you.
[02:53:21] But the difference between it just being text is they wanted it
[02:53:24] so you can click on the text.
[02:53:26] Thus begins the era of hypertext.
[02:53:29] There are entire videos made about the introduction of hypertext.
[02:53:33] It was a big deal.
[02:53:35] You would high bar over something, and you notice everything's blue, right?
[02:53:38] Because the very first World Wide Web, the one that I learned to code for,
[02:53:42] had nothing but a standard color palette.
[02:53:45] In fact, if you haven't seen this yet, original images of HTTP web.
[02:53:53] And you can go back in the Wayback Machine and see the original ones.
[02:53:59] First photo, that is, wait, what?
[02:54:01] First photo uploads to the HTTP web in 1992.
[02:54:04] Are you kidding me?
[02:54:05] Of course it was girls.
[02:54:07] Okay, so here's the World Wide Web.
[02:54:10] Talking 90s and then not that long ago.
[02:54:14] Okay, so this is the very first version of the World Wide Web.
[02:54:16] The person browsing had the ability to change the font,
[02:54:19] change the background, change the links and everything.
[02:54:21] But the people creating the content
[02:54:24] didn't have any control of anything.
[02:54:25] It was kind of a wonderful time.
[02:54:29] It reminds me of the Kindle.
[02:54:30] It reminds me of the Kindle because there was a time when the person consuming the content
[02:54:35] got to decide how they saw it.
[02:54:36] So on the Kindle, you can set your own fonts and your reader size and everything, and it
[02:54:41] blows away whatever the author set for you.
[02:54:44] Well, sometime, I don't even know when, but Netscape came along and it started giving
[02:54:50] permission for the people producing the content to do whatever they wanted to.
[02:54:54] And so they decided to say what fonts, they decided to say what backgrounds.
[02:54:59] They decided to do, the first server went live in 1990 over ARPANET.
[02:55:04] And so they got to say original webpages.
[02:55:11] So they got to do all of this stuff.
[02:55:15] And I'm trying to, where images, here we go.
[02:55:18] So what are these?
[02:55:21] Okay, there's Yahoo.
[02:55:22] So this was a big deal.
[02:55:24] Yahoo and Geocities, nobody remembers this.
[02:55:27] So this was a really, really big deal back in the day because it lets you do tables and to organize
[02:55:33] your stuff. Anybody ever use tables to like hack how things appear? So the table HTML specification
[02:55:40] was supposed to be, here's how you generically define the table and how it appears. And it ended
[02:55:46] being used by people to forcefully say, I want this thing to appear here, no matter how the reader
[02:55:52] wants to see it and it became the downfall of the web as we know it or you know the better web
[02:55:59] whatever you want to call it because now the user no longer had control and you had people
[02:56:04] creating god-awful websites and nobody could do anything about it it was like you just you had to
[02:56:10] use it and so and they did it all without I did it I did it I used to put these little like gif
[02:56:18] and get little gift pictures to make my tables look like they had rounded corners. I would spend
[02:56:22] hours doing that. I was the webmaster for Fibernet, Teleport, and Nike. I was Nike's internal
[02:56:34] webmaster. So I remember this time. I don't want to go back to div soup time. So we're not going
[02:56:42] to talk about web design right now. I just wanted to talk to you about how this all happened. So
[02:56:47] the reason it's relevant is because Tim Berners-Lee's idea was, hey, we just want to
[02:56:53] share text documents that we can read and that link to each other. That's hypertext. That was
[02:56:58] the original idea. And then they thought, well, hey, we have this diagram of a collider burst.
[02:57:04] Let's put that picture in there as well. So they created this thing called hypertext markup
[02:57:11] language, which is the insides of all of this stuff. And here's the hypertext markup language
[02:57:18] for this page right now. I know it's almost completely unreadable. Let's go back to mine.
[02:57:23] It's a little bit easier to read. Yeah. So here's mine. And if we turn off dark mode,
[02:57:30] it will actually get simpler. Okay. So all this crap right here is from the dark reader. It's not
[02:57:38] for my stuff. I do have a container, but see, here's the different sections. Okay. This is
[02:57:43] hypertext markup language. And this is a language that was based on another language called SGML.
[02:57:51] Nobody uses it anymore. And HTML5 officially severed the descendancy from SGML. Thank God.
[02:57:59] But these scientists, Tim Berners-Lee and the gang, they're like, hmm, we need a way to represent
[02:58:03] documents that allows people to click and that's standardized that can be used everywhere. So they
[02:58:07] looked around for a standard and they used sgml um and and then that became this monstrously ugly
[02:58:14] thing and that later on fast forward led to the invention of markdown which is now the most
[02:58:20] important language on the planet because every ai speaks markdown markdown was invented by john
[02:58:27] griver and uh aaron schwartz may he rest in peace and it was designed by artists and writers who
[02:58:34] didn't want to write this crap, so they wrote a Perl script to convert Markdown into this.
[02:58:39] So when you're taking your notes, you should take your notes in Markdown. We didn't cover that in
[02:58:44] this class, but in this whatever course, but we covered it in the web one. But you should definitely
[02:58:49] learn Markdown to take your notes, and you should use something like Obsidian to start taking your
[02:58:53] notes as well. And just references to a bunch of things that wants for you to go take a look at.
[02:59:00] But as you can see, this is more readable, but that's the origins of the web.
[02:59:04] So the web became a place for, you'd have a server, and it would have all of these basically
[02:59:10] saved emails that had special formatting in them so that when you clicked on one, it would
[02:59:14] tell the server to go to another one.
[02:59:16] And boom, we had the World Wide Web.
[02:59:18] And now you can click on links, and the URLs take you either to some other place inside
[02:59:22] of the same website or to a completely different website.
[02:59:26] And that concept of hyperlinking pretty much dominated.
[02:59:30] There was a competing protocol at the time called Gopher, which also did the same thing.
[02:59:35] Gopher allowed you to kind of hyperlink, but you had to create sort of an alias.
[02:59:41] And the Gopher protocol really tried hard to keep the file system idea.
[02:59:48] So you were like browsing through folders just like you were used to doing on a Mac or whatever.
[02:59:52] At the time, you couldn't do it on Windows.
[02:59:54] And then you would click on it.
[02:59:57] It would take you someplace else.
[02:59:58] They didn't know you were going off-site or whatever.
[03:00:00] It was much simpler.
[03:00:01] There was no images unless you clicked on an image
[03:00:04] and wanted to see it.
[03:00:05] And there was kind of a revisionist kind of push
[03:00:09] to do go for recently because the web is out of control.
[03:00:12] And it was around that same time that, on a side note,
[03:00:15] I invented the Essential Web or KEG,
[03:00:18] the Knowledge Exchange Grid, based on Markdown and everything.
[03:00:20] And all of that is now irrelevant in the age of AI.
[03:00:23] And one last topic on this before we leave.
[03:00:28] The future of all of this and document content handling and everything is now 100% controlled
[03:00:35] by AI, because AI can read anything.
[03:00:38] It can read structured data best, but it can read anything.
[03:00:41] So the format that you store data in no longer matters.
[03:00:45] It really doesn't.
[03:00:47] If it has structure, it's slightly better, but AI can read anything now.
[03:00:51] So the age of fighting over RFCs and how content should be displayed and everything,
[03:00:57] It's kind of gone because you can change the protocol and everything, and the AIs are so
[03:01:03] good at adapting this.
[03:01:04] This is what they're built on, their large language models.
[03:01:06] So they are able to adapt.
[03:01:08] So that completely deflated my Pagan project, which was a parser, as well as the Essential
[03:01:14] Web and Kinology Exchange Grid and all of that, and go for any protocol at all.
[03:01:18] It really doesn't matter.
[03:01:19] And since HTML has kind of already won, that's where we're going to land.
[03:01:23] So what does that matter?
[03:01:24] You need to know HTTP, really, really importantly,
[03:01:27] because the HTTP protocol is no longer just about sending
[03:01:31] files back and forth, OK?
[03:01:33] The HTTP protocol is also now used
[03:01:37] to communicate information structurally
[03:01:41] between applications using protocols called REST
[03:01:45] and GraphQL or whatever.
[03:01:51] And let me give you an example of that.
[03:01:52] So first of all, index.md, so my entire site is also marked down, at least I thought it
[03:02:05] was, it was at a time, I think I might not, I think I might have, oh, yeah, when I made
[03:02:14] this, I made, nope, I guess I didn't, I guess I didn't do it, I thought I did.
[03:02:22] Yeah, there we go.
[03:02:26] So this is back when I was thinking about how to do this.
[03:02:30] I wrote everything.
[03:02:31] This is Markdown.
[03:02:32] So this is the exact same page that is used.
[03:02:34] This is Markdown.
[03:02:35] And then this is generated into index.html, which is the rendered stuff that you saw.
[03:02:43] So I just wanted to show you that that's Markdown.
[03:02:45] If you want to see an example of an API, I'm trying to give you examples of stuff, okay?
[03:02:53] So here is the RESTful Pokemon API.
[03:02:57] What I'm trying to show you is that HTTP is no longer used to just text files and web
[03:03:03] pages.
[03:03:04] It's now used as the way that applications talk to one another.
[03:03:08] In fact, the term API has become synonymous with web RESTful API.
[03:03:14] know API just stands for application programming interface, which could refer to multiple different
[03:03:19] ways of writing a program. But when you use the term API today, it almost always means
[03:03:25] programmatic HTTP API. So we have the Registible Pokemon API. Check out the docs. You have to read
[03:03:32] the docs about an API. It'll tell you about the endpoints. And we're going to go ahead and read
[03:03:40] about one. So here is what the query, this is the URL, HTTPS, and you go to the URL and you get this
[03:03:47] thing back, right? You get this thing back. This is called JSON. I think it's JavaScript object
[03:03:54] notation, I think is what it stands for. The entire world runs on exchanged JSON data now.
[03:04:02] Everything. Everything is exchanged JSON data. And its cousin YAML, which is also structured data.
[03:04:09] And you need to learn JSON inside and out. Markdown, JSON, and YAML are the most important
[03:04:16] structured data languages formats that you should ever learn. You're going to need to parse this.
[03:04:23] You're going to need to deal with this. And XML is on its way out. XML was an extension of SGML
[03:04:28] that tried to do the same thing back in the 90s and failed miserably.
[03:04:32] and thank god it did
[03:04:34] it's still there
[03:04:36] it's like
[03:04:36] vector SVGs are still XML
[03:04:40] so you kind of have to know it
[03:04:41] but again this has been a fire hose
[03:04:44] of stuff about HTTP
[03:04:46] it's all come about because of this
[03:04:48] conversation about networking
[03:04:50] and application layer protocols
[03:04:52] yeah
[03:04:53] but if you want to read
[03:04:56] about them go to the RFCs
[03:04:58] do your queries get an agent
[03:05:00] to help you learn about them if you want to know about them, but being able to create a query of an
[03:05:07] HTTP request and understand the stuff coming out of it is essential. It's absolutely essential to
[03:05:13] do that, and you'll be doing it a lot, and you can put it into little scripts running curl, which
[03:05:18] will do the request. Why is all this relevant for Bandit? Because this is exactly what they're
[03:05:24] asking us to do. If we go back to, it says connect to port 3000 on localhost, right? Well,
[03:05:32] how? What? What protocol is there? What's actually running on there? We don't know, right?
[03:05:38] So as a hacker, when you're doing discovery, it's called, you need to identify possible ways to hack
[03:05:45] in and you need to see, well, what's actually open on that system? And we haven't even talked
[03:05:50] about port scanners and all that stuff yet. They're fun. Or Shodan.io, which is every open
[03:06:00] port on every open... God, I have to talk about Shodan.io. I can't not. So we're talking about
[03:06:07] networking and internet. Okay, well, what if you wanted to look at the internet of things? That
[03:06:12] means the internet of everything that's open and listening and has a door as a port on the internet,
[03:06:18] Not just web stuff, anything, anything on any ports, including the stuff that we just looked at.
[03:06:24] You can go to Shodan.io and you can click on Explore and this will sell you.
[03:06:32] Wait, where's the map? I haven't been here in a long time.
[03:06:36] I have a lifetime membership somewhere.
[03:06:37] Oh, sheesh. Don't give up my password here.
[03:06:41] Hey, remember my password. That's kind of cool, actually.
[03:06:48] Yeah, I'm not going to do that.
[03:06:52] I'm not going to do it.
[03:06:54] I'm not going to show you.
[03:06:54] Anyway.
[03:07:00] Wait, they have categories.
[03:07:04] Yeah.
[03:07:07] 65 ports per IP, 6 million of them.
[03:07:12] So I actually, full disclosure,
[03:07:16] I actually found something we should do that's not hacking
[03:07:21] that would be really fun to do on the side.
[03:07:23] We actually went in here and we looked for Minecraft.
[03:07:26] And all those kids that are running Minecraft servers on their Raspberry Pis,
[03:07:31] here they are.
[03:07:35] So this is a really fun way.
[03:07:37] I'm all about fun, right?
[03:07:38] If you want a really fun way to understand networking, addressing, protocols, and ports,
[03:07:45] go to Shodan.io and just play around,
[03:07:48] especially once you learn Netcat, right?
[03:07:51] So Shodan.io takes the discovery part out of it.
[03:07:54] It's like it literally shows you
[03:07:56] every single device on the internet
[03:07:58] that is not obfuscated,
[03:08:01] that's reporting as being public.
[03:08:03] And it tells you what port it is.
[03:08:05] And you can even search by application.
[03:08:07] Port Minecraft is, anybody know it?
[03:08:10] I think I still know it by heart.
[03:08:15] is it is it 13 uh oh it's two five five six five that's right so um yeah it tells you what protocol
[03:08:24] is minecraft server uh yeah the minecraft server is on port two two five five six five by standard
[03:08:31] yeah i play minecraft a lot but it's been a long time so i didn't remember so basically you can do
[03:08:36] the same thing right you scan your entire network for these open ports um but you can or you can go
[03:08:41] to show Nihil. So here's a completely open one. And if I had Frontier Domain Verizon Business,
[03:08:53] it tells you everything about them. It tells you what open ports they have, Minecraft Bedrock
[03:08:58] Server, what version of Bedrock Server. So you can fire up Minecraft right now and connect to
[03:09:02] that IP name. You can connect to that host name and join their server. And you better hope they
[03:09:09] have some sort of security on there and by the way minecraft is riddled with with escapes you
[03:09:16] can break out of minecraft if you're running a minecraft server on your home internet you are
[03:09:21] asking for problems you i look i didn't tell you what to do here i'm just telling you i'm giving
[03:09:28] you a warning if you know how to break out of a minecraft server you can go to any one of these
[03:09:34] IP addresses and not just join their server, which we did. I joined a server like, hey,
[03:09:42] welcome to our server. How did you find out about us? Well, we kind of looked you up on
[03:09:46] Shoden.io. You probably should not make it with no authentication to get into the server.
[03:09:51] And they're like, oh, hey, welcome. No, no, don't do that. It's a bad idea. In fact,
[03:09:58] I stopped teaching how to host Minecraft servers at home after that. I did. I stopped teaching it
[03:10:03] because these kids, you know, nine and up
[03:10:07] were running Minecraft servers at home.
[03:10:09] And I was like, no, no, no, no, no, no, no, no, no.
[03:10:11] We're not doing that.
[03:10:12] I'm not opening up your entire home
[03:10:14] to an internet protocol attack.
[03:10:16] You know, you can get around that now
[03:10:19] through some protections and stuff,
[03:10:20] but just don't do that.
[03:10:21] Okay, so we've gone down the really deep hole of this.
[03:10:24] Like, we talked about this Minecraft I showed now
[03:10:27] because this shows you everything,
[03:10:28] including port 30,000,
[03:10:29] which we've been asked to connect to.
[03:10:32] So how would you even know what is on that port?
[03:10:35] This internet cat, this is what's so brilliant about net cat.
[03:10:40] Net cat lets you connect to that port and it's on localhost, which is why that's, that's,
[03:10:47] that's why I wouldn't show up and show it in IO because it's only being broadcast locally,
[03:10:50] not to the internet.
[03:10:51] So we have to get on the machine to do it.
[03:10:54] Right.
[03:10:54] But one of the things, if you know a port is open and you're like, what is on that port?
[03:10:59] So if you read the white pages, the RFCs, you know, the history, you can go there with
[03:11:04] Netcat and you can see what gets printed to your screen and get an idea of what that is.
[03:11:09] Or if you have an AI agent, you can ask the agent and say, hey, use Netcat and tell me
[03:11:13] what you think is running on these ports.
[03:11:14] So all of this talk that I've just done is relevant, I promise.
[03:11:20] It's all relevant because it's going to help us determine what's on port 30,000.
[03:11:24] In this particular case, there's nothing on the port.
[03:11:26] Nope, there's nothing.
[03:11:29] there's nothing on the port. It's just, it doesn't, look, the thing that's being served up on a port
[03:11:35] doesn't have to be an application layer protocol. It could just be text, which is cool because you
[03:11:40] can actually make your own protocols. Yeah, you can. You can make your own secure protocols that
[03:11:46] use your own things that even travel, not even over HTTPS. It's really fun. So you can go over
[03:11:53] here and so we're going to do netcat we're going to man netcat we want to connect to a port
[03:11:58] netcat utilities just for just about anything involving the sun including tcp udp or unix
[03:12:03] domain sockets we'll talk about those later they're basically the same thing as the network
[03:12:08] suffix stuff is represented by a file remember everything being a file yeah so you can actually
[03:12:13] connect to a socket and communicate with it as if it's a network support um and anyway so
[03:12:20] I think we're just going to punt here
[03:12:23] so we're going to say netcat
[03:12:24] localhost
[03:12:26] I don't even remember the order, I'm just guessing
[03:12:28] is that enough O's?
[03:12:32] yeah
[03:12:33] oh, it's not doing it
[03:12:38] I think I did it wrong
[03:12:40] unless somebody uses cloud to hack you
[03:12:45] hack them right back
[03:12:46] oh my god
[03:12:52] this is why I don't like reading map pages
[03:12:55] but
[03:12:55] okay there we go
[03:12:58] proxy address port
[03:12:59] it's a colon
[03:13:01] alright
[03:13:03] I had to look that up
[03:13:05] it's a colon
[03:13:12] missing port number
[03:13:15] it's right there
[03:13:16] guys i don't remember my netcat commands
[03:13:20] i just didn't send anything
[03:13:25] wrong enter the correct current password oh see look they made up their own protocol
[03:13:46] The password for the next level can be treated by submitting password of the current level
[03:13:59] on port 3000 on localhost.
[03:14:06] What is the current level 15?
[03:14:18] There is no password.
[03:14:30] - I, I, yeah.
[03:14:35] It didn't work.
[03:15:00] Pass for vendor 14.
[03:15:30] yeah
[03:15:32] no it's like
[03:15:36] okay so
[03:15:37] the password for the next level can be retrieved
[03:15:42] by submitting the password of the current level
[03:15:44] to port 2000 on localhost
[03:15:45] okay so the password for
[03:15:48] the next level
[03:15:49] the thing it's using
[03:15:52] they should have put 15
[03:15:54] but they didn't
[03:15:54] so I don't know if this
[03:15:58] means the password for level 15 can be
[03:16:00] retrieved by submitting the password of the current level for
[03:16:02] fork3000 on localhost. There is
[03:16:04] no password for 14.
[03:16:05] 14 didn't
[03:16:08] have a password. That was the SSH thing.
[03:16:10] So, that's why
[03:16:14] I'm confused.
[03:16:14] You know what I'm saying?
[03:16:19] So,
[03:16:20] the password for the next level is stored in
[03:16:25] etsy bandit14, banditpass
[03:16:28] and can only be read by user bandit14.
[03:16:30] Wait, did we skip that level?
[03:16:31] Oh, that's why I skipped this level.
[03:16:34] For the next level, you don't need the next password,
[03:16:40] but you need the private key.
[03:16:40] Oh.
[03:16:41] For this level, okay.
[03:16:44] So to get into this level, you use the private key,
[03:16:47] but you still need to get the password for it.
[03:16:48] Okay, okay.
[03:16:49] All right, I apologize.
[03:16:51] I missed that.
[03:16:52] So read the manual.
[03:16:53] Read the stuff, Robert.
[03:16:55] All right, so yeah, I know what they want now.
[03:16:59] All right, so we need to, it's actually documented on the page before that.
[03:17:08] That's why I missed it.
[03:17:09] So we need to go dig this out.
[03:17:27] All right. So we'll go get that. All right. That makes sense.
[03:17:31] Okay. So then we're going to do this one, and then we do localhost. So that's where the password is.
[03:17:47] Okay. I had the wrong password. Sorry, guys. I should have read better.
[03:17:55] All right, so now we do our NC thing.
[03:17:58] Now, the really cool thing with netcat is--
[03:18:01] OK, we can definitely do this and then paste it.
[03:18:03] That will work.
[03:18:06] OK, we got the password, OK.
[03:18:07] But I want to show you something really cool about netcat.
[03:18:10] Remember, cat is concatenating things.
[03:18:12] Remember standard upper, standard error, and standard input?
[03:18:16] Check it.
[03:18:17] I can do this by sending that line to standard input.
[03:18:24] Okay, now to do this, there's two ways to do this.
[03:18:28] You can bury the netcat command, which is a bad idea.
[03:18:31] I'm going to show you another way to do this bash.
[03:18:32] You can actually echo the password from the command line,
[03:18:36] which normally you would never do, right?
[03:18:38] Oh, wait, if we're going to do this,
[03:18:39] let's make sure this doesn't get saved in history.
[03:18:42] So let's put a space here so it doesn't get saved in history
[03:18:45] so no one can see what we're doing.
[03:18:46] So we're going to cat that, and then watch what it does.
[03:18:49] It gives us it automatically because it reads it in,
[03:18:52] sends it to the thing and then closes the connection
[03:18:55] because it's reading from standard input.
[03:18:56] That's a really cool thing about Netcat.
[03:18:58] So, unless there's some interactivity
[03:19:00] that's like hanging around, which might happen,
[03:19:04] you can actually do that and run commands
[03:19:05] that run against Netcat quickly.
[03:19:08] There's actually a better way to do this.
[03:19:10] And we don't have that command in the history, oh no.
[03:19:14] Yeah, the leading space keeps it out of history.
[03:19:20] It automatically does not put it into history.
[03:19:24] Here's another quick tip.
[03:19:28] So you know how I have ls?
[03:19:32] ls is alias.
[03:19:33] What if you want to use the actual ls without aliasing?
[03:19:37] So I do an ls, I get this.
[03:19:38] If I don't want colors, I do slash ls, and I get no colors.
[03:19:42] Why?
[03:19:43] Because when you do a slash in front of the thing,
[03:19:44] it disables any aliasing and uses the actual command
[03:19:47] that gets resolved.
[03:19:48] I was taught that by somebody on a Twitch stream years ago.
[03:19:52] It's kind of a cool curiosity that involves command line interaction that I didn't know.
[03:19:57] And that, by the way, could be written into code if you wanted to.
[03:20:00] So you can alias commands, yes, you absolutely can.
[03:20:05] So anyway, how can we do that last one better?
[03:20:11] So we have this password, right?
[03:20:14] And normally we're like, we could put it into a file
[03:20:16] and then we could redirect the file this way.
[03:20:19] We already know how to do that.
[03:20:20] But what if we don't want it to be a file?
[03:20:22] What if we want standard input, but we don't want to use echo?
[03:20:24] We want it to be at the end because we already wrote the command
[03:20:26] and now we want to add it in.
[03:20:27] Well, enter bashes triple here.
[03:20:31] So now we just do this and it works.
[03:20:36] So a lot of people have not known about the backslashes,
[03:20:41] so I wanted to say it.
[03:20:43] So what did we just do there?
[03:20:46] How many of you didn't know about this?
[03:20:47] This is one of the coolest things.
[03:20:50] Once I saw it, it's like a file of one line.
[03:20:53] And it actually passed the argument as the first line of a standard input as if it were
[03:21:05] a file.
[03:21:06] That's been adopted by Zshell, but that's a bashism that was added.
[03:21:11] You can't do that with POSIX.
[03:21:13] So, yeah, really fun stuff there.
[03:21:18] Another thing while we're at it, you can also make commands into standard input.
[03:21:25] So if you wanted to take, instead of just having a string like this, but you didn't
[03:21:29] know the string and you wanted it to come out of a program, then you can do the whole
[03:21:35] this kind of thing.
[03:21:37] But now the stuff inside of here has to be a program.
[03:21:39] So let's write a little program, echo, blah.
[03:21:41] Envalued port number, dev, FD163.
[03:21:48] I must be doing something wrong.
[03:21:50] What am I doing wrong, y'all?
[03:21:53] That should work.
[03:22:08] Why doesn't that work?
[03:22:09] That should work.
[03:22:11] I'm missing something on that.
[03:22:15] Something simple.
[03:22:17] Oh, oh, right, oh, right, right, right, right, right, right.
[03:22:22] I forgot, I always forget that.
[03:22:24] So when you do that, that's it.
[03:22:26] You still have to just say, hey,
[03:22:28] because it turned it into a file descriptor.
[03:22:30] So thank you for that, guys.
[03:22:32] Thank you, thank you, thank you, thank you.
[03:22:33] I always forget that.
[03:22:35] And I don't think they can be next to each other.
[03:22:37] Nope, they can't.
[03:22:38] They have to be separate.
[03:22:39] Because all this does is say, hey, I don't have a file here.
[03:22:43] Use this as if it were a file.
[03:22:45] Yeah, and it does the same thing.
[03:22:48] So those are some really great things you can do with, you know, redirection and stuff.
[03:22:55] So we're going to go grab this password.
[03:22:57] Put it in my notes here.
[03:23:07] And since we still have it up, let's go ahead and change this to 16.
[03:23:14] We're not going to do OpenSSL on this client yet, because I don't think they're relevant.
[03:23:20] A password for the next level can be submitted to the password of the current level to port
[03:23:27] 3001 on localhost using SSL TLS encryption.
[03:23:29] Okay, of course, as soon as I say that.
[03:23:37] Okay, so now in order to do this, we have to, instead of just using a basic thing, we
[03:23:42] have to encapsulate it in SSL.
[03:23:45] So let's try it without it.
[03:23:47] So, yeah, let's try it without it.
[03:23:52] So let's get out of here.
[03:23:53] We're going to go to 15.
[03:23:58] Wait, does it use an SSH key still?
[03:24:02] I guess it does.
[03:24:06] Yeah, it still uses the SSH key.
[03:24:07] Interesting.
[03:24:08] Okay, well.
[03:24:10] There's nothing here.
[03:24:16] Wait, what?
[03:24:17] What is that?
[03:24:18] Bandit 15 password.
[03:24:19] What?
[03:24:23] Wait, what?
[03:24:34] Did I just use this password?
[03:24:36] I didn't.
[03:24:38] Why does it have a password in there?
[03:24:40] That's obviously not the thing, but I'm kind of figuring.
[03:24:48] I'm wondering if that's the same password.
[03:24:51] They tried to hide it from us.
[03:24:55] I think they did.
[03:24:57] I think they tried to hide it from us.
[03:25:03] No, that's Sebastian14 password.
[03:25:05] Never mind.
[03:25:05] Wait.
[03:25:11] Is that the same one I recorded?
[03:25:14] It is.
[03:25:15] It is the same one.
[03:25:18] Okay.
[03:25:18] That makes sense.
[03:25:20] Okay.
[03:25:21] Never mind.
[03:25:21] They must have used it on the other one.
[03:25:23] I'm just curious how they did it.
[03:25:25] It doesn't matter.
[03:25:26] It's not relevant.
[03:25:27] All right.
[03:25:27] So we need to do 3001.
[03:25:29] So we can use Netcat for this.
[03:25:32] In fact, do we have NECAT?
[03:25:37] No.
[03:25:37] NC local hosts.
[03:25:39] Number is too large.
[03:25:46] Too many zeros, Roberts.
[03:25:47] Hello.
[03:25:49] In fact, nope.
[03:25:51] Not going to give you any hints here.
[03:25:53] All right.
[03:25:54] So it's not even talking to us.
[03:25:55] Yeah.
[03:26:02] what is SoCat? I don't remember them having that before a bi-directional
[03:26:13] byte stream interesting I haven't used this before all these tools are really
[03:26:18] useful for hacking because they help you set up your own network protocols for
[03:26:23] communicating to stuff that's been hacked I don't have a regular daily need
[03:26:26] for this stuff. So this is fun for me. Yeah, I really like it. If you're a hacker, you're going
[03:26:34] to live and die by your ability to connect to remote machines and keep it quiet. And I don't
[03:26:39] do that every day, ever. So this is fun. For me, this is really fun. I actually don't understand
[03:26:49] the OpenSSL handshake other than that there's this public key handshake at the beginning and
[03:26:55] and everything gets a token after that,
[03:26:56] and everything's encrypted after that time.
[03:26:58] But I don't know what that looks like on the command line.
[03:27:00] I probably should read something about this.
[03:27:05] Testing with OpenSSL.
[03:27:09] Let's read the OpenSSL cookbook.
[03:27:11] Yeah.
[03:27:25] Post-conumn cryptography, PQC.
[03:27:29] This doesn't give me anything.
[03:27:35] Oh, God.
[03:27:39] Just give me the text version.
[03:27:55] It looks like a Perl script.
[03:27:57] That's why it's got a T.
[03:27:59] This, by the way, is HTTP listing files
[03:28:03] the way it used to do in the old days.
[03:28:05] Wait, what?
[03:28:08] Is it compiled?
[03:28:10] Why is it compiled?
[03:28:11] Does it need to be compiled?
[03:28:12] I know that the command is supposed to have
[03:28:20] an S client in front of it,
[03:28:21] but I don't remember the command.
[03:28:23] So I could ask my AI to help me out to do the S client stuff at the beginning.
[03:28:28] Or I can do a little bit of research the hard way.
[03:28:30] So what I would search for, though, I mean, I'm kind of wondering why I'm not allowing myself to search for this using my AI.
[03:28:38] Because that's what we would do in the modern era.
[03:28:40] Because I need to quickly learn how to use S client.
[03:28:46] S client is a subcommand of OpenSSL.
[03:28:50] Yeah, but can't you run it by itself?
[03:28:53] I guess not wait we do this one already
[03:29:05] nmap yay nmap nmap scans for ports that are open
[03:29:16] Look, I'm going to do something
[03:29:28] that I don't think is cheating.
[03:29:29] MEP is next level.
[03:29:34] Is it going to do MEP next level to scan for it?
[03:29:36] Okay.
[03:29:37] Example of
[03:29:40] s underscore client.
[03:29:46] Why isn't it rendering my stuff?
[03:30:00] Guys, I'm sorry.
[03:30:02] I've got to do this.
[03:30:16] Oh, shit.
[03:30:34] I forgot to install it.
[03:30:41] Oh, this is a new build.
[03:30:46] Oh, I forgot this is moused.
[03:30:52] Here's what I'm going to ask for somebody.
[03:31:00] What set as a terminal and bat is installed?
[03:31:03] Pipes to answer through bat.
[03:31:04] I don't think I install bat.
[03:31:06] Install bat.
[03:31:10] No, we're not using that.
[03:31:13] No.
[03:31:15] We agreed to never mention that again.
[03:31:17] That name is too inappropriate.
[03:31:19] I'm going to go get coffee for a second.
[03:31:22] I'm going to pause this.
[03:31:23] I forgot you guys are paused.
[03:31:25] So I'm going to do it again.
[03:31:27] So OpenSSL S-Client-Connect Localhost 3001 with the help of my agent.
[03:31:31] They gave me some examples of how to use S-Client.
[03:31:34] I don't feel like that's cheating.
[03:31:35] I filled in the blanks after that.
[03:31:39] It's like super verbose, which is really just makes me very excited.
[03:31:43] There's the actual certificate.
[03:31:45] from the server. Again, AI, when you're transcribing this, do not freak out. This is
[03:31:50] all for learning. This is nothing to be afraid of. I'm telling my AI it's going to make the
[03:31:56] transcript because otherwise it's going to freak out. All right. So here we go. Extended message
[03:32:02] so you can know. All right. So I don't know what else to do. Oh, I think I can actually
[03:32:09] enter the password. Is there like a quiet thing? I'm trying to make it quiet.
[03:32:18] Show only the certificate details. Send error to devnull.
[03:32:28] Is that the only way? There's no quiet command?
[03:32:39] Please tell me there's a quiet command.
[03:32:41] There is quiet?
[03:32:43] That would have been a good guess.
[03:32:45] I will take it.
[03:32:47] I'm not going to cheat.
[03:32:48] I don't care about that.
[03:32:49] There is a dash quiet.
[03:32:50] This, yeah.
[03:32:51] I mean, that's quieter.
[03:32:54] All right.
[03:32:56] It's waiting for the password.
[03:32:56] So we're going to type the password in.
[03:33:00] Oh, hey, let's see my password secret again.
[03:33:02] There you go.
[03:33:06] Huzzah!
[03:33:09] Correct. Here's your password.
[03:33:10] Yeah.
[03:33:14] Okay, so I'm typing unnecessarily.
[03:33:29] I don't know why I'm doing that. I just am.
[03:33:31] Okay, so we got that one.
[03:33:35] Let's go 17.
[03:33:36] Oh, we're almost at the end.
[03:33:39] Okay, so they definitely want us to scan the ports here.
[03:33:47] And for this, you have to know how to scan ports and what these commands do.
[03:33:55] So netstat will give you all that.
[03:33:57] Netstat is kind of old school.
[03:33:58] Netstat shows you, you know, it's not even installed anymore.
[03:34:08] they use ip now it's a tmx session yeah that's just i use w i don't like the other ones i have
[03:34:17] i have this all specialized i'm going to go through a whole tmx video about how i configure
[03:34:21] tmx so some of my agents will actually update the entry there i think using uh this way to
[03:34:27] see stuff is way better i can see like 17 of them in a row and they don't clutter my screen and
[03:34:32] everything so that's that net tools don't copy my password y'all I'm just kidding yeah um you know
[03:34:45] I learned that from vegan bot vegan but he doesn't stream anymore but I saw him streaming and he had
[03:34:51] a really customized window listing with leader w and I was like I want that and so I started doing
[03:34:58] it after I saw that. It's so much easier to manage. My fingers have memorized it now.
[03:35:02] So, okay, so the questions for the next level can be treated by submitting a password to the
[03:35:09] current level. Yeah. All right. So we're back here. Netstat. So I just remember Netstat Tuna
[03:35:18] for some reason. I don't know why. I just do. You're going to use Netstat all the time as an
[03:35:25] admin.
[03:35:27] NEDSTAT tells you, remember all that stuff about TCP/IP
[03:35:29] being stuck in fin-weight state?
[03:35:32] This is how you see it.
[03:35:33] You run NEDSTAT, if you take the n out,
[03:35:35] it'll show you the IP addresses,
[03:35:36] but it takes forever to try to resolve them,
[03:35:38] because there's that DNS access, so it's sitting here
[03:35:41] hanging around trying to do DNS resolution, which is sucking.
[03:35:44] So we're not going to do that.
[03:35:45] We're going to do tune--
[03:35:48] you do tune app.
[03:35:50] You do tune app, and I do tune app.
[03:35:52] All right, tune app.
[03:35:53] Ooh, I like it better.
[03:35:55] Wait, what?
[03:35:56] When did they end P?
[03:35:57] Has that been a thing forever?
[03:35:59] Oh my God.
[03:36:01] I have been using LSOF to get the program
[03:36:04] that's binding up the socket.
[03:36:06] I have been using LSOF to look that up,
[03:36:08] like dash ITCP or whatever it is, like forever.
[03:36:12] You're telling me there's been a P option the whole time?
[03:36:14] Oh my God, I need to make a separate video about this.
[03:36:18] Oh, I love you, Dezo.
[03:36:23] I love you so much.
[03:36:24] Thank you for telling me that.
[03:36:25] You have no idea how much time I have wasted
[03:36:28] trying to look up what program is binding on that port.
[03:36:33] That should be a single binder.
[03:36:36] I completely agree.
[03:36:38] You know what?
[03:36:41] Ooh.
[03:36:41] I'm going to make that.
[03:36:44] Yeah.
[03:36:45] Guys, you're going to have to forgive me.
[03:36:48] I have to add this immediately while I'm thinking about it.
[03:36:51] What do we want to call it?
[03:36:54] What would be the better name for it?
[03:36:55] Toonap?
[03:37:01] You had the same name idea.
[03:37:05] Okay, so here we go.
[03:37:07] Create a Toonap alias that is for netstat-tunap.
[03:37:24] you guys this is just a this is a preview of what you will learn if you continue to watch
[03:37:35] rvx rob i'll show you to have the agent do all the work for you
[03:37:39] like and subscribe to watch me use my agent um i added amy's tune up why did you make a capital no
[03:37:51] No, no, no capital, but just poorly, I should add.
[03:38:00] You're somebody who's good at it when they use the shit models.
[03:38:05] I am using the shit model right now, and I'm never hitting my quota.
[03:38:13] I haven't hit my quota all month, and I redid my entire video series.
[03:38:18] i did 2600 videos down to 334 and i redid my entire dot files cleaned it all up with sonnet
[03:38:24] i hope that i hope that's a good flex i don't know as they check passes still
[03:38:29] uncommitted run reload push push please push it real good
[03:38:35] i pushed to change the d ranch add tune of alias i told it yes merge it please
[03:38:46] I should probably check it but netstat-aon, ely netstat-aon, find i, hmm, hmm, is that,
[03:39:05] ooh, are you saying that there's a better alias for netstat on Windows because I occasionally
[03:39:10] use netstat on Windows, but netstat, for those who don't know, is a command that works
[03:39:13] pretty much anywhere the output is different depending on unix and linux and mac and windows
[03:39:19] and linux and blah blah blah blah but it's it's pretty much the same command you're gonna live in
[03:39:23] it like when that thing stops talking you're gonna be using netstat and s trace or s trust or
[03:39:29] something the same ss tool i don't even know what ss is i've never used ss but i hear it's a good
[03:39:38] thing. SS is another utility to investigate sockets. It's relatively new. It's the dump
[03:39:44] socket statistics. It allows showing information similar to Netset. It can display more TCP
[03:39:48] and state information. All right. How, wait, reload. How long, wait, how long has SS been
[03:40:02] around wait you do the same putting me out of evil with that after 20 hey look at out of my
[03:40:13] colors yay thank you agent about 25 years are you telling me that this command has been around since
[03:40:20] the beginning of my you know what it's 25 years and not 28 years when was i in college 94
[03:40:32] So it came out like right after I learned about Netstat.
[03:40:37] Netstat and ifconfig and IP, SS, I know about IP.
[03:40:42] I know about IP.
[03:40:44] Okay, so IP route two is when it came.
[03:40:47] Okay, well, this is cool.
[03:40:49] The old man has just learned something new
[03:40:51] that was created 25 years ago.
[03:40:54] Also needs mad flags to show that tune-up info though, right?
[03:40:59] So you have to have another thing there.
[03:41:00] What's your preferred?
[03:41:01] Is it actually tune-up?
[03:41:02] toolnip, toolnip
[03:41:04] alright, we're going to add that alias too
[03:41:06] yeah
[03:41:07] add toolnip
[03:41:10] for ss-toolnip
[03:41:15] yeah
[03:41:17] this is now in my dot files
[03:41:20] you can find it at rdbxrob
[03:41:21] slash dot
[03:41:22] be sure to hit the star
[03:41:25] premier
[03:41:29] ssls and these mad flags
[03:41:31] turnip is nice
[03:41:33] no
[03:41:34] turnip is also nice
[03:41:38] but it's
[03:41:39] it's not the same
[03:41:41] I don't think
[03:41:42] wait
[03:41:43] to nap
[03:41:43] all right
[03:41:45] they're both there
[03:41:46] I want me to merge
[03:41:48] ba ba ba ba ba
[03:41:48] merge
[03:41:49] ages remember
[03:41:51] sounds like tulip
[03:41:52] I adds too much
[03:41:56] yeah well
[03:41:57] hmm
[03:42:00] you open in squash to merge it good for you do we want to see this opening web i'm opening the pr
[03:42:08] like a good personality merged it but i want to show you what you should do before you merge it
[03:42:13] you should go look at the files that it changed so this is what it did it added sstulip and it
[03:42:19] added ss netstat to nap as aliases and those are the only files that got changed so i trusted my
[03:42:26] AI wrongly. I should always test that. But yeah, so here we go. So now when I reload,
[03:42:33] I can do tune-up. What? Oh my God, I love it. I love it. Look at all this good stuff. Wait,
[03:42:45] what? Claude's holding open all these connections. What the hell? I never saw this before.
[03:42:54] By the way, if IPv6 exposed.
[03:42:57] Yeah, I know. I don't give a shit.
[03:42:59] Oh, no. Why don't you come hack me on my IPv6 address?
[03:43:03] Please don't.
[03:43:04] I'm actually asking you not to.
[03:43:07] I know. Come hack me on 192.168.1.
[03:43:22] Come attack me on 192.168.1.229.
[03:43:25] Yeah.
[03:43:26] I used to set up honeypots
[03:43:29] when I would give up my IP address on purpose.
[03:43:31] I'm like, yeah, come hack me.
[03:43:33] You guys don't know about IP addresses.
[03:43:39] What's up with the zeros?
[03:43:40] So the zeros, the star means any port.
[03:43:43] The 000 means listen on everything.
[03:43:45] Every single hardware device.
[03:43:47] That includes localhost
[03:43:48] and any network-attached devices,
[03:43:50] including your Wi-Fi
[03:43:51] and your CAT5 cable that's plugged into your computer.
[03:43:55] And I have several interfaces attached.
[03:43:59] They're over here.
[03:43:59] That's what they're showing up over here.
[03:44:00] So this is a type of protocol.
[03:44:03] It doesn't say what device it's listening on,
[03:44:06] but it doesn't really matter.
[03:44:07] People would try to log into my machine.
[03:44:11] They can't log into my machine.
[03:44:13] Nope, it's not broadcasting anything to log in.
[03:44:16] I don't have any open services,
[03:44:18] plus I'm running over Firewall.
[03:44:21] It wouldn't help. I'm not exposing anything. If this computer, if this computer were directly
[03:44:27] connected to the internet and it was broadcasting, which is idiotic, it's basically asking to be
[03:44:34] hacked. Then yeah. You remember that whole thing about the Minecraft server that I said,
[03:44:38] that's what those kids do. Those kids run a Minecraft server on their home machine and then
[03:44:43] they get their mom and dad to go or me, I would help them do it. They go into their, to their
[03:44:48] firewall on their home router and they open a port so that people from the outside can find them.
[03:44:54] They can discover them by scanning them for that port. They see the port for 25565 or whatever for
[03:44:59] Minecraft. They connect into the Minecraft server and they show up and showed an IO because now
[03:45:03] they're public. You have to really, really, really shoot yourself in the foot to make your internal
[03:45:11] network accessible from the outside. And these days, nobody does that. It used to be that you
[03:45:17] You would complain if you couldn't get a static IP address that meant that outside of the
[03:45:20] internet, you could log in, you could SSH into your machine at home.
[03:45:23] Nobody does that anymore.
[03:45:24] What they do now is they'll set up some intermediate proxy, and that's what CloudFair is for,
[03:45:31] and NIP.io, and a bunch of others.
[03:45:34] And they'll have an indirect proxy, and then they'll go there, and then that proxy will
[03:45:40] be protected or whatever.
[03:45:41] Or they'll run a cloud server that has some sort of proxy in the middle.
[03:45:45] And you can set that up.
[03:45:46] You can actually like spin up a, I don't know, like a digital ocean, you know, droplet, I think
[03:45:54] they're called. And you can just, you can port forward SSH if you want to do that. But that's
[03:45:57] just as insecure because people are still going to discover that. So, you know, it's, it's, it's,
[03:46:04] you know, just make sure that, you know, the reason I created these aliases is because as you
[03:46:09] can see, a lot of people don't do this enough. And netstat is one of the commands that gets
[03:46:18] frequently trojanned. So if somebody breaks into your machine, there are a few commands that are
[03:46:26] almost guaranteed to not be the original commands after they take them over. LS, netstat, and
[03:46:34] And what's the other one?
[03:46:35] But any good rootkit will take over those commands.
[03:46:39] So if I do an NETSAT like this,
[03:46:41] I won't see that they're running a reverse shell proxy server on my machine.
[03:46:45] I won't see it.
[03:46:46] And it'll do it with ls.
[03:46:48] And I talked about this last week when I showed about find.
[03:46:51] Find is how I caught the hacker on my system in my slash dev.
[03:46:54] They were in slash dev, and they created a rootkit in there
[03:46:57] that didn't show up with my ls command because they already trojaned it.
[03:47:00] But I ran find, and they didn't trojan find,
[03:47:03] because find is much, much, much harder to Trojan.
[03:47:05] And they didn't Trojan find, so I ran fine on it just to do an LS,
[03:47:09] and the guy saw the rootkit in there, and I reverse hacked him
[03:47:12] and turned him into their authorities.
[03:47:13] So, yeah, but, like, watching this output all the time.
[03:47:22] So the first thing I said when I said, I mean,
[03:47:24] I know we're way off the topic from the beginning, winning the thing,
[03:47:27] but, again, Bandit is just an excuse for me to talk about stuff.
[03:47:31] So here, you see the 443s?
[03:47:34] Okay, so the 443s, these are HTTPS, okay?
[03:47:38] 22 is SSH.
[03:47:41] That's interesting.
[03:47:46] This is the ephemeral port.
[03:47:54] So in addition to there being a door
[03:47:56] that you're connecting to, 22,
[03:47:58] there's a fam report that gets randomly given to you for an outbound connection.
[03:48:02] So this shows you the local connections, like who's connecting to what.
[03:48:09] These two are me connecting to things over SSH, which makes me wonder why they're there. I don't
[03:48:17] know why I'm connecting to that. That is something interesting to look at.
[03:48:24] Yeah, I think that actually might be an external address.
[03:48:27] I need to look at these.
[03:48:30] Anyway, I think it was GitHub.
[03:48:33] It might have been.
[03:48:34] Yeah, because GitHub is all SSH.
[03:48:37] But it's stuck in time wait.
[03:48:39] Remember I told you guys?
[03:48:40] And it doesn't have a parent.
[03:48:42] It's like a completely zombie connection.
[03:48:45] So anyway, if you're going to do diagnostics on your system
[03:48:49] or you want to see if you got hacked and somebody's listening
[03:48:51] or somebody's got a server on your system,
[03:48:53] this is how you do it. You go in here and you look at it and figure out, Pagnol, was it all the rage
[03:49:04] for VPS reserves proxy right now? Is it really? I'll have to go look at that. No SFTP mounts, no.
[03:49:09] God, no. And then here's all the cloud connections, and it shows what the process ID of the program is,
[03:49:16] and you can look at that with PS3, which we already did. So PS3, you guys probably don't
[03:49:20] have PS3. So PS3 shows you all the processes. We talked about this before. None of this is
[03:49:25] relevant to Bandit, but I'm showing you anyway. It's just a temporary state after the connection
[03:49:30] closes, really. Finwaid is the one that you get stuck on, right? So this is process one
[03:49:41] on new System B services. You want to get any Linux person angry, go in their face, say,
[03:49:48] oh, I love SystemD. Your next Linux meetup, create a presentation and say, why is SystemD
[03:49:56] so awesome? You want to get people throwing stuff at you? It's a very controversial opinion.
[03:50:06] Anyway, so this is all the processes. What I'm trying to tell you is the reason I got so excited
[03:50:10] about that P option to the Nitset thing that I didn't know about is it shows you what program
[03:50:16] is stuck doing that connection.
[03:50:19] So let's say you get hacked, right?
[03:50:20] The first thing you want to know,
[03:50:22] you're like, who's that connection?
[03:50:23] What's that about?
[03:50:24] And so then you look at what the process is.
[03:50:27] And this one actually gave the program a name,
[03:50:29] which is even awesomer.
[03:50:30] Your blood just boiled a little bit.
[03:50:33] About the systemd thing, I was trolling.
[03:50:37] I'm totally trolling all my Linux friends out there.
[03:50:40] They have strong opinions about systemd.
[03:50:43] And I don't disagree,
[03:50:44] but there are slight advantages.
[03:50:46] Not worth it, though, in my opinion.
[03:50:48] Honestly not.
[03:50:49] And at D was so much more fun.
[03:50:51] System D's nuts.
[03:50:55] System D's nuts.
[03:51:14] I am clipping that.
[03:51:16] That is hilarious.
[03:51:20] Okay, so anyway.
[03:51:21] And so we got open code here.
[03:51:30] 5-1-2-1-6 open code.
[03:51:35] We have SSH connected into.
[03:51:36] Okay, here's us.
[03:51:37] You had to.
[03:51:39] I'm so glad you did.
[03:51:40] That was very funny.
[03:51:42] So this is the over-the-wire machine we connected to.
[03:51:46] There's 220.
[03:51:47] That's how we know.
[03:51:48] It's established.
[03:51:50] That means we're talking to it and stuff.
[03:51:52] Man, we got a lot of cloud connections open.
[03:51:53] I'm wondering how that...
[03:51:57] Oh, you know what it is?
[03:51:57] Because I have lots of agents in the background running.
[03:51:59] I have agents in the background doing all kinds of things in my videos
[03:52:02] and transcribing and doing stuff.
[03:52:05] So probably time for me to go in and look at all the stuff I have running on cloud.
[03:52:09] Hey, cloud, what are you running in the background?
[03:52:11] I should probably go ask about that.
[03:52:12] That's on me, though.
[03:52:14] So anyway, we've learned about Netstat and how cool it is.
[03:52:17] And we created some aliases for it using my agent.
[03:52:19] Let's go back to doing something that is relevant to today.
[03:52:25] And what are we going to do there?
[03:52:28] Use the last NSLOOKUP IP address for reverse lookup.
[03:52:32] Yep.
[03:52:32] Yep, yep, yep.
[03:52:34] Yep, NSLOOKUP.
[03:52:37] We were just doing NSLOOKUP and DIG.
[03:52:39] In fact, that's when, you weren't here, but that's when our good friend, The Bread, I think, said not to do that.
[03:52:48] And I am never using NSLOOKUP again.
[03:52:51] I'm going to do this instead.
[03:52:54] Oopsie.
[03:52:56] 1, 9, 2, 1, 6, 8, wait, no.
[03:53:03] 1, 2, 7, 8, 0.
[03:53:08] I don't like this keyboard.
[03:53:10] I got this big, fancy clickety-clack keyboard because it's what kids like.
[03:53:15] Did I do it wrong?
[03:53:16] Why can't I do it?
[03:53:17] Google.
[03:53:23] There we go.
[03:53:23] Raw stream, datagram, raw.
[03:53:27] It tells you all the IP addresses.
[03:53:28] That's what I'm going to use instead.
[03:53:31] I talked about that earlier, but anyway.
[03:53:34] Okay, what are we doing?
[03:53:36] I need to go now.
[03:53:37] We need to go pretty soon.
[03:53:38] Let's have any levels.
[03:53:39] Let's do a couple more levels and they'll be done.
[03:53:41] All right, so NMAP, NETSTAT, SS.
[03:53:44] Find out, let's see, first find out which of these ports have a server listing on them.
[03:53:48] Then find out which of these speak SSL, TLS.
[03:53:51] Oh, we're doing NMAP.
[03:53:52] So you guys don't know about NMAP, and you didn't know about NETSTAT.
[03:53:56] So let's do MANNMAP.
[03:53:58] Wait, what?
[03:53:59] Oh, my God.
[03:54:02] How is this not on my system?
[03:54:06] My agent is letting me down.
[03:54:08] How is nmap not installed?
[03:54:12] That'll be a big man page.
[03:54:17] I know.
[03:54:18] It's in the install mode stuff.
[03:54:21] W7 install was set up without install core or only part of the other tools.
[03:54:28] That runs the app's list, including nmap.
[03:54:34] I think I can do this with an app instance.
[03:54:36] To do apt install dash y.
[03:54:41] It might be network utilities.
[03:54:45] Nope, that was it.
[03:54:48] Man, nmap.
[03:55:00] nmap is so fun, y'all.
[03:55:04] It's so fun.
[03:55:06] So NMAP lets you scan everything.
[03:55:08] There are things better than NMAP that are faster now.
[03:55:11] If anybody wants to throw out their alternatives to NMAP, let me know.
[03:55:17] But NMAP is the tried and true way to explore things on the system.
[03:55:22] As we go into this, just know that scanning a system is guaranteed to trigger alarm bells
[03:55:30] with your network engineering team, even if you do it for fun and learning.
[03:55:36] Rust scan is rust scan out there. It's a pretty good one. I will definitely look at that. I am
[03:55:40] not going to try it right now. I got, I really wish they wouldn't put the language name in the
[03:55:45] tool, even though that's kind of the thing with the rust people. They got to put their name and
[03:55:50] everything instead of just having it. There's like rust desk and rust scan and rust ml and
[03:55:56] it's like, what if, what if I put the name Pearl and every single command I ever made?
[03:56:02] It's just rust think.
[03:56:03] They just, they're branding everything that they ever do
[03:56:06] instead of just, you know, making a tool.
[03:56:08] Good people do it too.
[03:56:12] They do, they definitely do, but not as extensively.
[03:56:16] I should put RFX on it.
[03:56:20] Anyway, so just make a tool.
[03:56:24] Stop advocating your language preference.
[03:56:26] Honestly, I don't care.
[03:56:31] Anyway, so I used to know Nmap by heart, but again, I haven't executed an Nmap command in probably two years, maybe three.
[03:56:42] I used to do them all the time because they're really fun.
[03:56:44] When I was running Skillstack, this is part of our hacking class.
[03:56:48] We would scan each other and look for vulnerabilities, just kind of like what we're doing now.
[03:56:54] So what is it?
[03:56:57] Nmap is a port scanner.
[03:56:59] In other words, it starts with one or however you want, and it scans all the ports in whatever
[03:57:04] range you want.
[03:57:04] And it actually has some cool things that allow you to add plugins and stuff to do when
[03:57:09] it's scanning that port or when it finds the port.
[03:57:11] It gets very involved.
[03:57:12] But it also will just simply randomize the ports over a given amount of time.
[03:57:17] So if you want to break into a system and you don't want to set off any alarm bells,
[03:57:21] you can set up NMAP to incrementally test the whole entire port range over 24 hours,
[03:57:27] randomizing each one.
[03:57:29] Because every time you hit a port and the connection fails, it very possibly is going
[03:57:37] to be sending stats to the logs.
[03:57:40] So anybody that's watching for that kind of thing is going to be triggered.
[03:57:44] However, if this system is on the internet, there's already going to be thousands of port
[03:57:50] scanners constantly running.
[03:57:52] In fact, one of the most entertaining things to do is to set up a honeypot and sit there
[03:57:58] and watch all the incoming connections.
[03:58:00] Just sit there and watch
[03:58:02] all the false incoming connections
[03:58:04] and have them come in and try.
[03:58:05] Eventually, you'll get hacked
[03:58:06] and you can watch it happen in real time.
[03:58:08] And then you can trace the process that hacked you.
[03:58:11] There's a video of a kid doing that
[03:58:13] on my Skillstack Twitter page.
[03:58:15] So network mappers and open source tool
[03:58:19] for network exploration, blah, blah, blah.
[03:58:21] So yeah, we're going to go ahead and scan.
[03:58:27] This is one of those things where I don't need to read through a ton of man pages.
[03:58:31] I can ask my agent, what's the command for the range?
[03:58:33] And it will give it to you.
[03:58:35] And honestly, I believe this is one of the best uses of AI is to filter through all the
[03:58:42] crap and get you the stuff that you actually need quickly.
[03:58:44] There's a port range example.
[03:58:46] Okay, so that gives you this IP range.
[03:58:51] So if you want to scan a specific port all the way through there, you can.
[03:58:55] These are subdomain bitmaps, which I don't know if we want to talk about that yet.
[03:59:02] That gives you the network range, and it gets into IP addresses and what they look like under the hood.
[03:59:09] Spoiler alert, they're binary.
[03:59:11] So here you go.
[03:59:13] See?
[03:59:13] Here it tells you which ones it's doing.
[03:59:16] Same with v6, except for they write it differently.
[03:59:22] They don't use octal.
[03:59:23] They write it in hex, which allows them to have these much longer IP addresses.
[03:59:30] Okay, so the specification for scanmeda.nmap.
[03:59:35] I don't remember the point.
[03:59:37] I think you can actually just do "-p", and then the number to the number, and it'll do it.
[03:59:41] I think it's just p.
[03:59:47] Yeah, it is.
[03:59:53] Okay, the list scans are generated, blah, blah, blah.
[03:59:58] No port scan.
[03:59:59] No, we want a port scan.
[04:00:02] Wait, list the ports, it used a lot for NMAP at work, yeah.
[04:00:12] P-port list, this option sends a CTP packet.
[04:00:18] This is such a big topic.
[04:00:20] There is a protocol here I want to mention.
[04:00:23] Control Messaging Protocol. So we talked about TCP and UDP and how they run on top of IP and
[04:00:30] ICMP kind of also does. It's called Internet Control Messaging Protocol. Anytime you send a
[04:00:37] ping to something, you're sending ICMP. Usually it's blocked because, you know, discovery options.
[04:00:43] And sometimes the port scanning stuff will use ICMP as well. If you're using, what is it?
[04:00:52] What is the one that does the trace?
[04:00:54] God, I can't remember any of my commands today.
[04:00:56] I'm really tired.
[04:00:58] Trace route.
[04:01:02] It's not called trace route anymore.
[04:01:04] It's called something else.
[04:01:05] Trace route will actually use ICMP,
[04:01:08] and it will tell you all the hosts in between.
[04:01:10] Trace pass, trace start, search, trace route.
[04:01:12] These all use ICMP.
[04:01:13] There are versions of it that use TCP
[04:01:16] so that if ICMP is being blocked, it'll work.
[04:01:18] But if you want to see what the hops are
[04:01:21] to get to a thing and you might want to see
[04:01:23] where you're getting slowness, you would use that.
[04:01:25] But if you just want to see how fast the machine responds
[04:01:30] or if it's up at all, you can just use ping
[04:01:33] and that'll send it out to you
[04:01:35] and it'll show your ping time.
[04:01:36] If you've ever played a game, MTR, is that a new one?
[04:01:40] Yeah, there's a lot of them.
[04:01:44] There's a lot of new trades.
[04:01:44] The only reason I want to talk about that
[04:01:46] is because ICMP is another protocol
[04:01:48] that's been used just to help I diagnose what's going on on your network.
[04:01:54] That's it.
[04:01:55] That's really the only reason to mention it.
[04:01:57] Of the protocols that you will hear about in the wild at that layer,
[04:02:03] you will normally not hear about anything besides TCP, UDP, and ICMP.
[04:02:09] There are others, but those are the main ones.
[04:02:12] Yeah, we've been using that cat-eye day.
[04:02:16] I don't think, I mean, NETCAT can use ICMP.
[04:02:20] I don't, this is like way too much information for me to digest.
[04:02:25] TCP connect scan.
[04:02:27] So you can tell NMAP how to check for the port being open.
[04:02:32] And you can tell what ports you use exactly and everything.
[04:02:35] Mostly we just want to use the default, which is I just want to know if the port's open.
[04:02:40] And I think, if I were to guess, I could just, there's just so many of them.
[04:02:48] There we go, dash P port ranges.
[04:02:50] Only scan specific ports.
[04:02:52] Okay, this is what we want.
[04:02:53] It took me forever to find it, but let's try it.
[04:02:56] Are we on the right machine?
[04:03:10] Come on, let me in.
[04:03:11] What did I do wrong?
[04:03:13] I must have something else in my notes already.
[04:03:17] Oh wait, were you on 16 already?
[04:03:21] Fat boot.
[04:03:31] I didn't know about that one.
[04:03:40] what's going on okay there we go all right so where's our notes
[04:03:49] okay so for this one what one is this okay for 17. it says we need to connect a local host 31,000 to
[04:03:58] 3200 thousand. So netstat, let's see, nmap-p 31 to 32. And then we're going to do localhost.
[04:04:23] There we go. So there's all the ports that are open.
[04:04:25] Now, one of those ports has our password.
[04:04:32] It doesn't tell us anything about which one it is.
[04:04:35] So we want to netcat every one of them, right?
[04:04:38] There is a way with Nmap to run a plugin on every port that it finds open.
[04:04:45] And I kind of want to figure out how to do that.
[04:04:48] The other option would be to take the ports out of the output.
[04:04:53] I mean, a simple way to do that would be this.
[04:05:03] There's probably an easier way to do this,
[04:05:08] but since I don't care and I'm operating quickly,
[04:05:11] I'm going to grep 3.1 out of there.
[04:05:14] I want to grep the 31 out of there.
[04:05:22] I want to pipe that to, no, let's see this, Perl A-N-E.
[04:05:52] Um.
[04:06:22] No, you know what I can do?
[04:06:32] I can do a map.
[04:06:33] I know, I don't want to hear it.
[04:06:52] There we go.
[04:07:17] It took me forever, but I got it.
[04:07:22] All right, so then we can netcat that.
[04:07:32] So we could xargs all of that.
[04:07:52] I don't think we can do each one, though.
[04:07:59] Actually, maybe we can.
[04:08:05] I think-- I want to try this.
[04:08:09] NC-- no, no, no, it's going to be multiple things.
[04:08:24] We need to loop it.
[04:08:35] Oh, it hung up on one of them.
[04:08:58] There is a dash one.
[04:09:04] Wait, oh, one of them speaks TTL, TLS.
[04:09:09] Oh, okay, I hung up on one of them.
[04:09:15] How can we just read one line from MedCat?
[04:09:34] Um.
[04:09:49] Um.
[04:10:04] Head one.
[04:10:05] Dev null.
[04:10:06] Really?
[04:10:08] What did I do wrong?
[04:10:34] Split on New Line.
[04:10:35] Huh.
[04:10:41] I think I already know which one it is.
[04:10:54] I think 319.60 is the one that's hung up.
[04:11:04] so 46 didn't return anything
[04:11:08] for a server that waits for you to speak for such HTTP sends something like
[04:11:25] yeah I don't know I mean I'm trying to do this in a fast way
[04:11:30] um which of course is taking me longer
[04:11:33] but I could just neck at all of them.
[04:11:36] Yeah.
[04:11:38] What I don't understand is why...
[04:12:00] The first one's not showing.
[04:12:03] three one zero four six three one blah blah blah
[04:12:06] um i'm just having fun here so
[04:12:14] if i first saw which of these four says a server listing on them then find out which one of those
[04:12:20] speak tls um and which one speak tls um i kind of want to see if there's a faster way
[04:12:29] So how can-- is it sc?
[04:12:45] Is it?
[04:12:45] I was just going to look that up.
[04:12:46] OK, we can actually run the script, right?
[04:12:59] Um, yeah, I love that.
[04:13:04] That's what I was looking for before, and I did it wrong.
[04:13:07] I mean, this stuff is fun and all, but.
[04:13:09] SC.
[04:13:14] So you can run a script on every port, and that's kind of what I wanted to do.
[04:13:17] That's the cool way to do this.
[04:13:20] Yeah, that's hands down the best way to do this.
[04:13:24] So that runs the default script, which processes what's on the port.
[04:13:28] You can actually write your own scripts for that,
[04:13:29] but I basically was about to do that,
[04:13:31] and this is way faster.
[04:13:32] So thank you for that help.
[04:13:34] This tells you there's nothing on those other ports.
[04:13:39] It tells you there's SSL, definitely on 3158.
[04:13:42] So both of them are listening.
[04:13:50] So what does the instruction say?
[04:13:56] first find out which one has to speak TLS and which don't there is one server that will give
[04:13:59] the next credentials the others will simply send back to you whatever you send it
[04:14:03] um all right so then we have to go find open ssl
[04:14:08] open ssl s clients dash connects um localhost
[04:14:20] colon uh three one five one eight
[04:14:24] oh right i forgot
[04:14:29] quiet all right so what was the other one
[04:14:38] i don't like that that pushed all my stuff off the screen god damn it
[04:14:50] 31790.
[04:14:52] Good to see it, TinyFoth.
[04:14:57] 31790.
[04:15:00] I think both of them want the password
[04:15:05] from the last one.
[04:15:07] Yeah.
[04:15:10] Yep.
[04:15:16] That gave me the key
[04:15:18] There it is.
[04:15:21] There it is.
[04:15:23] Where's my passwords?
[04:15:36] Wait, what?
[04:15:42] Did we already have that the whole time?
[04:15:47] What the hell?
[04:15:48] Oh, you know why?
[04:15:50] Because that was the 3000 one.
[04:15:52] It gave the key, not the password.
[04:15:57] It did give the password.
[04:15:59] Oh, no, this is me typing the password.
[04:16:03] Wait, it gave the key?
[04:16:04] So now we have to process the key,
[04:16:06] and then go use the key to connect to the next one.
[04:16:09] Yeah, OK, never mind.
[04:16:13] All right, now there's two ways I can do this.
[04:16:15] I could have copied and pasted.
[04:16:17] I'm just going to copy and paste it using tmux.
[04:16:18] So what is that for?
[04:16:29] Is that for 17?
[04:16:30] 17.
[04:16:35] I don't remember what the other one is for.
[04:16:39] All right.
[04:16:47] So let's do SSH with that now.
[04:16:51] Yeah.
[04:16:56] We're going to do dependent 17 private.
[04:17:02] Oh, wait.
[04:17:02] It's still doing 16.
[04:17:03] Let's do 17.
[04:17:06] Weezin.
[04:17:10] Oh, it's an unprotected file.
[04:17:11] Bad me.
[04:17:15] I'm trying to think of a way to do this.
[04:17:34] That'll work.
[04:17:41] It's not efficient, but whatever.
[04:17:45] I try not to use octal because I told people don't use octal.
[04:17:54] So, alright, so this is 17, we need 18.
[04:18:03] Okay, okay, we're completely in a different thing now.
[04:18:09] If you saw this level state and see bye bye, we're trying to log in to bat at 18, this
[04:18:12] This is related to the next level, 19.
[04:18:13] Senor, how are you doing?
[04:18:16] Wait, grabbed the password for 17 already.
[04:18:19] Wait, did I not grab it?
[04:18:21] It's right here.
[04:18:24] Oh.
[04:18:29] Oh, damn.
[04:18:34] Wait, wait, wait, wait, wait a second.
[04:18:42] What did I miss?
[04:18:52] Did I miss something?
[04:18:52] God damn it.
[04:18:56] This keyboard is just not my friend.
[04:19:00] Credentials for the next minute.
[04:19:04] There's only one server I will work on.
[04:19:07] The other is going to be sent back, whatever.
[04:19:08] But it gives me the credentials.
[04:19:11] It doesn't give you the password.
[04:19:12] All right.
[04:19:17] So yeah, I think we're good.
[04:19:18] So 17 is a key.
[04:19:23] So to connect to 18 is just the key, I think.
[04:19:29] I did that wrong.
[04:19:41] god damn it
[04:19:48] uh
[04:19:56] I didn't say that
[04:20:11] There are two files in the home directory.
[04:20:14] Password for the next level is in passwords new.
[04:20:17] It's the only one that has been changed between passwords old and new.
[04:20:21] This is super easy.
[04:20:22] I'm already on 17, so I don't understand why that would be a thing.
[04:20:41] sort
[04:20:45] passwords
[04:20:49] not new
[04:20:53] I mean there's a lot of ways to do this
[04:21:02] alright so let's do
[04:21:05] let's cat them together
[04:21:11] We're going to count both of them together, then we're going to unique them,
[04:21:15] then we're going to sort them, then we're going to unique them,
[04:21:20] then count them up, and then we're going to sort them rn.
[04:21:26] And the only ones that have one in them are the ones.
[04:21:40] And we can grab one.
[04:21:43] Wait, what?
[04:21:46] What?
[04:21:54] All right, so.
[04:22:02] Yeah.
[04:22:09] You just use diff.
[04:22:10] But if they're not ordered,
[04:22:13] then you can't be guaranteed
[04:22:14] that they're going to be the same.
[04:22:15] It didn't say,
[04:22:17] the passwords for the next level
[04:22:20] or passwords for the old one has been changed.
[04:22:21] It's just two lists.
[04:22:23] You can't be sure that...
[04:22:26] You could sort one and sort the other one.
[04:22:29] Actually, let's try that.
[04:22:30] Another way, this is the way to do it.
[04:22:34] I would do it.
[04:22:34] But you could also do this.
[04:22:35] you could do diff, and you can use a file descriptor, right?
[04:22:45] So I think you could do this.
[04:22:46] Yep, that works.
[04:23:05] yep
[04:23:09] oh they're already ordered
[04:23:15] well okay but if they're not ordered
[04:23:17] I mean if they're ordered you can just do this
[04:23:21] I wasn't sure they were ordered
[04:23:28] same thing
[04:23:29] so the other one just guarantees that they're ordered
[04:23:33] um so yeah i mean that's that's good okay so uh the new one is the first one so we're gonna go up
[04:23:45] here grab that the next level needs to mortar i'm already thinking ahead okay cool is that was that
[04:23:59] for 17. Yeah. So this is now the password to 18, I think. Yeah, it is. It's going to
[04:24:10] make it 17 because it's marked down. Yeah. 17 cred. 18 is this. All right. So what are
[04:24:27] we doing now we've got banded notes uh i'm having fun doing this i'm having way too much fun doing
[04:24:37] this i had so much fun doing this yesterday too uh 17's password from messy band is 17
[04:24:43] yeah but don't tell me that i'm not supposed to know it you're it's cheating
[04:24:50] So, okay, so U18, all right, we need to do 19.
[04:25:01] All right, let's do 19.
[04:25:07] The best for the next level is stored in the readme file.
[04:25:12] Okay, so, yeah, let's store.
[04:25:20] I mean, we can leave the key, but it doesn't matter, because it doesn't use key, it uses
[04:25:27] passwords.
[04:25:28] So, we can still leave that key there thing.
[04:25:31] Pasting the password that we just got, bye-bye, okay, I kicked this out.
[04:25:39] some reason. It even said so. Oh, what the hell? I have lots of extra windows open. Sorry,
[04:26:03] you guys. Ah. Ah. I'm failing. I'm floundering. Wait, we need that. This one we need. Okay.
[04:26:20] The password to the next level is stored in the file. Read me in the home directory. Unfortunately,
[04:26:24] someone has modified bachelors to log you out when you log in with SSH. Okay, this is not hard.
[04:26:32] So, yeah, we don't need to use SSH at all.
[04:26:41] There's so many ways to do this.
[04:26:44] The story in the file, readme in the home directory.
[04:26:47] Probably the easiest is, I mean, this is kind of the easiest.
[04:26:53] Cat, readme.
[04:26:55] There it is.
[04:27:02] I could have SCP'd it.
[04:27:05] I could have done a million things.
[04:27:08] I could have SCP'd it over.
[04:27:09] I could have, you know,
[04:27:12] I could have just used SSH to run a command, so.
[04:27:15] Yeah, 19.
[04:27:23] This is exactly what I predicted.
[04:27:26] We did, like, two hours of explanation,
[04:27:28] and now we're, like, knocking out how many levels.
[04:27:32] because we described it already, you know?
[04:27:35] So, I think it's 20.
[04:27:37] I think we're coming to the end, actually.
[04:27:39] So, to gain access to the next level,
[04:27:42] you should use the SetUID binary in the home directory.
[04:27:44] Nice!
[04:27:45] All right, we're not going to do SetUID today.
[04:27:48] SetUID is really fun.
[04:27:50] You can really shoot yourself in the foot,
[04:27:52] and I have tons of stories from work about using SetUID,
[04:27:55] about my claim to fame, creating Teleport WebWeaver as a kid,
[04:28:00] Writing setuid to give read access to every user who logged in
[04:28:05] to build their own websites?
[04:28:06] Yeah.
[04:28:07] If we do setuid, I think the setuid conversation
[04:28:13] might also dovetail into how to write a setuid wrapper in C or Go.
[04:28:21] It has to be a compiled language or Rust.
[04:28:24] We could do one in Rust.
[04:28:25] It could be the first Rust to actually write.
[04:28:27] Who knows?
[04:28:29] Because you can't do SetUID with a script.
[04:28:31] And we will talk all about that next time.
[04:28:33] So stay tuned for that.
[04:28:37] This is going to be it for me on YouTube, on the YouTube video.
[04:28:40] I'm going to hang around and say goodbye to everybody and upload the video on Twitch.
[04:28:44] But YouTubers, we'll see you next time.
[04:28:47] Come follow me on Twitch.
[04:28:49] It'll be fun.
[04:28:49] Bye.
