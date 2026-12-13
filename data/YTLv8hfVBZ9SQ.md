# Bash Script to Move Last Download to Current Directory

Demonstrates a shell command that moves the most recently downloaded file into the current directory, optionally renaming it. Walks through turning it into a standalone Bash script by importing its helper commands as functions, applying conventions from the Google Shell Style Guide, and testing it. Also explains how it finds the newest file using ls, an array and a default parameter value.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Demo of moving the last download
1:59 Making the script standalone with Bash functions
5:19 Replacing dependencies and cleaning up output colors
9:45 Applying style conventions and testing the script
11:49 Editing scripts from any directory with vic
13:00 How the newest file is found
15:12 Questions about paths, ls colors, and aliases

`#bash #shellscripting #terminal #commandline #vim`

## Category

Science & Technology

## Transcription

[00:00:00] Okay, so people have asked for me to talk about how to do the move last utility.
[00:00:05] I kind of showed it off with a little bit of show and tell here.
[00:00:07] Because it's one of those things where you just get so excited by a tiny little thing that makes your life just that much easier.
[00:00:14] First of all, let me show you what it does, assuming I didn't break it just now.
[00:00:18] I think I did. We were just messing with it. We decided to do a video on it.
[00:00:30] I'm out here and I have a sound I want to download a sound right I just downloaded this awesome
[00:00:37] sound I'm gonna go ahead and download that again just to prove the point so this downloads the
[00:00:42] sound like is on my system somewhere right it's actually in the downloads directory but I want
[00:00:48] to get it here one of the most annoying things to do on the terminal is to go move around and copy
[00:00:53] things from where they are I could have just moved and then you know do downloads actually
[00:00:57] um, tilde downloads. I mean, it's just, I suck at typing. So there's all my stuff that I got so I
[00:01:05] could do, which one is it? I don't even remember the name of it. Right. The truth is I don't normally
[00:01:09] look at the names anymore because I don't need to remember them. So there's this big, long, hairy
[00:01:13] name, right? So it wouldn't be great if I could just do that and then put it right there. But what
[00:01:17] if I had a command where I could just do this move last, uh, uh, Hey dot wave. So what I wanted
[00:01:25] to do is like move that whole file wherever it lives to this current directory get it from the
[00:01:31] downloads directory and rename it done one command there it is hey dot wave the end how do you
[00:01:39] download the thing uh and so we started i started showing people uh this command that i had started
[00:01:45] writing i'm just going to go through the command really quickly i'm not really gonna um i'm just
[00:01:50] going to unpack the command for you, not, um, not like take you through it, like really, really
[00:01:55] detailed. Uh, but you caught me in the middle of making this command, uh, sort of less Unixy, um,
[00:02:04] as I had it before I have it, uh, relying on a bunch of other commands, uh, that are, you know,
[00:02:11] that's the Unix way, make one command and each command that does something. Uh, and I actually
[00:02:15] was bringing in this function so I could make it into an independent script that just can stand on
[00:02:20] its own without any dependencies other than what's on the system already by default. And of course
[00:02:26] this currently is a shell script, a dash script, not necessarily a bash. On the newest right, yes,
[00:02:32] there's still a newest dependency. So let me show you a cool little VI trick. So I'm actually, I
[00:02:37] don't know where newest is. It's pretty relatively close. I don't even know where I am. I'm just
[00:02:41] going to go ahead and import it in here uh the way you do that is I'm just going to type uh I'm
[00:02:46] just going to type uh cat uh which uh newest because I know it's in my past somewhere so and
[00:02:55] then I do bang bang and send this line to bash which is probably another way to do that but that's
[00:03:01] my favorite and then it goes and finds the whole entire script and injects it into my vi session
[00:03:06] right there as you can see this is bash so that means i have to upgrade the whole script bash
[00:03:11] instead of posix uh you know dash and um you can see it's doing a lot of fun stuff uh this is one
[00:03:18] of my favorite things from bash which sets the uh input a separator to uh an actual backslash end
[00:03:25] character but we're not gonna get into that right now uh so there's a good old ls-1 i could have
[00:03:34] on this with a find command, but this is good enough. And I'm going to go ahead and do some,
[00:03:41] I'm going to do a little bit of upgrading here and properly declare this. So we're going to
[00:03:48] declare F. So echo F minus one. This is an array. So we're going to go ahead and declare it as an
[00:03:57] array. And I'm going to go ahead and declare this too. I hope I'm not breaking anything, but
[00:04:03] uh i want to check that okay uh what is dash g's check for dash g is one of the most common
[00:04:09] oh definitely make this a match i just went through another video if you want to watch it
[00:04:12] uh the google i went through the google shell style guidelines and it is awesome i think every
[00:04:19] shell scripter should read it uh and it makes a really solid case an explanation for using double
[00:04:24] brackets versus single brackets uh the biggest part being that single brackets do shell expansion
[00:04:32] and double brackets do not I've been coding in shell for years and I did not really have a solid
[00:04:38] handle on that until I read that guideline it was really great to read that uh so I'm just doing a
[00:04:42] couple of other things that I recently learned about in the so yeah go watch that video if you
[00:04:46] want it's on YouTube and uh there's a number of other things going on here that are okay to do
[00:04:53] uh but you know a little bit magical uh i'm gonna go ahead and put uh the function
[00:05:02] wait so actually i need to i imported this guy this guy needs to be a function now so i need
[00:05:08] to make him a function newest uh i'd love that they said not to use the function keyword that
[00:05:14] made me so happy they didn't say not to but they like didn't like it uh i don't like the function
[00:05:19] keyboard so uh this tell n thing is is pretty much it's pretty it's too hard to do here uh tell
[00:05:27] n this is actually using a peg markdown parser written in shell uh to do syntax highlighting
[00:05:34] using a pseudo simplified markdown syntax and i'm super proud of that but uh way too much to put in
[00:05:42] there that's definitely gonna stay its own thing uh if you don't want to do that though uh we could
[00:05:48] comment that out and i can give it to you without the dependency uh and just actually you know what
[00:05:53] i can lose the dependency on teln and i'll come back to that a little bit later let's finish our
[00:05:58] our porting of all our dependencies uh or importing of all the dependencies and making them into
[00:06:03] functions instead of um instead of uh you know separate commands so yeah you found the guideline
[00:06:12] thank you for that. I think we're all good to go. I do need to practice using newest.
[00:06:19] There's a problem you have with using functions too, is it's a little bit hard to test them
[00:06:23] without having them as commands. You can go ahead and test. This guy though, I'm going to go ahead
[00:06:29] and change this one from a teln to just a plain old. Should I do print? I can just do printf.
[00:06:41] i can do should we do printf i kind of like printf lately um so so yeah um
[00:06:48] and and we'll do what the first color is and then we'll do uh what the second color is
[00:06:58] and if you don't have a printf you kind of have to know about this uh and then backslash and i'm
[00:07:06] going to follow the convention of putting curly brackets around around variables um
[00:07:11] and you know what else i'm going to do another convention that they do they have if you have
[00:07:15] more than one function uh google recommends you add a main function and i like that because people
[00:07:22] from other languages can accept that and and like it it means nothing happens until i call it so
[00:07:27] down here i'll just call main and i'll give it um uh all the arguments which by the way they also
[00:07:34] said was the standard way to call printf is from c yep uh but when you start to have a number of
[00:07:42] things it kind of starts making more sense uh percent s it also i mean it also feels a lot
[00:07:49] more like a template variable or uh you know template literals from javascript format strings
[00:07:56] from python and uh i think it's just called format strings in rust which i've really been
[00:08:02] warming up to tell you the truth uh so what do we have here uh okay so that was me making another
[00:08:10] another color distinction so it's hard to know whether to put the color there or the actual thing
[00:08:15] um either one would work
[00:08:18] oh i mean i mean i mean i mean let's try this with echo all right enough of this craziness
[00:08:28] uh so that will be this will be um from what was it before i broke it
[00:08:34] so i i just broke my thing so let's was it red i think it was yellow right
[00:08:42] i don't know what it was i'll have to go figure it out so no i actually think it's gold gold
[00:08:48] uh from no no no no no we want this to be kind of gray about that gray
[00:08:57] This is not the part you care about, I know.
[00:08:59] But it's
[00:09:01] I'm a little mad
[00:09:05] that I didn't check what my colors were.
[00:09:07] I should probably
[00:09:09] go do that right now. Anyway, I'm trying
[00:09:11] to show you too, is you can actually import colors
[00:09:14] directly.
[00:09:15] I am obsessed with colors,
[00:09:18] okay? Just lay off.
[00:09:20] I tell you what,
[00:09:22] we'll add the colors later.
[00:09:23] Okay? They'll be in
[00:09:25] the next segment.
[00:09:27] all right so from uh from actually from i need to hear the music a little bit more
[00:09:36] and we'll go to let's get rid of all the colors for now two is i'm using the convention that
[00:09:45] google suggests which is to put uh brackets curly brackets if you don't want to and i actually
[00:09:49] like that because you can find your variables easier two all right uh
[00:09:56] yeah i mean that's simple enough that's that's all good uh we don't need to do any escaping or
[00:10:00] anything in there and uh that's good enough for for for government work or whatever people say
[00:10:05] these days uh local from and local to good yes thank you very much that would be consistent with
[00:10:12] the the um and of course these are now local too we talked about that on another video
[00:10:17] it's a long video of that that i think it's an hour and a half but i go through every single
[00:10:23] point in the style guideline from google and i gotta tell you i'm so happy i did it um so this
[00:10:29] declares f is an array these are locally uh that backslash n does the new line return yep this is
[00:10:36] just saving me from doing two echoes i could have just done this might be easier to read did you just
[00:10:40] do it this way uh you'll see this a lot in shell code uh unfortunately there's a lot of shell code
[00:10:48] out there that does multiple echoes on different lines uh not local mv oh whoopsie
[00:10:57] thank you for that all right so main echo this is a really great one that they did too this
[00:11:05] passes all the arguments to the script on to the function as they were passed uh which is really
[00:11:12] awesome so that's a that's a pretty healthy little script that's almost ready
[00:11:18] to give to y'all let's test it shall we shall we test it go back and download
[00:11:25] this thing again download save file okay okay save that file and let's hope it
[00:11:38] works move lasts another dot wave it did it huzzah it copied it over so let's do a quick review
[00:11:49] you might notice by the way that the script i've been editing is not in this directory i'm using
[00:11:54] something called vic which is for me it's just a function it just opens vi them against the files
[00:12:03] that's the first argument which is and the which finds the argument finds that file so it's a
[00:12:08] really handy way to open up and edit a script wherever it lives to tweak on it. Sometimes it's
[00:12:14] a bad idea because you'll end up tweaking on the script and forgetting to commit it to git or
[00:12:17] something. So it's not always the best thing, but if you're regularly committing your .files and
[00:12:22] your scripts and stuff, it works well. It's a pretty good way to do that. So vicmvlast, I don't
[00:12:28] have to know where it lives. I can just go edit it. And sometimes that's nice to see what's inside
[00:12:35] of a thing by the way so vicls will actually open ls where it is and you can see the binary file
[00:12:41] inside uh and that i think you just give a full path to a single argument uh for the single argument
[00:12:50] i asked earlier about changing the path uh as in this path about why it would change that and when
[00:13:00] and stuff. I have to look into that one. Let's just wrap up this video about MVlast. So we've
[00:13:05] created four functions. I don't like to call them functions, but that's what people call them.
[00:13:11] I actually call them subroutines or procedures because they're not functions. They don't have
[00:13:16] return values. LastDown sort of has a return value, but it's the thing that it prints out,
[00:13:21] which, you know, call it what you want. I'm not calling it a function. So, and this here is where
[00:13:29] magic happens so this says you know print out ls in other words list you know one to align
[00:13:35] with no color uh all of the files in order that the so that the last one the most recent one with
[00:13:45] the most recent um uh last modified time appears at the top and uh if nobody passes in an argument
[00:13:55] go ahead and use this directory as the argument this this is beautiful this little thing here
[00:14:01] this parameter expansion this parameter expansion says use if there's a value for one if they passed
[00:14:07] in an argument use it otherwise use dot it's a way of setting a default value and it's just so
[00:14:13] awesome it's one of the best things about shell that i just really love that saves you like
[00:14:17] several lines of code uh and so yeah and then that's that's it this grab this this creates an
[00:14:24] array uh a whole bunch there's probably lots of ways to do this but this this return so it creates
[00:14:29] f is an array and f minus one says take the top item uh or the last item i think off the list
[00:14:37] um and and one of the two i can't remember i have to go look up the which are these trds one of them
[00:14:44] is is ordering the list so that uh the most recent one is either at the top or at the bottom i don't
[00:14:48] remember uh but but this would imply that it's pulling it off the off of the um off of the bottom
[00:14:55] so that means the last item listed is the most recent and so it grabs that one and echoes it
[00:15:02] and then that can be uh returned to uh to to this uh move last i would never do that oh you're
[00:15:13] talking about moving it to another place yes you can do that does that not work that should work
[00:15:19] does that not work uh no because it would have messed up my sorting peter in this case yeah and
[00:15:28] this in this case i mean this is this is again so in fact ls may not be the best thing here you
[00:15:33] could use you could use you could use find as well so ls or find all i need is a list of all
[00:15:38] the files in the directory uh and there's there's at least four ways to do that so i just did ls
[00:15:45] now i just want to use ls fastest and simplest and i made sure there's no colors in the output
[00:15:49] uh colors can mess up the title um but i am curious about this comment about the full path
[00:15:56] so you're saying you can't move it to a new path pretty sure you can uh he asked about using a
[00:16:02] second argument for a specific to spec a path but that's not yet no because we just did that
[00:16:07] uh why would you mess color mess up sorting uh i have color equals auto and i combine it with
[00:16:13] those sorting options in the past uh probably because my ls is already in the past my ls was
[00:16:20] already mapped there we go color equals auto could that be a reason uh aliases are used when you're
[00:16:28] executing interactively um i'm pretty sure they're used from scripts too yeah i have to go look i
[00:16:37] I always go back and forth between that and functions.
[00:16:38] Yeah, I didn't want to take any chances.
[00:16:43] Command ls.
[00:16:45] Yeah, I guess I could have done that.
[00:16:47] I don't use that a lot, but I could have done that.
[00:16:51] There's that one one.
[00:16:54] I can remove this guy.
[00:16:55] I don't need him anymore.
[00:16:56] All right.
[00:16:57] So any other questions about that?
[00:17:00] Any other optimizations you guys can see?
[00:17:05] So newest downloads just says if it's if you know last down is command one of your scripts
[00:17:10] Here's a little video about how to add color. So you may have seen the other video. I just did about
[00:17:15] how to do an MV last and
[00:17:18] This is a fun video a fun little tool to pull in the last download and put it in your current directory or whatever you want
[00:17:24] To name it whatever path
[00:17:26] You can watch the video about that
[00:17:28] But what I would like to do is actually have it print out color
