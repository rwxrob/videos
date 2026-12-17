# 🚀 Use Obsidian to Take GitHub-Compatible Notes

Rob shows how to configure Obsidian so notes stay compatible with GitHub Flavored Markdown, using a repo's docs directory as the storage location. Covers the key settings (standard markdown links, relative link paths, automatic link updating, wiki links off), the benefit of automatic link fixing when moving files, naming files with web-friendly slugs, and setting up daily notes.

Obsidian is AWESOME these days (even though it is still proprietary). Here's how you can make sure your notes, knowledge-base, and documentation is 100% compatible with GitHub Flavored Markdown so that it can be browsed, read, and shared in a standard way with others.

Chapters:
0:00 Why Obsidian works with GitHub now
0:50 Organizing notes in a GitHub docs directory
2:28 Editing with github.dev and VS Code web
4:07 Automatic link updating when moving files
6:05 Using web-friendly file names and slugs
8:32 Key Obsidian settings for compatibility
10:40 Other settings and mobile publishing
13:00 Daily notes setup and folder choice
15:05 Avoiding spaces in file names and wrap-up

`#obsidian #github #markdown #notetaking #knowledgemanagement #pkm #documentation #vscode #notes`

## Category

Education

## Transcription

[00:00:00] All right, we're going to talk about Obsidian now.
[00:00:04] And this is an interesting topic because I've hated on Obsidian in the past for reasons
[00:00:08] I'll get into.
[00:00:09] But these days, Obsidian is the tool.
[00:00:12] It's proprietary.
[00:00:13] I know they try to get money out of you, but their baseline tool is free and you don't
[00:00:18] need any of that stuff.
[00:00:19] If you want to support the project and the company, I got nothing wrong with you giving
[00:00:22] it money.
[00:00:23] But I'm going to show you how to use Obsidian to manage a knowledge base or your notes on
[00:00:28] GitHub without having to change anything in a way that is consistent with GitHub's archive
[00:00:36] project and markdown in general so that your content, your knowledge base will be usable
[00:00:44] forever because I know that's a big commitment.
[00:00:48] I'm telling you, it will be.
[00:00:50] So the first thing is to organize your content into a Docksbury Poll on GitHub.
[00:00:54] So we've talked about this before, but let's go look at what that looks like.
[00:00:57] If we go to the, I'm actually in the book, boost right now, github.com/boost and this
[00:01:05] is the repo and inside of the repo, we have a Docks directory.
[00:01:08] This is a standard organizational location to put your documentation and automatically
[00:01:14] turns your web, if you, if you activate it, when you activate it, it automatically turns
[00:01:18] your humble little page into a website.
[00:01:24] So anything that is saved in this Docks directory gets rendered, even if it's just marked out,
[00:01:31] it doesn't have to be HTML, which is used for web pages.
[00:01:35] But everything we're doing can be really easily organized.
[00:01:38] So this is the Docks directory and you can see all the stuff here.
[00:01:41] It's over here to, in fact, in the boost repo, if you go to the main read me file, all of
[00:01:47] these links are two stuff inside of the Docks directory.
[00:01:51] So I can click up, set up a boost container and it goes in here and you can see it renders
[00:01:55] it really nicely and all of these links resolve two things that are here in the Docks directory.
[00:02:02] And I have done other videos that say, hey, you can go ahead and edit the file right here.
[00:02:07] You can hit, you can hit question mark and go ahead and edit and hit commit changes and
[00:02:10] save it and all of that.
[00:02:12] And you can do in, in manager notes, entirely using github.
[00:02:16] Problem with that is, is that you have to have github and you have to have an internet
[00:02:19] connection to do that.
[00:02:20] Not bad.
[00:02:21] You can do that from your phone.
[00:02:23] By the way, if you've already set up the github.dev by going to the same exact location
[00:02:28] with github.dev, I don't, a lot of people don't know this, but if you go to get, you just
[00:02:35] change the dot com to dev, you get everything we just did in VS code.
[00:02:41] So you can, and once you have done this once, so this is supposed to be a bad obsidian, but
[00:02:47] I want to show you the other alternatives before we do obsidian just to prove that the
[00:02:50] method of using obsidian is compatible with everything else.
[00:02:53] So here's the Docks directory, here's all these files, same exact idea.
[00:02:58] The difference is, is you can't see them, you'd have to turn on the preview, one of the preview
[00:03:01] modes like this guy over here, and then you can have your source get over here, and you
[00:03:05] can modify your stuff over here.
[00:03:07] A lot of people are going to prefer to do this over obsidian, but the method of using obsidian
[00:03:11] that I'm going to tell you about is 100% compatible with all of this.
[00:03:15] One last thing here I want to show you, if you go back to code, to column, and go back
[00:03:21] to the column version of this, if you're on any page, just push the period, a dot, and
[00:03:27] it will automatically open that thing, no matter what it is, mark down or source code
[00:03:32] in VS code's web based browser, which is an exact copy of VS code, if you were to use
[00:03:39] VS code to edit your notes, or to edit your things online.
[00:03:43] So, and that's all well and good, and people might tell me right now, well, can I just
[00:03:48] use this, or VS code, or just edit my files using my, my favorite text editor in my, you
[00:03:55] know, locally on my computer, once I get, get copied down, get repo, yes, you can totally
[00:04:00] do all of that, but it lacks one significant advantage, and I'm going to show you that
[00:04:05] right away.
[00:04:07] This is a single biggest reason to use obsidian, when you want to reorganize something, so
[00:04:12] let's say I have knowledge management here, and I have decided that I want to put all
[00:04:17] my educational stuff under a single directory, and it's also important to note that how you
[00:04:23] organize things doesn't matter, okay, just, you can, the only reason to organize things
[00:04:30] and put them in some directories is for your own purposes, to be able to find them more
[00:04:34] quickly, and that's completely up to you, avoid the use of semantic categories and hierarchies,
[00:04:40] they always fail, because they never cover everything, I just made a video about why
[00:04:45] the Para method is broken, it's because of this, it's better to use tags instead, so,
[00:04:50] you know, but in this case, I'm just telling you that because I have a directory that I
[00:04:55] want it to reorganize, okay, in this case, I'm doing it kind of in the reverse, so you'll
[00:05:00] see that it's currently linked to education, jet, jet learning, and if I move jet learning
[00:05:05] out, as I, oh no, my link just broke, no it didn't, because obsidian, so obsidian notified
[00:05:11] me in the top right that it updated the link, it maintains an internal index, it's wicked
[00:05:16] vast, and so every single document that links to this location is fixed, and that means
[00:05:23] if you wanted to go ahead and add another repo, I can add an repo for GitHub, maybe
[00:05:28] I want to do that, and I want to put my GitHub stuff under that, maybe I want to put a read
[00:05:33] me here, and call it as set up, so when you go to GitHub and you land on it, you get the
[00:05:36] right thing, anything that links to GitHub is now going to have that, and by the way,
[00:05:40] if you drag another file into this file, it'll make an markdown link, okay, now, everything
[00:05:46] I just showed you, that big advantage, which is significant advantage, I mean, there's
[00:05:50] lots of other reasons you use obsidian, including, you know, graph-based view to see everything
[00:05:54] that links together, backlinks, all of these wonderful things, and you'll discover those
[00:06:00] things over time, that this is usually the best way to take markdown, if I show you something
[00:06:04] more substantial like this, you can see right away that it shows you this, so a couple of
[00:06:09] things to consider when you're using obsidian in order to make it compatible, the first
[00:06:13] one is to actually use names that have dashes in them, so that the file names are also web
[00:06:22] pages, if you use obsidian's default, and you see how I have a markdown here, and I have
[00:06:30] a separate slug up here, it looks kind of redundant here, but this is really good, because if
[00:06:35] I wanted to simplify this, I could say, I could say, oh, I don't know, set up boost
[00:06:42] container, and this will set up boost container as already a thing, oh, it isn't, oh, it is,
[00:06:52] whoopsie, okay, fine, that's cool, so another title, I can put any title I want here, and
[00:06:59] it'll change the title, and it changes everything that linked to it by changing the URL, pretty
[00:07:03] cool, try that in a website editor, and I can make this whatever I want, that means that
[00:07:08] if I wanted to make a slug out of this, which you could do, it's just as easy to type it,
[00:07:12] sometimes select generators get things wrong, like the word it's it, apostrophe s turns
[00:07:17] into it dash s, and so you want to actually manage the name here, so in this case, I'm
[00:07:22] going to say build, run, remove boost container, so I don't mind that being managed separately,
[00:07:29] it also means that if I want to put an emoji in here, I could put, I don't know, we could
[00:07:34] maybe put, what's a, we can put a boost, your emoji URL, we can put that in there, and since
[00:07:42] you made your own thing, that'll show up in your documentation when you go to the website,
[00:07:46] and you can go ahead and commit that and save it and push it up, then we're not going to
[00:07:49] cover that today, this is just the settings to use an obsidian to get it to, to work with
[00:07:55] your Git repo, and something to consider before you learn how to use Git, if you're just starting
[00:08:00] out, you, you could just go ahead and create a vault someplace, which is their organizational
[00:08:07] or, you know, folder, and just put all this stuff in there and just start taking notes
[00:08:12] on your computer today. Now, I still recommend that you put that on GitHubverse, because,
[00:08:18] and then, you know, work on getting GitHub and pulling it down and synchronizing the two
[00:08:22] together, I think that's probably a valuable goal, and there's a plugin for that, which
[00:08:25] I'll do in another video. So let's get into how to configure obsidian to do this very
[00:08:32] thing. So I'm going to take this emoji out for now. Let's open up the settings and I'll
[00:08:38] show you the really key settings you need to have to make this work and compatible with
[00:08:43] GitHub. Last open file is fine, default location prenosis of vault folder, default location
[00:08:50] of new testers of all folder, new link format. This is an important one. This if you don't
[00:08:55] put path from current file, it will keep the markdown link to the location in the current
[00:09:02] directory, even though it's in a subdirectory folder, which is totally broken. When you go
[00:09:07] to save that, that won't link, the link won't work. I don't even know why it's an option.
[00:09:12] So it's also the shortest path when possible is totally broken. Don't use that just care
[00:09:16] about. Automatically update internal links, make sure this is turned on. This is not
[00:09:21] on by default. So if you don't have that on that whole moving around thing doesn't work.
[00:09:26] So make sure that's on. That'll give you a little notification up in the top when it
[00:09:30] works. It says use wiki links. Turn this off. This is the reason that I ranted for two years
[00:09:37] against obsidian because it created obsidian on this particular point or is totally stupid
[00:09:43] and they chose to make a tool that is incompatible with standard markdown. Why? To get buy in
[00:09:50] and lock in stupid, but they changed that. Thank God. They changed it. So you don't have
[00:09:57] to use this completely unsupported format for linking. You can use the actual markdown
[00:10:02] link by turning this off. Never turn that on ever. There's no reason for it. Show all
[00:10:09] file types. I went ahead and put that on. That means if you want to put your code in
[00:10:12] there, you can. You can see the codes there. You can actually drag and drop your code into
[00:10:17] your other files and make really readable little snippets inside of your code notes.
[00:10:22] So that's a good thing. May turn the trash on. Confirm before deleting files. Probably
[00:10:26] a good idea. Delete attachments when deleting. That's fine. Ask each time. These are the
[00:10:30] defaults. Uh, includes managed. No, we're not keeping any files out. You could do that
[00:10:35] if you wanted to, but I don't. And we don't need to rebuild the wallet cache. So that
[00:10:41] is all that. Those are the single most important settings to get. Um, there are other settings.
[00:10:47] Let's just look at them really quick. Uh, automatic updates. Yes. See, I haven't changed
[00:10:51] anything on yours. I do not have a catalyst license. Um, I had one for a long time. Uh,
[00:10:56] add a commercial license for a while because I was doing publishing from my phone, which
[00:11:00] you have the option of doing, uh, which is worth paying for in my opinion. I was taking
[00:11:04] notes on my bike, talking into my phone. I have a tap of thing on obsidian and I would
[00:11:10] go to the link and I would say a few things into my phone and I would text to speech it
[00:11:14] and then it would go in and that would get synchronized up to my get up automatically.
[00:11:18] And so when I was on bike trips, having that was really useful and having obsidian as a
[00:11:23] tool that you can buy and do that with is pretty cool. Um, I don't think that works in
[00:11:28] the preversion if you want to do that kind of thing. Uh, the editor itself always focused
[00:11:33] new tab. I mean, I don't know how you, your, your preferences here are as good as mine.
[00:11:40] So whatever you want. Um, limit max. I think that's constant, puts on stream, the long
[00:11:43] blocks of text are more readable. I don't know. I, I just had the default, uh, I have
[00:11:49] spell checking on auto para markdown syntax per symbols for bold italic. That puts, yeah,
[00:11:56] some of these helpers, you can decide which ones to use there. Uh, convert paste today's
[00:12:00] smell the markdown. That's interesting. Damn. I didn't know that was a thing. Wow, then
[00:12:06] key bindings. Yes, please. I'm going as a patient texting, but can be quite counterintuitive.
[00:12:12] Ha ha ha. Uh, do you really want to use them? Yeah. I kind of do. And the funny thing is
[00:12:20] is that when I use the, the GUI, I don't use them. I go to the terminal, edit the same
[00:12:24] stuff and I use them. So I'm going to live them. I'm going to leave them off of this.
[00:12:28] I'm going to leave this in GUI mode. Hey, Johnny. Thank you for the follow. So we go
[00:12:32] to the files and links. Um, and I think, I think everything else is pretty, you know,
[00:12:39] community themes. I don't, I don't know about anything else. I've showed you all the ones
[00:12:43] that matter. So, um, I don't use any of the core plugins. There are, there's a get up
[00:12:48] sync plugin. That's a really important one, but we'll talk about that in a different
[00:12:52] video. Uh, backlinks, I turned back links on this shows you, uh, in the underneath, it
[00:12:59] shows you all the things that link to that file. Uh, those things are all automatically
[00:13:03] updated. So you really don't need that. If you trust it, daily notes. Oh, this is a
[00:13:07] big one. Okay. So if, if you want to set it up, so you're like taking notes in a journal
[00:13:13] style format and then making new things you learn and stuff for that day and you want
[00:13:18] to chart your progress, daily notes is really awesome. Um, by default daily notes will put
[00:13:24] it into, uh, the actual directory and it's not a subdirectory. So what you might want
[00:13:30] to do is put, uh, like daily, uh, or, you know, you can put blog or you can put journal
[00:13:39] and by the way, that stuff is all still published. So if you decide to publish your notes to
[00:13:44] the rest of the world, you can put blog and it will show you can like summarize what you
[00:13:48] did for the day and everybody will get to see that, right? So you can say, you know, daily
[00:13:53] or whatever you can say, uh, about news. Um, I can, but do mine as news. Uh, anyway, so
[00:14:00] let's do that. Change that to news. Uh, power recovery has back has automatic backups, uh,
[00:14:06] and such. So let's go ahead and close that. Let's click on new daily note, which is right
[00:14:11] here, I think. Yeah. Open today's daily note, penalty, great news. Okay. There's no news
[00:14:16] directory. Let's make one. I call all news. And now if I click on the new daily note,
[00:14:22] you get a daily note, daily link, I could say, Hey, uh, this happens today. Uh, thing is
[00:14:29] really cool about that is if you click on daily again, it will remember the daily note that
[00:14:33] for the day and then you can like keep updating the daily note. This is super great. If you're
[00:14:38] like trying to chart your own accountability in progress, whether it's private or public,
[00:14:43] and then you know, you just saved the whole thing. See how it's sinking to get him automatically
[00:14:47] and it's keeping the clean, the branch is clean. That's because I have to get him sync
[00:14:51] set up on another vault. The vaults are down here. I'm not going to click on it because
[00:14:55] I have private stuff in my vaults. Um, and you know, including, you can see a lot of what
[00:15:00] it is over here. Here's, here's my actual list of everything in my vault, uh, moving to Spain,
[00:15:05] thoughts, schedule, shopping list, uh, rocket and shanty this week morning, wake up yoga.
[00:15:10] This is a good example of how not to do obsidians because I just thought I wanted the titles
[00:15:17] to be these readable titles. But the problem with that is you get files that have spaces
[00:15:22] in them that don't work as web pages. I didn't care because I just wanted to do it. And so
[00:15:27] I wanted the, the header to be the same and not have to deal with having, you know, the
[00:15:31] repetitive nature of like the header here in this here. But I strongly consider that
[00:15:36] you do this right and, you know, pick a name that is a nice website slug. We could be used
[00:15:41] up on as a webpage as well. They have to deal with the underscores and stuff. This is particularly
[00:15:46] painful when I want to edit something from the command line is when I edit from the command
[00:15:50] line, I can just use tab tab to take care of all the escaping all the back, all the spaces
[00:15:55] and stuff. And it's a pain. And I created this back when I was doing all of my notes
[00:15:59] from my phone. So don't be me. Use this method. Get started right with obsidian. Start using
[00:16:06] obsidian today to get used to it. Set up those settings. But more importantly, make sure you're
[00:16:11] using GitHub and you're familiar with that. And then what we can do is synchronize the
[00:16:15] two using the GitHub plugins. So stay tuned for that video. Remember to like and subscribe.
[00:16:21] If you liked this video, sponsor me on GitHub. If you want and we'll see you in the next one.
