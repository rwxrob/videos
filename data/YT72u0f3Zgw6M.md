# What is Markdown?

Introduces Markdown as a text-based source format for writing and maintaining knowledge, covering its origins, why consistent syntax matters, and where it is used. Compares basic Markdown, CommonMark and Pandoc Markdown, and recommends learning the basics first and adding features through progressive enhancement.

Broadcasted live on Twitch -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 What Markdown is and its origins
2:03 Why consistent syntax matters
3:10 Why use Markdown for your knowledge
5:02 Editors and converting from word processors
7:24 Treating knowledge like source code
9:18 Markdown variants, Pandoc, and basic Markdown
12:30 CommonMark and GitHub Flavored Markdown
13:45 Pandoc Markdown, math notation, and tables
17:13 Progressive enhancement and next steps

`#markdown #pandoc #commonmark #writing #knowledgemanagement #notetaking #latex`

## Category

Education

## Transcription

[00:00:00] I'm gonna go ahead and jump right in and start doing videos really quick. This video is a pretty
[00:00:04] fast one. I'm just going to introduce you to the concept of what Markdown is really quick.
[00:00:07] We talked about Basic Markdown the other day. We've talked about Pandoc Markdown a little bit.
[00:00:11] I still need to do a video about Pandoc Lite Markdown, which will come after this probably
[00:00:15] today. But it's super important that I still talk to you about what Markdown is and why you care.
[00:00:20] I've talked about this on the stream a lot, but I haven't made a YouTube video about it yet. So
[00:00:24] I'm going to go ahead and do that. I mentioned it in the Basic Markdown video. So the first
[00:00:29] question is is like what is it right so and why do you care markdown is the way
[00:00:35] that you write stuff on the internet in fact it's pretty much the standard for
[00:00:41] all knowledge source worldwide and it is because it's got a little bit of a
[00:00:46] structure to it I'm gonna go ahead and introduce it if you can go look at it on
[00:00:50] the website you could go find you know daring fireball which is the original
[00:00:58] place to get Markdown and I mean it's really not worth reading tell you the truth it's changed so
[00:01:03] much since then just a standard search would definitely pull up during Fireball there it is
[00:01:08] this is John John Gruber made this he is a pretty interesting guy he's you know he's more of a
[00:01:15] podcaster and a writer and bottom line he created he created Markdown because he needed something
[00:01:19] that was more uh maintainable and easier to write than um html and we actually talked about that in
[00:01:29] other videos but any any and it won it won he wrote a little pearl script and he didn't really
[00:01:34] specify it very much he didn't go through the basics this site has probably got so many hits
[00:01:38] at this point but many things have changed so for example uh when he originally made markdown he
[00:01:43] anticipated it being uh it was made in a time when you know people were looking at text files a lot
[00:01:48] more. And artistic expression in the text file, hey, hi from Spain, was more important than anything
[00:01:55] else. So basically, that allowed for a lot of conflicting ways to do things, non-consistent
[00:02:03] ways to do things. And as you'll hear me talk about in the basic markdown sort of boost video,
[00:02:09] that's bad. It's bad to have lots of ways to do things when you're talking about
[00:02:15] any kind of syntax. You want to have one best, one consistent way to do things, even if that
[00:02:22] means being restricted a little bit in your artistic expression. And why? Because you want
[00:02:26] to be able to grep those headers out. You want to be able to get them. So one specific example of
[00:02:31] that is here we have a header that you can do a nice pretty underline, and it looks really great
[00:02:36] as source code, but try to find those things with just a simple tool like grep. Impossible. So
[00:02:43] don't do it. Do this. You know, use these ATX style headers and not the SetX headers.
[00:02:48] And if you want to know all the details about all those differences, that is what the basic
[00:02:54] Markdown video is all about. It goes really in depth into why you shouldn't do certain things
[00:03:00] one way and you should think about doing things another way so that you have consistency. And it's
[00:03:05] based on a lot of experience from many, many years of writing in Markdown. But let's go back to why
[00:03:10] you would care. The main reason you might want to care is because you might want to write for
[00:03:14] services like Reddit or Stack Exchange or there's so many others right these days. Discord even
[00:03:24] accepts it. You can write it and maintain. This website itself is done in Markdown. That's what
[00:03:31] this is. This is all Markdown. MX Markdown mode. So this is this is all Markdown. So Markdown is
[00:03:40] the universal syntax for knowledge source and I'm going to stick with that. It allows you to manage
[00:03:46] it's like writing source code for knowledge. Now why do you care about that? Because you want to
[00:03:52] maintain your knowledge in a way that's going to be sustainable. That means is you know word
[00:03:58] processors come and go uh you know web frameworks god knows they come and go so but but your
[00:04:04] knowledge isn't going to change and you want your your knowledge will change over time but
[00:04:08] and that's a different problem by the way uh if you want to talk about how to create sustainable
[00:04:12] knowledge that expires and stuff you might want to watch me on some of my other streams i am obsessed
[00:04:17] with creating a readme world where uh we can maintain our own personal knowledge bases and
[00:04:21] share them uh in a way that automatically prompts you for updating it and expires data so you don't
[00:04:27] get old data out there forever but that's that's a personal passion of mine but um if you want to
[00:04:33] really care about what you're doing for you you know you're making notes for college or something
[00:04:37] just you know write them this way why markdown well because markdown can grow with you all the
[00:04:41] way uh it can start out as something very basic that works with discord uh only uh you know reddit
[00:04:47] and then it can grow with you and it can like actually take in complex mathematical notation
[00:04:51] or anything like that all using standards that have been established and used for more than 20
[00:04:55] years. So this is a phenomenal way to capture your knowledge. Okay, but along those lines,
[00:05:02] so the next question you're going to have as soon as you make the decision to do Markdown and you
[00:05:07] start playing around with it is how to do that. Well, there's another video about how to write
[00:05:13] Markdown and basic Markdown. That's how you should start. There's another video about Pandoc Lite
[00:05:19] Markdown, which is how to grow. And there'll be another video about actually about editors and
[00:05:25] plugins. This is usually the biggest challenge for most people when they start to do this. A lot of
[00:05:29] them are not programmers. And even though Markdown was a language that was created by writers
[00:05:35] specifically for non-programmers, it still requires a text editor. And that lowest common
[00:05:40] denominator kind of idea is really great if you have, you know, text edit. You can edit the stuff
[00:05:45] in text edit. You can use, you know, web editors like GitLab. You can use any number of online
[00:05:50] editors to do it. But, you know, what about all those people who are writing in Microsoft Word
[00:05:54] docs or google docs what can they do right well they can start to emacs has markdown mode yes it
[00:06:01] does uh there's lots of markdown modes you should not use emacs by the way as your first editor um
[00:06:05] we'll make a case for that later i don't want to talk about it right now um emacs is a fantastic
[00:06:10] editor if you never want to leave your computer if you're just using that one computer uh so but
[00:06:15] google docs what do you do with that right well thankfully things like google docs and microsoft
[00:06:20] Word can be converted to Markdown so that you can have your teams build and write out content in
[00:06:26] that if that's the only thing they know. But in the editor's video, you'll see that there's lots
[00:06:30] of other ways to do that that look like that. So Typeora, for example, looks a lot like Microsoft
[00:06:35] Word. So if you're a novelist or something and you want to write, which people do. There's been
[00:06:39] lots of novels and textbooks written in Markdown because of its just absolute power and ubiquity
[00:06:46] the way of maintaining it you also want to make sure that your source code for your knowledge
[00:06:51] your you know the writing the knowledge source is searchable it can be processed the words can
[00:06:57] be counted uh all those things are extra add-ons in your in whatever word processor is out there
[00:07:02] but those word processors even the open ones like libra office are really really
[00:07:07] complex and the source the xml code underneath it is nothing that you would ever be able to
[00:07:13] maintain or use or keep around for any amount of time so but the good thing is is that those formats
[00:07:18] can be converted over into markdown so that you can sort of start factoring out your knowledge and
[00:07:24] and managing that way it's a completely separate video for me to talk about how to organize your
[00:07:29] knowledge and that frankly that is a really tough topic do you do you make one big massive document
[00:07:35] do you make a lot of little tiny documents and articles how do you manage your your your knowledge
[00:07:42] And I'm going to, the one answer to that, the quick answer that I'll give you is treat your knowledge like source code.
[00:07:48] And if you're not a programmer, you won't know what that means, but if you are a programmer, you know exactly what I mean.
[00:07:53] That means that when you have a file that's too big, that's more than three screens long, you refractor that code and you put it into someplace else and then you import it in.
[00:08:00] And so when you import it in, another huge advantage of Markdown is consistency and precise formatting.
[00:08:05] Adding images and word processes within a body of text sucks.
[00:08:08] Yes, you don't even know what kind of styling you're going to get.
[00:08:10] But when you're maintaining your knowledge this way, you're able to apply the rendering and the styles and the formats later.
[00:08:16] So you want a PDF? Great. Read an independent PDF.
[00:08:18] So in a different video, I will talk at some point about organizing your knowledge in such a way that if one piece of your knowledge becomes out of date or wrong, it doesn't affect all of it.
[00:08:30] And basically looking at knowledge as source code, thinking like a programmer about how you factor and manage your knowledge source.
[00:08:40] And frankly, it's amazing how many best practices and really complex problems have been solved by
[00:08:48] software development. And those solutions directly apply to managing knowledge because knowledge is
[00:08:54] just source code. Human brains are just computer devices, sort of, and they just have a different
[00:08:58] method of being programmed. But, you know, honestly, education is the science and practice
[00:09:04] of programming the human brain. And how do you put code into the human brain? Well,
[00:09:09] you write it, you write it, knowledge source. The knowledge source is Markdown as far as I'm
[00:09:14] concerned. So that's the reason to use Markdown. We talked about the different ways to use Markdown.
[00:09:18] I do want to talk really briefly about the different types of Markdown. I don't want to get
[00:09:24] into the weeds on this. This is one of the things that people get really lost on really fast because
[00:09:28] Markdown was so successful and it also suffered from massive fast growth. Everybody decided to
[00:09:37] throw in their own two cents about how things should be done and that's fantastic you want
[00:09:41] things to do like that but there was never a guided specification and so you know you get
[00:09:46] really crazy additions that are bad frankly that you never want to use and then other things that
[00:09:51] you do and thank god i'm going to give him credit jgm uh john from the common mark project this is
[00:09:56] the guy who created a tool called pandoc which you're going to see me use extensively um pandoc
[00:10:01] is the universal document conversion tool it will literally translate from hundreds of other formats
[00:10:06] to hundreds of other formats, and so on. And it can be extended with Lua. It's a fantastic tool.
[00:10:12] I think it's probably the most important piece of software for knowledge management, period.
[00:10:18] And it's not known by a lot of people, unfortunately. So anyway, we'll talk about
[00:10:22] that and why I think it's superior, particularly when we talk about Pandoc Lite Markdown,
[00:10:27] which is going to be its own video. So stay tuned for that video. But here we go. So here's Markdown
[00:10:32] is a simple markup language. You can read the definition here. This is actually written in
[00:10:36] and markdown. So we have three basic types. These are my types. So my sort of categorizations,
[00:10:42] but they overlap with some of the ways other people look at things. The first way is basic
[00:10:49] markdown. I call it basic markdown. I've called it many things in the past. I've called it easy
[00:10:52] mark. I've called it base ML. I mean, I've called it so many different things, but what it really
[00:10:57] is, is it's markdown in its most basic form. That means, yes, you can do emphasis with stars
[00:11:04] or underscores. Just pick one. In that case, use a star, right? Don't have lots of different ways
[00:11:10] of doing things because you'll have a lot of hard time. You have the cognitive overhead already of
[00:11:14] deciding which one you're going to use. It's harder to teach other people, which I already
[00:11:18] know because I've taught nine-year-olds how to do this. But, you know, but also beyond that,
[00:11:22] you won't be able to consistently look for these things inside of your code, whether you're
[00:11:28] searching by hand or you want to write a little script that tries to find all the emphasis,
[00:11:32] right? Or all the underlines. If you do too much artistic expression, you get in trouble. So I make
[00:11:37] that big case when I talk about basic markdown, but I'm repeating it more than necessary now
[00:11:42] because it's so important. It is so important that you learn to just limit yourself. You don't need
[00:11:49] extra stuff. And there's one thing we do in technology. It is create lots of unnecessary
[00:11:54] extra stuff. We over-engineer everything. I think HTML itself was over-engineering. We know that
[00:12:00] because markdown emerged later because it was produced by writers who weren't engineers and
[00:12:05] they did a really great job of that. So anyway, basic markdown, learn it. It's simple. You can
[00:12:10] learn it in 20, 30 minutes. You can start writing in it immediately with any text editor that you
[00:12:14] want. But I do have a video on different text editors. I personally, of course, I use Vim on
[00:12:19] the terminal, which I think everybody should learn as a technologist, but that's maybe not in your
[00:12:23] power right now. So you can use VS Code or whatever. And okay, next, common marks. So common
[00:12:30] Mark, we're not going to talk about, I have a listing to it here, but I'll never make a video
[00:12:33] on it because there's really no need. Common Mark is the output of the effort of JGM who created
[00:12:39] Pandoc. He rallied the troops. He got GitHub and GitLab and Reddit and everybody to come together
[00:12:46] and say, let's do this. What is standard here? Because everybody was doing their own thing. In
[00:12:52] fact, GitHub's markdown is standardized now. It's actually called GFM, GitHub flavored markdown.
[00:12:59] and there's some disastrously bad things in it.
[00:13:02] I mean, they're so bad.
[00:13:03] They're so poorly designed, table specifically.
[00:13:06] And then there's like some really amazing things
[00:13:08] that they brought, like code fences and stuff.
[00:13:10] And so, you know, JGM kind of took it up.
[00:13:12] And if you want to read all about this, by the way,
[00:13:14] you can go join the Pandoc mailing list where,
[00:13:18] I mean, they're still old school, you know,
[00:13:19] and they use, believe it or not,
[00:13:21] mailing lists are still a thing.
[00:13:22] Not everybody uses Reddit, you know.
[00:13:24] There's still a lot of people who use,
[00:13:25] really important people who use mailing lists.
[00:13:28] You might want to look for that
[00:13:28] if you want to follow that. So the CommonMark effort is still ongoing. In fact, they're about
[00:13:33] to, I think they're about to vote on whether attributes should be added to CommonMark. Oh my
[00:13:37] God, I hope they are. They're so cool. You'll see me using them all over the place and I'm going to
[00:13:41] talk about them in the Pandoc Lite Markdown video, but you're going to have to wait till then to hear
[00:13:45] me talk about them. So the third thing is Pandoc itself. And so Pandoc is an application, but it is
[00:13:55] also been used uh by many many academics to make primarily academic writing and so it has grown
[00:14:03] into this extremely powerful hands down the most powerful markdown on the planet in fact it's the
[00:14:10] only as far as i know it's the first uh markdown and continues to be the most substantial markdown
[00:14:16] that allows you to use math notation that's latex l-a-t-e-x and if you don't know what that is
[00:14:22] you probably read a book that was written in latex by somebody who had to learn it in order
[00:14:26] to make the book generally textbooks are written in this in this standardized type facing language
[00:14:32] uh primarily for producing producing books but not always just that and so math notation has
[00:14:39] taken on uh latex as the standard syntax for math obviously you can't write complex mathematical
[00:14:46] notation uh and yeah if you're wrestling with latex you don't you don't want that unless you
[00:14:52] need it right but i tell you what if you want it when you need it you really need it because how do
[00:14:57] you come how do you represent complex scientific notation uh with text i mean really how do you do
[00:15:03] that so thankfully uh i think it's it was is it bluth what's his name kuth kuth uh i forget this
[00:15:10] donald i think it's donald i forget his name but the guy who invented latex is an academic who's
[00:15:14] a really amazing human being uh fun personality for you to study by the way but anyway so so here
[00:15:22] you go uh there's also yeah there's now music notation thank god donald knuth yes i'm pretty
[00:15:28] sure that's him um so he he invented this this way of capturing any uh typographical sorts of thing
[00:15:34] and so you know as knowledge has to be captured there has to become a text-based syntax to capture
[00:15:41] that. Otherwise, it can't go into a file. I mean, it's fine to have binary stuff, right? But how do
[00:15:45] you how do you represent that? How do you save that for posterity as file? So math notation has
[00:15:50] come to be has come to be captured in LaTeX, which Pandoc fully supports. There's another thing
[00:15:56] called MathJax. It's just an extension of all of that. So again, I'm making the case for why
[00:16:02] use Pandoc. Pandoc provides the maximum power and flexibility. I'm not talking about just a tool.
[00:16:07] I'm talking about what's Pandoc Markdown. So Pandoc Markdown is specifically JGM's initiative.
[00:16:15] So we're talking about the guy who brought everybody to the table and then has also made
[00:16:20] his own for his own purposes. Last time I checked, he was still a philosophy professor. So he's using
[00:16:26] this. This is what's so great. He actually created a tool to solve a need that he had. Every time
[00:16:32] that ever happens, it's always better. Scratch your own itch, right? And this is a fantastic
[00:16:36] tool it is so good and something as simple as this so let me give you an example this thing
[00:16:41] you're reading right here this is a table and if you know about get a flavored markdown you know
[00:16:45] already that this is much much simpler all it does is have a line break in between here and it uses
[00:16:50] the position of the text inside of those lines to establish how it's going to be outlined this right
[00:16:56] here this is not common for other this is called what's called a div which is a divider it's not
[00:17:01] like an HTML div, even though it becomes a div. And this is a way to like do a call out or to
[00:17:06] separate a bit of text from the rest of the text. These are headers, etc. So you start out by
[00:17:13] learning, you know, taking 20 minutes to learn basic markdown and then always use that. Use that
[00:17:18] everywhere. And then again, I'm going to, I am such a big harper on this particular point.
[00:17:22] Progressive enhancement. Progressive enhancement. Say it with me. Progressive enhancement. Progressive
[00:17:30] enhancement means using the minimum necessary technology and complexity to get the job done.
[00:17:38] And then as more things are required or enabled or available, you add on as you go. But you design
[00:17:47] and code and engineer for the minimum and then build progressively. That is what progressive
[00:17:54] web apps are. That's what the progressive doesn't mean that somebody's progressive in their thinking.
[00:17:59] It means that it's a web app that works with a text-based browser and progressively, you know,
[00:18:07] enables and allows things as it detects other functionality in a web browser.
[00:18:11] That's what progressive means.
[00:18:13] The progressive enhancement approach should be the way you look at everything that you make in life
[00:18:17] because that's the best way to standardize.
[00:18:20] If you don't need all the crazy regular expressions and silly things in a shell script,
[00:18:25] maybe you want to write a positive shell script.
[00:18:27] But as soon as you do, you might want to reach for Bash or even Perl or Python if it needs to have really high-end,
[00:18:33] you know, thousands of lines of, you know, class-based object programming.
[00:18:37] Then, yeah, so you progressively enhance space on your needs.
[00:18:40] Don't use more than you need.
[00:18:41] And it's a big problem in our world, and it's particularly rampant in the technology world
[00:18:46] because we love to over-engineer things, and we love to create abstraction fly strips,
[00:18:51] which is Brian Kentrell's term.
[00:18:53] I love it.
[00:18:53] All right, so here we go.
[00:18:55] So we start out with basic markdown. You progressively decide, okay, I, by the way,
[00:19:00] basic markdown is common markdown and common markdown is Pandoc markdown. So they progressively
[00:19:07] are compatible with each other. Uh, camera sharpness going strong. Uh, I'm sorry about that.
[00:19:14] Uh, um, anyway, so here you go. We've got, we've got a lot of different ways of looking at this.
[00:19:20] um and this is so this is the markdown that you can go ahead and look at uh and you can give that
[00:19:27] a shot as you go um if that is not what you want to do if you want to stick with restructured text
[00:19:33] that's fine it's your choice you're the boss of you uh but i'm telling you that this is by far
[00:19:39] the standard so now you know what markdown is why you want to use it and you know maybe about
[00:19:44] progressively enhancing your markdown and using more like if you need math right you have to use
[00:19:48] Pandarch. There's no other way. So, you know, and how to add those things on. Hopefully this has been
[00:19:52] a good introduction to Markdown and what to use and how to go about learning the next thing. If
[00:19:56] you want to know what to learn next, go learn about basic Markdown and go learn about Markdown
[00:20:03] editors. And those are two separate videos you can find here. Thanks. And Mark.
