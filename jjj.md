# Welcome to Ruby [SLIDES]

Hi there and welcome to Learn to Code with Ruby.

My name is Boris Paskhaver and I'm a software engineer, online educator, author and consultant based in New York City.

I'm super excited to introduce you to the powerful Ruby programming language.

So first up, what is **Ruby**?

Ruby is an **object-oriented programming language**.

And although this may be your first experience with a programming language, as I'm sure you know from popular culture, we use a programming language to give a computer instructions to execute. Programming languages allow us to automate operations by telling the computer how to perform those operations for us.

Now, in regards to the term **object-oriented**, I realize it may be your first time hearing this, and we'll talk more about what that word means technically.

But for now, you can think of object-oriented as the category or the classification of language that Ruby falls under.

There's many times different types of something, right?

There is, for example, cars and there's different types of cars.

Same idea here.

There are different types of languages that operate differently, and Ruby falls under the classification of being object-oriented.

So Ruby was first developed and released in 1995 by Yukihiro Matsumoto, who goes by the nickname "Matz" in the community.

So the language is almost 30 years old and today it can be set up on all modern operating systems, including Windows, macOS, and Linux.

And while these systems and how they implement Ruby may be different under the hood, the actual core mechanics of the language, the **syntax** we write, which means the symbols and the characters that we write, remains the same regardless of what operating system you are going to be working on.

---

All right, so why learn Ruby and especially why learn Ruby as your first language?

Well, Ruby is focused on **programmer productivity and simplicity**, which means its syntax is much simpler than that of other languages.

Now, the first time you hear this, you might say: "Well, that's kind of silly. Shouldn't every language be focused on programmer productivity and simplicity and happiness?"

And the answer is not really.

Going back to the car analogy,

some cars are built for speed.

Other cars are built for safety.

Other cars are just built for show.

Same idea goes with programming languages.

Some programming languages are built to be super fast, some programming languages are built to be prone to error.

It's very important that the program they are running not fail, right, because it may be mission critical.

Maybe you're, for example, writing code for a space station, right. that is going to be monitoring the earth, right?

Ruby and its design principles focus on **developer happiness**, which means code that is simple, that is elegant, that doesn't require as many characters to write compared to other languages, all of which creates that feeling of programming happiness.

Ruby is a joy to write and to look at because it is very elegant and many times it even reads like human language.

You're going to be surprised when in a few moments I show you a sample of Ruby code and it's going to read very much like a broken English sentence, right?

So the drawback of this focus on programmer happiness is slower speed relative relative to other languages.

I want to clarify that Ruby is not necessarily slow as a language, it's just slower than other languages, specifically **compiled languages** like Java and C++.

So if you're building something like a financial trading application where every single millisecond is valuable, Ruby is probably not your best bet.

But for just about everything else, Ruby is phenomenal.

And as I mentioned, you can build your program while enjoying the code you write because it's going to be much simpler, much more elegant, and much less verbose.

---

So here's that example I wanted to tell you about.

On the right hand side there, I have a valid sample of Ruby code.

So if I were to copy and paste this into a code editor and run the file, this would work.

This would be a valid Ruby program.

So if we ignore the curly braces and the double quotes and all those weird symbols and we simply read this from left to right, it reads five times print.

Hello there.

So what do you think this code does?

It accomplishes this result.

It prints the text

> "Hello there!"

five times to the screen.

In other words, five times it prints

> "Hello there!"

which is exactly what that original code sample reads like.

Right?

It is a little bit of broken English, you could say.

It's not the same as reading regular English, but believe me when I say that this kind of code in another language might take 10 lines, 15 lines of code to accomplish with a lot more complexity and a lot more weird symbols and declarations that you might be unfamiliar with.

So as far as ultimate simplicity, this is an example of just why Ruby is so acclaimed and beloved, because it can accomplish code like this that reads almost like English.

And don't worry, you don't have to memorize this code right now.

We're going to go into the details of what all these symbols are later and how to write them.

This is just to demonstrate what Ruby's design principles are and why people love working with this language.

---

All right, to close this lesson off, I want to quickly talk about **Ruby on Rails**.

The first thing to note is that Ruby and Ruby on Rails are different technologies.

They are not the same thing even though Ruby on Rails has Ruby in its name. Ruby on Rails also shortened to **Rails**, is a popular web development framework built on top of Ruby.

So Ruby is the underlying language or the foundation on top of which Rails is built.

And if you're curious about web development and what that means, that is basically building the business logic of a website.

