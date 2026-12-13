# Deno is Now a Company

Discusses the announcement that Deno has become a company with $4.9 million in funding, including its goals, MIT license, business model and origins in Ryan Dahl's regrets about Node. Compares Deno's sandboxed, web-first approach with containers and WebAssembly, and raises security concerns about curl-to-shell installs and npx. Also considers JavaScript concurrency limits, scaling with container replicas, and the outlook for Deno compared with Node.

Ryan Dalh is one of my heroes for his unabashed self-criticism and ability to adapt and progress. Deno is proof of many good things. Will it survive in a containerized world? Should you learn it? Deno is now a company with 4.9 million in venture capital funding. If you are going to do JavaScript on the server, this is definitely the coolest way (if not the most popular or sustainable).

Chapters:
0:00 Deno announces company and $4.9M funding
1:09 Why Deno exists and what it offers
2:43 Investors, MIT license, and business model
4:23 Ryan Dahl's regrets about Node
6:26 TypeScript and the case for typing
7:30 Custom runtimes and Electron-style apps
8:37 Web-first development, WebAssembly, and containers
12:07 Sandboxed apps and operating system security
15:21 Security concerns: curl to shell and npx
18:40 JavaScript concurrency compared with Go
20:44 Scaling Deno apps with container replicas
22:46 JavaScript in infrastructure and configuration management
24:01 Deno's future compared with Node

`#deno #javascript #typescript #nodejs #containers #webassembly #webdevelopment #golang`

## Category

Science & Technology

## Transcription

