# ⚡ Reload .bashrc and PATH with exec bash -l, and start tmux in the right directory

Shows how to get a new shell and tmux session to pick up recent .bashrc and PATH changes, using exec bash -l to reload a login shell. Explains that this reload is additive and that custom PATH functions only add directories that exist. Demonstrates changing to the working directory before starting tmux so new windows and panes open there.

Here's how to get your shell working with new configurations in your .bashrc file and get tmux to start a new window or pane in the right place.

Chapters:
0:00 Start tmux from the right place
0:39 PATH functions that skip missing directories
1:37 Reloading the shell with exec bash -l
2:42 Why exec bash -l is additive
3:11 Checking Go and the updated PATH
3:48 Opening tmux in your working directory

`#tmux #bash #linux #terminal #bashrc #golang #commandline #tips #education`

## Category

Science & Technology

## Transcription

[00:00:00] about how to deal with Tmux and how to reload your profile, okay?
[00:00:04] So very recently, I logged into Anton, and I had a—Tmux was in the wrong place, okay?
[00:00:13] So the tip here is get into where you want to be
[00:00:18] and make sure you have the latest environment variable settings
[00:00:20] in case you've changed your batch or C or something like that,
[00:00:23] and then start Tmux.
[00:00:24] So it's actually a good idea to log all the way out of Tmux
[00:00:28] and then go into, uh, where you're going to be doing your work and then start up team books from
[00:00:33] there because every new thing that starts up at that location will have that. Okay. So like right
[00:00:39] now, let me give you an example of what I'm talking about this. I recently installed go and
[00:00:42] I forgot that. I mean, go is, um, so I have a pretty, pretty fricking cool, uh, function here
[00:00:51] in my bash rc so in my bash rc i have in my path i have path append and i have path prepend and this
[00:01:01] this is pretty cool because this will look at all the places that i want to keep most of my commands
[00:01:07] and and it will i'll do a whole video about this separately but what it does is it says
[00:01:11] hey do i have a binary there if i don't have a binary there i'm not going to add it right and so
[00:01:18] what that means is that when i type path right now i'm just giving you the reason i have to do this
[00:01:23] so right now my path does not include home rwx rob slash dot local slash bin because i recently
[00:01:30] did an install into that location and it didn't exist when the shell was created now we're so the
[00:01:37] week number one we need to start up a new shell that has the new setting right that that runs
[00:01:43] bash rc again and you might think that you're going to run dot bash rc and just run it that's
[00:01:47] wrong um the only way to do this properly short of taking down your terminal and restarting your
[00:01:53] terminal and reconnecting and everything which is i've seen people do is just an immense waste of
[00:01:57] time is exec bash dash l okay so the first thing we need to do to get our new tmux shell to know
[00:02:05] about go i mean i can run tmux right now and it's still not going to know where go is uh go version
[00:02:10] it's be like i have no idea wait what wait which go oh never mind it found it because obviously it
[00:02:17] existed and then it reran it and the new one, right? Actually, when I ran tmux, it actually
[00:02:22] ran bash rc. That's interesting. Okay. I didn't know that. I thought I was going to have to do
[00:02:25] both steps. Let's do the steps individually anyway. So now I'm out of tmux. But before we
[00:02:33] do the exec bash, actually, let's just go ahead and do it. Exec bash dash l. Don't forget the dash
[00:02:37] l. That makes it a login shell. And that will basically override all of your stuff. When you
[00:02:42] do an exec bash dash l it's additive it's super important you know that it's additive that means
[00:02:47] if there unless you have explicitly written something in your bash rc that's going to zero
[00:02:52] something out and build up a new one which is what my path does my path append does then you are going
[00:02:58] to end up with new things that means if you've added new environment variables those new ones
[00:03:03] will be there but so will any of the old ones you may have deleted from your bash rc which is a
[00:03:08] separate separate video so the main point of this is okay so now now we know we got it sees where go
[00:03:14] is and that's because if you do you know go env it'll show the it'll show that it's going to use
[00:03:21] that local go uh for its location also um uh echo uh go path that should be set uh i don't know
[00:03:30] oh wait what am i doing does it go bend yeah go bend okay so and if you type path this is the
[00:03:37] thing I was trying to show you is when my bash rc ran it detected that that directory existed and
[00:03:42] added to my path and that way you don't have any extraneous things in your path that's a separate
[00:03:48] video all right so now we need to get to where we're doing the work we're going to go into the
[00:03:51] lab directory which has a video we're going to go into go and we're going to go into the util
[00:03:56] package which is where I'm just randomly making new things and so this is the place where I'm
[00:04:02] going to be working so this is my current working directory this is so the point of this moment is
[00:04:07] go to where you need to be and then start tmux so when you go here and you start tmux now
[00:04:13] um now you see the pwd is in the right place and when i create a new one so in my case it's control
[00:04:20] a c that makes a new shell and a new tmux pane uh sorry window i mean same for panes by the way
[00:04:27] so you know they're all in the same spot so that's the takeaway that's all um make sure that
[00:04:33] You get there, and that's how you can manage your teamwork session.
