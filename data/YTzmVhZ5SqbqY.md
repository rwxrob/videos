# Why do I use main instead of master for Git/GitHub?

Explains the choice to use main instead of master for Git branches, mainly because it is shorter, easier to type, and takes less screen space, including in the branch name display. Also covers the risk of breaking tools and CI/CD that depend on master, a script for renaming branches, and the default branch setting in Git config added in newer Git versions.

I mean no offense, for me it is mostly about how much easier it is to type main instead of master. Personally, I find the etymological history of master to be irrelevant and am annoyed that people spend so much time talking about a word instead of doing other things that have more significant effect on their stated goals. If that makes me a racist in your eyes, well there is nothing I can do to stop you from thinking that.   -- Watch live at https://www.twitch.tv/rwxrob

Chapters:
0:00 Why main instead of master
1:21 Etymology, politics, and practicality
3:04 GitHub default and a renaming script
3:53 Short branch names save screen space
4:28 Setting the default branch in Git config
5:50 Broken tools and being considerate

`#git #github #gitbranch #devculture #programming`

## Category

Science & Technology

## Transcription

[00:00:00] all right somebody asked me the question why main and not master um um as i've been going through
[00:00:06] and doing git stuff uh recently actually a couple days ago i went through um and and changed it so
[00:00:13] the the the the huge controversy around this i'd rather not get into we have 25 minutes in this
[00:00:18] video so i want to make it short but um participate in the community i don't i don't want to hear
[00:00:22] any any hint of racism or politics in the chat um it's a bannable offense if you talk about that
[00:00:29] during this 25 minutes because this is a video i don't mind debating those topics off outside of
[00:00:34] video time but not right now um you know so the the issue regarding main and master is a really
[00:00:41] really supercharged political issue right now uh for many good reasons and i don't i don't want to
[00:00:47] put those reasons into question but i'm just i'm just going to make you a video to tell you why i've
[00:00:52] decided to go with main instead of master and you can hate me for the the simplicity of my conclusion
[00:01:00] but bottom line is main is fewer characters it's the default uh on github now and it is um and
[00:01:11] it's it's just easier to type honestly i know that sounds really really shallow and like that's
[00:01:16] really the only reason uh and for me it's really the only reason here's why the git project we did
[00:01:21] did research on this the last little while. I personally do not believe the word master has
[00:01:26] anything to do with slavery in this particular sense, and I think I can confirm that overwhelmingly
[00:01:30] with etymological evidence that suggests that that's true. There's people who violently disagree
[00:01:38] with me on that, and that's fine. I don't want to talk about that disagreement right now. I'm just
[00:01:42] telling you why it doesn't matter in that sense to me. I'm not black. I'm a white guy. You can
[00:01:46] throw me under the bus if that makes you feel better about yourself. That's fine. I don't consider
[00:01:51] myself a racist. Maybe you think I am. I don't want to go there. For me, it's a matter of
[00:01:56] practicality. Maine is smaller. It takes less space. You know me. I'm pedantic about this shit.
[00:02:01] It's easier for me to type. It takes less space on my screen. It's easier to remember. And that's
[00:02:08] fundamentally the reason. It happens to also be more palatable to a certain group of people with
[00:02:15] a particular political stance most of them are white by the way which just i won't go there
[00:02:22] it's just so funny how riled up a white person can get about this issue uh and i i just i am
[00:02:29] finding really hard to to not make a comment on this because i just i just it just makes me crazy
[00:02:37] as like all these woke lords you know suddenly deciding how we're going to end racism with one
[00:02:43] word you know it that's not how it happens and i i don't mind telling you that there are so many
[00:02:48] other things that you could be doing rather than fighting over a fucking word uh to promote this
[00:02:53] issue if you really cared to promote the issue but this is you know a lot of a lot of showmanship
[00:02:59] and stuff so but at the end of the day i'm like fine okay i'll do it because it's it's it's simpler
[00:03:04] it's easier it's going to be the new default for github but it is not the default forget nor will
[00:03:08] it ever be trillions if not billions if not millions at least maybe billions of repos would
[00:03:15] have to change you know if if it were to change and i actually wrote a script that does this
[00:03:21] which i'll share with you guys uh it's it's really quirky and it's not perfect and i don't want you
[00:03:27] to run it unless you know what the fuck you're doing but if you want i wrote a script called
[00:03:32] def main and you can read the content of it and you can see what has to happen to change it if you
[00:03:39] want to do that i've run that on a couple things sometimes they time out it's not perfect by any
[00:03:43] means but at least goes through the steps you need to do to make that that change if you want
[00:03:47] to make it for yourself um i made the change again primarily based on the fact that this that whatever
[00:03:53] my um the this right here is is is also is displayed it's another reason that i really
[00:04:00] I'm not a fan of like hyper long, um, branches, um, because I do like to see what branch I'm on.
[00:04:06] I work on several branches at the same time sometimes. And so that's another reason to keep,
[00:04:12] you know, main, nice and simple and smooth and tiny. That is, that is it. That is really it.
[00:04:18] I don't have much more to say about that. We got done with that one in five minutes.
[00:04:22] So, um, if you want to change it, you can let me know, uh, and we can talk about that. Um,
[00:04:28] But I think it is important to note that, so this, I don't have this version, I think it's 2.29 is the version that supports it, but in my git config, you can add default branch main, and in the new version, that will be recognized, that is the git project's response to this fiasco.
[00:04:52] They decided to make it allowable so you can change your default.
[00:04:55] But they've chosen, last I checked, they chose not to change the default to main, which means
[00:05:02] the default may be main on GitHub if you create a new repo, but I don't know anybody who creates
[00:05:09] new repos using GitHub. Everybody who creates a new repo uses Git. And the default is still
[00:05:16] master for that and it's kind of annoying because right now i do have to change uh to to to main
[00:05:24] to master domain at some point if i want to do this uh during the commit process um because the
[00:05:29] default is not recognized until i get get 2.29 installed which i guess suppose i could compile
[00:05:34] and install but it's not in it's not in the packages for pop list right now and i'm thinking
[00:05:39] about changing over to arch for my daily driver now that it looks like it has pretty solid streaming
[00:05:42] support. So that's a consideration for another video. I hope that answers the question. How's
[00:05:50] it going, AXE? Who cares unless it breaks your tools? That's exactly it. Nobody cares about
[00:05:56] changing domain until it breaks your tools. And if all of a sudden your tools break, like, for
[00:06:00] example, I had a number of tools that, you know, that would use, they have master in the tool line
[00:06:05] and that would have broken those tools. So, and then there's not, I'm not the only one, right?
[00:06:09] there's a lot of CICD and stuff out there that people have created that are, that's built on a
[00:06:13] particular branch and it's all going to have to change. Uh, and realize how much I hate gnome.
[00:06:17] Oh, I love gnome. I'll never leave it. Um, I, I love it. That's just me. I've been raised on it
[00:06:24] though. That's all I have to say about that. So, you know, do what you want people just,
[00:06:33] just be nice. Remember we're all humans here. We're trying to get along and don't cancel somebody
[00:06:38] for using master master is not it's not a statement of racism it's just because they don't want to
[00:06:43] fucking break their tools i actually am okay with breaking my tool because it's going to make
[00:06:47] everything more efficient for me and my screen and everything so so that's the main reason i end up
[00:06:51] doing it um anyway um and you know yeah there are other ways to address all these issues if there's
[00:07:01] no other comments on that i'm going to go ahead and move up move on from that all right i'm going
[00:07:06] to end this video now
