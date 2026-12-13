# Join Twitch Chat Over IRC with WeeChat: OAuth Setup, Channels, and tmux Shell Scripting

Shows how to join Twitch chat from an IRC client such as WeeChat, including getting an OAuth token, connecting to the server, joining channels and keeping the token private. Also covers using tmux and small shell scripts to send messages and command output to chat, and mentions watching streams outside the browser to bypass ads.

Joining Twitch through IRC has many advantages including the ability to skip all ads if you combine it with another method of watching the stream that does not include the web browser.  

Besides that, you can also join several of your favorite streamer chats without leaving your IRC client and pause and play back the chat at your leisure. You can even save off the chat for later so you can read it then or search it combined with other stuff.  

But perhaps the most compelling reason is all the shell integration you can do from a simple IRC client (like weechat) without writing a single line of Twitch bot code.   -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Plans for YouTube, Twitch and IRC
2:27 OAuth token and Twitch IRC server setup
4:00 Auto-join channels and protect your token
5:21 Joining other streamers' chats in WeeChat
8:13 Sending shell output to chat with tmux
11:01 Ad-free viewing and reasons to learn IRC
12:43 Why tmux works for terminal automation

`#twitch #irc #weechat #tmux #linux #terminal #shellscripting`

## Category

Science & Technology

## Transcription

