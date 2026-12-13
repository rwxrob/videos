# Browser Comparisons. W3M vs Lynx. Vivaldi is Chromium. Lie About User-Agent. Bookmarks in YAML.

From 2021. I may have changed my mind on some of this.

Compares the text-mode browsers w3m and Lynx on speed, default setup, rendering of sites, tables and indentation, and why Lynx may need a different user-agent string to load some sites. Concludes that w3m has the better default experience, while a configured Lynx remains preferable for reading and scanning text. Later covers some Bash and GitHub profile cleanup, then explores the Vivaldi browser and finds that it is built on Chromium.

So far the *new* w3m looks faster, easier to install and work with, and just plain better than Lynx, it's ancient progenitor who started it all. I'm seriously considering a change.

Chapters:
0:00 Starting up and why w3m looks promising
5:42 Who still uses text-based browsers
11:48 First speed tests of w3m and Lynx
20:55 Why reconsider w3m over Lynx
26:46 Dev.to, JavaScript and HTML5 support in Lynx
37:44 What about the Browsh browser
42:38 Site comparisons in w3m and Lynx
50:19 Fixing the Lynx user-agent configuration
54:53 Comparing DuckDuckGo results and a large table
59:17 Comparing Google search results
1:06:01 Color schemes, spacing and readability
1:14:54 Lie about your user agent in Lynx
1:20:09 Default Lynx colors and indentation
1:26:55 Initial conclusions about w3m and Lynx
1:36:18 Text justification and default user experience
1:43:39 Comparing table rendering
1:48:02 Can w3m indent paragraphs like Lynx
1:56:44 w3m settings and project design decisions
2:06:02 Final verdict: staying with Lynx
2:11:41 Break with chat banter, no video
4:55:44 Imposter syndrome and certification videos
5:02:06 GitHub profile cleanup and Bash functions
5:10:01 What is Vivaldi and why care
5:13:57 Trying to install Vivaldi and apt search tips
5:22:20 Opening the Vivaldi website in text browsers
5:27:16 Where to find the stream chat link
5:36:35 Proprietary code, Mozilla and privacy
5:45:04 Note taking and other Vivaldi features
5:49:37 Installing and customizing Vivaldi
5:56:49 Confirming Vivaldi is built on Chromium
6:00:01 Suckless surf
6:01:05 Bookmarks in YAML
6:04:14 CanIUse check, Vivaldi verdict and wrap-up

`#w3m #lynx #linux #terminal #vivaldi #browsers #useragent #chromium #bash`

## Category

Science & Technology

## Transcription

