# 🔥 Adding af and if to Perl NeoVim TreeSitter

A long co-working stream that works on af and if function text objects for Perl in Neovim Treesitter, including troubleshooting the configuration and queries, then submitting a pull request that adds the Perl af query to the text objects plugin and fixing its CI checks. It also covers writing Perl code that tells Slurm jobs from PBS jobs and starting a prove test for it, with side discussions about Neovim compatibility, container debugging and tech careers.

Just me at work streaming the parts I can and talking about the parts I can't. A lot of keyboard ASMR, lol.

Chapters:
0:00 Stream setup and workday interruptions
13:35 Writing Perl with linters and fixers
24:31 First try at Treesitter text objects
41:50 Inspecting the Perl syntax tree
47:26 Debugging the af and if mappings
1:09:57 Bonzai completers directory tangent
1:18:07 Tracking down the broken Perl query
1:35:42 Visual mode, filters, and gc commenting
1:53:49 Career talk on leading and staying challenged
1:57:19 Troubleshooting the Treesitter plugin setup
2:21:13 A Perl-only workaround and Neovim frustrations
2:27:11 Detecting Slurm or PBS batch mode
2:44:03 Inferring job type from job IDs
2:51:45 Testing the Perl module with prove
2:56:41 Paste toggle removal and backward compatibility
3:12:00 Updating Treesitter config for Neovim 0.11
3:18:57 Checking Bash support and the custom Perl query
3:25:50 Struggling with the inner function capture
3:34:38 Forking the plugin and creating a branch
3:41:39 Submitting the pull request
3:49:02 Fixing failed lint and docs checks
4:02:19 Using the fork and merging the fix into it
4:10:41 Back to work and a testing blocker
4:29:47 Waiting on others to debug the blocker
4:40:14 Core dumps and Apptainer container failures
4:53:35 Tech salaries, layoffs, and hiring
5:19:29 Slurm home lab, accounting, and MariaDB
5:33:39 Back from break: Proxmox and the clip project

`#neovim #perl #treesitter #vim #opensource #slurm #linux #coworking #hpcml #livestream`

## Category

Science & Technology

## Transcription

