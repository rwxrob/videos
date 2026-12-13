# What Is a Closure? Go Closures, Scope, and Anonymous Functions Explained

Explains closures in Go, starting with a function that references a package-level variable and building up to a function that returns an anonymous function enclosing a local variable. Touches on scope and shadowing, then compares anonymous functions in Go and other languages with the limits of Python lambdas.

A closure is a way to enclose a reference to a variable or function within a function. Anything that returns the value of a reference that is not otherwise available is an enclsure

  package main

  import "fmt"

  var myage = 54

  // Yes, this qualifies.

  func Age1() int { return myage }

  // This is more like what you would see in most examples.
  // The returned function is a closure since it encloses the private, local
  // myage variable.

  func Age2() func() int {
        myage := 20
        someage := func() int { return myage }
        return someage
  }

  func main() {
        fmt.Println(Age1())
        fmt.Println(Age2()())
  }

Thanks sponsors, subs, and followers:

• GitHub: https://github.com/sponsors/rwxrob
• Twitch: https://www.twitch.tv/subs/rwxrob
• Twitter: https://twitter.com/rwxrob
• Discord: https://discord.com/invite/9wydZXY

See https://bit.ly/rwxrobsched for stream schedule.

Chapters:
0:00 Closures start with variable scope
1:17 Is referencing a package variable a closure
3:13 Exposing private values through exported functions
3:43 Local variables, shadowing, and inner functions
5:24 Returning a first-class function
6:17 Anonymous functions in Go versus Python
8:01 Python's multi-line lambda limitation
9:29 Why anonymous functions matter

`#golang #closures #programming #anonymousfunctions #python #functionalprogramming #coding`

## Category

Education

## Transcription

