# Magic of Vim + Perl Regex Saves Me from Broken Links, Sed Would Cry Like a Little Baby

Demonstrates using Vim with a Perl one-liner through shell integration to turn empty Pandoc Markdown links into DuckDuckGo search links. Argues that Perl regular expressions are better suited to this than sed, and that shell integration removes the need for numerous Vim plugins, and criticizes the premise of Neovim. Also defends Perl as a command-line tool meant to replace utilities like sed and awk.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Magic trick: auto-linking an empty link
0:29 Perl one-liner and vimrc mapping explained
1:56 Why leave links empty while writing
2:48 Shell integration instead of Vim plugins
4:33 Defending Perl and its original purpose
5:53 Perl on the command line everywhere

`#vim #perl #regex #linux #commandline #pandoc #markdown #sed`

## Category

Science & Technology

## Transcription

[00:00:00] through the magic of vi and pearl i shall now perform a magic trick
[00:00:07] you see how it says at apostolic right now all right presto chango close my file reopen
[00:00:17] apostolic is now linked to a switch stream
[00:00:20] yeah you want that don't you i know you do here's how you do it
[00:00:29] anybody who is bagging on pearl regular expressions can bite me right now because i'm
[00:00:34] going to show you why pearl regular expressions are awesome and why pearl one-liners rule the day
[00:00:41] so this i know it's it's a heavy duty thing but it happens at the end so it's okay
[00:00:47] so what these two vim pre leaves do and this is pretty lazy is they the the percentage sign here
[00:00:52] says send the whole file i know i know i know it's overkill right but uh uh it's so much awesome
[00:01:02] um and so here you go watch this i'm going to send this line to eeks
[00:01:08] and now you have that line you can put that line in yours this line here in case you want it by the
[00:01:14] the way, this line right here substitutes any empty Pandoc line with a link to DuckDuckGo.
[00:01:21] So you don't have to stress about getting the proper link to the right thing. You just leave
[00:01:27] it, come back later and change it. I know I feel so, I have people, everybody opening issues on my
[00:01:36] knowledge base saying you got all these broken links. I was like, yeah, but I'm going to make
[00:01:39] it eventually. And then I just never did. So I said, fine, I'm going to automatically make any
[00:01:43] empty link go to duckduckyo automatically it actually turns out to be really useful so um
[00:01:50] again this is uh uh you know that's the kind of regular expression that makes said cry like a
[00:01:56] little baby this is why pearl is king of regex would do empty link anyways yeah yeah oh actually
[00:02:06] i do empty links because what ends up happening is there's like when i'm writing you know like
[00:02:11] hypertext i have something that i really want people to be able to read more about i mean the
[00:02:16] whole idea of hypertext is that you know the complex terms you know something like what's that
[00:02:20] you know rather than provide an explanation right there i link to the explanation or something
[00:02:23] uh but sometimes like for example you know i don't know like brave scandal right i could rather than
[00:02:30] linking to the brave scandal i can like put an empty link around you know current brave brave
[00:02:35] scandal this is vimrc but you want it you want my vimrc too here you go i mean these are all
[00:02:42] online but you're welcome to take it do what you want yep so once again that is shell integration
[00:02:52] that is why you don't need 30 plugins in your vim and it's why neo vim is a disastrous fail
[00:03:03] of a project based on its very premise from the beginning. I'm gonna stick to that. I don't want
[00:03:09] to fight about it right now. I had a great fight last time though with it. Why would I have done
[00:03:15] it with VimScript? I could have done it with VimScript, but I don't need to. That's the whole
[00:03:21] point. The whole point is that I am integrating the shell. I'm doing one thing well. That's the
[00:03:28] unix philosophy vi is an editor vim is an editor if you try to make it into more than that you're
[00:03:35] breaking the fundamental unix philosophy without necessarily to do that and um so for example uh
[00:03:43] you know you could there are so many examples of this probably the best thing to read is
[00:03:48] is to go read about uh vi magic if you go read about that on rwx.g uh and you can read about
[00:03:54] you know integration with the shell using the exclamation point or the why i call it magic one
[00:03:57] that allows you to fully integrate your shell.
[00:04:01] And when you fully integrate your shell,
[00:04:02] then you're not writing plugins anymore.
[00:04:04] You're not reaching for solutions or designing crap
[00:04:08] that allows you to use Node.js to write plugins.
[00:04:10] You're using your shell
[00:04:12] and you're using filters from the shell
[00:04:14] and you're modifying things
[00:04:16] and you're adapting them as they go.
[00:04:18] You're using full filters,
[00:04:19] you're using everything that Linux brings to the table
[00:04:21] or Unix brings to the table that is so powerful,
[00:04:24] the very idea of a pipeline.
[00:04:26] And that continues to go forward.
[00:04:28] That's just key vitamin.
[00:04:30] Yeah, I do too.
[00:04:31] I mean, it's a few more.
[00:04:32] And you can go watch stupid.
[00:04:33] You can go to rwx.gg slash stupid or slash don't.
[00:04:39] I don't remember what it's called.
[00:04:40] Slash pearl.
[00:04:41] And I'll give you a big, long article about why pearl, saying pearl is dead or is a read
[00:04:49] only language is stupid because it just means you don't know what pearl.
[00:04:52] The ability for Perl to even fill in the gap between C and shell as a backend language for
[00:04:58] web development is proof and testament to its amazingness. Was it meant to be a systems language
[00:05:04] that had thousands of lines of like enterprise code like Python is being used for today? Hell
[00:05:10] no. It was never meant to do that. It's a testament to its amazingness that it was ever even to fill
[00:05:16] that gap. And so when people, yeah, people who slam Perl, they just, they don't know it. So just
[00:05:23] don't slam it until you know what it is. And what Perl's primary purpose, Larry's wall's purpose was
[00:05:28] when he made Perl, was to replace sed and oc and tr and cut and all of these things that are like
[00:05:35] all different. They have different kinds of regular expressions all over the place.
[00:05:38] His goal in writing Perl was to write a command line tool that would replace those things and
[00:05:43] and synchronism and to this day it still dominates at that thing people who use awk and said and don't
[00:05:48] know about pearl i feel sorry for them because they just don't know better and they do it pearl
[00:05:54] is on every system that's been built in the last 25 years and it's right there for you to use from
[00:06:00] the command line do you need to write a full script on it hell no are you a pen tester and
[00:06:04] you break into a system and you want a powerful thing over there without having to ship over a
[00:06:08] payload, it's there. You wouldn't be writing your stuff in there. It's got a full HTTP library.
[00:06:13] Actually, it doesn't. You got to get that from CPAN, I think, which is good. The only downside
[00:06:17] is it's a little bit slower to boot because it's a little bit bigger than AUK. That's it.
[00:06:22] And that's not an issue today. So, yeah. But, you know, who doesn't want to learn the industry
[00:06:27] standard regular expressions? Most people don't think they have any relevance today, but they do.
[00:06:30] That's another rant. Maybe I'll cut this thing up.
