# 🎬 Write a Bash Filter Script with Regex and Run It from Vim (Count Total Weeks)

Demonstrates writing a Bash filter script that finds week counts in parentheses within a Markdown file and appends the total, using extended regular expressions and BASH_REMATCH. Shows how to test it live in a tmux pane, run it from Vim with the filter command, and reuse it in shell pipelines, including with curl, in line with the Unix philosophy.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 The problem: totaling weeks in a file
1:39 Creating test data and a new script
3:36 Reading standard input safely in Bash
5:08 Auto-rerunning tests in a tmux pane
6:49 Matching lines with Bash regular expressions
9:29 Regex types and refining the match
13:05 Summing weeks and integer-only math
14:54 Running the filter from Vim
17:07 Reusing filters with pipes and curl

`#bash #vim #linux #shellscripting #regex #tmux #unixphilosophy #commandline`

## Category

Science & Technology

## Transcription

[00:00:00] For keeping warm, I wanted to show you a little trick that I did this morning.
[00:00:03] I have a situation where I had to count the number of weeks in a file.
[00:00:13] Let me show you what I mean.
[00:00:15] I had, let's see here.
[00:00:21] Okay, so this is just a common mark file.
[00:00:25] That's why they got all ones here.
[00:00:26] this gets all, you know, turned into HTML or PDF or whatever. And I'm like, God, I wish I could have
[00:00:33] these numbers over here added up automatically for me so that I could just put it down here.
[00:00:40] And I was like, hmm, I think I feel a filter coming on. A Unix filter is a program that
[00:00:47] accepts standard input, does something, and then replaces every line of input with some sort of
[00:00:54] output and potentially adds more output to it so the filter that i'm planning to make
[00:00:59] is one that will filter each line look for uh parentheses around the number and then the word
[00:01:09] week or weeks and it will actually add it together and it will give me a total and then it'll add the
[00:01:16] total to the bottom so this is kind of a fun little tool to make and it allows you to instead
[00:01:20] of having to reach for a spreadsheet or something you can actually just write it it's one of the
[00:01:23] reasons that bash terminal skills are so powerful it's also the reason that you don't need a lot of
[00:01:30] plugins in vi because any shell script you could ever write can be better than any plugin so let's
[00:01:36] get let's get to it if we get um first thing you need to do is i'm splitting up a tmix window
[00:01:41] i'm going to split the tmix window in half um and i'm using my own custom things for that but i'm
[00:01:47] just putting it in half. And I'm going to make a file that's going to be my test file. So we'll
[00:01:54] just say something like some line, another with weeks, about three weeks, one with one week. We
[00:02:09] got to make sure we have it non-plural in there. And maybe a blank, something. And finally,
[00:02:16] so like I got this five weeks all right so we want to have that count up all
[00:02:24] those things right and actually let's make one that's got like less like space
[00:02:29] on the end of it or or something other words on it it's just in case we heard
[00:02:32] that we we want to really isolate that down to that one thing so that's our
[00:02:36] test file right and then let's actually write start writing the code so I've got
[00:02:44] a little script that, hey, how's it going? I have a little script that makes a new script.
[00:02:50] If you want to see it, here's what's in it. This is a script that makes a new script.
[00:02:56] So in my scripts directory, so I don't have to deal with it. So I'm going to do new x.
[00:03:02] Actually, there's already one there. So we're going to do new x count weeks. So this is my new
[00:03:10] filter scripts can be very minimal already exists yeah because i already did it but do i want to edit
[00:03:16] it um no so i guess i have to remove it um let's just call it count how about that which count do
[00:03:27] i have a count no okay let's do it let's do it everyone know it's called count so that way if i
[00:03:30] screwed up i can go look at that one new x count so this makes me a new script and gets me all
[00:03:35] started. And we need to, every filter has to be able to read input, standard input. And there's
[00:03:41] a standard way to do this. You have to just memorize this. So you do well IFS equals read-r
[00:03:47] line do done. That is the recipe for reading from standard input safely. The IFS is the input record
[00:03:56] file separator, which you just make it to blank so that it normally it would use spaces or something
[00:04:02] like that if you do that it'll read each line even if it have spaces if you don't do that it'll
[00:04:06] it's not quite as nice the read r line tells it not to do you can look this stuff up by the way
[00:04:12] you just do help read it'll show you whoops help read pipe to more uh and so there you have uh
[00:04:21] read and it has everything it does here but you can see a dash r is do not allow backslashes to
[00:04:28] escape characters you want the actual stuff you don't want you don't want escapes in this case
[00:04:32] um and so let's close that all right so that's just a standard thing to do so what are we going
[00:04:38] to do now now we need to just just for for grins let's just do this let's just say echo line now
[00:04:44] make sure you put quotes around line and echo or it won't it won't do the line return properly
[00:04:48] this is the minimum necessary what's this going to do well let's go run it all right so we're
[00:04:56] to say count and we're going to feed it the file temp foo so now it just prints out all the lines
[00:05:03] right and we're going to be wanting to do that a lot so let's do another little shell script it's
[00:05:08] very easy to write and remember that it's going to run this what we just did for us automatically
[00:05:14] every few seconds now you can add a little bit to what i'm about to do and have it detect when the
[00:05:19] file changes and then only run it when it changes but that's a different project so let's just do
[00:05:24] the easy one so you can just write a little monitor test unit test monitor here you can say
[00:05:29] while true which is forever do uh count uh temp foo and let's actually clear the screen first
[00:05:37] and then we can sleep for a second how about we sleep for three seconds we don't need to
[00:05:43] really wait that long i want to go crazy here if you don't do that it'll it'll be it'll be hard on
[00:05:48] your computer so then click done and that's our little loop this is by the way you want the reason
[00:05:53] that I use bash for my scripting and I use bash for the command line because everything I learn
[00:05:58] on the command line is bash. They're the same. Anytime you execute any command from the command
[00:06:03] line, you're executing, you're writing code. People don't know this. This is, we call it a
[00:06:08] one-liner, but it's just, it's just a terminal. An interactive REPL terminal is code. So we're
[00:06:14] going to run that. And now we see what it does. So if I change this, if I say line like this,
[00:06:20] it'll automatically change it and update it.
[00:06:22] Every three seconds, it'll give me a new version of it.
[00:06:25] So I can interactively run the test in a Tmux pane
[00:06:28] while I'm checking my regular expression and stuff.
[00:06:31] And that's the reason I'm doing it
[00:06:32] because I'm going to be tweaking the regex as I go
[00:06:34] and it's kind of annoying to go back and forth.
[00:06:36] So we're just going to leave that running in that window.
[00:06:37] So then we go back
[00:06:40] and we'll leave line in there for now, just for fun, right?
[00:06:44] Just to kind of keep us, we can change it all later.
[00:06:48] But what do we want to do?
[00:06:49] So we want to extract this piece out of that.
[00:06:52] Hey, how's it going?
[00:06:54] So we want to extract this out.
[00:06:56] So welcome to regular expressions, lads, right?
[00:06:59] So we need to check that.
[00:07:00] So good old double brackets.
[00:07:02] In Bash, you should never use anything but double brackets.
[00:07:12] And if you don't understand why, do the research to understand why.
[00:07:16] The short answer is double brackets do not do dangerous expansion of any kind.
[00:07:21] People use single brackets in Bash because they don't understand secure shell scripting.
[00:07:27] The reason double brackets were added to Bash was to remove the completely unsafe double brackets from POSIX shell.
[00:07:34] They're totally unsafe, and if you don't understand why, make sure you understand that.
[00:07:39] It's really critical, so I'm not going to rant more about that.
[00:07:41] So this is also why we can write a raw regular expression here.
[00:07:46] okay and you get what i'm about to do you can't do in posics another reason to use bash
[00:07:49] so we're going to say this we want this line to match a week that has the word week in it
[00:07:56] right we can actually even test this oops i have an error so because there's nothing in here if you
[00:08:01] want to fill it with something and you just you want it to still work that's uh that's what's
[00:08:05] called the um what's it called i think the null operator it just all it does is just it just makes
[00:08:11] that line a valid line so your code still works if you're just kind of wanting to hold on to it
[00:08:15] but we can move this line here for now so now it's only going to echo lines that contain the
[00:08:21] word weak so already you have something that's kind of useful right but but that's not what we
[00:08:27] want we're getting there no matter what we want to print the line we really just want to count the
[00:08:31] stuff in the line now that maybe you might be writing another filter another day that you you
[00:08:36] know you want to like filter out the stuff and delete things there's like lots of different
[00:08:39] things you might want to do. But in this particular case, we only want to get that week.
[00:08:47] So let's play with this. So again, back to the only printing out the weeks I have it in it.
[00:08:54] But we don't really want the whole line, do we? We just want this week part, right? Well,
[00:09:00] more than that even, we want that week part that has the numbers in it. And I'm just noticing now
[00:09:05] that our test doesn't have uh anything with more than one number so let's do this one has 25 weeks
[00:09:12] in it so we need that too so let's go close that and now we've got um now it's got 25 okay so what
[00:09:22] we really want is we want to have something that has a number so let's put a number there well
[00:09:25] uh the way you do a number is in regex you'll have to learn this but then this is extended
[00:09:30] regular expressions uh not basic there's three there's three primary types of regular expressions
[00:09:35] uh basic extended basic is what sed uses is why i don't use sed sed is like really broken and old
[00:09:41] and busted and um you could use sed uh these are basic regular expressions you can use extended
[00:09:48] regular expressions which is what bash and most everything else grep uses and stuff by default
[00:09:53] or you can use uh pro regular expressions which are the most powerful the basis of pcre which is
[00:09:58] is a library that's in every other language including javascript and python every language
[00:10:01] go they all learn they all use pcre which are pearl compatible regular expressions which set
[00:10:06] the standard so anytime somebody says something bad about pearl just tell them well you know
[00:10:11] pearl did give us the international standard for regular expressions so there you go um and here
[00:10:18] we go what else we're going to do here so we have a number so it still matches right now what if i
[00:10:23] what if I, but it would be nice to know what it's matching, right? So instead of echoing the line,
[00:10:29] let's echo the line, but let's also echo what it matched. And that's a special long-winded
[00:10:35] variable called bash rematch. So we're going to do bash rematch. And zero tells us exactly what it
[00:10:41] matched. See this? So this is on the single line. It shows us what it matched. And we see that it
[00:10:46] didn't get all of the 25. It only got the five. So we have to add a plus to that. So we're going
[00:10:51] add a plus to that. And now it's got the 25 weeks. The plus means one or more. The star
[00:11:03] asterisk means zero or more. But you can write that lots of different ways. I don't want to
[00:11:08] break down all regular expressions right now. Just look into it if you want to understand
[00:11:13] extended regular expressions. That's what we're using. So we also want to make sure that it
[00:11:18] doesn't match anything. Actually, let's add something else to our test case. Let's add some
[00:11:21] numbers that we want to be false failures, right? We want to have another 33 weeks here. We don't
[00:11:30] want this line to match. That should be an error, right? We should not have that line matching. You
[00:11:34] see, it still grabs it though, right? So we need to isolate it. We need to say, okay, I want it to
[00:11:38] be brackets. But when you put it in brackets in RegEx, you're like, what? It's not matching it.
[00:11:43] And that's because the RegEx parentheses have special meanings, so we put a slash in front.
[00:11:49] and that means it turns it into a regular parenthesis, and that should eliminate only
[00:11:55] the ones that don't have it, right? It also did something else that's bad. It eliminated the one
[00:12:01] that has weeks in there, right? Because we put that in there. It broke it, and now we don't have
[00:12:07] the one that has week in there, so we want one that has week or weeks. So we want to put a
[00:12:12] question mark after the S that says, I can have zero or one weeks. S is in there, and that matches
[00:12:19] them both together so that's all matched and it looks like it's matching everything that we care
[00:12:23] to have it match but how do we get to the numbers well that's where it gets kind of fun so then we
[00:12:29] can use the parentheses for what they're intended to be used for we can put the parentheses around
[00:12:35] the number part right and nothing's really fancy so far but now we can just echo um weeks how about
[00:12:43] of this. And we'll put another special variable. It's rematch 1. And this is, by the way, in any
[00:12:53] regular expression notation, the 0 is the whole entire match, and 1 is the first parenthesized
[00:13:01] match, etc. And you'll see in here, it counts. It says, okay, we got 21, we got 1 there. But what we
[00:13:08] want is the whole total of them. That means you have to do some math, which again is better in
[00:13:13] bash than anything else. And so we can say weeks equals zero. You can declare it definitely if you
[00:13:19] want to properly declare it, but that's well and that's good enough. And now we have weeks. Let's
[00:13:23] add them up, right? So instead of doing that, let's do this. Let's say weeks plus equals bash
[00:13:33] match, right? So now we have this variable, and after our whole loop is done, we can echo just
[00:13:38] the weeks. So we can say total, total weeks, right? And save that, and now we get, it should do the
[00:13:48] total. There we go. We have a total of 29 weeks. So let's check our math. You can only do integer
[00:13:52] math in bash, and that's the way it should be. You should not be doing floating point math in your
[00:13:58] shell i'm going to say that again it's a super big bad thing and it's one of the things that's
[00:14:04] most broken in z shell z shell tries to give you the ability to do floating point math and then
[00:14:09] somebody tries to run your z shell script on a positive shell script environment because it
[00:14:12] looks like it's the same and it doesn't do floating point and you have really massive horrible errors
[00:14:17] moral of the story do not do floating point math in bash or shell or bash or anything if you're
[00:14:24] If you're going to do flowing point math, use another scripting language or use BC.
[00:14:29] BC is a very, very robust tool that's built into every Unix distribution and Linux distribution
[00:14:36] on planet Earth and creating a busy box, which is the smallest.
[00:14:39] And you can use that for your shell scripts and get very accurate flowing.
[00:14:43] And it even has precision.
[00:14:45] So you can use that for your flowing point math.
[00:14:47] So a big warning there.
[00:14:49] But we're just doing integers, so we're good.
[00:14:51] Most of the time, we are just using integers.
[00:14:52] We don't care about the rest.
[00:14:54] So, we have what we need. Now, let's go back to removing all this other debug stuff. Let's always
[00:15:00] echo the line, because we do. We want to do that, right? And now we have this file. We can put
[00:15:05] another space there. And now, this is our file, and it transforms our file and adds a line at
[00:15:13] the bottom that counts all our weeks and puts them there. Now, how do I use this from VI? So,
[00:15:19] I got this new cool count script. How do I use it from here? So I've got this really long-winded
[00:15:24] thing here. What we wanted to do is put the total down here. So we go to the top of it and we use
[00:15:29] the filter command in shell, which is the exclamation point. So we use exclamation point,
[00:15:34] I'm sorry, in VI. And then we say, I want it to go to the end of the section, which is,
[00:15:39] my fingers know it. It's right curly bracket. So you do a right curly bracket and you get what
[00:15:45] could have typed down here this is the x command that it could have typed vi is visual mode for x
[00:15:50] in case anybody was wondering and x is the extension of x is the extension of ed so you
[00:15:57] can make argument that vi is the standard unix editor and now we can just type in our command
[00:16:03] you can tab complete it if you want and you run that and then we can go down the bottom of our
[00:16:08] thing and we see that it inserted at the end a total of 34 right so if i were to add if i were
[00:16:15] to change it in any way i could just run it again and it will change it and give me a new total
[00:16:19] so that is the use of a filter this is how you make it it shows you how to do
[00:16:26] how to do interactive testing using tmux windows and i hope you notice that i didn't use anything
[00:16:31] that doesn't come with unix and linux i use nothing more than bash which is a default shell
[00:16:37] i used vim which is the default editor i used tmux which comes on most systems and is pretty
[00:16:45] much considered standard and i just used basic filters and command lines i didn't use any awk
[00:16:50] i didn't use any sed i didn't use any cut i didn't use any of those other things thank
[00:16:55] you for the link to the unix philosophy this this little video that i've done is an example
[00:17:00] of doing unix and linux properly doing it the unix way the way that the people who
[00:17:06] designed unix designed it to be used so that it would be modular the thing is really cool about
[00:17:12] this and i want to show this before i leave is that i can now use this anywhere not just in vi
[00:17:17] if i had done a lua plugin for neo vim or if i had done a plugin for vim at all in vim script
[00:17:23] i couldn't reuse this filter command so so let's say let's try let's let's use our new cool command
[00:17:31] on something that might matter more to you so so you've got this command you wrote this little thing
[00:17:36] like oh i just wrote this one-off thing well guess what now you have a new thing in your arsenal of
[00:17:41] tools to be able to link together with anything else right so so let's say let's say you just you
[00:17:47] know you have somebody else sends you a document and they happen to follow the same format or maybe
[00:17:51] you agree with your friends to say hey just make sure you put parentheses in the word and the in
[00:17:56] the words number and weeks on the line and our filter script will use you share your filter
[00:18:00] script with your friends you just you hand it to them through email or whatever and then they can
[00:18:04] can do anything. They could say, you know, they could even do math. Like if they wanted to right
[00:18:09] now, they could just run count and then feed it, whatever, you know, whoops. Um, we could do this.
[00:18:16] You could, well, I'm trying, I'm just being, I'm shooting for the breeze here. Well, actually you
[00:18:22] could just do temp foo, right? We already did it. That was what we did for our test. But if somebody
[00:18:26] says, you know, uh, 10 weeks, you know, if someone says something like that, you can run it from the
[00:18:32] command line and just do that and the only so what i'm trying to tell you is that it doesn't
[00:18:37] have to be in vim people that use vim technologies and and and and things like split screens and
[00:18:44] and and you know vim scripts and stuff like that when they could have done it as a shell script
[00:18:49] handicap themselves because they cannot use their script in another way they can't they can't
[00:18:57] combine it the thing that's really cool is because these are all linking up standard in and output
[00:19:00] it, you can chain them together with the bar command. So, you know, you could do echo. I'm just
[00:19:07] missing. Tweet, 23 weeks, you know, and you can pipe that in to count, right? But that, whoops,
[00:19:15] I forgot my single quote. So, but I, or I could have done, let's try a printf because printf,
[00:19:23] printf lets you, printf lets you put line returns, right? So, I mean, this isn't a really
[00:19:28] practical example but it is this is i hope you get the point so you could say another uh 10 weeks
[00:19:35] um and that should do it there we go whoops i got 23 weeks that time i don't know i don't think that
[00:19:43] i don't think the i don't think the line returns are working in print up oh they did okay there we
[00:19:48] go so so it combined it so what i'm saying is you can pipeline everything and and that's that's what
[00:19:54] what people normally do yeah and you could curl this and pipe it to count yes you could curl down
[00:19:59] other stuff oh wow yes oh let's do that so here here we have a link address so let's let's curl
[00:20:06] down a link address let's see what's there first so here we have that this is from the internet
[00:20:11] this is from our friend on the internet so we can pipe that and now we can pipe that off to count
[00:20:16] and i get the total number right there could i have done that if i had done it with vim script
[00:20:22] No. Because it's not the Unix philosophy. The Unix philosophy is to make small, usable things
[00:20:29] that do one thing well and integrate. And that's the total Unix philosophy. People leave off the
[00:20:34] second part of the philosophy. They often just say it does one thing well. It's not that. It's
[00:20:38] actually they do one thing well and it integrates with other things. And that's the definition of a
[00:20:42] Unix filter. A filter that takes input and produces output, sometimes just transforming
[00:20:47] those lines as it goes, sometimes doing other things to it. So that's the end of this video.
[00:20:52] and join me on Twitch, rwxrob.tv
[00:20:56] if you want to come over there
[00:20:58] and work on stuff live.
[00:20:59] This is Sunday today.
[00:21:01] We're doing AMA on Sunday
[00:21:02] and we do podcasts on Sunday.
[00:21:04] On Saturday is beginner day.
[00:21:05] So all day Saturday is beginner day when I'm on.
[00:21:07] We have like four or five hours of content
[00:21:09] and we'll be doing beginner boosts and all that stuff.
[00:21:11] So come on by and check us out.
[00:21:13] Have fun with our community.
[00:21:15] Thanks, Aug, for the help today.
[00:21:16] And I'm going to go ahead and end this video.
