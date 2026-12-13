# 🤷‍♂️ Markdown Formatting: How to Do Bold, Italic, and Monospace/Preformatted Text

Covers inline formatting in Markdown: italic, bold, bold italic using one to three asterisks, and monospace or preformatted text. Notes how Slack's syntax differs, why dashes are safer for bulleted lists, and why to avoid mixing formats. Also touches on semantic use of bold and the unreliable support for extensions such as superscript.

Chapters:
0:00 Intro to Markdown inline formatting
1:43 Italic, bold, and bold italic asterisks
3:12 Slack differences and underscores for italic
4:45 List bullet gotcha and underscore problems
5:58 Monospace code and mixing formats
7:50 Semantic meaning of bold and italic
9:01 Non-standard extensions like superscript

`#markdown #formatting #documentation #github #slack #coding #beginners #techjobs #education`

## Category

Education

## Transcription

[00:00:00] So Markdown inline formatting, and this is what most people think about when they pick up Markdown.
[00:00:07] You may have figured out, in fact, most people's first exposure, particularly if you're watching
[00:00:13] me on YouTube or Twitch, has been using Markdown to create italics or bold in Discord or Slack or
[00:00:22] something like that. And that use of markup, which is Markdown, not always, is probably the
[00:00:29] most common use of it now i did this kind of backwards we did headings and blocks first and
[00:00:35] then we did what most people will know uh this inline formatting sort of last but order doesn't
[00:00:42] really matter let's get into it so what is what is how do you make a a bold thing how do you make
[00:00:50] something bold and um this is one of those areas where there's much disagreement um uh actually i
[00:00:59] know if a disagreement is the right word um so let's do this i this this one right here this
[00:01:06] thing with blocks md blocks is its own document i tried to keep it separate on purpose let's go
[00:01:10] ahead and make a new one for that you don't have to do this but you know you can do this your own
[00:01:14] way um we're gonna make a new file and this one we're gonna call md inline and inline is is you
[00:01:23] know the right name here dot md uh go ahead and commit the changes so we get a new file
[00:01:28] um all right so let's let's actually do this let's click on edit over here
[00:01:36] and i'm gonna zoom in a little bit all right so so this is pretty darn easy uh so a single
[00:01:51] single uh star asterix asterisk um or bold i'm sorry for italic yeah
[00:02:03] is it bold or italic it's actually italic um now this actually you know what's funny
[00:02:12] i'm just realizing this is a little bit different
[00:02:18] okay let me let me i'll tell you the way that i would do it and then you can decide um
[00:02:25] yeah i i'm just going to show you i'm just going to show you double a star or bold
[00:02:33] we're going to get some disagreement here and i want to have a nice happy debate about this
[00:02:40] with my community um i'm going to do a markdown latex you can do math yeah yeah let's let's talk
[00:02:48] about that later guys we're going to talk we're just talking about italics and inline stuff right
[00:02:52] now let's talk about that other stuff later it's good stuff to talk about though so three if you
[00:02:57] don't remember anything uh three four bold slash italic and so if you don't remember anything else
[00:03:09] you can remember this, and you can just change the number of stars.
[00:03:12] It's extremely problematic, though.
[00:03:19] So, for example, Slack uses underscore for italic.
[00:03:24] Slack uses underscore for italic.
[00:03:31] Right?
[00:03:34] In fact, you can't use a single star.
[00:03:37] slack uses bold it slack uses a single star slack uses a single star or bold I don't know
[00:03:48] why they did that but unlike markdown I don't know why they did that it makes me why why did
[00:04:00] they have to divert from the standard I mean really did they really have to do that but as
[00:04:07] you can see it's getting previewed here kind of sort of sort of for you um but i mean if you want
[00:04:13] to sort of teach your fingers to do the same thing i would stick with underscore for italic
[00:04:20] um and i would stick with the singer single star i would do double star for bold and then if then
[00:04:27] when you're in slack just remember to only put one it's annoying i know it's annoying right uh
[00:04:33] for many years when I taught this to people at Skillstack, I said, just, just vary the number
[00:04:37] of stars, right? One, two, and three. Um, that is kind of easy to remember. This is also another
[00:04:45] reason that, um, um, don't mix, uh, up your bulleted lists. So this is another gotcha, right?
[00:04:59] um you know this is a list item and this is another reason probably to use dashes for
[00:05:09] for that kind of thing um let's go look at this one as you can see see that it didn't make it uh
[00:05:17] it made it it's like waiting around for a thing if i put it there you know so just know that um
[00:05:25] It's probably easier to use dashes for your bulleted list items.
[00:05:29] We've talked about that because don't mix up.
[00:05:32] Let's see.
[00:05:33] You could say don't.
[00:05:34] And then you can make this, um, italic like this, um, uh, markdown, uh, get a flavor
[00:05:44] markdown has prevented the use of underscores in identifiers because underscore is taken
[00:05:49] for other things.
[00:05:50] Underscore is kind of problematic for that reason.
[00:05:52] So I tend to, to not use it, but that's one of the things you can do.
[00:05:58] Um, so anyway, that, that's kind of a, that's kind of the major ones.
[00:06:04] Um, and then, then you have the last inline formatter, uh, the, it's called verbatim or
[00:06:12] code.
[00:06:13] um this is um uh pre-formatted uh you know or mono or code depending on what you want to call it
[00:06:31] it's up to you but you can see it it already shows you kind of in the preview
[00:06:39] um you can sometimes mix them um but i'm going to say right here avoid uh mixing formats uh whenever
[00:06:50] whenever possible since not all renders support it
[00:06:59] uh support mixing what do i mean by that so so like this um
[00:07:09] I am italic, and you could say, I am really italic, right?
[00:07:18] And maybe put the exclamation point on there.
[00:07:22] And you see that it didn't work.
[00:07:26] That's wrong, right?
[00:07:31] That is not supported by GitHub.
[00:07:34] It's just one of the many places.
[00:07:38] So strictly speaking, this right here should have been syntaxed as bold italic, but it
[00:07:49] turned out not to do that.
[00:07:50] Colors are a formatting thing, and the formatting that does exist in Pandoc and Markdown is
[00:08:01] meant to be semantic formatting, and we're going to get into that when we get into the
[00:08:04] html5 specification uh the b and the i bold and italic are still valid html5 uh because of semantic
[00:08:12] uh use of bold and italic not necessarily for formatting um and so but but it's very it's fair
[00:08:21] to say that um bold and italic in markdown are strictly speaking for formatting um now i personally
[00:08:29] have added semantic meaning to my version of markdown so that i if i use bold for something
[00:08:35] it's because it's a term and i want to look up those terms by searching for anything that's bold
[00:08:40] in my code base that is one of the advantages of using semantic mark down but that's up to you
[00:08:47] that's not quite out of scope here um so um see so this this is just an example of why mixing
[00:08:55] formatting doesn't work um that is it my friends that that is all there is to formatting there
[00:09:01] is really not much more to formatting um there there are some extensions uh to forming that is
[00:09:09] basic markdown formatting um there are other inline elements for inline formatting people
[00:09:16] ask all the time well what about footnotes what about uh you know super case and all that
[00:09:23] we can do those but they are not part of the standard so you will not hey chaotic you will
[00:09:31] not necessarily get them all the time uh let me give you an example of one of them that i don't
[00:09:37] even know if it's supported um uh other extensions uh definitely uh exist but they are extensions and
[00:09:48] And I want to make sure it's emphasized extension here.
[00:09:52] I want this to be italic.
[00:09:55] See, that's going to be italic.
[00:09:57] So, one of the extensions is, here we can put one like that.
[00:10:08] And, oh, wait, it doesn't support it.
[00:10:12] That's interesting.
[00:10:13] I wonder if I did it wrong.
[00:10:17] I think it has to be a tag right I think this is it I think this is it nope that's not it
[00:10:25] I don't know how to do superscript I know pandoc supports it but I guess this one doesn't
[00:10:30] so so this is not a good a good good one to do I let's let's just leave it at that if you want
[00:10:38] to know the extensions look them up for your thing the only thing you can reliably use in
[00:10:43] markdown for inline formatting is bold, bold italic, uh, bold italic, bold italic and pre-formatted.
[00:10:51] That's it. There's nothing else. That's where we're going to end the video. There, there are
[00:10:56] a lot of other, you know, we're going to, we're going to do links next. Okay. But that's all,
[00:11:03] that's all. I don't, anything else beyond that is not covered by anything close to the standard
[00:11:09] specification. So I'm going to just end there. It's really hard, but I'm just going to tell you
[00:11:14] that. And there's been a lot of other things invented, but that stay with that and you'll be
[00:11:17] good. Okay.
