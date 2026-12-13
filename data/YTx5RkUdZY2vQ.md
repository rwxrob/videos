# Best Way to Preview Web Development (browsersync.io)

Shows how to preview web pages from the terminal with BrowserSync, which keeps scrolling, window changes and form input in sync across devices and injects CSS changes without a reload. Walks through creating a quick example page, using a small preview wrapper command, watching it update live on save, and opening it from other devices on the same Wi-Fi. Also offers a $200 bounty for a fully compatible single-binary replacement written in Go.

Getting a good preview on multiple devices has always been a challenge for web developers. BrowserSync has long been the best tool to assist for this sort of stuff -- particularly if you prefer development using a light-weight text editor without all the bloat of the usual IDEs. This video shows you quickly how to get started with it and how it works.   -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Introducing BrowserSync and a Go bounty
1:01 Finding an old multi-device demo
2:30 Synced scrolling, forms and CSS injection
3:25 Installing and creating an example repo
4:23 Live preview while editing HTML
5:49 Wi-Fi access, preview wrapper and wrap-up

`#browsersync #webdevelopment #terminal #html #css #npm #livereload`

## Category

Science & Technology

## Transcription

[00:00:00] All right so I've been asked how to how to preview using the terminal and you
[00:00:05] know without using VS Code how to preview web stuff and there's a lot of
[00:00:08] ways to do that but the hands down the best way is something called browser sync
[00:00:11] I'm just gonna take you right to it if you go to a thing called browser sync
[00:00:19] dot IO this is it browser sync dot IO you just install it if you know web
[00:00:25] development you know how to do this it is an NPM technology unfortunately in
[00:00:28] In fact, I have a huge bounty. I'll pay $200 to the first person to create an exact duplicate
[00:00:37] of Browser Sync in Go as a single command executable. There's a bounty for you right
[00:00:42] there. I'll pay $200 to anybody who creates a feature-for-feature, 100% compatible Browser
[00:00:52] sync replacement and go make it i'll pay you so the um here's why it's so powerful so first of all
[00:01:01] let me show you unfortunately i have to take you to an instagram because i haven't i happen to know
[00:01:05] that i have an instagram of this up someplace uh so i can show you where that is maybe i can find it
[00:01:11] uh i might have to come back really if i please forgive a bunch of videos
[00:01:18] this is on my video my instagram feed i just i just happen to remember that this is where it is
[00:01:23] this this is where i was just my wife uh i guess this is all part of our video i guess you can
[00:01:29] learn all about me my wife this is all stuff we used to do um but i swear there's a point um
[00:01:36] here it comes hey there's my ass i swear where is it it's in here somewhere i swear oh wait
[00:01:45] is it on skill stack up there it is there's one of them um no that's not it damn i i i i told you
[00:01:57] wrong i think it's in skills i think it's in twitter these videos are never prepared in case
[00:02:01] you were wondering i seriously that was not an excuse to show you my instagram i was looking for
[00:02:09] this is the skill my old skill stack twitter feed i'm gonna go all the way back in it i i i should
[00:02:14] have had this queued up, but I don't operate that way. I just operate on the cuff. A bunch of stuff
[00:02:19] in my skill stack, my old school skill stack Twitter feed. Oh, we're getting close. We're
[00:02:24] getting close. I know we are. I know we are. I know we are. There it is. I promised you. There
[00:02:30] it is. So this is me doing some development on a really old website I was working on,
[00:02:35] but I wanted you to see this back when we were working on Macs, actually.
[00:02:39] And as you can see, it actually simultaneously changes the scroll, and it changes the width and everything.
[00:02:49] And what's even crazier is it will change the form data.
[00:02:53] Like, if you're entering form data over here, it will show up in all of them.
[00:02:57] It's really insane.
[00:02:59] And it uses CSS injection, so it doesn't even force a reload for CSS changes.
[00:03:05] It only forces a reload for HTML changes.
[00:03:08] So obviously, you want this thing.
[00:03:10] I mean, you can preview on multiple different platforms at the same time.
[00:03:14] And I was doing all my web development on a terminal.
[00:03:16] So I just wanted to show you that before we get into this a little bit more.
[00:03:19] Oh, God, what do we got?
[00:03:21] A like here.
[00:03:21] I don't update that anymore.
[00:03:24] I just don't have time.
[00:03:25] So how do you get the thing?
[00:03:28] Oh, thanks for the follow, Tubby.
[00:03:29] Just do the NPM thing and download it.
[00:03:33] But let's actually show you what it's like and how to use it.
[00:03:35] We have 20 minutes.
[00:03:36] Man, I did that first bit in like five minutes.
[00:03:38] That wasn't too bad at all.
[00:03:39] So here's how you do it.
[00:03:41] First of all, let's make a site.
[00:03:43] So we're going to make a site.
[00:03:45] I'm going to go into temp.
[00:03:46] We're going to make a website really quick on GitHub.
[00:03:48] I'm going to do GitHub, repo, create, browser, sync, example.
[00:03:56] I mean, that's a lot to type, but whatever.
[00:03:58] I make it public so you guys can all see it.
[00:04:01] So now I have a repo.
[00:04:03] BrowserSync example and for good measure let's change it so gh git branch move that
[00:04:16] oh wait it's not gonna really do that until I have a thing in there anyway it's
[00:04:23] also not gonna let me push well okay so let's make a page here so you make a
[00:04:32] a page and you know it's like whatever I'm just trying to make the point and then I have a thing
[00:04:38] called preview and I pop that up and it just opens up a web browser and it shows whatever
[00:04:46] now it's over here if I open up a new thing I can change stuff to it now it doesn't work until it's
[00:04:55] an actual html page so let's do that I'm doing this fast I don't have snippets I don't care
[00:05:02] right uh and we'll put in the body here we'll put uh something
[00:05:11] all right so we save that this one you have to reload because it doesn't have a structure but
[00:05:20] once you have a structure of course you should always have your inspect element on as well over
[00:05:24] here right and then we can another save that and you see how it changed and this works really well
[00:05:33] if you have a transparent terminal uh your server you hosted it i made my notes thanks yep so so
[00:05:43] there you go you can make all kinds of stuff another one here and i saved it it detects the
[00:05:49] changed. And over here, it's like noticing it. It's giving your local stuff. This address right
[00:05:55] here is available on your Wi-Fi. So if you get on your iPad or your phone or something, you can
[00:05:59] actually go to it and see it in real time. The preview command, in case you're wondering, is
[00:06:04] actually just this. It checks to see whether you have browser sync. And it just, it looks for
[00:06:11] anything that's open. So this is actually the browser sync command. You'd have to run for that,
[00:06:14] but I've got a little bit of a quick version for it. And I'm going to give you that. So if you're
[00:06:20] in the chat, you should get that. You should be able to click on that and go get that preview
[00:06:25] wrapper, which calls things the way you might want them. That is all. That's how you do browser
[00:06:34] sync. And you can use that from anywhere with the terminal. And I find it much more effective
[00:06:39] than any of the previewers in VS Code. I used VS Code for a full year, and I still prefer this.
[00:06:44] because it's so completely quick and because you can have like five or six different devices in
[00:06:50] front of you if you're doing true development and you want to like change them all at the same time.
[00:06:53] Any questions?
[00:06:56] Any questions there? Otherwise I'm going to go ahead and remove this.
[00:07:14] any questions rwx rob all right there we go
[00:07:23] uh bye
