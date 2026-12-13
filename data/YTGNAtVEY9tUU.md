# Show Everything with helm get manifest

Shows how to use helm get manifest in Helm 3 to see the Kubernetes resource YAML that a deployed Helm release produced, using a JupyterHub setup on Minikube. Covers piping that output to kubectl get -f - to list the resources, why a snapshot helps separate chart changes from manual ones, and a bonus tip on getting a service URL with minikube service --url.

Ever want to see exactly what applying a Helm chart has done do your cluster? Use helm get manifest to see all the YAML as if it had been passed to kubectl apply -f FILE where the file is a huge YAML file with all the Kubernetes resource definitions combined.

You can even pipe to kubectl get -f - to see what you would see for each resource with kubectl get.

I really love this because it provides a way to see what changed by storing the output over time as you make changes to the Helm chart or need to distinguish what was changed by the Helm chart from other stuff you have changed to get the Helm chart to install in the first place (RBAC, etc.).

    #k8s #helm #tasks

Thanks sponsors, subs, and followers:

-   GitHub: https://github.com/sponsors/rwxrob
-   Twitch: https://www.twitch.tv/subs/rwxrob
-   Twitter: https://twitter.com/rwxrob
-   Discord: https://discord.com/invite/9wydZXY

See http://rwxrob.tv/schedule for scheduled streams.

[ZETID:20210915183940]
https://github.com/rwxrob/zet/tree/main/20210915183940

Chapters:
0:00 Why Helm's final output is confusing
0:58 Discovering helm get manifest
1:41 Reading the deployed resource YAML
3:34 Snapshots and separating chart changes
5:33 Piping the manifest to kubectl get
6:46 Bonus: getting a Minikube service URL
7:39 Recap and next step with dry run

`#helm #kubernetes #k8s #kubectl #minikube #jupyterhub`

## Category

Science & Technology

## Transcription

