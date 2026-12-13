# ⚠️ Go Tests Failing After a Git Pull? Beware of Empty Test Directories (.gitkeep)

Shows why Go tests can fail on a freshly pulled GitHub repository when an empty test data directory was never kept in it. Demonstrates the fix of adding a .gitkeep file inside the directory so that the directory is kept, then reruns the tests successfully.

`#git #golang #github #gitkeep #testing #programming #coding #warning #education`

## Category

Science & Technology

## Transcription

[00:00:00] another quick video guess what github thinks directories don't exist let me show you an error
[00:00:09] i have it was very confusing and i was like oh yeah so i'm going to help you so you do this you
[00:00:14] do git i mean wait go test i want you see my test i ran the test it's like where's the directory
[00:00:20] thing this is a fresh github repo that i just pulled down that i know worked when i ran go
[00:00:25] tests before, and now the tests stopped working. You know why? Because I had created the dir1 here.
[00:00:31] The dir1 here was in the directory, and then it didn't have anything in it, so it didn't keep it
[00:00:38] around. So all the people in my chat are saying, oh yeah, people always do, they add a .git keep
[00:00:46] in there. So the way to fix this is this. MK dir will do test data dir1, and then we're going to
[00:00:55] touch test data dir1, dir1 slash dot get keep. And this is a very simple technique that will make
[00:01:04] your stuff stick around. So when I, well, assuming something is there, why did it not do it that
[00:01:12] time? I don't know. That's a different problem. But this, oh, I put it in the wrong place because
[00:01:16] i'm an idiot it's supposed to go in mark what is it there we go that's the let's try let's do this
[00:01:26] right take two um make their wait what marketers
[00:01:32] try it again go test there yay okay it works
