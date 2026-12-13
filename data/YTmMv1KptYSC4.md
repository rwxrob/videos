# 🌐 How to use the Live Server VS Code extension to preview local web pages

Shows where to get Visual Studio Code and how to set up the Live Server extension to preview local web pages and documentation. Explains why some technologies, such as Phaser.js, need files served by a web server instead of opened directly, then walks through creating a project folder and an HTML file, enabling auto save, and launching the preview. Browser Sync is mentioned as an alternative for those comfortable with the terminal.

Chapters:
0:00 Goal: local web development in VS Code
0:29 Downloading and installing VS Code
1:20 VSCodium and launching by search
2:40 Finding the Live Server extension
3:15 Browser Sync as a terminal alternative
4:07 Why you need a web server
4:57 Installing Live Server
5:42 Creating a project folder and HTML file
6:48 Enabling auto save
7:08 Previewing with Go Live and refreshing

`#vscode #liveserver #webdevelopment #html #webdev #beginners #browsersync #coding #tips #education`

## Category

Education

## Transcription

[00:00:00] all right this video is about using vs code visual studio code how to install it and specifically how
[00:00:10] to set it up to do local web development all right that is it local documentation web development or
[00:00:18] whatever you want right that's all it is we're not going to get into all the side quests that
[00:00:24] you can do with this that is the primary goal here so we're gonna we're gonna go get vs code
[00:00:29] so the first thing we're going to do is go to visual studio space code do not forget code people
[00:00:38] this is the one you want uh at least one person is going to say why aren't you using codium
[00:00:44] because i don't care about codium just use vs studio code it's fine don't let anybody tell
[00:00:50] you differently if you care then you can use that instead but right now just use v studio code you'll
[00:00:55] be good to go you download for windows download for mac download for whatever it's using good
[00:01:00] technology called electron which allows it to be used everywhere there's another video about editors
[00:01:05] and whether why your editor might suck and which one you should use that justifies the pick selection
[00:01:10] of this editor as your first editor um i'm not going to show you how to download and click on the
[00:01:16] install thing and then accept all those things that's you can know how to do that that's that's
[00:01:20] pretty basic um codium is supposed to be privacy uh oriented and debloated the problem is is it
[00:01:27] doesn't get updated as quickly as this does so that's an issue same with chrome it's the reason
[00:01:31] i use chrome instead of chromium chromium has been i don't want to talk about it that's a tougher
[00:01:36] video um so this is the one we're installing um and once you have that installed then you can run
[00:01:43] it now i we've talked about this in another video but the way i run everything is using what i call
[00:01:48] search centric uh commands which means that i tap in this case the windows key and i type uh visual
[00:01:56] studio code which then pops up and i hit enter it's much faster to do that than to go to my mouse
[00:02:02] and click around and find the thing that i'm going to run so this is visual studio code uncustomized
[00:02:09] visual studio code you can tell that there's nothing here you can read all the stuff that
[00:02:13] you want to this changes every time so um but the method of installing the method of starting up has
[00:02:18] not changed um but the the main piece of this for web development that i want to show you i'm going
[00:02:24] to go ahead and close the welcome thing you can become familiar with this on your own you're an
[00:02:29] autodidact you don't need me to tell you everything right you you should be experimenting with this
[00:02:35] and coming up with your own things and everything so i encourage you to do that i'm not going to do
[00:02:40] all that experimentation with you right now there's only one key requirement that i want to show you
[00:02:46] for web development and that is in the extensions box right here um if you search it actually might
[00:02:52] come up as one of the most popular ones it's right here it's called live server okay um and some of
[00:02:56] these other extensions you might want to use depending on different purposes we are not going
[00:03:00] to be doing python or or jupiter jupiter's for machine learning pythony jupiter notebook kind of
[00:03:06] people we're not going to be using any of these other things now you might choose to use them but
[00:03:10] again this is for web development and i personally believe live server is required for this
[00:03:15] there is another technology that i also like called browser sync but in order to use that you
[00:03:22] need to know how to use the terminal and at this point we're not assuming you know the terminal
[00:03:26] i'm assuming the only thing you know is vs code you don't know the terminal yet now when you do
[00:03:31] know the terminal i may discuss with you another technology called browser sync which allows you
[00:03:38] to preview your web apps and web documents on multiple devices at the same time and i actually
[00:03:44] have a video of me with a phone an ipad and a computer all at the same time simultaneously
[00:03:52] previewing the development as i'm doing it which is phenomenally amazing if you're doing graphic
[00:03:57] web applications development or you're doing progressive web apps and that kind of thing so
[00:04:00] watch for that video that's called browser sync but for our purposes today we just want
[00:04:07] some way to preview our stuff that is being served from a web server. Okay. Let me, one last
[00:04:14] little piece on this. Why, why not just open up the file from the web browser? Think about that
[00:04:22] for a second. The reason it can't, you can't do that is because there are certain technologies
[00:04:27] that do not work unless they are served from a web browser, a web server, sorry, a web server up
[00:04:33] to a web browser. They have to be served, and that's why we want a server. One of those technologies
[00:04:37] that I used to use in private school game development camps is Phaser. Phaser.js will
[00:04:44] not work for security reasons unless it is served from a server. You cannot import or use JavaScript
[00:04:51] files in your games and stuff like that unless they're coming from a server, so that's why we
[00:04:57] want a server we're going to go ahead and install it trust workspace and install I'm going to go
[00:05:05] ahead and do that make sure you understand the implications for yourself before you do what I'm
[00:05:08] doing here so once this is on it says new live server at five activation load time improve show
[00:05:17] details I don't know what that's about I really don't care if you wanted to disable it you could
[00:05:22] but now that it's installed we can do some pretty cool things um so for example um you see whoops
[00:05:32] where is it where is the launch disable honest i think it's already on by default it's been a while
[00:05:37] since i've used it so i'll hopefully i'll make the same mistakes you guys would make um let's
[00:05:42] actually try it so let's try to we don't have a folder yet um let's open a new folder on the
[00:05:50] desktop i don't care we'll call it um wait this is desktop so select folder how about new folder
[00:05:58] i know i'm on windows if you're on mac it's fine uh if you're on linux already then you know what
[00:06:04] you're doing so uh let's say i don't know game uh no we're not going to do game because that's
[00:06:11] going to make me okay fine we'll do game game so we're going to click on game go in here
[00:06:16] select folder. So this then becomes your project, right? Trust the authors of the files in the
[00:06:21] parent folder of desktop. Yes, I do. This is new. They didn't have that before. Get started with
[00:06:28] VS Code. We don't need any of that. We can close that. So let's make a new file. And let's name
[00:06:34] the file index.html, which we'll cover that in a different video. But this is just how you get
[00:06:38] started um and actually this is html it's actually not html and now you see that right there that
[00:06:48] means it hasn't been saved yet uh the first thing you might want to do is set up auto save
[00:06:53] turn this on um when auto save is on anytime you make any changes they'll be saved uh this is some
[00:07:02] text how about that and let's see if i can see i want to see if i can remember how to preview
[00:07:08] um which has been a while since i've done this where is it or there is down there so
[00:07:13] is it covered up it is covered up so down in the bottom corner corner is go live and you can click
[00:07:19] on go live and it's like do you want oh my lord it's i'm so sorry i i apologize for the flashbang
[00:07:28] um that i apologize for the flashbang but as you can see it's changed it um this is some
[00:07:37] uh seriously uh bright uh text all right and then you see how it auto saved and you alt tab and you
[00:07:47] can get you can go see a refresh and it'll do it now the downside of this which is not as good as
[00:07:54] browser sync when you use browser sync it automatically changes it you don't have to do
[00:07:59] a refresh so there you go you can just do the refresh there um and that is it my friends that
[00:08:04] is all there is to this um you just want to have live server on and you i'm so sorry for the flash
[00:08:11] bangs on that video but um but that that's how you do that that's how you do that and the rest
[00:08:16] of this is going to be about how to do editing videos and stuff like that hello so that's the
[00:08:21] end of that video
