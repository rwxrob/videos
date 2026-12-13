# Perl Script for Twitch without the Twitch (youtube-dl, mpv)

Walks through two small scripts, a shell script that uses youtube-dl to list a Twitch stream's available formats and a Perl script that prompts for one and plays the stream in mpv without a browser. Covers Perl details such as the shebang line, backticks, argument handling and exec, then demonstrates playback and lists the dependencies.

I've done videos on IRC and MPV before, but thanks to sirjohndfox we ported a Bash script to Perl that makes this who thing as easy as running twitch-view from the command line. That's right. No browser involved at all. -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Watching Twitch with youtube-dl and mpv
0:32 Listing stream formats with a shell script
2:35 Perl shebang, version, and selection menu
4:13 Fetching formats, handling arguments, and exec
6:00 Demo: playing the stream in mpv
7:29 Dependencies and where to get scripts

`#perl #twitch #mpv #youtubedl #linux #bash #commandline #dotfiles`

## Category

Science & Technology

## Transcription

[00:00:00] John D. Fox has created that uses two things, YouTube DL and I think all MPV to basically use
[00:00:10] Twitch without the Twitch. And I'm going to give those tools to everybody now so you can have a
[00:00:15] copy. I already did a give here. I'll give it to you again. We have one called Twitch formats
[00:00:20] and Twitch view. There's the links in the .files. You can just go to the .files and go take a look
[00:00:27] at it. But I just want to talk through the file really quick and then I'll end this video. So
[00:00:32] first of all, we have this really cool thing. I had no idea that you could do this. This is a
[00:00:42] basic shell script that calls YouTube BL with dash F, which returns the list of formats.
[00:00:51] And, yeah, there's no music right now.
[00:00:53] There's no listed formats.
[00:00:56] And then it uses a command that I've created called map, which is just, I mean, here it
[00:01:02] all, it's not that, it's just a Perl, it's just a Perl command.
[00:01:06] It just loops through every line like awk and does stuff to it, but it does it in a much
[00:01:10] more powerful way.
[00:01:11] What I'm doing on this line right here cannot be done with awk, not as easily, not nearly
[00:01:15] as easily.
[00:01:15] So that's what that's about.
[00:01:17] And I can go ahead and give you the Perl stuff.
[00:01:20] Here's all the Perl scripts that I use for this kind of thing to replace set and awk.
[00:01:25] But in this case, I'm using one called map.
[00:01:27] And not to be confused with the map keyword in Perl.
[00:01:31] So what does it do?
[00:01:34] Well, first of all, if you have a Twitch login set, in my case I do, rwxrob.
[00:01:39] But if you didn't, you could just call it Twitch formats.
[00:01:43] And then you can give it a name like that.
[00:01:46] Or you could just use it without it if you have it set in your environment variables, which I do.
[00:01:50] and then you hit enter, and you'll get a listing of options you can pick.
[00:01:57] And these are directly, you can look at the actual output from YouTube DL,
[00:02:03] and you can see it's pretty verbose, and so the Perl stuff filters it out.
[00:02:06] And we can get a nice little happy pretty one if we want,
[00:02:09] but see how this gives you the format.
[00:02:10] So, long maintained package, yeah, it really is.
[00:02:15] And so, and then you go to the other one.
[00:02:18] this, you know, in Unix philosophy fashion, we break it up into two different scripts rather than
[00:02:23] have them be all in one, particularly because this one just requires shell, and the other one,
[00:02:28] the one we're going to write now is, have written, is Perl. So the name of this one is, what do we
[00:02:35] call it, view, Twitch view, and I'm just going to review this really quick. We use Perl, userbend
[00:02:41] Perl. We don't use the EMV because of the security concerns and the performance hit, so you can change
[00:02:46] if you need to do whatever you have, maybe use your local bin for whatever it is. We require 5.14
[00:02:51] so we can use the say command and get good good Unicode support. Nothing below 5.14 is usually
[00:02:58] is worth using in my opinion. Say is an alternative print that actually puts a line return at the end,
[00:03:04] so it's slower, I mean less to type everything, so that's why I use, but you don't get it unless
[00:03:08] you actually force the use of it. We're going to pre-declare the global-ish variables up here,
[00:03:13] name and format, and then we have these functions. So this function actually takes an array,
[00:03:19] whenever the array passed in, it maps through it, it gives it numbers, it basically is select from
[00:03:24] bash or k-shell or z-shell, and that's just an implementation of it. It keeps looping around
[00:03:30] if you don't answer a number, until you answer a number, then it gives you the answer number back.
[00:03:33] We have another function here called usage, which just dumps the usage, and this actually pops the
[00:03:40] name of the script off the end. So if you rename Twitch view to something else, it'll
[00:03:46] still work because it'll get the right thing. Envy is insecure and unnecessary performance
[00:03:53] hit because it'll look for whatever's in the path. So let people do that. I've always hated
[00:03:59] it. People still do it. That's fine. You can do it if you want. That's fine. Be happy being
[00:04:03] completely insecure um so right here we have get format which this well actually let's put a space
[00:04:13] space here i already committed that so what the fuck i can just leave like this so we have get
[00:04:17] formats so this calls the twitch formats pearl supports backticks um there's another way of
[00:04:24] doing that you can do i think it's qx yeah as i could have done like uh qx like that it's the
[00:04:31] same sort of thing, but backticks are fine. And that runs this, replaces name in
[00:04:35] there. That's, you already know which format says we ran it over here. And it
[00:04:39] picks a format, and then it sits around and it actually returns the format you
[00:04:43] picked by prompting, by picking one of them, subtracting, because you know zero is
[00:04:48] the initial index. And then argv zero in Perl, the name of the
[00:04:55] executable is $0. So argv is always at the beginning, it's the
[00:05:00] very first argument if you don't go go has the action you know it's sure it's
[00:05:05] true to form with c and stuff where the first the zero argument is actually the
[00:05:08] name in pearl argv is is literally the first argument on there so it says give
[00:05:15] me a name if there's no name then set it from the twitch login if that's not
[00:05:18] around go to bail the usage if there is an extra argument let's set it as a
[00:05:23] format so you can pass it in if you want to if you know what it is otherwise
[00:05:26] we're gonna go get it and if we get it then we say the format that we're gonna
[00:05:30] be using here. And that actually can go, but that's not hurting anything. And then we go ahead
[00:05:36] and build the URL for the name and just do an exec. If you exec with quotes like this,
[00:05:42] it will do a shell exec as opposed to a system exec, which will pass the arguments without a
[00:05:47] shell expansion. But if you do, if you put it within quotes, it'll do the shell expansion.
[00:05:50] Those are all Perl-isms. I don't have a semicolon on the last line here, which
[00:05:54] is strangely is a lot like rust um the last line does not need a semicolon that was an accident in
[00:06:01] my case um so so then what so then you can just run it you do twitch view and since it infers the
[00:06:08] name from my environment it'll just it'll go out ask what's going on and it says okay so here's the
[00:06:15] different sizes this time i can pick one though so i'm gonna pick the small one and this this fires
[00:06:21] up mpv you have to install that um which uses a bunch of technology uh movie player sort of things
[00:06:31] ffmpeg combined with mv player i think it is and just just to sell mpv and you'll get this and you
[00:06:38] can shut that down if you want to but now there's my little my little guy and it has sound support
[00:06:44] and everything and you can so you can actually set your transcoding however you want um and i believe
[00:06:51] it'll even give you 1080 transcoding when my Twitch stream might be a
[00:06:57] lower transcoding. Oops, that's a beach back. What happened to my beach? What
[00:07:05] happened to my beach? Well, alright, so let's come back. Anyway, so I lost my
[00:07:14] little guy there he is hello laggy but considering that has to go there and come
[00:07:23] back it's not too bad so they close that up and we're good to go so you have all
[00:07:29] the links to those things if you don't have them just go to go to my github
[00:07:32] which is in the description and or in my abouts and and then go to rwxrob the
[00:07:38] the main repo there and you can go find them in my dot files which are
[00:07:41] highlighted uh and with pi it's nice and putting put a broken glass yeah so there you go that's
[00:07:50] some fun way to to do it thanks for the follows and uh yeah it's not too hard it's not too hard
[00:07:57] i was really surprised how easy it was i was i was really blown away when uh sir john gave that
[00:08:01] script to us i mean the original script of course we ported quite a bit from its original form
[00:08:06] uh i think we have everything committed here oh what i do
[00:08:11] oh i put the semi going did i amend that command already you know what i really don't need that
[00:08:19] i don't if it means another commit i don't want to do it oh sorry all right so that's all give it
[00:08:30] a try download it you're going to need um what are you going to need you're going to need youtube
[00:08:35] DL, which everybody should have anyway. You're going to have MPV, which is a sudo app to install
[00:08:39] if you're on Debian based. If you're going to need the Perl scripts, at least the map one that
[00:08:45] I mentioned, that's the dependency. You're going to need the Twitch format, dash format from my
[00:08:52] doc files, the map for my doc files, the Twitch format for my doc files, and the Twitch dash view
[00:08:57] for my doc files. We put all those on the system. You should be good to go. And yeah, you'll need to
[00:09:03] you'll need to put the Perlman pages on there if you want to understand the Perlis Underline.
[00:09:07] That's all for this video.
