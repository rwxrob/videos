# Pandoc Static Site Generator in 10 Lines of Bash Shell Script

Shows how to use Pandoc to turn Markdown README files into a static website, including standalone HTML output, a custom template and a CSS stylesheet. Builds a short shell script that uses Bash globstar to render every directory's README.md into its own index.html. Also demonstrates filtering text through Pandoc from within Vim and previewing pages with Browser Sync.

You really do not need a static site generator (like Hugo or Jekyll). Just use Pandoc and a few lines of Bash shell code instead. You will be glad you did.

Chapters:
0:00 Options for turning Markdown into websites
1:02 What Pandoc is and how it converts
2:37 Writing a first README.md page
5:17 Filtering Markdown through Pandoc in Vim
6:21 Standalone HTML output and live preview
8:50 Creating a custom HTML template
10:53 Turning the command into a build script
11:37 Adding CSS and an assets directory
14:35 Adding more pages in subdirectories
16:16 Looping over every README.md with globstar
20:21 Testing the build and final tips

`#pandoc #bash #staticsitegenerator #markdown #shellscripting #vim #html`

## Category

Science & Technology

## Transcription

[00:00:00] All right, so I've been asked again a question about how to do Pandoc for static site generation.
[00:00:05] People, when they discover Markdown, they generally, the next question they ask is,
[00:00:12] well, how do I, you know, how do I turn this Markdown into a web page?
[00:00:15] And there's lots of options there, right?
[00:00:17] So GitHub, by default, comes with Jekyll built in to GitHub Pages.
[00:00:22] You can read about that.
[00:00:22] Netlify, netlify.com.
[00:00:25] You guys know about netlify?
[00:00:26] Netlify.com.
[00:00:30] will host anything that is generated from anything on GitHub or GitLab, and you can create sites here
[00:00:37] as well. So there's lots of ways to host it, but how do you turn it into HTML? There's lots of ways
[00:00:44] to do that. My favorite way right now is Pandoc. My KN tool, my Knowledge Exchange Grid tool also
[00:00:52] does it using the same method that Hugo does, and that is my absolute favorite way. But for most
[00:00:58] people, the easiest way to make it to do it is to play around with something called Pandoc.
[00:01:02] So what is Pandoc? So you go to pandoc.org, I think it still is, and you can find Pandoc. A lot
[00:01:08] of people haven't heard of Pandoc because it's an academic thing. A lot of textbooks are made using
[00:01:14] it. There's been a lot of really great stuff written in it. Pandoc is the one-stop shopping
[00:01:19] for converting from any format into any other format, and it does that by parsing up the document
[00:01:27] into what's called an abstract syntax tree in AST, and then it takes that AST and then
[00:01:32] it re-renders it on the way out in whatever other format you have. So that process can change the
[00:01:39] resolution of the document depending on how good the AST is. In fact, the AST is good,
[00:01:45] but it does have some problems, and the reason I invented pegan.dev or extended peg with pegan.dev
[00:01:53] was because i wanted a better ast for that same process than what pandoc provided and that's just
[00:01:58] kind of a little segue into into pagan if you want to understand what it is and what you get
[00:02:03] out of it but that's not what you're here for you're here for pandoc so pandoc is here to cover
[00:02:10] the base of converting for you by default into markdown annotation mails no surprise
[00:02:15] that that's the default because that's what most people want out of pandoc you go here read the
[00:02:19] docs here, fantastic documentation, great group, great mailing list, great everything. JGM who does
[00:02:26] this is one of the people who helped define CommonMark and kind of spearheaded it, great
[00:02:33] human being over there at Berkeley, a professor, he's been busy doing that. So you can go get
[00:02:37] yourself a pandoc, go doc install pandoc, but let's try it. So let's make a temp directory,
[00:02:42] it's called temp uh temp uh my site or my whatever um oops temp trying to do this in
[00:02:51] under 21 25 minutes so just bear with me so just pretend you have a site here we're going to go
[00:02:57] into temp site i said oh by the way um this is what i'm about to do is exactly how i do everything
[00:03:04] on rwx.gg so there's a lot of broken links on rwx.gg right now because it kind of got left
[00:03:11] hanging after the last boost but this is all this code here including this stuff over here
[00:03:16] was all uh developed and written in markdown and rendered with pandoc so so that's the kind of site
[00:03:24] you can have just alpha pandoc uh you don't need anything fancier than that so first things first
[00:03:30] you need an html or a markdown now i recommend uh that you make your files readme.md because that is
[00:03:38] kind of the universal standard. It's kind of like the index.html of markdown pages. You have a title,
[00:03:43] my site title, some paragraph. If you want to learn markdown.html, go read this file.
[00:03:55] I wrote a lot of stuff about this, rwx.gg slash lang slash md. If you want something simpler,
[00:04:04] do the basic one first. You can learn it in 20 minutes or so, and you don't have to overly
[00:04:09] stress yourself about that. So then you write this down. It's really cool. And you can, let's say,
[00:04:16] here is, I don't know, italic text, right? I'm using the Pandoc. I'm using the Pandoc plugin
[00:04:26] from Vim. I really highly recommend it. However, I did have to modify it because the other one
[00:04:33] sucked it didn't have smart quotes and stuff so mine is the only one that has it currently
[00:04:37] and i believe i have it on github now if you're if you want to know how to do that part i'm trying
[00:04:44] to get this all all this information to you quickly uh handoff there it is there's a bunch
[00:04:50] of extra options for that so you need these two here uh so there they are um there's there's those
[00:04:57] two options sent to you in your in your chat uh if you want to um this this file is in the mrc
[00:05:05] which is in my dot files so here's the repo for my dot files you can go look through there if you
[00:05:11] prefer all right so now we're in the raidme.md we have italic there now this is really cool watch
[00:05:17] this and what i'm about to do is described in vi magic so you can go to hdbs or xdg slash vi magic
[00:05:26] and it'll describe to you what I'm about to do, but might as well do it because it's a really fun
[00:05:30] thing to do. So see this here? I can convert this line into HTML with VIMagic commands. So
[00:05:39] exclamation point, exclamation point, which says send the current line to here, to the shell. So
[00:05:46] I'm going to send it to the shell. I'm going to send it to Pandoc and it gets rendered as italic.
[00:05:50] If I send the whole file to there, I can send the whole entire file. There's lots of ways of doing
[00:05:56] this, but in fact, we can just do this one, right? You guys know that one probably. I can send that
[00:06:01] whole thing to Pandoc, and that will change the whole thing into HTML. Pretty cool. There we go.
[00:06:08] Let me do it again. Should we do it again? Do it over and over again. Pandoc, non-Pandoc.
[00:06:14] Pretty cool, huh? That's VI magic. Understand the filters. Understand shell integration,
[00:06:20] or you don't understand VI. But even if you don't want to do that like that, you can do it
[00:06:25] like this, pandoc readme.md, and it makes the file for you. So you can obviously imply what comes
[00:06:34] next. So now it's like, hmm, well that's not a real file. Let's make it a real file, dash s for
[00:06:40] standalone. Now it's a full-blown file, right? And how would I even look at that? Well, let's run
[00:06:46] Browser Sync Preview. So now we have, this is using the Browser Sync Preview tool, so we see
[00:06:52] exactly what we're getting here and there's nothing there at the moment so
[00:06:58] I'm gonna have to open another terminal here because my browser sync is running
[00:07:01] on that by the way here is preview that's the oops here's a preview command
[00:07:10] that you can use it uses browser sync which is a separate video at most
[00:07:15] phenomenal preview are in out there right now but the reason it gave me that
[00:07:19] errors because there is no index.html page. So we don't have one yet, right? Well, let's make one.
[00:07:26] So let me get rid of, let's see this. So we're going to do, let's do this. So pandoc-s readme,
[00:07:35] that gives me all this HTML, but it doesn't put it into a file. So let's put it into a file,
[00:07:39] show index.html, and now we have a file. Gives me this annoying warning, but if I reload over here,
[00:07:46] Hey, look, my site title.
[00:07:48] Not too bad for a default, right?
[00:07:50] So I can come over here and I can mess with it all I want to.
[00:07:54] If I want to get rid of that warning, I could put a title here.
[00:07:58] Another way to get rid of the warning would be to do this instead.
[00:08:01] I don't like this in particular, but this is what they're asking for.
[00:08:05] And then you still could have, you know, my site, the title.
[00:08:10] And you can do all that.
[00:08:12] So let me just re-render it again.
[00:08:15] And now you see you've got two titles.
[00:08:17] See, the default template uses the title from the thing.
[00:08:21] And you can mess with the templates.
[00:08:23] So you can say, maybe I want my own template, right?
[00:08:25] Well, you can do that.
[00:08:27] You can have it use your own template instead of this template.
[00:08:31] And I think I probably will leave that for another day.
[00:08:36] Did I render it?
[00:08:38] Yes, I did, didn't I?
[00:08:39] And read me my site title.
[00:08:44] I thought I, maybe I didn't.
[00:08:45] Let me try again.
[00:08:46] Oh, there we go.
[00:08:48] So now we have a site title.
[00:08:50] You can change up the template.
[00:08:52] If you want to change the template, you can put it in here.
[00:08:55] I'm going to copy one of the templates I have already.
[00:08:58] But, I mean, it's not hard to make your own template.
[00:09:03] So to do your own template, just call a template HTML.
[00:09:07] God, how many minutes I have?
[00:09:09] 15 minutes.
[00:09:10] Okay, so dog type HTML.
[00:09:13] You guys remember HTML right? HTML. We need a head. How about a title? Okay let's put a title here
[00:09:28] shall we? So we're going to do title. That's the template format. And title. Head. I mean you need
[00:09:39] other stuff in there, obviously, I just don't have time, body, and then we do the body, body,
[00:09:47] and now, this is like, I don't know, we could say, I mean, the body, actually, no, we can do the title
[00:09:58] here if you want, I mean, you can do it however you want, you can do title, my title, put that into
[00:10:04] a header one or something. Who knows? Okay, so now I have a template. So now I can do this,
[00:10:12] dash dash, dash dash template, template HTML, and I get my rendered version now has all the stuff
[00:10:23] and it's just been replaced. Pretty easy, huh? We did that in 15 minutes. So that's it. And the rest
[00:10:31] of it is just a matter of shell scripting. It really is. And you can have templates for the
[00:10:36] top. You can have templates for the bottom. You can even loop through elements from your template.
[00:10:40] You want to get crazy with your YML or YML. But that's it. And you can pull in together whatever
[00:10:47] you want. You can script it all. You can create one. You can make that into a script. You can
[00:10:53] actually write a build script. We have 15 minutes. Let's try it. So let's make a script for this.
[00:10:57] So let's make a build script, shmod plus x build, and then what?
[00:11:04] Then in our build script, we're going to put the same command.
[00:11:07] This is the great thing about shell scripting, is every single line of your shell script is a line of code.
[00:11:12] So you can just copy this line of code and put it into a file, and now you have a script.
[00:11:16] That's why I think shell scripting should be one of the first things you should learn to code,
[00:11:20] because you're already doing it.
[00:11:23] We'll call this bin.sh for good old POSIX shell to stay compliant on all operating systems that support it.
[00:11:32] And we have a template here and custom styling come in.
[00:11:37] Custom styling, inline styles, you'll be able to do CSS template.
[00:11:41] If you want to do inline styles, you just put them in your template.
[00:11:44] So if you want inline styles right here, you just do the same thing as usual, right?
[00:11:51] title so was it link was it rel stylesheet was it href I think it's href
[00:12:04] isn't it see /css or styles.css I think I got that right didn't I and
[00:12:15] styles.css, and you can put in assets, whatever you want, body, background, cyan, Icus, why
[00:12:27] not, let's see if that even loads, shall we, reload, well I haven't rendered it yet, let's
[00:12:37] use our new script to build it, so this is just going to build out the current one, so
[00:12:41] we just do not build but we can mess with it so now our background is style i mean it's ugly as
[00:12:46] sin so let's change that the point is your styles just have to be in a consistent place um uh gray
[00:12:55] i don't have time i only got 11 minutes so i gotta go fast so we have a gray one right i mean
[00:13:01] obviously you can do your other styles now this is how i suggest approaching pages so if you make
[00:13:06] another page say you can say another right so what i would suggest is maybe maybe taking the
[00:13:12] templates and the styles and putting them into assets instead uh so move that applies to your
[00:13:18] whole site uh and you can inline the styles in your readme.md it will take them if you wish
[00:13:24] uh but i uh just move them i i my site is consistent as one style shoot it's a simple site
[00:13:33] um but otherwise you could do that and so then what now i have to change my build script to um
[00:13:40] build script needs to be run from the top level and we'll make the template uh assets slash
[00:13:48] template uh output is index.html the input is readme.md dot right now but what we could do is
[00:13:57] say, you know, is it going to build just this one, right? So this is always going to build
[00:14:05] this particular page at this location. So I'm going to do build, and that should still build
[00:14:11] it, right? Wait, I have to fix my CSS, right? Of course, because the templates are not picking
[00:14:17] up in the right order, so this guy, and I'll load it from assets style, and we'll reload
[00:14:24] that should work now right oh boy build dot slash build there we go all right so that's all working
[00:14:35] again now what if we want to add another page right so we add another page you just make a dir
[00:14:42] uh i don't know about right inside of the about page you make readme imd file and you call it
[00:14:51] title about. Here is the about me page. Okay, so how do I build that guy? Well, it's actually not
[00:15:04] too hard. So what we're going to do here now is add a loop. So the only thing we would have to do
[00:15:11] to do that is we'd add it here and we'd say I want to add the wait what would it be it would be
[00:15:22] about right so about slash remit md and then it would be the rest is the same and we want that
[00:15:29] output to be in about slash index.html let's add another one so let's say we have another one called
[00:15:36] uh contact and we change that one up real fast contact uh i'm just trying to illustrate
[00:15:45] all right so now we have two so what do we add to that and so now we add contact you can see
[00:15:54] where the pattern is coming from right there's kind of a pattern emerging that we can then you
[00:16:00] know, code. So there, I mean, that kind of redundancy is kind of lame, so we need to fix
[00:16:05] that. So how can we do that? Well, let's leave that one there for now. Who cares? But this other
[00:16:11] one is pretty easy, right? So we really want to get a list of all of the top-level directories,
[00:16:16] right? And to do that, there's a number of ways we can do that. Probably the easiest, though,
[00:16:23] is to do this. I can say find, we say, well, there's a couple of ways. If you do, if you do
[00:16:31] this with bash, you can do glob star expansion. And if you know how to fail script that,
[00:16:35] I won't talk about it. But one way that will still work with POSIX is find. And so with find,
[00:16:41] you could do find dot name equals readme dot md. And so let's do this test our little script here
[00:16:50] first of all. Remember I told you everything is just a command? Well, let's try our command
[00:16:55] from the command line. So find.name readme.md. So anytime we have a readme.md, I want to build it,
[00:17:03] right? So if I have a readme.md, then I want to execute, well, let's see, I want to execute,
[00:17:09] um, we need, what's the base name? So, execute Pandoc, let's try that. So, on the thing,
[00:17:19] on the thing, and so we're executing on all the things, we have about, and we have contact,
[00:17:25] but where do we want the output to go, right? So, uh, we want the output to go into the same
[00:17:32] location so let's see we could do I mean this is some pretty hairy shadow
[00:17:41] scripting I don't know if you want to do this or not do you want to do it we
[00:17:46] only have six minutes you want to do it with bash it's actually a lot easier with
[00:17:50] bash should we cheat and use bash if you use bash you can just turn on
[00:17:55] Globstar and so with bash you can just do this I'm pretty sure it's Globstar so
[00:18:06] let's try this so let's try this okay so for in bang bang slash readme.md
[00:18:18] do echo i for now. Do md links translate? Yes, they do. Just remember
[00:18:29] to use root anchors to slash, and that'll be the root of your site. So let's try
[00:18:35] this first, top build. So that gets us all the stuff that we need, right? Now what
[00:18:41] can do is we can say uh we can say dir equals uh base name uh i or actually uh md base name md
[00:18:52] and then echo md make sure i get this uh and let's echo the dirs to be sure right it's okay
[00:19:01] and and now we have actually no that's not the base name we want we want your name wrong thing
[00:19:08] we don't want dur name sorry wrong thing and there we go so we have our directories now
[00:19:13] so so then we can do this we can say uh echo i'm going to test my command first pandoc
[00:19:21] uh let's actually go steal our command line and replace it up here i've got five minutes
[00:19:25] can i do it um so we're going to do this we're going to echo this command before i do because
[00:19:30] I don't want to break everything, echo pandog s, and then this could be md, we should probably
[00:19:39] do it properly, so it's safe, and then we're going to put that into, you can probably guess,
[00:19:46] dir, I'm going to make that into that thing, and dir slash index.html, and the templates are always
[00:19:55] going to be an asset slash template, because we're only executing this directory from right here,
[00:20:00] In fact, you could even do a check and make sure that it has to be in the same directory if you really wanted to.
[00:20:05] Let's check that Pandoc statement and make sure it's right.
[00:20:08] So there's the Pandoc statement that's going to run, and it looks correct.
[00:20:12] It looks like it's what I want, right?
[00:20:13] So now all I have to do is take out the echo and get rid of these lines, and now I have my shell script.
[00:20:21] And now I can run build, and I will get every...
[00:20:25] Well, let's turn that off.
[00:20:26] That's dash queue, I think.
[00:20:28] Dash queue, I think we'll shut it up.
[00:20:30] uh nope man and pandoc i can't remember how to get it to silence its output
[00:20:38] actually you know we can do there's i it might be dash i want to say it's is it dash
[00:20:45] i don't know i don't know so i'm just going to shut it up the other way i'm going to send its
[00:20:51] output to uh its its error output to dev null because that's super annoying and build it and
[00:21:00] now we have our stuff. And now if I go back over here, I can go to slash about, and I have about,
[00:21:08] and I also have the other one, which was what contact. So there's contact. It still has a
[00:21:16] stupid my title thing in there, but now I can change things however I want. Also, I can make
[00:21:21] new things. You can even make a little script that checks for any changes. So let's make another one.
[00:21:27] let's make a directory glossary or move glossary to terms, that's better.
[00:21:37] Terms, readme.md, terms, glossary of terms, and then we say, and you can put a menu in here,
[00:21:51] All right, so back home, all right, so home is slash, and okay, so it has a list to go
[00:22:00] link back home.
[00:22:00] Now, all I have to do is build, and it will build it automatically, because why?
[00:22:05] Actually, if you want some more verbosity in here, you can make it make you feel better.
[00:22:09] You can say this, you can say building, I don't know, you can put some color in there
[00:22:20] even echo building uh md all right so boom and it tells you what it's been building you can detect
[00:22:31] whether it's been changed or not it can do all kinds of fancy things but one point i'm trying
[00:22:35] to make is it's not complicated people it's just it's you know it's just a basic thing and when you
[00:22:40] click on home it takes you back home you can put your menus in there and everything and there you
[00:22:45] go. There's your full working site. If you need to re-watch the video in slow
[00:22:51] mode to catch up and see what you have to do, let me know. And if you don't have
[00:22:56] any other questions, that's all you have to do. Make sure you run the build
[00:22:59] script from within the same directory and you'll get what you want. You
[00:23:03] might also want to read about Pandoc templates a little bit more. There's
[00:23:09] ways to do templates at the beginning or at the bottom and they
[00:23:13] have its own templates language.
[00:23:16] And that'll get you started.
[00:23:17] Make sure you use the latest Pandoc.
[00:23:18] And I strongly suggest using this syntax for Pandoc templates.
[00:23:21] There's just another one like this.
[00:23:24] It's a little bit problematic.
[00:23:25] This is more akin to what you would see in other template
[00:23:28] programming languages.
[00:23:31] So hopefully, that gets you along the way with Pandoc,
[00:23:35] and you can have some fun with that.
[00:23:37] I'm going to go walk the dog, so see you later.
