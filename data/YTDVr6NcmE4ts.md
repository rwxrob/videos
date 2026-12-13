# 🤬 DO NOT USE KUBERNETES YAML GO CODE!

Explains why to use the standard go-yaml v3 package in Go instead of kubernetes-sigs/yaml, described as a permanent fork of the ghodss/yaml wrapper. Walks through the source and READMEs, including the copied go-yaml v2 and v3 code inside the Kubernetes library, and ends with sharp criticism of the Kubernetes codebase as an example of Go.

You have been warned.

Chapters:
0:00 Which Go YAML package to use
2:45 Kubernetes YAML is a wrapper and fork
9:51 Nonstandard vendoring of go-yaml code
11:26 Possible origins of the project drama
14:01 Why to stick with standard YAML v3
16:14 Criticism of the Kubernetes Go codebase

`#golang #kubernetes #yaml #gomodules #programming #opensource #rant #fail`

## Category

Science & Technology

## Transcription

[00:00:00] which YAML Go package, module, library should you use?
[00:00:09] I got this question yesterday.
[00:00:11] Somebody said, why are you using, and I quote,
[00:00:15] the out-of-date YAML v3 instead of using the Kubernetes YAML parser?
[00:00:25] So this video, hopefully it will be short,
[00:00:29] but i'm going to answer the question the reason i'm going to use i use yaml v3 is because it's
[00:00:35] the most modern it's the most well-established and it has the least amount of drama and that
[00:00:42] last one is kind of an interesting one uh because the drama actually exists between the kubernetes
[00:00:48] project and the yaml project so let's go into that so here i have the different code bases
[00:00:58] So right off the bat, you'll see the github.com slash go dash yaml, which by the way, this is not
[00:01:06] the name of the package. The package name is go pkg.in slash yaml.v3, which uses the original
[00:01:16] method of distinguishing between different versions of packages and modules in Go before
[00:01:25] modules were a thing so that's why it's there and but the but the definitive location for the source
[00:01:30] is go yaml slash yaml that's what we're looking at here uh when you look at the tag here um
[00:01:37] whoops let's go in here now you'll see okay so this is using you see how the branch is v3
[00:01:45] this is using the branching method of distinction that is recognized by go
[00:01:52] go modules are very hard to understand for a lot of beginners uh and veterans alike but this gives
[00:01:59] us kind of a place to look uh for for that um so what are we looking at we're looking at the source
[00:02:09] code for yaml v3 uh the animal package enables go programs to comfortably encode and decode yaml
[00:02:16] values it was originally developed by canonical and then picked up and for that reason you will
[00:02:24] see a lot of weirdness in here and that is for a different video i've done my own there's rwx rob
[00:02:33] slash yaml library to deal with other stuff here i'll make a separate video on that make sure you
[00:02:39] watched that video. But while I was working on that, I was asked why I wasn't using the other
[00:02:45] one. So in window three over here on Kubernetes, we have the source code for github.com slash
[00:02:52] kubernetes dash sigs slash thanks for the follow slash yaml. And the first thing you might notice
[00:03:00] just coming into this thing is that you have a go yaml.v3 and a go yaml.v2 like well what is up with
[00:03:12] that and if you open up the readme you'll see what's up um yaml marshalling and marshalling
[00:03:20] support for go here's the build status blah blah blah this is a wrapper this is very important
[00:03:27] information. This Kubernetes project, which is called Kubernetes SIGS, this is a sub-project,
[00:03:34] a special instance group for Kubernetes, that focuses on this particular thing, parsing YAML
[00:03:40] reliably for Kubernetes. This says, and as it says in the introduction, this is a wrapper around
[00:03:46] go-yaml, YAML designed to enable a, quote, better way of handling YAML when marshalling to and from
[00:03:53] structs. That statement about it being a better way is the reason that there is drama between the
[00:04:03] Kubernetes project and the YAML project. And we'll get to that. So in short, this library first
[00:04:09] converts YAML to JSON using GoYAML and then uses JSON-Marshall and non-Marshall to convert it.
[00:04:14] okay so this there's a lot of problems with this because this introduction this this is extremely
[00:04:24] confusing my friends and in fact it took me quite a while to undo it when i went to the website and
[00:04:29] let's do that now when i went to the website where you get hub github github github all right let's
[00:04:37] do this uh github.com slash could was it sigs something
[00:04:44] kubernetes sigs okay kubernetes sigs there it is when i when you first go out to the website for
[00:04:54] this project you'll immediately notice that it is forked from god's yaml which is by the way
[00:05:01] a really awesome package but it is not a base yaml parser this thing has a dependency itself
[00:05:12] on the underlying yaml v3 and and this is kind of hard for beginners to figure out how to navigate
[00:05:20] it if i were to draw a map which i'm not but if i were i tell you what let's do let's do it let's
[00:05:29] air draw well air draw it okay so so over here you have the kubernetes project right and over here
[00:05:35] you have well sort of way up here you have the yaml v3 project which is an extension of the yaml
[00:05:42] v2 project which originally came from canonical okay and then after that you have the gods project
[00:05:48] the one the one that you just saw that it was forked from and this is extremely misleading
[00:05:53] if you're looking at the kubernetes project you're like oh this project is a fork of gods
[00:06:01] slash yaml that is actually true it's also consistent with the introduction
[00:06:07] which is extremely hard to understand because let's read it again this is wrong
[00:06:15] okay um this introduction here it is this is okay i i take it back i take it back here it
[00:06:24] is right here kubernetes yaml is a permanent fork of the god's yaml project which is an encapsulation
[00:06:34] around this project so what is unclear in fact this just confused me while making this video
[00:06:40] even now is like what the hell is this thing what the hell am i looking at kubernetes sigs yaml
[00:06:48] should i use it number one is the first question but before i even ask that answer that question
[00:06:54] i have to know what the hell it is well i'll tell you what it's not kubernetes-yaml is not
[00:07:01] an original project as it says right there kubernetes-yaml is a permanent
[00:07:08] fork that by the way is not very well maintained it has not been kept up to date i happen to know
[00:07:15] and it is a fork of a project that was designed if you can go look at it to wrap
[00:07:24] the actual yaml project this is so important right here all right so it is wrapping the official
[00:07:34] yaml parser which is yaml v3 the one that i have been using and then i have been modifying and not
[00:07:40] modifying but you know adding helpers for so so let me just i have to come back to this because
[00:07:46] the statement was rather in my face the other day and they said and i and again i quote why are you
[00:07:54] using an outdated YAML module for your helper. And as you can see now, I am not. I am using
[00:08:07] the standard YAML package and module from which these others have diverted or that they have
[00:08:16] wrapped. In fact, to use the exact language of the package, this is a wrapper around YAML
[00:08:24] v3 designed to enable a better way of handling yaml when marshalling to and from structs
[00:08:30] most importantly allowing the use of the json tags so you don't have to have yaml and json tags and
[00:08:37] that is kind of convenient but it is a wrapper it is an extension of what i agree that they would
[00:08:45] probably agree is the standard which is go dash yaml yaml in other words go pkg
[00:08:53] here's how you do the import uh so here the one from canonical okay which is by the way and it's
[00:08:59] not even original it's an extension uh it's a it's an implement a go implementation of a c
[00:09:05] library that was generated that is a lot of history but but i think the important part
[00:09:11] for the takeaway from this here we are looking at the at the super kubernetes one again is that the
[00:09:16] standard that is used for kubernetes is a fork of a wrapper for the actual yaml module this standard
[00:09:27] module so i want to just i'm going to say it again i can't get tired of saying this
[00:09:33] the kubernetes project has decided to use a module that is two dependencies away from the standard
[00:09:42] and on top of that add a third problem divergence by not maintaining its vendor copy of it and by
[00:09:51] the way since we're on the topic of vendors do you notice something interesting here again this is the
[00:09:58] kubernetes version let's let's look at some other problems with it the first look at this 1.12
[00:10:07] right 1.12 and if you were looking at this you'd be like does this even use go yaml
[00:10:15] you're like well not according to the requirement here you know why because they
[00:10:22] vendored it incorrectly that's not fair they've entered it in a way that you would do in 1.12
[00:10:30] they did not have a vendor directory right in 2024 if you are not doing go mod vendor to
[00:10:37] vendor your stuff you're doing it wrong go mod vendor creates what is now become a standard
[00:10:45] the standard being thou shalt put all your vendor stuff in the vendor directory all the go tooling
[00:10:52] notices this and it's now no longer it's no longer a thing so so you would have no way to know
[00:11:00] that GoYAML v3 and v2 are actually being vendored,
[00:11:04] vendoring being the inclusion of something.
[00:11:06] And there they are.
[00:11:08] They are included.
[00:11:09] They are vendored.
[00:11:10] And, you know, they're not even doing it in a standard way.
[00:11:16] So, you know, if there's one thing you can conclude here,
[00:11:20] the Kubernetes project is way, way behind.
[00:11:23] And they have no intention of keeping up.
[00:11:26] And that leads into the drama.
[00:11:29] And I don't know all the details.
[00:11:32] I honestly can't even remember where I read it.
[00:11:35] So I'm just telling you that straight up.
[00:11:36] But as I remember, and this was a long time ago,
[00:11:41] as I remember, the Kubernetes project had,
[00:11:45] there was a breaking change made by the YAML team
[00:11:49] in a non-breaking version of YAML.
[00:11:54] I think it was V2.
[00:11:57] And they changed the number of spaces in the indentation.
[00:11:59] I believe that was it.
[00:12:00] And it broke.
[00:12:02] It actually broke the Kubernetes project.
[00:12:04] And they got mad.
[00:12:07] And you can probably find the issue out there.
[00:12:10] And they went ahead and they redid it.
[00:12:14] They brought it.
[00:12:15] They actually reverted the change.
[00:12:17] It's very rare that they did that.
[00:12:19] And I don't know what they did with the version numbers or something like that.
[00:12:22] But as far as I know, and again, don't quote me on this.
[00:12:25] I believe that was the source of the drama
[00:12:28] that caused things like this to be written
[00:12:32] in the readme of the Kubernetes YAML project,
[00:12:35] the decision to permanently fork this other project,
[00:12:41] which, you know, it's kind of interesting.
[00:12:44] It didn't just permanently fork this project.
[00:12:47] It also permanently forked GoYAML v3 and GoYAML v2.
[00:12:51] So think about that for a second.
[00:12:54] you don't even know what is so it's you would never know that you would have to really really
[00:12:58] dig to understand what is actually going on in this kubernetes project with regard to yaml
[00:13:04] because you're like down here i'll say what's up with this go yaml thing you know this is a
[00:13:08] permanent fork of this but that means it must be also a permanent fork of this right and you would
[00:13:12] there is no mention of that but by finding it by looking at it over here and then looking at the
[00:13:17] build scripts you can figure out that that's what they're doing they're building from a not this
[00:13:22] isn't in a submodule either this isn't a git submodule this is just a random directory that's
[00:13:28] been copied that contains all of the source at some random point in time which shall not be known
[00:13:35] we do not know what time when which version this is we have no idea there we go this package is a
[00:13:44] fork of the go yammer is intended solely for consumption by kubernetes in this work we plan
[00:13:49] to support only critical changes required
[00:13:51] for Kubernetes, such as small bug fixes and
[00:13:52] regressions. Larger
[00:13:54] general purpose feature requests should be made
[00:13:56] upstream to the GoYaml project. We will reject
[00:13:59] any such changes for this fork unless we are
[00:14:00] pulling them from upstream.
[00:14:01] Now, let's come back
[00:14:04] to the question, I'm sorry,
[00:14:06] the statement that was made at me
[00:14:08] while I was doing my thing.
[00:14:10] The statement was,
[00:14:12] why would you use the out-of-date
[00:14:15] non-Kubernetes version when there's
[00:14:16] a much more recent version
[00:14:18] does this look recent to you the only time anybody would even make that statement would be if they
[00:14:27] had not read the readmes from this package so yeah i'm a little bit ranty there because right
[00:14:33] there it tells you the very reason i would never look at this thing ever and neither should you
[00:14:38] this package this random copied code from the project that had we don't even know what version
[00:14:47] it is is based on the fork 3.0.1 which i guarantee you is no longer accurate
[00:14:52] and they have only been making individual bug fixes and regressions which you cannot know
[00:14:59] without looking it up in the commit history of this project that means that they have decided
[00:15:05] to fork for whatever reason because they do not want to deal with the changes of the other project
[00:15:11] and that is their prerogative but why on earth would i ever build a dependency on a project that
[00:15:20] has decided willfully to fork the standard project for yaml and also say we have no intention of
[00:15:30] ever updating except for the changes we want why would i ever want to use that in any project that
[00:15:35] ibuild that ever uses yaml unless i agreed with the kubernetes team that the yaml team doesn't
[00:15:41] know what they're doing because that's the implied statement here the implied statement is we don't
[00:15:46] like the yaml project so we're going to fork it and go we're going to you know fork you
[00:15:51] we're going to go do our own thing so the answer to why i am using the standard yaml project is
[00:16:01] because i want my code to be standard i want it to have upstream changes to the official yaml v3
[00:16:08] project which is overwhelmingly used as a dependency in every project on the planet
[00:16:14] besides kubernetes and i'm going to take this moment to say what i have said many times
[00:16:20] kubernetes code is it is the worst code i have ever seen for any major project and go
[00:16:29] sorry do not look at kubernetes as a way to write go it is one of the worst projects ever you want a
[00:16:39] lot of good projects ask me i'll tell you there's kind there's uh argocd is a phenomenal project
[00:16:45] there is a go releaser there are so many awesome awesome go projects to learn how to write go code
[00:16:52] well the kubernetes code base is not it in fact run screaming from the kubernetes code base it is
[00:17:00] horrible it's one of the most horrible go code bases i've ever seen in my entire life
[00:17:05] so for the go project for the for the kubernetes project to say oh we know better than the yaml
[00:17:10] project well i don't trust them at all they've already destroyed their reputation just by the
[00:17:16] code they released it's absolute and and i can't believe the whole world is dependent on it honestly
[00:17:21] of God. I really can't. That's probably a good place for me to stop. Talk to you later.
