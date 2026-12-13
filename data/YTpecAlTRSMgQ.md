# Use if has("eval") for vim-tiny Detection

Shows how to use one .vimrc everywhere, including the vim-tiny found in lightweight container images such as JupyterHub's, without startup errors. Covers wrapping unsupported settings in if has("eval") and syntax feature checks, skipping plugin setup when plugin files are missing, and commenting these checks for later readers.

The vim-tiny that comes on most container distros does not have many of the things most people have enabled in their .vimrc file. To get around all the errors and still be able to use your same .vimrc file everywhere (which you can easily copy with git or k cp ...) add conditional checks around anything that produces an error only when running vim-tiny.

Related:

-   https:github.com/rwxrob/dot

Tags:

    #vimscript #tips #vim #vimrc

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

See http://rwxrob.tv/schedule for scheduled streams.

[ZETID:20210921004748]
https://github.com/rwxrob/zet/tree/main/20210921004748

Chapters:
0:00 Vim errors in JupyterHub containers
0:57 Making one vimrc work everywhere
1:25 Setting up dotfiles and finding errors
3:05 Detecting vim-tiny with has eval
3:42 Checking for plugin support
4:16 Commenting the check and final result

`#vim #vimrc #vimscript #vimtiny #dotfiles #containers #jupyterhub`

## Category

Science & Technology

## Transcription

[00:00:00] working on my uh jupyter hub cluster and it's actually kind of fun i encourage you to come on
[00:00:06] in and watch this is see how these errors here i got so this is jupyter hub you've got it set up
[00:00:11] i'm running a mini cube just has some stuff for work that i'm deploying to our you know
[00:00:14] developer bible getting ready to demo it and i didn't want to have all these ugly errors in my
[00:00:20] personally configured uh uh console and this is a long story um you can click on terminal when you
[00:00:28] go when you uh when you this is vim says you gotta know jupiter hub right so jupiter hub jupiter
[00:00:34] just runs like a lightweight jupiter hub image there's like eight of them and none of them have
[00:00:40] a full version of vim none of them have any editor they don't have ping or anything they but they i
[00:00:46] mean the only editor they have has been tiny which is basically vi basically and uh and i i mean i
[00:00:53] always knew that but it's been a while since i tried to use my vim rc with the plain old thing
[00:00:57] I usually have conditionals in there to detect whether the plugin support is there or not.
[00:01:00] And those if statements in your VimRC can get verbose, but you need them there if you
[00:01:05] want a VimRC that's going to work everywhere, like even worth plain old VI, right?
[00:01:09] That has an XRC and you can use the same file and copy to XRC or whatever.
[00:01:13] A lot of people will have a separate XRC and then they'll have a VimRC.
[00:01:15] But suffice it to say, if you're going to have a VimRC and you're going to use Vim
[00:01:19] everywhere, including Vim Tiny, which I want to do, then you need to get around these problems.
[00:01:25] So this is how I fired up the terminal.
[00:01:26] I click right here, and you get this really awesome thing, which is, just to give you some sense of this,
[00:01:32] I actually, this is all getting saved in my PVC, my, you know, inside of a thing.
[00:01:37] So I just went, this common thing to do, I went into my, this is a repo, right?
[00:01:45] I just pulled this public repo down from my container so I can just configure my container instantly.
[00:01:50] It's a really common method to do that.
[00:01:51] There's like three or four ways of customizing your thing really quickly.
[00:01:54] You can just copy the files over.
[00:01:55] But one of the fastest, if you have access to Git,
[00:01:57] is just Git clone the thing down and then run setup
[00:01:59] and then have kind of a universal subscript
[00:02:01] that just assimilates everything where it belongs.
[00:02:03] And after doing that, that was when, pause.
[00:02:06] After doing that, I went to go just edit my BashRC file
[00:02:11] and I noticed all of these errors.
[00:02:13] And I was like, what is up?
[00:02:15] I wrote some, these are all functions that I wrote and stuff.
[00:02:19] My wife is so noisy.
[00:02:21] And then I did ProTidy, I wrote this to detect bash, to just do something.
[00:02:27] So these are all things that I had relatively recently and I didn't catch it.
[00:02:30] I was like, what the heck? It's just VI improve 8.1. Why is it giving me all these problems?
[00:02:33] So I did a little research. It actually took me about an hour, which is why I'm making this video
[00:02:36] because I want to save you time. And then I went in and I customized it. So now when I do the same
[00:02:40] thing, I don't get any of those errors. I can just do, you know, bash for C here and you can't
[00:02:46] see it. I know it's really tiny. And it just opens up, right? So one of the biggest things
[00:02:50] that vimtiny doesn't support a syntax highlighting. It is a lot of things. It's pretty much just BI,
[00:02:54] as I said. So, I went in and added a bunch of things. So, these are all now saved in my current
[00:02:58] vim rcm adopt files. You can find that in any number of places. But one of the ways of doing
[00:03:05] that, let me show you, is I'm just going to give you the main thing. And this took a considerable
[00:03:11] amount of research to figure this hack out. Check for the eval feature it's called and you can do
[00:03:20] help feature list to get all the features that are enabled and you can check for if you if you
[00:03:24] want to know whether you have vimtine or not checking for eval is a very generic way to do it.
[00:03:28] You can also check for syntax highlighting right you can check I did actually below
[00:03:32] there's another one here where I did if has syntax right that made sense in this particular case
[00:03:38] because, you know, if I even have the feature compiled into the executable, if you don't,
[00:03:42] it'll throw an error. And so that's one way to do it. The plugin options, I'll show you really
[00:03:49] quick. So you can detect if this is a really cool option for detecting if you have plugin support
[00:03:54] by looking for the file. If you don't have the file, then just don't do any of the plugin stuff.
[00:03:58] It's really great because that makes a very complex, you know, multiple plugin VimRC usable
[00:04:04] anywhere by adding that's another little key trick. But this video is primarily about the
[00:04:09] if eval, because that took a long time to find for me. And so, you know, it skips over.
[00:04:16] I personally decided to do, to always add, no matter what line it is on, I've decided,
[00:04:25] I didn't indent here, it didn't make sense. I probably should, but I added this little comment,
[00:04:31] vimtinydetection. Anytime I use if eval, I'm going to put that there because that's going to
[00:04:35] confuse the crap out of somebody who doesn't know better. They're going to say, why are you
[00:04:38] checking if it has eval? You're testing something else, right? And so I put that little comment line
[00:04:43] there to kind of make sense for the random person who's reading through my vimrc to know what's up
[00:04:48] so they can know why it's doing that. But now when I open up my vimrc, I get no errors,
[00:04:52] and that's the end result. So hopefully that tip has helped you a little bit, and you can
[00:04:56] make those changes. You can always, of course, go see the history on my vmrc file and my .files
[00:05:01] if you want to see the exact lines that changed. If you want some more details, thanks a lot.