[00:00:00] all right so the question is what is a closure and how do i know how to use them so um with that
[00:00:06] example you like that i'm glad i hope that example helps you let me go ahead and re-explain it for
[00:00:10] youtube so stick around so a friend here is asking about closers and it's actually easier to start
[00:00:17] out with building up to a closure okay so we're going to do this i'm going to do this over again
[00:00:22] just one more time for everybody so we have a variable and it's in package it's in package
[00:00:26] scope closures are all about scope right and they're generally speaking they're usually thought
[00:00:32] of as a way to get around privately scoped things and let me show you what i mean so first we have
[00:00:38] a function called say you know like um we say h right and it returns an integer and it just
[00:00:46] returns in my age all right now and then down here we have our main function i'm gonna put this back
[00:00:54] Actually, we already have an age here.
[00:00:55] I'm going to have to comment that out.
[00:00:56] We'll get to that one.
[00:00:57] That's the more advanced one.
[00:00:59] All right.
[00:01:00] So the first thing here we have is, okay, so we have age, fmt, parental, and you can do
[00:01:11] this with any language.
[00:01:11] Any language is the same thing.
[00:01:12] We're going to print the output of age.
[00:01:16] All right.
[00:01:17] Now, there will be somebody out there in the YouTube comments who's going to complain and
[00:01:22] say, no, that's not a closure.
[00:01:23] And I'd appreciate hearing why they think so.
[00:01:25] But to my way of thinking, this is a closure.
[00:01:30] Age is a closure.
[00:01:32] Now, most of the time when people think of closures, they think about it in closing something that's private.
[00:01:38] But in this case, it's in closing a value that's public that can be changed.
[00:01:44] It's still a closure.
[00:01:46] A closure just means there is something, a function or something wrapped around the scope of the thing.
[00:01:53] so so this says print age as far as i know so that so if i run this i get we get 20 right
[00:01:59] now if i now that that's so basically we're pulling this is bad functional programming by
[00:02:07] the way right we're pulling this variable into our function and the thing is the reason that
[00:02:13] some people have problems with this being a closure is that if i if i change the value
[00:02:18] you know it can change and i i'm pretty sure there's some people out there that are going
[00:02:23] to say well and that makes it not a closure right somebody out there is going to say well that that
[00:02:29] there you go that makes it so it's not a closure because a closure is supposed to
[00:02:33] kind of encapsulate something away it can't ever be changed hey how are you uh
[00:02:37] also stated in go to a closure is a function value that references a variable from outside
[00:02:42] its body does it actually say that thank you for finding that i feel better now i feel validated
[00:02:48] But, but, usually when people talk about closures, they're going to use this next convoluted
[00:02:54] example, like it's very people come gets people very confused. Okay, so as we've said, we've got
[00:03:00] documentation now from the Go development site that says this is a closure. A closure is a
[00:03:07] function that references a variable outside or potentially inside its scope. So this is enclosing
[00:03:13] this this variable and it's making a public right now if i here's the thing look at if i make this
[00:03:19] a public function right if i make this a public function if i export it by making the capital a
[00:03:25] it's that internal value of 54 is now exported so that anybody who calls this thing gets this value
[00:03:33] they can't change this value because it's private so and that's one of the usual properties of a
[00:03:38] closure is you can't get to it, right? But strictly speaking, I think it doesn't matter.
[00:03:43] I think you could do it with it without it. All right. So let's get back to the more traditional
[00:03:48] example. So, I mean, I mean, these are all in the same file, so it's actually hard to emphasize. I
[00:03:56] mean, it's actually hard to show you the scope changes. But so let's do the next thing, right?
[00:04:02] So another way that you more commonly will hear about a closure is that the number itself will be inside of here, right?
[00:04:13] And they'll have my age equals 54, and it'll return my age, right?
[00:04:19] Actually, let's leave my age out here, right?
[00:04:21] And we'll say, well, let's say we want to have our own age here.
[00:04:25] First of all, you know about this, right?
[00:04:26] If I do this, my age equals 20 now, what's the number going to be?
[00:04:31] It's going to be 20 because of the scope.
[00:04:32] right? So now my age, it's not really a closure, it's just a local variable. It is, sort of,
[00:04:38] but here's where it becomes a closure in the textbook sense. Let's say, instead of returning
[00:04:45] my age, we want to make a function. So we could say some age equals function that returns an int,
[00:04:54] and we're going to make it return my age, okay? Once again, here we have a closure, except for
[00:05:01] this time, it's not enclosing something outside of the function. It's including something inside
[00:05:06] of the function, right? And then here you could just return some age, right? And we should get
[00:05:13] the same result there. That should be 20, right? And I want you to just notice here that my age
[00:05:18] clobbers this guy, and it gets hard-coded into this, right? Well, here it gets even more fun.
[00:05:24] If you use a first-class function, then we return the reference to the function instead of the
[00:05:29] function itself, right? We don't actually call it. We return itself. We return a function,
[00:05:35] first class function. And so now we return a func int, right? And now to get the value down here,
[00:05:42] we have to do this because we have to call age that returns the function and then we have to
[00:05:48] grab the value from the function. And that is also, I think this is one of the reasons people
[00:05:54] get confused by closures because people, when they usually talk about closures, this is what
[00:05:59] they usually what i've read anyway the simple definition was the first one we did but but this
[00:06:04] is usually what you'll see you'll see usually when someone's talking about a closure first of all
[00:06:08] they're not talking about a variable they're almost i don't know when the python world when
[00:06:12] i was doing it when i was teaching kids a lot of times this is this function is enclosed it's a
[00:06:17] first class function that's enclosed inside of here by the way in go you can't do this you can't
[00:06:22] do... I can't do it this way. So in Python, you can. Python, you can, actually. In Python, you can do
[00:06:29] this. You can do some age like this, right? In fact, you have to do it this way. Python's a little
[00:06:34] weird. Python will let you do this. Go will not. It's like, no, sorry, buddy. It's like, no, sorry,
[00:06:40] buddy. You cannot declare functions in the same way inside of functions. And I actually really,
[00:06:45] really like that. In Python, you can totally do that. In fact, you have to do that. Python does
[00:06:51] not let you assign anonymous functions to values. It's one of the greatest hindrances of Python,
[00:06:58] in my opinion. In my opinion, Python is very, very remedial when it comes to first-class functions
[00:07:05] because you cannot do them. You have to give every function in Python a name before, you know,
[00:07:09] you can assign that name as a symbol, but you can't, but you have to define it in this like
[00:07:14] lame-ass way you can't do the javascript and go and see way where you assign it an anonymous
[00:07:21] function and this symbol over here becomes the name of the function i really love that because
[00:07:27] that emphasizes that a function is just any other data type you can throw it around and
[00:07:31] you know pass it around and do whatever it's just like anything else like integers or strings or
[00:07:36] anything um and the variable b it's supposed to be the same so but it's not and go it's go see go
[00:07:46] see rust javascript all allow you to do this um in python you can't by then you cannot do that
[00:07:54] so in fact in in go go is so sticklery about this that that it's that's yeah but that's just
[00:08:01] that's a single line function. It's not the same. Yeah. A single line function in lambdas are not
[00:08:07] the same as anonymous functions. They are anonymous functions, but they are, as soon as you add three
[00:08:12] lines to it, you can't do it anymore. It's actually one of my biggest complaints about Python.
[00:08:16] Python cannot do multi-line anonymous functions. In fact, if you, if you want to get a good laugh,
[00:08:21] go read, go look, go dig through the news group, the mailing lists of emails, you know, news,
[00:08:27] is newsgroups the email thread go go look for the archive at when they tried to add that they tried
[00:08:33] to add multi-line anonymous functions and they they got really tripped up on on white space and
[00:08:37] at the end there's this huge long thread between Guido and everybody and then they finally at the
[00:08:41] end of it they just went huh and they realized that they didn't ever actually say it but because
[00:08:48] I actually found it I would I gotta go find a link again it would be really fun to post because they
[00:08:53] realized that lambda that there's absolutely no way with the way python it does significant white
[00:08:59] space that they could ever add meaningful anonymous functions would have more than one line and and
[00:09:05] when they realized it they just kind of like walked away from the thread and didn't talk about it
[00:09:09] anymore we agreed to never talk about it again i just thought it was so funny because the entire
[00:09:17] language had been designed around other principles and anonymous functions were never a core priority
[00:09:22] for python which is really sad because python is so good at so many other things and you know but
[00:09:29] anonymous anybody who's done any c uh or anything related to c they know i mean javascript is lisp
[00:09:36] you know or scheme basically so you know how important anonymous functions are they're super
[00:09:41] duper duper important and i use them all the time i i'm so glad that i can use them through anonymous
[00:09:47] functions, you can actually change the behavior of something dynamically. And that, for the most
[00:09:53] part, is not possible as easily. I mean, you can do it, but you have to declare the function. You
[00:09:59] can't, you know. So anyway, I kind of went overboard on the whole closure thing, but that's
[00:10:05] a closure. Hopefully that will help you out a little bit.