[00:00:00] All right. So again, I've been working on this JupyterHub Kubernetes thing. You can watch a
[00:00:04] different playlist on all that stuff. And a friend of ours in the Twitch stream, LBGDN,
[00:00:09] reminded me of some of the very basic things with Helm. And I'm just going to tell you right now,
[00:00:13] I'm rarely, really, really, really new to Helm. And I've been complaining about it. You can read
[00:00:18] in my Zuttlecast and my Zuttle's about me complaining about how bad Helm is. And one of
[00:00:23] the things that has bothered me the most about Helm, it's a very basic thing, is figuring out
[00:00:29] what ends up being the result of what you've been doing.
[00:00:32] So there's so many individual YAML files
[00:00:36] that are involved with Kubernetes.
[00:00:38] It's already confusing enough.
[00:00:39] And then you have the templates on top of that.
[00:00:40] And then once you make changes to your Helm chart
[00:00:43] and or to the base templates and everything,
[00:00:45] you end up with this kind of scenario
[00:00:47] where you don't really know what the artifacts are
[00:00:51] before they get deployed into your Kubernetes space.
[00:00:53] If you've been doing any of this at all
[00:00:55] for any amount of time, you know what I'm talking about.
[00:00:57] It gets really annoying.
[00:00:58] And so today, I was taught about, I learned about Helm Get Manifest, which had an equivalent
[00:01:06] in previous versions of Helm, Helm 2 versus 3.
[00:01:08] You want Helm 3, by the way.
[00:01:10] I wrote the migration, you dropped Tiller and a bunch of other things.
[00:01:13] So you definitely want Helm 3, you don't have it.
[00:01:15] But so here's the really awesome thing about it.
[00:01:18] So I was able to, let me see if I can find it again.
[00:01:23] I'm going to do another one.
[00:01:24] So I've been working on this JupyterHub stuff.
[00:01:26] k get um that k so helm helm uh get manifest is uh they get right yeah helm get manifest requires
[00:01:37] an argument and then you need the name course of your of your your release and it's it's called
[00:01:41] help so then look i mean look at this it has everything and the first time i was like reading
[00:01:46] through this i'm like wait a second this is this is not helm chart yaml in fact at first i started
[00:01:51] ripping on it because i was like i wish they would make the chart yaml at least separate and
[00:01:56] distinguished from, you know, the actual resource YAML, which can be confusing. And if I saw API
[00:02:02] version, I'm like, oh my God, because, you know, kind does that kind picked API version in sort of
[00:02:07] its YAML configuration files, even though it's the same confusing word as is used by all the
[00:02:11] Kubernetes reasons. They want it for consistency. I don't know why they just have it that way. So
[00:02:14] I'm like itemizing through this thing, reading through it. I'm like, this is pretty damn cool
[00:02:19] here. This has got, this has got all this stuff in it. Wait a minute. And I was like, jump back.
[00:02:24] That's a, that's a quote from Footloose, by the way, jump back.
[00:02:29] I need it.
[00:02:31] Somebody give me a clip.
[00:02:32] Somebody give me the jump back clip from, from Kevin Bacon.
[00:02:35] I got to put that in my clips list.
[00:02:36] So, so I'm, I'm reading through the YAML files here and I'm like, this is the actual
[00:02:42] resource YAML definitions, uh, that I've been running in Minikube.
[00:02:45] And so it's just pulling them down.
[00:02:46] And I've been looking for this for a long time because I've already got JupyterHub deployed
[00:02:49] to our dev cluster, but along the path, it would have been a lot nicer if I could have
[00:02:53] like, you know, previewed what the YAML was going to be before. And there's dry run and everything
[00:02:58] in Helm. So you can do that before you even apply it. But, you know, by putting it in Minicube or
[00:03:02] something like that, or even after you get it all working, you know, like, please, please, please,
[00:03:05] God, let me like take a snapshot of this so that I can know exactly what's ultimately going to end
[00:03:12] up in my cluster, all these different pieces, these moving parts, so that I know when I've hit
[00:03:19] that again, if I have to make a change later. Now, obviously, you can do that through, you know,
[00:03:23] putting your YAML files and templates and everything into source management,
[00:03:26] which you should do, or layering on your own overlays application of some kind
[00:03:30] when you make template changes if you have to.
[00:03:32] There's millions of ways of approaching that.
[00:03:34] But one of the most calm you down kind of moments is that
[00:03:39] I know exactly what the YAML is that's being deployed into my cluster.
[00:03:44] I know exactly what it was.
[00:03:46] So get manifest in Helm, it gives you the ability to take a snapshot in time
[00:03:53] of everything that has been deployed using that Helm thing.
[00:03:58] And here's another reason this is interesting.
[00:04:00] So in my particular case, I had to deploy something that has an Arbok cluster role
[00:04:05] and that was not included in the Helm chart or differently.
[00:04:10] We haven't decided whether I have to do another new cluster role.
[00:04:14] There's already a service account and everything in there.
[00:04:16] So I have to figure out what's going on there.
[00:04:18] Do I need a new one?
[00:04:19] Can I use the existing one?
[00:04:20] Blah, blah, blah.
[00:04:21] but but knowing what i have and what the helm chart has actually done what what it what it ended up
[00:04:26] doing after the whole thing is done has been run and it's in there what do i get and and that's
[00:04:31] what get manifest does so that's really all i have to say learn get manifest there's actually
[00:04:36] another little thing here i'll tell you about after we go through this so so this is all the
[00:04:39] yaml i don't think there's any secrets in here i hope not i mean it's all local so it doesn't matter
[00:04:43] but but um this is not work related it's just you know so we've got all these it shows me everything
[00:04:48] here the egress lines uh you know the pods like everything so so if for no other reason than for
[00:04:55] my education i can actually go through and see everything that was added by this helm chart
[00:05:01] after the fact by running it in midi cube or whatever and then running and get manifest and
[00:05:06] looking all this and if you actually want to see it in terms of not yaml files uh but if you wanted
[00:05:12] these are resource yaml files not chart yaml value files but if you if you wanted to go back
[00:05:17] in here and you wanted to see, oh God, that's gotta be a private key of some kind. Uh, values,
[00:05:22] oh no, that's not, it's a, it is opaque. Yeah. I'm not going to, I mean, it's, it doesn't matter.
[00:05:27] It's nothing, it's not public. So, but I still get freaked out by doing that. So, but, but here's
[00:05:33] the thing. So my friend here on Twitch as well said, yeah, you can, you can pass this to kubectl
[00:05:39] and, and do dash F, uh, get, you know, get dash F F, uh, dot. And then I'm sorry, dash, which reads
[00:05:46] standard in and then you get everything so now you know you have you have all of your resources are
[00:05:53] here so you can this is all the stuff you're used to seeing you know when you want to get summaries
[00:05:57] about about your items and stuff so you can pass it all in you can even snapshot that and you could
[00:06:03] take a moment in time view of everything that is on your system everything the helm chart did and
[00:06:08] the whole point of helm is to bring together lots of you know disparate parts and pieces and custom
[00:06:14] and standard and everything and put them all in one place. That's the benefit. That's the reason
[00:06:19] Helm is now a part of the 2022 certification exam. You have to know about this stuff and be
[00:06:25] able to interpret it. So being able to interpret this output is really important. It's really
[00:06:32] important to be able to understand what all that stuff's doing. But if you can't even see it because
[00:06:36] you didn't know about Helm Get Manifest, you'd be like I was before today. So maybe you can do
[00:06:42] home get manifest and you know you can you can look at all these amazing things while i'm at it
[00:06:46] one other little bonus uh this is something i did not know it's a minicube thing so i did a video on
[00:06:51] this but if you do minicube uh if you do you do minicube service uh dash dash url and then you
[00:06:59] give the name of your service you probably know those people are laughing at me look i'm new okay
[00:07:04] uh and this stuff's complicated look at that it didn't find it it didn't do it for default
[00:07:09] we're going to oh wait i forgot to put the namespace i forgot to put the namespace
[00:07:13] i don't know if that's going to work we're going to try yeah there it goes so there's the there's
[00:07:19] the url you have to open if you want to go get your go get your um go and you can actually do
[00:07:25] that and just open a web browser here i that's kind of a bonus oh but you know that's the actual
[00:07:29] url even though it's broken because i'm doing the single user spawn right now that's this but i'm
[00:07:34] able to debug it and then clearing site dash data don't don't don't worry don't worry about that i
[00:07:39] don't know why i even talked to you about that just remember get manifest so um get manifest is
[00:07:45] your friend if i can i find my notes again i'm a mess i'm a total mess so yeah home get manifest
[00:07:51] uh uh you can even pipe it uh pipe to uh uh get let's see k you know k get um dash f f and it'll
[00:08:03] show you to see what you would see for each k get resource. Anyway, use that. Love it. You'll
[00:08:18] have a good time. You'll be able to know what's happening. Now, the next step for me is to really
[00:08:24] nail down the dry run in advance so that I can see what it's going to do to my cluster before it
[00:08:29] does it, and Helm does have that. But the problem is that Helm is not the only thing involved. You're
[00:08:33] going to have service accounts, close row bindings, and other ingress stuff in configurations that
[00:08:38] might not fall within the Helm chart. So those aren't really within dry run. I like the idea of
[00:08:44] being able to see everything that was changed by the chart so I can distinguish what was changed by
[00:08:49] the chart from what was changed by me. Because there's going to be stuff in there that I'm going
[00:08:54] to have to change to make it work. So take that, go play with it, have fun with it. Talk to you later.
