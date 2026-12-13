# Basic Markdown

Walks through writing basic Markdown in a consistent, compatible way, including headers, emphasis, lists, links, images, hard line breaks, code fences and block quotes. Explains why to avoid inconsistent syntax variations and how Pandoc Markdown can add features such as image attributes and tables when needed.

The most important technical language you will ever learn is also the least likely you will ever be taught: basic Markdown, the language of knowledge. Learn Markdown in the most consistent and reliable way despite the many fractured versions. Then later allow yourself to grow into Pandoc Light Markdown to progressively add power and complexity where needed. -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Introduction to basic Markdown
2:45 Problems with original Markdown and other flavors
5:21 Why consistent syntax matters
10:38 Paragraphs and line wrapping
12:06 Italics, bold, monospace and underscores
13:56 Headings and smaller documents
15:44 Links and auto-linked URLs
17:17 Images, linked images and alt text
21:08 Image sizes, HTML and portable knowledge
25:34 Keeping lists simple and compatible
28:12 Numbered lists
29:34 Horizontal rules and YAML sections
32:46 Hard line breaks
34:51 Code fences and language identifiers
37:10 Syntax highlighting and accessibility
39:46 Nested code fences and consistency
44:51 Block quotes
46:45 Pandoc tables
50:37 Reference links
53:55 Wrap-up and related videos

`#markdown #pandoc #documentation #commonmark #technicalwriting #beginners`

## Category

Education

## Transcription

