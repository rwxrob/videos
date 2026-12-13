# What is pomo? A Command-Line Pomodoro Timer with tmux Status Line Countdown

Introduces pomo, a command-line Pomodoro timer built as a Bonzai command branch, and shows how to download the binary with curl, put it in the PATH and enable bash tab completion. Covers starting timers, including one that ends at the top of the hour, changing settings and intervals, and displaying the countdown in the tmux status line.

The pomo command is a tool I created for doing my own version of Pomodoro method for time tracking (which you can easily search). This video shows how to get mine and incorporate it into your TMUX configuration. My pomo has some things that are not normally associated with such timers:

• Set durations to the top of the upcoming hour
• Set sub-intervals for sprinting within a larger duration
• Get warnings when within a certain distance from the end
• Full Bonzai stateful command branch integration (ex: z pomo ...)

I prefer to take 10 minute breaks at the top of the hour so that people can follow along with me consistently while streaming and such and know when I will be "at the water cooler" next available to chat or whatever.

• The Pomodoro Technique --- Why It Works & How To Do It
https://todoist.com/productivity-methods/pomodoro-technique

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 What the Pomodoro method and pomo are
2:59 Command line requirements and the GitHub repo
5:07 Managing your PATH and local bin directory
7:03 Downloading the binary with curl
9:58 Tab completion, help, and stateful settings
13:05 Starting timers and disabling intervals
15:15 Adding pomo to the tmux status line
19:02 Wrap-up and the top-of-hour Go code

`#pomodoro #tmux #linux #commandline #bash #golang #productivity`

## Category

Science & Technology

## Transcription

