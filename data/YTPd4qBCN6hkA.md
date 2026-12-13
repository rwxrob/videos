# Pick a Beginner Linux Distro for *You*

Argues that choosing a beginner Linux distro starts with knowing your own needs, and weighs easy setup, a helpful community, transferable skills such as apt and bash, and terminal use over desktop environments. Recommends Ubuntu on WSL2, Pop!_OS and Linux Mint, explains why they are all Debian-based, and discusses where Arch-based options such as EndeavourOS fit.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Know Your Own Needs First
2:10 Beginner Assumptions and Terminal-First Values
4:19 Easy Setup and Enjoying Linux
6:23 Software Installation and Debian's apt
7:28 Why a Helpful Community Matters
9:37 A Bad Experience With Manjaro
11:49 Core Skills: Package Managers and Bash
15:07 Terminal Over Desktop and Window Managers
19:06 Recommendations: WSL2 Ubuntu and Pop!_OS
21:08 Linux Mint Strengths and Drawbacks
22:25 Where Arch and EndeavourOS Fit
23:51 Better Distro Debates and Final Picks

`#linux #linuxdistro #linuxforbeginners #popos #linuxmint #wsl2 #ubuntu #terminal`

## Category

Education

## Transcription

[00:00:00] So welcome to the video, Pick a Linux Beginner Linux Distro for you.
[00:00:04] This is going to be a very quick video, and I really mean that this time.
[00:00:08] I know, I'm not psyching an hour later.
[00:00:11] One hour later.
[00:00:13] No, I'm really going to make fast of this.
[00:00:16] You can read it right now and know my answers if you really want to know my position on this.
[00:00:20] But I think it's important that I put my position out there, and I justify why I have this position.
[00:00:25] I get to ask this question all the time.
[00:00:28] And I kind of want to just kind of squelch the combative, is that a word, you know, approaches
[00:00:37] to this whole thing by just telling you straight up why I believe this this way and why I'm
[00:00:43] making these recommendations and why I believe that anybody making a recommendation should
[00:00:47] be suspect until they tell you what their reasons are for recommending it.
[00:00:52] And even more importantly, until they ask you what your needs are.
[00:00:57] I just really want to emphasize that point. Nobody knows you better than you. You are the
[00:01:07] one who gets to pick what distro you're going to learn on. You're the one who knows your own needs.
[00:01:13] You are an autodidact. At this point, you've learned how to learn. You might need more help.
[00:01:19] You know what I'm saying? I know me. You know your needs better than anyone.
[00:01:24] So the first thing I'm going to tell you, and I think I've already made a video about
[00:01:27] this, but I had to do another one.
[00:01:29] So the first thing I'm going to tell you is know your needs.
[00:01:33] Know your needs.
[00:01:34] And you're like, I don't know what I need.
[00:01:35] Well, okay, then I'm going to give you some things to think about, okay, about what your
[00:01:39] needs might be.
[00:01:40] And this goes whether you're picking a distro or a language, because ultimately, a Linux
[00:01:46] distro is just another tool.
[00:01:48] What about Majaro and Arco?
[00:01:51] So it's just going to be another pick, okay?
[00:01:55] And we're going to talk about that, and I will actually speak to some of the things
[00:02:01] people regularly talk about and some of the other popular recommendations on YouTube
[00:02:06] and why I disagree strongly with their recommendations.
[00:02:10] So the first thing I want to talk about is what I anticipate for a beginner, okay?
[00:02:18] Now, when you're talking, and this is based on the beginners that I've worked with for the last
[00:02:22] eight, seven years. For seven years, I've been working with Linux beginners, and I have
[00:02:27] sort of a different set of biases and priorities that I expect beginners to know and that I hope
[00:02:34] that they would agree with. And you can read about these in my views and values pages, so you can
[00:02:39] know right where I stand. Obviously, one of my big values is down here listed, is that it's using the
[00:02:45] terminal user interface. Okay. So that's a big value for me. And that's, that's, if you tend to
[00:02:51] be somebody who's going to be mentored by me, you're going to share that value. You're going to
[00:02:55] share this idea that I value the terminal above a graphic user interface and other things like that.
[00:03:01] So you need to know those things going into it. And when you're a beginner, you may not have your
[00:03:07] own values and views on those sorts of things. You're still kind of building your own. You might
[00:03:11] even know what views to have. And that's when you're particularly susceptible to people who
[00:03:16] will bludgeon you into thinking like they do. And unfortunately, that's often driven by ego.
[00:03:22] And I'm very ashamed to say that I'm not immune from that. There have been times when I've allowed
[00:03:28] my ego to get in place and to go, you know, to say something based on what I like as opposed to
[00:03:38] what I think is objectively a better selection.
[00:03:42] And we had a big conversation about this previously.
[00:03:44] I don't want to get into it out of time.
[00:03:46] If you can get over those preferences,
[00:03:48] then you might be able to become one of the one percenters
[00:03:50] who's actually using the terminal the most effectively.
[00:03:53] And that means picking a distribution,
[00:03:55] a Linux distribution that is particularly easier
[00:03:59] or caters to the terminal as among many other criteria
[00:04:04] for the beginner's wants and needs.
[00:04:05] So for me to finish this video really quickly,
[00:04:07] it's gonna be a lot of talk.
[00:04:08] I'm sorry, people, fine, it's just gonna be all talk.
[00:04:13] But I need to at least tell you about these things
[00:04:17] before we get into the actual code.
[00:04:19] So what do I see are the beginner's criteria?
[00:04:21] First of all, it needs to be easy to set up
[00:04:25] and we're talking turnkey, okay?
[00:04:27] So to me, I'm talking about,
[00:04:30] I've dealt with people who are nine to 10, 11 years old.
[00:04:34] And so, opinions is fact.
[00:04:38] So here's the thing. When you have a beginner who is as young as 9, 10, 11, 12, you need to
[00:04:48] consider their needs. And I have been considering their needs for many, many years. And so when I
[00:04:52] consider their needs, I want something that's that easy. So this is one of the reasons that I get a
[00:04:58] little triggered when I say, oh, just run Arch. Well, that's not considering the needs of a 10-year-old
[00:05:04] Linux user at all. It's dismissing their needs. And again, I've had multiple 11-year-olds actually
[00:05:13] recently, this last month, install PopOS, which I'm going to give away. Spoiler alert, that's
[00:05:18] going to be my recommendation for everyone. And by the way, that wasn't my recommendation until
[00:05:22] very recently. I was a big Mint person. I'll talk about that in a bit. So what are the other needs
[00:05:27] of a beginner? So first of all, we want to have them be able to easily set up Linux. I mean,
[00:05:32] really easy like turnkey like click here and click here and click here now part of
[00:05:37] me thinks well if we make it easy it'll be just it'll be misleading we'll make
[00:05:40] them think that Linux is easy and they should have pain from the very beginning
[00:05:44] because Linux is hard I can see that line of logic but but you know we're
[00:05:49] talking about a 10 or 11 year old and my priority above that sort of reality check
[00:05:53] is for them to actually enjoy it in fact above all other concerns my concern is to
[00:06:01] have people enjoy their experience with technology. Otherwise, what? Minimally, they won't learn
[00:06:07] anything because their brains will be filled with cortisol instead of dopamine and they won't learn
[00:06:12] anything. Or worse, they'll drop it because it's optional and they'll never do it again and think
[00:06:16] it's not for them. No. So my priority for a beginner is to have an enjoyable experience
[00:06:23] and balanced with the reality of it. So easy setup, easy to install the software. And I was
[00:06:30] talking about uh from the command line and this is you know this is where uh i'm going to compare
[00:06:35] arch and debian so sudo apt install is more likely for uh someone to encounter on the i i like
[00:06:43] building autodidactic you know young people who know how to go out and solve their own problems
[00:06:47] and nine times out of ten that solution to their problem when it comes to software installation
[00:06:51] is going to be based on debian based software which is you you can hate on ubuntu all you want
[00:06:56] So many of that, much of those opinions about that, I agree with, but when it comes to helping
[00:07:02] a beginner have the most survivable experience, they're going to want to use a Debian-based
[00:07:07] system and they're going to find apt install, okay?
[00:07:09] That goes for if they start a cloud system and they set up an Ubuntu server on Digital
[00:07:13] Ocean or Linode or wherever, they're going to have systems there that are going to be
[00:07:17] Debian-based and they're going to be doing sudo apt-r.
[00:07:20] Does that make that the best Linux distro for everyone?
[00:07:22] Hell no!
[00:07:23] I mean, there are so many better things for other purposes, but for a beginner, I believe that's
[00:07:28] really important that you consider all of the aspects. Okay, so helpful community. I don't think
[00:07:34] anybody who's watching this right now would agree with the statement that the Arch community is
[00:07:39] helpful to absolute beginners. In fact, it makes me laugh because we all know it's not. As I said
[00:07:46] earlier in another video, it almost seems like there's three communities within the Linux
[00:07:50] community there's the edgy community and everyone else is a plebe right and then there's the and
[00:07:57] some of them are nice but saying they're condescending but they're nice and there's then
[00:08:01] there's the beginners are like just give me a distro that works and they might want to make
[00:08:04] sure their games run on it so from there and then there's another group over here that just want a
[00:08:09] productivity productivity tool for their businesses and their enterprise and i know it's bad to
[00:08:13] generalize but to me that's how you can kind of categorize the linux culture and when you put
[00:08:18] everybody uh when you put you know those beginners into a community like arch uh no it's like it's
[00:08:26] like throwing blood to the sharks you know it's like because because a lot of those unfortunately
[00:08:33] a lot of the people in the arch and gentoo analytics from scratch community who i respect
[00:08:37] deeply a lot of them you know they would rather rip to shreds some beginner than than to help them
[00:08:43] and because they want to just prove how superior they are most of them don't have very good social
[00:08:47] skills and obviously this is a generalization it's not everybody but you're more likely to have
[00:08:52] scars from it from by asking a question in an irc forum for arts users than you are to ask in an
[00:08:59] irc forum for linux mint and that is just that is just facts people it's just facts so so if you
[00:09:08] want a helpful community uh i am not going to say that that community is going to be an arts community
[00:09:14] It's going to be a Debian community.
[00:09:15] It's going to be an Ubuntu community.
[00:09:17] It's going to be a Pop! OS community.
[00:09:19] It's going to be one of the more mainstream distros, despite how inferior you might find
[00:09:25] it, despite how objectionable their association with corporate America is.
[00:09:29] And I'm sorry, that's just the reality.
[00:09:32] It's more, my experience has been people are much more helpful in those communities.
[00:09:37] Now, and actually one of the reasons that I'm kind of known for hating on Manjaro is because there was a situation where I had a bunch of beginners try Manjaro.
[00:09:48] I actually put it on all my lab machines.
[00:09:50] And the short version of the story is one day they woke up, clicked on the graphic icon button that they had been taught to click on dutifully, and they bricked their system because there was a graphics update very famously.
[00:10:02] it was all over the internet and the monjaro organization decided to deny it and overpower
[00:10:07] their twitter feed with with ignoring it they basically pulled a trump and you know and so
[00:10:13] then then the same young people went to go get help and they were beaten to a pulp by the monjaro
[00:10:20] community because why because they were acting like arch users to these young beginners who had
[00:10:26] really no business asking those kind of questions in that forum and then they came to me and said
[00:10:30] rob why are these people being mean to me and doing all this stuff it's like everyone's telling
[00:10:34] me that i should never have done that and i shouldn't run the graphics install and then i
[00:10:37] then i was dumb for using the graphics installer i kid you not those those things actually happen
[00:10:43] so if you want to ask where my hatred and i mean hatred for the monjaro community comes from that's
[00:10:49] it because they beat up a bunch of linux beginners and and they bricked my entire lab they bricked
[00:10:56] to my lab, I had nine machines, I had a systems, and the response I always get to this is,
[00:11:03] oh, I have never had that problem with Manjaro. Bullshit. You just don't tell anybody about it.
[00:11:07] And that goes for all of my beloved YouTubers who talk about loving and hating on Manjaro.
[00:11:12] Many of them have had that experience, and I bet you they, at least one of them that I really
[00:11:16] respect, actually owned up to it and talked about it on a stream. Okay, so let's just be real here,
[00:11:22] people. We want a helpful community. So when things go wrong, when things go wrong, that you
[00:11:28] can reach out. I have a lot of Manjaro users in my community now. Some have gone on to do really
[00:11:34] amazing things. One's got a paid internship. They continue to love Manjaro. That doesn't mean I
[00:11:37] have to. There's a number of things that that community has done that I will never recover from
[00:11:42] because it's just such a horrible taste in my mouth after that. Next, we're at building core
[00:11:49] skills. So if you're a beginner, you need to be able to build core skills. Well, what does core
[00:11:53] skills mean, right? So I'm going to ask some tough questions here. Is RPM a core skill,
[00:11:59] right? Is learning how to use RPM a core skill? Is learning how to use apt apt a core skill?
[00:12:08] Is learning how to use pacman a core skill? So, and my definition for that is what is most likely
[00:12:16] to be on a Linux Foundation certification, which is a nonprofit organization, what is most likely
[00:12:24] to be required by employers? And that's interesting because that actually does kind of get into the
[00:12:29] RPM Susie space, right? I actually had one of my private mentor people discover Susie and that's
[00:12:35] all he wants to use now. That's fine. But when I have to make a recommendation, I have to sort of
[00:12:41] guess at the list of needs for a typical beginner here, uh, and then let them adapt to their own
[00:12:47] needs. Uh, so yeah, so getting familiar with, with all the packet managers is definitely a good idea.
[00:12:52] Uh, but I don't think anybody would realistically debate with me that the most common package
[00:12:58] manager to encounter right now, uh, in all areas is Debian, Debian APT. Uh, and secondary to that,
[00:13:07] think the most common package manager would actually be RPM. And the problem is that we
[00:13:12] don't read about that because people don't make YouTube videos about RPM and Red Hat and all the
[00:13:17] stuff that's behind the walled garden in corporate America. But if you were to actually be able to
[00:13:21] measure the amount of RPM usage and APT usage in those spaces compared to other places, I think you
[00:13:29] would find pretty dramatically that Debian, RPM,
[00:13:34] and even some SUSE are more popular in terms of usage.
[00:13:39] You're more likely to encounter them than Pac-Man.
[00:13:42] In fact, if somebody can find Pac-Man being used
[00:13:44] in an enterprise environment at a regular level
[00:13:48] for server-side operations, I would like to hear about it.
[00:13:51] So when it talks about building on core skills,
[00:13:54] the reason that I come back with a Debian recommendation every time
[00:13:57] because you know and that includes Ubuntu but as because this is building
[00:14:02] core skills for beginners and that's fine if they want to riff off those core
[00:14:06] skills later in fact they'll have to eventually but I believe I believe you
[00:14:12] know Debian is you know AVT is really the solid package manager so that's just
[00:14:17] an example of that but there's other ways to go about that it's also the
[00:14:20] reason for example that I would recommend against using a modern Mac that
[00:14:24] comes with zshell and zshell is not the default uh shell and i'll talk about that in another rant
[00:14:30] the other day i really hate zshell it's really harming our community um in the lots of ways that
[00:14:35] people don't even realize that we keep running into uh during different different uh scripting
[00:14:42] sessions and other sessions uh so bash is the standard that's the tool you want to learn that's
[00:14:46] the tool it's going to be on a certification that's the tool it's going to be on your server
[00:14:49] you're going to be asked to manage so i'm building my right build beginner the idea of a
[00:14:54] for me is a beginner who is looking to apply their Linux skills across the board in ways that are
[00:14:59] largely more important than hobbyists Linux usage and so that's just that good you know that
[00:15:07] terminal user interface so I've you know me the terminal user interface is by far the most
[00:15:12] important thing for any Linux user to use given the the breadth and depth of Linux in all things
[00:15:19] not just the desktop. I'm really happy to see it taking over on the desktop as much as it has been,
[00:15:24] but let's be honest, that is not where you're likely to find Linux in most environments.
[00:15:29] Usually, you're going to find Linux on a command line behind an SSH login buried somewhere in an
[00:15:36] IoT device or on a server or someplace like that. So when I make a recommendation to a beginner,
[00:15:41] the terminal is my priority selection. That means, is it good? How quick can I get to it?
[00:15:47] is it stable how fast can i put alacrity on there or whatever you know those kind of things if it's
[00:15:51] a desktop um so that's a priority uh that also means that i completely disable or as a tertiary
[00:16:00] emphasis how important is the desktop manager and how important is the window manager so let me just
[00:16:04] take a moment to talk about this when i get asked all the time what is your favorite desktop manager
[00:16:09] do you use i3 i'm like why are you even having this conversation the desktop and the desktop
[00:16:15] manager are irrelevant to me for a beginner. Now, the fact of the matter is, the more younger
[00:16:22] the beginner in particular, the more likely they are to spend time on Reddit Unix porn or Linux
[00:16:27] porn, right? I actually have one guy who changed his desktop and his distro at least seven times
[00:16:33] in one week. He finally agreed on i3 and then I showed him Tmux and he was like, oh, it's so funny
[00:16:41] because because you know once you know about tmux you're like you don't really care uh about
[00:16:47] your window manager unless you do unless you've gotten so burned in on your window manager and
[00:16:52] your your desktop environment you have you know like really visceral fights about you know compass
[00:16:57] or compositor desktop or gpu accelerated graphics who cares if you're focusing on the terminal uh
[00:17:04] in fact when i when i worked when i worked at teleport for years i was on an intel pentium 2
[00:17:10] was a really fast machine at the time and my graphics didn't work so I just got
[00:17:14] rid of it and we're talking about in the 90s I decided to not use any graphics
[00:17:20] for two years as a as a system administrator and as a CGI scripter for
[00:17:26] the web there and that's because I didn't need it it just got in my way and
[00:17:31] and I still to this day obviously share that value and believe me I've tried to
[00:17:36] graphic interfaces and stuff and people people like do videos about how to customize this and
[00:17:40] hotkey that and the only thing i'm thinking is like none of that's going to work on a remote
[00:17:44] system ever uh so so again this is beginner wants and needs i believe a beginner should have as a
[00:17:51] value uh the terminal above all else uh and that means you know a pleasurable experience with the
[00:17:57] terminal including color and transparency all that kind of thing those are a higher value for me
[00:18:03] uh if someone says well you know the window manager desktop over here people made entire
[00:18:08] linux distributions like you know at one point based on the desktop manager i think of like
[00:18:13] lubuntu for example uh exubuntu they're they're based on what based on the desktop managers i
[00:18:18] don't care okay and and i personally believe that that beginners who share these values the kinds
[00:18:24] that i tend to work with more uh don't care either but if you do care if you really like all that
[00:18:30] flash and jazz, then yeah, your priorities are going to maybe be different for me on those
[00:18:36] things. Maybe you're really insistent on running Wayland versus X, right? Okay. So that'd be a
[00:18:41] thing there. And the same is, you can definitely do that. So enjoyable. And I do think beginning,
[00:18:49] picking a distro has to be enjoyable. And that's why I give when people decide they want to change
[00:18:55] up their window manager and they're just super married to i3 or they're super married to whatever
[00:18:59] elder window manager, that's fine. This is a pretty long video, isn't it? So there you go.
[00:19:06] This has been a 10, 20 minute long video about what you might want to pick for a distro. I am
[00:19:11] going to show you a couple of things here, the distros that I actually recommend based on these
[00:19:17] needs and why these are all Debian based distros. And we'll go on from that. So WSL2, Ubuntu,
[00:19:24] this WSL 2 is now standard on all things. It's like all things Windows. WSL 2 is officially
[00:19:34] part of the operating system. And therefore, Ubuntu is the standard distro, the Debian-based
[00:19:40] distro that comes with it. And I don't feel like, you know, bucking that too much. We just go ahead
[00:19:46] and use it, particularly for beginners who are just getting their legs under them. And so that's
[00:19:51] WSL 2, uh, installing Ubuntu. Uh, I should say that, um, no, uh, another way to get your legs
[00:19:58] under here pretty quickly, uh, would be to just use a Raspberry Pi. And I've said that before in
[00:20:02] another video, but that's more of a hardware selection than it is, uh, uh, a distro selection,
[00:20:07] uh, pop OS, uh, I once was, uh, uh, not convinced that pop OS was going to be a thing. And then I
[00:20:15] used it and I, I used pop OS and I tried it and I had it, I installed it. Uh, I went back and
[00:20:21] forth with it uh i actually had uh i do speak russian i had a couple two or three people
[00:20:27] install pop os um uh actually i had four people install pop os who were under 12
[00:20:33] and every one of them installed it on a virtual box uh server without a problem not a single
[00:20:40] problem two of them it re-imaged their hardware with it and didn't have a problem no uefi hiccups
[00:20:48] no like boot order problems it just worked and that is phenomenally awesome i cannot recommend
[00:20:56] pop os enough to beginners to beginners uh and and that's based on my current experience that
[00:21:03] might change if i have additional information or new experience uh but for right now that is why
[00:21:08] all right so next um i have uh i have pop us and then linux mint uh i just want to mention
[00:21:15] And Linux Mint has been my go-to standard for more than half a decade, particularly Linux Mint Cinnamon is the one that I prefer.
[00:21:25] It's a beautiful, beautiful distro.
[00:21:28] Is it sexy? Yes.
[00:21:31] Is it current? No.
[00:21:33] You will quickly learn in, yes, set default versions.
[00:21:41] Thank you for that WSL2 hint up there.
[00:21:45] Okay, so Linux Mint is just a great distro.
[00:21:49] It's the one I'm running right now.
[00:21:51] It's super solid.
[00:21:53] It has a massive downside though,
[00:21:55] but the downside doesn't affect beginners.
[00:21:58] The downside of Linux Mint is it's old
[00:22:01] and that's why it's so stable.
[00:22:03] All right, it's old.
[00:22:04] I went to go build a thing the other day.
[00:22:06] I think I was trying to rebuild WeChat,
[00:22:08] W-E-E-Chat, by the way,
[00:22:10] and I couldn't do it
[00:22:11] because I had to go get the library dependencies
[00:22:13] and blah blah blah things that linux developers like to do and it was really painful and it was
[00:22:19] in that moment that i realized no this is not my go-to operating system distro for linux
[00:22:25] for development for linux development that is very clearly arch but that's also not for beginners
[00:22:32] and also pen testing so i'm building my own docker container that has arch vanilla in it and i'm
[00:22:42] putting my tools on it as I go, rather than just use Kali or Parrot or something. And so for that,
[00:22:47] I use that. So I don't want you to think that I'm anti-arch. Endeavor OS, by the way, looks
[00:22:52] really phenomenally cool. If you're going to start thinking about, I don't know how dark mode
[00:23:01] this is, we'll see. So Endeavor OS is really, really a beautiful thing that I have no experience
[00:23:08] with so i actually would like to try this this is um this is an arch linux distro uh for beginners
[00:23:15] now again um if i was going to that our endeavor os may very well be my go-to os uh for me
[00:23:24] personally having been a more experienced linux user who wants to use things that arch brings to
[00:23:30] the table uh i want to be able to compile things easily i want to be able to publish things to the
[00:23:34] AUR, ARC User Repository easily. I like all of those things. I don't mind Pac-Man. I'm not using
[00:23:39] it in a corporate environment. For example, I used Fedora for 10 years at IBM because I had to
[00:23:45] maintain Red Hat systems and Fedora was compatible with that. So again, pick the right distro for you.
[00:23:51] If you're making videos out there, let me just give you a challenge. If you're making videos on
[00:23:56] your own, please, please make sure that you ask what the user's needs are or prepare videos that
[00:24:06] are designed from the beginning with the expectation that you have for a particular type of user.
[00:24:13] I've been very open with my suggestions and this is why I stick by these suggestions
[00:24:19] for beginners. And that's going to wrap it up for me today. I know that's about a 30-minute video
[00:24:24] so much. I can't, I don't know if Arch is faster than Davian. The rest of this is a big old distro
[00:24:30] war and we love a good distro war. Don't get me wrong. Uh, we can come out of it without any scars
[00:24:35] and we can battle over the, what the best distro is. And, and, and that's fine. There's nothing
[00:24:39] wrong with arguing and debating about what the best distro is for given, given different
[00:24:44] requirements. Uh, but I just think that the whole debate could be, could be shaped a little bit
[00:24:48] better based on an assumed user. And there's another YouTuber I won't name by name who is
[00:24:55] really good at actually, he's really good at actually couching this debate in a way that
[00:25:04] is very respectful. And I like that. So let me just say, thanks for checking it out. Go into
[00:25:13] their chooser guide. If you are a beginner and you're working with me and you're following along
[00:25:17] in any of the booths or anything I do.
[00:25:19] The three distros I would suggest you get first
[00:25:22] is WSL2 with Ubuntu on Windows.
[00:25:25] Fastest way to a terminal as far as I'm concerned.
[00:25:27] Might not be the best terminal,
[00:25:29] but it's the fastest way to one that'll work
[00:25:31] and get you through the coding and stuff.
[00:25:32] Next, you could go to Pop! OS
[00:25:35] running under VirtualBox,
[00:25:37] which works for Mac as well as Windows.
[00:25:39] If you want to have a graphic environment
[00:25:41] that just works.
[00:25:43] Also, by the way, Pop! OS can also be installed
[00:25:46] directly on hardware.
[00:25:47] We actually had somebody install Pop!OS directly on a 2018 MacBook Pro, and it works beautifully
[00:25:52] well.
[00:25:53] It breathes new life into that old Mac.
[00:25:56] And if you want to do Linux Mint, you can do Mint.
[00:26:02] Linux Mint is one that's out there.
[00:26:04] It's not my primary recommendation, but I've been recommending it for so long to beginners
[00:26:08] that I just had to list it.
[00:26:11] And somebody told me, actually, by the way, that Linux Mint is now dropping Ubuntu as
[00:26:16] their basis and they're making themselves a direct debian uh so those of you who may not like ubuntu
[00:26:20] for any number of reasons that people don't like ubuntu might be interested to know that mint it
[00:26:24] sounds somebody just reported today that i mean has either moved away from ubuntu based uh or is
[00:26:30] now uh building uh more of a debian based um um distro uh which makes sense because it's kind of
[00:26:36] already forked off of ubuntu so that's my take on that uh it's really great to to have you and i'm
[00:26:43] I'm going to go ahead and wrap it up.