[00:00:00] All right. Welcome to rwx.gg to rwxrob live. Today, I'm going to cover the basic markdown.
[00:00:08] So it's a little bit of a boost to get you going on how to write markdown, specifically basic
[00:00:13] markdown. We won't be going over, clapping your hands, we won't be going over how to make markdown
[00:00:21] like in general. We're just going to, all the different markdowns, we're just going to dive
[00:00:26] right into basic markdown. There is another video about all of the markdowns. What is markdown? Why
[00:00:33] you should use it and why I think it's the most important, frankly, the most important language
[00:00:39] you'll ever learn to write because it's the most sustainable long-term language to capture all of
[00:00:46] your knowledge. And so, yeah, so that is a, that'll come. So today, for right now, we're just
[00:00:54] going to do basic markdown what does that mean uh okay so goodbye fish for now uh cd back into
[00:01:02] the readme directory uh so if you want to follow along uh rwx.gg slash lang slash md slash basic
[00:01:14] uh there is a shortcut for that i don't remember right now um but that will get you to the to the
[00:01:20] readme file, I'm going to be working in the terminal. So the content you'll see me using
[00:01:26] is, you know, actual basic Markdown. It's actually Pandoc Markdown. That's why you see this YML
[00:01:33] stuff up here. I'll cover that in a different video. And I'm using a couple little conveniences
[00:01:40] of Pandoc, such as links that don't need, you know, actual links in them or something like that.
[00:01:46] But as you can see, right off the bat, Markdown is readable.
[00:01:50] It's readable as text.
[00:01:52] You're like, well, what's going on with these ones and everything?
[00:01:54] Well, never fear.
[00:01:55] We're going to cover all of that.
[00:01:56] And I'll justify why I think you should do it that way.
[00:02:00] All right.
[00:02:01] So let's scroll down.
[00:02:03] First of all, when you write Markdown, everything is a block.
[00:02:06] And so just remember that pretty much everything we talk about that's block-ish, paragraphs
[00:02:13] and things like that.
[00:02:15] You always have to have a blank line between and I'm mentioning this now because I've taught this before and people
[00:02:21] forget this and they cram everything together like this and
[00:02:24] No, just no, it doesn't work. My syntax hider doesn't like it all that stuff. All right
[00:02:29] By the way, we'll talk about how to get your vim to show these really pretty colors
[00:02:35] I made a I extended the vim pendog plugin
[00:02:38] So that actually does things like smart quotes and stuff like that
[00:02:41] I'll talk about that in a separate boost for you to use that
[00:02:45] okay so paragraphs uh so just use original no do not under any circumstances use the original mark
[00:02:55] sound that john gruber described uh that is bad advice that is really bad advice and i'm glad
[00:03:01] somebody out there had the guts to say that uh there are so many things wrong with the original
[00:03:07] markdown that it would take me a full hour just to document all of the problems with the original
[00:03:13] markdown by the way if you actually want to look up all of those problems go read go search for
[00:03:20] something called um github and git lab are not standard markdown okay so this is i'm glad you
[00:03:28] guys are bringing this up because these are really really common misconceptions so for example um
[00:03:35] let's so first of all if you want to read about why that is you can of course read this material
[00:03:40] I'll talk about it. And I've actually tried to put little callouts every time there's a specific
[00:03:44] question about that and there's an FAQ at the bottom. But the fundamental reason that you want
[00:03:50] to use basic markdown is because, two reasons really, you want to eliminate the possible
[00:03:59] problems that exist in the basic markdown and every other flavor of markdown that has come up
[00:04:06] since then, including GitHub.
[00:04:07] GitHub has, in many ways, destroyed Markdown
[00:04:10] by adding things that suck.
[00:04:12] And making changes, particularly the underscores.
[00:04:17] There's a couple of things they did
[00:04:18] that were really valuable that we'll go forward and show you.
[00:04:21] And the second reason that you want to use a basic Markdown
[00:04:25] is for compatibility and consistency.
[00:04:28] And I cannot stress this enough.
[00:04:31] If you try to go search for, I mean, the first hit
[00:04:35] that'll come up from any common markdown
[00:04:37] or markdown tutorial will be full of,
[00:04:40] well, you can do it this way or this way
[00:04:41] or this way or this way or this way or this way.
[00:04:43] Don't do that.
[00:04:45] Just don't, don't do that.
[00:04:47] You'll get so much cognitive overhead.
[00:04:49] You'll never remember it right.
[00:04:51] You'll end up doing something
[00:04:52] that you think is supported everywhere and it's not.
[00:04:55] And you'll get surprised
[00:04:56] 'cause Discord won't do it that way
[00:04:57] or 'cause Reddit does it in a different way
[00:04:59] or because I'm telling you,
[00:05:01] I've been writing in markdown for more than eight years
[00:05:04] And the experience that I've had over that time,
[00:05:07] finding all of the incompatibilities and inconsistencies
[00:05:10] have caused me to make this guide
[00:05:13] because this is the least amount of cognitive overhead,
[00:05:16] the least amount of trouble you have to go through,
[00:05:18] and it has the most consistency.
[00:05:21] And I'm going to make a case for consistency
[00:05:22] before I get into this.
[00:05:23] I'll be repeating references to this stuff later
[00:05:25] throughout the whole syntax thing.
[00:05:27] But you want consistency.
[00:05:29] So the original markdown allowed you
[00:05:31] to literally display a horizontal rule using any number of infinite styles. Don't do that. Settle on
[00:05:40] one. If maybe you don't like my four dashes, fine. Whatever you do, settle on one. Why? Because then
[00:05:47] when you shell script it, for example, like this, for example, there's like two different ways to
[00:05:51] do headers. But if you actually did it decently, you can actually grip all the headers out of your
[00:05:58] page by just doing a simple grep like that. See all those headers? There's all the headers.
[00:06:04] All right. Now, if I had used ATX headers, which we'll talk about later, I couldn't do that. Why?
[00:06:11] Because it's inconsistent. You don't want 10 ways to do a header. You don't want an infinite number
[00:06:17] of ways to do a code block. And not just so that you can find them through your code so that your
[00:06:22] code gets simpler, so other people can code to it. And if you're interested in that, I'm actually
[00:06:27] making, I'm actually writing a Peg Pandoc Lite parser using pest.rs in Rust. And if you want to
[00:06:36] watch that, I'll be doing that on stream. And I am codifying Pandoc Lite, which is basic markdown
[00:06:44] plus a little bit more. I cannot advocate for you to use this more because it's so important.
[00:06:50] All right. So here we go. We're going to go ahead and show you why. I'll be talking about
[00:06:56] consistency as we go through, but I just really want to make, there are lots and lots of Markdown
[00:07:01] editors. We will not be talking on Markdown editors today. The only Markdown editor I
[00:07:07] officially recommend is Vim with, but there are a lot of other editors out there. Any of the
[00:07:13] editors, by the way, that are out there, almost all of them will support basic Markdown. So you
[00:07:19] just have to, but that also lets you do other things. So for example, one of the most deadly
[00:07:23] things that a markdown editor will do is do auto numbering of ordered lists. And we're going to get
[00:07:30] to that. Don't do it because then when somebody else goes to edit your document, they're going to
[00:07:35] have the horrible task of renumbering that list rather than just renumbering it automatically.
[00:07:40] Okay, so let's keep going. So I'm going to jump back here, but I think it's, I'm glad you guys
[00:07:45] asked those questions because so many people think, oh, this is easy. No problem here. And there's
[00:07:50] actually a lot of problems and you know what you might not think it's a big deal but anybody who's
[00:07:54] been watching me on my over the over the shoulder streams like you know will notice that i spend a
[00:07:59] significant amount of time editing markdown and if you do not have a consistent you're going to end
[00:08:04] up with thousands and thousands of lines of knowledge source over time in a knowledge base
[00:08:09] and if you do not arrive at a consistent format early on in the process you will want to shoot
[00:08:15] yourself later. So I'm just, I've gone through the experience on this so much. I cannot tell you
[00:08:20] how, how strongly I feel about this. Okay. So, and let's keep going. Type 4 is awesome.
[00:08:27] We'll talk about the tools. We're not going to, we're not going to talk about tools here. And by
[00:08:31] the way, I noticed that a lot of you are like jumping for the tool. Where's the tool? Where's
[00:08:36] the tool? Tools are what got us into this mess. Okay. So don't think about your knowledge as,
[00:08:43] what tools are out there. Think of the knowledge based on what is the most sustainable format and
[00:08:49] what is the most sustainable syntax for my knowledge, and then start looking for tools.
[00:08:54] Don't go looking for the tools first. That's what got us into this internet problem in the first
[00:09:00] place. That's what caused the browser wars of the 90s because somebody decided to extend HTML and do
[00:09:06] it a different way, the same way we see people extending Markdown. Just agree on a format.
[00:09:11] Your best editor right now is Notepad, for God's sake, if you're on Windows.
[00:09:17] Stick with something simple for now.
[00:09:20] Do not trust the tools.
[00:09:21] Learn the format.
[00:09:22] This is the most important language you're ever going to learn, so learn it now.
[00:09:26] And it takes only about 20 minutes if you don't have Mr. Rob ranting in front of you.
[00:09:29] It really only takes about 20 minutes.
[00:09:32] Yeah, use Nano, use FIM, use whatever.
[00:09:35] Just don't think about editors right now.
[00:09:38] I promise you we'll cover editors, but I want to make sure you get the format down first.
[00:09:41] All right, so let's do this.
[00:09:43] Let's open up, let's see, lang, I got rid of it, md, so rdbx.gg slash lang slash md if you
[00:09:51] want to go follow along, and then I'll be opening the readme.md file.
[00:09:55] Okay, so first things first, markdown, paragraphs, I have to kind of regroup here.
[00:10:01] Oops, I opened the wrong one.
[00:10:02] So that's the main, that's the one about markdown in general.
[00:10:07] basic is one of three markdowns that I document on here. Basic, Common, and Pandoc Light.
[00:10:13] There's Pandoc Light, and there's Pandoc Full, and I'll probably refer to Pandoc Full for the
[00:10:20] editors out there. Ed is a great editor. You can use Ed to make markdown if you want. So Lang, MD,
[00:10:27] and then Basic. Okay, so people laugh about Ed. It's actually a very valid editor for pen testing
[00:10:33] right now still when you don't have a vi full terminal so anyway paragraphs paragraphs a
[00:10:38] paragraph is just a long big long single line of text followed by a blank uh to move around the
[00:10:43] paragraphs you just have to copy so this is why i have to tell you something this is one that i
[00:10:48] actually changed on i was writing in markdown and you know way probably 10 years ago when it first
[00:10:54] came out um and uh back then i would have done this you guys know what this is right so back in
[00:11:01] the old days, this is what I would have done. See this? See how all the lines are wrapped? They're
[00:11:04] all on an individual line. Well, what happens when you start using a pane? Ooh, you see what just
[00:11:09] happened there? Not pretty, right? Not pretty. So if I, so the modern way to do this, all editors,
[00:11:16] all modern editors will, you know, they are, don't have any problem making it into one big long line.
[00:11:24] I'm using capital J to join all those. And I mean, I could have done it another way, but so then you
[00:11:29] get wrapping that works. Okay. So just use a big, long blank line. And not only that, but watch how
[00:11:35] easy it is to move stuff around, right? I don't have to do section selects. I can just DD on VI.
[00:11:40] It's just so much easier. So make your paragraphs one big line and then, uh, put, you know, of course
[00:11:48] the blank spaces around there. All right. Um, uh, it's funny. Long-time advocate for 80 character
[00:11:53] lines. Linus Horwald's actually changed his mind on that. You can follow the link on that. That was
[00:11:56] relatively recently this like within the last week or two yeah so it's pretty interesting he's
[00:12:01] like no it's modern terminals you can use a lot more uh so here's i wrote a little example of
[00:12:06] wrapping here just to show you what i just showed you already uh okay so formatting you probably
[00:12:11] already saw this but um so one star for italics okay two stars for bold three stars for bold
[00:12:21] italics. That's it. Now, you guys will probably know you can use underscores and all kinds of
[00:12:26] stuff. Don't use underscores. I cannot emphasize enough how screwed up underscores will be because
[00:12:35] you'll go to emphasize something and it will have an underscore in the title somewhere and it will
[00:12:40] screw it up. All right. It's very rare to have a star in something. So it's and this is actually
[00:12:48] such a big problem that GitHub decided to change the behavior of underscores in one particular
[00:12:54] case if it doesn't have spaces around it, which is not markdown. That's not the standard. So
[00:12:59] there's like so many different implementations of it because underscores are so problematic.
[00:13:02] Just drop them completely. There's no formatting tool that needs them or requires them.
[00:13:08] So just use the star. Yeah, but Discord does. Yes. So that's another example.
[00:13:15] okay so we have the three so just one two and three stars not hard to remember right uh easy
[00:13:21] to find and again because these stars are in side of of paragraphs and stuff you don't have a risk
[00:13:29] of mixing them up with with um list items which we'll talk about in a bit people ask well what's
[00:13:34] up with the stars for line items too okay back ticks back ticks for monospaced uh sometimes
[00:13:40] called code or preformatted. This is really cool. When it gets implemented, it actually shows you
[00:13:45] what it, what it, in HTML. Another thing that's really great about Pandoc, about basic markdown
[00:13:50] and Pandoc is that it doesn't depend on HTML. Okay. So what about underscores? There is me big
[00:13:56] talk about underscores. I'm going to skip that. Headings. Okay. This is one of those cases where
[00:14:01] you have two options. I showed that already, but just use one hashtag for level one, two for level
[00:14:06] to, and so on. Really think about how you're managing your knowledge if you have more than
[00:14:13] three or four level of heading. Usually, if you've got a document with that many headers,
[00:14:18] in my opinion, you should be breaking that down and factoring it into separate knowledge nodes
[00:14:25] that are of a more finite size so they can be aggregated later. That's a part of a much larger
[00:14:31] discussion about the Read Me World exchange. I won't get into it here, but almost always,
[00:14:37] if you have more than three or four headers, you have too much stuff in a single thing.
[00:14:42] I also, this is something we're going to get to later. I'm going to show you how I don't believe
[00:14:48] in using more than a... Okay, so this is hard to explain. There should only be one level one
[00:14:57] header in any document and that's an SEO thing. People violate that all the time,
[00:15:01] But just if you do that, if you do that one thing that will force you to, you know, keep your
[00:15:06] knowledge concise and factored properly so that you don't have this big, massive document.
[00:15:13] I mean, unless you want a big, massive document, think about factoring your knowledge out into
[00:15:17] smaller pieces is that you can later patch them together in whatever way you want. You can
[00:15:22] aggregate them just like source code. And you don't, you know, so if you want a book with certain
[00:15:26] chapters, you can do that. If you decide on one massive document that has particular titles and
[00:15:33] stuff like that, then you can't break it up. So let me just say that. So here we go. There's a
[00:15:39] little, this is a little sneak peek here. These things are Pandoc callouts, which I will not talk
[00:15:44] about right now, but as we keep going forward, they're pretty dang cool. Links and hyperlinks.
[00:15:51] Okay, so there's three forms of links and hyperlinks.
[00:15:54] I kind of categorize them.
[00:15:56] You have words, you have URLs, and you have images.
[00:15:58] So words.
[00:15:59] Hyperlinking words is pretty easy.
[00:16:01] All you do is you just wrap the words in like this in brackets.
[00:16:05] And with an immediate parenthesis pair, you put the link inside.
[00:16:12] And that's just an HTTP web link.
[00:16:14] It can be a local link as it is here.
[00:16:17] It can be a long link like it is here.
[00:16:19] You get the point.
[00:16:21] automated, auto-linked URLs. Okay. So auto-linked URLs, according to the original markdown
[00:16:28] specification, which you can't even call a specification. John Gruber wouldn't even get
[00:16:32] involved in the specification because he's like, guys, you guys are freaking out. So angle brackets
[00:16:38] and otherwise known as, you know, less than or greater than around full URLs or anything you
[00:16:44] want linked. Never omit the angle brackets. I don't care if GitLab says or GitHub says you can
[00:16:49] omit them, never omit the angle brackets. Just don't because there's so many things that don't
[00:16:55] support them. Plus, there are situations where you want to link like a mail to or a phone or
[00:17:00] something like that. And those things have to have angle brackets anyway. Just put angle brackets
[00:17:05] around it. Your syntax highlighter will be happy. Everybody will be happy. You won't ever be
[00:17:09] disappointed. Okay. Those are called pointy boys. Is that what you call them? Angle brackets was a
[00:17:17] one for me. I learned that about two years ago. Okay. So images, we're getting to image links,
[00:17:23] by the way, image links are the most complicated thing in all of basic markdown. This is a,
[00:17:28] this is an image. So an image is a link just, you know, surround the, except for having link text
[00:17:35] here. In fact, you can test this. If you take, if you remove the, if you remove the exclamation
[00:17:40] point at the front, you can check your links to see if they work because the text that is in here
[00:17:46] will actually also, if you click on it, it will link to the picture and the picture will open up.
[00:17:52] So if you were going to link to a picture, you could do that. But if you put the exclamation
[00:17:57] point in front that says embed it, which makes it instead of making it a link to the thing,
[00:18:02] it actually includes the picture right there. I'm trying really hard to avoid HTML terminology
[00:18:07] because one of the best things about basic markdown and pound doc markdown
[00:18:11] is that it is not web specific and i i cannot emphasize that enough you can actually write an
[00:18:17] entire textbook that's using markdown and these links and image embeds and stuff will be rendered
[00:18:23] in latex or whatever rather than html so the the wise people on the part on the pandoc project
[00:18:30] decided to remove the html centric nature and focus of the original markdown which was a pearl
[00:18:38] script to you know convert this into html and in in order to make pandoc which is you know the
[00:18:44] world's most universal document converter and so basic markdown and pandoc light markdown and all
[00:18:51] the panda markdown are are not html dependent okay so back here we go so here's actually one
[00:18:56] that's referencing an image as you notice here i left out the content of the stuff between the
[00:19:01] brackets uh that's because this image doesn't have particular significance so i don't it doesn't need
[00:19:07] alt text if you know anything about about html but anything really alt text is the text that appears
[00:19:14] when you hover over the picture or directly underneath the picture if it's a figure and it
[00:19:20] will you know give an explanation about what that is if you're using a text-based browser or if
[00:19:24] you're blind and you need you know you want read it to you what that thing is never omit your alt
[00:19:30] text unless it is truly an image that has no bearing on the content value uh it's really
[00:19:36] important that you do that for accessibility. If you don't you know you're a bad person because
[00:19:42] you're making content that can't be viewed by people who have visual handicaps and that's just
[00:19:47] not cool. So you might even get sued for it like Pizza Hut. So here we go. If you want to actually
[00:19:53] link one of these things and you can see that this is a link if you break it up into its pieces.
[00:20:01] so here we go we have images are just links with an exclamation point in front yes so and linked
[00:20:08] images are just images with links around them so i know it's hard to see as i said this is the most
[00:20:15] complicated syntax you'll ever see in basic markdown it has a bracket you can actually see
[00:20:21] here if i help out a little bit you can see that this stuff inside of here is just an image
[00:20:27] right? But the image is surrounded by a link, okay? And that makes you have a link. Now, in this
[00:20:33] particular case, here's the one you should probably look at. This is an actual example of it. This is
[00:20:38] me using a link. And then I also have put an attribute, which is a Pandoc thing, which is one
[00:20:44] of the most amazing things that Pandoc introduced. It's now a submission for the Common Mark Standards.
[00:20:50] Thank God, it's so cool. We'll talk about that during Pandoc Lite. If you want to see what
[00:20:54] what these call-outs are and these attributes are,
[00:20:57] those are two of the very specific things
[00:20:59] in Pandog Lite that I'll talk about in a separate video.
[00:21:02] All right, so here we have another list.
[00:21:05] Okay, so list in general, save yourself some time.
[00:21:08] What's the image about the image size?
[00:21:12] Image size is inferred.
[00:21:13] This is, there's no way to put the image size in there.
[00:21:18] If you want to put the image size in there and you care,
[00:21:20] First of all, image size is a very HTML specific thing.
[00:21:25] If you do want to provide the size for the images,
[00:21:28] you can do it with Pandoc Lite and Pandoc Full Markdown
[00:21:32] by adding an attribute.
[00:21:34] So you can add an attribute that specifies the size
[00:21:37] if you wish to do so.
[00:21:38] So that's a good question.
[00:21:39] I'm glad you asked that.
[00:21:40] But that is not this properly escape entities.
[00:21:44] Yes.
[00:21:44] In fact, we're jumping ahead again with Pandoc Lite.
[00:21:49] You can escape anything with a backtick.
[00:21:51] And in fact, everything that needs to be escaped with a backtick,
[00:21:54] Pandoc adds that.
[00:21:55] Pandoc and CommonMark both standardized on that
[00:21:58] because it is a disastrous fail in Markdown
[00:22:01] because it's not standardized about how you escape things, right?
[00:22:05] And you can always put HTML into a Markdown file,
[00:22:09] but you never, ever, ever should.
[00:22:12] In fact, doing so is such a bad idea.
[00:22:16] You almost always do not need to put HTML inside of your Markdown file, particularly styles.
[00:22:23] Styles have no business being anywhere inside a Markdown file because they can easily be linked in and be in a separate file.
[00:22:30] There is an edge case where you might want to embed view components or something like that.
[00:22:37] But I'm going to make a strong case for separating your applications, your web applications, which are awesome, from your knowledge.
[00:22:44] If you start integrating your knowledge and your applications, you end up with JSX, which
[00:22:49] is a horrible disaster.
[00:22:51] It's ruined our World Wide Web.
[00:22:53] And in fact, there's all kinds of people on big sites, Wired Magazine, everything that
[00:22:58] are now writing about, well, maybe React's not as good as we should have thought for
[00:23:01] the web, you know, despite all of the problems.
[00:23:04] They're like, they're starting.
[00:23:05] It's funny because it's the same kind of tone that these people are writing about who started
[00:23:09] to question CoffeeScript before it got completely abandoned.
[00:23:12] So what's happening is when people put HTML inside of their knowledge, they permanently marry the
[00:23:19] knowledge to HTML forever. And JSX and React is even worse because, you know, it's worse because
[00:23:29] you cannot separate the knowledge from the application anymore. And now you're forever
[00:23:33] dependent on a particular technology. And we know about web technologies, how long they live, right?
[00:23:38] So what I'm trying to tell you is the best part about basic markdown and Pandoc markdown
[00:23:45] is that it is not specifically tied to any rendering format.
[00:23:50] And it's so important that you think about your knowledge that way because you don't
[00:23:55] want to create a knowledge base that's specific.
[00:23:58] I mean, think about Gutenberg project.
[00:23:59] What if it had done the same thing?
[00:24:01] You don't want those dependencies.
[00:24:02] You want to stay as independent as possible.
[00:24:05] However, if you know, I've done this before, particularly in education, if you know that
[00:24:10] your markdown is going to be okay to have an HTML component in it because it's going
[00:24:16] to be, you know, maybe there's a view component.
[00:24:18] This is why I love you, by the way.
[00:24:19] The reason I love you so much is because it's progressive.
[00:24:21] So I can add a component to my markdown page that is not dependent on, you know, the content
[00:24:29] is not dependent on the little widget, right?
[00:24:31] The widget is an extra.
[00:24:32] It's an extra.
[00:24:33] There's like a picture of the table or there, for example, maybe I have a table full of values,
[00:24:37] right? And so I progressively add on a view press widget or even a straight up JavaScript widget.
[00:24:42] And I can even write the HTML in Markdown because that's allowed, but everybody knows that won't be
[00:24:48] rendered when it goes to a textbook and it won't be rendered when it goes over here to a PDF,
[00:24:52] but it will allow some interactivity in the HTML rendering of it that does not affect the content.
[00:24:59] and that's really important and when you even when you look at images you should never depend
[00:25:04] on an image for the full communication if you can help it because you have people that are going to
[00:25:08] be consuming your content who cannot read because they can't i mean they can't look at your images
[00:25:13] so you know think about your knowledge that you're putting out there and i'm i know i'm kind of
[00:25:17] triggered on this topic because i feel so strongly about it we are ruining our world wide web with
[00:25:24] stuff that people cannot consume because we're not thinking about all the possible ways that
[00:25:29] that content might be consumed in the future. And so let me keep going. So list, you know,
[00:25:34] put a thumbtack in that little rant and let's go more forward. So lists. All right. So lists,
[00:25:41] let's look at lists here. So again, consistency. So what do we got with consistency about lists?
[00:25:51] There are so many ways to do lists. And this is one of the things I will say, the indulgences I
[00:25:57] allow myself to do when i'm making pandoc content uh you know which would mean this so just know
[00:26:04] use stars okay so and frankly you should really ask yourself do i want uh you know a list
[00:26:12] out here my list getting kind of hairy out here right uh so i do want to say that i mean i've
[00:26:21] actually thought about changing this particular section because i'm so on the fence on this
[00:26:26] particular point. So the way lists work, the full lists work is that you can have like a single one
[00:26:33] and it can use, you can use stars. I might even change it right now. Well, no, I'm not, I'm not
[00:26:39] going to change it. Okay. So, and this is why, because consistency. Okay. So this is basic
[00:26:44] markdown. And the reason I even have it as a single level is because blogging platforms like
[00:26:49] medium don't even let you have more than one level of list. And if you, if you follow these
[00:26:54] compat I used to blog on medium I don't anymore because of the paywall but when I used to blog on
[00:26:59] medium I could literally go to any web browser and copy and paste my whole page with a with a mouse
[00:27:04] and paste it into medium and it just worked why because I didn't go for more than one level of
[00:27:11] outline list of one level of list like this it worked right so again basic markdown puts
[00:27:18] compatibility uh above everything else and and so that means you know stick with stars for your
[00:27:24] lists try to keep yourself down to one bulleted list you can usually communicate the same thing
[00:27:29] by breaking out your your list into two parts and having two you know first level lists however you
[00:27:36] see i already i mean when you start writing you know larger content you're going to want to have
[00:27:42] outlines and things like that and so that's going to kind of creep in there and encourage you to
[00:27:46] watch the pandoc light um where i talk about that where you know at that point it's kind of time to
[00:27:50] allow yourself more flexibility because as soon as you buy it off on Pandoc, you're already writing
[00:27:54] off Medium and everything else because you're using things that aren't supported there, but you're
[00:27:59] doing it for a greater good, which is you're going to be making books and Kindle and EPUB and
[00:28:06] knowledge apps that are searchable. So anyway, that's my feeling on that. Let's go down to list
[00:28:12] again. Using the number lists, just use One Dot for this. One Dot is the original. It's the only
[00:28:19] one supported by the original markdown. There's lots of variations on this. Pandoc has, this is
[00:28:25] one area where I have a really hard time because Pandoc has got an infinite number of expressing
[00:28:31] these. If you're a restructured text fan, by the way, they also allow pound signs. Pandoc Lite
[00:28:37] allows pound signs, so just keep that in mind. In fact, as I've been going through it, and it's kind
[00:28:42] of a plug for the Pandoc Lite video that's to come, there are a lot of things that Pandoc has
[00:28:48] added that are specifically to support restructured text. You can almost translate verbatim a
[00:28:55] restructured document into Pandoc Markdown. Almost. There's a few things you have to change. So if
[00:29:00] you've done that. All right. So then we have the reason that you want to use one dot instead of
[00:29:05] one, two, three, four is this. All of a sudden, what if JavaScript is the most important, right?
[00:29:09] I didn't have to just do a bunch of renumbering. I didn't have to write a Vim filter to renumber
[00:29:13] it. I didn't have to use an editor that uses that. I can still manage the whole thing. Now,
[00:29:18] I still might have to count them, in which case I can just send them to WC and count how many I
[00:29:21] have. I have five of them. Okay. You see that by the way? WC. I use a VI exclamation point on a
[00:29:28] magic wand to count those by sending those lines to WC and counting them. So counting is a problem
[00:29:34] for you because you have a lot of them. You can always do something like that. All right. Separators.
[00:29:39] Now this is, they're also called horizontal rules. Context separators. There's lots of them.
[00:29:48] I personally think that three dashes is the way to do this.
[00:29:53] I'm sorry, four dashes.
[00:29:55] Why four dashes?
[00:29:57] Four dashes because up here, three dashes is the YML standard that has been so stable
[00:30:04] it hasn't changed in almost 10 years.
[00:30:06] And they are not changing that.
[00:30:07] So three dashes, by the way, three dashes are for YAML text.
[00:30:12] It always has to appear at the top, of course.
[00:30:14] But there's nothing that says YAML sections can't appear anywhere in the document.
[00:30:18] And in fact, Pandoc allows you to mix your YAML throughout your markdown document.
[00:30:23] And that is why you do not want to mess with the horizontal rule dashes and just stick with those.
[00:30:31] It is also true that you can have stars and you can squiggles.
[00:30:35] You can do all kinds of things for separators.
[00:30:36] Just don't.
[00:30:37] Why would you ever do that?
[00:30:39] You can't.
[00:30:39] You see how I just found mine by searching for four dashes?
[00:30:42] If you're not consistent, you're going to have all kinds of things you're going to have to search for,
[00:30:46] let alone like keep them, you know, rep them out or something like that.
[00:30:50] So just stick with four dashes. You'll be happy.
[00:30:53] That's a little more.
[00:30:54] I mean, there is an argument to be made to not use dashes at all.
[00:30:59] And I have toyed with that idea because I know.
[00:31:04] But the problem is that I think Reddit, I can't remember which one it is.
[00:31:08] it's red air slack but one of the tools out there only allows dashes to be used for line separators
[00:31:13] they can't remember which one it is i'll have to go look it up but so that was why i kept the
[00:31:17] dashes otherwise uh i would you know in order to make it so distinct i would i would go with
[00:31:23] something else um but and i i don't want to go with dots because you know dots i've thought about
[00:31:30] doing like with a space between but then there's systems that don't like that just so i don't know
[00:31:35] my best, my, the thing I've put in all throughout my knowledge base is four dashes. Uh, and I
[00:31:40] suggest that if you, if anybody has, um, uh, another, another idea, they have three dashes
[00:31:45] of YAML for it, four dashes is HR. That is, that is my, my, my current recommendation for basic.
[00:31:52] Um, until I come up with a better one and I haven't, no one, if you, if I'm open to input
[00:31:57] on that particular point, four dashes for consistency, hard returns. So hard returns are
[00:32:03] really really controversial uh well the reason that i wouldn't lose three three of those because
[00:32:09] i'm more the problem student doctor the problem is is that three three uh stars uh three stars is
[00:32:16] almost always going to be um a list right it's gonna you're gonna find three stars all throughout
[00:32:24] because you're gonna have emphasis plus you know so bold italic kind of stuff so i don't like stars
[00:32:30] for that kind of thing uh but if you guys have any more suggestions i mean three underscores maybe
[00:32:34] that's the thing i think three underscores would conflict with all the with all the underscore
[00:32:38] formatting problems that are already going on but i'm open to suggestions if you guys can make the
[00:32:42] case we can look at all the different thing product tools that i've looked at let's go back to hard
[00:32:46] returns so four underscores yeah so um so markdown markdown allows for this is a super duper
[00:32:56] controversial thing uh there's some people who hate this because you can't search for it reliably
[00:33:02] uh but at the end of a line if there is more than one space it will automatically hard break
[00:33:11] and the html equivalent is br right um so this is like me simulating it by showing it um and this
[00:33:19] is what it looks like when it's rendered with uh with an obfuscator uh yeah so so anyway um there
[00:33:28] you go uh vim plugin let's shows you where those are i really suggest if this is a case where i
[00:33:35] really think you do need an editor that will show you that because not seeing that you have a hard
[00:33:39] break can be annoying. There have been people who have pitched for this, which is Course in Coding,
[00:33:48] and it's been really shut down because it really messes up the readability, which is a big
[00:33:56] emphasis of the original markdown. It was really, really a big deal that the source code,
[00:34:03] the source knowledge code could be readable as well. In fact, um, some people, that's why setX
[00:34:10] headers are a thing that lets you put underlines, um, because it's, and because they wanted it to
[00:34:15] be readable. Um, so anyway, puts to put spaces between paragraphs, uh, you could, but the problem
[00:34:22] here is that if you did that, uh, that would make two solid paragraphs instead of one paragraph with
[00:34:28] a line break in it. Uh, and this kind of thing, roses are red, that kind of stuff. It makes sense
[00:34:32] do that, uh, addresses and thing. All right. So let's keep going. The Vim Pandoc plugin we talked
[00:34:38] about, uh, ligatures or the, that's what these things are where it combines different, different
[00:34:43] things to show it to you. Let's not talk about BRBR. Yeah. So, uh, all right, there we go a little
[00:34:51] bit more. So blocks, uh, blocks in the traditional sense. Now you're going to see some really weird
[00:34:56] stuff here because I'm showing you the markdown. Please don't get, uh, you know, scared. Uh, I'm
[00:35:01] to talk about what this markdown stuff is here pretty soon uh you can probably already guess that
[00:35:06] it's the extremely rare case where you have to have markdown that contains markdown code
[00:35:12] uh and so i i allow that exception in my personal approach to this because there's no other way to
[00:35:17] do it so but normally uh discord uses this everybody uses this three backticks not four
[00:35:25] not five not two accepting that thou proceedest to three five is right out right so three backticks
[00:35:34] and you could it's not an original joke by the way so uh so there you go and so this creates
[00:35:43] exactly what we had before except for it kind of indents it uh it puts it as a uh pre-formatted
[00:35:50] uh code block um but now this is where we have to give holy tactics yes we have to give this is
[00:35:58] what we have to give credit to github uh github invented code fences uh and you know rightfully so
[00:36:06] it was github right so the whole idea of creating contextual syntax in markdown came from github
[00:36:13] 100 all them as far as i know and so you know i bag on them a lot but i they really deserve
[00:36:19] credit for that because that's really revolutionary um so they put three backticks and then they uh
[00:36:26] some sort of language identifier right here which has to be immediately falling there's no space
[00:36:31] and there's massive disagreement about that across the board uh and pandoc and common mark both
[00:36:37] decided that you cannot have a space it must be the immediate first keyword after that to identify
[00:36:44] what the what the syntax of the language is and then you can you can set your renderer however
[00:36:49] you want there's there's latex renderers and stuff and people have written books using this
[00:36:53] this method now so that they can syntax highlight now that we support color in our books i don't i
[00:36:58] use black and white for everything but you know there are a lot of people who do support color
[00:37:01] in books these days for an affordable price um so that's one way to do that um so yeah and i i
[00:37:10] noted here about syntax highlighting i disable syntax highlighting because for educational
[00:37:13] applications uh you know blackboardy kind of things possibly printing out on paper you know
[00:37:18] there's like half of the world still doesn't have internet access and guess what they still use
[00:37:22] paper so my knowledge is not dependent on color uh because i want my knowledge to be somebody can
[00:37:29] print it off take it to their their classroom wherever they are and be able to still learn to
[00:37:33] code um even if they're not in in a world you know that in a country that has or an area has that
[00:37:39] so I mean just reconsider your syntax highlighting uh don't I mean I know it's pretty and everything
[00:37:45] but just don't assume people can read it you know there are people who have color blindness
[00:37:52] my stepson has color blindness uh half of the syntax styles that people pick if you pick a color
[00:37:59] for your syntax highlighting make sure that you give your users the ability to change it because
[00:38:04] there are so many people with color issues who cannot see anything but black and white and you
[00:38:12] cannot possibly anticipate every one of them. So I'm going to make a huge plug for this. This is a
[00:38:18] rampant thing on the internet. There are code samples in tiny little fonts that have massively
[00:38:23] weird different color schemes that the author liked that are directly against the original intent
[00:38:29] the creators of the world wide web who said everybody gets the same color because everybody
[00:38:35] can't be guaranteed to see the same colors and they and so in a reader mode kind of situation
[00:38:40] you really want to think about making your knowledge sources if you're writing something
[00:38:44] for a reader of some time an electroconic reader of some kind that doesn't have color support that
[00:38:50] the that the person can control and if you put syntax color in there please please provide at
[00:38:56] least three different ways for people to either turn off your syntax colors or for them to be
[00:39:02] able to see the different ones and to switch back and forth between them because if you don't you're
[00:39:08] going to be shutting your content out to a particular group of people and that's just not
[00:39:12] cool it's just not cool so yeah org mode is a disaster you shouldn't use that nor should you
[00:39:19] use emacs uh for reasons that i'll talk about in another and another thing if you want to read about
[00:39:23] it. Go to rwx.gg/stupid/emacs and you can read about that. I love Emacs, just not for most people.
[00:39:30] Okay. So here we go. Although there are other ways to write blocks. Okay. So this is a table,
[00:39:38] by the way, this little thing here is a Pandoc table. This is not included in basic markdown,
[00:39:42] but I want to show you how easy tables are. We'll get back to that when we get to that.
[00:39:46] So let's see. Okay. So I did write a little bit about the exception for markdown here.
[00:39:53] so uh an org rant on streaming uh so so tilde tilde tilde markdown and four tildes markdown
[00:40:02] uh this is i i hate that this is unclean it feels like a hack to me i wish there was a way to do
[00:40:09] this uh but very frequently you will be writing code markdown code about markdown code you'll
[00:40:15] even be writing markdown code about markdown code about markdown code which is what i'm doing right
[00:40:20] now uh in which case you have that extremely rare situation where you have to have you know something
[00:40:26] that that actually does like this and allows it to be to be viewed um it's worth noting that uh
[00:40:34] code fences in uh markdown um are allowed to be tildes uh but that's i think that's allowed in
[00:40:43] common mark and github as well uh but i just backtick the tildes are not supported in discord
[00:40:50] as far as i know uh and i don't believe reddit supports them uh so you know that you the three
[00:40:55] is three backticks um i think common mark supports tildes does anybody know out there i probably
[00:41:01] should research that but i think it does but i do know that the few times that you need to have
[00:41:06] markdown inside of markdown uh are really that's really the only exception and then and then you
[00:41:11] can just happily search out everything with 3BagTex. And let me just tell you, I'm going to
[00:41:16] make another solid case for consistency here. So let me just show you one. So if I were going to
[00:41:24] just grep out all the headers out of here, and this is, I want the markdown that I use to be
[00:41:31] easy enough to use with basic tools, not some elaborate parser. So here are all of the lines
[00:41:38] that begin with, you know, hashtag. And as you can see, there's going to be, there's the headers,
[00:41:45] there's the regular ones. But beyond that, oops, I can't type today. So beyond that, you're going to
[00:41:53] see that there are some headers that should not be there. And why are they there? Well, they're
[00:42:01] there because they are included inside of a code fence. Okay. In fact, let me just show you,
[00:42:08] just test you one if I were to that's not a comment for that kind of thing but you know if
[00:42:12] it were how about this here's some markdown I'll fix this one later but um you know actually let's
[00:42:19] do another grep grep for here so you see what it did it actually returned here is some markdown as
[00:42:26] one of the the leading you know uh items in there and it didn't block it well if you've been fancy
[00:42:36] with your code fences then you have to write a rather elaborate parser to decide that you are
[00:42:45] inside of a code fence uh yeah so uh my point is this if you stick with three dashes it's very easy
[00:42:58] it's maybe three lines of shell script to say am i inside a code fence or not and that's you know
[00:43:04] something called state in a parser uh in code fence you know it says if i have a hash beginning
[00:43:10] starting with a hashtag and not in code fence print it out that's a really easy thing to write
[00:43:17] uh in shell even right so you don't have to have an elaborate language to do the parsing
[00:43:22] if you don't stick with three backticks for your code fence or these other particular ones in my
[00:43:29] case, actually, the one that I actually use, I search for, I activate a codefence state if I
[00:43:36] have three backticks, or if I have three tildes, or if I have four tildes. So that's hard, but it's
[00:43:44] still not nearly as complicated as allowing any infinite number of either backticks or tildes.
[00:43:53] And so that consistency allows you to write really quick tools that manipulate your knowledge
[00:44:00] source.
[00:44:00] And you're going to be, I don't know if you saw me all morning, this morning on over the
[00:44:03] shoulder mode.
[00:44:04] I was like doing tons of that because I wanted to hurry and quickly reorganize the content
[00:44:09] and cut it out of this and that.
[00:44:10] So I'm just going to make a pause and make a case for that consistency.
[00:44:14] A similar, another consistency I make is I use the three, we haven't talked about Pandoc
[00:44:19] light markdown, but all these callouts that you see, these are all using three colons. You can use
[00:44:24] an unlimited number of colons according to the Pandoc light specification, and I don't. I
[00:44:29] specifically stick with three. Okay, so what tricks? No, when you went from tricks to the, oh yeah.
[00:44:39] So here you go. So let's keep going. I just take longer than I thought, but hopefully the
[00:44:45] commentary is not completely annoying. So FYI, here's my callouts. We'll talk about callouts
[00:44:51] during Pandoc Lite. Block quotes. I used to use block quotes for everything, and then I stopped.
[00:44:56] Because why? Because they're so annoying. You have to put a greater than sign in front of every
[00:45:02] single line. So this is how you do it, by the way. Here is an example of one that actually appears.
[00:45:08] This is how you would do multiple lines. But you can already tell how annoying this gets when you
[00:45:15] try to edit this thing, right? So unless you have really good wrapping setup and everything and
[00:45:19] like that, even then it breaks because it's marked out. It's not smart enough to know that
[00:45:24] you want to do automatic line continuation, blah, blah, blah. So I got to tell you, I save block
[00:45:29] quotes for block quotes. I used to use them for all these call outs that I'm seeing, you're seeing
[00:45:34] in here. I used to use block quotes for all of that. And I would put a little emoji in front of
[00:45:38] here. I used to call them contextual quotes, block quotes. That's stupid. It's like Ryan Dahl says
[00:45:44] and 10 things he hates about node you know he's the creator of node you know that cute thing that
[00:45:49] you think you want to add that cute feature that you think is a good idea don't do it that's that's
[00:45:57] his exact words it's like he was like he was commenting to all of the programmers out there
[00:46:03] saying next time you think there's a cute little thing there that that might be just don't anything
[00:46:09] you think is cute just don't do it and that was one of the things that i did that i thought was
[00:46:13] cute. So just stick with the boring stuff, right? And, and so, so yeah, so up here we have, we have
[00:46:21] the, you know, that's where, so I bought quotes. I don't use a block quote unless it's actually a
[00:46:26] quote. Almost all of the quotes I have are one line paragraphs. So they don't even have a second
[00:46:31] line. And for that kind of thing, that is nice because you have an additional format. It does
[00:46:36] render in HTML as a block quote. And, you know, allows you to, if you have a quotations index
[00:46:41] in advanced pandoc. It'll create a nice little index of all your quotes and all that stuff.
[00:46:45] So that is block quotations. Tables. Okay, I had to make a mention of tables here because
[00:46:54] so many people abuse tables. So the first thing you need to know about tables is they are not a
[00:47:01] part of the original markdown standard and never were. They were never intended to be a part of
[00:47:05] the standard. GitHub added them. The problem is GitHub added horrible tables. They borrowed from
[00:47:13] other languages and other markdown formats that shall rename them unnamed, and they decided to
[00:47:18] add tables. These disgustingly ugly tables. If you want the full rant on tables, please see my
[00:47:29] video to come called Pandoc Lite, where I'll talk about the different table formats, and I will show
[00:47:34] the one true table format, which is this. This is a table. That is a table. And if you see the
[00:47:42] tables that Vera is showing you, if you do that, fine. I think that is absolutely stupid. I will
[00:47:49] never maintain that. I maintain hundreds of tables and documentation. And if I had to go through
[00:47:55] that every time I had to make a change in the table, I would shoot myself in the head. I totally
[00:48:00] would so thankfully for us the great people the academics who made pandoc because they actually
[00:48:09] write knowledge source not because they're a coder and engineer because they actually use this shit
[00:48:14] made the most wonderful table format ever known to man that is slightly mod this is the simplest
[00:48:20] form and it has three forms you can do uh full uh like line returns and all that stuff but you don't
[00:48:25] need bars in front. It's all white space. It all lines up. It's easier to read in source code and
[00:48:30] it's easier to read as it's implemented. Let me just say, again, ahead of myself, this is a
[00:48:36] PennDog table conversation, but it's really, if you want to have a good time, go read the thread
[00:48:42] about how when tables got proposed for the common mark standard. Tables are not common mark. They
[00:48:48] are not supported by common mark. You know why? Because they couldn't agree on what to be included
[00:48:52] and there's no direct evidence of this,
[00:48:55] but JGM, I think pretty much stuck his foot in the sand,
[00:48:58] I went down and said, no, no tables.
[00:49:01] These tables, GitHub made disastrously bad tables.
[00:49:04] He didn't say so, but I would bet money
[00:49:07] that he felt like my tables are better.
[00:49:09] We're just gonna say punt on this
[00:49:12] and we're not even gonna include tables in the standard.
[00:49:14] And then he went quietly along
[00:49:17] and supported their version of tables,
[00:49:18] their horrible version of tables.
[00:49:20] and then his glorious beautiful wonderful version of tables and both of them are in pandoc so i will
[00:49:26] cover that in pandoc lite when we talk about that uh and and you can go through that so if you're
[00:49:31] sticking with pandoc you're great the only reason the only reason anybody might want tables is if
[00:49:38] they wanted their table to appear on github that's it and if you if you're willing to sacrifice
[00:49:44] sustainability and easy to use managed tables just so that they render properly in the default
[00:49:50] readme editor of GitHub instead of, you know, I don't know, rendering it as a web page or a PDF
[00:49:55] instead. Fine. But that is the only case that I can see where you would ever want to do tables.
[00:50:00] I spent about an hour and I am done. So why not get up tables? I just ranted about that right
[00:50:06] there. Can I use HTML in my markdown? I ranted about that already. The answer is yes, but you
[00:50:11] shouldn't unless you really have what about table of contents tocs are supported in pendoc they are
[00:50:17] not a part of the markdown standard nor should you use them since they are not compatible across
[00:50:21] the board but again this is supposed to be a conversation about basic markdown in fact i'm
[00:50:26] going to go through and i'm going to recap uh really quick it says should i use reference links
[00:50:30] at the bottom uh no uh if you know uh so uh let's see what about underscores don't use them can use
[00:50:37] HTTP for links. Don't use that because you can't be aware to get that. Reference links. I do need
[00:50:42] to add one rant that I missed. Reference links are when you do a link. Again, this is something you
[00:50:51] should not do for reasons I'll describe. I used to be a seriously huge fan of reference links and
[00:50:58] because it made it so pretty, but it's not a good idea. All right, so let me take this and
[00:51:04] and change it into a reference link. So a reference link would be like this. I would have,
[00:51:08] it's good that you know about them though. So I would say external sites, right? And then I would
[00:51:15] have this here. And then I would put this HTTP here. And oops, got a little bit more than I
[00:51:23] wanted. There you go. And then up here, I just delete this. Okay. So that is supported in some
[00:51:30] renderers and some it's not. This is supported by all standard markdown renders. Everyone from the
[00:51:37] very, very beginning, this is supported, right? That saves you a little bit of typing. It's really
[00:51:42] stupid though, because why? Because you don't care about this down here. By the way, most of the time
[00:51:48] this little line 128 here that I got here is at the bottom of the page. And I know even if your
[00:51:53] documents are small, which they should be, you should, you could, you could be like, you know,
[00:51:57] 300 line or 200 lines down and you've got this reference link then what happens you got this
[00:52:03] line you go copy this thing put it into another page where's your link nowhere to be found you
[00:52:09] can't find a link so the reason people complain about this um the reason people really complain
[00:52:16] about this is because they don't like that they have these links in here and so a couple things
[00:52:23] here. One of them is don't link to big, long links. Find a tiny link if you need it, if you're
[00:52:28] really that overwhelmed with it. The second thing is all modern editors have some way to hide this
[00:52:36] link from you so you can't see it. Now, my actual tool, my Pandoc Vim plugin actually does that,
[00:52:43] but I've disabled it on purpose because I want to see what things are being linked to. I want to
[00:52:50] check the accuracy of my links as I go, including the big long hairy ones. And because the big long
[00:52:55] hairy ones are just another bit of text inside of a big long paragraph, I don't care. Does it
[00:53:02] remove the readability? Yes, somewhat removes the readability, I won't lie. But you know, you can
[00:53:07] activate that so that that will go small for you and just show you that that is a link and it will
[00:53:12] only show it when it's highlighted. If that's a real big problem, there's other editors out there
[00:53:16] we'll talk about editors later, but Type4 is one of the many editors that will hide the link from
[00:53:20] you and allow you to keep the link in line. Do not use reference links if you care about editing
[00:53:27] your content for a very long time. You're going to eventually leave dangling ones, and then you're
[00:53:32] going to be searching through your whole document, looking for it, because you don't even know if
[00:53:36] you're still using it in that page because you copied it out a year ago, blah, blah, blah. Just
[00:53:41] keep them together don't separate them and you will be a happy person um that's all i have for
[00:53:48] basic markdown boost i'm going to go into casual mode and talk to you guys a little bit about it
[00:53:52] and i'll keep that on the stream just know you're still on the video if you guys want to talk
[00:53:55] um but if you have any any specific questions otherwise all the rest of this will be covered
[00:54:01] in one of two other videos uh there will be a one other video to talk about all of the markdowns in
[00:54:06] general uh and how they relate i talked about it a lot in this video but i'll be you know just
[00:54:11] talking about that and why to use markdown over all the others will be making that case i'm going
[00:54:16] to talk about that's actually in something called knowledge as source um that's that video another
[00:54:22] video i'll be doing is uh markdown editors and all it talks about is editors and plugins and
[00:54:30] what's the best one for for emacs and what's the best one for for this and what's the best one for
[00:54:35] you know, uh, VS code and all that stuff that doesn't belong in this video. And the third one
[00:54:41] will be, uh, I'll be doing a specific video about Pandoc light. Um, and I, that's it.
[00:54:48] I'm not going to be doing, I I've seriously been tempted to do a video about, um, uh,
[00:54:56] I've been seriously tempted to do a video about, uh, all of Pandoc. And after having done one
[00:55:02] recently in one of our one of our videos here i've decided no i'm just going to focus on the
[00:55:08] best parts of pandoc uh that i think uh will sustain you for a very very long time i actually
[00:55:15] think they have a really good shot at making it into the common mark standard uh based on how
[00:55:19] ubiquitous they are already in pandoc um there's a lot of edge cases that you can use little things
[00:55:26] over the years that have uh accrued in pandoc that i think you should still avoid even though
[00:55:30] you can use them. They're cool. Uh, namely bibliographies, reference links, definition
[00:55:34] lists, all this stuff. So, uh, I won't be talking about that, but so the three videos
[00:55:38] that come, uh, knowledge as source, uh, uh, editors, uh, Markdown editors specifically
[00:55:44] and, um, Pandoc light Markdown, which is my word, uh, Pandoc light, less feeling.
[00:55:50] All right. Somebody asked for an order.
