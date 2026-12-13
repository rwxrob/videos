# Beware of Bad Viminfo, Your Code's Life Depends on It

Warns that a limited Vim viminfo setting can silently truncate large yanks or deletes when pasting them into another file, and recommends a viminfo line for the vimrc to prevent it. Demonstrates copying lines between files, describes losing work while splitting a long blog file, and covers writing sections out to temporary files as an alternative.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Why this Vim warning matters
0:38 The viminfo line for your vimrc
2:20 Copying and pasting lines between files
4:34 Why the viminfo line matters
5:10 Splitting a long blog file
5:44 How large pastes get silently cut off
6:24 Losing work during a refactor
7:55 Safer ways to move text between files

`#vim #viminfo #vimrc #vi #coding`

## Category

Science & Technology

## Transcription

[00:00:00] This is a video, so studio audience, you know, you're there, plot sign.
[00:00:03] You can plot if you want.
[00:00:05] This is just a really, I swear to God, it's going to be a quick video.
[00:00:08] I don't mean, that's not code for an hour, I swear it.
[00:00:10] Okay, I'm going to time myself under 10 minutes on this one, okay?
[00:00:13] This is a really short one.
[00:00:14] But it's so important you watch it.
[00:00:16] Please watch this video.
[00:00:17] Please watch this video.
[00:00:18] So you can avoid doing what I did.
[00:00:20] Don't be me.
[00:00:21] We're still talking languages.
[00:00:24] They were accusing me of being a spy.
[00:00:26] Long story short, you'll have to check in on us live
[00:00:29] to have that crazy conversation don't be me i did this about a month ago and i made a huge mistake
[00:00:38] so if you're a vi user or you're an anticipating being a vim user here's what you want i'm gonna
[00:00:42] cut right to the tldr all right the tldr is put this line in your vim rc and i mean like now today
[00:00:53] No, Emacs is not better. Don't you dare troll me.
[00:00:56] No, not gonna bite. Not right now, people.
[00:01:02] Getting heckled. I'm getting heckled by the Emacs users.
[00:01:05] Um, alright. So, drown them out, then, people.
[00:01:10] Here, will you please take him out? I'll pull a Trump.
[00:01:12] Take that Emacs user out, please.
[00:01:14] Not really. Not really. I don't really mean that.
[00:01:19] Be nice to the Emacs user. He deserves our respect.
[00:01:22] Alright, so, um, that's fake news.
[00:01:27] That's like, I'm doing Obama, not a Trump, you know?
[00:01:29] Obama gets a heckler and he's like,
[00:01:31] treat him with respect, he's one of our veterans.
[00:01:34] And Trump's like, beat him the fuck up.
[00:01:36] Okay, that's not what I'm talking about.
[00:01:38] I'm not talking about fighting or Emacs or anything.
[00:01:40] I'm trying to save your life, people.
[00:01:42] And I really mean that.
[00:01:43] I'm trying to save your code's life.
[00:01:45] So pay attention.
[00:01:46] Uh, this line right here.
[00:01:49] set vim info. I couldn't even tell you what all of these things mean but I tell you what they have
[00:01:55] saved me from a life of pain and I had to look them up from somebody else and frankly before I
[00:01:59] did this video I should have looked up what they mean. Oh well you guys can figure it out and write
[00:02:03] it in the comments but I will tell you this it has to do with how many lines that your vim info
[00:02:09] can save. So this is what happens okay. If you don't have that line I found out the hard way that
[00:02:16] the maximum number of lines is something around 200 okay so otherwise you can do you can really
[00:02:22] cool stuff like this so let's say uh i'm gonna give you a sense of this okay so i have a temp
[00:02:28] foo file of course whoops uh temp foo file here all right there's my foo file and i got a few lines
[00:02:33] in there echo good that was me testing a turn area which doesn't exist i was just playing around
[00:02:37] so echo hello world uh blah blah blah blah blah blah blah blah blah uh you know i'm saying you
[00:02:44] know what I'm saying all right so this is totally fine it runs etc I mean there's nothing fancy
[00:02:50] there or does it maybe it doesn't what just happened oh I'm really stupid today okay here
[00:02:57] we go so I got this mtempfoo file it's running here now I want to copy that file and put in
[00:03:01] another file obviously I could just do comptempfoo tempfoo to tempbar which are the standard names
[00:03:06] right but let's just say I wanted to actually um copy a few lines from the thing so I don't know
[00:03:13] let's say um i don't know i know let's go i have a file called iso time stamp uh and i'm gonna go
[00:03:23] grab this line from iso time stamp uh and i'm gonna do yy to yank it i'm gonna go back over
[00:03:29] here and i'm gonna put it in tempu uh paste there's my date uh so now when i run it uh it
[00:03:37] just runs it puts the date out same stuff okay that process that I just did where I copied a line
[00:03:44] using vi commands slash vim whatever you want to call them uh again so so 2yy I deleted those lines
[00:03:52] paste here right now I can open another file temp bar right you guys probably know this right and
[00:03:58] I just type p and it pasted between files which is a vim only thing by the way uh the way to do
[00:04:04] that if you don't have that ability is generally to write it out to a file. So if you're stuck with
[00:04:09] VI on like NVI on BSD or something, you can go up here and then send those two lines to a file,
[00:04:16] temp another, and then, you know, then you can like go into the other line and then do your
[00:04:22] regular colon R, temp another, and you can import them that way. That will always work. It's a very
[00:04:28] reliable way to do that. That has nothing to do with Vim info, which is what allows you to do the
[00:04:34] copying and pasting between files. Why is that line so important? So everything that I just did
[00:04:40] for you is to demonstrate that when you have this, I mean, that all worked very well because
[00:04:48] it was just a few files, blah, blah, blah. But if you don't have the proper number of files,
[00:04:53] I'm going back to the line file here. So if you, and I did this actually, if you try to yank
[00:05:01] like more than 100 200 300 files right lines uh it will happily yank them but in my case i actually
[00:05:10] was so this is the scenario i i was trying to refactor my blog i had uh one blog that was
[00:05:16] really long that needed to be broken down into separate files okay so i went to split it and
[00:05:21] there's lots of ways to split don't tell me all the different ways i could have used this but
[00:05:24] that's not the point so i'd gotten used to being able to you know split files by going into them
[00:05:28] and doing something like this, like D, capital G,
[00:05:31] and it would split the whole thing off,
[00:05:33] take off 144 lines.
[00:05:35] But if I want to paste those back, they're all in my buffer.
[00:05:38] Now watch.
[00:05:38] If I go into another file, I can do P,
[00:05:41] and it still pastes them there because VimInfo.
[00:05:44] But here's the rub.
[00:05:46] So if you don't have, if you have the default VimInfo,
[00:05:49] the number of lines that will be saved in your buffer
[00:05:53] to be transferred to the other file is finite,
[00:05:56] And it's probably less than the number of lines that you have to paste.
[00:05:59] And because you're doing a delete and then you're exiting the file and saving the file,
[00:06:05] and people can give me crap about that all they want, but that's pretty common.
[00:06:09] And then you open the other file and you go to paste and you paste a whole bunch in there.
[00:06:13] But unless you pay attention, you won't notice that it missed everything past that certain level in your buffer.
[00:06:21] And you'll be sad.
[00:06:24] You'll be very sad because now what?
[00:06:26] maybe you didn't have a commit you're in the middle of refactoring a blog and
[00:06:30] you've done a whole bunch of refactoring already you're not making
[00:06:32] like work commits every two seconds yeah you're constantly in and out of files so
[00:06:38] you know you the reason you're doing that the reason you're splitting it and
[00:06:42] deleting it like that is because you want to put it into another file and so
[00:06:46] you're expecting to go put that in another file and the other files already
[00:06:49] been saved and it's not like you committed it right before you did all
[00:06:53] the splitting the whole point is you want to be you want to be fast while
[00:06:55] splitting your files up and making them smaller and if your vim info is too small you will lose
[00:07:01] data and i did i lost about i lost probably uh 100 lines so i mean i eventually got them back i had
[00:07:08] to do a get uh you know i had to get pull and get the whole thing and then i had to re you know do
[00:07:14] all of my organization to chop all the files up all over again and don't be me that's the moral
[00:07:20] of the story so just add this line uh if you really want to know what it means that's fine
[00:07:25] uh i think i think this means that the maximum is a thousand lines uh if i have more than a thousand
[00:07:30] lines in a file uh i'm gonna find something else to do with the file usually i'm not gonna do that
[00:07:35] um i actually i believe this doesn't just affect vim info i think this also affects
[00:07:39] uh i don't know this for sure but i think this also uh affects um uh what i want to say buffers
[00:07:49] just buffers in general i don't use buffers a lot of people love buffers i'm not down on buffers i
[00:07:54] just don't use them and uh so that's the thing uh if you want to avoid all of that and you want to
[00:08:00] do something that is vi bsd you know specific and allowed to do uh just just save out those files
[00:08:07] and those sections uh to other files under slash temp and then go and use your colon r to pull them
[00:08:12] in if you really don't want to do this method and then frankly that that was my main method for
[00:08:17] transferring and deleting and splitting files for a very long time. And I, you know, I finally gave
[00:08:23] in and adopted the Vim, you know, cut and paste between files kind of thing until that one time
[00:08:28] when I got really sad. And after that, I'm actually a little bit scared sometimes, even today. It's
[00:08:33] like, you know, I still will prefer to use, you know, like the C-split command, which if you know
[00:08:39] about it, or to, you know, actually just, you know, dump out that stuff to another file and split the
[00:08:47] files up that way. It's actually a little bit faster to do that. It's just the cut and paste
[00:08:52] from VI is kind of built into your muscle memory. So give or take. Add vim info, be happy. The end.
[00:09:00] Goodbye.