[00:00:00] So this just came in my email the other day. So March 29th, Ryan Dahl, the creator of Node,
[00:00:05] and also the guy who did 10 things I hate about Node at a Node conference, regret about Node,
[00:00:10] made Dino, and Dino is actually officially a company. They just announced that they got
[00:00:15] funded. Let me read from the, it's my email, so I'm just going to read it.
[00:00:20] It says, the folks behind Dino founded the original creator by NoGist have raised $4.9 million and formed a company to help push it further forward, including plans to hire more full-time engineers.
[00:00:38] They've also unveiled Dino Deploy, a globally distributed JavaScript VM of sorts.
[00:00:45] Exciting times are afoot.
[00:00:47] So, there's a bunch of interesting things here.
[00:00:50] But in scripting and programming languages, bottom line between scripting and programming languages is, is it compiled, like compiled at runtime or compiled at compile time?
[00:01:02] Like, you know, development time.
[00:01:04] That's a big difference to me.
[00:01:06] So, it is clear.
[00:01:09] So, blah, blah, blah, extending web programming.
[00:01:11] But over the decade, we find JavaScript hopelessly fragmented, deeply tied to bad infrastructure, and irrevocably ruled by committees without incentive to innovate.
[00:01:19] No kidding.
[00:01:20] As the browser platform moves forward at a rapid pace service that JavaScript has stagnated.
[00:01:24] It really has.
[00:01:25] Node is pretty much dead.
[00:01:27] Dino is a company.
[00:01:28] Yep.
[00:01:29] As of March 29th.
[00:01:32] So Dino is our attempt to bring new life into the system to provide a modern productive
[00:01:38] programming system that adheres to browser APIs.
[00:01:40] Dino is not a monolithic system, but rather a set of technologies that we believe can
[00:01:44] be repurposed for variety of needs.
[00:01:46] Again, the biggest things Dino brings to the table is Dino is TypeScript by default.
[00:01:50] uh dino does um you know everything is in a sandbox so you have to provide explicit access
[00:01:55] to the file system when you run the thing which is very nice for people concerned about security
[00:02:01] in a certain way it's kind of feels like a sort of like a shrewd container containerized version
[00:02:06] of node sort of uh and of course it has the dinosaur like um the cute dinosaur guy uh and
[00:02:15] it's got Randall. Fun fact, Dino originally, the interpreter was written in Go, and then
[00:02:24] because of garbage collection, which is obvious, they went to Rust. So this is a really solid
[00:02:29] use of Rust, despite Rust graphic governance and syntax. It's a good solid pick for this
[00:02:35] particular project. Isometric graphic is really cool. I like that it's isometric too.
[00:02:43] so in order for the producers we have raised 4.9 million which in silicon valley money is not a lot
[00:02:48] but still uh our investors are from four rivers ventures uh giving up from which can't leave blah
[00:02:55] mozilla corporation she has to mention only time collaborator ben blah means that we will have a
[00:03:00] staff of full-time experts engineers working to improve dino we will ensure that the issues are
[00:03:04] addressed bugs are fixed the time releases are made uh business people is asking the features
[00:03:10] and yeah uh rest assured that dino will remain mit licensed which is too bad because it should
[00:03:19] have been they should do apache mit is not safe enough it doesn't give patent grants
[00:03:23] i think they should change i think that's a mistake uh for dino to grow it will be maximally
[00:03:29] useful it must it must remain permissively free uh we don't believe the open the open
[00:03:33] core business model is right for programming platform like dino nor do i in fact i think
[00:03:37] that GitLab is proving that the open core business model is failing. GitLab is failing
[00:03:41] pretty harshly right now compared to GitHub, and
[00:03:46] I wanted it to succeed, but it's not
[00:03:50] working. We don't want to find ourselves in an unfortunate position where we have
[00:03:54] to decide if certain features are for paid customers only. If you want our conference talks,
[00:03:58] you'll find we've been hinting at commercial applications of this infrastructure for years.
[00:04:06] So this is like really, really free.
[00:04:08] We are bullish about the technology stack we built
[00:04:11] and intend to pursue those commercial applications ourselves.
[00:04:14] Our business will build on the open source project,
[00:04:17] not attempt to monetize it directly.
[00:04:19] Interesting.
[00:04:20] That's super interesting.
[00:04:22] I wonder what they're going to call that.
[00:04:23] I just love Ryan Dahl.
[00:04:26] I love him.
[00:04:26] He thinks so outside the box.
[00:04:28] Node was largely just his experiment.
[00:04:33] Honestly, it wasn't his experiment.
[00:04:34] You say, hey, can I put V8 engine on the command line?
[00:04:36] And it worked.
[00:04:37] And then everybody went with it.
[00:04:38] But it was his version one, really.
[00:04:40] He didn't really get a chance to like really well design the thing from scratch.
[00:04:44] And this one he did.
[00:04:46] He took every problem he had with Node, every regret he had with Node.
[00:04:49] He talked about 10 things I regret about Node.
[00:04:53] I just, this is why I'm super excited to see what happens with this.
[00:04:59] Because, I mean, even Guido Manrosum, so 10 things I regret about Node.
[00:05:04] he like i i cannot watch this thing enough man i i love this you gotta watch the whole thing
[00:05:11] uh and he's just so cool he's so laid back um copy video you're out you can go find that for
[00:05:18] yourself but here you go oh god that is not what i meant to do neither is that
[00:05:26] so i got 19 minutes left let's see um so go watch that video um i just really love ryan doll because
[00:05:34] he's grown up he's matured he's got this amazing talent and and dino was was designed from the
[00:05:41] ground up to be everything that he learned was wrong with his accidental experiment which became
[00:05:47] node um yeah and he has the balls to criticize his own creation which is why i just love him so
[00:05:53] so much uh he's like no it sucked we done a lot of things here my favorite quote from that
[00:05:59] presentation is when he says you know all those things that you think will be cute don't do those
[00:06:06] things it's like anytime you have like a hey wouldn't it be cute if we just did this little
[00:06:13] thing you know and it's always the cute things that you regret in your final design you want an
[00:06:18] unsexy design you know and so one of the other reasons i think note uh i think dino has a lot
[00:06:26] of possible legs here, is because of what Python Guido Van Rosem says about TypeScript.
[00:06:32] We have learned through, I'm looking for graphics, I don't know, I normally don't search this
[00:06:39] way.
[00:06:39] The power of Python explained, I don't think this is the one, I fucking hate graphic interfaces.
[00:06:47] Oh God, there he is, small stem projects, no, no, bad, bad.
[00:06:55] So I think the quote is, we have learned through experience that languages that are strictly typed are better for larger projects.
[00:07:01] And guess what?
[00:07:05] And he said, we are considering, I think, Python 3.7 or 3.8.
[00:07:07] At least one of those has annotations and typing and all that stuff.
[00:07:11] And it's basically a big, big old TypeScript wannabe.
[00:07:14] And he even says so.
[00:07:15] He even says like TypeScript in his quote.
[00:07:18] So you know what else is like TypeScript?
[00:07:21] Dino.
[00:07:22] In fact, Dino is TypeScript.
[00:07:25] And it was developed from the ground up, C-sharp, maybe a little bit, I don't know.
[00:07:31] So Dino is our attempt to renew the ecosystem, provide a modern productive
[00:07:35] power programming system that adheres to browser APIs. Dino is not a monolithic system,
[00:07:40] but rather a set of technologies that we believe we can repurpose for a variety of needs.
[00:07:43] Not every use case of server-side JavaScript needs to access the file system.
[00:07:46] See that? Our infrastructure makes it possible to compile out unnecessary bindings. This allows
[00:07:53] us to create custom runtimes for different applications. Ooh, that's new. They changed
[00:07:57] that. That means they made it so you can have file systems or not. Electron-style GUIs,
[00:08:01] really. Cloudfire worker-style serverless functions, embedded scripting, your databases.
[00:08:05] I think we're going to see a lot of Dino in Electron-type apps. I think that's going to
[00:08:11] replace the node on the backend for Electron, hands down, whether you like Electron or not.
[00:08:15] Because why? Because it has this sandbox on the backend. It's a much safer architecture for
[00:08:21] Electron apps. And then you can provide file system access if you want, but you don't have to.
[00:08:26] In order to vigorously pursue these ideas, we've raised 4.9 mil
[00:08:29] to build Electron without all the crap.
[00:08:33] Right, and that's what Dino aspires to be. Remain MIT, we talked about
[00:08:37] that. Any more familiar with Chrome DevTools console than they are with
[00:08:41] a unique command line prompt? More familiar with
[00:08:45] web sockets and BSD sockets, MDN than man pages, bash and
[00:08:49] z-shell scripts calling into native code will never go away but javascript and typescript
[00:08:54] tools calling into web assembly code will be increasingly common many developers will think
[00:08:59] prefer web first abstraction layers this is very interesting idea i i don't particularly agree with
[00:09:06] it at all i think that's the idea held by somebody who's been web-centric their whole life and
[00:09:10] everything that they've only developed and is completely oblivious to the containerization of
[00:09:13] the world that's happening right now. But nonetheless, I think it's a very interesting
[00:09:18] approach. Yeah, made it unfair. So basically what they're saying is that the world is going to be
[00:09:31] a bunch of connected web sockets, sandboxed, you know, web assembly applications. And to tell you
[00:09:42] truth. If WebAssembly actually happens the way that it's headed, that might happen. We might have
[00:09:50] containerization is another way. WebAssembly and containerization have a lot in common, actually,
[00:09:58] because they are taking a lot of really highly, I mean, the smaller you make the containers,
[00:10:04] the more you make a big, BusyBox is just a big shell interactive application, right?
[00:10:09] So the smaller you make the containers, the closer you get to just having a bigger WebAssembly application.
[00:10:15] So you can have a big WebAssembly application, which has got a shell or not or whatever, or you can have a container.
[00:10:21] So WebAssembly and containers are going to be very interesting to see how they vie for application space.
[00:10:27] Because what Ryan is suggesting here is that there is an alternative to this Kubernetes madness that we're seeing, which is a bunch of stuff that exists entirely in the web ecosystem and is hosted anywhere.
[00:10:44] It doesn't matter where it's hosted.
[00:10:45] And Kubernetes containerization and stuff like that shares a lot of those same ideas.
[00:10:50] We don't care where it's running or what it's running on.
[00:10:54] Everything's talking to each other.
[00:10:56] And not only that, it's being orchestrated.
[00:10:57] So what I think is interesting about this is if this, first of all, I don't think it's
[00:11:02] going to get enough legs.
[00:11:03] I think Dino is awesome.
[00:11:04] And I think it's a great way to go.
[00:11:05] This is basically Electron.
[00:11:07] So this is somebody who's been in the Electron world saying more things need to be like Electron.
[00:11:14] Electron is this like contained environment that has everything in it and can float around.
[00:11:20] It doesn't really matter where it is.
[00:11:21] And it's got, you know, APIs and communication and high performance, you know, WebSocket
[00:11:25] is happening.
[00:11:26] you know, exchanging data with canvas. And I mean, you know, the, the performance that they're
[00:11:31] able to get out of, out of electron apps, uh, despite their size, I mean, the, the, the, you
[00:11:38] know, the real-time performance, uh, first time I saw it when I was typing in an electron, uh,
[00:11:44] editor, I was like, wow, this is fast. It's because they're accelerating everything with
[00:11:47] the GPU through the canvas. Um, and so I don't know. I just, I think it's really fascinating.
[00:11:54] I still don't think it's anywhere nearly as significant as what's happening in the container space, but I do think it's interesting for applications, for web applications.
[00:12:07] I do think that some of the sandboxing concerns and stuff that they're talking about are going to be covered by containers in deployment.
[00:12:20] We haven't seen it yet, but eventually containers are going to be built into the OS.
[00:12:28] And I don't know how that's going to happen.
[00:12:29] I don't.
[00:12:33] These guys are banking on the fact that web applications like Electron are going to be the composed application objects that end up on your desktop.
[00:12:49] whether it's Chrome OS or your, you know,
[00:12:52] your Linux desktop or Windows, whatever.
[00:12:53] So they're banking on the fact that applications
[00:12:56] are going to be more self-contained
[00:12:59] and less dependent on the underlying operating system.
[00:13:04] And at the same time, containers do the same thing.
[00:13:07] The difference is, is that containers
[00:13:08] have to have a container runtime right now.
[00:13:10] And Podman doesn't.
[00:13:11] So Podman, but it has to have system being
[00:13:14] as a Linux only thing.
[00:13:15] But so the interesting thing I'm,
[00:13:18] that paragraph has just got me thinking all kinds of things because because you know you could
[00:13:26] you know what what does the future look like is is the future a sandbox world i've heard people say
[00:13:33] that microsoft is doing the stuff that they're doing because they're trying to become a chrome
[00:13:36] os they're trying to or a mac you know they're trying to they're trying to take over control of
[00:13:41] the of the devices more and more and more so that the applications just get deployed much like ios
[00:13:45] If you've ever done an iOS app, which is just hell, you know, you don't have access to anything.
[00:13:51] It's like, you know, you have to, everything is in a cloud, right?
[00:13:55] You have to have cloud storage.
[00:13:56] You have to have this and that.
[00:13:57] Not completely.
[00:13:58] There is a little bit of file space storage, but it's so sandboxed away.
[00:14:01] And that stuff plays nicely with like an Electron app or something like that.
[00:14:05] So, you know, and web apps and all that.
[00:14:09] But some form of application layer, sandboxed, clean containerization is going to happen to keep operating systems secure over the next 10 to 20 years.
[00:14:21] Because something has got to be better than just giving us free reign on the whole OS.
[00:14:26] We've seen what that's done, and it's just not possible to protect that.
[00:14:30] So it's going to be more about really locked down hardware.
[00:14:35] Some people will revolt, of course, as usual, like all the Linux people do.
[00:14:39] And then there'll be the applications that will just be put on there
[00:14:41] and they'll run in the sandbox.
[00:14:42] And it sounds like Dino is trying to go that route.
[00:14:44] Another route would be, of course,
[00:14:46] to embed some sort of containerization into the OS.
[00:14:50] And you see Windows doing that with WSL a little bit.
[00:14:53] That WSL is just a container at the end of the day.
[00:14:57] And so, yeah, it's going to be fun, fun stuff.
[00:15:03] Follow us for updates.
[00:15:04] I think I was not follower number 69.
[00:15:09] i think i was i can't remember my number yeah i've fallen in for a long time cli
[00:15:17] secure runtime for javascript and typescript they have a 1.8 actually
[00:15:21] that 1.0 was a while ago um yeah this is there's a couple things that really
[00:15:29] indicate to me that they don't understand operations so like one of them is uh curl
[00:15:37] to sh whenever i see this i just cringe i'm like really do you really not care about security that
[00:15:45] much that you would tell people to do this um i just i know it's a common thing and everybody does
[00:15:53] it but it's just so freaking dangerous to do that um whatever it doesn't matter um
[00:16:01] but so there's a number of things about dino that's pretty cool dino run
[00:16:06] see this i mean anything look familiar here i mean the there i i don't know i'm really curious
[00:16:14] to see how much of how much uh how much can the containerized stuff yeah is uh is going on
[00:16:24] there's a couple things that really annoyed me about dino that i tried the first time um
[00:16:29] when it actually it actually fucked with my bash rc it did something to my bash rc i think when i
[00:16:38] installed it i was like really that is not okay uh we're just starting a windows installer you think
[00:16:45] i don't know man at least the stuff in the windows installer is signed by some place you know where
[00:16:52] you got it you don't know where this came from you're trusting that this isn't getting intercepted
[00:16:57] by a man in the middle attack and it is hdps so fine but i just i don't know i i don't know
[00:17:05] maybe i'm super prepared i i just i don't i just don't like that and the whole npx stuff now that
[00:17:11] people do do you guys know about this it's like so insane npx uh
[00:17:18] that's really really really really old you know what i just did there
[00:17:28] so i'm i have a node project that has an init script if i remember right a bin
[00:17:36] uh so the point i'm trying to make is that this sort of insecurity is built into npm
[00:17:44] them it's like built into it that's how stupid they are uh you can npx actually it downloads
[00:17:52] the module and it runs the binary without checking care or anything so this is my people this was a
[00:17:58] real popular thing everybody was doing for a while they were like setting up cards they were like
[00:18:03] making cards for themselves and and i said fine whatever and so yeah you can you can make you can
[00:18:11] make yourself uh a a repo that's i don't even know where it is i have to go find it again
[00:18:17] and it'll just download and run it so and so you know if anyway i mean if you're if you're scared
[00:18:24] of this then that kind of thing should really scare you too uh i'm just probably over overthinking it
[00:18:31] uh there you go serve for 8 000 uh this i think dino honestly i think dino is going to be a really
[00:18:40] solid choice for backend where Node is concerned. One of the things that I really like about Dino
[00:18:48] is that they can rethink concurrency completely. They can do whatever they want with concurrency
[00:18:57] now because this language was designed. It wasn't accidental. And so they have a chance to really
[00:19:06] to really add more you know non-event driven concurrency if they want the thing that's always
[00:19:14] going to be a pain in the ass with javascript is that they all their concurrency models are built
[00:19:19] around event driven concurrency you know event single you know single process event async await
[00:19:26] kind of concurrency and and so to add true parallel concurrency to that on top of that
[00:19:33] like they're trying to do with web workers and stuff or service workers or whatever it's kind of
[00:19:37] like it doesn't really go with it it's like you know you can tell it was like so yeah well which
[00:19:42] one should i do should i do a wait well you need a service worker and you need a wait do you know
[00:19:47] what i mean so now i have concurrency on the thread so i have i have a core however you want
[00:19:51] to chop up the cores however they end up doing that with service workers and then each one of
[00:19:54] those cores can run its event-based you know sort of callbacky uh concurrency which you know
[00:20:01] javascript is famous for is done really well with on a single core the reason that i think node and
[00:20:06] javascript have a short lifespan uh in the infrastructure space and will never be true
[00:20:12] competitors in any way in the infrastructure engineering area is because they don't have
[00:20:18] true parallel concurrency of any kind they have they'll they're always going to be confined to a
[00:20:24] single core and only now are they beginning to scratch the surface of what it takes to do true
[00:20:30] parallel currency. Meanwhile, Go was designed from the ground up to be highly parallel. That
[00:20:37] was its primary mission at Google. I just don't think JavaScript's ever going to be serious in
[00:20:44] that space, but it doesn't matter because in a containerized world, you only get one or two cores
[00:20:49] anyway. In a containerized world, who cares? I don't think it's going to be a language in the
[00:20:56] infrastructure space, but it's going to definitely stay a language in the application space. Because
[00:20:59] why? Because instead of scaling in the language, you can scale in the containers. So you can set
[00:21:07] like eight replicas in your deployment in Kubernetes. And you can say, okay, I have eight
[00:21:13] of these Dino apps. They're all running in these containers. And they're all running nice and
[00:21:18] sandboxed and beautifully because they just have the Dino executable, which doesn't have a lot of
[00:21:21] dependencies and other shit. And there's no NPM and all that stuff. So the container is nice and
[00:21:24] light and pretty and it's running in rust which is even better right i mean the back end is already
[00:21:29] in rust and so that you you get this you get this dino container and it does whatever you need it to
[00:21:34] do and then i need 10 of them okay well just i'm just going to set a policy of 10 replicas in my
[00:21:40] deployment in containers so i one of the reasons i'm so excited about dino is for that is that
[00:21:45] reason in the application space like i'm going to write a microservice i'm going to write a thing
[00:21:49] the language really doesn't matter now the containers are a thing uh in terms of you know
[00:21:53] application deployment, like full stack type application deployment. It doesn't matter.
[00:21:57] The language doesn't matter so much because the container can be anything. You can run anything
[00:22:01] in there. And so, I mean, if you put Go in there, you write your application, you're back
[00:22:06] in application and Go at that point. I mean, who cares, right? It's got all the sexual
[00:22:12] concurrency and stuff. That's in parallel concurrency. That's fine if you have to fire
[00:22:15] up, you know, gRPC high performance communication with something else or some other microservice
[00:22:19] mesh or you're doing something like that but if you're just serving up you know traditional you
[00:22:23] know flavored web pages you don't need that and and you know you might be able to get more out of
[00:22:28] uh you know like one or two you wouldn't need replicas because you can just do it all in a
[00:22:31] single container and just give it more ram or something but but the the the idea of parallelism
[00:22:37] through additional container replicas is going to get over the limitation of you know i think
[00:22:46] javascript but i don't think javascript will ever be an infrastructure language because it's just
[00:22:52] it's it's it's you cannot write the components docker all that sort of thing with it wasn't
[00:22:57] designed to do that um and you know i i don't i what will be interesting to see is if javascript
[00:23:05] enters the the um uh this sort of uh configuration management space i i don't think it will but
[00:23:14] because python's already got that locked up tight but it it's it's possible it's possible it can move
[00:23:21] into that space a little bit but i don't know i don't know how it would do that i it just it just
[00:23:26] python's got too strong a hold on that so um if i have a typescript being designed by microsoft
[00:23:35] yeah for sure i don't have a problem with that at all nope um you know what else microsoft designed
[00:23:40] direct x i mean microsoft i slam on microsoft all the time for other things but
[00:23:48] just you know they've they've brought the world a lot of good stuff as well same with google
[00:23:52] i slam them all the time but but you know so yeah all good stuff uh that's that's quite a bit
[00:24:01] of a video there uh all that conversation was spurred by this examination of dino which is
[00:24:06] now a full-fledged company 4.9 million caps raised by themselves which is really cool i i love them
[00:24:12] because they're just such scrappy little bootstrappy uh people i love dino i love ryan
[00:24:20] doll i wish them the greatest of success i can't wait to see all the cool things that they make and
[00:24:25] now that i understand containers better i think that dino is going to have a really really solid
[00:24:30] future in fact i think dino's future is way more established than node i think node is in trouble
[00:24:35] node has no governance right now it's all over the board it's got massive black eyes because of
[00:24:41] npm's lodash bugs and everything uh you know microsoft owns it now you know it's it's it's
[00:24:49] it's just a disaster honestly and uh yeah um figures by hand or use things like ansible chef
[00:24:59] i personally i i don't do a server management configuration right now when i did it i used
[00:25:05] python and i used fabric which i was pre ansible chef and that was what 15 years ago so and some
[00:25:12] pearl in there too i'm going to end this video right now and uh i'm going to take a little break
[00:25:17] and uh i'll come on back and see what we can end up doing next
