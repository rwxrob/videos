# 😎 bash self-completion in zsh!

Explains the discovery that zsh ships an official bashcompinit script in the Completion directory of the zsh-users/zsh project on GitHub, allowing bash-style completion (complete -C) to work in zsh. This lets programs provide their own completions, and other bash completion such as Cobra completion works too, so the Bonzai project can be used by both zsh and bash users. A community member had independently recreated the same script before it was found. Fish and PowerShell are not supported yet.

`#linux #bash #zsh #completion #protips #shell #bonzai #cobra`

## Category

Science & Technology

## Transcription

[00:00:00] oh my gosh i was so wrong is this one of those things i could have just looked up
[00:00:05] maybe i don't know but i don't care because i found it and now my wonderful bonsai project
[00:00:14] can be used by everyone z shell and bash users alike i'm sorry fish and powershell we haven't
[00:00:24] got you yet we'll get you check this out check this out my friends this is an official project
[00:00:29] project before we found this we actually chai one of our community members actually found
[00:00:36] recreated the exact same script which already existed in the zshell project so under the
[00:00:42] github.com zshell-user slash zsh here you'll see a directory called completion and there is this
[00:00:48] really amazing script called bash comp init and if you run this if you put this in your zshell
[00:00:55] which you know i don't know how to do because i don't use these shall i use bash guess what
[00:00:59] you can use bash completion so you can use complete dash c foo foo and you can actually
[00:01:06] let the programs do their own completion not only that but if you want to use bash completion
[00:01:12] in other ways so say you're having like cobra completion or something like that
[00:01:15] you can use it you can use bash completion 100 in z shell and there's going to be at least one
[00:01:21] comment from someone and i will upvote you and pin you if you say so here's like yeah no duh dummy
[00:01:27] well don't say dummy but you know but if you don't know about this go use this right now this makes
[00:01:32] me very happy this means there's nothing about bonsai that can't be used by the two most biggest shells
