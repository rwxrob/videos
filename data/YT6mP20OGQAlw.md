# ⚡ Secure shell (ssh) client in 80 lines of Go code

Rob walks through building a simple SSH client in Go with the crypto/ssh package that runs a remote command, optionally sends it standard input, and captures its output and errors without needing SSH installed on the host. Covers private key signing, host key verification, connection timeouts, sessions, and testing against localhost, including permission and host key behavior.

Sometimes you need a tool or service to run a command on a remote system and capture its output safely. Secure shell has long been the tool for making such remote connections. Thankfully, Go comes with the standard  crypto/ssh  package which has full support for creating both ssh clients and servers. But with all that power it can be hard to just do the regular easy stuff, like just run a command and get its output. This process can be simplified by making some sensible assumptions about default settings. Here's how to do that in Go.

One great advantage of this approach is that there is absolutely no requirement to install any ssh packages on the host system at all. The Go  crypto/ssh  library covers all the bases enabling things like  FROM SCRATCH  containers that encapsulate a single binary that includes a light-weight, fully functional ssh client.

1. Get the user and target host IP and port
2. Create an SSH client and dial a TCP connection
3. Create a Session and set parameters and stdin (if we have it)
4. Run the Session to execute the command remotely
5. Buffer the stdout, stderr into strings
6. Return the stdout, stderr, and errors (if any)

Bonus: timeout after a reasonable about of time.

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Why a Go program needs SSH
2:45 PEM files and Go's encoding/pem package
4:02 SSH command-line connection syntax
7:18 Known hosts and host keys
10:35 Running remote commands, output, and return codes
16:47 Requirements for the Go client
20:26 Outlining the steps
22:55 Piping standard input to a remote command
26:24 Buffering output and memory limits
31:35 Function arguments and named return values
37:02 Parsing private keys and passphrases
41:41 Authorized keys versus known hosts formats
46:18 Host key callbacks and parsing the host key
52:50 Dialing the client and adding timeouts
1:00:11 Sessions and running the remote command
1:06:08 Testing with Go example tests
1:11:10 Breaking keys to test errors
1:14:25 Running commands with sudo
1:17:11 Real-world use and production robustness

`#golang #ssh #linux #programming #devops #kubernetes #coding`

## Category

Science & Technology

## Transcription