So, for example, Ruby on Rails has been used to build Twitter, Airbnb, Shopify and GitHub, and Ruby on Rails creates all of the business models that those sites need so that whenever you visit a page from those websites on the Internet, the **backend** as we call it, which is the business logic of the website, is running on Ruby on Rails.

So Rails was developed by David Heinemeier Hanson (DHH) while working at Basecamp, and then it was released as an open source project about 15 or so years ago.

The reason I bring this up is because Ruby on Rails is usually the primary reason why people want to learn Ruby.

Ruby is the underlying language, so it is a foundation or a prerequisite for Rails.

And Rails remains a really popular tool, not just in those enterprise companies that I listed, but also in startups, because it follows the same design principles as Ruby, and those are being easy to work with, being elegant with code that is quick to write and pleasing for the developer to observe.

And so it's applying Ruby but in a specific business domain, in a specific endeavor, and that is web development.

So if you are curious about learning Ruby on Rails, that is great, but you need to learn the foundation first, which is Ruby, and that is what this course will be focused on.

---

All right.

That's all there is to cover in this introductory lesson.

Earlier on, I mentioned the term object-oriented so in the next lesson, I want to do a quick discussion on what the term exactly means by doing a really fun, real world exercise.

And then after all that is done, we can of course, get to the actual installation of Ruby on our computers.

So I look forward to a really fun course.

Ruby remains a phenomenal first language to learn, a great language to know in general.

It was one of the first languages that I learned.

It was actually the language that I learned when I went to coding boot camp a couple years ago.

And also my first job in the world was a Ruby on Rails based site.

So I have a strong affinity for this language.

I love working with it.

I think it's perhaps the most elegant, most beautiful language that I've worked with, and I'm really excited to pass the torch on as the expression goes to a new generation of learners. I'm really excited to hopefully capture the joy of working with this language and pass it on to you, especially if this is your first time learning how to program.

I really think this is a wonderful entry point and I look forward to having an incredible course together.

So with that, I will see you in the next lesson and best of luck.

# Object-Oriented Programming [SLIDES]



In this lesson, I want to introduce you to the topic of **object-oriented programming**.

So first up, what is object-oriented programming?

Well, Ruby is an object-oriented programming language.

And the first thing to note is that object-oriented programming or **OOP** simply describes a category or a classification of languages.

There are different types of programming languages out there in the real world, and Ruby is an example of an object-oriented one.

So what does that mean?

Well, the object-oriented programming **paradigm**, or in other words, the way of thinking about it is that the OOP paradigm views a software program as a collection of objects that communicate with one another.

So the next question after that is what is an **object**?

An object is just a digital data structure in our program.

So it's a container that stores some kind of data and then provides ways for us to access and manipulate that data.

I understand that these concepts, these definitions, these terms can be very difficult and complex to grasp.

And I just want to tell you, if you're just starting out with coding, that's totally fine.

It's totally okay if you don't understand everything we're talking about here, because a lot of these concepts will just kind of come naturally

the more that you code in an object-oriented programming language and the more you experience these ideas in practice in your actual code.

So the only kind of very basic introductory high level idea I want to give you right now is in the real world around you

there are different objects. There's different types of things around you, right?

There's computers and books and buildings and banks and gyms, right?

And those are real different entities in the real world.

And within a programming language, we have the exact same type of methodology or thinking. We separate things based on what they are, what kind of data they hold, and what we can do with those entities, right?

In the real world, the things we can do with a book are obviously totally different from the kinds of things that we can do with a bank or a cup of coffee.

Those are a real world objects around us that are different things.

And the same kind of thinking applies in programming.

There are different things in an object-oriented programming language.

They're called objects, and they function differently.

They perform different operations, they store different types of data.

And an object-oriented programming program is just having those objects talk to one another, OK?

For now,

if there's one thing I want you to remember from this lesson, it's that in Ruby, **everything is an object**.

Again, we'll talk more about these ideas and what that expression means a little bit later.

---

But to get to the heart of this lesson, what I want to do is actually do a little bit of a mental exercise that will start to get us kind of thinking in a Ruby mindset before we even write any bit of code.

So here's what I want you to do.

I want you to pick three of 3 real life objects around you. On the picture.

on the right, you can see a wide variety of different objects that I have right there.

You're welcome to pick whatever you want.

And for each object, I want you to create two lists.

The first list is going to have five **attributes**, and an attribute is simply a fact or a detail or a characteristic or a feature about that object.

So I'd like you to think of nouns in the scenario.

