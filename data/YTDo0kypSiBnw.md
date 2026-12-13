# 🤓 Use environment variables to pass data into GitHub Actions steps

Explains why environment variables are a good default for passing data into GitHub Actions steps, with a short recap of what they are. Covers clean, safe input including secrets, moving variables to a broader scope and overriding them, and keeping entry point scripts reusable outside of GitHub Actions.

Chapters:
0:00 Why environment variables matter
0:31 Quick recap of environment variables
1:32 Passing data cleanly into GitHub Actions
2:53 Changing variable scope and overriding values
3:57 Reusable scripts and final takeaway

`#githubactions #environmentvariables #github #devops #cicd #education #coding`

## Category

Science & Technology

## Transcription

[00:00:00] environment variables, environment variables. There's other videos for environment variables
[00:00:07] and why they matter. But with regard to GitHub Actions, I already did a video about this. Go
[00:00:12] watch that one. It's longer. But I want to emphasize one thing. Environment variables are,
[00:00:20] I think, the second best way to pass data into anything. The first best way is standard input
[00:00:27] because that's data and you're in control of parsing it but it's tedious right so if you don't
[00:00:34] know what an environment variable is let's just go ahead and recap an environment variable is when
[00:00:38] you might look at this and go where does that user even come from right well right here is
[00:00:46] where it comes from now this entry point is not meant to be run so i have to run it with shell
[00:00:52] um directory you see wait no it went ahead and did it it's trying to create a directory
[00:00:57] uh that's that's my that's other problem in there but did you see this you see here it it looked at
[00:01:04] my user so i can echo user and i can see what it is right if i wanted to change it you probably
[00:01:10] already know this but i could say user equals another and and it would say i mean disregard
[00:01:16] the other error but hello another right so that is what we're talking about we're talking about
[00:01:20] environment variables we're talking about passing data safely and easily in a named way into anything
[00:01:29] that can run anything that can execute and well why why does that matter for github actions because
[00:01:35] when you look at a github action um you see all these environment variables that come across i
[00:01:41] already did this in another video but i really am going to show it to you again when you use a github
[00:01:48] uh when when you set up environment variables in a github action you get these nice
[00:01:52] super duper clean uh methods of import you don't get this ugly crap that comes when you use with
[00:01:58] uh and you get of course they get up itself uses a bunch of standard environments uh variables as
[00:02:04] well another reason to use them so but so when we go to how to define an environment variable
[00:02:11] into an action so here is our action um you can see that the environment variables are passed
[00:02:19] very cleanly and they're super pretty and they can pass the secrets in and it just it's just
[00:02:24] absolutely beautiful not only that it's really really secure uh the other video talks about how
[00:02:30] this avoids the problem you're using with in my opinion you should never use with at all and i
[00:02:36] made a video about that you can argue with me all you want on that that's fine people have been
[00:02:41] using environment variables since the cgi days in the you know 90s and it's a really safe convenient
[00:02:48] way to pass data it's very intuitive because people are already doing it for containers these days
[00:02:52] but there's actually one last really great reason and if you watched the all the way to the end of
[00:02:58] this video this is where you're going to be grateful for that one of the things you can do
[00:03:03] with environment variables that you cannot do with the other stuff is you can move their scope so as
[00:03:09] it was right there these environment variables are set to only be in the scope of this particular run
[00:03:16] step but if i wanted to i can bring them up i can bring one or more let's say i want to have
[00:03:22] essentially managed host key right maybe we don't want the host key to be maybe we bring it up here
[00:03:27] okay now what i'm trying to say is that because i chose to use environment variables here instead
[00:03:33] of within some of the other crap i can actually use the same exact environment variable and then
[00:03:40] have it be visible down here and then i also have the option to overtake it if i wanted to
[00:03:45] um oops i could i could actually leave it down here and have it be have it be overridden now
[00:03:51] anybody who's done any kind of coding understands the value of this the the value of overriding
[00:03:57] variables and having some variable be the default not to mention as i already showed that ultra
[00:04:03] clean method of input by naming convention so that your entry scripts your whatever your script is
[00:04:11] actually can very easily be reused all by itself outside the scope of a github environment variable
[00:04:18] i mean it to think about it if you tried if you tried to make this entry point script uh i mean
[00:04:26] it's already other than the github underscore output which is kind of annoying this is just a
[00:04:32] script, right? So you can have the script anywhere and it can make sense to somebody whether or not
[00:04:38] it's a part of a GitHub action. So my main point here to this video is environment variables buy
[00:04:47] you the ability to set different scopes of visibility for your environment variables
[00:04:53] throughout your code, throughout your action, so that you can change it up. And that is just
[00:05:01] intuitive to anybody who's already been using environment variables. Anybody who knows environment
[00:05:05] variables will already immediately see the benefit
[00:05:09] of that, not to mention just the baseline simplicity. So this video
[00:05:13] is advocating very strongly that when you're using a GitHub
[00:05:17] action, just default to passing your data through environment variables
[00:05:21] or into a file, right? And specifically, you know,
[00:05:25] GitHub output file, which is really the only way to do that for large amounts of data.
[00:05:30] I'm still relatively new to GitHub Actions, so if you have a better way to do this or you think I'm dead wrong, please let me know in the comments, and I'll try to get to them.
[00:05:42] But the takeaway is just use environment variables in your GitHub Actions.