[00:00:00] So here we are again. It's Christmas time. We're having a lot of fun coding, doing some recreational code, but also doing a little bit of work code.
[00:00:07] And one of the requirements I have at work, generally speaking, is to make a remote connection between one server to another.
[00:00:16] And in this case, the server is a pod and start running inside a Kubernetes cluster.
[00:00:19] And it needs to be able to make an outbound connection, remote connection, to another computer that's actually running batch processing and stuff,
[00:00:28] running machine learning jobs and things and it needs to be able to go out to that system and talk
[00:00:33] to it and and do something on it to write you know call a command or run a command and the tool if
[00:00:38] you don't know the tool for doing this since the dawn of time has been pretty much the dawn of
[00:00:42] secure time and before it was telling it right but but for now it's secure shell so what is secure
[00:00:47] shell secure shell is what allows you to do remote connections you know you can most of you probably
[00:00:52] familiar with it so you know like ssh into um let me just let me do that over again this ssh into uh
[00:01:02] as blah i set up an account called blah over here at localhost so this is a remote connection we'll
[00:01:07] pretend like my localhost is is a thing now i didn't i didn't tell it what uh secure key to use
[00:01:13] here and i'm actually going to cheat and i'm going to try something i i this is kind of a fun little
[00:01:19] thing. I think you can actually set the identity. And I put a fake identity in my test directory
[00:01:25] temporarily. So, yes, and I committed it to GitHub. It doesn't matter because it's just
[00:01:31] local. It's account will be dead after this. Oh, no, it's a private key file. It has bad
[00:01:38] permissions. So I didn't like that. All right. Well, let me try that. I don't do this at
[00:01:42] home. Don't put private keys in your GitHub unless you absolutely know what you're doing.
[00:01:47] You'll get flagged and stuff.
[00:01:48] The reason I did this is because I was testing the use of a private key,
[00:01:52] and I wanted people to see what a PEM file looks like as a private key.
[00:01:54] So it's very deliberate.
[00:01:56] I don't want anybody to get the wrong idea.
[00:01:58] But just for the sake of this test, I wasn't planning this.
[00:02:01] I'm going to go ahead and shut the permissions down on this temporarily
[00:02:03] to see if I can demonstrate what it means to use a key file to make a connection.
[00:02:08] And as you can see, I am now connected.
[00:02:12] I mean, you can imagine that locals in that case was another machine.
[00:02:16] So what I did is I made a remote connection to the same machine, and I told them I wanted to use that identity file, that specific identity file.
[00:02:24] Now, the identity file, I'm going to show you the identity file.
[00:02:27] Let me say this again.
[00:02:28] Do not show people your private key files, right?
[00:02:32] I'm doing this for the sake of demonstration with an account that's been locked down, and you're fine.
[00:02:36] So this is what these files look like, right?
[00:02:39] So you have this private key.
[00:02:41] Oh, no, you know, rewrite that down, right?
[00:02:43] So this is my private key.
[00:02:45] This is in a format called PEM, P-E-M.
[00:02:48] I don't even know what PEM stands for.
[00:02:50] What does PEM stand for?
[00:02:52] I don't know.
[00:02:54] PEM stands for...
[00:02:56] That's not it.
[00:03:02] Let's see.
[00:03:04] PEM stands for crypto.
[00:03:06] And we're not talking Bitcoin.
[00:03:08] We're talking like actual crypto.
[00:03:10] PEM file.
[00:03:12] What does it stand for?
[00:03:14] Someone fill me in.
[00:03:15] I cannot remember.
[00:03:16] Package partial invitation message, blah, blah, blah, blah.
[00:03:20] All I've ever heard of him called is PEM files.
[00:03:22] The PEM file standard, by the way, came from, you know what?
[00:03:26] I know what we can do.
[00:03:27] M go doc encoding slash PEM.
[00:03:30] Yeah, there's like an entire library just for PEM.
[00:03:33] Package PEM implements the PEM data encoder, which originated in the privacy enhanced email.
[00:03:38] Really?
[00:03:39] PEM stands for privacy enhanced mail.
[00:03:42] I did not know that.
[00:03:43] I learned something today.
[00:03:44] So PEM stands for privacy and has smell, which is, you know, open PGP and, and GPG and all that stuff.
[00:03:50] So, so that's where PEM came from.
[00:03:52] That's kind of cool.
[00:03:52] I did not know that.
[00:03:53] Anyway, so, so, so, so that's going to become, become an important thing later.
[00:04:00] Oh no, there's my private key again.
[00:04:02] So as I said, so this is a traditional way of connecting.
[00:04:06] So you can, normally it will try to find your default identity when you're using SSH.
[00:04:12] when you said SSH. I assume you know a little bit about SSH, but this is what we're doing.
[00:04:15] And so then you connect as that user at this target host, right? And if I want to, oh, that
[00:04:21] was nice. And so if I, oh, look, old sad man gave me $5. Isn't that awesome? So then we could go
[00:04:28] here and we could do, we could schmod this. Well, we already schmoded the file. So if we did SSH
[00:04:36] into here and we did colon 22, that's the default port, right? But normally you wouldn't have to
[00:04:42] save the port so like if i try to do port 23 or something it won't do it if i do port 22 it'll get
[00:04:46] there and it'll get in just fine uh that's interesting it doesn't have a port oh no it's
[00:04:53] not 20 is it 22 it is 22 why doesn't it like 22 it should like it oh it's that is it dsp 22 i don't
[00:05:02] remember let's try it is okay so i i always forget it's not okay that's that's important so
[00:05:09] So if you're using the command, you have to do dash p.
[00:05:12] You can't specify the port in the target, apparently.
[00:05:15] I mean, I thought you could.
[00:05:16] I guess not.
[00:05:17] So ssh username and port or uii.
[00:05:22] Oh, do you have to put ssh in the front?
[00:05:24] Oh, I didn't know that.
[00:05:26] OK, learning a lot of things here.
[00:05:27] So let's do that.
[00:05:28] Let's put ssh in the front.
[00:05:30] We'll put ssh in the front of here.
[00:05:38] Yeah, this is mostly for my own interests.
[00:05:40] I have never done it this way, so I want to do it this way.
[00:05:43] So, let's say user at localhost, colon 22.
[00:05:47] How's that?
[00:05:48] Is that going to work?
[00:05:48] What?
[00:05:50] All right.
[00:05:50] Well, I don't ever do that, but now you know.
[00:05:52] So, you can actually do that.
[00:05:54] You can actually go connect to it using the SSH URL, or you can write it all out.
[00:05:59] You actually can do it this way, too.
[00:06:00] You can do dash u, blah, this I know, and then dash p.
[00:06:04] They do that on Mr. Robot, actually.
[00:06:07] And I don't know why that's not working.
[00:06:12] That should work.
[00:06:12] They have to be in the right order.
[00:06:14] This is why I don't like GetUp, by the way.
[00:06:15] I do not like GetUp.
[00:06:19] I don't know.
[00:06:20] We're just having fun here.
[00:06:21] What is the U?
[00:06:22] I mean, I don't do any of these things usually.
[00:06:25] So this is why I'm doing it this way.
[00:06:27] Oh, so we're not doing the tunnel, the login name.
[00:06:30] Oh, L, L, L, L, L.
[00:06:31] It's L, it's L.
[00:06:32] Okay, there we go.
[00:06:33] So that should work.
[00:06:34] All right, so those are all the different ways to use SSH.
[00:06:36] a client you know client server kind of thing server you know client is the thing that connects
[00:06:39] into something and so so that's that's what we're doing um that's really good we're gonna go ahead
[00:06:48] we'll go ahead and do that uh but okay so how do i translate uh this kind of thing into um
[00:07:02] Band. So how do I translate this sort of thing into Go? So I don't have to install SSH. I can
[00:07:09] just use it from a container and do all of that stuff, right? How do you do that? How do you do
[00:07:13] that? Well, this is going to be how I'm going to show you. Now, there's one other thing that we're
[00:07:18] missing, and I'm going to simulate it, actually. So give me a second to simulate this. I want you
[00:07:27] to see. We're doing all the things you would normally do from the command line, and then
[00:07:29] I'm going to show you how to do it from go code without the command line, okay?
[00:07:32] And what we need to do is get rid of a known host entry for blah, for local host.
[00:07:44] Do we have a local host entry in here?
[00:07:46] This is where all of this stuff gets added, and I'm trying to see.
[00:07:52] I think we already have a local host entry in there.
[00:07:54] I don't know.
[00:07:56] I'm trying to figure out where that one is,
[00:07:58] and I don't know the ssh command for this, but if we were to go in here, one of these things has
[00:08:03] our host ID in here. You know what let's do? Let's just temporarily move it. So if we move
[00:08:08] that ssh known host, I mean, this isn't going to hurt anything. I should move it into temp,
[00:08:11] get it out of the way. Now, if I try to make that connection again, this should bark at me and say,
[00:08:16] I don't know who that host is. I've never connected. And what happens when you do this is
[00:08:21] it adds a fingerprint, which is really not very secure, but it's usually everybody always says
[00:08:27] just yes. It's supposed to protect you against man in the middle attacks. It means that you've
[00:08:30] gone in and you've said, okay, I trust that this connection to this IP address over here is the
[00:08:37] right thing. And therefore, I'm going to add it into my known host. And then, yes, it's not my
[00:08:46] name. So, we go ahead and add it. And then it makes a connection, right? And then we go over
[00:08:51] here. And if we go look at this known host file, you'll see it's got, oh, look at that. It added
[00:08:57] an entry for every one of the keys that I have. That's interesting. I didn't realize it was going
[00:09:01] to. And I believe the way to look at that is SSH, which one is it? Keyscan. Keyscan. And don't
[00:09:11] worry, this isn't private. This is Keyscan. We'll show you all the IDs by which this computer is
[00:09:17] known, right? And I mean, localhost is known. So if we put localhost in here, those are all of
[00:09:23] them, right? So these are all the localhost entries. This is very important. So these are
[00:09:26] public keys. I want to say it again. This is not violating my security in any way. These are
[00:09:31] public keys that are listed in this way using a specific format. And you can put these lines in
[00:09:39] your authorized underscore keys file, or you can put them into your known host file, which I learned
[00:09:45] the other day that is actually the same. And so now you've got all this stuff in here, right,
[00:09:52] that you can use to connect. And that way when you make a connection, and this has happened to me
[00:09:56] before, I've changed the IP address of a machine without changing its known host entry. And SSH
[00:10:05] does not let you connect to it. It's like, oh, I'm sorry, you can't do that. It's invalid because
[00:10:09] it's been changed. Somebody's messing with you with the IP. And you have to go in and explicitly
[00:10:13] take those known hosts. It'll tell you the line you have to remove, and you can do it through a
[00:10:18] command as well, and you have to remove those lines, right? So that is kind of like a super
[00:10:24] crash course in SSH. Now, this video wasn't intended to be about SSH, but it's really
[00:10:29] important to understand what SSH is before we get into it, so you have some sense of it.
[00:10:35] And so when we make the code that we're going to write is exactly the same as this. The only
[00:10:41] a thing different now. So in addition to me, if I do it by default, it will, it will dump me into
[00:10:45] a shell, right? And that's fine. And we're not going to do that today. Well, what we usually
[00:10:49] want to do when we're writing middleware or something is we want to actually run a command
[00:10:53] over there and we want to capture the output of the command. And SSH, the command actually allows
[00:10:58] you to put the command on the command line over here and it will just take whatever the remaining
[00:11:03] arguments are. But in this case, let's put them all on that thing. So we can do LS dash L tilde,
[00:11:08] right? Now, this is something I found is interesting, is that, thank you. So, oh,
[00:11:15] there's nothing there, right? So, let's do ls-l, but I want you to see that it actually resolved,
[00:11:21] it actually resolved the tilde, okay? And so, this is going to be important when we come and
[00:11:28] write our go code. So, what it does is it takes this argument, and if you put a bunch of arguments
[00:11:34] independently. I think it also does the same thing, but mostly though, it's probably better
[00:11:39] for you to combine them because otherwise you're going to run into these arguments, right? They're
[00:11:42] going to conflict. So this last argument here is the command to run on the server, the target
[00:11:48] server. So it ran that command. It made a connection as blot, ran the connection as blot.
[00:11:53] In fact, you can do anything here. You could do, you could say like, I don't know, echo dollar
[00:11:58] user, and you see how it's quoted. So it'll actually resolve user on the target system.
[00:12:04] And, you know, so this shows, this proves that it's running it as user blah on after it's made a remote connection.
[00:12:10] And it's dumping the standard error and standard output to my terminal, having done all the work remotely and then come back.
[00:12:17] And you can actually check the return codes.
[00:12:21] You see it's a return code of zero because it was true.
[00:12:24] If we do stuff like this, let's just try to do something we can't do.
[00:12:29] So let's cat Etsy secret, which it does not have permissions to do.
[00:12:35] So this will not let it happen.
[00:12:37] And you see that we get a one return code.
[00:12:42] Because what this is, right?
[00:12:43] We get a cat.
[00:12:44] Now, this looks like it ran on the local machine, but it didn't.
[00:12:47] It ran on a remote machine.
[00:12:49] We just happen to be emulating a remote machine by connecting local hosts.
[00:12:52] So it's making the connection, right?
[00:12:54] And it's dumping this.
[00:12:56] This is not going to standard error.
[00:12:57] They want to improve it.
[00:12:58] So, if I redirect the standard error, which is two, to dev null, that should get us...
[00:13:09] Oops, let me try this.
[00:13:13] I don't know if I have to...
[00:13:14] Oh, wait, wait, wait, wait.
[00:13:15] I have to do that right here.
[00:13:15] Yeah, two redirect to dev null.
[00:13:19] Remember, two, the two file descriptor is standard error.
[00:13:28] And so that, as you can see, goes away, right?
[00:13:31] Now, if I do something successful,
[00:13:33] it will print to standard output instead of standard error.
[00:13:38] So there's two output streams, and they get mixed.
[00:13:40] They're hard to try to tell apart,
[00:13:41] but those are the two things that go together.
[00:13:43] And so then we're going to have ls-l on this,
[00:13:46] and we see that, oh, hey, you know, it didn't do...
[00:13:49] Actually, that sent everything to...
[00:13:51] That's interesting.
[00:13:51] Huh.
[00:13:54] Why didn't it...
[00:13:56] What did it set to?
[00:13:58] it should it should be oh no there's no sc secret no such file directory it's secrets
[00:14:05] yeah of course all right so all right now let's that's what
[00:14:12] no it says a secret
[00:14:19] why does it say it doesn't exist
[00:14:27] That is weird.
[00:14:28] It definitely exists.
[00:14:30] Wait, did they move it?
[00:14:34] You guys know that it's your password,
[00:14:38] it's your secret, right?
[00:14:39] That's weird.
[00:14:44] Did I kill it?
[00:14:45] I didn't do anything as root yet.
[00:14:47] That's very weird to me.
[00:14:55] Yeah, I'm having a brain fart or something.
[00:14:58] Secrets where the actual passwords get stored and stuff.
[00:15:01] It sounds like they might have got rid of it.
[00:15:05] Yeah.
[00:15:08] That's very fascinating.
[00:15:10] That's new to me.
[00:15:12] Anyway.
[00:15:12] Did they change it on a budget server?
[00:15:15] When did they get rid of it?
[00:15:16] I mean, that's been a standard thing forever.
[00:15:19] Either that or I deleted it on accident, which is also possible.
[00:15:24] And I just snapped back.
[00:15:25] I don't think that's the reason.
[00:15:29] I think it might be something related to Pam, actually.
[00:15:31] Yeah, that's got me a little confused.
[00:15:35] Yeah, I'll have to go back and look at that.
[00:15:37] But, I mean, now you know.
[00:15:38] So, Etsy Password is just, you know,
[00:15:40] there's nothing wrong with me showing you what's an Etsy Password, right?
[00:15:42] So, Etsy Password is where all of your accounts are.
[00:15:46] And it used to have the secrets in there where the X is, right?
[00:15:50] And then they stopped doing that.
[00:15:54] And then they put that all into, oh, shadow.
[00:15:56] Did I put, you know what it is?
[00:15:57] You know what?
[00:15:58] Thank you so much.
[00:15:59] I feel like it's being stupid.
[00:16:01] It's Etsy shadow, of course.
[00:16:02] It's the Kubernetes has ruined me
[00:16:06] because everything in Kubernetes
[00:16:08] is secret, secret, secret, secret, secret, right?
[00:16:09] And it's, of course, it's been Etsy shadow
[00:16:12] the whole entire time.
[00:16:13] Oh my God, I am so lame.
[00:16:16] I'm lame.
[00:16:17] I'm a lame old dude, just like that troll said.
[00:16:19] So it is because of Kubernetes.
[00:16:24] Uh, it's actually shadow. Okay. So there we go. So it, it shows that it's there and everything,
[00:16:28] but what I was trying to show you is that that output is not standard error, right? Cause if I
[00:16:34] redirect, uh, to dev null, you'll still see it because it's standard output and not standard
[00:16:40] error. So if you don't know the difference, you know, look into it, but that's going to become
[00:16:43] important because we're going to write our code. It needs to capture. So, so here's the requirements
[00:16:47] for the code we're going to write, right? We need to create a function that basically does this.
[00:16:54] So it does that, but without installing Secure Shell.
[00:16:58] That is the goal.
[00:16:59] We want to be able to tell it where the identity file is,
[00:17:03] which is just a PEM file that's got a secret in it
[00:17:05] because the pub key can be implied from the secret.
[00:17:06] The reason we have to have the secret in there,
[00:17:08] the private one is because it has to be a signer
[00:17:10] and it has to be able to sign the content
[00:17:14] and the connections and everything.
[00:17:15] And so if you have a,
[00:17:16] you can't sign anything without a private key.
[00:17:18] I mean, you can sign it with a public key,
[00:17:19] but then only the person with the private key can read it.
[00:17:21] It's a different thing.
[00:17:22] But in this case, we need the private key.
[00:17:24] So we have to tell it what identity file.
[00:17:25] So that's the first requirement.
[00:17:26] We need to tell what we want to connect to like this.
[00:17:29] Now, we are actually going to end up creating something.
[00:17:34] This is kind of convoluted, weird way to write it, right?
[00:17:37] Why don't we write it in the nice, happy ways, you know, using the URL, and we just write
[00:17:41] blah, and you can actually put a password if you're doing password logins.
[00:17:45] Okay, that's important I say that too.
[00:17:46] So SSH does allow you to do password logins, but if you do it, you're an idiot.
[00:17:50] Nobody should ever allow password logins for SSH, ever.
[00:17:54] There's never an excuse to do it, ever.
[00:17:55] I don't want to hear it.
[00:17:57] I don't want to hear it.
[00:17:58] There is no excuse.
[00:17:59] So don't do it.
[00:18:01] So localhost 22.
[00:18:02] So this is what we're connecting to, right?
[00:18:05] And this is what we need to recreate.
[00:18:08] And we want to take the standard output and the standard error and the return code.
[00:18:12] And we want to have all of that stuff available to our Go code directly without sub-shelling
[00:18:17] out to call SSH or anything like that.
[00:18:19] So that that's the requirement here. Right. Very, very, very common use case.
[00:18:24] And I mean, you know, so so so if you want, you know, the first thing you might do is you're like trying to do this with Go is you might wander in.
[00:18:31] You might wander into the Go crypto package. Right. Crypto SSH.
[00:18:37] You'd be like, OK, let's read this. And this can be overwhelming.
[00:18:40] First of all, a lot of people don't understand how SSH works in the first place and setting it up just with SSH clients, but let alone them.
[00:18:47] you know, then they throw you all this stuff because SSH is much, much, much more than just
[00:18:52] a way to run a remote command. It's, you can do tunneling. It can do interactive sessions. It can,
[00:18:57] it's just really amazing. And, and it's the, it's pretty much the basis of, of, of all operations
[00:19:04] communications these days, uh, that in TLS, which is the HTTPS stuff. So, so then, um, I mean, if
[00:19:10] it's, if, if you're remotely connecting to a computer these days, you're using, you're either,
[00:19:15] you're using one of three things. You're using TLS, which is HTTPS, which is socket-based
[00:19:20] encryption. You're using SSH, which is interactive socket-based encryption like we're going to do
[00:19:25] today. Or you're using content encryption, which is OpenPGP or GPG, and then you're encrypting the
[00:19:30] content, and you don't care how it gets sent around. And that's how I do for KEG because
[00:19:34] I don't necessarily want to depend on secure protocol tunneling. So those are the three ways
[00:19:40] to to communicate securely uh in you know 20 22 23. so but if you look at this package you might
[00:19:48] be overwhelmed because you're like my god look at all this stuff here we got user cert key cert
[00:19:52] algorithms what's the rsa should i use rsa should i use ed2d509 what should i do oh i'm marshalling
[00:19:59] and unmarshalling public keys uh you know there's just so many things it can be really overwhelming
[00:20:03] So, the goal of today's video is to take away the complexity of this and to create some sensible default assumptions and do, you know, essentially what we just did with our use case.
[00:20:16] And we're going to be making some, so we're not going to be using password callbacks, we're going to be using public keys, we're going to make a signer, and we're going to create a client, and then we're going to make our connection.
[00:20:26] So before we get into the code, I want to write about this a little bit.
[00:20:34] So I think I actually have this in here.
[00:20:37] So the first thing, let's write down the algorithm here, okay?
[00:20:43] So the first thing we're going to have to do is we need to get the credentials and stuff, right?
[00:20:50] So the first step we need to do is get the user and target host IP and port.
[00:21:00] Okay, so that's the first thing.
[00:21:03] And then, I mean, I can do this with just one, and then a markdown will fix it for me.
[00:21:08] So then what?
[00:21:09] After we get that, then we need to make, we need to dial a connection.
[00:21:14] so uh dial a connection so we actually wait so we need to dial let's see create a client
[00:21:22] create an ssh client and dial dial a connection so the word dial is common in the tcp world
[00:21:31] still it just means that you've made a tcp ip connection to a thing or udp or whatever
[00:21:36] right so we're going to create an ssh client dial to dial a we're going to use tcp for this
[00:21:40] You can actually say whether you want TCP or UDP, but we're going to use TCP.
[00:21:45] How's it going?
[00:21:47] And then, so we create an SSH connection, we dial in that, and now we have a connection.
[00:21:51] Now, this is something that, as I was doing the research, I was really pleased to discover.
[00:21:55] So, the SSH library, the SSH client library, once it gets a connection to the target host,
[00:22:01] it keeps the connection open until you close it, which is kind of cool.
[00:22:04] So, if you wanted to send multiple commands subsequently, you can do that.
[00:22:08] and you're not going to have the overhead
[00:22:10] of dialing up a new connection.
[00:22:11] They even have a way to redirect channels and stuff.
[00:22:13] All of that stuff is really cool,
[00:22:15] but overly complex and confusing to somebody
[00:22:17] who just wants to run a command on a remote host.
[00:22:19] And so we're going to bypass a lot of that
[00:22:21] by using something.
[00:22:23] So once you get a connection,
[00:22:24] in order to run a command,
[00:22:25] they have a thing called a session.
[00:22:28] See, create a session.
[00:22:30] So a session is not like an HTTP session.
[00:22:34] A session is one execution of a command.
[00:22:36] That's what it is.
[00:22:38] And so you create a session and set parameters on it.
[00:22:43] So there are some things we're going to have to tell it about.
[00:22:46] We're going to have to tell it about what kind of authentication we want.
[00:22:52] What do we want to do with standard input and output?
[00:22:53] Does it have any standard input?
[00:22:55] That's right.
[00:22:56] You can actually pipe standard input to an SSH command.
[00:22:58] In fact, let me prove that to you really quick.
[00:23:02] So if I can find it.
[00:23:06] Where was I?
[00:23:08] where's our thing? Okay, so here we have, here our command is this. Let's change our command.
[00:23:14] Let's change our command to be cat, all right? So you know cat, the cat command doesn't do anything
[00:23:20] unless it has standard input, right? So if I just run cat, it will actually hang because it won't
[00:23:25] have anything to run, right? Unless I give it standard input. So let's just, I actually want
[00:23:30] to see it hang. Let's run it without giving it anything to cat. So we're going to run it like
[00:23:34] that. It's like hanging around. I don't know what to do. We say hello, enter, and it echoes it back.
[00:23:40] So the SSH command does some cool things. It actually maintains an open connection to the
[00:23:44] remote server. So that's cool and all, but for our case of our command, we just want to capture
[00:23:49] the output, right? And it does do some things to save you from blocking like that. But if you
[00:23:54] wanted to do this, I could just pass it in a variable with, I mean, any number of ways. Let's
[00:24:01] do this so let's say hello there so this will pass in the hello there line and that will run
[00:24:08] and it will go into the standard input of cat and cat will cat it and then we'll see it on our
[00:24:13] on our output so it's as if we just ran the thing locally right so that is to show you that there
[00:24:17] are standard input standard error standard out all three streams are involved uh and can be it can
[00:24:24] be managed and handled okay so create a session and set parameters and stud in if we have it
[00:24:32] uh we might not have stud in but if we don't that's fine and then what and then we need to uh
[00:24:39] run we need to run run this session okay we're gonna run we're gonna after we get the session
[00:24:47] all set up then we run it we get it to execute and there's four different ways to run a session
[00:24:52] and we're going to use one of the simpler ways.
[00:24:56] So we're going to run this session to execute the command remotely.
[00:25:02] And then we're going to capture buffer the std out, std error, into strings.
[00:25:22] And then we're going to return the stud out, stud error, and exit, and errors, if any.
[00:25:34] Okay, so this, I mean, it seems pretty basic, right?
[00:25:38] But when I show you the code, even though it's only 80 lines, it's not, there's a couple
[00:25:41] gotchas in there that I had to Google and search for or whatever.
[00:25:44] I ducked, I go, I don't Google it.
[00:25:45] And so we'll go ahead and look for those.
[00:25:49] Why isn't that in my dictionary?
[00:25:50] That should be in my dictionary for sure.
[00:25:52] So so we're going to add that. This is what we're going to do. We're going to get the user target
[00:25:57] host and IP import. So we have something to connect to. We're going to we're going to create
[00:26:00] an SSH client and we're going to dial up a TCP IP connection to a remote host. In this case,
[00:26:05] we'll simulate the remote host as being local host running a server as a different user, blah,
[00:26:08] like we were doing. And then we're going to create a session that's going to represent
[00:26:12] you know what it is that we're going to run. And that includes the command, by the way.
[00:26:19] And we're going to, like, set up all the buffering and everything.
[00:26:23] And then we're going to execute the session.
[00:26:24] We're going to capture the standard output and error.
[00:26:27] We're going to load that load up into memory.
[00:26:29] And there'll be at least one person out there that's going to be like, that's a bad idea
[00:26:32] because you're not limiting the amount of memory you're going to be loading up.
[00:26:34] And I did put a warning on this because this is designed to be the kind of thing you would
[00:26:39] do for a shell script.
[00:26:40] No one's going to worry about how much, you know, variable space you're capturing when
[00:26:45] you load it into a variable when you're writing a bash code, right?
[00:26:47] But when they see Go code or something like that, they're like, oh, my God, you got to be really careful.
[00:26:51] So we are assuming a trusted source for this.
[00:26:54] So if we run a command, we're assuming that the amount of output from that command is a reasonable size that will fit within the memory constraints of the local machine that's calling the remote command.
[00:27:06] Because it's going to transfer all that data and it's going to buffer it up before it returns it back as a variable.
[00:27:12] There are lots of ways to get around that if we were dealing with high-end data and we had a lot of data to deal with and we wanted to open up a concurrent pipe and act on it as each line comes in.
[00:27:25] There's tons of ways to deal with that.
[00:27:27] SSH deals with that wonderfully.
[00:27:28] But we don't care about that because, as I said, the sensible default here is I just want to run the command and get the output.
[00:27:34] And that's like 99% of the people out there, they just want to run a SSH command and get whatever its output is.
[00:27:39] and timeout within a reasonable amount of time,
[00:27:41] which is kind of a bonus.
[00:27:43] I didn't add that, but that might be a bonus that we add.
[00:27:45] Timeout after a reasonable amount of time.
[00:27:51] And for that, we probably will add context context at some point.
[00:27:56] I don't have that in my code at all yet,
[00:27:57] but I don't know if that necessarily should be a part of the ssh run command.
[00:28:02] It should probably be outside of the function that we're doing
[00:28:05] uh if you want to set up your own timeouts and things like that and so you know i'll put it there
[00:28:12] just for reference in case somebody wants to try that all right so let's let's jump into the code
[00:28:16] and and start to look at what's required to make this happen uh and directory with 50 000 lights
[00:28:24] yeah right exactly i mean and there's definitely ways you could put stuff in there if you wanted
[00:28:31] to limit the amount of input you could definitely do that and and maybe i need to do that let's
[00:28:35] actually add an issue um uh let's see add package global for maximum uh size of stud out and stud
[00:28:49] error uh buffering uh is it we're not because because this is again this is one step above
[00:28:58] shell scripting. So yeah, yes, we are, we want performance above, above a lot of that other
[00:29:08] stuff, but, but these are all things that are like the next level, you know, we don't want to do the
[00:29:12] whole premature optimization thing. So we're just going to write the minimum stuff necessary.
[00:29:15] Uh, well, okay. So the, I don't want anybody to worry. So Ryan's concerned here. I don't want
[00:29:23] anybody to worry because in this situation, we have exact control over what is being called. I
[00:29:30] know exactly what's being called. So for me, this level of security that y'all are talking about
[00:29:36] with the buffering and everything is accomplished by simply saying, if you don't trust the thing
[00:29:42] you're running, then don't use this. And that's a perfectly acceptable way to proceed with security.
[00:29:48] It's like the balance between checking for nil values on every single input variable for every call to the command.
[00:29:56] You know, you kind of have to have, yeah.
[00:29:59] So, right, we don't want to get into that whole stuff.
[00:30:08] I mean, there's people that would be so paranoid about stuff like that that they would check every one of these input variables to see if they were nil before they did anything, right?
[00:30:18] Um, this, that's not a use case though. In this case, this is the way it's not a use case is we
[00:30:23] eliminate it as a use case. Note that there are no limitations on the size of input and output,
[00:30:27] meaning run should only be used when calling remote commands that can be trusted not to
[00:30:31] produce too much output. That, that is my optimization by saying, if you are doing that,
[00:30:36] you're doing it wrong. And rather than do all the counting and manipulation to try to check
[00:30:41] the buffer length as we go, because I would be putting overhead on it. I mean, there's other
[00:30:44] I think it's like people will put locks on maps that don't need it and Go and that kind of thing.
[00:30:49] So I'm not attacking anybody.
[00:30:50] I just, if you want that, you can come back and add it.
[00:30:53] But we need to know what the basic thing is.
[00:30:55] What is the equivalent to writing a shell script SSH remote command and buffering the variables?
[00:31:01] That's what we're doing here.
[00:31:02] We're not writing anything beyond that, right?
[00:31:05] So this, and in fact, this, there was some discussion about whether to implement what I've done in Go just as a shell script.
[00:31:13] Because you can do all of this with a shell script and just redirect it to a file and call it a day and then go open up those files and deal with them and delete the files and everything.
[00:31:21] Which, I mean, you still have the same consideration because you can fill file system really easily, especially depending on the container and everything.
[00:31:29] So, I mean, this is just the beginning, but this is enough to get you the concepts, okay?
[00:31:35] So, we have a document here that kind of describes the discovery of all of this stuff.
[00:31:40] we take a target um so the target line here is is this right it's just like ssh line and i thought
[00:31:52] i thought about maybe forcing the ssh in front of it but i thought what the hell let's just do this
[00:31:56] and so we have the target which is going to get split up here and it's going to become the user
[00:32:00] and the address down here. And then we have a user key, the private key, and then we have the host
[00:32:12] public key. And strangely, these things are in a different format. The reason I wanted to show you
[00:32:18] that private key was that U key is in PEM format and H key is in authorized keys format. So that
[00:32:27] means it has the local I mean you cut and paste it out of your like when I did the ssh dash key
[00:32:33] scan that that's the kind of line that we're looking for here right so that's what this is
[00:32:37] going to be and this is going to be the pen file that has a private key in it and these can come
[00:32:42] from anywhere right they can come from a file they can come from an environment variable if
[00:32:45] that's your thing I don't like doing that but but container people love that and you know secrets
[00:32:51] and pods whatever um and then we have the actual command uh which is one string not you know args
[00:32:59] all broken down this is actually a command line that gets passed to the shell of the user which
[00:33:04] i found very interesting when i was playing with that uh it does resolve glob globs and all kinds
[00:33:10] of stuff which uh yeah i don't know how i feel about that um but it does it does do that and then
[00:33:15] we have the optional input string as standard input. Now, you would see this in Go. A lot of
[00:33:22] times you see this as a bytes buffer. Again, I'm making an assumption here. So we are making a
[00:33:28] bunch of, I think, reasonable assumptions, sensible assumptions here to speed things along.
[00:33:34] For example, these are almost always going to be loaded from a file. So they're already going to
[00:33:41] be byte slices, right? This kind of stuff, if we made it into a byte slice, we'd be casting it as
[00:33:46] a string and all kinds of things. And I'm like, well, what if you want to pass standard input
[00:33:50] that's not a string? And I say, well, then use a different function. This is a function that's
[00:33:55] designed for the most common use cases. Like I wanted to type some things into the command line
[00:34:00] and have them run, and I wanted to send it a text file or something like that, right? But I couldn't
[00:34:05] pass in like an image of standard input on if I wanted to here because it's a string instead of a
[00:34:11] byte slice. I could cast it and everything. Some people, you can make the argument that this should
[00:34:14] have been a byte slice, but same with here. So the standard out and the standard error, there's no,
[00:34:18] there's nothing that says that it has to be a string, right? But except for the fact that this
[00:34:23] particular function is making a sensible assumption that this is the equivalent of running SSH from
[00:34:28] the command line, which means I'm going to be getting a string instead out and a string instead
[00:34:31] error. It could be YAML, could be text, could be HTML, whatever. And then I'm just going to parse
[00:34:35] the thing. And then we have the error, which you'll see later. This is how the underlying SSH
[00:34:42] client behaves to return exit codes other than zero. So any exit code other than zero is returned
[00:34:49] here. Unfortunately, and this is the only huge flaw I've found with this whole approach, is that
[00:34:55] you cannot get the exit value without parsing the error string. And if somebody knows how to do that
[00:35:03] and I haven't found it yet, let me know. But the exit error type, ssh.exit error type, does not
[00:35:09] embed an integer exit value, which I found extremely weird. It prints it out. It prints
[00:35:16] it out and you can go parse it out there. But most of the time we really don't care about the
[00:35:19] exit value. We just want to know that something went wrong and it wasn't zero. So I'm okay with
[00:35:25] that again another sensible assumption so here we go we're like parsing we do strings split the
[00:35:31] target this splits it on the at sign and then t becomes a a a length of two we check the length
[00:35:37] is exactly two and not more and that is um uh that's going to keep us from crashing or getting
[00:35:43] no pointer errors if there's not if they've done this part wrong and um and then we uh you know
[00:35:49] there's something new i don't do this normally but when you're returning a bunch of stuff uh like
[00:35:54] if I return two strings and I need to disambiguate on the command line here. Otherwise, I don't want
[00:35:58] to have like string, comma, string, comma, string, right? So this is a convention that's popular in
[00:36:03] Go. And when you do this, though, every single return value has to have an identifier, right?
[00:36:10] And I've combined these two because they're both string types. Same over here with byte slice. Some
[00:36:14] people don't like to do that. I love doing that. And by doing that, when I return here, you'll see
[00:36:19] here that this is normally a return error, right? But in this case, I just return. I set the error
[00:36:23] without a walrus operator, I set the error, and I got a return value, and that means that whatever
[00:36:29] the present value of these, which is, these are all, you know, zero value at that point, which is
[00:36:32] empty string, then, and then error will be returned. So, error gets set, and that gets returned.
[00:36:37] So, it does make, you know, when you have a reasonably large number of return values,
[00:36:42] and there's, you know, there are a lot of them out there. There are a lot of functions that have
[00:36:46] more than three return values. This does make your code a little more sensible when you're
[00:36:51] handling returns. And you have to have it in return no matter what, even if it's at the very
[00:36:55] end. Okay. So then we've got our user and our address. And then this is the interesting thing.
[00:37:02] So we need to create a signer. As I said, a signer is, let me show you. So a signer is
[00:37:08] basically a private key that has the ability to sign content in some cases. And you can go look
[00:37:18] at it here. Here it says, so this says a parse private key. It wants pen bytes, as we said. It
[00:37:24] gives you a sign or an error, returns a single from the PM encoded private key. It supports the
[00:37:29] same keys as parse raw private key. If the private key is encrypted, it will return a passphrase
[00:37:34] missing error. So you can actually, I don't know why you would, but you can actually use keys with
[00:37:41] passphrases. If you did that though, you'd have to hard code your passphrase or load your passphrase
[00:37:45] from some other place.
[00:37:46] And I guess there's some cases where you might need that.
[00:37:50] But in this case, you're generally going to be creating
[00:37:53] a passphrase-less key to do the connection.
[00:37:58] And then you're going to be protecting that key itself
[00:38:01] pretty strongly, like as a pod,
[00:38:04] as a Kubernetes secret or something.
[00:38:06] And so you've taken...
[00:38:09] To add a passphrase would be, in that case,
[00:38:14] an unnecessary addition for that.
[00:38:16] Now, I use passphrases for my own private keys and SSH and stuff
[00:38:19] because if somebody gets a hold of your private key,
[00:38:20] it's your last defense against them being able to use it for anything.
[00:38:25] But for this kind of thing where we're just establishing a connection,
[00:38:28] we don't really need one.
[00:38:30] So we're just going to do parse private key.
[00:38:31] There is another option for this that is,
[00:38:36] I think it's parse private passphrase key.
[00:38:39] I'm trying to find it here.
[00:38:42] Let me see.
[00:38:44] So, where is it, parse, parse raw, parse raw, parse raw, let me see if I can find it, parse,
[00:39:03] oh there's parse parse art node keys there it is there it is god look at that being a long c++
[00:39:14] like name parse private key with passphrase so you can do that if you want but i would suggest
[00:39:19] that's more for like creating interactive tools and such which you can do i have thought about
[00:39:24] making my own lightweight ssh bonsai branch just to do connections that comes with me in my monolith
[00:39:29] so I don't have to install SSH on anything.
[00:39:31] That would be kind of nice, huh?
[00:39:33] Whether it's a backdoor that I've established
[00:39:35] or it's an operation system
[00:39:37] that I don't want to install SSH on.
[00:39:39] Hmm.
[00:39:41] Okay, so here we have,
[00:39:45] we parsed the signer out.
[00:39:47] Now, we're going to use the signer later.
[00:39:50] The signer gets used down here
[00:39:53] in our authentication method.
[00:39:55] So this, I'm kind of jumping ahead to the dial thing,
[00:39:57] but we're doing two things at once.
[00:39:59] We're instantiating a client configuration, and we're passing the client configuration,
[00:40:05] SSH client configuration, to our dial-up connection, which is going to return a connection.
[00:40:10] So we're kind of skipping the step of creating the client explicitly.
[00:40:15] Dial does that.
[00:40:17] It creates a client for us and hands us off a client connection if we pass in this stuff
[00:40:23] over here.
[00:40:23] But the reason we have a signer is because one of the authentication methods, you can
[00:40:27] authenticate with no passphrase.
[00:40:28] You can pair it interactively.
[00:40:29] you can do host-based authentication. There's lots of ways to do SSH authentication, but the
[00:40:33] overwhelming industry standard for authentication is to use public key. And if you're using
[00:40:40] an interactive user system, a public key with passphrases on the key. So that means if I were
[00:40:48] to SSH into something, it would actually ask me for my passphrase. This is how GitHub identifies
[00:40:52] itself. It's how everything works to do this identification. So even though this is a slice
[00:40:59] and I can put a whole bunch of other authentication methods here.
[00:41:01] I really don't need them, right?
[00:41:02] I just want the public keys one, and I have to give it a signer.
[00:41:06] Now, I could do comma, ssh public keys, comma,
[00:41:11] and I can have multiple public keys listed here if I wanted to.
[00:41:14] So if I wanted to have that, I could.
[00:41:16] But again, this signer came from the argument.
[00:41:19] So the goal is to have a single command, right?
[00:41:21] So we're passing in the U key, and that's just a PEM private key, right, file.
[00:41:27] And that gets converted into a signer, which we're going to use to do our thing.
[00:41:30] So we didn't have to put it anywhere.
[00:41:32] We didn't have to SSH keygen or any of that.
[00:41:34] I mean, we did at some point much earlier in order to get the PEM file before it got passed to the run thing, but not there.
[00:41:40] All right.
[00:41:41] So then we have this guy.
[00:41:43] And I got to tell you, this one fried my brain.
[00:41:46] I was like looking at this and I could not get my head around it.
[00:41:49] Not to mention the fact that both Parth Authorized Keys and Parse Known Host, both of them work.
[00:41:56] I went with Parse Authorized Keys because the output of SSH keygen, I mean SSH scan keys,
[00:42:05] what is it, key scan?
[00:42:06] The output of SSH key scan for a given target is in authorized host format by default.
[00:42:16] It's not in known host format.
[00:42:18] And I did some research, some preliminary research, and it seems like both of them are
[00:42:23] compatible even though they're different fields and stuff.
[00:42:25] if you've ever looked at known host we were looking at it's not nearly as as as informational which is
[00:42:30] another reason that i like um this way but the the the the authorized host format for these things
[00:42:37] for these public keys uh includes the ability to write a comment it includes uh an optional an
[00:42:43] optional host up front so so you know when at rest as as text it's it's it tells you what the
[00:42:49] the algorithm is. It's just easier to digest and manage than the no host format. So I went with
[00:42:57] that. Now, how did I get the key for my target host? Well, I did what I just did. I ran SSH scan
[00:43:03] keys, got the key for the one, and it took me some time to figure out that the ECDSA-SHA2
[00:43:14] nisp p256 was the uh primary key the the that my ssh server is using to identify itself to
[00:43:24] the client coming in so when the client comes in and says hey i don't know you and he's like oh
[00:43:29] here i am do you trust me yeah and it's like fine okay here's my key and the key and i i might need
[00:43:35] to look into this a little bit more if you know please put in the comments but the key that it
[00:43:38] that it said it was okay with it turned out it was this one and so i tried all of the keys that
[00:43:45] are listed in scan keys and it was this one that was the money one and i had to actually try them
[00:43:51] all to see which ones would work um so i i have a feeling this has to do with how your ssh server
[00:43:58] is configured and and right i mean i could have gone through and got the proper command you know
[00:44:04] the proper line in my configuration to figure out which key was identifying the host uh from the
[00:44:10] list and it's in your sshd it's the sshd if you want to go find them in there i like the scan keys
[00:44:15] command much better it's much easier to do it that way and then i kind of went through during testing
[00:44:19] and i tried each one until i got a successful connection and this is the one that worked um
[00:44:24] kind of a hacker approach to figuring it out but um so so so that's what that is that's that's what
[00:44:31] that's what goes in each key. What I wasn't expecting, and I'm going to put this in there,
[00:44:36] what I was not expecting, so if you look at parse authorized keys, all those fields I told you,
[00:44:41] all those wonderful fields, right? Well, they get returned. So you get the comments, you get
[00:44:45] any of the potential options, you get the rest. And when I first saw this, I was like, what the
[00:44:50] hell? And then the error. So one of the things that bit me when I first did this is I just copied
[00:44:56] all the, I wrote everything from the scan keys out into a file, right? I wrote everything out
[00:45:02] into a file and then I pointed my test case at the file. Well, and I'll show you that test right
[00:45:09] now. In fact, I'll turn it back on right now. It's off, but I'll turn it on. It's one of these
[00:45:14] example tests. So I pointed my file at the host pub key and I had all of them in there, right? I
[00:45:24] had all the scan key stuff out there and it didn't work. And then I found out it was like only grabbing
[00:45:28] the first one. And it took me a while to figure out that the command itself, you have to read
[00:45:35] about it closely, but the parse authorized keys file only grabs the first one. It grabs the first
[00:45:43] one out of the file. It'll continue to read through the different lines of the file. And then what it
[00:45:48] returns is it returns the rest variable. So the rest variable is all of the bytes that come after
[00:45:55] that. So like you'd have to recursively call this in a loop or something if you wanted to parse
[00:46:00] every authorized key from the file. You'd have to run it through a loop and get every one. But in
[00:46:06] this case, again, sensible defaults, we only have the one, which means that file, that string that
[00:46:12] gets passed in is always only going to have the one file in it. And the reason that it's only
[00:46:18] going to have the one file in it is because we want to use the explicit host key callback.
[00:46:25] The host key callback is the thing that does the validation of the host, right? And there's two of
[00:46:33] them that they recommend. You can make your own. You can write your own extremely elaborate function
[00:46:38] If you wanted to go out and call out to a service or anything, you could dynamically maintain all of your authorized hosts and some remote service and call into that through security, secure methods somehow.
[00:46:49] I mean, there's so many amazing things to do here, or you could just completely ignore it.
[00:46:54] In fact, if you look at this, let me show you, if you look at, let me see if I can find it.
[00:47:01] So the mdoc, godoc, ssh, I'm trying to find it.
[00:47:09] So there's, okay, so here's the other one, right?
[00:47:14] So, you know, most people just say, okay, I trust you as a host.
[00:47:18] Well, the equivalent of doing that is setting your host key callback to, a callback, by
[00:47:23] the way, is a function that's called in order to get the value at the time at runtime. That's why
[00:47:28] it's called a callback because it takes what would otherwise be set as a variable and turns it into
[00:47:34] something that's evaluated dynamically at runtime. That's what a callback is. People use that for
[00:47:38] events, event callbacks that are, you know, handlers that are associated with certain things that
[00:47:42] happen. And so here we have insecure host key callback. So if you set it to this, it won't do
[00:47:50] any host key checking at all. So if you are like, say you're in internally inside of a Kubernetes
[00:47:55] cluster and you're in an absolutely, now there's going to be, you know, zero trust people. They're
[00:48:00] going to tell me don't do that. But if you are in an environment where you are guaranteed to trust
[00:48:07] every host in the entire system and have no man in the middle of tax, you could set this and buy and
[00:48:13] delete uh that variable so the h key that i pass in wouldn't even need it at all right uh the next
[00:48:21] best step up from that i think is fixed host key which says this specific connection is only to
[00:48:29] this host that means if you do not know the if you don't have a copy of the public key for that
[00:48:35] the target host that you're attacking you're trying to connect to it won't work it just won't
[00:48:39] work. It will say, I'm sorry, you've got to provide what host it is that you're trying to connect to,
[00:48:44] and you need to provide proof that I can run that this is actually the host. If you want to get rid
[00:48:50] of the proof, though, you can do the ignore thing and get rid of that, okay? But the thing that
[00:48:54] tripped me up the most when I was writing this, and I took a search or two for this, was
[00:49:01] this. Okay, so parse the authorized keys. This parses the authorized keys file.
[00:49:08] That's where we get that format, right? And you saw what the file looks like, right? I showed you
[00:49:12] that already. You want to look at it again? I can show you again. So if we look at the test data,
[00:49:18] that's why I included these. Otherwise, this is what this line looks like, right? So this is
[00:49:25] straight out of my scan keys, and I just copy and paste it and put it in there. So that's what's
[00:49:29] going into the function so that gets parsed and then that turns that turns into a host key which
[00:49:34] is a binary this thing that they don't tell you is that it is a binary so it gives you a public key
[00:49:43] uh and at first you hear public key and you think oh it's going to be another pen file public key
[00:49:48] right no no no no no no no it's not it's not and so you actually have to marshal it um and that's
[00:49:56] what this is about right so and and there's no way i would have done that without searching for it so
[00:50:01] parse public key parses and ssh public key formatted for use in the ssh wire protocol according
[00:50:07] to rfc 4253 section 6.6 this is a binary thing and and if you tried which i did i tried to pass
[00:50:16] the host key straight into here and failed miserably because i mean you can guess it right
[00:50:23] it's it's not the same right so it's not a string at all and and so i could not i i tried to put
[00:50:30] uh the fix host key right here i tried to put the string the pem string for the host key there
[00:50:36] uh no this did not work so so so then what did i do i said okay fine um we i did this and then i
[00:50:45] did parse uh public key and that gives me uh that gives me binary data i don't know if it says send
[00:50:53] that one. I don't know. I don't know if that's the RFC. Did you see the link there?
[00:50:56] But this step, just don't forget this step if you're doing this. You've got to parse the
[00:51:05] authorized key file, which is text. This is text. The H key here is text. And then you get some
[00:51:10] binary data, this host key that's good to go over the network, right? And then you have to parse
[00:51:15] that binary data into more binary data. All right. So now, now it's, it's, it's still binary.
[00:51:23] HostPub is still binary. Right. And this is actually where I got in reading about encoding
[00:51:29] slash PEM, because if I was like, well, what if I want to take that public key that I just
[00:51:33] extracted out of the localhost file and I wanted to save it to a file? Well, you can totally do
[00:51:38] that by just looking at the file right itself. You know, you know, you know, if I wanted to do
[00:51:43] that I could just take this thing and delete it off and put and put public key and put the PEM
[00:51:47] stanza the header and the tail I've done that before actually and this this this hexadecimal
[00:51:52] representation would become I could to turn this into a PEM if I wanted to all I'd have to do is
[00:51:58] take that and put it and I don't need a PEM file for that but if you wanted to go through the
[00:52:02] conversion through the binary and then into PEM you can also do that because you're doing coding
[00:52:05] PEM.encode and then print it as a string and it'll be a nice pretty PEM string and and I did it it's
[00:52:11] kind of a waste of time. I didn't need to do that. Um, but I, I was just curious. I was curious to
[00:52:16] see, well, what is the format of all this data at every one of these stages? And this here, uh,
[00:52:22] this host public comes out of this, this, it says Marshall, right? So it is still binary data. Uh,
[00:52:29] and then a base 64 hash of the messages. Um, so, so then we had, so parse public key, as it says
[00:52:35] here is rfc4253 i don't know if that's asn asn.1 or not ryan you might want to look for me but i
[00:52:43] don't know all along the way we're returning errors if we get them and then here's where the
[00:52:50] actual uh connection the remote part of everything happens so far it's all been setting stuff up
[00:52:55] and then we actually make a connection we use dial which is um uh you know it takes a network
[00:53:01] string and it takes the network string is tcpip always i always put tcpip uh there the rfc number
[00:53:10] uh let me see if i can get it for you again yes uh rfc 4253 looks like so um so then we have
[00:53:24] so it's always tcpip you know that's again sensible default
[00:53:27] and then what you have your address string which is regular that that comes from net from the tcp
[00:53:34] the net net tcp ip library i think and so i mean it comes straight from it and it requires a port
[00:53:40] by the way you a port is not optional you have to put a colon and then a port i think you can
[00:53:45] probably just put colon and not put the port but i don't know i i went ahead and put it on no matter
[00:53:49] what anyway and then uh and then you have your configure this is a a pointer to an ssh client
[00:53:54] config because there's so many things you can put in here and then it returns the client and then
[00:53:58] the client is ready to run sessions on and blah blah blah right so uh in fact to be fair i should
[00:54:05] probably change the name of this it's really not a connection um it's a client let's do that i'm
[00:54:11] going to change it that's a misnomer that is that is not it is a client that is a client that got
[00:54:16] return. So that was good to see. So, so there's our SSH client and, uh, slightly different than
[00:54:24] a connection, but whatever. And then we pass in the username, the string that we parsed earlier.
[00:54:29] That's the thing. Uh, we have the auth method that we put our signer on and then we have our
[00:54:34] hostkeep callback. So that's all we need. There's so many things that you can put in here, right?
[00:54:39] there's the entire config which this is as this is by the way this is embedded from uh the the
[00:54:47] general ssh config struct which is for all things i mean this is like you can put anything you could
[00:54:53] a lot of the stuff you could do for the servers and stuff could be put in here as well if you wanted
[00:54:58] to um we don't need any of that now it might be that i come across and i have to have another
[00:55:03] sensible default that i add in there but for right now no so there's our user here's our auth methods
[00:55:09] And to get an auth method, you almost always want to run a function that's going to get you
[00:55:13] an auth method, which is a function, right? An auth method is a function. And then we have the
[00:55:18] hostkey callback that we talked about, fixed hostkeys. It's not always a custom binary. Did
[00:55:24] not know. Thank you for looking that up. So we have the client version, hostkey algorithms. I
[00:55:30] mean, I guess you could do one or two there, the different hostkey algorithms. That's interesting.
[00:55:36] i didn't explicitly set that i think that's i think that's implied because i'm using authorized
[00:55:40] keys file which has the algorithm that's used in it that's the name that nist the name of the nist
[00:55:45] in it i'm pretty sure that's what that is and then the timeout oops um and then we have uh the time
[00:55:53] out which is something i've never used before but i feel like i need to add now that i'm seeing it
[00:56:00] um it means no timeout maximum time for dhcp connection to establish
[00:56:04] i need to add a timeout what should we make the timeout
[00:56:08] uh should we make it like five minutes should we make it five minutes it's gonna be like it's
[00:56:18] gonna be like a duration you watch is it gonna am i gonna have to do a duration parse i don't
[00:56:24] know i i yeah i it's a little bit easier than using a context though um
[00:56:31] time dot duration uh
[00:56:37] uh 60 or 300 with the normal defaults for most clients i like you're talking 300 seconds
[00:56:45] let's do 300 actually i think the timeout is already set to a default
[00:56:51] yeah but let's actually set it explicitly timeout
[00:56:56] duration time dot duration is a an integer yeah so i have to just cast an integer if i remember
[00:57:10] right it's been a while but yeah duration it's an n64 elapsed time between two instances
[00:57:16] and largest representation of 200 the duration represents elapsed time between two instances
[00:57:21] nanosecond count
[00:57:23] nanosecond
[00:57:25] so
[00:57:28] I think I can do this
[00:57:31] I think I can say
[00:57:32] timeout
[00:57:36] timeout
[00:57:38] times
[00:57:41] time
[00:57:42] this makes it when you do this it turns it into
[00:57:45] it turns it into a duration
[00:57:47] I'm pretty sure
[00:57:48] uh timeout times time dot second and we'll add a timeout up here as a variable this would be a
[00:57:56] package of global um i mean i could make that an argument to the run thing
[00:58:03] but i mean because this is going to affect everything in the package right this is where
[00:58:11] having a functional approach versus making a client to encapsulate the other client is you
[00:58:16] know, kind of an architectural decision. But let's go ahead and say timeout is 300.
[00:58:21] Yeah, we'll just make it 300. Timeout, say timeout, default, how about that?
[00:58:33] So timeout is the default a number of seconds to wait to complete a TCP connection.
[00:58:47] I think it's for the inbound connection.
[00:58:49] I don't think it's for the entire process of the connection.
[00:58:51] I don't think it cuts it off.
[00:58:53] For that, I might have to use a context.
[00:58:55] Yeah.
[00:58:56] Yeah.
[00:58:57] I'm glad we looked that up because that's a thing.
[00:59:00] I mean, this will be fun to check.
[00:59:02] Okay, so anyway, so that's handling all of our connection.
[00:59:06] I do want to look at that one more time.
[00:59:11] So it said a timeout of zero means no timeout.
[00:59:17] Timeout is the maximum amount of time for a TCP connection to establish.
[00:59:22] That means it's the amount of time to wait around before it gets the connection.
[00:59:27] This is not, yeah, I'm actually going to change this to be TCP timeout because this is not, you know, the content has been taking us a long time, right?
[00:59:42] That's a different thing, which I still need to add a context for later.
[00:59:47] We don't need that right now, but eventually we'll need that.
[00:59:50] Because if it takes forever for the content to return, I need to definitely cancel that and let it time out on its own.
[00:59:58] I think SSH will probably have some timeout.
[01:00:02] I think there's probably some built-in timeouts with the session handler, but I don't know.
[01:00:05] And that's something we won't know until we've been running it for a while in production and stuff.
[01:00:09] All right.
[01:00:11] And then here's where the actual work happens.
[01:00:13] So this is a connection.
[01:00:14] So this is, you know, we have a TCPI connection.
[01:00:17] After this is done, we have a TCPIP connection running through the client.
[01:00:20] And then after this is when we can make a new instance of a command.
[01:00:27] And those are called sessions.
[01:00:28] So a session equals error.
[01:00:29] We get a new one.
[01:00:30] If we have any input, we go ahead and attach it.
[01:00:34] Session.studIn.
[01:00:37] Oh, let me show you.
[01:00:37] So session.studIn is...
[01:00:40] So let's go look at a session here.
[01:00:46] So a session has all the information about the interaction with the command in it.
[01:00:52] So it has stud in as an IO reader.
[01:00:54] It has the stud out as an IO writer and the stud out error as an IO writer.
[01:01:00] And that's good that it's a writer and reader because then we wouldn't necessarily have to buffer everything up.
[01:01:06] We could use non-buffered IO with reader and writer.
[01:01:10] I mean, less buffered, we'll say.
[01:01:13] It's still buffered.
[01:01:14] And then we could put less memory constraint on the running application if it has a lot of data to process that it's going to be sending over the wire.
[01:01:24] And why would I want to do that?
[01:01:26] Well, right now I don't want to do it because it's just a simple command.
[01:01:29] The run command that I'm making is not for that kind of thing.
[01:01:32] But if I wanted to make my own SCP clone that just cated a file as exudesimal or something, I mean, why would you?
[01:01:40] It would take forever to do that.
[01:01:41] But you could, right?
[01:01:42] You could do that.
[01:01:43] You could say, hey, give me this file, and then put it over here.
[01:01:46] But you would never want to buffer that.
[01:01:47] That would be too much data.
[01:01:48] So that might be an opportunity for you to want to go do those other things.
[01:01:52] You can combine the output, which I think is stupid.
[01:01:54] I think it's important to keep the output separate.
[01:01:57] And you can request a subsystem.
[01:02:01] You can do all kinds of cool things.
[01:02:04] There are three commands, however, that actually execute.
[01:02:07] So start shell, which kicks off an interactive shell, run, the one we're going to use, and
[01:02:12] output.
[01:02:13] Output is the same as run.
[01:02:14] The difference is that it returns the standard output only.
[01:02:19] Combined output, same thing, just returns the standard output and error combined as a big old bite slice.
[01:02:25] But we are going to do run because we want to be more granular about the stuff that we get back.
[01:02:28] We want to get standard error and out.
[01:02:30] And we want to convert it into a string, too, because we're going to be doing lots of stuff with strings.
[01:02:35] And, again, sensible defaults for our version of this.
[01:02:39] So we're going to use the run command.
[01:02:42] And you can go read about that here.
[01:02:44] Let's see.
[01:02:48] SSH docs, I shouldn't run.
[01:02:52] Oh, oh, I know why it's doing that.
[01:02:59] Because he named our package the same as well.
[01:03:03] Okay, here we go.
[01:03:04] So, yeah, the M thing, yeah, it's nothing.
[01:03:12] it's that's all that's all it is i did a video on it it's just it just makes it so i don't have
[01:03:18] to type a pipe at the end of everything all the time uh so anyway um so we've got a uh a funk
[01:03:29] here we have run runs the command uh he says you can do run start shell output or command output
[01:03:34] return error is nil if the command runs has no problem copying anything and exists with zero
[01:03:40] exit status. If the remote server does not send an exit status or is missing, it gives a special
[01:03:47] error that you can look for, which we really don't care. I mean, that's the caller of our function
[01:03:51] is going to want that stuff, but I don't care. If the command completes unsuccessful or is interrupted
[01:03:56] by a signal of the error type exit error, otherwise types are blah, blah, blah. Now, you'll see that
[01:04:00] the exit error does have a number in it, but again, as I said, you have to parse it out. It's kind of
[01:04:04] annoying. So that's next. We set up the input, the standard input, if we have any. And then I set up
[01:04:11] a new strings builder. This is by far the most performant way to do buffering of output. It's
[01:04:17] far better than bytes buffer, if you've ever been using that. I did some research on this, but
[01:04:22] pre, I think it's 1.15, the standard way to build up a writer that was a string would be used by
[01:04:31] builder and you see a lot of code out there i need to make a separate video on this that has
[01:04:35] including my code that has bytes buffer um and you don't want to do that anymore it's not nearly
[01:04:41] as efficient you want to use strings builder instead uh and i think there's a bytes builder
[01:04:46] as well instead of i don't remember but the strings builder is the way to go and it it does
[01:04:51] not do a memory transfer it's like way way way more efficient and so that's something to take
[01:04:57] note of and so we make these um these little temporary variables and then we uh this we assign
[01:05:05] them uh to stud out and to stud error which are type io writer so they're not type string right
[01:05:12] they're type io writer and then after we get everything all assigned up and everything uh so
[01:05:17] that it's behaving as it should you mean this we had to assign an ir writer to stud out or stud error
[01:05:22] otherwise it wouldn't have bothered it wouldn't have it wouldn't have done anything it would have
[01:05:25] just thrown it away. And we actually want to assign it something so that we capture that output.
[01:05:30] And so that output is going to be captured into these buffers, these string buffers.
[01:05:34] And then we run it to get our error. We set the error to get the exit error. And then we run the
[01:05:42] command. And then we assign the dot string, which is a variable on the builder that will give you
[01:05:48] the accumulated string. And that is the big old full string thing. And we're done. And now we have
[01:05:55] our function that works um okay bye and so so so there we go um if we go to if we go to the test
[01:06:08] now uh you can see what this looks like to execute it now i'm using an example test because i default
[01:06:15] to example this all the time they're just so much easier to write and i'm ignoring the output for
[01:06:19] now just for the sake of this i'm going to comment this out obviously because you're going to you'll
[01:06:23] see that the results are, if I could ever run this, this is not the kind of test that I could
[01:06:29] run from the Playground or the Go Playground or something like that. But testing is always the
[01:06:37] best way to test execution. And example tests, in my opinion, are the easiest to write for this
[01:06:41] kind of thing. So this is what we did. We're going to read that entire file in. We're going to read
[01:06:48] this file entirely in. Could have pulled it from the environment or whatever. And then we're going
[01:06:52] to return standard out standard error our actual error we're going to run it we're going to pass
[01:06:57] blah local s22 which as you saw me doing on the command line is an account on the system
[01:07:03] uh that is set up to be able to you know to log in and everything uh but i i i you saw that without
[01:07:10] the dash identity file the dash i when i did for the command line if you remember back to earlier
[01:07:14] in the video i failed to make a connection because it didn't know about me and then i gave it a dash
[01:07:21] to point it at my private key and same PIM file that I'm passing to this and it worked, right? So
[01:07:29] it is important that you understand how this stuff relates to what would normally be done with the
[01:07:36] SSH client command on the command line, because there is a one-to-one relationship to that kind
[01:07:41] of stuff. So then we have this pulling in and we have the U key getting passed, the H key getting
[01:07:47] passed, we have our cat hello program, right? And that gives you, this is me testing standard
[01:07:54] output and standard input. So hello is being sent as standard input. Cat is the command we're
[01:07:59] sending it to. And then I went ahead and put these little delimiters here so that I could see what
[01:08:03] was going on. So let's go ahead and run that, go test and see what happens. Oh, I didn't like my
[01:08:10] change that I made. Time duration, TCP timeout, times time duration, types mismatch, and time
[01:08:15] iteration. Well, I made, that's what I get for making changes live. Let's go fix that, shall we?
[01:08:21] So, we should probably make this, I mean, let's do it. Let's say 300. Let's actually make it an
[01:08:40] actual duration 300 times time dot second. How about that? TCP. Yeah, then we can just use the
[01:08:50] TCP timeout. That should be fine. Let's try that. All right, so let's run that. And okay, so it took
[01:08:59] a little while because it made a simulated remote connection to, you know, not really a remote
[01:09:04] system, local host, but as if it had made a remote connection to it. And you can see that my standard
[01:09:09] out as hello. And because why? Because it was a standard input that was sent to the cat command
[01:09:14] on the remote machine, right? And there was no errors and there was no errors. Okay. So now
[01:09:19] let's, let's mess with it. Let's like test it some more and see what we can do to break it.
[01:09:22] So let's, let's, let's not give it any standard input and let's give it ls dash l d tilde. Let's
[01:09:32] see if it resolves our tilde for us. What's that going to do, right? We're going to run that and
[01:09:37] we see oh hey look it got our thing right so that was standard out now let's try to dump the shadow
[01:09:42] file which i don't have permission to on the remote system right hopefully that would suck if
[01:09:48] we did so let me try to do that so cat etsy shadow you know cross your fingers up to die this doesn't
[01:09:55] work right because i don't want to give up my shadow file i mean you can it wouldn't it wouldn't
[01:09:58] be bad anyway but uh but so now when you run it it's actually gonna see you can see where the
[01:10:05] output went see the output went to standard error this time and here's the error here's the error so
[01:10:11] we have process exited with status one because why and that and i says head that is the only place i
[01:10:16] know to get the error message and let me show you why so if i do ssh uh exit error this is this is
[01:10:23] what was was passed right the exit error has a weight message inside of it but it does not have
[01:10:30] I don't understand why they didn't make an integer one of the struct fields for the exit error.
[01:10:37] I think that's kind of silly.
[01:10:38] I mean, one of the main things that you always want from a command that executes is the return value,
[01:10:46] is the exit value, and we can't get it.
[01:10:49] You can't get it without parsing, as far as I know.
[01:10:50] If somebody knows the answer to that, please let me know,
[01:10:52] because that's something I searched for long and hard and could not find it anywhere.
[01:10:57] So as you can see, our test is working, and we can play around with different sorts of
[01:11:05] things.
[01:11:05] We could run it on a different port if we wanted to.
[01:11:10] Watch what happens if I get rid of the key, if there's no U key, right?
[01:11:16] So if the U key can't be parsed, let's break that for a second.
[01:11:18] Well, it's going to happen there.
[01:11:19] So it's like, oh, nothing.
[01:11:22] And then we get an actual error, SSH, no key found, right?
[01:11:25] so that's one of the errors of higher in the stream uh of or higher in our code right uh if i
[01:11:32] take the host key what if what if we messed with the the host public key uh what would happen i
[01:11:37] mean this you might want to do more thorough automated testing than i'm doing but this is a
[01:11:41] good way to get a sense of what's happening especially when you're trying to figure out
[01:11:44] whether your keys are bork and everything so if i go through and i like mess with my key let's do
[01:11:49] that. Let's put a Q at the beginning of my private key. Now what? Now I should crash, right? Let's
[01:11:56] try it again. Uh-oh, no key found. It could not find the key, so I got to get rid of the Q. Let's
[01:12:02] see if it works this time. Go test. Permission died. Okay, so that way it worked. What happens
[01:12:07] if we mess with the host key, right? What happens if we get rid of this first? This is kind of
[01:12:15] interesting because the first field is optional i found this out the hard way yeah so i can
[01:12:21] actually delete the first field localhost and it should still work if i remember right
[01:12:26] uh yeah see it worked you see how it worked so it doesn't need it and i think i can remove this
[01:12:35] field too here let's let's copy it so copy test data host host pub key to temp and let's let's
[01:12:43] I want to try to break it. I like breaking things.
[01:12:45] So let's break this. I want to get rid of the algorithm
[01:12:47] now and see if it still can... I think
[01:12:49] the reason it survives is because of the
[01:12:51] known host file. I think it does not have to have
[01:12:53] the algorithm in it. Honestly,
[01:12:55] I don't know that for sure, but I'm going to test it
[01:12:57] right now.
[01:12:58] Let's do that. So this is just
[01:13:01] the key. This is just
[01:13:03] the key. Let's see if it survives.
[01:13:05] No key found.
[01:13:07] Okay, so nope.
[01:13:09] Now, I am curious though
[01:13:11] if I change the parse method, I was playing with this the other day. If I change the parse method
[01:13:19] from authorized keys to known hosts, I think that one that we have right now actually qualifies as
[01:13:26] a known host. So I'm going to try this just really quick. Known hosts. There we go. Oh no,
[01:13:34] but then I have to change the whole function return. Look at that. Look at that mess. That's
[01:13:38] like the ugliest return values ever. I'm not doing that. No, no, no, no, no. We'll keep it
[01:13:44] authorized keys. So, so we learned something there, right? So copy temp, what was it? Host
[01:13:51] key pub back into test data. And the, the first one is the, is the comment one. So,
[01:13:59] so we can put, okay, so there it is back again. But as I said, you can put your local host in
[01:14:05] here as a reminder uh but it's it's completely optional and go test to make sure i didn't break
[01:14:12] anything but i think you know i think we have a a working program it's it's going out it's doing
[01:14:18] what it's been asked to do um and you know i'm i'm not gonna leave it catting etsy shadow but
[01:14:25] but but we can make it do pretty much anything and and and this includes sudo so um if if if
[01:14:33] One of the things we are doing is we're making an agent command that has sudo access to do
[01:14:38] very specific things.
[01:14:39] And that is not in the scope of this, what I'm writing.
[01:14:45] But if you could do that, you could do sudo whatever and then run a program.
[01:14:51] As long as the user blah, in this case, has sudo access to run the command that you're
[01:14:58] running you can actually run as another user under sudo and this stuff will still get all
[01:15:04] get translated back to you properly um so so there's some kind of interesting possibilities
[01:15:10] you can do there uh ls dash we'll just say cat and then put hello here back to where i was
[01:15:17] and that's that's really it um uh would it need a no pass and suitors no
[01:15:25] No. Well, yeah, but it would be for that specific command.
[01:15:28] Yeah, and that's what we're going to do, actually.
[01:15:31] We have one specific command that is extremely locked down and it will run with root permissions and it does have to do things as the effective user.
[01:15:44] And it's not going to be running setuid, but it will definitely have that.
[01:15:49] So that is a separate piece of our particular thing because we have other, you know, non-service-based API considerations to think about, which are like command line API stuff.
[01:16:01] So all our stuff is like, you know, authorized through user authentication on the machine.
[01:16:07] And so in order to run something on that machine as that user, they've already authenticated through OAuth even to get to the, through our Apigee gateway, even to get to our middleware.
[01:16:17] So we can trust the username by the time that they're there.
[01:16:20] We have a token and everything.
[01:16:21] And if we wanted to bolster our security eventually, I mean, it's a lot of real rights of code.
[01:16:26] we could pass the OAuth token, uh, down and we could have, you know, our agent, uh, on the,
[01:16:36] on, on, on our, our jump host, we can have the agent actually check the token for authenticity
[01:16:41] before it ran. And then we would have more of a zero trust sort of thing going on. Um,
[01:16:46] you don't know where I work, so that's fine. Please don't say where I work if you know.
[01:16:48] Um, but that, but that, that they haven't been running that way for over two decades. So,
[01:16:53] So, you know, they're, I forgot to say they've had our login and our shell for a long time too.
[01:16:58] So this is a step in the right direction because it's going to be less error prone and it's going
[01:17:05] to allow them to have, you know, web front ends and all essentially what, I mean, let's talk about
[01:17:11] that for a second before we leave this. Why on earth would you do this, right? Well, one of the
[01:17:16] reasons for doing this is because there are a lot of legacy systems that are designed to run
[01:17:20] as cgi scripts and you know ancient and we have 18 000 lines of pearl i mean you know there's
[01:17:26] there's a lot of of crufty code out there that's been designed to run through environmental
[01:17:32] interaction setting environment variables and running and and to get to that technical debt
[01:17:38] stuff so that you can you can you know you can kind of architect your way out of your technical
[01:17:44] debt a little bit, you need to create front-end service interfaces to this stuff so that the
[01:17:51] applications become dependent on a standardized front-end, a very, very, very highly standardized
[01:17:57] front-end API. In our case, we use Apigee and REST for that. And that allows you, gives you
[01:18:05] the freedom to upgrade your points of technical debt and then put modernized things. And in this
[01:18:13] case we're going to be getting rid of a lot of links in fact um it's not i'm pausing because i
[01:18:19] want to make sure i'm not violating any kind of terms of service with my bit my company here but
[01:18:22] in this particular case what we thought was going to be we were going to call so our middleware was
[01:18:29] going to call other middleware that was running a cgi and then that middleware you know calls pbc
[01:18:35] uh with its own encapsulation layer and then that finally calls pbc so it's like four hops away from
[01:18:40] the actual execution um and we found that there was a bunch of crufty old stuff that had been
[01:18:47] added into the pearl cgi stuff that prevented the direct run of that of the of the stuff behind that
[01:18:56] that could could be run from our jump posts from the command line by our users and so what we ended
[01:19:02] up doing is bypassing all of that stuff and kind of in an emergency situation not emergency but
[01:19:08] We've been wanting to get this done.
[01:19:10] And so in order to do an end run around all of that legacy old code, when there was already
[01:19:15] another way to get to that functionality through the command line in our jump hosts
[01:19:19] or batch processors, we can now execute the same exact commands verbatim that our end
[01:19:27] users are using by adding something as simple as this 80 line SSH client into our middleware
[01:19:36] combined with a very, very controlled
[01:19:39] pseudo-enabled agent account on our jump hosts
[01:19:44] that can emulate any one of our users on the system.
[01:19:47] And by doing that, we completely went around
[01:19:51] all of the crufty old Perl middleware.
[01:19:54] We're not using any of it anymore.
[01:19:56] And there's a bunch of, I mean, that's not completely true.
[01:19:59] I mean, a lot of the Qstat stuff that is emulated,
[01:20:05] There's another layer on top of that that it's the stuff right before you get to PBC.
[01:20:09] And so at some point, we may even get rid of that and go straight to PBC.
[01:20:14] And then there will be only like three hops from the code.
[01:20:17] And, you know, I mean, short of writing another microservice on the endpoint.
[01:20:22] But so why would you care about running SSH?
[01:20:25] Because so many things, I mean, Ansible, if anything, Ansible has been a testament to the prevalence of SSH.
[01:20:34] SSH has been used for several decades as the glue between all of these disparate systems
[01:20:42] so that you can do things on different systems and kind of like, you know, weasel your way
[01:20:47] through. Whether you're a hacker or you're an operations person, you're writing middleware
[01:20:51] or platform engineer, you need to get to these things. And knowing how to do that with SSH,
[01:20:56] and it all starts with being able to set up a nice, easy, happy client connection,
[01:21:00] authenticated, secure client connection. And that's what we've done today.
[01:21:03] So that's a little bit longer video than I would have liked to have made. We're about an hour into
[01:21:07] it. But hopefully this gives you something to work with. Let me know. I mean, in order to make
[01:21:16] this enterprise robust, this is just the client connection. You probably want to encapsulate this
[01:21:21] inside of some sort of go routine with concurrency. You probably also want to have a number of target
[01:21:29] host so if the first host doesn't respond within a certain amount of time you have two or three
[01:21:33] other jump posts that you can go try as well for redundancy uh you know those are all things that
[01:21:38] you would you would architect on top of something like this but having the ability to make a single
[01:21:45] ssh connection to a specific target as a specific user is the granular piece of this that that you
[01:21:50] have to have in order to make all the plumbing work so hopefully that gives you something to
[01:21:54] think about and play around with
