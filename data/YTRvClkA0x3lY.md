# 👨‍🔬 What Are LaTeX, KaTeX, and MathJax? Plus Math in GitHub Markdown

Introduces LaTeX as a typesetting system, its relationship to PDF and PostScript, and why it matters for sharing mathematical notation, along with how KaTeX and MathJax relate to it. Finishes by testing block and inline math in a Markdown file on GitHub.

Chapters:
0:00 How do you pronounce LaTeX?
1:02 What LaTeX and typesetting are
3:05 Knowledge sharing, PostScript, and PDF
5:53 Math notation in LaTeX and Markdown
8:17 Story: class notes in LaTeX
11:23 KaTeX, MathJax, and MkDocs
14:21 Adding math to Markdown and testing it on GitHub

`#latex #markdown #mathjax #katex #github #typesetting #mkdocs #math #techjobs #education`

## Category

Education

## Transcription

[00:00:00] La-tec. La-tec. Latex. La-tex-y? How do you say it? I don't know. Should we go? Should we ask
[00:00:12] ChatGPT what ChatGPT says? ChatGPT can't produce anything. I wonder if I can make ChatGPT like
[00:00:18] actually pronounce it. Should we try it? I'm gonna try it right now. Yeah, I'm gonna try it.
[00:00:23] i'm gonna try it right now uh how do you pronounce la tech everybody fights over this
[00:00:34] the pronunciation for latex is latex
[00:00:38] well that was wrong i know that's wrong uh
[00:00:44] and 10 seconds in is it is it really i who who's that person so okay so la tech is pronounced
[00:00:53] latech latech or la tech knuth pronounces it la tech but knuth himself produces it as la tech
[00:01:02] oh well there you go knuth is the guy who made it mr. donald knuth um why do you care about this
[00:01:10] technology you're definitely going to hear about it over time so this video is not to get you going
[00:01:15] on this it's just to help you not sound like you don't know what you're talking to take you to level
[00:01:19] one knowledge on our 10-point scale. That means you know what it is. You maybe not used it. You
[00:01:26] maybe don't need to use it, but you need to know what it is. So LaTeX is this tech. Actually,
[00:01:33] let's ask ChatGPT again. I like this. This is fun. What is LaTeX? I'm going to read it from
[00:01:39] see how well. I want to see how well ChatGPT does. LaTeX is a high-quality typesetting system.
[00:01:45] You guys know what typesetting is?
[00:01:46] Remember, typesetting, think of like an old medieval guy with like lead, you know, on like a thing.
[00:01:54] And they're setting, you know, lead type, you know, they're setting fonts, like individual character fonts.
[00:01:59] And they're putting leading in between each of the letters so that they have spacing.
[00:02:04] You know, it's like something that people like me like really like, actually.
[00:02:07] I really love typesetting.
[00:02:08] I think I would love to get myself like an actual old school press and do typesetting.
[00:02:12] I think it's really good.
[00:02:13] That's what typesetting is.
[00:02:14] So typesetters used to be paid to like make these single pages and they would like, it's
[00:02:19] really, really cool stuff, right?
[00:02:20] It's almost like blacksmithing, but for like books, book bindings and bookmaking, something
[00:02:24] like that.
[00:02:24] So that's what typesetting is.
[00:02:26] So let's take it as a high quality typesetting system.
[00:02:29] In other words, it's digital typesetting system that includes features designed for the production
[00:02:34] of technical and scientific documentation.
[00:02:36] That's what makes it special.
[00:02:39] It's a programming language used primarily for writing documents in fields such as mathematics,
[00:02:44] physics, computer science, and economics, engineering, and is allowed complex mathematical
[00:02:48] equations, algorithms, symbols.
[00:02:50] LaTeX is also used for typesetting articles, books, and other publications.
[00:02:53] In fact, LaTeX is the standard in the academic world for producing textbooks, pretty much.
[00:03:00] And there's been a lot of different approaches that come to LaTeX.
[00:03:05] This video is linked to the video about Markdown because, you know, one of the things when I thought about how to potentially reinvent the World Wide Web, which I absolutely tried, something called the Knowledge Exchange Grid, you know, the question kept coming up.
[00:03:23] if you wanted to have a unified uh method or syntax for all knowledge um what are what types
[00:03:32] of knowledge would you have to be able to convey um obviously text is the big one right but then if
[00:03:39] you think um yeah tech was originally the art uh the typeset of the art of computer programming yeah
[00:03:44] thank you for that ronnie yeah so you know the other piece of this is inevitably you're going
[00:03:49] going to ask yourself, how do I make a diagram that's reproducible that I can represent as text,
[00:03:56] right? How do I make a anything? How do I make a very complicated mathematical equation?
[00:04:04] And, you know, we did another video on scalable vector graphics versus rasterized images,
[00:04:12] which is, you know, dots versus instructions. And LaTeX is in the instructions category. In fact,
[00:04:19] I'm going to go ahead and ask ChatGPT, what is the relationship between LaTeX and PDF or PostScript?
[00:04:30] PostScript was the instruction set language created to tell mostly laser printers how to draw our documents in a way that was, you know, consistent and typeset down to the, you know, the individual DPI.
[00:04:45] LaTeX is a typesetting system.
[00:04:47] Blah, PDF, and Postscript are both file formats
[00:04:50] that can be used to save any documents
[00:04:51] that are designed to present documents.
[00:04:52] So that's the relationship.
[00:04:54] When you prepare a document using LaTeX,
[00:04:56] you can convert or compile that document
[00:04:59] into a PDF or Postscript file.
[00:05:00] This is typically done so that the document
[00:05:02] can be easily shared or published.
[00:05:03] The PDF or Postscript file will maintain
[00:05:06] the same formatting appearance.
[00:05:07] In other words, the use of LaTeX to create
[00:05:10] and format your document,
[00:05:11] and then you can use PDF or Postscript
[00:05:12] to share the document.
[00:05:14] All right. So that would seem to me that there is no relationship, that LaTeX is its own
[00:05:20] instruction set about how things should be viewed and seen. And Postscript and PDF, which is built
[00:05:28] on top of Postscript by the Adobe company, of course, and originally Apple, are instructions
[00:05:34] specifically for how to draw that thing on the printer or on the screen. And yes, I am. And so
[00:05:41] So PDF is an evaluated PS file to prevent arbitrary code execution within a file.
[00:05:47] Okay, right.
[00:05:48] So this becomes, that's the extent of it.
[00:05:53] Now, why do you care and what does this have to do with Markdown?
[00:05:56] Well, if you're trying to do mathematical symbols, and by that I mean, so let's see if
[00:06:05] can show you here. Math examples, examples using LaTeX. Okay, so I'm trying to see, here's an
[00:06:18] example for you. Here's a random hit from the math department. Math departments live for LaTeX.
[00:06:25] As you can see here, oops, here we go. So here we can see that the dollar sign in line,
[00:06:34] we didn't do we talked about inline formatting before we see that the dollar sign inline
[00:06:39] formatting is there's a language for representing this typeset equation ax to the second plus b to
[00:06:47] the x plus b times x plus c equals zero and you can see how they get represented you can see that
[00:06:55] there are limits look at here's a here's some la tech code down here for limits and you i mean it
[00:07:01] It goes without saying that you cannot have, you know, a method of knowledge exchange and
[00:07:08] knowledge sharing without LaTeX.
[00:07:10] It does make me wonder, quite frankly, why LaTeX was not included in the original design
[00:07:17] coming from CERN, of all places, you know, and here we go.
[00:07:23] Here's an actual block.
[00:07:24] This is a LaTeX block.
[00:07:27] Notice it has two dollar signs, okay?
[00:07:29] so the double dollar sign so the reason that this is related to markdown is because latex
[00:07:36] has been added to every major version of markdown that is supported on the interwebs right now
[00:07:45] which i actually think is tremendously uh huge news that includes github flavored markdown
[00:07:55] And while it's true that it's not all of LaTeX, and we'll get there, it's generally true to say
[00:08:02] that LaTeX is now the industry standard for sharing mathematical equations, period.
[00:08:10] And if you are doing anything in math, and that includes machine learning,
[00:08:14] you must learn it at some point.
[00:08:17] And I have a fun story about this.
[00:08:19] So I don't know LaTeX very well.
[00:08:23] i have to go look it up if i ever want to do any of this i don't do a lot of mathematical writing
[00:08:27] even though i have like 300 level calculus in college um and i was sharing law tech and and
[00:08:34] and um specifically k-techs and math jacks uh which are all related uh we'll get into that later
[00:08:41] but i shared it with somebody that i was mentoring and um quite a quite a brilliant kid at the time
[00:08:49] and um he must have been 13 and i mean this this is the kind of guy who got sent this is no kidding
[00:08:56] he that this is a separate story but he got he got sent to the principal's office
[00:09:00] for using the linux terminal um through ssh into skill stack so he could do some of his
[00:09:07] projects because he was bored during his other class and somebody saw him with a terminal open
[00:09:11] on his mac and they reported him for hacking his teacher didn't know what he was doing sending the
[00:09:14] the principles and he had to sit there and justify to the principal that he was not hacking anything
[00:09:19] that's a true story that actually happened um so this same guy um was taking notes in his math
[00:09:28] class in his math and chemistry class in law tech and one time i was like i looked over his shoulder
[00:09:34] because i taught him markdown and some of that stuff and exposed him to it and exposed him to
[00:09:38] pandoc which is which is what all the you know invented by a berkeley professor for for writing
[00:09:43] all this crazy, amazing stuff. And, and so, so then, you know, I, I was like, what, you know,
[00:09:52] he's like, oh, he was just like randomly working on his stuff. It wasn't even really showing it to
[00:09:55] me. And I looked at him and said, what the hell is that? He's like, oh, that's my notes. I'm like,
[00:09:59] what? And he, he had been taking his notes in Markdown and LaTeX for school. And he basically
[00:10:07] wrote his own textbook i mean it was the quality of the typesetting of his markdown page um you
[00:10:15] know it's particularly impressive when it's like these these these these big sections like this
[00:10:20] you know because it's these like big monstrous equations and he he he was so bored in his class
[00:10:25] that he decided to learn la tech this is in like junior high and he is in la tech and so he he
[00:10:32] learned it and then he started writing all his equations and it made it more fun for him
[00:10:35] plus you know if you get the thing wrong and and so he had he basically typeset his all of his
[00:10:42] notes using la tech and and markdown and i was just so impressed i was like his teachers must
[00:10:48] have hated him because he was literally producing textbooks they have no idea what markdown even is
[00:10:54] um and you know i just i just love that story because i mean it was just so intense
[00:10:59] so like matrices and things like this you know um so i mean if there's at least one person out
[00:11:05] there who has a little bit more fun taking notes, who hears about LaTeX, you know, and MathJax and
[00:11:10] K-Tech. And then, you know, maybe something good will come up in this video. I'm not going to teach
[00:11:14] you how to do it because I don't know how to do it. Never done it. I always have to look it up
[00:11:18] every time I want to do it. And quite frankly, you don't need it, right? The only time you need
[00:11:23] it is if you need math. And that brings us to the next topic. What is MathJax and what are LaTeX?
[00:11:31] And what does it have to do?
[00:11:33] So what is KTEC?
[00:11:35] Let's talk about that one first.
[00:11:37] KTEC, I guess, is a script for typesetting math and web browser developed by Khan Academy.
[00:11:43] It is designed to write our mathematical notation to pass in an easy learning format.
[00:11:46] Unlike other scripts, KTEC doesn't require a web browser's machine to do anything.
[00:11:50] It renders equations server-side.
[00:11:53] So KTEC is a form of LaTeX.
[00:11:56] Yeah, you can do pretty much anything with LaTeX.
[00:12:01] it was invented by Donald Knuth, I'm pretty sure, to do his first book. And he wrote his own language
[00:12:10] to make the book. And you can use LaTeX for presentations. You can do it for all kinds of
[00:12:16] different things. There is one other thing, and that is MathJax. Now, MathJax is an open-source
[00:12:22] JavaScript display engine that produces high-quality mathematical typesetting. In a web
[00:12:27] browser. It uses web-based fonts, SPG, and HTML to display mathematical symbols and equations.
[00:12:33] MathJax is comparable to screen readers for accessibility, blah. So, MathJax actually supports
[00:12:38] cautech or whatever, but the difference is that MathJax is in the client, right? So,
[00:12:45] when we use, we're going to learn, I'll probably do an extra video on how to use MakeDocs,
[00:12:52] which is what I use for Skillstack.
[00:12:56] Let me show you.
[00:12:57] So MakeDocs is the tool that I use to take this markdown,
[00:13:03] and it uses Python markdown and converts it into what you see here.
[00:13:09] So here's the documentation.
[00:13:11] What does this have to do with LaTeX?
[00:13:15] Well, I've actually added in the material theme
[00:13:18] the support for, I think,
[00:13:22] MathJax. Maybe I didn't. Oh, I didn't add it to this one.
[00:13:25] No, I didn't. Okay. I don't have it in mind. I take it all back.
[00:13:29] But you can. The point is you can add support for
[00:13:33] MathJax, which is a JavaScript library, which will render the equations in the web
[00:13:38] browser, right? And any of that stuff can then be saved as a PDF
[00:13:42] and printed. The difference is that I think
[00:13:46] Kotech or whatever is server-side and LaTeX, of course, requires a whole bunch of other stuff.
[00:13:52] If you know Linux, and we'll talk about this later, if you know about man pages, so man ls,
[00:13:58] this is using Postscript, but there are forms of man pages that can be created using LaTeX as well.
[00:14:09] So LaTeX is generally considered to have a pretty steep learning curve. It's not for everybody.
[00:14:15] and math jacks which is mostly just the math part of la tech allows la tech to be included in markdown
[00:14:21] and so the last thing we have to cover is how to put it into your markdown um and that the only
[00:14:29] thing you need to know there is quite simply um if your platform supports it you want to use two
[00:14:35] dollar signs um in your own code block right uh actually let's let's see let's see let's let's try
[00:14:44] this. Shall we try this? Let's try this. Let's try it. It's always more fun to experiment. So
[00:14:50] where is my stuff? I'm trying to find it. Oh, it's over here, right? All right, let's go make a,
[00:15:00] let's make a test. I just kind of want to see it. Let's try it. Yeah, yeah, yeah, yeah. Let's add a
[00:15:05] new file, create a new file. Let's call it md lautech.md. This is some lautech. I think it's
[00:15:19] actually rendering it using matchaxe. We'll paste it in there. Now, something I do know is I'm pretty
[00:15:26] sure you have to put this on a separate line. I don't know. I don't know. Let's try it. Let's see
[00:15:31] what happens. I know this works with Pandoc, so I've never used it with GitHub. GitHub apparently
[00:15:36] has support for those, so let's go ahead and try. Commit changes, LaTeX, and then it's displayed to
[00:15:46] the user. Okay, yep, there we go. Check it out. Wow, look at that. You see that? And it's displayed
[00:15:55] to the user. That's very cool. So there you go. And let's go ahead and see. And what about stuff
[00:16:07] inline like, and this can be something simple. Is pi a thing? I can't remember.
[00:16:14] I don't, cancel. Preview. Oh yeah, pi is a thing. Let's actually find something better though to
[00:16:23] display let's find some inline stuff that's more fun um again i don't know what i'm doing so
[00:16:28] uh let's find a good oh here's a pretty one i like this oh look at this uh is square root
[00:16:36] look at that for example in square root blah blah blah oh wow look at that isn't that pretty
[00:16:42] so copy and um just as a reminder what if you want to show the actual text the way they're doing it
[00:16:51] um let's try this let's preview that oh look at that look at that pretty pretty pretty thing
[00:16:58] and so but if you wanted to say uh which is i did a backtick here remember the backtick thing
[00:17:07] that says verbatim uh uh uh in la tech okay so that should there we go so so if you want to see
[00:17:23] the actual source code you see it there and you see it there and i mean that's pretty much it
[00:17:29] that's pretty dang cool don't you admit that is so cool so that's how you do it that's what
[00:17:34] LaTeX is, that's what MatchX is, that's what Contech is. You're going to hear about that stuff.
[00:17:38] If you have a need for it, you can pretty much use it everywhere. The fact that you can use it on
[00:17:42] GitHub now is tremendously encouraging and exciting. You can use it in Pandoc, of course.
[00:17:47] You have been in for a very, very long time. And you can use it in MakeDocs, too. And in the world
[00:17:54] of AI, where math is more and more a thing, you know, reach for it and use it if you know how and
[00:17:59] you need to. If I were going to be doing notes again, I would definitely learn it. I don't know
[00:18:04] it. So eventually I probably do want to learn it myself. So that's it. Have fun with that.
