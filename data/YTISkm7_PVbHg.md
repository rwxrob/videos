# 💀 Hack (and Learn) with Inspect Element: View Source, Local Edits, Masked Passwords

Shows how to use view source and Inspect Element to see how web pages are built and to make temporary local edits, including how those edits can be used to fake screenshots. Demonstrates why masked password fields don't protect saved or typed passwords on an unattended computer, and tells of school testing software that left quiz answers in hidden HTML fields.

Chapters:
0:00 Viewing page source and Inspect Element
2:36 Editing page text locally in the browser
4:59 Faked grades and doctored screenshots
7:35 Revealing masked passwords in form fields
12:55 Learning HTML structure by inspecting pages
13:53 Quiz answers exposed in hidden HTML fields

`#inspectelement #webdevelopment #html #websecurity #devtools #cybersecurity #coding #webdev #learning`

## Category

Education

## Transcription

[00:00:00] How do you look up the source of a web page?
[00:00:04] And there's a lot of fun things you can do with this.
[00:00:06] In fact, there's a scene in Mr. Robot where Elliot reminisces about when he used to be able to go back
[00:00:12] and look at the source code of a web page and you can just copy it out and save it and steal it and make it your own.
[00:00:20] And let's talk about how to do that right now.
[00:00:23] So, and it doesn't have to be anything really very fancy.
[00:00:29] you could go so here's this web sockets you could go to even the skill stack page skill stack.io
[00:00:34] we'll go out there and um so here we are we're on skill stack.io and all you need to do is right
[00:00:42] click you may know this already and you can do view page source if you want to see the actual
[00:00:46] source code which you can copy and paste into something of your own um or you can just right
[00:00:54] click and do uh inspect now i imagine most of you out there the curious among you have already
[00:01:00] figured out how to do this this is not particularly hackery i am kind of dressed like hacker or
[00:01:06] quintessential hacker today but um it's it's not particularly hackery but there is a there are a
[00:01:12] couple situations where this can be very valuable um and i do want to show you some of the fun so
[00:01:18] the obvious first reason to do inspect element is to just kind of understand how a web page is
[00:01:23] composed. And let me show you how that will work out when we're doing live development. So here I
[00:01:29] am in VS Code. I have a web page that is really not a web page. I just put, you know, something in
[00:01:35] here just to make a point. Whoops, here we go. Did I switch back? Did I switch back? Yeah, you guys
[00:01:42] back? Okay. So anyway, here you go. You're looking at the web page here, and I don't know if you can
[00:01:49] see, but you can kind of highlight over everything, and it'll show you the exact thing. There's a lot
[00:01:53] of stuff there um but the the other method here is is to actually work on a web page um and then
[00:02:01] down here we've already talked about this in a different video this is a live server video you
[00:02:05] can click on this and that will load it up into its own web server being served on the website
[00:02:10] 127.0.0.1 which means your computer um and that port 5500 and there you see there it is right and
[00:02:19] And if you right-click on this, you'll see it's quite a bit simpler, right?
[00:02:23] Now, in my case, I made sure to put it on dark.
[00:02:26] I have Dark Reader extension on so that I didn't blind you like I did in the other video.
[00:02:30] But as you can see, Dark Reader added a bunch of classes here to change the colors and everything.
[00:02:36] But the most important pieces right there in the body is something.
[00:02:39] I can actually change this.
[00:02:41] I can change it to, I can double-click on it and change it to something else.
[00:02:49] And you can have all kinds of fun with this, actually.
[00:02:51] For example, you could go to the government White House.
[00:02:59] I have to be careful here.
[00:03:02] Because there used to be a porn site at WhiteHouse.gov.
[00:03:07] It was something similar to that.
[00:03:09] So, I mean, this is dating this video, but that's okay.
[00:03:14] I used to always make fun of this.
[00:03:16] But you can actually have a lot of fun with this.
[00:03:18] You can inspect this element and say, you know, I look and people I don't I don't I'm not this isn't a political video.
[00:03:26] I'm just going to have no matter who the president is here, I would have fun with it.
[00:03:29] Right. So I can go over here and I can double click on this and it says remarks by President Biden.
[00:03:35] Right. And I could say I could say something like president.
[00:03:39] Let's actually change it. Wait, why isn't it changing?
[00:03:43] Why? Why, you know, work.
[00:03:46] All right, let's close this one, move this one over.
[00:03:48] I mean, the point is, I want you to experiment with stuff.
[00:03:52] So I'm trying to have fun with it.
[00:03:54] I'm trying to get to that one store on global variable.
[00:03:58] It's not letting me change the value for some reason in this case.
[00:04:01] It should just let me double click it.
[00:04:04] All right, so now I heard we can go like this.
[00:04:07] So you can say, uh, I could say, um, Biden, uh, let's see.
[00:04:15] Biden says, hello, I'm trying to be nice here.
[00:04:23] And you click on something else and you see how it, uh, oh, wow.
[00:04:30] Okay.
[00:04:30] So there was like, there was something else going on here.
[00:04:32] Let's actually just delete this one altogether.
[00:04:34] How about that?
[00:04:35] So, so then you just click off of it.
[00:04:37] So it says Biden says hello.
[00:04:39] And then you could actually change the picture here and all kinds of stuff like that.
[00:04:45] But one of the really cool things I want to show you, this is one of the most junior hacks
[00:04:50] that you could ever do.
[00:04:52] And, and I'm going to, I'm going to show you how to do that right now.
[00:04:56] So in order to do this, I have to be really careful.
[00:04:59] If you do this, I mean, notice by the way, if you close this up, if you close up,
[00:05:05] inspect element notice that nobody nobody sees on the web page that it's been changed i have a story
[00:05:13] about that i have a very i have a very bad story about this i almost don't want to tell you i'm
[00:05:19] going to tell you anyway um i taught this to somebody and they told me how they use this
[00:05:27] technique to pull up the grades from i think i may have talked about this in another video but
[00:05:35] they they use this to pull up the grades uh from the school website the internal school website
[00:05:42] and to show their their their mom in this case um their grades and before their mom came into the
[00:05:50] room to see the grades they inspected element and they changed all their grades and then they
[00:05:57] closed inspect element so that their mom saw a web page and didn't know that the grades had
[00:06:04] been changed and it never occurred to them that their trusting young child would not would change
[00:06:08] those grades um and this this person confessed this to me and i was like you make sure you go
[00:06:15] tell her what your actual grades are i felt really bad because i was like because if that ever came
[00:06:20] out that i taught them how to do that and that they were you know taking advantage of people who
[00:06:26] didn't know better um this is really scary because you can actually take an existing so like by the
[00:06:33] by the way, this is a way to troll people, right? Because you can go to any news agency site or any
[00:06:42] site whatsoever, and you can click on the stuff that you want, and you can change it to say
[00:06:47] whatever you want. And then you can take a screenshot, and you can put the screenshot in
[00:06:52] Twitter or something, and you can say, see, look at this. And 90% of the people seeing that are
[00:06:58] never going to know that you manipulated the site, but the site will otherwise look like
[00:07:04] it's exactly the same.
[00:07:05] So yeah, it's a way to troll and to do memeing and all that other stuff.
[00:07:10] And, um, oh gosh, scrubbed.
[00:07:13] That's too bad.
[00:07:14] We're not talking about that.
[00:07:15] Please stay on topic in my stream while I'm making videos.
[00:07:17] Um, so anyway, if you want to do that, that's how you do that.
[00:07:22] Um, if you do want to mock up the website, if you want to mock up changes, somebody's
[00:07:28] website. That is one way to do that as well. Um, but there is actually one last very, very,
[00:07:35] very nefarious, very dangerous thing you can do with this. And the reason I'm putting this in this
[00:07:41] video right now is because there's so many people who don't know that this can be done. Okay. This
[00:07:47] is so important. So let me show you what I mean. Um, you can actually go to any website that has
[00:07:57] a password that's been obfuscated and you can't hack the password so let's actually make one i'm
[00:08:04] not going to do this to any site at all um and this works for anything in any web browser um
[00:08:11] avoid this by pressing f5 yeah but most most most people will not know to do that okay so so let's
[00:08:19] make a form and we're gonna we're gonna give it uh you guys that we haven't we're gonna talk about
[00:08:23] this later but i'm just going to do it really quickly today um in fact we don't even need to
[00:08:27] be a part of the form we can just put input type equals password right um equals password and and
[00:08:38] uh name equals um uh something i mean this is just the only reason i'm doing this is just to show you
[00:08:46] uh form input data it's like you can put uh enter your password here right and um let's go ahead and
[00:08:56] preview that so we'll go back to our preview page where is it where is it i might have to click it
[00:09:02] again i don't remember where it is um oh i i can i can go to it i i lost it but i can go again
[00:09:11] so it's 127 192 sorry 19 uh no no no no no where is it local host is it 50 50 i can't remember
[00:09:26] i can't remember okay so it's down here click on this port 5500 closer okay let's reopen it i guess
[00:09:35] because i'm lame i can't remember all right there it is 5500 what do you say okay so here's our
[00:09:41] password right so I could say my super secret password okay so this is what I'm trying to tell
[00:09:49] you okay so you ever you ever come back to a site have you ever have you ever opened up the web
[00:09:55] browser that somebody else was using maybe it was a maybe it was in a library maybe it was a
[00:10:01] multi-user system right and so somebody for some stupid reason clicked on save they clicked on save
[00:10:07] to save the form data right or there's a million reasons but the form data has been stored in the
[00:10:16] web browser locally or maybe maybe you have somebody over your shoulder right maybe somebody
[00:10:22] doesn't think they need to um secure their their desktop pc because oh you can't see it it's a
[00:10:30] bunch of periods it's a bunch of dots right so here's here's one scenario so you're working with
[00:10:35] somebody they enter their password in really quickly they don't have any any
[00:10:38] security on their computer at all and they go get coffee or something you just
[00:10:43] get on the computer and you do this you right click on this inspect elements and
[00:10:48] you change the type from password to text and you click off of it and you can
[00:10:54] see their password don't forget to change it back if you do that by the way
[00:10:58] so you double click it on here and then you tape it tape it back to password and
[00:11:03] and boom, you got their password.
[00:11:05] You sit back down.
[00:11:06] They don't even know that you looked at the password that they entered.
[00:11:08] That is extremely easy.
[00:11:12] It's one of the easiest hacks you can do to anybody,
[00:11:14] and if you social engineer them
[00:11:17] and make them have a reason to get out of the room,
[00:11:19] it's very, very easy to do that.
[00:11:22] So many people think that those dots save them,
[00:11:29] And I'm trying to tell you whether this be for your local, like, if you go, I don't even
[00:11:36] want to show you this one.
[00:11:37] I really don't want to show you this one.
[00:11:40] I'm not going to show you this one.
[00:11:43] But if you know how to access, if you're on an internal Wi-Fi network and you know how
[00:11:48] to access the router dashboard, if you know what the IP address is, and I'm not going
[00:11:53] to tell you that, you should know it.
[00:11:55] If you know how to access that thing, you can go on to that.
[00:11:58] And because it will give you a web prompt, you might be able to right-click on it while they're out of the room and look up the admin password for their router.
[00:12:07] And if you have the serial number for their router, which you can easily just write down while they're out of the room, you've got access to their entire network, their entire home network.
[00:12:21] You saw people entering password, dangerous acts like that,
[00:12:24] entering passwords and logging into the OS they were running.
[00:12:26] And yeah.
[00:12:26] So, I mean, this goes without saying, right?
[00:12:30] So, not to mention the fact that so many people use the same password for everything.
[00:12:34] So, if you find out what somebody's password is and you use it
[00:12:39] and you're able to get it really quickly this way, you could use it anywhere.
[00:12:41] So, now you know.
[00:12:43] Now you know just how dangerous this is.
[00:12:46] Please, please, please don't be owned by anybody.
[00:12:48] And if you're going to own somebody, own responsibly, all right, that's all.
[00:12:55] So there are lots of other reasons to use Inspect Element.
[00:12:58] The most important of them, of course, is to be able to see how something is done.
[00:13:04] So, for example, let's end on a less nefarious note here.
[00:13:09] The main reason that we do Inspect Element is to look up these elements.
[00:13:15] So see how there's an HTML element, and then there's a head element, and then there's a body element, right?
[00:13:20] So by looking at that, we're going to use that in a bit.
[00:13:23] You can see that even though a document that does not define those things, which is 100% valid HTML5, those things will be added by the web browser, and that is also part of the specification.
[00:13:35] So if you don't know how a web page is being done, you can always inspect element, and you can get to understand how this stuff is working.
[00:13:43] it's very valuable you can actually do amazing things with javascript which we will not cover
[00:13:47] right now but that is the best way for you to to learn about stuff and i want to end with one last
[00:13:53] story okay so this story happened this is a true story um the uh school district that shall not be
[00:14:02] named decided that they were going to buy software uh they're they bought software that included
[00:14:12] quizzes and online tests that contained the answers as hidden fields uh inside of the html
[00:14:23] so let me show you what i mean by that they had input with type equals hidden
[00:14:29] and they would have name equals answer value equals something secret right and this is a true story
[00:14:45] some school district that shall not be named and shall forever be shamed
[00:14:52] decided that they would buy software from a company that chose to hide the answers to the
[00:15:01] test in plain text as hidden fields and as you can see if you're just taking the test here you
[00:15:10] know there'd be a question to the test and the answer would be there right they didn't even
[00:15:13] obfuscate it they didn't obfuscation means they would have changed it to be something else like
[00:15:18] you know in base 64 or even rot 13 they didn't do any of that they they just made it that sensors
[00:15:25] and because of this tremendous snafu any kid who wanted to see the answers to that question
[00:15:32] could right click on it inspect element and they could see the answer to the to that question right
[00:15:38] there and the smart kids did do that and it goes without saying that this completely idiotic school
[00:15:45] district banned inspect element from every single browser in the entire school district
[00:15:52] rather than own up to this mistake million dollar mistake or whatever how much money they spent for
[00:15:57] this they actually said you cannot inspect element on any computer that any of our students use
[00:16:04] and i love telling that story because the number this video has two things two messages the main
[00:16:12] message is if you want to learn how to do web development learn inspect element because it's
[00:16:15] one of the best ways to learn web development including if you're working for a school district
[00:16:21] that doesn't know about inspect element and number two don't you know do stupid things in your
[00:16:29] inspect l and in the in your software and your professional software because you should expect
[00:16:35] everything to be inspect element that that entire school district had to eat crow and try to stop
[00:16:40] people from inspecting element and and they shut down the number one method for learning html which
[00:16:46] is just look at the source which is really sad so hopefully that gives you some fun things to play
[00:16:52] with be good out there though