[00:00:00] Alright, so we're back on Twitch IRC. We're dropping the YouTube stuff. We're not going
[00:00:08] to be doing that anymore. We're going back to uploading videos to YouTube in small segments,
[00:00:11] and that means marking off stuff. You'll see a lot more relevant videos go up to YouTube.
[00:00:17] They won't see any live streaming at YouTube at all, not even old VODs. It'll just be processed
[00:00:22] material. In every way, I'm returning back to February 2020 right now, except for one.
[00:00:29] I'm going to be pushing notifications to Twitter that are going to bring you into the chat
[00:00:34] and the live stream chat at that moment, assuming that you'd want to participate in the community.
[00:00:38] Right now, I would have just sent one, but I don't have that setting work yet.
[00:00:42] Those of you who have been around know that you can join Twitch through IRC.
[00:00:56] A lot of streamers have been doing this for a while.
[00:00:59] uh, I want to, I want to say that I encouraged them to do it at one point. I, when I first
[00:01:05] started, I was, I was the only streamer that I saw anyway, doing Twitch, uh, through IRC.
[00:01:10] And then I've, I've started to see it a lot. Uh, I want to say I maybe helped start that trend,
[00:01:16] but I don't know. Can't, I don't know that it doesn't matter. But, um, so, but let me show you
[00:01:21] what we're talking about. So you guys can set it up. Uh, this video will not go over 25 minutes,
[00:01:25] I swear. So, what I'm looking for right now is my page up function. It's coding sessions. There
[00:01:38] you go. It's popcorn. All right. So, as you can see down here in WeChat, I can change between
[00:01:43] servers. Here's my RWX server, which will eventually be forwarded. This is going to forward
[00:01:46] to the Twitch server with instructions about how to join the Twitch server. I plan to maintain that,
[00:01:51] So you can just join Freenode, you know, bang, rvx, and you'll know what to do.
[00:01:54] I really love the fact that we have a Freenode server,
[00:01:57] particularly that we have it as a backup because it's real.
[00:02:00] But I also like this.
[00:02:03] So I like that we can do this.
[00:02:07] And as you can see, the names come in right, and they're not bridged,
[00:02:10] and they're not all ugly like you've seen in previous videos.
[00:02:12] So that by itself is all worth it.
[00:02:14] I've all but decided to drop the Discord bridge and the IRC bridge,
[00:02:21] Just because it just looks so fucking ugly to have all that stuff in the chat.
[00:02:24] It just drives me crazy.
[00:02:25] So just use Twitch.
[00:02:27] And if you don't know how to use the Twitch auth authentication, I can try to do it right now.
[00:02:32] In fact, I'm going to go do one.
[00:02:33] So what you do, just do a search on the internet for Twitch OAuth IRC.
[00:02:45] And there is a community-driven, community-built password generator here.
[00:02:51] you can go to twitch.com TMI and that will give you an OAuth. I'm not going to do one here because
[00:02:57] I don't know it might be cached, one of the ones I already have, and I don't want to dox it on
[00:03:02] the stream. But if you go to there, so that's twitchapps.com slash TMI, this will actually
[00:03:13] give you a password and then the rest is actually really easy. I mean, really easy. All you have to
[00:03:19] too if you if you know how to use an irc if you already use an irc client already um you just have
[00:03:25] to add you join the server and the server that you join i mean you can look at stuff on the internet
[00:03:30] but the server that you join is this it's um irc.chat.twitch.tv most people miss that part
[00:03:40] uh so that's the server that you join uh default port 6667 you don't need to do anything with that
[00:03:46] And then you just, when you join it, you go into the, whatever your client, however it does it, and you add the password.
[00:03:54] And the password should be the OAuth colon thing that you got from that website.
[00:03:59] That's it.
[00:04:00] And then other than that, you just join your favorite channels.
[00:04:03] So you can auto-join.
[00:04:05] If you auto-join, be very careful.
[00:04:07] I keep forgetting.
[00:04:08] You have to auto-join with a hashtag in front.
[00:04:11] If you auto-join without that, it will work.
[00:04:15] And you'll be sending yourself messages.
[00:04:19] True story.
[00:04:22] You'll be sending yourself messages and they'll show up in Twitch and everything.
[00:04:25] But they're only to you.
[00:04:27] So you created a chat room with yourself.
[00:04:30] So just make sure to put the hashtag in there and you'll get exactly what you need to do that.
[00:04:36] So if you want to join us, for example.
[00:04:37] Oh, hey, there's your OAuth.
[00:04:40] Please don't hack me.
[00:04:42] Oh, my God.
[00:04:44] that's exactly what they look like even though exe there is just having fun with us but be careful
[00:04:48] because it is not encrypted and it will be shown on the screen if you if you're particularly if you
[00:04:53] use wechat so if you're looking through your settings in wechat um if you're seriously if
[00:04:58] you're like looking through your settings on wechat um on a stream you will give up that and that
[00:05:04] will give up twitch twitter x twitch access including whatever access you have i mean you
[00:05:09] can you can ban people you can do all that stuff you can give bits everything through the chat
[00:05:13] interface. So that's the main part of this video, but the rest you can do, I just want to show you
[00:05:21] some of the other things you can do with IRC. So one of the things you can do is you can join
[00:05:30] other channels. So right now, let me see who else is on here. So the Primegian is on, Nick wants,
[00:05:37] Oh, there's Nick is on. So, Stregor's on. We have a bunch of other Twitch people on.
[00:05:42] You can log into Twitch chat if you want. This is only if you want to use IRC.
[00:05:49] So, if you want to use an IRC client like WeChat or something like that, but watch this.
[00:05:53] I can do slash join, and I can actually join hashtag Stregor, and now I'm in Stregor's chat.
[00:06:05] and the problem is is that if i say hi or something straggle will talk to me and i'm
[00:06:09] not in his chat so it doesn't look like there's a lot of a lot of stuff going on over there right
[00:06:14] now let's see who else we can join let's join um how about the prime agent it's always crazy over
[00:06:20] there hashtag the prime agent the prime agent i still don't understand that name i really don't
[00:06:33] when prime recommends jslull um so this i mean so you can actively participate if you have a
[00:06:40] chat client like this you can go back through um after joining on channels but don't see anything
[00:06:46] yeah yeah remember to put the hashtag if you forget the hashtag it won't work
[00:06:49] so there you go there's jim uh you have been flagged
[00:06:53] balls on this guy okay uh and before prime is banned sounds like something lenovo would say
[00:07:02] so obviously it's working it's all in real time it's actually much faster than the than even the
[00:07:08] chat through the interface on the web page it's actually faster than that because all that
[00:07:12] technology is built on top of irc uh looks like primogen is going to get himself banned
[00:07:17] so let's switch join um let's join nikwan data science there's another good one
[00:07:24] And by the way, you can set all these up to auto-join.
[00:07:26] Oh, it's data psi.
[00:07:38] Nick1 underscore data sci.
[00:07:44] There he is.
[00:07:46] And you can actually see which buffers.
[00:07:53] It shows you your numbers.
[00:07:56] Yep, prime agent.
[00:08:00] Parsing that as prime agent.
[00:08:01] I don't know how to say it.
[00:08:02] I still don't know.
[00:08:03] Missing comma at strager.
[00:08:06] So you can see you can go right through.
[00:08:08] It tells you which ones you're on.
[00:08:10] It's actually kind of fun.
[00:08:13] I mean, the other thing that's really great about this
[00:08:15] is because you have an interface like this,
[00:08:17] I can send stuff directly to my chat from up here.
[00:08:22] So that's how I'm doing all my fancy things, right?
[00:08:24] So I can do this.
[00:08:25] I could say, oh, I don't know.
[00:08:27] I can echo the date to the chat, and it will go into the chat.
[00:08:32] You see that?
[00:08:32] So if you use a chat client like WeChat, you can do all kinds of integrations that just
[00:08:39] allow you to use basic Unix philosophy and just make a bunch of shell scripts that just
[00:08:44] little shell scripts and little aliases, whatever you want.
[00:08:46] And it'll just send it right to the room.
[00:08:49] I think what's really cool about that is even if you're watching them over here, you can participate over here.
[00:08:54] Also, you can set VI.
[00:08:56] You can edit longer things.
[00:08:58] Another thing I really like to do, I can do this.
[00:09:00] From anywhere here, I can say, now I can just chat up here, and it will automatically redirect it into my chat stream.
[00:09:09] I don't have any WeChat scripts at all.
[00:09:12] I have no WeChat scripts.
[00:09:14] All of the stuff I do to interact with WeChat is in my scripts directory.
[00:09:19] So, yeah, so here's here's S. I make use I make use of Tmux. Check this out.
[00:09:25] This is why you should use Tmux, by the way. So this says send the following keystrokes to the Twitch Tmux screen.
[00:09:32] So there it is right here. Uh-huh. So here you go. If you want one, there it is.
[00:09:38] Oh, whoops. How about this? Give we we is we we is the actual code and S is just is just a link to it.
[00:09:47] uh your login method if you're logging your login method is regular password so it's i mean it's
[00:09:54] not like a fancy thing you just gotta be careful because that password does get stored in flat text
[00:09:59] that oauth token um you know if if accidentally you give it out to somebody on accident that was
[00:10:06] redundant you can you know you can always go get yourself another one if you dox it on accident
[00:10:11] which i have done uh yeah oh yeah you can totally send keystrokes to tmux it's one of the many
[00:10:17] I need to do a video just on TeamLux. TeamLux is the maximum customizability. You can split things,
[00:10:23] you can have them log into things on purpose, and do all those things. So yeah, Twitch IRC
[00:10:32] is a thing. Twitch IRC for the win. All that's really fun stuff. I'm going to close this video
[00:10:39] up. That's about as long as it needs to be. But if you have any questions about how to do this,
[00:10:43] let me know. This is going to be the only thing I'm going to be supporting going forward. I'm not
[00:10:47] going to be doing any kind of chat logging at the moment. So I'm retiring chat.rbx.gg and I mean
[00:10:57] that's where we had our bot integration and our ZNC files and all that stuff. And we're just going
[00:11:01] to use plain old Twitch chat and call it a day. Another thing too that Twitch chat gives you is
[00:11:06] the ability to use chat and also combine it with some method of watching the video that gets past
[00:11:12] all of the advertising. I should probably do a video on that, but if you would rather not watch
[00:11:18] all the videos, one of the things you can rather easily do is you can stream Twitch directly to
[00:11:27] a stream browser, stream reader, and you can participate in the chat through IRC and you
[00:11:34] bypass completely any advertising or any other web graphic interface entirely. We've had several
[00:11:40] people do this. We've had people do this to add their own transcoding because you get the stream
[00:11:46] at maximum. You don't get the stream at some minimized transcoding level that happens through
[00:11:50] the web browser. So there are ways around that. You just have to know how to do that. I haven't
[00:11:55] done any videos on it. The guy that told us how to do that like last year, it hasn't been around
[00:12:00] for a while. So it would be really nice if somebody knew how to do that, could write up a video on it
[00:12:04] or show us how. So those are all the many reasons you might want to use Twitch IRC, despite the
[00:12:09] fact that you should really learn IRC anyway. There's a lot of really amazing things still
[00:12:13] happening in IRC chat rooms that, generally speaking, are orders of magnitude more valuable
[00:12:20] than anything on Discord, because they're usually coming from people with very, very high levels of
[00:12:26] skill, not just old people. So you probably want to learn that, and Twitch is a good way to cut
[00:12:31] your teeth on it, because you can start out with something like HexChat, move up to WeChat,
[00:12:35] and then get crazy with irssi or whatever you want to do all right the purple screen of death nope
[00:12:43] you don't get that uh the tmux opening vim starting docker compose and running tests in
[00:12:48] the second window that is like yeah you can do anything you can you can script any text exchange
[00:12:53] you know i this this tmux thinks we have a few minutes left i just i cannot over emphasize how
[00:12:59] amazing Tmux is in a terminal environment. You cannot do that with i3. People say, well,
[00:13:05] what's your window manager? And I say, it's Tmux. And they say, well, that's not a window manager.
[00:13:09] Why don't you use i3 so you can manage all your windows? I say, because I can't send messages to
[00:13:13] the individual windows like I can with Tmux if you split up your whole screen. It's funny too,
[00:13:16] because actually down here, let me just show you something. This is completely random, but this
[00:13:20] background I have, this over here, this is a Tmux gone crazy. Somebody actually has one of these 41
[00:13:28] inch monitors, and they actually ran a bunch of random TMUX shit. There's like Cmatrix right
[00:13:33] there. This is HTOP right here. That's probably, no, that's a base64 encode. There's some chat
[00:13:39] right there. They actually ran TMUX on a large screen, and then they captured it all. So this
[00:13:47] hacker video is actually a legitimate Linux screen using TMUX split up into multiple pieces.
[00:13:54] So I'm going to have to remember that when we do the Tmux video later because it's just so amazing
[00:13:59] for automation and all kinds of crazy stuff. Yeah, it does, isn't it? It looks Hollywood,
[00:14:05] but it's actually not. That looks really Hollywood, but that's 100% real. Right here,
[00:14:09] this is a PS tree. That's a file tree. You run the tree command. I have that.
[00:14:13] Like every single one of these things is real. So, oh, look at that. There's a Benhex dump.
[00:14:21] that's a base 64 dump right there yep and there's htop and this is a man page it's just scrolling
[00:14:27] off on a man page there's some sort of text-based search uh what is this over here that one's hard
[00:14:34] to know i can't really tell what that one is but all these other things are actual commands they're
[00:14:39] actually commands that they just shrunk them down uh but if if we need to do a tmux video
[00:14:44] you definitely have the heavy music i have right now on i'm listening to a pair of them from vogel
[00:14:50] yeah it's exactly the right soundtrack for using this shit
[00:14:55] i've suggested readings per topic absolutely i've been doing that for a long that's how i did it
[00:15:02] that's how i did the beginning of the year i'm going back to that which is why i put a mark
[00:15:06] and speaking of which let's mark the end of this video right now ready mark
