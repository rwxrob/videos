# 🤷‍♂️ How to Put Images in Markdown on GitHub (Plus PNG, JPEG, GIF, and SVG)

Shows how to add images to Markdown on GitHub, covering external image links, drag-and-drop uploads, local images committed to the repository, and images that act as links. Also gives a high-level comparison of raster and vector formats such as PNG, JPEG, GIF and SVG, with notes on copyright, SVG security risks, photo location metadata and the lack of any way to embed video in pure Markdown.

Chapters:
0:00 Why Markdown matters for security reports
1:37 Image link syntax with external images
4:10 Copyright concerns and saving images locally
6:11 Drag-and-drop image uploads on GitHub
8:49 Adding local images to your repository
13:19 Raster vs vector images and SVG
17:24 SVG security risks and image resolution
21:38 PNG, JPEG, GIF and other formats
23:23 Photo metadata, location privacy, and printing
28:43 Video limits and turning images into links
31:21 Linking multimedia and keeping repos small

`#markdown #github #images #svg #documentation #png #jpeg #beginners #techjobs #education`

## Category

Education

## Transcription

[00:00:00] get into the image I'm sorry we're starting to record now are my friends reminding me here that
[00:00:04] um the yeah markdown is a big part of hacking we were listening to the hacker playlist
[00:00:09] and we were like leave leave better well-formatted messages in your ransomware
[00:00:14] because you know how to write markdown and Apollo is saying you know you know knowing how to write
[00:00:21] reports in markdown is a big part of the security profession and it's actually one of the reasons I
[00:00:26] got out of going down that path is because 50% of the job is writing a really solid documented
[00:00:31] report. And that means lots of code snippets and lots of, I mean, Markdown, if you didn't have
[00:00:37] Markdown and you were writing a cybersecurity, you know, vulnerability assessment, how the hell
[00:00:43] would you do that? Right? Because you want to constantly mix you cutting and pasting from the
[00:00:47] command line and putting, you know, your code into the document. And so, so, so yeah, learning
[00:00:52] markdown is actually in a critical skill for cyber security of all things because
[00:00:56] you're going to be writing and communicating and whether it be with your victim or your customer
[00:01:01] so we are doing a video right now um the last video we're going to do is how to do images and
[00:01:18] again, screenshotting in a cybersecurity report is a thing. So pay attention. This is how you do it.
[00:01:25] It's not too hard, my friends. It's actually really easy. In order to do that, we're going
[00:01:32] to have to actually create an image. But before we do, we are going to go back to our GitHub site
[00:01:38] that we should have already started. And here you'll see that actually I had links and images
[00:01:44] before and we went ahead and made one we're going to make another uh just for images md-images.md
[00:01:50] we're putting this in our notes directory we're going to create this
[00:01:55] and let's see images here we go um and as you can see uh it's pretty darn easy get uh ready uh here
[00:02:09] comes an image link. Now, the way I'm going to do this, I'm not even going to tell you any other
[00:02:17] way to do this, because it's just a bad idea. This is an image of, what should we do an image of,
[00:02:28] of Elliot. I'm going to do an image of Elliot. Okay, let's go find an image of Elliot. Hopefully
[00:02:33] we don't get uh elliot mr robot images uh there he is our good friend elliot um oh i like that one
[00:02:45] a lot that's a nice one and so i'm going to inspect element i'm going to find the image link
[00:02:52] does it even have an image link i don't know if it does let's go see there it is current source
[00:02:58] you see that image link right there we're going to copy that image link out of there
[00:03:02] copy and we're going to go ahead and use an external image and then we're going to upload
[00:03:10] an image and I'll show you how to do that as well so how do we here let's see if we can paste it
[00:03:15] paste that image in so there's our Elliot image and how do I do it well the reason it's so much
[00:03:24] like a link is it looks an awful lot like a link in fact if you do it without the final bit it
[00:03:31] you'll see that it'll actually link to it. So this is how you know it works. If you click on the link
[00:03:37] and it takes you to the site, then you know it's working. We're not going to do that because it'll
[00:03:42] throw away my changes. If you know if you click on it or you hover over it and you can see the link
[00:03:46] down on the bottom left is going to that place, then when you hit down on edit here, the only
[00:03:54] thing you have to do to make it an inline link, an inline image, is stick an exclamation point in
[00:03:59] front of it. So if you do that, it will actually download the image. And wow, look at that. There's
[00:04:03] Mr. Elliot. He's inside of our, we, you know, we kind of own that thing. By the way, it's, it's at
[00:04:10] this point that I need to tell you that if you link externally to someone else's image source
[00:04:15] like that without copyright attribution, you could be violating the law. So just make sure you don't
[00:04:20] do that. Um, rather famously, Twitter got called on the carpet for allowing that to happen. People
[00:04:26] were you know linking in images and they were showing up on twitter even though they were
[00:04:30] copyrighted from other locations that were not allowed to be reproduced in that way it's up to
[00:04:34] you to find that out um but if you want to if you wanted to pull in a document like that uh yeah
[00:04:41] we're going to talk about svg and image formats as well uh we're actually going to do that today
[00:04:45] right now um so so this particular image is a jpeg uh which means you know it's an image now
[00:04:55] that same image, if I wanted to steal that image, how could I do it? Um, if I wanted to steal that
[00:05:01] image, I think you guys know, uh, I can go to that URL. I can, um, where is it? Uh, it's probably
[00:05:10] already copied, but we're going to get it anyway, because it's a JPEG image. Uh, we're going to copy
[00:05:15] this and we're going to paste it, paste and go, and you get Mr. Robot. Um, and so, so there we go.
[00:05:23] We've got this great JPEG image.
[00:05:24] This image is being served up by this server right here on Behunts.
[00:05:29] If I want to steal it, I just do save image as.
[00:05:34] By the way, this may not be stealing depending on where you're going.
[00:05:37] We're going to save it as a file name and to download this original file name.
[00:05:40] Let's change the name to Elliot and call it Elliot.jpg and click on save.
[00:05:48] We're going to talk about image formats later, so don't worry.
[00:05:51] We'll get there.
[00:05:52] but uh xkcd can go away common work can go away stack edit can sorry for the flashbang that is
[00:05:58] not my fault i i mean this is a sound i guess i could put the ship at the ship but should we do
[00:06:06] it right now i'll do it another day i'll do it i'll do another video about how to how to make
[00:06:10] a dark mode um so anyway we got this big long one right but but i what happens if that goes away i
[00:06:16] want that image to be in my project all the time right well here's how you do it so this is actually
[00:06:21] pretty damn cool on github um you can go find the download and uh there's elliot and you can drag
[00:06:29] the picture right into the file um whoops let me see there we go you can drag it uh at least you
[00:06:38] used to be able to did they change it attaching files by dragging and dropping selector pasting
[00:06:43] them uh oh i think i have to drag it over into this window yeah i think you have to drag it into
[00:06:49] this window. There we go. Okay. So there we go. It uploaded it. And that is uniquely, that is a
[00:06:57] unique, um, thing on GitHub. Isn't that cool though? Look at that. It automatically added
[00:07:03] notes, assets, blah, blah, blah. And it put that entire thing right into my repo for me
[00:07:09] automatically. And I could put here, I could put, uh, this is an image of Elliot. I would still
[00:07:16] leave the text because why because the text becomes um the text becomes a a uh a part of it
[00:07:25] so update md images and um i think it's interesting about this is if you go to the notes directory it
[00:07:34] did not make an assets directory that's super interesting to me i did not know that but the
[00:07:40] takeaway from this is if you're using and you will you're going to be using markdown a lot
[00:07:44] when you submit tickets and different things to GitHub
[00:07:47] and you want to take a screenshot of the error
[00:07:50] or the bug or something like that.
[00:07:51] You just have to take the screenshot and drag it in
[00:07:54] and GitHub will do the rest.
[00:07:56] It'll upload it for you.
[00:07:57] And they're tired of your repo.
[00:08:00] If you remove the repo, prior repo too,
[00:08:02] it makes it go unavailable.
[00:08:03] Nice.
[00:08:03] I did find it interesting though
[00:08:06] that the link to the thing is not,
[00:08:10] Um, it does not appear to be, um, it, I mean, let's, let's, what is it?
[00:08:16] What is the URL again?
[00:08:17] So let's look at the code.
[00:08:18] The code is to get our notes assets.
[00:08:21] So it's interesting because this is suggesting that, um, we have an assets
[00:08:28] subdirectory under notes, but we can't see it, which I find super fascinating
[00:08:32] because that means it, it actually added it to our repo, even though, uh, there
[00:08:38] is, you can't, it's, I mean, what happens?
[00:08:40] if I had an assets directory. Would it put it in there? I don't know. The point is that this URL,
[00:08:45] which is a fully qualified URL, is pointing to the image in question. You can also use local
[00:08:52] images. So another way to do this, if I were to say, and this is actually what I was trying to do,
[00:09:00] you can upload the image this way. Cancel. Actually, commit image changes.
[00:09:09] yeah let's go ahead and do this so you can other way you could do that us this
[00:09:13] is what is used for issues yes it is so let's go ahead and say wait where's the
[00:09:21] upload file thing where is it I know I know it's there somewhere where is the
[00:09:26] upload file I there collapse file tree cancel blah blah blah notes oh here it
[00:09:36] is add file, upload file.
[00:09:38] So if you want the file to be in your repo
[00:09:42] instead of in your assets thing,
[00:09:43] you can click on upload, choose your files.
[00:09:45] You can also drag it here.
[00:09:47] But if you do choose file and go to our downloads,
[00:09:50] find Elliot and put him there.
[00:09:53] By the way, I'm using Windows
[00:09:55] because it's better for streaming
[00:09:56] and playing Zwift and games than Linux on the desktop.
[00:09:59] So we're doing that now it says Elliot.jpg.
[00:10:04] and now we can use what's called a local image link so we can go to uh md here uh what's wrong
[00:10:12] one we go to images here we go and go edit that file and now instead of this we could actually
[00:10:21] change this i mean i'm going to leave that in there uh or you could say or we could use a local
[00:10:28] image rep um now i can put the images reps online here but it's a bad idea i i'm a firm believer um
[00:10:38] unless you are using something unless you kind of maybe you want like a little um smiley face
[00:10:45] or something like that in line with your text um i generally think that's a bad idea anyway i would
[00:10:50] just use an emoji for that because there's plenty to cover anything i would want to do and but
[00:10:56] But usually when I have an image, it's some sort of screenshot or some illustration.
[00:10:59] And so I tend to put it as its own block with the adequate line returns before and after it.
[00:11:09] And if you do that, then you can actually do this instead.
[00:11:13] And again, just to show you that the text is optional.
[00:11:17] The text is what gets shown as alternative text.
[00:11:20] And you can go put this in here.
[00:11:26] uh no it's not possible no it's not i don't want to fight with you about that it's absolute crap
[00:11:32] um so elliot.jpg um i have 12 hour video proving it so we're gonna go ahead and preview this
[00:11:40] um and you see it's the same image the difference is is that this image is now traveling along with
[00:11:48] the rest of my source so if i'm actually if i do commit changes here um i hit click on commit
[00:11:54] changes, and I can clone this thing anytime I want to. I can clone rbxrob-ghtest1/notes,
[00:12:04] and now, um, recurse submodules. Okay, wait, what, uh, did I say notes or not notes? Couldn't
[00:12:12] resolve a repository name. Oh, it's because it's private. Whoopsie-daisy. Uh, all right, one last
[00:12:17] Last thing, sudo su-rbxrob-ghtest.
[00:12:24] I just want to show you why you might want it in there
[00:12:26] instead of in your assets, because reasons, right?
[00:12:30] So clone rbxrob-ghtest one slash notes.
[00:12:36] Let's see if we can get it.
[00:12:37] Okay, so here we go.
[00:12:38] Now it's all cloned, and there's Elliot.
[00:12:40] There's the Elliot picture.
[00:12:42] I'm not on a graphic system,
[00:12:45] so I'd have to just use file or someplace like that
[00:12:47] to check it. By the way, JPEGs are really fun places to hide confidential data. Yeah, you can
[00:12:53] put all kinds of cool things in there. You want to like hide a password or like an Easter egg,
[00:12:58] you can put them inside of JPEGs. It's really fun. So anyway, this is how all those things look
[00:13:04] from here if I were editing them for the command line, which we are not covering yet. We'll get
[00:13:09] there eventually so so that's it that's it for images um uh they are pretty basic um uh in terms
[00:13:19] of markdown images now in this particular video i'm going to go ahead and i'm going to cover very
[00:13:26] briefly um the different types of images and um i'm going to just summarize it at the very highest
[00:13:35] level so that you can go and look it up okay because i it's just such a long topic and it's
[00:13:42] more of a design topic it's less of a how to do markdown or even how to have a technical job
[00:13:49] contact content this is more about this is more about design okay but i do want to give this word
[00:13:55] this is the only video that we're going to talk about images at all um other than how to do an
[00:14:00] HTML image tag that's equivalent to what Markdown produces, this is the only time we're going to
[00:14:04] talk about images and when to use them and what types to use. And I'm going to do a very high
[00:14:11] level summary. I'm just going to describe it to you and you'll at least know what to look for.
[00:14:16] So there are two types of images in the world. There are raster images and there are vector
[00:14:24] images. Vector images are files that contain instructions about how to draw the thing,
[00:14:31] how to present the thing. And raster images are literally the data for each one of the pixelated
[00:14:40] points, the bits of the image. Now that obviously is an incredible simplification of the differences
[00:14:47] between these things, but that at the highest level is the most important thing for you to
[00:14:54] need to be a web designer to understand the value and differences of those two things so vector
[00:15:00] graphics and svg images scalable vector graphics scalable is really key there are images that
[00:15:08] originated from postscript which was invented in part by by apple who then spun it off into
[00:15:15] a company called adobe which you may have heard of that then went on to create printers that can
[00:15:20] create exactly perfect fonts that are scalable all the way up to huge banners and that they invented
[00:15:28] the idea of post script which was by the way also based on sgml sound familiar we talked about html
[00:15:34] coming from sgml if you want a deep dive on that it's pretty interesting stuff but you really don't
[00:15:38] need to all you need to know is that scalable vector graphics svgs are the industry standard
[00:15:45] for images that need to scale without losing resolution and that is any kind of graphic art
[00:15:53] that's you know presentations that have um you know maybe line art in them uh banners kind of
[00:16:01] things um anything that you would do in post and um you know uh inkscape which is a one of the
[00:16:08] number one free available um vector art uh things or um the adobe equivalent um why am i blanking on
[00:16:16] right now it's not photoshop it's illustrator illustrator illustrator so you know that's for
[00:16:22] creating line arts kinds of things now you know as soon as you take a picture of it though right and
[00:16:27] you're capturing pixels and people are saying things like oh it has a bigger sensor so it has
[00:16:32] higher resolution now you're talking about the bits world you're talking about individual little
[00:16:37] dots that are being drawn right and now you're talking about things that have resolution right
[00:16:42] an svg strictly speaking doesn't have a resolution it can be drawn anywhere at any size and that is
[00:16:50] why most people will choose to use svgs for icons and for graphics and things like that right but
[00:16:58] they are a much bigger deal and they're much much harder to render so because believe it or not
[00:17:05] raster images are easier to render because they just have to decide what color to make the pixel
[00:17:11] on the screen. And they don't have to do a bunch of complicated mathematics to decide how to draw
[00:17:16] the Bezier graph curve or whatever is included in the graphic. So even though SVGs are enabled,
[00:17:24] there's another problem with SVGs before we leave them. SVGs can also be animated. And I wish I had
[00:17:31] right now i have an animated svg uh that i made for skill stack um that has the the logo kind of
[00:17:40] pulsing and and it actually has a musical background and it has several uh easter eggs in
[00:17:46] the image that you can click on that will do different things because svgs are themselves
[00:17:52] uh xml documents uh which are in every way compatible with you know they can be shown
[00:18:00] in the web by itself and that's a very very long separate video about xml and xhtml and all of that
[00:18:07] scalable vector graphics are written in xml as so or microsoft word docs
[00:18:12] and ultimately that gets converted into postscript but you don't need to know that the point is that
[00:18:19] they can do many many other things and for that reason a lot of times scalable vector graphics are
[00:18:23] banned in fact last i heard github doesn't even allow them i think they finally gave in on that
[00:18:29] because if you allow some random person to put a scalable vector graphic onto your website you're
[00:18:37] allowing anybody who goes to that website to run code and the run code in the browser and that
[00:18:43] causes a lot of people to be very uncomfortable um it's the reason that github stopped allowing
[00:18:48] html certain html tags in the markdown and so i mean even though scalable vector graphics are much
[00:18:55] much smaller because they're just instructions right a bunch of text instructions they tend to
[00:19:00] be denied because it takes more to use them to render them and it's it's scarier because it's
[00:19:07] actually runnable code and so you can put all kinds of things in there and for better or worse
[00:19:12] and so that's one of the reasons they don't get used in fact it's it's you know people regularly
[00:19:18] hack sites by creating an SVG and getting someone to put it on their website. So there's that.
[00:19:25] The other thing you can do, but a raster image, raster image is very innocuous. There's nothing
[00:19:30] bad about a raster image, except for you have to have, depending on the resolution, you get a
[00:19:35] bigger image because you get so many little dots in there, right? And rasterization, how many dots
[00:19:40] do I have per inch or per whatever? What's my DPI? What's my, you know, these are all design terms
[00:19:45] that I don't want to get into. But ultimately, it's how clear is the image depending on what
[00:19:51] you're seeing. 72 dpi is the standard, by the way, for screens, most screens in even in 2024.
[00:19:57] So you don't need much more resolution than that. You certainly don't need 4k. If you ever try to
[00:20:02] open a 4k image on most computer screens, you know, it's way more. In fact, most sites won't
[00:20:08] even let you upload files that are that large. So raster stuff gets bigger and smaller depending
[00:20:14] on the resolution um you can always shrink down and maintain almost always you can shrink down
[00:20:20] from a higher resolution to a smaller one and maintain um you know quality but you can't go
[00:20:27] the other way you can't go the other way there there are some pretty amazing algorithms now that
[00:20:32] are coming out that are filling in the empty spaces when you're trying to make something bigger
[00:20:36] but for the most part you want the highest possible resolution and then you can shrink it down
[00:20:41] And we'll see this in HTML when you get in.
[00:20:44] But over the years, it's not as relevant as it used to be when Internet speeds are faster now.
[00:20:51] But at the time, you used to be able to provide multiple different resolutions depending on what the browser supported.
[00:20:59] And that's actually something called progressive enhancement, which we'll talk about with PWAs.
[00:21:05] We'll have a separate video about what does it even mean?
[00:21:07] What does progressive enhancement mean?
[00:21:08] Why should you care?
[00:21:10] As a designer, you should think about that, not just for web design, but in every other
[00:21:15] way, part of your world, you should think about progressive enhancement.
[00:21:18] Again, separate video about that.
[00:21:21] So you want to do, what is the minimum, what is the maximum image size that's ever going
[00:21:26] to be needed?
[00:21:26] And you take a picture at that size, take a screenshot of that size, but most of the
[00:21:30] time you're going to be shrinking stuff down because GitHub or other things are not going
[00:21:33] to let you upload images above a certain size, right?
[00:21:36] So that's a rastered image.
[00:21:38] What are the raster image formats out there?
[00:21:40] The number one format for raster image is PNG.
[00:21:44] And PNG is kind of a replacement to GIF.
[00:21:48] If you run across internet information about GIF that says that you can't use it because
[00:21:53] of copyright, that is outdated information.
[00:21:55] The copyright is no longer a thing.
[00:21:57] It's lapse-staffed for several years.
[00:21:59] So you can happily use animated GIFs.
[00:22:02] You can use the GIF format if you wish.
[00:22:03] It's just a lot efficient.
[00:22:05] The GIF format is really old.
[00:22:07] it does have a built-in bug which allows it to be animated animated gifs are built on a bug
[00:22:12] they're not built on they're built on a a bug that was uh they're a total hack that was designed
[00:22:19] to allow them to kind of come in uh you know to increase the resolution over time and so by
[00:22:25] allowing that they the people who hacked gifs to do animation they use that functionality of the
[00:22:31] gif to turn it into an animation uh that was never its intent and gifs are ridiculously inefficient
[00:22:37] and bad and you shouldn't use them unless you really want animation through gif animation
[00:22:42] um that png is the modern version of that sort of thing uh jpg is another rasterized format that is
[00:22:49] primarily used for photographs um there's tip which is you know uncompressed whatsoever format
[00:22:57] So GIF, PNG, and JPEG are all compressed formats.
[00:23:01] They have a level of compression that makes the file sizes much, much, much smaller at the cost of, you know, this compression artifacts.
[00:23:12] And I mean, that's probably too much geekery.
[00:23:16] You probably don't want to know much more than that.
[00:23:17] But I actually worked on the JPEG 2000 team for a while, working in the metadata and stuff.
[00:23:23] Speaking of metadata, we should probably mention that every single one of these image formats contains security vulnerabilities.
[00:23:31] And what I mean by security in this case, it's not like they're going to hack your computer.
[00:23:38] It means they're going to hack your location.
[00:23:39] Every single PNG is lossless.
[00:23:44] I did not know.
[00:23:44] Thank you for that.
[00:23:45] Is GIF lossless?
[00:23:47] I think GIF is compressed, right?
[00:23:49] so that actually might be a reason to pick png over jpeg because jpeg is a compressed format and
[00:23:55] i think png is also said some of the reasons very modern format png is by far there's also um
[00:24:00] was it web i forget it what's the web version the open version of gif opinion just use png
[00:24:06] seriously just use png unless it's a photograph then use tiff i mean use gif or jip are we going
[00:24:13] to fight about this just you have to just of course i did not know that uh it only supports
[00:24:19] September Excel Pro image did not know that. These are great. It's great information. So,
[00:24:24] you know, if you're going to use a JPEG, if it's a, for most things, you're going to be a JPEG,
[00:24:28] it's going to be a photo, right? You know, there's, is it WebG? I think it is. AUG. AUG is another
[00:24:35] one. There's a couple other formats that most web browsers will support, but just use PNG or JPEG.
[00:24:41] I mean, really, unless you want animated GIF, the end. There's really no more to say about that.
[00:24:46] use an SVG if you want something so that's the end of it if you want to dig into these things
[00:24:51] these people really geek out about this stuff but I was talking about privacy um I think JPEG is the
[00:24:58] biggest offender here but any camera unless you explicitly turn it off is going to include
[00:25:04] position data uh and other stuff and you know now with AI with you know facial recognition stuff
[00:25:10] like that you take a picture put on the internet you know you pretty much uh handing over privacy
[00:25:15] information all the time, even if it's your mom doing it. Um, I think the important thing to note
[00:25:20] here is you are, you might not want people to know your position, right? And by the way, there are so
[00:25:25] many ways they can analyze a picture that you've taken without GPG, without, um, GPS information,
[00:25:30] they can find out where you are. It don't just, just ask Shia LaBeouf. That's kind of a meme
[00:25:38] reference. Shia LaBeouf's, uh, Shia LaBeouf's flag. This is like a really, if you go, that's a fun
[00:25:44] rabbit hole go down that rabbit hole Shia LaBeouf tried really hard to hide a project from the
[00:25:49] internet and the internet kept finding it over and over and over again including like complex
[00:25:54] drone analogy it's really crazy so he uses JPEG these days what are you using raw using you're
[00:26:04] using PNG or JPEG world's best game capture the flag yeah capture the flag yeah you guys
[00:26:11] what I'm talking about. Anyway, people were able to figure out their location pretty easily just
[00:26:16] by looking at pictures. So, you know, I think some of the concern about GPS information being
[00:26:23] saved in a picture is a little bit overblown. Yes, it makes it super easy, but somebody who's
[00:26:29] really determined to find you is going to find you no matter what if you put a picture up there
[00:26:33] publicly, period. They could just, you know, copy the thing and look where it was. El Chapo was
[00:26:40] capture based on image metadata nice did not know that um so so there so there so when that's the
[00:26:47] last thing i had to say about images kind of a fun thing to end on um and um you know keep in mind
[00:26:53] that you know stuff should be printed um i don't know if you still care about this but i do work
[00:27:00] with educators and some of them are still stuck printing things out and giving them to their
[00:27:04] students um if you are one of these people uh raster images it's crazy to say this but raster
[00:27:12] images tend to print better than svgs in most cases if you want like a picture type thing
[00:27:19] and i i don't i can't believe i'm saying that most of the time you would be printing out
[00:27:24] uh like a screenshot or something like that you can't do an svg of a screenshot right because it
[00:27:29] has to be raster image um and and by the way if you think that you got your jpeg or your png or
[00:27:36] screenshot to go into an svg it's really not it's an svg that's encapsulated a rasterized image
[00:27:42] inside of it so you're still dealing with all those little bits and resolutions stuff like that
[00:27:45] uh yeah and zed zed's mentioning the same things right now um when you put a rasterized image
[00:27:51] inside of an svg um you still have all the same considerations with regards to rasterization and
[00:27:58] the, you know, the change in resolution and all that stuff still applies. It's just now
[00:28:01] hidden even more for me because it's embedded inside of an SVG file, which is a bunch of
[00:28:06] instructions. Right. And, um, so that is way more than you ever wanted to hear about images. That
[00:28:11] is also the only thing you're ever going to hear me say about images in the entire beginner boost,
[00:28:17] because, you know, you seriously, you could spend days just, just studying all of this stuff. Um,
[00:28:24] If you do like to geek out on, you know, video and design issues, you know, stay tuned for some of my IRL streams.
[00:28:33] I do a lot of conversations about video compression and, you know, bandwidth encoding and SRT and these are more video things.
[00:28:43] And it's probably worth mentioning that there is no, and this is the only time I'm going to mention it,
[00:28:48] there is no method of including a video inside of a Markdown file.
[00:28:54] i'm going to say it again because somebody's going to take me to task on this there is no current
[00:28:59] method of embedding a in markdown in pure markdown not without html right there is no
[00:29:08] current method of embedding a video inside of a markdown file period so that means linking to
[00:29:15] youtube videos as i have done on skillstack.io uh the closest you could get to that and i've seen
[00:29:20] people do this is they will take a screenshot image of one of their videos and they will link
[00:29:28] the image, right? And they will turn the image into a link. And let's show you how to do that
[00:29:33] right now. So if I wanted this to go, so let's say I wanted this link of Elliot to go someplace,
[00:29:41] right? Let's say I wanted it to go to Skillstack. I don't know why, but if I wanted this link to go
[00:29:48] to skill stack then all i have to do and this gets a little messy is i have to take that image
[00:29:52] and treat it as if it were text and then i can do the same thing as before i can link it to i can
[00:29:58] link it to skill stack or wherever uh iframes iframes are not marked down they are html so
[00:30:04] that's what i stand by what i said so um so there you go so you got the first elliot link and then
[00:30:11] we have the second one but this second one is now hotlinked see how see how when i hold my mouse over
[00:30:17] the top of it, it has a thumb, and I can click on it, and that will take me, changes me, that'd be
[00:30:22] saved. Yeah, we're not going to leave it. So, see down here in the bottom left is CiscoStack.io.
[00:30:26] So, the point is that this one is, this one is, is this one hotlinked? Oh, interesting. Because we
[00:30:34] did that other thing, it actually is going to show us a private image. That's cool. That's a,
[00:30:37] that's a GitHub thing. That automatically made, turned our picture into a link as well. That's,
[00:30:42] that's we did not specifically do that that it added that um so so if you go here and you click
[00:30:48] on here this will go to oh my god eyes burning actually i can fix this i have i there we go
[00:30:55] so so there um there we go and that is that's it um so now you know everything there is to know
[00:31:04] about images on the web and images in markdown and how to link to use images to link to other
[00:31:10] things. Um, Pandoc supports MOV and MP4 when converted to HTML. Um, yeah, I have to look at
[00:31:21] that. Yeah. But the real question is, do you really want to store your images inside of your
[00:31:27] documentation repo? Some of you might, um, in general, when using video, in my opinion,
[00:31:32] it's better to link to video on YouTube, even though it gives YouTube control. Um, I think,
[00:31:38] yeah you can you can definitely link like click on files and have those files be downloaded
[00:31:45] from your localized location whether it be a pdf or a movie file or a sound file
[00:31:52] any of the multimedia sorts of things need to be linked to just a reminder make sure you watch the
[00:31:58] video about the different ways to use the web markdown very solidly is in the documentation
[00:32:06] uh, method of using the web. Um, as soon as you start talking about video and sound and stuff
[00:32:11] like that, you're kind of moving over into sort of the broadcast publishing, uh, media sort of
[00:32:16] web usage. And, um, you know, they do kind of go together, but if you kind of think of those two
[00:32:24] things as two separate things, I think you'll survive more in the world of documentation.
[00:32:28] Um, I, of course, in your Zettelcast and I would never, GitHub, if I have something like
[00:32:34] two, three, 4,000 Zettelkasten entries. If those were all, if those all had a, just even a single
[00:32:39] raster image in them, my Zettelkasten would be so big, GitHub would probably not allow it anymore.
[00:32:43] So I think, you know, separation of media is a thing. I mean, God, just think about, I think I'm
[00:32:51] over what, 3,000 videos on YouTube now. Imagine if every one of those videos was an MP4 and I had
[00:32:57] I was hosting it on my own server. No, it would not be a thing. So you take advantage of the
[00:33:05] systems we have. Um, this is supposed to be a video about, you know, how to create images and
[00:33:10] image links, uh, as well as a breakdown of the image summarizes, uh, you got some bonus content
[00:33:16] in there as well, I guess. Um, thank you. And we do have one more video about Markdown and that's
[00:33:23] related to putting maths equations and stuff like that inside of your markdown. All right.
