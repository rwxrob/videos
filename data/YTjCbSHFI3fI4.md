# 🤬 STOP ADDING .sh AND .bash SUFFIXES TO SCRIPTS!!!

Argues against adding suffixes such as .sh or .bash to shell script executables on Linux, macOS and Unix. Explains that the extension ties the command name to one language, so the script cannot later be rewritten in Python, Perl or Go without the name becoming wrong or having to change. Also addresses the Python and Windows cases for extensions, and notes that suffixes are ugly and add extra typing.

There is absolutely ZERO reason for it, but there are TONS of reasons NOT to do this stupid thing.

`#bash #shellscripting #linux #unix #macos #terminal #commandline #rant #scripting`

## Category

Science & Technology

## Transcription

[00:00:00] i have to make this video stop putting suffixes on your shell scripts on linux mac and unix
[00:00:10] just stop there's no reason for it you're breaking the world of shell scripting and
[00:00:16] you're doing it wrong and if you don't like it bite me put it in the comments give me your
[00:00:22] reasons for adding dot sh to the end of your entry point dot sh script why would you do this
[00:00:30] seriously i'm asking you a very serious question put it in the comments below if you can figure out
[00:00:38] a reason to justify to make it so that your shell script cannot be changed into any other language
[00:00:45] ever i want to know because that's what you just did by putting dot sh at the end of that you have
[00:00:51] now to ensure that that unix executable can't be changed to python or pearl or any other language
[00:00:57] it can't be replaced with a binary in go it can't be you have now rendered that executable completely
[00:01:04] incompatible with any possible future version or future language you might want to put it in why
[00:01:10] why did you do that why did you do that if you have a good reason to do that tell me because i
[00:01:16] have never seen a good reason the only reason i've ever heard people say to do this is in the
[00:01:22] very extreme edge case of python with dot py which will not work it's because more about python being
[00:01:29] broken or people using windows and they're saying well windows require suffixes for everything it
[00:01:34] certainly doesn't require a dot sh file windows might require a dot py file for python it's one
[00:01:42] the reasons python is so broken in so many ways i look i i use python people use it for lots of
[00:01:47] things don't get mad at me i love ansible but this this extension crap has got to stop stop
[00:01:54] putting extensions on your executables you are shoehorning you're forcing yourself to always use
[00:02:01] a shell script by the way i've seen people put dot bash at the end and people put dot sh at the end
[00:02:06] and people do put all kinds of crap at the end don't do it just make it without a suffix it
[00:02:11] doesn't need a suffix plus now we all have to type this up it well I used to
[00:02:14] have completion it doesn't matter it's just ugly don't do it bite me