[00:00:00] okay so uh merry christmas and all that stuff my wife's watching the grinch in the room we're
[00:00:05] drinking wine on this beautiful saturday night uh we've been listening to christmas music and
[00:00:11] having fun and one of the things that i people have been asking me to give them is is the pomo
[00:00:16] command that i have that i use so i'm gonna do a really quick video on this i i mean i've done
[00:00:20] videos on it before but i'm gonna i recently added some new stuff to it so i'm gonna go ahead and add
[00:00:24] that and show everybody how to do it hmm so first of all what are we talking about we're talking
[00:00:32] about the pomodoro method and i'm gonna let you grip that okay i'm gonna i'm gonna let you grip
[00:00:37] that in fact let me let me make a video make me think it make a thing about this uh uh what is
[00:00:44] uh pomo and how do i get it i get this question all the time so uh pomo is the pomodoro
[00:00:54] method for time management management i'll just give you the short version
[00:01:01] it's really popular and it usually it usually i think it's like four four 20 minute sessions on
[00:01:10] with five minute breaks and then uh and then like uh and then like a like a like a i don't know
[00:01:16] something like bigger break but that never works for coding so i don't do that so i i wanted to
[00:01:21] have a POMO timer that I could change up and do everything. You guys have probably seen this in
[00:01:24] my upper right corner here. So actually, let me turn mine on. So mine, I have a different one,
[00:01:29] right? So I have a version that's been composed into my model, the Z command, and then I have
[00:01:34] another separate one that I'm going to help set up. I'll show you how to do it. So Z POMO starts
[00:01:41] and then I, in this case, I actually just added this. I added this hour. If I put hour, it'll
[00:01:46] it'll add a pomo over here. That'll set its duration to the top of the next hour. So that's
[00:01:52] how many minutes I have until the beginning of the next hour. And then I take a 10 minute break
[00:01:56] at the top of the hour. I know that that's not strictly speaking. That's not the pomo method.
[00:02:00] It just works for me as a coder. And in fact, it ends up being too frequent even most of the time
[00:02:04] because I get really into stuff over two hours. But you might want to change that duration. You
[00:02:08] could do pomo start, you know, I don't know if you wanted to, you could do, you know, two hours,
[00:02:15] right and then you get like a two hour thing over there right uh and the pomo the pomo has lots of
[00:02:21] um settings that you can look at you can go do pomo and then do var data and that'll show you
[00:02:27] all the internal settings this is all the stuff that it that it does to keep to keep uh track of
[00:02:32] everything that's a mistake some of that stuff's mistake but that's okay oh no that's because it's
[00:02:37] all on the z command that's right i forgot i got to make the z command so you won't get that when
[00:02:41] we do the poem so first steps how do you if do you even want to do it right so if you want to do it
[00:02:46] if this is the kind of thing you want you can change the tomato and all that stuff it starts
[00:02:51] blinking when it gets to a certain duration you can read about it um and yes and so um
[00:02:59] so you could go ahead and do the thing you could um so so so first of all how do you get it right
[00:03:05] well yeah it's a command line thing so if you don't have if you don't have the command line
[00:03:09] you know i can't cover that right now right you got to get yourself a command line whether it's mac
[00:03:13] windows uh wsl2 does work it's that wsl2 be sure by the way if you get wsl2 make sure that you have
[00:03:19] the right terminal and everything because colors and stuff don't always play play well on windows
[00:03:23] but they were there but they work without a problem on mac and they work without a problem
[00:03:27] on linux of course so and i'm i'm on just so you know i'm on linux right now uh in a vmware i'm
[00:03:33] running a bunch of server that i've sshed into uh even though i'm running windows on my desktop
[00:03:38] so so where do i get this thing well um if you know how to use curl you can just go ahead and
[00:03:44] curl it down and i'm but i'm going to show you where to go if you don't know how to use curl
[00:03:48] i was talking about scratch the other day so go to github.com slash rbx rob slash pomo
[00:03:55] and p-o-m-o and um this is it pomodoro bonsai branch i'm not going to talk about bonsai right
[00:04:03] now but the reason this this is is a bonsai branch so that means you can compose it into
[00:04:07] another monolith and make it part of a bigger thing that you can just pass around to whatever
[00:04:11] computer you want to use without having to copy a bunch of scripts like you would have to do if
[00:04:14] you were doing a whole bunch of .file scripts or something. And then here's how you do tab
[00:04:18] completion. We're going to do that. You just set up this because all bonsai branches have built in
[00:04:22] tab completion for bash. Eventually maybe for other things, but I'm not going to add it. Somebody
[00:04:26] will have to add it. And then this shows you how to add it to tmux so that it shows up every second
[00:04:33] in the corner of your tmux window uh and so that it's pretty basic but you can go there and read
[00:04:38] about it uh and i just tonight for the first time because i finally got it made it easier to do i
[00:04:43] actually added some binary releases so if you don't even want to bother uh with the hassle of
[00:04:49] um you know doing the other go install or installing go and all that stuff you just
[00:04:53] want to go get the binary and have it work right uh you should be able to do that so if you you
[00:04:58] can just click on it obviously and download it to your downloads directory and move it around
[00:05:02] or you can do the terminal way to do this which is just use curl uh and the way you do that is
[00:05:07] first of all just like anything on the command line you you have to have it in your path if you
[00:05:12] don't know what your path is this is mine this is your path it has to be one of these directories
[00:05:16] that's the only place so i got a problem there but that's the only place that your system looks
[00:05:22] to run things if they don't you can have a script or an executable so anywhere else and you can run
[00:05:27] run it just by doing dot slash whatever if I had a pomo if I want that right right there but but
[00:05:32] you really don't want that right you want to be able to run this from anywhere so you need to put
[00:05:35] it in one of these directories and that's going to be the thing if people don't know terminal
[00:05:39] they're going to they're going to have to learn that you can drag it around if you want to use
[00:05:42] some sort of stupid graphic interface or you can just go to the place you want it and then curl it
[00:05:47] down right normally you would check this but if you're curling over HTTPS it's relatively safe to
[00:05:52] do that. So where am I going to put it? Well, I have created my favorite place to put this,
[00:05:57] and I suggest everybody have one, is rwxrob.localup. And if you, by the way, if you want to learn how
[00:06:03] to manage your path, I'm going to just divert a little bit on this. There in my dot files,
[00:06:10] rwxrob.com. You can go see all the stuff I have for my path management. Okay. I cannot stress
[00:06:18] enough how valuable it is to have a path append and a path prepend function and then managing
[00:06:26] your path this way because then you can take the same batch rc file and you can use it for
[00:06:30] work or other places like that and so what this does is this builds up from whatever the other
[00:06:34] path is and puts it on there people mistakenly add to the end of their you know all caps path
[00:06:39] environment variable all the time and end up with redundancies in there they trick them up later and
[00:06:43] kind of thing so so you might want to go look at this it's a separate video on that but but that's
[00:06:48] if you don't know about paths that's that's that's what's up with paths okay so uh let's go back so
[00:06:55] we're back to our path so we have this we've created a path i it's really great having a dot
[00:06:59] local bin because you have to ask your assistant administrator or do it or something so let's go in
[00:07:03] there let's go into tilde slash dot local slash pin and we're going to use a curl command we got
[00:07:09] stuff already down here but we're going to use a curl command to get that binary uh and add the
[00:07:16] video to the description eventually but but we're not doing that right now this is you know this is
[00:07:23] just a a a temporary break um so anyway let's go ahead and um we're gonna go ahead and get
[00:07:32] if you're talking about the keg yeah i definitely will do i always do that so we're gonna so here
[00:07:37] here's our binary now you can probably figure this out just by looking at it right you can click on
[00:07:41] it and it will get you you know kind of a url down there you can look at but but here's something
[00:07:46] magical uh you can download anything on github by going to the latest release uh and i am going to
[00:07:52] go take a moment to look up the one that i already have documented here i should probably put this
[00:07:56] document um let me see here docs no where are me oh where am i where am i okay i went to the right
[00:08:07] thing yeah so here we go so this is a this is this is how you can install pretty much anything right
[00:08:13] so curl dash l which says redirect uh in case it has a redirect this is the magic you put latest
[00:08:19] here right and then you put the name of the binary and then dash o you have to tell it what you want
[00:08:23] any of it now and this is this is for kegs so we're going to use one for pomo same exact line
[00:08:27] right so i mean you can type that i'm going to try to remember it see if i can do this offhand
[00:08:31] so there's the name of the repo and then releases latest download and then the binary name and then
[00:08:37] of course where we want it to be later we don't probably don't want that other name so let's try
[00:08:40] it so let's say curl dash capital also the redirect works https colon slash uh github.com
[00:08:49] rbx rob slash pomo slash uh releases slash latest slash down is it download or loads
[00:09:00] download okay download slash and then the name so i want one for linux so i'm going to get pomo
[00:09:08] underscore wait dash uh what is it linux dash i don't remember amd64 all right 64
[00:09:19] and then dash o and i want to call it pomo let's call it let's let's call it yeah pomo pomo
[00:09:27] all right so that should get the binary now it's downloading it and we can look for it oh hey there
[00:09:33] it is so you can see it uh and it's of course it's you know it can't run it if i do pomo like i'm
[00:09:39] sorry you're not executable right well you know normally this is the step where you'd like look
[00:09:43] at the file or run it against the checksum or something like that but we're just gonna schmod
[00:09:46] plus x it schmox is schmod plus x schmod plus x which i hate typing so we type that out uh
[00:09:54] schmod plus plex pommel and now we should have a pommel command right so now i can run
[00:09:58] oh wait let's turn on the completion so complete this is bash completion it's built in it's also
[00:10:03] built into the bonsai stuff pomo pomo this by the way that only works in bash uh unfortunately z
[00:10:09] shell does not have uh internal completion it's one of the reasons z shell is brain dead in my
[00:10:13] opinion i would never use it but complete actually pomo pomo and then you can do pomo tab tab and
[00:10:23] you can see all the different commands right uh there's lots of stuff that's built in uh you can
[00:10:29] read about it just by pushing enter oh sorry you have to do help on this one because the default
[00:10:33] is to is to do a thing so you do it worked you got yours to work nice so pomo center printed
[00:10:39] countdown timer with the tomato this is a beautiful wonderful now page supported uh bonsai
[00:10:46] stuff which i spent a tremendous amount of time on last year and i've been perfecting over this year
[00:10:51] i'm so proud of the bonsai project um it's my baby i love it uh because i can just read everything i
[00:10:58] can write all my documentation in the in the portable man pages that travel with the binaries
[00:11:02] I don't have to have-- it's really just fantastic.
[00:11:04] And that's what Pomo is.
[00:11:05] Pomo has got that all built in.
[00:11:06] So here we get all of our aliases and stuff.
[00:11:10] You can set the change of durations.
[00:11:11] You can play around with all the settings here.
[00:11:13] But it's probably wise for you to just do pomo init.
[00:11:17] So if you do pomo init-- well, actually, you can go read about it.
[00:11:20] Let's read about what pomo init does.
[00:11:22] So read about pomo init.
[00:11:23] pomo init sets all values to the defaults.
[00:11:27] Help is blah, blah, blah.
[00:11:28] The init command sets all the cache variables
[00:11:30] their initial values. Any variable name from conf will be used to initialize if defined. Otherwise,
[00:11:36] the following hardware package globals can be used. So this is the stateful part of stateful
[00:11:40] command trees. All bonsai trees have, most all of them have a conf and a vars, which is maintained
[00:11:46] in your home directory under .config or under whatever. And you can go in there and you can
[00:11:50] save those things, your .files, and keep them around. And so you have a cache and then a config.
[00:11:55] config is kind of more persistent and the cache you can it goes away you don't care the config is
[00:12:00] where you put your defaults so if you wanted to put your defaults there you could do that but as
[00:12:03] we do if we do pomocomp like this we put pomocomp data you'll see that there's no data in there
[00:12:09] uh but if we do pomo uh var data we should see that there is also no data in there so we haven't
[00:12:17] run anything we're we're absolutely clean um but if we run pomo in it it it will actually give us
[00:12:24] our var data so that sets our data which goes into a file and it's like super hyper easy to parse
[00:12:30] uh and it does parse it actually every time it runs it doesn't have to parse it every time because
[00:12:35] it saves a time stamp to it but whatever so if you wanted to go in there and actually mess with
[00:12:39] the vars you could just do var edit and that'll actually open it up and you go change the things
[00:12:43] directly if you want to uh just make sure problem is not running when you do that so that those are
[00:12:48] that's some of the way to change the settings for and you can read about all that uh all those
[00:12:53] things are also, I think, covered in the help. So, yeah, you can like shortcuts. Here's the
[00:12:58] shortcuts, var set duration, warn, a prefix, and blah, blah, blah, right? So, if I just run Pomo
[00:13:05] right now, you'll see that it doesn't have anything because we haven't started it yet.
[00:13:08] So, we're just going to accept the default duration and we're going to say Pomo
[00:13:12] start, right? And now when we run Pomo, we get a number, right? So, the default duration is 62
[00:13:20] minutes uh that's left over from long ago i should probably change that uh but you know if we like i
[00:13:26] said if we wanted to go to the top of the hour so we have like a few minutes before the hour goes
[00:13:30] you could also do pomo start hour and then it would change to uh 42 minutes and 30 seconds or
[00:13:37] whatever that is right so and that's kind of nice and this other number over here is um is
[00:13:43] still kind of left over from when I was doing 20-second clips. And this is kind of my ongoing
[00:13:52] clip thing. Now, if you want to just see it, you can just do this. You can just do watch Pomo,
[00:13:56] and that'll just give you an example of this runs every two seconds. If you want to change your
[00:14:01] watch to one second, you can dash N1, and you can run your Pomo. And you can see, you can just kind
[00:14:06] of get a sense of what it's doing right now. Obviously, you don't want to have to run a watch
[00:14:10] in the corner so you might want to you know do something else with that but you can see this is
[00:14:14] kind of annoying maybe you don't want that that that thing uh if you don't want it you can turn
[00:14:19] it off um i can't remember what it is though so this is good var data i think it's um interval
[00:14:26] it's the interval it's the interval timer so that's kind of nice if you want to have like
[00:14:31] intervals within your pomo right like you want to like really bust it out and then you get another
[00:14:35] five minute break so like if you're doing interval training or something and you could you could do
[00:14:38] that even within a larger POMO of the group. Um, so anyway, uh, uh, let's do a hit. Let's go ahead
[00:14:44] and do, um, I mean, there's lots of things we can do this. We could do interval set, uh, intervals
[00:14:53] to empty. I don't know if that's going to work. We might have to do var set. Yeah. Okay. So,
[00:15:04] So that should get rid of the interval.
[00:15:07] Okay, so now our interval's gone.
[00:15:08] And we can do pomovar data, and you'll see that it's set to nothing.
[00:15:13] So if the interval's empty, it just doesn't bother showing it to you.
[00:15:15] But you're still wondering, well, how do I get this in my tmux to show up?
[00:15:19] Okay, well, so let's go edit the tmux file.
[00:15:21] tmux rc at, whoopsie, .conf.
[00:15:28] And there's a whole video I've done, and many about the boosts,
[00:15:32] about how I do my tmux.
[00:15:33] we're not going to get into that. We're just going to go straight for the pomo. So
[00:15:35] anytime you put a hashtag in front of a parenthesized thing, it will run that pomo
[00:15:43] inside there. Now I have zpomo, but you could change it to pomo like that. And if you're using
[00:15:48] myconfig, you can actually reload your tmuxconfig dynamically by using the leader key and then just
[00:15:53] R. And you see that reloaded and it's grabbing, it's now grabbing the pomo command, just the
[00:15:59] plain pomo command instead of zpomo. So you can actually have multiple pomo timers if you wanted
[00:16:03] to you can have like you know just for every different binary wherever you put it uh in fact
[00:16:07] if you if you name the if you change the name of your binary uh bonsai automatically changes the
[00:16:13] config and vars state to someplace else for that different command so i have to do is copy the
[00:16:17] command in fact you could just make a hard link to the command and have another one completely with
[00:16:21] different totally different settings it's using the same binary yeah it's cool i know
[00:16:28] so uh anyway so status right like i mean who else is going to pat myself on the back
[00:16:35] anyway you have to turn your status on and in order for this to work you need to set your
[00:16:39] interval status to one up here otherwise it's not really useful right because it's going to be
[00:16:44] annoying because it's going to i mean you could make it like 10 minutes if you want or five or
[00:16:47] whatever but but that's how you get the granularity that we have here i'm going to put mine back to
[00:16:52] to zpomo and i'm going to refresh so that it's using now my my tmux is using this now if you
[00:16:58] don't have that that quick key the the r do your refresh uh you just have to restart your tmux right
[00:17:04] and uh or actually um we could actually go look at the actual command if you want to type it in
[00:17:11] uh where is it where is it it's a unix system it's a unix system um
[00:17:23] that's not it i'm trying to help you out here i'm trying to find it
[00:17:32] reload is it reload there we go okay so bind dash r r source file blam and it wrap that's a really
[00:17:43] great line we i should do a whole i'm going to do i'm going to do a whole video just on tmux not to
[00:17:46] mention put it in my book yeah i'm going to plug it terminal velocity coming out hopefully may the
[00:17:52] 4th next year uh mastering the fastest human computer interface um and it will include full
[00:17:59] full breakdown of TMUX configuration, why you want to use it, and everything.
[00:18:02] But that's one of the things. Anyway, so if you add that, then, but if you don't have that,
[00:18:06] I think you can probably just run that. Actually, let's try that. I am challenged by this.
[00:18:11] So, and you can do, this is the TMUX command, right? So this leader colon, whatever your leader
[00:18:17] is. I changed my leader to be the same as screen, which is control A, but that's another story.
[00:18:22] And then we'll do this.
[00:18:23] We'll say source-5, just hit tab, tilde.tmux.conf.
[00:18:30] And that will, like, load up the new tmux if you want to do that.
[00:18:34] If you don't want to have to get rid of all your entire session and go to it.
[00:18:38] And so then you can start, you know, wondering why you're not getting some more stuff done with your new Pomo command.
[00:18:46] HR is a shortcut for it.
[00:18:50] There we go.
[00:18:51] So I have 37 minutes before the top of the next hour, at which time I'll take another
[00:18:55] break.
[00:18:55] And in case you're wondering, on Twitch, that's when I do my talking.
[00:18:59] So I started doing this little video here because somebody was asking about it, and
[00:19:03] I decided to just make a video at the top of the hour.
[00:19:05] I try to fit them into that 10-minute period, but sometimes I don't make it.
[00:19:08] Just another invite to anybody to come on in to the Twitch, the Twitch.
[00:19:12] Use the Twitch and the YouTube if you want to.
[00:19:15] And if you have recommendations, let me know for the pommel thing.
[00:19:21] go ahead and put those in there otherwise uh you know we can we can just celebrate uh i mean there's
[00:19:26] there's a lot of good argument to not use it as a terminal thing to put it like outside of your
[00:19:30] terminal especially if you're a streamer because you know i might be off the terminal i might be
[00:19:34] out looking at a website or something and you know you can't see my timer and some people are
[00:19:37] probably looking out but but for me this has been just it's been plenty and a lot of times i don't
[00:19:42] i don't have graphics up and i don't you know necessarily need it uh but that has been a
[00:19:48] a successful test please you know like and subscribe and follow on github especially if
[00:19:53] you like my repos it actually is very worthwhile to me for you to follow the repos that you like
[00:19:59] because of the street credit gives me and stuff like that and people may maybe other people will
[00:20:04] notice it better and maybe give some of the stuff a try as a final thing i will say that in order to
[00:20:11] update the pomo to have the hour thing in there i had i went in there and i updated my awesome go
[00:20:15] list and i added uh d time uh which is so if you're into go and i mean i know that's not what
[00:20:23] this video is about but if you're into go i went up there and i added uh d time which is where i
[00:20:27] learned about peg for the first time it's my first peg grammar i ever created and then i use this to
[00:20:32] actually add top of the hour uh which is now a function that's now a function inside of the d time
[00:20:38] uh library if you want to give that a a look and i mean if that's the kind of thing i mean any of
[00:20:44] of this code if people ask all the time how do i learn how to code well go go to awesome dash go
[00:20:49] mine or somebody else's and just read through the code that's there and preferably find somebody
[00:20:54] that you know you reasonably trust them to write good code and and then you could uh you know just
[00:20:59] go go look at it go look go look at what's going on you take a peek at it uh and that will be it
[00:21:07] that's where you can go you can go do all of that all right we'll talk to you later
