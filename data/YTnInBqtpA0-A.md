# 👿 Go DEPENDENCY HELL: go mod vendor for Private Dependencies and CI Builds

Demonstrates go mod vendor on a Go project with a private dependency, including how it interacts with go.mod and go.sum. Covers how vendoring protects against disappearing dependencies and helps trace changes, at the cost of repo bloat. Explains how committing the vendor directory lets CI build with private dependencies without SSH keys, personal access tokens, or other extra credentials for those repos, such as after a move to GitHub Enterprise Cloud.

Was never a fan of go mod vendor, until now. Here's why.

Chapters:
0:00 Building with a private Go dependency
2:05 Trying go mod vendor without go.sum
6:46 Fixing inconsistent vendoring errors
9:53 What vendoring means and how it's changed
13:11 What if a dependency disappears
16:04 Tracing security issues through vendored code
18:59 Repo bloat and other downsides
22:29 Private modules and GitHub Enterprise Cloud
24:51 GitHub Actions tokens and vendored builds
28:15 Skipping SSH keys, PATs, and service accounts

`#golang #gomodules #govendor #githubactions #dependencymanagement #cicd #github #programming #ghec #vendoring #tips #coding`

## Category

Science & Technology

## Transcription

[00:00:00] rendering go mod vendor specifically why would you do it it doesn't seem to make sense and somebody
[00:00:06] might suggest it to you like why on earth would i do this um i just completed another video
[00:00:11] about dealing with building private repos for go projects and you can go watch that video ahead of
[00:00:19] this time ahead of this video but let me talk to you about some of the problems that you might have
[00:00:23] So here, as I did before, we have we have a sort of mock program that has a dependency on a private go package.
[00:00:34] Again, another video completely about that.
[00:00:37] You can go watch that and you can go see that.
[00:00:41] But this actually will work after we dealt with all the errors and set go private and did all the things necessary to get this to build.
[00:00:50] So, in fact, I have a build command still here.
[00:00:53] go build dash oh hello and this will pull it down and get it and and you can see that in the go.sum
[00:01:00] file we were able to get this private repo this is a private package but we're still able to get
[00:01:07] it because we set go private and because this account is a member of the organization that
[00:01:15] shares ownership a read-only access to this other package which i demonstrated here so
[00:01:23] So here are the different axes of this and stuff like this.
[00:01:26] I don't want to redo the other video too much.
[00:01:28] I went through that in pretty substantial detail.
[00:01:30] So go back and watch that video.
[00:01:31] So the next question is, what happens if that package goes away?
[00:01:38] Right?
[00:01:39] So there's actually two reasons to do GoVendoring.
[00:01:43] And I'm going to get into what GoVendoring fixes before we get into it.
[00:01:50] Because I have not been a fan of vendoring my whole life.
[00:01:54] I've been like, what is vendoring?
[00:01:56] Let's talk about what vendoring is in the first place.
[00:01:58] And I'm just going to run it and you're going to see what it does.
[00:02:01] And then we're going to talk about how that matches the definition of vendoring.
[00:02:05] So very simply, rather than having a go sum file here, actually, I think, let's try that.
[00:02:12] Let's just remove the go.sum file and see what happens.
[00:02:15] We remove the go.sum file.
[00:02:16] Let's actually modify our go mod file.
[00:02:19] so now we don't have anything now can i build i probably can't right if i do go build it's not
[00:02:24] going to work anymore because it needs the module right well let's actually vendor the dependencies
[00:02:31] um so let's do go mod vendor uh we're going to go mod vendor and it's like oh okay this imports
[00:02:41] this no module require it provides it try it by adding go get so the first thing you can't vendor
[00:02:48] a thing until you've tried to get it the first time when you do a go get this is important that
[00:02:54] you understand this when you do a go get it updates the module cache which is this mysterious thing
[00:03:01] that lives in a place you can never remember on your system and that contains not only the source
[00:03:07] code for the module that you have gotten but also all of the you know it's compiled form and
[00:03:14] everything so it makes it much easier to use when you're doing your building because go as you know
[00:03:18] uses static linking, which just stuffs everything all in a big binary. So you still have to do the
[00:03:24] go get. And if you have the errors that I encountered, I made a whole video about the
[00:03:30] possible errors you can get from go get. There are many of them and they are very weird. You don't
[00:03:37] even know what's causing them a lot of times. So please make sure you watch that video. But once
[00:03:41] you get past those those problems you can go ahead and you get the successful usage of uh of
[00:03:49] the of the thing now if you're not using them you might be using a tool that automatically attempts
[00:03:53] to download these things um even when you're editing and that's all well and good but chances
[00:03:59] are you're going to have to do go get at some point and then and go get dash you which automatically
[00:04:04] updates the latest version which is not done unless you explicitly do it for obvious security
[00:04:09] reasons right but there's actually something better than go get dash u and what that is is
[00:04:16] vendoring so now that now that our our i can actually do a build here i can prove it uh you
[00:04:21] can see there's my go build it built really fast because the module cache has already been downloaded
[00:04:25] and updated but what happens if the the project on which this project depends goes away what would
[00:04:33] happen you know it does make you wonder right well one of the solutions to get around that is
[00:04:39] something called vendoring. So let's do that now. So go mod vendor, very simple command that was
[00:04:45] added some time ago that I totally missed and didn't really care about because I never really
[00:04:51] understood it. I remember reading about special directories and how the vendor directory had
[00:04:57] special meaning, but I never really connected that how valuable the thing was until I started
[00:05:03] trying to build from private repos and this is one of the major advantages of go mod vendor
[00:05:10] by using go mod vendor as a user log i'm going to say this like i'm going to zoom in here so by
[00:05:17] using go mod vendor as a user who has access to all the repos in the organization i can add
[00:05:26] all I can pull down all of the dependencies, both on the private repos, as well as all of the
[00:05:34] external stuff that I might have dependencies on, you know, like stuff in the standard library and
[00:05:39] thing. And so when you do go mod vendor, what it does is it creates a vendor directory that has
[00:05:46] everything you have a dependency on. It also adds something to note is it does not download the test
[00:05:53] code it only downloads the actual code and it downloads the readme uh from the vendor from the
[00:06:01] dependency the dependent modules okay now let's let's talk about the implications of this okay
[00:06:07] so they're the first of all let's look at the vendors directory here so the vendor modules
[00:06:13] directory uh it tells which one it is what package it's on everything it's basically the same
[00:06:18] information that is in the go.sum file. And by the way, you still have to have a go.sum file
[00:06:25] even if you have vendored the stuff. In fact, I think, let's try this. I don't think I can build
[00:06:33] it without that, with vendor. I'm trying to see if go will still do the build without the go.sum
[00:06:39] file. This will be interesting. Oh my Lord, it did it. Oh, that is so, that is absolute gold
[00:06:46] information to know right there. So, so look at that. I have a require line in here. Can I get
[00:06:53] rid of the require line? I wonder if I can get rid of the require line. Oh my goodness gracious. Go
[00:06:58] build. Nope. Can't do it. Uh, oh wow. This is a new era. I haven't had it before. This is
[00:07:05] interesting. Inconsistent vendoring. Um, this is interesting as Mark says, explicit in vendor
[00:07:10] models but not explicit required in go mod aha okay so the answer is uh thou shalt add it to
[00:07:17] go mod interesting ignore the vendor directory use mod equals read only or mod equals mod to
[00:07:23] sync the vendor directory go go mod vendor go mod vendor what did it do did it remove it
[00:07:31] oh i have to do another go get is this going to update my checksum
[00:07:35] oh this is this is interesting this is this is another example of how this stuff was tacked on
[00:07:42] uh to go after it was already doing stuff right um whoopsie all right so
[00:07:51] i'm guessing it's going to add a some file yeah but i don't want to go some file
[00:07:56] the some file this that's very interesting go mod tidy i wonder if it's going to make
[00:08:03] a sum file again even though it's been vendored it does oh how stupid is that um that's very very
[00:08:10] interesting okay anyway so i i mean i don't like the the that we have a ghost sum file there
[00:08:16] i i guess i don't know anyway so that we apparently the go mod that we don't have to have the
[00:08:23] the sum file there um i personally i would like this ghost sum file to not be populated with stuff
[00:08:30] that's in the vendor directory.
[00:08:31] But maybe I'm missing something there.
[00:08:33] Anyway, I mean, that still builds just fine.
[00:08:35] So I got it.
[00:08:37] Look at how fast it built it, right?
[00:08:39] Now, did it build it from the stuff in vendor
[00:08:41] or did it build it from the stuff in the module cache?
[00:08:43] That's a real question, isn't it, right?
[00:08:46] So that's basically,
[00:08:50] that's because you theoretically
[00:08:52] can have multiple versions on a package vendor.
[00:08:54] Yes, you could.
[00:08:56] That's right.
[00:08:56] That's a good point.
[00:08:57] So I guess you do need to check some.
[00:08:58] Good point.
[00:08:59] Thank you for that.
[00:09:00] Thank you for that.
[00:09:01] Yeah, no, but I could see, I could see that you technically you could vendor multiple versions
[00:09:06] of, and of something you could have, like, I could see that with YAML or something.
[00:09:10] So, so, so you, you probably should just do as, as, you know, they intend, you can't
[00:09:16] even vendor a thing until you can go get it for the first time.
[00:09:19] And that has been pretty easy for us at this time, because we are a user that's logged
[00:09:26] into the organization and we're not doing CICD where we had to create a pseudo generic user or
[00:09:31] a pad or a personal access token or something like that. And so let's go ahead and do this.
[00:09:39] So you see what it's done in the vendor directory and we can do our go build and it works. So that
[00:09:46] is pretty much it. Now let's talk about, let's stay on topic everybody because we're doing a
[00:09:53] video. So let's talk about the considerations of when you would use vendoring and some of the
[00:09:58] reasons that I didn't like vendoring before. The reason that I have never liked vendoring
[00:10:02] is because I always felt like vendoring meant that I had to copy and paste the code out of some
[00:10:10] dependent module and put it into a place that I decided that would be used. And that is no longer
[00:10:16] true. GoModVendor, which is just one command that you can run anywhere, will automatically pull
[00:10:22] everything down and you can see all the stuff about go help mod vendor I think it is and it'll
[00:10:31] tell you all about vendor resets the modules main vendor directory causes them to print the names
[00:10:35] of the vendor modules e causes the fact to attempt to proceed despite errors o causes vendor to create
[00:10:40] a vendor directory at the given state if you can say if you don't other than vendor vendor is a
[00:10:45] special name though so I would never change that again the idea of vendoring is pretty simple
[00:10:51] Well, vendoring means taking something from a dependency that would normally be external
[00:10:57] to the project and bringing it into the project.
[00:10:59] That is what vendoring means these days.
[00:11:02] And why would you do vendoring?
[00:11:05] So the first reason you would do vendoring is you wanted to simplify your repo.
[00:11:11] You wanted to take, you only really want, I mean, the downside of GoModVendor is it
[00:11:17] pulls in the whole thing.
[00:11:20] And quite frankly, that was new information to me because before, when you did vendoring,
[00:11:24] another form of vendoring is to cut and paste out one function from some other module and just put
[00:11:31] that in your project, right? And you probably should make attribution and licensing and all
[00:11:37] that same stuff that you need to do, but that occasionally you only need one function from
[00:11:41] another project. And it's actually better for you to copy that function down, especially if it's a
[00:11:45] pretty simple one and put it in your own code. And it's not illegal to do that. It keeps your
[00:11:50] project simpler you want to reduce the number of dependencies and if you've been doing any amount
[00:11:53] of serious go development you know exactly what i'm talking about when you get into the business
[00:11:58] of doing tons and tons of go you know dependencies you're waiting around forever um and so yeah you
[00:12:08] have to be able to get a module to vendor it because it was forced to move some stuff to
[00:12:11] internal instead of vendor oh really you put some stuff in turn yeah internal is another special
[00:12:18] package name, module, subdirector package name, which we'll talk about later. But yeah, so you
[00:12:25] have to be able to access the thing that you're going to put in. Interesting that it doesn't
[00:12:32] allow you to move the internal stuff. Interesting. Yeah. Anyway, so yeah, your package, even if
[00:12:39] your package repo, your module is private, and that can include GitHub Enterprise Cloud on
[00:12:45] inner source, which makes everything private, um, you know, you, you can still get at it.
[00:12:51] Right. Um, and as in this case, my art of art of art of rob get J's test account has read only
[00:12:59] access to those, to any of those repos in the, under the organization. And therefore I can read
[00:13:04] it. Therefore I can do go get to do the update and then I can vendor it. So, so the other position
[00:13:11] of the other point of vendoring it is let's take a hypothetical situation so let's say
[00:13:15] let's say that you want you have a project and you know i mean this is an extremely hypothetical
[00:13:24] but it's a very important one you have a very important project that's got a dependency on
[00:13:27] uh a private repo or another repo uh actually vendoring works with public and private obviously
[00:13:34] uh we'll get we'll get to vendoring for private repos as as a reason all by itself in a second
[00:13:40] so let's just talk about the other major reason for doing vendoring what happens if the dependency
[00:13:46] goes away right and you might think well i've already got it in my stuff and everything
[00:13:52] if you don't vendor it you don't have a copy of the code and unless you're doing some crazy
[00:14:00] proxying of the git repos or something like that let's take a very real scenario okay let's say
[00:14:05] that you have a dependency on and believe me this has happened this has happened let's say you have
[00:14:12] a dependency on a an external library that has that is discovered to have a really glaring
[00:14:21] horrible security bug right and let's say it's so embarrassing for the organization that you are
[00:14:27] dependent on that they drop it they get rid of it they go private it goes dark and you don't have
[00:14:33] access to the thing anymore and your project now no longer has access to the source code
[00:14:39] that was used to build it think about i really want to pause for that to sink in for a second
[00:14:46] if you are on a huge project and you have a dependency on a public repo or private repo
[00:14:53] that is completely organized and maintained by somebody else and for whatever reason they stop
[00:14:59] publishing that package you're screwed i mean you're really screwed because even though you
[00:15:07] may have built with the last cache version when you go to try to build again you're out of luck
[00:15:12] and that that that module cache that we talked about that only lives on your specific machine
[00:15:22] for the time that you were building it and if that were to happen i can almost guarantee you
[00:15:26] there's going to be a lot of a lot of really panicked developers going diving into their cache
[00:15:33] looking for the source file so they can create their own vendored solution or replacements for
[00:15:39] the for the package that's now unsupported and unavailable that is a very real risk to a to a
[00:15:46] project and it is one of the main reasons that you should be very very very very careful about
[00:15:52] adding dependencies to any other project ever um uh if you have some experience with c dependency
[00:15:59] management to implement it by yourself yeah because that kind of thing you think it's unlikely
[00:16:04] to happen but it's a very real thing another another likely scenario let's say somebody has um
[00:16:09] uh let's say somebody has a very you know horrible security flaw right and they're so embarrassed by
[00:16:18] the security plot that they take their whole thing down and you now have the security vulnerability
[00:16:24] and maybe for security reasons or maybe just shame reasons they don't want to say how bad it was and
[00:16:30] then your project pulls up in a security audit as having a vulnerability for whatever reason right
[00:16:35] and then you're trying to trace where the vulnerability came from and you're you're looking
[00:16:39] through your own dependency tree right you're looking through your own dependency tree you're
[00:16:43] looking through your own pr history and your commits and everything and you can see that that
[00:16:48] perhaps the audit ran against the version before this and the only the only evidence that you have
[00:16:53] of the problem at all is in the checksum folder right so if i do i'm going to go get again so i
[00:17:00] can go update it um let me see sorry get uh go get so let's let's do this again so just so i can
[00:17:07] update this now this is only got one but if you've seen bigger projects the only evidence that you
[00:17:13] would have of a change that in that brought about the security vulnerability in your project is going
[00:17:20] to be a line item a singular line item in your go require or in your go sum file that's going to show
[00:17:26] that something changed so when you're doing root cause analysis and you're trying to find out what
[00:17:31] changed and you're looking in your project the only thing that you can look for is what is in
[00:17:38] the go some file and what is in the go require file and at best at best since they pulled the
[00:17:44] project at best the only thing that you can actually further research as to why this problem
[00:17:49] even happened is you can just say well it looks like it might have been one of these possible
[00:17:55] dependencies that is now gone now i in a perfect world that project would still be available and
[00:18:00] you could go deep dive into their pr get history and source code history and tree like that but if
[00:18:06] but in an imperfect world they've already pulled it and you don't have access to it anymore
[00:18:10] enter go vendoring if you have been using go vendoring then for better or worse all of that
[00:18:18] code is now saved with your project for better because you can now see instead of having to see
[00:18:26] a line item change and go some which would could maybe trigger you but then as soon as you see that
[00:18:31] there's a change in your go some file you could then you could then deep dive into your vendor
[00:18:35] directory and see the exact changes in fact when you update your go mod vendor you should commit a
[00:18:43] pr you should commit one pr for your go mod vendor updates because that pr will contain a very
[00:18:51] exhaustive dip of every single dependency that has changed and although and that can be rather large
[00:18:59] and that's the downside of this the downside of this is that when you add all these this you can
[00:19:05] add some dependencies that could be several thousand lines of code and now that code is all
[00:19:11] permanently stored in your repo bloating your repo beyond you know where it might need to be
[00:19:18] and i don't even know when go does caching this is something i'd probably have to research
[00:19:23] but i don't know how many um uh yeah i don't know how many of these um like when you're i don't know
[00:19:34] what happens with go module caching of a thing that has vendored stuff in it i don't know i don't
[00:19:39] know so like for example if you were to do a go this is something i need to research but if you
[00:19:44] do like it's like so somebody does a go get against my stuff right here right is if they
[00:19:50] if they have a dependency on my thing are they also going to pull in my vendor tree
[00:19:56] and i think the answer is yes i think that the vendor tree would travel with it so you can see
[00:20:04] that this this also has a downside because you're now this is the reason i don't like i haven't
[00:20:09] liked you know carte blanche vendoring of everything the way go mod vendor has worked and
[00:20:14] it might be that this is is the thing that ultimately makes me decide to use a more precise
[00:20:19] version of vendoring or go back to using you know generic accounts for dynamic cicd builds without
[00:20:25] having vendoring at all which is we're going to get to there that's another major reason to use
[00:20:29] vendoring um but but this met this this part of vendoring uh comes with bloat it does it comes
[00:20:36] with bloat it's a minimal amount of bloat but it and it's but it's it's bloat right on the one hand
[00:20:43] it's it's good bloat because it gives you exactly the code that was in your project at a given point
[00:20:49] in time exactly the exact code is saved with your project so you can go look at it at any moment
[00:20:56] you can do audits against your own code base that would be really interested to see if hey how's it
[00:21:01] going tiny fa i would be really interesting to see if um auditors security auditors who are who are
[00:21:08] passing you know who are sending who are examining go stuff uh bypass the vendor directory because
[00:21:14] i imagine a lot of security audits would probably look into the vendor directory if they're if
[00:21:19] their security auditing a go module because they would want to ensure that the vendor dependencies
[00:21:24] uh which are also in the checksum files so i imagine you know go auditing would probably just
[00:21:29] be good to look at the checksum file and see if you're at the right version um assuming that the
[00:21:34] checksum file is in sync with anything that's in your vendor directory which according to everything
[00:21:38] i've been i've seen so far it is um so again like you get that you get all the code for better or
[00:21:46] worse it's in there right um so so that is the primary idea behind vendoring the primary idea
[00:21:54] behind vendoring is to save the code on which i have a dependency with the project for better or
[00:22:01] worse for all the reasons that i talked about so you always have a copy of the code no matter what
[00:22:06] happens if your dependencies go away if you're the people that own your packages your package
[00:22:10] dependencies die, if their GitHub repos blow up, you still have the code. And if the code was
[00:22:18] released under open source and that were to happen, you would then therefore have the option
[00:22:22] to take that vendor directory and do whatever you wanted to with it because open source. And that
[00:22:29] is, you know, all by itself is a reason to use GoVendoring. But there is another reason to use
[00:22:36] go vendoring related to github enterprise cloud migrations that have dependencies and this
[00:22:41] is huge this is so huge this is going to be our new direction uh within the company for our
[00:22:51] enterprise migrations to github enterprise cloud and and and i'm going to take a moment to to really
[00:22:58] talk about this okay so um when you the the most important take and i've done a lot of videos on
[00:23:06] this recently because this is a very important thing so in my rather large multinational
[00:23:10] corporation we are moving from github enterprise server which is effectively public when with
[00:23:17] regard to go because everything's public right it's all on a server it's just behind a vpn
[00:23:21] but as far as go is concerned everything's public and go the go module system was designed without
[00:23:29] question to use public modules everything else has been added on over time to make it work
[00:23:35] and you're going to see evidence of that all over go watch the videos i already said this but
[00:23:41] there's a video i did about the five things to consider to get around dependencies on private
[00:23:46] modules and go because it's not you're like swimming upstream there's like so many comments
[00:23:50] everywhere on the internet about swimming upstream when you're doing, when you're trying
[00:23:54] to use private modules, you can do it, but it's always against the grain. It's always feeling
[00:23:58] like it's a hack. It's always tacked on. It's always some extra thing. Enter go modules,
[00:24:03] go vendors, sorry, go mod vendor, go mod vendor. So, so let's, let's, let's do the math here.
[00:24:10] Okay. So what does go mod vendor fundamentally do? It gets rid of the necessity of having access
[00:24:19] to those external repos so so let's let's paint the picture here right you've got you've got your
[00:24:28] tool you got your internal tool and you have another library you want to break out some of
[00:24:32] your code into a centralized library um yeah so so so then you have a dependency on you have
[00:24:41] dependency on this internal library right well when you want to go enterprise server all of that
[00:24:45] stuff is public it's all public and you can break it out you don't have a problem right if you have
[00:24:51] a single project like i do klogin i have a single project klogin it has no dependencies on anything
[00:24:58] that's not a standard go thing and it's fine right it's totally fine the the go releaser just works
[00:25:06] because there's no dependencies on any private modules whatsoever right it just works and the
[00:25:11] go release works and it's able to use the github underscore token which lives for the duration of
[00:25:17] the github action when it's running and it only has access to that repo it's really great for
[00:25:21] making release artifacts and all kinds of stuff like that it's super easy to use it's already
[00:25:26] automatically there you don't have to create a personal access token and add it it's there
[00:25:30] already so if you are building a go project that has no external dependencies on private repos
[00:25:37] then you can get away with just using that you don't have to do the ssh setup and all the other
[00:25:43] stuff that i've done in other videos you don't have to do any of it you just just builds it just
[00:25:47] works with go releaser now if you as soon as you have a dependency on even one private repo you now
[00:25:55] have to make all of that stuff work right but go vendoring makes it so that you don't have any
[00:26:05] external dependencies on anything so i let that sink in for a second so so if you if you have
[00:26:15] um and the reason it works is because the bringing in the code into the vendor thing
[00:26:23] as a part of the pr process that bringing in of the code that is done by a user who already has
[00:26:32] access to all of those other external private things and it's actually pretty easy to build
[00:26:39] you know locally and just by setting go private like i did in another video
[00:26:44] and you can play with it with go go you know no proxy and go go no sum as well and those are all
[00:26:50] things you can go read about elsewhere the point is that because the vendoring action is a develop
[00:26:58] It's in the developer space and not the CICD process because it's something that a developer
[00:27:05] does.
[00:27:06] Like you have to do GoVendor.
[00:27:07] It's equivalent to copying all of those source files into your project and then submitting
[00:27:14] a PR for that to be an actual part of your project.
[00:27:16] You didn't write the code, but you brought it in as if you were writing the code.
[00:27:20] Because all of that happens by the developer, that happens way before CICD ever gets a piece
[00:27:29] of it.
[00:27:29] And so when CICD is invoked, as far as the GitHub action is concerned, every external
[00:27:37] dependency is now available within a single repo under the vendor directory.
[00:27:43] And that means that a GitHub token works.
[00:27:47] a github token works and you this same exact action that you reuse all the time for all your
[00:27:55] go projects now works for every single project every single go project you have in which you
[00:28:04] use go vendor so so by doing that you radically radically simplify the steps necessary to make
[00:28:15] this happen and if you have if you don't know what i'm talking about it's very basically instead
[00:28:21] of creating convoluted ssh and pat and and proxies and all these other things that are documented in
[00:28:29] the 45 to 60 minute video elsewhere instead of doing any of that and instead of wrangling with
[00:28:35] your github team to add a a different account or to add a or or justifying the addition of a read
[00:28:42] only pat on on an organization or or you know fighting with them or getting deployment keys
[00:28:48] god help you if you do that instead of any of that go mod vendor by doing go mod vendor you bypass
[00:28:56] all of that you don't have to talk to any of the teams responsible for setting up your organizations
[00:29:01] you don't have to justify a pseudo account generic id you don't have to deal with 180 day expiration
[00:29:08] day pad tokens you don't have any of that that all goes away there's no secondary you know vault
[00:29:15] storage for the primary secret key for the ssh that goes with the generic account so that you
[00:29:21] can just change that when it finally expires so you can force it or reissue it and then have you
[00:29:26] know the secret keys managed on it on the generic the the level of complexity and god help you if
[00:29:32] you feel like you have to have a github application id with an installation token
[00:29:37] just to do something that you could have done with go mod vendor so so by accepting the fact
[00:29:45] that you are bringing in all of the source code dependencies are no longer external dependencies
[00:29:51] because now they are effective internal dependencies that have been organized under
[00:29:56] the vendor directory they are external dependencies but they are explicitly managed external
[00:30:03] dependencies that are present and accountable under the vendor directory and and i'm trying
[00:30:09] to be as clear as i can about this but the takeaway of this video is that go mod vendor bypasses any
[00:30:17] problem you could ever have by having your project depend on one or more external private repos
[00:30:25] which github enterprise cloud forces every single git repo to become
[00:30:32] and and i that is a problem that's been presented by the by by go's assumption on public repos
[00:30:41] and if you ask me i mean you know i've watched other people who've said that they didn't want
[00:30:45] any solution that couldn't also be done by the user from the command line go mod vendor is the
[00:30:52] easiest of those solutions. If your primary criterion, if your primary requirement for this
[00:30:57] solution is that it should be usable by interactively by a developer, GoMod Vendor is
[00:31:03] the definition of easy to use by a developer. So get over your version for GoMod Vendor, in my
[00:31:11] opinion, and try it out and see if it saves you a lot of time, if it helps you bypass all the
[00:31:18] hassle by having, you know, private repo dependencies. And please, please, please stop
[00:31:24] making monorepos. That's a horrible idea.
