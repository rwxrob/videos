# Add RGB Color Escapes to Bash Scripts

Shows how to add RGB color to Bash scripts with ANSI escape sequences, including the 38;2;R;G;B format, the closing m, and the reset code. Covers storing colors in read-only variables inside the script, using ANSI-C quoting so echo needs no -e flag, and picking colors with the cpick tool. Ends with a random color command.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Adding color to a move-last script
1:22 Picking a color with cpick
2:35 Google shell style guide and read-only constants
4:18 RGB escape sequence syntax explained
7:52 Why keep colors inside each script
9:27 Color variables and the reset code
11:21 Vim macros and semantic Markdown coloring
13:21 Testing and fixing the colored output
14:38 ANSI-C quoting and random colors

`#bash #shellscripting #terminal #ansicolors #linux #rgb #commandline`

## Category

Science & Technology

## Transcription

[00:00:00] oh all right let's end this video now we'll do a video on color um status uh add rgb
[00:00:15] a color escapes to bash scripts
[00:00:26] uh okay and then i'm gonna go ahead and put a mark in that twitch mark um rgb plus
[00:00:36] all right so uh here's another little video about how to add colors so you may have seen the other
[00:00:43] video i just did about how to do uh an mv last and this is a fun video a fun little tool to pull in
[00:00:51] the last download and put it in your current directory or whatever you want to name it whatever
[00:00:54] path. You can watch the video about that. But what I would like to have it do is actually have
[00:01:00] it print out color here instead of just from and to. It's kind of boring. And so I'm going to use,
[00:01:06] yeah, I'm going to add some colors. I'm going to add colors two ways. I'm going to use a tool
[00:01:10] that has been created from one of my longtime associates I've been mentoring for years
[00:01:15] called CPIC that allows you to embed color. It needs a tweak though, and I'm going to talk about
[00:01:22] that and i'm going to show you how to how to just do it by by by itself uh so let me first of all get
[00:01:27] a hold of one of these things i'm going to cheat um and use cpick uh and i'm going to say um so
[00:01:35] i'm going to do let's see here uh bang bang and i'm gonna do cpick uh bash and i want green all
[00:01:44] right so and then i'm gonna go find a green so i'm looking around for a green well where's my
[00:01:52] green i can't see it today because aquamarine that's pretty good oh there's a good chartreuse
[00:01:57] let's try that one all right so i'm going to pick that one and that's pretty good so there you go
[00:02:03] uh and then i just reopen the script because it screws up the screen a little bit and it goes
[00:02:07] ahead and inserts it right there for you uh uh yeah it's just to see if you're interested that
[00:02:15] food sticks so much. Apparently it was an MIT at first. Probably. Yeah. How do you add? Show how
[00:02:22] to bash scripts. Oh, right. For man sometime. So, oh, you've been talking about the man page colors.
[00:02:30] Yeah. Yeah. I actually have a thing on that. But so it's something new that I just found out from
[00:02:35] reading. There's another video on the Google's shell scripting guidelines. Really recommend it.
[00:02:39] It's an hour and a half. But even if you don't watch that, go read them. They're super good.
[00:02:45] I agree with everything in them, pretty much.
[00:02:48] That's rare.
[00:02:50] People in the chat here know that about me.
[00:02:53] And I was really excited to read it.
[00:02:56] CPIC is on GitLab.
[00:02:58] Yep, if you search on GitLab for CPIC, you'll find it.
[00:03:01] It's a Go program.
[00:03:02] I actually want to rewrite one in Rust entirely.
[00:03:05] I'm really seriously thinking about rewriting CPIC in Rust as an exercise with Ethan, probably.
[00:03:11] Ethan's the guy who wrote it.
[00:03:13] he and i have been working on color stuff for a while but the reason i'm even i'm not really
[00:03:18] talking about plugging cpick even though i think it's really awesome uh the main thing i want to
[00:03:22] show you here is that you've got um uh yeah i know i i just rewriting it's it the rewriting
[00:03:31] cpick and rust is is definitely definitely going to be done it's like yeah read the google style
[00:03:37] guideline yes uh that's that's what i mean i think you should read you should either read it if you
[00:03:41] If you want to read it along with us, I kind of read it and talk about it on video.
[00:03:46] There's a YouTube video that should be up today.
[00:03:48] I have to wait 24 hours before I can put things from Twitch up on YouTube, just so you know.
[00:03:51] But it is a really solid guideline, and it's got some really great ideas in it.
[00:03:56] Speaking of which, read-only is the one that I pulled out of that.
[00:03:59] That's how you define a constant in Bash.
[00:04:02] You're like, Bash doesn't have constants.
[00:04:03] Yes, it does.
[00:04:04] Yes, it does.
[00:04:06] All right.
[00:04:07] And so there you go.
[00:04:09] I'm using the convention of always using capitals for globals.
[00:04:13] And there's lots of reasons for doing that, which, again, style guideline goes over that.
[00:04:18] But the reason I'm doing this video is to show you how to do color, specifically RGB color.
[00:04:24] So the old boomers out there have done color before me.
[00:04:28] I'm two years shy, boomer.
[00:04:29] May have used colors before, and they were using one of any number of other ANSI escape
[00:04:35] sequences to do color.
[00:04:36] But thank God, all modern terminals, I can now actually say this.
[00:04:40] Thank you, Microsoft, for finally catching up.
[00:04:42] We can now say that all modern terminals support RGB color.
[00:04:47] Million, thousands, whatever.
[00:04:49] And that's really, really awesome.
[00:04:51] So if your terminal doesn't support color, you're missing out.
[00:04:55] And the fact of the matter is that if you don't have color in your terminal,
[00:04:59] most of the time, actually, Microsoft is a little late
[00:05:03] getting a terminal that actually supports true color.
[00:05:06] but they do have that. Mac's had it for a long time and and Linux has had it for a long time and
[00:05:11] so here's how you do it. It's not that hard. You need to do an escape sequence so this this means
[00:05:17] escape so 033 whatever that is that is the escape for an escape. I know that sounds complicated but
[00:05:24] the escape key produces that thing and this is its octal value I believe and so this is it this
[00:05:33] you have to have a bracket, you have to have some number sequence that specifies what's coming next
[00:05:41] and in this case it's always for RGB it's always 38 semicolon two semicolon okay so don't forget
[00:05:49] that it has to be 38 semicolon two semicolon and I regularly delete the two semicolon here and go
[00:05:56] what am I missing and then nothing's working so don't be mean two 38 semicolon two semicolon
[00:06:03] So this sequence from I'm gonna highlight it with my mouse use my mouse for much, but where's my mouth?
[00:06:08] Oh, there we go. So this part right there says get ready
[00:06:12] Here comes an RGB color. All right, and then the only thing yeah
[00:06:16] The other thing you need to remember is actually all of that right there
[00:06:19] And then the other thing you remember is the M at the end. Don't forget the M at the end
[00:06:23] That says the end of an escape sequence. What is an escape sequence? So the short answer is it's a special
[00:06:31] Non-printing thing that the terminal sees
[00:06:36] You know it prints it out just like anything else, but it doesn't actually print anything
[00:06:40] It sends instructions to the terminal to tell it what to do what mode to change and this gets eights back way way way to teletypes
[00:06:48] But that's where it comes from and then you have of course the R
[00:06:53] G and the B and and that's it. There's no there's no exodecimal
[00:06:59] You know version of this you can write your own little converter. It's pretty easy and fun by the way
[00:07:04] So you might want to write one of those and then you can just alter these numbers however you want to want
[00:07:09] So if you want to do zero, so let's do a true. I mean this was this was sure. Let's leave our chartreuse in here
[00:07:14] Let's call it char
[00:07:17] Trous and pretend like we actually know how to spell chartreuse. Is that how you spell it? I don't know. Did I spell it right?
[00:07:22] chartreuse
[00:07:26] sure chartres there we go yep that is all right so chartres and uh i mean let's do red how about
[00:07:34] that red's easy oh i broke it look i did i not tell you i was gonna break it i do that all the time
[00:07:41] all right so just know not to do that it's actually nice to have a little tool that helps
[00:07:46] you with these things uh so that you don't have to remember them all the time uh and then you can
[00:07:50] just copy them but you know let me just pull back a bit why would you put color in your script well
[00:07:55] Well, instead of having like a library for it, right, which I did for a long time, because all your scripts are dependent on the library when you only might need three, four, five, ten colors, and you can just put the colors in the script, and then the script is completely portable and doesn't have that problem.
[00:08:09] System variables for those colors, so that you can just use words anywhere to get the color.
[00:08:15] It makes sense to make system variables.
[00:08:18] I actually did that, Peter.
[00:08:19] Watch your eyes, people.
[00:08:23] this is what happens when you try to do this okay so again don't be me i'm like the anti-example
[00:08:33] of of this uh i i got so into colors that i actually made uh environment variables
[00:08:43] for every one of the css colors and it's in my src if you want to go see it and it's no just
[00:08:51] don't do that you don't need it i've since come to to realize that almost always when i'm going
[00:08:57] to use colors i only want at most 10 or 12 colors in any script and it's just always better to put
[00:09:03] the color in the script and then just i mean the unix guy in me is like oh and i make like i made
[00:09:09] a soul routine and an rw an rgb routine actually i still have it and i also of course you have to
[00:09:15] have a random one too you want to see a fun one too okay let me just show you how these work i
[00:09:19] I think you guys already figured that out, but then we'll have some fun with this because
[00:09:21] obviously these are, since these are numbers, you know, you can randomize those, right?
[00:09:25] You can have all kinds of fun with that.
[00:09:27] So, so here you go.
[00:09:29] So 128, there's chartres, there's red, uh, and then I can do, uh, so here we go.
[00:09:35] So down here, let's make this first one.
[00:09:37] Uh, I'm going to use Google's convention.
[00:09:40] I'm going to say, uh, chartres.
[00:09:44] I don't like all caps, but I'm going to be a good person and do what they told me to do.
[00:09:50] I mean, some of the conventions in the Google thing make it clearer to read, but they make it a lot longer to write.
[00:09:58] So Chartres, and then over here, since we're just changing to a new color, we can just put red.
[00:10:02] Actually, I'll make this one Chartres, and no, I'm not typing that again, so I'm just going to paste it.
[00:10:09] So red here, chartreuse here, two, two, there we go.
[00:10:16] And then something else you can't forget, you need a reset.
[00:10:20] So I'm going to just put an X there.
[00:10:23] If you don't have a reset, I mean, I can type out reset.
[00:10:29] Why not reset?
[00:10:30] If you don't do a reset, the colors will bleed and take over everything else.
[00:10:36] Yeah, so so you don't want that to reset you just send a zero M and that will reset system
[00:10:43] You know all kinds of things with antsy colors by the way escapes not colors
[00:10:48] You can clear the terminal much faster than the clear command
[00:10:50] Number of great things you can like animate the line and everything is a whole whole rabbit hole of wonderful
[00:10:58] Psychedelic, you know animation at your disposal
[00:11:03] on it. It can be very addicting. Everybody who watches
[00:11:05] me knows that I'm seriously addicted to this.
[00:11:07] I do
[00:11:09] kind of wish that this word was
[00:11:10] there. That's easier to read.
[00:11:14] And type.
[00:11:15] So there we go
[00:11:18] on that. And let's
[00:11:21] go ahead and see. Two cents. We got more two cents.
[00:11:23] Ten times, do they make
[00:11:24] macro or whatever? Yeah.
[00:11:26] Just don't do multiple
[00:11:29] random colors. That will give a mess.
[00:11:30] Yes.
[00:11:33] Yeah, you can do a Vim macro.
[00:11:34] I'm seriously against Vim macros, period,
[00:11:37] because they make me dependent on macros
[00:11:39] when I can be dependent on the script.
[00:11:41] So I'm very fond of doing scripts
[00:11:44] and doing shell integration into VI,
[00:11:46] which is the original intent.
[00:11:48] I'm very much against a lot of Vim scripts,
[00:11:53] unless only the minimum necessary Vim script.
[00:11:55] And anything that can be done with a shell script,
[00:11:57] I do it that way instead,
[00:11:58] because it can be used anywhere, right?
[00:12:01] CSS people might recommend classifying or color use.
[00:12:04] So, yeah, and I completely agree.
[00:12:06] That's how I did it, actually.
[00:12:07] I don't know, you guys, in the earlier video, I don't know if you saw, but I actually had
[00:12:11] Markdown.
[00:12:12] So, can I show you something I'm sort of proud of?
[00:12:15] So, tell, if I want to do tell, tell, and I can use, so the classifier scripts, I actually
[00:12:21] use, I wrote a peg language parser and shell.
[00:12:25] hello uh but this uh you know is uh important and that's the kind of thing i think you're talking
[00:12:37] about right is semantic expression um you can do you know parsing and add color and you can
[00:12:44] actually integrate your own markdown syntax uh if you want that script by the way um that is here
[00:12:51] that's another video of course uh vic tell i have to look them all up i'm pretty sure it's uh
[00:12:59] mark yeah uh vic mark here is this this routine uh this is a completely different thing but uh
[00:13:07] if you want to write your own markdown parser let me give that to the studio audience there will
[00:13:12] have to be another video on that someday to introduce you to peg parsing in general which
[00:13:15] i'm gonna do a lot of uh coming up here because i'm gonna write my own pendoc light parser in rust
[00:13:21] using pest.rs so stay tuned um all right so and i don't know where i am now so let me see uh move
[00:13:31] move last uh let's try that move last well it's all green it didn't it didn't didn't really work
[00:13:38] did it what did i do wrong good people i did something wrong oh the ic move last i broke my
[00:13:45] thing i promise it works just not right now it's like uh oh because they're all chartreuse my red
[00:13:54] is not red right so red is r it's up here 255 r 0 0 uh and that should do better even though i'm
[00:14:04] just going to keep moving random things from my downloads directory over here which is sort of
[00:14:08] dangerous all right there you guys we have a red one and a green one and you can see the difference
[00:14:15] um i actually think it didn't actually do the move i think i
[00:14:20] killed the move command nope there it is uh
[00:14:23] ls yep wow got a couple of getting started videos
[00:14:27] i'll have to delete those getting started videos right now
[00:14:31] uh oh it's a directory all right well you know
[00:14:34] this is super dangerous don't ever do what i'm doing
[00:14:38] rm dash rf super dangerous uh okay so you wanted to see some randomness right
[00:14:43] for rgb which is super fun so you can actually do this just with i think it's really great about
[00:14:48] about um the way that we did this let me let me go revisit this one more time
[00:14:52] so the thing is really great about bash in particular i don't believe this is supported
[00:14:56] in other shells um is that you can use uh gosh dang it move
[00:15:03] oh move last i lost our music so i'm so sad now anyway the thing is really great about bash is see
[00:15:13] these little single quotes here? Those single quotes actually tell, so the left-hand side
[00:15:21] becomes a binary. It's the actual bits, not a text escape version of what will become the bits.
[00:15:29] The actual value gets placed into CHA. Why do you care? Because that means you don't have to escape
[00:15:38] it with echo echo normally has to have dash e uh to use line returns and stuff like that
[00:15:43] so that means you can do this so you can use echo red song sonya and it'll do red sonya or something
[00:15:53] uh and then then i've made of course i'm not following google guidelines here but i made a
[00:15:57] random and that just does a random color uh and you know where this goes right this gets really
[00:16:03] crazy really fast while true do echo uh rnd uh nyan uh we'll do a dash and so it doesn't line
[00:16:15] return uh and you know what this is gonna do people i'm sure you know the rgb rgb colors for
[00:16:28] the wind uh and that's actually if you want to see what that thing does uh oopsie oopsie daisy
[00:16:36] i think my rnd is actually a function yep so i'm gonna have to eek that to y'all if you guys want
[00:16:43] a copy there you go studio audience thank you for joining me you get a free copy of the rnt color
[00:16:49] command um so uh and what that does is it it just gets well you can see what it does it just picks
[00:16:57] a random number and then um this is actually doing a solarizing that one's not going to work
[00:17:01] for you darn it that's a different one oh i'm feel bad oh there this is a good one something
[00:17:08] i meant to like change that echo random color something something something this one's better
[00:17:16] i think yep this is the one that doesn't require solarize solarized uh type rnd color i've been
[00:17:23] obviously going through these oh you see random color dower she blows so this is much more
[00:17:31] understandable obviously this is the one I wanted to give you so throw that other one away and you
[00:17:36] can have this one give rnd color there you go a free gift for signing up for the youtube for
[00:17:49] clicking like and all those other things youtubers say and I don't like being a youtuber but I am
[00:17:57] apparently now so uh there you go it's been fun I have to get my music back that's how you do RGB
[00:18:05] uh it's really fun and simple uh hopefully you can you can play around with that a little bit
[00:18:11] to your heart's content and and colorize all the things uh but it's you know it's not too hard
[00:18:18] so go for it go give it a try have some fun with that uh and i am gonna go back to something else
[00:18:23] bye
