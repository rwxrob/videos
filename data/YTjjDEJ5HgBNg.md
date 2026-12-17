# How to auto-close the Vim location list (loclist) errors when closing a buffer (vim-go)

Rob shows how to stop the Vim location list of errors, such as the one vim-go displays for Go files, from lingering when you try to close a file. The fix, which zlov137 came across while looking for ALE documentation, is a short piece of Vim script that uses an event to close the location list along with its buffer.

Finally! Thanks to zlov137 (Twitch) for finding the fix for the dreaded loclist of errors that just won't die and close when trying to exit a file with lingering errors (such as with vim-go while editing a file that has dangling problems that you know are ok).

https://github.com/rwxrob/dot/blob/main/vim/.vimrc#L279-L283

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 The lingering Go error list problem
1:00 One file per tmux window workflow
1:38 How the fix was found through ALE
3:00 Vim script that auto-closes the loclist
3:22 Demo of the fix and credits

`#vim #vimgo #golang #ale #vimscript #tmux`

## Category

Science & Technology

## Transcription

[00:00:00] Hello there YouTube. I was taught something today that I want to teach you. How to avoid
[00:00:08] the ultra annoying leftover lines when you have an error in Go and you just want to leave
[00:00:15] the file. You just want to close the file and you don't want to get rid of those lines.
[00:00:18] If you're a fan of Imgo, and I am, then you know that if you make a change to a file,
[00:00:26] that's that little skill and crossbones is coming from ale i'll talk about that in another video
[00:00:30] but if you know that if i save this i get these lines down there and that's supposed to help you
[00:00:36] it's called a low the lock list l-o-c-l-i-s-t and i just accepted that that was a thing for a long
[00:00:44] time and you go ahead and you save it uh if i try to save it you know it was easy or whatever
[00:00:51] is the list is still there and you're like oh my god i just want to exit the file i know it
[00:00:55] has an error. I'm coming back to it. And if you're like me and you like to close the file out and
[00:01:00] then open another one, some people use Vim, open lots of multiple files and it becomes really hard
[00:01:05] to maintain and manage. And I prefer to have one file per Tmux window. That's just my style. It's
[00:01:10] always been my style. Because you don't always, I mean, it's really easy to get confused when you're
[00:01:16] doing all that in Vim. But if I'm just doing separate windows in Tmux and I'm cutting and
[00:01:20] pasting from Tmux with buffers when I'm not, you know, dumping out to a file with, you know,
[00:01:24] colon W or something, then I get this problem. So, in order to exit out from here, you just exit
[00:01:31] again and it works, right? But that is so freaking annoying. So, actually, I made a video and I'm
[00:01:38] going to give full credit where credit is due. So, zlov137, who has said some very nice things
[00:01:45] to me since discovering rbxrob tv and about what we're doing here in the community and everything
[00:01:52] and they learned about vim and they were like so annoyed that they were annoyed enough to
[00:01:57] chase this rabbit hole all the way down and find the solution and it turns out that we
[00:02:04] indirectly found the solution because of ale and ale we haven't done any videos on ale we'll do it
[00:02:11] i'll go back and forth on whether i want to use it or not but lately i really like it it puts a
[00:02:15] little thing in your buffer uh your margin to the left when you got problems it shows you real-time
[00:02:21] errors and all that kind of thing so in the process of finding the the documentation for this
[00:02:27] um they came across this this reference to just sort of you know it was it was in reference to
[00:02:38] how to get, you know, ale to shut up and just close the buffer or close the lock list window
[00:02:43] along with the buffer. Um, and I apologize if somebody is out there who's known about this
[00:02:48] all this time, I've been using, I've been coding Vim since 2016 and I did not know this. So that's
[00:02:54] why I'm making a video about it because at least one of you out there is going to be like, Oh my
[00:02:57] God, cause you're not going to want to do that. Anyway, to undocumented this comment and this
[00:03:03] vim script basically it's just it's an it ties an event that automatically closes all the the you
[00:03:10] know the stuff the lock list if there's a buffer so in the case where you're closing out your your
[00:03:15] file you're actually closing a buffer who cares those lines go away so so this is what it is so
[00:03:22] here i have my same error right if i try to save you see i got those lines right now again if i
[00:03:28] try to say look I'd go I look I Vim I just want I just want out I know this is a problem a lot of
[00:03:34] times you might not think this is as common as you think but you may have written a little bit
[00:03:38] of stub code there and so the normal fix for this would be okay let's just comment it out and and do
[00:03:44] our things but like oh shit now I have other problems right so sometimes you actually just
[00:03:49] want it to just trust you and like I'm going to come back to it so you close it out now and it
[00:03:55] goes away. The log list goes
[00:03:57] away. I refuse
[00:03:59] to accept that it wasn't changeable
[00:04:01] says somebody. He says Zilov.
[00:04:02] Well, thank God you did
[00:04:05] because the entire world
[00:04:07] will benefit from your persistence now.
[00:04:09] Hopefully, everybody will find
[00:04:11] this video. They won't. I'm a tiny streamer.
[00:04:13] But those who do find it
[00:04:15] will now no longer be
[00:04:17] tormented by those
[00:04:19] hideous errors at the bottom
[00:04:21] anymore.
[00:04:22] You're welcome. Thank you, Zilov.
[00:04:25] For your help.
