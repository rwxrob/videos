# Cleanup Carriage Returns (^M, \r) with Vim and Nvi

Shows how to find and remove stray carriage returns (^M, \r) in a script downloaded from Pastebin that fails with a bad interpreter error. Compares what cat, nano, Vim and nvi reveal, including a case where Vim hides the characters even with list mode on but nvi shows them. Removes them with a substitute command across the whole file.

Pastebin leaves some nasty line ending artefacts (carriage returns from a bygone era). In this case they were virtually invisible to Vim, so it was nvi to the rescue. He's how to identify and correct this weird issue with nothing but your editor. (And you can forget about nano helping you out in this situation.)

Chapters:
0:00 Carriage returns in Pastebin downloads
1:43 cat and nano do not show them
2:08 Showing hidden characters in Vim and nvi
3:39 Removing carriage returns with substitute
5:38 Vim list mode and trailing spaces
6:33 Reproducing the bad interpreter error
8:01 Vim hides ^M but nvi shows it
10:00 Editing the file makes Vim show them
11:10 Final cleanup of the whole file

`#vim #nvi #linux #vi #terminal #pastebin`

## Category

Science & Technology

## Transcription

[00:00:00] Hey everybody, just somebody shared a really great script with me on Pastebin and I've had this
[00:00:05] problem before so I thought I'd make a video about it. Really quick video. When you use Pastebin,
[00:00:12] when you, you know, curl down the file, if you do like curl dash whatever to get the file,
[00:00:17] where if you copy and download it, oftentimes you're going to end up with these caret m's,
[00:00:24] which are control m's, which are actually carriage returns, as you might be more familiar,
[00:00:29] literally know it as backslash r um and we won't get into the history of line editing endings uh
[00:00:36] that have existed over the years but um you know there's been many but uh you know backslash r
[00:00:43] backslash n is that's the common tcp ip um line ending it and it's also still a line ending i
[00:00:51] think windows and edix has always been backslash n only uh i think mac for a while had backslash
[00:00:58] are only for a while so large that's all largely been taken care of and usually you can you know
[00:01:03] get will take care of all those files for you by the way you can be able to say you can set settings
[00:01:06] for which one you want but if for if for any reason you end up with these things in your file
[00:01:11] first of all how do you see them so like when i went to go run this thing um i had i had to
[00:01:18] recreate it actually there we go so we had we had this going on and this is another reason to use vi
[00:01:24] by the way i think emacs can do this too but when you use emi ebi you can see these extra characters
[00:01:28] here you cannot see them uh as easily in in other in other things uh so i went to run it and it said
[00:01:37] you know you got this and you got this error on the video thing right so you might go i mean if
[00:01:43] you cat it you're not going to see it because why it's not there twitch twitch view it's not there
[00:01:48] it looks fine to me uh or if you edit it with like i wonder if nano catches it that'd be
[00:01:52] interesting i haven't tried that so twitch view yep no sign of anything you're not it's probably
[00:02:00] a way now to make it show but no right um and so so what are the options here so maybe open it in vi
[00:02:08] twitch view but it can be really confusing particularly to a beginner
[00:02:13] now my my vi is now fixed uh we're not showing you that before and i had to tweak i had to tweak
[00:02:19] my vim rc a little bit uh and i did want to point out one of the dangers of adding this in your vim
[00:02:24] rc so right now i have set list um and when i first opened the file it didn't show the the rs
[00:02:31] at all um i mean the backslash ms at all i mean the control ms it didn't show them at all it was
[00:02:36] like really hard to see so if that's happening for some reason you can't see anything uh i mean
[00:02:41] it was more akin to nvi um like this so this is this is you know the closest you're going to get
[00:02:49] to VI usually. It's called NVI, not NeoVim, NVI. And you can put that on here, you can see,
[00:02:56] but I want to show you what this would look like in the olden days when you would open it, right?
[00:03:01] You would, you would NVI, oh wait, I'm sorry, I showed you the wrong file, Twitch view. So this
[00:03:08] actually shows the control arms now. It wasn't showing it earlier. It was actually, I think we
[00:03:12] did something to the thing to make it so that it started showing it. But if you need to turn it on,
[00:03:19] the way to do that is to do set list that will show you all your line endings and any of the
[00:03:25] other potential you know strangeness and stuff like that um i can't i wish we had captured it
[00:03:31] it's not doing it anymore uh but yeah for a while there it was not showing us the control ms at all
[00:03:39] and now it's now it's doing it again so it's easy it's easy to go in and just delete them now right
[00:03:43] well how do you do that for the whole file there's a there used to be a program on this on the script
[00:03:47] on the system called uh dos to uh dos i don't think this is here anymore dos to unix uh we
[00:03:55] should just get rid of that and change your line endings but you can do it pretty easily just right
[00:03:58] from vi you can write a script for it or you can just do it in vi so if yeah you go to the top
[00:04:03] here um and you know you can you don't have to go to the top actually and we can do it another way
[00:04:10] but uh in fact let's try that way but mostly you just need to send the entire buffer to a an x
[00:04:16] script that's that stuff on the on the bottom so we could do uh colon i think it's i think it's
[00:04:22] percent i don't use this one very much i usually just do from there down so i'm used to that other
[00:04:26] method but use that and then you say i want to change i want to substitute okay you don't need
[00:04:31] to use slash by the way um i tend to use a comma because i'm usually replacing stuff with slashes
[00:04:36] but if you want to do that it's fine so slash then you do back slash m uh r for carriage return
[00:04:42] right and it'll give you your matches and then slash and then you have to do what you're gonna
[00:04:46] replace it with which is nothing um and there's only one per line so you don't have to put a g
[00:04:51] you need to put a g if it was more than one per line but you don't have to so that says replace
[00:04:55] all of the line endings uh all the backslash r's all the characters and you don't have to get much
[00:05:00] more precise in this case um and then just hit enter and it'll take them all out and you should
[00:05:07] be good to go at that point uh so yeah let's try twitch it's a cool little script that um
[00:05:14] some who wrote it i'm trying to trying to find out who wrote it i can't i declared my buffer
[00:05:21] um but it's a cool little script to pick the right um and use mpv to watch it i haven't tried
[00:05:26] it yet we're getting really excited uh nope so anyway that's inventory you can do another video
[00:05:33] on that so that's how you do it it's it's not too hard um it is annoying and you can get rid of
[00:05:38] that way um and and when in doubt you know get nvi to show the stuff sometimes vim we had a
[00:05:46] problem with them not showing the errors for a while um with list characters on which is it gives
[00:05:52] you when you have list characters on that's what gives you all the fancy um uh alternatives to
[00:05:59] what are otherwise you know uh it gives you the dots and the line returns and nice and pretty and
[00:06:05] stuff like that normally normally you can this is nice if you want to see if you got line you know
[00:06:09] spaces at the end of the lines like that like this one right so there's an extra space into
[00:06:12] that line i can get rid of that so but but because of this the we weren't sure why but the
[00:06:17] this uh line ending thing was um somehow gobbling up the m as well so i have a feeling that that the
[00:06:27] file was still in the other format in fact we probably download it again and see that in fact
[00:06:33] Let's do that while we're here.
[00:06:34] I want to try that anyway.
[00:06:35] I have a curl command still.
[00:06:36] So this is a curl command we went to go get the file.
[00:06:39] And we'll copy it down as ytstream.
[00:06:42] And the ELSA redirect is all it is.
[00:06:45] So then we can do ytstream.
[00:06:48] This issue, so the person who wrote the script says that it was not that way.
[00:06:58] They worked on Debian.
[00:06:59] So this is another reason I use Pastebin.
[00:07:02] I don't like Pastebin.
[00:07:03] use ix.io instead, and I've done a video on that, you can do watch the videos on ix.io,
[00:07:10] it's out there somewhere, I'm pretty sure, if it's not, you can just go learn it and love it,
[00:07:15] I have scripts that use it, if you want to go look at some examples, anyway, see, look at this,
[00:07:20] see this look, nothing, nothing, doesn't look like there's anything wrong, right,
[00:07:24] now watch when I try to run it, so yt stream, permission, well, it's because I'm stupid,
[00:07:33] not stupid just forgetful yt stream um there you go see that bad interpreter i'm glad i was able
[00:07:47] to capture that because that's that's a problem and uh so so then it takes has it gone mits
[00:07:53] mitsugui uh so what so now we have uh that same exact situation so watch watch watch watch this
[00:08:02] is this is the insidious thing i'm looking at this i can't see anything right i do set list
[00:08:08] still can't see anything there's no control m in there i mean there's no backslash r anywhere
[00:08:13] right and then what uh yeah dos unix used to be the way to do it they don't come in anymore
[00:08:20] but you can do it from vi so the problem here is it doesn't even show you the problem
[00:08:25] it's like what i mean if you're a beginner this is like really confusing because it's like i don't
[00:08:30] see any control m's in it what the what are you talking about so yeah look at first i blamed my
[00:08:35] vim rc so let's actually go change my vim rc um so i go to my vim rc here and i comment this out
[00:08:42] comment that out and those are the things that give you your pretty your nice pretty stuff right
[00:08:47] so set list still not there nothing can't even see anything now and that's probably because of
[00:08:54] my vim rc having something else in there somewhere um i have a feeling that the vim rc
[00:09:00] that those that part of them has a bug i can't prove it other than just say that even when i have
[00:09:05] set paste on i see nothing in fact now i see nothing before i used to at least see dashes
[00:09:11] now i don't see anything so so something is really amiss here right and now watch so i'm like okay
[00:09:17] fine give me vi like that by the way my vi is in alias for them if you don't believe me i'll just
[00:09:22] show you so you do vim here what's wrong thing uh then all right so vim right so but if i did
[00:09:29] NVI, which is, you know, bug for bug, exactly the same as the original VI, now I see the M's right
[00:09:36] away. Gotta hand it to VI, or V, as Zorchenheimer called it the other day. I love him. He's been
[00:09:45] forced to learn V recently. So VI is for the win in this particular case. Having NVI around
[00:09:55] save the day it shows me there's control m's there and vim did not and now what i found really
[00:10:01] fascinating is is um god you can't even delete them so i'm really curious how we how it all
[00:10:08] of a sudden started appearing so if you delete one of these watch i'm gonna delete this one right
[00:10:12] for some reason deleting one of them like kicks vim in the head and it kind of like do it look at
[00:10:18] that see look at that did you see that so if you delete one of them all of a sudden vim's like oh
[00:10:24] you have control m's in here you have backslash r's in here let me show them to you
[00:10:27] but it wasn't showing it until i removed that one in fact what happens if you put it back
[00:10:31] happens if you put it back i'm gonna put it back oh no i need to borrow you here for a second
[00:10:37] let's probably hear here i think it's the act of saving the files i think what causes i think
[00:10:41] i think from then on you got m's so there's something about the state of the file and i
[00:10:47] believe it's a header i think there's uh some bytes of the header you don't see that probably
[00:10:51] the um what is it called the the bomb i think it is the byte order mark i would bet you there's a
[00:10:58] bomb in there at the very beginning that still confuses it and so when you do any modification
[00:11:03] to the file uh it starts to see the control m's very very weird bug it's not really i don't even
[00:11:10] know if it's a bug it's just it's just there so how do you get rid of it we already did that so
[00:11:14] we'll do it again so we're going to send colon percent says send the whole file buffer to x with
[00:11:22] the s command which is going to replace all the backslash r's uh with nothing enter and now we
[00:11:29] have something we can run that's all go try that in case you get stuck hopefully people will find
