# 🔰 HTML metadata elements: head, title, meta charset, viewport, and base

Explains what metadata is and where it goes in an HTML document, inside the head element. Covers the title element, the standard meta tags for character set and viewport on document pages, meta redirects, and the base element, and recommends the HTML standard as the first reference.

Chapters:
0:00 What is metadata
0:55 The head and title elements
2:12 Essential meta tags for web documents
3:29 Redirects and reading the HTML standard
4:15 The base, link, and style elements
5:23 Recap and changing titles with scripts

`#html #metadata #webdevelopment #html5 #coding #beginners #webdev #learning`

## Category

Education

## Transcription

[00:00:00] somebody we're like taking journey down memory lane remembering like old stuff like macromedia
[00:00:06] and hypercard um metadata what is it what is metadata and why do you care um i don't know
[00:00:14] let's ask chat gpt chat gpt knows all uh what is metadata it's data about the data that's so meta
[00:00:24] metadata is data that provides information about other data wow my mind was blown in other words
[00:00:31] this data about data it used to provide documentation for data products in basic form
[00:00:36] metadata answers who what when where why and how about everything facet of the data who made it
[00:00:42] where to come from for example in a photo metadata is about where it was oh no i've given up my
[00:00:48] location so that's what metadata is but related to html where does the metadata go and the answer
[00:00:55] to that is right here inside of the head element notice it's head element not header not heading
[00:01:05] head okay so inside of the head element is an element called title um in our code that we've
[00:01:11] been working on you'll see that right away uh there's a title down there somebody change that to
[00:01:17] hello world um and auto save then you'll see that pop up on our website here there's videos
[00:01:25] about how to set all this up in other places um see here it says hello world as as the title of
[00:01:32] the page uh apparently uh metadata is considered um the title is considered metadata uh even though
[00:01:41] it's very common um to have uh a heading match the title not always right uh we don't have this yet
[00:01:49] we don't know about how to do this but this would you know this would be common uh so i just want
[00:01:54] to throw one of these out there at you um uh if i can do it right um just to give you a sense of it
[00:02:01] so there hello world and hello world match the title but those are two different things um so
[00:02:07] the metadata uh for the title which is enclosed in in the beginning and ending title tags
[00:02:12] uh or the starting and ending um is is in there now we have we have other metadata in here too
[00:02:18] and this actually has the meta keyword um and i want to spend a little bit of time talking about
[00:02:25] this so um actually i'm just going to tell you that this metadata should be the kind of metadata
[00:02:34] you should just add standard uh again the way we got this is we studied html5 and we picked the the
[00:02:41] template that that was provided for us but but it is pretty safe to say that having these two things
[00:02:46] is very important if you want it to be consistent um the extent of this video is to cover the
[00:02:54] things that are necessary to make a web page document not an app um there's considerably more
[00:03:04] metadata that needs to be added if you're making an app of any kind, anything that uses JavaScript.
[00:03:10] When you're just creating something that's going to be a document, then you just need to tell the
[00:03:17] document what kind of characters are being used. That's what this is. And, you know, how the
[00:03:23] viewport should be viewed on a phone or elsewhere. And you can look up what those individual metadata
[00:03:29] types are about. There's another metadata tag to automatically redirect the page to another page.
[00:03:37] And again, you can read about all the metadata tags in the standard. And I mean, I would start
[00:03:45] with the standard. If you want further, you know, elucidation about what is in the standard,
[00:03:52] you feel free to go to wherever you want, the Mozilla Developer Network, to HTML W3 schools
[00:03:58] or whatever for CodeCamp, but start with the standard, and if you need more explanation,
[00:04:05] come look at that. So here we go. Here's the title element. You can read about it here. The head
[00:04:09] has no other title element text. It gives you the very, very, you know, down and dirty details about
[00:04:15] it. We are not going to talk about the base element or the link element for now. These are
[00:04:21] things that are related to other stuff. We will talk about base when we talk about linking later.
[00:04:28] So the base, I guess we can talk about it.
[00:04:31] The base just tells the web browser where this should be considered in terms for referencing,
[00:04:39] like when we're trying to link to some other thing.
[00:04:42] So for example, base, this is the URL where this thing lives.
[00:04:46] And that tells the browser what it should already kind of know based on where it's at.
[00:04:51] And it's using a syntax from URL links, which we have not yet talked about.
[00:04:56] We'll talk about it when we talk about links using an hrep, which is a very specific attribute
[00:05:01] used in hyperlinks, and that's what this anchor tag is right here.
[00:05:06] So those are the base metadata that you need.
[00:05:11] The other ones will be talked about in other videos, particularly the style.
[00:05:17] We are not going to talk about the style element until we talk about CSS, which changes the
[00:05:23] look and feel of a page and that we're going to skip that for now. So, so that is it. That is it
[00:05:30] for metadata. There's not much to know. Uh, there's meta. And, and if you want to understand
[00:05:37] UTF-8, there's another video on Unicode. We'll do that. Um, but you know, that's, that's it.
[00:05:43] That's it. The main thing is title, right? You got to change the title and that's how you do it.
[00:05:48] Uh, and by the way, if you dynamically change that title with the script, it'll change the title
[00:05:52] live too right where it's that there and you can do some fun things with that so have a look at that