On the next slide, I'll give you a more comprehensive example.

But for example, if I have a book next to me, a fact about that book might be its author or its title or its page count.

It's some kind of noun or detail that I can describe about that book.

For the second list, I'd like you to think of five **methods** and methods describe what the object can do.

So that will be a functionality, a behavior, an action.

You can think of verbs in this scenario.

So, for example, one thing I might do with the book is read it right? To read a book is to do an action with the book.

It's not a fact about the book like the author is.

It's a interaction or a behavior I can do with that book.

So let me give you an actual concrete example on the next slide.

---

What I've chosen here is my computer, my MacBook Pro computer, and on the left I have a sample list of attributes, and on the right I have a sample list of methods.

So again, attributes are details, characteristics that I can describe about the object.

So for example, my computer has a type of MacBook Pro, a maker of Apple, a year of 2020, a color of silver and a keyboard color of black, right?

Once again, these are details, characteristics, nouns about the object. In comparison,

my methods list consists of verbs, actions, behaviors, things I can do with my computer.

I can turn it on, I can shut it down, launch an application or close an application, create a file.

These are different things that I can do with my computer.

So what I'd like you to do is do something very similar.

Simply pick three objects around you and make two lists like so you can write it down on a piece of paper or open up some kind of document on your computer and simply write down five attributes for each object and five methods for each object.

Things that describe the object and things that you can do with the object.

And that will start to kind of get us thinking about what object-oriented programming is.

All right.

And again, these concepts are complex and they're very nuanced and kind of sometimes very dense and kind of abstract and difficult to reason about.

That's totally fine.

We're going to start seeing more concrete examples when we actually start coding.

All right.

That's all there is to cover in this lesson.

So I will see you in the next one.

# 4. macOS - Access and Work with the Terminal
Welcome to a series of videos dedicated to installing Ruby on a mac OS computer.

So if you are a Windows user, you can feel free to skip this batch of videos.

There is a separate batch of videos immediately after these that will show you how to set up Ruby on a Windows computer because the process is a little bit different.

If you are a mac user, then you are in the right place.

Before we get started installing Ruby, I want to introduce you to a program that is already installed on your computer and it is called the **Terminal**.

I have the terminal open right here in front of me and all that. This is, is a basic prompt that allows us to issue text commands to our operating system, to our MAC, basically.

And before we had the modern graphical user interfaces that we have today where we have buttons and animations and visual icons and clicks and that kind of stuff. Before that, this was the only way to communicate with our computer.

We would just issue some kind of command, we would press enter, the computer, would receive that command.

You would either understand it or not understand it, and then it would execute it.

And the terminal is still in use today whenever you are a professional developer, because there's many operations that you can only do from the terminal.

And in addition, there's also operations that are much faster to execute in the terminal simply because it does not have to render any kind of visual component for you to see.

It's a lot more simple and bare bones.

We simply give instructions, the computer processes them, evaluates them, and then gives us back the output.

So in order to be able to work with Ruby, I do want you to be comfortable with the basics of the terminal.

So in this lesson, we're going to learn a few common commands that are worth knowing when working with the terminal.

---

First up, of course, let's learn about how we can actually access this application.

So the first thing we can do is bring up **Spotlight Search**, which you can access by holding the command key and pressing space and then here you can search for terminal.

This application should automatically be installed on your Mac computer.

And if I open it like so it's just going to pop up the actual application.

Keep in mind the aesthetic look of your terminal may be different from mine.

You may have a different background color, a different font color, a different font size.

Those things don't really matter.

They're all customizable within this program.

The key idea behind this program is the actual text commands that you issue.

So if it looks a little bit different from mine, don't worry, that's totally fine.

All right.

We can close this application, as always, by simply pressing the x button right here or using the shortcut command queue on our keyboard to close the terminal.

The second place that you can find your terminal is going to be in your applications folder.

So right here in my finder window, I've clicked applications, and in here if you scroll down to the bottom, you'll see a utilities folder and in the utilities folder you'll find the terminal application.

What I recommend you do is click, hold and drag this application to your dock just so that you have easy access to it at all times and can simply click it once to open it.

Right.

Really easy to find that way.

All right.

That's basically it.

That's where you can locate the terminal application and how you launch it.

---

Let's now actually get to know a couple of commands that we can do within this application.

The first one that I want to introduce you to is p w D, and that is short for **print working directory**.

The word print in technical terms means to output and working directory is simply the folder on our file system that we are currently in.

So if I execute this, I'm going to get slash users slash stripe admin.

