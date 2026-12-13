# Accused of Being a TMUX Heretic for Remapping Keys

Explains why the tmux prefix is remapped from Ctrl-B to Ctrl-A, mainly because of long-standing muscle memory from GNU Screen, and how both are used with nested tmux sessions. Weighs the case for keeping default key bindings against heavy customization, including mnemonic split keys, and compares a tmux and Vim setup to Emacs.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Why remap Ctrl-B to Ctrl-A
1:29 Using both prefixes with nested tmux
2:03 The case for keeping tmux defaults
2:52 Mnemonic key bindings for splitting panes
3:26 Treating tmux like Emacs
4:40 SSH, Emacs TRAMP mode, and portability

`#tmux #terminal #gnuscreen #vim #emacs #ssh`

## Category

Science & Technology

## Transcription

[00:00:00] All right, so I've been accused of being a heretic for remapping Ctrl-B to Ctrl-A in Tmux, and I just want to state why I did that real quick for my friends out there and for Mac.
[00:00:15] I did that only because I was raised on screen and any of you, yeah, and that's the reason,
[00:00:25] because I was raised on screen, yep, and the reason for that is because when I get onto a,
[00:00:34] my fingers know the screen escapes, okay, and control B to me is a little annoying because
[00:00:40] it's a little farther away to hit and everything uh it also uh it so that is one of the things that
[00:00:47] i am okay with uh i i i use tmux as a replacement for screen it was actually i was actually uh i
[00:00:53] actually searched and found many many other people do the same thing almost all of them are you know
[00:00:58] were techs in the 80s and 90s and so they use screen their whole life it's also the reason that
[00:01:03] when i like look at something i use more instead of less you know sue me because i was raised to
[00:01:13] use more so i'm just going to own it uh i want my tmux to act like screen uh i use screen for
[00:01:23] and if i use uh if i can use the default so can you uh i i don't like do you know what i don't
[00:01:29] like control B. Don't like it. I actually, here's another secret. I actually saved control B. I use
[00:01:35] control B for my parent. Yeah. So what? Uh, I use control B for my, for my parent and I use control
[00:01:44] A for the, the internal T-Mux. I have two Mux, T-Mux is right. That's how I'm doing what I'm doing
[00:01:48] right here is I actually have a T-Mux that's inside of another T-Mux. Uh, I know you can do
[00:01:53] that. You can cross those streams just fine. And that's why I do that. In fact, actually,
[00:01:58] that is a reason you might want to keep the default. So I'm not going to tell you I have
[00:02:03] a strong opinion about this. This is more of a personal preference. If you want to... So there's
[00:02:09] arguments both ways, by the way. So for example, the argument goes that you want to use Tmux on
[00:02:15] your home system. And when you log into a remote system, that's, I don't know, running a Minecraft
[00:02:20] server or something you want to use screen on that system because tmux isn't installed on that
[00:02:24] remote system right but screen probably is and you just want to use screen for all the normal reasons
[00:02:29] just so that you can have it you know up and you know connectable and it doesn't go down when you
[00:02:36] disconnect and all that all those reasons that you would want to use the terminal multiplexer
[00:02:39] and if you keep the default mappings for tmux your fingers will know what to do on your own
[00:02:49] system and then when you get on the remote system you can use screen for over there and they won't
[00:02:52] uh the every other tmux change that i've made i'm going to confess is out of is out of mnemonic
[00:02:58] ease so again i'm teaching 10 year olds how to use tmux sometimes and so i've changed that i think
[00:03:04] that's stupid that they put the percent sign for splits and stuff i i use the bar and the backslash
[00:03:09] for splitting and i use the dash and the underline for splitting this way and um i i'm going to tell
[00:03:17] straight up it goes against every argument i've ever made for using the defaults so that they'll
[00:03:22] be the same when your fingers will just know the right thing to do when you get on another system
[00:03:26] however when it comes to tmux i'm going to invoke the emacs privilege which is i use tmux every day
[00:03:33] all day on the same system to me tmux is my emacs if that makes sense okay so to me tmux is my emacs
[00:03:42] It is my IDE. And as you can see, you see me using it all the time. I'm switching between panes and everything. And so every argument anybody ever makes for setting up their own mnemonic, you know, hotkeys and all the stuff that they love to do with Emacs or VI even or Vim, all of the argument for being able to do that on your own system and be hyperproductive on your Dwarak key bar like Primegian, you know, that kind of stuff kind of dismisses the entire idea that I want to be reliable everywhere and says,
[00:04:12] i just want to be really efficient on this computer right now and that's how i am with tmux i tmux is
[00:04:18] my emacs let's put it that way tmux is my emacs that means i feel i feel justified to do some
[00:04:24] really crazy customizations to the thing and i have god knows i have you're looking at them
[00:04:28] i mean the stuff at the top and the corner the paint sizes uh all the remappings and everything
[00:04:35] i'm actually running a tmux inside of tmux uh i have like i have my macro setup that will send
[00:04:40] keystrokes to a specific pane you know all kinds of stuff that none of it would ever work on a
[00:04:45] remote system however if i connect to that remote system from here uh it all still works and i'm
[00:04:53] not familiar with a way to do that in emacs uh can you you guys know if you can run an ssh
[00:04:57] connection through emacs um to sure i don't mind window can reconfiguration but never remap keys
[00:05:04] uh oh i yeah i i hear you mac but on that one i'm just gonna i'm just gonna just gonna be a bad
[00:05:15] person and say i i'm i want my keys because i am so used to using screen i know you caught me
[00:05:23] you totally caught me but i've been public about it before you can ssh from emex is called tramp
[00:05:28] mode uh it is okay i had a feeling it was something like that i mean you know it's an operating system
[00:05:33] So why not? I'm actually using the client. So, yeah. Yeah. So, I mean, to me, my idea of like my replacement for Emacs is to use Tmux, make a new pane, SSH over, you know, cut and paste. You can cut and paste between. I mean, it's it's not too far of an exaggeration to say that, you know, Tmux plus a really configured, well configured Vim is effectively the same thing as Emacs in many ways, because it's, you know, it's got highly customized things.
[00:06:00] i'm using filters that are my own shell scripts that only exist on my computer the difference is
[00:06:05] that i can port all of that stuff to any other system anytime i want um and i don't get the
[00:06:09] sense that that's as easy to do with emacs but i can be wrong i don't use it um the exception
[00:06:15] proves the rule uh that's probably true yeah um i don't know i mean right now mac i have to use
[00:06:22] both ctrl b and ctrl a so i'm going to stick with that uh uh to custom writing list code to
[00:06:31] customize your emacs yeah lots of people love that i i know a lot of people uh that i highly
[00:06:38] respect that are in that camp that is not me but i know a lot of people who love that
[00:06:43] so let me just put a thumbtack in this one uh ctrl a i'm going to put a minus