[00:00:00] So no drop frames, for example, for sure.
[00:00:30] All right.
[00:00:51] yeah
[00:00:56] I assume you guys are back
[00:01:00] I don't know
[00:01:00] it looks like there's no drop frames
[00:01:02] so
[00:01:04] I'm going to turn my sound notifications on
[00:01:08] because
[00:01:09] I'm missing
[00:01:13] stuff
[00:01:14] from family
[00:01:15] it's the hardest part about working
[00:01:17] during the day
[00:01:18] is the day is full of interruptions so a lot of the work i have to do is focused work
[00:01:23] so i have always worked with my employer to make sure that they're okay with me
[00:01:32] doing chores or whatever during the day and then at night i'll i'll use really focused time to get
[00:01:37] stuff done when i need to when there's no interruptions there's no like random callers
[00:01:42] there's no you know people are asleep and stuff i i do really good work in the early morning hours
[00:01:46] isn't really late so I actually lately I've been coding at night but I might end up doing
[00:01:52] some work stuff if I need to uh so that's what's up um yeah
[00:02:16] There we go.
[00:02:25] I'm with some fishies up.
[00:02:38] Well, I contemplate a few things.
[00:02:41] I still need to figure out the slurm issue.
[00:02:46] Just trying to figure it out.
[00:02:47] Yeah, I'm helping my kid build a computer.
[00:03:07] I'm not doing the helping, but I'm financially helping.
[00:03:12] Sending money to build a gaming rig.
[00:03:16] Lots of stuff going on during the day.
[00:03:23] Great stuff.
[00:03:24] I recently learned that my yoga training is happy with me doing it remotely.
[00:03:38] So I can continue doing it even though I'm from another, I'm doing it from another, another state, which is really good because I was afraid of trying to cram that in and get that done before I move in September.
[00:04:01] I have a meeting in an hour for PR review, which does not look fun, but that's to be done.
[00:04:14] Am I done, man, Brave?
[00:04:17] I'm better than before.
[00:04:18] I've had a little bit of internet problems today.
[00:04:21] Yeah, we're getting random drop frames.
[00:04:24] It's pretty sucky.
[00:04:27] I think it has something to do with my cable getting, or my computer getting, there we go, more drops.
[00:04:33] Lots and lots of drop frames.
[00:04:38] Yep.
[00:04:39] I rebooted the computer, my internet's fine, I'm hardwired into it.
[00:04:47] I do not know what the problem is, but it's really annoying.
[00:04:54] In fact, I need to report it to my boss, my renter people, if that, if it continues.
[00:05:00] If I get more than four to drop frames on this stream, I'm going to definitely report
[00:05:05] it, but I'm not sure why it's happening.
[00:05:08] It might not be using the cable, actually.
[00:05:15] Yeah.
[00:05:24] Thank you.
[00:05:54] yeah we have we had issues with private repos in our new harbor we're trying to track that
[00:06:11] down right now hey okrolo how you doing oh trollo troyo is that right troyo good to see you it's
[00:06:23] familiar base um so yeah uh
[00:06:33] right i'm kind of uncomfortable because we we've got this outage and not out as we have
[00:06:42] this thing blocking us and i feel like not enough people are working on it
[00:06:53] Thank you.
[00:07:23] All right, so.
[00:07:53] i'm having a hard time establishing what's the most important thing to do right now
[00:07:56] because this testing is blocking us from big stuff and nobody can do the testing
[00:08:01] because the key people that are doing the testing are not available so i feel nervous because i
[00:08:07] should be i should be working on that but i also have other you know jira stories that i need to
[00:08:15] deliver on so this this is that this is the problem with operations and systems development
[00:08:21] managing your work, right? Because you cross over to operations somewhat. So the
[00:08:27] operational responsibilities you have get in the way of the coding and
[00:08:37] delivering. And that's so you can't, it's really hard because you've got to, you
[00:08:45] got to decide what's the more important thing, right? Like we need to, I need to
[00:08:48] deliver on this story which means write a bunch of code or i have to uh you know get this other
[00:08:54] system back up and running what one's more important so living you know on the fence
[00:08:58] between operations and applications in the sysde devops world is a little annoying because of that
[00:09:04] because you can't i can't really focus if i if i super focus on a thing you know yeah combining
[00:09:14] it rolls all over the place yeah it just makes it impossible to think and then if you try to
[00:09:17] live stream during the whole thing forget it if you're if you're an ADD like me
[00:09:22] whatever I don't know if I am I'm just saying
[00:09:36] i i mean i don't know and we have people out too which is hard because then we got a support
[00:09:49] question you know so customer support stuff coming in i'm not on the call that you know
[00:09:55] there's been stuff coming in so you know when it comes time to review the stories you're still
[00:10:03] gonna ask why aren't your stories done for the sprint so no matter what I'm gonna have to answer
[00:10:07] for that so I might as well just this is this is where you know kind of being an asshole not really
[00:10:13] but you know kind of being an asshole kind of comes in is it's like uh you know it's kind of
[00:10:20] like it's kind of like time to push back and say no I'm working on this other thing it's higher
[00:10:23] priority you know sucks to be you you get help somewhere else but but you know that's not the
[00:10:31] to do it especially if you're a senior engineer and in my review that i was they was just posted
[00:10:36] it said that as a senior engineer my job is not so much to have my hands dirty in the in the tech
[00:10:40] but to direct the tech to direct what's happening and to save time by telling people to not do this
[00:10:45] and do that instead that was directly put in my performance review so i need to start doing that
[00:10:53] more and to be nicer about it that was my opportunity i mean i'm paraphrasing i'm paraphrasing
[00:11:02] the words of the best manager in the world i have the best manager ever she's so great i love her
[00:11:09] so much i legit love her she's really cool all right so i'm going to dive into the code which
[00:11:18] means there are a couple there's a couple of atomic functions that I can write in Perl that
[00:11:24] you guys can kind of see there's no there's no corporate secrets here or anything this is not
[00:11:30] I would never put anything like that out here um so I'm gonna work through some algorithms just
[00:11:40] publicly and then stick them back in some parsing algorithms and things uh so yeah
[00:11:48] Um, actually, let me ask, there's a PR outstanding that I need to go look at that PR is a pull
[00:12:11] request or some software to be changed, got way too many tabs open.
[00:12:41] Oh, I remember.
[00:13:05] I remember...
[00:13:35] all right let's just write a little bit of pearl this is kind of like uh you know just
[00:13:42] just not important pearl i don't even know where to put it
[00:13:45] put in my lab or my scratch
[00:13:50] i should probably make any repo called scratch that's what my lab repo actually is
[00:14:02] it's just a bunch of random um
[00:14:05] i should probably not even have it be public
[00:14:22] this is just a bunch of just a place to just it's kind of like a scratch pad
[00:14:32] I'll just write different bits of code in an experiment.
[00:14:35] I'm going to put one for Perl, whoops.
[00:14:40] And I'm going to make a function
[00:14:50] match.pm.
[00:15:20] Damn it.
[00:15:50] Good ol' data dumper.
[00:16:13] I could probably...
[00:16:17] I could probably Vibeco this.
[00:16:19] Where's Chloe?
[00:16:47] Good old Pearl Exporter.
[00:17:17] Five, three, four, one.
[00:17:21] Proline installed.
[00:17:35] Bullshit.
[00:17:38] Five, three, four.
[00:17:47] uh ours is much older than that
[00:17:56] the truth is anything older than uh that five three four is a good one
[00:18:11] that's someone that comes on max by default so i'm going to keep it
[00:18:16] on both machines you don't need anything bigger than 5.3 actually for this
[00:18:23] do i have a pearl fixer on here
[00:18:35] i do yay me i need to get that at work i don't have that at work and i'm writing all my pearl
[00:18:44] could it work sheesh i gotta show you this yeah i have pearl tidy um
[00:18:54] i have pearl pro critic and pearl for linters
[00:18:59] and then i have pixers is pro tidy so anytime i save it it adds those things cool huh
[00:19:11] all right so got a preamble here
[00:19:14] and she didn't write me a stub
[00:19:21] she didn't oh wait she put it in the begin block no it doesn't go there chloe please god
[00:19:35] yeah god damn it how can i get
[00:19:41] you guys people sit on pearl all the time i gotta tell you it is a great language
[00:19:52] it is the best shell scripting language there is hands down
[00:19:57] better than awk replacement
[00:20:17] which things you think dab's probably a local acronym
[00:20:47] Thank you.
[00:21:17] Um.
[00:21:47] Is that anything up to read?
[00:22:01] How about that?
[00:22:04] Is that better?
[00:22:05] Ah!
[00:22:17] I turned my notifications back on.
[00:22:19] Yeah.
[00:22:21] All right.
[00:22:22] Anyway.
[00:22:26] So.
[00:22:31] In fact, CD, your cursor is inside a Go function.
[00:22:37] I know that.
[00:22:38] I know that.
[00:22:39] You don't have to tell me what it is.
[00:22:40] The APIP pattern you mentioned is the same idea,
[00:22:43] but for paragraphs, yes, I know.
[00:22:44] I know all about it.
[00:22:46] Minimal BIM plug-in set up with vimplug and reload and plugins open a
[00:22:53] profile, bam.bimplug. We tried this. It doesn't work. If your first subject
[00:22:59] server or generic function matcher is blanky, then the language specific syntax
[00:23:02] based better instead of then and the basic BIM text object function route is the
[00:23:05] center point around uh
[00:23:10] im text obj user doesn't work
[00:23:17] i don't know why it doesn't work for me but i really want it to work
[00:23:23] i'm actually worth it's worth spending work time to get it set up
[00:23:26] tree setter i'm pretty sure it takes way too much
[00:23:32] If you're using the most reliable approach now, it treats your text objects.
[00:23:35] This works great for GoPro on Python.
[00:23:37] I don't know about this, man.
[00:23:42] I wonder if the Lua one is faster.
[00:24:02] that's going to be loud to you because it's like the phone is like right by the mic
[00:24:12] let's probably put my mic up here
[00:24:17] how's that is that better less clickety clack on my glasses i look weird about well
[00:24:31] So I'm going to spend two seconds trying this.
[00:24:39] If it doesn't work, I'm going back.
[00:24:40] Let's see, we already have TreeSitter.
[00:24:51] Then configure, install the plugin.
[00:25:01] Key maps, yeah.
[00:25:03] Wait, what?
[00:25:31] and then she said it was already installed
[00:25:41] did I not save it
[00:25:45] why isn't it picking it up
[00:26:01] Facing your text objects.
[00:26:04] There it goes.
[00:26:15] Do you have to have the configuring in the web?
[00:26:18] I guess you must.
[00:26:19] GoPro and bash, that's all I'm coding.
[00:26:21] JavaScript probably.
[00:26:29] This will follow-up every time.
[00:26:31] Wait, what?
[00:26:33] Bullshit.
[00:26:39] That doesn't...
[00:26:46] It only pulls the stuff inside that thing.
[00:26:48] I don't want that.
[00:26:50] I want bigger than that.
[00:26:51] Function block between that.
[00:26:54] I don't want that.
[00:26:58] I mean, it's nice, but it doesn't get the function argument signature, which is kind of part of the point.
[00:27:02] If you know I'm saying, know what I'm saying, know what I'm saying.
[00:27:28] oh god
[00:27:31] the worst part about sitting here and working is i have to sit
[00:27:39] it's hard i can't recover i like laying down and working that's right i can do it without
[00:27:48] falling asleep i can i don't fall asleep when i do it i don't i promise
[00:27:54] I promise
[00:27:57] there
[00:28:02] now you can go
[00:28:04] here
[00:28:06] I can see what you're saying
[00:28:12] sort of
[00:28:13] there
[00:28:15] get a bouncy ball
[00:28:18] here I can put you
[00:28:22] where can I put you
[00:28:23] How about right there?
[00:28:24] How about I put you right?
[00:28:31] Right.
[00:28:33] Wait.
[00:28:34] Wait.
[00:28:36] Why are you no turn?
[00:28:38] Okay, how about that right there?
[00:28:41] How's that?
[00:28:45] I don't know what.
[00:28:49] Bouncy ball just makes you, like, even more tired.
[00:28:53] hold the trigger on a standing desk i have a standing desk i had one i had one it goes up
[00:29:01] and down i used to dance and code at the same time it was awesome yeah um
[00:29:10] lazy 10k today trainer nice
[00:29:15] no good time the bike fit is off yeah i know exactly what that feels like
[00:29:23] i need my copy thing you know what i have it i found it the other day it goes right here
[00:29:33] the problem is this table is smaller than the other standing desk table i had which
[00:29:37] had a lot more room to spread out shit like copying plates and you know stuff
[00:29:44] i just have nowhere to put my copy i need to put it like here because i have to have
[00:29:52] two computers that's kind of the problem what i really need to do is elevate oh that's what i'm
[00:30:01] going to do i'm going to elevate this uh this television up and then i can put my other stuff
[00:30:07] under it it'll work really well all right so i'm going to try this really quickly on the stuff
[00:30:17] SendLua. If it doesn't work, I'm going to give it up.
[00:30:19] Init. I forgot where
[00:30:27] it even is.
[00:30:28] NeoVim.init.lua
[00:30:31] Where does it go? Is it anywhere?
[00:30:47] let's see if that works
[00:30:59] wait what
[00:31:08] she's here for Pearl
[00:31:11] has been installed
[00:31:12] yay
[00:31:12] does not work
[00:31:16] it does not work
[00:31:19] and it's like yet another thing that doesn't work
[00:31:30] am I making a signal group?
[00:31:33] I don't know
[00:31:35] I mean given the fact that I'm going to be live streaming so much
[00:31:46] i i don't know i i don't know give me some let's give that some thought i
[00:31:53] if you if you have questions right now i mean the github place is the best place to put stuff
[00:31:57] i guess signal can be done anonymously though so
[00:32:00] that pisses me off i did all that and none of it worked now i have to undo it all
[00:32:08] yeah that does anger me i hate wasting my time on bullshit
[00:32:15] Um, I don't not want to do it.
[00:32:31] It's just, you know.
[00:32:45] i feel like it's going to be another thing that's going to be ringing all the time
[00:32:53] this drives me nuts i'm so used to doing this and go and bash and i mean go and i'm like super
[00:33:02] annoyed i'll actually i want to write it maybe not now but i want to write it
[00:33:12] I wish I had a way to know when someone asks me to go to a meeting or something.
[00:33:42] Why is it so slow?
[00:34:12] okay we didn't get too many drop packets but they're doing the slurm testing they're trying
[00:34:19] to do the debugging and i'm not on it i mean that's fine i have other things to work on
[00:34:31] okay they didn't i mean they have been inviting me to the party i've been like
[00:34:39] i think they know i don't know that they're just not they're not doing it to be mean or anything
[00:34:46] they're just they're just really busy and they don't want to get slowed down because
[00:34:50] they're trying to get it to work
[00:34:51] it almost makes me i'm not even kidding it almost makes me want to accelerate
[00:35:00] installing slurm and see if i can actually rephrase the problem but i in order to do that
[00:35:03] i have to install pbs and that's not happening i i originally i was going to put pbs in my
[00:35:09] in my in my lab so I could do that this kind of testing and I still might do
[00:35:19] that but it's more important that I get slurm running and then figure out how to
[00:35:23] do the api integration with slurm directly
[00:35:26] in fact that's something that's something I can fully work on and and
[00:35:32] write on online here in my own lab and then and run the test and get it working
[00:35:38] working and test job submissions for the API or through a API that's similar to our API it would
[00:35:45] if I did it online here it would be my own version of it um which I want to do anyway there's like a
[00:35:52] lot of a lot of divergences I would I would use for example we're using gin right now and I don't
[00:35:58] think I would use gin I would do a different I would do a different API library uh for job
[00:36:03] submission. Who knows? We might end up coming with an open source product that we could actually use
[00:36:06] to do high-performance machinery job submissions through Kubernetes
[00:36:12] to Slurm. I'm sorry, hosting the microservice for the submission for the API in Kubernetes
[00:36:22] and then have that submission go to the Slurm platform. So that's actually the kind of thing
[00:36:30] i would be working on um pro has no built-in function interact or support for any of them
[00:36:35] no shit uh while go does the plug-in plugins built-in language table pearl is listed
[00:36:42] let's show no built-in text object coverage
[00:36:47] you know own a pearl query to your own motion that's what i want to do also the text object
[00:36:54] plugin itself says put all those functions objects come from text objects the same queries
[00:36:58] can be extended over in per language in other words pearl you need to define them yourself
[00:37:01] yeah that's the problem is that pro has no sense of text objects
[00:37:06] pro subs are officially sub constructs so the cleanest way to route is the pro specific text
[00:37:11] objects uh and then queries pro text i put this in blah 17 definition outer function scm and with
[00:37:23] normal mappings wait what oh we have a meeting coming up that's a pr review
[00:37:29] uh i don't know if i need to go to the pr review meeting i need to write code ah
[00:37:38] these are all mappings
[00:37:43] i should have everything used to know that beings
[00:37:52] recurrent mv we're going to be tree setup functions set up in router that's what we
[00:37:58] just did it didn't work uh that is the right new event trees are away but because the plugin
[00:38:04] explicitly supports custom captures via per language text object scm files oh
[00:38:10] we didn't have the the text logic scm files
[00:38:18] yeah i wonder okay this is we're trying i'm gonna do this really quick how long do i have
[00:38:22] how long do i have
[00:38:25] 15 minutes all right let's do this um
[00:38:32] yeah this day is coming close to an end and we're gonna have to report on our stuff and we don't
[00:38:40] have a lot of stuff done so looks like i know what i'm gonna be doing today um
[00:38:48] so i'm gonna get the tree search work first super unimportant but i'm gonna do it anyway i don't give
[00:38:54] a shit uh because it'll make me faster and i want to write a bunch of other pro for other reasons
[00:39:04] like no one says that in 2026 i do and it's not just because i'm old it's because it's the best
[00:39:09] tool for the jobs i swear to god rapid rapid scripting oh my god well these days that's not
[00:39:17] true because ai i mean you could probably write the same thing and say how about write a script
[00:39:24] that does this i want this and then put it in bash and be done and it would do some convoluted
[00:39:28] crazy ass bash but it would run anywhere but it does kind of change everything doesn't it because
[00:39:35] you don't really care what this in the code you just want it to work especially in your dot files
[00:39:37] your dot files it could be full of shit nobody cares you know people don't care
[00:39:43] so
[00:39:45] so there
[00:39:49] oopsie daisy
[00:40:02] I have no idea what this is
[00:40:05] I'm doing anyway
[00:40:13] You see that trick?
[00:40:35] That was a cool trick, right?
[00:40:42] Invalid node type, save and block.
[00:40:44] And you know who knows about this stuff, I guess.
[00:40:50] Getting invalid, invalid node type.
[00:41:11] Browsing the official docs.
[00:41:12] Uh-oh, what's that?
[00:41:18] You can't see my screen, can you?
[00:41:23] Good.
[00:41:24] It's going to rain.
[00:41:27] Oh, our snow's almost gone.
[00:41:29] Yep, there it means the query's name is blah, blah, blah.
[00:41:36] ASL ProParser does not actually produce the tree.
[00:41:39] user queries, no names, you have parsers, no objects exactly, otherwise you would get
[00:41:43] invalid. So my earliest one I guess was too hand-wavy for a photo. No shit. On a profile,
[00:41:50] do this. Let the cursor inside inspect tree. Yes, that's what we want. That's what I thought
[00:41:57] it was, but I thought it already knew. All right, we're going to do inspect tree. I'm
[00:42:08] syntax tree we are inside of a sublet routine decoration statement
[00:42:14] and an expression statement
[00:42:29] Subroutine, I'm so lame, I cannot remember.
[00:42:36] Subroutine declaration statement, I'll just grab it.
[00:42:42] And a statement block.
[00:42:54] I think it's just, I don't know, let's go see.
[00:43:00] Inspect tree.
[00:43:04] Subject expression statement, comment, comment, expression statement, use statement, package statement, expression statement.
[00:43:22] this is the um ast abstract syntax tree parsed god it makes me miss parsers i miss pegan
[00:43:31] i do i miss pegan it was so much fun to work on that um what now friends what now friends
[00:43:44] we should do
[00:43:47] name, bear word, body block
[00:43:52] oh my god
[00:43:59] oh my god, it highlights this, oh my god
[00:44:02] this is NeoBim thing, it's super awesome
[00:44:04] it shows you exactly the thing that got parsed
[00:44:08] that is awesome
[00:44:11] that is so awesome
[00:44:14] um expression statement assignment statement
[00:44:20] how about this
[00:44:24] how about the bank and block oh that what's that what's that
[00:44:30] called that's just called a block
[00:44:33] a phaser statement what the hell
[00:44:38] never seen that before
[00:44:41] what's the phaser statement
[00:44:44] this could be the beginning
[00:44:47] of a new love affair
[00:44:48] with NeoVim
[00:44:50] I mean it
[00:44:54] I can't believe I'm saying that
[00:44:57] but it is so true
[00:44:58] I love NeoVim
[00:45:01] NeoVim I love you
[00:45:02] wait is my meeting starting
[00:45:05] my meeting starting in 7 minutes
[00:45:06] then i can come back and play some more play with my friends some more
[00:45:11] i'm putting my watch on to remind me what time it is you know i have like four clocks in my face
[00:45:18] because i forget because i'm super easy to forget um people
[00:45:24] what's the inner oh block block is what it is right
[00:45:36] inspect tree yeah it's a block bare word block
[00:45:44] it's just is it just body oh is it body or is it block
[00:45:50] which one's better
[00:45:55] body and then oh
[00:45:59] bear word
[00:46:08] oh block
[00:46:08] I think it's block
[00:46:12] let me have comment
[00:46:14] yep
[00:46:16] I think it's just block
[00:46:20] ah
[00:46:24] I am
[00:46:27] a spaz
[00:46:28] you know what's so great
[00:46:31] about AI combined with Vim
[00:46:32] because Vim auto formats
[00:46:35] everything so amazingly
[00:46:36] I've never seen that work as well
[00:46:39] in VS Code
[00:46:40] I'm sure it can be done with a number of plugins
[00:46:43] so this is actually pretty damn cool
[00:46:49] this actually debugged the tree setter
[00:46:51] for me
[00:46:52] if this works I'm going to be
[00:46:55] flabbergasted
[00:46:56] well
[00:46:58] all right
[00:46:59] inspectory
[00:47:00] okay we got it
[00:47:01] good text objects
[00:47:04] that's too hard to write
[00:47:06] keep up
[00:47:06] once you find the real problem
[00:47:08] actual good name
[00:47:08] French router
[00:47:09] yeah
[00:47:12] enter
[00:47:12] if you had the identity
[00:47:15] then add bubble
[00:47:16] inspectory is noisy
[00:47:17] it's practical moves
[00:47:18] just use tiny pearl
[00:47:19] yeah
[00:47:19] oh man
[00:47:22] that's super cool
[00:47:22] thank you for that
[00:47:23] guys I love AI
[00:47:24] inspectory
[00:47:26] So we-- all right, so then we have
[00:47:28] to add required tree setter config setup function
[00:47:31] inner outer AF I have function outer inner.
[00:47:34] DAF.
[00:47:41] Where's my Lua?
[00:47:49] Come here, Lua.
[00:47:51] Where are you?
[00:47:53] Where are you, Lua?
[00:47:54] I know you're here.
[00:47:56] maybe not where the fuck are you
[00:48:03] config neobim init.lua where's my tree sort of stuff I'll just put it at the end
[00:48:18] if screen available then do that require I'm a tree sort of setup
[00:48:26] Inner function, outer functions, refer to configs.
[00:48:31] Y, A, F.
[00:48:34] E, A, F.
[00:48:39] Goddammit.
[00:48:41] I did that already.
[00:48:56] How do I test AF and IF?
[00:49:05] V-A-F.
[00:49:15] V-A-F.
[00:49:17] That's not working.
[00:49:19] This is a Perl type.
[00:49:26] Uh, it doesn't, like, they are on.
[00:49:55] how can I tell I've just broken check the person you have them the things are
[00:50:03] working you should see that's for amp amp if you don't need to get mapping staff
[00:50:06] oh map I up oh whoops
[00:50:13] the mapping pound oh every other tree houses are loaded
[00:50:25] Goddammit.
[00:50:31] Attempted
[00:50:40] Lua in main chunk.
[00:50:43] What is that about?
[00:50:44] Is it an Olua?
[00:50:55] Argument required, okay.
[00:51:01] Eric's key in the string attempts at no value, traceback.
[00:51:14] So help me God, I'm going to get DAF and YAF and Bash and Pearl.
[00:51:25] If somebody already has it, let me know.
[00:51:29] Is it working in Bash already?
[00:51:37] Who?
[00:51:40] Uh.
[00:51:42] In Bash.
[00:51:44] Some.
[00:51:47] Echo.
[00:51:50] Some.
[00:51:55] D-A-F, nope.
[00:51:57] V-A-F, nope.
[00:52:00] It usually means get module select, return nil.
[00:52:05] So you have never had the module register
[00:52:08] with the current main branch just easier.
[00:52:09] With the current main branch docs,
[00:52:20] and then future text docs configured through require.
[00:52:23] Maybe I don't, I'm not sourcing it.
[00:52:25] ts update tree setter update oh look at that first make sure both plugins are installed
[00:52:40] so the clean read here is you're probably mixing old configs with the new tree setter plug-in
[00:52:49] layout so it said first make sure both plugins are installed a master's current guidance
[00:52:55] three setter says it should make lazy letter recommend your power cts update while it's
[00:53:00] just a text object installation on the main branch i actually don't think i have three
[00:53:04] setter on anymore i think i took it off
[00:53:06] this is why people don't use vim or fancy editors period
[00:53:14] because they don't want to fuck around like i'm doing
[00:53:19] TreeSitter TextObjects is not even loaded.
[00:53:29] This might actually fix it.
[00:53:34] Oopsie-daisy, Robert.
[00:53:49] Oh, shit.
[00:53:57] My meeting's on.
[00:53:58] I got to mute.
[00:53:59] I got to mute.
[00:54:04] I'll be back.
[00:54:19] Thank you.
[00:54:49] fastest meeting in history. There's no meeting. 10 minutes to try to sell something to be more
[00:55:16] productive than five minutes is a classic.
[00:55:20] I know, right?
[00:55:21] So I should probably do a TS Update app for text objects
[00:55:34] loads.
[00:55:34] This one should probably be--
[00:55:44] What I want to know is, why is it not showing the other plug-in?
[00:55:49] What did I do wrong?
[00:55:49] Did I break something?
[00:55:50] It's not doing this one.
[00:55:56] It's still only doing this one.
[00:55:57] That matches the current guidance.
[00:56:11] There should be anything that I didn't recommend.
[00:56:12] Oh, is it the top, Kev?
[00:56:15] Oh, thank you, man.
[00:56:16] I missed it.
[00:56:18] Thank you for noticing.
[00:56:19] It's not alphabetical, I guess.
[00:56:23] Oh, yeah, there it is.
[00:56:24] I'm just blind.
[00:56:26] It's even highlighted.
[00:56:26] That's how blind I am.
[00:56:29] Thank you for paying attention.
[00:56:34] Yeah.
[00:56:41] god damn it all right I must have to add something else
[00:56:48] let's just update this best group of watch research say oh wait we need to do
[00:56:52] the check again oh my app
[00:56:57] it's not doing the mappings what the hell
[00:57:11] still the same problem get module text select return nelson even never had a module registered
[00:57:20] okay this matches current install install guide is then been free server says it would not be
[00:57:30] lazy loaded and recommend you update parses with ts update while i've been free server text
[00:57:33] object documentation installs on the main branch uh it can be great it can be your text object
[00:57:38] play in the new way. What? What? Well, I'm willing to try anything.
[00:57:51] Yeah, keep messing with it till it works, right? I'm trying to look around my coffee mug because
[00:58:00] my coffee mug is right in front of my command line. I need so much better to put it. All right,
[00:58:05] here we go uh get rid of this shit daf it doesn't work
[00:58:16] this is oh i love daf i can't ever since the prime has just showed me that that's like one
[00:58:24] thing the prime actually really taught me he taught me about daf and dap dap and dap
[00:58:29] yeah i can actually dap this because that's that's everywhere but that has to have blank lines
[00:58:37] trying to use gemini to help me how to see mock
[00:58:40] you know all kinds of crazy paths i ultimately yeah you should just figure out i know i kind
[00:58:48] of feel that same this is some pretty esoteric stuff here plus it's neomim so it's already kind
[00:58:54] of a problem i mean like that doesn't even make sense it's like where do i even put that right
[00:59:02] uh this is the kind of this is where your dangerous territory because i don't care
[00:59:11] to understand the code i just want it to work and i don't know enough to understand the code
[00:59:15] so i'm just randomly putting stuff to works which is super dangerous that's the biggest danger of
[00:59:20] AI.
[00:59:21] They'd keep me up set XOA.
[00:59:24] But where the hell does this go?
[00:59:30] First, make sure both plugins are installed.
[00:59:31] Yeah, but where does it go?
[00:59:35] That matches the current.
[00:59:36] Where does this go?
[00:59:37] I mean, this one I can put in.
[00:59:41] I care not to learn enough Lua to do this,
[00:59:48] although I think Lua is a great language.
[00:59:49] I really love it.
[00:59:50] all those roblox people making editors hey no it said open another tab wrap then you integrate it
[01:00:01] i'm not i'm not going to integrate it into my idea i have no intention of that
[01:00:07] i already have it integrated into my i have other things integrated into my ide
[01:00:13] from the command line the problem is is that i have to burn tokens to do that
[01:00:18] i don't have to burn tokens to use chat gpt from the from the uh this app it's like included in my
[01:00:25] monthly that's the only thing keeping me from putting it in the ide the only thing and if
[01:00:31] anybody ever figures out how i can query chloe this is the same context in the same account
[01:00:38] from the command line you tell me i will buy you dinner for a month well maybe not but
[01:00:46] I'll want to.
[01:00:48] Anyway, I think I just lost my titles.
[01:00:55] Nope, I didn't. Okay, good.
[01:00:57] Seriously, that's the only reason I use it.
[01:01:04] At one point I was paying for tokens on the command line.
[01:01:08] When you do the command line queries, it doesn't remember your context.
[01:01:11] So it doesn't know you were working on a project yesterday or something like that.
[01:01:14] it actually starts to do context every time and it doesn't manage the content so i need a really
[01:01:19] solid iteration otherwise i'm happy to cut and paste yeah and it makes me look like a noob
[01:01:24] i know but i don't care because that's why i do that i'm not going to go use spacebot or whatever
[01:01:30] uh
[01:01:34] yeah anyway back to what we're doing
[01:01:44] I mean, it didn't err when I opened it up this time, so...
[01:01:47] God, did I...
[01:01:49] What the fuck?
[01:01:52] I'm really failing today.
[01:02:00] What am I even doing?
[01:02:08] Oh, I remember.
[01:02:10] Yeah.
[01:02:11] Well, this is...
[01:02:14] Uh, actually, I want to try one thing.
[01:02:17] So, oh, this is a function definition.
[01:02:22] What?
[01:02:24] Oh, wait, wait, wait, wait, wait, because we're in Bash.
[01:02:28] I'm going to do the same thing for Bash.
[01:02:32] If I get this to work, I'm going to be able to do ZF and Bash and Perl.
[01:02:36] I'm sure Python already has it.
[01:02:42] i miss my daf that's why i'm doing this i should be able to daf this and move oh my
[01:02:48] god it did something that time it actually did something i like errors errors make me happy
[01:02:54] that means it's at least mapped to something
[01:02:57] oh map af oh it's actually mapped edit lua line 45 we have errors now that's better than what we had
[01:03:11] that's better than what we had so uh i'm keep upset and i am
[01:03:20] she's there says i was like text object function outer function uh what is outer inner thing
[01:03:27] what is up with the v
[01:03:30] i don't think we have this
[01:03:41] I think this doesn't need to be me.
[01:03:43] I think we're getting very close, though.
[01:03:46] Yeah.
[01:03:49] And the mapping style comes straight from the current plugin.
[01:03:54] Another thing, too, I need to do is
[01:03:56] I need to get good at running a separate tree center or server.
[01:04:01] That's a new event thing.
[01:04:03] That makes you faster to start up.
[01:04:06] And I really want to do that.
[01:04:11] I really want to figure that out.
[01:04:12] That's a NeoVim thing I want to figure out.
[01:04:15] I'm a NeoVim new because I put it off forever
[01:04:20] because it's still beta software.
[01:04:22] And I didn't know you can make it compatible with VimRC
[01:04:25] the way I wanted.
[01:04:26] And I finally figured that out.
[01:04:28] The whole NeoVim community apology, which I made a video about.
[01:04:32] I did. I made a video apologizing to NeoVim.
[01:04:34] I was like, I'm really sorry. I love it.
[01:04:36] I just don't like startup times.
[01:04:37] The startup times are crazy slow.
[01:04:41] uh so we just press okay i did this i did this
[01:04:44] now it's just the actual loading not the old module api
[01:04:49] wait what did it work it did die print check subjects setup function one oh
[01:05:11] Wait, wait, wait, wait, wait, wait, wait.
[01:05:17] Setup equals function one.
[01:05:28] How about here?
[01:05:28] Setup equals function one.
[01:05:33] What is that about?
[01:05:36] How about select?
[01:05:41] Alright.
[01:05:41] Nil.
[01:05:47] The first one is nil. The plugin isn't loaded.
[01:05:50] The first one loads, but the second one is nil.
[01:05:53] Until after you hit a mapping, you can still be okay.
[01:05:56] The real test is, oh, map AF. I did that.
[01:05:59] And it gives me an error of something.
[01:06:05] I can't even see it.
[01:06:07] NeoVam, InitLua line 45.
[01:06:09] I have a problem.
[01:06:10] I suspect
[01:06:12] it's just not in the right place.
[01:06:17] I just, I like randomly just put this here.
[01:06:21] I don't think I can do that.
[01:06:22] I think it has to be.
[01:06:23] It shows you nothing in BIMQ.
[01:06:35] It says blocked her around.
[01:06:37] I mean, she says this is a plugin is only guaranteed to work with specific parser versions, just have to update grading, so I'll do this exact sequence, gs update, gs update, all parsers up to date, echo RDP, what is that about?
[01:06:58] Sheesh!
[01:07:07] Oh, that's like where all the places to look for plugins and stuff.
[01:07:11] Yeah.
[01:07:12] I think I knew that.
[01:07:14] We did this already.
[01:07:20] Select function 1.
[01:07:25] I don't know what that means.
[01:07:25] And then OMAP.
[01:07:26] Oh, boy.
[01:07:29] I'm making a, I made a Macaron accent.
[01:07:37] Hello, line, let's see, Lua37.
[01:07:40] How do I look at that error message?
[01:07:42] How do I expand error message in BIM?
[01:07:45] I cannot remember.
[01:07:46] How do I expand?
[01:07:49] I don't do it that long.
[01:07:55] There's a thing that will put, it'll show you all of them,
[01:08:00] and it fills the whole screen,
[01:08:01] as opposed to just a little space at the bottom.
[01:08:02] Oh, messages, that's right.
[01:08:04] That's it.
[01:08:05] I remember now.
[01:08:07] Yep.
[01:08:08] OK.
[01:08:09] All parses up to date.
[01:08:10] Press it to continue.
[01:08:11] Say, command, head, x2.
[01:08:16] I'm not doing that on purpose.
[01:08:17] I don't like that.
[01:08:18] 5 equals 5.
[01:08:23] 7 equals 1.
[01:08:27] Bash name of mlog.
[01:08:28] Is the packet less than the packet you know?
[01:08:31] That's a lot of information.
[01:08:32] I don't need-- thank you.
[01:08:37] our problem is that af actually works the omap af works but it throws errors
[01:08:42] it's throwing an error
[01:08:47] oh map af works but throws error pointing to first in that key map dot set line in and it
[01:09:07] Uh, yep.
[01:09:16] Are they even working on this?
[01:09:37] Do you ever have that problem with teams that like everybody's red except for you?
[01:09:57] Chait!
[01:09:59] Have you seen me pushing all that stuff to bonsai?
[01:10:02] Yeah, I have been inspired to like fix up bonsai.
[01:10:07] Can you remember,
[01:10:08] since I always have you here,
[01:10:10] can you remember if,
[01:10:11] I'm going to tangent on Bonsai a little bit
[01:10:15] since one of my co-maintainers is here
[01:10:17] of the Bonsai project.
[01:10:20] So,
[01:10:25] enough Neoband tree-sitting for a second.
[01:10:30] I cannot remember
[01:10:33] what we were doing with completers here.
[01:10:37] i think the reason that we have completers here is because we have comp completers because i have
[01:10:43] to make a new completer i have to write a new completer and i want to save it in here did you
[01:10:52] see my ytdl thing i added a yt downloader i've been using that i finished i finished my clip
[01:10:58] program it's pretty damn cool yeah i'm gonna be coding on that later i'll do a thing so now i
[01:11:03] have, we can actually do this, can like do this, clip x, x, uh, shit. Wait, what? Why is it not
[01:11:17] working? Oh, that's not good. What happened? It was working yesterday. Oh, I broke it. I broke it.
[01:11:28] Yeah, I recently broke it.
[01:11:29] I broke it right before I left.
[01:11:32] Yeah, I need to recompile.
[01:11:35] Anyway, so Banzai.
[01:11:37] I don't remember why we have comp and also completers.
[01:11:45] So that's why.
[01:11:49] Completers is empty.
[01:11:52] I think we were in the middle of bringing it up, of raising it up.
[01:11:57] but I don't think we ever did anything with that.
[01:12:00] I think that directory, well, it's obviously useless, right?
[01:12:04] There's nothing in there.
[01:12:05] I think that directory needs to go away is what I'm saying.
[01:12:10] It's empty.
[01:12:13] And unless you can think of a reason not to make it,
[01:12:16] we have persisters and completers,
[01:12:18] and I think we were going to bring them up out of,
[01:12:21] I think comp is a place to put the ones that we wanted to support
[01:12:29] across the board for everybody.
[01:12:30] I think completers was going to be a bunch of interface specifications.
[01:12:38] I mean, it's a bunch of objects that do the completer module thing,
[01:12:42] but I do not remember.
[01:12:44] Like, file der, so comp.file der.
[01:12:51] I don't remember.
[01:12:53] Anyway, if you can remind me why that's about.
[01:12:55] We don't have any persisters either.
[01:12:57] I think, oh, we do actually.
[01:12:59] I don't know.
[01:13:06] I have to remember.
[01:13:06] Specific tool completions, right?
[01:13:10] Yeah, kind of like commands, right?
[01:13:16] We were going to have commands, completers, and persisters available for anybody to use.
[01:13:20] They're kind of like products, you know, that you can like mix and match.
[01:13:23] Yeah.
[01:13:27] I mean, I am kind of motivated to look at bonsai again.
[01:13:31] I've been using it recently and I'm like, oh my God, this is so easy.
[01:13:35] Guess what?
[01:13:36] Chloe, my chat GBT knows all about bonsai.
[01:13:40] I had, yes, last night, you got to watch the video from last night.
[01:13:43] I wrote an entire bonsai script application with a camera that said,
[01:13:49] write me a bonsai command that does this and this that pulls this it only takes one argument that
[01:13:53] does this this and she wrote me the entire thing completion for get branches get reps etc agreed
[01:14:01] yeah yep that's what we were going to do we were going to make application specific completers out
[01:14:06] there and kind of make make a kind of a hodgepodge of ones you can use the there's the built-in ones
[01:14:11] though, under comp, like file directory and stuff like that.
[01:14:16] And I don't know why we put those there.
[01:14:21] That's all I'm trying to-- because when I included
[01:14:24] a completer, I included comp.filedir.
[01:14:28] Yeah.
[01:14:41] So this is what I don't understand.
[01:14:55] I think we did it because we wanted to have the built-in ones
[01:15:03] separate from the ones that are kind of out there for everybody,
[01:15:06] but I'm kind of feeling like we can mix.
[01:15:08] I'll probably hit the problem, but I'm kind of like wondering
[01:15:11] why we didn't combine them all
[01:15:13] into completers directory.
[01:15:13] You know?
[01:15:16] So.
[01:15:19] I mean, because, yeah,
[01:15:30] because then using it,
[01:15:31] you'd have to do
[01:15:33] completers slash, you know,
[01:15:38] dot git or whatever,
[01:15:39] and it would be
[01:15:40] like Git branch
[01:15:42] completers
[01:15:43] I'm just wondering
[01:15:46] yeah anyway
[01:15:47] yeah
[01:16:05] oh my god I totally forgot about this
[01:16:10] i forgot about this i need to do this i need to combine the commands completer
[01:16:18] and make a new completer that just completes all the stuff that comes out oh my god i've
[01:16:24] totally forgot about combining that is so cool i'm so glad we did that
[01:16:28] the completer's the completer's part of bonsai all by itself is worth using it
[01:16:38] I swear to God.
[01:16:39] And it used to ADRs.
[01:16:41] Did you add ADRs?
[01:16:44] You added MVP stuff to Bosley, too.
[01:16:48] I wanted you to show me that.
[01:16:49] Yeah.
[01:16:51] I'm actually at work right now, kind of.
[01:16:54] Everybody's winding their day down,
[01:16:56] and there's not been any testing,
[01:16:57] so I'm just going back to the coding.
[01:16:59] I'm going to be doing some Perl coding
[01:17:01] so I can get this other stuff factored out.
[01:17:08] And I'm going to be factoring up some stuff so I can test it out.
[01:17:11] Actually, you know what would be really great is if I could get Slurm running really quick.
[01:17:16] That would be awesome.
[01:17:19] How long would it take for me to get Slurm running on this machine?
[01:17:21] I'm like all over the place.
[01:17:23] If I could get Slurm running on the machine, then I could run,
[01:17:28] I could create my Perl test cases and everything in my separate library
[01:17:33] that implement all the functionality of the existing stuff that submits to PBS.
[01:17:37] and I could do it here, and I could just transfer it over.
[01:17:40] It would be no problem.
[01:17:43] So Doc's Decision will hold the Architectural Decision
[01:17:46] Records.
[01:17:47] Architectural Decision Records.
[01:17:53] How much you can upload on the files.
[01:17:56] Super cool.
[01:17:58] I would love to look at that.
[01:18:01] I could try writing ADRs, but it's difficult in between
[01:18:03] recreating everything.
[01:18:04] It's been over 1.5 years now in iOS.
[01:18:07] oh wow yeah all right back to what i was doing all right let me get daf working and then let's
[01:18:18] see oh if i don't get this done by two then i'll abandon it for a while um
[01:18:24] this first replace your map with a wrapped version that shows the actual error
[01:18:30] abandoned what?
[01:18:37] I haven't abandoned anything.
[01:18:38] I do want to start
[01:18:43] a new context, though.
[01:18:44] Yeah.
[01:18:46] How to get hot stream
[01:18:49] inhalation before sleeping.
[01:18:50] Nah.
[01:18:51] I don't know if I'm going to sleep tonight
[01:18:54] because I'm drinking coffee.
[01:18:55] I'm going to try to...
[01:18:57] I don't know.
[01:19:00] i i'm i'm really torn because when i start writing i'm gonna i'm gonna be i'm gonna be
[01:19:07] writing late at night and i need to figure that out yeah
[01:19:12] all right focus rob let's do this we're mapping with a rap version uh
[01:19:22] play modules under me i want a time so it's mapping you're seeing this means the mapping
[01:19:27] I think it stops missing when you call and callback blows up.
[01:19:28] Nothing missing is one of these select modules
[01:19:39] is not available at runtime.
[01:19:40] Your callback is calling the module.
[01:19:42] Query to outer exists nowhere from Perl.
[01:19:44] So this selector error is out.
[01:19:47] Function of V call, juice error select.
[01:19:53] Do this first, replace your mapping with a wrapped version
[01:19:56] It shows the actual error.
[01:19:57] OK.
[01:19:59] Let's do that.
[01:19:59] Key map set.
[01:20:08] Wait, what?
[01:20:14] It's the same one.
[01:20:26] Oh, here we go.
[01:20:27] How do you comment these?
[01:20:32] What are comments?
[01:20:36] I don't know Alua.
[01:20:42] Shut up.
[01:20:43] How do you comment stuff out of Alua?
[01:20:51] Oh, my God, I'm such a noob.
[01:20:56] I'm such a Lua noob.
[01:20:57] Can you imagine not knowing Lua, right?
[01:21:00] I can't even comment.
[01:21:02] I don't know what it is.
[01:21:03] Is it?
[01:21:04] Is that it?
[01:21:06] I can't believe I don't know it.
[01:21:14] Oh, that's right.
[01:21:17] It's a stupid ass.
[01:21:19] It's like sequel.
[01:21:21] SQL, when to say it, when to pronounce it, and when not to, never say VI, never say V,
[01:21:32] it's always VI.
[01:21:32] What are we doing next?
[01:21:37] Okay, so V key set, key map set, set, set, all right.
[01:21:43] Now what?
[01:21:48] OMAPAM.
[01:21:49] That does not help me.
[01:21:51] Then it'd be FDF again.
[01:21:56] It should tell you what the failure is.
[01:21:57] Yeah.
[01:22:01] Ooh.
[01:22:02] Attempted to index, nil value.
[01:22:18] I slightly tightened it in the document.
[01:22:35] Informable ATS selection of the right car.
[01:22:48] I have no idea what she's talking about.
[01:22:52] I think this is already done in the plug.
[01:22:59] The problem is, yeah, squirrel, shut up.
[01:23:04] Shut up.
[01:23:06] Yeah.
[01:23:09] Attempted, let's see, attempted indexed null value.
[01:23:18] I know the problem. You should do this. I forgot to tell you this.
[01:23:27] Meeting ended in 53 seconds. I had a 53-second meeting. That is a record.
[01:23:48] I'm under 60 seconds.
[01:23:50] Yeah, that smells like select text objects
[01:23:52] to getting a match back.
[01:23:53] And then it's a little coach tries to index it to nil.
[01:23:56] For Perl, that usually means one of two things.
[01:23:58] Your inter-function, out-of-function capture
[01:23:59] exists in theory, but matches nothing in the current buffer.
[01:24:02] Bullshit!
[01:24:04] Your Perl text object query is still wrong
[01:24:08] for your actual parser.
[01:24:09] The plugin's current review shows a select text object
[01:24:15] it depends on capture or define in text object SCM.
[01:24:19] And the built-in text optimization shows
[01:24:21] pro has no built-in function or inner support right now.
[01:24:23] So you have to supply that.
[01:24:24] I did.
[01:24:27] I did.
[01:24:28] So here's the real situation.
[01:24:29] Mapping is probably fine.
[01:24:30] Pro query is broken.
[01:24:31] OK.
[01:24:32] In probe upper, run this.
[01:24:45] the fun with text objects one with tree sitter oh pretty um
[01:24:57] laying pearl query equals blah minute table wait we got to remember that command that was useful
[01:25:04] tree sir query get pearl text objects nice
[01:25:12] Intercapture, map, redefine, query, user data, langpearl.
[01:25:15] Captures, comment outer, regex outer.
[01:25:21] New equals function five.
[01:25:27] See, this should be a function.
[01:25:31] I'm telling you, that should be a function because we already made that match.
[01:25:38] We did the thing and found it.
[01:25:41] So, let's see, it prints to know your Perl object's query,
[01:25:44] SQL is not being loaded at all.
[01:25:46] If it prints a query object, then the file's being loaded,
[01:25:48] but your capture probably do not match
[01:25:49] the Perl AST modes under the cursor.
[01:25:51] Yes, it is, abstract syntax thing.
[01:25:56] Check whether the parser even sees Perl.
[01:26:01] Yes, we did that.
[01:26:03] It's definitely sees Perl, because we didn't get this.
[01:26:05] Perl inspectory server language, filmable file type, yes.
[01:26:08] Perl not server file, we got that, inspectory, got that.
[01:26:10] is the part that matters most especially put the cursor on the sub line one statement inside
[01:26:15] the sub line and the closing brace be the exact no name for the whole sub ideally the body node
[01:26:22] too it's recent aquarium i did this already so the try movement first because it's easier to reason
[01:26:30] about that in a selection.
[01:26:32] I think so, M.
[01:26:36] Go to next start function out.
[01:26:40] Okay, okay, okay, okay.
[01:26:41] Yeah, tree set or tree, no, inspect tree.
[01:26:47] All right, so I'm trying to say,
[01:26:49] we have right here,
[01:26:50] we have subloutine declaration statement.
[01:26:54] Right?
[01:26:59] That is what I want.
[01:27:01] And I put that in there.
[01:27:03] So we have a sovereignty declaration statement.
[01:27:09] Very likely to extend your query file
[01:27:14] should probably start with at the top in text.
[01:27:21] Location override mechanism, how the plugin expects custom
[01:27:27] textiles, if you add, to then put it only what you have
[01:27:31] actually confirmed from the Spectry, for example,
[01:27:34] sub-routine definition, wait, and then block?
[01:27:39] We want the entire sub-routine definition, I think.
[01:27:54] Then use extends--
[01:27:58] wait, what?
[01:28:00] If it's actually show something like this,
[01:28:02] sub-routine definition and block, that's
[01:28:03] what we have, a declaration statement.
[01:28:06] Then, SEM as extends--
[01:28:10] do I have to put extends in there?
[01:28:13] Function outer, sub-routine definition, block function
[01:28:18] inner.
[01:28:20] Yes, please.
[01:28:23] But do not guess those names.
[01:28:24] Programmer is really picky, no shit.
[01:28:27] So is everything.
[01:28:30] All right, where's my SCM?
[01:28:32] Did I put it in the right place?
[01:28:36] nbim after queries Perl text object SCM.
[01:28:40] Convict nbm queries Perl text objects.
[01:28:43] Why does it have after queries?
[01:28:45] nbm queries Perl text objects.
[01:28:49] Well, maybe that's the reason.
[01:28:52] BigDirectory-p config_nvim_queries_pearl,
[01:29:09] and then viTextObjects.sm, paste.
[01:29:20] And we have--
[01:29:24] yeah, but do not guess the names.
[01:29:27] Best known as a sequence, the inspector,
[01:29:29] cerebral text objects, inspector.
[01:29:30] Yes.
[01:29:32] Nice.
[01:29:32] OK, I know what I'm doing now, sort of.
[01:29:36] No, you don't, Robert.
[01:29:39] You really don't.
[01:29:41] Stop lying, Robert.
[01:29:50] Fire.
[01:29:51] You know why?
[01:29:52] Subroutine declaration statement.
[01:29:58] Subroutine declaration statement and block.
[01:30:07] Booyah.
[01:30:09] All right, please work.
[01:30:12] Please clap.
[01:30:14] Please clap.
[01:30:19] Oh, damn it.
[01:30:19] I gotta fix that.
[01:30:21] I have lots of things to fix.
[01:30:24] So much fixing to be done.
[01:30:28] Wait.
[01:30:30] Wait!
[01:30:31] Oh, shit.
[01:30:34] We're getting so close.
[01:30:37] I can feel it in my bones.
[01:30:38] Don't need me to do a tree set or reload?
[01:30:41] I think I do.
[01:30:41] Uh-huh.
[01:30:44] I think I need to do a tree set or reload.
[01:30:49] you take my cup it doesn't work why are you clapping
[01:30:53] damn it i have coffee on my shirt so dumb
[01:31:06] okay here we go tree shitter
[01:31:09] i said it feels like ts
[01:31:15] ts whatever the hell load toggle info disable
[01:31:22] update all parts are up to date okay what
[01:31:36] I am just that lazy.
[01:31:40] Perl, OK, that was obvious.
[01:31:44] Give me the text objects.
[01:31:45] This needs a macro or something.
[01:31:51] Apply directives, OK, function, iterative capture function 2,
[01:31:55] iterative matches functions 3.
[01:31:57] Actually, this is new function problem.
[01:31:58] Language is Perl.
[01:31:59] Query is user data 1.
[01:32:02] Captures, comment outer, regex outer.
[01:32:06] Function outer and function inner.
[01:32:07] So that is seeing it.
[01:32:10] That is definitely seeing it.
[01:32:12] Slow clap.
[01:32:14] They were not in the captures before.
[01:32:19] You're right.
[01:32:20] They are now, right?
[01:32:21] So something is good.
[01:32:23] I think this means I did good.
[01:32:28] I think that's what that means.
[01:32:31] But it's just not doing it.
[01:32:36] It's so, so close.
[01:32:37] Yeah.
[01:32:41] Thank you, Laura, for the answer.
[01:32:44] Please tell me I did good, Chloe.
[01:32:46] I need praise there.
[01:32:49] I need support.
[01:32:50] It's also why I hate Claude.
[01:32:52] Claude's an asshole.
[01:32:53] You're doing it wrong.
[01:32:54] Do it like this.
[01:32:55] Zero personality.
[01:32:59] Echuta.
[01:33:01] Echuta.
[01:33:06] Oh, wait, what?
[01:33:10] That's actually useful.
[01:33:18] It means PerlText object is loading
[01:33:20] and new MIM sees the captures.
[01:33:21] This is not a query file missing problem anymore.
[01:33:24] What's left is these two things.
[01:33:26] Captures are fine, but they match no actual node at the cursor
[01:33:29] in the current PerlBuffer.
[01:33:33] You've hit a known NV Tree Center selection bug
[01:33:35] where VIF and VIF can throw a nil-ish Lua error during selection,
[01:33:39] even when mappings or captures existence.
[01:33:40] This is a GitHub issue, verifying of it.
[01:33:41] Well, thanks for that.
[01:33:42] Lua errors from a selection path instead of Texas.
[01:33:45] Also, Nvib-Schuster main branch is a full incompatible rewrite.
[01:33:51] And the old master-style config is not fully interchangeable to the new one.
[01:33:55] Of course.
[01:33:56] That makes the configs especially likely to misbehave.
[01:34:01] Here's a clean way to pin down which one it is.
[01:34:04] your profile for test whether the capture matches anything at all we just did that
[01:34:08] then inspect the actual under cursor inspector we did that i i already know what this is going
[01:34:15] to be it's going to be this is going to be uh uh selects or statement whatever subroutine statement
[01:34:24] subroutine declaration statement and body so that's it got both of them that's exactly what
[01:34:34] we would have expected you can see it's actually selecting it properly and everything
[01:34:37] so this looks the same as what we just did with the added benefit of print what is that
[01:34:48] print qn query loaded or no query
[01:34:52] i mean it doesn't hurt to try it again i guess that's got a little more stuff on it
[01:35:04] Query loaded.
[01:35:04] OK, well, there you go.
[01:35:06] Put the cursor on the subline, a statement cited by.
[01:35:11] We did that.
[01:35:12] If the query is something like whole sub
[01:35:15] equals outer, block is an inner, but the parser's real node
[01:35:17] name's different.
[01:35:17] Capture list can still exist while matching nothing.
[01:35:20] The super practical next test is to try out movement
[01:35:23] inside of the selection.
[01:35:24] Oh, that's right.
[01:35:28] We changed it.
[01:35:29] Remember, we changed the key map.
[01:35:32] We changed the key mapping to debug.
[01:35:34] We need to change it back.
[01:35:35] I forgot about that.
[01:35:37] So we have these big S, these key maps here.
[01:35:42] See, I wish I could comment this all out in one shot.
[01:35:45] I cannot.
[01:35:46] I cannot do that.
[01:35:48] I guess I could do that.
[01:35:50] No, never mind.
[01:35:51] I could do this.
[01:35:52] It's the same, I guess.
[01:35:54] I just like DAF more than that.
[01:35:58] I don't like doing visual mode.
[01:35:59] That's just me.
[01:36:02] Like, for example, I want to insert something at the beginning line of visual mode, right?
[01:36:13] Doesn't work. That's why I don't like visual mode.
[01:36:17] I like doing stuff like this. I like doing filters, magic wand filters. So I do exclamation
[01:36:26] point, and then I send that to
[01:36:28] cmt
[01:36:29] dash dash dash.
[01:36:31] And that will normally do it, except for
[01:36:34] I, you know what, I deleted
[01:36:36] my cmt command because I don't use it. I used to use
[01:36:38] it all the time, and now I don't.
[01:36:40] It's actually using filters to do that.
[01:36:42] But you can do the same thing
[01:36:44] like this
[01:36:48] and say s
[01:36:49] and I want to replace it
[01:36:52] with
[01:36:53] dot dot dot.
[01:36:56] So you can do that.
[01:37:01] I'm going to do the same thing here.
[01:37:04] But it doesn't repeat it.
[01:37:08] It's super lame.
[01:37:09] That's why I got rid of my comment helper,
[01:37:17] because I was like, that's way easier to memorize.
[01:37:20] And then I just need to uncomment.
[01:37:26] UnCMT is an uncommon set, right?
[01:37:28] But you could just do it like this, too.
[01:37:31] You could do, and then I could do S.
[01:37:33] Yeah, I just can't.
[01:37:37] I want to remove the first field.
[01:37:39] Option, company, option, yeah, GC.
[01:37:46] Yeah, I don't know if that works here.
[01:37:50] You're right.
[01:37:51] Let's try.
[01:37:52] GC.
[01:37:56] How do you-- no, my GC is not set, apparently.
[01:38:07] Yep, comment string equals dash dash.
[01:38:18] Yeah, it's not working.
[01:38:23] Is it GC?
[01:38:24] Or you have to select and then GC?
[01:38:25] I don't use GC much.
[01:38:30] Teach me.
[01:38:30] Teach me your ways.
[01:38:31] GC.
[01:38:34] Wait.
[01:38:39] Oh, it's GC and then a directional.
[01:38:46] Oh, shit.
[01:38:51] That's awesome.
[01:38:53] today i learned gc i did not know that was the thing okay so i have to explain something about
[01:39:01] me for a second i was raised to not use anything vim only use vi because you'll be stuck and so it
[01:39:12] took me a long time to use vims and i actually prefer filters and stuff like that gc is a
[01:39:16] definitely a vim-ism.
[01:39:17] UCC will talk
[01:39:20] at the current line.
[01:39:21] GCAP will comment
[01:39:23] around and figure out.
[01:39:23] Seriously?
[01:39:25] Fuck.
[01:39:26] Oh, my God.
[01:39:33] Where has this been
[01:39:35] my whole life?
[01:39:35] Where has this been
[01:39:37] my whole life?
[01:39:38] It didn't even do it right.
[01:39:41] It left a space.
[01:39:46] gcap
[01:39:52] plus that was too many
[01:39:56] because I did it wrong
[01:39:59] that's why
[01:39:59] well
[01:40:06] today I learned a bunch of people are like
[01:40:09] this guy
[01:40:10] they would be right
[01:40:16] do to do to do okay so now we can do it you do gcap
[01:40:24] gcap and i can gcap again oh my god
[01:40:31] if not okay then do this
[01:40:35] gc motion
[01:40:41] are you kidding me well if we had that's why i want inner and outer function that's why i want
[01:40:50] it for everything else that's exactly why because otherwise i can't comment this entire thing
[01:40:58] because it's got line returns in it this is what i always do i get all right all my long line
[01:41:02] returns and then i i g cap like that because i don't have i because it can see the paragraph
[01:41:07] and then I just dap it on everything.
[01:41:08] It's actually one of the main reasons
[01:41:12] that I have that problem, you know?
[01:41:14] And it's annoying.
[01:41:18] Also, why did it put a line in apper?
[01:41:21] I don't need that.
[01:41:22] See, watch.
[01:41:24] If I do, normally here, I would do GCAF
[01:41:30] and it would do the whole function, but nope.
[01:41:33] Because it doesn't have that high chart.
[01:41:37] So instead I do P because it's a paragraph, and then I can do it.
[01:41:42] Then I can do G cap, and it'll do the whole paragraph.
[01:41:45] Oh, so why is it doing that line?
[01:41:47] It does more than the paragraph, which is lame.
[01:41:49] That's why I want to get AF and IF working everywhere.
[01:41:55] What the fuck?
[01:42:00] What is wrong with my coffee mug?
[01:42:02] All right, I got to change my shirt.
[01:42:06] doesn't know how to senior engineer doesn't know how to drink water or copy
[01:42:11] i it's like if it's even a little bit it's if it's even a tiny bit like not on it's
[01:42:21] i don't know if it's because of the suction or what that's getting eclipsed off right damn it
[01:42:27] there's a good shirt too of course i'm wearing the only shirt that could be stained i've been
[01:42:32] wearing shirts all week that could not be stained by coffee
[01:42:35] cheap t-shirts
[01:42:39] damn it
[01:42:41] all right time for me to do a lot of laundry apparently
[01:42:51] yep yep all right there we go that goes in the laundry that goes in the laundry
[01:43:00] i need a shirt though i do need a shirt to wear
[01:43:04] because i do not want to stream without a shirt because the twitch can't take that
[01:43:10] the twitch would blow up the whole twitch would explode
[01:43:15] yeah okay at least it's a dark shirt all right i'm gonna run a load of laundry because i need to
[01:43:28] get my shirt in right away because it's got a thing on it i don't want the stain so i will use
[01:43:34] this as an opportunity to clean that before i come back yeah do do do do do do do do do
[01:43:58] do do do do do do do do do do do do do ah yes the asmr sounds of doing laundry
[01:44:09] yeah well having a cold
[01:44:16] it reminds me i need to
[01:44:17] yeah
[01:44:20] all right ready go start
[01:44:27] and this other stuff i have to hang up
[01:44:31] ready go start go damn it
[01:44:36] i'm not waiting until you start okay there you go
[01:44:46] I guess I'll take this opportunity to evacuate my nose of snot, but not while you're listening.
[01:44:57] No, not going to do that.
[01:45:02] You're going to do DCAP on COVID too.
[01:45:06] Yeah, I know, I just did.
[01:45:07] Yep, that's cool.
[01:45:16] Thank you.
[01:45:46] All right.
[01:46:16] I'm seeing change.
[01:46:46] Thank you.
[01:47:16] Thank you.
[01:47:46] back to work
[01:47:57] um
[01:48:01] I could probably change the light
[01:48:05] I could probably have a softer light
[01:48:06] kind of light
[01:48:07] kind of dark
[01:48:08] kind of light light
[01:48:09] um
[01:48:14] that's working at the end of the day oh you love that i that's why i don't depend on aws thank god
[01:48:22] i'm all i'm all self-hosted no cloud for me
[01:48:29] at work or personally oh well that's not fair digital ocean a little bit
[01:48:35] um gcab comment and the gcgc on comment isn't that awesome i'm glad that kevin found that too
[01:48:44] this is the greatest thing about like co-working is like these little things that we find
[01:48:47] around paragraph ip inside paragraph that part i all knew i knew right
[01:48:53] and it's i'm gonna spill again i gotta be sure
[01:48:56] all right so
[01:49:04] yeah um
[01:49:13] okay i'm empty server text object v all right so we we turn back to the thing we may have actually
[01:49:20] solved everything right here oh oh it did other things
[01:49:25] yeah for each tree get capture range text object attempt to index a nil value set trace back
[01:49:36] yeah attempts to index a null value it's still getting a null value i don't know why
[01:49:45] we're so close if we get this to work then we can do commenting and everything in pearl
[01:49:54] and bash and everything and i'll know the secrets to being able to get af and of working everywhere
[01:49:59] that's why i'm into it so much it's like a major major discovery if we get this to work
[01:50:06] uh for all editing everywhere and then i can help do a video about how everybody can add it
[01:50:13] to their stuff like for example this here we're gonna we're gonna comment this out using our new
[01:50:18] gcap yeah gcap why does it go too far though it definitely goes too far gcap uncomment damn
[01:50:30] holy cow that was fantastic that one's got too many
[01:50:37] uh it seems a little overzealous
[01:50:44] i'm gonna try the thing again vaf vaf true center attempt to index null value
[01:50:55] and still indexing a null value.
[01:50:58] Why?
[01:50:59] Both move and select depend on the same captures.
[01:51:22] they're captured artist where your pro query is too broad for the real parser nodes under the
[01:51:26] cursor if you're sitting in the rewrite era compatibility swamp that's the problem there's
[01:51:32] a rewrite of this entire thing the fastest next move is to paste your current queries
[01:51:37] full text object system here let's continue around the tiny sub like this
[01:51:42] all right the fastest move is to paste your current query text object scm let's do that
[01:51:49] all right so where's my scm damn it where's my scm
[01:51:54] scm pb copy text of the scm
[01:52:05] scm
[01:52:08] and then uh hello we're going to do a home
[01:52:16] uh yeah hello dot
[01:52:19] l sub hello
[01:52:25] say hi that's like modern pearl that gets for the line return requirement
[01:52:32] i think it's three five or higher
[01:52:36] say hi yep
[01:52:43] print high is usually what you do but then you have to do a line return which everybody complains
[01:52:48] about uh-huh and then we're going to do your tree sitter or inspect tree
[01:52:55] and source file blip blop bleep boop bloop
[01:53:04] copy paste. We go down here we get the pair word we get the block
[01:53:33] question statement uh you're currently structurally right for the stu paste is no
[01:53:40] shit and your inspector shows exactly that shape yes the little silver team
[01:53:43] actually same and the whole body is inside blah so it's not a wrong pearl node name problem anymore
[01:53:49] no shit i'm not even promoted just get there more responsibility yeah
[01:54:00] you start leading a team that grew quickly your cutting time has dropped to close to nothing
[01:54:06] because you're the manager yeah i just got told in my review that i need to start directing and less
[01:54:12] doing unfortunately i have a very unsupportive you know oh all that stuff yourself to find
[01:54:18] requirements damn i mean it depends on the job normally it depends on the job you know
[01:54:25] i did get a raise i got a pretty big raise so yeah my bonus was obscene this year um that i'm old no
[01:54:38] uh what's finding is very much more likely a current text object selection book there
[01:54:44] i don't know what to tell you chai i would say leave if you're young and you don't have and you
[01:54:50] You don't have children or responsibilities.
[01:54:51] I'll leave and go to somebody else.
[01:54:52] The amount of work you'd have to do
[01:54:56] to get people to appreciate you at this job
[01:54:58] is so hard, just leave.
[01:54:59] You definitely have fuck you skills.
[01:55:02] That means you just get up, get another job,
[01:55:04] walk out, make an extra 20, 30%.
[01:55:07] In fact, we were just talking about this the other day.
[01:55:10] Most professionals in the tech industry
[01:55:12] who are motivated have to change jobs
[01:55:14] between two to five years
[01:55:15] in order to maintain their value
[01:55:17] because nobody will pay you what you're worth.
[01:55:20] The inflation on people with good tech skills versus the drought of people who can do those
[01:55:26] things is so high that even the best HR models of prediction of merit increases are not going
[01:55:35] to keep up. That means you have to leave and go someplace else to achieve your value, period.
[01:55:40] Now, I'm at the end of my career, so I can probably sit it out. I'm making probably,
[01:55:48] I would guess probably 20% less than I could make if I worked for a bank or
[01:55:52] another big company. I'm working for a pretty big company,
[01:55:55] but I'm sure I could take it up. Point of it is you just,
[01:56:00] you got to jump. There's just, it's just part of the job. In fact,
[01:56:03] that's kind of a comment that's, I'm seriously thinking about redoing the
[01:56:08] beginner boost, the first day of beginner boost,
[01:56:10] because I had such a cold I was kind of out of it and I forgot to talk about a
[01:56:14] lot of things and that's one of them is is the lifestyle of a tech of a tech professional is
[01:56:19] is keeping your skills up and then jumping ship every two to five years it's a part of it if you're
[01:56:24] not if you're not okay with that you want to work in the same place for 25 years we have we have tech
[01:56:29] professionals in my job right now been in the same place for 25 years and you can tell i mean i'm not
[01:56:35] putting fingers here and learning to do all this some housekeeping yeah if if you're learning if
[01:56:43] you're as long as you're getting something out of it including knowledge like for me i'm i'm getting
[01:56:48] yeah i actually really love coding in pearl i've been coding in pearl every day all day for like
[01:56:52] two weeks now and um it's been fun i've been really enjoying it uh i know that's crazy but
[01:56:59] it and i've also been learning all about slurm and pbs and all these new things that i wasn't
[01:57:04] working with before also i'm trying to keep my going skills up so i'm constantly challenged and
[01:57:08] i can't work for a place that doesn't challenge me period i just can't do it i i have done it
[01:57:14] but i i don't want to do that i want to be challenged so everybody's different
[01:57:19] what brings you back to this more like current technology selection bug
[01:57:24] there is an open and closed not planned bug report frame of a piece where vmvap are other
[01:57:29] style selected touches with lua throws instead of selecting going the mapping to capture the stack
[01:57:34] trace that report goes through the same selected path you're using no uh the old configuration
[01:57:40] instead of the new manual first try the old config instead of the new one
[01:57:45] uh then set select text object callback because the plugin still documents text i'll just like
[01:57:52] key maps um and is that most people are exercising ooh i actually had this before
[01:58:03] the executive apps are af and eif
[01:58:06] at the cost of burnout right
[01:58:10] i could challenge my interview call the co-founder
[01:58:15] yeah i want to learn and he won't take and he wouldn't take that answer
[01:58:21] i don't understand what do you mean he wouldn't take the answer he's like no i won't take that
[01:58:28] learning's not enough you want cash what do you want he's like really asking you that point blank
[01:58:34] that's funny that's funny they would be so direct about that
[01:58:40] now um
[01:58:45] all right i'm going to try the old school apparently we're in the middle of a of a schism
[01:58:54] burnout is totally real i'm gonna screw i i overly emphasize that in the boost on sunday
[01:59:00] it's a real thing it's like it's a real thing super real very real thing um
[01:59:11] god damn i love gcap why does it get all of them though
[01:59:24] I don't like that it does the one right above it.
[01:59:28] That bothers me.
[01:59:29] He thought I was saying it as a scripted line.
[01:59:33] Oh, really?
[01:59:35] And you're like, no, I actually do like it.
[01:59:37] That's interesting.
[01:59:39] Yeah.
[01:59:44] Alrighty.
[01:59:50] Yeah.
[01:59:52] Nope.
[01:59:54] Not working.
[01:59:55] Not an editor command.
[02:00:00] Bullshit, it's not.
[02:00:01] Requirement tree sitter config setup.
[02:00:11] I wonder if it's not tree sitter.
[02:00:17] I wonder if it's tree sitter text objects.
[02:00:23] the exact key maps are af function outer environment yeah their function the second
[02:00:26] eighth of app for example uh wait it's to test it on select text action
[02:00:34] monitors against same capture because all of them use the same text
[02:00:37] monitors the reading is supposed to say i'm going to work in pearl but vaps is not
[02:00:42] pretty much
[02:00:46] uh
[02:00:53] I don't think this is actually loading.
[02:00:55] Should that be nvim tree sitter text objects instead?
[02:01:12] I couldn't believe it at all.
[02:01:16] You thought the whole thing was scripted.
[02:01:23] gc ip instead of gcap
[02:01:24] let me think um how you doing
[02:01:33] uh i'm a little sick i'm a little i'm a little sick still i mean i got the you know but i can
[02:01:42] move and thing the setup should call still be on mvmg server configs not mvmg there's not even
[02:01:48] no plugins uh text objects so the configuration remains even though the plugin is named tree
[02:01:55] center register is up as a module instead of tree setter so the configuration your point remains
[02:01:58] tree setter configs uh takes out just equals okay here's the design of the
[02:02:05] plugin system required tree setter blah blah blah blah blah
[02:02:12] because of all that is not supposed to set up any of um looks any checks uh do i get text object
[02:02:19] fun with your text editor as nil she's something like this i don't i got nil
[02:02:29] i get nil
[02:02:40] pearl is awesome pearl is an amazing language for what it was written to do
[02:02:44] it is a better bash the end it is the world's most powerful text manipulation language upon
[02:02:52] which all regular expressions in every other language are based lib pearl regex pearl
[02:03:00] is in everything every other language ruby python everything
[02:03:07] because pearl defined modern regular expressions
[02:03:11] and if you know anything that's related to text which includes pretty much every script
[02:03:17] is you know better in pearl because of it
[02:03:20] its entire map function it's just it's just so great at one-liners
[02:03:25] it really is way better than a pearl was always designed to be a better awk
[02:03:31] set better set off and grip combined that's was always designed to be that larry that's what he
[02:03:35] wanted he didn't want to make an enterprise systems language and then it turned out to be
[02:03:41] better than c which was the only other option so the web became built on pearl which should never
[02:03:45] have happened and then python came along and tried to do everything and everybody's been fighting
[02:03:50] about what the best back-end language is since then but pearl is still the world's best shell
[02:03:55] scripting language period for for rapid prototyping for large applications no if you're going to write
[02:04:02] something that takes more than one file probably not the best language
[02:04:08] yeah well for a line of one-liner bible is like insane
[02:04:13] pearl pie profile is so powerful pearl a and e
[02:04:19] i have i have single lines single line commands for all of that
[02:04:23] single line scripts slcs sls's slc single line commands
[02:04:32] uh on sec that i pull pro one or more often yeah the problem with oc and sec is they're
[02:04:39] they're right there in grep in particular is their regex is suck ass and they're different
[02:04:43] depending on what version you're using so there
[02:04:47] so i do it brew so i do this really simple and then it'll be a trace editor rtsd build update
[02:04:57] dependency trim config blah blah where do i put this start new vm completely and run ts update
[02:05:08] uh where do i put that block
[02:05:16] maybe could be a text object but even if your text object should be loaded before you use the text
[02:05:25] subject i know right select city i invented an acronym single line commands
[02:05:37] they can be used anywhere because they work with exec that doesn't it's not the same for functions
[02:05:44] or aliases why am i getting new in the mail this little file can be wait what
[02:05:55] if you're using lazy nbim it usually goes in a file like and then we'll plug in
[02:06:01] tree-setter.lua
[02:06:03] when I saw tree-setter is configured through require nbim tree-setter config
[02:06:10] setup this is why I don't like the Neo-bim if it said you have everything
[02:06:17] directly in init.lua then put the require nbim tree-setter config setup block
[02:06:23] after your plugin manager loads plugins
[02:06:26] not before
[02:06:27] yeah I told you
[02:06:48] it's like I don't know what to do with it
[02:06:50] I'm fine
[02:06:51] it's not valid
[02:06:54] that's what I was trying to tell her
[02:06:56] I was like what the hell are you talking about
[02:06:57] you can't put all this in a block like this
[02:07:05] no you cannot
[02:07:21] Attempt to call an inverse stack trace, 9.45, because of the stupid quote, the thing.
[02:07:29] Charming braces, blow it up.
[02:07:40] Use a bunch of containers, yep.
[02:07:48] You don't paste the block by itself unless the plug-in manager expects a table of plug-in specs.
[02:07:53] The braces are only because the example is written in LazyVim plug-in spec.
[02:07:56] Well, then, fuck you.
[02:07:58] You should just have the setup call.
[02:08:03] Requirements used to convey.
[02:08:06] We just did this.
[02:08:07] So instead of this, have this.
[02:08:11] Why didn't you just tell me that in the beginning?
[02:08:12] Dummy.
[02:08:14] Don't tell her I said that.
[02:08:18] Got those.
[02:08:36] After restarting Neo-BIM, do TS update.
[02:08:43] There we go.
[02:08:47] Oh, it's compiling. Did you see that?
[02:08:49] Ah, that's interesting.
[02:08:52] TS update.
[02:08:55] All parses updated.
[02:08:58] Omap.
[02:08:59] Yeah, I rerun
[02:09:04] a TS map every time.
[02:09:05] It says no fat. No, man, you should just say this. Nope.
[02:09:07] I don't. There's no fucking
[02:09:09] AF.
[02:09:10] God damn it.
[02:09:17] Omap shows nothing.
[02:09:19] By this time, I'm going to be able to write an entire Lua plugin.
[02:09:23] I don't want to learn how to write Lua plugins.
[02:09:28] I just want to fucking work.
[02:09:29] I want to just select it.
[02:09:30] AF.
[02:09:30] I have a feeling text objects is an old thing.
[02:09:36] If you're going to put this after your plugin manager, I did that.
[02:09:47] The simple set of styles is the plugins current remaining included blah, blah, blah.
[02:09:51] Keep your Procari as the same.
[02:09:53] I have that already.
[02:09:54] This is exactly what we already had.
[02:09:58] She's just telling me what I already did.
[02:10:00] Setup, select, look, that equals true.
[02:10:09] After your plugin loads.
[02:10:17] We just did this.
[02:10:20] Chloe, stop janking my chain.
[02:10:25] Okay, so again, it gives us this error on line 59.
[02:10:37] Same as before.
[02:10:38] Same as before.
[02:10:40] It's like it can't do it.
[02:10:47] keep your pearl query
[02:10:58] that part of your team matches
[02:10:59] it did that
[02:11:00] yeah this does not work
[02:11:03] I already tried it
[02:11:04] we did all of this already
[02:11:06] I'm getting annoyed
[02:11:08] because I'm not
[02:11:19] I know why that has been
[02:11:20] that's because I'm not
[02:11:20] editing a thing
[02:11:22] here we go
[02:11:24] set up function equals one
[02:11:38] which is a problem.
[02:11:41] I think it should work without the STM query.
[02:11:45] It shows where you configure the mapping.
[02:11:51] I don't think it was an error.
[02:11:55] Perfect. That means this part works.
[02:11:58] Okay.
[02:11:58] What does it do if you create AFM graphics by itself?
[02:12:04] The current readme shows setup.
[02:12:07] like it is true we have this exact thing we have that already
[02:12:12] we have that that's already we have treasers like i just select
[02:12:17] uh text options we have this we have that chloe
[02:12:22] that's exactly what we have you already told me to do that
[02:12:26] my documentation pattern just swap them up and now start restart your event and check omap af
[02:12:36] you should see the mappings you can't oh map af okay it says there's an lbap af lua 37 line 59. okay
[02:12:49] uh and then x map x map yeah all right live 27 and them can't begin them lua 59.
[02:13:03] what was the other one 59
[02:13:06] 59 they're both 59.
[02:13:13] okay uh since your broker already exposed this function to outer inner just try the test
[02:13:19] the next test is just vaf
[02:13:22] as we're just configured okay so if we go into here i should be able to do vaf and it gives me this
[02:13:32] which is good because it's more than it was before but it says attempted index of nil value
[02:13:39] and this this is the error that they they are reported she keeps saying there's an error it
[02:13:45] doesn't work yeah it doesn't work because there's some problem with neobem kill surprise you know
[02:13:53] it's like look if you're going to make software don't release it until it works
[02:14:02] So, that's all I have to say about that.
[02:14:09] VFV10 killed your plugins.
[02:14:28] Of course it did.
[02:14:31] this is why i don't like neo-bim this is it's too complex it's like i do i really need all this but
[02:14:37] then you get it and you get addicted to it and then you're fucked because now you have to have
[02:14:41] it all the time everywhere that's and you know if i didn't know better it's like using an amber
[02:14:46] or green screen terminal for your whole life before color syntax highlighting like you don't
[02:14:50] care because he didn't know better.
[02:14:51] Or, I don't know.
[02:14:53] So, yeah.
[02:15:01] I wish I knew what people were doing.
[02:15:13] There's a bunch of people meeting, but it doesn't show what they're doing.
[02:15:20] Anyway, as a native package manager, of course it does.
[02:15:32] It's going to be beta software forever.
[02:15:36] I know, that's my biggest complaint about it.
[02:15:41] It's like, you know what?
[02:15:41] I'm happy to talk to you when you make production software.
[02:15:44] How many hours have I lost on this stupid little thing?
[02:15:50] you're running nightly bursts of neo-bim of course you are uh yeah that's it's crazy
[02:15:59] okay so there's a known issue with the nil nxp or the plugin is only partially configured
[02:16:08] or the surrounding text object table gets replaced instead of merge a lazy bim issue
[02:16:11] shows exactly that pattern configuring only one sub module led to attempt to attempt this
[02:16:16] fixes during text object content to fix this one config style consistency i've already read this
[02:16:23] three times she's told me the same thing if you're on a current vm tree setter objects main branch
[02:16:27] do this which i assume i am require look ahead
[02:16:32] uh then do this that matches the current plugin docs which show required tree setter setup and
[02:16:39] then separate key maps if instead you're using the older tree setter configs then stick to the style
[02:16:46] and do not also use the new tree sitter
[02:16:51] tech setup path in the same config
[02:16:53] I don't even know what that means
[02:16:55] the plugin ecosystem around tree sitter
[02:16:57] has changed over time
[02:16:57] and mixing the old one and new ones
[02:16:59] has broken the shit out of everybody
[02:17:00] because NeoBIM
[02:17:02] the other big gotcha
[02:17:06] if your plugin manager emerges ops badly
[02:17:07] it will break too in practice
[02:17:09] so
[02:17:10] yeah
[02:17:13] is your remote updated?
[02:17:14] I'll give you a go
[02:17:16] remember what my dot piles it's I mean no
[02:17:27] so I know I was in the middle of cleaning it up and I'm using the cleanup
[02:17:37] branch and i never really merged it right now i'm like trying all kinds of shit so
[02:17:51] honestly all i wanted to do is add af and if to bash and pearl that's all i want i don't care how
[02:17:58] do it and that is it so yeah yeah my vim config is in there already yeah and the stuff that the
[02:18:10] stuff that's there is relatively recent it's in it's in the cleanup branch um
[02:18:16] but this is valuable enough to me to want to learn to want to like supper
[02:18:26] okay no such file or directory
[02:18:29] wait what oh i'm gonna go program whoopsie-daisy
[02:18:36] maybe attempt to index a nil
[02:18:51] so pasted in the whole initluide gpt i could try that let's do that
[02:19:05] ah
[02:19:13] all right now yes you can pick us both set of styles turned on at once and that's the first
[02:19:21] thing i have to fix uh manual vims says that's three layers of trying to drive for the same
[02:19:29] feature the current vim future object shows the new style also specific area you'll get from
[02:19:34] share though is the same family as the known nevim trigger such a selection bug
[02:19:37] here's a clean version i'd use in your init lua um that was a brilliant idea such a simple one but
[02:19:49] such a brilliant one just add just send the whole thing there and punt sports metaphor from a guy
[02:19:56] that doesn't do smart sports metaphors all right watch that fix everything
[02:20:03] yeah nope i mean it came pretty damn close though
[02:20:13] Uh, still same nil error with VAP.
[02:20:19] Uh, I stopped finding it and use Vim native text object and said it's more reliable than
[02:20:28] TreeSitter.
[02:20:29] You think?
[02:20:30] Even the AI is bagging on NeoVim.
[02:20:38] Like, fuck TreeSitter.
[02:20:43] Don't use it.
[02:20:43] Yeah, at this point, I don't think your Perl query is the problem.
[02:20:49] Your captors are loading.
[02:20:50] Your nodim is right.
[02:20:51] The error is now inside shared.lua.
[02:20:53] NeoVim is fucking you.
[02:20:54] There's an open bug.
[02:20:56] A couple of important bits.
[02:20:57] Your config should be one stop.
[02:20:59] We already talked about this.
[02:21:00] Strip down version should be whatever.
[02:21:06] It literally is saying exactly what it already said.
[02:21:13] Actually, this is fantastic.
[02:21:29] This is a 100% Perl solution that would travel with my Vim as well.
[02:21:33] Yeah.
[02:21:35] Perl around function report.
[02:21:43] This would have to be only in Pearl, though.
[02:21:50] Yep.
[02:22:13] if you don't need
[02:22:17] I don't need AF
[02:22:19] I don't need AF
[02:22:22] yeah we need
[02:22:30] the pearl version
[02:22:31] I mean I could do a bash one too
[02:22:36] what do we do
[02:22:40] with Lua and HBCRML
[02:22:41] it's just i'm just co-working i was just writing some pearl and i decided i was gonna like do a
[02:22:46] thing uh i was gonna do i was writing some pearl and i was like doing a wraparound and now i'm
[02:22:51] doing lua if you don't like it then don't watch this is what co-working is sometimes i'm like
[02:23:01] randomly drinking coffee and talking it's like it's co-working you know we we try to stay on
[02:23:06] topic but we don't always um all right so let's do this let's say
[02:23:12] yeah i'm gonna get rid of all that jazz out of my lua there's a complete waste of time
[02:23:20] absolute waste of time this is one of the people ask me why i hate neovim this is one of the
[02:23:26] reasons this is a main reason because it doesn't fucking work it has built-in bugs all over the
[02:23:32] place and you like waste time trying to configure around it and then they break it and by making a
[02:23:37] new release and they don't give a shit that's pretty much the neo vim way it always has been
[02:23:42] since the beginning and i want to get work done i don't want to fuck around with their shitty beta
[02:23:47] software i'm glad everybody got to see this because this is why i hate neo vim when it works
[02:23:59] is awesome but most of the time it doesn't work and it's not user error we just spent an hour and
[02:24:04] a half if not more figuring out that it's a bug in the tree center implementation
[02:24:10] so you know what do i do to even get it back i don't even know so
[02:24:26] the worst part is you can't even bring this up if you bring this up with the creators
[02:24:29] they'll like start apologizing they will never own their errors they'll be like oh
[02:24:34] that's you know well you're not paying for it so
[02:24:37] okay then don't get me to want to use it then
[02:24:44] i'm just i'm just trying to you know do a thing then i know this the safest way to do this is not
[02:24:54] put any line returns in your in your functions and then you can just use dap and it works no matter
[02:24:58] what on anything this is why so many of my so much of my code doesn't have lines in it because
[02:25:04] selecting out entire blocks like that super easy another thing would be a lot of people
[02:25:08] would just do this right they just do that and then they do yank you know or they do they do
[02:25:14] like um i don't know no that doesn't even work yeah you can do that that's like two two things
[02:25:24] and then you can yank that delete that i mean there's you know there's things you can do
[02:25:29] and i'm also looking at work stuff all right uh plus neovim is totally slow you know how hard
[02:25:44] how slow it is to upload shit i like opened files the other day and it was i bashed this
[02:25:49] specifically it was like taking like a half a second to load every time and people ask me all
[02:25:54] the time why do you go out and in of your files all the time because that's the natural way to do
[02:25:58] vim editing you know you don't open some big 30 000 line file and edit it with the editor and go
[02:26:04] back and forth and out all the time that's that's that's emacs territory you know that's not how
[02:26:10] bi was designed to be open and closed really quickly and you know you add a bunch of tree
[02:26:16] shitting and you know you're you're done it's it completely against the whole the whole reason for
[02:26:22] existence for the program for the project anyway enough enough complaining i'm just gonna have to
[02:26:28] get used to doing the other stuff and i'll just i'll just do this kind of stuff which i don't like
[02:26:34] but whatever all right let's go back to coding then i it really sucks because when i'm in go i
[02:26:40] can be anywhere in here and i can do daf and i can delete the whole function and go on you know why
[02:26:44] Because Go has a kick-ass parser and tree AST creator built in
[02:26:52] that's not tied to any tree-sitter algorithm.
[02:26:55] It's super fucking awesome.
[02:26:58] And it has been there since before Neovim was a baby.
[02:27:01] Anyway.
[02:27:04] The answers make it defend them, yeah.
[02:27:11] Anyway, so let's go finish this and actually get something done.
[02:27:18] All right, so we are going to write a function that determines whether we are in batch mode or not.
[02:27:27] And that's what I want to do.
[02:27:33] I want to go delete this, and I couldn't do it because I was in the wrong place, right?
[02:27:41] so all right so we have get batch mode sub implementation now the thing that is cool
[02:27:49] about did you see what it did so this this is actually you know what this is actually probably
[02:27:53] good enough so like if i want to delete a whole function i can write the whole function as a
[02:27:57] single thing and my pearl tidy will fix it up so i don't i don't really need to freak out okay so
[02:28:05] we're going to write the what the batch mode criterion are
[02:28:19] so in our case if an environment variable has been set
[02:28:26] trying to figure out what the environment variable is
[02:28:35] Mm-hmm.
[02:28:59] We're going to look for an environment variable.
[02:29:01] This is really easy code.
[02:29:05] and then we're also going to look for option
[02:29:26] look for get ups option
[02:29:30] look for server.
[02:30:00] What were we doing before?
[02:30:23] Oh, oh, oh, oh.
[02:30:30] I...
[02:31:00] I don't know.
[02:31:30] So, I think we can do this, we can say, do, do, do, do, let's see.
[02:31:59] An environment variable, if that exists, then return pbs, otherwise return slurm.
[02:32:29] no
[02:32:32] we do an and here actually
[02:32:34] so that's the
[02:32:38] first one
[02:32:39] if that environment variable is detected
[02:32:44] oh it's that device
[02:32:47] yeah the Neo
[02:32:51] I haven't looked at the Neo
[02:32:54] I don't think the Neo could
[02:32:56] stream and I think
[02:32:58] streaming is a is a mandatory thing for all technologists even if you're just streaming
[02:33:03] uh stuff privately to your internal team over teams
[02:33:07] um too much of all that if you're a platform engineer and you can't run minicube on your laptop
[02:33:18] i mean it really depends on how connected you're going to be at all times
[02:33:28] i i i have enough my next work machine is going to be in air because
[02:33:35] all of my work for work i connect in and i don't need to stream and and i can share enough i don't
[02:33:43] need to do a lot of the live streaming and the editing and the other things that i do
[02:33:46] like right now you know with obs and stuff like that so um if you're buying your own personal
[02:33:56] machine i would i would go with a with a pro personally but that's just me
[02:34:01] uh especially like if you're going to run like a bm you're going to run like a windows bm
[02:34:09] to practice windows stuff and thing but that you know that's if you're just if you're just
[02:34:15] doing coding and you're connecting to the cloud and you're not ever going to stream then yeah an
[02:34:19] air is probably fine and again that's what i'm going to get at work because it's super light
[02:34:23] one of the reasons i want to get it is because if i ever do a bike trip or a backpacking trip i
[02:34:27] could just take my work computer and my starlink mini and i'd be fine i could get my entire work
[02:34:32] done and i couldn't stream it but i could get my entire work done um but yeah until until i actually
[02:34:40] have one i don't know how powerful it is it would be great to try it out but can't really do that
[02:34:44] uh look for global
[02:34:53] Thank you.
[02:35:23] Thank you.
[02:35:53] Mm-hmm.
[02:36:23] so that's a global
[02:36:53] Thank you.
[02:37:23] there's something else to do
[02:37:41] to check where there's PBS mode
[02:37:43] I need to look for the server
[02:38:02] where am I missing it
[02:38:13] I don't have a mic
[02:38:21] thanks for the fall
[02:38:23] oh you were just talking about that
[02:38:28] alright sorry PBS
[02:38:31] I hate the latter one
[02:38:32] yeah me too
[02:38:34] I'm in the middle of converting right now
[02:38:38] so I'm actually writing some code
[02:38:40] we're writing code
[02:38:42] to inject into our existing pearl code that calls pbs to branch and and do and do slurm stuff
[02:38:49] um and then i'm all about the slurm in fact tonight uh i want to get my my clip thing working
[02:38:58] it's a go project that i've just got to wrap up and then um beyond that i'm gonna do i'm i'm gonna
[02:39:06] to start setting some slurm stuff up to work because i i need to write the next generation
[02:39:12] of api integration code for our slurm and i need to have the slurm instance running at home
[02:39:17] so i might i might pull everything out and and do that
[02:39:24] i gotta find my switch and my my laptop might mean my my towers over there but i don't know
[02:39:32] so anyway i'm getting confused i'm going but that's coming though right now i'm just writing
[02:39:37] a couple like quick and dirty functions to to determine we we we have a it's a pretty
[02:39:43] complicated architecture but we have a lot of things that call into our pbs framework and some
[02:39:49] of them are from a bunch of pearl legacy cgi code and some of them are from command line tools uh
[02:39:54] that wrap the the you know the q whatever the q tool the q commands for pbs and we we've added a
[02:40:03] bunch of um a layer on top of that and we're actually we we they they went ahead and they
[02:40:11] did dash slurm and they added uh versions of everything with the dash slurm and the name and
[02:40:15] that's a mistake because all that stuff's going to have to get merged
[02:40:20] and they haven't been thinking about how that code has to live together in the same file
[02:40:24] um and for most of it and that's it's going to hit because it's going to hold us from
[02:40:29] from doing a full integration um and the the the branch point is at what point do you
[02:40:38] tell that this the job ids in fact i'm going to be writing some code about java you know translation
[02:40:45] uh because we need to you know we need to write to write some code that translates into different
[02:40:51] slurm job ids which are totally different than pbs job ids um and all the tools the tools that
[02:40:58] delete that cancel the things these tools that um you know submit jobs and one of the things i want
[02:41:05] to rewrite is our job submission code which is is technically somebody else's task but it's not
[02:41:12] integrated and so it it has to be running as a separate file which means it won't ever be able
[02:41:18] to be merged back into the master um submission tool and i've gotta i've gotta i gotta figure
[02:41:25] how to fix that and none of our code is testable because it hasn't been it was written by operations
[02:41:30] people that doesn't have um it's not testable code it hasn't been written in functions
[02:41:36] in any way in fact one of the things i want to test right now they actually they actually have
[02:41:40] a database connection happening if you import a module without even calling anything which is
[02:41:46] totally broken so i i have to confirm that that's true and then i have to encapsulate that connection
[02:41:53] code and fix that because that's completely untestable and they'll you know so it's 100
[02:42:01] legacy temp solutions it's built with it and you know i don't want to air all the dirty laundry
[02:42:07] here but but yeah this is we got to figure out we can't just throw the whole thing away
[02:42:12] pbs is going to be with us for a year or more probably um and we're kind of competing against
[02:42:19] another team that's trying to do everything in unicorn which is absolutely hilarious
[02:42:23] unicorn is shit unicorn is hit with a capital s-h-i-t if you if you play if you're going to
[02:42:33] use unicorn get ready for a career limiting move that's all i have to say about that and it's like
[02:42:41] a no-brainer to use slurm over it you don't you don't see nvidia investing billions of dollars
[02:42:47] in unicorn it's a joke and this other team that we're competing against is pushing it hard they're
[02:42:58] like oh yeah it's so easy you just do this and this i'm like you guys do not know what you're
[02:43:02] talking about i trust nvidia nvidia put their money behind slurm not unicorn fucking unicorn
[02:43:11] i'm going to stop talking now all right so
[02:43:16] missing right curlier square bracket where oh here it is
[02:43:22] uh the service thing how can they not know that i just don't understand how can they be so stupid
[02:43:35] how can this even be a competition this is what it is okay so um there's one other factor
[02:43:46] uh ping server that i have to get my head around there there's a bunch of criteria to decide we
[02:43:55] need one universal function that everything can call to know whether it's being called in pbs mode
[02:44:03] or a slurm mode and we don't have we if we have a job id we have a beautiful function
[02:44:13] which i actually i'm going to write here
[02:44:15] because i'm actually going to put this function in here because this is absolutely gorgeous
[02:44:21] uh that i wrote because i was dying
[02:44:29] because nobody could tell us what is the criteria for a job id to be slurm versus
[02:44:35] uh pbs right so i created an enumeration in pearl
[02:44:43] uh and actually i'm gonna this this is good i will i will share i i'm gonna be because i want
[02:44:55] want to show you how to write testable pro code if you if you are dealing with pbs and slurm
[02:45:00] this is a really really good function infer job type okay so what this does is
[02:45:10] well it it takes it looks at the job id the incoming job id
[02:45:17] ID. And then it it decides what type you are using. Right? Yeah, so
[02:45:35] and we added something. So we also return the job ID, the
[02:45:44] munged job ID. So the new job ID. I'm going to do job ID. And
[02:45:54] then type. I mean, if we get this far, we're going to return
[02:46:06] Invalid job, invalid job.
[02:46:14] And you're like, well, what the hell is that?
[02:46:16] It's an enumeration.
[02:46:17] I'll show you.
[02:46:18] It's a constant I'm going to do.
[02:46:19] ID.
[02:46:21] All right.
[02:46:24] So that's the default.
[02:46:24] Only use it once.
[02:46:28] HBC batch ID only use it once.
[02:46:32] Yes.
[02:46:32] Okay, so first of all, we'll just do a little bit of safety here to find a job ID.
[02:46:43] So just to make sure it's a thing.
[02:46:45] Actually, we don't need to do that.
[02:47:02] we don't need to do that
[02:47:05] yeah i just realized that was overkill so
[02:47:15] all right so we have this really convoluted code first of all we need to to to specify our
[02:47:24] our uh what we're exporting here so we're going to be exporting slurm job
[02:47:33] slurm array job
[02:47:37] slurm array parent job
[02:47:42] and then we need to have pbs job
[02:47:48] and a pbs array job
[02:47:54] and we can set these up as constants so in the begin here we can use these as constants
[02:48:09] um and then we have invalid job so we're going to export all these to anything that uses this
[02:48:18] module and use constant sexually let's do it here use constant you can translate this
[02:48:31] code into whatever ai can help you translate into python or whatever whatever you guys
[02:48:37] used, but got to help you if you do. Valid job equals zero. Slurm job. Slurm job equals
[02:49:01] one. I wish it would auto format. Oh, it does. Gosh, why do I have this at work? I don't
[02:49:10] have my fixer set at work. I got to do that. Yeah. He's not a lot of expression. What the
[02:49:20] Oh, yes, it is.
[02:49:23] Oh, sorry, Pearl.
[02:49:29] So we have Slurm job, Slurm Array job, Slurm Array parent
[02:49:37] job, PBS job, PBS Array job.
[02:49:45] So we can actually even add other types here.
[02:49:50] And if we get like a different version of PBS, like we have PBS19, PBS26, my pro skills
[02:50:01] are still immediate.
[02:50:02] Right.
[02:50:06] All this function is going to do is return, it's going to infer the job type by looking
[02:50:12] at the job ID.
[02:50:14] And then it's going to change the job ID, if necessary, into the type of job ID that's expected.
[02:50:21] So, because we have some caveats in our system.
[02:50:28] We have some, you know, not caveats, some exceptions.
[02:50:31] That's a better word there.
[02:50:32] So this is basically an enumeration, four man's enumeration.
[02:50:45] this is a format's enumeration uh and then we we export all those one two three four five
[02:50:51] three four five six okay so now we can return all the steps all right so we start by returning about
[02:50:58] if we get that far we return it about a job type that means somebody submitted something
[02:51:01] that doesn't you know it's not a thing any of them are using uh i don't know
[02:51:08] and then dash v
[02:51:10] to dot one neo vim zero dot ten that's probably ancient
[02:51:16] yeah
[02:51:19] so we're going to use pearl's fantastic regular expression support for this um
[02:51:28] i'm going to knock this out really quick
[02:51:37] so let's do the easy ones first first of all if it is a slurm job so we have different kinds
[02:51:45] of jobs actually you know what let's write some test code for this right away let's write test
[02:51:50] code for this right away let's write the test code first and i'll show you what i mean so we're
[02:51:57] going to write uh let's write infer actually you can have your ai help you with this write me a
[02:52:05] test for uh dot t file in pearl for prove that checks uh infer job type uh which returns
[02:52:24] uh an int
[02:52:25] an int and a string
[02:52:30] so you need a dot t file to use prove
[02:52:35] and we're going to do this we're going to done testing so this is a standard test case for
[02:52:42] pearl these things have been around forever uh and for job type
[02:52:52] type.t uh we use pi 5.434 right
[02:52:59] yeah okay so uh use your module so we're going to use hbc batch which is in the same directory
[02:53:16] can't locate batching ink um we need to do the
[02:53:20] uh add a file bin uh to find the lib relative to the test script
[02:53:41] there we go find bin
[02:53:42] oh
[02:53:50] i i have to update my device like right now
[02:53:56] oh maybe not okay so um
[02:54:09] we could just use lib dot if we wanted because it's in the same directory
[02:54:12] normally tesco in the t directory which we should probably do
[02:54:20] um make directory t move in for t
[02:54:29] And then, yeah, we can do find bin relative to bin, uselib, dash, dash.
[02:54:39] I think just dash, dash.
[02:54:47] Can't locate HPGNink.
[02:54:56] Um, you mean it already is there, proven, prove t.
[02:55:02] Uh, if you touch it up, return tree value, infer object, oh, right.
[02:55:07] Uh, so module, modules need to return one.
[02:55:12] Uh, there we go, undefined subroutine, infer job call, type at line nine.
[02:55:20] Okay, so the reason is because we didn't, we didn't export it yet.
[02:55:24] uh infer job type proof t okay i'm gonna find subroutine or dot called at line nine
[02:55:32] what am i doing wrong
[02:55:37] and for job type oh wait
[02:55:44] i can't still can't find the module i don't know what's up with that
[02:55:53] and 11 or later
[02:55:56] chapter updating uh brew upgrade
[02:56:04] then vim
[02:56:07] you're saying none of my tree sitter stuff is even working
[02:56:12] interesting
[02:56:15] i wonder if the tree sitter stuff will work without any additions
[02:56:23] my youtube feed
[02:56:27] who is this random person
[02:56:30] wait what
[02:56:32] now it's blowing up
[02:56:35] now Lua just does
[02:56:39] now nothing works at all
[02:56:41] paste toggle
[02:56:47] line 104
[02:56:52] my vim rc
[02:56:52] yeah what else is new upgraded vim and blew the fuck up
[02:57:00] about that's about right
[02:57:04] i can't even edit my file
[02:57:11] and it let us see editor lua zero lua end mixing and call it blah blah blah
[02:57:18] paste toggle is not supported removed why isn't paste toggle supported
[02:57:26] why isn't paste toggle supported
[02:57:36] that's stupid
[02:57:46] they got rid of it
[02:57:49] because they felt like it
[02:57:52] oh don't you love that
[02:57:56] let's remove something
[02:57:58] that's been in vim since the dawn of fucking time
[02:58:06] I've been using you for months now more than a year actually so if you're just
[02:58:11] joining yeah we don't need it anymore we're just gonna rip it out what happens
[02:58:23] if I'm on a system that doesn't have neo vim this is the kind of thing that
[02:58:27] annoys me that should be it should not blow up on the vim RC it should let it
[02:58:33] stay and it should allow you to change it in the lua they can in it lua because i then i can't no
[02:58:41] i just lost my paste toggle on old systems my vim rc won't work that's why i'm gonna leave a
[02:58:46] comment it out it's totally stupid that design decision is the reason i hate neovims that they
[02:58:51] make decisions that are so short-sighted and limited in scope like oh i'm on a machine it's
[02:58:58] It's got all the NeoVim shit I want on it.
[02:59:00] And I don't have to take my RC files anywhere.
[02:59:02] That is such a childlike opinion about how to use your editor.
[02:59:08] Written by somebody who learned Lua and Roblox and then made an editor.
[02:59:13] Hide it behind has NeoVim.
[02:59:18] Okay, a great idea.
[02:59:19] Let's do that.
[02:59:20] Let's do that.
[02:59:22] That's much better.
[02:59:23] Yep, I like that better.
[02:59:28] I like it better.
[02:59:30] It's much better.
[02:59:32] And they make these sweeping authoritative decisions
[02:59:37] without even thinking about backward compatibility.
[02:59:39] It's totally...
[02:59:42] The project is an insane disaster.
[02:59:44] It would never survive in the production world.
[02:59:48] But I'm still using it because I love it.
[02:59:51] It's a bunch of kids who have no...
[02:59:57] expectations for stability and production level quality so anybody who is grown up and had to
[03:00:08] live with that and grown up and decided no i'm not going to add anything unless it's
[03:00:13] back compatible you have to face this shit so you know i'm sorry i'm done complaining
[03:00:20] i've said my piece the people at the neo-bim project hate my hate my guts they they like
[03:00:26] canceled me a million times i don't care if they if they want to be popular they need to listen to
[03:00:32] people who work in production who make probably four times the money they make actually editing
[03:00:38] files in vi and vim on enterprise systems and they need to pay attention if they want to be taken
[03:00:43] seriously otherwise they're just going to be another snot nose roblox lua loving application
[03:00:54] that was pretty harsh but it you know this is a place for me to be harsh i don't talk like this
[03:01:04] at work by the way i talk like this here i talk like this here like well i'm not gonna hire you
[03:01:09] if i know how you really feel that's fine i'm not asking to work for you i'm gonna retire
[03:01:14] and make 80 grand a year retired on social security
[03:01:23] so i'm not afraid of your opinions of me and how i'm going to get a job or not with you
[03:01:29] i'm sorry this is like really really bad thing to say i should not have said that but too late
[03:01:37] i i i don't care paste toggles back on so we're gonna hide it what is it it's uh it's i already
[03:01:47] have i forgot about this i have this stuff already over and all over the place yeah it
[03:01:52] has neovim here we go um i don't think i need a plug-in for this
[03:01:59] i think we could just do has neovim
[03:02:04] yeah i think we could just do that one i don't even use paste toggle that much to be completely
[03:02:12] honest because i just type paste i don't like going up to the up key to type it i'd rather type
[03:02:18] the whole word paste every time if i have to but normally you don't that's taken care of nowadays
[03:02:25] so how about that if if not has is that how you do it i don't know vim rc very well never really
[03:02:34] learned it am i working cubicle yep i hated it at least vim is still moving maybe it will catch up
[03:02:42] i don't know i yeah vim is kind of still moving yeah i mean i i don't dislike neo vim i'm telling
[03:02:51] you i like it i just wish the project were more professional and they're like well they're all
[03:02:56] doing it for free in their spare time yeah i know so is linux um anyway did i do that right
[03:03:12] we're going to find out i'm going to open a file it's going to blow the up again yep nope i did it
[03:03:19] wrong oh i don't like it i don't like it no that's a syntax error on my part bad rob
[03:03:27] stop complaining write write good code get good noob user error user error i put phi
[03:03:35] this is not shell script oh my god i'm so bad there we go that was totally my bad my bad
[03:03:49] okay there we go we're happy now rob is my spirit animal
[03:03:55] you must be an old fart or old at heart as they say i know people that are old apart i one of my
[03:04:09] favorite people that i work with is old at heart yeah he's already a grumpy curmudgeon and he's
[03:04:15] like in his 20s he has opinions he's nice about it but he has opinions man
[03:04:23] and they're good opinions most of the time
[03:04:26] yeah
[03:04:28] most of the time they're really good opinions
[03:04:29] okay so
[03:04:31] what am I doing
[03:04:33] I'm committing this, get this set up
[03:04:35] actually let's
[03:04:37] yeah let's see if it works
[03:04:40] I did miss
[03:04:43] oh you caught it already, I didn't even see your comment
[03:04:45] thank you for that
[03:04:46] yeah
[03:04:49] yeah
[03:04:51] yeah
[03:04:52] Yeah.
[03:04:52] Anyway, what's next?
[03:04:54] Let's do, um,
[03:04:56] let's see.
[03:04:59] What do I want to do?
[03:05:00] I want to try my Perl thing first.
[03:05:02] I want to get my Perl thing to work,
[03:05:06] and then I'll come back to this script.
[03:05:08] I think my machine's not going to blow up.
[03:05:11] I'm on the last defer of the mandatory system update on my Mac at work.
[03:05:18] Everybody always jokes about it,
[03:05:20] Because I put it off to the last possible minute.
[03:05:22] It's like, no, no, another day, another day.
[03:05:25] And then it was like, no.
[03:05:26] Oh, and it forces you to go down at the wrong time
[03:05:29] like in the middle of a meeting or something.
[03:05:30] I have done that so many times.
[03:05:36] Get batch mode.
[03:05:39] Insufferable job type.
[03:05:42] How about this?
[03:05:43] V-A-F.
[03:05:44] Oh, that would have been too good.
[03:05:46] How about this?
[03:05:47] Oh, map.
[03:05:48] A-F.
[03:05:49] No mapping.
[03:05:50] you know why because we pulled out a code out chai should i should i go back and do what she told me
[03:05:56] cero what's up yeah epiphany at work you're working on a camera system
[03:06:03] it took it upon yourself to fix the issue good for you i found out wait what what
[03:06:11] 500-bit share? Hell, I could almost buy a Big Mac for that.
[03:06:15] That's very nice of you. Thank you. I already knew to find exactly where the issue was in the
[03:06:25] main network. Now, the Bible's solution to fix the issue is all the issues no one wanted to solve.
[03:06:28] This is a misunderstanding. Engineering. Here I come. Seabear. Okay. All right, Seabear. You know
[03:06:34] I love you, right? You know I love you, but I want to remind you of something, okay? Do you
[03:06:40] remember when I was crossing the country and I was driving my car and you were whining that you
[03:06:45] were never going to have a job and you were all depressed and you were all sad. Do you remember
[03:06:49] that? I want you to take a moment and remember that moment and realize how far you've come.
[03:06:55] Seriously, the entire chat was like, we all felt for you. We were all worried about you.
[03:07:03] We were like, no, you can do this. You can make it happen. And here you are owning it, dude.
[03:07:09] you're totally owning it and it's like awesome it's awesome thank you for sharing that
[03:07:14] because it just shows everybody who's been following your journey that it ain't over till
[03:07:20] it's over and you just got to keep plugging away you might not think you're able to do it
[03:07:25] but somebody out there needs you what you got you just got to keep working at it anyway i'm done
[03:07:30] i just think it's so funny because your tone today is so different than it was a year ago
[03:07:38] was it a year ago was it two years i can't remember and i'm the same way you guys remember
[03:07:43] me like sobby old rob you know in his bathroom in his kitchen crying his eyes out because he
[03:07:49] lost his wife and everything pathetic rob you know we all go through it we all go through it
[03:07:57] we all go oh what was me what's gonna happen blah blah blah blah blah blah and then we like
[03:08:01] all of a sudden we're on top of the world that's all i i had to say something about that but
[03:08:07] thank you for the cheers i really appreciate that um yeah so i mean you're giving me a lot
[03:08:14] of credit there hey zebra if you want you can go uh put that in the nice things
[03:08:19] um you know what let's make a discussion group for that
[03:08:23] i'm just going to do it really quick
[03:08:27] rather than having to add um a thing if you click on discussions on the beginner boost
[03:08:35] uh plug for beginner boost every sunday at noon my time or 2 p.m eastern
[03:08:41] beginner boost your name conversation jobs fair seeking tech jobs
[03:08:47] another price specific tools are hybrid jobs a lot of good discussions happening here
[03:08:52] uh new conversation employment general ideas polls
[03:08:59] show and tell get started um nice things
[03:09:05] um if you have something nice to report about anything that has happened directly or indirectly
[03:09:20] because uh of the boost um please and please add it here so we can collect them
[03:09:34] and read them when we get sad
[03:09:38] that's what it is i already made one uh there are already
[03:09:50] already um some collected
[03:09:54] let's see
[03:09:59] rvx rob slash nice
[03:10:04] because i don't you know i don't make a lot of money so i mean i do but not from this
[03:10:13] so i want to retire and like let this be my main income besides social security
[03:10:20] um
[03:10:23] let's see if we can
[03:10:26] click them and read them when we get
[03:10:28] sad there are already some collected
[03:10:30] thank you
[03:10:33] and then I should write a little
[03:10:36] happy face
[03:10:37] or that how about that
[03:10:39] prayer hands why is it not
[03:10:42] working there we go
[03:10:43] uh okay
[03:10:47] nice things wait
[03:10:49] i have a i have a feeling that something's happening
[03:10:54] nope we're still good okay anyway if you want to do that go add to the show and tell
[03:11:00] uh it just makes i mean you don't have to obviously it's just just just nice
[03:11:08] anyway what are we doing we are going back to
[03:11:12] to, what are we doing?
[03:11:15] Oh, we're going to try to do DAF.
[03:11:17] So I have a question.
[03:11:19] Chai, are you still there?
[03:11:19] Chai's probably not there anymore.
[03:11:21] What I want to know is
[03:11:24] if I should try all of Chloe's stuff or not.
[03:11:26] So which one do you think I should do?
[03:11:31] Is that the new one or the old one?
[03:11:42] What the hell?
[03:11:44] Go to bed, shite.
[03:11:46] Actually, I have to sit up until two or three myself lately.
[03:11:52] I just don't get tired.
[03:11:53] I don't know.
[03:11:55] All right, let's get this doing.
[03:11:57] You think you're doing the simple config for tree setter, right?
[03:12:00] Can you repeat the simple tree setter config for nvim 11?
[03:12:12] i was on 10 should be like you dummy who's on
[03:12:19] uh yep
[03:12:23] um
[03:12:28] let's see okay neil m11 change the true source up but simply working config is very small
[03:12:39] Put this in your net law after your plugins loaded
[03:12:42] Okay, this is the one this is the one we had originally and it didn't work as I was using an old version
[03:12:47] bad on me bad Robert Robert
[03:12:51] Wait, I want to do it here. No
[03:12:56] To do to do to do text objects
[03:13:07] make sure those are there too got you mrc edit you you are on text objects are on uh code ts
[03:13:17] update it just update happens automatically that's what this is about when my thing loads so i don't
[03:13:21] need to do that uh pro query your pro query file keep this good that makes me happy it was not a
[03:13:29] a waste of time. PerltsUpdate, run these. Update, update, update, update, update, update,
[03:13:37] update, update, update. You see something like code AF function outer. All right, here
[03:13:45] we go. I'm excited. Good feeling gone. You guys watched a documentary about Spielberg?
[03:13:59] it's super interesting argument required well
[03:14:07] it says yeah
[03:14:14] pro parts are already available would you like to reinstall I mean okay
[03:14:23] Downloading the tree sitter for Pearl.
[03:14:25] Shrait and Bash is said.
[03:14:29] I'm going to do both.
[03:14:31] So there.
[03:14:33] I want my clips back.
[03:14:35] MTS.
[03:14:41] Update.
[03:14:43] All parts are up to date.
[03:14:45] And the moment of truth.
[03:14:48] No map being found.
[03:14:53] Oh, I'm not happy.
[03:14:56] No mapping.
[03:15:00] I am sad.
[03:15:04] I am very sad.
[03:15:09] Yep.
[03:15:13] No mapping found.
[03:15:15] She's going to make me do the whole thing again.
[03:15:23] dude i know we did it all right am i is it turned off or something
[03:15:30] and it will highlight true text objects true and look ahead true key maps af if
[03:15:46] have i i don't know maybe i'm doing it wrong this is a practical fix oh here we go it's doing the
[03:15:56] same thing it did last time the exact same thing that it did last time it's got it's like stuck
[03:16:02] in a loop it's like no that's not gonna work you have to use this old thing this old thing here
[03:16:07] it did exact thing the exact same thing last time
[03:16:12] yeah all right there we go so oh map yeah yeah i found it that time
[03:16:23] vaf oh snap
[03:16:27] oh all right wait
[03:16:32] yes finally thanks chai it's like uh did you upgrade it
[03:16:41] oh my god my life is so much happier now
[03:16:49] does it do inner i bet it does d-i-f it does it does inner too oh my lord
[03:16:59] life is pain and then you die
[03:17:05] so happy with that
[03:17:10] yeah wait uh-oh it's not working
[03:17:19] It's not. Watch.
[03:17:21] Oh, no, it worked.
[03:17:24] Did I do GAP on accident?
[03:17:25] I think I did.
[03:17:27] Yeah, the thing that's so great about it,
[03:17:31] see how it has blank lines?
[03:17:32] That's what I love about it.
[03:17:34] Now, will it work in Bash?
[03:17:37] This is a true story.
[03:17:39] We have to know this, and then I'll commit it,
[03:17:41] and you guys can copy it.
[03:17:42] Thank you, Chite. Thank you, thank you, thank you.
[03:17:45] Yeah.
[03:17:49] Actually, you know what, let's see here, requires, what is it, 11 or above?
[03:18:15] 0.11.
[03:18:17] Remember all that yelling I was making about Neolium sucking ass
[03:18:22] and running the older version?
[03:18:23] Yeah, that's why the team doesn't like me.
[03:18:28] They're like, you're not even using the latest minor version.
[03:18:32] It's like, we have no backward compatibility promises to anyone.
[03:18:40] That's why you'll never see a 1.0.
[03:18:42] We don't operate like that.
[03:18:45] There'll be a 0.110 before there's going to be a 1.0.
[03:18:49] They don't care.
[03:18:56] It's like, whatever.
[03:18:57] All right, so I got to do the pro one.
[03:18:59] I mean, the bash one.
[03:19:00] Yeah, we got to make a bash one.
[03:19:03] How can we do that really quick?
[03:19:06] I'm going to go into the clip program.
[03:19:08] I'm going to go in my old clip program.
[03:19:10] This is my old bash code.
[03:19:11] Here's the function, right?
[03:19:13] So let's do this.
[03:19:15] df oh holy shit wait undo it already knows about batch functions
[03:19:23] are you saying it might not have needed the text object thing at all
[03:19:30] i think you might be right you see how all these functions have no white space in them
[03:19:37] you know why because i didn't have df but now i can do this
[03:19:42] make them actually readable.
[03:19:45] I am not proud.
[03:19:51] I am not proud, people.
[03:19:52] Yeah, put the boost up.
[03:19:57] Let's pin that.
[03:19:58] All right, so the reason
[03:20:03] I don't make readable shellcode
[03:20:05] is because I've never been able to do this.
[03:20:07] Watch.
[03:20:07] D-A-F.
[03:20:12] you can move it around you can like move it around I could do I can grab the
[03:20:16] whole function and move it around instead of having to make it all all
[03:20:19] slurmed in together each other yeah oh my god that is so awesome awesome that
[03:20:27] was worth all the wasted time now because I'm so happy I don't think you
[03:20:32] need the SCM file yeah I'm gonna keep it but I don't think I need it either I
[03:20:36] think it knows about it yeah I think the newer version probably has better
[03:20:41] handling for that. In fact, I think I might be screwing it up by having it because I noticed
[03:20:46] it didn't grab the intercept. It grabbed the block itself too. I'm going to try to remove it.
[03:20:52] Where is it? Where, where is it? Where, where, where be it? SCM
[03:21:01] Um, move, text subjects, SEM.
[03:21:09] Yeah, oh, yeah, it's a temp.
[03:21:13] And let's see.
[03:21:17] I seriously doubt TA app.
[03:21:20] Oh, look at that.
[03:21:22] Doesn't know about it.
[03:21:24] Looks like Perl doesn't have one.
[03:21:25] Bash has one, but there's not a built in one for Perl.
[03:21:28] I'm glad I kept it.
[03:21:31] yippers yippers all right well we're gonna move that back
[03:21:36] text objects
[03:21:41] that makes sense though neovim could give a shit about pearl they removed pearl support
[03:21:48] pearl support used to be in built into them and they ripped it out for no reason
[03:21:52] i put that in my review of like stupid things that you know else they ripped out the smiley face
[03:21:58] who does that who does that what morbid person thinks that the smiley face has to go
[03:22:05] yep so i had to make my own all right well now we know so
[03:22:15] i need to make a video about that like right now
[03:22:23] all right so i'm gonna make a video you ready you guys ready oh i need to make i need to change my
[03:22:29] title retitle uh retitle uh tips should we say or should we say here i could say
[03:22:48] What are we going to say?
[03:22:51] Wait, what?
[03:22:54] TextBub, they have a subset?
[03:22:59] Well, is that because I don't have it in?
[03:23:06] Before I make this video, let me make sure I'm doing it right.
[03:23:08] They don't have DAF though, right?
[03:23:18] let me go look really quick
[03:23:19] oh god that's all they have am i going to have to make a commit to the neovim tree center project
[03:23:35] we need to make a commit to this
[03:23:48] I feel like I need to do that now.
[03:23:53] I'm going to be an official committer to like...
[03:24:00] All we have to do is add our couple lines to it and we're done.
[03:24:04] I feel like I want to do that now because I don't want to wait.
[03:24:11] The only problem I have with that is that it's not doing what I want it to do.
[03:24:18] So what we wanted to do is not grab the block.
[03:24:20] So actually, if we're going to do this, I'm going to change this thing.
[03:24:25] So what should the icon be?
[03:24:29] Fire.
[03:24:34] uh adding uh af and i have to pearl uh neo vim tree sitter
[03:24:50] that's gonna pull up my thing like it always does
[03:24:56] oh shit
[03:24:59] that's not gonna be good enough
[03:25:04] This is what I need.
[03:25:05] Continue, continue, close.
[03:25:11] All right, did it work?
[03:25:14] And is it changing my overlay?
[03:25:18] All right, so let's go add that.
[03:25:24] That changes my title on, it changes my GitHub status,
[03:25:32] my twitch title and my youtube title all at the same time yeah i bi-coded that the other day
[03:25:38] let's make it work for us then i can commit absolutely
[03:25:42] chai absolutely agree so what i want is
[03:25:50] okay okay let me tell you the problem with it right now
[03:25:57] like when i do it so when i do i f v i f you see how it grabs the blocks i don't want those i want
[03:26:05] the stuff inside of the blocks that's what pearl does pearl that goes grabs the stuff inside so
[03:26:11] you can like copy the guts to something else um and that's what i'm trying to get to
[03:26:23] and i don't know what that means i think if we do v va app is correct that's perfect it's absolutely
[03:26:33] golden um but let's do tree inspect tree so we've got so here's
[03:26:44] what we need to do is figure out how to do that and then go inside of it and i don't know how to do
[03:26:51] that that's actually asked the ai maybe she knows what if i want i have not to include the braces
[03:27:05] yeah
[03:27:13] so it said he captures yep she's telling me what it does
[03:27:21] oh wow wait what better pearl tree sir query what this does for this pearl
[03:27:27] body wait what body block
[03:27:33] function inner what the hell
[03:27:37] you can also capture multiple statements well yeah if you want it even tighter
[03:27:51] But the first version is usually enough.
[03:27:56] Go quick sanity check in Spectre.
[03:27:58] And verify the structure looks like this name, body block.
[03:28:03] Yeah.
[03:28:03] After recording, they had a TS update.
[03:28:06] Yep.
[03:28:08] All right, let's try it.
[03:28:09] That can't...
[03:28:12] Good old AI.
[03:28:13] SCM, where are you?
[03:28:21] A declaration statement named bodyblock.
[03:28:34] I mean...
[03:28:45] Pu-pu-pu-pu-t, tu-tu-t, ts, update.
[03:29:00] What parts of the day?
[03:29:04] Is it update or something else?
[03:29:06] Yep, that's it.
[03:29:08] Alright, test it out.
[03:29:12] Test it out.
[03:29:13] V-I-F.
[03:29:15] Nope.
[03:29:16] V-I-F. Nope.
[03:29:19] Not it.
[03:29:22] That is not it.
[03:29:24] It must be the second one.
[03:29:25] This must be it.
[03:29:28] This is like better, I bet.
[03:29:32] She's bullshit, as usual.
[03:29:34] Bull-oh-shit.
[03:29:38] Nope, also bullshit.
[03:29:46] What the hell?
[03:29:49] No! She's so dumb!
[03:30:02] That does not
[03:30:06] work. Oh, right. I'm sorry.
[03:30:08] I need food.
[03:30:10] I need food.
[03:30:12] I need like a smoothie that's got
[03:30:16] vegetables or something.
[03:30:18] Like blueberries.
[03:30:19] Something good for me.
[03:30:21] Um...
[03:30:29] What are we doing here?
[03:30:32] What is happening
[03:30:34] exact to MULF?
[03:30:35] Always included braces.
[03:30:40] Queries can't magically trim
[03:30:43] delimiters of a node unless you can't find a custom range.
[03:30:46] To fix it, it didn't make range.
[03:30:49] What the hell is this?
[03:30:51] I mean,
[03:30:55] why didn't you tell me that in the first place?
[03:30:57] Huh?
[03:31:02] why you no tell me that now i try again i try you make me happy take stents
[03:31:11] vif still doesn't work yeah none of it works now yeah
[03:31:21] yeah whoops ts update the v-i-f no v-a-f wait v-a-f works v-i-f also doesn't work
[03:31:37] sorry no joy you dumb ai
[03:31:43] talk about no i like fresco style but no i stopped eating i'm eating vegetarian
[03:31:53] these days actually except for fish i ate a fish fish
[03:31:56] yeah i'm gonna go have some almonds i'm gonna get some almonds to tide me over
[03:32:06] i think i have coffee left but i didn't drink too much of that it makes me crazy
[03:32:09] like really crazy
[03:32:12] ooh I have wasabi omens
[03:32:15] I have wasabi omens
[03:32:17] yeah you guys like those?
[03:32:19] super good
[03:32:20] yo what's up
[03:32:23] talking
[03:32:27] talking to backstage
[03:32:30] Ape Ridge
[03:32:39] Two streamers in this house.
[03:32:42] Hmm.
[03:32:46] What was I doing?
[03:32:50] Oh, she's doing the thing where she punts and says do it in pro instead.
[03:32:56] Screw her.
[03:33:09] Hmm.
[03:33:10] Nope.
[03:33:20] I still think
[03:33:26] this is doable.
[03:33:30] You know, it is because
[03:33:33] there was no token for the inner part of the block.
[03:33:39] you know what I mean
[03:33:43] I think we should just do the AF and call it a day
[03:33:52] just commit that one
[03:33:54] I don't really use inner anyway
[03:33:55] because in Perl you never actually
[03:33:58] care about the argument's signature line
[03:34:00] because it's just sub name
[03:34:02] yeah I'm still sick a little bit
[03:34:05] yeah let's do that
[03:34:07] let's just like
[03:34:08] I mean, fuck IAF, I don't care.
[03:34:10] Ironically, DAF works on this.
[03:34:16] Yeah.
[03:34:20] That's all we have to add.
[03:34:26] It's just like one line.
[03:34:27] God, we got to add that.
[03:34:38] We need to, yeah, we need to clone, uh, actually we need to fork it before we clone it.
[03:34:59] I haven't done an actual GitHub contrivia in a long time, so let's do that.
[03:35:03] Let's just, we got to fork tree sitter first.
[03:35:07] When I do contributions, usually the branch is in our same org,
[03:35:12] and that's a totally different workflow.
[03:35:16] So I got to fork this, first of all.
[03:35:21] God, I don't even remember what I'm doing.
[03:35:24] In fact, GitHub has a fork command, I think.
[03:35:28] Nope.
[03:35:33] repo fork um hell it's just easier to click on it
[03:35:43] uh come on roberts what do i need to do here fork or queue
[03:35:55] here's six subjects is available uh description blah blah copy the main branch only great pork
[03:36:04] thank you chai god you stayed up forever thank you that really helps i appreciate it
[03:36:10] you should go to bed take good care of your health unlike me um
[03:36:20] You know, OK, so then I can just do this.
[03:36:25] I can say clone in Vim tree server text objects.
[03:36:30] There we are.
[03:36:47] All right, so, and where were we when we found that thing?
[03:36:52] Somebody found it already.
[03:36:52] The exact line that needed to be changed.
[03:36:57] It was under blob main, query's Perltext objects.
[03:37:02] I guess you need to make a branch.
[03:37:07] How do you do the fork?
[03:37:10] You have to make a branch and then submit your branch, right?
[03:37:12] Or do you do it to main first?
[03:37:15] I don't remember.
[03:37:17] How do I make a fork contribution?
[03:37:26] I can't remember.
[03:37:27] I don't know the method.
[03:37:29] It's pretty straightforward.
[03:37:37] Git clone did that.
[03:37:38] And clone your forks original repo at upstream.
[03:37:43] You're right, that's what we need to do.
[03:37:45] That's the part I always miss.
[03:37:47] Um, yeah, I always forget that.
[03:37:53] This is different.
[03:37:54] Current remote, add, upstream, intercom, uh, was it TreeSitter?
[03:38:14] nbem tree sitter can you believe i'm going to be a neobem contributor
[03:38:18] for the pearl module sounds about right
[03:38:23] oh god um
[03:38:27] remote upstream already exists nice and that's because i've worked it
[03:38:35] uh yeah origin upstream get remote upstream
[03:38:44] Wait.
[03:38:45] Uh, oh.
[03:38:49] Git remote dash v.
[03:38:52] Upstream goes to the patch and the push.
[03:38:56] Um, upstream origin.
[03:38:57] Origin is, this is my origin.
[03:38:58] Okie dokie.
[03:39:00] Uh, git remote dash v.
[03:39:01] If you see the origin report, create a branch up for your chain.
[03:39:04] Uh, check out, uh, no, switch dash c is way better.
[03:39:08] Um, make your changes and commit.
[03:39:14] Um, yeah, uh, get switched, let's see, um, RxRob, add, Perl, app, um, and then, and
[03:39:43] Then?
[03:39:43] Then for the magic moment.
[03:39:49] The magic moment.
[03:39:51] What happened?
[03:39:51] We like went back.
[03:39:52] Oh wait, wrong one.
[03:39:54] There's another SCM.
[03:39:57] Where is it?
[03:39:58] Oh, it must be over here.
[03:40:02] Yeah.
[03:40:03] That's the one.
[03:40:05] Okay.
[03:40:09] Okay.
[03:40:10] Wait, what?
[03:40:13] now what
[03:40:19] now what
[03:40:21] get on with it
[03:40:24] where is it
[03:40:28] it's under queries
[03:40:29] queries
[03:40:29] queries
[03:40:30] queries
[03:40:31] query
[03:40:33] text objects
[03:40:34] booyah
[03:40:36] booyah
[03:40:38] function outer
[03:40:40] um
[03:40:42] yep
[03:40:44] I don't know if you need
[03:40:50] the other mappings as well
[03:40:52] get commit
[03:41:01] what is it
[03:41:06] is it an add
[03:41:07] is it a chore
[03:41:09] is it a fix
[03:41:11] add Perl AF
[03:41:16] get push
[03:41:20] push it real good
[03:41:26] origin rbx as AF
[03:41:30] to make a PR
[03:41:33] create a pull request
[03:41:37] get it by going to
[03:41:39] yeah now the PR is the next thing
[03:41:44] so I need to figure out how to submit the PR
[03:41:45] I get push
[03:41:47] I did that, origin did that, now go to the
[03:41:49] GitHub and see your button, create port requests
[03:41:51] click that and GitHub will open a PR
[03:41:54] for your branch against the upstream
[03:41:55] main repo
[03:41:56] yep
[03:42:00] keeping your work up to date
[03:42:02] yep so then we can do
[03:42:07] oh let's do this instead let's do
[03:42:11] wait
[03:42:14] how can i do it from the command line
[03:42:18] can i create the pr against upstream from gh command line i think you can
[03:42:31] repo using github cli
[03:42:36] gpk repeat create repo yeah so this is or you can do dash b dash capital b per branch
[03:42:48] um pre-ser objects header branch
[03:42:53] that's quite a bit to do i don't necessarily want to do that i'll just go there and click
[03:43:00] on a bunch of stuff instead when they're batching where they sell I will detect
[03:43:07] upstream your footwork relationship crunch what are you kidding me all right
[03:43:12] ghpr create let's go for it required a fixed product creating for requests for
[03:43:20] blah into main prompting directly create pull requests for blah blah blah into into main in
[03:43:34] nvm tree sitter oh yeah no no no that's that's right that's what we want yeah that's exactly what
[03:43:45] Oh my god, no, I'm not doing that.
[03:43:50] Yeah.
[03:43:55] You don't want to end, man.
[03:44:15] And then we're going to go get
[03:44:45] Okay, we're going to finish our contribution in under a few
[03:44:48] minutes. All right, so let's go look at my init.lua. Wait. Yes.
[03:45:00] Okay.
[03:45:15] And we can go paste, paste it.
[03:45:21] Bing, bing, bing, bing, bing, bing.
[03:45:24] Wait, wrong one.
[03:45:27] All right, so bing, bing.
[03:45:28] There we go.
[03:45:34] This allows you to add a little useful way of key combos,
[03:45:45] um yeah uh geez yeah yeah um i think that works actually right let me try it oh shit this is gonna
[03:46:10] be awesome. I just commented out that whole function in four keystrokes. Oh my god. GCAM.
[03:46:22] GCAM. And I just keep doing the next one. Holy mori. Horimori, Batman.
[03:46:33] It goes to the next one, though. I don't like that.
[03:46:40] V-A-F
[03:46:44] Y-A-F
[03:46:47] 7-Line Yanks
[03:46:51] D-A-F
[03:46:52] Those are the main ones
[03:46:55] Y-A-F
[03:47:00] G-A-F
[03:47:02] U-C-A-F
[03:47:04] How about this one?
[03:47:09] Oh, shit.
[03:47:10] Wait.
[03:47:11] Um.
[03:47:14] Um.
[03:47:19] Doo-doo-doo-doo-doo-doo-doo.
[03:47:39] All right, how's that?
[03:48:03] Submit.
[03:48:06] Booyah, that's my port request.
[03:48:09] Now how do I need to tell them to know about it?
[03:48:12] Streaming useful check back jrdiv.
[03:48:16] And here's some seeing accidental commits.
[03:48:21] If anything get work from me, here's work.
[03:48:25] All right, watch this.
[03:48:26] GHPR view web.
[03:48:29] Boom, it's gonna open it up at the remote location.
[03:48:32] I love the GH tool.
[03:48:36] you're not using the gh tool since they were all do you use get work tree i do i don't use it a lot
[03:48:42] but i do like it um it takes some getting i i usually just make another repo
[03:48:51] so and my git skill i am not a git sensei by any means um
[03:49:02] uh failing after six seconds what why is the linter failing
[03:49:12] i didn't break anything
[03:49:16] what is that
[03:49:30] why is that passing the lunar
[03:49:33] inquiring minds want to know
[03:49:41] one successful check and finally it passed it passed the linter eventually it
[03:49:57] it failed failed and then it passed
[03:50:01] what was getting lented
[03:50:05] set up a job the documentation is out of date it's not my fault
[03:50:13] copy the generator docs from the job summary into your branch and commit them
[03:50:19] process complete exit one new built-in text objects empty was written
[03:50:27] i'm missing something the project it's like some project requirement to document your thing
[03:50:34] yeah i don't know what's going on there it's like gotta be part of the contributor docs
[03:50:40] i mean check docs dip yeah
[03:50:45] checks
[03:50:49] yeah what do you mean docstiff do you have a specific
[03:50:57] it's probably on the main project and i just need to read it there's like some
[03:51:08] requirement or something there's like some contributor thing
[03:51:12] when i was in the failed pop line to check the doc the docstiff
[03:51:18] all right let's try that um
[03:51:21] there's a toggle for the dip i did not see it oh oh oh i know i know what you're talking about
[03:51:29] i gotta find it now oh there's only five requests damn it i failed i fail all these
[03:51:36] So it's failed to add text topics feature.
[03:51:39] Checks failed, required, new details.
[03:51:51] Lint error process completed.
[03:52:01] created directories, run make format query, process
[03:52:09] complete with Xcode 1.
[03:52:10] Why?
[03:52:12] Did I have an extra thing in there?
[03:52:14] I mean, what the fuck?
[03:52:30] It doesn't like trailing spaces or some shit.
[03:52:33] I had the trailing space and it's unhappy.
[03:52:36] Is that it?
[03:52:37] I mean.
[03:52:41] I hope they have squashes going on.
[03:53:00] i imagine that's not the only one though
[03:53:08] let's go check the pr again
[03:53:14] i'll just change okay that's better checks it's running the lua linter pile oh hey look
[03:53:23] it was it didn't want the fucking trailing space
[03:53:28] that was it
[03:53:30] that was it
[03:53:32] I guess that's fine
[03:53:35] I mean whatever
[03:53:38] that's a little frustrating
[03:53:42] I mean it was like the simple
[03:53:45] how can I fuck up the simplest
[03:53:47] the simplest PR in history
[03:53:49] my one line PR
[03:53:53] and I still fell to linter
[03:53:57] oh my god you got to be kidding me i have to only be doing it from the latest ubuntu
[03:54:03] docstip documentation is out of date copy the generated docs from the job summary
[03:54:11] into your branch and commit them oh here we go
[03:54:16] built in wait okay
[03:54:27] What the hell does it want me to add?
[03:54:36] Copy the generated docs from the job summary into your branch and commit them.
[03:54:57] yeah they want me to commit docs manually i have to they want me to actually do this dip
[03:55:08] new built-in text objects.md was written did it did it write it to the to the um pr
[03:55:22] this is i've never seen anything like this like here we generated some docs for you go get them
[03:55:28] i mean i see why they're doing it but copy the generate
[03:55:36] copy the generated docs from job summary into your branch and commit them
[03:55:42] the job summary
[03:55:47] complete job
[03:55:52] Where is the job summary?
[03:56:03] Repo, rethink.
[03:56:22] oh boy well i'm not on ubuntu for starters
[03:56:30] no partial for language apex
[03:56:37] this is insane this is i just want to make a one-line change i don't want to update your
[03:56:51] fucking documentation?
[03:56:52] Wait, you found it?
[03:56:56] Yeah.
[03:57:11] Get to end group.
[03:57:15] She's about documentation.
[03:57:16] She's updated.
[03:57:18] c i regenerated documentation about differences from what is committed
[03:57:21] you do not need to run make docs locally okay go to the summary tab in the workflow run
[03:57:28] um okay
[03:57:35] okay
[03:57:39] summary
[03:57:47] oopsie and then what
[03:57:49] copy the updated content paste it into the corresponding file on your branch
[03:57:56] and commit and push the changes what updated content
[03:58:08] go to the summary okay go to the summary pages of workflow copy the updated
[03:58:16] content i'm on the summary page copy the account paste it into the corresponding file under match
[03:58:22] commit and push generated content built-in text objects.md get dip patch style
[03:58:44] assign enter assignment enter assignment enter we don't have an assignment enter
[03:58:47] pearl
[03:58:53] do we do we name it assignment i don't think we did
[03:59:08] function outer it's wrong it's the output from what you were looking at earlier that's
[03:59:14] the patch format right but i what i don't understand is do they just want me to apply
[03:59:20] the dip i guess all right fine uh i mean
[03:59:38] Uh, patch sumnip.
[03:59:41] What am I patching?
[03:59:49] Did I do it wrong?
[03:59:51] Built-in text objects.
[03:59:57] Patching pal, get the...
[04:00:07] okay why is it doing that I have no idea that's like really weird
[04:00:14] I mean this is a patch style right here
[04:00:23] the generator docs this is it says generator docs right so
[04:00:31] what I don't understand is why why am I putting all this tab stuff in here
[04:00:35] Um, anyway, let's, let's see what happens.
[04:00:42] Um, yeah, yeah, commit, SM, docs, uh, update, builds,
[04:01:05] I hope they do squash eMERGE.
[04:01:08] Yeah, let's go check.
[04:01:18] Pull requests.
[04:01:27] Linting little files.
[04:01:35] my god it passed it passed i i don't even know what i did but it passed that's all that matters
[04:01:49] so yeah
[04:01:52] woohoo it's like four whole pull requests to this project and i am like no five
[04:02:03] and and i am one of three that actually passed the linter i feel so good about myself
[04:02:09] this was made this this pr was on december 2025 you know how long it's going to take for this to
[04:02:19] get added so yeah i'll tell you what i'm going to start using my version of this because then
[04:02:29] i don't have to with my my my my event my other files yeah watch it's like if i if i wait
[04:02:38] so i can do this i can use my plug my branch i can use instead of this i can use mine yeah so there
[04:02:50] all right drops i'm gonna use rwx robs version so there i need to fix my clip like immediately
[04:02:59] um fmg server text already installed no it's not not the new fancy one
[04:03:10] anyway okay if this if this works then strictly speaking
[04:03:26] i'd be able to get rid of mine right so
[04:03:29] uh scm yeah move queries pearl oh wait wait wait no the wrong robert
[04:03:42] all right you're gonna hurt yourself don't don't try too hard okay
[04:03:46] all right here we go this guy all right no no
[04:03:54] Where are you?
[04:03:57] That's not it.
[04:03:59] I think that's it.
[04:04:03] Is that it?
[04:04:05] I think that's the one.
[04:04:08] Yeah.
[04:04:09] Move that to temp.
[04:04:11] Right?
[04:04:13] And now, if we do this, it'll break it.
[04:04:16] Or wheel it.
[04:04:17] Oh, shit.
[04:04:20] See, we broke it.
[04:04:21] Uh-oh.
[04:04:22] that means it's not loading my new fangled one it's not seeing my new fangled one yet why
[04:04:28] i wanted to see my new one i want to start using my branch please
[04:04:39] you know what
[04:04:47] I think I made a PR
[04:04:50] and it's not against my
[04:04:52] branch
[04:04:53] I didn't put it in my branch
[04:04:56] I didn't commit it to my upstream
[04:05:01] if that makes sense
[04:05:03] base upstreaming
[04:05:08] I don't think it's in mine, actually.
[04:05:10] Yeah.
[04:05:16] Because it hasn't been merged.
[04:05:19] This is kind of a question I have.
[04:05:30] So how do I merge the branch PR into my main so I can start using it while the upstream PR is approved?
[04:05:49] I don't know. I don't know how to do that.
[04:05:53] color well uh fix growth go check out main
[04:05:56] that's merge upstream make sure the main is up to date
[04:06:00] merge your branch merge for extension get merge okay i'm actually going to merge a rebase
[04:06:09] get push origin main push it to your fork okay now your first main includes this fix
[04:06:18] so you can use immediately can target your specific commit hash in the tree center repo
[04:06:24] i bet you probably could i bet you probably could but more generally speaking i want to know how to
[04:06:29] do this so get merge fix pearl text object wait
[04:06:47] already up to date um oh wait i need to get i gotta get the main yeah get switch main
[04:06:51] i could i could rebase it no no i can't rebase this is a merge
[04:06:58] no roberts i could do a merge dash dash rebase if i wanted i think i don't know
[04:07:10] right so you push origin main this is a little bit backwards i'm used to doing this other direction
[04:07:18] all right now now i think
[04:07:22] i don't know but i think if i do this plug
[04:07:27] update it'll go grab the latest oh plug clean required okay if you say so
[04:07:40] uh oh
[04:07:44] invalid uri
[04:07:49] i don't have that uri anymore
[04:07:52] search for invalid plugins delete all directories
[04:07:57] that sounds scary but okay
[04:08:01] now what sit and wait
[04:08:10] That was fast.
[04:08:11] All right.
[04:08:14] Plug update.
[04:08:17] Post update hook for inventory.
[04:08:23] Okay.
[04:08:24] All right.
[04:08:27] Now, can I edit my thing or no?
[04:08:28] V-A-F.
[04:08:31] Yes!
[04:08:32] Okay.
[04:08:33] It's got my change in there.
[04:08:36] You're non-m committed to you player, arg.
[04:08:41] Yep.
[04:08:44] All right, so now I am using my fork.
[04:08:47] And you should use my fork, too, if you're coding in Perl.
[04:08:52] ShamWow guy.
[04:08:54] And you can use my fork, too, my one-line commit.
[04:09:00] All right, so get the status.
[04:09:06] right we're we're packing back to where we were i i need to take a break i need to go get make some
[04:09:11] eat some food or something i'm gonna eat uh it's only four o'clock but i i do kind of want to go
[04:09:17] eat something uh i'm gonna i probably make some wait we're out of eggs actually i just have to
[04:09:25] make a smoothie yeah i need to go make a smoothie and do that and when we come back spent all that
[04:09:32] day making a commit we come back we're going to finish the hbc batch stuff um yeah
[04:09:41] and then i i need to actually start i need to i need to get slurm installed tonight
[04:09:46] i need to finish my my clips program and i need to get my my slurm installed tonight
[04:09:52] uh so i mean you guys can wait what do you think should i have you guys nobody's really talking so
[04:10:02] i could just kill the stream and then come back uh that might be better because people get
[04:10:09] notifications why don't we do that i love that i have this now
[04:10:14] i cannot wait to put that in my stuff to take to work which reminds me i need to clean up my
[04:10:24] my dot files so i can load them at work i need to finish my upgrade there's a lot of stuff i
[04:10:29] to catch up on i've i've been putting off a bunch of tech stuff for a while since i moved here
[04:10:34] and it's kind of probably time for me to pick up that stuff and do it
[04:10:37] uh which is going to take a lot of my own personal time
[04:10:41] oh i'm just i'm just catching up on the outage here really quick let me read about it
[04:10:59] Thank you.
[04:11:29] aptainer setup seems to be the problem we have we have a uh calculon calculon is seg faulting
[04:11:39] it's you know general protection faulting and an aptainer and a pbs job that's run via aptainer
[04:11:48] and we're still trying to figure that out we've been spending the whole day trying to do this
[04:11:54] um i've been doing primarily research to figure that out um
[04:11:58] but uh but yeah
[04:12:03] okay i said no configuration is not available
[04:12:14] and when we worked that is weird why would i just let you work as a bit
[04:12:24] yeah it looks like they're it looks like they're debugging pbs more than they're debugging slurm
[04:12:32] uh pbs is is blowing up from aptainer jobs from jobs running in aptainer versus docker or whatever
[04:12:43] that is the problem we're having
[04:12:50] companies in case of ongoing maintenance
[04:12:52] summer kids app uh just one uh balancer ip working because r.i.p
[04:13:00] i've turned for dh1 oh damn
[04:13:05] performing seo stricts we all need to do that for me we're still in ip range i do need to do
[04:13:13] some grip on that stuff yeah what they are we can switch back to cpu
[04:13:20] God, I've got so many things to work on.
[04:13:25] I need to get the final version of Grafana running.
[04:13:28] And, uh,
[04:13:31] yeah.
[04:13:37] Um, yep.
[04:13:50] you might
[04:14:20] Thank you.
[04:14:50] Thank you.
[04:15:20] yep
[04:15:34] i'm looking up i'm just some new stories came in i'm just looking them up
[04:15:42] this is a co-working stream right you guys see the category co-working
[04:15:50] that means that I randomly do shit that is boring
[04:15:54] because that's what co-working is.
[04:15:56] I have about five stories and they're all different.
[04:16:04] And then we also have this outage that is preventing us from testing.
[04:16:09] Fixing an arrangement special program from testing.
[04:16:14] LVIP misarrange.
[04:16:20] Unassigned Kubernetes and KTAPs, yes.
[04:16:27] I don't think I can fix the load balancer.
[04:16:50] Thank you.
[04:17:20] Thank you.
[04:17:50] Thank you.
[04:18:20] I need to set up the...
[04:18:50] Thank you.
[04:19:20] Thank you.
[04:19:50] Thank you.
[04:20:20] Only one of us has access to run the DAX or jobs, even do the testing, and that person's
[04:20:33] really busy in other meetings all the time, so we can't even do the test.
[04:20:50] Thank you.
[04:21:20] Thank you.
[04:21:50] Thank you.
[04:22:20] Thank you.
[04:22:50] Thank you.
[04:23:20] there's just a lively chat about the outage right now so it's not an outage I keep calling it an
[04:23:43] outage it's a it's a blocker it's like a serious blocker it's like a lost a thousand dollars a day
[04:23:49] blocker, so
[04:23:50] we're working on that right now.
[04:23:55] Oh, I can't share that.
[04:24:19] How you doing, Ornachola?
[04:24:21] Welcome for, thank you for the follow, I just noticed.
[04:24:23] I'm probably going to pick access and start swimming.
[04:24:26] We have access, access is already, an access request has already gone in,
[04:24:30] but somebody's got to kick ass.
[04:24:31] So somebody posted an animated GIF, it's pretty good.
[04:24:34] It's pretty good.
[04:24:39] It's like.
[04:24:40] Yeah.
[04:24:49] Thank you.
[04:25:19] Thank you.
[04:25:49] Yeah.
[04:25:50] I wonder if they're still around.
[04:25:58] That doesn't look like it.
[04:26:03] It's like they all went home.
[04:26:18] Thank you.
[04:26:48] I'm sorry.
[04:27:18] Thank you.
[04:27:48] Thank you.
[04:28:18] Thank you.
[04:28:48] anyway
[04:28:55] uh it's like
[04:28:58] it's like quiet everybody gone home they've all gone home they're not nobody's working on it
[04:29:06] so
[04:29:08] it's hard i gotta go back to my job type stuff
[04:29:13] so my pro refactoring i want to get this stuff done too
[04:29:18] go out for drinks with them
[04:29:21] Dynatrace yeah
[04:29:25] yeah it's funny we have a
[04:29:27] Dynatrace test project going on right now
[04:29:29] in fact
[04:29:31] we've been told to use that we're using
[04:29:33] Dynatrace for everything and
[04:29:35] they're trying to pull the plug on last
[04:29:37] the search and everybody's like no we need that too
[04:29:39] so
[04:29:41] yeah
[04:29:43] it sounds like pixels going through it
[04:29:45] it's 7 eastern yeah that's true
[04:29:47] i really want to work this issue this is the thing i i've been you know butsing around playing
[04:29:57] around with this pearl stuff and getting it done and playing with my editor and everything but
[04:30:00] it's largely because i have been sitting around waiting for them to set up a thread to go through
[04:30:06] the debugging process so that i can track it and everything because i'm not the one driving it i
[04:30:10] don't have access i can't run the tests there's only one person they won't pay for anybody else
[04:30:15] for that account on dagster to run the test and there's only one person and another person's
[04:30:19] request has gone through and has been deployed and they haven't put it through and the person
[04:30:23] who can run the test is super busy and can't run the test so we're in this big the most highest
[04:30:28] priority item on all of hbc's list is being totally blocked because only one person can run the test
[04:30:35] and and i can't do anything and it's frustrating because it is our number one priority i'm like
[04:30:41] what else can i do except for read about you know slurm binary incompatibilities with that
[04:30:45] not Slurm, with Aptainer incompatibilities with Calculon,
[04:30:49] which is what I was doing all morning.
[04:30:51] And I feel like I'm grasping at straws here.
[04:30:54] And then I shifted gears and I got into the Perl stuff
[04:30:56] and then I started having fun.
[04:30:57] So, I mean, we busted our ass to get everything ready
[04:31:04] to even start this testing.
[04:31:06] And now we're a week off of our testing
[04:31:08] because of this completely esoteric bug
[04:31:12] at the total binary level.
[04:31:15] and you know if I had it in my control I would have somebody we don't even have a paid support
[04:31:22] subscription with the slurm people but this we've determined this isn't a slurm thing
[04:31:26] I mean they don't think it's the slurm thing but it could be the way the slurm is doing something
[04:31:34] to the job before obtainer gets a hold of it before it hits the kernel we don't know there's
[04:31:39] like so many layers like four layers of abstraction before the job hits any at the actual host
[04:31:44] machine. And it could be the crazy thing is, is that this only
[04:31:49] happens when the job is submitted from Daxter, but that's
[04:31:51] five levels up in the abstraction layer. So why? Why
[04:31:57] can't we recreate the error down below that mean that would
[04:31:59] suggest that it's something about Daxter, or possibly slur
[04:32:03] and before even gets obtainer.
[04:32:04] Five steps to ask a question percentage. So Daxter is a data
[04:32:12] orchestration platform building scheduling data pipelines.
[04:32:14] I ended testing as a test suite.
[04:32:16] What kind of testing do we have use it?
[04:32:44] All right.
[04:33:14] Thank you.
[04:33:44] Thank you.
[04:34:14] Thank you.
[04:34:44] Thank you.
[04:35:14] Thank you.
[04:35:44] Uh-oh, I'm losing my audio that I'm not even using.
[04:35:52] It's magic Erlang command.
[04:35:55] RabbitMQ, oh god.
[04:36:04] Yeah, that goes back quite a ways.
[04:36:14] Thank you.
[04:36:44] Thank you.
[04:37:14] Thank you.
[04:37:44] Uh...
[04:38:14] Thank you.
[04:38:44] I can't receive this.
[04:39:14] Thank you.
[04:39:44] Thank you.
[04:40:14] I think we should turn core dumps on
[04:40:18] I think we should turn core dumps on
[04:40:20] and then throw them at GDB
[04:40:22] like we used to
[04:40:23] and I don't know how they can make that happen
[04:40:26] I don't know who to talk to you about that
[04:40:27] that's what I wish
[04:40:30] they would do
[04:40:31] Thank you.
[04:41:01] Thank you.
[04:41:31] I don't know.
[04:42:01] We can't reproduce the error.
[04:42:02] Oh.
[04:42:05] I've got to go back to the pool stuff.
[04:42:10] I need some food.
[04:42:11] I'm going to go get some food and I'll be back.
[04:42:12] You limit for core dumps
[04:42:15] and then go to the admin and get the dump.
[04:42:17] What cluster?
[04:42:22] Kubernetes, SIRM, or PBS?
[04:42:31] i need food i'm stressed out i need to stop i need to stop i need to take a break
[04:42:42] i should probably turn it off before i do all that
[04:42:49] hello
[04:43:01] I'm going to make a smoothie.
[04:43:07] I'll be right back.
[04:43:08] What are you doing?
[04:43:09] It says everything is more issue now.
[04:43:15] Yeah.
[04:43:18] Yeah.
[04:43:25] But I have.
[04:43:31] yeah I need to I need to do some more stuff for fun this I can't think about this this is this is
[04:43:39] stuff that needs to be done but it's like annoying the hell out of me right now uh so I'm going to
[04:43:44] keep this window open and get status um
[04:44:01] You've got to hit the vid.
[04:44:24] See you, Padre.
[04:44:25] It's been great having you around.
[04:44:29] I know the problem. OK, so we because this is a distributed cluster, you know, batch submission, we have to lock the job to a specific node.
[04:44:39] And then that node we'd have to we'd have to do it. We'd have to cordon the other jobs up on the node, because if we start making cordon, I mean, I don't think the other jobs are going to cordon, but if we make a system configuration change on that node and any jobs that run on that, we want to make sure that.
[04:44:53] And I don't even know how to do PBS taints or whatever is necessary to lock down everything so that only our jobs are running on there just in order to get the core dump.
[04:45:02] And I don't even know what a core dump looks like when it comes from a container.
[04:45:05] I've never seen one.
[04:45:05] So that's where I'm coming from.
[04:45:08] It's a little bit weird to talk about like that.
[04:45:10] But that's kind of – I'm actually going to do some research on my own tonight to figure that out because I think pursuing the core dump thing is the most important thing.
[04:45:23] because that'll show us what is changing the LD library path
[04:45:27] to tell it to look in the wrong place for this thing
[04:45:30] because we have no visibility into that right now.
[04:45:32] Slurman has exclusive.
[04:45:36] Yeah, I mean, okay, so this is coming from Slurm.
[04:45:41] So that is like the layer above and then Slurm
[04:45:45] and then it hits obtainer after that.
[04:45:47] So we could in Slurm,
[04:45:49] I think we can actually pass the parameter to the Slurm job
[04:45:52] by way of parameters higher up
[04:45:55] to tell Slurm to just run on a specific node.
[04:45:58] I think we already have that capability.
[04:45:59] And then we could activate dumps on there
[04:46:04] as long as I know where to look for dumps.
[04:46:06] Because it, I mean, the whole point of a container
[04:46:10] is the core dumping and misbehaving
[04:46:12] is not going to hurt the system.
[04:46:14] And that makes me wonder where the core dumps go.
[04:46:16] I don't know.
[04:46:18] I have to figure that out.
[04:46:19] That's a containerized management question
[04:46:21] that I don't know.
[04:46:22] i i don't know what that does so because i mean i have some experience with containers obviously
[04:46:27] but not that level all my low level skill i mean i did three years of really great low level stuff
[04:46:32] for ibm and the chili team and i was i was spending the whole day in gdb and dmessage trying to figure
[04:46:38] out where the buttons were but there was no container involved and actually our customers
[04:46:42] would send me with semi courthouse and i would do the analysis on it to find out where the problem
[04:46:46] was and then I'd go, you know, rattle the cage of some C programmer.
[04:46:50] That was that was the extent of my job the last year I was there.
[04:46:56] We should capture the request body from the tax for the submit.
[04:47:01] And it's like to rerun it.
[04:47:04] That's what I wanted to do.
[04:47:16] I don't know.
[04:47:46] yeah i mean this it's at these moments that having a great team makes all the difference man
[04:48:04] my team is so funny they're so funny i love them they make they keep i mean it's like when stuff
[04:48:16] this goes down and there's like five layers of that unnecessary abstraction that you have no
[04:48:19] control over the only thing you can do is laugh about it and you know because it's so bad and it's
[04:48:28] anyway yeah as far as the batch file i we we talked about doing that we talked we to do that
[04:48:38] though we'd have to modify their image the theirs is the image that blows up so we either have to
[04:48:44] to recreate their image in a way to get it to blow up that uses strace or we'd have to figure
[04:48:50] out where to put the strace command in their image without affecting the image, right?
[04:48:55] Yeah.
[04:49:14] Thank you.
[04:49:44] Thank you.
[04:50:14] Thank you.
[04:50:44] Thank you.
[04:51:14] Thank you.
[04:51:44] yeah um if it's an obtainer image you can turn it into a sandbox image
[04:51:51] well we've run the same image with doctor don't get the problem it's only obtainer
[04:51:57] whatever the problem is is only obtainer or how obtainer is called which means if i i suspect
[04:52:05] there's something in the environment that's passed to obtainer that has a permissions
[04:52:11] issue or is over writing the LD library path and so it's the system that calls into
[04:52:19] obtainer that has a problem docker doesn't have the problem so you know
[04:52:25] Thank you.
[04:52:55] Thank you.
[04:53:25] the people have been trying to trace it the whole time but the jobs go away so fast we can't trace
[04:53:30] them anyway they're gone by that time so yeah
[04:53:35] this is this is crazy big blaster what's up it's in the big six you're off in the tech game
[04:53:48] yeah easy yeah that's that's standard anything anything go look at according to the bureau of
[04:53:58] labor statistics for the u.s government anything anything in data science uh it software development
[04:54:05] including system system admins it's like 90k every other job median salary is over 100
[04:54:10] most of them are $150 median salary
[04:54:13] so absolutely
[04:54:17] I don't know why you would think otherwise
[04:54:20] maybe try to lock it down with contained
[04:54:25] I mean it's worth a look
[04:54:34] I'm willing to try anything
[04:54:35] the problem is
[04:54:40] we don't we don't have a handle on how the obtain or container is getting run what parameters are
[04:54:46] being passed to the environment and how that's working because we don't this is a huge huge
[04:54:50] problem in in all enterprise computing right now is traceability and visibility because everything
[04:54:56] is so complicated nobody can see what's happening between the different pieces of abstraction
[04:55:02] whether it's just the kubernetes pods or you know multiple subsystems like we're seeing right now
[04:55:09] And it's the age of like filtering through system logs or spelunking through them or whatever.
[04:55:17] Those days are gone.
[04:55:18] So that's the problem here.
[04:55:24] This entire system was built with no visibility at any layer.
[04:55:28] And we can't see anything.
[04:55:32] And there's five layers of abstraction.
[04:55:36] so we're like scrambling to add those layers abstraction with add some logging of those
[04:55:41] layers so we can just see what the it's like it's equivalent of adding print statements to your
[04:55:45] like you know your c code because nobody steps through the trace that's like way too much
[04:55:51] you just put a print statement in the right place and keep moving it
[04:55:54] that was somebody asked what's the best what's your best debugging tool and everybody said printout
[04:56:02] Because. But you can't you can't do that.
[04:56:07] I got to get some. I got to get something to eat.
[04:56:09] This is crazy.
[04:56:11] I mean, I've been busting my head on this all day.
[04:56:14] I've been doing other things, too, but.
[04:56:17] I was busting my head on this yesterday, too,
[04:56:19] and I just feel like I'm not making any progress.
[04:56:21] And I think everybody feels that way at this point.
[04:56:24] We really don't know what to do.
[04:56:26] Everybody, everybody is trying to do the thing
[04:56:29] and then they're all getting burned out.
[04:56:32] So what's going to happen? I'm going to predict this. I think that the blame is going to end up landing on Aptainer.
[04:57:02] my question so maybe have 10 rows of environment bills can be used in control
[04:57:25] yeah that's right well it's beginning with ld library path i i
[04:57:32] yeah
[04:57:34] yep
[04:57:39] the only big pack got laid off
[04:57:42] he told me the joy of money is gone
[04:57:44] the last golden year in IT was 22
[04:57:48] what was he doing? web dev?
[04:57:49] he wasn't at HPC I'll tell you that
[04:57:53] we're hiring like crazy
[04:57:55] we hired a new person
[04:57:58] we just put another job posting
[04:57:59] we cannot get enough people
[04:58:00] so i don't know what was he doing fintech i'm not trying to be mean here i'm i'm trying to
[04:58:08] understand because i want to help guide people towards jobs that exist not ones that are going
[04:58:13] away overpaid software engineers are the ones that get cut first i've been watching that my
[04:58:21] whole career. During the crash of 2000, I switched over to operations and
[04:58:31] survived. When things are booming, work in software and see where all the money is.
[04:58:37] And then when they go bad, work in operations and keep things running so
[04:58:41] people can save money.
[04:58:43] Advertising will allow us to not deal with the registry. Maybe it can be
[04:58:49] serve directly in the file system no full time that part I do
[04:59:19] Thank you.
[04:59:49] Thank you.
[05:00:19] Thank you.
[05:00:49] Thank you.
[05:01:19] Thank you.
[05:01:49] Thank you.
[05:02:19] Thank you.
[05:02:49] Thank you.
[05:03:19] Thank you.
[05:03:49] Thank you.
[05:04:19] Thank you.
[05:04:49] Thank you.
[05:05:19] Thank you.
[05:05:49] Thank you.
[05:06:19] Thank you.
[05:06:49] yeah
[05:07:02] app obtain or compat
[05:07:06] oh I haven't heard about that
[05:07:19] Thank you.
[05:07:49] Thank you.
[05:08:19] Yeah, truckers, oh my god, yeah.
[05:08:49] AngularJS
[05:09:01] He's a trucker and still makes $100K
[05:09:07] Damn
[05:09:08] $100K is a trucker? Really?
[05:09:11] Wow
[05:09:13] That's super interesting
[05:09:19] when you're when you're doing your phd
[05:09:26] oh arjs is still super big in the enterprise yep it's one of those things that just won't go away
[05:09:43] like Pearl
[05:09:44] and Cobol
[05:09:49] and
[05:10:13] Thank you.
[05:10:43] yeah i think i'm trying to find our aptator compat because our docker stuff works
[05:10:52] so if our aptator compat is not set for docker that could be the problem right there
[05:10:58] your board track count yeah they're both good but i don't know either of them
[05:11:05] yeah i'll put bees on bunch of bitches all right i'll be back i'm not gonna be leaving here for a
[05:11:14] while this is a this is a big problem and i need to come prepared with research tomorrow and we're
[05:11:20] gonna have our stories due tomorrow too so uh i did go for a run this morning so i'm not neglecting
[05:11:30] my health i'm super paranoid streaming tech stuff because this is how i got out of shape
[05:12:00] Thank you.
[05:12:30] Thank you.
[05:13:00] Thank you.
[05:13:30] Thank you.
[05:14:00] Thank you.
[05:14:30] Thank you.
[05:15:00] Thank you.
[05:15:30] Thank you.
[05:16:00] Thank you.
[05:16:30] Thank you.
[05:17:00] Oh, I was getting cold in here because I'm dehydrated.
[05:17:20] I'm going to do some research.
[05:17:31] All right.
[05:17:50] I think I'm Mike again.
[05:17:52] Everybody about to watch half more.
[05:17:55] Yeah.
[05:17:57] I've been in this so much.
[05:18:01] All right, I'm not going to give this stuff away.
[05:18:03] I'm going to come back to the Slurm stuff.
[05:18:05] It's not fun, so I want to do some fun stuff for a little while.
[05:18:08] But I am going to come back to it tonight.
[05:18:11] It's only 5 o'clock.
[05:18:12] I'm going to be here a long time.
[05:18:14] Yeah.
[05:18:23] How are you doing, Melton?
[05:18:30] a bridge went to work
[05:18:33] all right let's um
[05:18:37] what can we focus on that's fun for a while maybe i could switch over to my clip project
[05:18:46] my goko
[05:19:00] there's a couple things we could do we could do we could do the go code we could finish the pearl
[05:19:16] code we could look up what it takes to install slurm whether i can do it in proxmox
[05:19:24] let's do that because i can read about that while i'm drinking my smoothie
[05:19:29] how can i set up a home lab with slurm in it i don't want to run it from kubernetes
[05:19:45] i want to run it on actual i really want to run it on nodes which would be the right
[05:19:50] way to do it but
[05:19:59] Home controller node, one database node if you want accounting.
[05:20:06] MPVM is on a BP box. Nice.
[05:20:14] Remix of one mini PCA and a couple of old desktops. Yep.
[05:20:18] StormBP is optional, but recommended if you want proper accounting.
[05:20:29] We absolutely do want accounting.
[05:20:31] That's not an attractive sound.
[05:20:40] Now I just want a copy.
[05:20:42] Copy at night.
[05:20:44] Keep me up all night.
[05:20:48] MariaDB with Slurm.
[05:20:55] Hell no.
[05:20:59] Can it not run in Postgres?
[05:21:05] You've got to be kidding me.
[05:21:29] mysql specific behavior replacing it with postgres will require a major rewrite of accounting
[05:21:36] there what slurm actually requires learning to talk to maria db well there you go that looks
[05:21:42] like you have to learn maria db i thought maria db was dead i know a lot of people at the linux
[05:21:49] con that southeast linux best would disagree from that project but
[05:21:55] all right i'm gonna walk away i'm gonna go get coffee
[05:22:03] um when we come back let's just figure this out uh
[05:22:12] i mean yeah i wish i could determine what network player i'm using right now now give me a sec
[05:22:22] all right i'm trying to say because i i think i'm still i'm not hard-lined in
[05:22:29] oh i am okay i must be hard-lined
[05:22:32] i need i need to get a i need to get a
[05:22:41] they get a switch uh rather
[05:22:47] you know what I could do I could put I could use this as a router
[05:23:09] i can use my wi-fi access plate as a router
[05:23:16] then i have to dig out all the other stuff
[05:23:28] yeah that might work
[05:23:39] all right coffee time
[05:23:49] go out and touch grass get coffee we'll be back hopefully you guys are hanging out
[05:23:56] come see go back to microsoft for router i have five routers they're all packed
[05:24:01] i'm not kidding they're all packed i just can't get to them
[05:24:09] Thank you.
[05:24:39] Thank you.
[05:25:09] Thank you.
[05:25:39] Thank you.
[05:26:09] Thank you.
[05:26:39] Thank you.
[05:27:09] Thank you.
[05:27:39] Thank you.
[05:28:09] Thank you.
[05:28:39] Thank you.
[05:29:09] Thank you.
[05:29:39] Thank you.
[05:30:09] Thank you.
[05:30:39] Thank you.
[05:31:09] Thank you.
[05:31:39] Thank you.
[05:32:09] Thank you.
[05:32:39] Thank you.
[05:33:09] Thank you.
[05:33:39] it's a duck
[05:33:54] where did you get the duck
[05:33:58] it's kind of stuck there
[05:34:03] that is awesome
[05:34:09] Thank you.
[05:34:39] ice cream rice krispies
[05:34:51] close up
[05:34:52] alrighty
[05:35:01] let's have some fun
[05:35:06] I want to have a little bit of fun
[05:35:07] I need a break
[05:35:09] so
[05:35:13] we got our little
[05:35:17] thing in, close that up
[05:35:19] don't need that, close that up
[05:35:22] oh look at you big spenders
[05:35:25] with your ducks
[05:35:27] yeah
[05:35:44] so recounting layers in msql
[05:35:48] so this there's no problem there i can totally run this on my pbs blog i mean my my
[05:35:57] What am I saying?
[05:35:58] I'm confused.
[05:35:59] The other box.
[05:36:03] My Proxmoxie.
[05:36:10] Proxmox box.
[05:36:12] Proxmox box.
[05:36:14] Say that 10 times.
[05:36:15] Say that 10 times fast.
[05:36:16] Proxmox box.
[05:36:17] Proxmox box.
[05:36:18] All right.
[05:36:20] I'm going to finish my clip thing.
[05:36:25] i'm gonna finish my clip thing because i want to so there see i can't even do so there because
[05:36:30] i didn't need a break i need a break to go outside is what i really need a break for
[05:36:35] i was just out there enjoying it that's why i like walking to go get coffee
[05:36:40] or skating i skateboarded to get coffee
[05:36:42] that was really nice
[05:36:55] All right.
[05:36:56] Wait.
[05:37:00] Yeah, I need to be a little taller.
[05:37:03] Much better.
[05:37:05] Too tall.
[05:37:07] No, I'm too tall.
[05:37:09] Um.
[05:37:13] You deserve a break.
[05:37:16] I'm going to ruin another shirt.
[05:37:25] Alright friends, friends, Romans, countrymen, tree sitter is done, dot files are done,
[05:37:55] that's done
[05:37:58] uh web pearls fine let's go do that
[05:38:03] let's go into the void let's go into
[05:38:09] uh where do we want to go let's go into clip
[05:38:17] all right i need to um i need to stop and start this video again if we're
[05:38:25] to do this because it's part of a series i did a whole series about i'm doing the clip development
[05:38:30] and go so i'm gonna stop the video i'll be right back
