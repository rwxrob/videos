# 📞 Why not use CONTROL-C instead of ESC in Vi/Vim?

Explains why using Control-C in place of Escape in vi and Vim is a bad idea: it is meant to send an interrupt and does not work in all versions of vi and Vim. Covers Control-[ and remapping Caps Lock as alternatives, and discusses how custom mappings such as jk and the Control-key habits taught by nano can cause trouble.

Using control-c instead of escape key (or equivalent,
control-left-bracket) in Vi/Vim/NeoVim is a horrible idea.

• Control-C sends an interrupt signal to the system

You should come to expect control-c to stop and interrupt things, not
switch editing modes. An interrupt means different things depending on
the context and application being used.

• Control-C also does not work in certain versions of vi

If you are on AIX, Alpine, Solaris, BusyBox, BSD, and other UNIX
variants you may not even have control-c support in your vi at all.
Building it into your muscle memory makes you absolutely useless on
these systems.

• Use ESC, CONTROL-[, or CAPSLOCK instead

The escape key is hard to get to, but there are other options.
CONTROL-LEFT-BRACKET produces the exact same value as does ESC. But that
requires a US keyboard (for which some internationals have actually
purchased US keyboards). You can also remap CAPSLOCK (the original
position of the ESC key) which uses the same finger, just keeps you from
reaching up further. Hardware remap is always better so you can take
your keyboard with you.

• Don’t burn bad habits into muscle memory

Remapping jk or something to escape is not something you should do if
you want to be fast on *any* UNIX system. That only works with Vim.

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Why Control-C is a bad idea
1:45 Using Control-[ instead of Escape
2:26 Remapping Caps Lock to Escape
3:16 JK mappings, Neovim, and vi portability
4:30 Interrupt risks, nano habits, and frozen terminals
6:10 Final recommendations

`#vim #vi #linux #terminal #neovim #commandline`

## Category

Education

## Transcription

[00:00:00] Ready to go. A couple questions here I want to answer really quick. So a question came up about
[00:00:03] using Control-C. I've talked about this a lot before. It's actually one of the original sources
[00:00:08] of drama between the Prime Engine and I. The Prime Engine is a huge fan of using Control-C
[00:00:16] when doing VI to edit things. And I find that to be a disastrously bad idea. Here's why.
[00:00:23] Uh, you see that I just typed, uh, control C. Yeah. Uh, okay. So the, look at that. It's
[00:00:31] been mapped all over to different things. It's, it's, it's, it's just a really, really
[00:00:37] bad idea. Okay. Depending on the terminal you're using and stuff like that. And so my
[00:00:43] short answer is, um, uh, control C is used for escape sequences. In fact, it is specifically
[00:00:52] is to send an interrupt. And if you don't know what I'm talking about, you kill that shell and
[00:00:56] you'll see that to send a sig int to a program, uh, you do control C. Um, now the person that
[00:01:05] say, so, I mean, really, this is like, well, what's the alternative to escape? Now, nobody
[00:01:09] goes up there and hits escape. And if you're doing that, you, you haven't been around long
[00:01:13] enough and you need to like look at an alternative, but it's not control C. Okay. So just please
[00:01:18] promise me you at least consider not using control c uh control c will send an interrupt it'll cause
[00:01:24] all kinds of problems it doesn't work on all versions of vi and vim uh it's just it's a
[00:01:29] completely bad idea uh if you want to be good with vi every place that vi exists which i assume you
[00:01:35] do uh if not fine use whatever uh a lot of people didn't know it was a thing thank god uh somebody
[00:01:42] discovered this on accident so what are the alternatives using escape because escape is
[00:01:46] like going to give you carpal tunnel on your pinky or something. So the most obvious alternative is
[00:01:52] control left bracket. Control left bracket, which takes two pinkies. They don't have to stretch as
[00:01:58] far. Control left bracket gives you everything you need. And there's actually, I learned on the
[00:02:04] stream, there's actually Europeans who have a keyboard that makes it very hard to control
[00:02:08] a bracket. And they'll actually use Americanized keyboards for control left bracket. And that
[00:02:13] is that literally sends the exact equivalent of pressing the escape key, which unnecessarily has
[00:02:20] been banished up into the far left. And on a Mac for years, it wasn't even, or at least a year,
[00:02:24] it wasn't even on the keyboard anymore. And that's really sad considering that the escape key,
[00:02:30] and this is another option, used to be where the caps lock key is. So unless you're a lawyer,
[00:02:37] an accountant, or an angry Trump supporter on Twitter, you don't need caps lock.
[00:02:43] you just don't need it so remap caps lock preferably in your hardware there are keyboards
[00:02:50] now that you can get that will let you do a little thing you have software firmware everything so
[00:02:54] modern keyboards are really cool and they will let you remap uh your caps lock in any place that you
[00:03:01] use that keyboard uh to be escaped that is the same thing your pinky would normally do so if
[00:03:05] you're already used to escape your pinky just doesn't have to travel as far it's already right
[00:03:09] there on it and then you know you got that great option and that can you can build it into your
[00:03:12] muscle memory. Just make sure you have that keyboard with you everywhere, which is more of
[00:03:16] an option these days. There was a time when I wouldn't recommend doing anything, any kind of
[00:03:19] remapping. People remap, for example, JK really quickly on Vim, which only works in Vim and
[00:03:24] creates horrible muscle memory that doesn't work anywhere else, but your very customized version of
[00:03:28] Vim. And that defeats the whole purpose of Vim, at least the purpose to me, which is to be good
[00:03:33] anywhere that there's VI. And it's also, you know, I mean, my main argument against NeoVim,
[00:03:39] I'm not against the, if you want to use even fine, just make sure that you can still use
[00:03:43] what you burn into your fingers, muscle memory, when you get on a system that doesn't have Neo
[00:03:48] of M like VI, that is my main contention. People say, I'm a Neo of M hater. I'm really not.
[00:03:52] I'm just the people that use Neo of M haven't considered all the needs of the people who have,
[00:03:58] you know, more than one computer who have to be on all the time. And in the containerized world
[00:04:01] today, you know, you're constantly going to be doing that. You're going to, they're going to
[00:04:04] install NeoVim on your, you know, Octeta container in Kubernetes, like what we did yesterday,
[00:04:10] you're going to do sudo apt install Vim, right? Or Vim, whatever. Uh, you know, so it's good to
[00:04:15] get, I think you should progressively get good in the first letter you should learn is Vim. Even if
[00:04:18] you decide to use Emacs or NeoVim or all of those other things later, those are the ways to go to
[00:04:24] do all that thing. So, so that is the answer to that question. Don't use control C. Uh, you don't
[00:04:30] have to give people shit for it. If they use it, I've stopped doing that. I used to go, oh my God,
[00:04:34] that's so unprofessional. And I still consider it very unprofessional. Uh, when I, at one point,
[00:04:40] I think I even said, God, I would, you can get fired for using control C. I mean, you can get
[00:04:44] fired for using control C because, oh no, I use control C for everything. And I automatically
[00:04:49] interrupted a core process while I was in the middle of it because I use control C instead of
[00:04:52] escape. Bad idea, right? Also not, uh, also the same reason to not use nano. Nano teaches you very
[00:04:59] bad habits. It teaches you to use control for everything, control this, control that, control
[00:05:03] that to get out to save to do everything and and so you get out there i've seen i've seen beginners
[00:05:08] do this i've seen beginners go out and try to edit something and they're like they get stuck
[00:05:13] they get stuck in an infinite loop or something like that and then they end up totally freezing
[00:05:17] their terminal and everything because they they experiment around and they do control s or control
[00:05:21] q which we you know know is a horrible thing i'll let you go figure out what that does on your own
[00:05:25] that's usually when people get stuck in vi that's usually because they did control s and they've
[00:05:30] totally frozen their terminal and they they've suspended the terminal they have no idea how to
[00:05:34] get out of it they can't even type anymore and so they turn their computer off that that's where
[00:05:37] that joke comes from because and by the way that is made worse by nano because nano gets you the
[00:05:42] habit of doing that uh yeah control control s is it's not it is is control s is suspend actually
[00:05:48] pretty sure right watch me do it now yeah no control uh i can't remember is it z it might be
[00:05:57] z it's c yeah and then it's control q to get it back it's z it's control z control s is your
[00:06:04] interrupt yeah i would never remap that that's a horrible idea i can't overstress how bad that
[00:06:10] idea is if you want to do it that's fine you're a free agent you can do whatever you want the best
[00:06:14] thing to do is to remap caps lock in my opinion or to use control up bracket which takes no
[00:06:19] modification whatsoever uh but if you're you know a european who has to do crazy gymnastics to even
[00:06:25] hit control F bracket, which, you know, is a thing, then you might want to just do the whole
[00:06:30] thing or, you know, find what works for you and your specific case. Maybe you don't care.
[00:06:34] You're just on the same computer all the time, in which case you might want to think about Emacs
[00:06:38] or something like that. But, you know, you know, make your own decision, but, but just do not use
[00:06:42] control C because it's dangerous. I mean, it's, it's downright dangerous to use it. So that's my
[00:06:49] piece there. I'm going to get, I'm going to get crap for this in the comments, but leave your
[00:06:52] comment yeah trash comment below uh that's fine
