# 🌐 4 Main Types of Web Usage: Documents, Apps, Streaming, and Query/AI

Explains four main uses of the web: the document web, the app web, the streaming web, and the query or AI web. Argues that documents and apps should be kept separate where possible, because needing JavaScript to display an article hurts text-based browsing and accessibility. Notes that making a basic web document does not require JavaScript.

Chapters:
0:00 Why people fight about web technology
0:42 The document web and its original purpose
2:58 The app web and interactive content
3:53 JavaScript dependencies, text browsers, and accessibility
5:39 Keep documents and apps separate
6:31 The streaming or broadcast web
7:45 The query or AI web
9:34 Recap and why it matters for development

`#webdevelopment #web #html #javascript #accessibility #worldwideweb #ai #techjobs #learning`

## Category

Education

## Transcription

[00:00:00] Okay. Oh, I made the mistake of reading YouTube comments. Don't ever do that. It's a horrible
[00:00:06] idea. Stick with me here. Okay. So the web, we talked about the web already. And I'm going to
[00:00:15] talk about one of the topics that people fight about the most when it comes to web technology.
[00:00:21] In fact, I would go so far as to say that almost all of the fights that happen about
[00:00:29] web-related technologies and approaches to the web come down to a basic difference of opinion
[00:00:35] and a different base usage for the web. So hear me out. The web started out, as I did in another
[00:00:42] very long video about the history of the web. You can watch it if you want. Go look at that.
[00:00:47] The web started out as a way to share email. Bottom line, put a whole bunch of email on a server,
[00:00:55] There's first some clickable links in there with pictures of CERN collisions and stuff like that.
[00:01:03] And you get the World Wide Web that was invented at CERN by Tim Berners-Lee.
[00:01:06] It was basically a place to put documents and it was a website.
[00:01:11] Website is a collection of documents that have pictures potentially and hyperlinks.
[00:01:15] You can click on there and go between the documents.
[00:01:17] That is the web.
[00:01:19] That is the fundamental use of the World Wide Web.
[00:01:23] And one of my biggest complaints is that the modern web in 2024 has become so much more than that that we've kind of lost track of the fact that the original intent of the World Wide Web was to share static documentation that changed on occasion, but it didn't depend on some real-time interaction.
[00:01:43] It was like, give me the resources, give me the picture, give me the text, and then show it to me, and maybe I can even cache it and keep it locally, right, so I have a copy on my phone or something.
[00:01:52] that was the original intent of the world wide web it solved a big big problem how do we share
[00:01:57] documents without spamming everybody in email and it worked and it still works to this day
[00:02:02] and if you go um hear about tim bernersley's complaints about the web today his primary
[00:02:07] complaint is that the web has lost its way it just doesn't know about that base usage of the web so
[00:02:14] what other ways are is the web being used today and and how is this creating um you know division
[00:02:22] among web developers as well as just absolute confusion and unusability in the web so so the
[00:02:29] very first usage of the web and i think it should still be the primary usage is for document exchange
[00:02:36] that means you take a document and i mean a document with sections articles and everything
[00:02:40] and we'll get into that in another video when we talk about html markdown exchanging documents rich
[00:02:46] media documents documents that may have a picture or something in there but for the most part they're
[00:02:53] the kind of documents that could be printed into a book and you could use the book instead right
[00:02:58] that's the fundamental use of the web now that kind of grew right the first time somebody wanted
[00:03:04] an interactive graph right then that document kind of changed because that interactive graph
[00:03:10] where you can change the numbers on the graph and stuff started turning it wasn't a document anymore
[00:03:15] at that point right because even though there might be a way to print it you know being able
[00:03:20] to interact with the graph and change the numbers or drag and drop now that's no longer a document
[00:03:26] now it's kind of an application right and this is the beginning of the biggest division in the
[00:03:32] entire internet when it comes to the world wide web is that you have people that are making apps
[00:03:37] and you have people that are making documents and you have people that are mixing the two up
[00:03:44] and um and so that becomes a really bad problem because now you have content you know that could
[00:03:53] otherwise be consumed like documents and i remember i don't know if this is still true but
[00:03:58] at one point i won't say the language but there was one particular language that had a documentation
[00:04:03] site that could not be viewed without javascript support and when we get when we get down later on
[00:04:10] when we start talking about the terminal we're going to talk about using um research tools from
[00:04:14] the terminal such as links and w3m and how to do text-based browsing people think why would i ever
[00:04:19] do that the main reason to do that is because i can i can find things in a fraction of the time
[00:04:23] we're talking 1 30th or 1 100th of the time that it takes somebody to do with a graphic-based web
[00:04:29] browser and i'll show you how to do that because you want to be able to get that research as fast
[00:04:33] as possible in the world which had gpt still being able to search the worldwide web from the command
[00:04:38] online is extremely valuable. But when your language or your site or your blog decides to
[00:04:44] create a JavaScript dependency for what is otherwise an article and a document, just so
[00:04:50] that it can be rendered properly, you've now stopped that from being used. Not only that,
[00:04:55] you probably violated a number of things that allow it to be viewed by those who are blind
[00:04:59] or deaf. And we will talk about that a little bit later, perhaps in a video about all the people,
[00:05:05] including Pizza Hut, who was sued and lost by the blind community and others because their site
[00:05:13] was an app and it didn't need to be an app. Okay. So we have the document web and we have the,
[00:05:19] what I call the app web. This is just as populated by div soup, which we'll talk about when we get
[00:05:24] into HTML, but it's mostly, it's turned the web worldwide web into a framework for distributing
[00:05:33] web applications. And I think that's fine. The problem is, as I said already, is the mixing of
[00:05:39] the document web with the app web. When you mix those two together, you get something that neither
[00:05:45] is a very good web app, nor can it be used as a document, right? And so the plea that I will put
[00:05:52] right now in this video is don't mix the two. When possible, separate out your documentation
[00:06:01] from, thank you for the happy, happy, separate out your documentation from your apps. Okay.
[00:06:06] Because, because if you have, if you have, you can have your interactive, awesome app thing. It's
[00:06:12] one of the reasons that I like view so much because view is very modular. You can have an
[00:06:16] interactive element of your document and it doesn't kill the rest of your document. It still
[00:06:20] displays and can, you know, your view source is readable and all of that. Okay. So you have the
[00:06:25] document web and you have the app web, right? And there's still, I think there's, there's two other
[00:06:31] forms of web that are emerging. Um, there's the streaming web, uh, or the rich media web.
[00:06:38] And that includes, uh, I mean, people forget this, but you know, uh, Netflix, Disney, um,
[00:06:45] you know, Amazon prime. I mean, when you go to use Amazon prime, you don't even realize you're
[00:06:50] using the web anymore but that is all web tech right so we have what i would call the streaming
[00:06:55] web uh or you know the content delivery web stream but i call it the streaming web the streaming web
[00:07:01] is largely this what you're watching right now you're watching multimedia videos it's basically
[00:07:06] the broadcast web um streaming broadcast whatever you want to call it it is web tech i know it's
[00:07:12] hard to believe but you are now participating in web technology but you almost change your
[00:07:18] your brain mode when you go to consume that kind of web, right? You're like, no, I'm using, it's
[00:07:23] like my, my replacement for, you know, the radio or the TV. It's, it's the streaming web. It's the,
[00:07:28] it's the broadcasting web. And I, I still feel like, um, that that is a part of a part of the
[00:07:35] web. Um, uh, hyper, yeah. Hypermedia goes back to the sixties. Absolutely. Um, but Berners-Lee
[00:07:41] didn't invent it. He just applied that technique. That's a good clarification. Thank you, Ronnie.
[00:07:45] So, so we have those three types, right? Now I believe that there's a third type of web and this, you could call, I used to call it the conversational web. Um, but I would call it the AI web and the, the AI web is just the web being used as an excuse to convey AI information and, um, whether it be auto-generated. Um, I mean, it kind of overlaps with the application web, but I, I feel like it's the web as a transport medium.
[00:08:15] for AI. And, and it's, it's basically our method of querying, uh, AI. So more and more of the big,
[00:08:23] like the chat GPTs and the Gemini's and the Googles and all that, these, these things are
[00:08:27] coming about and we are talking to them and they are answering us. So there's kind of like this
[00:08:32] AI web, which is its own thing, in my opinion. Um, you know, it's being totally backed by AI
[00:08:40] engines, and the method of, you know, the method that it communicates with us is sort of based on
[00:08:48] some of the app web and other things like that, but it's fundamentally about the interacting with
[00:08:53] AI. And that, we're going to see AI hit all the other areas, but you could also call this,
[00:09:00] this is the AI web, I would have called conversational web before, or the search web,
[00:09:05] right um that is its own beast right it's its own beast being able to query and get data out of the
[00:09:13] web and get it back that that is you know it's yes it's an app it's not really a document right
[00:09:19] it's formatted into documents but it's it's largely about provide the web itself is providing
[00:09:24] the front end to data query uh and in this in this day and age that that data querying is ai web so
[00:09:31] So that would be the fourth major category for the web that I would put.
[00:09:34] So the four categories for me are the document web, the original web, the app web, which
[00:09:42] is the web as a transport medium for applications, the streaming web or the broadcast web that
[00:09:49] includes radio and video like this, and the query web or the AI web, which is I'm getting
[00:09:56] data and I want data back, whatever that is.
[00:09:59] usually there's going to be an ai or there's some large amount of data query involved there
[00:10:03] those are the four types of web and as we go into web development you know when the reason
[00:10:08] i have to clarify what the different uses of the web are the primary uses and and when we because
[00:10:14] when we talk about web development people are always like what are you talking about making
[00:10:17] a basic website that does that mean i have to know how to do x or y i'm like no that we're
[00:10:23] just talking about making a document so so that i have to say we're not going to be making apps
[00:10:28] like what do you mean we're not learning javascript i can't make a website without javascript you
[00:10:32] absolutely can you can make a web document without it right and that is the fundamental
[00:10:37] reason for this video uh proceed to leave your negative comments below if you disagree
[00:10:43] i'm having a bad day okay talk to you later
