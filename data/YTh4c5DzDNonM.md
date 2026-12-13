# 🔰 HTML syntax basics: doctype, tags vs elements, void elements, and attributes

Walks through the HTML syntax section of the HTML Living Standard, covering the parts of a document, including the doctype and the root html element. Explains the difference between tags and elements, how start tags, end tags and void elements work, and the ways to write attributes, with a brief aside on Unicode.

Chapters:
0:00 What HTML means and the living standard
0:42 Required parts of an HTML document
1:44 Start tags and angle brackets
2:09 Quick aside on Unicode
3:17 Tag names and the doctype
4:13 Tags versus elements
5:31 Void elements and the optional slash
6:37 Attributes and quoting their values
7:49 Recap of HTML document structure

`#html #webdevelopment #html5 #coding #unicode #learning #webdev`

## Category

Education

## Transcription

[00:00:00] okay let's talk about html from a high level perspective um html stands for the hypertext
[00:00:09] markup language we're talking about hypertext before it's the hypertext is the is the really
[00:00:14] ancient idea of like taking text and clicking on it having it linked to something else so that's
[00:00:20] where html comes from the latest living standard was updated on 31st of may 2024 which would be
[00:00:26] today yesterday and we're going to go to the we're going to go to the documentation the standard
[00:00:31] uh specification did in a separate video about how to find that and why i use this instead of
[00:00:35] everything else and we're going to interpret the spec here okay so the first thing is the html
[00:00:42] syntax what is it about writing html documents you can read all this on your own uh writing an
[00:00:48] html document i might need to zoom in on this actually do you guys need me to zoom in uh about
[00:00:54] that a little bit better um so uh this this again so html syntax documents must see the following
[00:01:02] parts a byte order mark this is a special ancient thing that you don't need to worry about any number
[00:01:08] of comments in white space white space is just stuff you can't see that includes uh spaces and
[00:01:13] tabs and thing a doc type and which we'll talk about any number of comments in white space and
[00:01:19] document element in the form of html and then comments and then stuff inside of the html which
[00:01:26] is part of the document okay so what i want to talk about today specifically though is the elements
[00:01:32] so we've already we did another video already about this um uh which is right after this uh to
[00:01:39] talk about here this breakdown so there's a doc type there's the html and there's an attribute
[00:01:44] here, but let's talk about the actual little, they're called tokens, these little things here.
[00:01:50] So the start tags, a start tag, start tags must have the following format. The first character
[00:01:56] must be a less than sign, sometimes called an angle bracket. This is the Unicode for that.
[00:02:01] And I mean, at this point, we're going to go ahead and talk about what Unicode is. Okay.
[00:02:09] So Unicode.
[00:02:10] What is Unicode?
[00:02:13] Unicode is the specification that gave us emojis
[00:02:17] and all kinds of cool things.
[00:02:19] I mean, if you want to ask ChatGPT, we can do that.
[00:02:22] What is Unicode?
[00:02:24] And it's the universal encoding standard
[00:02:28] that allows computers to represent and manipulate characters
[00:02:31] from nearly all languages in the world,
[00:02:32] including Klingon, by the way.
[00:02:35] And unique numbers to each character.
[00:02:38] yeah and it can be used to display text on the screen its purpose is to ensure that the digital
[00:02:43] devices can display the same thing so the the idea of unicode is pretty simple unicode just says
[00:02:48] use the same sort of thing um uh you know text to represent every possible thing that could be
[00:02:57] displayed um i do feel like we need a separate video on that but that's going to get us for
[00:03:03] enough for today. But when we go back to the specification standard, this means it's a Unicode
[00:03:09] character. So that's what that's about. That's why I told you about that. I will make a separate
[00:03:13] video on Unicode, and we'll dive into it. It's kind of cool. The next few characters are a start
[00:03:17] tag. It must be the element's tag name. So we have this, and then we have the tag name. We go
[00:03:23] back to our example. In this case, there's one, and then we have the tag name, HTML, right?
[00:03:30] immediately you can see that this up here is something different, right? There's an exclamation
[00:03:35] point there. That's because, and I talked about this in another video, this is an SGML. This is
[00:03:40] technically not a part of HTML. It's a part of the HTML5 standard, but it says, hey, get ready,
[00:03:44] an HTML document is coming. But there's the tag that has been mentioned. And then if there are
[00:03:53] to be attributes in the next step, they must be first one or more ASCII white spaces. What is an
[00:03:58] attributes. So I'm deliberately doing this. I'm not showing you the screen. Sorry. Here we go.
[00:04:04] Let's do this again. So the first character is a star tag is a less than sign. The next few
[00:04:10] characters, the star tag must be the elements tag name. Now, again, people, I encourage you to make
[00:04:16] sure, please use the right terminology when you're talking about this stuff. It makes it so much
[00:04:20] easier and I'm going to screw it up and I'm going to work my best to use the same terminology as
[00:04:25] well so what is a tag for example people constantly call um i mean a tag people will say yeah use the
[00:04:34] html tag right what they actually mean i'm almost positive is element um they mean element and not
[00:04:42] tag okay so what is an element an element is the combination of potentially two tags or it might
[00:04:50] be a void element where it only has one tag. So in this case, the tag begins and ends with a less
[00:04:58] than sign. Their start tags must have the following format. They begin with less than sign and they
[00:05:04] end with a greater than sign and they have a tag name and then one or more attributes as all this
[00:05:11] stuff says that it's got, here we go, lang equals whatever, right? That is an attribute. An attribute
[00:05:17] is a key value pair separated by an equal sign uh with i believe optional white space
[00:05:25] um let's see the tag name mess and blah blah blah after the attributes or tag name there are no
[00:05:31] attributes blah blah blah and if it's a void element that means uh then there may be a single
[00:05:38] solidus character a slash uh on the foreign elements that means it's actually okay this is
[00:05:44] not valid but but having a slash there for a void element like a break um is okay and it's a part
[00:05:52] of the leftover standard um so having a br slash like that that is okay see how it's okay that's
[00:05:59] because it's a void element that means it doesn't need it uh in previous specifications you had to
[00:06:04] do that but you no longer need to do that as long as html5 knows that it is a void tag what is a
[00:06:11] tag once again avoid tag is a tag that has no required closer closing tag so as an element so
[00:06:21] here we go so we got body that's the start tag and we have a slash body which is the closing tag
[00:06:29] or end tag as i said here let's use the right terminology um and so so there you go uh attributes
[00:06:37] Attributes are key value pairs that are separated by an equal sign, and it's actually, the use of the quotes around the value is actually optional, but it's usually good practice to use that.
[00:06:52] May be written in any mix of ASCII lore.
[00:06:56] Attribute values are a mixture of text and character references.
[00:07:00] Attributes can be specified in four ways.
[00:07:04] So you can have an attribute that's by itself, right?
[00:07:08] It does not have a value.
[00:07:10] You can have an unquoted attribute value, which is like this, which we talked about.
[00:07:16] Or you can have it have quoted.
[00:07:20] And it can be single quoted or double quoted.
[00:07:23] If single quotes and double quotes are effectively the same, last I checked, unless I remember.
[00:07:34] So, so there you go. There are a number of predefined elements to do certain things.
[00:07:45] And there's also special attributes. You can read more in the specification about that.
[00:07:49] For our purposes, though, you know that a document, a web document is composed of elements and those elements can be either regular elements that have start and end tags.
[00:08:04] or they can be void elements that just don't have an end tag
[00:08:09] and have an optional slash at the end.
[00:08:11] And that is it.
[00:08:13] And then each of these elements can have one or more attributes,
[00:08:17] which are key value pairs separated by an equal sign.
[00:08:20] That is it.
[00:08:24] That is the structure of all HTML documents in the world,
[00:08:27] and they all comply to that specification.
[00:08:32] Um, that gives you hopefully a good sense of what it's going to be like.
[00:08:35] We're going to drill down into, uh, the different major elements next.
