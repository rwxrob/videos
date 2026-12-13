# 🤷‍♂️ "What are the HTML doctype, html, head, and body elements?" Plus a Quick DOM Intro

Walks through the doctype declaration and the html, head and body elements, using the HTML specification and a VS Code starter template. Also gives a brief introduction to the Document Object Model by inspecting a page in the browser's developer tools, and explains that the head holds non-displayed content while the body holds what appears on the page.

Chapters:
0:00 Generating a starter page in VS Code
0:58 Why the HTML doctype matters
1:35 Head, body, and finding elements in the spec
3:24 What is the Document Object Model
5:44 Exploring the document in the browser console
7:02 Doctype, html, head, and body overview
7:50 Reading the spec on the head element
8:53 Inspecting the body with document.body
10:08 Recap of a web page's main parts

`#html #webdevelopment #html5 #dom #coding #beginners #vscode #webdev #learning`

## Category

Education

## Transcription

[00:00:00] all right now that you know the basic syntax for a web page let's break down the highest level
[00:00:09] elements and we're going to refer to the specification and we're also going to use
[00:00:14] VS Code to help us so if you type html5 if you type html you can see you can push the arrow keys
[00:00:23] up and down and go to html5 and hit enter and it will actually fill out the beginning of a web page
[00:00:28] for you. We're going to talk about what these are. So the structure of this is documented
[00:00:33] in the specification, which is, where is it? Here it is. And, you know, this is where we learn
[00:00:44] about what a doc type is, writing HTML documents. This is, again, the spec, which is another video
[00:00:52] about why and how to use the spec. And here we go, start tags. We talk about start and dead
[00:00:58] tags all that but the doc type is important to understand this the doc type is technically not
[00:01:03] a part of the html it says that hey get ready here comes a document doc type html is the only valid
[00:01:11] reason to do this you will see lots and lots of pages out there that don't do this that use the
[00:01:17] old one in fact if you want to write a web crawler to hack a bunch of sites look for all the websites
[00:01:23] that don't do this, because if they don't do this,
[00:01:26] the website's more than 20 years out of date at this point,
[00:01:29] or actually 15, something like that.
[00:01:31] So make sure you add a doctype HTML to the beginning.
[00:01:35] The rest of the structure of a document
[00:01:39] can be summarized pretty simply
[00:01:42] by dividing the page into two main parts,
[00:01:48] the body and the head.
[00:01:53] I'm careful not to say header or heading those all have a very specific meaning in HTML
[00:01:58] So that stuff is under the HTML syntax
[00:02:03] Parsing HTML document say no no no no no we don't need to do any of that. Where is it?
[00:02:10] This might be a place where W3
[00:02:14] HTML tutorial might be better for you if you want to go through W3 schools
[00:02:20] I talk at the end of the video about being careful to make sure you don't depend on this entirely.
[00:02:24] But this will give you the basic structure here, and you can go check it out.
[00:02:29] This is one of the many places I talk about where you should learn it.
[00:02:34] Precode Camp's another one.
[00:02:35] But, you know, find your best resource.
[00:02:38] But I do recommend that you go to the standard, that you at least know how to go to the standard to look it up.
[00:02:45] Is this HTML5?
[00:02:48] Yes, HTML versus XML.
[00:02:50] common infrastructure um i'm looking for the web page part fetching resources oh wait this is uh
[00:02:56] i'm missing i'm missing my link where is it um the elements of html there we go that's
[00:03:04] what i wanted the elements of html so again an element is a key value could be a start and end
[00:03:10] tag you know it's got the the tags or the things with the angle brackets around them the list
[00:03:15] that are greater than signs. And then we're here. Here we have the document. So we have the HTML
[00:03:18] element. We can click on that and then learn about the HTML element. You don't necessarily
[00:03:23] have to know about the DOM, but before we get too far along, I do want to talk about the DOM.
[00:03:29] I should have talked about it in the other video, but now is a good time. So what is the DOM? The
[00:03:34] DOM is the document object model that governs all of this stuff. I did another video on the
[00:03:40] document web versus the applications web, streaming web, and stuff like that. Make sure you watch
[00:03:44] that to understand the difference but the document web is the original web and the paradigm for
[00:03:51] knowledge you know transfer is document as in you know something with a paragraph a section and all
[00:03:58] that kind of thing and it's really important you understand that because the document object model
[00:04:04] um which we will not get into too deeply but we're gonna but it does help you understand this
[00:04:11] the structure of, of a document in general. Um, the idea of it having a heading and, you know,
[00:04:18] putters and paragraphs and things like that. Um, that is the fundamental, uh, original, uh,
[00:04:26] original idea behind, um, behind HTML. And so the document object model has, as, has maintained that.
[00:04:34] Now, the document object model refers to many other things besides, you know, just how the page is outlined.
[00:04:43] It's come to include things that really don't fall under the category of documents, such as divs.
[00:04:49] And for that reason, you know, the term document in document-accomplishing models starts to kind of, you know, lose its value when you start looking at using the DOM for JavaScript.
[00:05:06] The reason I thought about this is because this IDL, this stands for Interface Definition Language, this defines stuff that normally you would see in JavaScript or some other language for manipulating this document object model.
[00:05:22] So this is the way the thing would be implemented underneath, you know, inside of the web browser or something like that.
[00:05:30] But so I guess it suffice it to say that you're going to hear about the DOM a lot, about the document object model, about the idea that everything in a particular document has a document object model.
[00:05:44] So to give you a sense of this, let me actually put something in this document here, and I'll show you what I mean.
[00:05:50] So when you save this here, let me hit refresh here.
[00:05:55] Okay, so now we have something we can inspect on it, which we talk about in another video.
[00:05:59] And you can click on Console here, and you see there's our doc type and our head and our body in HTML, which we'll talk about in a bit.
[00:06:07] But what I want to show you right now is if you go to the console, this is a little bit of a preview of the JavaScript stuff, which we'll eventually do, but not as a part, this particular part of the boost, which we'll focus on documents.
[00:06:17] So when you do this, you can say document, and you see that the base of everything in here is a document.
[00:06:26] So this is where this idea of the DOM comes from.
[00:06:29] In fact, if you do document location, you can print out.
[00:06:31] You can see up here, there's the URL of the document.
[00:06:36] And you can see all the stuff that comes with the document object model.
[00:06:41] So these are all things that are happening behind the scenes with regard to just this, you know, humble little document page right here.
[00:06:52] And again, I'm avoiding the temptation to drill down into all of this.
[00:06:59] Right now, we just care about the elements on the page, head and body.
[00:07:02] So let's go back and talk about that.
[00:07:04] So we see, again, doc type HTML is not an element.
[00:07:08] This is an SGML element, if anything.
[00:07:12] That's why I put the initial exclamation point.
[00:07:15] And then we have HTML element with this attribute defining the language.
[00:07:20] That's not mandated, but, you know, this particular template suggests we do that.
[00:07:24] We're going to talk about the UTF-8 character sets separately with the meta tag.
[00:07:28] But here is the head, which has non-printed stuff in it.
[00:07:33] And then we have the body, which has the stuff that appears on the page.
[00:07:38] The only place you see stuff in the head is usually in the title, which I talk about separately.
[00:07:43] And you see how it says document there.
[00:07:46] So we could change that to be whatever we wanted to.
[00:07:50] let's go back and just finish reading the specification, uh, summaries for these other
[00:07:55] element types. So we have, we have HTML, we have a head. Let's read about that. So what is the head
[00:08:01] head? The first element HTML, it has to be the first by the way. Um, that gives the iframe don't
[00:08:06] care about that head element start tag can be omitted if the element is empty, uh, or if it's
[00:08:12] first inside them. So you can actually leave the head element off. And as you saw, that's exactly
[00:08:16] of what we did uh we could do that and it would be added we didn't in this one but but we could
[00:08:21] leave it off and be added um let's see it's a global attribute uh it contains attributes that
[00:08:27] apply to everything uh so here we go so here is the head and we can have the title in there
[00:08:34] um so let's let's keep going let's go back to the uh the title okay so this is um
[00:08:43] so the base and the title appear in the head same with link i don't know if we want to talk about
[00:08:50] and meta we're going to talk about these when we talk about the head element we're going to do a
[00:08:53] whole thing just on the head element so let's jump forward to the body element um so the the body
[00:08:59] element um contains uh all the body and that that includes um the stuff that uh well let me show you
[00:09:10] So you're going to see me doing this a lot, by the way.
[00:09:12] We're going to be going out to the web page so that I can find it.
[00:09:17] Here we go.
[00:09:17] Oh, wait.
[00:09:20] I was right there.
[00:09:20] All right.
[00:09:21] Here we go.
[00:09:21] So inspect element.
[00:09:24] And we're going to go to, here you can type document.body.
[00:09:30] Okay.
[00:09:33] See that?
[00:09:34] How it selected it?
[00:09:35] And now you can see, so I'm using the DOM.
[00:09:38] I'm using JavaScript.
[00:09:39] I'm using the DOM from JavaScript to look it up.
[00:09:41] And you can see now, I can see the attributes from it.
[00:09:44] We can see that there was a script element injected into the body.
[00:09:49] This was injected by my dark reader.
[00:09:54] If I turn my dark reader off, well, I'll go blind, but that stuff will go away.
[00:09:58] But as you can see, you can actually drill down into the document.object model, the document.body.
[00:10:04] And you can see the different elements that are in here.
[00:10:08] so uh and there's code injected by live server that is a comment and so that gets us that gets
[00:10:16] us down to where we want to be uh which really for right now is what what are the main you know
[00:10:23] parts of a of a web page we have the doc type you know uh tag at the very top and then we have
[00:10:31] a head right and then we have a body right and we're going to talk about these these
[00:10:38] all the other pieces come inside of either a head or a body and we're going to talk about them
[00:10:43] separately okay so that's it so by now you should know that every web page is broken down into two
[00:10:51] major parts a head and a body and every modern web page begins with doctyph html
