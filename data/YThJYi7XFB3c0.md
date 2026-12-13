# 🤷‍♂️ How to Make Links in Markdown: Autolinks, Inline, and Reference Links

Walks through the ways to write links in Markdown, including angle-bracket autolinks, inline links and reference-style links, with attention to GitHub-specific behavior. Explains why visible URLs hold up better in printed, copied and raw-text documents, and suggests placing reference links right after the paragraph that uses them. Image links are left for a separate video.

Chapters:
0:00 Setting up a Markdown file on GitHub
2:23 Automatic links versus angle brackets
5:23 Why URLs should stay visible
10:42 Inline link syntax and title text
13:48 Reference links and shorthand forms
18:57 Maintaining reference links and their placement
22:25 Personal linking style and Zettelkasten examples

`#markdown #github #documentation #githubflavoredmarkdown #commonmark #technicalwriting #zettelkasten #techjobs #education`

## Category

Education

## Transcription

[00:00:00] all right so how do i put images in my markdown and links and you might not think that they're
[00:00:09] related but in markdown they look very much the same so i put these together in the same video
[00:00:14] and let's jump in and look at how to make them hello from greece um let's go ahead and make
[00:00:22] a new document here uh this one's going to be md dash whoops dash uh images image about links
[00:00:33] we'll just call it image links.md how about image dash links i don't care
[00:00:38] uh commit changes so we get a new file again this is just kind of saving
[00:00:44] uh we're cheating using github for this kind of stuff um somebody somebody already asked during
[00:00:50] the break um you know the best somebody suggested that the best way that they had learned how to do
[00:00:56] markdown was to use a renderer and a linter um which will tell you if you've made mistakes and
[00:01:03] it'll do you know real-time rendering of that in another video i talked about stack edit watch your
[00:01:07] eyes i talked about stack edit already there are a number of other ways to see rendering my the
[00:01:12] reason i don't do that um is because the number one place you're going to be using markdown is
[00:01:18] going to be on GitHub. So I just want to say that again, the reason that we are using GitHub
[00:01:22] as our place to do this, use this rather, you know, clunky editor is because it's the most
[00:01:29] likely place that you're going to be using GitHub. And as we saw in the inline formatting video,
[00:01:34] you know, bold inside of italic doesn't work on GitHub and it does work on stack edit in places
[00:01:40] like that. So, so most people are going to want to use Markdown in a way that above all is going
[00:01:47] to be compatible with GitHub, then that's going to be up to you to make a decision. But since,
[00:01:51] you know, I'm assuming nobody knows anything except for GitHub at this point. Um, that's why
[00:01:56] we're here. Okay. So once again, let's do the image links. Um, I am, uh, a link, uh, to, uh,
[00:02:07] about this uh i would like to link to uh skill stack.io uh or to a specific uh boost uh page
[00:02:22] all right so we start out with just a basic sentence and you look at this and there's just
[00:02:27] a sentence and then you can make the first way you can do linking is you can just put it in http
[00:02:37] Now, when I do this, I'm going to get some people are going to have problems with this.
[00:02:42] I'm going to be like, well, what?
[00:02:44] Okay, so the linking, the automatic linking of any piece of text that starts with HTTPS.
[00:02:50] Oh, you didn't see that.
[00:02:52] Sorry, here you go.
[00:02:54] Let me do that again.
[00:02:56] So here we go.
[00:02:58] This started out being, I would like to link to blah.
[00:03:01] And because it has HTTPS colon slash slash, this is detected to be a link.
[00:03:07] this could be mail to it could be any number of different ways to link to things but some of those
[00:03:11] other ones are not seen so this is a a github ism it's a github flavor markdown ism in other words
[00:03:18] github itself and many other renderers will automatically detect a link by if it begins with
[00:03:24] http um i have to tell you right now do not depend on that that is a bad idea uh that is
[00:03:32] explicitly not supported by common mark or any of the original markdown instead if you plan on
[00:03:41] including a link directly like this and encapsulate it or surround it with angle brackets that is the
[00:03:48] official syntax and that will work everywhere right so then you don't have to depend and by the way
[00:03:55] that will also work with mailto so the other one doesn't right so the other one the github one only
[00:04:01] sees http which is completely stupid when you think about it because there are lots of other
[00:04:05] url formats with schemas other than http so just get in the habit of using the angle brackets the
[00:04:12] angle brackets around a thing that you want you can use phone a lot of people don't know this
[00:04:16] right do you guys know about the telephone link yeah uh you can put the telephone link there and
[00:04:22] you can use that if you use that by the way if you use the telephone link like this this was not
[00:04:27] rendering that's really lame that is supposed to be rendered oh wait maybe it's not maybe it's not
[00:04:32] because wait maybe it's like this let me see uh five five five five five five five five five five
[00:04:40] i i mean oh my god it's not doing it if you do the telephone link um and it's on a phone when
[00:04:48] they tap on it it'll it'll start up there most most most phones will see telephone numbers but
[00:04:53] if you want to explicitly put a telephone number you can do that and you can click on it and it
[00:04:56] will do it. Um, I don't know why this one isn't, isn't doing it right now, but that is one of the
[00:05:04] many, uh, things that you can do. So there's the, we'll talk about URLs and schemas later when we
[00:05:08] talk about HTTP, but, um, HTTPS is, is the way to do that. Um, and you know, I mean, it could be
[00:05:16] anything, right? 127.0.0.1. You would never do that, but that's the IP address, um, which we'll
[00:05:23] talk about. So that is, these are called explicit links. And I'm just going to tell you right now,
[00:05:30] I have an opinion on this. Personally, I think every link in any markdown document you ever make
[00:05:37] should be an explicit link that is written out in text. And let me justify that statement.
[00:05:43] I have been around long enough to see documentation that was said, just click here.
[00:05:51] have you ever been ever been to a web page raise your hand if you've been to a web page
[00:05:55] that says just click here right have you ever and the very exceptional case where someone has
[00:06:02] printed that out and created a printed document that says just make sure you go visit here and
[00:06:07] that hyperlink is now dead and so this is this can this kind of dovetails into a rant against
[00:06:12] hyperlinking i am dramatically against hyperlinking of any kind right now um and and this is you know
[00:06:21] some really obvious thing and the reason i think hyperlinking failed the world
[00:06:24] um is because of this hypertext does not convey um people are taking screenshots people are
[00:06:33] creating documentation people on stack exchange have been explicitly told make sure you print
[00:06:39] out your full url there people who write books like me who do things and they they're you know
[00:06:45] they're they're writing pdfs and stuff like that those links some yes pdf supports links but when
[00:06:49] you print the pdf the link is gone and unless your renderer is really smart it does not know
[00:06:54] to include the url someplace right so the better note the better way to do this is to do the same
[00:07:00] thing that a bibliographical text would require when you're doing a bibliography or you're writing
[00:07:04] a formal document and it has urls in it you cannot hyperlink you absolutely are banned denied
[00:07:11] you know forbidden from hyperlinking why because that bibliography has to exist in many formats
[00:07:18] including raw text and printed media and in that case you're going to lose that hyperlink hover
[00:07:24] over ability and i'm just going to tell you when you're talking about documents when you're talking
[00:07:29] about the documentation web we talk about the different versions of the web in another video
[00:07:33] but when you're doing documentation you want the urls to be visible there's only a few cases where
[00:07:40] you wouldn't want that like you were you were linking to an application or you were linking
[00:07:43] to a specific place and a specific document. But even then, if you were submitting that as a formal
[00:07:49] document, if your document's going on the web is going to somehow maybe be printed, and if you're
[00:07:55] in education, that's often, then you probably want to put a link there. So my preferred way,
[00:08:00] so to end that rant, because you need a web browser to preview it, that, yeah, that's kind
[00:08:06] of what I'm saying. I am saying that I don't like HTML because you need a web browser to preview it,
[00:08:12] And when you are writing documentation, you're not necessarily always writing for the web.
[00:08:18] And that is a very unpopular opinion.
[00:08:20] I get it, right?
[00:08:21] Somebody's going to take me to task over it.
[00:08:23] That's fine.
[00:08:24] I prefer to write for all mediums.
[00:08:29] And by doing that, that means not including HTML in your document and not including links.
[00:08:34] This should be its own video, but this is a good place to put the rant.
[00:08:40] So, I would say something like, you know, something like this instead.
[00:08:45] Please make sure to check out our website.
[00:08:51] And then I would do something like this, 1, 2, 3, 4.
[00:08:54] And then, you know, HTTPS, or however you want to do it, HTTP as skillstack.io.
[00:09:04] And that's how you click on it.
[00:09:06] now you can do it however well i i i that was stupid let me do this you can do it as a bulleted
[00:09:13] list item you can do you do whatever you want and by the line this is just my reasons for doing this
[00:09:18] um this this actually is now printable it now gets screenshotable and and a million things like that
[00:09:24] um obviously the web is full of a wired magazine comes to mind of people to actually directly link
[00:09:31] to different things another thing uh you can actually read tim berners lee's um uh justification
[00:09:37] of why hyperlinking in the in the web particularly with slugs is broken that's when the title appears
[00:09:43] in the url because now the content cannot change change that url um a good example of this is this
[00:09:51] is like xkcd uh xkcd is actually my favorite example of um of a website who actually gets it
[00:10:00] um the xkcds are are urls by um by number and the number up here so that the title can change
[00:10:09] at any time and that is actually how tim burgers lee wanted it to work instead we have people
[00:10:15] putting um you know actual titles in the links and then the things get like this you can't ever
[00:10:21] change it we kind of have done that ourselves here so um but this is what's wrong um what's
[00:10:29] with doing that i'm trying to just tell you that if you didn't hear the whole rant now that let me
[00:10:34] repeat what i just said the reason that linking with using hyperlinks like that um is like okay
[00:10:42] i'll show you so here's the other way um so uh or you can hide uh the url by going here right
[00:10:56] and then you put the link in here so this is this is the other part of this video
[00:11:00] um and then you put the period here and you gotta help you try to copy that because you'll
[00:11:06] end up copying the period um and you hit preview here and you click on here and it goes there right
[00:11:12] um i mean i i don't need to overly dwell on the problem with this right this is not going to work
[00:11:20] if you have a url that needs to be printed or it needs to be screenshot or needs to be visible in
[00:11:28] any way or you want people to remember where the where the location is right even when you hover
[00:11:33] over it and this was not set up to do that but if you were hover over to show you where it was going
[00:11:37] to go um you can definitely link like this but my point is is that if you use linking like this
[00:11:43] it should sort of be secondary and it should not be the primary way of redirecting someone's
[00:11:48] attention for that kind of thing i would suggest doing the bibliographic way which is explicitly
[00:11:54] putting the url and and and doing that um yeah uh yeah using a url shortener is is is another topic
[00:12:03] completely um we won't get into that right now so the actual syntax uh to include a link is to put
[00:12:12] angle brackets around it okay that's the official syntax if you don't do that you forget github
[00:12:17] will put it in there for you but nothing else will so make sure you put the official syntax
[00:12:22] which is the angle brackets around it okay if you the other official syntax is this um there
[00:12:29] this is really all you need to remember so angle uh square brackets with no space followed by a
[00:12:35] parentheses and then the link inside of there this will become with hyperlink text you can actually
[00:12:41] We use italics and all kinds of stuff inside of here, just like you would anything else if you want to.
[00:12:49] And, strictly speaking, there is another field here.
[00:12:53] If you put a space, you can put alternate text, I think it is.
[00:12:59] I don't remember.
[00:13:00] I don't ever use it, though.
[00:13:01] Yeah, I can't remember.
[00:13:02] Yeah, Github and Playbird Markdown doesn't look like it supports it at all.
[00:13:05] Strictly, you're supposed to be able to put something else there.
[00:13:09] and I feel like it's not doing it.
[00:13:12] I don't know if that's the official part of the standard or not.
[00:13:15] Yeah, it is.
[00:13:16] Yeah, there it is.
[00:13:19] See the alternate text there?
[00:13:20] Yeah, you do have that notation.
[00:13:24] We're going to get there next.
[00:13:25] So that's next.
[00:13:26] Don't get ahead of me too far.
[00:13:28] Okay, so the most obvious way is this way.
[00:13:32] The second way of inline linking is like this.
[00:13:36] You can provide alternative text.
[00:13:37] That is a part of the standard, by the way.
[00:13:39] So it does have to be in quotes.
[00:13:41] I never use that, though.
[00:13:43] I mean, I can see reasons you might want to use that,
[00:13:46] but this is more likely what you're going to see.
[00:13:48] Or if you prefer to keep your text more readable,
[00:13:59] you can use inline reference link syntax.
[00:14:06] And this is actually my favorite.
[00:14:09] Um, and there's a little bit of divergence here as well, unfortunately, um, uh, like this, right?
[00:14:18] Um, and then you can have this be, uh, anything.
[00:14:24] And then down here, you can put your link.
[00:14:29] And this is why it takes two passes to render a markdown page because you have to, you have to rent,
[00:14:37] You have to parse the reference block
[00:14:39] before you can actually resolve the URLs up above.
[00:14:42] So it's kind of annoying for the people
[00:14:46] who have to write compilers and renders,
[00:14:47] but, you know, so be it, right?
[00:14:51] Let's go stack.io slash boost.
[00:14:56] I'll say that's going to the boost.
[00:14:58] How about that?
[00:14:58] Boost.
[00:15:00] And then you can put boost here.
[00:15:02] And this gets even better.
[00:15:07] All right, so see now, online only.
[00:15:11] Did I say something wrong?
[00:15:12] Let me keep your text.
[00:15:15] Oh, is that you?
[00:15:15] Okay, yeah.
[00:15:16] Let's see.
[00:15:19] So you see this?
[00:15:22] This is kind of cool, right?
[00:15:24] That links to this thing.
[00:15:26] Now, if you know the word, you can do this.
[00:15:37] I don't know.
[00:15:40] Or even just this.
[00:15:45] This is even crazier.
[00:15:49] That goes to skill set.
[00:15:52] You can see down on the bottom left.
[00:15:53] They both go to the same place.
[00:15:54] Or, how about we put a comma here.
[00:16:00] I actually really love this,
[00:16:02] but this is not supported everywhere.
[00:16:07] Or if on GitHub or a render platform that supports it, just this.
[00:16:20] I love this.
[00:16:22] It's my absolute favorite because that also resolves as well.
[00:16:28] A lot of people don't know about that one.
[00:16:30] This is spectacularly easy to read.
[00:16:37] And, you know, uh, for example, um, for an example of the, uh, boost, uh, here we go.
[00:16:49] I just love this because it's just so easy to read and, you know, it immediately resolves,
[00:16:57] it resolves uppercase to lowercase and it just makes your text so readable.
[00:17:03] it's just so freaking readable um if you get rid of the url uh by i mean just making so it doesn't
[00:17:10] match uh it will break the link and now it's actually going to use the brackets as it does
[00:17:16] here um i'm almost positive this is a github flavored ism uh this is also supported by pandoc
[00:17:24] it's supported by uh every major thing but i gotta tell you it makes for some absolutely elegant
[00:17:30] documentation because when you go into the source code anything that's got a bracket around it that
[00:17:36] is that also has a reference link and then your your code is not you know it's not messed up
[00:17:43] so here you know right here i could put two skill stack if i wanted to and i could you know just
[00:17:50] highlight the skill stack link it's more it's more consistent with that it's actually a lot
[00:17:54] more like ascii doc which i really love which we'll talk about in another video
[00:17:57] um so so that my friends is is that those are the three main ways of linking um you i mean i guess
[00:18:07] that's more it's like three ish ways of linking right so we have we have the regular inline
[00:18:11] linking uh that's very visible and obvious and prints and you know copies and pastes with along
[00:18:17] with stuff uh it's you know bibliographically sound if you're making a paper that requires it
[00:18:21] Then we have the inline, you know, method with the exclusive inline URL.
[00:18:26] This can get really, really annoying for really long URLs, though.
[00:18:29] I'm sure you know what I'm talking about.
[00:18:31] Or you can use the named tag version like this.
[00:18:35] Or you can just use this.
[00:18:38] This is actually supported the two brackets right there.
[00:18:41] That is supported by every version of Markdown.
[00:18:43] Or you can use a variation on standard Markdown, which is pretty common.
[00:18:51] to just drop the extra brackets completely and just put square brackets around and make sure
[00:18:57] there's a reference link. That said, there is one caveat that I need to go over when you're using
[00:19:03] reference links. So reference links are their own block, right? And when you're doing documentation,
[00:19:11] it might not dawn on you when you're starting to make a single document that you might accidentally
[00:19:17] break those links, right? And so one of the downsides of reference links is that you can
[00:19:25] easily copy this out. Let's say that I copied this line, right? I cut it like that and I put
[00:19:33] it in another document. What happens? I now have a broken unnecessary link. Actually, not in that
[00:19:39] case. In that case, it would have been perfect, right? If I copy and paste that link to another
[00:19:44] another document the document stays it has the link and the link doesn't break right um if you
[00:19:51] are so the point the point of this is very simple if you are going to have links and if you're going
[00:19:57] to have multiple documents right which almost everybody is then the use of inline linking uh
[00:20:04] despite how annoying it is and how long it can get is going to be more sustainable because you can
[00:20:11] copy and paste that whole paragraph with DAP and VIM or something, and then you can go to another
[00:20:15] document and paste it, and you can be sure that the links are going to stay there. You know, I have
[00:20:21] gone back and forth on this a lot because, as you can see, having reference links makes for a much
[00:20:26] more beautiful document. You know, your links are all at the bottom. Another downside of this is,
[00:20:32] by the way, is if you have a long document. So a lot of people will have a rather long document,
[00:20:37] and they'll put their reference link section at the very end. And it's annoying, right? Because
[00:20:43] that reference link section is now, you got to go all the way to the bottom of the document,
[00:20:48] you got to change it, and you got to go all the way back up to the top. It does make for much more
[00:20:52] readable text, as you can see here, but it makes it much harder to maintain. And I'm going to make
[00:20:58] a suggestion for you. So this is a suggested middle ground that I have practiced over time,
[00:21:04] and I actually really like it. This is my own personal preference. So, you know, don't, you
[00:21:10] know, attack me for saying so. But if you have, if you have a paragraph or two, you can actually
[00:21:19] put the paragraph, the links for the paragraph right immediately after the paragraph. So then
[00:21:26] the paragraph stays readable. If somebody who's coming across your document wants to see it,
[00:21:31] They can see the reference. They can see it right here, and their eye is in the same visual range.
[00:21:36] They can see that it goes with the paragraph, and then they can continue to scan on down
[00:21:41] because there's no limitation as to the number of reference link sections that you have in your
[00:21:45] document, and they can pair anywhere. So if you do that, then you're more likely to do something
[00:21:50] like this and copy and paste the two together. And then you have a readable ASCII text section
[00:21:59] With your reference links that travels with it that can easily be changed and you can reuse that the downside of that is
[00:22:05] Obviously if you wanted to use that boost in this case, for example
[00:22:09] What if I wanted to refer a boost, you know all throughout the documented in in five or 15 different places?
[00:22:15] I can't do it anymore, right because I'd have to have a redundant copy of it
[00:22:20] And so it's up to you to make the decision. My my choice is is
[00:22:25] quite frankly, as I've said before, is to use explicit linking as much as possible so that I
[00:22:30] can copy and paste it. It goes with the code. Or to use the actual inline links. As somebody
[00:22:36] rightfully complained, they are, it is, they're, yeah, inline linking is hard. Having a separate
[00:22:45] link is, decoupling the link from the inline text is a thing. Most people are going to be using
[00:22:52] editors anyway so they're not going to see a lot of that stuff but argue that's arguably against
[00:22:58] the design and the purpose of markdown which is as you know quoted by uh gruber said as text that
[00:23:06] is as easy to read source text that is as easy to read as the rendered version and i mean that's
[00:23:12] that's the base premise of markdown and i believe we've kind of passed that and markdown is just an
[00:23:17] easier way to do HTML basically these days. Um, I mean, these are some, you know, highly
[00:23:23] controversial opinions, but, um, in, in my, I tend to put explicit links or I put inline links,
[00:23:31] uh, unless it's a really, really long link. And actually one of the things that I've regularly
[00:23:36] done in my Zet, and I'll show you, I'll find, I'll find a Zet that does this. Um, uh, let's see,
[00:23:41] zettelkasten so here's my zettelkasten i have a bunch of notes in here um and you see here i'll
[00:23:49] just put the links in there if it makes sense to do that um otherwise i will do um that doesn't
[00:23:57] have any these are some old old entries the back when i was not doing uh when i was wrapping stuff
[00:24:03] see there's one that doesn't wrap i'm trying to find one that has um uh let's see let's do one
[00:24:11] it's on action i'm trying to find one that that has a reference section um uh peg how about peg
[00:24:19] peg has some uh peg and peg peg is so much better version by what i was trying to say okay so you
[00:24:27] see this i'll usually put like um an inline url like that um i was trying to show you one that has
[00:24:35] a, uh, I was trying to show you one that has a related section. So here we go. A lot of times
[00:24:45] I'll have like a related section and then I'll put the links there. In fact, let me show you
[00:24:49] when I make one. If I do bang, bang, link, say, um, it'll add, you see what it did there? It adds
[00:24:55] a bulleted point. And then I usually put a related section like this and it has the name
[00:25:00] and then it on a separate line it puts the it puts the extremely long url so that it's always
[00:25:05] printed um that's just my style but you know you're going to have your own style and if there's
[00:25:11] one thing that you should have the latitude to be able to do whatever you want it's definitely
[00:25:14] documentation so if you're writing your own documents um for your own searching and and and
[00:25:19] stuff you know it's your it's your life it's your decision you you do what works for you um i spent
[00:25:26] so much time in the documents in raw form and raw text form that I really don't like URLs in my
[00:25:32] text. I don't mix URLs in my text at all ever. Um, if I have a URL, I'll, I'll put it down in
[00:25:38] a related section and I'll copy it just like I did with the title with it printed out. And then
[00:25:43] I'll say, refer to the related section for links about this. And I'll, I'll mention it by, you
[00:25:49] know, rhetorically inside of the, inside the paragraph. That's my style. I, I would rather
[00:25:54] have that because i don't like producing paragraphs that have a lot of a lot of noise in
[00:25:59] them in fact the only noise i want in my paragraphs is formatting period because that's
[00:26:04] easy to understand and it renders in my text-based browser um uh let's see uh i don't recall if you
[00:26:11] can have flavor markdown can auto generate tlc no it cannot um let's take a fantastic auto
[00:26:17] generation for table contests we're not talking about latex we're talking about markdown um so
[00:26:22] So that's where we are.
[00:26:24] So that's how you do markdown links.
[00:26:26] The last thing we need to do is image links.
[00:26:30] And I'm going to go ahead and make a separate video for image links.
[00:26:34] Because it's kind of a different thing.
[00:26:37] And we'll talk about images at the same time.
[00:26:39] Okay?