That is the folder that I am currently inside of in the terminal.

Keep in mind this content is likely to be different on your end.

It depends most likely on your username.

So you're typically going to see slash users slash your username.

That's totally fine.

Your folder is simply called something different than mine.

And just to reiterate what this concept means, I'm going to bring up my finder window again.

Once again, we have the idea of folders on our file system.

We just saw an example of that.

We have an applications folder and inside it we have a utility folder.

And in our finder window we navigate by double clicking into a folder and going inside it.

It's the same idea here in the terminal.

We can use this application to navigate up and down between folders and tells us where we currently are, the folder or directory that we are currently inside of so we know where we are.

How can we find out the files and folders that are available within the current folder that we are in?

For that there is a command called LS that is short for **list**.

And when I execute this we're going to see all of the files and folders within the stride admin directory.

So here we can see a lot of familiar folders, desktop documents, downloads, etc..

Finally, the last command I want to introduce you to in this.

Lesson is seed, which is short for it change directory.

This is how we navigate into a directory.

So let's say I want to go into the desktop folder.

The way I'm going to do that is write CD change directory, then a space, then I'm going to type out the directory that I want to navigate into.

So I'm going to type out desktop.

And it's very important that you don't make any typos and also that you honor the original character casing of the folder name.

Right.

So in this case, desktop starts with a capital D, So you have to make sure that you make that D capital.

Otherwise it's not going to work.

Then I'm going to press enter and now we're going to navigate into that directory.

I can confirm this by executing DD again, print working directory.

And you can see we're now in desktop, right?

And then the commands apply again, Right?

So if I want to use LS to see all the contents of the desktop directory, there we go.

You can see I have a file there and I have a folder called React.

So to see where we are asked to print the files and folders where we are, and then CD followed by a directory name to navigate into that directory.

So that is navigation moving down.

But how can we move up?

How can we progress up one level to where we were?

Right?

So in this case, what if I want to go from desktop back up to the stride admin folder?

The way I do that is by still using the CD command, but instead of providing a name I just provide two dots.

That means go one level up, go one directory up, one folder up.

Right.

So when I execute this, we're now going to go back into the stride admin directory.

I can prove this again by typing out p d and there we go.

We have the original folder where we began so CD followed by the folder name to go down, CD followed by two dots to go up.

---

Finally, the last thing I want to show you in this lesson is a really cool feature called **TAB Completion**.

Tab completion allows you to use the TAB key to auto complete certain commands as well as file and folder names.

So for example, let's say I want to once again go into the desktop folder and I say OC cd s.

I just start typing this characters out.

If you take a look at our available directories right here, you'll see that only desktop starts with those characters of DS and the terminal is smart enough to figure out when we press the tab key that we want to go into desktop because that is the only folder that matches this criteria of starting with these three characters.

So simply here, if I type out DS and press tab, the terminal will automatically complete that folder name.

And obviously that's beneficial for two reasons.

Number one, it's a lot quicker than typing.

And number two, it's a lot less prone to error because the terminal is always going to get the folder name right.

It's not going to make a mistake like we can on the keyboard.

Now keep in mind this will only work if the terminal can figure out what we're referring to.

So for example, if I just type a capital D, that is not enough information for the terminal to know what we're referring to, Right.

Because this could be either desktop or documents or downloads.

So take a look at what happens when I press the tab key.

The terminal will instead give us an output of all the possible options that it could be.

So you'll see the directories there that start with a capital D, So let's say I type another O character and press tab again.

Now it's narrowed down the list to the remaining two directories that start with DOE documents and downloads.

So finally I can do something like press a C key that will allow the terminal to identify that we mean the documents directory.

So when I press tab it will auto complete that and then I can press, enter and navigate as I normally do.

All right.

So that is a feature called tab completion.

You can also use it to complete file names, but keep in mind, it will only work in certain contexts, right?

So for example, CD will not work with file names because we can't navigate into a file, right?

We can only navigate into a directory.

So CD will only work with directory names.

However, later on when we're running Ruby from our terminal and you want to specify the specific Ruby file to run at that point, you can absolutely use tab completion to autocomplete a file name because it's valid to run the Ruby Terminal program with a Ruby file.

We'll show you more of that later on.

It just goes to show that tab completion works in a bunch of really helpful scenarios.

---

So now that we are comfortable with the basics of the terminal, we are good to proceed with our Ruby installation.

We're going to start that in the next lesson by running some commands in the terminal to install some prerequisite dependencies for setting up Ruby.

So I'll see you there.


