# 🦸‍♀️ How static linking and cross-compilation saved the coding world! (vs dynamic linking)

Explains how compiling software once required labs full of physical target machines, and how modern toolchains with cross-compilation removed much of that need. Compares static and dynamic linking, including binary size, missing libraries and library hijacking attacks, and touches on how containers help with dependencies.

An old coder remembers walking both ways uphill in the snow to the compilation lab just to compile software.

Chapters:
0:00 The days of physical compilation labs
1:41 VM limits, LLVM and vanishing labs
2:55 Bundling Perl with its interpreter
3:24 Cross-compiling and how static linking works
4:32 Dynamic linking and shared libraries
5:56 Missing libraries and linker loader attacks
7:07 Why static binaries matter today
7:51 Containers and legacy dynamic dependencies

`#staticlinking #crosscompilation #programming #golang #linux #compilers #rustlang #cybersecurity #coding #funfacts #rust #python`

## Category

Science & Technology

## Transcription

[00:00:00] just want to talk really quickly about the power of statically linking in the modern era so if i'm
[00:00:06] going to tell a little story so once upon a time i worked for a company that had i think it was
[00:00:12] rational was was the company that we it was i didn't work directly for rational i worked for ibm
[00:00:17] and i had a co-worker who used to maintain uh a compilation lab and this has a point of promise
[00:00:25] and you'll say well what's a compilation lab in 2024 the concept of a compilation lab is like
[00:00:31] people are like why would you ever do that right back then in order to get a binary that would run
[00:00:39] on a specific machine you had to have one of those machines you could not compile unless you had one
[00:00:48] of those machines and so we maintained at i we didn't i mean it's mostly him but they maintained
[00:00:55] whatever a very complicated compilation lab that took up physical real estate space cost money had
[00:01:02] to have network connections sometimes you couldn't even network the things because i remember rational
[00:01:06] had to have a build for sco i know nobody knows what sco is seo it's one of the original they're
[00:01:10] the ones who had the original linux um before they collapsed they had the original linux uh
[00:01:15] patents and they were out suing everybody um but yeah so you had in order in order to release a
[00:01:21] product or a target os of a compile a piece of software you had to have the hardware physically
[00:01:27] in your compilation lab so that meant that people that made software they had to maintain these
[00:01:33] extremely complicated labs and they there's no such thing as a vm yeah they didn't have vms back
[00:01:41] then they just had hardware. So you had these horribly complex labs. And I mean, even a VM does
[00:01:48] not work, right? You cannot compile C code for a Mac in a VM. No, it doesn't work. You can't do it.
[00:01:57] So, I mean, you're probably some ways you could trick it, but it was still, even today, you know,
[00:02:02] VMs don't cover all the bases, but what does cover the base, and this is where I was getting
[00:02:07] to the point what does cover the base is all of these modern as of 2013 i would say 2010 2013
[00:02:14] it's when it came really mainstream llvm low-level volume uh virtual machine right and all of the
[00:02:21] things like it maybe that's what you meant by vm by the way i don't know if you meant low-level
[00:02:25] virtual um or if you meant the higher levels kind of thing anyway so this is this is a significant
[00:02:32] thing this is a really significant thing so that entire compilation lab just evaporated there was
[00:02:38] no need to do it because in any modern language any modern compiled language actually all languages
[00:02:44] are compiled but strictly speaking one where the bar the artifact can run directly right you end up
[00:02:49] with an elf binary in linux for example um that is a big deal i mean it's a really really big deal
[00:02:55] i remember the first time um because even even when i was um you know back in the day when we
[00:03:02] were doing distributed enterprise uh auditing and things like that and i wrote some of the
[00:03:06] best code i've ever written it was in pearl indigo pearl um active state pearl and it would um
[00:03:11] compile the pearl it would bundle up the inter it doesn't really compile it would bundle up the
[00:03:16] interpreter and bundle up all its dependencies and put it all in there and it would when you ran
[00:03:19] it it would undo all of that stuff and send it to interpreter it was a complete hack um and so
[00:03:24] So in the modern era, you now can compile, statically compile.
[00:03:28] But the really amazing thing is I can compile an EXE for Windows on my Mac or on my Linux machine.
[00:03:36] That won't even run on this system it was compiled on.
[00:03:38] And the way that that is done is through static linking.
[00:03:41] In the old days, we did not do static linking.
[00:03:44] Static linking means that when you write code, the assembler figures everything out.
[00:03:50] I'm going to ruin this.
[00:03:52] But the assembler figures out all the binary bits of code that you need and assembles, you know, the linker actually links those all together.
[00:03:59] So you get this binary that is actually a bunch of little, you know, machine code that gets compiled together, gets put together into this, you know, this binary blob that then, you know, that has a stack and heap and all that stuff.
[00:04:12] And then that thing gets sent to, as far as I know, you know, can be sent straight to the processor without having an interpreter, right?
[00:04:21] because an interpreter is compiled in the case of python or pearl whatever that's the thing that
[00:04:26] actually goes into memory and runs um so and go you can do it but in the old days one of the reasons
[00:04:32] we had to have these static weird labs i mean these weird compilation labs was because things
[00:04:36] were dynamically linked because you would never make a big big binary that had all these redundant
[00:04:41] copies in it right so it was this you know permission to put everything into these massive
[00:04:48] binaries got by by by 1980s 1990s standards the binaries that go makes even the stripped down ones
[00:04:55] including the ones that rust makes are relatively big because why because all those libraries that
[00:05:01] you got you should see some of those the small ones you should go look look at ls for example
[00:05:05] and some of the other binaries that actually use dynamically linked libraries that's where dll
[00:05:09] comes from or in the windows world right so the idea of that is is that you you would compile you
[00:05:14] you know, all of the functions and stuff like that into their own binaries. And then those things
[00:05:19] would be, they would either be combined together in a statically linked thing. So they were all
[00:05:24] traveling with it. But in the early days, that was considered extremely wasteful. So what did
[00:05:30] they do? They would send, you know, the main one, and then it would run on the computer. And then
[00:05:37] the operating system would say, oh, you want to use this thing? I got one right here. And that's
[00:05:42] where you know var lib comes from right um user lib var lib a lot of the stuff in lib those are
[00:05:49] all dot a you know dot so dot dll those are all the reusable bits of binary so so when you're
[00:05:56] you're you know you're super tiny distributed binary it would run but it it was it would it
[00:06:02] would only run on the system if it had the right library right and if it didn't have the right
[00:06:07] library it would crash in spectacular ways and so pike and the gang everybody for go for example
[00:06:16] you know finally somebody said look this is madness um not having the right libraries
[00:06:23] on a system so that our program and people it was also extremely insecure to date is still very
[00:06:29] insecure in fact some of the best hacks of in history have been tricking uh the the linker
[00:06:35] not the linker but you know the thing that says hey you need to go call out to this library over
[00:06:41] here and call its function and so basically like in a go like in a unix path you know you put
[00:06:46] something in the path ahead of time and it takes it takes precedent over the other thing that kind
[00:06:50] of attack the link linker loader thank you but that that particular attack um you know by putting
[00:06:57] something else that's going to resolve ahead of the other thing that's that attack is still very
[00:07:01] common in dynamically linked um you know applications and people are still doing that
[00:07:07] even with static linking on occasion but so so static linking being able to put everything that
[00:07:12] a program needs into the program itself and have it even though it's fatter and having it ship
[00:07:17] around all by itself uh makes a bunch of miracles possible one of them is much harder to hack
[00:07:24] but the second one is i can make a thing that'll run on a mac that won't run on the computer it
[00:07:28] was compiled on, whether it's windows or anything else. So that's, that's an explanation of why
[00:07:34] all of these languages are used and why they're so popular and why we're moving away from
[00:07:38] interpreter languages, as well as completely away from applications that use, uh, the dynamically
[00:07:46] linked libraries that are available on the system. In fact, I don't know very, very many that do
[00:07:51] other than operating systems. I think most main mainstream new applications, middleware,
[00:07:58] um, you know, and containers have completely, you know, changed the whole deal as well. Um,
[00:08:05] because I mean, you could put all the dynamic libraries in the container and then make sure
[00:08:09] that it's, you know, the program is there as well. And it's the only thing using it. So containers
[00:08:12] have helped as well. But I, in general, if you're writing software in 2024, you are not dynamically
[00:08:20] linking unless, unless you have some sort of legacy dependency, such as every, every single
[00:08:26] operating system on the planet. So hopefully that'll give you a sense of it. Um, some overview
[00:08:30] of it. I'm going to go ahead and upload that now. Bye.
