# Bash Regex vs Patterns: ${var//pattern/replacement} Doesn't Use Regex

Shows how a Bash script that turns empty Markdown links into search links uses both a regular expression and a parameter expansion. Explains that the expression between the slashes in a parameter expansion replacement is a glob-style pattern, not a regular expression, even though the two can look alike.

Say you want to match a regular expression and get a capture a run of characters from it, but then you also want to replace characters in that same line. To do this entirely in Bash requires use of both a regular expression and a parameter expansion pattern match.

Study the following script to understand what is going on.

-   Can you spot the regular expression?
-   What type of regular expression is it? Which engine?
-   Can you spot the pattern match parameter expansion?

https://raw.githubusercontent.com/rwxrob/dot/main/scripts/toduck
Thanks sponsors, subs, and followers:

* GitHub: https://github.com/sponsors/rwxrob
* Twitch: https://www.twitch.tv/subs/rwxrob 
* Twitter: https://twitter.com/rwxrob
* Discord: https://discord.com/invite/9wydZXY

[ZETID:20210804220056]
https://github.com/rwxrob/zet/tree/main/20210804220056

Chapters:
0:00 Auto-filling empty Markdown links from Vim
1:24 Replacing Vimrc Perl with the script
2:40 Pattern matching versus regular expressions
3:15 Capturing link text with BASH_REMATCH
3:47 Parameter expansion replacement uses patterns
5:05 URL encoding in pure Bash
6:02 Recap: slashes don't mean regex

`#bash #regex #shellscripting #vim #markdown #commandline`

## Category

Science & Technology

## Transcription

[00:00:00] Start recording. Here we go. So let's say you are trying to make something that translates
[00:00:08] an empty string. So let me give you a simpler one. You want to have, you want to make this. You want
[00:00:15] to make it so that you can run a script and have, this is a markdown link, and you want to surround
[00:00:22] this text and you want it to automatically populate it with a link. So in
[00:00:29] your VI you want to do that, right? So you see how that works, right? And why would
[00:00:33] you use that? Well if you're, let's say you're editing a file foo.markdown or
[00:00:40] something and you say here is my reg x regular expression link and you just want to be able to
[00:00:54] save that and have it automatically fix that right well the first step to that is getting this to be
[00:01:00] seen and converted so we wrote this so you want to change that and you want it to do what I'm about
[00:01:06] to do. So I do bang bang and I pass it to two duck and then it populates it. It grabs the text out of
[00:01:13] it and makes a link to a search so that I can just click on the link in the search in the web page
[00:01:18] and it'll go right to it. And then if I don't know exactly what I want to link to directly,
[00:01:22] I can just link generally to a search. And the cool thing is that then later you can put this
[00:01:28] in your VimRC so that you, I did another one in Perl here, I'm about to fix this one so it doesn't
[00:01:37] induct.go, is actually the one I'm fixing right now. And so instead of doing this, I can get rid
[00:01:44] of all of this PerlPy, which is awesome, and just do it by sending it, sending the whole thing
[00:01:52] through 2Duck.
[00:01:56] Now, if I do that, we should be able to see this pretty quickly.
[00:02:02] So this is the scenario.
[00:02:05] The scenario is you want to be able to say,
[00:02:08] I have another link here.
[00:02:15] Now, I should be able to save this and have it work.
[00:02:18] No, it didn't.
[00:02:20] It's just on save right now, I think.
[00:02:22] Yeah, it's not happy. Well, that's the scenario anyway. So I go fix my Vim RC again. Turn it off
[00:02:32] for now. It's not ready. But it will be. It will be very soon. And when this is done, we will not
[00:02:38] have to use Perl, which is fine to do this. But the reason I did this video is because in the
[00:02:43] process of making this video, it became apparent to me something that I've kind of had a sense of
[00:02:49] for a while, but never really documented it well. So I went into the map page and figured it out.
[00:02:53] So it turns out that pattern matching is different than regular expressions. Now you
[00:03:06] knew that, right? You guys know what they are. If you don't, we're going to have to do a whole
[00:03:09] video on it. I don't want to go too overboard on this. They're not the same. And so here's
[00:03:15] the example. So let's say you know about regular expressions, you know about that they grab out
[00:03:20] areas. I'm not going to explain it in this video. And that's what happens here, right? So this says,
[00:03:23] this line says, hey, go find that line that has the brackets around it and an empty parenthesis
[00:03:29] combination and take the stuff in the middle out. And the parenthesis here say, capture that and put
[00:03:35] it into the bash rematch stuff. And so one, zero is the whole match. One is the thing. That's not
[00:03:43] we're tired of talking about. That is awesome, right? But then when I went to replace it, I was
[00:03:47] like, oh, what about this parameter expansion where I do a slash or a double slash? You probably
[00:03:52] know about this. This is a way to take a line or something and transform it without using set.
[00:03:57] You just say, okay, I'm going to replace it. Now, the thing that catches me every time
[00:04:02] is that the expression between the slashes here in a parameter expansion replacement is a pattern
[00:04:09] match and not a regular expression. They look very similar. And I'm not going to go into detail
[00:04:14] about the difference. I just want to point, this video is just to point out the difference to you.
[00:04:18] So like when you're doing this kind of refine and replace, this is totally different. You'll
[00:04:23] notice that this has a bracket, right? But this just has a star here and the star says match
[00:04:28] zero or more of a thing. Now I probably, I mean, I could put a plus there or something. There's
[00:04:34] lots of other things. But it means something totally different, right? And then this kind of
[00:04:40] loosey-goosey looks for any text that starts with a bracket and then ends with a bracket and then
[00:04:45] has empty parentheses after it. And then replace it with the stuff that we got out of our regular
[00:04:51] expression match, our true regular expression match, which is much more powerful because we
[00:04:55] can save off the fields and the spans, whatever you want to call them. And so then we stuff our
[00:05:01] text in there which is the stuff from inside the brackets and then we we grab
[00:05:05] our duck prefix put it here and then we URL encode which is another video you go
[00:05:10] watch that the the text that comes out there's this URL encode readings by the
[00:05:13] way is all in bash there's no you can do it entirely in bash if you wanted to
[00:05:17] make your script portable you could put the URL encoding inside of here if you
[00:05:21] really wanted it's actually not that hard in fact bang bang let's do it let's
[00:05:28] do our which URL and code I mean why the hell not we'll just we'll make wrong
[00:05:40] coded URL if this is right okay so now I can just call wrong code URL line if I
[00:05:47] want to do that so you can put that in there if you want this it's it's pretty
[00:05:51] hairy though so I don't know if that's what you want to do I'll take it over
[00:05:55] now I don't need it because I'm using the unix method which means
[00:05:58] I've already got it someplace else, so I have a dependency on another script, but it's a script
[00:06:02] that's already guaranteed to always be there. So the main point of this is regular expressions
[00:06:06] are not patterns. So you need to know the difference between a glob pattern and a regular
[00:06:12] expression. But most importantly, when you see a slash here inside of this parameter matching stuff,
[00:06:18] that does not mean it's a regular expression. I mean, a lot of times people will think that
[00:06:23] because that's how sed does it or awkwardly, but it's not. This is a glob pattern. It's a
[00:06:30] globe pattern. You can set that to extended. You can just read all about it in the man page.
[00:06:35] So this is pattern matching, and this is a regular expression, and that's the difference.
[00:06:39] And that's all I have to say about that. Bye.