[00:00:00] *sad music*
[00:00:30] Thank you.
[00:01:00] Thank you.
[00:01:30] Thank you.
[00:02:00] Okay, I think I'm just going to go ahead and write up the note, the log about it, and then
[00:02:20] while people trickle in who want to ask questions about it, then I'll talk about it.
[00:02:23] Because I know some people are going to have interest in this.
[00:02:30] It looks like W3M might actually finally be better than Lynx.
[00:02:58] I have claimed it was better for years, but the last time I compared it was no contest.
[00:03:18] was slower, tried to be a graphic browser, up until recently my reasons for picking links
[00:03:43] had more to do with bad decisions from the W3M team.
[00:03:50] It tried too hard.
[00:03:59] It was slower for text browsing.
[00:04:13] to render graphics it was it was slower over text browsing it it was kind of
[00:04:35] like it wanted to be a graphics browser still, and that really slowed it all down, and that's
[00:04:44] not just my opinion. You can go out and find other people who share that opinion, links
[00:04:52] versus W3M, and I found it to be true. This comparison on Slant takes a little bit longer
[00:05:01] to get to. I'm using W3M right now, which, as you can tell, is already slower.
[00:05:05] I mean, it pulled up the page faster, but the browsing is way slower because I have to, like, position the cursor on things before I can click on them.
[00:05:14] That can be changed, and that's probably better behavior out of the box for most people, but I hate it because it's so slow.
[00:05:21] I'm going to take some adjustment.
[00:05:24] So here it says, when comparing WTM versus Lynx, the Slank community recommends Lynx for most people.
[00:05:32] In the question, what are the best web browsers for Linux, Lynx is ranked 22nd, while W3M is ranked 25th.
[00:05:38] This is not a fair analysis, if you ask me, and you go through it.
[00:05:42] You can tell that the primary number of users that are left over that use text-based browsers, which is almost none, right?
[00:05:49] 0.001% of all web browsers are using text-based browsers because people are stupid, and they don't realize how fast text-based browsing can be.
[00:05:58] They don't have any intention of learning it, or they don't know about it.
[00:06:01] And they just want their pretty graphics.
[00:06:03] But people who do understand it and know how fast it is tend to be old timers like me.
[00:06:09] There are a few new people who have discovered it.
[00:06:12] I've never met somebody under 30 who knew about a text-based browsing on their own.
[00:06:22] They all were told about it by some old crony.
[00:06:25] So, you know, it's like, but then once they find it, they're like, oh, this is nice, right?
[00:06:31] so so that's probably why links is still high that all that little rant was about
[00:06:35] just talking about why i think links is better uh higher rated on this particular thing but if you
[00:06:40] read if you get in and read it you see that it's it's kind of skewed being a text only browser that
[00:06:47] runs inside the terminal makes links very lightweight and minimal since it doesn't need
[00:06:51] much resources yeah well so is you know w3m uh that's the most important reason people use it
[00:06:57] Well, that's the same thing that W3M has.
[00:06:59] So W3M is 25.
[00:07:01] It's mostly because Lynx has got the popularity.
[00:07:05] The most common questions, browser for Linux.
[00:07:07] What's the best browser that runs in the terminal?
[00:07:09] Best Linux file pagers?
[00:07:13] Well, that's good that people are asking the question.
[00:07:14] That means that somebody else is probably thinking about it.
[00:07:17] And there's a pros and cons page.
[00:07:19] Support for several elements not found in terminal browsers.
[00:07:24] This is a big deal.
[00:07:27] And that many of 3M's of the advantages of C are overtaking links.
[00:07:49] So it supports all HTML5 elements. Better HTML5 support element.
[00:08:03] Better. And this is a big deal and I'm gonna I'm gonna show you an example of
[00:08:11] that, a very specific example of that that led to me making this decision. So
[00:08:17] So all W3 is, okay, blah, blah, blah, let me keep going down here, wait, all right, let's
[00:08:31] see, like images, tables, tabs, and frames, all right, so it does tabs, tables, and frames,
[00:08:39] and images, but the problem is in the past is it did the images, it downloaded the images
[00:08:42] without asking you and from what i'm seeing it doesn't do that anymore uh which is really good
[00:08:48] because you don't want to waste time waiting for images to download or enter your text page the
[00:08:52] whole point is being wicked fast um w3m can be downloaded as an emacs plugin which is great
[00:09:01] people love emacs uh it's lightweight so is links wait these are the pros for links yeah i don't
[00:09:10] No, let's see.
[00:09:10] Since links does not load images or any case.
[00:09:16] So this used to be true, and I don't think this is true anymore.
[00:09:20] Since links does not load images or graphical content, just like crawlers,
[00:09:25] one of these could be to test their website and see how.
[00:09:28] By the way, there is something it does that's really great.
[00:09:32] You see, this is the – it shows you all of the resources that it fetched.
[00:09:41] And not only that, but it shows you the HTTP header information.
[00:09:45] So W3M – I mean, Lynx does this, but it's a little bit harder to get to.
[00:09:50] Lynx does this by default in the information page.
[00:09:53] It gives you all the information about the page.
[00:09:54] The certificate – it has really great certificate support.
[00:09:59] It shows you any DNS prefixes that happened.
[00:10:02] See, this does make me leery.
[00:10:07] It's like, did it actually get these images or did it not?
[00:10:10] I think it's not getting them.
[00:10:12] And I'm going to do some time comparisons just to show you.
[00:10:17] So anyway, that's a thing.
[00:10:23] I don't like that I have to do shift B to go back.
[00:10:29] I think it does a head against these probably yeah I don't know but so uh links does not let
[00:10:37] images and graphical account content all right I'm going to do a couple I'm going to do three
[00:10:42] specific things that really won me over that I happened to experience while I was testing it
[00:10:48] and I'll get to those in a bit so text-based only links to text-based we don't need those
[00:10:54] the thing is is that this actually compares all these other browsers to to links and it's not
[00:10:58] you know that's not a fair comparison so uh but uh the the the one really powerful argument
[00:11:08] against links from w3cm is that it's more modern it's more maintained and it supports more of the
[00:11:15] elements i could give a crap about it supporting images in fact that was a big count against it
[00:11:20] because it would i remember one time i used it it tried to render the image in that place as text
[00:11:25] and i was like what is this thing doing this is bad i mean it's like really bad it's taking away
[00:11:31] from everything else and i just i just didn't want anything to do with it after that i was like this
[00:11:36] is not what i want i want a consistent experience where you know words and stuff appear in relatively
[00:11:41] close um position and are well formatted now based on that criteria i want to show you two pages
[00:11:48] so here is and you can also check the the time here so if we do links right if I open up uh just
[00:11:59] my plain old rwx it's got a css grid rob.live watch how long it takes one two all right there
[00:12:07] was a little bit of time it it displays them at the top you know this is my site okay now if I do
[00:12:14] the same thing and uh i hate that links see this is an annoying thing that links does is it warns
[00:12:21] you about user agent strings watch this though w3m on did you see how fast that loaded
[00:12:27] it's not even a competition seriously it's not even a competition i mean it uh watch again
[00:12:40] I don't even know what it was doing.
[00:12:42] I thought I'd gotten Lynx pretty down pretty fast,
[00:12:45] but watch W3M.
[00:12:45] This is without any tweaking.
[00:12:47] Lynx out of the gate is not that fast.
[00:12:50] And I personally believe it's because of,
[00:12:55] I don't know this,
[00:12:56] but I have a feeling that W3M uses concurrency
[00:13:01] and that Lynx doesn't.
[00:13:05] I don't know that,
[00:13:06] but I have a feeling that's what's going on.
[00:13:08] Because it was made back in a time when there weren't multiple CPUs.
[00:13:11] And I don't think the code base has been reverted to use concurrency.
[00:13:14] And that's the only explanation I have.
[00:13:17] I mean, this is ridiculously faster.
[00:13:19] Boom.
[00:13:20] There.
[00:13:21] All right.
[00:13:22] So we do the same one.
[00:13:23] We do the same thing with links.
[00:13:25] No.
[00:13:26] All right.
[00:13:27] And this is a tiny page.
[00:13:29] I mean, this is a teeny, teeny, tiny page.
[00:13:31] So watch.
[00:13:34] Boom.
[00:13:36] Comes right in.
[00:13:37] Right?
[00:13:38] So, and it, I mean, the other, I mean, it has some navigational things that I want to
[00:13:43] change, but, but I tell you what, it's going to be more intuitive to more people.
[00:13:47] W3M, and that's, okay, so let me go through all the reasons.
[00:13:51] Better support for HTML elements, less zero tweaking out of the box.
[00:14:07] modern concurrency, just plain faster, image loading no longer automatic, Vim
[00:14:37] bindings default.
[00:14:39] I think it has
[00:14:54] maybe W3M is cached or something.
[00:14:58] It appears to load faster.
[00:14:59] No.
[00:15:07] well i mean even if it is so let's let's talk about that okay so i i i went last night i went
[00:15:17] to test w3m against that same site and i never ever loaded the site with w3m before ever i just
[00:15:24] installed w3m and i had the same experience but even if even if it were caching it um
[00:15:31] I mean you know I kind of I like links I don't I don't like throwing it out it's like many things
[00:15:37] you know I don't I don't like you know changing stuff let's see what RWSGG looks like one two
[00:15:43] wow that was fast I like the color scheme better too the default color scheme I didn't have to
[00:15:48] tweak the colors at all the default color scheme just works so one two so that was fine
[00:15:55] these are colors that i picked now one of the advantages you can change your bindings you can
[00:16:01] change your i see how links when i push my up and down it goes to the next link on the page
[00:16:06] i prefer that actually i i prefer like and you can totally change that i just it's i see why
[00:16:13] they did it the way they did because beginners don't you know they don't they don't want this
[00:16:17] kind of thing the thing is bad about that is if is that uh uh that's less crud is much newer
[00:16:25] code base yeah oh it's so new yeah yeah it's definitely newer um and in termite i don't see
[00:16:34] upper menu well what is termite um that's not a menu are you talking about rwhtg this here is
[00:16:44] just an unordered list if you're if you can't render an unordered list I don't know what to
[00:16:47] tell you so so that's that's not a okay so see this is this is a little bit annoying see this
[00:16:57] when you come but I actually think I might give it a shot because in order to go on a link to
[00:17:03] click on a link you have to like navigate over it oh here's something else some of you are gonna
[00:17:07] like this. I hate it. You can use the browser. You can use your mouse. Yeah. You can browse
[00:17:14] links with your, with your, with your mouse. Yeah, I know. So yeah, you can, you can like
[00:17:22] browse it with your mouse. Uh, WCM. Look, I haven't changed it yet. I'm just considering
[00:17:28] changing. Okay. Uh, it, well, it definitely, I don't know if it does. We're going to do
[00:17:34] some research here and figure it out. But guys, look at this W3M. This is not the same W3M as
[00:17:41] before. It's not. It's totally different. So, the W3M that I knew... By the way, to accept,
[00:17:55] you have to push enter instead. Uh-oh. What's up with that? Oh, well, that's why. I was opening
[00:18:06] Discord. It's not going to work. Check this out. If you go some weird code base. No, some weird
[00:18:16] code base. W3M's been around for a very long time. The difference is that we need to find a site that
[00:18:23] has a single graphic in it I wonder if host 8080 remember we've been working on
[00:18:34] this web page w3m is actually faster than up it's not up all right let's try
[00:18:46] something here, not found using, oh right, has plugins, I didn't know, yeah, the config is a huge
[00:19:04] turnoff, I'm glad you mentioned that, because let's actually talk about that, I'm trying to
[00:19:08] keep organized here, but, so, the single greatest reason to abandon links, so, okay, I'm going to
[00:19:14] tell you my story. All right, so get ready. Let me go get my coffee. I'll tell you story time.
[00:19:44] Let's go.
[00:20:14] Thank you.
[00:20:44] Why I consider WTM, thank you for the mute notification.
[00:21:08] Plugin support, I can make a chroma plugin, right.
[00:21:14] Okay, so here's how it goes.
[00:21:18] I've been using Lynx for a very long time, probably since 96, 7 at least.
[00:21:23] And it was taught to me by others, and it's been the famous thing forever.
[00:21:28] And it was not the only text-based browser in town for a long time.
[00:21:32] And sometime between then and 2021, a number of other text-based browsers, upstarts, tried to come onto the scene and take over.
[00:21:42] And they all sucked when they started.
[00:21:44] Elinks, Elinks with a Y, I mean, there's like so many of them, and W3M.
[00:21:50] And all along that time, yeah, along that time, W3M was there.
[00:21:57] When W3M came onto the scene, it was really, yeah, we read about the Chromium fiasco.
[00:22:02] When W3M came onto the scene, it was designed to be more of a converter for HTML into text
[00:22:10] so that you could use it in your text-based email application like Mutt.
[00:22:16] And I still use Mutt a lot.
[00:22:18] So it was good for that.
[00:22:20] And that's what it was meant to do.
[00:22:22] And then it kind of grew up.
[00:22:24] I don't know what happened.
[00:22:24] And then so fast forward to like 2019, I was using Lynx.
[00:22:31] And I remember overhearing in another forum, I don't remember who it was,
[00:22:34] but someone was literally like bad-mouthing me in another forum saying,
[00:22:40] yeah, he uses links for everything and he should be using W3M because W3M is superior and everybody
[00:22:44] knows it and blah, blah, blah. And I was like, no, it's not. And I went through and I showed all
[00:22:50] the points where W3M fails versus links. And on almost every one of those points in a recent
[00:22:56] evaluation, W3M wins now. And so I'm the kind of guy where if I have new information, you know
[00:23:03] that I'm going to change, even if I have to say, look, this is the way it was before and it's not
[00:23:08] that way anymore the GitLab GitHub thing comes to mind you know uh I just I just when there's
[00:23:15] new information sometimes it'll beat it uh Chromium has big problems we're not going to
[00:23:20] talk about Chromium right now we're just talking about text-based browsers uh and okay so I tried
[00:23:27] w3m i tried w3m in 2019 and i swear in 2019 it did not it did what it would do is when you
[00:23:38] rendered your page it would try to draw the images and i saw that that was the default
[00:23:45] and so i saw that and i never ever wanted to see it again after that i was like i am done with this
[00:23:52] thing and either i have a really bad memory of the experience that's possible uh could have been
[00:23:58] maybe another browser or that was the one that didn't do it but i was like okay you know it's
[00:24:02] time to compare it so what brought me to change my mind what brought me to try to consider w3m
[00:24:06] again despite everyone saying you know i'm really doubling down saying you're stupid for not using
[00:24:11] w3m uh had had the w3m image plug installed that's what it was i don't even know what that means
[00:24:17] but apparently there's an image plugin when i saw that i i seriously i i was so totally uh
[00:24:28] it which one links renders github winky no it doesn't no github's fine git lab doesn't even
[00:24:35] render but we're gonna get there i promise so that's part of the story all right so the first
[00:24:40] thing that brought me to consider is like um yeah well that's that's fine it's gonna w3m
[00:24:47] That's because it has to.
[00:24:49] It's doing the best thing it can
[00:24:50] with a site that's not meant to be viewed
[00:24:51] with a text-based browser.
[00:24:53] Okay, so why would I look at W3M again?
[00:24:57] So over the last week,
[00:25:00] I've been getting from Sackfish and other people,
[00:25:01] I've had a lot of people asking me about links.
[00:25:05] I had somebody straight up yell at me almost in the chat
[00:25:08] and say, you didn't tell how to configure links.
[00:25:11] It's like really a pain in the butt and it's hard to do.
[00:25:13] Was that you, Sackfish?
[00:25:17] they were really going off on me man they were like they were like dude i'm like chill out um
[00:25:24] and and there was but but the thing of it is is that that that anger i'm i'm my i make a you know
[00:25:31] a point of making things easy for people and so i was actually talking about uh do i don't do image
[00:25:38] viewers if i need images i just open up with a graphic web browser so i um you know i to make
[00:25:46] things easier of course i immediately started thinking about well how can i bundle links i even
[00:25:51] wrote a note right here my notebook where's my notebook oh it's in the other room my notebook
[00:25:55] it says easy links you know and i was like okay i'm gonna make it so that you can run this thing
[00:26:01] and it's going to configure links the way it should be and it's going to do all this thing
[00:26:04] and so i was thinking about that while i was having coffee and you know showering or in the
[00:26:09] bathtub and i'm thinking to myself okay this that's a lot of work right and i really believe
[00:26:19] in text-based browsing because it's so much faster than than than other browsing so i said okay i
[00:26:23] tell you what i at least okay and then so that was but that was not enough um uh and a symbolic
[00:26:31] link from links to w3m force your future self to use it that's what i've already done actually tim
[00:26:35] i've already done it i've already switched over all my duck my duck commands and my question
[00:26:39] marks and everything they all use w3m right now as a test so that wasn't enough the whole easy
[00:26:46] links thing i was still dead set on using links until last night last night good old green jenny
[00:26:52] says so i went off on one of my rants against dev.to and i believe it's justified i still
[00:27:00] am really annoyed by that organization uh but one of my primary complaints against them
[00:27:07] i have to eat as crow and my and i'm just going to say it like i i love to rant but when i'm wrong
[00:27:15] i'm going to tell you i'm wrong and i was wrong about one very important thing with dev.to
[00:27:20] and so last night while i was ranting about dev.to not supporting javascript and not supporting
[00:27:26] blind people and all these other things and i've always known in the back of my head and i've said
[00:27:30] sometimes that you can still support blind people through accessibility with javascript even if you
[00:27:34] don't support javascript right so so so i i was i was saying that that up to that point if the site
[00:27:45] didn't work in links that means it didn't support blind people and it didn't have uh it didn't have
[00:27:52] javascript support and or whatever and i always knew that there was like a gray area where they
[00:27:56] might actually be doing it, but nine times out of ten from my experience, every time I go to a site
[00:28:00] that I rant about that I can't view, it's because I can't view, it's because they're doing things
[00:28:05] they're not supposed to be doing that don't work everywhere else. And then links fucking let me
[00:28:11] down. All right, watch this. Okay, no page in links, right? At all. Rant comes from Rob about
[00:28:22] how horrible the site is and everything.
[00:28:24] Guess who deserves the blame on this one?
[00:28:26] Not dev.to.
[00:28:29] Not for that particular
[00:28:30] point. Because
[00:28:32] it looks beautiful in W3M.
[00:28:35] That is reason enough right there
[00:28:39] for me to drop links
[00:28:40] like a fucking stone.
[00:28:42] An ancient stone that it is.
[00:28:45] Because
[00:28:45] now you have
[00:28:47] just because
[00:28:49] uh the reason it turns out is that links does not support the full list of html5 elements
[00:28:58] and when i when i started realizing this over the course of the last that's why i wasn't streaming
[00:29:06] i could not believe it i was like testing everything out i was like
[00:29:09] links does not support the standard html5 element set
[00:29:13] that's a deal breaker I'll never look at it again another thing I tried to do okay so this is see
[00:29:24] this right here see this user agent string right here so I mean you got to understand I really
[00:29:29] tried to save my links I tried I went in I changed my configuration to say uh had backwards
[00:29:37] compatibility i i think it should have too but still i don't know i i i do not know the exact
[00:29:43] specific uh yeah that's what we were just saying w3m works with dev.to links does not so of the
[00:29:51] many things that i attempted to make links work uh i said i went and i changed the user agent string
[00:29:58] and i uh even took links out of it so it's appearing as mozilla when it goes i thought
[00:30:03] maybe they were blocking it jenny suggested maybe it was a bot and i was like it was considering it
[00:30:08] a bot and the more the more i kept peeling back the layers and i haven't got absolute definitive
[00:30:13] proof of this the more i kept peeling back the layers the more i'm starting to realize
[00:30:17] that lynx is not html5 compatible
[00:30:20] yeah how hard it is for me to say those words it is really hard it gives me goosebumps that i have
[00:30:29] to say those words i can't i hate that i have to say that here's another thing that happened
[00:30:37] when i pulled up the dev.to thing with w3m you got to understand the last time i used w3m i got a
[00:30:43] bunch of crappy images and i'm like wait a second this interface is totally different i don't
[00:30:47] remember this interface it's kind of good it works with my colors it's transparency it's got it's
[00:30:51] got naturally vi bandings already in it it's got this this you know i'm like this is not the w3m
[00:30:56] that i saw in 2019 even and as vera suggests i probably saw one of these one of these with the
[00:31:03] image plug-in activated which i would never use so then i said wait this isn't this thing going to
[00:31:08] show me like weird images i'm still not convinced it doesn't i swear it takes me forever i need to
[00:31:13] find a page that has images on it so i can test it so uh yeah let's do this i i have i have i know
[00:31:22] of a page specifically that has an image on it because I just used it. Let's try this right now.
[00:31:27] So w3m localhost 8080/linux. This page has an image on it.
[00:31:36] ah look at that i can't load it oh maybe i need http in there
[00:31:43] oh there it is
[00:31:47] i've heard it i've heard brow.sh is supposed to be pretty good
[00:31:55] i don't know i don't know if it's boy look all i'm telling you is that it does not render
[00:32:06] a page that
[00:32:08] W3M manages to render.
[00:32:10] I don't know all the reasons, but I tell you what,
[00:32:12] I don't care at this point. I'm making
[00:32:14] the change.
[00:32:15] Anything
[00:32:18] that a modern browser can? What?
[00:32:20] Browser? Brow.sh?
[00:32:22] Not with JavaScript. Does it
[00:32:26] actually have JavaScript support?
[00:32:27] Does it have JS support also?
[00:32:30] That would get really interesting.
[00:32:36] don't know I think I think we might be headed toward a future where that's a
[00:32:40] thing so but w3m already looks really good so here is the alt text for that for
[00:32:46] the Linus Torvalds image I'm not I'm not acquainted with the way to actually I
[00:32:52] don't like the might the bindings they have to open it in a web browser you have
[00:32:57] to do it's if you do shift M it opens up a new web browser so this is this is
[00:33:02] the browser. This is the same image here. And that was actually a real mandatory thing for me.
[00:33:07] I want my text-based browser, you know, with, I'm going to change the binding right now. It's
[00:33:13] control A. I'm going to change it to the links one, which is, I think it's a question or somebody
[00:33:20] call or something. It also has WebGL support. Well, I don't know. It might be worth a look. Let's go look.
[00:33:32] so let's do this let's do so let me let me finish the story so that's pretty much all the story
[00:33:39] so two primary factors led me to do this one uh the installation configuration of w3m
[00:33:48] was a sudo apt-get install with no customization at all there was no wrapper script there was no
[00:33:55] extra thing the colors just worked the forms just worked it all just worked the only customization
[00:34:02] i would have to do is maybe key bindings because i i'm used to the key bindings but the default
[00:34:06] vi bindings that come with the default build on pop os which is debian of of uh of w3m are
[00:34:17] everything i would ever want and by the way they're everything i would ever recommend to a
[00:34:20] beginner right the whole one-handed browsing and thing and all that it's all there without any
[00:34:25] extra customization it's always bothered me that i had to tell people how to go install this thing
[00:34:29] how to make this environment variable how to make this wrapper that's always bothered me
[00:34:32] but i was worth it was worth doing when i knew that that that w3m was going to force me to try
[00:34:38] to render my images and download every one and try to render it as text i thought that was the
[00:34:41] stupidest shit i've ever seen i was i didn't want anything to do with it and so i let that taint my
[00:34:48] opinion of it forever uh because i didn't really have time to go through a deep evaluation of the
[00:34:53] whole thing so that's so it's easier for users to install and get going with which removes the
[00:34:58] ability for me to do an entire easy links thing completely just use w3m or something better uh
[00:35:04] and and i know you guys are like that and then but the thing is is it has it has javascript support
[00:35:10] so i don't know we're gonna see about that and then the second thing uh because i'm not i i like
[00:35:16] that links was was private i like that links you could turn off cookies and everything and it didn't
[00:35:21] do that i like that a lot so and then the second major thing was it just couldn't it it is links
[00:35:29] could just not open up file it could links made me look like a fool bottom line links made me look
[00:35:35] like a fool because i was blaming dev.to for for not following web standards and in fact it probably
[00:35:41] is following modern web standards and w3m is allowing those to be viewed and and links did
[00:35:47] not then which means no which means no i'm done you know links threw me out in the street
[00:35:55] you know it's not that's not and browsing is pretty easy it's like it's like this is b i don't know
[00:36:03] if you can see it's just b in space right i i don't particularly like this thing where i have
[00:36:10] to go position over uh over a link but to a beginner that's very intuitive so i think that's
[00:36:15] better intuitive behavior for any kind of web browser of this kind um i'm gonna go ahead and
[00:36:21] try your browse stage so that's my conclusion now let's do another topic here it does vim keys
[00:36:28] it supports vim keys by default that's what i'm trying to tell you so yeah
[00:36:36] oh yeah if it doesn't support browser vi keys out of the box i don't want anything to do with
[00:36:44] i don't nope um career follow uh i don't like this too so on on links when you get on a link
[00:36:55] you can just you can just right click and it'll follow it and back click it'll go to the page
[00:36:59] before i may very well reactivate that navigation i really like that navigation the only time that
[00:37:05] navigation gets to be bad is when you're trying to go down a page and so n and p do that so i'm
[00:37:11] actually probably going to set up my own bindings for this uh it's kind of an advanced binding i
[00:37:16] don't i don't like having to scroll the whole page and i really don't like having to like
[00:37:21] go over and then hit enter right i just want my arrows to navigate the links on the page and
[00:37:27] that's it uh and and so like when i go when i go like this i don't want it to move left
[00:37:32] uh is written and go i know i heard it i heard brow sh was written and go
[00:37:36] which is another reason for me to support it i know let's try let's say this um
[00:37:44] all right let's look at it so let's change the topic uh but what about uh what is it brow brow sh
[00:37:56] you know i really love though that there's been kind of a resurgence of terminal interest
[00:38:09] uh that's pretty damn clear right uh you know even from people like oh hey the cloud is
[00:38:16] you know conducive to the terminal
[00:38:18] yeah low bandwidth browsing is the thing that maybe low bandwidth browsing is the way to go
[00:38:26] I swear. So let's look at this. Let's go look for BrowSH and see what's up with that.
[00:38:34] You notice this too? See, look at this. This is a W3C thing. Watch. Absolutely. Click on this.
[00:38:40] You see this? It's really good. So W3M has way better forum support. And look at this. Look at
[00:38:51] how good the results are the results are actually justified and and it loaded this page faster than
[00:38:57] links so yeah oh no no that's the one that runs on top of firefox forget that no way i am not using
[00:39:07] that yeah i am not using anything that's built on top of another engine w3m is not built on top
[00:39:21] of firefox is it god if it is i'm gonna have a really hard time swallowing that
[00:39:30] oh w3 w3 this is definitely faster uh oh yeah me too but look this is there's another reason look
[00:39:42] at how clean these results are you know what else watch this okay see look this is the results wait
[00:39:48] wait i have to change the topic again let's do let's finish up the brow.sh and then let's go back
[00:39:53] to formatting and styles i want to show that so let's i want to look up the brow.sh thing since
[00:39:59] i changed the topic to that so let's go here uh brow.sh is a fully modern text browser enters
[00:40:06] anything a modern browser can but it depends on firefox if i remember right and i i've forgotten
[00:40:11] about that part one of them does one of the one of the one of the terminal browsers means you have
[00:40:17] to install the firefox engine i can't remember which one yeah i don't know i i'm i'm not into
[00:40:27] that i'm not into that uh i'm just just not so i mean the whole point is to keep things light
[00:40:37] right and particularly in memory i'm not gonna load a freaking firefox engine just to be able
[00:40:42] to browse terminal stuff forget that not that i mentioned i can't sudo apt install it
[00:40:48] uh it's a rendering engine oh it's just yeah yeah i'm reading it right now
[00:40:55] i'm reading it right now uh static partner is uh as a single what what wait
[00:41:02] the only dependency is a recent uh 5.7 version of firefox right yeah
[00:41:12] Now, I can see the logic of making your thing based on an established browser engine.
[00:41:19] I'm not against that.
[00:41:20] I just don't need it.
[00:41:23] I don't need it.
[00:41:24] Not when W3M exists.
[00:41:26] The other reason I want to keep W3M is that it plays nicely with MUT.
[00:41:29] So now you can use W3M to do text-based rendering.
[00:41:32] W3M has been doing text rendering of web pages since the dawn of time,
[00:41:39] since almost as the original that links existed.
[00:41:42] And when I'm going to be dealing with text-based web of anything,
[00:41:47] it's either going to be because I'm going to be rendering it,
[00:41:50] I'm going to be looking at the curl headers,
[00:41:51] or the headers that I can see with curl normally,
[00:41:54] or I'm going to be browsing it really quickly.
[00:41:58] So W3M really hits all the bases for me right now.
[00:42:02] Even, yeah, I can't find, they're only cookie history.
[00:42:09] Yeah, I don't know.
[00:42:09] We're going to figure out how to configure it a little bit.
[00:42:11] Wouldn't be HTML5 compatible either, would it?
[00:42:13] I don't know if it is.
[00:42:14] Well, it's compatible.
[00:42:16] It doesn't have to render spans and things that are graphically only, right?
[00:42:20] It needs to support the elements.
[00:42:23] You know what I mean?
[00:42:24] Whether or not it throws the elements out is a different thing.
[00:42:27] I don't know.
[00:42:31] I'm really curious to know why links can't even open dev.to.
[00:42:35] That's just like...
[00:42:38] now what i want to do is like i want to go to my i'm going to do it right now all right so let's
[00:42:45] make this topic uh sites compare site comparison site comparison uh in w3m and links okay so i
[00:43:06] have a thing that i called shameful crappy sites uh that can't be opened at all and i want to see
[00:43:15] how many of those sites can be open in w3m i'm kind of glad i've been keeping this list
[00:43:18] um required to support js to get ht05 compatibility that's not true that is not true
[00:43:27] that is not true i i want a reference on that one there
[00:43:32] okay so we already know dev.to here's let's do a recap here i already did it once but since we
[00:43:41] bookmarked it so w so if we do links dev.to this site i love to bag on doesn't even render nothing
[00:43:49] just nothing and you can put the info for the site and it tells you what it is length minus
[00:43:56] one bytes it didn't even give us anything nothing nothing to go on just closed our connection and
[00:44:02] and that's by the way with a showing that we're a mozilla header uh i i changed over the mozilla
[00:44:07] so that it it does as far as the server is concerned you know uh if i use w3m it works
[00:44:14] all right now if you look at uh the the uh the server and the other thing is kind of interesting
[00:44:22] it here is you can't it will actually tell you the server uh a server type it shows you the links
[00:44:29] that loaded all the style sheets uh i don't know if it actually loaded i i can't believe that it
[00:44:35] ordered the style sheets and if it did download the style sheets it did it in a in a concurrent
[00:44:38] way so it didn't take away from anything uh there's the manifest.json file um if you want to
[00:44:46] close i mean this is already i love w3m better because i can get so much more information about
[00:44:52] the request this is the kind of stuff that i can get from a graphic browser but i haven't been able
[00:44:57] to get from links i'd have to use curl for this so this really makes my job easier as you know
[00:45:03] a developer because i i can get i can see all this stuff right it even shows you the certificate i
[00:45:09] think that's really amazing that even it gives you the actual certificate um i mean that's pretty
[00:45:15] damn cool it's like all yaml stuff but um so so yeah uh i have got to fix it so that's the first
[00:45:26] comparison so no comparison there uh there's another site i think it's called pre-render
[00:45:31] dot io which which is a a company that sells you services that make your site work anywhere
[00:45:41] You know, it's, it gets by this whole problem with JavaScript rendering and doesn't even open
[00:45:46] pre-render dynamic rendering, dynamic, effective JavaScript for SEO.
[00:45:52] Just no, I actually, CM Griffin was reviewing this site. That's where I learned about it once
[00:45:57] upon a time. So, um, I think that's what I went off on. I didn't even know him and I went off in
[00:46:04] this thing and he came back kind of patiently and forgave me later. But, uh, cause I was like,
[00:46:09] this is this is unheard of it's horrible i've never done this before so you get to see my
[00:46:14] reaction if this opens in w3m i'm going to be embarrassed it does not
[00:46:20] so they maintain uh everything is webkit yeah so guess what pre-render you maintain
[00:46:30] your status on my shitty sites list you are bad for the net you're doing it wrong and you need to
[00:46:36] die. I hope nobody buys your service ever. Because look at this one. This one I just proved it. W3M
[00:46:45] can do it. No. I hate that confirmation. Do I have to turn that off right away?
[00:46:52] It's asking me to allow for print for enter. That's because you're using cookies and cookies
[00:46:58] are. So this is okay. Fecal's right. I'm glad you brought that up. All right. So by default,
[00:47:05] Lynx asks for validation before it downloads any cookies.
[00:47:08] And almost nobody wants that turned on.
[00:47:10] But that's the default.
[00:47:12] W3M says, yeah, fine, I'll save all your cookies by default.
[00:47:15] So it shows no HTML5 stuff for W3M.
[00:47:21] I don't even know what that means.
[00:47:23] Oh, you're doing the HTML5 test?
[00:47:27] Let's do this one.
[00:47:28] That's a good one.
[00:47:28] That's a good one, Sackfish.
[00:47:30] Let's try that one.
[00:47:31] I haven't tested that one before.
[00:47:33] Let's try it.
[00:47:33] 5test.com.
[00:47:35] um bad request this service could not understand all right so no no links joy there
[00:47:44] w3m what do we get a site that works
[00:47:48] oh boy that's pretty damning right there links i'm sorry you just got seriously damned right
[00:47:57] there you can't even open the html5 test page what are you talking about
[00:48:04] this page didn't fully load I mean it loaded more than the other one did I just
[00:48:13] did wait wait wait wait what's going on we have we might have a difference in
[00:48:21] configuration here let's let's let's figure this out so if I'd for HTML where
[00:48:31] did you find that give me the link I want to see the link Vera my w3m and
[00:48:37] links loaded the same thing bad requests server could not understand what
[00:48:46] did I that doesn't make any sense
[00:48:56] let me try it without links configuration html5test.com oh there it is
[00:49:12] Vera all right so to be HTML5 compatible you must have JavaScript well
[00:49:17] that makes sense since the people who made it we're shoving JavaScript down
[00:49:21] our throats. No, not buying it. Not buying it. Bad request. Okay, I'm wondering if it's the user
[00:49:30] agent string that's doing it. Oh, wait, wait, wait. I know. Let's try this. User bin links.
[00:49:43] There we go. So here's the old one. All right, this is the non-configured one.
[00:49:51] let's do that that's that's the ferrets okay first of all let's see if it just opens dem.to
[00:49:55] shall we maybe it was a part of my configuration nope forbidden bots links is a forbidden bot people
[00:50:06] why would it block links
[00:50:11] i mean that's just that's just not cool it's not links is not a bot
[00:50:19] there is a way around that I'm going to show you something
[00:50:23] I want to try my test
[00:50:25] again here
[00:50:27] let's see here
[00:50:33] I need to put this all out
[00:50:35] and
[00:50:35] wait
[00:50:40] occasional
[00:50:45] like echo
[00:50:46] All right, let's try something here.
[00:50:49] Ah, I got it to open it.
[00:50:57] It was the user agent string.
[00:51:01] It was the user agent string.
[00:51:04] I had a bug in my line for user agent, and I just fixed it.
[00:51:11] Yeah, but you know why?
[00:51:16] because I
[00:51:18] you guys if you if you don't
[00:51:20] use the user agent string it will not open
[00:51:22] so
[00:51:24] this is if you so look if you
[00:51:26] want to still use links you
[00:51:28] need to make sure to
[00:51:30] lie about what you are
[00:51:31] yeah you have to lie
[00:51:35] you have
[00:51:38] to lie and say you're Mozilla see me
[00:51:39] I'm Mozilla and the way you lie is you use
[00:51:41] dash dash user agent
[00:51:42] uh so you see what i'm saying
[00:51:48] i saw the message about about yeah but that but i wasn't seeing that message before
[00:51:55] because i was using a version that sculptures those kind of errors so so that's that's i mean
[00:52:02] it's all good so that says forbidden bots this is like without any configuration um and it shows
[00:52:09] nothing but and that's probably where jenny got it from because i i have my own personal configuration
[00:52:15] so and my configuration squelch is a bunch of those error messages so that would have given me
[00:52:21] more insight into that so that's good to know uh but and this is the test that i did yesterday and i
[00:52:26] uh no there is actually a pretty major difference um i mean look at this layout here
[00:52:38] So the thing I don't like about this is we have to lie about the user agent string.
[00:52:42] See that?
[00:52:43] And there's no getting rid of that warning.
[00:52:45] It's going to say that every time.
[00:52:47] All right.
[00:52:48] So let's try something else that did not work.
[00:52:51] Let's try the HTML5 test and see what happens.
[00:52:55] What was it?
[00:53:00] HTML5test.com.
[00:53:03] Is it .com?
[00:53:06] I can't remember.
[00:53:08] Is that the one?
[00:53:10] It is .com, right?
[00:53:19] All right.
[00:53:24] Yep, there it is.
[00:53:26] It worked.
[00:53:26] It was the user agent.
[00:53:30] It was the user agent.
[00:53:33] Watch.
[00:53:33] So if I do user bin,
[00:53:37] If I don't use any configuration of links at all, nope, it opens it fine.
[00:53:41] So that's a different, that's a problem.
[00:53:47] Okay, well, this is good news.
[00:53:52] So one of the things I did find out, thank God, is that I had an error in my links user agent configuration.
[00:53:59] When I was trying to trick Dev.to, it didn't know the HTML, so check out the site in the graphic browser.
[00:54:07] Right.
[00:54:07] If you're going to lie, you're going to lie to the user agent about what it is you're connecting with.
[00:54:13] You have to, or some sites won't let you do this.
[00:54:15] So let's do our comparison again.
[00:54:17] So with the new configuration, I can see Dev.to just fine using my old site.
[00:54:23] I don't particularly like the colors.
[00:54:27] that's those are the you can set the colors but you don't have very many
[00:54:30] choices and yeah that's that's totally readable so let's do the same thing with
[00:54:40] W3M it's like readable to a degree now okay so that's a good comparison let's
[00:54:53] keep comparing. Let's compare search results. So duck for, I don't know, W3M versus links.
[00:55:12] So here's the results from W3M in your browser, and what's not--
[00:55:23] yeah, right, I saw that.
[00:55:24] I didn't care to go look further, but I want to say this.
[00:55:26] Now let's do this.
[00:55:28] let's do this with uh let's do duck with uh let's do duck with with links
[00:55:39] okay so here is here is with links this is what i've been using
[00:55:45] uh and it doesn't know about table indentation but otherwise it's pretty fine it was slightly slower
[00:55:55] so ready go all right
[00:55:59] ready go yeah about the same speed so one of the things that that i do like is that w3m is better
[00:56:13] at displaying stuff here's a big one i want to show you so when you have a really involved table
[00:56:21] so like my schedule um so if i use uh w3m on rwx rob.lib and i go to my schedule
[00:56:35] this is github
[00:56:39] so github goes down here there's the schedule so that is the table now you know that's a big table
[00:56:49] that's not designed to fit on the page, right?
[00:56:51] And so it shows the table nice and pretty.
[00:56:56] You know, I just, I don't know.
[00:57:01] I think I like it a little bit better.
[00:57:03] And then if you show the same thing with links.
[00:57:08] Wait, why are you not doing it?
[00:57:11] Why do you have no work?
[00:57:12] Links.
[00:57:19] so link still was pretty fast at showing us this go to the schedule
[00:57:24] i mean it's all browsable uh it it does a little bit different thing with the tables
[00:57:31] it um uh the schedule is on github
[00:57:38] duck is alias is yeah well duck is my creation equals rob you have to make your own
[00:57:47] Duck is a search.
[00:57:49] You'd have to write your own search for that.
[00:57:51] I can give it to you if you want.
[00:57:52] There's Duck.
[00:57:58] And here is the other one.
[00:58:03] I have a Google.
[00:58:04] And I have a Bing.
[00:58:06] They need to be fixed.
[00:58:07] They currently have problems.
[00:58:08] Because they don't do URL encoding.
[00:58:12] But that's fine.
[00:58:13] It doesn't cause a problem.
[00:58:16] It doesn't matter. Bing is a useful search on occasion.
[00:58:20] And here it says, congrats on disabling
[00:58:26] JavaScript. The world's more people like you. All right, let me do this again with
[00:58:31] W3M.
[00:58:32] So that does the same thing. Color scheme is just a little bit
[00:58:38] different. So yeah, the schedule, once again,
[00:58:43] is it renders tables differently.
[00:58:47] It really tries hard to render the tables
[00:58:49] so that they fit in the screen.
[00:58:52] I don't know which table rendering I like better.
[00:58:56] I think this one's easier to read than the other one.
[00:59:02] So now that we've figured out how to hack Lynx's--
[00:59:10] oh, that's interesting.
[00:59:11] is there such a break right there all right let's try some other things so now this is a big one
[00:59:17] the one i'm about to show you is really big i i uh this one all by itself is almost recent enough
[00:59:25] for me to switch w3m uh a thousand times better well there you go uh so here look at the google
[00:59:38] search results are you talking about the default yeah uh so if you by the way w3m has set support
[00:59:49] for transparency by default you have to configure that into links um so so google this is google
[00:59:59] so let's do i say google so google is two question marks
[01:00:08] This is, uh, this is links.
[01:00:11] So, this is, this is links.
[01:00:18] Wait.
[01:00:20] Uh, feature snippets from the web.
[01:00:29] Why is this?
[01:00:30] Did Google change their results, their searches?
[01:00:38] Google changed their search results.
[01:00:42] What?
[01:00:46] Google changed their search results.
[01:01:07] do you guys remember how ugly the search results were before
[01:01:10] they did google changed their search results
[01:01:16] i wonder if they were watching
[01:01:20] they're so much cleaner now are you seeing this okay i was giving credit to w3c for that
[01:01:28] this wait a second this does not this does not compute it used to be it was all a jumbled mess
[01:01:37] seriously it was i wish i could show it to you now i can't it used to be that it was just a
[01:01:42] jumbled mess you couldn't make sense of anything that was on the page um and now it's not bad at
[01:01:49] all they knew they were going to come over in the night i don't dude this is this is a lot better
[01:01:59] i mean kudos google google google has really cleaned up their act this is some great stuff
[01:02:06] you guys know what I feel about Google in general
[01:02:12] but
[01:02:12] hell
[01:02:16] I mean this is getting
[01:02:20] this is a pretty close competition
[01:02:21] in terms of like browsing
[01:02:23] I'd say they're pretty damn close
[01:02:25] Sully known what is that
[01:02:31] Twitch metrics I don't even want to look at that
[01:02:34] Educators, STEMLive.
[01:02:36] That was nice of them to put me on the list.
[01:02:40] Hack the box, pen testing.
[01:02:43] That's, that, I'm impressed.
[01:02:48] I mean, if you had done that, even I would say a month ago, you can't even read it.
[01:02:54] Now, I still think these results are way better, but I'm not so sure I even prefer the results.
[01:03:03] I'm going to continue to use DuckDuckGo for reasons that extend beyond clarity of the results.
[01:03:08] But, yeah.
[01:03:12] Edge browser supports HTML5.
[01:03:17] What is that?
[01:03:19] Another graphic one?
[01:03:20] So, it's coming down.
[01:03:28] The gap is narrowing people here.
[01:03:30] The gap is narrowing.
[01:03:32] When it comes to browsing so we figured out that we can have links lie about what type of browser it is and
[01:03:39] Have it be able to load things like
[01:03:42] Dev dot to even though it banishes links as a bot
[01:03:46] Which is stupid just proves how stupid they are over there
[01:03:50] links is not a bot
[01:03:53] and
[01:03:56] So you can bypass that by setting it to whatever you want to
[01:04:02] So, that's more a stylistic thing.
[01:04:04] So, let's do this W3M.
[01:04:06] Let's see.
[01:04:09] So, we can look at it that way.
[01:04:12] I mean, it's about the same.
[01:04:16] The color is a little bit different, of course.
[01:04:17] Used to be used as one for years.
[01:04:21] That's too bad.
[01:04:25] Well, I mean, links can download an entire site and cache it.
[01:04:32] have you seen that that's pretty cool yeah and it allows scripting yeah it can be scripted
[01:04:43] oh another thing speaking of that this is not related to this but w3m supports cgi scripts
[01:04:50] wget is the one that gets the whole site right um link can do it too but w3m supports cgi you
[01:04:58] can do local CGI scripts yeah you can just you can have a form point to any any executable on
[01:05:05] the system and you can use it as a they have to be in a specific place for safety so basically it
[01:05:11] makes it if you can use you can use W3M as a form as a form tool without having to write a full-blown
[01:05:18] terminal UI which I thought was kind of cool yeah was originally a pager I think
[01:05:28] it still is a pager primarily but it's gotten a lot better so right now I'm
[01:05:40] I'm going to say, let's give it a competition again.
[01:05:45] html5test.com, one, two.
[01:05:52] Pretty much instantaneous.
[01:05:56] One, two, same speed, same kind of thing.
[01:06:01] Different color scheme because W3M, one, two, space.
[01:06:08] Now, I don't like that that fills my whole screen, though.
[01:06:12] That kind of annoys me, to tell you the truth.
[01:06:14] Let me try it again.
[01:06:15] One, two.
[01:06:16] At least this gives you a border.
[01:06:19] It does indent it a little bit.
[01:06:21] You know, it's a little bit more readable.
[01:06:22] But that's, I guess that's considered wasteful use of space.
[01:06:28] One, two.
[01:06:30] Yeah, that fills the whole freaking terminal.
[01:06:33] You know what I mean?
[01:06:34] But that's probably what you want.
[01:06:37] probably don't want to um yeah it's a different way of browsing for sure one of the things i've
[01:06:46] gotten used to about links and i've said this before one of the reasons to do this is so that
[01:06:51] your your eyes can learn to glaze over a consistent set of text so you know what a header looks like
[01:06:58] and your eyes learn it and then you can just scan it really fast uh one of the things i've gotten
[01:07:04] really used to with links is that it does this it does indentation uh when it comes to headers
[01:07:09] and so it and because it doesn't depend on bold for headers in fact i do not like using bold for
[01:07:18] distinction i'm sure that's probably something i can configure with w3m i don't know we'll see
[01:07:23] but this this just kind of goes all together when i look at this you know it's like i can't see
[01:07:31] My eyes can't glaze over it as easily, the content.
[01:07:35] You know what I mean?
[01:07:36] And it does use bold for that sort of thing.
[01:07:41] My eyes don't pick up on bold as easily as they pick up on indentation.
[01:07:45] Small thing, but what other sites to compare?
[01:07:54] I mean, I was looking forward to saying how much better Google results are in W3M than they are in Lynx, but that's not true anymore.
[01:08:06] And people change things.
[01:08:08] Who would have known?
[01:08:09] I cannot believe Google fixed what their site looks like in a text browser.
[01:08:16] That blows me away because, honestly, it makes me wonder what made them do it.
[01:08:24] uh you know it's like
[01:08:26] i i just cannot believe they did it in fact
[01:08:33] oh my gosh are you seeing this the google results look better in this no this can't be true
[01:08:45] uh a broke google rendering maybe i think it might have been
[01:08:51] hikari that's a good point
[01:08:55] you know what you make a really good point
[01:09:00] you make a really good point maybe that was all i needed to fix a bunch of my problems
[01:09:08] you make a good point because i did change that let's change it back and be sure
[01:09:13] that's a really good point um
[01:09:16] this is
[01:09:20] so this is their search
[01:09:24] this is Google's search
[01:09:27] with W3
[01:09:30] and
[01:09:32] let's see
[01:09:39] I'm going to do one last test of this
[01:09:44] and because I just
[01:09:45] i'm i'm actually kind of liking my links config more all the time i mean i don't know i i there
[01:09:53] are still reasons to keep w3m specifically the installation thing but um this is getting damn
[01:10:01] close now i mean so i i personally just to suggest that and lol i'm busy making foods later
[01:10:11] uh that was that was perfect hikari i really needed link to hear that this
[01:10:17] these results in links right now look way way better than the w3m stuff
[01:10:25] and now i'm really confused because google has never looked this good in links before ever and
[01:10:36] and and the only thing i did different was i lied to it um
[01:10:41] it's better than w3m yeah it does but sackfish did you change your user agent
[01:10:49] or do you just have a more recent version of links i can't i i'm trying to figure this out
[01:10:54] um i don't know man this this it's all the browsing experience trumps everything else
[01:11:04] this might not be me switching over to W3M
[01:11:07] after this. This might be
[01:11:09] keeping my old good old links and just changing
[01:11:11] it to my user agent.
[01:11:12] We're going to find out though.
[01:11:14] We're going to get to the bottom of this.
[01:11:16] You're all default. How is yours
[01:11:19] working and mine wasn't?
[01:11:20] That means Google changed something.
[01:11:24] The only other thing
[01:11:27] that changed is my user agent.
[01:11:28] So we're going to try that.
[01:11:34] i'm going to change google to actually use user bin links
[01:11:38] and we're going to see what happens see how long it takes now see all this
[01:11:45] uh no i didn't nuke any in the config the config is fine i'm nuking the config now
[01:11:52] see this is default links and it's crappy i mean you have to like accept all the cookies
[01:12:00] and it's just so annoying it's like do you want to accept this cookie you can deny all
[01:12:05] the cookies too i mean it's so annoying seriously really and then it shows me and then this is what
[01:12:14] it does oh god what have i done
[01:12:20] what have i done
[01:12:30] yes all right so watch it's going to ask me to it's slower than WTM because of all the cookie
[01:12:37] stuff yeah yeah my eye keys oh you're right thank you for that oh my god see default links is not
[01:12:47] your friend I'm just going to say it right now and one of the reasons I got looking at this as
[01:12:51] I was trying to help beginners I was like no man the default links is not your friend and
[01:12:56] And look at how ugly this page is.
[01:13:02] Now, so that proves, this right here proves that the ugliness is based on the user agent.
[01:13:12] So I'm going to actually definitively prove that right now by setting the user agent.
[01:13:20] Yep, I'm going to add the user agent line to this.
[01:13:33] Yep, we're going to do links, and then we're going to do, uh-uh, elinks isn't, no, elinks
[01:13:42] wants you to, like, do crap with your arrows, I just don't, I mean, we could look at it
[01:13:46] again but yeah it's not good it it tried to take it elinks tried to be is like nano for for links
[01:13:55] that's what it reminds me of i just can't get behind it unless it's changed i mean who knows
[01:14:00] everything's changing these days it's like i have no idea what's going on
[01:14:03] you know what i'm saying you know what i'm saying so
[01:14:09] let's try this now let's do a search
[01:14:15] all right it's taking forever to do the search yes yes i mean because links takes a different
[01:14:26] approach to other stuff it's like no you really don't want to accept cookies cookies are bad
[01:14:29] right and now it's like redirecting and then it goes through the url so this is super interesting
[01:14:37] people wait so it doesn't have vi bindings by default which really sucks uh but look what it
[01:14:46] did just changing the browser just changing the user agent totally changed this the experience
[01:14:54] so one of the things that we have learned here and hikari and i pointed this out
[01:14:58] is that if you're using links you must lie about what your user agent is otherwise you're not going
[01:15:05] be able to see anything and you know sites like dev.to are gonna block you
[01:15:10] completely so I'm gonna put a little tp about that in there TP you must you must
[01:15:20] lie about user agent to use links. So did I spell that right? Yeah. So just to recap one of these
[01:15:37] conclusions, if you don't lie about your user, there's two very specific examples we have of
[01:15:44] lying about our user agent. So when you open Google with lying about your user agent, and this is
[01:15:50] an unconfigured Lynx, which means it's got a lot of hairy, it takes forever to open anything. I would
[01:15:56] never use an unconfigured Lynx. It would take me so long. By the way, W3 doesn't do any of that. Out
[01:16:02] of the gate, it just, boom, wicked fast. So if you want an experience, you don't want to configure
[01:16:06] very well, a lot, you might want to consider that. Although, once it is configured, this looks way
[01:16:13] better than W3M. And I imagine W3M can be tweaked to do this, but it's like, what do you want to
[01:16:19] tweak more right so let me give you another example of a site that does not work at all unless you lie
[01:16:24] so we're going to do um we're going to do uh let's see user bin links dev.to
[01:16:34] which is which is one of the many sites github looks nicer in what
[01:16:41] so it thinks we're a bot because links for a long time as vera said has been used as bot
[01:16:48] because you could used to be able to script it.
[01:16:50] So you can't even open it with Lynx.
[01:16:52] Yeah, because we found out that Lynx does indentation for headers,
[01:16:58] which I like better than the other one.
[01:17:00] So W3M has no problem because it's not being blocked as a bot.
[01:17:05] Now, reading it is a little bit, see, look at the format, right?
[01:17:09] See how the format is all squished together
[01:17:12] and all left justified and stuff like that?
[01:17:14] You know, that's the W3M sort of thing.
[01:17:18] But if you do that with with if you do that with actual links, if you lie in links and tell everything you're Mozilla, that's what I'm doing right now.
[01:17:30] Yeah. Yeah. Oh, we change our change our W.
[01:17:36] Yeah, let's do that. So here we go.
[01:17:39] So the dev community looks nice and pretty if I send it a lie that says I'm a user agent.
[01:17:49] And the byproduct is I get this un-throw-away-able user agent warning because Lynx is really old school.
[01:17:56] It's really uptight about lying about what you are.
[01:17:58] So, yeah, whatever.
[01:18:02] I mean, you can't even watch.
[01:18:09] you can't even do this you can't even do
[01:18:13] I mean if you do that it's like
[01:18:19] it still won't work oh wait that one worked
[01:18:25] that might be the thing to do then it looks like whatever's blocking the
[01:18:33] things it's not blocking it like that if you can do that you can get the user
[01:18:38] agent, just shut up. I'll tell you what though, if you do it with links in there, like this,
[01:18:42] uh, header user agent, is that what it is? Okay, uh, let's try it.
[01:18:53] I'm gonna try this one. All right, so that let it in. That, it thinks it's Mozilla,
[01:19:00] so it let it in fine. Alrighty, um, now let's try W3M. We know W3M will do the same thing.
[01:19:08] Without any configuration at all.
[01:19:10] I don't like the formatting, though.
[01:19:13] I don't like the formatting.
[01:19:14] See, the headers and stuff are not as pretty.
[01:19:16] One more time.
[01:19:18] I mean, the colors could change.
[01:19:21] You know, that'd be fine.
[01:19:22] I don't really necessarily...
[01:19:26] You know, I mean...
[01:19:28] I just like the indentation so much better.
[01:19:30] Indentation is so much easier to read.
[01:19:32] I don't think I'm...
[01:19:33] At this point, if I have to decide
[01:19:35] between a really, really hard to configure links
[01:19:39] that has better indentation by default
[01:19:41] and this that works out of the box
[01:19:45] with no configuration,
[01:19:47] it's going to be a hard sell for me.
[01:19:49] Yeah, because this is much harder to read.
[01:19:52] And it's not just because it's blue.
[01:19:54] It's because it's using bold to distinguish headers
[01:19:58] as opposed to the indentation.
[01:19:59] And that's a big deal for me.
[01:20:01] I imagine it can be configured with W3M.
[01:20:03] But I don't know.
[01:20:05] We're going to figure all that out.
[01:20:06] So, this is a neck and neck race at this point for me.
[01:20:09] Who's the one that chose those colors?
[01:20:12] I chose those colors a long time ago when I was doing Solarize.
[01:20:15] So, yeah.
[01:20:17] I mean, we can turn all the colors off, by the way.
[01:20:20] Right?
[01:20:21] I wish I could just turn the background to be transparent and just do the normal colors.
[01:20:27] If you want, I can turn all that off.
[01:20:29] Watch.
[01:20:29] Let's try this.
[01:20:34] try it without the colors so we could turn lss off completely yep um i'm gonna just turn off the
[01:20:44] colors for a bit so oopsie uh all right so this is this is a default colors
[01:21:04] these are the default colors for links you have to turn transparency on
[01:21:11] uh you you yeah i mean but colors can all be changed
[01:21:15] it's not beautiful i don't like the default colors but the other thing too it's kind of
[01:21:23] annoying is you can't pick specific colors you have to pick they're one of 16 colors and that's it
[01:21:28] so anyway um yeah i can't stand that i gotta turn that off
[01:21:35] so i mean colors are a thing that can change that what can't what i have a feeling is that
[01:21:42] you can't change is the indentation thing you see how the indentation is set up to be a certain level
[01:21:46] yeah that's a big deal man so so yeah i also probably want to do underlines and it's not
[01:21:57] doing underlining for links right now so i don't know i'd use a bit uh let's do another one uh so
[01:22:04] let's try w3m with the header right so i need to do this i need to do an export
[01:22:19] actually no what am i doing
[01:22:23] all right
[01:22:32] export
[01:22:38] I've got to get rid of this space here though
[01:22:43] and then what
[01:22:50] All right, so now we can use that for our tests.
[01:22:58] So w3m, dev.to, w3m, no, it's header, right?
[01:23:13] and we'll put
[01:23:20] user agent
[01:23:22] nope, it doesn't change it
[01:23:28] it does not change it
[01:23:33] I mean, this information is nice
[01:23:43] hmm server cowboy I like being able to look at all this information that's
[01:23:53] really good so yeah let's see yeah interesting you know what I I'm I am
[01:24:10] really glad I went through this comparison because I went into it
[01:24:16] thinking I was gonna use W3 because it's faster and I do think it's faster so I
[01:24:21] mean let's go back to this so let's go back to my rwxrob one well let's I tell
[01:24:30] what let's see if what is the standard links header anyway yeah it's not not not
[01:24:48] a thing. Yes, I want to exit. Okay, um, links, uh, dev.to. Um, I don't necessarily like those
[01:25:03] colors. I could probably change the colors. Yeah, how's it going, Jay Reedy? Uh, I don't,
[01:25:16] I don't know.
[01:25:16] My W3 links are not readable.
[01:25:18] Open link.
[01:25:22] Oh, wow.
[01:25:27] That's your default W3M?
[01:25:29] Wow.
[01:25:31] I don't know.
[01:25:44] This is a tough call.
[01:25:45] This is a tough call.
[01:25:46] It's like they're right neck and neck, you know?
[01:25:48] I still up working.
[01:25:51] Yeah.
[01:25:53] Well, I mean, it has more to do with customization, right?
[01:26:02] Yeah.
[01:26:07] Oh, is that termite?
[01:26:12] Or is that W3M?
[01:26:15] Yeah, I don't, this is, I'm really confused now.
[01:26:18] So on the one hand, I think it's safe for me to say at this point that I enjoy the browsing experience of Lynx better than W3M after it's been configured.
[01:26:29] But we're talking a lot of configuration.
[01:26:32] And I'm not, I do want to change my colors though.
[01:26:44] Did I turn my colors off?
[01:26:46] Yeah, I don't even remember where they are.
[01:26:49] I think they're in my...
[01:26:52] I think they're in common.
[01:26:53] It's one of the many things I need to fix.
[01:26:55] So this is where we're at,
[01:26:59] and I'll wrap up this particular topic
[01:27:02] before I go in and play with my colors for links.
[01:27:04] We've determined a couple of things,
[01:27:09] and I'm going to actually log this.
[01:27:14] Okay, through random experimentation, we have concluded a few things about Lynx and w3m.
[01:27:33] And I'm just going to add that.
[01:27:37] So, I'm going to mark this as a topic, conclusions, initial conclusions about W3M and links.
[01:28:02] So, all right.
[01:28:06] Number one, thou shalt lie about thine user agent.
[01:28:18] I think it's safe to say that you should always figure out how to lie about your user agent if you're using either of those browsers.
[01:28:28] And the reason for that is because you're going to get blocked otherwise.
[01:28:33] We know for a fact that dev.to, at least one server by default, blocks links.
[01:28:38] It doesn't block W3M.
[01:28:39] And I made a false conclusion initially that the reason it was being blocked
[01:28:48] was because it wasn't standard HTML5, and that was wrong.
[01:28:52] That was a wrong conclusion, and it was based on the fact
[01:28:55] that the user agent I was sending had an extra space in it.
[01:28:58] and so it it just threw it out and when i changed it uh it was fine it was totally fine in fact if
[01:29:07] you're going to use links uh we're going to i'll put the user agent so the the preferred user agent
[01:29:13] that i use in here i'm going to actually put that in here right now uh let's see uh echo user agent
[01:29:20] like why am i typing show in there because this oh i guess it's not in there oh well
[01:29:27] oh this i didn't spell it right user agent bang bang bash there we go you guys see that by the way
[01:29:35] a little trick you want to run some shell and have it replaced with its output right there
[01:29:40] you don't you know sticking plug in just write bash right there then bang bang bash
[01:29:45] and it'll replace it with the output all right so by the way here's the perfect uh
[01:29:56] here's the perfect user agent to use.
[01:30:01] It's not perfect. Let's say, here's a user agent that works.
[01:30:14] Now, unfortunately, we're giving everybody credit. The text-based browsers are never going to get
[01:30:21] credit for anything because anytime anybody asks user, you know, the user agent stats,
[01:30:25] All the text-based browsers are being clandestine.
[01:30:29] They're like hiding themselves, right?
[01:30:32] Okay, so make sure you put that all on a single line.
[01:30:52] all right so and it's probably should go in notes instead of here I'll move some
[01:31:01] of it over thou shalt lie about thine user agent that's what lie about user
[01:31:08] agent because if you don't why you get screwed up links requires links just
[01:31:18] just looks better
[01:31:19] because
[01:31:23] indenting
[01:31:25] headings.
[01:31:27] I prefer it.
[01:31:30] You guys saw it, right?
[01:31:32] I mean, you saw it.
[01:31:36] So if I
[01:31:37] it does
[01:31:42] default
[01:31:47] indenting of headings. I don't know if
[01:31:49] W3M can be set to default indent
[01:31:51] headings and stuff. I imagine
[01:31:53] it probably can be.
[01:31:54] Links
[01:31:59] requires
[01:32:00] tons of customization
[01:32:03] to
[01:32:07] be usable.
[01:32:09] I completely agree with
[01:32:11] that. W3M works out of the box, usually. Avoid, what is it called? IMG plug-in. I hate
[01:32:36] And what else? W3M has way better information.
[01:32:50] Brinks requires tons of customization to be usable.
[01:33:00] Links just looks better because of default indented headings.
[01:33:04] I shouldn't lie about the user agent in either one and what else
[01:33:16] BrowseH is out of question
[01:33:34] since requires
[01:33:37] Firefox
[01:33:39] I feel
[01:33:50] confused
[01:33:53] because I went into this
[01:33:55] at the beginning of the thing
[01:33:56] I was dead set on switching over to W3M
[01:33:58] and
[01:33:59] the things that matter most to me
[01:34:03] it's funny because this has really validated
[01:34:05] my original conclusion about
[01:34:07] Lynx. Lynx is
[01:34:09] better for reading and scanning
[01:34:11] text in a reliable manner.
[01:34:13] The first conclusion when I compared
[01:34:17] W3 to Lynx years ago
[01:34:19] was that W3M was
[01:34:23] a fail because I
[01:34:24] looked at a version that tried to render images. I was like
[01:34:27] hell no. But this last version
[01:34:29] that I just looked at yesterday when I was trying to figure out
[01:34:31] why i couldn't see uh cli apps are better yeah uh so so this this last round
[01:34:41] and i'm very i mean i went into this with a very open mind i was like because in fact i was a little
[01:34:48] bit disappointed that w3m started failing us as the more we got looking at it and it turned out
[01:34:54] that it's kind i'm really i'm actually i'm really glad that i made that bug in the user agent last
[01:35:01] night when I tested dev.to. If I had not made that bug in user agent, I would not have given
[01:35:07] W3M a chance again. I wouldn't have because Lynx was still doing everything the way I wanted to
[01:35:13] perfectly. The only thing that still annoys me is how hard it is to get up and running with Lynx
[01:35:21] because it's so ancient. The code base is so old. And frankly, Lynx is still slower in some cases.
[01:35:27] So, is this a real tough decision?
[01:35:30] So, for example, let's go back and try.
[01:35:33] So, links with rwx.rob.live.
[01:35:38] There's a very clear speed difference here, right?
[01:35:43] I mean, you see all that stuff it has to...
[01:35:46] I think it's probably because it's doing it because it has to write all that stuff to the screen.
[01:35:50] I don't know if it's because it doesn't have a good concurrency.
[01:35:54] I can't tell you.
[01:35:55] But if you compare that to W3M, this kicks its butt, usually.
[01:36:01] Oh, that wasn't so bad.
[01:36:05] I don't know.
[01:36:06] Hmm.
[01:36:10] Not doing it as bad.
[01:36:11] It's indistinguishable time.
[01:36:15] So at that point, it's just a colors issue, right?
[01:36:18] But you do notice something here.
[01:36:20] Look at this.
[01:36:21] Which one would you rather read?
[01:36:25] i mean just despite my stupid yellow color which i can totally easily change
[01:36:31] uh i i i don't like that w3m i didn't even notice this until this video
[01:36:40] it it tries it doesn't just it justifies everything all the way it uses all the screen
[01:36:45] space and it makes it completely unread unreadable and you're using a text-based
[01:36:50] browser because you want to scan you want your eyes to go through that content like as fast as
[01:36:55] possible and there's nothing that helps you scan faster than indentation even if you pay a little
[01:37:02] bit for a white space on that the people who made w3m are trying to be true to some other to other
[01:37:08] thing they're not and this is okay so the fundamental premise uh yeah the fundamental
[01:37:13] premise of that killed w3m for me the last time i evaluated it was it's clearly the priorities of
[01:37:20] w3m are are not readability i know that sounds really mean to say but they are they don't use
[01:37:28] it they use it they're they're trying to do other things they have a lot of other priorities
[01:37:31] uh their priorities are hey we want to make it so we have plugins their priorities are
[01:37:35] we want to make it so it supports more of the html5 elements where our priorities are we want
[01:37:39] to have it you know uh fill up all the space we want our tables to look better and and and uh
[01:37:47] and it's not the priorities are i want to be able to scan the text and read it as fast as possible
[01:37:52] and as of this moment the text is easier to read uh they're probably public plugins to fix yeah but
[01:38:01] as soon as you add as soon as you add 10 plugins to fix the w3m issues now you're like okay which
[01:38:08] one is easier to configure because now you have the same configuration outlay to get w3m to do
[01:38:15] what you want. It is a plugin architecture, so it's not as much tweaking and wrapping like you
[01:38:20] have to do. It feels like hacking when you're doing links configuration. But you are adding
[01:38:27] plugins. Well, I have these plugins and this plugin and this plugin, right? And it probably
[01:38:30] pulls those plugins down for free. And so that would be something to look at, right? But out of
[01:38:37] the box, extra time, it's not a fair comparison. It really isn't. It isn't. But one of the things
[01:38:44] that I didn't compare with links was I didn't compare the I mean there's one thing hands down
[01:38:52] so let's write that in our notes. All right what did I do it someplace else? All right so there's
[01:39:02] there's one really clear thing.
[01:39:06] W3M is absolutely a better default experience.
[01:39:14] Absolutely.
[01:39:15] It's the best default experience.
[01:39:22] And we're going to put, yeah.
[01:39:28] All right.
[01:39:31] So I will not, it is absolutely, I installed it and it just worked.
[01:39:36] I didn't have to change anything else and it just worked.
[01:39:40] So for a lot of people, that's going to be, you know, what they're going to want.
[01:39:45] And so Lynx is recommended for disabled users.
[01:39:51] Shouldn't that make it easier?
[01:39:52] I don't know that that's true.
[01:39:59] Is Lynx or W3M better or disabled users?
[01:40:06] W3M is a detailed comparison in 2010.
[01:40:13] We already looked at that.
[01:40:14] Oh, this is a new one.
[01:40:17] This is a 2021 comparison.
[01:40:18] Lynx is ranked 22, while WM is 24.
[01:40:29] what look at this one it says in 2020 w3m is ranked one while links is ranked number two
[01:40:40] this this slant stuff is stupid it's really stupid and 2021 it says that links is links
[01:40:49] is 22 oh they're talking about all over browsers right
[01:40:53] recommends w3m for most people um on html says it's good for the disabled community yeah
[01:41:03] well yeah but i think w3m is probably also good for the disabled community but i don't know that
[01:41:09] um and this is a it's a really close tie right now though uh
[01:41:18] That's how Brian Lundikey reviewed it.
[01:41:21] Brian Lundikey reviewed it after I started using it, by the way.
[01:41:26] Thanks. I had a thing on it.
[01:41:37] Slackware, which browser is better?
[01:41:41] Links-based browsers.
[01:41:44] Links, e-links. These other ones are not even worth looking at.
[01:41:47] they're not even close uh uh makes it a valid option for older hardware new graphical browser
[01:41:56] sure if your browser supports gopher i forgot about that yeah it does it supports all those
[01:42:01] other old things we don't need that though uh conserving the shell command line browser links
[01:42:07] wait a second why is this browsing a little bit easier because it's justifying see this i don't
[01:42:12] understand. See, this is a nice, pretty justification, right? Well, why doesn't...
[01:42:20] I just don't understand.
[01:42:26] See, so first of all, that search took a bit longer. But you see, this has paragraphs now,
[01:42:34] right? So it, you know what, I think it read the CSS on that somehow.
[01:42:42] Interesting.
[01:42:43] Comparing text mode browsers.
[01:42:48] Forward basis number number command line,
[01:42:55] cdappw3, blah, blah.
[01:42:57] Oh, see, yeah, they're installing W3 image.
[01:42:59] The fact that W3 image exists makes me want to vomit.
[01:43:03] And Brow SSH is not happening
[01:43:07] because you have to install Firefox.
[01:43:11] elinks or links elinks is just horrible have they fixed elinks lately
[01:43:15] no i don't even want to look at the two i really don't um
[01:43:22] i don't know man this is this has got me discombobulated now so i'm going to use what i know
[01:43:39] the form fields are not as pretty in links as they are in w3m that's for damn sure so let's
[01:43:45] let's go back to the table that was another one that i really wanted to look at so uh links rbx
[01:43:52] so let me do that really quick uh comparison of tables in w3m and links um
[01:44:09] one last comparison about that so so i mean we pretty much concluded that use either one
[01:44:17] they're they're both good uh for different reasons for different users if you're a beginner who
[01:44:23] doesn't want to spend a lot of hassle configuring something you probably want w3m uh if you don't
[01:44:30] mind configuring things and you like a little bit better layout you probably want i know that sounds
[01:44:37] crazy, but you probably want links because it's more focused on readability, which I did not
[01:44:43] expect to have those words come out of my mouth. And one of those ways, those readability areas is
[01:44:49] tables. And you can make your own decision about this. So I want to show you what tables look like
[01:44:54] in both of them. So we're going to go to rwxrob.live. And then I'm going to, as you can see here,
[01:45:03] this one's indented right here. It's got indentation, easier to read. If you look at the same thing at
[01:45:10] W3M, you get something that's not as easy to read, if you ask me. Same exact content. All right, so
[01:45:20] the reason we're going there is because we want to go to schedule, and I'm going to go look at
[01:45:25] the schedule. I'm going to show you what the table looks like. So, this is an HTML5 table
[01:45:30] uh that's been rendered from github and you can see the columns don't line up and they don't try
[01:45:37] to line up the columns uh it does give you the headers i like that it colors the headers it
[01:45:41] doesn't color the headers in in the other one it does it and it stuffs everything on the same page
[01:45:47] and it wraps it okay now that's i'm okay with that because i can count over which one it is
[01:45:54] and you know be okay with it uh w3 uh m does a little bit different thing there so first of all
[01:46:04] i this can be configured i haven't changed that yet but so let's go back and see so here we come to
[01:46:10] our stuff and you can see they use the entire screen and they try to justify everything well
[01:46:15] they can't justify this stuff over here but they do a damn good job trying to um
[01:46:22] And, I mean, let's be honest.
[01:46:24] This is a better table rendering for most things, I think.
[01:46:31] What's up with this, though?
[01:46:34] That's a problem right there.
[01:46:36] Yeah.
[01:46:38] That's really interesting.
[01:46:43] There's a glitch.
[01:46:45] There's definitely a glitch.
[01:46:47] Yep.
[01:46:52] That is a glitch.
[01:46:53] It's either a screen artifact or it's a glitch.
[01:46:57] Oh, it's a screen artifact.
[01:46:58] It is.
[01:47:00] You see that?
[01:47:01] So this is wrapping each of the columns
[01:47:05] rather than having the column wrap.
[01:47:07] I think, I mean, you could argue
[01:47:10] that that's an easier table to read.
[01:47:11] But most of the time when you come across the table,
[01:47:15] you're, you know, that's not the main thing.
[01:47:21] So, yeah, and if, and the last, so, so tables are definitely different.
[01:47:27] The question is which one is, is going to be more readable for you.
[01:47:34] And I, I don't know.
[01:47:38] I think I'm fine with this because I, I'm going to be counting over the one, the one
[01:47:43] it is anyway.
[01:47:44] And, and I don't, I don't know.
[01:47:50] I just cannot get over how much I like that this stuff has been.
[01:47:53] See, look at this.
[01:47:55] See the headers?
[01:47:56] The headers, see how there's indentation here?
[01:47:59] That's probably something you can add in W3M.
[01:48:02] So let's, I'm going to change the topic again.
[01:48:05] You guys are going to be mad at me for changing the topic all the time.
[01:48:08] But I'm going to give W3M an absolute benefit of the doubt here.
[01:48:15] And I'm going to try to add indentation for paragraphs to W3M.
[01:48:21] And I want to see how much effort that is.
[01:48:23] Because if that's all I have to do to get it to be exactly the same as links, then who knows?
[01:48:28] There's pretty damn cool stuff there.
[01:48:31] So I'm going to repeat those words again because I forgot to set the title.
[01:48:34] I've got to get better at setting topics.
[01:48:41] 3M indent like links, indent for better readability.
[01:48:51] All right, so, I mean, a lot of topic changes there, I get it.
[01:49:09] so let me just recap so the single biggest annoyance that i have so far that i discovered
[01:49:15] today i'm just trying to recap some of these things is what happens with indentation so
[01:49:23] forever i've gotten used to this my eyes when they scan over a page uh i like that i have this
[01:49:29] indentation going on right and that goes for uh you know and if you do it in w3m you don't get that
[01:49:37] it left justifies everything and it depends entirely on bold uh for for that kind of thing
[01:49:44] how's it going guys so i don't know if i am a fan of that because why because when i am reading when
[01:49:51] i'm scanning you see me i'm scanning that text as fast as possible and indentation is like gold
[01:49:58] i mean it is really gold when it comes to browsing a site particularly search index let me give you
[01:50:03] an example of that when it comes to search results. So let's check out DuckDuckGo's search results,
[01:50:11] and specifically regarding the indentation. We're just about indentation right now. We want to see
[01:50:16] if I can even add it to W3M, but I first want to tell you why I think it's important.
[01:50:20] So we're going to change the DuckSearch to use. So right now, it's just using links. So just search
[01:50:26] for Artific Rob, and you can see right away that you have these kind of nice results. I really like
[01:50:33] the results, and you have a certain level of indentation, sort of the same, and that if you
[01:50:43] don't mind spending time comparing links would be better. It just looks to me like it provides a
[01:50:47] better experience than getting websites. Well, we're going to figure that out right now. So,
[01:50:52] this indentation thing is a thing. This is this page in links. It does indent, but it indents
[01:51:00] in sort of a different way. And let's change that and use W3M. So same exact page with W3M.
[01:51:08] I find it fascinating that it left justifies everything else. And then it has this idea of
[01:51:16] left justifying paragraphs like that. I'm going to tell you right now, this is harder to read.
[01:51:19] Colors aside, this is harder to read for me than the other one. And even though it has the
[01:51:27] indentation, right? It does the indentation, but it does it in a way that's not readable.
[01:51:32] And if I do duck, let's do, I'm going to do duck again. I'm going to do it one more time.
[01:51:37] This is, so, and then I do duck, duck, go, and, you know, I can just read it better. It just,
[01:51:45] it breaks up the information in a way that my eyes can glaze over a little bit better.
[01:51:51] Yeah. Those are all good issues. So let's do the same thing for indentation regarding Google.
[01:52:00] Now, the experience on Google, you can go back and watch other parts of the video,
[01:52:04] the experience on Google has dramatically changed now that we're passing the user agent.
[01:52:09] We were not passing the user agent before, and that was making all of the difference.
[01:52:14] It was a huge difference. So you can watch another video on that. So first of all,
[01:52:20] Let's use links, the good old links for Google search.
[01:52:23] Same exact search.
[01:52:24] Two question marks for me.
[01:52:27] And you get this indented.
[01:52:30] Notice the indentation.
[01:52:31] See that?
[01:52:33] It's using cache.
[01:52:34] It's using colors differently.
[01:52:35] It's got the indentation.
[01:52:37] You can kind of read through it.
[01:52:38] I really like these results here, right?
[01:52:41] By the way, those results were not nearly as good when I was sending links as a user agent.
[01:52:45] This is a discovery we made as I've sent already.
[01:52:47] So let's change that same exact thing.
[01:52:50] see what the indentation is with w3m so now on w3m we have everything left justified um wrong page
[01:52:58] oh no that is the right page uh we're scrolling down so our first hit is here
[01:53:04] uh and you can't really distinguish the results same exact content right you can't really
[01:53:11] distinguish the results because there's absolutely no indentation at all and for some reason it seems
[01:53:16] like w3m has decided by default to not use indentation to save on screen real estate or
[01:53:21] something i'm not a fan i'm not a fan of that so uh despite the extra configuration links takes
[01:53:28] in this ancient nature uh i'm gonna change it back because i feel a little bit leery and you
[01:53:35] gotta understand when i made this video i've said this a thousand times when i went into this video
[01:53:39] i thought that i was going to be coming out of it changing to w3m and inadvertently found out that
[01:53:44] changing my user agent is really the key in Lynx despite all this extra configuration that I am a
[01:53:49] big Lynx fan still because this is just so much easier to navigate. I mean, it's just so much
[01:53:55] easier to navigate and I can read it better and everything. So to be fair to W3M, the final thing
[01:54:02] I'm going to do is I'm going to see if it's possible to set up indentation styles with W3M.
[01:54:07] God knows I spent hours of configuration settings, not including indentation, that was the default,
[01:54:14] for for uh for you know for links uh getting the code the default links by the way it sucks
[01:54:21] i mean it's just it's abysmal and i'm going to show you really quick so um i mean i i don't know
[01:54:29] if i even could i show you it it's abysmal it takes forever to accept cookies it you have to
[01:54:36] you know you can it's just so bad and and you never people started up and like i'm never using
[01:54:41] this. So, to be fair, I want to give W3M the same benefit of the doubt. And so, let's say,
[01:54:49] can I activate indentation in W3M browser? And it's probably going to be hard for us to find this.
[01:55:00] The text-based browser, you can browse local documents. W3M is on SourceForge, seriously?
[01:55:10] It's on SourceForge still?
[01:55:12] No.
[01:55:16] No.
[01:55:18] Just no.
[01:55:23] That's such a huge strike against it.
[01:55:27] I mean, where is the link's source code maintained?
[01:55:31] I think it's still...
[01:55:32] Where is the link's source code?
[01:55:35] I think it's still on their old thing, right?
[01:55:40] Get the source code.
[01:55:41] Nope.
[01:55:42] Lynx browser from Lynx.
[01:55:47] What?
[01:55:47] So it does have a GitHub repo.
[01:55:50] I'm sure.
[01:55:51] Oh, there you go.
[01:55:52] Lynx current development.
[01:55:56] We are working on Lynx 2.9.
[01:55:57] For example, it was a development version.
[01:56:01] Anyway.
[01:56:01] So, I mean, you can't say Lynx doesn't have active participation, but their manuals on SourceForge.
[01:56:07] Seriously?
[01:56:07] I mean, seriously.
[01:56:10] Guys, get off SourceForge. Seriously, get off SourceForge. If you don't know why you should
[01:56:18] be getting off SourceForge, we're done here. We're really done here. It was written by a person in
[01:56:28] Japan, .jp. The algorithm is using a terminal browser. You know, I wonder if this is why they
[01:56:35] did it because i wonder if it has like a uh an asian language slant that might be because you
[01:56:41] know the justification would be a different sort of issue uh specify tab width default is eight
[01:56:47] reads the document from standard input displays
[01:56:53] what is what is tab width uh just to say this source force can go die in a ditch
[01:57:02] uh yeah um specified number specified number preserved internally when reading text
[01:57:09] plain document from center put default is a thousand um
[01:57:14] and shift js look at that it is true so w3m has got has got an has got an asian slant to it
[01:57:29] yeah it does uh yeah that's interesting that's that's really interesting to me
[01:57:37] source for just amazing
[01:57:41] uh text document internet messages visual startup mode show the bookmark
[01:57:57] uh rendered frames automatically render frames so it does render frames if you want to do that i
[01:58:02] don't i don't want frames rendered automatically absolutely never uh toggle search wrap mode no
[01:58:09] can't figure any names it does cookies no cookies don't process cookies you can turn
[01:58:14] that off that'd be fast show line number no dump no it does have better dumping
[01:58:19] uh specify document width no number of pixels per character
[01:58:25] how about indent i don't think you can indent i think there's like a tab space thing
[01:58:33] i wonder if that's going to change it uh specify the time but the default is eight well no because
[01:58:39] if it's on then it's clearly not doing it you can't i'm going to conclude you can't change it
[01:58:46] you can't you cannot change the indentation decision unless you compile your own uh
[01:58:55] internet message notes this last determines document type from header
[01:58:59] i am i am going to say you can't do it
[01:59:07] so far i haven't seen any ability to customize
[01:59:14] uh the format and and that would be a surprise anyway because you know it is a text-based browser
[01:59:20] uh yeah right not anymore anyway um insert a string as a header no mouse don't activate the
[01:59:33] mouse why the would you activate your mouse anyway it's a text browser people um
[01:59:42] So there are a number of really dubious decisions that have been made by the W3M team.
[01:59:49] And the decisions from the Lynx team are not dubious.
[01:59:56] They're old.
[01:59:56] They have to maintain old standards and stuff.
[02:00:00] I want to say concurrency.
[02:00:04] I don't know.
[02:00:05] I really want to see the concurrency question, see which one is.
[02:00:07] But I am not encouraged by the decisions of the W3M team.
[02:00:12] so if you know measure for pound for pound if you measure them they're you know they're they
[02:00:19] weigh almost equally in usage but uh when you start to add in the design decisions of the of
[02:00:26] the w3 team versus the links team then you have to add things like they chose to horse on source
[02:00:31] forge okay they chose to support mouse configuration out of the box whoop they chose to
[02:00:39] not indent their text paragraphs.
[02:00:41] Oop!
[02:00:42] You know, and
[02:00:44] we were free with SourceForge
[02:00:47] and SVN. We probably were
[02:00:49] at one point. SVN was disastrously
[02:00:51] bad, though.
[02:00:52] So, at least SourceForge was independent,
[02:00:57] right?
[02:00:57] So, I don't know.
[02:01:01] I'm not seeing the opportunity
[02:01:03] to do indentation here.
[02:01:04] I'm just not seeing it.
[02:01:08] You can change key bindings, fine.
[02:01:10] And by the way, the default W3M key bindings are pretty nice.
[02:01:15] In links, you have to change them to VI, and then they're awesome.
[02:01:17] But you have to change it.
[02:01:20] I'm not seeing anything else here.
[02:01:23] I want to see if you can change the format of the output.
[02:01:27] Is it internet message mode?
[02:01:30] Nope, we already looked at this.
[02:01:33] Yeah.
[02:01:37] and i'm really glad i went through this with you guys i am because i was just about to throw out
[02:01:43] my links configuration and i am really glad i didn't okay so this is another thing you can run
[02:01:49] local cgi and i was saying hey this is a really cool thing you know what when a design team adds
[02:01:54] crap to a thing that it doesn't need you can start to understand the team and the project's goals
[02:02:03] why would you add cgi support it's like you don't need that well you can use it as a form browser
[02:02:10] now you're like i don't care i just want a text browser that works as a text browser the end
[02:02:16] don't try to make it into a bunch of other things and that's i think that's kind of the problem
[02:02:19] was w3m has been so many things at so many different times in its life it's been the best
[02:02:24] tool for rendering html uh in in uh has exec links has exec okay well there you go maybe it was there
[02:02:34] originally i don't know but i what honestly i want to see a true version of links that's
[02:02:42] rendered without all of the configuration crap and i've talked about doing that on stream i talked
[02:02:47] about at some point maybe make redoing links in go like from scratch it'd be a huge monumental
[02:02:53] effort but it would only do one thing browse text really well and allow people to control
[02:02:59] allow the reader to control how they're seeing it uh you should see ed browser so minimal now
[02:03:05] that's the kind of thing that might be might be worth looking at yeah you don't even see the site
[02:03:11] wow um so we'll have to look at that one let's see w3m w3 controls text place w3 control delete
[02:03:23] um by the way you see how this this look at how easy this is to read y you see this
[02:03:30] it has indentation when you have like source code those that indentation makes all the difference
[02:03:36] dude it is really important to see that and and and i'm going to show you this exact same page
[02:03:43] uh using um using um 33m and i'm just going to keep i'm just going to keep hitting that point
[02:03:53] home. So there's the manual. Sites are blowed anyway. Yeah, Cognito, we've been talking about
[02:04:00] that a lot, actually. So here's all the same stuff, right? Now, this I find interesting. This
[02:04:09] did actually indent. That's nice. That is a nice pretty table for you right there, right?
[02:04:18] You'll never see a table like that in links.
[02:04:21] Yeah, go back to Gopher.
[02:04:25] There's been talk about it, actually.
[02:04:27] We're going to build KEG.
[02:04:29] Yeah, the knowledge exchange network.
[02:04:31] The knowledge exchange grid.
[02:04:33] That's what we're building it, actually.
[02:04:35] I'm just going to just use Markdown only.
[02:04:38] Hyperlink operations.
[02:04:40] Links like key bindings.
[02:04:48] this is some I'm browsing the same thing I was just browsing with this time I'm
[02:04:52] browsing it in it does have horizontal rules that are nice and solid but local
[02:04:59] CGI so there I didn't dented the bulleted list and this I don't like this
[02:05:08] is something I really don't like at first this actually annoyed me about
[02:05:11] links so the paragraphs get indented but the source code gets left justified
[02:05:15] every time and uh i've come to really appreciate that because now i know when it was when it's
[02:05:22] really code let's look when you get a code block the code block is left justified the the paragraph
[02:05:26] preceding it is here but if i hear i can't tell what's code and what's not you know what i mean
[02:05:32] i can't tell in fact it'll code it'll color in a different color and this doesn't it doesn't
[02:05:36] mean it can't do it it just means it doesn't um uh i no longer see the site all i see is script
[02:05:43] div paragraph d yeah yeah use links to get behind paywalls and the sleep pop-ups oh yeah i've been
[02:05:52] doing that a long time you can do it with both by the way uh so i i i'm you know i i'm gonna i'm
[02:06:02] gonna wrap up this part of the video for today um and i'm gonna take a i'm gonna take a break
[02:06:10] It's Ed, the editor for the web.
[02:06:16] And I'm going to change the topic.
[02:06:23] You know what?
[02:06:26] I think I'm going to wrap up this particular video.
[02:06:29] And then I'm going to start a new video.
[02:06:30] This video has just been about links in W3.
[02:06:33] So my conclusion is I'm going to keep links.
[02:06:38] And I learned a couple of things.
[02:06:41] I learned that I have to put a user agent string in my links
[02:06:46] to have it work the way I really want it to.
[02:06:48] And I got lured very, very much.
[02:06:53] I got strongly lured to W3M.
[02:06:55] I really did.
[02:06:56] But I cannot give up indentation.
[02:07:02] And there's no way to change it that's obvious.
[02:07:05] Best streamer.
[02:07:08] If anybody finds any problems with my conclusions and they've seen, oh, well, you can change indentation styles and everything done between them, please let me know.
[02:07:19] I do benefit when you're on.
[02:07:23] I do.
[02:07:24] And, no, I love your tools.
[02:07:27] That's why the community is always better.
[02:07:29] I wouldn't be doing this by myself.
[02:07:30] I wouldn't be doing this at all without the community.
[02:07:33] So, in this particular case, the community was like, I don't know.
[02:07:36] This looks a little bit better.
[02:07:37] Are you sure about the user agent thing?
[02:07:39] And by listening to others, I was able to check my own biases going into this
[02:07:46] and find an error that I had made in my user agent string,
[02:07:50] which was causing things to not work.
[02:07:51] And discover that, yeah, the secret to getting to dev.to
[02:07:58] is actually not just being HTML5 compatible,
[02:08:02] but changing your user agent because links is blocked.
[02:08:07] flippity flop yep i flop i'm gonna own it i flip and flop all the time because i get new information
[02:08:13] and if you don't flip and flop you can live with your dogmatic world if you want to but you will
[02:08:20] not be uh a better person science flops and flips all the time true science because it's always
[02:08:28] getting new information you have to you have to flip and flop if if you if you don't look it it
[02:08:35] can be jarring it's jarring for me to add to change because i have to move everything over
[02:08:40] from from gitlab to github after i was there for a while you know what i mean uh i just moved to
[02:08:45] emacs paradigm shift is what it is i like that it's a paradigm shift uh emacs i tried emacs for
[02:08:53] a while and i my my hands are just too too hell-bent on vi they just they just love the
[02:08:58] me I think you're a man of science yes yes you are and people give me crap about changing my
[02:09:06] opinions all the time and there's definitely video evidence of me changing my opinions
[02:09:09] uh and I'm I'm always open to changing my opinions and I think we should be
[02:09:14] and in this particular case my opinion that changed is I need to stay with links which
[02:09:19] ultimately means guys that we have to make easy links so I I during the part of this
[02:09:28] video, I said I wasn't going to do easy links. Easy links is a links installation that takes
[02:09:34] care of all the configuration crap for you and makes it behave like W3M. Personally, I wish they
[02:09:41] would make those things the defaults, but there's no chance of that. There's a bunch of, you know,
[02:09:44] the links people are not inclined to be open to that kind of thing. But what I can do is I can make
[02:09:52] a basic shell script that if you run it will you just you do you know sudo apt install links or
[02:09:59] whatever you you know pacman or whatever you get links on your system and you run the script and
[02:10:04] it does all the configuration for you so that it looks the way mine does and behaves the way mine
[02:10:10] does and it has has um you know a better better color scheme a better but more than that it you
[02:10:16] know it has has all that except cookies by default and all those things vi bindings there's tons of
[02:10:21] things that you have to sludge through to get to that, to understand all those things. And that's
[02:10:26] because out of the box, it's practically unusable. Let me just prove it to you. I mean, I can't even
[02:10:30] open dev.to. User bin links, HTTPS. I can't even open it because it thinks it's a bot, right?
[02:10:38] So even if I were to, I could do this user agent equals something else. Let's see what we can get.
[02:10:51] yay so but see i still have to do other things um and you don't get transparency and you have to
[02:11:01] you know you don't get just a bunch of other stuff you have to have to mess with so uh it
[02:11:06] that that's good though that's good that man sacrifice i'm glad you agree uh i think creating
[02:11:12] that script is is going to be a important thing and uh and uh i'm going to use this video uh to
[02:11:19] refer to uh when we do that and we make a video the launching easy links and when we want to have
[02:11:25] it all finished because i'm going to say well they're going to say why aren't you using w3m i
[02:11:28] say go watch the five hour video where we talk about why we go through every single little thing
[02:11:33] and you know what i'm saying so oh by the way if you want to get rid of that just put links in here
[02:11:39] and it will uh it'll get rid of that yeah wait i want to quit yes they won't do that stupid
[02:11:48] warning. But just a little quirks in ourselves. That's all for me. Talk to you later.
[02:12:18] Thank you.
[02:12:48] Thank you.
[02:13:18] Thank you.
[02:13:48] Thank you.
[02:14:18] Thank you.
[02:14:48] Let's go.
[02:15:18] All right.
[02:15:48] I'll see you next time.
[02:16:18] Thank you.
[02:16:48] Thank you.
[02:17:18] Thank you.
[02:17:48] Thank you.
[02:18:18] Thank you.
[02:18:48] Thank you.
[02:19:18] All right.
[02:19:48] All right.
[02:20:18] Thank you.
[02:20:48] Thank you.
[02:21:18] Thank you.
[02:21:48] Thank you.
[02:22:18] Thank you.
[02:22:48] Thank you.
[02:23:18] I'll see you next time.
[02:23:48] Thank you.
[02:24:18] Thank you.
[02:24:48] Thank you.
[02:25:18] Let's go.
[02:25:48] Thank you.
[02:26:18] Thank you.
[02:26:48] Thank you.
[02:27:18] Thank you.
[02:27:48] Thank you.
[02:28:18] Thank you.
[02:28:48] Thank you.
[02:29:18] Thank you.
[02:29:48] Thank you.
[02:30:18] Thank you.
[02:30:48] Thank you.
[02:31:18] Thank you.
[02:31:48] Thank you.
[02:32:18] Thank you.
[02:32:48] I'm going to go ahead and put it in the middle of the middle.
[02:33:18] Thank you.
[02:33:48] Thank you.
[02:34:18] All right.
[02:34:48] Thank you.
[02:35:18] All right.
[02:35:48] Thank you.
[02:36:18] We'll be right back.
[02:36:48] I'm going to go ahead and do it.
[02:37:18] I'm going to go ahead and put it in the middle of the middle.
[02:37:48] Thank you.
[02:38:18] I don't know.
[02:38:48] Thank you.
[02:39:18] Thank you.
[02:39:48] So, let's go.
[02:40:18] Thank you.
[02:40:48] Here we go.
[02:41:18] Thank you.
[02:41:48] Thank you.
[02:42:18] Thank you.
[02:42:48] Thank you.
[02:43:18] Thank you.
[02:43:48] Thank you.
[02:44:18] Thank you.
[02:44:48] Thank you.
[02:45:18] Thank you.
[02:45:48] Thank you.
[02:46:18] Thank you.
[02:46:48] Thank you.
[02:47:18] Thank you.
[02:47:48] So, let's go.
[02:48:18] Thank you.
[02:48:48] All right.
[02:49:18] Thank you.
[02:49:48] Thank you.
[02:50:18] Thank you.
[02:50:48] Thank you.
[02:51:18] Thank you.
[02:51:48] Thank you.
[02:52:18] Thank you.
[02:52:48] All right.
[02:53:18] Thank you.
[02:53:48] Thank you.
[02:54:18] All right.
[02:54:48] Thank you.
[02:55:18] Thank you.
[02:55:48] Thank you.
[02:56:18] Thank you.
[02:56:48] Thank you.
[02:57:18] Thank you.
[02:57:48] So, I'm going to take a look at the top of the top.
[02:57:51] It's a little bit bigger than the top.
[02:57:54] It's a little bit bigger than the top.
[02:57:57] I'm going to take a look at the top.
[02:58:00] I'm going to take a look at the top.
[02:58:03] I'm going to take a look at the top.
[02:58:06] I'm going to take a look at the top.
[02:58:08] I'm going to take a look at the top.
[02:58:10] I'm going to take a look at the top.
[02:58:12] I'm going to take a look at the top.
[02:58:14] I'm going to take a look at the top.
[02:58:16] Thank you.
[02:58:46] Thank you.
[02:59:16] Thank you.
[02:59:46] Thank you.
[03:00:16] Thank you.
[03:00:46] Thank you.
[03:01:16] Thank you.
[03:01:46] Thank you.
[03:02:16] Thank you.
[03:02:46] Thank you.
[03:03:16] Thank you.
[03:03:46] Thank you.
[03:04:16] Thank you.
[03:04:46] Thank you.
[03:05:16] Thank you.
[03:05:46] Thank you.
[03:06:16] Thank you.
[03:06:46] Thank you.
[03:07:16] Thank you.
[03:07:46] All right.
[03:08:16] Thank you.
[03:08:46] Thank you.
[03:09:16] Thank you.
[03:09:46] Thank you.
[03:10:16] Thank you.
[03:10:46] Thank you.
[03:11:16] Thank you.
[03:11:46] Here we go.
[03:12:16] All right.
[03:12:46] I'm going to go ahead and do a little bit.
[03:13:16] Thank you.
[03:13:46] Thank you.
[03:14:16] Thank you.
[03:14:46] Thank you.
[03:15:16] Thank you.
[03:15:46] Thank you.
[03:16:16] Thank you.
[03:16:46] I'll see you next time.
[03:17:16] I'm going to go ahead and do it.
[03:17:46] Thank you.
[03:18:16] Let's go.
[03:18:46] Thank you.
[03:19:16] All right.
[03:19:46] Thank you.
[03:20:16] Thank you.
[03:20:46] Thank you.
[03:21:16] Thank you.
[03:21:46] Thank you.
[03:22:16] Thank you.
[03:22:46] Thank you.
[03:23:16] Thank you.
[03:23:46] Thank you.
[03:24:16] Thank you.
[03:24:46] Thank you.
[03:25:16] Thank you.
[03:25:46] Thank you.
[03:26:16] I'm going to go ahead and put it in the middle of the middle.
[03:26:46] Thank you.
[03:27:16] Thank you.
[03:27:46] Thank you.
[03:28:16] I'm going to go ahead and put it in the middle of the middle.
[03:28:46] I'm going to go ahead and get it.
[03:29:16] Thank you.
[03:29:46] Thank you.
[03:30:16] Thank you.
[03:30:46] Thank you.
[03:31:16] Thank you.
[03:31:46] Thank you.
[03:32:16] All right.
[03:32:46] So, let's go.
[03:33:16] Here we go.
[03:33:46] Thank you.
[03:34:16] All right.
[03:34:46] Thank you.
[03:35:16] Thank you.
[03:35:46] Thank you.
[03:36:16] Thank you.
[03:36:46] Thank you.
[03:37:16] All right.
[03:37:46] Thank you.
[03:38:16] Thank you.
[03:38:46] So, let's go.
[03:39:16] Here we go.
[03:39:46] Thank you.
[03:40:16] Thank you.
[03:40:46] Thank you.
[03:41:16] Thank you.
[03:41:46] Thank you.
[03:42:16] I'm going to go ahead and put it in the middle of the middle.
[03:42:46] Thank you.
[03:43:16] Thank you.
[03:43:46] Thank you.
[03:44:16] Thank you.
[03:44:46] Thank you.
[03:45:16] Thank you.
[03:45:46] Thank you.
[03:46:16] Thank you.
[03:46:46] Thank you.
[03:47:16] Thank you.
[03:47:46] Thank you.
[03:48:16] So, let's go.
[03:48:46] All right.
[03:49:16] Thank you.
[03:49:46] Thank you.
[03:50:16] Thank you.
[03:50:46] Thank you.
[03:51:16] Thank you.
[03:51:46] Thank you.
[03:52:16] Thank you.
[03:52:46] Thank you.
[03:53:16] I'm going to go ahead and do it.
[03:53:46] Thank you.
[03:54:16] All right.
[03:54:46] All right.
[03:55:16] Thank you.
[03:55:46] Thank you.
[03:56:16] Thank you.
[03:56:46] Thank you.
[03:57:16] Thank you.
[03:57:46] I'm going to go ahead and do it.
[03:58:16] All right.
[03:58:46] Thank you.
[03:59:16] Thank you.
[03:59:46] Thank you.
[04:00:16] I'm going to go ahead and put it in the middle of the middle.
[04:00:46] Thank you.
[04:01:16] Thank you.
[04:01:46] Thank you.
[04:02:16] I'll see you next time.
[04:02:46] I'm going to go ahead and put it in the middle of the middle.
[04:03:16] Thank you.
[04:03:46] Thank you.
[04:04:16] Thank you.
[04:04:46] Here we go.
[04:05:16] Thank you.
[04:05:46] Thank you.
[04:06:16] Let's do it.
[04:06:46] All right.
[04:07:16] Thank you.
[04:07:46] So, let's go.
[04:08:16] Thank you.
[04:08:46] So, let's go.
[04:09:16] Thank you.
[04:09:46] Thank you.
[04:10:16] Thank you.
[04:10:46] Thank you.
[04:11:16] Thank you.
[04:11:46] Thank you.
[04:12:16] All right.
[04:12:46] Thank you.
[04:13:16] Thank you.
[04:13:46] Thank you.
[04:14:16] Thank you.
[04:14:46] So, let's go.
[04:15:16] Thank you.
[04:15:46] Thank you.
[04:16:16] All right.
[04:16:46] Thank you.
[04:17:16] Thank you.
[04:17:46] Thank you.
[04:18:16] Thank you.
[04:18:46] Thank you.
[04:19:16] Thank you.
[04:19:46] Thank you.
[04:20:16] I'm going to go ahead and do it.
[04:20:46] Thank you.
[04:21:16] Thank you.
[04:21:46] Thank you.
[04:22:16] Thank you.
[04:22:46] Here we go.
[04:23:16] So, let's go.
[04:23:46] Thank you.
[04:24:16] Thank you.
[04:24:46] Thank you.
[04:25:16] Let's go.
[04:25:46] Thank you.
[04:26:16] Thank you.
[04:26:46] Thank you.
[04:27:16] I don't know what to do with the fingers.
[04:27:19] I'm going to go ahead and I'm going to go ahead and put it on the other side.
[04:27:24] I'm going to go ahead and play.
[04:27:28] I'm going to go ahead and play.
[04:27:31] I'm going to go ahead and play.
[04:27:35] I'm going to go ahead and play.
[04:27:38] I'm going to go ahead and play.
[04:27:41] I'm going to go ahead and play.
[04:27:44] Thank you.
[04:28:14] Thank you.
[04:28:44] Thank you.
[04:29:14] Thank you.
[04:29:44] All right.
[04:30:14] Thank you.
[04:30:44] Thank you.
[04:31:14] Thank you.
[04:31:44] Thank you.
[04:32:14] Thank you.
[04:32:44] Thank you.
[04:33:14] Thank you.
[04:33:44] I'm going to go ahead and get it.
[04:34:14] Thank you.
[04:34:44] Thank you.
[04:35:14] All right.
[04:35:44] Thank you.
[04:36:14] I'm going to go ahead and put it in the middle of the middle.
[04:36:44] Thank you.
[04:37:14] So, let's go.
[04:37:44] Thank you.
[04:38:14] Thank you.
[04:38:44] Thank you.
[04:39:14] Thank you.
[04:39:44] Let's go.
[04:40:14] Thank you.
[04:40:44] I'll see you next time.
[04:41:14] Thank you.
[04:41:44] Thank you.
[04:42:14] Thank you.
[04:42:44] Let's go.
[04:43:14] Thank you.
[04:43:44] Thank you.
[04:44:14] Let's go.
[04:44:44] Thank you.
[04:45:14] Thank you.
[04:45:44] Thank you.
[04:46:14] Here we go.
[04:46:44] Thank you.
[04:47:14] Thank you.
[04:47:44] I'm going to go ahead and put it in the middle of the middle.
[04:48:14] Thank you.
[04:48:44] All right.
[04:49:14] Thank you.
[04:49:44] Thank you.
[04:50:14] Thank you.
[04:50:44] Thank you.
[04:51:14] Thank you.
[04:51:44] Thank you.
[04:52:14] I'm going to go ahead and put it in the middle of the middle.
[04:52:44] Here we go.
[04:53:14] Thank you.
[04:53:44] Let's go.
[04:54:14] Thank you.
[04:54:44] Thank you.
[04:55:14] I'm going to go ahead and do it.
[04:55:44] I did a video on that imposter syndrome thing.
[04:55:50] It's like a real problem.
[04:56:14] strong opinions weekly w-e-e-k held changed every week that's me
[04:56:25] i keep getting new information
[04:56:33] um this video guys is talking about imposter syndrome
[04:56:45] this I suck I rock video I know it's about an hour long it's one of my better videos I really
[04:56:52] hope you will watch it um in fact I need to add that to my um I need to add this to my to my um
[04:57:01] autodidactic
[04:57:03] playlist.
[04:57:06] Yeah.
[04:57:13] Because it's so important. I mean, it goes through the stuff that
[04:57:16] we all go through. I think I need to go through certification, too.
[04:57:20] Why certify? That's probably one of my
[04:57:24] better videos. Nobody knows about it, but
[04:57:27] Yeah, how's it going Q?
[04:57:39] This is funny.
[04:57:59] Should you certify it or not?
[04:58:00] I even made a graphic.
[04:58:01] That's how fancy I was that day.
[04:58:06] I made a graphic.
[04:58:07] I did.
[04:58:08] spent a lot of time on that graphic. Yeah, I was like imagining all the different things.
[04:58:13] Hey look, what is that one?
[04:58:25] Is this one of my learning ones?
[04:58:38] you're awesome that was nice
[04:58:41] oh this was just a random thing
[04:58:47] all right I'm not worried I thought for a second
[04:58:57] it was something I've forgotten
[04:58:59] yeah yep
[04:59:05] uh yeah the more you the more you know the more you is it Aristotle the more the more the more
[04:59:15] you know you don't know yeah let's put that in the quotes list yeah definitely quotes list thing
[04:59:21] I'm gonna try my new quotes command whoo somebody suggested that the other day I'm like of course
[04:59:27] I just have to have time to make it.
[04:59:28] It's not even that hard
[04:59:32] now that they're all their own files.
[04:59:33] Aristotatl.
[04:59:36] Thank God for Aristotle and Plato
[04:59:40] who wouldn't have any of Socrates' writing
[04:59:42] because he didn't write anything.
[04:59:43] True story.
[04:59:44] I did not know that.
[04:59:47] I got that from the documentary.
[04:59:48] There's a good Netflix documentary on
[04:59:50] what's it called?
[04:59:52] The geniuses of the ancient era.
[04:59:55] And one of them that they do is Socrates.
[04:59:57] They do Confucius, Socrates, and Buddha.
[05:00:00] And it's just amazing.
[05:00:04] Amazing stuff about Socrates.
[05:00:05] I had no idea.
[05:00:06] YouTube search query, I think.
[05:00:13] Doesn't work on mobile.
[05:00:14] It was a Y2 app on the channel home tab.
[05:00:18] Well, I don't know why that would be.
[05:00:25] Can you see if it's actually opening the whole thing?
[05:00:29] I mean, I wonder how we'd figure that out.
[05:00:32] Let me know, if Iphohanser.
[05:00:38] Hmm.
[05:00:42] Put the voice into Socrates' work, right?
[05:00:47] But Socrates, I think it's funny that they portray Socrates as not really talking.
[05:00:55] And, you know, it's like he's deaf.
[05:00:59] I mean, it's like he's a mute in Bill and Ted's Excellent Adventure.
[05:01:02] They portray Socrates as if he can't speak.
[05:01:05] And I'm like, no, man, that guy was speaking all the time.
[05:01:09] It's like, I almost think it was a nod from the original writers to say,
[05:01:13] oh, we're going to mess with you here.
[05:01:14] We're going to take Socrates' voice away.
[05:01:16] We're not going to let him talk.
[05:01:17] The only thing the dude did was talk.
[05:01:19] So you're going to make Socrates mute?
[05:01:23] It's like, I'm currently on mobile through Android IRC, I believe it was a client.
[05:01:30] Open the YT app.
[05:01:32] Do you know, did it truncate the URL at all?
[05:01:35] That would just help to know.
[05:01:50] iPhone. It's pronounced as the if condition. Ah. If. Okay.
[05:01:57] If condition. If. Oh, hands are. Okay. Yeah.
[05:02:06] What am I doing? I'm just working on my own stuff, trying to clean it up.
[05:02:12] I mean, I believe that's the topic, right?
[05:02:20] yeah that random professional github profile cleanup um
[05:02:26] stuff i have to do it's not particularly fun but i have to do it
[05:02:33] uh and one of the things i have to do this is really funny i've been discovering a whole
[05:02:39] bunch of stuff i wrote that i forgot about um i meant the i in if info but feel free to call
[05:02:50] me Croft. Oh, Croft.
[05:02:52] Ah, okay.
[05:02:53] I just made me think of Sid and Marty
[05:02:58] Croft for some reason.
[05:02:59] Nobody will get that reference, but
[05:03:01] or will you?
[05:03:03] Age of.
[05:03:05] Let's see age of a thing
[05:03:08] in seconds. It's epic.
[05:03:09] Declare. Actually, this needs to be local
[05:03:12] now.
[05:03:12] Path equals
[05:03:15] blah, blah, blah.
[05:03:20] echo usage I'm back to simple usage statements
[05:03:22] return one echo the date minus the date
[05:03:29] there's lots of easier ways to do that Rob but that's okay we'll keep that for now
[05:03:36] age of gl oh it's relatively that does not make sense I don't think this is right
[05:03:50] Oh, no, no.
[05:03:50] It's the age.
[05:03:51] It's like.
[05:03:52] No, no, no.
[05:03:57] I have to change this thing.
[05:03:58] So, prints the age of a thing in seconds since its creation.
[05:04:05] Yep.
[05:04:08] Or is it since it was last modified?
[05:04:12] I think it's last modified.
[05:04:13] Watch.
[05:04:14] Let's touch a GL and see if it changes it.
[05:04:16] Age of GL.
[05:04:19] Three seconds, yep.
[05:04:20] Since it was last modified, not created.
[05:04:31] Yeah.
[05:04:34] By the way, no way for me to check if it truncates the URL,
[05:04:39] but the IRC client itself highlights the whole thing as a URL,
[05:04:42] so the problem must be with YT itself.
[05:04:49] maybe maybe it doesn't see the or i don't know i mean who knows i don't know i mean it could be
[05:04:56] any number of those things but that would be one we'd want to figure out at some point right
[05:05:00] so what am i doing i'm going through the first thing i think i need to do is i need to clean up
[05:05:05] my i have so much stuff in here and i need to give it all nice pretty clean that allows the
[05:05:10] reading of all combined arguments into a single buff that is then echoed or if no arguments or
[05:05:16] detector reads fully from the standard input until there is none left, and echoes that.
[05:05:19] This is notable because it allows the usage of here doc input instead of arguments, making it
[05:05:24] much cleaner blocks of text. C, H title.
[05:05:28] Fine. Yeah, I remember using this. I don't know if I still want to use it, though.
[05:05:35] I mean, I don't even need this down here if I put this here.
[05:05:46] I mean, it's kind of redundant but whatever, htitle, all right, so htitle does this, htitle
[05:05:59] something, and if I do echo something here to htitle, it gives me a title and it does
[05:06:12] the thing produces a centered title in the middle of a horizontal rule of text
[05:06:39] so it does not well that's weird yeah it must be
[05:06:54] yeah video and chat side by side
[05:06:58] hmm yeah that's the one i suck i rock yeah i actually added it to the playlist
[05:07:07] maybe that that will help it um yeah the Vivaldi that sounds really cool Sam
[05:07:17] you know I might have to give Vivaldi a try I might uh yeah I you know I have I keep hearing
[05:07:26] about Vivaldi and I have been intrigued let's just say um it doesn't have a lot of support for
[05:07:36] stuff, but I don't know how much support I actually need, you know. I continue to be intrigued by the
[05:07:44] Vivaldi web browser, particularly because of the quality of the people who continue to recommend it
[05:08:03] to me. I think I need to give it a look. Might as well make this searchable. Oh, I need to fix this
[05:08:17] right away. So watch this though. Yeah, watch. See that? If I want to make it into an automatic
[05:08:23] web commit, no. So now when I open it again, it'll be a DuckDuckGo search. That's broken.
[05:08:33] because it doesn't have okay i'm going to fix that right now i have to fix it right now because this
[05:08:37] right here needs to that's a new thing it didn't be it wasn't a problem before but it is now
[05:08:41] so because i'm back to to github so what that does is that automatically links to a duck duck
[05:08:48] of search uh the most riceable i've that's what i've heard that's that's what i've heard
[05:08:54] and if you're going to have a graphic browser i mean god knows i like to rice the things um
[05:09:00] Is it proprietary?
[05:09:01] Boy, people got no love for Mozilla lately.
[05:09:09] Who was saying somebody was going off on Mozilla lately because of their, was it what they
[05:09:17] say, their promoting censorship of the internet and stuff?
[05:09:22] Man, it's like lightning rod topics.
[05:09:30] how is Vivaldi proprietary
[05:09:39] what the QT stuff
[05:09:43] interesting
[05:09:44] I'm getting distracted
[05:09:48] wait I gotta change the topic
[05:10:00] there some people hate on it you see what I did there so can I just tell you
[05:10:13] how great command-line searching is so normally if I had a web browser I would
[05:10:19] have to go to the web browser and do a search or set the topic but because I
[05:10:23] set the topic with one command and I made the topic the thing I'm going to
[05:10:27] search about and study I can just change it into a search and I don't have to
[05:10:30] change anything else. So pleasing to me. Anyone aware of the method? It seems to be browser
[05:10:37] day-to-day. What would you guys say to that? Yeah, the methods of detaching front-end web dev
[05:10:46] and debugging for browsers. Like perhaps a standalone rendering engine with the ability
[05:10:50] to see and change rendered code. That would be cool. I don't know of anything. But have you
[05:10:55] consider using a standing desk i have a standing desk i do i have this desk right here yep the
[05:11:02] only thing that's stopping me from using a standing desk right now um is streaming because i have to
[05:11:09] and when we get into the house i guarantee you i'm going to fix this so right now the lights that i
[05:11:14] have are situated that if i stand it'll mess the lights up and the camera angle but when i when my
[05:11:21] final version of this
[05:11:23] is going to be so that I can go up or down
[05:11:25] and still
[05:11:27] not lose any of my streaming. So the whole room
[05:11:29] will probably be green. We're going to be moving into a house
[05:11:31] by the end of the year. I don't know how
[05:11:33] but one way or another we're moving into a house by the end
[05:11:35] of the year. We're in an apartment temporarily right now.
[05:11:36] So when that happens
[05:11:39] that's going to be one of my huge criteria.
[05:11:41] Because I love standing desks. I really do.
[05:11:43] And I
[05:11:45] can stand right now.
[05:11:51] nobody cares to see me stand though
[05:11:56] it's like i i seriously the the next the my work office is i'm gonna i'm gonna paint the
[05:12:07] whole freaking thing green because because i like i don't know i i know people like to just have
[05:12:14] show their rooms off and stuff like that but i like to have more flexibility with what's going
[05:12:18] in the background and have more of I just love green screens green screens are so much fun
[05:12:21] and mine's not particularly good it has a little bit of jaggy on the edges of my head and stuff but
[05:12:26] anyway I we're looking at Vivaldi browser that's why people came here they didn't come to see me
[05:12:32] stand up um wow they're talking whoa are you telling me Vivaldi does Markdown straight up
[05:12:42] we were going to make a browser that does that you've got to be does it support Markdown directly
[05:12:46] oh my gosh
[05:12:49] I'm about to freak out
[05:12:52] if it does
[05:12:53] seriously we started making one
[05:12:56] in 2014
[05:12:57] for the essential whip
[05:13:00] which is we're now calling the
[05:13:02] knowledge exchange grid
[05:13:04] keg
[05:13:05] this is cool
[05:13:09] 2006
[05:13:16] Yeah, I'm using Firefox for the most part.
[05:13:22] I use Chrome for development because the dev tools are better.
[05:13:24] Yeah.
[05:13:27] I used Brave for a long time, and then Brave did some nasty things.
[05:13:31] I don't know who's doing nastier things.
[05:13:33] They all have problems.
[05:13:36] Lynx is not doing bad things.
[05:13:38] Let's put it that way.
[05:13:42] Because it's cross-platform, you can reveal it on every desktop.
[05:13:47] Yeah.
[05:13:50] Import bookmark settings from browsers you've used.
[05:13:57] I'm going to install it right now.
[05:14:00] Assuming that works.
[05:14:06] This is the time when you don't get to see what I'm typing.
[05:14:11] Sorry, I'm going to actually doubly do this.
[05:14:14] I'm so sick of doxing things.
[05:14:15] I'm pretty good at not doxing, but
[05:14:17] God knows I still do it.
[05:14:19] Yay, key pass XC for the win.
[05:14:26] There's no such thing as Vivaldi.
[05:14:29] Oh well.
[05:14:30] Oh well.
[05:14:31] I thought I would give it a chance.
[05:14:35] I did, I thought I would give it a chance.
[05:14:41] Vivaldi stable?
[05:14:42] Yeah.
[05:14:43] Well, what is it?
[05:14:46] AptQuery Vivaldi.
[05:14:49] No, what is it?
[05:14:52] It's AptCache, right?
[05:14:56] I don't remember.
[05:14:57] What is it?
[05:15:01] Guys, help me out.
[05:15:02] I think it might be search these days.
[05:15:06] There it is.
[05:15:11] Groovy.
[05:15:11] Is it AppSearch?
[05:15:16] Yeah.
[05:15:16] I'm not seeing it.
[05:15:19] AppSearch for Vivaldi.
[05:15:22] Well, yeah, that's Arch.
[05:15:26] I'm not using Arch.
[05:15:26] You know what's funny?
[05:15:28] Watch this.
[05:15:29] I'm kind of doing this to troll you guys.
[05:15:37] I kind of, I won't lie.
[05:15:41] I'm kind of trolling you here.
[05:15:42] I am.
[05:15:47] I'm going to use the Pop Shop.
[05:15:51] I raise your Pac-Man with Pop Shop.
[05:15:57] Do you fold?
[05:16:00] To be on our side, oh my god.
[05:16:03] There's a lot of reasons to be on our side.
[05:16:05] None of them are you want a life that's free of conflict and confusion.
[05:16:11] so uh i don't know let's try it with valdy oh damn
[05:16:20] exactly it's a troll
[05:16:29] yeah but you can use apps you can you can drop cash now rob
[05:16:33] all right you can watch you can do it you can drop it
[05:16:38] uh-huh yes sir you watch apt search it's actually kind of a good thing right
[05:16:44] let's search for i don't know links
[05:16:47] what none of those are links those aren't links
[05:16:54] i could have swore you could drop it now
[05:16:58] i was wrong you're right you're right i mean there's there is another version you can use
[05:17:08] were just app without app cache and now i have to know it because i'm like freaking out
[05:17:12] i promise we'll get back to the quality stuff see there it is app search
[05:17:18] search search can be used to search for a given regex term in the list of available
[05:17:26] packages and displays matches uh this can be useful if you are looking for packages having
[05:17:32] a specific teacher if you're looking for a path i don't think that it says look see here it says
[05:17:38] it's search app caches it looks like it's the same thing why do i care it's not out of the box yeah
[05:17:43] relax slackware it's still they say it's the oldest supported distro slackware i've heard
[05:17:53] i read that someplace on the internet so i like that search a lot better
[05:17:58] mm-hmm I do I like that I'm gonna stick you know what all right I'm gonna log
[05:18:09] about this I recently learned that app search thing is not actually the same
[05:18:21] as apt-cache search thing, which works better. I had read that drop-cache was
[05:18:44] the same thing but that's a lie it is sorry for the plosive but it's totally a lie do I want to
[05:18:54] save this yes use apt cash search not apt search there boom people are going to be like this guy's
[05:19:12] committing like crazy day you know what that that particular repo is going to be really busy so
[05:19:17] don't follow that repo if you don't want to get a lot of overwhelming notifications and or unless
[05:19:23] you want to get them all some people want to get them all um so this is my log man i got lots of
[05:19:33] things going on here we're still doing the vivaldi thing i i am going to install vivaldi and then i'm
[05:19:37] going to call it a deal yeah pac-man is yeah just no no pac-man right now no nope nope oh god come
[05:19:50] on rob what am i doing i wish i could get that to just stay in the back i actually know how to do
[05:19:56] that should i do it will you guys promise not to tell on me shh be very quiet
[05:20:06] absurd you know what sam i think you're right
[05:20:11] because i it worked on mint and we just tried it on pop and it's not working
[05:20:17] so i think it might not work on debian like raw debian redistros i think it only i think
[05:20:23] mint had made up for it now i think that's probably true i gotta i gotta amend my log i do
[05:20:33] uh it could be true that this is uh the way it is on linux mint but it definitely
[05:20:50] Does not work the same way on pop os exclamation point.
[05:20:55] Yes. Might work on Linux Mint.
[05:21:02] Running an AVM recently for that. Debian based. Interesting. Third party. What are you talking
[05:21:13] about? Doesn't apply to browsers. Most running engines are open source anyway. Yeah. Choose
[05:21:19] choose which dev tools yeah wouldn't that be great I completely agree I agree yeah yeah yeah
[05:21:25] I'm with you I'm with you on that um I'm not going to do this until later if you wanted me
[05:21:37] to see how to steal the background and conduct a theft online look how many I've like logged so
[05:21:44] many hours on this site with all the subscriptions and then and i play all that stuff so so yeah
[05:21:50] so yeah let's uh i still want to give a valdy so aft cash uh search vivaldi i'm gonna say that's
[05:22:02] gonna ruby user agent no is vivaldi written in ruby is vivaldi written in ruby
[05:22:15] it's freeware cross-platform web browser
[05:22:20] all right we're going to open this
[05:22:25] Darcy Blows, FreeWareCrossBuffMoveBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBloBlo.
[05:22:31] We didn't need graphics for that. Why did we do that?
[05:22:33] Vivaldi Technologies.
[05:22:37] Well, close you, make you bigger. I know exactly what I'm going to do now.
[05:22:52] yeah anyway um i can rant until tomorrow i won't but who needs a pdf br
[05:23:00] yes download manager and my type association bundle in the browser
[05:23:04] yeah yep i might i might be drinking the vivaldi kool-aid if it actually opens in my web browser
[05:23:17] which currently it's not very happy doing something just broke my links just crashed
[05:23:23] it did what did it do it put me in like a labrea
[05:23:28] do they think i'm a bot they think i'm a bot and they did that thing where they lock you down
[05:23:34] brave download sorenson the browser i was a big brave fan for a long time but
[05:23:42] um seriously i think i just got labread i do i think they think i'm a bot
[05:23:50] and so they like locked my connection down which is a common thing to do these days
[05:23:53] so that is really interesting they're gonna make me kill the pain what yeah
[05:24:03] they're like you're lying about your web browser we we know you're lying about it so we're gonna
[05:24:11] going to punish you. And Antonio Vivaldi. If you reload the page a couple of times, they
[05:24:24] lock you out. Seriously, look at that. Yeah, they have locked me out.
[05:24:41] let's try it with w3 i need to make a w a version of well
[05:24:47] i'm just curious this is another one of those opportunities to chat to test the two and see
[05:24:56] how they do against each other so vivaldi where is it browsing is not as fast vivaldi.net was i
[05:25:05] on the wrong one so is vivaldi.com not the same one which one was i on
[05:25:11] think it was on this one opening socket it's like no not gonna have it not gonna
[05:25:20] happen whoa I got an SSL error on the Vivaldi page apparently they don't like
[05:25:30] to, they don't like us. They do not like us. They do not like those CLIs. I'm going to try something
[05:25:43] else. curl-i and we'll do a dash l too. Vivaldi. They either really know what they're doing or they
[05:25:57] don't know what they're doing. Oh, they're using jQuery. Really? 2021? Although I will
[05:26:07] say jQuery is pretty damn awesome still. Date cookies. They're setting cookies? I thought
[05:26:15] they were like anti-cookie. They're using WordPress? Vivaldi is using WordPress.
[05:26:27] do i have to tell you
[05:26:29] i stopped supporting plugins like fire mouse gestures and speed dial i couldn't even believe
[05:26:36] that terrible thing's got it got pretty bad vehicles a lot of stuff got bad um i bet you
[05:26:43] cloudfire is the problem here i'm gonna bet you that you can't even open this website yet another
[05:26:51] one i mean i have to wonder if it's because i'm lying about being
[05:26:57] lynx i'm mozilla shh i'm mozilla i'm lynx pretending to be mozilla okay so don't tell
[05:27:08] don't tell let me try it again so look up vivaldi vivaldi
[05:27:16] man it'd be very helpful to mention the irc server and the channel in the twitch description
[05:27:22] oh hey ferris i've you know it's funny because i've been doing that a thousand times
[05:27:29] um uh it is in my twitch description it says click here to chat
[05:27:38] to be fair but it's not in the title the only thing that's worked better is putting it in the
[05:27:45] title and that just eats up too many letters i'm not going to do it but yeah if you go to
[05:27:50] um if you go to the title and i'm also going to have this bridge eventually people i promise you
[05:27:58] twitch people do not get upset we're eventually going to bridge your stuff i'm not going to send
[05:28:03] messages from the chat to you i'm just going to send them from twitch to the irc so that you can
[05:28:08] feel like you can ask your questions and stuff okay i will make that i promise but i'm not going
[05:28:14] apologize for using IRC. I'm using it for all the right reasons. But what I did want to show you is
[05:28:21] that if you go to the channel, twitch.tv slash rwxrob, I think it's gotten kind of pushed down.
[05:28:32] That might be the reason people aren't seeing it. So here, see that? Go to rwxrob live to chat.
[05:28:43] Boom. Right there. First link on the page
[05:28:45] there.
[05:28:46] And if you click
[05:28:49] on any of these, it'll take you to YouTube.
[05:28:51] There's no songs at the moment. Wait.
[05:28:53] Does this... Oh, here it comes. That's interesting.
[05:28:59] Why was that not populating before?
[05:29:01] Oh, I guess.
[05:29:03] Look at this.
[05:29:05] See this? Click me to chat.
[05:29:07] All on-screen chat is through
[05:29:11] IRC Unlogged. Go here to chat.
[05:29:13] So, I've done everything I can.
[05:29:15] The only other better thing to do would be put it in the,
[05:29:21] why do my vids suck?
[05:29:24] Let's tackle this coding afternoon with you, Rob.
[05:29:29] Hi, everyone.
[05:29:29] Hi, Julian.
[05:29:30] Guys, YouTube and Twitter, I love you guys.
[05:29:36] I just, I just, I cannot maintain, you know, looking at it all.
[05:29:41] So, the funnel is IRC.
[05:29:43] I promise you, I'll get you that IRC.
[05:29:45] YouTube description.
[05:29:49] You can't just dip it like this.
[05:29:50] The problem with the YouTube description is that, I don't know.
[05:29:56] Let me take your input there for a second.
[05:29:57] We're supposed to be looking at the Vivaldi browser, but I'm going to take your feedback here for a second.
[05:30:02] I love you guys giving me feedback.
[05:30:04] It really helps.
[05:30:05] I've thought about putting it in every single YouTube description.
[05:30:13] In the title, it works.
[05:30:14] When I put it in the title, it definitely works.
[05:30:16] And I wanted to go, I wanted to do it the OG way.
[05:30:21] Well, yeah, Ferris, you'd a man if you figured that out.
[05:30:24] Or a girl, or whatever you are.
[05:30:25] Those terms don't even work anymore.
[05:30:29] You can't say you'd a man anymore without getting in trouble.
[05:30:31] Or the woman.
[05:30:32] You know, I'm not, I don't mean any gender sexism there.
[05:30:36] I'm sorry.
[05:30:37] I can't even talk about gender without getting on really rocky ground.
[05:30:43] uh seems for a bunch of you need to download the deb yeah i'm going to use the windows of linux
[05:30:50] it really is but it also made it more popular right
[05:30:53] what is involved in why should i care that's what we're supposed to be doing right now but i'm not
[05:30:59] doing it we're sort of doing it um i see what you're saying so if i were to put it you know what
[05:31:07] i mean i guess i could start putting it in the description as the first thing in the description
[05:31:13] every time right um but when you go to the to the channel by itself there's really nothing
[05:31:21] here there's about but nobody clicks on that because there it is right there
[05:31:26] but nobody sees it so i think you're right i think i think making it in the description of
[05:31:32] every of every chat should be in the beginning i'm going to do that for you i'm going to do it
[05:31:37] everyone. I'm going to start saying go here to chat, right? And yeah, that's what
[05:31:44] we'll do. I mean it is the link right here. If you click on that it'll take you
[05:31:48] there. Okie doke, enough of that. Let's play around with the Vivaldi browser.
[05:31:54] Apparently the Vivaldi browser does not let you open it with links as we have
[05:32:02] just determined a gain. I'm going to try one more time. Wait, wait, wait. There's a Vivaldi.com
[05:32:11] and there's a Vivaldi.net. Which one is the right one? Then he got bored of using it.
[05:32:17] Well, at least you're honest. I have to actually go with a graph. I can't even open it with it.
[05:32:27] All right, so, so far, I have several things against Vivaldi.
[05:32:31] My initial impression is tainted.
[05:32:34] Vivaldi's website, least.net, I don't even know which one is the right one, so let's reserve judgment.
[05:32:39] But I'll tell you what, if their website doesn't open in a text-based browser, major strike against them.
[05:32:45] That means they don't understand what the fuck they're doing.
[05:32:48] And number two, if they can't be downloaded onto my system easily and I have to have something else, you know.
[05:32:56] Let's see.
[05:32:57] I think something like chat over at Bubba on Freenode or through the web chat.
[05:33:00] Yeah.
[05:33:01] Well, at one point I had go to chat.rbx.gg to chat.
[05:33:07] And that's better.
[05:33:08] That's a more direct link.
[05:33:11] The problem is that as soon as somebody goes there, they're going to say,
[05:33:14] how can I find where your GitHub stuff is?
[05:33:16] And I like channeling them through that other thing.
[05:33:18] So you're saying Vivaldi.com is the place to go.
[05:33:22] Vivaldi.com.
[05:33:24] Let's try that.
[05:33:26] The Vivaldi browser.
[05:33:28] Well, then what's that net?
[05:33:29] If there's boobies, it's not my fault.
[05:33:31] I'm sorry.
[05:33:33] Ah, Vivaldi net is the Vivaldi community.
[05:33:38] Web app, by the way.
[05:33:41] Yeah, it's just a simple little thing.
[05:33:43] You can always upscale to something better if you want that.
[05:33:46] I've used Vivaldi for a year.
[05:33:49] Never seen their site on Arch.
[05:33:50] Don't need to.
[05:33:51] I always go to chat.rbx.gg.
[05:33:53] You know what?
[05:33:55] You know what I'm going to do?
[05:33:56] Let me put that in my to-do list.
[05:33:57] I'm going to do this for you.
[05:33:59] I'm going to do this for you people.
[05:34:00] I'm going to change references from change chat refs to chat.rwxdg.
[05:34:13] Because that way, it saves you guys a link.
[05:34:16] And then if you really want the other stuff, I can send it to you.
[05:34:20] You can go find it, right?
[05:34:22] So from rwaxrob.live.
[05:34:28] All right, let's do that.
[05:34:29] I'll do that for you, OK?
[05:34:31] Putting that in my to-do's.
[05:34:33] Actually, I don't need to save that to-do.
[05:34:34] Not yet, anyway.
[05:34:35] Aborting commit due to empty commit message.
[05:34:41] Ooh, please also review Brave browser when you get time.
[05:34:44] I've done that quite a bit, but I can do it again.
[05:34:46] I love the Brave browser.
[05:34:48] I used it for years, and then I threw it out.
[05:34:50] Yeah.
[05:34:52] it's Brave. Let me show you this. We're talking about Vivaldi right now, but I want to go ahead
[05:34:58] and show you this. Pick a web browser for you. This particular web browser video will tell you
[05:35:04] why. Recent scandals with Brave. So if you really want to know, I already done a video about that.
[05:35:10] My opinions haven't changed since this time. That was a long time ago, though. That was seven months
[05:35:15] ago that I made that decision. It was tough because I was really a big Brave fan, and then I
[05:35:19] i couldn't do it anymore and now i'm hearing bad things about mozilla even worse than the mr robot
[05:35:23] thing and so now i'm like oh my god in fact the comments on this are pretty interesting there's
[05:35:28] some good comments on this uh how about nix i haven't tried that one yet uh uh firefox's
[05:35:36] this is alexander's comment right here and i actually replied to this uh is really interesting
[05:35:43] happy with vivaldi is alexander here right now uh because yeah he was talking about elinks
[05:35:48] um this is the first time i'd heard that firefox had done things that mozilla had done things
[05:35:53] besides the mr robot scandal and it really made me want to oh you're you're alexander hi sam
[05:35:57] good to meet you um this is this is interesting i'm i'm really glad that you brought that up
[05:36:03] thank you very much for bringing that up uh broke image magic did it didn't know that
[05:36:09] recently huh so anyway back to the loli thing oh god look at that crazy dude
[05:36:15] big old ranting head
[05:36:19] Mr. Headroom
[05:36:21] Max Headroom
[05:36:22] no thank you man
[05:36:25] seriously it's your contributions
[05:36:28] you seriously caused me to change
[05:36:30] my way of thinking about this whole thing
[05:36:31] so I'm really glad you contributed
[05:36:33] because I was like
[05:36:35] well what's this Vivaldi thing
[05:36:37] the proprietary garbage
[05:36:39] well you know people said that
[05:36:41] but Chrome's proprietary garbage too right
[05:36:42] and it's yet the standard for web development
[05:36:45] blah blah blah i mean it's like what proprietary let's at the end of the day mozilla is not free
[05:36:50] mozilla claims to be free but it's the mozilla foundation is is a monster it's a monster it's
[05:36:58] huge it's like every bit as powerful as as any corporation just happens to be categorized
[05:37:03] differently so i don't know i want to let's let's we're sticking with this vivaldi track for a
[05:37:10] second um apparently the vivaldi.net is a community and this is probably what the wordpress thing was
[05:37:16] and i was like hell no in fact let's see if this opens from from links i almost doubt it won't
[05:37:21] i i just don't have time for i don't have time for crappy websites that don't support
[05:37:30] browsers that matter yay that's a nice nice uh didn't they say unfk the internet did they really
[05:37:38] yeah i think they did i think that's what i think that's what sam was mentioning earlier
[05:37:42] uh that is provided the rest is open source interesting uh community poll is your favorite
[05:37:49] who are your favorite youtubers
[05:37:50] mr rob with all of 2 000 followers uh when we ask you to share top well that's interesting
[05:38:00] uh different kinds of camera we take photos what does this have to do with vivaldi
[05:38:05] the Vivaldi community
[05:38:08] oh well
[05:38:10] I'm not going to judge that community
[05:38:11] I tell you what that web page opened
[05:38:13] let's see if this web page opens
[05:38:15] wait they open now why
[05:38:17] it wasn't opening
[05:38:20] before and now it's
[05:38:22] fine getting
[05:38:24] tracked around the web is creepy
[05:38:25] amen
[05:38:26] Vivaldi on Android is one of my new favorites
[05:38:34] the browser feels snappy
[05:38:35] snappy it's snappy
[05:38:38] they got rebuked ferris asked sam sam sam sent the link in the comments i haven't even checked
[05:38:46] it out yet yeah basically they want censorship for the internet according to alexander so
[05:38:52] uh and i'm not doxing him there that's what he put in his comment so
[05:38:56] vivaldi has brilliant tab management features that's why i become addicted
[05:39:01] says clive thompson of wired magazine is privacy dead not in vivaldi this is another reason i
[05:39:08] really really really want to look at vivaldi because brave had privacy concerns at stake
[05:39:13] so did firefox until they didn't um and and brave until it didn't i mean brave has got
[05:39:19] affiliate links by default activated which is super bad uh i mean i would be willing to put
[05:39:26] up with some proprietary stuff how do you know that they're not tracing you through that proprietary
[05:39:30] stuff and they're just telling you that you have privacy. Chrome extensions work. Ooh,
[05:39:37] I'm interested. Color me intrigued. Um, okay. So of all the time to sort your tabs,
[05:39:52] Group tags.
[05:39:53] I don't sort tabs.
[05:39:55] I don't like tabs.
[05:39:57] From Mozilla.
[05:40:01] Oh, Vera, are you there?
[05:40:06] My last URL is not working.
[05:40:08] What changed?
[05:40:08] Did I break something?
[05:40:10] Vera, I think Vera changed something with last URL.
[05:40:14] And my last URL is not working anymore.
[05:40:16] That's how I go look up URL links when you guys post them.
[05:40:22] oh it's working now it wasn't working he fixed it all right pop os is definitely commercial well
[05:40:31] technically yeah it's you're right you're right so let's see links last that's how i open up your
[05:40:39] urls so here's the mozilla blog that's a pretty cool little thing by the way it goes out to the
[05:40:45] remote chat server, downloads the latest
[05:40:47] URL, and then opens it in my text browser.
[05:40:49] There's no question
[05:40:53] that social case, so this is
[05:40:55] a conversation about Mozilla,
[05:40:57] not so much Vivaldi. I kind of want to come back to it, but let's
[05:40:59] no question that social media player
[05:41:01] has a role in the siege to take over
[05:41:03] January 8th, 2021. Wow, this is recent.
[05:41:05] Wow, really recent, like this
[05:41:07] month recent. Since there has been
[05:41:09] significant focus on the deplatforming of
[05:41:11] President Donald Trump, by all means, the question to deplatform
[05:41:13] the head of state is a critical one.
[05:41:15] Ooh, we must come back to this question.
[05:41:19] Not right now.
[05:41:21] I want to look at Vivaldi because that's what I promised I was going to do.
[05:41:24] Vivaldi, community.
[05:41:26] No.
[05:41:28] We want Vivaldi.com.
[05:41:33] Who has a .com anymore?
[05:41:37] That's so boring.
[05:41:40] .com is so boring.
[05:41:43] So, use a built-in add and tracker blocker instead.
[05:41:48] Track and rub is creepy.
[05:41:49] Agreed.
[05:41:50] Create a custom keyboard shortcuts for everything.
[05:41:52] Hmm.
[05:41:55] Don't need Vimium, huh?
[05:41:58] Or you can use Vimium because apparently Chrome extensions are supported.
[05:42:01] How much browser do you want?
[05:42:05] From pyramidism to full-on crazy, find your browser.
[05:42:07] Find your sweet spot.
[05:42:08] Somebody was saying the Unix philosophy in browsers.
[05:42:11] I don't know.
[05:42:12] It looks a lot like that.
[05:42:13] so far uh we have to switch yeah open open BSD at that point that's true right yep yeah I don't
[05:42:24] know I'm kind of I'm kind of intrigued by this Vivaldi on Android is one of my new favorites
[05:42:28] see this is cool that it's like an alternative web browser as well on on mobile and we're gonna
[05:42:33] I'm gonna be getting smartphones here again I don't want to but I'm gonna be getting smartphones
[05:42:37] within the year again.
[05:42:39] Add any website
[05:42:43] as a web panel.
[05:42:44] Interesting.
[05:42:46] Is this the one that they made
[05:42:49] that game streamer,
[05:42:51] what is it? There's a game streamer web browser.
[05:42:53] What's it called?
[05:42:53] I forget the name of it.
[05:42:55] Somebody, there's like a game streamer
[05:42:58] website.
[05:42:58] Vivaldi
[05:43:05] has brilliant top management.
[05:43:07] what's new of our technical preview i'm does it have rss feeds
[05:43:13] does this have an rss feeder here looks like it does oh it has mail handling okay oh no wait
[05:43:22] wait never mind that's please please do not tell me that's aol messaging it looks like aol email
[05:43:30] um chrome extensions work yay um here are three things that work better in vivaldi
[05:43:40] hmm the google chrome browser is everywhere but as our marketing intern
[05:43:45] johannes dolvin observes using it is about putting in the legwork while using vivaldi is about
[05:43:52] getting smart i don't know i'm definitely gonna have to check into this and they support espanol
[05:44:06] i mean come on uh so far i'm very intrigued i've been looking for a good browser that i can really
[05:44:14] get behind and it doesn't have to be mainstream because god knows i just want the minimum on the
[05:44:19] graphics to get me to what I need to be um and I don't do a lot of progressive web app development
[05:44:26] which really requires chrome dev tools um you know because you need to see service workers
[05:44:31] and stuff like that those are not supported in firefox last I checked um
[05:44:35] Vivaldi versus chrome viewing multiple pages
[05:44:39] tab tiling tab tiling see I like tiling and graphic interfaces I don't like them in my
[05:44:48] terminal. That's why I'm not an i3 fan.
[05:44:50] I'd rather manage
[05:44:52] my own windows and panes with Tmux.
[05:44:53] Tab management
[05:44:56] in Vivaldi is superior to
[05:44:57] Chrome.
[05:44:58] Huh.
[05:45:04] Note taking
[05:45:06] in Vivaldi versus Chrome. What are you talking about
[05:45:07] note taking?
[05:45:08] What do you mean taking notes?
[05:45:12] Take notes
[05:45:14] in your browser?
[05:45:17] I could select a word with double click and then do a mouse gesture to open it in the new tab.
[05:45:20] Oh, wow.
[05:45:22] Yeah, that was cool.
[05:45:25] They got rid of that, though.
[05:45:26] I have no idea why, but they did.
[05:45:27] Notes, including screenshots of the current page.
[05:45:31] Whoa, really?
[05:45:32] Wow.
[05:45:33] That's interesting.
[05:45:35] So far, everything that I'm reading and hearing says that this is better.
[05:45:40] It puts more knowledge management power.
[05:45:42] It's a better browser for knowledge workers.
[05:45:45] And God knows we're all about the Association of Federated Knowledge Workers.
[05:45:49] AFK works, Fridays.
[05:45:51] So when I first got introduced to Vivaldi, I asked myself,
[05:45:59] would I even consider switching from Google Chrome?
[05:46:00] I didn't know what factors could possibly mean for me to switching.
[05:46:02] Has anyone tried BVim?
[05:46:06] No.
[05:46:08] If it has good things, it'll end up in Vim eventually.
[05:46:15] And you have improved that.
[05:46:16] I just didn't know why I would risk something that I was comfortable with.
[05:46:20] It turns out this is a false security.
[05:46:22] I know that in Chrome you can do things that cost a putting in legwork.
[05:46:25] They do things smartly.
[05:46:27] Download Vivaldi.
[05:46:28] All right, why not?
[05:46:32] Reaction videos begin.
[05:46:35] Let's develop our own GUI without a hard dependency on any single browser engine.
[05:46:42] With the ability to call on the fly.
[05:46:44] Whichever rendering engine you want.
[05:46:45] Yeah.
[05:46:47] That would be great.
[05:46:48] Nobody is going to make that though.
[05:46:50] Because nobody.
[05:46:51] The people who are going to make that.
[05:46:52] Aren't going to have money.
[05:46:53] Super.
[05:46:56] Do they have their own surf thing?
[05:46:58] I didn't know Suckless had a browser.
[05:47:00] Today I learned Suckless has a browser.
[05:47:02] Surf is a simpler browser.
[05:47:09] Based on WebGTK.
[05:47:10] Cool.
[05:47:12] Oh, Vimbi.
[05:47:14] Let's start the browser.
[05:47:17] Too many tabs.
[05:47:21] I'm a little afraid to open this, Sam.
[05:47:23] A little afraid.
[05:47:26] A little afraid.
[05:47:27] Oh, God.
[05:47:28] It's exhausting so far.
[05:47:31] Yeah, I mean, these are all interesting.
[05:47:37] Oh, so you split a paint out,
[05:47:41] And then so you made this your IRC pane and you made this the video pane.
[05:47:44] See, this is why I wanted to use IRC in the first place.
[05:47:50] I can let people cobble together.
[05:47:51] All these ideas that you guys are talking about, about Unix way, like cobbling things together, that's the primary reason for using IRC.
[05:47:58] If we just go with the Twitch chat, which is more convenient for people viewing on mobile, on Twitch, I validated that, then it's fine.
[05:48:08] And we need to address those people who have that primary need.
[05:48:11] But for the most part, it's so much more flexible because you can use IRC in any way you want to and combine it in any other way that you want to.
[05:48:20] And here's a good example on the screen of someone who has used Vivaldi to combine the IRC chat with the chat, the Windows from the YouTube video.
[05:48:30] Yeah.
[05:48:31] But Twitch chat, yeah, I know Twitch chat is IRC.
[05:48:34] I know.
[05:48:35] I built a whole bot that uses it.
[05:48:36] But it's not true IRC because it requires you to get an OAuth token in order to use it.
[05:48:41] If it were true IRC, it wouldn't require that.
[05:48:44] People could just go in there.
[05:48:44] But they can't do that because then they would have random people going into the chat
[05:48:48] saying whatever they want, whether or not they have a Twitch account.
[05:48:49] And we certainly can't have people using IRC for Twitch without having a Twitch account.
[05:48:54] Now can we?
[05:48:55] You can, though.
[05:48:59] You can.
[05:49:00] People don't know it, but you can do it.
[05:49:01] You can actually, if the ethical stuff.
[05:49:05] Oh, boy.
[05:49:06] so yeah this is pretty cool pretty pretty damn cool here wait you're even watching it in twitch
[05:49:15] there well so you give me twitch the credit good job um yeah so so now i really don't know because
[05:49:23] we've got this suck less thing too which looks really cool i've been really i've been really
[05:49:28] meaning to try suckless as a distro uh and i'm getting okay that's a different thing i don't want
[05:49:33] to get pulled into that right now since we're talking about Vivaldi.
[05:49:35] I'll do that another day. I promise.
[05:49:37] Open with
[05:49:40] Eddie. I didn't realize
[05:49:43] Eddie was the default name of the
[05:49:45] package manager.
[05:49:46] Install is going to want me to do my thing.
[05:49:49] It's going to want me to do the thing with the thing.
[05:49:53] God bless
[05:49:58] KeePassXE. Can I just say?
[05:50:02] It's just so good.
[05:50:03] Wait, where is it, though?
[05:50:06] All right.
[05:50:16] Well, so much for that.
[05:50:20] Experience the one way to see Rivaldi.
[05:50:32] seems to be a dead browser
[05:50:36] oh vimby was a browser
[05:50:39] oh my
[05:50:40] I don't know if I
[05:50:42] oh it is Vivaldi stable
[05:50:43] so it was a Debian package
[05:50:46] this whole time
[05:50:47] Vivaldi
[05:50:50] Azure is pretty
[05:50:52] posted in Twitch chats
[05:50:57] without a Twitch account
[05:50:58] hey interesting
[05:50:59] uh i don't think you can do it someone try it i know you can go the other way
[05:51:05] i don't think you can connect to any twitch chat room without a twitch oauth token and they're
[05:51:14] pretty easy to get and you can't get a token without an account though i don't think you can
[05:51:19] if anybody because they want you to get a token you can do the opposite though
[05:51:22] yeah take care q uh oh you know what it's not in my it's it's underneath my preview
[05:51:34] yeah i'm like revealing myself here but that's how i do stuff default browser not quite yet not
[05:51:42] ready for that not i tell you what i'm gonna cancel that you can check next time please tell
[05:51:47] me that there is like a dark mode my eyes my eyes i'm all look at this i'm all oily too i'm all shiny
[05:51:55] today shiny and oily that's weird why am i it's like why is my skin stressing out like that i
[05:52:06] wonder if it's because i'm letting my hair get longer sweating it's a little hot um
[05:52:14] what am i doing search bing god no go away leave me alone uh open guess menu nope don't know this
[05:52:24] never seen this before mr rob's first experience with vivaldi my first of all my eyes just my eyes
[05:52:31] please tell me oh it's got cool little like panel-y things ah dark mode where is dark mode
[05:52:38] dark mode please tell me there's dark mode yes human what's the difference between human and dark
[05:52:45] oh i see hot pink i like hot's pink um all right human is definitely the way to go
[05:52:55] subtle is not subtle that's that's not subtle that is not the definition of subtle um
[05:53:02] select theme to prefer operating system thing use the operating system theme light theme is called
[05:53:08] human no dark dark theme dark beach what is beach oh no no no beach um schedule theme to change at
[05:53:21] a different time that's kind of cool gosh dang it so far i'm loving this i'm why what is their
[05:53:26] point of existing? Someone tell me. Why does this thing even exist? Yeah, I figured. I want to know
[05:53:38] why it exists. You know what I mean? That's an honest question. Who would make this thing?
[05:53:51] Yeah, but but but why?
[05:53:54] What is what is Vivaldi getting out of it?
[05:53:58] You know what I mean?
[05:54:00] That always interests me.
[05:54:01] So.
[05:54:02] You know.
[05:54:04] Star, Preach, Aurora, Dark.
[05:54:10] Want three pains?
[05:54:13] No, I don't.
[05:54:13] Not right now.
[05:54:15] Nature, abstract.
[05:54:18] cats custom colors aurora dark color oh just use dark all right um
[05:54:26] i don't know what else we got uh i mean gosh dang it the customization is so cool
[05:54:34] i love this browser so far i'm really a fan um
[05:54:40] yeah so far i'm a pretty big fan of this thingamabob
[05:54:48] defaulting to Bing search my PCTT I was like hmm does it have affiliate does it do affiliate
[05:55:02] status when you search let's find out I'm just I always want to know what motivates a company
[05:55:07] continue import settings no thank you
[05:55:13] tracker and ad blocking yes block trackers and ads continue uh oh this is where it helps me out
[05:55:24] okay so here's the operating system we already did this where's human but human human is like
[05:55:30] that weird color we don't want that i'm okay i'm gonna go dark oh human that's not the human in
[05:55:37] your other thing. You make up your mind. All right. I mean, this is fine. Notes. Things
[05:55:49] start to finish my web panels. Tiling. Okay, finish. Oh, boy. Those are, like, really bright
[05:55:56] for some reason. What's new with all these 3.5? I'll tell you what's new. Burning my
[05:56:05] eyes out um i don't know what i think about this so far so good oh my god i have to sign in so i
[05:56:19] I can get my dark things.
[05:56:21] No, YouTube.
[05:56:34] Go away for a second.
[05:56:34] rbx.gg.
[05:56:38] Yay.
[05:56:40] That's nice and dark and happy.
[05:56:42] rbxrob.com.
[05:56:46] Oops.
[05:56:49] i'm kind of into this yeah i'm like really into this it's like sharp what's the inspect element
[05:56:58] look like oh please tell me this can be changed i think it feels like it has chromium under the
[05:57:04] hood yep yep i'm gonna call it i'm gonna call it out i think it's chromium under the hood i bet
[05:57:11] anything. Why can't I change my settings? This is literally the dev tools from Chrome. Requires a
[05:57:27] reload. All right, fine. All right, fine. Reload dev tools. There. This is the dev tools from
[05:57:39] chrome this is definitely built on chromium uh blink engine chromium aha aha aha but i'm okay
[05:57:48] with that i'm okay with it being built on chromium in fact i was looking for a chromium alternative
[05:57:53] did you see they're pulling some of the support from chromium it was in the news this week
[05:57:58] yeah but it's stuff you wouldn't use anyway uh you can use chromium plugins which is why i was
[05:58:04] wondering need dark reader on it can you get dark reader on it well apparently you can just go okay
[05:58:11] this is my new favorite browser i'm just gonna say it uh so far this is hands down the my the
[05:58:19] best browser i've ever used uh a modern browser um sub suck less surf so far is suffocass surf
[05:58:26] also built on chromium um i mean i have to we'll have to give that one in a review but this this
[05:58:35] just upseated uh chrome for me i mean all of this configuration stuff the fact that it has
[05:58:42] all the other stuff built in i have to have an ugly thing there um how do i even add
[05:58:48] how do i add
[05:58:51] oh i just love that you can take notes too that is so cool
[05:58:59] oh it has all your stuff all sorted man oh boy this is really nice
[05:59:06] i like i like this a lot what's this i don't want to sink ever i never want to sink go away
[05:59:16] never ask me this again um is fading content and pauses media focus elsewhere for a while
[05:59:27] what does that even mean control plus dot what does that even mean
[05:59:36] wait
[05:59:40] i don't know what that means it kind of scares me
[05:59:46] oh
[05:59:49] pauses
[05:59:50] why would you do that
[05:59:56] I guess if you're doing twitch or something
[05:59:59] it's pretty
[06:00:01] sort and amazing
[06:00:02] uh
[06:00:04] like vimby oh it's suckle surf
[06:00:07] from the official
[06:00:09] web I forgot whether chromium uses webkit
[06:00:11] yes it does
[06:00:11] I'm pretty sure chromium uses webkit they all do
[06:00:15] uh
[06:00:16] It's simpler than Chromium.
[06:00:18] I mean, it does have some settings and optional dependencies for URL bar,
[06:00:21] but generally all you get is a window with the web page rendered inside it.
[06:00:25] I think I'm okay with the notes thing.
[06:00:31] Does Suckless have notes?
[06:00:33] If it doesn't, I think I want to stay with the graphic one.
[06:00:35] I mean, God knows I like text for that stuff, but...
[06:00:39] In which format are those notes stored?
[06:00:40] Are they viewable by something inside Vivaldi?
[06:00:42] That would be a really great question.
[06:00:46] short little trader video okay fine okay fine you get i'll get i give it your your way
[06:00:52] um
[06:00:55] get his uh wait which one is which one did you
[06:01:05] but make sure you take backups oh yeah i would never i would never depend on it no i that's why
[06:01:14] why I put all my bookmarks into my GitHub repo. Yeah. In fact, I'm trying to make a system. I
[06:01:20] actually want to make a plugin. Yeah. I want to make a graphic plugin that will add bookmarks to
[06:01:27] my YAML page in my Git repo by just pointing to the environment variable to the repo, so it'll
[06:01:32] automatically update it. Because for bookmarks, all I want is the shortcut and the name and the
[06:01:39] bookmark. But I want to save it in a universal format that can be used anywhere. I've already
[06:01:44] started doing that so that's so i want to integrate my stuff together and it and github tends to be
[06:01:53] the place where i'm putting it all together right now so if i go to bookmarks uh i have a little
[06:02:00] generator tool that runs it but i just want to put them here and i know it's going to get long
[06:02:03] but i would rather have a yaml file with all my bookmarks in it that i can search using yq
[06:02:08] than anything else because everything else is at the Suckless Surf plays YouTube videos out of the
[06:02:15] box. Nice. Um, so this is my solution for bookmarks. I'm going to, I'm going to really
[06:02:23] strongly pursue this particular approach because I want to integrate all of my data knowledge
[06:02:31] points, you know, knowledge nodes, keg nodes, whatever you want to call them into different
[06:02:36] node types so that they can be propagated without any specific uh dependency and that means doing
[06:02:44] everything as yaml or markdown period um and that way these things could be saved across the keg
[06:02:50] across keg the knowledge exchange grid so uh so that's what's that's what's coming up but that
[06:02:57] means every single bookmark would just be three things and i thought about making them all in a
[06:03:00] single line you know but it doesn't matter um so yeah but yeah I would love to uh District
[06:03:08] said surface slow yeah I don't know he might he would know he's the kind of guy who checks that
[06:03:14] stuff out more deeply than I would ever would um Vivaldi let's go to the Vivaldi site and see if
[06:03:22] we can find that video uh I'm not gonna I probably get demonetized for showing the video but we'll
[06:03:28] find out what is this is this a video this video is this a video this is a video what is this
[06:03:41] oh gosh
[06:03:49] can't pay attention to the keyboard shortcuts
[06:03:50] wikipedia
[06:03:58] this is pretty new let's take that video was made in 2018.
[06:04:14] So far I'm a huge fan of Vivaldi. I have noticed that Vivaldi doesn't support in CanIUse
[06:04:21] certain things. So let's see if we can find that out. CanIUse.com.
[06:04:26] So we would search for things like, well, CSS grade. I think everything supports that, right?
[06:04:33] And Vivaldi is often the odd browser out in this list.
[06:04:44] Did they even drop? Wait, where'd it go? Oh, it was Opera.
[06:04:47] Opera is the one I'm thinking of. Vivaldi is not even listed.
[06:04:50] So I guess Vivaldi qualifies as Chrome.
[06:04:53] Yeah, Vivaldi qualifies as Chrome, right?
[06:04:59] So, I mean, just let me make sure of that.
[06:05:05] But I imagine that's the answer to that question.
[06:05:12] Yep. Wait, what's going on here? Hello. Are you up? All right, guys, I'm going to take a huge
[06:05:21] break, go meet with my wife who just got up. And I mean, I'll leave you on. I guess I'll leave you
[06:05:32] guys on for a while. But let's I'm going to go ahead and conclude that Vivaldi is my new web
[06:05:36] browser. So where is the thing that says Vivaldi can make it your default? I'm going to try this
[06:05:44] new browser for a long time because I love it. It's really pretty. I just love it. It's Chromium
[06:05:50] based, which I love. It's got a proprietary element, but I guess I'm okay with that more
[06:06:03] i'm okay with chrome uh how do i make it the main page i'll have to go fix that
[06:06:14] uh give me a sec yeah uh yeah see if you guys can go get some sets in fact i might as well
[06:06:23] uh get rid of this particular uh stream and i'll just close the stream i'll restart it later if i
[06:06:29] get to anything to do later. Uh, but yeah, I'm just gonna, I'll just wrap the stream up there.
[06:06:34] It's a pretty long one already. Um, so this is really fun. It seems like this morning has been
[06:06:40] mostly about browsers and, uh, I'm actually really glad that we were able to, to experience
[06:06:47] some of the new ones out there. And, uh, thank you for bringing all these things to my attention.
[06:06:54] you guys have really helped me um do the thing uh you know we've been getting subs up i've been
[06:07:01] going up and which is good because more people can join our community uh that's the main reason
[06:07:06] and as you can tell today uh this channel yes i'm up here with my face on the screen but it's
[06:07:14] largely and i mean this it's largely about you because you are what's making this channel
[06:07:20] amazing because you are directly contributing. Sam changed my opinion about Vivaldi and looking
[06:07:26] at links to some things just because of a comment in YouTube. And I am dedicated to keeping the
[06:07:32] community growing. And even though I got a little hotheaded and banned Mosh for kind of picking on
[06:07:37] me a little bit, you know, we came back and we had a conversation and people stopped comparing me to
[06:07:44] Trump. It's always a fun time here. So on that note, we'll see you soon.
[06:08:14] Thank you.
[06:08:44] Thank you.
