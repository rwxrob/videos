# Electron, Lessons Not Learned from Bloated Java and Eclipse Applications

From 2020. I may have changed my mind on some of this.

Explains what Electron is, why developers like it, and why its memory use draws criticism when many apps each bundle their own copy of Chromium. Compares this with Java and Eclipse, including IBM applications such as Sametime that shipped on the Eclipse framework, and discusses the problem of distributing software that depends on a bundled interpreter or runtime.

The massive failure that is Java and Eclipse doesn't seem to have taught us much about how bad it is to bundle up a bunch of bloated unnecessary frameworks just for smaller scale applications.   -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Why Electron gets criticized for bloat
1:13 Popular Electron apps and how it works
3:12 Material design and why developers like Electron
4:51 Memory cost of many Chromium instances
7:44 Eclipse and its role in Java development
12:39 IBM Sametime and Eclipse's modular design
15:26 How Java's run-anywhere promise failed
18:26 Bundled runtimes versus Go cross-compilation
20:43 Python, Node, and distributing interpreted languages
23:10 Shipping applications as full Eclipse instances
25:52 Electron repeats the pattern for developer velocity

`#electron #java #eclipse #webdevelopment #softwarebloat #javascript #chromium #golang`

## Category

Science & Technology

## Transcription

[00:00:00] it's a fun song I love this song I just heard this song okay well this is a good
[00:00:12] song to start off on a conversation about electron because he mentions
[00:00:17] gravity and mass and and frankly that's the first thing that comes to mind when
[00:00:23] most technologists who know think about electron this is the reason electron
[00:00:28] apps are starting to get black eyes a lot by people so it's just bloated okay and so let's
[00:00:36] talk about what electron is why people hate it why people love it um and whether you should use
[00:00:43] it or not and we'll try to be as impartial as possible but i'll tell you right out right off
[00:00:51] bat that i am not very pro electron i feel like more people should try to do more uh and move it's
[00:00:59] a great prototyping tool but so many people create so many companies and people create applications
[00:01:04] with electron uh that should go the extra mile and do more so uh let's talk about what it is and
[00:01:13] and you know what you i almost guarantee you that you've used electron before uh if you've used let
[00:01:18] me think if i can think of them all if you've used spotify if you've used discord if you've used
[00:01:26] mulvad vpn uh if you've used i suppose pretzel i think pretzels i'm not sure i just talked about
[00:01:34] it in another video um all of these applications are using this technology and i use electron a
[00:01:42] a lot of times to show that the most important technology to learn today is web tech. Everything
[00:01:48] is web now. Etcher. Yep. Etcher is another one. Thanks. So applications from big OVS code. There's
[00:01:57] the other big one. That's a really big one. All of these major applications use this technology.
[00:02:03] Why? Because it's web tech. At the end of the day, Electron is just web pages. It's in fact,
[00:02:11] it's a web server if you know what that is that's what you go that's what serves up your web pages
[00:02:15] when your web browser you go visit something it's a web server portable web server uh combined with
[00:02:22] a portable web browser chromium the same web server i mean browser that's put into edge now
[00:02:29] it's in everything except firefox the firefox is the only major browser that's not now chromium
[00:02:35] chromium has become the core of everything else it's also the reason that i believe chrome is the
[00:02:41] most important web browser for web development because the dev tools in chrome are far superior
[00:02:47] to everything else even though for my daily browsing i use brave and of course on the
[00:02:52] stream i use firefox because it's the only thing that will work with obs on linux currently as far
[00:02:58] as i know okay so electron is javascript it's a java server it's a server and it's a browser built
[00:03:06] in and so what you get from that is you get these these applications that um look very webified
[00:03:12] and that's awesome in fact a lot of them usually will use um a design model called material design
[00:03:19] which we may have another video on someday that comes from google that's their attempt to unify
[00:03:24] if you haven't noticed everything lately is got sort of the same colors and animation and they
[00:03:28] all have the rounded corners on the edges um and this you know even electron is is doing it right
[00:03:34] here so it's a search bar that whole thing so material design is a separate thing we'll talk
[00:03:39] about but because of material design uh which came it we are now able to sort of like forget
[00:03:46] about what it is that's creating our applications and focus more on uh this you know implementation
[00:03:53] universally of material design and why does that matter because now all of our apps in electron
[00:03:58] sort of look the same they could look random like way different um let me try again all right so
[00:04:05] so electron electron is a server and a web browser combined uh and therefore that's why people hate
[00:04:11] it uh and love it they the people who love it are the developers because all they have to do is
[00:04:17] web stuff that they normally would have already done and then they run it it's extremely easy
[00:04:21] and then you can convert your application into an app and the app did i say that an application
[00:04:28] into an app they can convert their basically their website into an app and they can use
[00:04:32] react or view or whatever and they get the full functionality of a full app and that i mean a true
[00:04:38] app the kind of app you could put in an app store not um a progressive web app which requires a web
[00:04:43] browser. Question. Basically, Vim should be rewritten in Electron. Hell no. Hell to the no.
[00:04:51] So, and the people that hate it, they hate it because of how fat it is. You can imagine having
[00:05:03] one, just one version of Chrome open. I have two browsers open. If you look at my, you know,
[00:05:09] i only have uh i don't i mean i've got let me look at my ram here i was like blogging okay so
[00:05:16] here we go um let's look at let's just see how much how much ram i have right now so 83 percent
[00:05:22] memory utilization i have uh i have you know eight gig of memory and i'm using 73 percent of
[00:05:30] for two browsers and obs and hex chat which is tiny um that's you know that's a lot in fact if
[00:05:40] if i trace the utilization of of that which i don't have in this version of top you would see
[00:05:46] that almost everything is going to the browsers and so why would you make an application you know
[00:05:55] tiny little thing like i don't know a vpn connection or etcher uh that uses all of electron
[00:06:01] right um that can get really annoying because now you're giving up all your memory for these tiny
[00:06:07] little applications and that's bloat and you know discerning um systems designers and developers
[00:06:14] really hate that not to mention the end users it's like why why do i not have any memory left
[00:06:20] for my you know little applications it's but i mean i've named some pretty common ones there
[00:06:24] let's name them again so so the big one vs code right um vs code discord spotify there's three
[00:06:31] apps that most people are going to be running all the time then if you add your your web browser
[00:06:37] that you know you're going to regularly use or in my case i have two web browsers right i have the
[00:06:42] brave brave for my personal browsing and another browser for um for that works with obs so that's
[00:06:48] five instances of chromium running on a computer and that will tank systems with even 16 or you
[00:06:56] know around 16 gigabytes of ram and that's why people hate it because the the it's so easy to
[00:07:03] make applications that are really beautiful using electron that are that are relatively snappy if
[00:07:08] you use canvas which is a technology for uh that uses the gpu so you see people you see people using
[00:07:15] them a lot and what the the end result of that is is that you end up um with everything becoming
[00:07:23] electron and so if you if you apply the mantra what if everybody did it which i believe you
[00:07:28] should apply in every aspect of your life um you have a problem because if vi as zeros was joking
[00:07:35] is now electron you know that's seven versions of chromium um there was a time however before
[00:07:41] when it was actually worse than this and i'm not talking about electron it was in the java days
[00:07:45] there was a time when i when a technology called eclipse so once upon a time story time with mr
[00:07:50] rob once upon a time there's a technology that's now largely dead called eclipse um and what it did
[00:07:58] and they've not got a foundation that's how you know they're about to die
[00:08:01] because when they get so big they have their own you know governance and everything so eclipse was
[00:08:09] uh okay so they're still centered on their ide thank god um so why does eclipse matter so the
[00:08:15] eclipse foundation uh here's the story that i'll i'll start again so that i can clip the proper or
[00:08:21] i can trim it okay so here's eclipse.org what are they what do they do a sound full foundation
[00:08:27] their ide oh here's a big link here to download now download now um they looks like they're still
[00:08:34] going strong um the eclipse ide however is a bloated monster uh that no one should use and
[00:08:42] i'm gonna get yells at for saying that but it's true um yeah polishing the yeah um so it says
[00:08:52] it's the leading open platform for professional developers when someone has to write that in
[00:08:57] their tagline you know there's a problem it's like it's like the russian newspaper that's called
[00:09:03] Pravda, the truth, or Fox News, fair and balanced. I don't think I've ever encountered a more
[00:09:10] unbalanced news source. So when someone puts innovation center or something like that in a
[00:09:17] thing, you almost always are going to be skeptical because it should be obvious just from the
[00:09:21] reputation. So an IDE, what's an IDE? IDE is a way to write code, an individual development
[00:09:28] environment and and they are now largely shunned think and then we'll do a thing on how the bloated
[00:09:34] idees of the past have largely died and we're now on to the thin light and fast idees of which vs
[00:09:41] code is probably the premier example of that although sublime started it um there's a there's
[00:09:47] a comment i remember all the youtube tutorials on how to make minecraft mods telling you to
[00:09:52] download and set up clips well you have to right um and let's talk about that that's a great point
[00:09:58] um eclipse is the primary i imagine it still is um although intellij has got to be right up there
[00:10:04] um eclipse is still the primary tool for doing java development in most of the world and since
[00:10:11] java is the number two most employed uh language in the world um and has massive you know deployments
[00:10:18] like i call it modern cobalt um it's everywhere so and it was ibm when i was there we had to use
[00:10:25] eclipse i hated it i found all kinds of ways to work around it so that i could edit files with vi
[00:10:29] or whatever and then just save them in the file structure and then i would bypass eclipse entirely
[00:10:33] until i had to use it for something such as like committing the code or something uh but why does
[00:10:39] this have anything to do with electron um i mean if you saw the size of let's download and see how
[00:10:44] big it is just the just the compressed file should we do that uh allow cookies where's my downloads
[00:10:51] downloads um i don't think you can see that is it still downloading oh my god it's like
[00:10:58] still down no no no no it's not download the eclipse installer oh yeah yeah this isn't fair
[00:11:05] because all you're gonna actually get the you know when i download it all i get is this nice
[00:11:10] light little installer and then you have to sit there and wait forever for the big monster to come
[00:11:15] down um i mean this is a perfect example of bloated development um and you see it happen
[00:11:21] in big organizations particularly another really big bloated one is um visual studio and um maybe
[00:11:29] check the repository uh i don't know i'm like should we do that let's see more uh blogs report
[00:11:39] a bug download get started how to contact us id and tools we found it kind of an accident and i
[00:11:45] can't find it again how to contribute yeah i will definitely do that someday um let's see packages
[00:11:55] those of you prefer not to use the installer ooh package download let's do that there you go so
[00:12:00] let's download the one for linux 64 bit oh it's 353 megabytes which i mean you know these days
[00:12:08] is not much people have space oh this is the eclipse jee this is this is another really annoying
[00:12:14] thing about eclipse i'm just gonna rant a little bit they have like all these different versions
[00:12:20] that are that are like different takes on the the core thing uh by the way this is a core tool at
[00:12:27] ibm everybody has to use it it really sucks um and let's get back to what okay so what is eclipse
[00:12:35] and why do we care and how does it relate to electron and what can we learn from eclipse
[00:12:39] so to do that i have to do some story time and i love telling stories it's like my favorite way to
[00:12:45] teach uh or to whatever share and so here's the story okay so once upon a time i worked at ibm
[00:12:52] and uh i was told okay you need to use same time and if you don't know what same time i don't even
[00:12:58] even want to look for it i'm not even gonna try i i'll try it's just like ptsd ibm same time so
[00:13:06] we'll just go here ibm same time so same time is this is this uh client server application it's
[00:13:14] basically chat oh man we lost i started story time and lost andrew oh well um so what is same
[00:13:22] time. Same time is Eclipse bundled into an application. So to understand this, I have to
[00:13:35] tell you the whole story. The electron. Yeah, it probably was. So let me, let me say, let me start
[00:13:44] the story again. So Eclipse started out as a simple IDE that was built on Java and everybody
[00:13:51] could you do their java development on it and they were all happy and uh it was actually better than
[00:13:56] everything else out there it was definitely better than visual studio and and it was uh snappier and
[00:14:01] it was made in the cool technology of the day it was made in java it was very modular which because
[00:14:06] java is very modular so you can extend it pretty easily and therein is the problem um because it
[00:14:12] was so easy to modify and it was more of an all things to all people it was like this you know
[00:14:17] this abstract framework that happened to be an ide but could be made to do anything you wanted to
[00:14:22] really very modularly that ended up being taken by people and say you know what we could instead
[00:14:29] of just making this an editor if we added this extra module here we could actually talk to a chat
[00:14:35] server and then we could have our own brand basically of eclipse which is what i'm showing
[00:14:43] you right now every single brand there's like tons more probably so so there was so it was so modular
[00:14:49] and so abstract that it could get that it could get modified and customized for anything and
[00:14:55] everybody really loved that because they were making their own versions of it uh and then of
[00:14:59] course you know some smart person came along and said well what if we just what if we instead of
[00:15:04] making our own ide what if we kind of ripped the ide part out and replaced it with a chat client so
[00:15:10] that it could talk to you same time we could still use all the same framework and everything
[00:15:13] and so what we ended up with is a full version of eclipse which includes a full version of java and
[00:15:21] if you're not familiar with how bloated java is you just need to look at the the jvm or the jre even
[00:15:26] and and not only did they so and then of course it combined the worst of java so java was this
[00:15:34] thing that was going to be this engine that you would be on all computers and then you would write
[00:15:39] compile this code and it would run on all computers it would be right once run everywhere
[00:15:42] and that never ever happened and it actually became the worst possible thing because because
[00:15:49] that never took root and python has this same problem now it's kind of fun to watch
[00:15:53] it never took root what that meant was that everyone had a different version of java for
[00:15:58] their application which destroyed the dream and the hope that everyone would have java on their
[00:16:04] devices and it would be the same version you could just distribute this lightweight little
[00:16:08] jar which you probably know about for minecraft world so the jar would you know come on this
[00:16:15] system that came pre-installed with java and was and it was not even evergreen which means it
[00:16:20] didn't automatically upgrade so people would not upgrade their jres and then people would
[00:16:25] write applications based on different versions of the jres the different versions of the java
[00:16:30] runtime engines and and so you get the worst of everything that meant that people who were making
[00:16:38] applications now had to include the full version of java with it and you got to you got to think
[00:16:47] about this because java was created so that it could be it could be really big the runtime could
[00:16:56] be super big and that the you know the bytecode could be really tiny well when that didn't work
[00:17:01] out and the designers of the language you know really took liberties with the the runtime engine
[00:17:06] the jre even the small one was like monstrously big and because it was designed to just be installed
[00:17:12] once yes like on linux if you install java 11 on minecraft we've got to suck you got to find your
[00:17:17] jerry 8 right so exactly and this is this is the this is why it was a dark time brian kentrell calls
[00:17:25] it um because java the every they've put so much money into the marketing that everybody took up
[00:17:32] bought into this horrible disaster of a language and they still are and we're all stuck on it the
[00:17:37] whole world is stuck on it but if you if you um so how does this relate to eclipse and how does
[00:17:43] this relate to electron so let's let's track forward okay so you have you have java which
[00:17:51] failed miserably on its promise to you know be able to pass around these tiny little pre-compiled
[00:17:57] bytecode JARS, and that meant that you now had to bundle this massive thing, bloated thing,
[00:18:05] the engine itself, the JRE or the JVM, either one, and you had to bundle it with your application
[00:18:12] to make sure that you got the right one. And that, you know, like enormously bloated even
[00:18:20] the simplest of apps. And so, but it gets worse. Okay, so now we have your app that is coming with
[00:18:26] its own so if you want to be able to install this anywhere you have to make you have to bundle so
[00:18:32] it's another thing that we're trying to do is get around the the need to create software that was
[00:18:38] specific for a particular cpu right they wanted to have all the different versions well because
[00:18:43] the idea of having the the jre on the system sort of failed and some people started bundling they
[00:18:49] wanted truly portable applications so now you have the really the worst of everything because
[00:18:54] now they have to bundle not only that they have to take their little bytecode app combine it with
[00:18:58] the JRE or the JVM that goes with a particular architecture and they have to make enough of them
[00:19:03] so that they run on every different architecture the same thing that we get with Go or something
[00:19:08] now and by the way this is this is what makes Go so ridiculously brilliant because I can compile
[00:19:15] code on my Mac that won't even run on the Mac it's called cross-compilation and that code will
[00:19:23] run on anything i can target it for arm i can target it for whatever but h1 is specific the
[00:19:28] difference is is that i can make specific code for all my target operating systems on the same
[00:19:33] computer rather than having one version of all those computers it's absolutely brilliant and it
[00:19:38] addresses head-on the issue of this failed java idea so let's keep going with the failed java idea
[00:19:44] so so java has um you know it totally it totally failed to do its thing so now we have people
[00:19:52] bundling their byte code with their little jre and they're distributing it like that so that
[00:19:56] they don't so that you know like if you if you run an installer an msi installer or something
[00:20:00] um you're getting everything you need and you don't have to have java there were still people
[00:20:04] who said hey you have to go install this version of java first but then people were really getting
[00:20:08] bitten by that because if you if your minecraft needs java 11 and you got to find jre 8 and then
[00:20:14] you have other java applications that are running on jre 9 or whatever you know i'm saying and those
[00:20:20] those particular versions of java don't live well with each other and then you start to get the idea
[00:20:25] of a of a jvm which is where which was what was going wrong really wrong with python right now
[00:20:30] i mean python is right in that dead it's like python people didn't didn't even know about this
[00:20:36] tragedy um the best way and so is so is node by the way if you if you're doing any python coding
[00:20:43] or any node and node coding today you're using and i just saw this just tonight on another stream
[00:20:49] you're using the python virtual machine or virtual environment which bundles up a version of python
[00:20:55] all of the libraries that go with that version and then your application
[00:20:58] so when when all of those things get bundled together you get bloat right but but at least
[00:21:05] it's not as bad as the java stuff started out to be and now the node version is the same thing
[00:21:10] there are so many different node versions and everything that if you're not starting out with
[00:21:13] nvm node version manager and building your own environment then you're not pulling it in
[00:21:18] zeros theory I don't know Python but I'll tell you there's always Python 2 updates and I'm thinking
[00:21:23] it's Python 3 thing now yep and largely containers have saved us from a lot of this but but containers
[00:21:30] are not going to be things that we can at least not yet that we can distribute to end users and
[00:21:37] so this is where we're coming kind of back to Electron and Eclipse so if you want to distribute
[00:21:42] your your if you want to get your code to your user and you want to keep it simple you don't
[00:21:47] want to make them do extra dependency installations uh first of all these days you're not going to go
[00:21:52] with a language like python or node or or um you know especially not java and this is what this is
[00:22:00] the appeal of of rust and and go and the modern compiled languages because the big lesson over the
[00:22:08] last decade that we've learned over this java mess that started with that that apparently some
[00:22:13] people in the Python and Node world have not yet learned is that interpreted languages that require
[00:22:18] a different interpreter dependency are not suitable for distribution. And I got bit by this
[00:22:24] big at IBM because we had Perl stuff and I wanted to be able to run it on 10,000 machines and I
[00:22:29] couldn't unless I bundled Perl with it. You cannot run an interpreter language without an interpreter
[00:22:34] and there's only two ways to do that. You ship the interpreter with the project or you have them
[00:22:40] install it. And if you want true, you know, deployment flexibility, you have to bundle it
[00:22:46] with it. So this gets us back to the Java thing. Okay. So, so Java has to combine all of the stuff
[00:22:55] together. All right. And then their applications are getting set up that way, but then it gets
[00:22:59] worse. And this, this is where we're back to the eclipse thing. Okay. So
[00:23:10] and um so back to the eclipse story so somebody realized because eclipse they're like oh eclipse
[00:23:20] is cool because it has a jre in it sort of actually i think they've they didn't have that
[00:23:24] at first i think they have that now i don't so so i don't know at what point eclipse started
[00:23:31] including java in it uh but at for a long time you had to install java and you had to install
[00:23:37] Eclipse and so the thing with Eclipse was that you know you could shave off the front end of the
[00:23:48] the editor because it was so modular and so people started making other applications with Eclipse
[00:23:53] because it was their development environment and they were actually testing their app in it and
[00:23:57] then some smart person said you know what what if we actually just distributed our application this
[00:24:03] way? What if we distributed it as yet another Eclipse instance with a full version of Eclipse
[00:24:09] inside of it, a full JRE inside of it to go with it, and a tiny little bit of code that talks to
[00:24:15] a chat server. And so we had the world's largest binaries ever, ever, and the distributions.
[00:24:22] And at the same time is exactly that. Same time was a chat client from IBM that did that.
[00:24:29] I don't remember the exact sizes, but it would make Chrome look tiny in comparison because it
[00:24:35] was this, it was, you know, the biggest Java JRE. It was all this extra framework that was designed
[00:24:40] to do all things to all people. So it was also abstracted and bloated out to craziness levels.
[00:24:46] And then you have this code on top of that for the application. And so, but the thing it bought
[00:24:52] people is it bought them a thing they could sell that they could just give to somebody and they
[00:24:55] can put on a computer it would just run and so then you saw this this for a very short time i
[00:25:02] mean it was i think it was probably only about a year uh ibm in particular did a lot of this
[00:25:06] you saw them make all of their applications as eclipse applications everything so they released
[00:25:12] lotus notes which is you know one of the flagship first uh they purchased the company way back when
[00:25:18] in the 80s 70s something like that and you know there and that lotus notes was and it had an email
[00:25:24] in it of course as well so it was an eclipse application and then they had same time it was
[00:25:28] an eclipse application and then they would have these other applications so working at ibm you
[00:25:33] had all these massive massive bloat is basically and then you also had to use eclipse for your
[00:25:38] development so a lot of times you'd be you know on your on your way doing stuff and you would just
[00:25:45] your computer would just die because it had so many things on it so so this is this why am i
[00:25:52] telling you this story because it was for some reason no one has learned from this cautionary
[00:25:56] tale so they have gone forward and continued to do this idea of bundling the interpreter and the
[00:26:04] entire runtime and everything into uh this thing there's this package that that gets distributed
[00:26:10] because um you have to if you want to be able to just send it to somebody and let them run it
[00:26:15] and and eclipse started that out and now so but then what we see with electron coming back full
[00:26:21] circle to that. So this is exactly what we see in Electron today. We see the same idea, the same
[00:26:29] combination. We see the same combination of technologies and the bundling of them all
[00:26:39] together to make a thing that works that we're comfortable with. So this is a perfect case of
[00:26:44] developers um hey hi exploitation oh good morning so so this is exactly this is a good example of
[00:26:55] developer velocity which is a really crazy term that just means how fast can you make things and
[00:27:01] get them out um driving the architecture as opposed to the best architecture driving the
[00:27:07] development so we have a lot of people who know how to do web development so it made sense for
[00:27:13] for GitHub actually who made this
[00:27:17] GitHub who made Atom
[00:27:19] so that's actually what this is built on
[00:27:21] you can't have a conversation about Electron without Atom
